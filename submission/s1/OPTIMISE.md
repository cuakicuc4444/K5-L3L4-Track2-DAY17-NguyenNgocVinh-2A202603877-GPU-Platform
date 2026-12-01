# Đo và tối ưu pipeline ResNet-18

Các lượt benchmark chạy trên Tesla T4 và train một epoch trên 10.000 ảnh với batch train 16. `baseline` và `change-me` dùng cùng cấu hình và cùng hash `39106c29a962b173`. Ba lượt thử thay đổi mỗi lượt một yếu tố so với baseline. [Baseline](../../results/s1/bench_baseline.json) · [Lượt đo lặp `change-me`](../../results/s1/bench_change-me.json)

## Profile baseline trước khi thay đổi

| Khoảng đo mỗi bước train | Trung vị | Tỷ lệ trên tổng hai khoảng |
| --- | ---: | ---: |
| Chờ DataLoader trả batch | 9,73 ms | 28,5% |
| Chuyển batch sang GPU và thực hiện bước train | 24,41 ms | 71,5% |

Khoảng lớn nhất là **chuyển dữ liệu và tính toán trên GPU**. Profiler summary gộp hai việc này nên chưa cho biết phần nào trong đó chiếm nhiều hơn. Khoảng chờ batch cũng đáng kể. Với `NUM_WORKERS = 0`, DataLoader chuẩn bị ảnh trong tiến trình chính, gồm resize bằng PIL và chuẩn hóa từng ảnh. Đây là cơ sở để thử tách khâu chuẩn bị batch sang worker rồi đo lại. [Profile baseline](../../results/s1/profile_baseline_summary.json) · [Cách đo profile](../../lab/s1/bench.py) · [Pipeline được đo](../../lab/s1/pipeline.py)

## Đối chiếu các lượt đo

| Tag | Thay đổi so với baseline | Train ảnh/s | Loss cuối | Inference ảnh/s | Speed-up inference | p95 ms/batch | Cold start s | Khớp FP32 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `baseline` | Batch suy luận 16, 0 worker, FP32 | 738,06 | 1,8433 | 1.715,03 | 1,00× | 4,558 | 0,2057 | 100% |
| `change-me` | Đo lặp cùng pipeline | 796,37 | 1,9269 | 1.713,87 | 1,00× | 4,131 | 0,2028 | 100% |
| `loader-workers2` | `NUM_WORKERS` từ 0 lên 2 | 774,71 | 1,8986 | 1.094,45 | 0,64× | 12,558 | 0,3098 | 100% |
| `infer-batch32` | `INFER_BATCH` từ 16 lên 32 | 745,41 | 1,8548 | 1.975,05 | 1,15× | 5,440 | 0,2882 | 100% |
| `infer-amp-fp16` | Dùng autocast FP16 khi inference | 829,40 | 1,8925 | 1.401,18 | 0,82× | 6,503 | 0,2911 | 100% |

Speed-up bằng throughput inference của lượt thử chia cho 1.715,03 ảnh/s của baseline. Năm lượt đều chạy hợp lệ trên GPU, đạt ngưỡng 98% về độ khớp và nằm trong biên loss cuối +15% của bộ tự chấm. Fingerprint của các lượt thử cho thấy chúng chạy trên phiên Colab khác baseline, dù cùng loại GPU và số CPU. Vì vậy, các tỷ lệ trong bảng là so sánh giữa các lượt đã lưu. Dao động giữa các phiên có thể đóng góp vào chênh lệch. [Cách đo inference](../../lab/s1/bench.py) · [Điều kiện chấm S1](../../grader/evaluate.py)

## Diễn giải từng thay đổi

**Hai DataLoader worker.** Điểm xuất phát là 9,73 ms chờ batch trong profile baseline. Sau khi đổi `NUM_WORKERS` lên 2, profile train ghi 1,38 ms chờ batch và 21,58 ms cho chuyển dữ liệu cộng tính toán. Thời gian chờ batch giảm trong số đo train, còn throughput inference giảm 36,2% và p95 tăng từ 4,558 lên 12,558 ms/batch. Đây là thay đổi không giúp đạt mục tiêu inference. Chi phí điều phối worker trên runtime có 2 CPU logic là một giả thuyết. P95 cũng tăng ở phần tính batch trên GPU, nên số đo hiện có chưa tách được ảnh hưởng của DataLoader khỏi dao động giữa các phiên. [Benchmark workers2](../../results/s1/bench_loader-workers2.json) · [Profile workers2](../../results/s1/profile_loader-workers2_summary.json)

**Batch inference 32.** Tăng số ảnh mỗi batch để chia chi phí cố định của một lượt gọi mô hình cho nhiều ảnh hơn. Throughput tăng 15,2%, còn p95 trên mỗi batch tăng 19,4%. Đánh đổi này phù hợp với mục tiêu xử lý nhiều ảnh mỗi giây. Dịch vụ thực tế cần tính thêm thời gian chờ gom batch khi đặt SLO cho từng request. [Benchmark batch 32](../../results/s1/bench_infer-batch32.json)

**FP16 cho inference.** Thử giảm chi phí tính toán của bước inference bằng autocast, với batch 16 và 0 worker như baseline. Độ khớp vẫn đạt 100%. Throughput giảm 18,3% và p95 tăng 42,7%. Chi phí chuyển kiểu quanh các phép tính có thể góp phần ở batch nhỏ. Cần profile riêng inference hoặc đo lặp trong cùng phiên để kiểm tra giả thuyết này. Mức tăng ảnh/s của train không thể quy cho autocast vì thay đổi nằm ở hàm inference. [Benchmark FP16](../../results/s1/bench_infer-amp-fp16.json)

## Lượt chọn theo throughput

`infer-batch32` có throughput inference cao nhất trong các lượt hợp lệ, **1.975,05 ảnh/s**, với **p95 5,440 ms/batch** và **cold start 0,2882 s**. Cold start của benchmark đo từ lúc tạo mô hình và nạp state đã đọc đến hết batch đầu. Bản xuất S1 chọn tag này để ưu tiên throughput với mức p95 theo batch đã đo. Hai policy S2 dùng cold start từ cùng bản xuất. [Benchmark batch 32](../../results/s1/bench_infer-batch32.json) · [Bản xuất S1](../../results/s1.json) · [Bản xuất S2](../../results/s2.json) · [Cách đo cold start](../../lab/s1/bench.py)
