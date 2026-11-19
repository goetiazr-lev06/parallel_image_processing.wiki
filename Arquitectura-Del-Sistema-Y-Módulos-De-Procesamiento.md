# Estructuras De Datos Base.
Para optimizar el manejo de archivos de gran resolución sin depender de librerías externas pesadas, el sistema maneja la manipulación de imágenes a nivel de bytes mediante punteros directos:
* **Cabecera BMP estándar:** Arreglo de 54 bytes encargado de almacenar los metadatos de la imagen (dimensiones de ancho y alto extraídas de los bytes 18 al 25).
* **Matriz de Píxeles:** Arreglos dinámicos en memoria (unsigned char*) que almacenan de forma lineal los canales de color (Azul, Verde y Rojo - BGR) de cada píxel para asegurar una lectura y escritura eficiente en disco (rb/wb).

# Funciones Implementadas.
## Fase 1.
* **leer_imagen:** Abre el archivo .bmp en modo binario, extrae la cabecera de 54 bytes, calcula los bytes totales en función del ancho y alto, y reserva memoria dinámica para la matriz de píxeles original.
* **guardar_imagen:** Reconstruye el archivo de salida escribiendo primero la cabecera original intacta y posteriormente vaciando el arreglo de píxeles modificados.
* **inv_hor_color:** Ejecuta la inversión horizontal (efecto espejo en el eje X) reubicando las columnas de píxeles píxel a píxel a color.
* **inv_hor_bn:** Realiza el espejo horizontal aplicando simultáneamente la conversión a escala de grises mediante el modelo de luminancia estándar ponderada:
Pixel Gris = (0.21 R) + (0.72 G) + (0.07 B)
* **inv_ver_color:** Ejecuta la inversión vertical (efecto espejo en el eje Y de arriba hacia abajo) conservando el espacio RGB.
* **inv_ver_bn:** Aplica la inversión vertical combinada con la fórmula de ponderación a escala de grises estándar.

# Estrategia.
Para cumplir con el procesamiento rápido de las 10 imágenes de gran formato (>2000x2000 píxeles), el sistema implementa la directiva de bucles paralelos de OpenMP:

* **#pragma omp parallel for collapse(2):** Esta instrucción divide los ciclos anidados (que recorren las filas y columnas de la matriz de imagen) y distribuye de forma automática las iteraciones entre todos los hilos/núcleos disponibles del procesador, reduciendo drásticamente el tiempo de cómputo en comparación con una ejecución secuencial tradicional.