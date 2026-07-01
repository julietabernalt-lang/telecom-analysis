🎯 Objetivo del proyecto

El objetivo del proyecto fue realizar un proceso de análisis exploratorio y limpieza de datos sobre la información de clientes de una empresa de telecomunicaciones (ConnectaTel) correspondiente al año 2024, con la finalidad de identificar problemas en la calidad de los datos, segmentar a los usuarios según su edad y nivel de uso de los servicios, detectar patrones de comportamiento y generar recomendaciones que apoyen la toma de decisiones para mejorar la oferta de planes y las estrategias comerciales de la empresa.

🧩Datasets utilizados

Para el desarrollo del proyecto se utilizaron tres conjuntos de datos:

Plans: Contiene la información de los planes telefónicos disponibles (Básico y Premium).

Users: Incluye información demográfica y administrativa de los clientes, como ciudad, edad, plan contratado y fecha de abandono del servicio (churn_date).

Usage: Registra el uso que realizan los clientes de los servicios de telecomunicaciones, incluyendo llamadas realizadas, cantidad de mensajes enviados, duración de las llamadas y longitud de los mensajes.
Etapas del análisis realizadas

✍️El proyecto se desarrolló siguiendo las siguientes etapas:

Carga y exploración de los datos.
Importación de los tres DataFrames.
Revisión de la estructura y tipos de datos.
Análisis de calidad de datos.
Identificación de valores nulos.
Detección de valores inválidos y valores centinela.
Revisión de fechas inconsistentes.
Estandarización de formatos de datos.
Análisis exploratorio (EDA).
Obtención de estadísticas descriptivas.
Análisis de distribuciones.
Identificación de valores atípicos (outliers).
Evaluación del comportamiento de las principales variables.
Segmentación de clientes.
Clasificación de usuarios por rango de edad.
Clasificación por nivel de uso (Bajo uso, Uso medio y Alto uso) considerando la cantidad de llamadas y mensajes.
Interpretación de resultados.
Identificación de patrones de consumo.
Evaluación de los segmentos con mayor valor para la empresa.
Elaboración de recomendaciones de negocio.
¿Cómo ejecutar el notebook?

📊El notebook puede ejecutarse utilizando Google Colab siguiendo estos pasos:

Abrir Google Colab.
Seleccionar Archivo → Abrir notebook.
Cargar el archivo .ipynb del proyecto desde el equipo local o desde Google Drive.
Ejecutar las celdas en orden, desde la primera hasta la última, utilizando el botón Ejecutar o la combinación Shift + Enter.
Verificar que los archivos de datos (Plans, Users y Usage) se encuentren en la ruta indicada dentro del notebook o cargarlos previamente al entorno de Colab.
Breve guía de reproducción

💡Para reproducir el análisis realizado se recomienda seguir el siguiente flujo de trabajo:

Cargar los tres conjuntos de datos utilizados en el proyecto.
Ejecutar la etapa de exploración inicial para verificar la estructura de cada DataFrame.
Realizar el proceso de limpieza de datos, corrigiendo valores nulos, registros inválidos y formatos inconsistentes.
Generar las estadísticas descriptivas y visualizaciones utilizadas durante el análisis exploratorio.
Crear las variables de segmentación por edad y nivel de uso de los clientes.
Analizar los resultados obtenidos para identificar patrones de consumo, valores atípicos y oportunidades de mejora.
Revisar las conclusiones y recomendaciones finales para comprender el impacto de los hallazgos en la estrategia comercial de ConnectaTel.
