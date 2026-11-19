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
