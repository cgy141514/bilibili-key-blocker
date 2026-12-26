# 更新日志

本项目的所有重要改动都会记录在此文件。

格式参考 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.1.0/)，版本号遵循[语义化版本](https://semver.org/lang/zh-CN/)。

## [未发布]

## [0.1.3] - 2026-12-26

### 变更

- 许可证由 MIT 变更为 MITNC-1.1（MIT + No Capture License），并同步更新脚本许可声明；脚本功能与用途不变。

## [0.1.2] - 2026-10-31

### 修复

- 黑夜模式下滚动条及其周边区域仍为白色的问题
  - 给面板按主题显式声明 `color-scheme`（黑夜 `dark`、白天 `light`），让浏览器原生滚动条随面板主题渲染，而不再受宿主页面（B 站）深浅色影响
  - 自定义滚动条滑块、轨道及相邻容器背景：黑夜用半透明白色系、白天用半透明黑色系，同时覆盖 Firefox（`scrollbar-color`）与 Chrome / Safari（`::-webkit-scrollbar`）

## [0.1.1] - 2026-10-07

### 修复

- 面板内滚动到顶部 / 底部后继续滚动，不再穿透并带动 B 站页面滚动
  - CSS 加 `overscroll-behavior: contain` 断开滚动链
  - 额外拦截面板区域内的 `wheel` 事件，标题栏、按钮区等不可滚动区域也不会带动页面

## [0.1.0] - 2026-10-07

首次发布。

### 新增

- 支持 20 个 B 站播放页快捷键的逐项禁用，顺序与B站「快捷键说明」一致：
  `Q` `W` `E` `R` `G` `Space` `→` `←` `↑` `↓` `Esc` 媒体键 `play/pause` `F` `[` `]` `Enter` `D` `M` `Shift + 1` `Shift + 2`
- 页面内设置面板：可折叠、可拖动、记忆位置与折叠状态
- 「全部禁用 / 全部启用」批量开关
- 白天 / 黑夜 / 跟随系统三种主题；跟随系统时实时响应系统深浅色变化
- 在输入框、弹幕框、评论区打字时自动放行；`Enter` 例外，勾选后弹幕框内也无法发送

### 说明

- 首次发布

[未发布]: https://github.com/cgy141514/bilibili-key-blocker/compare/v0.1.2...HEAD
[0.1.2]: https://github.com/cgy141514/bilibili-key-blocker/releases/tag/v0.1.2
[0.1.1]: https://github.com/cgy141514/bilibili-key-blocker/releases/tag/v0.1.1
[0.1.0]: https://github.com/cgy141514/bilibili-key-blocker/releases/tag/v0.1.0
