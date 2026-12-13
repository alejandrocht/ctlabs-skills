---
name: publicar-en-netlify
description: Explica en palabras simples la diferencia entre ver la web en tu computadora (localhost) y publicarla, y la publica gratis en Netlify con una dirección .netlify.app. Úsala cuando pidan publicar, subir o poner en internet la web, o pregunten por qué otros no ven la web.
---

La persona **no es técnica**. Explica cada paso en una línea antes de hacerlo.

## 1. Explica localhost

Antes de publicar, explica esto con estas ideas:

- Mientras construyes, la web se ve en una dirección como `http://localhost:5173`. **Localhost es tu propia computadora:** solo tú la ves. Si mandas ese enlace por WhatsApp, a nadie le va a abrir.
- **Publicar** es subir la web a un servidor en internet, para que cualquiera la abra con una dirección pública.

## 2. Revisa antes de subir

- Arma la versión final (`npm run build`) y revisa que no haya errores.
- Abre la versión final en la computadora y revisa en tamaño celular que se vea bien y que el botón de WhatsApp funcione.
- Confirma que no haya datos de prueba ni textos de ejemplo.

## 3. Publica en Netlify

Netlify tiene un plan gratis que permite webs de negocios. (Vercel gratis no sirve aquí: su plan Hobby es solo para uso personal y no comercial.)

1. Si no está instalado, instala la herramienta de Netlify: `npm install -g netlify-cli`.
2. Ejecuta `netlify deploy --prod --dir=dist` (o la carpeta que genere el build).
3. La primera vez se abre el navegador para **entrar a Netlify**: la persona crea su cuenta o entra con Google ella misma. No escribas contraseñas por ella.
4. Elige crear un sitio nuevo y ponle un nombre: será la dirección `nombre.netlify.app`.

Si la persona prefiere no usar la terminal, otra opción es arrastrar la carpeta `dist` a la página de Netlify Drop (app.netlify.com/drop).

## 4. Al terminar

Dale la dirección pública y pídele que la abra **desde su celular con los datos móviles** (no con el wifi de la casa), para comprobar que de verdad está en internet. Explícale que cada vez que cambie algo, hay que volver a publicar.
