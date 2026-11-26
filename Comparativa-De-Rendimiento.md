# Comparativa de Rendimiento

## Metodología de Pruebas
Esta sección presenta la metodología de evaluación, las especificaciones de los equipos de prueba y los resultados de rendimiento obtenidos al procesar el lote oficial de **10 imágenes BMP de gran formato (`>2000x2000` píxeles)** ejecutando las **8 transformaciones paralelas con OpenMP** (`inv_hor_color`, `inv_hor_bn`, `inv_ver_color`, `inv_ver_bn`, `blur_color`, `blur_bn`, `borde_dx`, `borde_dy`) con un tamaño de kernel por defecto de **$27 \times 27$** en los filtros de desenfoque.

La evaluación mide el **tiempo total de cómputo en C** (`omp_get_wtime()`) variando explícitamente la cantidad de hilos asignados (`omp_set_num_threads(NUM_HILOS)`) de **1 hasta 10 hilos** en cada nodo.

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
| **1** | 153.6309 s | 140.9407 s | 45.5638 s |
| **2** | 32.1522 s | 84.0621 s | 23.4111 s |
| **4** | 17.5084 s | 61.7905 s | 12.5351 s |
| **6** | 12.2697 s | - | 9.2988 s |
| **8** | 10.9169 s | - | 8.1744 s |
| **10** | 9.8643 s | - | 7.5455 s |

*(Nota: El Equipo 2 cuenta con un máximo de 4 hilos lógicos por hardware, por lo que no se evaluaron configuraciones superiores a 4 hilos).*

---

### Comparativa de Aceleración (*Speedup*) y Eficiencia Global
Esta tabla resume el contraste entre la ejecución secuencial (**1 hilo**) y la mejor configuración paralela alcanzada en cada nodo (hasta 10 hilos):

| Parámetros | Equipo 1 | Equipo 2 | Equipo 3 |
| :--- | :--- | :--- | :--- |
| **Lote de Prueba** | 10 imágenes (`>2000x2000` px) | 10 imágenes (`>2000x2000` px) | 10 imágenes (`>2000x2000` px) |
| **Tiempo Secuencial (1 hilo)** | 153.6309 s | 140.9407 s | 45.5638 s |
| **Mejor Tiempo Paralelo** | **9.8643 s** (10 hilos) | **61.7905 s** (4 hilos) | **7.5455 s** (10 hilos) |
| **Factor de Aceleración (*Speedup*)** | **15.57×** | **2.28×** | **6.04×** |
| **Reducción de Tiempo** | **93.58 %** | **56.16 %** | **83.44 %** |

---

## Análisis de Resultados

* **Cuello de botella computacional en el desenfoque (`blur_color` y `blur_bn`):** Al utilizar una convolución 2D directa con ventana de kernel $K \times K$ ($27 \times 27 = 729$ lecturas por píxel), las operaciones de desenfoque representan la mayor carga aritmética del lote. En contraste, las inversiones (`inv_*`) y la detección de bordes Sobel (`borde_dx`, `borde_dy`, ventana $3 \times 3$) son operaciones ligeras limitadas principalmente por el ancho de banda de memoria.
* **Escalamiento paralelo (*Speedup*) y ley de Amdahl:**
  * En el **Equipo 1**, al escalar de 1 a 10 hilos se obtiene una aceleración de **15.57×** (reduciendo el tiempo en un **93.58 %**, de 153.6309 s a 9.8643 s), reflejando el impacto de activar múltiples núcleos físicos simultáneamente frente a un solo hilo bajo entorno WSL.
  * En el **Equipo 3**, el tiempo pasa de **45.5638 s** (1 hilo) a **7.5455 s** (10 hilos), logrando un *speedup* de **6.04×** (reducción del **83.44 %**) sobre sus 10 núcleos físicos reales (6 *P-cores* + 4 *E-cores*).
  * En el **Equipo 2** (limitado a 2 núcleos físicos / 4 hilos lógicos), el *speedup* se estabiliza en **2.28×** (61.7905 s) debido a la saturación de sus unidades de ejecución físicas y el menor ancho de banda de su memoria DDR4 (2400 MT/s).
* **Comparativa directa entre nodos de alto rendimiento (Equipo 1 vs. Equipo 3):** El **Equipo 3 (i7-13620H)** obtiene los mejores tiempos absolutos en todas las configuraciones evaluadas (desde **45.5638 s** en 1 hilo hasta **7.5455 s** en 10 hilos), beneficiándose de la ejecución nativa en Windows (sin sobrecarga de virtualización E/S de WSL2) y del alto rendimiento por ciclo de sus núcleos *Raptor Lake*.