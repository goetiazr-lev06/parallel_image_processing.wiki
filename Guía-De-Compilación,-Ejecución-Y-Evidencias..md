Esta sección proporciona las instrucciones técnicas necesarias para configurar el entorno, compilar de forma modular y ejecutar el sistema de procesamiento paralelo de imágenes, junto con las evidencias de su correcta operación.

# Requisitos Y Comandos De Compilación.
## Linux o WSL en Windows.
Para compilar el código fuente en entornos Linux o mediante WSL en Windows con soporte completo para multihilos con OpenMP, sigue estos pasos:
### Requisitos Previos.
Asegúrate de contar con el compilador GCC y las librerías de desarrollo de OpenMP:

`sudo apt update
sudo apt install -y build-essential libomp-dev`

### Comando De Compilación.
Como el código está dividido de forma modular (transformaciones.h y px_transform.c), sitúate en la carpeta del proyecto y ejecuta el siguiente comando de compilación con optimización máxima (-O3) y soporte paralelo (-fopenmp):

`gcc -O3 -fopenmp transform.c -o transform`

### Comando De Ejecución.
Para correr el sistema y medir los tiempos de procesamiento del lote de 10 imágenes de gran formato, ejecuta el binario desde la terminal:

`./transform`

## Windows.
### Requisitos Previos.
### Comando De Compilación.
`gcc -fopenmp -O2 px_transform.c -o px_transform.exe -lm`
### Comando De Ejecución.
`.\px_transform.exe `

## Windows.

Para compilar y ejecutar el proyecto de forma nativa en sistemas Windows con soporte multihilo mediante OpenMP, sigue las instrucciones descritas a continuación:

### Requisitos Previos.
* Contar con un entorno de compilación compatible con GCC para Windows, como **MinGW-w64** o **MSYS2**, con soporte habilitado para **OpenMP** (`libgomp`).
* Agregar la ruta de los binarios del compilador (por ejemplo, `C:\msys64\ucrt64\bin` o `C:\MinGW\bin`) a las **Variables de Entorno (`PATH`)** del sistema.

### Ajuste de Compatibilidad en el Código Fuente (`main`).
Debido a diferencias en la firma de la función `mkdir` de la librería `<sys/stat.h>` / `<direct.h>` entre sistemas POSIX (Linux) y la API de Windows (MinGW), **es necesario eliminar el segundo argumento de permisos (`0777`)** en las llamadas de creación de directorios dentro de la función `main()` antes de compilar:

**Código original (Linux/POSIX):**
```c
    mkdir("resultados_transformaciones", 0777);
    for (int t = 0; t < NUM_T; t++) {
        char dir[150];
        sprintf(dir, "resultados_transformaciones/%s", nombres[t]);
        mkdir(dir, 0777);
    }
```
**Código edición Windows:**
```c
    mkdir("resultados_transformaciones");
    for (int t = 0; t < NUM_T; t++) {
        char dir[150];
        sprintf(dir, "resultados_transformaciones/%s", nombres[t]);
        mkdir(dir);
    }
```
**

# Estructura Del Repositorio.
Para que el programa localice de forma automática las imágenes de prueba, la jerarquía de archivos en tu repositorio debe organizarse de la siguiente manera:

Entrega1/
│
├── transformaciones.h      # Declaraciones y prototipos de funciones
├── px_transform.c          # Lógica principal, E/S y pruebas con OpenMP
├── px_transform            # Archivo binario ejecutable (generado tras compilar)
└── imagenes/               # Carpeta contenedora del lote de prueba
    ├── img1.bmp
    ├── img2.bmp
    ├── img3.bmp
    ├── img4.bmp
    ├── img5.bmp
    ├── img6.bmp
    ├── img7.bmp
    ├── img8.bmp
    ├── img9.bmp
    └── img10.bmp

# Evidencia Visual De Interfaz Y Ejecución.
