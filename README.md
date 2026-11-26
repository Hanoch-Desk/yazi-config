# yazi-config

我的 [Yazi](https://github.com/sxyazi/yazi) 配置（WSL2 / Ubuntu）：`yazi.toml` + `keymap.toml` + `theme.toml` + `init.lua` + `package.toml`。

实测环境：Yazi `26.9.1` · Ubuntu `26.04.1 LTS` (WSL2) · Windows Terminal `1.25.3131.0`。
WT 1.22.10352.0 起内置 Sixel，所以图片/视频缩略图开箱可用，**不需要** chafa / Überzug++ / WezTerm ssh。

## Install

```sh
# 1. 装 yazi —— 走官方 APT 源，Ubuntu 自带仓库的版本太旧
curl -fsSL https://yazi-rs.github.io/builds/yazi-keyring.gpg \
  | sudo tee /usr/share/keyrings/yazi-keyring.gpg >/dev/null
echo "deb [signed-by=/usr/share/keyrings/yazi-keyring.gpg] https://yazi-rs.github.io/builds/ stable main" \
  | sudo tee /etc/apt/sources.list.d/yazi.list
sudo apt update && sudo apt install -y yazi

# 2. 克隆配置（仓库直接放在 Yazi 的配置目录里，和 zsh-config 同一套路）
git clone https://github.com/Hanoch-Desk/yazi-config.git ~/.config/yazi

# 3. 还原插件与 flavor（版本由 package.toml 锁定，装完即与作者环境一致）
cd ~/.config/yazi && ya pkg install
```

## 依赖

```sh
sudo apt install -y file ffmpeg 7zip jq poppler-utils fd-find ripgrep fzf zoxide imagemagick
# Ubuntu 里 fd 叫 fdfind，Yazi 认的是 fd
sudo ln -sf "$(command -v fdfind)" /usr/local/bin/fd
```

缺这些只会少功能，不会起不来：`ffmpeg` → 视频缩略图，`7zip` → 压缩包内预览，
`poppler-utils` → PDF 预览，`imagemagick` → 图片缩放。

## 配置要点

- `[opener]` 打开/定位都走 Windows 侧 Explorer：`explorer.exe "$(wslpath -w %s1)"`。
  WSL 自带 `xdg-open` 没有 `mimeinfo.cache`，不可靠，所以放在第二条备用。
- `[mgr]` 排序 `natural` + 目录优先 + `size` linemode；`show_symlink = true` 显示链接目标。
- `[preview]` 把 `max_width` / `max_height` 从默认 600×900 放宽到 1000×1000，大图不再糊。
- 插件 5 个：`full-border`（圆角全边框）、`smart-enter`、`smart-paste`、`toggle-pane`、`chmod`。
- 配色：`catppuccin-mocha`（暗）/ `catppuccin-latte`（亮），跟随 `[flavor]` 自动切换。

## 键位补充（在默认之上新增）

| 键 | 作用 |
| --- | --- |
| `l` | 进入目录，或打开文件（smart-enter） |
| `p` | 粘贴到悬停的目录（smart-paste） |
| `T` | 显示/隐藏预览栏（toggle-pane min-preview） |
| `c m` | 修改权限（chmod） |
| `g L` | 跳到 `~/lab` |
| `g D` | 跳到 `~/dotfiles` |
| `g W` | 跳到 `/mnt/c/Users/Hanoc` |

其余全部沿用 Yazi 默认：`z` = fzf 跳转、`Z` = zoxide、`s`/`S` = fd/rg 搜索、
`~` 或 `<F1>` = 帮助、`,` 组排序、`m` 组 linemode。

## 为什么不提交 plugins/ 和 flavors/

它们是 `ya pkg` 的产物，`package.toml` 已经按 `rev` + `hash` 精确锁定版本，
`ya pkg install` 能一字不差地还原（`flavors/` 单独就 1.6 MB）。
如果你想要离线可用的完整快照，删掉 `.gitignore` 里这两行再提交即可。
