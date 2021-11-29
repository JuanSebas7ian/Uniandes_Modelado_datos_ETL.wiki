# Entregable1: Nuevas fuentes de datos

## Parte 1: Fuentes candidatas

### Fuente 1: The OpenSky Network - Características de tipos de aeronave
#### 1. Descripción corta
En este portal se encuentra el archivo [doc8643AircraftTypes.csv](https://opensky-network.org/datasets/metadata/), el cual contiene características generales de los tipos de aeronaves más comunes, como el fabricante, tipo de areonave, tipo de motor, número de motores, la categoría WTC (nivel de turbulencia que genera el avión durante el despegue o aterrizaje) y un código estándar que describe el fabricante y modelo de cada avión. Este último código se encuentra regisrado en la columna _tipo_equipo_ de la tabla de vuelos suministrada por Infraestructura Visible. 

Es de particular interés conocer las características técnicas de los tipos de avión que transitan por el territorio nacional porque esta información puede ser útil para las empresas que prestan servicios de mantenimiento en el país, entendiendo que es un sector especializado, con altos estándares de calidad y de una responsabilidad importante.


#### 2. Proveedor de la fuente
_The OpenSky Network_ es un portal sin ánimo de lucro que tiene como objetivo ayudar a mejorar la seguridad, confiabilidad y eficiencia del uso del espacio aéreo.

#### 3. Características generales de la fuente
* Volumen de datos: contiene 10.020 registros y 8 columnas
* Frecuencia de generación: actualización mensual.
* Confiabilidad de la información suministrada: el archivo tiene maneja categorías estándar para las descripciones y no contiene datos nulos. Tiene algunos inconvenientes en el campo _ModelFullName_ dado que, para un mismo tipo de avión, puede llegar a tener varios registros con diferente descripción del nombre completo del modelo. Por esta razón se descarta el uso de este campo.


### Fuente 2: OurAirports
#### 1. Descripción corta: 
En este portal (https://ourairports.com/) se encuentra el archivo [airports.csv](https://davidmegginson.github.io/ourairports-data/airports.csv), el cual contiene principalmente el codigo IATA de los aeropuertos, el tipo de aeropuertos ( si esta cerrado, si es un aeropuerto grande, intermedio o pequeño) tiene su georeferenciacion (latitud, longitud), asi como la elevación, continente al que pertenece, municipalidad, nombre del aeropuerto, el codigo iso de la region.

Es de particular interes para nuestro estudio, conocer las caracteristicas anteriores mencionadas acerca de los aeropuertos internacionales con los que se conecta desde colombia, y asi tener diferentes indicadores, como pueden ser: Continente al que se viaja más, Ubicacion geografica, tipo de aeropuerto, entre otros.

#### 2. Proveedor de la fuente
[El portal OurAirports](https://ourairports.com/about.html), es un sitio dedicado a pasajero y pilotos. OurAirports existe principalmente como un bien público. Cuando Australia obligó al gobierno de EE.UU. a cerrar el acceso público a su servicio Digital Aeronautical Flight Information File (DAFIF) en 2006, dejó de haber una buena fuente de datos de aviación mundial. OurAirports se creó en 2007 principalmente para llenar ese vacío: animamos a los miembros a crear y mantener registros de datos de aeropuertos de todo el mundo, y gestionan más de 40.000 de ellos. Muchos sitios web, aplicaciones para teléfonos inteligentes y otros servicios se basan en los datos de OurAirport, que son de dominio público (no se requiere permiso).


#### 3. Características generales de la fuente
* Volumen de datos (filas y columnas): contiene 69063 filas, y 18 columnas
* Frecuencia de generación: [actualizacion diaria](https://datahub.io/core/airport-codes#automation)
* Confiabilidad de la información suministrada: El archivo tiene unos campos con descripcion universal como es la iata_code que permite relacionar la informacion con la demas, por otra parte tiene algunos inconvenietes en los campos home_link, wikipedia_link, keywords, los cuales continen muchos valores nulos, por lo que se decidio no utilizarlos. Por otra parte los campos gps_code, local_code, no se consideraron relevantes para el estudio, por lo que no seran tenido encuenta.

### Fuente 3: 
[El portal OurAirports](https://ourairports.com/about.html), es un sitio dedicado a pasajero y pilotos. OurAirports existe principalmente como un bien público. Cuando Australia obligó al gobierno de EE.UU. a cerrar el acceso público a su servicio Digital Aeronautical Flight Information File (DAFIF) en 2006, dejó de haber una buena fuente de datos de aviación mundial. OurAirports se creó en 2007 principalmente para llenar ese vacío: animamos a los miembros a crear y mantener registros de datos de aeropuertos de todo el mundo, y gestionan más de 40.000 de ellos. Muchos sitios web, aplicaciones para teléfonos inteligentes y otros servicios se basan en los datos de OurAirport, que son de dominio público (no se requiere permiso).

#### 1. Descripción corta:
En este portal (https://ourairports.com/) se encuentra el archivo [runways.csv](https://davidmegginson.github.io/ourairports-data/runways.csv), el cual contiene principalmente la informacion acerca de algunos aspectos principales importantes en la infraestructura de los aeropuertos, donde, por medio de la columna airport_indent, podemos relacionar la informacion con la fuente 2 de los aeropuertos. La fuente tiene un id, que identifica cada fila del DataSet, una columna airport_ref que lo relaciono con la fuente 2, asi como la columna airport_id. Tambien tiene el ancho y largo de la pista, en pies, por lo que se debera pasar a metros con el fin de hacer relaciones con las fuentes que venimos manejando en el estudio. 

#### 2. Proveedor de la fuente
[El portal OurAirports](https://ourairports.com/about.html), es un sitio dedicado a pasajero y pilotos. OurAirports existe principalmente como un bien público. Cuando Australia obligó al gobierno de EE.UU. a cerrar el acceso público a su servicio Digital Aeronautical Flight Information File (DAFIF) en 2006, dejó de haber una buena fuente de datos de aviación mundial. OurAirports se creó en 2007 principalmente para llenar ese vacío: animamos a los miembros a crear y mantener registros de datos de aeropuertos de todo el mundo, y gestionan más de 40.000 de ellos. Muchos sitios web, aplicaciones para teléfonos inteligentes y otros servicios se basan en los datos de OurAirport, que son de dominio público (no se requiere permiso).

#### 3. Características generales de la fuente
* Volumen de datos (filas y columnas): la fuente contiene 42895 filas y 20 columnas.
* Frecuencia de generación: [actualizacion diaria](https://datahub.io/core/airport-codes#automation)
* Confiabilidad de la información suministrada: El archivo tiene unos campos que lo relacionan con la fuente 2 como es la airport_ref, airport_ident, tiene campos de interes que complementan a la fuente 2 con el fin de poder realzar comparaciones con nuestros datos en el proyecto, como son los datos de ancho, y largo de la pista; por otra parte tiene algunos inconvenietes en los campos hle_latitude_deg, le_longitude_deg, le_elevation_ft, le_heading_degT, le_displaced_threshold_ft, he_ident, he_latitude_deg, he_longitude_deg, he_elevation_ft, he_heading_degT, he_displaced_threshold_ft, los cuales continen muchos valores nulos, por lo que se decidio no utilizarlos. Finalmente, los campos surface, lighted, closed, le_ident, no se consideraron relevantes para el estudio, por lo que no seran tenido encuenta.

## Parte 2: Perfilamiento de datos de la fuente seleccionada

Se selecciona el archivo descrito en la Fuente 1, The OpenSky Network, la cual presenta las siguientes características:

| Nombre columna | Descripción | Tipo de dato | Descripción de datos | Calidad de datos |
| -------------- | ----------- | ------------ | -------------------- | ---------------- |
| AircraftDescription | Descripción de aeronave | Categórico | LandPlane, SeaPlane, Gyrocopter, Helicopter, Tilt-wing, Amphibian | No tiene datos nulos |
| Description | Tipo de aeronave | Categórico | 37 categorías | No tiene datos nulos |
| Designator | Código con fabricante y modelo del avión (_tipo_equipo_) | Categórico | 2.640 categorías | No tiene datos nulos |
| EngineCount | Número de motores | Categórico | 1, 2, 3, 4, 6, 8 | No tiene datos nulos. Algunos datos son "C" |
| EngineType | Tipo de motor | Categórico | Turboprop/Turboshaft, Rocket, Jet, Electric, Piston | No tiene datos nulos |
| ManufacturerCode | Fabricante | Texto | Nombre de la empresa fabricante | No tiene datos nulos |
| ModelFullName | Nombre del modelo | Texto | Nombre del modelo del avión | No tiene datos nulos. En varios casos, para una misma referencia se encuentran diferentes nombres del modelo |
| WTC | Wake Turbulence Category | Categórico | L (bajo), L/M (bajo/medio), M (medio), H (alto) | No tiene datos nulos |

El archivo fuente contiene 10.020 registros. No están asociados a un periodo de tiempo, consolidan las características técnicas de cada tipo de avión. A continuación, un resumen de los datos categóricos del archivo: 
![Tablas_resumen_Fuente_1]( https://github.com/mroverssi/Recursos/blob/main/historia/Tablas_Fuente_1.jpg)

# Entregable 2: Modelo dimensional y proceso ETL

## Parte 1: Modelo dimensional
### Imagen del modelo dimensional
![](https://github.com/mroverssi/Recursos/blob/6a45858a11cf15e3758decafc8ee0ce7ee9d73d5/Proyecto%20Final/DatabaseDiagramfinalv2.png)
### Descripción de los nuevos elementos
![](https://github.com/mroverssi/Recursos/blob/2453e2f005a47344e64006eea58f830023f5dd99/Proyecto%20Final/nueva%20dimension.png)
Se agregó una nueva dimensión llamada **Tipo de equipo** que incluye los atributos _tipo_aeronave_, _EngineCount_, _numero_motores_, _fabricante_ y _WTC_. La descripción de estás variables las puede encontrar en la sección de [Perfilamiento](https://github.com/mroverssi/Recursos/wiki/Semana-7---Integraci%C3%B3n-de-fuentes-de-datos-y-propuesta-de-nuevos-an%C3%A1lisis#parte-2-perfilamiento-de-datos-de-la-fuente-seleccionada)
### Scripts de creación de tablas que cambiaron
```sql

CREATE TABLE tipo_equipo (
    tipo_equipo_key INT NOT NULL,
    tipo_aeronave VARCHAR(255),
    EngineCount FLOAT,
    numero_motores INT,
    fabricante VARCHAR(255),
    WTC VARCHAR(255),
    PRIMARY KEY(tipo_equipo_key)
)
CREATE TABLE fact_vuelos (
    vuelos_key INT NOT NULL,
    vuelos INT,
    sillas INT,
    pasajeros INT,
    carga_ofrecida FLOAT,
    carga_bordo FLOAT,
    fecha_key INT,
    empresa_key INT,
    tipo_vuelo_key INT,
    trafico_key INT,
    origen_key INT,
    destino_key INT,
    tipo_equipo_key INT,
    PRIMARY KEY(vuelos_key),
    FOREIGN KEY (fecha_key) REFERENCES fecha(fecha_key),
    FOREIGN KEY (empresa_key) REFERENCES empresa(empresa_key),
    FOREIGN KEY (tipo_de_vuelo_key) REFERENCES tipo_de_vuelo(tipo_de_vuelo_key),
    FOREIGN KEY (trafico_key) REFERENCES trafico(trafico_key),
    FOREIGN KEY (origen_key) REFERENCES aeropuertos(aeropuertos_key),
    FOREIGN KEY (destino_key) REFERENCES aeropuertos(aeropuertos_key),
    FOREIGN KEY (tipo_equipo_key) REFERENCES tipo_equipo(tipo_equipo_key),
	
)
```
[Puede consultar el archivo completo de SQL acá](https://github.com/mroverssi/Recursos/blob/f51475b599ade63f647a6521268c519e5b2c14c0/Proyecto%20Final/SQLQuery%20creacion%20de%20tablas%20semana%207.sql)
### Backup de la base de datos 
[Back up de la base de datos SQL Server](https://github.com/mroverssi/Recursos/blob/main/VUELOS_DB_V4.zip)

## Parte 2: Código asociado al proceso de ETL

[Consultar el código asociado al proceso de ETL en este enlace](https://github.com/mroverssi/Recursos/blob/47bf1ee719e06606f2cc2831b252f7374651d4c6/Proyecto%20Final/C%C3%B3digo%20asociado%20al%20proceso%20de%20ETL.py)

## Parte 3: Resultado final de la base de datos.
### Dimensión fecha

    +-------+-----------------+------------------+-----------------+
    |summary|              ano|               mes|        fecha_key|
    +-------+-----------------+------------------+-----------------+
    |  count|              108|               108|              108|
    |   mean|           2014.0|               6.5|             54.5|
    | stddev|2.594026207002917|3.4681461017635296|31.32091952673165|
    |    min|             2010|                 1|                1|
    |    25%|           2012.0|                 3|               27|
    |    50%|           2014.0|                 6|               54|
    |    75%|           2016.0|                 9|               81|
    |    max|             2018|                12|              108|
    +-------+-----------------+------------------+-----------------+
        [Row(ano='2010', mes=1, fecha_key=1),
     Row(ano='2010', mes=2, fecha_key=2),
     Row(ano='2010', mes=3, fecha_key=3),
     Row(ano='2010', mes=4, fecha_key=4),
     Row(ano='2010', mes=5, fecha_key=5)]

    root
     |-- ano: string (nullable = true)
     |-- mes: integer (nullable = true)
     |-- fecha_key: integer (nullable = true)
    
### Dimensión empresa

    +-------+--------------------+-----------------+
    |summary|             empresa|      empresa_key|
    +-------+--------------------+-----------------+
    |  count|                 162|              162|
    |   mean|                null|             81.5|
    | stddev|                null|46.90948731333567|
    |    min|"SERVICIO AÉREO R...|                1|
    |    25%|                null|               41|
    |    50%|                null|               81|
    |    75%|                null|              122|
    |    max|      WESTERN GLOBAL|              162|
    +-------+--------------------+-----------------+
    
    [Row(empresa='"SERVICIO AÉREO REGIONAL ""REGAIR"" CIA. LTDA."', empresa_key=1),
     Row(empresa='21 AIR', empresa_key=2),
     Row(empresa='ABSA', empresa_key=3),
     Row(empresa='ABX AIR INC SUCURSAL COLOMBIANA', empresa_key=4),
     Row(empresa='AER CARIBE LIMITADA', empresa_key=5)]

    root
     |-- empresa: string (nullable = true)
     |-- empresa_key: integer (nullable = true)
    
### Dimensión tipo de vuelo
    +-------+----------+------------------+
    |summary|tipo_vuelo| tipo_de_vuelo_key|
    +-------+----------+------------------+
    |  count|         4|                 4|
    |   mean|      null|               2.5|
    | stddev|      null|1.2909944487358056|
    |    min|         A|                 1|
    |    25%|      null|                 1|
    |    50%|      null|                 2|
    |    75%|      null|                 3|
    |    max|         T|                 4|
    +-------+----------+------------------+
    
    [Row(tipo_vuelo='A', tipo_de_vuelo_key=1),
     Row(tipo_vuelo='C', tipo_de_vuelo_key=2),
     Row(tipo_vuelo='R', tipo_de_vuelo_key=3),
     Row(tipo_vuelo='T', tipo_de_vuelo_key=4)]

    root
     |-- tipo_vuelo: string (nullable = true)
     |-- tipo_de_vuelo_key: integer (nullable = true)
    

### Dimensión tráfico

    +-------+-------+------------------+
    |summary|trafico|       trafico_key|
    +-------+-------+------------------+
    |  count|      2|                 2|
    |   mean|   null|               1.5|
    | stddev|   null|0.7071067811865476|
    |    min|      I|                 1|
    |    25%|   null|                 1|
    |    50%|   null|                 1|
    |    75%|   null|                 2|
    |    max|      N|                 2|
    +-------+-------+------------------+
    
    [Row(trafico='I', trafico_key=1), Row(trafico='N', trafico_key=2)]

    root
     |-- trafico: string (nullable = true)
     |-- trafico_key: integer (nullable = true)
    
### Dimensión aeropuertos


    root
     |-- aeropuertos_key: integer (nullable = true)
     |-- iata: string (nullable = true)
     |-- sigla: string (nullable = true)
     |-- nombre: string (nullable = true)
     |-- categoria: string (nullable = true)
     |-- clase: string (nullable = true)
     |-- tipo: string (nullable = true)
     |-- municipio: string (nullable = true)
     |-- departamento: string (nullable = true)
     |-- propietario: string (nullable = false)
     |-- explotador: string (nullable = true)
     |-- resolucion: string (nullable = false)
     |-- fecha_construccion: date (nullable = true)
     |-- fecha_vigencia: date (nullable = true)
     |-- Ano: string (nullable = true)
     |-- latitud: float (nullable = true)
     |-- longitud: float (nullable = true)
     |-- elevacion: string (nullable = true)
     |-- numero_vuelos_origen: integer (nullable = true)
     |-- longitud_pista: float (nullable = true)
     |-- ancho_pista: float (nullable = true)
     |-- pbmo: float (nullable = false)
     |-- estado_actual: string (nullable = false)
     |-- fecha_vigencia_inicial: date (nullable = true)
     |-- fecha_vigencia_final: date (nullable = true)
    
    +-------+------------------+----+-----+---------+---------+-----+---------+---------+------------+------------------+-----------------+----------+------------------+-----------------+------------------+------------------+--------------------+------------------+------------------+-----------------+-------------+
    |summary|   aeropuertos_key|iata|sigla|   nombre|categoria|clase|     tipo|municipio|departamento|       propietario|       explotador|resolucion|               Ano|          latitud|          longitud|         elevacion|numero_vuelos_origen|    longitud_pista|       ancho_pista|             pbmo|estado_actual|
    +-------+------------------+----+-----+---------+---------+-----+---------+---------+------------+------------------+-----------------+----------+------------------+-----------------+------------------+------------------+--------------------+------------------+------------------+-----------------+-------------+
    |  count|              1461| 323| 1461|     1461|     1461| 1461|     1461|     1461|        1461|              1461|             1461|      1461|              1461|             1461|              1461|              1461|                1461|              1461|              1461|             1461|         1461|
    |   mean|             731.0|null| null|     null|     null|  4.0|     null|     null|        null|               0.0|             null|       0.0|2016.0465434633813|5.656007543685582|-73.09078672436473| 988.6413415468857|  13264.461327857633|1145.0082135523614|21.677618069815196|3972.075975359343|         null|
    | stddev|421.89868452034784|null| null|     null|     null|  0.0|     null|     null|        null|               0.0|             null|       0.0|1.3973642126523005|2.342837334130854|2.2161840674625197|1461.0524293854064|  157415.06779095015| 1381.206819420859|24.350538770879627|7101.937589395999|         null|
    |    min|                 1| ACD|  7FO| ACAPULCO|Aeródromo|   0B|Aerocivil|  Acacías|    Amazonas|                 0|             ACAF|     2,279|              2014|          -1.7525|          -81.7113|               0.0|                   0|               0.0|               0.0|              0.0|           No|
    |    25%|               366|null| null|     null|     null|  4.0|     null|     null|        null|               0.0|             null|       0.0|            2015.0|           4.3625|          -74.8308|             377.0|                   0|             209.0|               4.0|            500.0|         null|
    |    50%|               731|null| null|     null|     null|  4.0|     null|     null|        null|               0.0|             null|       0.0|            2016.0|           5.2897|          -72.7478|             567.0|                   2|             702.0|              14.0|           2000.0|         null|
    |    75%|              1096|null| null|     null|     null|  4.0|     null|     null|        null|               0.0|             null|       0.0|            2017.0|           6.8964|          -71.6004|             796.0|                 250|            1535.0|              30.0|           3500.0|         null|
    |    max|              1461| VVC|  ZPS|YARIGUIES| Regional|   UL|  Público| Zapatoca|     Vichada|YOLANDA CAMACHO V.|VITIS OLEI S.A.S.|         0|              2018|          13.3572|          -67.0776|             992.0|             5057074|           12279.0|             169.0|          63196.0|           Si|
    +-------+------------------+----+-----+---------+---------+-----+---------+---------+------------+------------------+-----------------+----------+------------------+-----------------+------------------+------------------+--------------------+------------------+------------------+-----------------+-------------+
    





    [Row(aeropuertos_key=1, iata=None, sigla='ACP', nombre='ACAPULCO', categoria='Aeródromo', clase='1A', tipo='Aerocivil', municipio='Nunchía', departamento='Casanare', propietario='YOLANDA CAMACHO V.', explotador='MARIA A. PACHECO OCHOA', resolucion=' 4895,000', fecha_construccion=datetime.date(2011, 1, 6), fecha_vigencia=datetime.date(2014, 1, 9), Ano='2014', latitud=5.408599853515625, longitud=-71.86940002441406, elevacion='656.0', numero_vuelos_origen=0, longitud_pista=84.0, ancho_pista=15.0, pbmo=2000.0, estado_actual='No', fecha_vigencia_inicial=datetime.date(2011, 1, 6), fecha_vigencia_final=datetime.date(2014, 12, 31)),
     Row(aeropuertos_key=2, iata=None, sigla='ACP', nombre='ACAPULCO', categoria='Aeródromo', clase='1A', tipo='Privado', municipio='Nunchía', departamento='Casanare', propietario='YOLANDA CAMACHO V.', explotador='MARIA A. PACHECO OCHOA', resolucion=' 4895,000', fecha_construccion=datetime.date(2011, 1, 6), fecha_vigencia=datetime.date(2014, 1, 9), Ano='2015', latitud=5.408599853515625, longitud=-71.86940002441406, elevacion='656.0', numero_vuelos_origen=0, longitud_pista=43.0, ancho_pista=15.0, pbmo=2000.0, estado_actual='No', fecha_vigencia_inicial=datetime.date(2015, 1, 1), fecha_vigencia_final=datetime.date(2015, 12, 31)),
     Row(aeropuertos_key=3, iata=None, sigla='ACP', nombre='ACAPULCO', categoria='Aeródromo', clase='1A', tipo='Público', municipio='Nunchía', departamento='Casanare', propietario='YOLANDA CAMACHO V.', explotador='MARIA A. PACHECO OCHOA', resolucion=' 4895,000', fecha_construccion=datetime.date(2011, 1, 6), fecha_vigencia=datetime.date(2014, 1, 9), Ano='2016', latitud=5.408599853515625, longitud=-71.86940002441406, elevacion='656.0', numero_vuelos_origen=0, longitud_pista=10.0, ancho_pista=23.0, pbmo=2000.0, estado_actual='No', fecha_vigencia_inicial=datetime.date(2016, 1, 1), fecha_vigencia_final=datetime.date(2016, 12, 31)),
     Row(aeropuertos_key=4, iata=None, sigla='ACP', nombre='ACAPULCO', categoria='Aeródromo', clase='1A', tipo='Público', municipio='Nunchía', departamento='Casanare', propietario='YOLANDA CAMACHO V.', explotador='MARIA A. PACHECO OCHOA', resolucion=' 4895,000', fecha_construccion=datetime.date(2011, 1, 6), fecha_vigencia=datetime.date(2014, 1, 9), Ano='2017', latitud=5.408599853515625, longitud=-71.86940002441406, elevacion='656.0', numero_vuelos_origen=0, longitud_pista=1502.0, ancho_pista=16.0, pbmo=2000.0, estado_actual='No', fecha_vigencia_inicial=datetime.date(2017, 1, 1), fecha_vigencia_final=datetime.date(2017, 12, 31)),
     Row(aeropuertos_key=5, iata=None, sigla='ACP', nombre='ACAPULCO', categoria='Aeródromo', clase='1A', tipo='Aerocivil', municipio='Nunchía', departamento='Casanare', propietario='YOLANDA CAMACHO V.', explotador='MARIA A. PACHECO OCHOA', resolucion=' 4895,000', fecha_construccion=datetime.date(2011, 1, 6), fecha_vigencia=datetime.date(2014, 1, 9), Ano='2018', latitud=5.408599853515625, longitud=-71.86940002441406, elevacion='656.0', numero_vuelos_origen=0, longitud_pista=1903.0, ancho_pista=27.0, pbmo=2000.0, estado_actual='Si', fecha_vigencia_inicial=datetime.date(2018, 1, 1), fecha_vigencia_final=datetime.date(2199, 12, 31))]


### Dimensión tipo de equipo
    +-------+-----------+-------------+------------------+------------------+--------------------+--------------------+----+------------------+
    |summary|tipo_equipo|tipo_aeronave|codigo_descripcion|       EngineCount|      numero_motores|          fabricante| WTC|   tipo_equipo_key|
    +-------+-----------+-------------+------------------+------------------+--------------------+--------------------+----+------------------+
    |  count|       4113|         4113|              4113|              4113|                4113|                4113|4113|              4113|
    |   mean|       null|         null|              null|1.3782534663099002|                null|                null|null|            2057.0|
    | stddev|       null|         null|              null|0.6746749888689957|                null|                null|null|1187.4651573835756|
    |    min|       A002|    Amphibian|               A1P|                 1|            Electric|328 SUPPORT SERVICES|   H|                 1|
    |    25%|       null|         null|              null|               1.0|                null|                null|null|              1029|
    |    50%|       null|         null|              null|               1.0|                null|                null|null|              2057|
    |    75%|       null|         null|              null|               2.0|                null|                null|null|              3085|
    |    max|       ZULU|    Tilt-wing|               T2T|                 C|Turboprop/Turboshaft|       ZLIN AVIATION|   M|              4113|
    +-------+-----------+-------------+------------------+------------------+--------------------+--------------------+----+------------------+
   

    [Row(tipo_equipo='A002', tipo_aeronave='Gyrocopter', codigo_descripcion='G1P', EngineCount='1', numero_motores='Piston', fabricante='IRKUT', WTC='L', tipo_equipo_key=1),
     Row(tipo_equipo='A1', tipo_aeronave='LandPlane', codigo_descripcion='L1P', EngineCount='1', numero_motores='Piston', fabricante='DOUGLAS', WTC='M', tipo_equipo_key=2),
     Row(tipo_equipo='A10', tipo_aeronave='LandPlane', codigo_descripcion='L2J', EngineCount='2', numero_motores='Jet', fabricante='FAIRCHILD (1)', WTC='M', tipo_equipo_key=3),
     Row(tipo_equipo='A109', tipo_aeronave='Helicopter', codigo_descripcion='H2T', EngineCount='2', numero_motores='Turboprop/Turboshaft', fabricante='DENEL', WTC='L', tipo_equipo_key=4),
     Row(tipo_equipo='A109', tipo_aeronave='Helicopter', codigo_descripcion='H2T', EngineCount='2', numero_motores='Turboprop/Turboshaft', fabricante='LEONARDO', WTC='L', tipo_equipo_key=5)]

    root
     |-- tipo_equipo: string (nullable = true)
     |-- tipo_aeronave: string (nullable = true)
     |-- codigo_descripcion: string (nullable = true)
     |-- EngineCount: string (nullable = true)
     |-- numero_motores: string (nullable = true)
     |-- fabricante: string (nullable = true)
     |-- WTC: string (nullable = true)
     |-- tipo_equipo_key: integer (nullable = true)
    
### Tabla de hechos

    +-------+------------------+-----------------+------------------+-----------------+-----------------+-----------------+-----------------+------------------+-----------+------------------+-----------------+------------------+-----------------+
    |summary|            vuelos|           sillas|         pasajeros|   carga_ofrecida|      carga_bordo|        fecha_key|      empresa_key| tipo_de_vuelo_key|trafico_key|        origen_key|      destino_key|   tipo_equipo_key|       vuelos_key|
    +-------+------------------+-----------------+------------------+-----------------+-----------------+-----------------+-----------------+------------------+-----------+------------------+-----------------+------------------+-----------------+
    |  count|            166793|           166793|            166793|           166793|           166789|           166793|           166793|            166793|     166793|            166793|           166793|            166793|           166793|
    |   mean| 8.822318682438711|600.2692379176584|485.85709831947383|27301.08542924463|2938.749150123809|43.51786945495314|88.86118722008717| 3.762382114357317|        2.0| 690.0693194558525|682.1158741673811| 1461.038083132985|          83397.0|
    | stddev|27.995223566652285|3367.069105112676|2714.3737867848613|184423.2496021538|17777.47236697255|23.84931076872443|46.79968773299414|0.4797414593563274|        0.0|483.09749515022935|480.3626619681924|1040.4169032913833|48149.13606182358|
    |    min|                 0|                0|                 0|              0.0|              0.0|                1|                5|                 1|          2|                44|               44|                68|                1|
    |    25%|                 1|                0|                 2|              0.0|              0.0|               24|               46|                 4|          2|               350|              350|               580|            41691|
    |    50%|                 1|                0|                 4|              0.0|             45.0|               43|              108|                 4|          2|               417|              417|               847|            83385|
    |    75%|                 4|                0|                19|              0.0|            260.0|               63|              129|                 4|          2|              1220|             1189|              2896|           125078|
    |    max|              2004|            81019|             65195|        4758000.0|         467438.0|              108|              160|                 4|          2|              1461|             1461|              4055|           166793|
    +-------+------------------+-----------------+------------------+-----------------+-----------------+-----------------+-----------------+------------------+-----------+------------------+-----------------+------------------+-----------------+
    
    root
     |-- vuelos: integer (nullable = true)
     |-- sillas: integer (nullable = false)
     |-- pasajeros: integer (nullable = false)
     |-- carga_ofrecida: float (nullable = true)
     |-- carga_bordo: float (nullable = true)
     |-- fecha_key: integer (nullable = true)
     |-- empresa_key: integer (nullable = true)
     |-- tipo_de_vuelo_key: integer (nullable = true)
     |-- trafico_key: integer (nullable = true)
     |-- origen_key: integer (nullable = true)
     |-- destino_key: integer (nullable = true)
     |-- tipo_equipo_key: integer (nullable = true)
     |-- vuelos_key: integer (nullable = true)
    
    [Row(vuelos=1, sillas=0, pasajeros=0, carga_ofrecida=0.0, carga_bordo=0.0, fecha_key=67, empresa_key=87, tipo_de_vuelo_key=4, trafico_key=2, origen_key=1188, destino_key=1203, tipo_equipo_key=847, vuelos_key=1),
     Row(vuelos=1, sillas=0, pasajeros=0, carga_ofrecida=0.0, carga_bordo=0.0, fecha_key=67, empresa_key=87, tipo_de_vuelo_key=4, trafico_key=2, origen_key=1188, destino_key=1203, tipo_equipo_key=846, vuelos_key=2),
     Row(vuelos=1, sillas=0, pasajeros=0, carga_ofrecida=0.0, carga_bordo=0.0, fecha_key=56, empresa_key=139, tipo_de_vuelo_key=4, trafico_key=2, origen_key=56, destino_key=1202, tipo_equipo_key=2271, vuelos_key=3),
     Row(vuelos=1, sillas=0, pasajeros=0, carga_ofrecida=0.0, carga_bordo=0.0, fecha_key=56, empresa_key=139, tipo_de_vuelo_key=4, trafico_key=2, origen_key=56, destino_key=1202, tipo_equipo_key=2270, vuelos_key=4),
     Row(vuelos=1, sillas=18, pasajeros=1, carga_ofrecida=209.0, carga_bordo=0.0, fecha_key=37, empresa_key=15, tipo_de_vuelo_key=3, trafico_key=2, origen_key=375, destino_key=1202, tipo_equipo_key=1309, vuelos_key=5)]


# Entregable 3: Documentación de nuevos análisis
Proponer y publicar la documentación de dos nuevos análisis centrados en la nueva fuente de datos externa a integrar, usando análisis OLAP o tableros de control. Revisar los análisis propuestos por los otros grupos con el fin de ajustar la propuesta realizada.

## Parte 1: Documentar los análisis

Se propone realizar los siguientes análisis con la información descrita en la Fuente 3: _The OpenSky Network_:

| Tema Analítico | Análisis requeridos o inferidos | Categoría del análisis | Procesos de negocio | Fuentes de datos y datos |
| -------------- | ------------------------------- | ---------------------- | ------------------- | ------------------------ |
| 1. Tipos de aeronaves en Colombia | Cantidad de vuelos por departamento, aeropuerto y por fabricante de aeronaves | Análisis OLAP | Logística en mantenimiento de aeronaves | The OpenSky Network (ver Fuente 3) |
| 2. Tipos de aeronaves en Colombia | Cantidad de vuelos por aeropuerto y por categoría WTC (_Wake Turbulence Category_) | Análisis OLAP | Logística en operación de aeropuertos | The OpenSky Network (ver Fuente 3) |

A continuación, se presenta la justificación de los dos análisis propuestos:

| Análisis requeridos o inferidos | Rol o cargo dentro de una organización que se beneficia | Dos acciones o decisiones que puede tomar el rol/cargo | Posibles beneficios para la organización |
| ------------------------------- | ---------------------- | ------------------- | ------------------------ |
| 1. Cantidad de vuelos por departamentos y por fabricante de aeronaves | Gerentes y planeadores de mantenimiento de aeronaves en aeropuertos | Ajustar planes de entrenamiento de técnicos de mantenimiento y actualizar la gestión de repuestos según los fabricantes y modelos de aviones que circulan en aeropuertos del país | Asegurar la confiabilidad de las aeronaves luego de las intervenciones rutinarias de mantenimiento y anticiparse a la demanda de repuestos para evitar retraso en vuelos por falta de ellos |
| 2. Cantidad de vuelos por aeropuerto y por categoría WTC (nivel de turbulencia que genera el avión) | Coordinadores de operación de vuelos en aeropuertos | Revisar o ajustar el nivel de riesgo en la operación del aeropuerto según los cambios en la cantidad de vuelos y la categoría de turbulencia asociada a cada tipo de avión. También, según esta evaluación de riesgo, puede revisar o ajustar los controles operativos asociados a la frecuencia de llegada y salida de vuelos en el aeropuerto | Establecer acciones de control para reducir riesgos operativos en aeropuertos ocasionados por la turbulencia que generan los aviones durante el despegue y el aterrizaje |
