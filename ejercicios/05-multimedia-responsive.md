# 05. Multimedia responsive

Combina HTML multimedia con CSS Grid.

1. Añade al menos una imagen, un vídeo y, opcionalmente, audio.
2. Usa `width`/`height` en imágenes para reservar espacio.
3. `max-width: 100%; height: auto;` evita desbordamiento; no estires la imagen.
4. Para vídeo usa `aspect-ratio` y comprueba que `controls` siga siendo usable.
5. No pongas `height` fija a la tarjeta ni recortes texto.
6. Prueba `auto-fit` + `minmax(min(100%, 300px), 1fr)`.
7. Compara una imagen única con `<picture>` y `srcset`/`sizes`, sin perder la alternativa.
8. Si se añaden varios `<source>`, ordénalos correctamente y verifica `type`.
9. Comprueba recursos lentos, `loading="lazy"`, `preload`, `poster`, reducir movimiento si añades animación y ancho muy estrecho.

**Resultado:** una galería multimedia que no se deforma, no desborda y mantiene controles y contenido accesibles.
