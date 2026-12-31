# Prácticas de Minería de Datos

[Volver al repositorio](../README.md) · [Abrir catálogo en el portal](https://juliopez.github.io/Mineria-Datos/notebooks/)

Cada notebook es una práctica autónoma en Python. Abre Google Colab, guarda una copia y ejecuta las celdas en orden. Los datos se cargan automáticamente desde GitHub; no se requiere ejecutar un notebook anterior. Consulta los resultados y sus límites de interpretación.

## Explorar factores asociados a la deserción estudiantil

¿Qué patrones de asistencia, rendimiento y estado final aparecen en un conjunto de datos educativo?

**Resultado:** Exploración de variables, calidad y patrones de deserción.

- [Abrir en Google Colab](https://colab.research.google.com/github/juliopez/Mineria-Datos/blob/main/notebooks/actividad_semana2_eda_desercion.ipynb)
- [Notebook en GitHub](actividad_semana2_eda_desercion.ipynb)
- [CSV](https://raw.githubusercontent.com/juliopez/Mineria-Datos/refs/heads/main/datasets/desercion_estudiantes.csv) · [Diccionario](../datasets/data_dictionary_desercion.md) · [Diccionario CSV](https://raw.githubusercontent.com/juliopez/Mineria-Datos/refs/heads/main/datasets/data_dictionary_desercion.csv)

## Explorar un conjunto de datos de retail

¿Qué revela una inspección inicial de las compras y sus variables?

**Resultado:** Distribuciones, tipos y primeras relaciones sin modificar los datos.

- [Abrir en Google Colab](https://colab.research.google.com/github/juliopez/Mineria-Datos/blob/main/notebooks/notebook_semana2_EDA.ipynb)
- [Notebook en GitHub](notebook_semana2_EDA.ipynb)
- [Cápsula de análisis exploratorio](https://youtu.be/iYL_VLrREmc) · La cápsula muestra una versión anterior con carga manual del CSV y algunos gráficos adicionales; la práctica actual descarga los datos desde GitHub y excluye id_cliente como medida analítica.
- [CSV](https://raw.githubusercontent.com/juliopez/Mineria-Datos/refs/heads/main/datasets/clientes_retail_video_limpieza.csv) · [Diccionario](../datasets/data_dictionary_clientes_retail_omnicanal.md) · [Diccionario CSV](https://raw.githubusercontent.com/juliopez/Mineria-Datos/refs/heads/main/datasets/data_dictionary_clientes_retail_omnicanal.csv)

## Limpiar datos de retail y comprobar el resultado

¿Cómo cambian los datos al resolver faltantes, duplicados y categorías inconsistentes?

**Resultado:** Comparación verificable antes y después de la limpieza.

- [Abrir en Google Colab](https://colab.research.google.com/github/juliopez/Mineria-Datos/blob/main/notebooks/notebook_semana3_limpieza_datos.ipynb)
- [Notebook en GitHub](notebook_semana3_limpieza_datos.ipynb)
- [Cápsula de limpieza de datos](https://youtu.be/qBpiXix9bbE)
- [CSV](https://raw.githubusercontent.com/juliopez/Mineria-Datos/refs/heads/main/datasets/clientes_retail_video_limpieza.csv) · [Diccionario](../datasets/data_dictionary_clientes_retail_omnicanal.md) · [Diccionario CSV](https://raw.githubusercontent.com/juliopez/Mineria-Datos/refs/heads/main/datasets/data_dictionary_clientes_retail_omnicanal.csv)

## Construir un diagnóstico de clientes omnicanal

¿Qué problemas y patrones conviene detectar antes de analizar un conjunto completo de clientes?

**Resultado:** Diagnóstico reproducible del conjunto completo y decisiones fundamentadas.

- [Abrir en Google Colab](https://colab.research.google.com/github/juliopez/Mineria-Datos/blob/main/notebooks/Proyecto_Integrador-Avance_1.ipynb)
- [Notebook en GitHub](Proyecto_Integrador-Avance_1.ipynb)
- [CSV](https://raw.githubusercontent.com/juliopez/Mineria-Datos/refs/heads/main/datasets/clientes_retail_omnicanal.csv) · [Diccionario](../datasets/data_dictionary_clientes_retail_omnicanal.md) · [Diccionario CSV](https://raw.githubusercontent.com/juliopez/Mineria-Datos/refs/heads/main/datasets/data_dictionary_clientes_retail_omnicanal.csv)

## Preparar y transformar datos de clientes retail

¿Cómo se preparan variables numéricas y categóricas para un análisis reproducible?

**Resultado:** Transformaciones de variables y comparación de escalas, con el ajuste separado de los nuevos datos.

- [Abrir en Google Colab](https://colab.research.google.com/github/juliopez/Mineria-Datos/blob/main/notebooks/01_preparacion_transformacion.ipynb)
- [Notebook en GitHub](01_preparacion_transformacion.ipynb)
- [Cápsula de preparación y transformación de datos](https://youtu.be/z6PZ_zzaAMA)
- [CSV clientes_retail_omnicanal.csv](https://raw.githubusercontent.com/juliopez/Mineria-Datos/refs/heads/main/datasets/clientes_retail_omnicanal.csv) · [Diccionario](../datasets/data_dictionary_clientes_retail_omnicanal.md) · [Diccionario CSV](https://raw.githubusercontent.com/juliopez/Mineria-Datos/refs/heads/main/datasets/data_dictionary_clientes_retail_omnicanal.csv)

## Descubrir grupos y predecir categorías

¿En qué se diferencian descubrir grupos y predecir una categoría conocida?

**Resultado:** Segmentación descriptiva por K-means y clasificación supervisada, con una referencia de comparación.

- [Abrir en Google Colab](https://colab.research.google.com/github/juliopez/Mineria-Datos/blob/main/notebooks/02_modelos_descriptivos_predictivos.ipynb)
- [Notebook en GitHub](02_modelos_descriptivos_predictivos.ipynb)
- [Cápsula de modelos descriptivos y predictivos](https://youtu.be/6J5WgGd5IJM)
- [CSV desercion_estudiantes.csv](https://raw.githubusercontent.com/juliopez/Mineria-Datos/refs/heads/main/datasets/desercion_estudiantes.csv) · [Diccionario](../datasets/data_dictionary_desercion.md) · [Diccionario CSV](https://raw.githubusercontent.com/juliopez/Mineria-Datos/refs/heads/main/datasets/data_dictionary_desercion.csv)

## Evaluar e interpretar un clasificador

¿Qué revelan las métricas sobre los aciertos y errores de un clasificador en datos no usados para entrenar?

**Resultado:** Comparación con una línea base, matriz de confusión y métricas fuera de entrenamiento.

- [Abrir en Google Colab](https://colab.research.google.com/github/juliopez/Mineria-Datos/blob/main/notebooks/03_evaluacion_interpretacion.ipynb)
- [Notebook en GitHub](03_evaluacion_interpretacion.ipynb)
- [Cápsula de evaluación e interpretación de modelos](https://youtu.be/fpyOYWA__Ms)
- [CSV desercion_estudiantes.csv](https://raw.githubusercontent.com/juliopez/Mineria-Datos/refs/heads/main/datasets/desercion_estudiantes.csv) · [Diccionario](../datasets/data_dictionary_desercion.md) · [Diccionario CSV](https://raw.githubusercontent.com/juliopez/Mineria-Datos/refs/heads/main/datasets/data_dictionary_desercion.csv)

[Apuntes](../apuntes/README.md) · [Recursos complementarios](../Sesiones/README.md) · [Licencia CC BY 4.0](../LICENSE)
