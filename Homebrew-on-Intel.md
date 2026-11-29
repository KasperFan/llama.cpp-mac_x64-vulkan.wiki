# Homebrew on Intel macOS（2026 版）

[English](Homebrew-on-Intel-en) | 中文

[← 返回首页](Home-zh) ｜ 适用：macOS 14–15 的 Intel Mac，在 15.8.3 实机验证


## 症状

2026 年 9 月之后，Intel Mac 上 `brew install` 通常会出现下面三种情况之一：

**1. 直接告诉你别用了**

```
Warning: You are using macOS on Intel x86_64.
We do not provide support for this platform (as-of September 2026, announced August 2025).
...
You will have better luck with MacPorts which still supports macOS Intel x86_64:
```

**2. 没有 bottle，退化成源码编译**

```
Error: hello: no bottle available!
...
This is a Tier 3 configuration:
```

小工具编几分钟还能忍，`node`、`rust` 这类就是几十分钟到数小时。

**3. 卡在下载 formula 源文件（国内常见）**

```
==> Downloading https://raw.githubusercontent.com/Homebrew/homebrew-core/.../Formula/h/hello.rb
curl: (35) Recv failure: Connection reset by peer
```

看起来像 Homebrew 坏了，其实是 `raw.githubusercontent.com` 连不上。

## 为什么会这样

- 2025-11 的 Homebrew 5.0 公告：Intel x86_64 将移入 Tier 3
- **2026-09-04**：`Homebrew/install` 的安装脚本移除 Intel 支持，非 arm64 直接 abort
- **2026-09-13 的 Homebrew 7.0.0**：正式执行 Tier 3——Intel 不再有 CI，**不再构建新 bottle**
- 已有 bottle 保留，所以**旧版 formula 依然能装二进制**
- brew 本体要到 2027-09 才彻底移除 Intel 支持

关键推论：**问题不在 brew 版本，而在 formula 太新**。把 formula 固定到 2026-09 之前，Intel bottle 就回来了。

顺带一个容易误解的点：**Intel 的 bottle 从来没有 `sequoia` 标签**。GitHub Actions 的 Intel macOS runner 最高只到 Sonoma，所以 Intel bottle 一直是 `sonoma` / `ventura` 标签。macOS 15 上 brew 会自动降级使用这些 bottle，不需要 `--force-bottle`。

## 方案：固定 brew 版本 + 固定 formula 快照

### 1. 安装：用"提交之前"的 install.sh

