# PMKT Image Studio

[English](./README.md) · [繁體中文](./README.zh-TW.md) · [简体中文](./README.zh-CN.md) · [日本語](./README.ja.md) · **한국어** · [Español](./README.es.md)

**사진 한 장으로 정사각형 게시물부터 세로 스토리, 가로 썸네일까지 만드세요.**

브라우저에서 바로 사진을 자르고 크기와 파일 형식을 바꿀 수 있습니다. 설치나 회원 가입이 필요 없고, 사진은 기기 안에서 처리됩니다.

**[편집기 열기 →](https://image-crop-ten.vercel.app/)**

[![PMKT Image Studio에서 조절점 8개와 격자선을 이용해 노을 사진을 자르는 화면](./docs/images/workspace.png)](https://image-crop-ten.vercel.app/)

## 사진 한 장으로 두 가지 버전 만들기

편집기 화면은 중국어 번체로 표시됩니다. 아래 설명에 실제 버튼 이름을 함께 적었습니다.

1. JPG, PNG 또는 WebP 파일을 끌어다 놓으세요. 여러 장을 한 번에 열고 왼쪽 썸네일로 전환해도 사진별 편집 설정이 유지됩니다.
2. **自由裁切**(자르기)를 누르고 모서리를 끌어 구도를 잡은 뒤 **套用裁切**(적용)을 누르세요. 하늘을 조금 더 넣고 싶다면 자르기를 다시 열고 위쪽 테두리를 올리면 됩니다.
3. **Instagram 貼文**을 선택하세요. 사진을 확대하고 끌어서 위치를 맞춘 다음 **匯出圖片**(내보내기)을 눌러 정사각형 이미지를 저장하세요.
4. **YouTube 縮圖**로 바꾸고 구도를 다시 잡아 내보내세요. 파일 이름에 크기가 들어가 두 버전을 쉽게 구분할 수 있습니다.

`Sunset-1080x1080.png` · `Sunset-1280x720.png`

> 선택한 사진을 한 번에 한 장씩 내보냅니다. 탭을 닫거나 새로고침하면 편집 내용이 사라지므로 먼저 각 버전을 저장하세요.

## 기본 제공 크기

| 용도 | px |
| --- | ---: |
| Instagram 게시물 | 1080 × 1080 |
| Instagram 스토리 | 1080 × 1920 |
| Facebook 게시물 | 1200 × 630 |
| LinkedIn 배너 | 1584 × 396 |
| YouTube 썸네일 | 1280 × 720 |

너비와 높이를 직접 지정하고 비율을 고정할 수 있습니다. 회전, 뒤집기, 1%~250% 확대 및 축소도 지원합니다. 투명 배경은 PNG로 저장하고, JPG와 WebP는 화질을 조절해 보세요.

## 로컬에서 실행하기

React 19, TypeScript, Vite, Canvas API를 사용합니다. 별도의 백엔드는 필요하지 않습니다.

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

[개발 문서(중국어 번체)](./dev.md) · [CMD - Rain Lin](https://github.com/smallma)
