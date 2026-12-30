# Análisis de patrones de movilidad urbana en el Área Metropolitana de Asunción mediante K-Means

Proyecto final del diplomado en Inteligencia Artificial Aplicada y Ciencia de Datos de la Facultad Politécnica.

El análisis se centra en la identificación de perfiles de movilidad mediante aprendizaje no supervisado.

## Alcance y objetivo

El objetivo es identificar y caracterizar grupos de personas con patrones de movilidad similares, considerando la frecuencia de sus viajes, la duración, la distancia disponible, los modos de transporte y algunas características personales y del hogar.

## Metodología

El notebook reúne las fases desarrolladas con la metodología CRISP-DM:

- **Fase 2. Comprensión de los datos:** revisión de dimensiones, tipos de datos, identificadores, valores faltantes, estadísticas y atributos categóricos.
- **Fase 3. Preparación de los datos:** análisis de dependencias, atributos temporales, modos de transporte, variables geográficas, distancias y características de las personas. Se conservan los datos originales y se prepara una base agregada por persona.
- **Fase 4. Modelado:** selección de atributos numéricos y categóricos, imputación de la distancia promedio faltante con la mediana, codificación de categorías y normalización de las variables numéricas.
- **Fase 5. Evaluación:** comparación de cantidades de clústeres entre 2 y 12 mediante inercia y coeficiente de silueta. Se seleccionó `k = 11`, correspondiente al mayor coeficiente de silueta obtenido en la ejecución del notebook.
- **Fase 6. Conclusiones y aprendizajes:** caracterización de los perfiles encontrados, interpretación de los resultados y revisión de las limitaciones del análisis.

El modelo utilizado fue `KMeans(n_clusters=11, random_state=42, n_init=10)`. La matriz final utilizada por el modelo contiene 3.322 personas y 85 atributos después de la transformación.

## Ejecución en Google Colab

1. Subir `Proyecto_final.ipynb` y el archivo `Viaje.csv` a la misma carpeta de trabajo en Colab.
2. Abrir el notebook y ejecutar las celdas en orden, desde el inicio hasta el final.
3. Verificar que la celda de carga de datos utilice la ubicación correcta del archivo:
   ```python
   df = pd.read_csv(
       "Viaje.csv",
       sep=";",
       encoding="cp1252",
       decimal=","
   )
   ```
   Si se conserva la estructura de carpetas del repositorio, la ruta debe cambiarse a `CSV/Viaje.csv`.
4. Revisar las tablas, los indicadores de evaluación y los gráficos generados al final del notebook.

***

Jazmin Maria del Lujan Gamarra Benitez 

30 de diciembre del 2026.
