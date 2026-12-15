# 枳枳的圣诞树 · 网页版

这是「枳枳的圣诞树」的公网静态网页版，源码与资源全部位于本仓库根目录，可直接由 GitHub Pages 提供。

- 入口：`index.html`
- 浏览器主脚本：`main.jsbundle`（浏览器 IIFE JS；与 iOS 安装包内的 Hermes `main.jsbundle` 不是同一种文件）
- 背景音乐：`audio/bgm.mp3`（Ikson · Christmas）
- 主屏幕图标与 manifest：`apple-touch-icon.png`、`icon-512.png`、`manifest.webmanifest`

## 使用

1. 在 iPhone Safari 打开本项目 Pages 地址。
2. 点「点击任意处，拆开这份礼物」进入；背景音乐由这次点击或左下角常驻的「点击播放 BGM」按钮触发。
3. 建议把手机横过来使用。
4. 添加到主屏幕：Safari 分享按钮 → 添加到主屏幕。

资源全部使用 `./` 相对路径；BGM 与脚本均从本仓库同源加载，不依赖外部 CDN。

本页面的字体、手势模型等其他内联 data URI 来源于 `offline.html`。构建方式与验证结果见项目主仓库 `zhizi-xmas-ios` 的 `docs/10-web-https.md` 与 `docs/evidence/web-verify.json`。
