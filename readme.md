# Actividad: multimedia accesible con HTML y CSS Grid

Actividad introductoria sin JavaScript ni frameworks. La página construye una galería responsive usando **HTML semántico y multimedia** y organiza sus tarjetas con **CSS Grid**.

## Resultados de aprendizaje

Al terminar, el alumnado debería poder:

1. Crear un documento HTML válido y explicar qué aporta HTML, qué aporta CSS y qué aporta el navegador.
2. Integrar imágenes con `img`, `alt`, `width`, `height`, `loading`, `decoding`, `figure` y `figcaption`.
3. Integrar vídeo con `video`, `source`, `controls`, `preload`, `poster` y, cuando proceda, `track`.
4. Explicar formatos, rutas relativas, `srcset`, `sizes`, `picture`, audio accesible y alternativas para navegadores.
5. Crear una cuadrícula con `display: grid`, `grid-template-columns`, `gap`, `repeat()`, `auto-fit` y `minmax()`.
6. Hacer que multimedia y tarjetas se adapten a distintos anchos sin desbordarse.
7. Revisar accesibilidad, contraste, navegación por teclado y comportamiento sin reproducción automática.
8. Ampliar la cuadrícula con `grid-column`, `grid-row`, `order`, `grid-template-areas` o `minmax()`.

## Estructura

```text
cssgrid/
├── index.html                 Página de referencia
├── style.css                  Estilos comentados por bloques
├── readme.md                  Esta guía
├── multimedia/                Imágenes, vídeo, audio y pistas
├── ejercicios/                Enunciados progresivos
│   ├── 01-imagenes.md
│   ├── 02-video.md
│   ├── 03-grid.md
│   ├── 04-accesibilidad.md
│   └── 05-multimedia-responsive.md
└── soluciones/
    └── LEEME.md               Cómo contrastar la propia solución
```

## Cómo ejecutarlo

No se necesita instalar nada. Abre `index.html` en un navegador. Para una experiencia más próxima al alojamiento web y evitar problemas de rutas o caché, sirve la carpeta con un servidor estático:

```bash
python -m http.server 8000
```

Después abre `http://localhost:8000`. Conserva las rutas relativas, los nombres de archivo y la codificación UTF-8. No conviene renombrar `multimedia` sin actualizar las referencias.

## 1. Multimedia en HTML

### Semántica y figuras

- `<img>` inserta una imagen; `src` indica su origen y `alt`, la alternativa textual.
- `<figure>` agrupa contenido con una leyenda opcional; `<figcaption>` proporciona esa leyenda.
- `<video>` inserta vídeo y `<audio>` inserta audio.
- `<source>` ofrece una fuente alternativa; indica el `type` MIME real, no el título del archivo.
- `<picture>` permite elegir imágenes por formato, tamaño o dirección artística.
- `<track>` añade pistas de texto temporales, como subtítulos o descripciones.
- `<main>`, `<section>`, `<article>`, `<header>`, `<figure>` y `<figcaption>` no cambian el diseño por sí solos, pero sí la comprensión de la página.

La semántica no sustituye a una buena alternativa ni a los subtítulos.

### Imágenes accesibles y responsive

```html
<figure>
    <img
        src="multimedia/ejemplo.jpg"
        alt="Descripción útil del contenido"
        width="1280"
        height="720"
        loading="lazy"
        decoding="async"
    >
    <figcaption>Pie opcional, distinto de la alternativa.</figcaption>
</figure>
```

- `alt=""` es correcto para imágenes decorativas; no se debe repetir el título si no añade información.
- `width` y `height` conservan las dimensiones intrínsecas para reservar espacio; CSS decide el tamaño visual.
- `loading="lazy"` aplaza imágenes fuera de pantalla; no conviene aplicarlo indiscriminadamente a lo que debe verse inmediatamente.
- `max-width: 100%; height: auto;` evita desbordamientos. `object-fit` puede recortar o dejar márgenes; no deforma por sí solo.
- `srcset` y `sizes` sirven varias resoluciones; `<picture>` permite elegir otro formato o una imagen distinta (dirección artística). Proporciona siempre una opción accesible.
- Usa formatos soportados por el público objetivo, comprime sin perder información esencial y no confíes en una extensión para determinar el MIME type.

### Vídeo accesible

```html
<video controls preload="metadata" poster="multimedia/portada.jpg">
    <source src="multimedia/video.webm" type="video/webm">
    <source src="multimedia/video.mp4" type="video/mp4">
    <track kind="captions" src="multimedia/video-es.vtt" srclang="es" label="Español" default>
    Tu navegador no puede reproducir este vídeo. <a href="multimedia/video.mp4">Descargarlo</a>.
</video>
```

