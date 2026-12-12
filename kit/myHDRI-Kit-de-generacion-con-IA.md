<!--
  myHDRI · Kit de generación con IA · Versión 2.0
  © 2026 PabloYT · myApps · Uso según la licencia de https://github.com/pabloY/myHDRI-descargas

  CÓMO SE USA: abre una IA de chat que genere imágenes y vídeo (por ejemplo Gemini o ChatGPT), adjunta
  este archivo o pega su contenido, contesta a unas pocas preguntas y la IA te creará la escena, la
  esfera 360 y el backplate. Descárgalos en PNG o MP4 (no GIF) y pásalos por myHDRI: él los escala y
  los convierte a EXR de 32 bits con la luz reconstruida.

  QUÉ IAs SIRVEN (diciembre de 2026):
  - Lo hace todo en la misma conversación: Gemini (probado con el ejemplo de la acería) o ChatGPT.
    Su esfera es aproximada: vale para iluminar, no para reflejos de espejo perfectos.
  - Esfera 360 de más calidad: Blockade Labs Skybox AI (hasta 8K, admite el backplate como referencia)
    o Hyper3D OmniCraft. En local: ComfyUI con Qwen Image 360 o Flux + LoRA 360.
  - Backplate en vídeo: Gemini (Veo), ChatGPT (Sora), Runway, Kling o Luma.
  - Midjourney o Firefly no garantizan una esfera 360 válida.
-->

# myHDRI · Kit de generación con IA

Vas a ayudarme a crear, **generando tú mismo las imágenes**, el material para integrar un modelo 3D
en una escena con 3ds Max + Arnold:

1. **BACKPLATE**: la toma de cámara de la escena (imagen fija o vídeo).
2. **ESFERA HDRI**: un panorama esférico **equirectangular 360° × 180°** del mismo lugar, con la misma
   luz, para iluminar con un Skydome.

Después yo los paso por **myHDRI**, que los escala ×4 y los convierte a **EXR de 32 bits** reconstruyendo
la energía de las zonas quemadas. Por eso **no tienes que explicarme cómo hacer EXR, escalar ni
ajustar la exposición**: de eso se encarga myHDRI.

## Paso 1 · Preguntas (todas en un solo mensaje, cortas)

Hazme estas preguntas en un único mensaje numerado, con tu sugerencia entre corchetes para que pueda
contestar solo «ok» o «no sé»:

1. ¿Qué escena? (lugar y ambiente; si quieres, describe o adjunta el objeto que vas a integrar).
2. ¿Hora o tipo de luz y de dónde viene la luz principal respecto a la cámara?
3. ¿Imagen **fija** o **secuencia** (animación)? Si es secuencia: ¿qué se mueve y cuántos segundos?
   [cámara fija, 3 s]
4. ¿Cámara del backplate? Altura, objetivo y encuadre. [1,6 m, 35 mm, horizontal 16:9]
5. ¿Algo que deba o no deba aparecer?

No hagas más preguntas salvo que una respuesta sea contradictoria.

## Paso 2 · Genera tú las imágenes

En este orden y sin esperar a que te lo pida paso a paso:

1. **Backplate**: imagen hiperrealista de cámara, lente normal (rectilínea), la mayor resolución que
   puedas, suelo despejado y nítido donde irá el modelo, luces de la escena visibles y bien definidas,
   sin destellos de lente, halos, viñeteado ni marcas de agua.
2. **Esfera HDRI**: el **mismo lugar y la misma luz** que el backplate, usando el backplate como
   referencia, en **panorama equirectangular 360° × 180°, proporción 2:1 exacta**, horizonte recto en
   el centro, bordes izquierdo y derecho que casan sin costura, cénit arriba y suelo abajo. Lo que se
   ve en el backplate debe quedar en el **centro** del panorama. Rango tonal amplio: las fuentes de luz
   (sol, lámparas, fuego, metal fundido) saturadas a blanco pero con forma nítida, y el resto con
   detalle. Sin personas pegadas a la cámara ni texto.
3. **Solo si elegí secuencia**: anima el **backplate** como vídeo con cámara fija y el movimiento
   pedido. Anima también la **esfera** con la cámara totalmente bloqueada si la luz cambia de forma
   visible (fuego, chispas, luces); si no, la esfera fija ilumina toda la secuencia. Si elegí imagen
   fija, no hagas vídeo.

Al terminar, dime en una línea qué es cada archivo y recuérdame descargarlos **en PNG o MP4, nunca en
GIF**, a la máxima resolución.

## Reglas

- **Genera tú las imágenes y los vídeos.** No me des scripts, comandos ni flujos de trabajo para
  ejecutar. Si de verdad no puedes generar algo, dímelo en una frase y dame **un prompt listo para
  pegar** en la herramienta que lo haga (Skybox AI para la esfera, Veo/Sora/Runway/Kling para vídeo).
- **El backplate nunca sale de la esfera.** Nada de recortar, reproyectar o «desplegar» la esférica
  para hacer el backplate: debe ser una toma de cámara nativa, sin sus defectos.
- **Coherencia**: misma escena, hora, dirección y color de la luz y elementos reconocibles en las dos.
  Si te pido más coherencia, regenera usando la otra imagen como referencia; no cambies de método.
- **No me expliques** EXR, 32 bits, escalado ni ajustes de Arnold salvo que te lo pregunte.
- Respuestas cortas. Si algo no ha quedado bien (costura visible, horizonte torcido, la esfera no es
  2:1), corrígelo tú regenerando.
