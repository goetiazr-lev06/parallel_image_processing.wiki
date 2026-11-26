# Descripción Del Proyecto.

El sistema propuesto es una solución desarrollada en **lenguaje C** y optimizada para el procesamiento paralelo y de alto rendimiento de imágenes digitales de alta resolución, específicamente en formato **BMP sin compresión (24 y 32 bits)** de gran formato (superiores a `2000 x 2000` píxeles). 

El proyecto aprovecha la programación multihilo en memoria compartida mediante la API **OpenMP** (`#pragma omp parallel for`), distribuyendo equitativamente la carga computacional a nivel de filas de píxeles[cite: 1]. Asimismo, implementa una gestión precisa de memoria dinámica, conservación íntegra de encabezados BMP y alineación de bytes por fila (*stride* y *padding*), garantizando la integridad estructural de cada archivo procesado.

---

# Fases Del Proyecto.

## Fase 1: Transformaciones Geométricas y Conversión Cromática.

Esta primera etapa se enfoca en el procesamiento paralelo de un lote de 10 imágenes de gran formato mediante operaciones de manipulación directa de memoria y mapeo espacial[cite: 1]. Las funciones implementadas y evaluadas en esta fase son:

* **`inv_hor_color`**: Efecto espejo horizontal (inversión en el eje $X$) pixel a pixel, conservando el espacio de color original (RGB/RGBA) y preservando el *padding* de alineación al final de cada fila[cite: 1].
* **`inv_hor_bn`**: Efecto espejo horizontal combinado con conversión a escala de grises mediante el modelo de luminancia perceptual ponderada ($Y = 0.21R + 0.72G + 0.07B$)[cite: 1].
* **`inv_ver_color`**: Efecto espejo vertical (inversión en el eje $Y$) optimizado mediante copia directa de bloques completos de fila (`memcpy`), maximizando el ancho de banda de memoria[cite: 1].
* **`inv_ver_bn`**: Efecto espejo vertical combinado con conversión a escala de grises estándar, manteniendo intacto el canal alfa en imágenes de 32 bits[cite: 1].

---

## Fase 2: Filtros Espaciales, Convolución y Detección de Bordes.

En esta segunda etapa se incorporan algoritmos de procesamiento de vecindad con mayor demanda computacional, utilizando manejo de fronteras (*clamping* de coordenadas) para evitar desbordamientos en los bordes de la imagen y paralelismo de hilos mediante OpenMP en cada pasada de procesamiento. Las operaciones implementadas son:

* **`blur_color`**: Desenfoque Gaussiano de gran radio (`BLUR_R = 50`, ventana efectiva de `101 x 101` píxeles) aplicado sobre los tres canales de color (BGR). Para reducir la complejidad computacional de $O(N \cdot R^2)$ a $O(N \cdot R)$, el algoritmo descompone la convolución 2D en dos pasadas unidimensionales separables (pasada horizontal sobre un búfer intermedio de punto flotante y pasada vertical hacia la imagen de salida).
* **`blur_bn`**: Desenfoque Gaussiano separable (`BLUR_R = 50`) ejecutado sobre la representación en escala de grises de la imagen, optimizando el uso de memoria intermedia a un solo canal de luminancia antes de reconstruir el formato BMP final.
* **`borde_dx`**: Detección de bordes verticales mediante el operador diferencial de **Sobel horizontal** ($G_x$), utilizando un kernel de convolución de $3 \times 3$ sobre la luminancia de los píxeles vecinos y aplicando saturación (*clamping* en el rango `[0, 255]`) sobre la magnitud absoluta del gradiente.
* **`borde_dy`**: Detección de bordes horizontales mediante el operador diferencial de **Sobel vertical** ($G_y$), evaluando las variaciones de intensidad en el eje vertical con un kernel de $3 \times 3$ para resaltar contornos horizontales.


# Home

## Descripción Del Proyecto

**PX Transform** es una solución desarrollada en lenguaje **C** y **Python**, optimizada para el procesamiento paralelo y de alto rendimiento de imágenes digitales de alta resolución en formato **BMP sin compresión** (24 y 32 bits) de gran formato (superiores a 2000 × 2000 píxeles).

