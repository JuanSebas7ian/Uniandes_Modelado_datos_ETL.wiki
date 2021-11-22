# Entregable 1 - Adaptación de análisis OLAP previos

La adaptación del análisis OLAP se desarrolló en tres etapas como se describe a continuación:

**Proceso de adaptación del análisis OLAP**   
![Proceso de construcción del análisis OLAP](https://github.com/JuanPabloNovoa/Archivos_Curso_ETL/blob/main/Proceso_OLAP.jpg)

1. **Adaptación:** en esta etapa, se identifican las nuevas columnas agregadas en la tabla _Aeropuertos_ luego de haber incluido la historia en esta dimensión. También, se verifica que las relaciones entre las tablas de la base de datos _VUELOS_ (en MS SQL SERVER) sean correctas dado que se requerirán en la creación del cubo OLAP. Por el momento solo se tiene una tabla de hechos con los vuelos registrados y cinco dimensiones correspondientes a la fecha, aeropuertos, tipo de vuelo, tráfico y empresa.

1. **Creación del cubo OLAP:** en esta etapa se realizan tres actividades relevantes.

   * En MS Visual Studio, se realiza la conexión con la base de datos _VUELOS_ y se incluyen en el análisis las seis tablas descritas anteriormente.
   * En un nuevo proyecto de análisis multidimensional, se agregan las dimensiones del análisis que en este caso corresponden a las cinco dimensiones descritas anteriormente.
   * Se crea el cubo OLAP con las medidas definidas en la tabla de hechos y con las dimensiones definidas previamente. También, se crean medidas adicionales para calcular las sillas y carga desaprovechadas. Finalmente, se verifica que el cubo creado sea coherente con el esquema estrella de relaciones de la base de datos _VUELOS_, tal como se muestra a continuacion.

   **Relación de tablas en la base de datos**
   ![Relación de tablas en la base de datos](https://github.com/JuanPabloNovoa/Archivos_Curso_ETL/blob/main/DB_VUELOS.jpg)
   **Relación de hechos y dimensiones en el cubo OLAP**   
   ![Relación de hechos y dimensiones en el cubo OLAP](https://github.com/JuanPabloNovoa/Archivos_Curso_ETL/blob/main/Cubo_OLAP.jpg)

1. **Estructuración del análisis OLAP:** luego de actualizar la conexión en MS Excel con la base de datos y con el análisis multidimensional definido en la etapa anterior, se desarrollan tres actividades relevantes.

   En primer lugar, se definen los análisis que se requieren presentar. Entendiendo el propósito de _Infraestructura Visible_, es de gran interés hacer análisis sobre el uso de infraestructura de aeropuertos en términos de pasajeros, carga y desaprovechamiento de la capacidad disponible en transporte aéreo. A continuación, se indican los análisis realizados: 

    * El número de pasajeros transportados en un rango de fechas de aeropuertos Internacionales a Colombia.
    * El número de pasajeros transportados en un rango de fechas en aeropuertos de Colombia.
    * La carga transportada en un rango de fechas de aeropuertos Internacionales a Colombia.
    * La carga transportada en un rango de fechas en vuelos de aeropuertos Nacionales de Colombia.
    * El número de puestos desaprovechados en un rango de fechas de vuelos desde aeropuertos Internacionales a Colombia.
    * La carga desaprovechada en un rango de fechas en vuelos desde aeropuertos Internacionales a Colombia.
    * La cantidad de pasajeros salientes y entrantes a través del tiempo por departamentos de Colombia.
    * La cantidad de carga aérea saliente y entrante a través del tiempo por departamentos de Colombia.
    * La evolución de las características de los aeropuertos en la historia.

   Respecto al análisis de _la cobertura actual de la infraestructura aérea en Colombia_, se le informa al cliente que la información suministrada no es suficientemente clara para realizar el análisis por lo cual se solicita claridad en cómo se debe realizar el cálculo de cobertura y sobre cuales elementos, por ejemplo, municipios, ciudades, departamentos, tipo de cobertura según categoría del aeropuerto, entre otros.   

   En segundo lugar, se ajustan los análisis realizados previamente para pasajeros, carga, sillas y carga desaprovechada. En este punto, se actualiza la conexión al nuevo cubo OLAP desarrollado en la entrega anterior.

   En tercer lugar, se crea un nuevo análisis para presentar la cantidad de pasajeros y carga transportada para el aeropuerto que seleccione el analista, de tal manera que pueda consultar esta información con respecto a las modificaciones realizadas en la longitud de la pista. Esta información muestra cómo ha sido el aprovechamiento de la ampliación o disminución de capacidad del aeropuerto brindando una nueva vista del uso de la infraestructura de aeropuertos del país.

   En cuarto lugar, se configura el diseño y presentación de los análisis de manera que sean fáciles de entender y que tengan acceso a la información en el tamaño de la pantalla. A continuación, se presentan la descripción de los análisis OLAP realizados:

   **Descripción del análisis OLAP para pasajeros y carga en aeropuertos**   

   A través de este análisis se puede observar el volumen de pasajeros transportados según atributos de aeropuerto y vuelos tales como la categoría del aeropuerto y el tipo de vuelo. Este análisis puede ser de interés para los aeropuertos puesto que permite monitorear la evolución de su tráfico en diferentes períodos de tiempo y lugares de origen. 
Por otra parte, el análisis permite evidenciar los lugares de origen con mayor volumen de pasajeros, con la opción de clasificarlo según la categoría del aeropuerto este análisis puede ser de interés para las aerolíneas que deban tomar decisiones respecto a las rutas con mayor tráfico o menor tráfico en las diferentes categorías de aeropuertos.

   ![Descripción del análisis OLAP para sillas desaprovechadas](https://github.com/JuanPabloNovoa/Archivos_Curso_ETL/blob/main/OLAP_1.jpg)

   **Descripción del análisis OLAP para sillas y carga desaprovechada en aeropuertos**   

   Para este análisis se proponen los reportes para sillas y carga desaprovechada por períodos de tiempo, categorías de los aeropuertos y origen de los vuelos.  Con este análisis se pueden tomar decisiones respecto a los períodos de tiempo con mayor desaprovechamiento para generar estrategias que permitan incrementar el tráfico y lograr mayor aprovechamiento. Así mismo, para el caso del origen de los vuelos determinar aquellos que por períodos del año o de manera recurrente tengan bajo nivel de aprovechamiento y si es viable desde el punto de vista del negocio, determinar la continuidad de los vuelos desde estos lugares de origen.

   ![Descripción del análisis OLAP para sillas y carga desaprovechada en aeropuertos](https://github.com/JuanPabloNovoa/Archivos_Curso_ETL/blob/main/OLAP_4.jpg)

   **Descripción del análisis OLAP para pasajeros y carga saliente por departamentos**   

   A partir de este análisis se puede observar el volumen de pasajeros y carga, tanto entrante como saliente por períodos de tiempo y departamentos del país. Lo anterior permitiría identificar estacionalidades de tráfico en meses específicos del año y ser útil para que los aeropuertos y las aerolíneas tomen decisiones respecto a la capacidad ofrecida tanto en infraestructura como en los diferentes vuelos en cuanto a sillas y carga disponible.

   ![Descripción del análisis OLAP para carga desaprovechada](https://github.com/JuanPabloNovoa/Archivos_Curso_ETL/blob/main/OLAP_2.jpg)

   **NUEVO ANÁLISIS PROPUESTO - Descripción del análisis OLAP para historia de aeropuertos con pasajeros y carga**   

   El análisis muestra la relación entre las modificaciones realizadas a los aeropuertos a través del tiempo y el cambio en el tráfico en pasajeros y carga. Con este análisis propuesto, un nuevo rol de analista en oportunidades de negocio puede valorar las mejoras que se hayan realizado a los aeropuertos en términos del impacto generado en el tráfico de pasajeros y en los volúmenes de carga transportados, de forma que los aeropuertos puedan evaluar la implementación de mas mejoras en el futuro o para que aeropuertos que no hayan implementado mejoras puedan evidenciar el impacto que estas pueden generar.
   ![Descripción del análisis OLAP para carga desaprovechada](https://github.com/JuanPabloNovoa/Archivos_Curso_ETL/blob/main/OLAP_3.jpg)

# Entregable 2 - Cubo OLAP

La coherencia del cubo con la base de datos y la descripción de uso del análisis se explicaron en la sección inmediatamente anterior. En los siguientes anexos se relacionan los soportes del desarrollo de la actividad:

* [Cubo OLAP](https://github.com/JuanPabloNovoa/Archivos_Curso_ETL/blob/main/OLAP_VUELOS_DB_V3.xlsx)
* [Back up de la base de datos](https://github.com/JuanPabloNovoa/Archivos_Curso_ETL/blob/main/VUELOS_DB_V3.bak)

# Entregable 3 - Evaluación cualitativa a otro grupo

[Tablero Power Bi](https://app.powerbi.com/view?r=eyJrIjoiY2M2ZTdhYTAtNDg0Yi00NjhmLWJkMTUtNjE3NzlkNTkxNGI1IiwidCI6ImZhYmQwNDdjLWZmNDgtNDkyYS04YmJiLThmOThiOWZiOWNjYSIsImMiOjR9)

Entendiendo que esta entrega se debe realizar antes, la evaluación cualitativa a otro grupo se realizará en otra sección de la Wiki.