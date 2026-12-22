Análisis de precios y volumen de las acciones del S&P 500 (2014–2017)

Autores:[Franco, Muñoz Licata] · [Leandro, Erbes]
Curso:Herramientas básicas para el Análisis de Datos



Objetivo:

Analizar el comportamiento del volumen de negociación, la volatilidad y la rentabilidad de las acciones que componen el índice S&P 500 entre 2014 y 2017.

Pregunta principal:¿Cómo se comportó el volumen de negociación del S\&P 500 entre 2014 y 2017 y qué acciones fueron las más rentables?

Subpreguntas:

¿En qué fecha hubo mayor volumen y qué acciones lo impulsaron?
¿Qué día de la semana concentra más y menos operaciones?
¿Qué acción hubiera dado la mayor ganancia?



Dataset:

Fuente: MavenAnalitycs
Archivo: https://mavenanalytics.io/data-playground/s-p-500-stock-prices 
Tamaño:497.449 filas, 7 columnas (`symbol`, `date`, `open`, `high`, `low`, `close`, `volume`), 505 acciones.



Estructura del repositorio:

data/raw/      → Dataset en CSV
notebooks/     → Análisis en Python (.ipynb)
dashboard/     → Archivo de Power BI (.pbix) y capturas
README.md      → Esta documentación


Pasos realizados:

1.Ingesta y limpieza:Carga con pandas, conversión de fechas y control de nulos y duplicados (0 en ambos casos).
2.Exploración:Volumenpor fecha y por día de la semana, y rentabilidad entre el primer y el último cierre de cada acción.
3.Visualización:Gráficos con Matplotlib de evolución del volumen, participación del Top 10 y ranking de rentabilidad.
4.Dashboard:KPIs, visualizaciones y filtros interactivos en Power BI.



Principales resultados:

El mayor volumen se registró el 24/08/2015, liderado por BAC y AAPL.
El miércoles es el día con más volumen y el lunes el de menos.
NVDA fue la acción más rentable, con +1120 %.



Enlaces:

Notebook: https://github.com/leandroerbes/Curso-de-herramientas-basicas-para-analisis-de-datos-186376-Erbes-Leandro-Joaquin/tree/main/Analisis%20de%20Datos%20S%26P%20500/Notebooks
Dashboard: https://github.com/leandroerbes/Curso-de-herramientas-basicas-para-analisis-de-datos-186376-Erbes-Leandro-Joaquin/tree/main/Analisis%20de%20Datos%20S%26P%20500/Visualizaciones



