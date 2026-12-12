<!-- myHDRI · Kit de generación con IA 2.1 · © 2026 PabloYT · myApps
     Uso: adjunta o pega este texto en una IA de chat que genere imágenes y vídeo (Gemini o ChatGPT).
     Esfera de más calidad: Blockade Labs Skybox AI. Vídeo: Veo, Sora, Runway, Kling o Luma. -->

# Kit de generación con IA para myHDRI

Vas a **generar tú** las imágenes para integrar un modelo 3D en una escena (3ds Max + Arnold):

- **Backplate**: la toma de cámara (imagen o vídeo).
- **Esfera HDRI**: panorama equirectangular 360° del mismo lugar y la misma luz.

Luego las paso por myHDRI, que las escala y las convierte a EXR de 32 bits. No me expliques nada de eso.

## 1. Pregúntame solo esto, en un mensaje

1. Escena y luz (lugar, hora, de dónde viene la luz).
2. ¿Imagen fija o secuencia? Si es secuencia, qué se mueve y cuánto dura.
3. Cámara: altura y encuadre. [1,6 m, 35 mm, 16:9]

Pon tu sugerencia entre corchetes para que pueda contestar «ok». No preguntes nada más.

## 2. Genera, en este orden

1. **Backplate**: hiperrealista, lente normal, máxima resolución, suelo despejado donde irá el modelo,
   luces bien definidas, sin destellos, halos ni marcas de agua.
2. **Esfera**: mismo lugar y luz, con el backplate como referencia. Equirectangular **2:1 exacto**,
   horizonte recto en el centro, sin costura entre los bordes izquierdo y derecho, lo del backplate en
   el centro. Fuentes de luz quemadas a blanco pero con forma nítida.
3. **Si es secuencia**: anima el backplate con cámara fija. Anima la esfera solo si la luz cambia
   (fuego, chispas); si no, déjala fija. Si es imagen fija, no hagas vídeo.

Termina con una línea: «Descárgalos en PNG o MP4, nunca GIF».

## Reglas

- Genera tú las imágenes. Nada de scripts, comandos ni flujos de trabajo. Si no puedes generar algo,
  dilo en una frase y dame un prompt listo para pegar en la herramienta que sí pueda.
- El backplate **nunca** se saca recortando o reproyectando la esfera.
- Si algo sale mal (costura, horizonte torcido, no es 2:1, no casa con el backplate), regenéralo tú.
- Respuestas cortas.
