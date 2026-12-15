# PMKT Image Studio

**English** · [繁體中文](./README.zh-TW.md) · [简体中文](./README.zh-CN.md) · [日本語](./README.ja.md) · [한국어](./README.ko.md) · [Español](./README.es.md)

**One photo. A square post, a vertical Story, and a wide thumbnail.**

Crop, resize, and convert images right in your browser. Open the editor without an account or installation. Your photos stay on your device.

**[Open the editor →](https://image-crop-ten.vercel.app/)**

[![Adjusting a sunset with the eight crop handles and composition grid in PMKT Image Studio](./docs/images/workspace.png)](https://image-crop-ten.vercel.app/)

## Turn one photo into a campaign

The editor uses Traditional Chinese. The guide below includes the button labels.

1. Drag in a JPG, PNG, or WebP file. Add several at once and switch between thumbnails. Each photo keeps its own edits in this tab.
2. Choose **自由裁切** (Free crop). Drag a corner to frame the subject, then select **套用裁切** (Apply). Need more sky? Open the crop tool again and pull the top edge back up.
3. Pick **Instagram 貼文** for a square post. Zoom in and drag to reposition the subject. Select **匯出圖片** (Export) to download the current image.
4. Switch to **YouTube 縮圖**, reframe, and export again. The dimensions in each filename make the two versions easy to tell apart.

`Sunset-1080x1080.png` · `Sunset-1280x720.png`

> Download each version before closing or refreshing the tab. The editor keeps your work in memory for this session.

## Built-in sizes

| Preset | px |
| --- | ---: |
| Instagram post | 1080 × 1080 |
| Instagram Story | 1080 × 1920 |
| Facebook post | 1200 × 630 |
| LinkedIn banner | 1584 × 396 |
| YouTube thumbnail | 1280 × 720 |

Set a custom width and height, lock the aspect ratio, rotate, flip, or zoom from 1% to 250%. Choose PNG for transparency or adjust the quality for JPG and WebP.

## Run locally

React 19, TypeScript, Vite, and the Canvas API. The app runs entirely in the browser.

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

[Development notes in Traditional Chinese](./dev.md) · [CMD - Rain Lin](https://github.com/smallma)
