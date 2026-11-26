# Metodología De Pruebas.
Esta sección presenta la metodología de evaluación, las especificaciones de los equipos de prueba y los resultados de rendimiento obtenidos al procesar el lote oficial de 10 imágenes BMP de gran formato (>2000x2000 píxeles) mediante el procesamiento paralelo con OpenMP.

# Tablas Comparativas.
## Equipos: Hardware Y Especificaciones.
La siguiente tabla detalla la arquitectura de procesamiento y los recursos disponibles en cada uno de los nodos o computadoras evaluados por el equipo de trabajo.
| Equipo / Nodo | Sistema Operativo / Entorno | Memoria RAM | Procesador | Núcleos Físicos / Hilos Lógicos |
| :--:| :--: | :--: | :--: | :--: |
| Equipo 1 | Windows 11 (vía WSL/Ubuntu 24.04) | 16 GB (5600 MT/s) | Intel(R) Core(TM) Ultra 7 155H (3.80 GHz), x64 | 16 núcleos / 22 hilos |
| Equipo 2 | Windows 11 Home Single Language| 8 GB (2400 MT/s) | AMD Ryzen 3 3250U with Radeon Graphics (2.6 GHz), x64 | 2 núcleos / 4 hilos |
| Equipo 3 | Windows 11 Home Single Language | 16 GB (5200 MT/s) | 13th Gen Intel(R) Core(TM) i7-13620H (2400 MHz), x64 | 10 núcleos / 16 hilos |

### Influencia del Hardware en los Resultados:
* **Capacidad de Hilos:** Los equipos con mayor número de hilos lógicos permiten una distribución más fina de las celdas de píxeles mediante OpenMP, reduciendo la contención de memoria en bucles anidados grandes.
* **Memoria RAM y Carga de Lotes:** El procesamiento simultáneo de 10 imágenes de gran formato requiere mantener múltiples búferes dinámicos en memoria simultáneamente; contar con suficiente RAM utilizable evita el uso de paginación en disco (*swap*), manteniendo estables los tiempos de ejecución.
* **Nota de Rendimiento:** Las variaciones en frecuencia de reloj, arquitectura de hilos y sistema operativo influyen directamente en la velocidad de cómputo observada y en el factor de aceleración (*speedup*) escalable entre nodos.

## Tiempos De Ejecución Por Función.
A continuación se registran los tiempos individuales (en segundos) que tardó cada equipo en procesar el lote completo de 10 imágenes de gran formato aplicando de manera independiente cada una de las transformaciones.

| Hilos | Equipo 1 | Equipo 2 | Equipo 3|
| :--: | :--: | :--: | :--: |
| 1 | 153.6309 s |  |  |
| 2 | 32.1522 s |  |  |
| 3 | 37.1826 s |  |  |
| 4 |  |  |  |
| 5 |  |  |  |
| 6 |  |  |  |
| 7 |  |  |  |
| 8 |  |  |  |
| 9 |  |  |  |
| 10 |  |  |  |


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

* **Cuello de botella en el filtro Gaussiano (`blur_*`):** Debido al radio de convolución (`BLUR_R = 50`, ventana de 101 elementos en dos pasadas), el desenfoque concentra la mayor parte del tiempo total en los tres nodos: **41.6 %** en el Equipo 1 (`6.12 s`), **79.3 %** en el Equipo 2 (`66.21 s`) y **93.5 %** en el Equipo 3 (`13.83 s`). En contraste, las inversiones (`inv_*`) y detección de bordes (`borde_*`) son operaciones ligeras limitadas principalmente por el acceso a memoria.
* **Escalamiento paralelo (*Speedup*):** Tomando como base el **Equipo 2** (4 hilos, `83.46 s`), el **Equipo 3** (16 hilos, `14.79 s`) logra un *speedup* de **5.64×** y el **Equipo 1** (22 hilos, `14.70 s`) alcanza **5.68×**, reduciendo el tiempo total en más de un **82 %** gracias a la mayor disponibilidad de hilos lógicos y mayor frecuencia de memoria RAM (5200–5600 MT/s frente a 2400 MT/s).
* **Impacto del entorno (Nativo vs. WSL):** Aunque los Equipos 1 y 3 empatan en tiempo global, sus perfiles difieren:
  * **Equipo 1 (WSL/Ubuntu):** Domina en cómputo intensivo (`blur_color` en `3.24 s` y `blur_bn` en `2.88 s`) aprovechando sus 22 hilos, pero mantiene un piso mínimo de `~1.25 s – 1.52 s` en funciones rápidas por la latencia de escritura en disco (I/O) entre WSL y Windows.
  * **Equipo 3 (Windows nativo):** Logra los tiempos más bajos en inversiones y bordes (`0.085 s – 0.281 s`) al escribir directamente en disco sin capa de virtualización, aunque tarda más en el `blur` (`13.83 s` combinados) frente a los 22 hilos del Equipo 1.
* **Color vs. Escala de grises:** En las inversiones (`inv_*_bn`), convertir a escala de grises añade costo aritmético por píxel frente a la copia directa de bloques (`memcpy`). En el desenfoque (`blur_bn`), ocurre lo contrario en los nodos rápidos: procesar 1 canal en lugar de 3 reduce el tamaño del búfer intermedio `tmp` y acelera la ejecución (`2.88 s` vs `3.24 s` en Equipo 1; `5.82 s` vs `8.02 s` en Equipo 3).