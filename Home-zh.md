# llama.cpp macOS x64 Vulkan 构建

[English](Home) | 中文

为 **Intel Mac** 构建的 llama.cpp，启用 **Vulkan（MoltenVK）** 后端，每天跟随上游最新 tag 自动构建。
另有一个手动构建的产物，在同一个二进制里同时包含 **Metal** 后端。

- 📦 **下载**：[Releases](https://github.com/KasperFan/llama.cpp-mac_x64-vulkan/releases)
- 📖 **说明**：[readme.zh-CN.md](https://github.com/KasperFan/llama.cpp-mac_x64-vulkan/blob/main/readme.zh-CN.md)
- 💻 **源码与 CI**：[KasperFan/llama.cpp-mac_x64-vulkan](https://github.com/KasperFan/llama.cpp-mac_x64-vulkan)

## 选哪个包

每个 tag 下有三种产物：

| 产物 | 适合 | 大小 |
|---|---|---|
| `llama-<tag>-bin-macos-x64-vulkan.zip` | 与构建机同类的 CPU（Mac Pro 2019，Xeon W-3223 / AVX-512） | ~32 MB |
| `llama-<tag>-bin-macos-x64-vulkan-multiarch.zip` | **任何 Intel Mac**（从 x64 基线到 Sapphire Rapids / Zen 4） | ~37 MB |
| `llama-<tag>-bin-macos-x64-metal-vulkan.zip` | 与每日构建同类的 CPU；**Metal + Vulkan 同一个二进制** | ~30 MB |

**拿不准就选 multiarch**。它内置所有 x86 CPU 后端变体，运行时自动挑选最优的一个；
实测在 GPU 推理下与单架构包速度相同，在纯 CPU 推理下比基线构建快约 2.6 倍。

> 单架构包是用 `GGML_NATIVE=ON` 编译的，绑定构建机的指令集。
> 在没有 AVX-512 的 Intel Mac 上运行会报非法指令（illegal instruction）。

## 快速上手

```bash
unzip llama-<tag>-bin-macos-x64-vulkan-multiarch.zip -d llama
cd llama

# 看看有哪些设备（通常能看到 Vulkan0 / Vulkan1）
./llama-cli --list-devices

# 跑一次推理
./llama-cli -m /path/to/model.gguf -p "你好" -n 64
```

指定某块 GPU：

```bash
./llama-cli -m model.gguf --device Vulkan1 -p "..." -n 64
```

## Metal 与 Vulkan 同包

`metal-vulkan` 产物在同一个二进制里包含两个后端，每次运行选一个：

```bash
./llama-cli --list-devices                                  # MTL0, Vulkan0, Vulkan1, BLAS
./llama-cli -m model.gguf --device Vulkan0 -p "..." -n 64   # 推荐
./llama-cli -m model.gguf --device MTL0 --load-mode none -p "..." -n 64
```

| 后端 | 参数 | 说明 |
|---|---|---|
| Vulkan | `--device Vulkan0` | 推荐：prompt 处理最快，且不受 `mmap` 影响 |
| Metal | `--device MTL0 --load-mode none` | 必须加 `--load-mode none`；默认 `mmap` 在 AMD 独显上慢约 12 倍 |

两个容易踩的坑：

- **不加 `--device`** 时 llama.cpp 会选第一个设备，也就是 Metal，而不是 Vulkan。
- **默认 `mmap`** 下 Metal 的权重留在共享内存、经 PCIe 读取，在 AMD 独显上大约慢 12 倍；
  Vulkan 不受影响。

构建机（Mac Pro 2019、Radeon VII、16 GB）上以 DeepSeek-R1-7B Q4_K_M、prompt 128 /
生成 16 实测：Vulkan 332 / 44 t/s，Metal 加 `--load-mode none` 为 58 / 41 t/s，
`mmap` 时只有 4.8 / 3.5 t/s。

## 为什么有自己的 CI

GitHub 托管的 `macos-15-intel` runner 将于 **2027 年 8 月退役**
（[runner-images#13045](https://github.com/actions/runner-images/issues/13045)），
而 macOS x64 的 Vulkan 构建仍需真实的 Intel 机器。所以构建跑在一台自建的
Mac Pro 2019 上。

相关文档：

- **在 Intel Mac 上安装 Homebrew**：[构建环境准备](Homebrew-on-Intel)
- 每日构建流程：[build-vulkan.yml](https://github.com/KasperFan/llama.cpp-mac_x64-vulkan/blob/main/.github/workflows/build-vulkan.yml)
- 多架构构建：[build-vulkan-multiarch.yml](https://github.com/KasperFan/llama.cpp-mac_x64-vulkan/blob/main/.github/workflows/build-vulkan-multiarch.yml)
- Metal + Vulkan 构建：[build-metal-vulkan.yml](https://github.com/KasperFan/llama.cpp-mac_x64-vulkan/blob/main/.github/workflows/build-metal-vulkan.yml)

## 说明

- 非官方构建，与 [ggml-org/llama.cpp](https://github.com/ggml-org/llama.cpp) 无隶属关系
- 上游 CI 模板来自 [1zilc/llama.cpp-mac_x64-vulkan](https://github.com/1zilc/llama.cpp-mac_x64-vulkan)
- llama.cpp 本体为 [MIT 许可](https://github.com/ggml-org/llama.cpp/blob/master/LICENSE)
