# Práctica 1.1 — exportación de Figma

Contenido:
- `figma-data.json`: árbol completo de cada página (frames, auto layout, tamaños, textos con tipografía, colores, variables enlazadas, componentes, interacciones del prototipo).
- `variables.json`: colecciones y variables.
- `imagenes/`: imágenes de relleno originales (ver `imagenes` en figma-data.json para saber dónde se usan).
- `iconos/`: iconos/logos en SVG.
- `capturas/`: PNG de cada frame como referencia visual.

## Páginas
- **Prototipo desktop**: Inicio (1440×1239), Formulario (1440×1115)
- **Prototipo móvil**: Inicio · Móvil 390 (390×844), Formulario · Móvil 390 (390×844)
- **Sistema de diseño**: Sistema de diseño (808×570), Line 1 (150×0), Line 5 (150×0), Line 4 (174×0), Line 3 (150×0), Line 2 (150×0)
- **Muro de inspiración**: landing-page-template-tattoo-artist_23-2148631781 1 (448×252), images 1 (350×400), tatuaje-salon-tema 1 (471×294), images 2 (360×436), images 3 (537×303), moodboard 1 (475×349)

## Variables

### Colores (modos: Mode 1, Mode 2, Mode 3)

| Variable | Tipo | Valor |
|---|---|---|
| color/Primarios/black | COLOR | Mode 1: #0d0d0d<br>Mode 2: #ffffff<br>Mode 3: #ffffff |
| color/Secundarios/Dark gray | COLOR | Mode 1: #1f1f1f<br>Mode 2: #ffffff<br>Mode 3: #ffffff |
| color/Primarios/NeonGreen | COLOR | Mode 1: #39ff88<br>Mode 2: #ffffff<br>Mode 3: #ffffff |
| color/Fondo/Background | COLOR | Mode 1: #0d0d0d<br>Mode 2: #ffffff<br>Mode 3: #ffffff |
| color/Fondo/Surface | COLOR | Mode 1: #1f1f1f<br>Mode 2: #ffffff<br>Mode 3: #ffffff |
| color/Secundarios/Off White | COLOR | Mode 1: #f5f5f5<br>Mode 2: #ffffff<br>Mode 3: #ffffff |
| color/Texto/Text | COLOR | Mode 1: #0d0d0d<br>Mode 2: #ffffff<br>Mode 3: #ffffff |
| color/Boton/Default | COLOR | Mode 1: → color/Primarios/NeonGreen<br>Mode 2: #ffffff<br>Mode 3: #ffffff |
| color/Boton/Over | COLOR | Mode 1: #2ed972<br>Mode 2: #ffffff<br>Mode 3: #ffffff |
| color/Boton/Pressed | COLOR | Mode 1: #1fa855<br>Mode 2: #ffffff<br>Mode 3: #ffffff |
| Input | COLOR | Mode 1: #c4c4c4<br>Mode 2: #ffffff<br>Mode 3: #ffffff |
| color/input/input | COLOR | Mode 1: #4c4c4c<br>Mode 2: #ffffff<br>Mode 3: #ffffff |

### Tipografía (modos: Mode 1)

| Variable | Tipo | Valor |
|---|---|---|
| FontFamily/Encabezado | STRING | "syne" |
| FontFamily/Parrafo | STRING | "inter" |
| FontSize/h1 | FLOAT | 48 |
| FontSize/h2 | FLOAT | 32 |
| FontSize/body | FLOAT | 16 |
| FontSize/Buttton | FLOAT | 16 |
| FontSize/Cartas | FLOAT | 14 |

### Componentes (modos: Mode 1)

| Variable | Tipo | Valor |
|---|---|---|
| Icono/sm | FLOAT | 16 |
| Icono/md | FLOAT | 24 |
| Icono/lg | FLOAT | 32 |
| Icono/SistemaDiseño | FLOAT | 82 |
| Bordes/sm | FLOAT | 4 |
| Bordes/md | FLOAT | 8 |
| Bordes/lg | FLOAT | 16 |

### Layout (modos: Mode 1)

| Variable | Tipo | Valor |
|---|---|---|
| Grid/Columns | FLOAT | 12 |
| Grid/ColumnsWidht | FLOAT | 75 |
| Grid/ColumGrap | FLOAT | 20 |
| Padding/xs | FLOAT | 4 |
| Padding/sm | FLOAT | 8 |
| Padding/md | FLOAT | 16 |
| Padding/lg | FLOAT | 24 |
| Padding/xl | FLOAT | 32 |

## Estilos de texto
- Text: Inter Bold 36px

## Imágenes
- `imagenes/ff8fd7f3a3.png` → Prototipo desktop > image 1; Prototipo desktop > image 1; Prototipo móvil > image 1; Prototipo móvil > image 1; Sistema de diseño > image 1
- `imagenes/4cd6eab2ae.png` → Prototipo desktop > Imagen principal / Tatuaje; Prototipo móvil > Imagen principal / Tatuaje
- `imagenes/d9d1dcab71.png` → Prototipo desktop > Imagen secundaria / Estudio; Prototipo móvil > Imagen secundaria / Estudio
- `imagenes/726313f7eb.png` → Prototipo desktop > Imagen secundaria / Tatuador; Prototipo móvil > Imagen secundaria / Tatuador
- `imagenes/2865dca640.png` → Prototipo desktop > retrato; Prototipo móvil > retrato
- `imagenes/4e45febce1.png` → Prototipo desktop > retrato; Prototipo móvil > retrato
- `imagenes/6855c5f3bf.png` → Prototipo desktop > retrato; Prototipo móvil > retrato
- `imagenes/7ee079e590.png` → Muro de inspiración > landing-page-template-tattoo-artist_23-2148631781 1
- `imagenes/d4623190c2.jpg` → Muro de inspiración > images 1
- `imagenes/9dc97ea475.jpg` → Muro de inspiración > tatuaje-salon-tema 1
- `imagenes/a91eab2dac.jpg` → Muro de inspiración > images 2
- `imagenes/8da0aa7df1.jpg` → Muro de inspiración > images 3
- `imagenes/6bdce54124.png` → Muro de inspiración > moodboard 1

## Iconos SVG
- `iconos/icono-de-calendario_I98-8-63-4.svg` (24×24)
- `iconos/vector_89-49.svg` (24×29)
- `iconos/instagram_89-55.svg` (24×24)
- `iconos/x_89-57.svg` (24×24)
- `iconos/facebook_89-59.svg` (32×32)
- `iconos/icono-de-calendario_I65-40-63-4.svg` (24×24)
- `iconos/instagram_89-105.svg` (24×24)
- `iconos/facebook_89-109.svg` (32×32)
- `iconos/icono-de-calendario_I123-22-63-4.svg` (24×24)
- `iconos/icon-calendar_46-269.svg` (30×30)
- `iconos/instagram_35-252.svg` (24×24)
- `iconos/x_35-254.svg` (24×24)
- `iconos/facebook_35-256.svg` (32×32)
- `iconos/icono-de-calendario_63-4.svg` (24×24)
- `iconos/icono-de-calendario_63-9.svg` (24×24)
