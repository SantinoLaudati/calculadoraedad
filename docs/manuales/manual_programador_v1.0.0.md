---
tipo: manual
kicker: Manual del Programador
titulo: Calculadora de Edad
subtitulo: Actividad 1 – Revisión integral (Python & C++)
proyecto: calculadoraedad
actividad: Actividad 1 – LPR 2026
version: v1.0.0
salida: manual_programador_v1.0.0.pdf
---

**Autor:** Santino Laudati – 5.º 3.ª · Cuenta de GitHub: [SantinoLaudati](https://github.com/SantinoLaudati)

# 1. Propósito del documento

Este manual describe la arquitectura interna, las funciones, los requisitos de compilación y las pautas de mantenimiento de la **Calculadora de Edad**, desarrollada en C++ (`proyecto_cpp/main.cpp`) y Python (`proyecto_python/main.py`).

# 2. Requisitos del entorno

| Herramienta | Uso |
|---|---|
| Windows 10/11 | Sistema operativo |
| g++ (MSYS2 UCRT64) / OnlineGDB | Compilador de C++ |
| Python 3.10 o superior | Intérprete de Python |
| Visual Studio Code | Editor / IDE |
| Git | Control de versiones |

# 3. Estructura del repositorio

```
calculadoraedad/
├── .gitignore  ├── LICENSE  ├── README.md
├── capturas/               evidencias de ejecución
├── docs/                   informe APA v7 + manuales
├── proyecto_cpp/main.cpp   versión C++
└── proyecto_python/main.py versión Python
```

# 4. Flujo del programa

1. Muestra el encabezado con el nombre del estudiante (`Santino Laudati - 5to 3ra`).
2. Solicita día, mes y año de nacimiento.
3. Si se ingresan caracteres no numéricos (`cin.fail()` en C++, `ValueError` en Python), informa el error.
4. `esFechaValida()` / `es_fecha_valida()` aplica el filtro de consistencia de calendario (1900–2026, meses de 30/31 días, febrero y bisiestos).
5. Calcula la edad respecto al 8/7/2026 y descuenta 1 si todavía no cumplió años en el año actual.
6. Valida que la fecha no sea posterior a la fecha actual (`edad < 0`).

# 5. Referencia de funciones

- `esBisiesto(int anio)` / `es_bisiesto(anio)`: devuelve verdadero si `(anio % 4 == 0 && anio % 100 != 0) || (anio % 400 == 0)`.
- `esFechaValida(int d, int m, int a)` / `es_fecha_valida(d, m, a)`: verifica que la fecha exista en el calendario real.

# 6. Compilación y ejecución

```powershell
g++ proyecto_cpp/main.cpp -o proyecto_cpp/calculadoraedad.exe
.\proyecto_cpp\calculadoraedad.exe
python proyecto_python/main.py
```

# 7. Guía de mantenimiento

- Para actualizar la fecha actual, modificar `diaA`, `mesA`, `anioA` en ambos archivos de manera sincronizada.
- Mantener los mensajes de consola sin tildes para evitar errores de codificación en Windows.