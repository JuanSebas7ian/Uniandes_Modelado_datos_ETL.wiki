1. La descripción de las características generales de la arquitectura.

La arquitectura que se implementara para esta solución consiste en cargar y optimizar los datos desde diferentes fuentes con sistemas de logística de aeropuertos, con el fin de cuantificar, controlar y medir el envio y recepcion de carga, el flujo de pasajeros, esta información esta centralizada en los datos de cada aerolínea, así como en las empresas de logística y la aerocivil en colombia. Esta informacion esta embebida, y se obtendrá en datos brutos a los cuales se deben confrontar con escenario de exploración y transformación de datos, para después pasar por un perfilamiento de datos y una posterior visualización para ser llevada a producción y entregada a los consumidores de esta información, con el fin de que puedan medir y actuar, tomando decisiones e implementando estrategias eficientes basadas en datos.

2. Un diagrama donde incluye todos los componentes de la arquitectura propuesta.
[Diagrama Arquitectura de datos](https://uniandes-my.sharepoint.com/personal/j_paniagua_uniandes_edu_co/Documents/Arquitectura_Solucion_Analitica.png?Web=1)

Una descripción detallada del componente y su justificación, teniendo en cuenta el contexto de los análisis revisados y la revisión bibliográfica.

Refinería de Datos:
En esta etapa se realiza la ingesta de datos para cada una de las capas de la arquitectura propuesta, de tal manera que se puedan obtener los diferentes insumos o datos brutos para poder comenzar a realizar un posterior tratamiento de la información, se validara cada ver un procesamiento e integración de datos de forma cíclica con el fin de pasar al siguiente nivel de la arquitectura. La información con la que se trabajara se obtuvo de la nube en forma de texto plano, y sera los siguientes archivos: aeropuertos.csv, Cobertura de Aérea de Centros Poblados por Categoría de Aeropuerto, Matriz de distancias entre aeropuertos y centros poblados de Colombia, vuelos.csv

Persistencia de los datos:
Se realizara un análisis y perfilamiento de los datos, con el fin de detectar problemas de persistencia, cardinalidad, datos nulos, asi como tambien poder analizar, observar medidas de tendencia central, distribución de los datos así como tipo de datos y de variables, para poder realizar un correcto esquema DW. Para este paso se utilizara Python como herramienta principal en el perfilamiento de los datos.

En el esquema DW se realizara una construcción OPL con el fin de tener el dimensionamiento de los datos sus dimensiones bien identificadas y delimitadas y así poder llegar a la siguiente capa con la capacidad de responder diferentes preguntas del negocio e identificar KPI, patrones, tendencias entre otros.

Acceso e interpretación de los datos:
Después de limpiar la información e implementar un dimensionamiento de los datos y una tabla de hechos, se procede al análisis de la información por medio de un tablero dise;ado con la herramienta Power BI, de modo que las diferentes preguntas del negocio quede a un Click, con el fin de garantizar a los consumidores de datos un resumen eficiente para analizar, implementar estrategias y sacar conclusiones 

Incluya una reflexión sobre el uso de la arquitectura propuesta para el proyecto planteado en el curso. Si es necesario haga ajustes a su propuesta para que pueda ser utilizada como referencia en el proyecto del curso.

Es muy importante diseñar e implementar una arquitectura de datos en el proceso de data-driven con el fin de tener de la manera mas eficiente el funcionamiento de la informacion, estableciendo procesos, los cuales independiente mente los nombres que estén en algún momento implicados en el equipo de trabajo, puedan seguir supervisando y retroalimentando el proceso y así facilitar un ciclo y mejora continua a los consumidores de datos, del consumo de la información.


ELEMENTOS DE REVISION BIBLOGRAFICA UTILIZADOS
[oracle](https://docs.oracle.com/en/solutions/oci-spreadsheet-analysis/index.html?xd_co_f=200b3b41-63fd-4a33-81f5-9b33ad5cf36b%23GUID-B70715C4-9C44-48AB-A7AE-2B31BC252A40%20%20%20#GUID-B2901066-5799-46F6-8F6E-1368C4E87C1C)

[Azure](https://docs.microsoft.com/en-us/azure/architecture/data-guide/relational-data/data-warehousing%20%20%20)

[SAP](https://help.sap.com/viewer/7511bced67d5418da87c4aa5fdec77d7/7.40.16/en-US/3a2aad7b37e843d9bbb7a640335ddb4c.html)

