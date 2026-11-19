# Metodología De Pruebas.
Esta sección presenta la metodología de evaluación, las especificaciones de los equipos de prueba y los resultados de rendimiento obtenidos al procesar el lote oficial de 10 imágenes BMP de gran formato (>2000x2000 píxeles) mediante el procesamiento paralelo con OpenMP.

# Tablas Comparativas.
## Equipos: Hardware Y Especificaciones.
La siguiente tabla detalla la arquitectura de procesamiento y los recursos disponibles en cada uno de los nodos o computadoras evaluados por el equipo de trabajo.
|ID | Equipo / Nodo | Sistema Operativo / Entorno | Memoria RAM | Procesador | Núcleos Físicos / Hilos Lógicos |
| :--: | :--:| :--: | :--: | :--: | :--: |
| | Equipo 1 | Windows 11 (vía WSL/Ubuntu 24.04) | 16 GB (5600 MT/s) | Intel(R) Core(TM) Ultra 7 155H (3.80 GHz), x64 | 16 núcleos / 22 hilos |
| | Equipo 2 | Windows 11 Home Single Language| 8 GB (2400 MT/s) | AMD Ryzen 3 3250U with Radeon Graphics (2.6 GHz), x64 | 2 núcleos / 4 hilos |
| | Equipo 3 | Windows 11 Home Single Language | 16 GB (5200 MT/s) | 13th Gen Intel(R) Core(TM) i7-13620H (2400 MHz), x64 | 10 núcleos / 16 hilos |

### Influencia del Hardware en los Resultados:
* **Capacidad de Hilos:** Los equipos con mayor número de hilos lógicos permiten una distribución más fina de las celdas de píxeles mediante OpenMP, reduciendo la contención de memoria en bucles anidados grandes.
* **Memoria RAM y Carga de Lotes:** El procesamiento simultáneo de 10 imágenes de gran formato requiere mantener múltiples búferes dinámicos en memoria simultáneamente; contar con suficiente RAM utilizable evita el uso de paginación en disco (*swap*), manteniendo estables los tiempos de ejecución.
* **Nota de Rendimiento:** Las variaciones en frecuencia de reloj, arquitectura de hilos y sistema operativo influyen directamente en la velocidad de cómputo observada y en el factor de aceleración (*speedup*) escalable entre nodos.

## Tiempos De Ejecución Por Función.
A continuación se registran los tiempos individuales (en segundos) que tardó cada equipo en procesar el lote completo de 10 imágenes de gran formato aplicando de manera independiente cada una de las transformaciones.

| # |Transformación | Equipo 1 | Equipo 2 | Equipo 3 |
| :--: | :--: | :--: | :--: | :--: |
| 1 |inv_hor_color | 1.5210 s | 1.3090 s  | 0.0850 s |
| 2 |inv_hor_bn | 1.4632 s | 3.1700 s | 0.1190 s |
| 3 |inv_ver_color | 1.5180 s | 1.9510 s | 0.1000 s |
| 4 |inv_ver_bn | 1.4825 s | 2.1670 s | 0.1010 s |
| 5 | blur_color | 3.2358 s | 32.2830 s | 8.0170 s |
| 6 | blur_bn | 2.8798 s | 33.9250 s | 5.8160 s |
| 7 | borde_dx | 1.2555 s | 3.1870 s | 0.2810 s |
| 8 | borde_dy | 1.3396 s | 5.4650 s | 0.2740 s |

# Comparativa Y Rendimiento Global.
Esta tabla resume el tiempo acumulado total de ejecución de las pruebas y permite contrastar el comportamiento general y la eficiencia del procesamiento paralelo en los equipos.
| Parámetros | Equipo 1 | Equipo 2 | Equipo 3 |
| :--: | :--: | :--: | :--: |
| Lote De Prueba | 10 imágenes (>2000x2000 px) | 10 imágenes (>2000x2000 px)  | 10 imágenes (>2000x2000 px) |
| Tiempo Total Acumulado | 14.6954 s | 83.4570 s | 14.793 s |

# Análisis De Resultados.
## Análisis De Resultados.

A partir de las métricas registradas en las tablas comparativas para el procesamiento del lote oficial de 10 imágenes BMP de gran formato (`>2000x2000` píxeles), se identifican los siguientes hallazgos técnicos respecto al escalamiento paralelo con OpenMP, la complejidad algorítmica de las transformaciones y la arquitectura de hardware de cada nodo:

### 1. Naturaleza de la Carga Computacional: *Memory-Bound* vs. *Compute-Bound*
* **Transformaciones geométricas y detección de bordes (`inv_*`, `borde_*`):** Las operaciones de inversión espacial poseen una complejidad lineal $O(N)$ limitada principalmente por el ancho de banda de memoria (*memory-bound*), mientras que los operadores de Sobel (`borde_dx` y `borde_dy`) aplican convoluciones locales sobre una vecindad fija de $3 \times 3$. En el **Equipo 3** (ejecución nativa en Windows con 16 hilos), estas seis operaciones completaron cada lote de 10 imágenes en rangos de apenas **0.0850 s a 0.2810 s**.
* **Cuello de botella en el desenfoque Gaussiano (`blur_color`, `blur_bn`):** El algoritmo separable emplea un radio `BLUR_R = 50` (ventana efectiva de 101 elementos por eje en dos pasadas ortogonales), elevando drásticamente la intensidad aritmética de punto flotante (*compute-bound*) y el tráfico hacia el búfer intermedio `tmp` (`float`). En los tres equipos evaluados, **la mayor parte del tiempo total acumulado** recae exclusivamente en estas dos funciones:
  * **Equipo 1:** **6.1156 s** de 14.6954 s (**41.6 %** del tiempo total).
  * **Equipo 2:** **66.2080 s** de 83.4570 s (**79.3 %** del tiempo total).
  * **Equipo 3:** **13.8330 s** de 14.7930 s (**93.5 %** del tiempo total).

