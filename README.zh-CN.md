# PMKT Image Studio

[English](./README.md) · [繁體中文](./README.zh-TW.md) · **简体中文** · [日本語](./README.ja.md) · [한국어](./README.ko.md) · [Español](./README.es.md)

**一张主视觉，适配方形帖子、竖版快拍和横版视频封面。**

直接在浏览器里裁剪图片、调整尺寸、转换格式。无需注册或安装，照片只在你的设备上处理。

**[打开编辑器 →](https://image-crop-ten.vercel.app/)**

[![在 PMKT Image Studio 中用八个控制点和九宫格裁剪日落照片](./docs/images/workspace.png)](https://image-crop-ten.vercel.app/)

## 用同一张照片做两个版本

编辑器使用繁体中文，下方保留了界面中的按钮名称。

1. 拖入 JPG、PNG 或 WebP 图片。可以一次添加多张，点击左侧缩略图切换，每张图片都有独立的编辑设置。
2. 点击「**自由裁切**」，拖动四角框住主体，再点「**套用裁切**」。想多保留一点天空？重新打开裁剪框，把上边缘往外拉就能找回来。
3. 选择「**Instagram 貼文**」，放大后拖动图片调整构图，点击「**匯出圖片**」下载方形版本。
4. 切换到「**YouTube 縮圖**」，调整构图后再次导出。文件名自动带上尺寸，交付时很容易区分两个版本。

`Sunset-1080x1080.png` · `Sunset-1280x720.png`

> 每次导出当前选中的图片。编辑进度只保留在这个标签页中，刷新或关闭前请下载各个版本。

## 内置社交平台尺寸

| 用途 | px |
| --- | ---: |
| Instagram 帖子 | 1080 × 1080 |
| Instagram 快拍 | 1080 × 1920 |
| Facebook 帖子 | 1200 × 630 |
| LinkedIn 横幅 | 1584 × 396 |
| YouTube 视频封面 | 1280 × 720 |

支持自定义宽高、锁定比例、旋转、翻转和 1% 到 250% 缩放。需要透明背景可选 PNG，JPG 和 WebP 可调节画质。

## 本地开发

使用 React 19、TypeScript、Vite 和 Canvas API，图片处理全部在浏览器中完成，无需后端。

```bash
git clone https://github.com/smallma/image-crop.git
cd image-crop
npm install
npm run dev
```

```bash
npm run lint
npm run build
npm run preview
```

[开发文档（繁体中文）](./dev.md) · [CMD - Rain Lin](https://github.com/smallma)
