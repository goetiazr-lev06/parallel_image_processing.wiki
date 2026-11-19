# Metodología De Pruebas.
Esta sección presenta la metodología de evaluación, las especificaciones de los equipos de prueba y los resultados de rendimiento obtenidos al procesar el lote oficial de 10 imágenes BMP de gran formato (>2000x2000 píxeles) mediante el procesamiento paralelo con OpenMP.

# Tablas Comparativas.
## Equipos: Hardware Y Especificaciones.
La siguiente tabla detalla la arquitectura de procesamiento y los recursos disponibles en cada uno de los nodos o computadoras evaluados por el equipo de trabajo.
|ID | Equipo / Nodo | Sistema Operativo / Entorno | Memoria RAM | Procesador | Núcleos Físicos / Hilos Lógicos |
| :--: | :--:| :--: | :--: | :--: | :--: |
| | Equipo 1 | Windows 11 (vía WSL/Ubuntu 24.04) | 16 GB (5600 MT/s) | Intel(R) Core(TM) Ultra 7 155H (3.80 GHz), x64 | 16 núcleos / 22 hilos |
| | Equipo 2 | Windows 11 Home Single Language| 8 GB (2400 MT/s) | AMD Ryzen 3 3250U with Radeon Graphics (2.6 GHz), x64 | 2 núcleos / 4 hilos |
| | Equipo 3 | [Por definir] | [Por definir] | [Por definir] | [Por definir] |

### Influencia del Hardware en los Resultados:
* **Capacidad de Hilos:** Los equipos con mayor número de hilos lógicos permiten una distribución más fina de las celdas de píxeles mediante OpenMP, reduciendo la contención de memoria en bucles anidados grandes.
* **Memoria RAM y Carga de Lotes:** El procesamiento simultáneo de 10 imágenes de gran formato requiere mantener múltiples búferes dinámicos en memoria simultáneamente; contar con suficiente RAM utilizable evita el uso de paginación en disco (*swap*), manteniendo estables los tiempos de ejecución.
* **Nota de Rendimiento:** Las variaciones en frecuencia de reloj, arquitectura de hilos y sistema operativo influyen directamente en la velocidad de cómputo observada y en el factor de aceleración (*speedup*) escalable entre nodos.

## Tiempos De Ejecución Por Función.
A continuación se registran los tiempos individuales (en segundos) que tardó cada equipo en procesar el lote completo de 10 imágenes de gran formato aplicando de manera independiente cada una de las transformaciones.

| # |Transformación | Equipo 1 | Equipo 2 | Equipo 3 |
| :--: | :--: | :--: | :--: | :--: |
| 1 |inv_hor_color | 0.1936 s | [Pendiente]  | [Pendiente] |
| 2 |inv_hor_bn | 0.0697 s | [Pendiente] | [Pendiente] |
| 3 |inv_ver_color | 0.0674 s | [Pendiente] | [Pendiente] |
| 4 |inv_ver_bn | 0.0753 s | [Pendiente] | [Pendiente] |
| 5 | [Pendiente] | [Pendiente] | [Pendiente] | [Pendiente] |
| 6 | [Pendiente] | [Pendiente] | [Pendiente] | [Pendiente] |
| 7 | [Pendiente] | [Pendiente] | [Pendiente] | [Pendiente] |
| 8 | [Pendiente] | [Pendiente] | [Pendiente] | [Pendiente] |

# Comparativa Y Rendimiento Global.
Esta tabla resume el tiempo acumulado total de ejecución de las pruebas y permite contrastar el comportamiento general y la eficiencia del procesamiento paralelo en los equipos.
| Parámetros | Equipo 1 | Equipo 2 | Equipo 3 |
| :--: | :--: | :--: | :--: |
| Lote De Prueba | 10 imágenes (>2000x2000 px) | 10 imágenes (>2000x2000 px)  | 10 imágenes (>2000x2000 px) |
| Tiempo Total Acumulado | 0.4060 s | [Pendiente] | [Pendiente] |

# Análisis De Resultados.
