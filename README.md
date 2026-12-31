[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.19462925.svg)](https://doi.org/10.5281/zenodo.19462925)
[![Licencia CC BY 4.0](https://img.shields.io/badge/license-CC--BY%204.0-lightgrey)](LICENSE)

# Minería de Datos

Repositorio educativo abierto en español, dedicado a los fundamentos de la minería de datos, el análisis exploratorio, la preparación de datos, el aprendizaje automático y el aprendizaje profundo.

Los recursos están organizados para la consulta y el aprendizaje autónomo. Cada lectura y práctica se puede utilizar de manera independiente.

**[Acceder al portal de Minería de Datos](https://juliopez.github.io/Mineria-Datos/)**

## Qué encontrarás

- Apuntes que desarrollan los conceptos y métodos fundamentales.
- Notebooks reproducibles en Python, compatibles con Google Colab.
- Conjuntos de datos educativos y sus diccionarios.
- Un caso introductorio sobre la transformación de datos en decisiones.
- Una serie de videos explicativos como complemento a las lecturas.

## Estructura del repositorio

| Directorio | Contenido |
| --- | --- |
| [`apuntes/`](apuntes/) | 12 documentos de fundamentos, clasificación, evaluación, redes neuronales y pipelines. |
| [`notebooks/`](notebooks/) | 7 prácticas independientes de exploración, calidad, preparación, modelamiento y evaluación. |
| [`datasets/`](datasets/) | 3 conjuntos de datos CSV y sus diccionarios de variables. |
| [`Sesiones/`](Sesiones/) | Caso introductorio y materiales complementarios disponibles. |
| [`_data/`](_data/), [`_layouts/`](_layouts/), [`assets/`](assets/) | Datos de navegación, plantillas y recursos visuales del portal. |

La infraestructura del portal utiliza GitHub Pages y Jekyll (`index.md`, `_config.yml`).

## Apuntes y temas

La numeración ofrece un recorrido sugerido, no una secuencia obligatoria.

### Fundamentos y preparación de datos

- [01. Introducción y motivación](apuntes/01%20Introducci%C3%B3n%20y%20motivaci%C3%B3n.md)
- [02. Visualización y tipos de datos](apuntes/02%20Visualizaci%C3%B3n%20y%20tipos%20de%20datos.md)
- [03. Preprocesamiento y calidad de datos](apuntes/03%20Preprocesamiento%20y%20calidad%20de%20datos.md)
- [04. Datos faltantes y valores atípicos](apuntes/04%20Datos%20faltantes%20y%20valores%20at%C3%ADpicos.md)

### Modelamiento y evaluación

- [05. Normalización vs. estandarización](apuntes/05%20Normalizaci%C3%B3n%20vs%20estandarizaci%C3%B3n.md)
- [06. Métodos de clasificación](apuntes/06%20M%C3%A9todos%20de%20clasificaci%C3%B3n.md)
- [07. Evaluación de modelos](apuntes/07%20Evaluaci%C3%B3n%20de%20modelos.md)
- [08. Descenso de gradiente](apuntes/08%20Descenso%20de%20gradiente.md)

### Redes neuronales y flujos de trabajo

- [09. Redes neuronales: ideas fundamentales](apuntes/09%20Redes%20neuronales%20ideas%20fundamentales.md)
- [10. Deep Learning: CNN y Transformers](apuntes/10%20Deep%20Learning%20CNN%20y%20Transformers.md)
- [11. Pipelines en Minería de Datos y Deep Learning](apuntes/11%20Pipelines%20en%20Miner%C3%ADa%20de%20Datos%20y%20Deep%20Learning.md)
- [12. Arquitecturas de Deep Learning](apuntes/12%20Arquitecturas%20Deep%20Learning.md)

## Prácticas en Python

Las prácticas incluyen una pregunta, datos de entrada, código ejecutable y elementos para interpretar los resultados. Se pueden abrir directamente en Google Colab.

- [Explorar factores asociados a la deserción estudiantil](notebooks/actividad_semana2_eda_desercion.ipynb) · [Abrir en Colab](https://colab.research.google.com/github/juliopez/Mineria-Datos/blob/main/notebooks/actividad_semana2_eda_desercion.ipynb)
- [Explorar un conjunto de datos de retail](notebooks/notebook_semana2_EDA.ipynb) · [Abrir en Colab](https://colab.research.google.com/github/juliopez/Mineria-Datos/blob/main/notebooks/notebook_semana2_EDA.ipynb) · [Ver cápsula práctica](https://youtu.be/iYL_VLrREmc)
- [Limpiar datos de retail y comprobar el resultado](notebooks/notebook_semana3_limpieza_datos.ipynb) · [Abrir en Colab](https://colab.research.google.com/github/juliopez/Mineria-Datos/blob/main/notebooks/notebook_semana3_limpieza_datos.ipynb) · [Ver cápsula práctica](https://youtu.be/qBpiXix9bbE)
- [Construir un diagnóstico de clientes omnicanal](notebooks/Proyecto_Integrador-Avance_1.ipynb) · [Abrir en Colab](https://colab.research.google.com/github/juliopez/Mineria-Datos/blob/main/notebooks/Proyecto_Integrador-Avance_1.ipynb)

- [Preparar y transformar datos de clientes retail](notebooks/01_preparacion_transformacion.ipynb) · [Abrir en Colab](https://colab.research.google.com/github/juliopez/Mineria-Datos/blob/main/notebooks/01_preparacion_transformacion.ipynb) · [Ver cápsula práctica](https://youtu.be/z6PZ_zzaAMA)
- [Descubrir grupos y predecir categorías](notebooks/02_modelos_descriptivos_predictivos.ipynb) · [Abrir en Colab](https://colab.research.google.com/github/juliopez/Mineria-Datos/blob/main/notebooks/02_modelos_descriptivos_predictivos.ipynb) · [Ver cápsula práctica](https://youtu.be/6J5WgGd5IJM)
- [Evaluar e interpretar un clasificador](notebooks/03_evaluacion_interpretacion.ipynb) · [Abrir en Colab](https://colab.research.google.com/github/juliopez/Mineria-Datos/blob/main/notebooks/03_evaluacion_interpretacion.ipynb) · [Ver cápsula práctica](https://youtu.be/fpyOYWA__Ms)

## Conjuntos de datos

| Caso | CSV | Diccionario |
| --- | --- | --- |
| Deserción estudiantil · 100 registros, 7 variables | [Descargar CSV](https://raw.githubusercontent.com/juliopez/Mineria-Datos/refs/heads/main/datasets/desercion_estudiantes.csv) | [Markdown](datasets/data_dictionary_desercion.md) · [CSV](https://raw.githubusercontent.com/juliopez/Mineria-Datos/refs/heads/main/datasets/data_dictionary_desercion.csv) |
| Clientes retail omnicanal · 154 registros, 10 variables | [Descargar CSV](https://raw.githubusercontent.com/juliopez/Mineria-Datos/refs/heads/main/datasets/clientes_retail_omnicanal.csv) | [Markdown](datasets/data_dictionary_clientes_retail_omnicanal.md) · [CSV](https://raw.githubusercontent.com/juliopez/Mineria-Datos/refs/heads/main/datasets/data_dictionary_clientes_retail_omnicanal.csv) |
| Clientes retail, versión reducida para limpieza · 15 registros, 6 variables | [Descargar CSV](https://raw.githubusercontent.com/juliopez/Mineria-Datos/refs/heads/main/datasets/clientes_retail_video_limpieza.csv) | [Diccionario del conjunto completo](datasets/data_dictionary_clientes_retail_omnicanal.md) |

Los datos se diseñaron con fines educativos y pueden contener problemas de calidad intencionales. La versión reducida utiliza seis variables descritas en el diccionario del conjunto completo.

[Catálogo de datos en el portal](https://juliopez.github.io/Mineria-Datos/datasets/) · [Archivos originales y diccionarios](datasets/README.md)

## Recursos complementarios

- [Caso: de los datos a las decisiones](https://juliopez.github.io/Mineria-Datos/Sesiones/Sesion_1/)
- [Serie de videos en YouTube](https://www.youtube.com/playlist?list=PLrc3rKEj3Qc9DCowe-5CIWmYlngJLLOw8)

## Cómo citar

López Núñez, J. (2026). *Minería de Datos – Apuntes y Recursos*. Zenodo. https://doi.org/10.5281/zenodo.19462925

## Autor y licencia

**Julio López Núñez**  
Doctor en Política y Gestión Educacional  
Ingeniero en Computación e Informática  

[GitHub](https://github.com/juliopez) · [Google Scholar](https://scholar.google.com/citations?user=KFblu1EAAAAJ&hl=es) · [ORCID](https://orcid.org/0000-0002-7920-1563)

Licencia [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE). Puedes reutilizar, adaptar y compartir el material indicando la autoría original.
