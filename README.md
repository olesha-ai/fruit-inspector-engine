# fruit-inspector-engine

Windows x64 **DLLs** and Linux x64 **`.so`** for your own inspection UI — detect → features → classify. Same stack I run in [**fruit-inspector-demo**](https://github.com/olesha-ai/fruit-inspector-demo), but **your** app: C#, Delphi, whatever. **No Nim** in your process.

**Download:** [Releases](https://github.com/olesha-ai/fruit-inspector-engine/releases)

| Platform | Asset |
|----------|--------|
| Windows x64 | **`fruit-inspector-sdk-win64.zip`** — keep **`bin/`** and **`lib/cpu/`** separate after unzip |
| Linux x64 (AVX2) | **`fruit-inspector-engines-linux-x64.zip`** — three `.so` + headers + licenses (see below) |

---

I got tired of pipelines where you're second-class without CUDA. Here inference is **CPU via ONNX Runtime** — put `onnxruntime.dll` under `lib/cpu`, point init at that directory. **No GPU required.**

These libraries are **not a reference design** and **not perfect**. **But a start is on the table** — that's what matters to me.

## What's in the release zip

```
bin/            fruit_infer.dll, fruit_cat.dll, fruit_features.dll
lib/cpu/        onnxruntime.dll
include/        fruit_*.h
model/apple/    det.onnx, cat.onnx, features.json, PACK.txt
licenses/       eval + ORT / YOLOX / LightGBM — ship the whole folder
```

| DLL | Role |
|-----|------|
| **fruit_infer.dll** | NV12 frame → YOLOX boxes (axis-aligned, not Ultralytics OBB) |
| **fruit_features.dll** | RGB crop → 44 floats (apple pack) |
| **fruit_cat.dll** | 44 floats → class + score |

**Hookup:** [HOST.md](HOST.md) · **C API:** [include/](include/)

## Linux x64 (AVX2)

Same C API and version numbers as Windows. Built for **plain old x64 desktops** — office PCs, small industrial boxes — **CPU only**, no CUDA. This drop uses **AVX2** (faster ORT path on machines that have it). Check: `grep avx2 /proc/cpuinfo` (e.g. Intel **i5-6500** and newer core lines usually OK).

**Not for:** ARM / Raspberry Pi (no build here yet). **Not for** very old x64 **without AVX2** (e.g. Sandy Bridge) — those `.so` files will fault; you need a non-AVX2 build from source or ask via an issue.

```
fruit_infer.so, fruit_cat.so, fruit_features.so
include/        fruit_*.h
licenses/       eval + third-party — ship the whole folder
LICENSE.md
```

| `.so` | Role (same as DLL) |
|-------|---------------------|
| **fruit_infer.so** | NV12 frame → YOLOX boxes |
| **fruit_features.so** | RGB crop → 44 floats (apple pack) |
| **fruit_cat.so** | 44 floats → class + score |

**You supply:** Linux x64 **`libonnxruntime.so`** (CPU package from [ONNX Runtime releases](https://github.com/microsoft/onnxruntime/releases)) and **`model/apple/`** (`det.onnx`, `cat.onnx`, `features.json`, `PACK.txt`) — same as Windows, not bundled in the Linux zip.

**Load:** `LD_LIBRARY_PATH` must include the directory with `libonnxruntime.so`. Init order matches [HOST.md](HOST.md): infer → `fi_ort_export_for_cat` → cat. Shutdown cat → infer. At startup call **`get_engine_license_info()`** once (any of the three libraries).

## Not in the release zips

- **Fruit_Inspector.exe** — camera + conveyor demo → [fruit-inspector-demo](https://github.com/olesha-ai/fruit-inspector-demo)
- Sample C# / C++ project — headers only; you load the libraries yourself
- **ARM** — Linux package here is **x64 only**
- NV12 → RGB crop inside the library — **you** crop for now (min 5×5)

## License

**Non-commercial evaluation** — read [LICENSE.md](LICENSE.md) and [licenses/ENGINE_EVAL_LICENSE.md](licenses/ENGINE_EVAL_LICENSE.md) **before** load (`LoadLibrary` / `dlopen`).

Production line / OEM → separate written agreement with **olesha-ai** ([`license-inquiry`](https://github.com/olesha-ai/fruit-inspector-engine/issues/new) issue or [profile](https://github.com/olesha-ai)).

At startup call **`get_engine_license_info()`** once (any of the three DLLs). Don't strip file metadata.

## API versions (this drop)

`fi_infer_version()` **102** · `fi_cat_version()` **100** · `fi_features_version()` **2** — see [VERSION.txt](VERSION.txt)

---

**If you're wiring this into your own code** — you'll get there. I know you will.

Issues welcome from people who actually integrate — bugs, speed, API friction.

olesha-ai@proton.me
