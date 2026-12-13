---
name: animaciones-sobrias
description: Agrega animaciones suaves y profesionales a la web de un negocio (React + Tailwind), al estilo de ctlabs.com.pe: aparecer al bajar, botones que responden y nada que maree. Úsala cuando pidan animar la web, darle movimiento o que «se vea más pro».
---

El movimiento debe ayudar a leer, no distraer. Una web de negocio con animaciones exageradas se ve poco seria. Sigue estas reglas.

## Qué sí animar

1. **Secciones al bajar:** cada sección aparece una vez, subiendo un poco y pasando de transparente a visible. Desplazamiento corto (16 a 24 píxeles), entre 0,6 y 0,9 segundos, con curva de frenado suave `cubic-bezier(0.23, 1, 0.32, 1)`.
2. **Listas y tarjetas:** cuando aparecen varias juntas (productos), que entren una tras otra con poca diferencia (0,05 a 0,08 segundos entre cada una).
3. **Botones:** al pasar el mouse o tocar, un cambio mínimo de tamaño o sombra, de 0,2 segundos. El botón de WhatsApp puede tener un rebote leve, nunca uno que no pare.

## Qué no animar

- Nada que se mueva solo todo el tiempo cerca del texto.
- Nada de girar, parpadear ni deslizar desde lejos.
- El texto que la persona tiene que leer primero (nombre del negocio, precios) no espera a ninguna animación para verse.

## Cómo hacerlo

- Anima solo `opacity` y `transform` (mover y escalar): así no se traba en celulares.
- Usa la librería **motion** (antes Framer Motion) para aparecer al bajar, o transiciones de Tailwind para los botones.
- Respeta `prefers-reduced-motion`: si la persona tiene desactivadas las animaciones en su celular, la web se muestra sin movimiento.
- Prueba en el celular. Si algo se siente lento, acórtalo.

## Al terminar

Lista en una línea cada animación que agregaste y dónde, para que el dueño sepa qué se mueve.
