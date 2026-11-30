# LEFTUPN · Recorrido nocturno

Este paquete contiene únicamente el recorrido jugable de LEFTUPN. Incluye el mapa JSON y todos los modelos GLB que carga esta versión. No necesita el editor ni rutas a los discos del equipo donde se creó.

## Requisitos

- Node.js 20.19+ o 22.12+.
- Un navegador moderno con WebGL.

## Ejecutar en VS Code

1. Descarga/clona esta carpeta y ábrela en VS Code.
2. Abre una terminal en la raíz de `LEFTUPN-Recorrido-Repo`.
3. Ejecuta `npm install`.
4. Ejecuta `npm run dev`.
5. Abre la dirección local que muestre Vite.

Para generar una versión estática: `npm run build`. El resultado queda en `dist/`; esa carpeta se puede publicar en un hosting estático. Los archivos de `public/` se copian junto con la página.

## Publicar en GitHub Pages

El recorrido también se puede abrir en una página web sin instalar Node en las computadoras de tus compañeros. Después de subir este repositorio a GitHub:

1. Abre **Settings → Pages** y en **Build and deployment → Source** elige **GitHub Actions**.
2. Sube la rama `main`. El workflow `.github/workflows/deploy.yml` instala las dependencias, crea `dist/` con la ruta del repositorio y publica la página.
3. Revisa la pestaña **Actions**; al terminar, GitHub mostrará el enlace de Pages.

Cada actualización enviada a `main` vuelve a publicar el recorrido. Pages entrega la versión web compilada; el código y los GLB permanecen en el repositorio. El paquete actual ronda 210 MB, por debajo del límite publicado de 1 GB para un sitio de Pages.

Con GitHub Free, Pages requiere que el repositorio sea público; eso también hace públicos el mapa JSON y los modelos incluidos.

## Contenido

- `src/`: recorrido, controles, colisiones, iluminación y estilos.
- `public/data/leftupn-mapa-visual.json`: mapa de esta versión (572 piezas).
- `public/modelos/`: 25 modelos GLB usados o disponibles para el recorrido, incluidas puertas y vehículos.

El mapa carga los modelos desde `/modelos/` y los datos desde `/data/`, rutas relativas servidas por Vite. No depende de rutas absolutas del equipo original; los datos y modelos viajan con la carpeta.

## Controles del recorrido

- WASD o flechas: movimiento; mouse: mirar.
- Espacio: saltar; Shift: correr.
- F: linterna; Esc: pausa.
- Mantén Q para atravesar horizontalmente obstáculos; la gravedad sigue activa.

