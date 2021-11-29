# Entregable 1: Documentación de dos análisis propuestos

Análisis propuestos con la nueva información entregada por Infraestructura Visible (Etapa 3)

Se propone realizar los siguientes análisis con la información adicional entregada por el cliente:

| Tema Analítico | Análisis requeridos o inferidos | Categoría del análisis | Procesos de negocio | Fuentes de datos y datos |
| -------------- | ------------------------------- | ---------------------- | ------------------- | ------------------------ |
| 1. Tráfico en aeropuertos por clase de tolerabilidad al riesgo | Número de vuelos por aeropuerto según su clasificación de tolerabilidad al riesgo | Tablero de Control | Gestión de Riesgos de Seguridad Operacional | Fuente de Datos suministrada por el cliente: Aeropuertos. Los datos a utilizar son número de vuelos y clase: Tolerabilidad del riesgo del aeropuerto o aeródromo. Matriz de evaluación del riesgo de seguridad operacional* |
| 2. Vuelos por tipo de operación  | Número de vuelos por tipo de vuelo: Charter, Regular, Taxi o Adicionales| Tablero de Control | Logística, Planeación de Rutas | Fuente de Datos suministrada por el cliente: Aeropuertos. Los datos a utilizar son número de vuelos y tipo de vuelo|

*Matriz de evaluación del riesgo de seguridad operacional, usada como fundamento del riesgo de seguridad operacional. Organización de Aviación Civil Internacional 2013.

A continuación, se presenta la justificación de los dos análisis propuestos:

| Análisis requeridos o inferidos | Rol o cargo dentro de una organización que se beneficia | Dos acciones o decisiones que puede tomar el rol/cargo | Posibles beneficios para la organización |
| ------------------------------- | ---------------------- | ------------------- | ------------------------ |
| 1.Tráfico en aeropuertos por clase de tolerabilidad al riesgo.| Líderes y cargos tácticos de las áreas de riesgo operativo y seguridad, interesados en monitorear el riesgo de seguridad operacional y tomar acciones preventivas. | * Realizar monitoreo al tráfico en los aeropuertos según su clase, generando planes de acción para aquellos con un alto componente de riesgo. * Cancelar operaciones para los casos donde el riesgo tenga alta probabilidad y no se pueda mitigar mediante la implementación de controles. | Relacionar la información de tráfico de pasajeros y / o carga con la evaluación de los riesgos de seguridad operacional |
| 2. Vuelos por tipo de operación  | Líderes o cargos tácticos de las áreas de logística y planeación de rutas, interesados en identificar el aumento o disminución de la demanda por tipos de vuelos en las rutas o trayectos existentes |* Tomar decisiones acerca de la disponibilidad de sillas y/o carga para aquellos tipos de vuelo más demandados. * Implementar ajustes sobre la planeación de rutas teniendo en cuenta el tipo de vuelo y su comportamiento en términos de ocupación de sillas y/ o carga. | Al contar con mayor información sobre el comportamiento del tráfico por tipo de vuelo y rutas se pueden identificar y potencializar aquellos vuelos o rutas que tengan mayor ocupación generando eficiencia y aprovechamiento de recursos.

# Entregable 2: Mockups de los análisis propuestos

## Parte 1: Imagen de los mockups propuestos

_ Mockup Análisis 1. Tráfico en aeropuertos por clase de tolerabilidad al riesgo _

![png](https://github.com/mroverssi/Recursos/blob/main/MockupAnalisis1.jpg)

| Tema Analítico | Dimensiones del Tablero de Control | Facilidad en el uso e interacción | 
| -------------- | ---------------------------------- | --------------------------------- | 
| 1. Tráfico en aeropuertos por clase de tolerabilidad al riesgo | La propuesta permite visualizar y filtrar el reporte por Aeropuerto y Municipio, así como meses y años del período que se requiera analizar | Este análisis aporta nueva información a los tomadores de decisión y les permite visualizar los datos más relevantes frente a la tolerabilidad al riesgo. Con los filtros disponibles los tomadores de decisión pueden analizar los datos de su interés  o realizar énfasis en algún aeropuerto y/o municipio en particular. | 



_Mockup Análisis 2. Vuelos por tipo de operación _

![png](https://github.com/mroverssi/Recursos/blob/main/MockupAnalisis2.jpg)

| Tema Analítico | Dimensiones del Tablero de Control | Facilidad en el uso e interacción | 
| -------------- | ---------------------------------- | --------------------------------- | 
| 2.  Vuelos por tipo de operación | La propuesta permite visualizar y filtrar el reporte por Aerolínea, así como meses y años del período que se requiera analizar | Este análisis aporta nueva información a los tomadores de decisión y les permite visualizar los datos más relevantes frente a los tipo de vuelos. Con los filtros disponibles los tomadores de decisión pueden analizar los datos de mayor interés, por ejemplo sobre los tipos de vuelos que están teniendo más o menos participación por Aerolínea y Origen de los vuelos. | 




## Parte 2: Registro de los mockups propuestos en el Padlet



# Entregable 3: Avance de la implementación

## Parte 1: Avance del proceso ETL
![](https://github.com/mroverssi/Recursos/blob/c6ebce46fdc4c4c1e6fdb1f78c5022b3bff32fc4/Proyecto%20Final/ETL1.jpg)
![](https://github.com/mroverssi/Recursos/blob/c6ebce46fdc4c4c1e6fdb1f78c5022b3bff32fc4/Proyecto%20Final/ETL2.jpg)
[Notebook asociado al proceso de ETL](https://github.com/mroverssi/Recursos/blob/2dee2a76d9b7e5e93cba2a9253c554f53e421846/Proyecto%20Final/Notebook%20ETL.ipynb)
## Parte 2: Avance de la implementación de los análisis

Con la nueva fuente de información, [The OpenSky Network](https://github.com/mroverssi/Recursos/wiki/Semana-7---Integraci%C3%B3n-de-fuentes-de-datos-y-propuesta-de-nuevos-an%C3%A1lisis), se propone analizar los fabricantes y modelos de avión más recurrentes en aeropuertos de Colombia. Esta información está dirigida a gerentes y planeadores de mantenimiento de empresas que prestan este servicio con el objeto de orientar su gestión de entrenamiento a técnicos de mantenimiento y su gestión de aprovisionamiento de repuestos. En el siguiente análisis OLAP se presenta la cantidad de vuelos por aeropuerto, departamento y año, agrupada por fabricante y modelo de aeronave. En la imagen, se detecta rápidamente que el modelo de avión que más recurrente en en el aeropuerto BOG es al Airbus A320, información útil para la gestión de mantenimiento de las empresas que hacen mantenimiento a ese tipo de avión.

![OLAP Vuelos vs Tipo de avión](https://github.com/mroverssi/Recursos/blob/main/Vuelos_Tipo_avion_Wiki.png)

En el siguiente link se puede descargar el archivo Excel con el análisis OLAP 

* [Análisis OLAP](https://github.com/mroverssi/Recursos/blob/main/OLAP_VUELOS_DB_V4.xlsx)

* [Tablero de modelo multidimensional](https://app.powerbi.com/view?r=eyJrIjoiNGZmYmMzMzQtMzQyMC00N2FmLTk3NWMtYmIyMWIzNmJhMDkyIiwidCI6ImZhYmQwNDdjLWZmNDgtNDkyYS04YmJiLThmOThiOWZiOWNjYSIsImMiOjR9&pageName=ReportSection3df32b8f9a0947d92832)