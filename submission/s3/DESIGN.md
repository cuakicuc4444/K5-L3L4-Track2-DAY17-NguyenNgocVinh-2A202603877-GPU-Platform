# LogiX-VN Parcel Vision

Dịch vụ phân loại ảnh kiện hàng bằng ResNet-18. Thiết kế mở rộng từ một camera lên 100 camera, với **4 replica gateway và 3 GPU T4 ở giờ cao điểm**. [Thông số thiết kế](design.yaml)

## 1. Ứng dụng và tải

Camera tại băng chuyền cắt vùng ảnh của kiện, lưu ảnh vào object storage và gửi một `POST /frames` chứa `camera_id`, `frame_id`, `parcel_id` và khóa ảnh. Gateway xác thực metadata, gộp yêu cầu trùng theo khóa camera và frame, ghi yêu cầu vào broker rồi trả mã theo dõi. Worker đọc hàng đợi, tải ảnh, suy luận và ghi kết quả. Bộ điều khiển trạm dùng `parcel_id` để điều hướng kiện dựa trên nhãn hoặc chuyển sang kiểm tra tay.

Giả định mỗi camera gửi tối đa **24 ảnh crop/s** trong ca bận. Một camera tương ứng 24 request/s. Một trăm camera tạo **2.400 request/s**, gấp 100 lần. Kịch bản ngày gồm 4 giờ ở mức 2.400 request/s và 20 giờ ở 240 request/s, trung bình **600 request/s**. 24 ảnh/s là trần khung hình gửi trong một giây, có thể có nhiều ảnh của cùng một kiện. Giờ cao điểm giả định dựa trên hai đợt hàng dồn theo ca. Cần đối chiếu với log camera trước khi mua công suất.

**SLO p95 ≤ 250 ms** từ khi gateway nhận yêu cầu sau khi ảnh đã upload đến khi kết quả phân loại có thể đọc. Ngân sách kiểm thử là 50 ms cho gateway, 100 ms chờ queue và 100 ms cho tải ảnh, chuẩn bị batch, suy luận và ghi kết quả. Đo p95 trực tiếp trên trace đầu-cuối. Theo dõi tỷ lệ từ chối hoặc chuyển luồng kiểm tra tay riêng để phát hiện suy giảm trong đợt quá tải.

## 2. Nút thắt và bằng chứng

- **Nhận ảnh và xếp hàng chủ yếu chờ I/O.** Gateway làm việc với metadata và đợi broker xác nhận. W3 của S2 cũng là I/O và đạt **7,87×** với async ở 8 worker. Đây là lý do chọn gateway async và đo số request đang xử lý. Mức 1.000 request/s mỗi pod là giả định sizing, cần load test với broker thật. [Kết quả S2](../../results/s2.json) · [Phân tích W3](../s2/FINDINGS.md)
- **Suy luận chủ yếu cần GPU.** S1 đo **1.975,05 ảnh/s**, **p95 5,44 ms/batch** với batch 32 trên Tesla T4. Sizing dùng **1.480 ảnh/s/GPU**, khoảng 75% số đo, để dự phòng ảnh đến không đều, tải ảnh, tiền xử lý và batch chưa đầy. Phần tải ảnh thuộc I/O, còn decode và resize thuộc CPU. Worker dành 4 vCPU để thực hiện chúng. Cần đo riêng ba khoảng khi chạy thử dịch vụ. [Kết quả S1](../../results/s1.json) · [Benchmark batch 32](../../results/s1/bench_infer-batch32.json)
- **Hàng đợi phản ánh áp lực mà CPU có thể bỏ sót.** Cùng seed và cold start, policy queue trong S2 cho p95 chờ **1 s** so với **121 s** của policy CPU. Mô phỏng dùng tác vụ khác và độ phân giải theo giây. Kết quả này hỗ trợ chọn tín hiệu scale cho S3. SLO 250 ms của S3 cần phép đo riêng. [Kết quả S2](../../results/s2.json)

## 3. Sizing và lượng việc phát sinh trong cold start

Mỗi ảnh hợp lệ đi qua cả hai tầng, nên `load_share = 1` cho cả hai. Công thức sizing là `ceil(λ × share / (X × ρ))`. `W` trong định luật Little dùng **thời gian trung bình giả định** tại từng tầng và `L = λ × share × W`.

| Tầng | `X` mỗi replica | `ρ` | Công suất mục tiêu mỗi replica | Replica min / peak | `W` trung bình | `L` ở peak |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Gateway | 1.000 request/s | 0,64 | 640 request/s | 2 / `ceil(2400/640) = 4` | 25 ms | 60 request |
| GPU worker và hàng đợi suy luận | 1.480 ảnh/s | 0,70 | 1.036 ảnh/s | 2 / `ceil(2400/1036) = 3` | 75 ms | 180 ảnh |

Tính `λ × T_cold` cho một đợt đến tải đỉnh. Lấy mức công suất mục tiêu của các replica đang Ready để ước lượng lượng việc phát sinh còn dư nếu hai replica sẵn có đang xử lý song song.

