---
name: animaciones-llamativas
description: Le da a la web de un negocio (React + Tailwind) movimiento que llama la atención sin marear: portada que reacciona al bajar, cinta de productos en movimiento, fotos que entran grandes y botón de WhatsApp vivo. Úsala cuando pidan animar la web, darle movimiento, que «se vea más pro» o que «llame la atención».
---

El movimiento es lo que hace que alguien se quede mirando. Pero tiene que sentirse fluido en un celular barato, no marear y nunca tapar lo importante (nombre, precios, WhatsApp). Usa la librería **motion** (`npm install motion`, se importa desde `motion/react`).

## Las 5 piezas que siempre van

1. **Portada que reacciona al bajar.** La foto ocupa toda la pantalla (`h-svh`). Con `useScroll` sobre la portada y `useTransform`: la foto crece de 1 a 1.15 y baja más lento que la página (efecto profundidad), el título sube y se desvanece, y una capa oscura se hace más fuerte. Todo atado al scroll, no a un reloj.
2. **Entrada de la portada.** Al cargar, el nombre del negocio aparece letra por letra o palabra por palabra (0,04 a 0,06 s entre cada una), subiendo desde abajo con la curva `cubic-bezier(0.23, 1, 0.32, 1)`. Todo termina en menos de 1,2 segundos.
3. **Cinta en movimiento.** Una franja del color de acento con los productos y servicios repitiéndose, que corre sola de lado (animación CSS `translateX` en bucle, 20 a 30 s por vuelta). Al bajar puede ir un poco más rápido.
4. **Fotos que entran grandes.** Cada producto entra al verse: desde 0.9 de tamaño y algo girado (2 a 3 grados) hasta su lugar, o con una cortina (`clip-path`) que la descubre de abajo arriba. Dentro de la foto, la imagen se mueve un poco más lento que la tarjeta al bajar.
5. **WhatsApp vivo.** Botón fijo abajo con un pulso que se repite cada pocos segundos (un anillo que se agranda y se desvanece), y que se encoge un poco al tocarlo.

## Imágenes que se mueven (como un GIF)

- Si el dueño no tiene video, propón crearlo: en Gemini, sobre la foto de portada, pide «conviértela en un video corto de 8 segundos, sin sonido, que pueda repetirse en bucle». Que lo descargue y lo deje en la carpeta `public/` de la web.
- Un video corto en bucle se ve como un GIF pero pesa mucho menos. Usa `<video autoplay muted loop playsinline>` con un `.mp4` de menos de 3 MB y una foto de respaldo (`poster`). No uses `.gif` de más de 1 MB: traban el celular.
- Si solo hay fotos, haz que se muevan: un acercamiento lento infinito (efecto Ken Burns, 12 a 20 s) o varias fotos que pasan solas.

## Reglas para que no se trabe ni maree

- Anima solo `opacity`, `transform` y `clip-path`. Nunca `top`, `width` ni sombras grandes en movimiento.
- Nada que gire sin parar ni parpadee. El nombre, los precios y el WhatsApp siempre se leen, aunque la animación no haya terminado.
- Respeta `prefers-reduced-motion` con `useReducedMotion`: si la persona desactivó las animaciones, todo se muestra quieto.
- Prueba en tamaño de celular (390 px de ancho) bajando de arriba abajo. Si algo se traba, quítale efectos antes que fotos.

## Al terminar

Lista en una línea cada animación y dónde está, para que el dueño sepa qué se mueve.
