# Homebrew on Intel macOS (2026)

[中文](Homebrew-on-Intel) | English

[← Back to Home](Home) — applies to Intel Macs on macOS 14–15; verified on 15.8.3.

## Symptoms

Since September 2026, `brew install` on an Intel Mac usually shows one of these three:

**1. It just tells you the platform is not supported**

```
Warning: You are using macOS on Intel x86_64.
We do not provide support for this platform (as-of September 2026, announced August 2025).
...
You will have better luck with MacPorts which still supports macOS Intel x86_64:
```

**2. No bottle, so it falls back to building from source**

```
Error: hello: no bottle available!
...
This is a Tier 3 configuration:
```

A small tool takes a few minutes; `node` or `rust` take tens of minutes to hours.

**3. It hangs downloading a formula source file (common in mainland China)**

```
==> Downloading https://raw.githubusercontent.com/Homebrew/homebrew-core/.../Formula/h/hello.rb
curl: (35) Recv failure: Connection reset by peer
```

This looks like Homebrew is broken, but it is `raw.githubusercontent.com` being unreachable.

## Why this happens

- November 2025, Homebrew 5.0 announcement: Intel x86_64 moves to Tier 3
- **2026-09-04**: the `Homebrew/install` script drops Intel support — anything that is not arm64 aborts
- **2026-09-13, Homebrew 7.0.0**: Tier 3 takes effect — no CI for Intel, **no new bottles**
- Existing bottles stay published, so **older formulae can still install binaries**
- The brew code itself keeps running on Intel until 2027-09

Key inference: **the problem is not the brew version, it is that the formulae are too new.** Pin the formulae to before September 2026 and the Intel bottles are back.

One related point that is easy to get wrong: **Intel bottles never carried a `sequoia` tag.** GitHub Actions' Intel macOS runners top out at Sonoma, so Intel bottles are tagged `sonoma` / `ventura`. On macOS 15 brew automatically falls back to those, no `--force-bottle` needed.

## The fix: pin the brew version and pin a formula snapshot

### 1. Install: use the install.sh from *before* that commit