| Tầng | Cold start giả định trên node sẵn có | Lượt đến trong cold start | Lượng việc dư với 2 replica Ready |
| --- | ---: | ---: | ---: |
| Gateway | 3 s | `2400 × 3 = 7.200` request | `(2400 − 2 × 640) × 3 = 3.360` request |
| GPU worker | 12 s | `2400 × 12 = 28.800` ảnh | `(2400 − 2 × 1036) × 12 = 3.936` ảnh |

Cold start mô hình đo ở S1 là **0,2882 s**, tương ứng khoảng **692 ảnh đến** ở tải đỉnh. Giả định 12 giây của GPU worker bao gồm khởi động tiến trình, tải mô hình vào GPU, warm-up và probe. Thời gian HPA phát hiện đợt tăng tải và thời gian cấp node mới cần được đo thêm. Headroom ở bảng dùng để lập kế hoạch công suất và bảo vệ hàng đợi. Với SLO 250 ms, cần tăng trước lên 4 gateway và 3 GPU theo lịch ca, rồi hạ về min sau giờ cao điểm. Các đợt đến đột ngột dùng backpressure và luồng kiểm tra tay. [Cold start S1](../../results/s1.json)

## 4. Kiến trúc và autoscale

```mermaid
flowchart LR
  Camera["Camera tại trạm"] -->|"Upload ảnh crop"| Store["Object storage"]
  Camera -->|"POST metadata và khóa ảnh"| API["Gateway Deployment"]
  API -->|"Xác nhận đã ghi yêu cầu"| Camera
  API --> Q["Broker: parcel-inference"]
  Q --> GPU["GPU worker Deployment"]
  Store -->|"Tải ảnh theo khóa"| GPU
  GPU --> Result["Kết quả và sự kiện phân loại"]
  Result --> Sorter["Bộ điều khiển băng chuyền"]
  API -. "Concurrency mỗi pod" .-> ApiScale["Gateway HPA"]
  Q -. "Số ảnh chờ" .-> GpuScale["GPU HPA"]
  API -. "Tốc độ ảnh được nhận" .-> GpuScale
```

