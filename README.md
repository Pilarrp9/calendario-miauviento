# Calendario de Miauviento

Calendario de adviento de memes de gatos: 25 puertas, una por día del 1 al 25 de diciembre (hora de Madrid).

## Publicarlo con GitHub Pages

1. Crea un repositorio nuevo en GitHub (por ejemplo `miauviento`), público.
2. Sube **todo el contenido de esta carpeta** (`index.html`, la carpeta `media/` y este README) con "Add file → Upload files".
3. Ve a **Settings → Pages**, en "Source" elige **Deploy from a branch**, rama `main`, carpeta `/ (root)` y guarda.
4. En un par de minutos estará en `https://TU-USUARIO.github.io/miauviento/`.

## Cambiar memes

En `index.html`, busca `const MEDIA=`. Cada día tiene una imagen (`src:"media/05.jpg"`, con texto `t` arriba y `b` abajo) o un vídeo de YouTube (`YT("enlace")`).
