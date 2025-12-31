# Flash Attention 2.8.3 - Windows Precompiled Wheel

Precompiled wheel for Windows 11 + PyTorch 2.8.0 + CUDA 12.9 + Python 3.12

## Quick Info

- **File**: `flash_attn-2.8.3+torch2.8.0cu129-cp312-cp312-win_amd64.whl`
- **Build Date**: 2025-12-31
- **GPU**: Tested on RTX 5080 (Compute Capability 12.0)

## Installation

```bash
pip install flash_attn-2.8.3+torch2.8.0cu129-cp312-cp312-win_amd64.whl
```

## Requirements

- Windows 11 (Windows 10 may work)
- Python 3.12.x
- PyTorch 2.8.0+cu129
- CUDA 12.9
- NVIDIA GPU with Compute Capability ≥ 8.0 (RTX 30/40/50 series)

## Build Environment

- **OS**: Windows 11 Build 26100
- **Python**: 3.12.12
- **PyTorch**: 2.8.0+cu129
- **CUDA**: 12.9
- **VS**: 2022 Community
- **Compile Args**: `TORCH_CUDA_ARCH_LIST=8.0;9.0;12.0` (Ampere + Ada + Blackwell kernels)

## Notes

- Compiled with Ampere (8.0), Ada (9.0), and Blackwell (12.0) kernels
- Native support for RTX 50 series (Blackwell architecture)
- Optimized for RTX 30/40/50 series GPUs

## Resources

- [Official Repo](https://github.com/Dao-AILab/flash-attention)

---

**Disclaimer**: Unofficial community build. Test before production use.