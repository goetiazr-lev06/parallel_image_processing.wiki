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

### rd32
```c
static unsigned int rd32(const unsigned char *p){
    return p[0] | (p[1] << 8) | (p[2] << 16) | ((unsigned)p[3] << 24);
}
```
Junta 4 bytes consecutivos (little endian) en un entero de 32 bits. Cada `<< 8` coloca el byte en su posición. Se usa para leer offset, ancho, alto y compresión del encabezado. Es `static`: solo es visible dentro de este archivo.

### leer_imagen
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



```c
```
```c
```
```c
```


```c
```

