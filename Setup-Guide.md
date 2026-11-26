## 1. Requisitos y Comandos de Compilación

### Linux o WSL en Windows
Para compilar el código fuente en entornos Linux o mediante WSL en Windows con soporte completo para multihilos con OpenMP, sigue estos pasos:

#### Requisitos Previos
Asegúrate de contar con el compilador GCC y las librerías de desarrollo de OpenMP:
```bash
sudo apt update && sudo apt install -y build-essential libomp-dev
```

#### Ajuste de Compatibilidad en el Código Fuente (`main`)
Como la versión actual del código utiliza la cabecera `<direct.h>` y la función `_mkdir()` nativa de Windows, si compilas en Linux/POSIX deberás reemplazar `<direct.h>` por `<sys/stat.h>` y agregar el segundo argumento de permisos (`0777`) en la creación de directorios:
```c
// En Linux / POSIX:
mkdir("resultados_transformaciones", 0777);
for (int t = 0; t < NUM_T; t++) {
    char dir[150];
    sprintf(dir, "resultados_transformaciones/%s", nombres[t]);
    mkdir(dir, 0777);
}
```

#### Comando de Compilación y Ejecución
Sitúate en la carpeta del proyecto (`transformaciones.h` y `px_transform.c`) y compila enlazando OpenMP (`-fopenmp`) y la librería matemática (`-lm`):
```bash
gcc -O2 -fopenmp px_transform.c -o px_transform -lm
./px_transform
```

---

### Windows (Nativo)
Para compilar y ejecutar el proyecto de forma nativa en sistemas Windows con soporte multihilo mediante OpenMP:

#### Requisitos Previos
* Contar con un entorno de compilación compatible con GCC de **32 bits (`x86`)** para Windows (como MinGW-w64 o WinLibs UCRT) con soporte habilitado para OpenMP (`libgomp`):
  ```powershell
  winget install -e --id BrechtSanders.WinLibs.POSIX.UCRT --architecture x86
  ```
* Agregar la ruta de los binarios del compilador (`bin`) a las **Variables de Entorno (`PATH`)** del sistema.

#### Modo 1: Compilar Librería Compartida para la Interfaz Gráfica (`px_transform.dll`)
Se compila como librería dinámica (`-shared`) con enlazado estático (`-static`) para evitar dependencias externas y con `-DBUILD_LIB` para omitir la función `main()` de consola:
```powershell
gcc -shared -O2 -fopenmp -static -DBUILD_LIB px_transform.c -o px_transform.dll -lm
```

#### Modo 2: Compilar Ejecutable de Consola (`px_transform.exe`)
El código fuente ya incluye `<direct.h>` y `_mkdir()` listos para Windows. Para generar y correr el binario de terminal sobre el lote de 10 imágenes:
```powershell
gcc -fopenmp -O2 px_transform.c -o px_transform.exe -lm
.\px_transform.exe
```

---

## 2. Requisitos y Ejecución de la Interfaz Gráfica (GUI)

### Dependencias
* **Python 3.12 (32 bits) con soporte para `tkinter`:** Debe coincidir con la arquitectura de 32 bits de `px_transform.dll`:
  ```powershell
  winget install -e --id Python.Python.3.12 --architecture x86
  ```
* **Pillow (PIL):** Utilizada para renderizar las vistas previas en formato `.bmp` dentro de la ventana:
  ```powershell
  & "$env:LOCALAPPDATA\Programs\Python\Python312-32\python.exe" -m pip install pillow
  ```

### Ejecutar la Aplicación
Una vez compilada la librería compartida (`px_transform.dll`) en el mismo directorio, se ejecuta:
```powershell
& "$env:LOCALAPPDATA\Programs\Python\Python312-32\python.exe" .\AppTranformacionesAlfa.py
```

### Empaquetado Portable (Opcional)
Para generar un ejecutable `.exe` autónomo que funcione en otras PC sin instalar Python, Pillow ni GCC:
```powershell
& "$env:LOCALAPPDATA\Programs\Python\Python312-32\python.exe" -m pip install pyinstaller
& "$env:LOCALAPPDATA\Programs\Python\Python312-32\python.exe" -m PyInstaller --onefile --windowed --add-data "px_transform.dll;." --name "PX_Transform" .\AppTranformacionesAlfa.py
```