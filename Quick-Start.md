# Quick Start / 快速上手

## 1. Prerequisites / 环境准备 (Windows Host)

- **Visual Studio 2022** (Desktop development with C++ + Windows 10/11 SDK)
- **Emscripten SDK `6.0.10`**
  - Set system/user environment variable `WASM_EMSDK_ROOT` to your `emsdk` directory (matches `Engine/Platforms/Wasm/Config/Wasm_SDK.json`).
- **Optional — Rust / Cargo**: Only needed if compiling the standalone `WasmNetGateway` multiplayer relay (`Engine/Platforms/Wasm/Programs/WasmNetGateway`).

---

## 2. Clone & Sync Engine Dependencies / 拉取与同步依赖

```bat
git clone https://github.com/XiaoZiTianXiu/WasmForge.git
cd WasmForge
Setup.bat
```

Validate that UnrealBuildTool detects Emscripten `6.0.10`:

```bat
Engine\Build\BatchFiles\RunUBT.bat -Mode=ValidatePlatforms -Platforms=Wasm
```

---

## 3. Optional WasmForge Third-Party Static Libraries / 按需本地编译扩展库

All optional libraries build cleanly into gitignored `Engine/Platforms/Wasm/Intermediate/ThirdParty/` without polluting Git:

```bat
:: Unlock runtime tangent generation for GeometryProcessing / GeometryScripting / CesiumForUnreal
python Engine\Platforms\Wasm\Build\BuildThirdParty.py MikkTSpace

:: Only required if enabling native WebAssembly exceptions (-WasmExceptions / Project Settings -> Native Wasm Exceptions)
python Engine\Platforms\Wasm\Build\BuildThirdParty.py FreeType2WasmEH libPNGWasmEH
```

---

## 4. Build Editor & Runtime / 编译编辑器与 Wasm 运行时

```bat
:: Build Win64 Unreal Editor
Engine\Build\BatchFiles\RunUBT.bat UnrealEditor Win64 Development

:: Build Wasm Game Runtime (optional pre-build before opening Editor)
Engine\Build\BatchFiles\RunUBT.bat UnrealGame Wasm Development
```

Next, continue to **[Editor Packaging & Lightweighting](Editor-Packaging-and-Lightweighting)** to configure **Project Settings → Platforms → Wasm → WasmForge** and package with a single click.
