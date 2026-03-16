
# 📈 Marketing Data Lake en AWS

[![AWS](https://img.shields.io/badge/AWS-%23FF9900.svg?style=for-the-badge&logo=amazon-aws&logoColor=white)](https://aws.amazon.com/)
[![Python](https://img.shields.io/badge/python-3.8+-blue?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-F37626.svg?&style=for-the-badge&logo=jupyter&logoColor=white)](https://jupyter.org/)

## 📌 Descripción del Proyecto

Este repositorio contiene un proyecto profesional de **Data Analytics** que implementa un **Data Lake en Amazon Web Services (AWS)** para analizar el rendimiento de campañas de marketing. El objetivo es demostrar un flujo de trabajo completo en la nube, desde el almacenamiento de datos hasta la obtención de insights de negocio, utilizando un dataset público de inversión publicitaria en TV, radio y prensa.

## 🏗️ Arquitectura de la Solución

La arquitectura sigue las mejores prácticas para un Data Lake simple y eficiente en AWS:

1.  **Almacenamiento:** Los datos crudos se almacenan en **Amazon S3**.
2.  **Catalogación:** Un **AWS Glue Crawler** escanea los datos, infiere el esquema y registra la tabla en el **AWS Glue Data Catalog**.
3.  **Consulta:** **Amazon Athena** permite realizar consultas SQL directamente sobre los datos en S3 sin necesidad de servidores.
4.  **Análisis:** Un notebook de **Jupyter** se conecta a Athena usando `pyathena` para cargar los datos, analizarlos con `pandas` y visualizarlos con `matplotlib` y `seaborn`.

## 🛠️ Tecnologías Utilizadas

- **Amazon Web Services (AWS)**
    - **Amazon S3:** Almacenamiento del Data Lake.
    - **AWS Glue:** Servicio de catálogo de datos y ETL serverless.
    - **Amazon Athena:** Servicio de consultas SQL serverless.
- **Python**
    - `pandas` - Manipulación de datos.
    - `matplotlib` / `seaborn` - Visualización de datos.
    - `pyathena` - Conector de Python para Amazon Athena.

## 📊 Dataset: Advertising

El dataset utilizado es el clásico "Advertising" del libro "An Introduction to Statistical Learning". Contiene 200 observaciones de ventas de un producto y los presupuestos publicitarios en **TV, radio y periódicos**.

- **Fuente:** [Statlearning.com](https://www.statlearning.com/)
- **Enlace de descarga:** [Advertising.csv](https://www.statlearning.com/s/Advertising.csv)
- **Columnas:**
    - `TV`: Presupuesto para TV (miles de $).
    - `Radio`: Presupuesto para Radio (miles de $).
    - `Newspaper`: Presupuesto para Periódico (miles de $).
    - `Sales`: Ventas del producto (miles de unidades).

## 📈 Resultados Clave y Visualizaciones
El análisis reveló los siguientes insights:

- TV es el canal dominante: La inversión en TV muestra la correlación más fuerte con las ventas (0.78).

- Radio tiene un impacto moderado: La radio también influye en las ventas, pero en menor medida (0.58).

- Periódico es ineficiente: La inversión en periódico tiene una correlación casi nula con las ventas (0.23), sugiriendo que no es un canal efectivo.

Visualización de la relación Ventas vs. Inversión:


## 💡 Conclusiones y Recomendaciones
Conclusión: El proyecto demuestra con éxito la construcción de un Data Lake funcional en AWS y su utilidad para responder preguntas de negocio. La TV es, por mucho, el canal de marketing más efectivo en este dataset.

Recomendaciones de Negocio:

1. Reasignar presupuesto: Reducir la inversión en periódicos y aumentar la de TV.

2. Optimizar radio: Realizar pruebas para mejorar el rendimiento de las campañas de radio.

3. Monitoreo continuo: Automatizar este pipeline para tener un dashboard siempre actualizado.
