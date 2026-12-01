# Báo cáo cá nhân · Lab 17

> Đổi tên file theo `MSSV_HoTen.md`, điền thông tin thật và thay các đoạn hướng dẫn bên dưới bằng phần trình bày của bạn. Không dùng AI viết báo cáo thay mình. Các link có sẵn trỏ đến nơi bạn sẽ tạo bằng chứng; kiểm tra lại trước khi nộp.

## 1. Thông tin học viên

- Họ và tên: Nguyễn Ngọc Vinh
- MSSV: 2A202603877
- Lớp: L3B
- Email:26ai.vinhnn2@vinuni.edu.vn
- Link repo bài nộp:https://github.com/cuakicuc4444/K5-L3L4-Track2-DAY17-NguyenNgocVinh-2A202603877-GPU-Platform
- Ngày học Day17 theo lịch lớp: 01/12/2026
- Môi trường S1 và laptop S2: S1 chạy trên Google Colab với GPU Tesla T4, Python 3.13.16, PyTorch 2.14.1+cu130 và CUDA 13.0. S2 chạy trên laptop Windows 11, Python 3.14.10, với 8 worker trong matrix. [Môi trường S1](../../results/env.json) · [Môi trường S2](../../results/local.json)
- Nguồn S1: là số đo mình chạy trên GPU thật ở Colab. Mình chọn lượt `infer-batch32` vì có throughput inference cao nhất trong các lượt hợp lệ, đạt khoảng 1.975 ảnh/giây và khớp 100% với tham chiếu FP32. [Kết quả S1](../../results/s1.json)

## 2. Tóm tắt cách làm

Mình đo pipeline ResNet-18 trên Tesla T4 từ baseline và profile đến ba thử nghiệm thay đổi từng yếu tố, rồi chọn batch inference 32 theo thông lượng. Trên laptop, mình ghi dự đoán trước khi so sánh threads, processes và async, đo scaling W1, thử chia kiện và chạy hai policy autoscale trên cùng trace. Cuối cùng, mình dùng kết quả S1 và S2 để tính công suất và chọn tín hiệu autoscale cho dịch vụ phân loại ảnh kiện hàng LogiX-VN.

Đã có đầy đủ sản phẩm cho CP1–CP5. S1 là benchmark trên GPU thật với dữ liệu bài lab. S2 đo các workload và sử dụng mô phỏng cho autoscale. S3 dùng các phép đo này làm đầu vào thiết kế, cùng các giả định về tải và tài nguyên cần kiểm chứng trên hệ thống phục vụ ảnh kiện hàng thực tế. [Checkpoints](../../CHECKPOINTS.md) · [Thiết kế S3](../../submission/s3/DESIGN.md)

## 3. Kết quả và bằng chứng

### S1 — GPU

Profile baseline có trung vị **9,73 ms chờ batch** và **24,41 ms chuyển dữ liệu cộng tính toán** trên mỗi bước train. Phép đo gộp hai công đoạn sau nên chỉ xác định được phần lớn thời gian nằm trong khoảng đó. [Thông tin stack](../../submission/s1/STACK.md) · [Profile baseline](../../results/s1/profile_baseline_summary.json)

| Tag | Thay đổi | Inference ảnh/s | p95 ms/batch |
| --- | --- | ---: | ---: |
| [`baseline`](../../results/s1/bench_baseline.json) | Batch 16, 0 worker, FP32 | 1.715,03 | 4,558 |
| [`loader-workers2`](../../results/s1/bench_loader-workers2.json) | Tăng DataLoader lên 2 worker | 1.094,45 | 12,558 |
| [`infer-batch32`](../../results/s1/bench_infer-batch32.json) | Tăng riêng batch inference lên 32 | 1.975,05 | 5,440 |
| [`infer-amp-fp16`](../../results/s1/bench_infer-amp-fp16.json) | Dùng autocast FP16 cho inference | 1.401,18 | 6,503 |

