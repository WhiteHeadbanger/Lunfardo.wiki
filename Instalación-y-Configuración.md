# Requisitos previos
Para ejecutar Lunfardo, es necesario contar con:

- Python 3 instalado en el sistema.
- Un terminal o consola para ejecutar los comandos.
- Acceso a internet si se desea clonar el repositorio desde GitHub.

# Instalación
Para instalar Lunfardo, seguí estos pasos:

1. Clonar el repositorio desde GitHub:
```sh
git clone https://github.com/WhiteHeadbanger/Lunfardo.git
```

2. Ingresar al directorio del proyecto:
```sh
cd lunfardo
```

3. (Opcional) Crear un entorno virtual:

Con Python venv
```sh
python3 -m venv venv
venv/scripts/activate
```

Con uv (recomendado)
```sh
uv venv
.venv/scripts/activate
```

4. Instalar dependencias:

Con pip
```sh
pip install -r requirements.txt
```

Con uv
```sh
uv sync
```

# Ejecución del intérprete

Una vez instalado, Lunfardo se puede ejecutar en modo interactivo:
```sh
cd src
python3 run.py
```

Esto abrirá un prompt donde se pueden escribir comandos de Lunfardo directamente.

# Uso de archivos `.lunf`

También es posible ejecutar archivos escritos en Lunfardo:
`ejecutar("nombre_del_archivo.lunf")`

Por defecto, los archivos deben estar ubicados dentro de la carpeta `src/examples`.

Si se desea cambiar la ubicación permitida para la ejecución de archivos, se debe modificar el método exec_ejecutar() en el archivo `src/lunfardo_types/laburo.py`, esta decisión está basada en que el proyecto todavía está en desarrollo, pero próximamente se podrá ejecutar archivos con cualquier ruta, absoluta o relativa.

Con estos pasos, Lunfardo ya estará listo para usarse.