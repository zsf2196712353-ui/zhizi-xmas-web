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

资源全部使用 `./` 相对路径；BGM 与脚本均从本仓库同源加载，不依赖外部 CDN。`index.html` 约 217 KB，首次进入只请求 HTML、`main.jsbundle`（约 736 KB）、BGM 和 manifest，不加载约 22 MB 的摄像头手势模型；因此网页版隐藏了手势按钮，其余树体、祝福、烟花、雪橇、下雪、许愿、相册、贺卡、设置与 App 一致。

字体与样式内联在 `index.html` 中，BGM 为独立 `audio/bgm.mp3`。浏览器对 `.jsbundle` 可能返回 `application/octet-stream`，所以页面用同源 `fetch('./main.jsbundle')` 取回后以 `text/javascript` 的 Blob URL 执行。构建方式与实测结果见项目主仓库 `zhizi-xmas-ios` 的 `docs/10-web-https.md` 与 `docs/evidence/web-verify.json`。
