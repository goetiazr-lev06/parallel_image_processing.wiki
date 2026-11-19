# Descripción Del Proyecto.
El sistema propuesto es una solución en C optimizad para el procesamiento concurrente y distribuido de imágenes digitales de alta resolución, específicamente en formatos BMP de gran formato, superiores a 2000 x 2000 píxeles.
El proyecto aprovecha la programación multihilo y herramientas de alto rendimiento como OpenMP para maximizar la capacidad de procesamiento de los equipo de cómputo, reduciendo los tiempos de ejecución mediante la distribución equitativa de la carga de trabajo a nivel de píxeles.

# Fases Del Proyecto.
## Fase 1.
Esta primera etapa se enfoca en el procesaiento de un lote de 10 imágenes de gran formato utilizando paralelismo en bucles con OpenMP. Las operaciones implementadas y evaluadas en esta fase son:
* **inv_hor_color:** Efecto espejo horizontal (inversión en el eje X) conservando el espacio de color RGB original.
* **inv_hor_bn:** Efecto espejo horizontal combinado con conversión a escala de grises mediante el modelo de luminancia estándar de ponderación cromática (0.21 R + 0.72 G + 0.07 B).
* **inv_ver_color:** Efecto espejo vertical (inversión en el eje Y) conservando el espacio de color RGB original.
* **inv_ver_bn:** Efecto espejo vertical combinado con escala de grises estándar.

## Fase 2.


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