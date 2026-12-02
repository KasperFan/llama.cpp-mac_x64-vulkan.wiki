# llama.cpp macOS x64 Vulkan builds

[中文](Home-zh) | English

llama.cpp builds for **Intel Macs** with the **Vulkan (MoltenVK)** backend enabled,
rebuilt automatically every day from the latest upstream tag. A third, manually built
artifact also ships the **Metal** backend in the same binary.

- 📦 **Download**: [Releases](https://github.com/KasperFan/llama.cpp-mac_x64-vulkan/releases)
- 📖 **Readme**: [readme.md](https://github.com/KasperFan/llama.cpp-mac_x64-vulkan/blob/main/readme.md)
- 💻 **Source and CI**: [KasperFan/llama.cpp-mac_x64-vulkan](https://github.com/KasperFan/llama.cpp-mac_x64-vulkan)

## Which artifact?

Three artifacts are published per tag:

| Artifact | Intended for | Size |
|---|---|---|
| `llama-<tag>-bin-macos-x64-vulkan.zip` | CPUs like the build machine (Mac Pro 2019, Xeon W-3223 / AVX-512) | ~32 MB |
| `llama-<tag>-bin-macos-x64-vulkan-multiarch.zip` | **Any Intel Mac** (from the x64 baseline up to Sapphire Rapids / Zen 4) | ~37 MB |
| `llama-<tag>-bin-macos-x64-metal-vulkan.zip` | Same CPUs as the daily build; **Metal + Vulkan in one binary** | ~30 MB |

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

## Choosing a backend (Metal + Vulkan artifact)

The `metal-vulkan` artifact carries both backends in one binary; select one per run.

```bash
./llama-cli --list-devices                                  # MTL0, Vulkan0, Vulkan1, BLAS
./llama-cli -m model.gguf --device Vulkan0 -p "..." -n 64   # recommended
./llama-cli -m model.gguf --device MTL0 --load-mode none -p "..." -n 64
```

| Backend | Flag | Notes |
|---|---|---|
| Vulkan | `--device Vulkan0` | Recommended: fastest prompt processing; not affected by `mmap` |
| Metal | `--device MTL0 --load-mode none` | `--load-mode none` is mandatory; the default `mmap` is ~12x slower on AMD dGPUs |

Two traps worth knowing:

- **Without `--device`** llama.cpp picks the first device, which is Metal — not Vulkan.
- **With `mmap`** (the default load mode) Metal weights stay in shared memory and are read
  over PCIe; on an AMD dGPU that costs about 12x. Vulkan is not affected.

Measured on the build machine (Mac Pro 2019, Radeon VII, 16 GB) with
DeepSeek-R1-7B Q4_K_M, prompt 128 / generation 16: Vulkan 332 / 44 t/s, Metal
58 / 41 t/s with `--load-mode none`, Metal 4.8 / 3.5 t/s with `mmap`.

## Why a self-hosted CI

GitHub's `macos-15-intel` runners are retired in **August 2027**
([runner-images#13045](https://github.com/actions/runner-images/issues/13045)), while
macOS x64 Vulkan builds still need real Intel hardware. The builds therefore run on a
self-hosted Mac Pro 2019.

Related documentation:

- **Installing Homebrew on an Intel Mac**: [build environment setup](Homebrew-on-Intel-en)
- Daily build: [build-vulkan.yml](https://github.com/KasperFan/llama.cpp-mac_x64-vulkan/blob/main/.github/workflows/build-vulkan.yml)
- Multiarch build: [build-vulkan-multiarch.yml](https://github.com/KasperFan/llama.cpp-mac_x64-vulkan/blob/main/.github/workflows/build-vulkan-multiarch.yml)
- Metal + Vulkan build: [build-metal-vulkan.yml](https://github.com/KasperFan/llama.cpp-mac_x64-vulkan/blob/main/.github/workflows/build-metal-vulkan.yml)

## Notes

- Unofficial builds; not affiliated with [ggml-org/llama.cpp](https://github.com/ggml-org/llama.cpp)
- The CI template comes from [1zilc/llama.cpp-mac_x64-vulkan](https://github.com/1zilc/llama.cpp-mac_x64-vulkan)
- llama.cpp itself is [MIT licensed](https://github.com/ggml-org/llama.cpp/blob/master/LICENSE)
