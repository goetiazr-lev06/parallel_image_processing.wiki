# Descripción.
El programa carga 10 imágenes BMP, les aplica 8 transformaciones y guarda cada resultado en una carpeta por transformación. Las imágenes originales nunca se modifican: cada transformación lee de los píxeles originales y escribe en un buffer de salida aparte. 
## Transformaciones.
| Nombre | Descripción|
|-- | -- |
|**inv_hor_color** | Espejo horizontal (izquierda ↔ derecha), a color|
|**inv_hor_bn** | Espejo horizontal, en escala de grises|
|**inv_ver_color** | Espejo vertical (arriba ↔ abajo), a color|
|**inv_ver_bn** | Espejo vertical, en escala de grises|
|**blur_color** | Desenfoque gaussiano a color|
|**blur_bn** | Desenfoque gaussiano en escala de grises|
|**borde_dx** | Detección de bordes verticales (derivada en x, Sobel)|
|**borde_dy** | Detección de bordes horizontales (derivada en y, Sobel)|

Todas las transformaciones usan:

<pre><code class="language-c">#pragma omp parallel for
for (long y = 0; y < img->alto; y++) { ... }</code></pre>

* Se paraleliza el recorrido de las filas de cada imagen: OpenMP las reparte entre los hilos.
* No se paraleliza el ciclo sobre las 10 imágenes ni sobre las 8 transformaciones, que es secuencial.
* No hay condiciones de carrera: cada hilo escribe filas distintas de `dst` y solo lee de `src`.
* En el blur, entre la pasada horizontal y la vertical hay una barrera implícita al final del `parallel for`, así que la vertical siempre ve la horizontal completa.

## Formato BMP.
|Bytes|Campo|Uso|
|:--:|:--:|--|
|0-1|Forma `BM`| Validar que es un BMP.|
|10-13|`offset`|Dónde empiezan los píxeles.|
|18-21|`ancho`|Píxeles por fila.|
|22-25|`alto`|Filas. Si es negativo, está guardada de arriba hacia abajo.|
|28-29|`bits`|Bits por píxel (24 o 32).|
|30-33|`compresión`|0 o 3|

**Orden de canales:** cada píxel se guarda como **B, G, R (+ A)**, no RGB. Los números se guardan en little endian (el byte menos significativo primero).
**Stride y padding:** cada fila ocupa un múltiplo de 4 bytes:
```c
stride = ((ancho * bits + 31) / 32) * 4
```

**Dirección de un píxel (x, y):**
```c
pix + y * stride + x * bpp
```

# Arquitectura.
Se compone de dos archivos fuente:

|Archivo | Rol |
| :--: | --|
|transformaciones.h | **Interfaz:** define la estructura Imagen y declara las funciones disponibles. |
|px_transform.c | **Implementación:** lectura/escritura de BMP, las 8 transformaciones y el programa principal (main). |

## transformaciones.h
Es el archivo de cabecera. No contiene lógica, solo describe qué existe para que px_transform.c (u otro archivo) pueda usarlo.
### Guardas de inclusión.
```c
#ifndef TRANSFORMACIONES_H
#define TRANSFORMACIONES_H
...
#endif
```
Evitan que el contenido del `.h` se procese dos veces si se incluye desde varios lugares, lo que causaría errores de redefinición.

### Includes.
```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <omp.h>
```
|#include| ¿Qué aporta?|
|--|--|
|`<stdio.h>`|printf, fopen, fread, fwrite|
|`<stdlib.h>`|malloc, free|
|`<string.h>`|memcpy|
|`<omp.h>`|omp_get_wtime() y soporte de OpenMP|

### Estructura `Imagen`.
```c
typedef struct {
    long ancho, alto;
    int  bpp;
    long stride;
    long offset;
    unsigned char *header;
    unsigned char *pix;
} Imagen;
```
Agrupa todo lo que describe una imagen cargada, para pasar un solo parámetro a cada función en vez de siete.
|Campo|Significado|
|--|--|
|`ancho`, `alto`| Dimensiones en píxeles.|
| `bpp`| Bytes por píxel 3 (B,G,R) o 4 (B,G,R,A).|
| `strid`| bytes que ocupa cada fila incluyendo el relleno (padding). Siempre es múltiplo de 4.|
| `offset`| Tamaño del encabezado = posición donde empiezan los píxeles en el archivo.|
| `header`| Copia completa del encabezado original (`offset` bytes). Se reutiliza al guardar.|
| `pix`| Los píxeles, `stride * alto` bytes. Ambos punteros apuntan a memoria reservada con `malloc`.|

### Prototipos de entrada/salida.
```c
int  leer_imagen(const char *nombre, Imagen *img);
void guardar_imagen(const char *nombre, const Imagen *img, const unsigned char *pix);
```
Declaran las dos funciones de lectura y escritura de BMP (se implementan en el .c, sección 3.2 y 3.3).

