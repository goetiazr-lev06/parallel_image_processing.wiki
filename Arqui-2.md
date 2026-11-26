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
```

* **Distribución por filas:** OpenMP reparte las filas de cada imagen entre los hilos configurados (`NUM_HILOS`, actualmente definido en `2`).
* **Ejecución secuencial externa:** Los ciclos sobre las imágenes del lote y sobre las transformaciones seleccionadas se ejecutan secuencialmente, mientras que cada operación aprovecha todos los hilos en sus filas.
* **Ausencia de condiciones de carrera:** Cada hilo escribe exclusivamente en filas distintas de `dst` y realiza lecturas de solo consulta sobre `src`.
* **Planificación estática en filtros pesados:** `blur_color` y `blur_bn` utilizan `schedule(static)` para repartir bloques contiguos de filas de manera uniforme entre los hilos.

---

## Formato BMP

| Bytes | Campo | Uso |
| :--- | :--- | :--- |
| `0–1` | Firma `BM` | Validar que el archivo corresponde a un mapa de bits BMP válido. |
| `10–13` | `offset` | Desplazamiento en bytes donde comienzan los datos de píxeles. |
| `18–21` | `ancho` | Ancho de la imagen en píxeles por fila. |
| `22–25` | `alto` | Alto de la imagen en filas (si es negativo, se almacena en valor absoluto). |
| `28–29` | `bits` | Profundidad de color: bits por píxel (`24` o `32`). |
| `30–33` | `compresión` | Método de compresión (`0` = BI_RGB sin compresión, `3` = BI_BITFIELDS). |

* **Orden de canales y endianness:** Cada píxel se almacena en orden **B, G, R** (y **A** en 32 bits), no RGB. Los enteros del encabezado se leen en formato *little-endian* (byte menos significativo primero).
* **Stride y padding:** Cada fila debe ocupar un múltiplo exacto de 4 bytes:
  ```c
  stride = ((ancho * bits + 31) / 32) * 4;
  ```
* **Dirección de un píxel `(x, y)`:**
  ```c
  pix + y * stride + x * bpp
  ```

---

## Arquitectura

El proyecto se divide en tres archivos principales:

| Archivo | Rol |
| :--- | :--- |
| `transformaciones.h` | **Interfaz en C:** Define la estructura `Imagen` y declara los prototipos de entrada/salida, transformaciones y consulta de hilos. |
| `px_transform.c` | **Núcleo en C:** Implementa la lectura/escritura BMP, las 8 transformaciones paralelas con OpenMP, la función `obtener_hilos_configurados()` y el `main()` de consola (condicionado a `#ifndef BUILD_LIB`). |
| `AppTranformacionesAlfa.py` | **Interfaz Gráfica en Python:** Enlaza con `px_transform.dll` vía `ctypes`, gestiona la cola de imágenes en memoria nativa, parámetros de kernel, previsualización con `Pillow` y guardado automático. |

---

## `transformaciones.h`

Archivo de cabecera que expone la API pública del motor en C tanto para `px_transform.c` como para cualquier módulo externo.

### Guardas de inclusión
```c
#ifndef TRANSFORMACIONES_H
#define TRANSFORMACIONES_H
...
#endif
```
Evitan que el contenido del archivo `.h` sea procesado más de una vez durante la compilación, previniendo errores de redefinición de tipos o prototipos.

### Includes
```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <omp.h>
```

| Cabecera | Qué aporta |
| :--- | :--- |
| `<stdio.h>` | Operaciones de archivo y consola (`printf`, `fopen`, `fread`, `fwrite`, `fclose`). |
| `<stdlib.h>` | Gestión de memoria dinámica (`malloc`, `free`). |
| `<string.h>` | Manipulación de bloques de memoria (`memcpy`). |
| `<omp.h>` | Funciones de control y medición de tiempo de OpenMP (`omp_get_wtime`, `omp_set_num_threads`). |

### Estructura `Imagen`
```c
typedef struct {
    long ancho, alto;
    int  bpp;            // bytes por píxel (3 o 4)
    long stride;         // bytes por fila, incluyendo padding
    long offset;         // tamaño del encabezado = inicio de los píxeles
    unsigned char *header;
    unsigned char *pix;  // stride * alto bytes
} Imagen;
```
Agrupa todos los metadatos y punteros de una imagen cargada en memoria para pasarlos como una única referencia entre funciones.

| Campo | Significado |
| :--- | :--- |
| `ancho`, `alto` | Dimensiones de la imagen en píxeles. |
| `bpp` | Bytes por píxel: `3` (BGR) o `4` (BGRA). |
| `stride` | Bytes que ocupa cada fila incluyendo el relleno (`padding`). Siempre múltiplo de 4. |
| `offset` | Tamaño del encabezado completo en bytes (posición inicial de los píxeles). |
| `header` | Copia íntegra del encabezado original (`offset` bytes), reutilizada al guardar. |
| `pix` | Arreglo lineal de píxeles (`stride * alto` bytes) reservado en el *heap* con `malloc`. |

