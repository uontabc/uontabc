<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="assets/header-light.svg" />
  <img alt="uontabc — NixOS, Wayland &amp; Systems" src="assets/header-light.svg" width="100%" />
</picture>

<p align="center">
  <a href="https://github.com/uontabc/nixos-config"><img src="https://img.shields.io/badge/NixOS-nixos--unstable-0969da?style=flat-square&logo=nixos&logoColor=white" alt="NixOS" /></a>
  <img src="https://img.shields.io/badge/Wayland-Niri-24292f?style=flat-square&logo=wayland&logoColor=white" alt="Niri" />
  <img src="https://img.shields.io/badge/Editor-Nixvim%20%2F%20VS%20Code-0969da?style=flat-square&logo=neovim&logoColor=white" alt="Neovim & VS Code" />
  <img src="https://img.shields.io/badge/Lang-Nix%20%C2%B7%20Rust%20%C2%B7%20C%2FC%2B%2B-24292f?style=flat-square&logo=rust&logoColor=white" alt="Nix, Rust, C/C++" />
  <a href="https://uontabc.cachix.org"><img src="https://img.shields.io/badge/Cachix-uontabc-0969da?style=flat-square&logo=nixos&logoColor=white" alt="Cachix" /></a>
</p>

## System & Environment

| Layer | Setup |
| --- | --- |
| **OS & Nix** | [NixOS](https://github.com/uontabc/nixos-config) (`nixos-unstable`, Lix) — `studio` 物理机桌面 & `core` NixOS-WSL |
| **Desktop** | Niri (Wayland) · Ashell · Fuzzel · Ghostty · Swaylock · Kanshi |
| **Shell & CLI** | Zsh · Starship · Yazi · Zellij · `nh` · `direnv` · `nix-index` + `comma` |
| **Editors** | Neovim (`nixvim`, `github_light_default`, `image.nvim`) · VS Code (`GitHub Light Default`) |
| **Theme & IME** | GitHub Light Default (`#0969da`) · `adw-gtk3` · `Tela-light` · Fcitx5 + Rime 万象 |
| **Browsers** | Zen Browser Beta · [Bay Browser](https://github.com/uontabc/bay-browser.nix) |
| **Storage & Security** | Disko + Btrfs 无状态根 (`preservation` + `btrbk`) · `vaultix` (YubiKey) · Lanzaboote |

## Projects

| Repository | Description |
| --- | --- |
| **[`uontabc/nixos-config`](https://github.com/uontabc/nixos-config)** | 双主机 NixOS Flake 配置（`studio` Niri + Btrfs Impermanence + Vaultix / `core` NixOS-WSL），每日 CI 自动更新 |
| **[`uontabc/bay-browser.nix`](https://github.com/uontabc/bay-browser.nix)** | Bay Browser 独立 Nix Flake，每日自动追踪上游 Linux 发行版并缓存至 `uontabc.cachix.org` |
| **[`uontabc/RKDevelopTool-GUI.nix`](https://github.com/uontabc/RKDevelopTool-GUI.nix)** | Rockchip 瑞芯微烧录工具 GUI 的 Nix Flake 打包、冒烟测试与 Cachix 自动构建 |
| **[`uontabc/wallpapers`](https://github.com/uontabc/wallpapers)** | 桌面壁纸合集 |

## Recent Activity

<!-- RECENT-ACTIVITY:START -->
| Repository | Latest Commit | Date |
| --- | --- | --- |
| [`uontabc/RKDevelopTool-GUI.nix`](https://github.com/uontabc/RKDevelopTool-GUI.nix) | [`7158b00`](https://github.com/uontabc/RKDevelopTool-GUI.nix/commit/7158b00bf53910bed301f88992014222846e877b) chore: update flake.lock (2026-12-17) | 2026-12-17 |
| [`uontabc/bay-browser.nix`](https://github.com/uontabc/bay-browser.nix) | [`c4705f6`](https://github.com/uontabc/bay-browser.nix/commit/c4705f6cd5a798d7c546daf7c58d6a7b2cf056ea) chore: update bay-browser (1.0.1) and flake.lock (2026-12-17) | 2026-12-17 |
| [`uontabc/nixos-config`](https://github.com/uontabc/nixos-config) | [`0289aef`](https://github.com/uontabc/nixos-config/commit/0289aef5f956b345949e3fa466a853bbb08498d6) theme: switch palette and editors to GitHub Light Default | 2026-12-16 |
| [`uontabc/wallpapers`](https://github.com/uontabc/wallpapers) | [`7ac040a`](https://github.com/uontabc/wallpapers/commit/7ac040a45feb1643db983ad2b43f5b857fcd7c92) wallpapers push | 2026-11-13 |
| [`uontabc/iStoreOS-RK3399`](https://github.com/uontabc/iStoreOS-RK3399) | [`136e226`](https://github.com/uontabc/iStoreOS-RK3399/commit/136e2266bdc9809d68a9dfd6813d545a20cda540) Merge pull request #1 from uontabc/fix/release-contents-write-20260927 | 2026-09-26 |
<!-- RECENT-ACTIVITY:END -->

## GitHub Stats

<p align="center">
  <a href="https://github.com/uontabc">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api?username=uontabc&show_icons=true&hide_rank=true&title_color=58a6ff&icon_color=58a6ff&text_color=e6edf3&bg_color=0d1117&border_color=30363d&border_radius=10" />
      <source media="(prefers-color-scheme: light)" srcset="https://github-readme-stats.vercel.app/api?username=uontabc&show_icons=true&hide_rank=true&title_color=0969da&icon_color=0969da&text_color=1f2328&bg_color=ffffff&border_color=d0d7de&border_radius=10" />
      <img alt="uontabc GitHub Stats" src="https://github-readme-stats.vercel.app/api?username=uontabc&show_icons=true&hide_rank=true&title_color=0969da&icon_color=0969da&text_color=1f2328&bg_color=ffffff&border_color=d0d7de&border_radius=10" height="168" />
    </picture>
  </a>
  <a href="https://github.com/uontabc">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com/?user=uontabc&background=0d1117&border=30363d&stroke=30363d&ring=58a6ff&fire=58a6ff&currStreakNum=e6edf3&sideNums=e6edf3&currStreakLabel=58a6ff&sideLabels=8b949e&dates=8b949e&border_radius=10" />
      <source media="(prefers-color-scheme: light)" srcset="https://streak-stats.demolab.com/?user=uontabc&background=ffffff&border=d0d7de&stroke=d0d7de&ring=0969da&fire=0969da&currStreakNum=1f2328&sideNums=1f2328&currStreakLabel=0969da&sideLabels=57606a&dates=656d76&border_radius=10" />
      <img alt="uontabc GitHub Streak" src="https://streak-stats.demolab.com/?user=uontabc&background=ffffff&border=d0d7de&stroke=d0d7de&ring=0969da&fire=0969da&currStreakNum=1f2328&sideNums=1f2328&currStreakLabel=0969da&sideLabels=57606a&dates=656d76&border_radius=10" height="168" />
    </picture>
  </a>
</p>
