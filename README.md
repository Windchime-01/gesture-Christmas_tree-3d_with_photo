# 手势圣诞树 · 3D 粒子圣诞树

线上地址：https://windchime-01.github.io/gesture-Christmas_tree-3d_with_photo/

## 这是什么

**部署仓库**。根目录 `index.html` 是 esbuild 打包后的单文件产物（1.4 MB），Three.js 与 MediaPipe 已内联，**不依赖任何 CDN**。

配套资源：

| 路径 | 内容 |
|---|---|
| `wasm/` | MediaPipe 手势识别运行时（simd / 非 simd 双版本） |
| `hand_landmarker.task` | 手部关键点模型，7.8 MB |
| `images/manifest.json` | 照片清单占位 |
| `assets/og-image.png` | 分享卡片图 |

## 为什么根目录是产物而不是源码

`js/` 与 `css/` 是重构前的源码存档（最后版本 `d5e6ebf`）。那套代码通过 importmap 从 `cdn.jsdelivr.net` 加载 Three.js 与 MediaPipe，国内网络直连该 CDN 会 TLS 失败，页面白屏。

因此线上换成完全自包含的打包产物。源码需要时从 `d5e6ebf` 取。

## 更新方式

1. 本地构建，得到 `index.html` + `wasm/` + `hand_landmarker.task`
2. 覆盖到仓库根目录
3. 推送 `main`，GitHub Actions 自动部署（`.github/workflows/deploy-pages.yml`）

## 移动端行为

- iOS 不存在 `Element.requestFullscreen`，点「全屏观看」会弹出「添加到主屏幕」的指引卡
- 录制结果走页内面板 + 系统分享保存，不依赖 `window.open` 自动下载
- 音频轨道被浏览器禁止，录制为无声视频（避免 Web Audio 反馈回路）

## 许可

见 `LICENSE`。原始项目来自 [timo8848](https://github.com/timo8848)。
