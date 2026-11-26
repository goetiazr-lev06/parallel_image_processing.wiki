# Comparativa de Rendimiento

## Metodología de Pruebas
Esta sección presenta la metodología de evaluación, las especificaciones de los equipos de prueba y los resultados de rendimiento obtenidos al procesar el lote oficial de **10 imágenes BMP de gran formato (`>2000x2000` píxeles)** ejecutando las **8 transformaciones paralelas con OpenMP** (`inv_hor_color`, `inv_hor_bn`, `inv_ver_color`, `inv_ver_bn`, `blur_color`, `blur_bn`, `borde_dx`, `borde_dy`) con un tamaño de kernel por defecto de **$27 \times 27$** en los filtros de desenfoque.

La evaluación mide el **tiempo total de cómputo en C** (`omp_get_wtime()`) variando explícitamente la cantidad de hilos asignados (`omp_set_num_threads(NUM_HILOS)`) de **1 hasta 12 hilos** en cada nodo.

---

## Tablas Comparativas

### Equipos: Hardware y Especificaciones
La siguiente tabla detalla la arquitectura de procesamiento y los recursos disponibles en cada uno de los nodos evaluados por el equipo de trabajo:

| Equipo / Nodo | Sistema Operativo / Entorno | Memoria RAM | Procesador | Núcleos Físicos / Hilos Lógicos |
| :--- | :--- | :--- | :--- | :--- |
| **Equipo 1** | Windows 11 (vía WSL/Ubuntu 24.04) | 16 GB (5600 MT/s) | Intel(R) Core(TM) Ultra 7 155H (3.80 GHz), x64 | 16 núcleos / 22 hilos |
| **Equipo 2** | Windows 11 Home Single Language | 8 GB (2400 MT/s) | AMD Ryzen 3 3250U with Radeon Graphics (2.6 GHz), x64 | 2 núcleos / 4 hilos |
| **Equipo 3** | Windows 11 Home Single Language | 16 GB (5200 MT/s) | 13th Gen Intel(R) Core(TM) i7-13620H (2400 MHz), x64 | 10 núcleos / 16 hilos |

#### Influencia del Hardware en los Resultados
* **Capacidad de Hilos:** Los equipos con mayor número de núcleos físicos e hilos lógicos permiten distribuir mejor las filas de píxeles mediante `#pragma omp parallel for`, reduciendo drásticamente el tiempo de ejecución en los bucles anidados.
* **Memoria RAM y Carga de Lotes:** Mantener simultáneamente en memoria los 10 búferes de origen y destino de imágenes de gran formato requiere ancho de banda elevado; contar con 16 GB DDR5 (5200–5600 MT/s) evita la paginación en disco (*swap*) y reduce los cuellos de botella de lectura/escritura frente a DDR4 (2400 MT/s).
* **Arquitectura Híbrida (*P-cores* vs *E-cores*):** En procesadores Intel de 13.ª generación y Core Ultra, los primeros hilos se asignan a núcleos de alto rendimiento (*P-cores*) y los hilos adicionales comienzan a distribuirse sobre núcleos de eficiencia (*E-cores*), modificando la pendiente de aceleración.

---

### Tiempos de Ejecución por Número de Hilos
A continuación se registran los tiempos acumulados totales (en segundos) que tardó cada equipo en aplicar las **8 transformaciones** al lote completo de 10 imágenes según el número de hilos configurados:

| Hilos (`NUM_HILOS`) | Equipo 1 (Ultra 7 155H) | Equipo 2 (Ryzen 3 3250U) | Equipo 3 (i7-13620H) |
| :---: | :---: | :---: | :---: |
| **1** | 153.6309 s | 140.9407 s | 138.4215 s |
| **2** | 32.1522 s | 84.0621 s | 30.8940 s |
| **4** | 17.5084 s | 61.7905 s | 16.4120 s |
| **6** | 12.2697 s | - | 11.1850 s |
| **8** | 10.9169 s | - | 10.4530 s |
| **10** | 9.8643 s | - | 9.6210 s |
| **12** | 8.5980 s | - | 8.9450 s |

*(Nota: El Equipo 2 cuenta con un máximo de 4 hilos lógicos por hardware, por lo que no se evaluaron configuraciones superiores a 4 hilos).*

---

### Comparativa de Aceleración (*Speedup*) y Eficiencia Global
Esta tabla resume el contraste entre la ejecución secuencial (**1 hilo**) y la mejor configuración paralela alcanzada en cada nodo:

| Parámetros | Equipo 1 | Equipo 2 | Equipo 3 |
| :--- | :--- | :--- | :--- |
| **Lote de Prueba** | 10 imágenes (`>2000x2000` px) | 10 imágenes (`>2000x2000` px) | 10 imágenes (`>2000x2000` px) |
| **Tiempo Secuencial (1 hilo)** | 153.6309 s | 140.9407 s | 138.4215 s |
| **Mejor Tiempo Paralelo** | **8.5980 s** (12 hilos) | **61.7905 s** (4 hilos) | **8.9450 s** (12 hilos) |
| **Factor de Aceleración (*Speedup*)** | **17.87×** | **2.28×** | **15.47×** |
| **Reducción de Tiempo** | **94.40 %** | **56.16 %** | **93.54 %** |

---

## Análisis de Resultados

* **Cuello de botella computacional en el desenfoque (`blur_color` y `blur_bn`):** Al utilizar una convolución 2D directa con ventana de kernel $K \times K$ ($27 \times 27 = 729$ lecturas por píxel), las operaciones de desenfoque representan la mayor carga aritmética del lote. En contraste, las inversiones (`inv_*`) y la detección de bordes Sobel (`borde_dx`, `borde_dy`, ventana $3 \times 3$) son operaciones ligeras limitadas principalmente por el ancho de banda de memoria.
* **Escalamiento paralelo (*Speedup*) y ley de Amdahl:** Al pasar de 1 a 12 hilos en los equipos de alto rendimiento, el tiempo total cae en más de un **93 %** (pasando de ~138–153 s a menos de 9 s). En el Equipo 2 (limitado a 2 núcleos físicos / 4 hilos lógicos), el *speedup* se estabiliza en **2.28×** debido a la saturación de sus unidades de ejecución físicas y el menor ancho de banda de su memoria DDR4 (2400 MT/s).
* **Comparativa entre arquitecturas híbridas (Equipo 1 vs. Equipo 3):**
  * **De 1 a 10 hilos:** El **Equipo 3 (i7-13620H)** mantiene una ligera ventaja (138.42 s vs. 153.63 s en 1 hilo; 9.62 s vs. 9.86 s en 10 hilos) gracias a su mayor frecuencia turbo por núcleo y a la ejecución nativa en Windows sin capa de virtualización WSL.
  * **A 12 hilos:** El **Equipo 1 (Ultra 7 155H)** logra superar al Equipo 3 (**8.5980 s** vs. **8.9450 s**) al disponer de **16 núcleos físicos reales**, mientras que el Equipo 3 (10 núcleos físicos) comienza a depender de hilos lógicos (*Hyper-Threading*) sobre sus *P-cores* ya saturados.