- `controls` permite reproducir, pausar, avanzar, ajustar volumen y acceder por teclado.
- `preload="metadata"` carga información básica sin descargar todo el vídeo; el navegador puede decidir otra estrategia.
- `poster` indica una imagen inicial. Si se usa, debe representar el contenido y no ocultar controles.
- No se recomienda `autoplay`. `muted`, `loop` y `playsinline` son opciones avanzadas, no sustitutos de `controls`.
- Ofrece formatos compatibles si el público lo necesita y contenido alternativo dentro de `<video>`.
- Los subtítulos `.vtt` son un archivo de texto con tiempos; `kind="captions"` se usa para diálogo y sonidos relevantes, mientras `kind="subtitles"` traduce el diálogo. No inventes una pista vacía.
- Añade subtítulos o una transcripción cuando el vídeo contenga habla o sonido relevante. Si no hay audio, verifica que no sea imprescindible el contenido visual para entenderlo.
- `aspect-ratio: 16 / 9; max-width: 100%;` facilita una caja estable sin deformar el vídeo.

### Audio

`<audio controls>` admite `<source>`, `<track>` y alternativas de descarga. Mantén `controls`, evita `autoplay`, proporciona una transcripción para contenido hablado y comprueba que el control sea alcanzable por teclado. El audio no necesita ser el único canal para comunicar información esencial.

## 2. CSS Grid, después de entender la multimedia

```css
.grid-container {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(min(100%, 300px), 1fr));
    gap: 20px;
}
```

- `display: grid` convierte al contenedor en grid container.
- Sus hijos directos son grid items. `article.resource` es el elemento que se coloca; `img`, `video`, `figure` y `figcaption` siguen participando dentro de su tarjeta.
- `repeat(auto-fit, ...)` crea tantas columnas como quepan; `auto-fill` conserva pistas vacías y no siempre tiene el mismo efecto.
- `minmax(min(100%, 300px), 1fr)` establece una anchura mínima flexible, no permite que una pista supere el contenedor y reparte el espacio sobrante.
- `gap` separa filas y columnas sin añadir márgenes exteriores.
- `min-width: 0` en los elementos puede evitar desbordamientos con contenido largo; `max-width: 100%` ayuda a la multimedia.
- `grid-column`, `grid-row`, `order`, `grid-template-areas`, `row-gap`, `column-gap`, `align-items`, `justify-items`, `align-self`, `justify-self` y `grid-template-rows` son ampliaciones; no son necesarias para comprender la galería básica.

En esta actividad `min(100%, 300px)` evita pedir una columna de 300 px cuando no cabe. Conserva primero la versión sencilla con `minmax(300px, 1fr)` y compara sus resultados en pantallas muy estrechas.

## 3. Accesibilidad y calidad

- `html lang="es"`, título, encabezados con jerarquía y contenido real.
- Nombres de archivo sin caracteres problemáticos, URLs con espacios codificadas por el navegador y rutas comprobadas en producción.
- Textos con suficiente contraste; no uses color como única información.
- Navega con `Tab`, `Shift+Tab`, `Intro` y `Espacio`; comprueba controles de multimedia y foco visible.
- No incluyas contenido interactivo dentro de `button`, enlace u otro elemento que impida su uso.
- Revisa con una pantalla estrecha, ampliación del navegador y lector de pantalla; no ocultes información esencial.
- No hagas reproducción automática ni sonido inesperado.
- Comprueba subtítulos, `.vtt`, transcripciones, pistas de audio, fallbacks, `alt`, `figcaption`, créditos y licencias de los recursos.
- Un `alt`, `track`, `aria-label`, `role` o `aria-labelledby` no corrige una estructura confusa ni reemplaza HTML nativo.
- No añadas ARIA innecesario; usa primero elementos nativos. `aria-labelledby` se utiliza aquí para nombrar la sección con su `h2`.
- Revisa que no haya desbordamiento horizontal, que `loading` no rompa el diseño y que el contenido siga funcionando con CSS lento o desactivado para evaluar la estructura HTML.

No se necesita JavaScript. No uses una imagen como sustituto de texto ni del control de reproducción. No dependas solo de `alt` o del pie para comunicar contenido necesario.

## 4. Ejercicios

- [01. Imágenes accesibles](ejercicios/01-imagenes.md)
- [02. Vídeo y audio HTML](ejercicios/02-video.md)
- [03. Construir CSS Grid](ejercicios/03-grid.md)
- [04. Revisión de accesibilidad](ejercicios/04-accesibilidad.md)
- [05. Multimedia responsive](ejercicios/05-multimedia-responsive.md)

Trabaja primero sobre una copia. Guarda el resultado propio y después compara con [soluciones/LEEME.md](soluciones/LEEME.md). No copies únicamente: identifica qué atributo, elemento o regla resuelve cada problema.

### Entrega sugerida

Incluye `git diff`, página funcional, explicación de `auto-fit` + `minmax`, ejemplo propio de imagen y vídeo, comprobación accesible y lista de lo que no pudiste probar. Ejecuta `git diff --check` y revisa enlaces y rutas multimedia.

## Referencias docentes

Usa documentación actual de HTML, CSS, accesibilidad y navegadores; no mezcles propiedades antiguas con la sintaxis moderna sin comprobarla. Las rutas y ejemplos de esta actividad usan únicamente archivos incluidos o marcados como ejemplo.
