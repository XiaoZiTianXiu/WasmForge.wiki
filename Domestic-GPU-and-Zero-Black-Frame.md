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

## 3. WebGPU Compatibility Mode, Chromium 124–132 & Domestic CPU/Memory Adaptation

- **Compatibility Mode Spec Compliance (`featureLevel: 'compatibility'`)**: Automatic Core → Compatibility retry (or `?compat-mode=1` / `-WebGPUCompatibilityMode`), chaining `WGPUCompatibilityModeLimits` onto `requiredLimits`, chaining `WGPUTextureBindingViewDimension` on textures & dummy views, downgrading `CubeArray` views, rewriting `dpdxFine`/`dpdyFine`/`fwidthFine`, disabling `ExtendedGBuffer`/`PointLightCubemapShadows`/`UseGPUScene` when `vsStorageBuf==0`, relaxing `maxStorageBuffersPerShaderStage` (`9 → 4`), and pinning `SP_WEBGPU_ES3_1`. Verified live in Chromium 152 on `PackagedLyraV2` (full 3D Lobby, **0 validation errors**).
- **Chromium 124–132 & HarmonyOS ArkWeb M132 Unlock + BGRA→RGBA Swizzle**: Domestic browsers (`ArkWeb`, `360Browser`, `QAXBrowser`, `UOSBrowser`, `LoongBrowser`, `KylinBrowser`, `HuaweiBrowser`, `RedLotus`) and Xinchuang OS distros lower the engine floor to `124`, fall back `VET_Color` from `unorm8x4-bgra` to `unorm8x4` (`-WebGPUNoBgraVertexFormat`), **and inject a cached `.zyxw` BGRA→RGBA swizzle in `WebGPUPipelines.cpp`** so UI & 3D vertex colors keep true Red/Blue channels (verified live in Chromium 152).
- **Standalone Vulkan Implicit Layer & Enterprise Kit**: `Engine/Platforms/Wasm/Programs/WasmForgeVulkanLayer/` (`VK_LAYER_WASMFORGE_domestic`, MIT/Apache-2.0, zero external SDK) adds physical-device reordering ahead of `llvmpipe`, `WASMFORGE_VK_STRIP_EXTS` filtering, and persistent on-disk `VkPipelineCache`. `Build/Tools/DomesticGPU/enterprise/` ships CEF, Electron, air-gapped Nginx, and systemd kiosk templates.
- **Deep Rust CLI Checks**: `wasmforge-cli wgsl-lint --compat-mode --domestic` (`naga` AST), `wasmforge-cli inspect-wasm` (LLVM `target_features` custom section), and `wasmforge-cli xinchuang-audit` (`PackagedLyraV2`: **`83/100 Grade B`**, `Air-Gap: READY`).
- **ETC2 & TBDR ASTC Texture Support**: Innosilicon Fenghua and Huawei Maleoon TBDR GPUs request and prefer ASTC; GPUs lacking BC and ASTC fall back automatically to ETC2 (`-WebGPUETC2`).
- **Domestic CPU & Memory Ladder**: `loongarch64`/`riscv64`/`arm64`/`>=24`-core detection caps worker threads (`2` on LoongArch64/RISC-V/`<=4` cores, `6` on many-core servers), enables the `3072 → 2048 → 1536 → 1024 → 768 MB` memory ladder, and auto-routes LoongArch64 Chromium `<134` dual-arch builds to `wasm32`.
- **Anti-TDR Prewarm & Per-Vendor CVars**: `r.WebGPU.DomesticPrewarmBatchLimit` (auto `8` in domestic mode) throttles prewarm bursts per tick; TBDR applies `r.Mobile.MSAA=1`, Jingjia caps CSM/bloom, and Glenfly/Zhaoxin/Loongson/Phytium disable volumetric fog & motion blur.

---

## 4. OS Launch Helpers, Kiosk Packager, Presets & Audit

### Windows (Prevent Integrated GPU Hijacking & FXC 6× Slowdown)
1. On dual-GPU machines, Chrome ignores WebGPU `powerPreference`. Add `chrome.exe` / `msedge.exe` in **Windows Settings → System → Display → Graphics → High performance**.
2. `launch_chromium_windows_domestic.bat` scans PCI Vendor IDs via PowerShell CIM, detects `360chrome.exe`/`qaxbrowser.exe`, and supports `--vulkan`, `--gl`, and `--compat-mode`:
   ```bat
   Engine\Platforms\Wasm\Build\Tools\DomesticGPU\launch_chromium_windows_domestic.bat http://127.0.0.1:8080/ --compat-mode
   ```

### Linux — 统信 UOS / 银河麒麟 Kylin OS / openKylin / Deepin / openEuler (`x86_64`, `ARM64`, `LoongArch64`)
Use `--auto-icd` hardware Vulkan ICD discovery, `ldd` health checks, Wayland Ozone, `--kiosk`, `--compat-mode`, and offline kiosk bundling:
```bash
bash Engine/Platforms/Wasm/Build/Tools/DomesticGPU/launch_chromium_uos_kylin.sh http://127.0.0.1:8080/ --auto-icd --prime --ignore-blocklist
bash Engine/Platforms/Wasm/Build/Tools/DomesticGPU/package_xinchuang_kiosk.sh --stage <StageDir> --out <KioskOutDir> --name MyApp
```

### Presets, Xinchuang Audit & Linux Cross-Build
```bash
python Engine/Platforms/Wasm/Build/Tools/WasmStageAnalyzer.py --emit-preset xinchuang-loongson --out-dir <YourProjectDir>
python Engine/Platforms/Wasm/Build/Tools/WasmStageAnalyzer.py --emit-preset xinchuang-arm64 --out-dir <YourProjectDir>
python Engine/Platforms/Wasm/Build/Tools/WasmStageAnalyzer.py --emit-preset xinchuang-harmony --out-dir <YourProjectDir>
wasmforge-cli xinchuang-audit <StageDir>
bash Engine/Platforms/Wasm/Programs/build_xinchuang_linux.sh --check-env
```

---

## 5. One-Click Driver Diagnostics (`?compat=1`, report v2) & Enterprise Workarounds

- Append **`?compat=1`** to your game URL and click **Download JSON** (`wasmforge-gpu-diagnostics.json`). Report v2 adds `cpu_arch`, `relaxed_simd`, `hardware_concurrency`, `wgsl_compile_ms`, and a copyable `recommended_launch` command alongside adapter info, shader compiler (`dxc` vs `fxc`), limits, `gpu_bench` + `ipc_ms`, and warnings.
- Use **`?domestic=perf|safe|off`**, **`?compat-mode=1`**, **`?legacy-chromium=1`**, and **`?zeroblack=1|0`** for instant browser-side A/B testing without repackaging.
- For closed enterprise / Xinchuang clients where custom browser shells (CEF/Electron/Chromium) are allowed, driver-level bottlenecks that cannot be solved inside a browser sandbox can be addressed via custom **Chromium Dawn `Toggles.cpp`** workarounds or a **Vulkan Implicit Layer** (`VkPipelineCache` persistence & extension filtering) without needing signed kernel driver modifications.

![WasmForge Live Chromium WebGPU Diagnostic Report](images/wasmforge-compat-report.png)
