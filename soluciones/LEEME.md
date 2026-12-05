# Soluciones y contraste

La **página `index.html` + `style.css`** es una solución de referencia, no la única. Conserva `article.resource` como grid item y la multimedia dentro de `figure`.

Antes de comparar:

1. Explica por qué elijiste cada `alt`, `track`, fuente y `figcaption`.
2. `auto-fit` + `minmax(min(100%, 300px), 1fr)` evita pistas vacías cuando proceda y no obliga a una pista de 300 px en pantallas pequeñas.
3. `max-width: 100%; height: auto` evita desbordamiento; `aspect-ratio` no garantiza por sí solo no deformar contenido intrínseco.
4. `controls` no es reproducción automática; `preload` no garantiza descarga completa.
5. `source` no cambia la accesibilidad del recurso; `track` no sustituye una transcripción si el contenido lo requiere.
6. `grid-column` y `order` cambian presentación, no necesariamente el orden semántico ni de teclado.

Para ejercicios avanzados crea `soluciones/03-grid.md`, `04-accesibilidad.md` o `05-multimedia-responsive.md`, o una carpeta `soluciones/codigo/`, con tus propias variantes. No se incluyen subtítulos ni audio inventados: deben proceder del recurso real, tener licencia y verificarse.
