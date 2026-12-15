# PMKT Image Studio

[English](./README.md) · **繁體中文** · [简体中文](./README.zh-CN.md) · [日本語](./README.ja.md) · [한국어](./README.ko.md) · [Español](./README.es.md)

**一張主視覺，做出方形貼文、直式限動和橫式縮圖。**

把照片拖進瀏覽器，就能裁切、調整尺寸、轉換格式。免安裝、免註冊，圖片只在你的裝置上處理。

**[立即開始編輯 →](https://image-crop-ten.vercel.app/)**

[![在 PMKT Image Studio 中用八個控制點和九宮格裁切夕陽照片](./docs/images/workspace.png)](https://image-crop-ten.vercel.app/)

## 用同一張圖做兩個版本

編輯器使用繁體中文。

1. 拖入 JPG、PNG 或 WebP 圖片。一次加入多張也可以，點左側縮圖就能切換，每張圖都會保留各自的編輯設定。
2. 點「**自由裁切**」，拖曳四角框住主體，再按「**套用裁切**」。想多留一點天空？重新開啟裁切框，把上緣往外拉就能找回來。
3. 選「**Instagram 貼文**」，放大後拖曳圖片調整構圖，按「**匯出圖片**」下載方形版本。
4. 切到「**YouTube 縮圖**」，重新構圖後再匯出一次。檔名會自動帶上尺寸，交稿時一眼就能分辨兩個版本。

`Sunset-1080x1080.png` · `Sunset-1280x720.png`

> 每次匯出的是目前選取的圖片。編輯進度只保留在這個分頁，重新整理或關閉前記得下載各個版本。

## 內建社群尺寸

| 用途 | px |
| --- | ---: |
| Instagram 貼文 | 1080 × 1080 |
| Instagram 限時動態 | 1080 × 1920 |
| Facebook 貼文 | 1200 × 630 |
| LinkedIn 橫幅 | 1584 × 396 |
| YouTube 縮圖 | 1280 × 720 |

也能自訂寬高、鎖定比例、旋轉、翻轉，或在 1% 到 250% 之間縮放。需要透明背景可選 PNG，JPG 和 WebP 可調整畫質。

## 本機開發

使用 React 19、TypeScript、Vite 和 Canvas API，圖片處理全程在瀏覽器完成，無需後端。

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

[開發接手文件](./dev.md) · [CMD - Rain Lin](https://github.com/smallma)
