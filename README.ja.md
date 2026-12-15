# PMKT Image Studio

[English](./README.md) · [繁體中文](./README.zh-TW.md) · [简体中文](./README.zh-CN.md) · **日本語** · [한국어](./README.ko.md) · [Español](./README.es.md)

**1枚の写真から、正方形の投稿も、縦長のストーリーズも、横長のサムネイルも。**

ブラウザで写真を切り抜き、サイズや形式を変更できます。登録もインストールも不要です。画像はお使いの端末内で処理されます。

**[エディターを開く →](https://image-crop-ten.vercel.app/)**

[![PMKT Image Studio の8つのハンドルとグリッドで夕景を切り抜く画面](./docs/images/workspace.png)](https://image-crop-ten.vercel.app/)

## 同じ写真から2種類の画像を作る

画面は繁体字中国語です。以下の手順では画面上のボタン名を併記しています。

1. JPG、PNG、WebP の画像をドラッグします。複数の写真をまとめて開いても、左側のサムネイルで切り替えるたびに各写真の編集内容が復元されます。
2. 「**自由裁切**」（切り抜き）を開き、四隅をドラッグして「**套用裁切**」（適用）を押します。空をもう少し広く入れたいときは、再び切り抜きを開いて上辺を引き上げます。
3. 「**Instagram 貼文**」を選び、拡大した写真をドラッグして構図を整えます。「**匯出圖片**」（書き出し）で正方形の画像を保存します。
4. 「**YouTube 縮圖**」に切り替え、構図を調整してもう一度書き出します。ファイル名にサイズが入るので、納品時にも見分けられます。

`Sunset-1080x1080.png` · `Sunset-1280x720.png`

> 書き出しは選択中の1枚ずつです。編集内容はタブを閉じたり再読み込みしたりすると失われるため、先に各画像を保存してください。

## サイズのプリセット

| 用途 | px |
| --- | ---: |
| Instagram 投稿 | 1080 × 1080 |
| Instagram ストーリーズ | 1080 × 1920 |
| Facebook 投稿 | 1200 × 630 |
| LinkedIn バナー | 1584 × 396 |
| YouTube サムネイル | 1280 × 720 |

幅と高さの指定、縦横比の固定、回転、反転、1%〜250% のズームに対応。背景を透過するなら PNG、画質を調整するなら JPG または WebP を選びます。

## ローカルで起動する

React 19、TypeScript、Vite、Canvas API を使用しています。バックエンドは不要です。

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

[開発ガイド（繁体字中国語）](./dev.md) · [CMD - Rain Lin](https://github.com/smallma)
