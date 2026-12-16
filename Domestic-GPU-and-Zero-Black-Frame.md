# Domestic GPU Adaptation & Zero-Black-Frame / 国产显卡全适配与零黑块

## 1. Zero-Black-Frame Rendering (`r.WebGPU.ZeroBlackFrame=1`)

Standard UE 5.9 async pipeline compilation (`r.WebGPU.AsyncPipelines=1`) skips live draws while a shader pipeline compiles—causing transient black silhouettes or black mosaic blocks on first view.

WasmForge introduces **`r.WebGPU.ZeroBlackFrame=1`** (enabled by default in **Project Settings → Platforms → Wasm → WasmForge** and forced on all domestic GPUs):
- **Loading-cover prewarm stays asynchronous and fast**.
- **Live frame draws NEVER skip**: if a draw hits an uncompiled (or still-prewarming) PSO, the RHI synchronously materializes the pipeline immediately so zero black frames ever reach the swapchain.

---

## 2. Tiered Domestic GPU Profiles (`Performance` vs `Conservative`)

WasmForge classifies Chinese domestic GPUs by PCI Vendor ID and adapter strings (`WebGPUDevice.cpp`, `WebGPURenderBundles.cpp`, `WebGPUFormats.cpp`, `wasm-compat.js`):

| Profile | Supported Hardware | Key Automatic Optimizations |
|---|---|---|
| **`Performance`** (国产高性能独显) | **Moore Threads (摩尔线程)** MTT S80/S70/S90/S4000/S3000/S2000/S60/S50/S30/X300 (`0x1ED5`), **Innosilicon (芯动风华)** Fenghua 1/2/3 (`0x1FDE`), **Biren (壁仞)**, **MetaX (沐曦)**, **Lisuan (砺算)**, **Iluvatar**, **Vastai** | • Mobile Deferred texture pool cap raised **`192 MB → 768 MB`**<br>• **`RenderBundles` enabled on ALL tiers** (incl. SM5) to slash driver CPU submit overhead<br>• Adapter **`DynamicUniformBuffers`** unlocked (reduces BindGroup churn)<br>• 64-bit `RGBA16Float` preserved over 128-bit `RGBA32Float` on Mobile Deferred<br>• `r.WebGPU.GPUFrameTime=0` (avoids per-pass timestamp pipe stalls), `r.SSR.Quality=0`, `ZeroBlackFrame=1`, subgroups off unless `-WebGPUForceSubgroups`<br>• Browser `gpuBench()` strips Chromium wall-clock IPC latency & preserves Mobile Deferred up to `0.85 ms` |
| **`Conservative`** (信创常规独显 / 核显) | **Jingjia Micro (景嘉微)** JM9/JM11/JM7 (`0x0731`), **Glenfly (格兰菲)** Arise (`0x6766`), **Zhaoxin (兆芯)** C-1080/C-960/KX/KH (`0x1D17`), **Huawei (华为马良)** Maleoon (`0x19E5`), **Loongson (龙芯)** 7A2000/9A1000/LG100/LG200 (`0x0014`), **Phytium (飞腾)**, MTT S10/M | • All stability & 64-bit bandwidth guards above<br>• **`r.AllowOcclusionQueries=0`** (unless `-WebGPUAllowOcclusionQueries`) to prevent render-pass breaks/driver flushes<br>• Mobile Deferred texture pool cap raised to **`384 MB`** on discrete cards (`maxBufferSize >= 512 MiB`) |

---

## 3. OS Launch Helpers & Dual Texture Sets

### Windows (Prevent Integrated GPU Hijacking & FXC 6× Slowdown)
1. On dual-GPU machines, Chrome ignores WebGPU `powerPreference`. Add `chrome.exe` / `msedge.exe` in **Windows Settings → System → Display → Graphics → High performance**.
2. Use the packaged **`Play_<Game>_DomesticGPU.bat`** or `Engine/Platforms/Wasm/Build/Tools/DomesticGPU/launch_chromium_windows_domestic.bat <URL> --vulkan` if your D3D12 driver falls back to FXC.

### Linux — 统信 UOS / 银河麒麟 Kylin OS (`x86_64`, `ARM64`, `LoongArch64`)
Use the packaged **`play-<game>-uos-kylin.sh`** or:
```bash
bash Engine/Platforms/Wasm/Build/Tools/DomesticGPU/launch_chromium_uos_kylin.sh http://127.0.0.1:8080/ --prime --ignore-blocklist
```

### Dual Texture Sets (x86 BC + ARM/Huawei ASTC)
Package both BC and ASTC via `-cookflavor=ASTC` + `-WasmAddTextureSet` so x86 domestic GPUs download BC while Huawei Maleoon / ARM64 GPUs automatically download ASTC.

---

## 4. One-Click Driver Diagnostics (`?compat=1`) & Enterprise Workarounds

- Append **`?compat=1`** to your game URL and click **Download JSON** (`wasmforge-gpu-diagnostics.json`). It captures adapter name, vendor, domestic profile, shader compiler (`dxc` vs `fxc`), all WebGPU features & limits, `gpu_bench` + `ipc_ms`, and warnings — ideal for vendor driver ISV tickets.
- Use **`?domestic=perf|safe|off`** and **`?zeroblack=1|0`** for instant browser-side A/B testing without repackaging.
- For closed enterprise / Xinchuang clients where custom browser shells (CEF/Electron/Chromium) are allowed, driver-level bottlenecks that cannot be solved inside a browser sandbox can be addressed via custom **Chromium Dawn `Toggles.cpp`** workarounds or a **Vulkan Implicit Layer** (`VkPipelineCache` persistence & extension filtering) without needing signed kernel driver modifications.

![WasmForge Live Chromium WebGPU Diagnostic Report](images/wasmforge-compat-report.png)
