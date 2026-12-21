🚦 Movilidad urbana y productividad económica en Latinoamérica (2024)

Análisis exploratorio en Python para evaluar cómo se relaciona la congestión vehicular con el PIB per cápita, y orientar en qué ciudades convendría invertir en infraestructura de transporte.

🎯 Pregunta de negocio

¿Qué relación existe entre la movilidad urbana (congestión y tiempos de viaje) y la productividad económica de las principales ciudades latinoamericanas?

📂 Datos
Archivo	Fuente	Contenido
tomtom_traffic.csv	TomTom Traffic Index	1.004.464 registros de tráfico por ciudad y hora
oecd_city_economy.csv	OECD Cities	30 registros: PIB per cápita, desempleo, PM2.5 y población por ciudad y año

Los archivos de datos no se generan con el notebook; se necesitan para ejecutarlo.

🛠️ Herramientas

Python, pandas, NumPy, Matplotlib, Seaborn y Jupyter Notebook.

⚙️ Proceso
Carga y exploración de los datos.
Estandarización de columnas a snake_case.
Conversión de fechas y de números con formato regional (15.782,00, 6.2%).
Filtro al año 2024.
Promedio anual de las métricas de tráfico por ciudad.
Unión inner de tráfico y economía por city y year.
Visualización (boxplot, histograma y gráficos de barras) y correlación de Pearson.
📊 Hallazgos principales
La correlación entre congestión (jams_delay) y PIB per cápita es positiva y débil (r = 0,28). Con estos datos no se puede afirmar que más congestión signifique menor productividad, ni que una cause la otra.
Ciudad de México tiene el mayor jams_delay promedio del dataset de tráfico 2024 (2.833), por encima de Tokio, Nueva York y Londres.
Bogotá combina congestión alta (1.141) con un PIB per cápita relativamente bajo (11.442).
Buenos Aires tiene un PIB per cápita cerca de 58 % mayor (18.117) y la mitad de la congestión de Bogotá (571).

💡 Recomendación

Priorizar Bogotá para un estudio más detallado de inversión en infraestructura de transporte, por su combinación de alta congestión y bajo PIB per cápita. Esta recomendación sale de comparar ciudades, no de la correlación.

⚠️ Limitaciones

Solo se analiza 2024 y un grupo pequeño de ciudades, por lo que la correlación es poco robusta y sensible a valores atípicos.
jams_delay no está ajustado por tamaño de ciudad o red vial.
No se incluyen variables como densidad poblacional o cobertura de transporte público.
▶️ Cómo ejecutarlo
Instala las dependencias: pip install pandas numpy matplotlib seaborn jupyter
Coloca los dos archivos CSV en la misma carpeta del notebook.
En la celda de carga, usa solo el nombre de cada archivo: tomtom_traffic.csv y oecd_city_economy.csv.
Abre movilidad_urbana_y_productividad.ipynb y ejecuta las celdas en orden.

El notebook genera movilidad_urbana_y_productividad.csv.

👤 Autor

Jorge Andrés Márquez Acosta

https://drive.google.com/file/d/1BsvEnGKnofrdHYCBjzj-wccMCTDUB2bM/view?usp=sharing
https://drive.google.com/file/d/1rPtuAwdT0Wpk1I-c7278MCNTzdwaRdMV/view?usp=sharing
