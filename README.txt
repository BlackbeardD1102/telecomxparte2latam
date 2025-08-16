Proyecto Telecom X - Parte 2: Predicción de Cancelación (Churn)
Propósito del Análisis
El objetivo principal de este proyecto es desarrollar un modelo predictivo para identificar clientes con alta probabilidad de cancelar sus servicios (Churn) en la empresa de telecomunicaciones Telecom X. Al prever la cancelación, la empresa puede implementar estrategias de retención proactivas y personalizadas, lo cual es más costo-efectivo que adquirir nuevos clientes.

El análisis se basa en un conjunto de datos que contiene información detallada sobre los clientes, incluyendo datos demográficos, servicios contratados y detalles de la cuenta.

Estructura del Proyecto
El proyecto está organizado de la siguiente manera:

TelecomX_Parte2.ipynb: El cuaderno principal de Jupyter/Colab que contiene todo el código para la preparación de datos, análisis exploratorio, modelado predictivo y evaluación.
TelecomX_Data.json: El archivo de datos original en formato JSON.
datos_tratados.csv: Archivo CSV que contiene los datos después de las etapas iniciales de limpieza y aplanamiento. (Nota: El modelado final se realizó directamente en los DataFrames procesados en el cuaderno, pero este archivo representa un estado intermedio).
Carpeta de visualizaciones (Opcional): Si se guardaron los gráficos generados durante el EDA, se organizarían en una carpeta dedicada (ej. visualizaciones/).
Proceso de Preparación de Datos
La preparación de los datos fue un paso crucial para asegurar que la información fuera adecuada para el modelado. Los pasos clave incluyeron:

Carga y Aplanamiento: Los datos fueron cargados desde el archivo TelecomX_Data.json. Las columnas anidadas (customer, phone, internet, account) fueron aplanadas para crear un DataFrame tabular.
Manejo de Valores Faltantes: Se identificaron y eliminaron filas con valores faltantes en columnas críticas como Charges.Total.
Creación de Características: Se generó una nueva característica, Cuentas_Diarias, calculada a partir de los cargos mensuales.
Identificación de Tipos de Variables: Las variables fueron clasificadas como categóricas (ej. gender, Contract, InternetService) y numéricas (ej. tenure, Charges.Monthly, Charges.Total). Se excluyó el customerID como identificador único sin valor predictivo.
Codificación de Variables Categóricas: Las variables categóricas fueron transformadas utilizando One-Hot Encoding para convertirlas en un formato numérico compatible con los algoritmos de Machine Learning.
Estandarización de Variables Numéricas: Las variables numéricas fueron estandarizadas utilizando StandardScaler para normalizar sus rangos (media=0, desviación estándar=1). Este paso es importante para modelos sensibles a la escala, como la Regresión Logística.
Codificación de la Variable Objetivo: La variable objetivo Churn fue codificada a valores binarios (0 para 'No', 1 para 'Yes').
División del Conjunto de Datos: El conjunto de datos preprocesado se dividió en conjuntos de entrenamiento (80%) y prueba (20%) utilizando train_test_split con estratificación para mantener la proporción de la clase objetivo.
Balanceo de Clases (SMOTE): Para abordar el desbalance de clases en el conjunto de entrenamiento, se aplicó la técnica SMOTE para generar instancias sintéticas de la clase minoritaria (Churn).
Justificaciones para las Decisiones de Modelado
Selección de Modelos: Se eligieron modelos como Regresión Logística, Random Forest y Gradient Boosting para abordar el problema de clasificación. La Regresión Logística es un modelo lineal simple y sensible a la escala, mientras que Random Forest y Gradient Boosting son modelos basados en árboles, más complejos y generalmente robustos ante la escala de los datos.
Estandarización: Se aplicó estandarización a las variables numéricas para asegurar que modelos como la Regresión Logística (sensibles a la magnitud de las características) tuvieran un rendimiento óptimo. Aunque los modelos basados en árboles no lo requieren estrictamente, la estandarización no los perjudica.
Balanceo con SMOTE: La aplicación de SMOTE fue crucial debido al desbalance de clases en la variable objetivo. Entrenar modelos en datos desbalanceados tiende a favorecer a la clase mayoritaria, resultando en un bajo Recall para la clase minoritaria (Churn). SMOTE ayudó a balancear el conjunto de entrenamiento, mejorando la capacidad de los modelos para identificar correctamente a los clientes que evaden.
Gráficos e Insights Clave del EDA
Durante el Análisis Exploratorio de Datos, se obtuvieron insights importantes visualizando la relación entre variables clave y la cancelación:

Distribución de Churn: Un gráfico de barras mostró claramente el desbalance de clases, con muchos más clientes que no cancelaron.
Antigüedad vs. Churn: Histogramas o boxplots revelaron que los clientes con menor antigüedad tienen una mayor propensión a cancelar.
Contrato vs. Churn: Gráficos de barras mostraron que los clientes con contratos mes a mes tienen una tasa de cancelación significativamente más alta que aquellos con contratos a largo plazo.
Servicio de Internet vs. Churn: La tasa de cancelación fue notablemente mayor entre los clientes con servicio de fibra óptica.
Cargos Mensuales/Totales vs. Churn: Las distribuciones de cargos mensuales y totales difirieron entre los grupos que cancelaron y los que no, sugiriendo que los costos asociados a los servicios influyen en la decisión de cancelar.
(Nota: Los gráficos específicos se encuentran en el cuaderno TelecomX_Parte2.ipynb).

Instrucciones de Ejecución
Para ejecutar este proyecto, sigue los siguientes pasos:

Clona o descarga el repositorio del proyecto.
Abre el cuaderno TelecomX_Parte2.ipynb en Google Colab o un entorno de Jupyter.
Asegúrate de tener el archivo TelecomX_Data.json en la misma carpeta que el cuaderno o ajusta la ruta de carga en el código.
Instala las bibliotecas necesarias ejecutando la primera celda del cuaderno: