# Portable NInfer Model Profiles

Portable `dsh-local-model` v1 manifests for DeepSeek Harness (`dsh-ninfer`), exported with verified artifact byte sizes and MD5 hashes (no weights, local paths, or credentials).

| Profile | Artifact | Context | KV | Speculative | Vision | Reasoning | File |
| :--- | :--- | ---: | :---: | :---: | :---: | :--- | :--- |
| **Muse Glimmer 1.5 30B NVFP4 (`ninfer-all`)** | `Muse-Glimmer-1.5-30B-NVFP4-ninferall-v4.ninfer` (NInfer v4) | 262,144 | `mxfp8` | DFlash2 | Resident | `off`, `low`, `medium`, `high`, `xhigh` | [`muse-glimmer-1.5-30b-nvfp4.json`](muse-glimmer-1.5-30b-nvfp4.json) |
| **Qwen 3.8 27B · Huihui IQ3_S** | `huihui-qwen3_8-27b-iq3s-vision-mtp-dflash2.ninfer` (NInfer v3) | 262,144 | `int8` | DFlash2 (K7) | Resident | `off`, `low`, `medium`, `xhigh` | [`qwen3.8-27b-huihui-iq3s.json`](qwen3.8-27b-huihui-iq3s.json) |
| **Qwen 3.8 27B · NVFP4 All** | `qwen3_8_27b_nvfp4full.ninfer` (NInfer v3) | 262,144 | `nvfp4` | DFlash2 (K7) | Resident | `off`, `low`, `medium`, `xhigh` | [`qwen3.8-27b-nvfp4full.json`](qwen3.8-27b-nvfp4full.json) |

## Quick Import

1. In **DSH → Settings → Models → NInfer → Import config**, select a `.json` file from this folder and point it at the directory containing your `.ninfer` model file(s).
2. **Muse Glimmer 1.5 30B NVFP4 note:** This artifact uses the NInfer v4 container format (`NINFER\0\4`) and `mxfp8` KV cache, which requires the [`ninfer-all` `2026-12-20.1`](https://github.com/iamwavecut/ninfer-all/releases/tag/2026-12-20.1) CUDA 13 `ninfer-serve` binary configured as the profile's **Executable** override (and optionally a separate `NINFER_DEVICE_PROFILES` calibration file so it does not collide with older v3 builds).