Ba lượt thử đều khớp 100% với dự đoán FP32 trên cùng trọng số trong phép kiểm của bench. Lượt 2 worker giảm thời gian chờ batch trong profile train xuống 1,38 ms, đồng thời thông lượng inference giảm trong lượt đo. Mình chọn `infer-batch32` vì thông lượng cao nhất. Bản xuất ghi cold start **0,2882 s**, được dùng lại trong S2 và S3. Baseline và các lượt thử chạy trên các phiên Colab khác nhau nên mức tăng **1,15×** là tỷ số giữa các lượt đã lưu và có thể chịu ảnh hưởng của dao động môi trường. [Profile 2 worker](../../results/s1/profile_loader-workers2_summary.json) · [Phân tích tối ưu](../../submission/s1/OPTIMISE.md) · [Bản xuất S1](../../results/s1.json)

### S2 — Cụm worker

- Dự đoán được lưu ở commit `ed87bb1` trước matrix. Chương trình demo chạy được với `spawn` trên Windows, và matrix cuối chạy đủ **12/12 ô** với 8 worker. So với tuần tự, W1 nhanh nhất bằng processes (**1,77×**), W2 nhanh nhất bằng threads (**5,28×**) và W3 đạt **8,71×** với threads, **7,87×** với async. [Dự đoán](../../submission/s2/predictions.yaml) · [Demo spawn](../../lab/s2/demo_spawn.py) · [Các executor](../../lab/s2/executors.py) · [Matrix](../../results/s2/matrix.json)
- Trong phép đo riêng cho W1, 4 process nhanh nhất, đạt **2,24×** so với 1 process. Khớp thời gian chuẩn hóa theo Amdahl cho **`s ≈ 0,344`**, gộp phần tuần tự và chi phí điều phối chưa tách riêng. Chia bằng toàn bộ mã kiện và SHA-256 cho đúng **6.000/6.000 kiện**, với 0 trùng, 0 mất và imbalance **1,03×**. [Đường scaling](../../results/s2/scale_w1_processes.json) · [Kết quả chia kiện](../../results/s2/shard.json)
- Với cùng seed `1095` và cold start `0,2882 s`, queue giảm p95 chờ từ **121 s xuống 1 s**. Lượt queue dùng **355 worker-giây** so với **203** của CPU. Do không có tác vụ vượt SLO 2 giây trong lượt queue, chi phí mô phỏng sau khi tính phạt chờ giảm từ **19.134,4 xuống 355,0**. [Mô phỏng CPU](../../results/s2/autoscale_cpu_sim.json) · [Mô phỏng queue](../../results/s2/autoscale_queue_sim.json) · [Phân tích S2](../../submission/s2/FINDINGS.md) · [Bản xuất S2](../../results/s2.json)

### S3 — Thiết kế scale

LogiX-VN Parcel Vision mở rộng từ 1 lên 100 camera, với tải đỉnh giả định **2.400 ảnh/s** và SLO p95 đầu-cuối **250 ms**. Gateway nhận yêu cầu, đưa khóa ảnh vào broker, rồi GPU worker tải ảnh và suy luận. Sizing đỉnh là **4 gateway và 3 Tesla T4**. Thiết kế dùng số lượng ảnh chờ và tốc độ ảnh đến để scale GPU, đồng thời tăng trước công suất theo lịch cao điểm. Tám mục trong `DESIGN.md` trình bày tải, nút thắt, sizing, kiến trúc, GPU, manifest, tình huống lỗi và chi phí. [Thông số thiết kế](../../submission/s3/design.yaml) · [Tám mục thiết kế](../../submission/s3/DESIGN.md)

Bốn manifest gồm [namespace và quota GPU](../../submission/s3/manifests/namespace.yaml), [gateway](../../submission/s3/manifests/gateway.yaml), [GPU worker và readiness probe](../../submission/s3/manifests/gpu-worker.yaml), và [hai HPA](../../submission/s3/manifests/autoscaling.yaml).

## 4. Quyết định kỹ thuật

