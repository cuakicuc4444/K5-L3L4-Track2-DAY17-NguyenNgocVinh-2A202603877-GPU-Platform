# Kết quả chạy song song và autoscale

## Dự đoán và số đo với 8 worker

Matrix chạy thành công 12/12 ô. Hệ số tốc độ là thời gian tuần tự chia cho thời gian của phương thức đang xét, trên cùng workload. Bảng dùng các dự đoán trong commit `ed87bb1`. Hash của file dự đoán khớp với giá trị matrix ghi lúc đo. [Dự đoán trước khi đo](predictions.yaml) · [Matrix](../../results/s2/matrix.json)

| Workload | Phương thức | Dự đoán | Số đo | Giải thích chênh lệch |
| --- | --- | ---: | ---: | --- |
| W1 · Tính tuyến đường bằng Python | Threads | 1,00× | 1,01× | Vòng lặp Python giữ GIL nên thêm thread gần như không tăng tốc. |
| W1 · Tính tuyến đường bằng Python | Processes | 1,20× | 1,77× | Nhiều process có thể chạy vòng lặp Python trên nhiều lõi. Lợi ích đo được lớn hơn mức dự đoán dù vẫn có chi phí `spawn` và chuyển tác vụ. |
| W1 · Tính tuyến đường bằng Python | Async | 1,00× | 1,07× | Hàm tính chạy trực tiếp trên event loop, không có điểm `await` trong vòng lặp. Chênh lệch nhỏ của một lần đo chưa chứng minh lợi ích từ async. |
| W2 · SHA-256 | Threads | 1,00× | 5,28× | `hashlib` nhả GIL khi băm block lớn. Các thread thực hiện phép băm trong C đồng thời nên kết quả vượt xa dự đoán. |
| W2 · SHA-256 | Processes | 0,80× | 2,09× | Tải băm đủ lớn để lợi ích chạy trên nhiều lõi vượt chi phí process. Threads vẫn nhanh hơn trong lần đo này vì đường chạy thread tránh được khởi động process và chuyển tác vụ giữa các process. |
| W2 · SHA-256 | Async | 1,00× | 1,05× | Harness vẫn gọi hàm SHA-256 đồng bộ từ event loop. Kết quả gần mức tuần tự. |
| W3 · Gọi server cục bộ | Threads | 4,00× | 8,71× | Các thread chồng lấp thời gian chờ socket của nhiều yêu cầu. Mức 8,71× là tỷ số thời gian của hai lượt đo, nên có thể chịu ảnh hưởng của lịch chạy và chi phí kết nối khác nhau. |
| W3 · Gọi server cục bộ | Processes | 3,20× | 5,40× | Các process cũng chồng lấp thời gian chờ mạng. Kết quả cao hơn dự đoán nhưng thấp hơn threads và async trong cùng matrix. |
| W3 · Gọi server cục bộ | Async | 4,00× | 7,87× | `await` trên thao tác socket cho phép event loop xử lý yêu cầu khác trong lúc chờ. Executor giữ tới 8 yêu cầu đồng thời nên tốc độ gần 8× trong lượt đo này. |

Các lý do trong file dự đoán gốc dùng ví dụ tạo ảnh thu nhỏ, ghi nhật ký và bộ hẹn giờ. Các workload benchmark thực tế là tính tuyến đường, SHA-256 và gọi socket. Cơ chế thực thi trong bảng dựa trên code của từng workload và harness. [Dự đoán trước khi đo](predictions.yaml) · [Workload](../../lab/s2/workloads.py) · [Harness đo](../../lab/s2/measure.py)

## Scaling W1 và hệ số Amdahl

| Số process | Thời gian | Speed-up so với 1 process | Hiệu suất `S(n)/n` |
| ---: | ---: | ---: | ---: |
| 1 | 2,453 s | 1,00× | 100,0% |
| 2 | 1,511 s | 1,62× | 81,1% |
| 4 | 1,096 s | 2,24× | 56,0% |
| 8 | 1,251 s | 1,96× | 24,5% |

