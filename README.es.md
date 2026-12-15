# PMKT Image Studio

[English](./README.md) · [繁體中文](./README.zh-TW.md) · [简体中文](./README.zh-CN.md) · [日本語](./README.ja.md) · [한국어](./README.ko.md) · **Español**

**Una foto para una publicación cuadrada, una historia vertical y una miniatura panorámica.**

Recorta, cambia el tamaño y convierte imágenes en el navegador. Las fotos se procesan en tu dispositivo. No necesitas instalar nada ni crear una cuenta.

**[Abrir el editor →](https://image-crop-ten.vercel.app/)**

[![Recorte de un atardecer con ocho controles y una cuadrícula en PMKT Image Studio](./docs/images/workspace.png)](https://image-crop-ten.vercel.app/)

## Prepara dos versiones de una foto

La interfaz está en chino tradicional. La guía incluye los nombres de los botones tal como aparecen en pantalla.

1. Arrastra uno o varios archivos JPG, PNG o WebP al editor. Cambia de foto con las miniaturas de la izquierda. Cada imagen conserva sus propios ajustes.
2. Pulsa **自由裁切** (recorte libre), arrastra las esquinas y pulsa **套用裁切** (aplicar). ¿Quieres que se vea más cielo? Vuelve a abrir el recorte y sube el borde superior.
3. Elige **Instagram 貼文**, amplía la foto y arrástrala para ajustar el encuadre. Pulsa **匯出圖片** (exportar) para descargar la versión cuadrada.
4. Cambia a **YouTube 縮圖**, ajusta el encuadre y vuelve a exportar. Las dimensiones en el nombre de cada archivo te ayudan a distinguir las versiones.

`Sunset-1080x1080.png` · `Sunset-1280x720.png`

> Se exporta una imagen a la vez. Descarga cada versión antes de cerrar o recargar la pestaña, ya que los cambios solo se conservan durante la sesión.

## Tamaños disponibles

| Uso | px |
| --- | ---: |
| Publicación de Instagram | 1080 × 1080 |
| Historia de Instagram | 1080 × 1920 |
| Publicación de Facebook | 1200 × 630 |
| Banner de LinkedIn | 1584 × 396 |
| Miniatura de YouTube | 1280 × 720 |

También puedes definir el ancho y el alto, bloquear las proporciones, girar, voltear y ajustar el zoom del 1 % al 250 %. Elige PNG para conservar la transparencia o ajusta la calidad en JPG y WebP.

## Ejecución local

La aplicación usa React 19, TypeScript, Vite y la API Canvas. Todo se ejecuta en el navegador, sin servidor de procesamiento.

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

[Guía de desarrollo en chino tradicional](./dev.md) · [CMD - Rain Lin](https://github.com/smallma)
