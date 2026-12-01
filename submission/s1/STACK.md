# Stack GPU của S1

S1 chạy ResNet-18 trên Google Colab. PyTorch nhận và sử dụng Tesla T4 qua thiết bị `cuda` ở cả hai lượt benchmark. [Môi trường Colab](../../results/env.json) · [Benchmark baseline](../../results/s1/bench_baseline.json) · [Benchmark lượt lặp](../../results/s1/bench_change-me.json)

```text
Tesla T4 (sm_75) → NVIDIA driver → CUDA runtime và cuDNN → PyTorch → ResNet-18
```

| Tầng | Thông tin ghi nhận |
| --- | --- |
| Hệ điều hành và Python | Linux `6.6.159+`, Python `3.13.16` |
| GPU | NVIDIA Tesla T4, `15360 MiB` VRAM, compute capability 7.5 (`sm_75`) |
| NVIDIA driver | `580.82.07` |
| CUDA do driver báo hỗ trợ | `13.0` theo `nvidia-smi` |
| CUDA dùng để build PyTorch | `13.0` theo trường `torch_cuda` |
| cuDNN | Mã phiên bản `92800` theo trường `cudnn` |
| PyTorch | `2.14.1+cu130`, `cuda_available = true` |

`nvidia-smi` báo phiên bản CUDA tối đa mà driver hỗ trợ. `torch_cuda` ghi phiên bản CUDA dùng để build bản PyTorch được cài trong Colab. Hai giá trị đều là `13.0` trong phiên đo này. [Môi trường Colab](../../results/env.json) · [Tài liệu driver NVIDIA](https://docs.nvidia.com/datacenter/tesla/drivers/latest/cuda-toolkit-driver-and-architecture-matrix.html)

## Tương thích giữa CUDA runtime và driver

Nếu wheel PyTorch cần một CUDA runtime mà driver cài trên máy không hỗ trợ, quá trình khởi tạo GPU có thể báo `cudaErrorInsufficientDriver` (35). Lỗi xuất hiện ở giao tiếp giữa CUDA runtime và NVIDIA driver. Một số bản khác nhau trong cùng dòng CUDA lớn vẫn tương thích nếu driver đạt mức tối thiểu và ứng dụng chỉ dùng các tính năng được hỗ trợ. [Mã lỗi CUDA](https://docs.nvidia.com/cuda/cuda-runtime-api/cuda_runtime_api/group__CUDART__TYPES.html) · [Tương thích giữa các bản CUDA](https://docs.nvidia.com/deploy/cuda-compatibility/latest/minor-version-compatibility.html)

## Image chỉ build cho `sm_90` trên Tesla T4

Kernel CUDA chỉ được biên dịch thành mã nhị phân `sm_90` không chạy được trên T4 `sm_75`. Khi ứng dụng gọi kernel, CUDA có thể báo `cudaErrorNoKernelImageForDevice` (209). Để chạy trên T4, image cần có kernel build cho kiến trúc tương thích, chẳng hạn `sm_75`, hoặc PTX có đích phù hợp để driver biên dịch cho T4. [Bảng compute capability](https://developer.nvidia.com/cuda/gpus) · [Quy tắc tương thích mã GPU](https://docs.nvidia.com/cuda/archive/12.9.2/cuda-c-programming-guide/index.html#binary-compatibility) · [Mã lỗi CUDA](https://docs.nvidia.com/cuda/cuda-runtime-api/cuda_runtime_api/group__CUDART__TYPES.html)