The 2026-09-04 commit
[Homebrew/install@e078684](https://github.com/Homebrew/install/commit/e078684c4a86a34bc1239e1a0ddcb86d7b9c787b)
("Remove Intel macOS support from installer") turned the Intel branch into an abort:

```bash
# On macOS, support Apple Silicon only
if [[ "${UNAME_MACHINE}" != "arm64" ]]
then
  abort "Homebrew on macOS is only supported on Apple Silicon processors!"
fi
```

So the official `curl ... | bash` command **exits immediately** on an Intel Mac. The message
**does not contain the word "Intel"**, which makes it easy to miss in a log and blame the network.

**Do not just delete the abort** — the lines right after it are:

```bash
HOMEBREW_PREFIX_DEFAULT="/opt/homebrew"   # with the Intel branch gone, macOS always uses this
```

Deleting the abort treats an Intel Mac as Apple Silicon and installs brew into `/opt/homebrew`.
**Intel bottles are built for the `/usr/local` prefix**, so the wrong prefix leads to relocation
problems.

The right move is to take the script from **before** that commit, which still has the Intel branch
(prefix `/usr/local`):

```bash
# 1) fetch the last version before 2026-09-04
PARENT=7a133dcc74051ee4efc79467ed215dfedf45aea2
curl -fsSL "https://raw.githubusercontent.com/Homebrew/install/${PARENT}/install.sh" -o /tmp/install.sh

# 2) run it against a mirror so the clone is not glacial
export HOMEBREW_BREW_GIT_REMOTE="https://mirrors.tuna.tsinghua.edu.cn/git/homebrew/brew.git"
export HOMEBREW_CORE_GIT_REMOTE="https://mirrors.tuna.tsinghua.edu.cn/git/homebrew/homebrew-core.git"
/bin/bash /tmp/install.sh
```

> `raw.githubusercontent.com` may be unreachable from mainland China. Put a mirror in front of it,
> e.g. `https://gh-proxy.com/https://raw.githubusercontent.com/...`.

This installs 7.x; downgrade to 6.0.22:

```bash
git -C /usr/local/Homebrew fetch --tags
git -C /usr/local/Homebrew checkout 6.0.22
```

`6.0.22` is the last release before 7.0.0.

**Alternative: skip the script and just clone**

If the installer cannot be fetched at all:

```bash
git clone --depth 1 --branch 6.0.22 \
  https://mirrors.tuna.tsinghua.edu.cn/git/homebrew/brew.git /usr/local/Homebrew

sudo mkdir -p /usr/local/bin
sudo ln -sf /usr/local/Homebrew/bin/brew /usr/local/bin/brew
```

The difference: `install.sh` also handles shellenv, directory permissions and completions, while a
manual clone just gives you a working `brew`. Everything after this point is identical.

### 2. Environment variables

Put these in `~/.zshrc` (**for services or CI, set them in that service's environment — a shell
config file is not inherited**):

```bash
export HOMEBREW_NO_AUTO_UPDATE=1
export HOMEBREW_NO_ANALYTICS=1
# The important one: without it brew uses the API for the newest formulae, which have no Intel bottles
export HOMEBREW_NO_INSTALL_FROM_API=1
export HOMEBREW_CORE_GIT_REMOTE="https://mirrors.tuna.tsinghua.edu.cn/git/homebrew/homebrew-core.git"
export HOMEBREW_CASK_GIT_REMOTE="https://mirrors.tuna.tsinghua.edu.cn/git/homebrew/homebrew-cask.git"
```

**`HOMEBREW_NO_INSTALL_FROM_API=1` is the single most important line here.** Without it brew keeps
pulling the newest formulae from `formulae.brew.sh`, which puts you right back into "no Intel
bottles" territory — the symptom being a slow source build.

### 3. Fetch both taps and pin the snapshot

`brew tap` verifies that the remote matches `HOMEBREW_CORE_GIT_REMOTE`, so cloning straight into the
Taps directory is simpler:

```bash
T=/usr/local/Homebrew/Library/Taps/homebrew
mkdir -p "$T"

git clone https://mirrors.tuna.tsinghua.edu.cn/git/homebrew/homebrew-core.git "$T/homebrew-core"
git clone https://mirrors.tuna.tsinghua.edu.cn/git/homebrew/homebrew-cask.git "$T/homebrew-cask"

# Pin to a snapshot from before September 2026 (both commits verified working)
git -C "$T/homebrew-core" checkout 0d898cef46786d6fcfb3c2ff6c5b193a9d1961c4
git -C "$T/homebrew-cask" checkout b1b2e51441dc807de12b2352cd47c5b26e8d99fc
```

Both repositories are large (core ~1.3 GB, cask ~730 MB) because the full history is needed to check
out an old commit.

### 4. Verify

```bash
brew --version          # should say Homebrew 6.0.22
brew install htop       # should finish in seconds
```

A successful run looks like:

```
==> Pouring ncurses--6.6.sonoma.bottle.tar.gz
==> Pouring htop--3.5.3.sonoma.bottle.tar.gz
```

If you see `./configure` or `make` running, the bottle was not used — check that
`HOMEBREW_NO_INSTALL_FROM_API=1` is in effect and that the taps are checked out at the old commits.

Tested coverage: jq, git, curl, ripgrep, fzf, htop, tmux, wget, python@3.12, imagemagick and ffmpeg
all have Intel bottles. A few formulae (such as `hello` and `python@3.12`) even carry a `sequoia` tag
while most only have `sonoma` — either works. `node` has no Intel bottle in the pinned snapshot; use
the official tarball or nvm instead.

## Caveats

**1. Do not run `brew update` or `brew upgrade`**

They move the taps back to master, which puts you straight back into "no Intel bottles". To upgrade a
single package, find a newer core commit and `git checkout` it manually.

**2. Reinstalling can drag the version back**

Running `install.sh` again (even the old copy) resets brew to HEAD; run `git checkout 6.0.22` again
afterwards.

**3. `brew doctor` still reports the Intel warning**

Expected, ignore it. It comes from `check_for_unsupported_macos` in
`Library/Homebrew/extend/os/mac/diagnostic.rb` and only fires before `install` / `reinstall` /
`upgrade` (`Diagnostic.checks(:supported_configuration_checks)`). It does not affect functionality.

**4. When to switch to MacPorts**

Homebrew recommends the migration for Intel users. Consider it if:

- the pinned snapshot still lacks a formula you need
- you need to track the newest versions closely
- a package has to be built from source and keeps failing

MacPorts still ships binaries for Intel macOS.

## Rollback

```bash
git -C /usr/local/Homebrew checkout master && brew update
rm -rf /usr/local/Homebrew/Library/Taps/homebrew
unset HOMEBREW_NO_INSTALL_FROM_API
```

Back to the official 7.x state (that is, "no Intel bottles").
