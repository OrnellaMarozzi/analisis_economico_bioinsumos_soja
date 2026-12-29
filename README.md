# Análisis económico de tratamientos con bioinsumos en soja

## Descripción del proyecto

Este proyecto analiza y compara el desempeño productivo y económico de dos tratamientos con bioinsumos aplicados a un cultivo de soja, considerando dos campañas agrícolas.

A partir de un conjunto de datos simulados, se desarrolla un análisis exploratorio y estadístico para evaluar las diferencias de rendimiento entre tratamientos y estimar su impacto económico mediante el cálculo del ingreso bruto y el margen parcial por hectárea.

## Objetivos

- Explorar y caracterizar los datos de rendimiento y costos.
- Comparar el comportamiento de los tratamientos entre campañas.
- Aplicar herramientas estadísticas para evaluar diferencias entre tratamientos.
- Estimar indicadores económicos a partir de supuestos de precios y costos.
- Aplicar un diseño en bloques completos al azar (DBCA) mediante un ejercicio complementario.

## Dataset

El conjunto de datos principal contiene 8 observaciones correspondientes a dos campañas agrícolas (2023/24 y 2024/25) y dos tratamientos (A y B).

Las variables incluidas son:

- `campaña`: campaña agrícola.
- `tratamiento`: tratamiento aplicado.
- `lote`: identificador de cada observación dentro de la combinación de campaña y tratamiento.
- `rendimiento_kg_ha`: rendimiento expresado en kg/ha.
- `costo_bioinsumo`: costo del bioinsumo por hectárea, expresado en ARS.

Los datos son simulados y tienen fines exclusivamente educativos.

## Metodología

El análisis incluye:

1. Exploración y validación de datos.
2. Estadística descriptiva y comparación de tratamientos.
3. Análisis de variabilidad mediante el coeficiente de variación.
4. Comparación de rendimientos entre campañas.
5. Aplicación de pruebas estadísticas: prueba t de Welch, intervalo de confianza, tamaño del efecto y modelos lineales.
6. Análisis económico mediante el cálculo del ingreso bruto y el margen parcial por hectárea.
7. Estimación teórica de potencia estadística y tamaño muestral.
8. Ejercicio complementario de diseño en bloques completos al azar (DBCA).

## Visualizaciones

### Distribución del rendimiento por tratamiento

![Distribución del rendimiento por tratamiento](imagenes/distribucion_rendimiento_tratamientos.png)
**Interpretación:** El tratamiento A presentó rendimientos superiores al tratamiento B en las observaciones analizadas. También se observa una mayor dispersión de los rendimientos en A, mientras que B mostró valores más concentrados. Estos resultados son exploratorios y deben interpretarse considerando el tamaño reducido y el carácter simulado del conjunto de datos.

### Margen parcial promedio por tratamiento y campaña

![Margen parcial promedio por tratamiento y campaña](imagenes/margen_parcial_promedio.png)

**Interpretación:** El tratamiento A presentó un margen parcial promedio superior al tratamiento B en ambas campañas. La diferencia fue de 82 USD/ha en 2023/24 y 154 USD/ha en 2024/25. Esto refleja que, bajo los supuestos económicos utilizados, el mayor ingreso asociado al rendimiento de A compensó su mayor costo de bioinsumo.

### Variabilidad relativa del rendimiento por tratamiento

![Coeficiente de variación por tratamiento](imagenes/coeficiente_variacion_tratamientos.png)

**Interpretación:** El tratamiento B presentó un menor coeficiente de variación (3,64 %) que el tratamiento A (5,54 %), lo que indica una menor dispersión relativa de los rendimientos respecto de su media. Sin embargo, esta menor variabilidad no implica un mayor rendimiento promedio. Los resultados deben interpretarse considerando el tamaño reducido y el carácter simulado de los datos.

## Análisis económico

La estimación económica utiliza los siguientes supuestos hipotéticos:

- Precio de soja: 360 USD/t.
- Tipo de cambio: 1.000 ARS/USD.

Se calcula el ingreso bruto por hectárea y se descuenta el costo del bioinsumo para obtener un margen parcial.

Este indicador no representa la rentabilidad neta del cultivo, ya que no contempla otros costos de producción.

## Principales resultados y conclusiones

- El tratamiento A presentó un mayor rendimiento promedio que el tratamiento B en ambas campañas analizadas.
- El tratamiento B mostró un menor coeficiente de variación (3,64 % frente a 5,54 %), indicando una menor dispersión relativa de los rendimientos en el conjunto de datos.
- Desde el punto de vista económico, el tratamiento A obtuvo un mayor margen parcial promedio en ambas campañas, bajo los supuestos de precio y costos establecidos.
- Las pruebas estadísticas arrojaron resultados diferentes según el método de comparación utilizado. Por lo tanto, la evidencia debe interpretarse con cautela.
- El análisis permitió integrar herramientas de estadística descriptiva, inferencial y evaluación económica para comparar alternativas de manejo agrícola.

En conjunto, el ejercicio muestra cómo Python puede utilizarse para analizar información productiva y económica aplicada a la agrobiotecnología. Debido al carácter simulado y al tamaño reducido de los datos, los resultados son exclusivamente didácticos y no permiten establecer recomendaciones agronómicas.

## Herramientas utilizadas

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- Statsmodels
- Google Colab

## Alcance y limitaciones

Los datos utilizados son simulados y no representan resultados de ensayos reales. El tamaño muestral es reducido, por lo que los análisis estadísticos tienen un carácter exploratorio y didáctico.

Los resultados de las pruebas estadísticas deben interpretarse considerando el reducido tamaño muestral y los distintos enfoques de análisis utilizados. Las diferencias observadas entre los métodos no necesariamente representan contradicciones, ya que cada uno evalúa distintos contrastes o efectos.

Los resultados económicos se estiman bajo supuestos hipotéticos de precio y tipo de cambio. No deben utilizarse para realizar recomendaciones agronómicas ni comerciales.

El ejercicio de DBCA utiliza un segundo conjunto de datos simulado e independiente del análisis principal.

## Autora

**Lic. en Biotecnología**

Proyecto desarrollado como ejercicio de análisis de datos aplicado a la agrobiotecnología.