### 2. Escalamiento Paralelo y Factor de Aceleración (*Speedup*)
Tomando como línea base de referencia el nodo con menor paralelismo físico (**Equipo 2**, con 2 núcleos / 4 hilos y tiempo acumulado de `83.4570 s`), se observa el siguiente escalamiento global:

| Nodo Comparado | Configuración de Hilos | Tiempo Acumulado | *Speedup* Global vs. Equipo 2 | Reducción de Tiempo |
|---|---|---|---|---|
| **Equipo 2 (Base)** | 2 núcleos / 4 hilos | 83.4570 s | **1.00×** | — |
| **Equipo 3** | 10 núcleos / 16 hilos | 14.7930 s | **5.64×** | -82.27 % |
| **Equipo 1** | 16 núcleos / 22 hilos | 14.6954 s | **5.68×** | -82.39 % |

* **Paridad global con distinto perfil entre Equipo 1 y Equipo 3:** Ambos nodos alcanzan un tiempo total prácticamente equivalente (diferencia menor al **0.7 %**), pero dominan en etapas opuestas debido a su entorno de ejecución:
  * **Ventaja del Equipo 1 en cómputo intensivo:** Gracias a sus **22 hilos lógicos** y memoria RAM de mayor frecuencia (**5600 MT/s**), el Intel Core Ultra 7 155H procesa `blur_color` (**3.2358 s**) y `blur_bn` (**2.8798 s**) más de **2.2× más rápido** que el Equipo 3 (**8.0170 s** y **5.8160 s**). Sin embargo, en las transformaciones rápidas mantiene un piso constante de **~1.25 s – 1.52 s** ocasionado por la sobrecarga de entrada/salida (I/O) al escribir los 10 archivos BMP a través del sistema de archivos virtualizado de **WSL/Ubuntu**.
  * **Ventaja del Equipo 3 en operaciones ligeras e I/O:** Al ejecutar el binario de forma **nativa en Windows 11**, el Intel Core i7-13620H (16 hilos) evita cualquier capa de virtualización en disco, logrando tiempos mínimos en inversiones (**0.0850 s – 0.1190 s**) y detección de bordes (**0.2740 s – 0.2810 s**).
* **Restricciones de hardware en el Equipo 2:** Con **4 hilos lógicos** y **8 GB de RAM a 2400 MT/s**, la distribución de filas mediante `#pragma omp parallel for` cuenta con menor concurrencia física para absorber las 202 operaciones por píxel del filtro Gaussiano (`32.2830 s` y `33.9250 s`), sumado a un menor ancho de banda de memoria al gestionar simultáneamente los búferes de entrada, salida e intermedios de las 10 imágenes.

### 3. Comportamiento entre Procesamiento a Color y Escala de Grises
* **Inversiones espaciales (`inv_hor_*`, `inv_ver_*`):** Las versiones en escala de grises requieren ligeramente más tiempo de CPU que sus equivalentes a color (por ejemplo, `3.1700 s` frente a `1.3090 s` en el Equipo 2), ya que cada hilo debe calcular la luminancia perceptual ($0.21R + 0.72G + 0.07B$) píxel por píxel en lugar de ejecutar copias directas de memoria mediante `memcpy`.
* **Filtro Gaussiano separable (`blur_bn` vs. `blur_color`):** En los nodos con mayor ancho de banda y hilos disponibles, la versión en blanco y negro resulta notablemente más veloz (**2.8798 s vs. 3.2358 s** en Equipo 1; **5.8160 s vs. 8.0170 s** en Equipo 3), debido a que reduce a un tercio (`ch = 1` frente a `ch = 3`) tanto el tamaño del búfer flotante `tmp` como el número de acumulaciones en la pasada vertical. En el Equipo 2 ambos tiempos se mantienen cercanos (`32.2830 s` y `33.9250 s`), reflejando la saturación del ancho de banda de memoria RAM al operar cerca del límite de capacidad física del sistema.

### 4. Conclusión Experimental
Los resultados confirman que la paralelización a nivel de filas con **OpenMP** escala de manera efectiva y libre de condiciones de carrera cuando la carga aritmética por píxel es elevada (como en convoluciones de radio amplio), logrando aceleraciones superiores a **5.6×** al incrementar la disponibilidad de núcleos e hilos lógicos. Asimismo, se demuestra que en procesamiento de imágenes de gran formato el rendimiento global depende del equilibrio entre la **capacidad de paralelismo de la CPU** (determinante en filtros *compute-bound*) y la **velocidad de memoria y almacenamiento nativo** (determinante en operaciones *memory-bound* y escritura de archivos BMP sin comprimir).