# Supervivencia en el Titanic por clase del pasaje

Análisis exploratorio de datos del Grupo 2 para MCDI503, Exploración Inteligente para la Ciencia de Datos (UNAB). El proyecto examina cómo varió la supervivencia por clase del pasaje y sexo registrado, y cómo la cobertura de la edad condiciona su análisis.

El [notebook ejecutado](mcdi503_f1_sumativo_grupo2.ipynb) contiene el diagnóstico de los datos, las decisiones de preparación, las tablas, las figuras y las referencias históricas.

## Hallazgos

- Sobrevivió el 63,0 % de primera clase, el 47,3 % de segunda y el 24,2 % de tercera. La brecha entre primera y tercera fue de 38,7 puntos porcentuales, calculada antes de redondear.
- La brecha fue de 46,8 puntos porcentuales en la categoría femenina y de 23,3 en la masculina. Las categorías incluyen menores de edad.
- Faltan 177 de las 891 edades. La comparación de edades describe los registros observados. El CSV permite cuantificar las diferencias de supervivencia por clase. La explicación de los mecanismos de evacuación se discute como hipótesis histórica.

El notebook `mcdi503_f23_sumativo_grupo2.ipynb` amplía el diagnóstico, las transformaciones y el análisis de la Fase 1.

## Ejecutar en VS Code (Windows)

Abre la carpeta completa `titanic-eda`. Selecciona **Magíster · Python 3.13** si lo tienes registrado. También puedes preparar una `.venv` con Python 3.13 y las versiones de este proyecto.

> Si el proyecto ya tiene un entorno virtual Python 3.13, basta con instalar los requisitos en ese mismo entorno antes de reiniciar el kernel.

```powershell
python --version
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m pip check
```

En el selector de kernel de VS Code, elige **Jupyter Kernels → Magíster · Python 3.13** o **Python Environments → .venv**. Reinicia el kernel y pulsa **Run All**. El diagnóstico inicial compara las versiones instaladas con `requirements.txt` y verifica las importaciones. La carga valida las dimensiones, las columnas y el SHA-256 del CSV tras normalizar los finales de línea.

Las versiones directas se actualizaron y verificaron con Python 3.13.5. Incluyen ipykernel 7.4.0, IPython 9.19.1, NumPy 2.5.5, pandas 3.1.2 y Matplotlib 3.11.2. La instalación para otros equipos requiere acceso al índice de paquetes o a un conjunto local de ruedas compatibles.

## Datos

`data/raw/titanic.csv` conserva los 891 registros y 15 variables del [CSV de Seaborn en la revisión utilizada](https://github.com/mwaskom/seaborn-data/blob/71e2436a092d714350de0fc409ca8a8714e7e78f/titanic.csv).
