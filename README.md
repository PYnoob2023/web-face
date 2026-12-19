# 3D 人脸点云 · Web Face Point Cloud

**在线体验 / Live Demo:** https://pynoob2023.github.io/web-face/

基于 Three.js（WebGL）与 MediaPipe Face Mesh 的实时 3D 人脸点云网页实验：单文件零构建，在浏览器本地通过摄像头实时渲染自适应居中的三维人脸点云。

A single-file, zero-build real-time 3D face point cloud web experiment built with Three.js (WebGL) and MediaPipe Face Mesh. Camera frames are processed entirely locally in the browser.

---

## 功能特性 / Features

- **实时 3D 点云渲染**：结合 MediaPipe Face Mesh 面部关键点与 Three.js WebGL 实时绘制三维人脸点云。
- **自适应居中与缩放**：根据桌面端/移动端屏幕与视口尺寸自动计算点云缩放与居中偏移，并显示实时 FPS 与分辨率信息。
- **交互控制 / Controls**：
  - 拖动（Drag）：旋转点云视角
  - 滚轮 / 双指缩放（Scroll / Pinch）：调整观察距离
  - 双击（Double-click）：重置视角
- **本地隐私处理**：视频帧仅在浏览器本地推理，不上传任何图像数据。

---

## 本地预览 / Local Preview

需要通过 HTTPS 或 `localhost` 打开以启用摄像头权限：

```bash
python -m http.server 8000
```

在浏览器访问 `http://localhost:8000`，点击“开始检测”并允许摄像头权限。

> Three.js 与 MediaPipe 资源通过 CDN 加载，首次打开需保持网络连接。

## License

MIT License — see [LICENSE](LICENSE).