### Prototipos de entrada/salida y control
```c
int  leer_imagen(const char *nombre, Imagen *img);
void guardar_imagen(const char *nombre, const Imagen *img, const unsigned char *pix);
int  obtener_hilos_configurados(void);
```
Declaran las funciones para cargar y escribir archivos BMP, así como la función de consulta y fijación del número de hilos configurados en C (`NUM_HILOS`).

### Prototipos de las transformaciones
```c
void inv_hor_color(const Imagen *img, const unsigned char *src, unsigned char *dst);
void inv_hor_bn   (const Imagen *img, const unsigned char *src, unsigned char *dst);
void inv_ver_color(const Imagen *img, const unsigned char *src, unsigned char *dst);
void inv_ver_bn   (const Imagen *img, const unsigned char *src, unsigned char *dst);

void blur_color(const Imagen *img, const unsigned char *src, unsigned char *dst, int kernel);
void blur_bn   (const Imagen *img, const unsigned char *src, unsigned char *dst, int kernel);

void borde_dx  (const Imagen *img, const unsigned char *src, unsigned char *dst);
void borde_dy  (const Imagen *img, const unsigned char *src, unsigned char *dst);
```
Las inversiones y los filtros Sobel comparten exactamente la misma firma de 3 parámetros, mientras que `blur_color` y `blur_bn` reciben un cuarto parámetro entero (`kernel`) para controlar dinámicamente el tamaño de la ventana de desenfoque.

| Parámetro | Significado |
| :--- | :--- |
| `img` | Metadatos de la imagen (`ancho`, `alto`, `bpp`, `stride`). Solo lectura. |
| `src` | Píxeles originales de entrada. Solo lectura. |
| `dst` | Búfer de salida donde se escribe el resultado (`stride * alto` bytes). |
| `kernel` | Dimensión de la ventana cuadrada (`kernel × kernel`) en `blur_color` y `blur_bn`. |

---

## `px_transform.c`

Contiene la implementación completa del motor. Sus secciones, en orden de aparición, son:

1. **Includes y configuración de hilos** (`#define NUM_HILOS 2`)
2. **Funciones de entrada/salida** (`rd32`, `leer_imagen`, `guardar_imagen`)
3. **Funciones auxiliares** (`gris`, `clamp_l`, `pix_en`, `copiar_padding`)
4. **Inversiones geométricas y cromáticas** (`inv_hor_color`, `inv_hor_bn`, `inv_ver_color`, `inv_ver_bn`)
5. **Desenfoque espacial 2D** (`blur_color`, `blur_bn`)
6. **Detección de bordes Sobel** (`borde_dx`, `borde_dy`)
7. **Envoltorios, `typedef Transformacion`, `main` (`#ifndef BUILD_LIB`) y `obtener_hilos_configurados()`**

### 1. Includes
```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <math.h>
#include <direct.h>
#include <omp.h>
#include "transformaciones.h"
```
Incorpora `<direct.h>` para la creación de directorios en Windows (`_mkdir`) y `"transformaciones.h"` para las definiciones públicas.

### `rd32`
```c
static unsigned int rd32(const unsigned char *p){
    return p[0] | (p[1] << 8) | (p[2] << 16) | ((unsigned)p[3] << 24);
}
```
Ensambla 4 bytes consecutivos en orden *little-endian* dentro de un entero sin signo de 32 bits. Es `static` (ámbito privado al archivo) y se emplea para extraer `offset`, `ancho`, `alto` y `compresión` del encabezado BMP.

### `leer_imagen`
```c
int leer_imagen(const char *nombre, Imagen *img);
```
Devuelve `1` si la carga fue exitosa y `0` ante cualquier error, inicializando la estructura `Imagen`.

| Paso | Función |
| :--- | :--- |
| 1 | Abre el archivo en modo binario de lectura (`"rb"`). |
| 2 | Lee los primeros 54 bytes y valida la firma `'B'`, `'M'`. |
| 3 | Extrae `offset`, `ancho`, `alto` (en valor absoluto), `bits` y `compresión`. |
| 4 | Verifica que el formato sea de `24` o `32` bpp y compresión `0` o `3`. |
| 5 | Calcula `bpp = bits / 8` y `stride = ((ancho * bits + 31) / 32) * 4`. |
| 6 | Reserva `offset` bytes con `malloc` para `img->header`, reposiciona al inicio (`rewind`) y lee el encabezado completo. |
| 7 | Reserva `stride * alto` bytes con `malloc` para `img->pix` y lee todo el bloque de píxeles con `fread`. |

