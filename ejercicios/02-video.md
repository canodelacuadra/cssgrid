# 02. Vídeo y audio HTML

Usando `multimedia/mariposa.mp4`, crea una tarjeta con `<video>`.

1. Usa `<source src="..." type="video/mp4">`; no pongas `type="video/mp4"` solo porque el título sea similar.
2. Mantén `controls` y `preload="metadata"`.
3. No actives `autoplay` ni sonido inesperado.
4. Añade un `<figcaption>` con título y explicación.
5. Prueba pausar, reproducir, cambiar volumen, ajustar posición y navegar con teclado.
6. Incluye texto/fallback dentro de `<video>` y una descarga si es útil.
7. Si hay habla o sonido relevante, añade una pista `.vtt` con `<track kind="captions">` o una transcripción. No inventes subtítulos si no conoces el contenido.
8. `poster` puede añadir una imagen inicial, pero no sustituye descripción ni controles.
9. Para estilo, reserva una caja con `aspect-ratio`, `max-width: 100%` y no fuerces `height` fija.

**Ampliación:** investiga una segunda fuente `<source>`, formatos soportados y `kind="subtitles"` frente a `kind="captions"`. Crea `<audio controls>` con fuente y transcripción si tienes un recurso con licencia.
