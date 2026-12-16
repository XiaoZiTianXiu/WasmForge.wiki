# WasmForge Wiki

Welcome to the official documentation hub for **WasmForge** — an independently maintained modified fork of **Unreal Engine 5.9.0-release** for production WebAssembly + WebGPU deployment.

欢迎来到 **WasmForge** 官方文档知识库——基于纯净官方 **UE 5.9.0-release** 独立重构维护的 WebAssembly + WebGPU 生产级引擎分支。

---

## Navigation / 文档导航

| Topic / 专题 | Summary / 内容概览 |
|---|---|
| **[Quick Start / 快速上手](Quick-Start)** | Prerequisites (VS2022, Emscripten 6.0.10), `Setup.bat`, SDK validation, optional `MikkTSpace` / `WasmEH` libs, first build |
| **[Editor Packaging & Lightweighting / 编辑器一键打包与轻量化](Editor-Packaging-and-Lightweighting)** | **Project Settings → Platforms → Wasm → WasmForge**, `Platforms → Wasm → Package Project`, ThinLTO/SizeOpt, Brotli-11, Oodle Leviathan, `WasmSpatialChunks.py`, `WasmStageAnalyzer.py`, `prewarm_pack.py`, COOP/COEP deployment |
| **[Domestic GPU & Zero-Black-Frame / 国产显卡全适配与零黑块](Domestic-GPU-and-Zero-Black-Frame)** | Tiered `Performance` / `Conservative` profiles (Moore Threads, Jingjia, Glenfly, Zhaoxin, Innosilicon, Huawei Maleoon, Loongson), `ZeroBlackFrame`, RenderBundles, 768 MB pool unlock, Windows/UOS/Kylin launchers, `?compat=1` JSON diagnostic export |
| **[Rendering, Lumen & Opt-In Nanite / 渲染、大世界 Lumen 与实验性 Nanite](Rendering-Lumen-and-Nanite)** | 3-tier WebGPU pyramid (`SM5` / `ES3_1_DEFERRED` / `ES3_1`), Lumen Reflections parity, 2D/chunked GlobalSDF compose, Heightfield bilinear fix, opt-in tear-free 2-word WebGPU Nanite |
| **[Multiplayer & Browser Media / 多人联机与浏览器视频材质](Multiplayer-and-Browser-Media)** | HTTP/3 WebTransport + WS fallback (`SocketSubsystemWasm`), standalone Rust `WasmNetGateway` (MIT/Apache-2.0), `WasmBrowserMedia` (`<video>` → `UMediaTexture`, Memory64-safe, H.264/H.265, WasmFS Blob) |
| **[FAQ & Troubleshooting / 常见问题与排错](FAQ-and-Troubleshooting)** | COOP/COEP headers, Windows integrated GPU hijacking, FXC vs DXC, Linux UOS/Kylin Vulkan flags, `-WasmExceptions`, Memory64 > 4 GiB, `device.lost` recovery |

---

---

## Live Browser WebGPU Diagnostics / 真机 WebGPU 诊断页实拍

<p align="center">
  <img src="images/wasmforge-compat-report.png" alt="WasmForge Live Chromium WebGPU Diagnostic Report (?compat=1)" width="510" />
  <br />
  <sub>Real Chromium WebGPU <code>?compat=1</code> live probe &amp; diagnostic export (<code>gpu_bench</code>, shader compiler detection, and one-click JSON export).</sub>
</p>

---

## Community & Support / 社区交流

- **QQ 交流群 / QQ Group**: **`597551670`**
- **GitHub Discussions**: https://github.com/XiaoZiTianXiu/WasmForge/discussions
- **Issue Tracker**: https://github.com/XiaoZiTianXiu/WasmForge/issues

---

## License Boundaries / 协议边界

- **Unreal Engine & Engine Modifications**: Governed by the **Unreal Engine End User License Agreement** (`LICENSE.md`, https://www.unrealengine.com/eula).
- **`WasmNetGateway`** (`Engine/Platforms/Wasm/Programs/WasmNetGateway/`): Independently dual-licensed under **MIT OR Apache-2.0**.
- WasmForge is maintained independently by **XiaoZiTianXiu** and contributors and is not affiliated with or endorsed by Epic Games, Inc.
