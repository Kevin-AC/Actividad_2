# Actividad_2

# 📊 Análisis de Estadística Delictiva en Colombia con Apache Spark y Databricks

Este repositorio contiene el desarrollo de la **Actividad 2**, enfocada en el procesamiento analítico y la ingeniería de datos a gran escala utilizando el motor core de **Apache Spark** sobre un entorno Serverless de **Databricks**.

## 👥 Integrantes
* Kevin Argumedo
* Astrid Hernández

## 📑 Descripción del Proyecto
El objetivo principal de esta actividad es estructurar, procesar y segmentar un dataset masivo correspondiente a las estadísticas delictivas de la Policía Nacional de Colombia (alojado originalmente en Kaggle). El conjunto de datos cuenta con un volumen considerable de **2,382,453 registros** y 10 columnas base, analizados mediante el uso híbrido de la API de **PySpark** y **Spark SQL**.

### 🔄 Arquitectura y Ciclo de Vida de los Datos
Para optimizar las consultas y estructurar la capa analítica de manera eficiente, el flujo de datos se diseñó bajo la siguiente segmentación de proyecciones y tablas permanentes:

```mermaid
graph TD
    A[(Dataset Original: Kaggle / Policía Nacional)] -->|Lectura CSV| B(DataFrame Original: df)
    B -->|monotonically_increasing_id| C(DataFrame con Clave Primary: df_con_id)
    C -->|Acción: saveAsTable| D[(Tabla Permanente: delitos_colombia)]
    C -->|Proyección: select| E[df_temp: delito, municipio, fecha]
    C -->|Proyección: select| F[df_temp2: genero, rango_edad]
    C -->|Proyección: select| G[df_delito: delito_id, tipo_arma, delito]
    E -->|overwriteSchema| H[(Tabla: delitos_colombia_temp)]
    F -->|overwrite| I[(Tabla: delitos_colombia_temp2)]
    G -->|overwrite| J[(Tabla: tipo_arma_delito)]


```
## 📺Sustentación del Proyecto   
Para conocer a fondo la explicación metodológica, los bloques de código y las conclusiones analíticas de este trabajo, puedes visualizar el video explicativo a través del siguiente enlace:

🔗 Ver Video de Sustentación en YouTube   
https://youtu.be/l8WUvTDTdgI