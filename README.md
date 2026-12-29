## Análisis de brechas de ingresos por género – ENAHO 2023

Proyecto académico desarrollado a partir de información de la Encuesta Nacional de Hogares (ENAHO) 2023, con el objetivo de explorar las diferencias de ingresos entre hombres y mujeres en el Perú, considerando características demográficas y laborales.
El análisis permite examinar cómo varían estas diferencias según grupos de edad, nivel educativo, ubicación geográfica, formalidad laboral, tamaño de empresa y categoría ocupacional, entre otras dimensiones.
Para ello, se desarrolló un flujo de trabajo que comprende la extracción, limpieza, transformación e integración de información de distintos módulos de la ENAHO, así como su almacenamiento y posterior visualización.

### Herramientas utilizadas
- **Python (Pandas y NumPy):** limpieza, transformación y análisis exploratorio de datos.
- **Google BigQuery:** almacenamiento y organización de los datos procesados.
- **SQL:** consultas, integración de información y elaboración de reportes.
- **Power BI:** desarrollo de dashboards interactivos y visualización de resultados.

## 1. Dashboard interactivo en Power BI

Se elaboró un dashboard que permite explorar las diferencias de ingresos entre hombres y mujeres mediante distintos filtros y dimensiones de análisis.

La visualización permite segmentar la información por características demográficas y laborales, facilitando la comparación entre grupos y la identificación de patrones en los ingresos.

### Página 1. Vista general
<img width="1518" height="824" alt="image" src="https://github.com/user-attachments/assets/e1258ab2-8977-458d-9926-1a6129d77347" />

### Página 2. Educacion, ingresos y empleo
<img width="1519" height="825" alt="image" src="https://github.com/user-attachments/assets/1b69c6a4-bb9a-4783-b360-1289e10c06ec" />

### Página 3. Características 
<img width="1516" height="824" alt="image" src="https://github.com/user-attachments/assets/14f9676f-8d86-4265-9ca5-f83262e3a70d" />

## 2. Procesamiento y organización de los datos

Se trabajó con tres módulos de la ENAHO 2023, seleccionando y transformando variables relevantes para el análisis:

### Módulo de Educación: nivel educativo, lengua materna y tipo de institución educativa.
<img width="1586" height="902" alt="image" src="https://github.com/user-attachments/assets/daecd889-85f9-4d91-8a33-ab089862ddc9" />

#### Distribución de la lengua materna
Se presenta la distribución de la población según su lengua materna, considerando las principales lenguas identificadas en la ENAHO 2023.

<img width="875" height="693" alt="image" src="https://github.com/user-attachments/assets/dcdb3249-315f-4921-aa0d-6d9593881650" />

### Módulo de Ingresos y Empleo: ingresos de la ocupación principal y secundaria, formalidad laboral, tamaño de empresa y categoría ocupacional.
<img width="1899" height="884" alt="image" src="https://github.com/user-attachments/assets/365f9271-4316-4908-b58f-84bf8863fabc" />

#### Distribución de ingresos mensuales
Se analiza la distribución de los ingresos mensuales de la población estudiada, observando su concentración y dispersión.

<img width="738" height="493" alt="image" src="https://github.com/user-attachments/assets/23d3b9fb-e890-4ce4-abec-32153a1529e7" />

### Módulo de Características: edad, sexo, estado civil, ubicación geográfica y región.
3. Características sociodemográficas
Se exploran variables como edad, sexo y estado civil para describir las características de la población analizada.
<img width="1903" height="930" alt="image" src="https://github.com/user-attachments/assets/17aaf077-249a-47fe-8f1b-758fc759cbf6" />

#### Distribución según estado civil
Se analiza la distribución de la poblacion segun su estado civil: soltero, casado, conviviente, etc.

<img width="1890" height="902" alt="image" src="https://github.com/user-attachments/assets/55209ee5-5a8a-4c29-8c44-5ab1eb5c19c8" />

### Se construyó un identificador individual para integrar la información correspondiente a cada persona entre los distintos módulos.
<img width="1256" height="84" alt="image" src="https://github.com/user-attachments/assets/8c01331d-bb79-48cb-b3d5-f4cecfa6a5d2" />


## 3. Almacenamiento de información en BigQuery

Luego del procesamiento y la preparación de los datos en Python, se exportaron los módulos en archivos CSV y se cargaron en Google BigQuery para centralizar la información y facilitar su consulta.

<img width="1498" height="920" alt="image" src="https://github.com/user-attachments/assets/9dbb4820-cf0f-412d-b5d9-e9e531eaab25" />

## 4. Consultas y análisis mediante SQL

Se desarrollaron consultas SQL sobre las tablas almacenadas en BigQuery para explorar y relacionar las variables de los distintos módulos, obteniendo información que posteriormente se utilizó en el análisis y la visualización.

#### Desarrollo de consultas SQL
<img width="1427" height="751" alt="image" src="https://github.com/user-attachments/assets/886bb41d-b550-48a9-a29e-16fac82050f1" />

#### Resultados de las consultas
<img width="897" height="769" alt="image" src="https://github.com/user-attachments/assets/94cec800-d027-4f07-a23b-3fa4b2d3aecb" />


<img width="538" height="570" alt="image" src="https://github.com/user-attachments/assets/00eaebaa-3a1b-44bc-8789-55ece3d6f562" />




