# ASCII3D Studio

Editor en el navegador para convertir escenas 3D y modelos en arte ASCII y sprites. Sirve para juegos, ilustración de caracteres y para ver un OBJ o STL como imagen de texto.

Es gratuito y no pide cuenta. El proyecto se queda en el navegador; la copia que hay que conservar es el JSON descargado.

## Dónde usarlo

- Usarlo: [https://rawproyect.xyz/ascii3dstudio](https://rawproyect.xyz/ascii3dstudio)
- Ficha del proyecto: [https://rawproyect.xyz/proyectos/ascii3dstudio](https://rawproyect.xyz/proyectos/ascii3dstudio)
- Portfolio: [https://rawproyect.xyz](https://rawproyect.xyz)

## Qué incluye

| Archivo | Para qué sirve |
|---|---|
| `index.html` | El editor completo. |
| `ascii3d-studio-logo.png` | Icono de la aplicación. |
| `manifest.webmanifest` y `sw.js` | Instalación como aplicación. |
| `manual-es.pdf`, `manual-en.pdf`, `manual-de.pdf`, `manual-ar.pdf` | Instrucciones en español, inglés, alemán y árabe. |
| `netlify.toml` y `_redirects` | Publicación estática de esta carpeta. |
| `README.md` | Esta explicación. |

## Cómo se usa

1. Abre [rawproyect.xyz/ascii3dstudio](https://rawproyect.xyz/ascii3dstudio).
2. Crea una forma, ajústala y exporta PNG o TXT. Guarda el JSON del proyecto.
3. Hornea la vista si quieres retocarla en el taller de sprites.
4. Las instrucciones están en la ayuda del editor y en los PDF de esta carpeta.

## Publicar cambios en GitHub

En este equipo, `Subir-GitHub.bat` (no se sube al repositorio) envía la carpeta a [github.com/Alpargato/ascii3dstudio](https://github.com/Alpargato/ascii3dstudio).

Edita `ascii3d-editor.html` y copia el resultado a `index.html`. El HTML de origen, las notas de trabajo y el tutorial anterior no entran en el repositorio.

Hace falta Git, y GitHub CLI (`gh`) con sesión iniciada si el repositorio todavía no existe.
