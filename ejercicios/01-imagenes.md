# 01. Imágenes accesibles

Añade una tarjeta `article.resource` con una imagen del directorio `multimedia/`.

1. Usa una ruta relativa correcta.
2. Escribe `alt` útil; usa `alt=""` solo si es decorativa.
3. Indica las dimensiones intrínsecas `width` y `height`, sin confundirlas con el tamaño CSS.
4. Envuelve imagen y pie en `<figure>`; usa `<figcaption>` si añade información.
5. Aplica `max-width: 100%; height: auto;`.
6. Decide `loading="lazy"` y `decoding="async"` según la posición y necesidad.
7. Separa alternativa, leyenda y título; no repitas textos innecesariamente.
8. Comprueba enlace, ancho móvil y navegación por teclado.

**Pista:** no asumas el `alt` a partir del nombre del archivo. Mira la imagen y describe su contenido útil.

**Ampliación:** con `<picture>` y `srcset`, ofrece resoluciones o formatos alternativos. No necesitas crear variantes para completar el ejercicio básico.