Khớp bình phương tối thiểu theo thời gian chuẩn hóa dùng `T(n)/T(1) = 1/n + s(1 − 1/n)` tại `n = 2, 4, 8`, thu được **`s ≈ 0,344`**. Đây là phần thời gian hiệu dụng không giảm theo số process trong mô hình. Nó gộp phần tuần tự và các chi phí chưa được tách riêng trong phép đo, như khởi động và điều phối process. Trong lần chạy này, 4 process nhanh nhất. Tăng lên 8 process làm thời gian tăng từ 1,096 s lên 1,251 s, một xu hướng mà công thức Amdahl lý tưởng với `s` cố định không mô tả được. [Kết quả scaling](../../results/s2/scale_w1_processes.json)

## Chia dữ liệu cho worker

Mỗi process dùng toàn bộ mã kiện làm khóa, tính SHA-256 rồi lấy phần dư theo số worker. Nhờ đó, cùng một kiện được gán cùng rank trong mọi process. Bốn worker nhận lần lượt **1.513, 1.485, 1.464 và 1.538 kiện**. Cả 6.000 kiện được xử lý đúng một lần, với 0 kiện trùng và 0 kiện mất. `imbalance = 1.538 / 1.500 ≈ 1,03`, dưới ngưỡng 1,25. [Kết quả shard](../../results/s2/shard.json) · [Mã chia dữ liệu](../../lab/s2/shard.py)

## So sánh autoscale theo CPU và hàng đợi

Hai lượt mô phỏng dùng seed `1095` và cold start `0,2882 s` từ lượt `infer-batch32` của S1. Cả hai xử lý 1.606 tác vụ. SLO là thời gian chờ hàng đợi tối đa 2 giây. [Cold start S1](../../results/s1.json) · [Policy CPU](../../results/s2/autoscale_cpu_sim.json) · [Policy queue](../../results/s2/autoscale_queue_sim.json) · [Mô phỏng và cách tính chi phí](../../lab/s2/sim.py)

| Chỉ số mô phỏng | CPU | Queue |
| --- | ---: | ---: |
| P95 thời gian chờ | 121 s | 1 s |
| Tỷ lệ tác vụ vượt SLO | 93,65% | 0,00% |
| Thời gian chạy worker | 203 worker-giây | 355 worker-giây |
| Tổng thời gian chờ vượt SLO | 94.657 tác vụ-giây | 0 tác vụ-giây |
| Số lần đổi số worker | 0 | 11 |
| Chi phí mô phỏng | 19.134,4 | 355,0 |

Tác vụ chủ yếu chờ I/O. Trong mô phỏng, ngay cả khi worker bận hết công suất, CPU chỉ đạt khoảng 15%. Chính sách CPU đặt mục tiêu 60% nên giữ một worker trong suốt lượt này và để hàng đợi kéo dài. Policy queue đọc backlog, tính cả worker đang khởi động vào mục tiêu và giảm dần số worker sau khi hàng đợi trống. Nó đạt tối đa 8 worker Ready. [Mã policy](../../lab/s2/policy.py) · [Timeline CPU](../../results/s2/autoscale_cpu_sim.json) · [Timeline queue](../../results/s2/autoscale_queue_sim.json)

Policy queue dùng thêm **152 worker-giây** (74,9%) và đưa p95 từ 121 s xuống 1 s. Chi phí của mô phỏng bằng `worker-giây + 0,2 × tác vụ-giây vượt SLO`. Theo công thức này, phần phạt chờ của policy CPU lớn hơn chi phí thêm worker, nên policy queue giảm tổng chi phí khoảng **98,1%** trong lượt mô phỏng này. [Mô phỏng và cách tính chi phí](../../lab/s2/sim.py) · [Kết quả xuất S2](../../results/s2.json)

