# llama.cpp macOS x64 Vulkan 构建

[English](Home-en) ｜ 中文

为 **Intel Mac** 构建的 llama.cpp，启用 **Vulkan（MoltenVK）** 后端，每天跟随上游最新 tag 自动构建。

- 📦 **下载**：[Releases](https://github.com/KasperFan/llama.cpp-mac_x64-vulkan/releases)
- 📖 **说明**：[English](https://github.com/KasperFan/llama.cpp-mac_x64-vulkan/blob/main/readme.md) ｜ [中文](https://github.com/KasperFan/llama.cpp-mac_x64-vulkan/blob/main/readme.zh-CN.md)
- 💻 **源码与 CI**：[KasperFan/llama.cpp-mac_x64-vulkan](https://github.com/KasperFan/llama.cpp-mac_x64-vulkan)

## 选哪个包

每个 tag 下有两种产物：

| 产物 | 适合 | 大小 |
|---|---|---|
| `llama-<tag>-bin-macos-x64-vulkan.zip` | 与构建机同类的 CPU（Mac Pro 2019，Xeon W-3223 / AVX-512） | ~32 MB |
| `llama-<tag>-bin-macos-x64-vulkan-multiarch.zip` | **任何 Intel Mac**（从 x64 基线到 Sapphire Rapids / Zen 4） | ~37 MB |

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

## 为什么有自己的 CI

GitHub 托管的 `macos-15-intel` runner 将于 **2027 年 8 月退役**
（[runner-images#13045](https://github.com/actions/runner-images/issues/13045)），
而 macOS x64 的 Vulkan 构建仍需真实的 Intel 机器。所以构建跑在一台自建的
Mac Pro 2019 上。

相关文档：

- **在 Intel Mac 上安装 Homebrew**：[构建环境准备](Homebrew-on-Intel)
- 每日构建流程：[build.yml](https://github.com/KasperFan/llama.cpp-mac_x64-vulkan/blob/main/.github/workflows/build.yml)
- 多架构构建：[build-multiarch.yml](https://github.com/KasperFan/llama.cpp-mac_x64-vulkan/blob/main/.github/workflows/build-multiarch.yml)

## 说明

- 非官方构建，与 [ggml-org/llama.cpp](https://github.com/ggml-org/llama.cpp) 无隶属关系
- 上游 CI 模板来自 [1zilc/llama.cpp-mac_x64-vulkan](https://github.com/1zilc/llama.cpp-mac_x64-vulkan)
- llama.cpp 本体为 [MIT 许可](https://github.com/ggml-org/llama.cpp/blob/master/LICENSE)
