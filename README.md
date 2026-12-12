# myHDRI

Conversor de **HDRI** para Windows. Convierte un **entorno** y un **backplate** (GIF animado, vídeo o
secuencia de imágenes) en secuencias **EXR de 32 bits** listas para iluminar con **Arnold**, con el
backplate en **TIFF**. Escala con **Real-ESRGAN** en tu tarjeta gráfica y reconstruye la luz de las
zonas quemadas (sol, fuego, lámparas). Funciona sin conexión.

## Descargar

**[⬇ Descargar la última versión](https://github.com/pabloY/myHDRI-descargas/releases/latest)**
y, en el apartado *Assets*, elige:

- **`myHDRI-Setup-v<versión>.exe`**: instalador (recomendado).
- `myHDRI-v<versión>-win-x64.zip`: versión portable; descomprímela y ejecuta `myHDRI.exe`.

### Versiones disponibles

Se conserva la última revisión de cada versión (por ejemplo, la 1.3.2 de la serie 1.3) y, además, siempre las
dos últimas versiones publicadas.

| Versión | Instalador | Portable |
|---|---|---|
| **1.3.3** (última) | [Setup-v1.3.3.exe](https://github.com/pabloY/myHDRI-descargas/releases/download/v1.3.3/myHDRI-Setup-v1.3.3.exe) | [v1.3.3-win-x64.zip](https://github.com/pabloY/myHDRI-descargas/releases/download/v1.3.3/myHDRI-v1.3.3-win-x64.zip) |
| 1.3.2 | [Setup-v1.3.2.exe](https://github.com/pabloY/myHDRI-descargas/releases/download/v1.3.2/myHDRI-Setup-v1.3.2.exe) | [v1.3.2-win-x64.zip](https://github.com/pabloY/myHDRI-descargas/releases/download/v1.3.2/myHDRI-v1.3.2-win-x64.zip) |
| 1.3.1 | [Setup-v1.3.1.exe](https://github.com/pabloY/myHDRI-descargas/releases/download/v1.3.1/myHDRI-Setup-v1.3.1.exe) | [v1.3.1-win-x64.zip](https://github.com/pabloY/myHDRI-descargas/releases/download/v1.3.1/myHDRI-v1.3.1-win-x64.zip) |
| 1.3.0 | [Setup-v1.3.0.exe](https://github.com/pabloY/myHDRI-descargas/releases/download/v1.3.0/myHDRI-Setup-v1.3.0.exe) | [v1.3.0-win-x64.zip](https://github.com/pabloY/myHDRI-descargas/releases/download/v1.3.0/myHDRI-v1.3.0-win-x64.zip) |

**Requisitos:** Windows 10 u 11 de 64 bits y una tarjeta gráfica con WebGL 2. No hace falta ser
administrador ni tener conexión. El escalado con IA (Real-ESRGAN) va incluido y se ejecuta en tu tarjeta
gráfica: no necesita claves, cuentas ni internet. Los vídeos se leen con los códecs de Chromium (H.264, VP9 y
AV1 sí; ProRes o H.265 no: conviértelos antes a secuencia PNG).

## Instalar

1. Abre el instalador. Se instala solo para tu usuario, sin pedir permisos de administrador, y crea
   accesos directos en el menú Inicio y el escritorio.
2. El instalador no tiene firma digital, así que es normal que:
   - el navegador pregunte si quieres conservar el archivo: elige **Conservar**;
   - Windows muestre «Windows protegió su PC»: pulsa **Más información → Ejecutar de todas formas**.

Para desinstalarlo: *Configuración → Aplicaciones → myHDRI → Desinstalar*.

**Actualizaciones:** al abrirse, myHDRI comprueba si hay una versión nueva en esta página y, si la hay,
propone instalarla: la descarga, comprueba su huella SHA-256 y se actualiza sola, también sin ser
administrador. Sin conexión no comprueba nada y funciona igual. También puedes buscarlas a mano con
*Buscar actualizaciones*, en el panel lateral.

Cada versión incluye `SHA256SUMS.txt` con la huella de sus archivos, para comprobar la descarga con
`Get-FileHash <archivo> -Algorithm SHA256` en PowerShell.

## Uso rápido

1. Arrastra el **entorno** y el **backplate** al panel lateral (GIF, vídeo o carpeta de imágenes).
2. Ajusta el escalado (Real-ESRGAN ×4 o clásico) y la **reconstrucción de zonas quemadas**: umbral, valor
   máximo en el centro de cada forma y gamma del crecimiento del borde al centro.
3. Comprueba la iluminación en la vista previa con la **esfera cromada, gris 18 % o blanca 90 %** sobre el
   backplate.
4. Pulsa **Exportar ZIP**: `Entorno/Entorno_0001.exr…` (EXR RGB 32 bits lineal), `BackPlate/BackPlate_0001.tif…`
   (TIFF sRGB de 16 u 8 bits) y un `LEEME.txt` con los ajustes y cómo cargarlos en 3ds Max + Arnold.
   Tamaño de salida: 4K, Full HD o el que quieras.

## Kit de generación con IA

**[⬇ Descargar el Kit de generación con IA](https://github.com/pabloY/myHDRI-descargas/raw/main/kit/myHDRI-Kit-de-generacion-con-IA.md)**

Es un prompt corto para dárselo a una IA de chat que genere imágenes y vídeo (adjunta el archivo o pega su
contenido). La IA te hace tres preguntas (escena y luz, fija o secuencia, cámara) y
después **genera ella misma** el backplate, la esfera 360 equirectangular 2:1 y, si es secuencia, la
animación. El backplate se genera como toma de cámara nativa, nunca recortando la esfera, y la IA no te
pide ejecutar scripts. Descarga el resultado en PNG o MP4 y pásalo por myHDRI.

| Qué | IAs que lo hacen (diciembre de 2026) |
|---|---|
| Todo en la misma conversación | Gemini (probado con el ejemplo de la acería) o ChatGPT. Su esfera es aproximada: vale para iluminar. |
| Esfera 360 de más calidad | Blockade Labs Skybox AI (hasta 8K, admite el backplate como referencia), Hyper3D OmniCraft o, en local, ComfyUI con Qwen Image 360 o Flux + LoRA 360. Midjourney o Firefly no garantizan un 360 válido. |
| Backplate en vídeo | Gemini (Veo), OpenAI Sora, Runway, Kling o Luma. |

## Creado por

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="marca/myApps-logo-oscuro.svg">
  <img src="marca/myApps-logo-claro.svg" alt="myApps" height="56">
</picture>

**myApps** · pabloyt@gmail.com

## Licencia

Copyright (c) 2026 PabloYT. **Freeware con todos los derechos reservados.** Puedes instalar y usar
el programa; no está permitido copiarlo, redistribuirlo, modificarlo ni venderlo sin permiso por
escrito del autor. Texto completo en [LICENSE](LICENSE); componentes de terceros en
[THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).

Este repositorio solo contiene las descargas; el código fuente no es público.