- **Batch 32 cho suy luận.** Thông lượng cao hơn baseline khoảng 15%, với p95 mỗi batch tăng từ 4,56 lên 5,44 ms. Vì hệ thống phân loại theo dòng ảnh, mình dùng batch 32 làm giới hạn trên và đặt 15 ms làm ngưỡng chờ gom batch trong thiết kế. SLO đầu-cuối bao gồm chờ gom batch và cần đo riêng. [Kết quả tối ưu S1](../../submission/s1/OPTIMISE.md) · [Cấu hình GPU worker](../../submission/s3/manifests/gpu-worker.yaml)
- **Dùng hàng đợi làm tín hiệu scale GPU.** Trong mô phỏng S2, CPU của worker bận chỉ khoảng 15%, thấp hơn mục tiêu 60% của policy CPU. Độ dài hàng đợi cho thấy tác vụ đang tích lũy sớm hơn. Vì pod và node mới cần thời gian để sẵn sàng, thiết kế còn tăng trước replica theo lịch ca cho tải dự đoán được. [Phân tích autoscale](../../submission/s2/FINDINGS.md) · [Kiến trúc và cold start](../../submission/s3/DESIGN.md)
- **Số để giải thích khi vấn đáp là 3 GPU ở peak.** Một request tương ứng một ảnh. Từ 1.975,05 ảnh/s đo trên một T4, thiết kế lấy 1.480 ảnh/s làm công suất sizing mỗi GPU trước hệ số sử dụng. Với mục tiêu sử dụng 70%, mỗi replica phục vụ 1.036 ảnh/s theo kế hoạch. Tải 2.400 ảnh/s cần `ceil(2400 / 1036) = 3` replica, mỗi replica một GPU. Nếu tải đỉnh tăng lên 3.600 ảnh/s với cùng giả định, cần `ceil(3600 / 1036) = 4` GPU. [Đầu vào benchmark](../../results/s1.json) · [Phép tính sizing](../../submission/s3/DESIGN.md#3-sizing-và-lượng-việc-phát-sinh-trong-cold-start)

## 5. Khó khăn và cách xử lý

- **Colab không thấy GPU ở một phiên chạy.** Bench và profile dừng ở bước kiểm tra thiết bị. Mình chọn lại runtime T4, chạy setup và xác nhận PyTorch nhận GPU trước khi đo lại. Ô export tải file tổng hợp, nên mình đóng gói thêm benchmark gốc và profile summary dưới `results/s1/` để chuyển về laptop. [Môi trường Colab](../../results/env.json) · [Profile baseline](../../results/s1/profile_baseline_summary.json)
- **Trùng tag khi đổi batch.** Một lượt trên Colab vẫn mang tag `loader-workers2` sau khi cấu hình đã chuyển sang batch 32 và 0 worker. Đối chiếu `config` và `pipeline_sha` cho thấy nó trùng cấu hình với lượt gắn tag `baseline` ở phiên đó. Mình giữ hai file gốc đã tải về laptop và đo lại batch 32 với tag `infer-batch32`. [Baseline gốc](../../results/s1/bench_baseline.json) · [Lượt 2 worker](../../results/s1/bench_loader-workers2.json) · [Lượt batch 32](../../results/s1/bench_infer-batch32.json)
- **`spawn`, pickle và async trên Windows.** Import lại module đã khiến tiến trình con tự tạo pool. Matrix còn báo `PicklingError` do gửi lambda cục bộ và `NotImplementedError` ở async. Đặt điểm tạo pool dưới `__main__`, gửi hàm cùng tham số và giới hạn coroutine bằng semaphore. Lượt matrix cuối xác nhận đủ 12 ô. [Demo spawn](../../lab/s2/demo_spawn.py) · [Các executor](../../lab/s2/executors.py) · [Matrix sau khi sửa](../../results/s2/matrix.json)
- **Hàng đợi chưa có policy và kết quả cũ dùng cold start khác.** Lượt đầu dừng tại `NotImplementedError` trong `policy_queue`. Sau khi thêm logic theo backlog và khoảng chờ giảm worker, mình chạy lại cả hai policy sau khi chọn batch 32, rồi export S2. [Policy queue](../../lab/s2/policy.py) · [Bản xuất S1](../../results/s1.json) · [Bản xuất S2](../../results/s2.json)

## 6. Tự đánh giá

| Checkpoint | Kết quả đã kiểm |
| --- | --- |
| CP1 · Môi trường | PyTorch nhận T4 trên Colab. Laptop vượt qua kiểm tra `spawn` và I/O cục bộ. [S1](../../results/env.json) · [S2](../../results/local.json) |
| CP2 · GPU | Có baseline, profile, ba lượt thay đổi hợp lệ và bản xuất. Tốc độ inference **1,15×** còn dưới mục tiêu thử nghiệm **3,0×** cho T4. Mục tốc độ train đạt một phần theo script. [Phân tích S1](../../submission/s1/OPTIMISE.md) |
| CP3 · Chạy song song | Có commit dự đoán trước matrix, 12/12 ô và scaling W1 cho 1, 2, 4, 8 process. [Phân tích S2](../../submission/s2/FINDINGS.md) |
| CP4 · Shard và autoscale | 6.000 kiện được xử lý đúng một lần, imbalance 1,03×. Policy queue đạt đủ điểm script ở các seed công khai. [Bản xuất S2](../../results/s2.json) |
| CP5 · Thiết kế | `s3 check` đạt **19/19**. Tải, thời gian pod Ready và SLO đầu-cuối là các giả định thiết kế cần load test khi triển khai. [Thiết kế S3](../../submission/s3/DESIGN.md) |

`python -X utf8 run.py status` ghi **14/14** mốc. `python -X utf8 run.py grade` ước tính **60/67 điểm script** bằng dữ liệu và seed công khai. Ngưỡng speed-up GPU trong bộ tự chấm chưa được hiệu chuẩn cho chấm chính thức. Phần chấm của TA, vấn đáp và kết quả trên seed ẩn chưa có. [Rubric](../../RUBRIC.md)

Commit `ed87bb1` lưu dự đoán S2 trước khi đo. Các commit S1 được bổ sung sau khi đo để lưu bằng chứng. Thời điểm đo gốc nằm trong từng file benchmark. Hash pipeline khớp với lượt tương ứng tại các commit `4a7a5b7` (baseline), `f11b0e4` (2 worker), `2cdba9b` (batch 32) và `bb78689` (FP16). File đo 2 worker được lưu ở commit `3bb4826` và phiên bản code đúng được bổ sung ở `f11b0e4`. Commit `9b5568a` chốt lại pipeline batch 32 khớp với bản xuất S1. [Benchmark 2 worker](../../results/s1/bench_loader-workers2.json) · [Bản xuất S1](../../results/s1.json)

Mình dùng **OpenAI Codex** để giải thích lỗi, hỗ trợ sửa code S2, đọc và đối chiếu số liệu, soạn báo cáo, thiết kế S3 và manifest. Mình trực tiếp chạy benchmark và profile trên Colab, chạy các lệnh S2 trên laptop và kiểm tra kết quả export. Số liệu trích trong báo cáo lấy từ các file JSON do lệnh của lab ghi. [Kết quả S1](../../results/s1.json) · [Kết quả S2](../../results/s2.json)

## 7. Tài liệu tham khảo

- Repo Lab 17 cung cấp pipeline ban đầu, benchmark, workload, mô phỏng và bộ kiểm tra S3. [Repo đề bài](https://github.com/VinUni-AI20k/K5-L3L4-Track2-Day17-GPU-Platform) · [README của bài lab](../../README.md)
- CIFAR-10 dùng làm dữ liệu kiểm thử pipeline S1, tải qua `torchvision`. [Tài liệu của tác giả CIFAR-10](https://cave.cs.toronto.edu/kriz/cifar.html) · [Script chuẩn bị dữ liệu](../../lab/s1/prepare_data.py)
- Tài liệu NVIDIA dùng để kiểm tra compute capability của T4 và điều kiện tương thích driver, CUDA runtime, kernel. [CUDA GPU Compute Capability](https://developer.nvidia.com/cuda/gpus) · [CUDA Compatibility](https://docs.nvidia.com/deploy/cuda-compatibility/latest/index.html) · [CUDA Runtime API](https://docs.nvidia.com/cuda/cuda-runtime-api/cuda_runtime_api/group__CUDART__TYPES.html)
- Tài liệu Kubernetes dùng để chọn HPA theo nhiều metric, quota GPU và probe kiểm tra model sẵn sàng. [Horizontal Pod Autoscaling](https://kubernetes.io/docs/concepts/workloads/autoscaling/horizontal-pod-autoscale/) · [Resource Quotas](https://kubernetes.io/docs/concepts/policy/resource-quotas/) · [Startup và readiness probe](https://kubernetes.io/docs/concepts/configuration/liveness-readiness-startup-probes/)
- Giá tham chiếu cho phép tính GPU-giờ lấy từ bảng giá Tesla T4 của Compute Engine. [Bảng giá GPU Google Cloud](https://cloud.google.com/products/compute/gpus-pricing?hl=en)