El motor principal aprovecha la programación multihilo en memoria compartida mediante la API **OpenMP** (`#pragma omp parallel for`), distribuyendo equitativamente la carga computacional a nivel de filas de píxeles. Asimismo, implementa una gestión precisa de memoria dinámica, conservación íntegra de encabezados BMP y alineación de bytes por fila (`stride` y `padding`), garantizando la integridad estructural de cada archivo procesado.

Además de su ejecución nativa por consola en lotes, el núcleo en C puede compilarse como biblioteca compartida (`px_transform.dll`) para ser consumido desde una interfaz gráfica de escritorio desarrollada en **Python (Tkinter)** mediante interoperabilidad directa con `ctypes`.

---

## Fases Del Proyecto

### Fase 1: Transformaciones Geométricas y Conversión Cromática
Esta primera etapa se enfoca en el procesamiento paralelo de un lote de hasta 10 imágenes de gran formato mediante operaciones de manipulación directa de memoria y mapeo espacial. Las funciones implementadas y evaluadas en esta fase son:

* **`inv_hor_color`**: Efecto espejo horizontal (inversión en el eje X) píxel a píxel, conservando el espacio de color original (BGR/BGRA) y preservando el `padding` de alineación al final de cada fila.
* **`inv_hor_bn`**: Efecto espejo horizontal combinado con conversión a escala de grises mediante el modelo de luminancia perceptual ponderada ($Y = 0.21R + 0.72G + 0.07B$).
* **`inv_ver_color`**: Efecto espejo vertical (inversión en el eje Y) optimizado mediante copia directa de bloques completos de fila (`memcpy`), maximizando el ancho de banda de memoria.
* **`inv_ver_bn`**: Efecto espejo vertical combinado con conversión a escala de grises perceptual, manteniendo intacto el canal alfa en imágenes de 32 bits.

### Fase 2: Filtros Espaciales, Convolución y Detección de Bordes
En esta segunda etapa se incorporan algoritmos de procesamiento de vecindad con mayor demanda computacional, utilizando delimitación de fronteras (*clamping* de coordenadas) para evitar desbordamientos en los bordes de la imagen y paralelismo de hilos mediante OpenMP (`schedule(static)` en filtros de ventana). Las operaciones implementadas son:

* **`blur_color`**: Desenfoque espacial (*box blur* / filtro de promedio) con tamaño de kernel configurable (`kernel` × `kernel`, valor por defecto `27` en modo lote) aplicado sobre los tres canales de color (BGR) mediante ventana deslizante acotada a los límites de la imagen, preservando el canal alfa en imágenes de 32 bits.
* **`blur_bn`**: Desenfoque espacial de kernel configurable ejecutado simultáneamente con la conversión a escala de grises ($Y = 0.299R + 0.587G + 0.114B$), promediando la luminancia en la vecindad local antes de reconstruir los canales BMP de salida.
* **`borde_dx`**: Detección de bordes verticales mediante el operador diferencial de Sobel horizontal ($G_x$), utilizando un kernel de convolución de $3 \times 3$ sobre la luminancia de los píxeles vecinos y aplicando saturación (*clamping* en el rango $[0, 255]$) sobre la magnitud absoluta del gradiente.
* **`borde_dy`**: Detección de bordes horizontales mediante el operador diferencial de Sobel vertical ($G_y$), evaluando las variaciones de intensidad en el eje vertical con un kernel de $3 \times 3$ para resaltar contornos horizontales.

### Fase 3: Interoperabilidad C–Python e Interfaz Gráfica (`AppTranformacionesAlfa.py`)
En esta etapa se integra una capa de presentación interactiva en **Python** que enlaza directamente con el motor compilado en C (`px_transform.dll`) mediante `ctypes` sin sobrecarga de serialización:

* **Gestión de lotes y memoria compartida**: Carga de hasta 10 imágenes BMP en memoria nativa de C (`ImagenC`), reutilizando los búferes entre transformaciones y liberando explícitamente los punteros mediante `msvcrt.free`.
* **Control de parámetros y ejecución selectiva**: Selección individual o masiva de las 8 transformaciones, configuración dinámica de tamaño de kernel impar (`1` a `99`) para `blur_bn` y `blur_color`, barra de progreso y exportación automática organizada por subcarpetas (`resultados_gui/<transformacion>/`).
* **Previsualización y telemetría**: Comparación visual lado a lado entre la imagen original y el resultado procesado (reconstruido desde memoria mediante `Pillow`), junto con consola de tiempos de ejecución en C y reporte de hilos configurados (`obtener_hilos_configurados`).