### `guardar_imagen`
```c
void guardar_imagen(const char *nombre, const Imagen *img, const unsigned char *pix);
```
Crea el archivo binario (`"wb"`) y escribe:
* El encabezado original completo (`img->offset` bytes desde `img->header`).
* El bloque de píxeles procesados (`img->stride * img->alto` bytes desde `pix`).

Como ninguna transformación altera las dimensiones ni la profundidad de color, el encabezado original conserva total validez.

### `gris`
```c
static inline unsigned char gris(const unsigned char *p){
    return (unsigned char)(0.21f * p[2] + 0.72f * p[1] + 0.07f * p[0]);
}
```
Recibe un puntero a un píxel en orden `B, G, R` (`p[0]=B`, `p[1]=G`, `p[2]=R`) y calcula su luminancia perceptual ponderada ($Y = 0.21R + 0.72G + 0.07B$). Se utiliza en las inversiones a blanco y negro y en los operadores Sobel.

### Inversiones

* **`inv_hor_color`**: Recorre cada fila en paralelo (`#pragma omp parallel for`), copia cada píxel de la posición `ancho - 1 - x` hacia `x` mediante `memcpy(d, s, img->bpp)` y preserva el relleno final de fila con `copiar_padding`.
* **`inv_hor_bn`**: Realiza la misma inversión horizontal, calcula `g = gris(s)`, asigna `d[0] = d[1] = d[2] = g` y conserva el canal alfa (`d[3] = s[3]`) si `bpp == 4`.
* **`inv_ver_color`**: Copia filas completas invertidas verticalmente (`alto - 1 - y` hacia `y`) mediante una única llamada a `memcpy` por fila de longitud `stride`, incluyendo automáticamente el padding.
* **`inv_ver_bn`**: Lee cada píxel de la fila `alto - 1 - y`, lo convierte a escala de grises mediante `gris(s)`, conserva el canal alfa en 32 bits y copia el padding de la fila destino.

### Funciones auxiliares de vecindad y alineación

| Función | Qué hace |
| :--- | :--- |
| `clamp_l(v, lo, hi)` | Acota el valor `v` dentro del intervalo cerrado `[lo, hi]`. |
| `pix_en(img, src, x, y)` | Devuelve un puntero al píxel `(x, y)` aplicando *clamping* en los bordes (`[0, ancho-1]` y `[0, alto-1]`), evitando lecturas fuera de memoria durante las convoluciones $3 \times 3$. |
| `copiar_padding(img, src, dst, y)` | Copia los bytes de relleno (`stride - ancho * bpp`) al final de la fila `y` desde `src` hacia `dst`. |

### Desenfoque (`blur_color` y `blur_bn`)

Ambas funciones implementan un filtro espacial de promedio (*box blur* 2D) con radio $r = \lfloor \text{kernel} / 2 \rfloor$, paralelizado sobre las filas con `#pragma omp parallel for schedule(static)`:

* **`blur_color`**: Para cada píxel `(x, y)`, delimita la ventana `[y_ini, y_fin] × [x_ini, x_fin]` dentro de los bordes válidos de la imagen, acumula por separado las sumas de los canales `B`, `G` y `R` de todos los vecinos dentro de la ventana (`cont` píxeles) y escribe el promedio entero en `dst`. Si `bpp == 4`, conserva el canal alfa original.
* **`blur_bn`**: Recorre la misma ventana local acotada a los bordes, convierte cada píxel vecino a luminancia (`0.114 * B + 0.587 * G + 0.299 * R`), acumula la suma de grises y asigna el promedio resultante a los tres canales `B, G, R` del píxel destino (preservando el canal alfa en 32 bits).

### Detección de bordes (Sobel)

Ambas funciones calculan el gradiente discreto sobre la luminancia (`gris()`) de la vecindad $3 \times 3$ obtenida con `pix_en`:

* **`borde_dx` (bordes verticales):** Aplica el operador Sobel horizontal $G_x$:
  ```text
  -1   0  +1
  -2   0  +2
  -1   0  +1
  ```
* **`borde_dy` (bordes horizontales):** Aplica el operador Sobel vertical $G_y$:
  ```text
  -1  -2  -1
   0   0   0
  +1  +2  +1
  ```

| Zona de la imagen | Magnitud del gradiente | Aspecto visual |
| :--- | :--- | :--- |
| Brillo uniforme | Cercano a `0` | Negro |
| Cambio brusco de intensidad | Alto (saturado a `255`) | Blanco |

Dado que el gradiente puede tomar valores negativos según la dirección de la transición, se calcula su valor absoluto (`m = g < 0 ? -g : g`) y se satura al máximo de `255`.

### `typedef Transformacion`, `main` y `obtener_hilos_configurados`