- **Gateway Deployment** xử lý bất đồng bộ, xác thực khóa ảnh và trả mã theo dõi sau khi broker xác nhận. HPA theo `parcel_gateway_inflight_requests`, mục tiêu trung bình **16 request/pod** (`640 × 0,025`), dải 2–8 replica.
- **GPU worker Deployment** kéo ảnh từ broker khi Ready. Worker gom tối đa **32 ảnh hoặc 15 ms**, rồi trả kết quả và ACK. HPA lấy khuyến nghị cao hơn từ hai metric global `parcel_gpu_ready_messages` và `parcel_gpu_admitted_requests_per_second`, với mục tiêu **80 ảnh chờ/pod** và **1.036 request/s/pod**. 80 ảnh tương đương khoảng 77 ms phục vụ một backlog ở công suất mục tiêu. Dải là 2–6 replica, cửa sổ ổn định khi giảm là 120 giây. Adapter phải xuất giá trị toàn queue cho hai metric và giá trị riêng từng pod cho gateway. [Cấu hình HPA](manifests/autoscaling.yaml) · [Cách Kubernetes tính HPA với nhiều metric](https://kubernetes.io/docs/concepts/workloads/autoscaling/horizontal-pod-autoscale/)
- **Lịch ca và tải bất thường.** Tăng trước `minReplicas` theo ca qua hệ thống vận hành và cấp node GPU đủ sớm để các pod qua readiness trước khi nhận tải. Khi tới 3 lần tải đỉnh, 8 gateway chỉ đạt khoảng 5.120 request/s ở mức sử dụng mục tiêu, còn 6 GPU đạt khoảng 6.216 ảnh/s. Gateway giới hạn request, ưu tiên ảnh đầu của mỗi kiện và yêu cầu camera giảm ảnh lặp. Theo dõi tuổi ảnh lâu nhất để chuyển các kiện hết hạn sang xử lý tay.

## 5. GPU và quota

Chọn Tesla T4 để dùng cùng loại GPU với benchmark. Mỗi GPU worker yêu cầu **một GPU riêng**. Baseline là 2 GPU, sizing peak là 3 và trần autoscale là 6. Dedicated GPU giữ tài nguyên suy luận ổn định khi xét SLO. Cấu hình node pool dùng NVIDIA device plugin và gắn nhãn `workload.logix.vn/accelerator=t4`. Worker ưu tiên phân bố giữa các node để giảm tác động khi một node hỏng. [Benchmark T4](../../results/s1.json) · [Lập lịch GPU trên Kubernetes](https://kubernetes.io/docs/tasks/manage-gpus/scheduling-gpus/)

Namespace `parcel-vision` dành cho nhóm vận hành trạm và có ResourceQuota tối đa 6 GPU. Tầng serving dùng HPA và quota của namespace. Nếu sau này thêm nhóm train, cấp pool GPU riêng cho batch và giới hạn lượng job được nhận qua Kueue; cách đó giữ nguyên công suất đã tính cho serving. [Manifest quota](manifests/namespace.yaml) · [ResourceQuota trên Kubernetes](https://kubernetes.io/docs/concepts/policy/resource-quotas/)

## 6. Manifest và điều kiện Ready

| File | Tài nguyên |
| --- | --- |
| [namespace.yaml](manifests/namespace.yaml) | Namespace và quota 6 GPU. |
| [gateway.yaml](manifests/gateway.yaml) | Deployment gateway và Service nội bộ cho ingress. |
| [gpu-worker.yaml](manifests/gpu-worker.yaml) | Deployment worker với `nvidia.com/gpu: 1`, startup probe, readiness probe và Service kiểm tra sức khỏe. |
| [autoscaling.yaml](manifests/autoscaling.yaml) | Hai HPA `autoscaling/v2`. |

Worker thực hiện kiểm tra trọng số, tải model lên GPU và chạy một batch warm-up trước khi `/startupz` và `/readyz` trả HTTP 200. Worker bắt đầu lấy việc từ broker sau cùng điều kiện nội bộ này. Khi nhận SIGTERM, worker dừng lấy ảnh mới và xử lý xong hoặc trả lại ảnh đang xử lý trước khi hết thời hạn 30 giây. Rollout worker thay lần lượt từng pod và được đặt ngoài giờ cao điểm để tránh giảm năng lực đang phục vụ. [Probe Kubernetes](https://kubernetes.io/docs/concepts/configuration/liveness-readiness-startup-probes/)

Đây là các manifest thiết kế. Để triển khai cần build hai image theo hợp đồng trên, thay địa chỉ registry ví dụ bằng image đã phát hành, cấp Secret `parcel-broker`, quyền đọc bucket, ingress, broker và adapter custom/external metrics. Sizing gateway, độ trễ đầu-cuối và thời gian pod Ready cần được xác nhận bằng load test trên cluster có các thành phần đó.

## 7. Phát hiện lỗi và phản ứng

| Tình huống | Phát hiện | Phản ứng |
| --- | --- | --- |
| Một đợt dồn kiện làm backlog tăng | Tuổi ảnh lâu nhất trong queue vượt 100 ms, theo dõi số ảnh chờ và pod Ready | Scale theo backlog. Nếu ảnh cũ nhất vượt 180 ms, giảm ảnh lặp và cho kiện thiếu kết quả đúng hạn sang kiểm tra tay. |
| Camera mờ hoặc vùng crop bị lệch | Tỷ lệ crop lỗi hoặc dự đoán dưới ngưỡng tin cậy vượt 5% trong 5 phút theo camera | Cô lập camera, hiệu chỉnh crop, định tuyến kiện từ camera đó sang kiểm tra tay đến khi chỉ số phục hồi. |
| Camera gửi lại frame hoặc broker phát lại | Có sự kiện trùng `camera_id/frame_id`, hoặc một mã kiện có nhiều lệnh điều hướng | Ghi kết quả theo khóa duy nhất, phát lệnh điều hướng theo khóa duy nhất của kiện và ACK sau khi ghi bền vững. |
| Worker mới tải nhầm trọng số hoặc bảng nhãn | Kiểm tra checksum, bộ ảnh smoke test hoặc `/readyz` thất bại | Worker chưa lấy việc. Dừng rollout và quay về image digest đã qua kiểm tra. |

## 8. Chi phí GPU và phương án rẻ hơn

Mức tham chiếu là **0,35 USD/GPU-giờ** cho Tesla T4 on-demand trên Compute Engine. Ước lượng chỉ tính GPU, giả định số GPU tính phí bằng số GPU được cấp trong từng khoảng. VM, lưu trữ, broker, mạng và thời gian node tồn tại ngoài các khoảng tính bên dưới cần cộng riêng khi dự trù hóa đơn. [Bảng giá GPU Google Cloud](https://cloud.google.com/products/compute/gpus-pricing?hl=en)

| Kịch bản | GPU-giờ/ngày | Chi phí GPU/ngày |
| --- | ---: | ---: |
| Giữ mức tối thiểu 2 GPU suốt ngày | `2 × 24 = 48` | 16,80 USD |
| Giữ mức peak 3 GPU suốt ngày | `3 × 24 = 72` | 25,20 USD |
| Ngày dự kiến, 20 giờ min và 4 giờ peak | `20 × 2 + 4 × 3 = 52` | 18,20 USD |

Một ngày dự kiến nhận `600 × 86400 = 51.840.000` request. Chi phí GPU là `18,20 × 1000 / 51.840.000 ≈ 0,00035108 USD/1.000 request` với điều kiện xử lý được tải dự kiến. Hạ min ngoài giờ cao điểm xuống **1 GPU** sẽ dùng **32 GPU-giờ/ngày**, tương đương **11,20 USD/ngày**, tiết kiệm khoảng **38,5%**. Một GPU đủ cho 240 request/s ngoài giờ, nhưng lỗi của pod hoặc node duy nhất sẽ buộc trạm chuyển sang kiểm tra tay trong lúc khôi phục. Giữ min 2 nếu chi phí gián đoạn cao hơn khoản tiết kiệm **7 USD/ngày**.