2026-09-04 的
[Homebrew/install@e078684](https://github.com/Homebrew/install/commit/e078684c4a86a34bc1239e1a0ddcb86d7b9c787b)
（"Remove Intel macOS support from installer"）把 Intel 分支直接换成了 abort：

```bash
# On macOS, support Apple Silicon only
if [[ "${UNAME_MACHINE}" != "arm64" ]]
then
  abort "Homebrew on macOS is only supported on Apple Silicon processors!"
fi
```

所以 `curl ... | bash` 那条官方命令在 Intel Mac 上会**当场退出**。注意报错文案里
**没有 "Intel" 字样**，搜日志时很容易看漏，误以为是网络问题。

**不要只把 abort 删掉**——那几行后面紧跟的是：

```bash
HOMEBREW_PREFIX_DEFAULT="/opt/homebrew"   # Intel 分支没了，macOS 一律用这个
```

删掉 abort 就等于把 Intel Mac 当 Apple Silicon 处理，brew 会装进 `/opt/homebrew`。
而 **Intel 的 bottle 是按 `/usr/local` 前缀编译的**，装错前缀会出现 relocation 问题。

正确做法是取**该提交之前**的脚本，它保留着 Intel 分支（prefix 为 `/usr/local`）：

```bash
# 1) 取 2026-09-04 之前的最后一个版本
PARENT=7a133dcc74051ee4efc79467ed215dfedf45aea2
curl -fsSL "https://raw.githubusercontent.com/Homebrew/install/${PARENT}/install.sh" -o /tmp/install.sh

# 2) 指定镜像再跑，避免 clone github.com 太慢
export HOMEBREW_BREW_GIT_REMOTE="https://mirrors.tuna.tsinghua.edu.cn/git/homebrew/brew.git"
export HOMEBREW_CORE_GIT_REMOTE="https://mirrors.tuna.tsinghua.edu.cn/git/homebrew/homebrew-core.git"
/bin/bash /tmp/install.sh
```

> `raw.githubusercontent.com` 在墙内可能拉不到。可以套一层镜像，例如
> `https://gh-proxy.com/https://raw.githubusercontent.com/...`。

装完是 7.x，接着降级到 6.0.22：

```bash
git -C /usr/local/Homebrew fetch --tags
git -C /usr/local/Homebrew checkout 6.0.22
```

`6.0.22` 是 7.0.0 之前的最后一个版本。

**备选：不跑脚本，直接 clone**

如果安装脚本怎么都拉不下来：

```bash
git clone --depth 1 --branch 6.0.22 \
  https://mirrors.tuna.tsinghua.edu.cn/git/homebrew/brew.git /usr/local/Homebrew

sudo mkdir -p /usr/local/bin
sudo ln -sf /usr/local/Homebrew/bin/brew /usr/local/bin/brew
```

两者区别：`install.sh` 还会做 shellenv、目录权限、completions 等收尾工作；
手动 clone 只是给一个能跑的 brew。后续步骤两种方式完全一样。

### 2. 配置环境变量

写进 `~/.zshrc`（**服务/CI 场景要写进对应服务的环境，shell 配置不会自动生效**）：

```bash
export HOMEBREW_NO_AUTO_UPDATE=1
export HOMEBREW_NO_ANALYTICS=1
# 关键：不设这个，brew 会走 API 拿最新 formula，Intel bottle 就没了
export HOMEBREW_NO_INSTALL_FROM_API=1
export HOMEBREW_CORE_GIT_REMOTE="https://mirrors.tuna.tsinghua.edu.cn/git/homebrew/homebrew-core.git"
export HOMEBREW_CASK_GIT_REMOTE="https://mirrors.tuna.tsinghua.edu.cn/git/homebrew/homebrew-cask.git"
```

**`HOMEBREW_NO_INSTALL_FROM_API=1` 是整套方案里最关键的一行。** 少了它，brew 会继续从 `formulae.brew.sh` 拿最新 formula，等于回到"没有 Intel bottle"的状态，表现就是从源码慢速编译。

### 3. 拉两个 tap 并固定快照

`brew tap` 会校验 remote 是否等于 `HOMEBREW_CORE_GIT_REMOTE`，直接 clone 到 Taps 目录更省事：

```bash
T=/usr/local/Homebrew/Library/Taps/homebrew
mkdir -p "$T"

git clone https://mirrors.tuna.tsinghua.edu.cn/git/homebrew/homebrew-core.git "$T/homebrew-core"
git clone https://mirrors.tuna.tsinghua.edu.cn/git/homebrew/homebrew-cask.git "$T/homebrew-cask"

# 固定到 2026-09 之前的快照（这两个提交是实测可用的）
git -C "$T/homebrew-core" checkout 0d898cef46786d6fcfb3c2ff6c5b193a9d1961c4
git -C "$T/homebrew-cask" checkout b1b2e51441dc807de12b2352cd47c5b26e8d99fc
```

两个 repo 都不小（core 约 1.3 GB，cask 约 730 MB），因为需要完整历史才能 checkout 旧提交。

### 4. 验证

```bash
brew --version          # 应该是 Homebrew 6.0.22
brew install htop       # 应该几秒钟完成
```

成功的样子：

```
==> Pouring ncurses--6.6.sonoma.bottle.tar.gz
==> Pouring htop--3.5.3.sonoma.bottle.tar.gz
```

如果看到 `./configure` / `make` 在跑，说明 bottle 没命中——检查 `HOMEBREW_NO_INSTALL_FROM_API=1` 是否生效、tap 是否固定在旧提交。

实测覆盖：jq、git、curl、ripgrep、fzf、htop、tmux、wget、python@3.12、imagemagick、ffmpeg 都有 Intel bottle。少数 formula（如 `hello`、`python@3.12`）甚至带 `sequoia` 标签，多数只有 `sonoma`——都不影响使用。`node` 在固定快照里没有 Intel bottle，只能用官方 tarball 或 nvm。

## 注意事项

**1. 不要运行 `brew update` 或 `brew upgrade`**

会把 tap 拉回 master，直接回到"没有 Intel bottle"的状态。想升级某个包时，手动找一个更新的 core 提交再 `git checkout`。

**2. 重装可能把版本带回去**

再次运行 `install.sh`（哪怕是旧版）会把它重新拉回 HEAD，需要重新 `git checkout 6.0.22`。

**3. `brew doctor` 仍会报 Intel 警告**

属于预期，可忽略。这个警告来自 `Library/Homebrew/extend/os/mac/diagnostic.rb` 的 `check_for_unsupported_macos`，只在 `install` / `reinstall` / `upgrade` 前触发（`Diagnostic.checks(:supported_configuration_checks)`），不影响功能。

**4. 什么时候该换 MacPorts**

Homebrew 官方推荐 Intel 用户迁移。如果遇到：

- 固定快照里也没有你需要的包
- 需要频繁升级到最新版本
- 包必须从源码编译且长时间失败

那就该考虑 MacPorts——它仍在为 Intel macOS 提供二进制。

## 回滚

```bash
git -C /usr/local/Homebrew checkout master && brew update
rm -rf /usr/local/Homebrew/Library/Taps/homebrew
unset HOMEBREW_NO_INSTALL_FROM_API
```

回到官方 7.x 的状态（也就是"没有 Intel bottle"的状态）。
