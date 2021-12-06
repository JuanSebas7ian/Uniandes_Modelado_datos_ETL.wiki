# Entregable 1. Modelo multidimensional

## Diagrama definitivo de los modelos multidimensionales utilizados en el proyecto
![](https://github.com/mroverssi/Recursos/blob/06cfebb27b72e050be0173eae8ad07d28c71b022/Proyecto%20Final/DatabaseDiagramfinalv2.png)
## Descripción con la justificación de los últimos ajustes realizados
Los últimos ajustes al modelo son los relacionados con la inclusión de la historia en la dimensión aeropuertos con el propósito de analizar la relación entre los cambios en la infraestructura de los aeropuertos a través de los años y las medidas de la tabla de hechos. Con este cambio se realizó el [Análisis de la cantidad de pasajeros y carga con respecto al cambio en infraestructura de aeropuertos](https://github.com/mroverssi/Recursos/wiki/Semana-8---Terminaci%C3%B3n-del-proyecto#an%C3%A1lisis-de-la-cantidad-de-pasajeros-y-carga-con-respecto-al-cambio-en-infraestructura-de-aeropuertos). El otro cambio importante fue la adición de la dimensión "Tipo de Equipo"  que agregada datos al análisis referentes a los atributos relacionados a los tipos de aeronaves que utilizan los aeropuertos en Colombia. Con esta nueva dimensión se pueden realizar análisis como el [Análisis para identificar la evolución de la cantidad de vuelos con respecto a la categoría de turbulencia WTC de aeronaves](https://github.com/mroverssi/Recursos/wiki/Semana-8---Terminaci%C3%B3n-del-proyecto#an%C3%A1lisis-para-identificar-la-evoluci%C3%B3n-de-la-cantidad-de-vuelos-con-respecto-a-la-categor%C3%ADa-de-turbulencia-wtc-de-aeronaves).

# Entregable 2. Últimos análisis desarrollados

## Análisis para identificar la evolución de la cantidad de vuelos con respecto al nivel de riesgo de aeropuertos

Este análisis permite visualizar la cantidad de vuelos frente al nivel de riesgo de los aeropuertos. Este nivel de riesgo, que se encuentra registrado en la columna _clase_ de la tabla de aeropuertos, indica la relación entre la gravedad y la probabilidad asociadas a que ocurra un accidente mayor en el aeropuerto. En la imagen se indican los niveles de riesgo más altos en color rojo, los de riesgo medio en naranja y los de riesgo bajo en verde. Asímismo, se indica que el nivel de gravedad es mayor para el valor **A** y menor para el valor **E**, mientras que la probabilidad es mayor en **5** y menor en **1**. Con los filtros disponibles se pueden realizar análisis particulares por año, categoría de aeropuerto, nivel de riesgo de aeropuerto, departamento y también se puede consultar directamente un aeropuerto de interés.

Adicionalmente, el análisis aporta nueva información a los usuarios que estén interesados en analizar la evolución de la exposición al riesgo, en este caso, desde la cantidad de vuelos nacionales realizados con respecto al riesgo de aeropuertos. Para realizar este análisis, se incorporaron los datos de la última versión de información entregada, almacenados tanto en la tabla de hechos como en las dimensiones.

Este análisis puede facilitar la toma de decisiones respecto a la gestión de riesgos de seguridad operacional, al evidenciar si se presenta alguna alerta respecto al incremento de vuelos clasificados en altos niveles de tolerabilidad al riesgo o si por el contrario, todo evoluciona dentro de los parámetros normales.

![OLAP Vuelos vs Riesgo aeropuertos](https://github.com/mroverssi/Recursos/blob/main/Vuelos_Riesgo_aeropuerto_Wiki.png)


## Análisis de la cantidad de pasajeros y carga con respecto al cambio en infraestructura de aeropuertos

Este análisis permite visualizar, mediante una tabla y una gráfica, la cantidad de pasajeros y carga transportada con respecto a las modificaciones realizadas en la pista de aterrizaje de un aeropuerto seleccionado, particularmente en su longitud. En las filas de la tabla se presentan las cantidades de pasajeros o de carga por año, indicando la longitud de la pista correspondiente para cada periodo, mientras que en las columnas se clasifican estas cantidades con respecto a la fecha en que estuvieron vigentes los cambios en la infraestructura del aeropuerto. La gráfica presenta la misma información en un diagrama de barras.

Este análisis aporta nueva información para los usuarios que analicen el impacto de los cambios en infraestuctura  con respecto al aprovechamiento de su capacidad. Para realizar este análisis, se incorporó la dimensión de _aeropuertos_ con la historia en los atributos de infraestructura.

Con este análisis propuesto se puede facilitar la toma de decisiones respecto a las modificaciones en la infraestructura de un aeropuerto, por ejemplo, para determinar si las mejoras realizadas cumplieron el objetivo o si es posible que a futuro se requieran mejoras adicionales. Así mismo puede ser útil para evidenciar con mayor claridad el impacto de una mejora en infraestructura, para que sea tenido en cuenta en los análisis de factibilidad de otros aeropuertos que planeen realizar modificaciones en su infraestructura.

![OLAP Pasajeros y Carga vs Historia aeropuerto](https://github.com/mroverssi/Recursos/blob/main/Vuelos_Historia_aeropuerto_Wiki.png)

## Análisis para identificar la evolución de la cantidad de vuelos con respecto a la categoría de turbulencia WTC de aeronaves

Este análisis permite visualizar la cantidad de vuelos en un aeropuerto según la categoría de turbulencia WTC de las aeronaves asociadas a este tráfico. El WTC, del inglés _Wake Turbulence Category_, es un atributo estándar asociado a cada tipo de avión, el cual indica el nivel de turbulencia que genera durante el aterrizaje o el despegue. Sus valores pueden ser bajo **L**, medio - bajo **L/M**, medio **M** o alto **H**. En la imagen se muestra el registro histórico de la cantidad de vuelos según el WTC mediante una tabla y una gráfica. Los filtros disponibles permiten analizar la información por año para el aeropuerto seleccionado.

Este análisis aporta nueva información para los usuarios que estén interesados en estudiar la evolución del grado de turbulencia generada por aeronaves, es este caso, desde la característica WTC de los aviones que utilizan un aeropuerto en particular. Así mismo, es posible tomar decisiones y generar planes de acción si se evidencia algún cambio fuerte en el numero de vuelos realizados por aeronaves que generen mayores niveles de turbulencia. Para realizar este análisis, se incorporó una [fuente](https://github.com/mroverssi/Recursos/wiki/Semana-7---Integraci%C3%B3n-de-fuentes-de-datos-y-propuesta-de-nuevos-an%C3%A1lisis#fuente-1-the-opensky-network---caracter%C3%ADsticas-de-tipos-de-aeronave) externa de datos en la dimensión _tipo_equipo_.

![OLAP Vuelos vs WTC](https://github.com/mroverssi/Recursos/blob/main/Vuelos_WTC_Wiki.png)


## Análisis para identificar fabricantes y modelos de avión más recurrentes en aeropuertos

Este análisis agrupa la cantidad de vuelos realizados para los aeropuertos seleccionados según el tipo de avión. Para cada tipo de avión se indica el fabricante, el tipo de motor y la cantidad de motores que tiene. La información se clasifica en las columnas por años y los filtros permiten seleccionar departamentos, años o categoría de aeropuertos.

Este análisis aporta nueva información para los usuarios que estén interesados en analizar los tipos de avión que circulan en cada aeropuerto con fines de ajustar o mejorar los servicios de mantenimiento que se pueden llegar a prestar, tanto en entrenamiento del personal técnico como en la gestión logística de repuestos. Así mismo tomar decisiones sobre cambios o requerimientos específicos para el mantenimiento o disponibilidad de repuestos, según la evolución del tráfico en vuelos por tipos de avión. Para realizar este análisis, se incorporó una [fuente](https://github.com/mroverssi/Recursos/wiki/Semana-7---Integraci%C3%B3n-de-fuentes-de-datos-y-propuesta-de-nuevos-an%C3%A1lisis#fuente-1-the-opensky-network---caracter%C3%ADsticas-de-tipos-de-aeronave) externa de datos en la dimensión _tipo_equipo_.

![OLAP Vuelos vs Tipo de avión](https://github.com/mroverssi/Recursos/blob/main/Vuelos_Tipo_avion_Wiki.png)

**En este [enlace](https://github.com/mroverssi/Recursos/blob/main/Cubo.jpg) se presenta la estructura del cubo OLAP asociado al esquema estrella de la base de datos.**

# Entregable 3. Arquitectura de componentes del proyecto

## Diagrama de arquitectura de componentes del proyecto

La arquitectura contiene cuatro componentes que van desde la ingesta de la data hasta el uso de aplicaciones para su análisis. El modelo de arquitectura propuesto permite realizar los análisis requeridos para responder las preguntas del negocio y generar información que permita tomar decisiones, los análisis se desarrollaron a través de Cubos OLAP y Tableros de Control, en las herramientas allí descritas.
Una vez se realizaron los procesos de ingesta de datos, estos se consolidaron en archivos CSV que posteriormente fueron llevados al repositorio central o DWH donde se estructuraron los datos y se crearon las dimensiones y tablas definidas en el modelo multidimensional.

![png](https://github.com/mroverssi/Recursos/blob/main/ArquitecturaProyecto.png)

## Descripción de los componentes de la Arquitectura del proyecto

La arquitectura contiene cuatro componentes que se describen a continuación:

•	Ingesta: consiste en la ingesta de los datos provenientes de fuentes de datos estructuradas que se utilizaron para el desarrollo del proyecto, tanto las entregadas por el negocio como fuentes externas complementarias. Para este proyecto no se usaron fuentes no estructuradas.

•	Consolidación: este componente incluye el uso de herramientas como PySpark y SQL para la exploración y preparación de los datos que se requieren según el modelo multidimensional propuesto.

•	Transformación: este componente incluye la transformación de los datos en las dimensiones establecidas para el proyecto, así como la definición de las llaves y cálculos de datos requeridos para los análisis. 

•	Análisis: este componente permite integrar diferentes herramientas para explotar la información y generar los análisis requeridos.


## Propuesta de metodología para realizar la última etapa del proyecto

La metodología para el desarrollo del proyecto consistió en tres fases principales:
1.	Entendimiento y Organización. Entendimiento de las preguntas por parte del cliente y de los análisis que requería construir para facilitar la toma de decisiones, a partir de la información. Adicionalmente se desarrollaron los siguientes entregables: diseño de la arquitectura propuesta, perfilamiento de datos, tableros de control y análisis OLAP, diseño del modelo multidimensional.  
2.	Desarrollo del proyecto. Para el desarrollo de cada uno de los entregables mencionados, los siguientes fueron aspectos clave:
* Comunicar al cliente los hallazgos respecto al perfilamiento de datos donde se observaron datos faltantes, datos repetidos y se expusieron necesidades de información complementaria para el análisis.
* Ser flexibles en cuanto a las necesidades manifestadas por el cliente, por ejemplo en una etapa avanzada del proyecto se incluyó información histórica para generar análisis de evolución de infraestructura de Aeropuertos. Así mismo, se desarrolló la capacidad de incorporar los nuevos datos y las mejoras en las fuentes de datos entregadas por el cliente, de forma rápida y eficaz.
* Cumplimiento de los tiempos para el cierre de los entregables, para lograrlo fue importante simplificar la solución requerida en cada etapa, garantizando que de igual forma seguía cumpliendo con lo requerido por el cliente.
* Para el desarrollo de los análisis y tableros de control, tener en cuenta los elementos de mayor interés para el cliente, así como las decisiones que se pueden tomar a partir del análisis por parte de los diferentes líderes y áreas del negocio.

3.	Cierre del proyecto. Entrega de resultados consistentes con los requerimientos y necesidades manifestadas por el cliente, con una documentación comprensible y completa sobre cada uno de los entregables.


# Entregable 4. Presentación a la junta directiva

[Enlace al video](https://www.youtube.com/watch?v=iPnztN7FmSc)

[Enlace publicación en Padlet](https://uniandes.padlet.org/miadvirtualmde/tk6fqm9rfqrygqu7)

# Entregable 5. Evaluación del video de otro grupo

Publicar evaluación en Padlet. Debe incluir comentarios y calificación asociados a los siguientes criterios:
* (80%) Claridad de los análisis realizados, los actores beneficiados con los análisis y las acciones o decisiones que pueden tomar esos actores con los análisis.
* (20%) Lenguaje utilizado, calidad de las imágenes y del sonido

[Registro de Evaluación a Grupo 22](https://github.com/mroverssi/Recursos/blob/main/Calificaci%C3%B3n%20Video%20Grupo%2022.pdf)

[Enlace Evaluación en Padlet](https://uniandes.padlet.org/miadvirtualmde/tk6fqm9rfqrygqu7)
