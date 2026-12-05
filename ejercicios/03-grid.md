# 03. Construir CSS Grid

Con `index.html` y `style.css` como referencia, realiza los cambios sobre una copia.

## Parte A. Grid básico

1. Crea `<div class="grid-container">` con varios `article.resource` hijos directos.
2. `display: grid`.
3. Prueba `grid-template-columns: 1fr 1fr`.
4. Añade `gap`; comprueba `row-gap` y `column-gap`.
5. Comprueba que la multimedia dentro de cada tarjeta no sea un elemento inesperado del grid.

## Parte B. Responsive

1. Cambia a `grid-template-columns: repeat(auto-fit, minmax(300px, 1fr))`.
2. Compara `auto-fit` y `auto-fill`.
3. Reduce el ancho del navegador por debajo de 300 px.
4. Mejora el caso estrecho con `minmax(min(100%, 300px), 1fr)`.
5. Conserva `max-width: 100%` en imágenes y vídeo y `min-width: 0` si hay desbordamiento.

**Pista:** `1fr` reparte espacio sobrante; no equivale a `100%`. `gap` no añade espacio fuera del contenedor.

## Parte C. Ampliación

Usa `grid-column`, `grid-row`, `order`, `grid-template-areas` o `grid-template-rows` para destacar una tarjeta. Comprueba que el orden visual no rompa una estructura comprensible por teclado ni por lector de pantalla.
