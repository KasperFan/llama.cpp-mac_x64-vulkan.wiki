# llama.cpp macOS x64 Vulkan builds

[中文](Home-zh) | English

llama.cpp builds for **Intel Macs** with the **Vulkan (MoltenVK)** backend enabled,
rebuilt automatically every day from the latest upstream tag.

- 📦 **Download**: [Releases](https://github.com/KasperFan/llama.cpp-mac_x64-vulkan/releases)
- 📖 **Readme**: [English](https://github.com/KasperFan/llama.cpp-mac_x64-vulkan/blob/main/readme.md) | [中文](https://github.com/KasperFan/llama.cpp-mac_x64-vulkan/blob/main/readme.zh-CN.md)
- 💻 **Source and CI**: [KasperFan/llama.cpp-mac_x64-vulkan](https://github.com/KasperFan/llama.cpp-mac_x64-vulkan)

## Which artifact?

Two artifacts are published per tag:

| Artifact | Intended for | Size |
|---|---|---|
| `llama-<tag>-bin-macos-x64-vulkan.zip` | CPUs like the build machine (Mac Pro 2019, Xeon W-3223 / AVX-512) | ~32 MB |
| `llama-<tag>-bin-macos-x64-vulkan-multiarch.zip` | **Any Intel Mac** (from the x64 baseline up to Sapphire Rapids / Zen 4) | ~37 MB |

**When in doubt, take multiarch.** It bundles every x86 CPU backend variant and picks
the best one at runtime; measured on the build machine it matches the single-arch
artifact for GPU inference and is roughly 2.6x faster than a plain baseline build for
CPU-only inference.

> The single-arch artifact is built with `GGML_NATIVE=ON`, so it is tied to the build
> machine's instruction set. On an Intel Mac without AVX-512 it fails with an illegal
> instruction.

## Quick start

```bash
unzip llama-<tag>-bin-macos-x64-vulkan-multiarch.zip -d llama
cd llama

# See the available devices (usually Vulkan0 / Vulkan1)
./llama-cli --list-devices

# Run an inference
./llama-cli -m /path/to/model.gguf -p "Hello" -n 64
```

Pick a specific GPU:

```bash
./llama-cli -m model.gguf --device Vulkan1 -p "..." -n 64
```

## Why a self-hosted CI

GitHub's `macos-15-intel` runners are retired in **August 2027**
([runner-images#13045](https://github.com/actions/runner-images/issues/13045)), while
macOS x64 Vulkan builds still need real Intel hardware. The builds therefore run on a
self-hosted Mac Pro 2019.

Related documentation (currently in Chinese):

- **Installing Homebrew on an Intel Mac**: [build environment setup](Homebrew-on-Intel)
- Daily build: [build.yml](https://github.com/KasperFan/llama.cpp-mac_x64-vulkan/blob/main/.github/workflows/build.yml)
- Multiarch build: [build-multiarch.yml](https://github.com/KasperFan/llama.cpp-mac_x64-vulkan/blob/main/.github/workflows/build-multiarch.yml)

## Notes

- Unofficial builds; not affiliated with [ggml-org/llama.cpp](https://github.com/ggml-org/llama.cpp)
- The CI template comes from [1zilc/llama.cpp-mac_x64-vulkan](https://github.com/1zilc/llama.cpp-mac_x64-vulkan)
- llama.cpp itself is [MIT licensed](https://github.com/ggml-org/llama.cpp/blob/master/LICENSE)