### Prototipos de las transformaciones.
```c
void inv_hor_color(const Imagen *img, const unsigned char *src, unsigned char *dst);
void inv_hor_bn   (...);
void inv_ver_color(...);
void inv_ver_bn   (...);
void blur_color   (...);
void blur_bn      (...);
void borde_dx     (...);
void borde_dy     (...);
```
Las 8 comparten la misma forma, lo que permite guardarla en un arreglo de punteros a función y ejecutarlas con un solo ciclo:
|Párametro|Significado|
|:--:|--|
|`img`|Metadatos de la imagen (ancho, alto, bpp, stride). Solo lectura.|
|`src`|Píxeles originales. Solo lectura.|
|`dst`| Buffer donde se escribe el resultado (del mismo tamaño que `src`.|

## px_transform.c
Contiene toda la lógica. Sus partes, en el orden en que aparecen en el archivo:
1. Includes
2. Funciones de entrada/salida (rd32, leer_imagen, guardar_imagen)
3. Función auxiliar gris
4. Inversiones (4 funciones)
5. Utilidades de convolución (clamp_l, pix_en, copiar_padding)
6. Desenfoque (blur_separable, blur_color, blur_bn)
7. Detección de bordes (borde_dx, borde_dy)
8. typedef Transformacion y main

### 1. Includes.
```c
#include <stdio.h> ... #include <omp.h>
#include <math.h>
#include "transformaciones.h"
#include <sys/stat.h>
#include <sys/types.h>
```
Además de los del `.h`, usa `math.h` (`expf`, para el kernel gaussiano) y `sys/stat.h` + `sys/types.h` (`mkdir`, para crear las carpetas de salida).

### `rd32`
```c
static unsigned int rd32(const unsigned char *p){
    return p[0] | (p[1] << 8) | (p[2] << 16) | ((unsigned)p[3] << 24);
}
```
Junta 4 bytes consecutivos (little endian) en un entero de 32 bits. Cada `<< 8` coloca el byte en su posición. Se usa para leer offset, ancho, alto y compresión del encabezado. Es `static`: solo es visible dentro de este archivo.

### `leer_imagen`
```c
int leer_imagen(const char *nombre, Imagen *img);
```
Devuelve **1** si tuvo **éxito **y **0** si **falló**. Llena la estructura `Imagen` recibida.
|Paso|Función|
|:--:|--|
|1|Abre el archivo en modo binario ("rb").|
|2|Lee los primeros 54 bytes y verifica la firma BM.|
|3|Extrae offset, ancho, alto (en valor absoluto), bits y compresión.|
|4|Rechaza formatos no soportados (solo 24/32 bpp, compresión 0 o 3).|
|5|Calcula `bpp = bits / 8` y `stride` con la fórmula del BMP.|
|6|`malloc` para el encabezado completo (`offset` bytes), `rewind` y lo lee entero.|
|7|`malloc` para los píxeles (stride × alto) y los lee de una sola vez con fread.|

### `guardar_imagen`

```c
void guardar_imagen(const char *nombre, const Imagen *img, const unsigned char *pix);
```

Crea el archivo y escribe:
* El encabezado original, `img->offset` bytes
* Los píxeles recibidos en `pix`, `stride × alto` bytes. 
Como ninguna transformación cambia las dimensiones ni el formato, el encabezado original sigue siendo válido para la salida. Recibe `pix` por separado porque lo que se guarda es el buffer de **resultado**, no los píxeles originales.

### `gris`

```c
static inline unsigned char gris(const unsigned char *p){
    return (unsigned char)(0.21 * p[2] + 0.72 * p[1] + 0.07 * p[0]);
}
```

Recibe un píxel en orden B,G,R y devuelve su luminosidad. El verde pesa más porque el ojo humano es más sensible a él. La usan todas las transformaciones `_bn` y los bordes.

### Inversiones

Las cuatro paralelizan sobre las filas con `#pragma omp parallel for`.

#### `inv_hor_color`
Espejo horizontal. El píxel `x` del destino se toma del píxel `ancho-1-x` de la misma fila:

```c
s = src + y*stride + (ancho-1-x)*bpp;
d = dst + y*stride + x*bpp;
memcpy(d, s, bpp);
```

Al final de cada fila copia el padding original para conservar la estructura del archivo.

#### `inv_hor_bn`
Igual que la anterior, pero en lugar de copiar calcula `g = gris(s)` y escribe `d[0] = d[1] = d[2] = g`. Si el BMP es de 32 bits, copia también el canal alfa (`d[3] = s[3]`).

#### `inv_ver_color`
Espejo vertical. La fila `y` del destino es la fila `alto-1-y` del origen, y se copia completa (con padding) con un solo `memcpy`:

```c
memcpy(dst + y*stride, src + (alto-1-y)*stride, stride);
```

#### `inv_ver_bn`
Espejo vertical convirtiendo cada píxel a gris. Recorre la fila de origen `alto-1-y` y escribe en la fila `y`; copia el padding y el alfa.

### Funciones auxiliares de convolución.

Funciones auxiliares que usan el blur y los bordes.

| Función | Qué hace |
|:--:|--|
| `clamp_l(v, lo, hi)` | Limita `v` al rango `[lo, hi]`. |
| `pix_en(img, src, x, y)` | Devuelve un puntero al píxel `(x, y)`. Si las coordenadas caen fuera de la imagen, usa el píxel más cercano del borde (clamp). Así se pueden leer "vecinos" de los píxeles del borde sin salirse de la memoria. |
| `copiar_padding(img, src, dst, y)` | Copia los bytes de relleno de la fila `y` del origen al destino. |

### Desenfoque (blur)

#### `blur_separable` (interna, `static`)

```c
static void blur_separable(const Imagen *img, const unsigned char *src,
                           unsigned char *dst, int bn);
```

Es la base de las dos funciones de blur. El parámetro `bn` elige color (0) o gris (1).

**1. Kernel gaussiano 1D.** Calcula `2·BLUR_R + 1` pesos (21 con `BLUR_R = 50`) con `sigma = R/2`:

```c
w[i] = expf(-(i*i) / (2*sigma*sigma));   // y luego se divide entre la suma
```

Al normalizar, los pesos suman 1, así la imagen no se oscurece ni se aclara.

**2. Dos pasadas.** Un gaussiano 2D equivale a aplicar uno 1D en horizontal y otro en vertical:

| Método | Lecturas por píxel |
|:--:|:--:|
| Kernel 2D directo (21×21) | 441 |
| Dos pasadas 1D | 42 |

* **Pasada horizontal:** cada píxel se reemplaza por el promedio ponderado de sus 21 vecinos de la misma fila. El resultado va a `tmp`, un buffer temporal de `float`.
* **Pasada vertical:** igual, pero sobre las columnas de `tmp`. Se redondea (`+ 0.5f`) y se escribe en `dst`.
* En modo `bn`, cada vecino se pasa por `gris()` antes de promediar y `tmp` usa 1 canal en vez de 3.

Se usa `float` en `tmp` para no perder precisión entre pasadas. El tamaño del desenfoque se controla con:

```c
#define BLUR_R 10   // más grande = más desenfoque y más tiempo
```

#### `blur_color` y `blur_bn`
Envoltorios que llaman a `blur_separable(img, src, dst, 0)` y `blur_separable(img, src, dst, 1)`.

### Detección de bordes (Sobel)

Ambas producen una imagen en gris a partir del gris de los vecinos 3×3 de cada píxel (usando `pix_en` para los bordes de la imagen).

#### `borde_dx` (bordes verticales)
Resta la columna izquierda de la derecha, con la fila central pesando el doble:

```
 -1  0  +1
 -2  0  +2
 -1  0  +1
```

#### `borde_dy` (bordes horizontales)
Resta la fila superior de la inferior, con la columna central pesando el doble:

```
 -1  -2  -1
  0   0   0
 +1  +2  +1
```

**Interpretación del resultado:**

| Zona de la imagen | Valor | Aspecto |
|:--:|:--:|:--:|
| Brillo uniforme | cercano a 0 | negro |
| Cambio brusco de brillo | alto | blanco |

El gradiente puede ser negativo, así que se toma el valor absoluto y se limita a 255.

### `typedef Transformacion` y `main`

```c
typedef void (*Transformacion)(const Imagen*, const unsigned char*, unsigned char*);
```

**Define un tipo:** Puntero a función con la forma común de las transformaciones". Permite tratarlas como datos.

#### `main`

Declara dos arreglos paralelos (mismo orden):

```c
const char *nombres[8] = { "inv_hor_color", ..., "borde_dy" };
Transformacion funcs[8] = { inv_hor_color, ..., borde_dy };
```

Flujo:

1. **Crea las carpetas** `resultados_transformaciones/` y una subcarpeta por transformación con `mkdir` (si ya existen, falla sin consecuencias).
2. **Carga las 10 imágenes** con `leer_imagen` y hace `malloc` de un buffer de salida `dest[i]` para cada una. Si alguna carga falla, termina con código 1.
3. **Ciclo principal:** para cada transformación `t` y cada imagen `n`:
   ```c
   funcs[t](&img[n], img[n].pix, dest[n]);   // transforma
   guardar_imagen(outpath, &img[n], dest[n]); // guarda en su carpeta
   ```
   Mide el tiempo de cada transformación con `omp_get_wtime()` e imprime el resultado.
4. **Libera la memoria** (`free`) de todo lo reservado.

> **Nota sobre los tiempos:** el tiempo impreso incluye el guardado en disco, no solo el cálculo.

## Uso de `malloc` y gestión de memoria

### ¿Qué es y por qué se usa?

`malloc(n)` pide `n` bytes al **heap** (memoria dinámica) y devuelve un puntero al bloque, o `NULL` si no hay memoria. Cada bloque reservado debe devolverse con `free`; si no, queda ocupado hasta que el programa termina (**fuga de memoria**).

Se usa `malloc` porque:

- El tamaño de las imágenes **se conoce hasta leer el archivo** (depende de `ancho`, `alto` y `bpp`), así que no se puede usar un arreglo de tamaño fijo.
- Las imágenes son grandes. Un arreglo local (en el *stack*) tiene un límite de pocos MB y provocaría un desbordamiento. El heap permite bloques mucho mayores.
- Los datos deben seguir vivos después de que termine la función que los crea (`leer_imagen` reserva y `main` usa y libera).