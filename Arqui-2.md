# Arquitectura Del Sistema

## Descripción

El sistema está compuesto por un motor de procesamiento paralelo en **C** (`px_transform.c` + `transformaciones.h`) y una interfaz gráfica de escritorio en **Python** (`AppTranformacionesAlfa.py`).

En modo consola nativo, el programa carga 10 imágenes BMP (`imagenes/img1.bmp` a `img10.bmp`), les aplica 8 transformaciones y guarda cada resultado en una subcarpeta dentro de `resultados_transformaciones/`. Cuando se compila como biblioteca compartida (`px_transform.dll` con `-DBUILD_LIB`), la interfaz gráfica en Python permite cargar lotes de hasta 10 imágenes BMP, configurar kernels de desenfoque, ejecutar selectivamente las transformaciones en C y guardar los resultados en `resultados_gui/`.

Las imágenes originales nunca se modifican: cada transformación lee de los píxeles originales (`src`) y escribe en un búfer de salida independiente (`dst`).

---

## Transformaciones

| Nombre | Descripción |
| :--- | :--- |
| `inv_hor_color` | Espejo horizontal (izquierda ↔ derecha), a color (BGR/BGRA). |
| `inv_hor_bn` | Espejo horizontal, en escala de grises. |
| `inv_ver_color` | Espejo vertical (arriba ↔ abajo), a color (BGR/BGRA). |
| `inv_ver_bn` | Espejo vertical, en escala de grises. |
| `blur_color` | Desenfoque espacial (filtro de promedio 2D con kernel configurable) a color. |
| `blur_bn` | Desenfoque espacial (filtro de promedio 2D con kernel configurable) en escala de grises. |
| `borde_dx` | Detección de bordes verticales (derivada en $x$, operador Sobel $G_x$). |
| `borde_dy` | Detección de bordes horizontales (derivada en $y$, operador Sobel $G_y$). |

Todas las transformaciones paralelizan el recorrido sobre las filas mediante **OpenMP**:

```c
#pragma omp parallel for
for (long y = 0; y < img->alto; y++) { ... }