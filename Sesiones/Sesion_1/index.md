---
layout: default
title: De los datos a las decisiones
---

[Inicio]({{ '/' | relative_url }}) / Caso introductorio

# De los datos a las decisiones

Una cadena de supermercados detecta que sus ventas han disminuido durante los últimos tres meses. A partir de esta situación, distintas disciplinas relacionadas con el análisis de datos pueden abordar el problema desde perspectivas diferentes. 

**Business Intelligence (BI)**, por ejemplo, permitiría visualizar lo que está ocurriendo mediante *dashboards*, indicadores y reportes, identificando sucursales con menores ventas, productos más afectados o variaciones mensuales. 

**La analítica**, en cambio, buscaría comprender las causas de esta disminución, explorando tendencias, comportamientos de clientes y posibles relaciones entre variables como precios, promociones o frecuencia de compra.

**La minería de datos** iría un paso más allá, intentando descubrir patrones ocultos en los datos, como segmentos de clientes con mayor riesgo de abandono o relaciones entre determinados productos y hábitos de consumo. 

Finalmente, el **Machine Learning** utilizaría esos datos históricos para construir modelos predictivos capaces de anticipar comportamientos futuros, como estimar qué clientes podrían dejar de comprar, qué productos tendrán mayor demanda o qué promociones podrían generar mejores resultados.

## Una pregunta para cada enfoque

| Enfoque | Pregunta | Ejemplo de resultado |
| --- | --- | --- |
| Business Intelligence | ¿Qué pasó? | Ventas por sucursal y periodo |
| Analítica | ¿Qué relaciones ayudan a explicar el cambio? | Comparaciones de promociones y frecuencia de compra |
| Minería de datos | ¿Qué patrones aparecen? | Grupos de clientes con hábitos comparables |
| Machine Learning | ¿Qué podría pasar en datos nuevos? | Predicción evaluada en datos no usados para entrenar |

## Mini desafío: ¿podemos reconocer abandono de clientes?

Con el [CSV completo de retail]({{ '/datasets/#retail-completo' | relative_url }}), identifica las variables que permiten describir hábitos de compra: frecuencia, monto, canal y categoría. El archivo no registra una etiqueta de abandono ni el momento de la última compra. ¿Qué información adicional necesitarías para estudiar ese riesgo sin confundir una hipótesis con un resultado comprobado?

Estos enfoques se complementan y no implican por sí solos causalidad. Para llevar una idea a la práctica, empieza por [explorar los datos de retail]({{ '/notebooks/#eda-retail' | relative_url }}) o lee [Introducción y motivación]({{ '/apuntes/01%20Introducci%C3%B3n%20y%20motivaci%C3%B3n.html' | relative_url }}).

[Volver al inicio]({{ '/' | relative_url }})