```c
typedef void (*Transformacion)(const Imagen*, const unsigned char*, unsigned char*);
```
Define un puntero a función genérico para ejecutar las 8 transformaciones en un ciclo uniforme. Para adaptar `blur_color` y `blur_bn` a esta firma de 3 argumentos en modo consola, se utilizan las funciones envoltorio estáticas `blur_color_default` y `blur_bn_default` con `kernel = 27`.

#### Flujo de `main()` (compilado cuando no se define `BUILD_LIB`)
1. Fija la ejecución determinista de OpenMP (`omp_set_dynamic(0)`) con `NUM_HILOS` hilos (`2`).
2. Crea la carpeta `resultados_transformaciones/` y sus 8 subcarpetas mediante `_mkdir`.
3. Carga `imagenes/img1.bmp` a `imagenes/img10.bmp` con `leer_imagen()` y reserva sus búferes de salida `dest[i]` con `malloc()`.
4. Por cada transformación `t`:
   * Registra `t0 = omp_get_wtime()`, ejecuta `funcs[t]` secuencialmente sobre las 10 imágenes (con paralelismo interno por filas) y registra `t1 = omp_get_wtime()`.
   * Guarda los 10 resultados en disco en un bloque paralelo `#pragma omp parallel for` fuera de la medición de cálculo.
   * Imprime el tiempo puro de cómputo (`dt_wall = t1 - t0`) y acumula `wall_total`.
5. Libera toda la memoria dinámica (`img[i].pix`, `img[i].header`, `dest[i]`).

> **Nota sobre tiempos:** A diferencia de versiones iniciales, el cronómetro (`t1 - t0`) mide exclusivamente el tiempo de procesamiento en memoria; la escritura en disco con `guardar_imagen()` se ejecuta después de detener el reloj.

#### `obtener_hilos_configurados()`
```c
int obtener_hilos_configurados(void) {
    omp_set_dynamic(0);
    omp_set_num_threads(NUM_HILOS);
    return NUM_HILOS;
}
```
Función exportada en la DLL que fuerza la configuración de hilos definida en C y retorna su valor (`NUM_HILOS`) hacia la interfaz en Python.

---

## Interoperabilidad e Interfaz Gráfica (`AppTranformacionesAlfa.py`)

El módulo en Python conecta la interfaz de usuario desarrollada en **Tkinter** con el binario compilado `px_transform.dll` mediante `ctypes`:

* **Mapeo de memoria (`ImagenC`):** Replica exactamente el *layout* de la estructura `Imagen` de C (`ctypes.Structure`), permitiendo pasar punteros directos (`ctypes.byref`) sin copiar búferes entre lenguajes.
* **Clase `MotorTransformacionesC`:** Carga `px_transform.dll` (añadiendo la ruta de `gcc` mediante `os.add_dll_directory` en Windows para resolver dependencias de OpenMP como `libgomp-1.dll`), configura `argtypes`/`restype` de cada función C y enlaza `msvcrt.free` para liberar la memoria reservada por `leer_imagen()` en el *heap* de C.
* **Clase `AppTranformacionesAlfa`:**
  * Permite cargar lotes de hasta `10` imágenes BMP (`cargar_lote`), navegar entre ellas y previsualizar original vs. resultado procesado reconstruyendo los píxeles BGR/BGRX desde memoria con `Image.frombuffer(..., "raw", modo_raw, stride, -1)`.
  * Permite seleccionar transformaciones individuales o todas simultáneamente, ajustar los kernels impares (`1` a `99`) para `blur_bn` y `blur_color`, medir el tiempo de cómputo en C con `time.perf_counter()` y exportar automáticamente las imágenes procesadas en `resultados_gui/<transformacion>/`.

---

## Uso de `malloc` y gestión de memoria

`malloc(n)` reserva `n` bytes en el *heap* (memoria dinámica) y devuelve un puntero al bloque asignado (o `NULL` si falla la asignación). Todo bloque reservado debe liberarse explícitamente con `free()` para evitar fugas de memoria (*memory leaks*).

Se emplea asignación dinámica en el *heap* por tres razones fundamentales:

1. **Tamaño desconocido en tiempo de compilación:** Las dimensiones (`ancho`, `alto`, `stride`) se conocen únicamente al leer la cabecera de cada archivo BMP en tiempo de ejecución.
2. **Prevención de desbordamiento de pila (*stack overflow*):** Las imágenes de alta resolución ocupan decenas de megabytes por búfer; alojar múltiples arreglos en el *stack* excedería el límite de pila del sistema operativo.
3. **Persistencia entre llamadas y lenguajes:** Los bloques reservados por `leer_imagen()` permanecen válidos fuera de su ámbito local para ser procesados tanto por `main()` en C como por `AppTranformacionesAlfa.py` a través de `ctypes`, liberándose al limpiar el lote o cerrar la aplicación.