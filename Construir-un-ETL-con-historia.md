
# 1. Diagrama y descripción del modelo multidimensional propuesto
## Parte 1: Diagrama del model multidimencional
![](https://github.com/mroverssi/Recursos/blob/4f100e1be0070c7119584a9ae955b589e37819d3/historia/DatabaseDiagram.png)
## Parte 2: Descripción del modelo propuesto
El modelo propuesto continua la propuesta original de dimensiones y hechos del modelo anterior con dos cambios:
1. Se incluyeron una serie de atributos adicionales en la tabla de aeropuerto para realizar analizar analísis de infraesctructura versus vuelos y carga. 
2. Se incluyeron las columnas _estado_actual_, _fecha_vigencia_inicial_, _fecha_vigencia_final_ para hacer un manejo de historia **tipo 2** en la tabla aeropuertos. 
![](https://github.com/mroverssi/Recursos/blob/4f100e1be0070c7119584a9ae955b589e37819d3/historia/historia.png)
## Parte 3: Scripts de creación de tablas
[Enlace al script de creación de tablas](https://github.com/mroverssi/Recursos/blob/4e8d85d044ac28f1c72502c8d81e3a1e42ab360a/historia/SQLQuery%20creacion%20de%20tablas%20semana%206.sql) 
# 2. Diagrama y descripción del proceso de ETL propuesto
## Parte 1: Descripción y justificación del proceso de ETL
![](https://github.com/mroverssi/Recursos/blob/5e1dc11979ba9263061fa804244d3c52a45b7b9e/historia/etl1.jpg)
![](https://github.com/mroverssi/Recursos/blob/5e1dc11979ba9263061fa804244d3c52a45b7b9e/historia/etl2.jpg)
El proceso de ETL construido fue similar al de la interacciones anteriores con la excepción que se realizó con datos actualizados de las bases de vuelos y aeropuertos. El principal cambio que se dio fue el código para incluir las columnas estado_actual, fecha_vigencia_inicial, fecha_vigencia_final y su correspondiente asociación con la tabla de hechos. A continuación extractos del código utilizado para hacer estas adiciones:
```python
#Se utiliza un Window para extraer, del dataframe pasado por parámetro #Es decir, por cada llave natural, extrae la última versión.
window = Window.partitionBy(df2_aeropuertos['sigla']).orderBy(df2_aeropuertos['Ano'].desc())
df2_aeropuertos = df2_aeropuertos.select('*', f.rank().over(window).alias('rank')).filter(f.col('rank') == 1) 
df2_aeropuertos = df2_aeropuertos.drop('rank')
#Ajustar nombres en nuevo DF para poder hacer el join con el df original
df2_aeropuertos = df2_aeropuertos.selectExpr('aeropuertos_key','Ano as Ano_2')
#Realiza left join entre df_aeropuertos y df2_aeropuertos
df = df_aeropuertos.join(df2_aeropuertos, how = 'left', on ='aeropuertos_key')
#estado_actual = No, registros anteriores de modificación del aerorpuerto
#estado_actual = Si, último registro de modificación del aeropuerto
df = df.withColumn('estado_actual', f.when(df['Ano_2'].isNull(), 'No').otherwise('Si'))
df = df.withColumn('fecha_vigencia_final', f.when(df['estado_actual'] == 'Si', f.to_date(f.lit('2199-12-31'), 'yyyy-MM-dd')).
                   otherwise(f.to_date(concat(col('Ano'),f.lit('-12-31')), 'yyyy-MM-dd')))
# IDENTIFICAR PRIMER REGISTRO PARA ASIGNAR FECHA VIGENCIA INICIAL
#Se utiliza un Window para extraer, del dataframe pasado por parámetro #Es decir, por cada llave natural, extrae la última versión.
df2_aeropuertos = df_aeropuertos.alias('df2_aeropuertos')
window = Window.partitionBy(df2_aeropuertos['sigla']).orderBy(df2_aeropuertos['Ano'].asc())
df2_aeropuertos = df2_aeropuertos.select('*', f.rank().over(window).alias('rank')).filter(f.col('rank') == 1) 
df2_aeropuertos = df2_aeropuertos.drop('rank')
#Ajustar nombres en nuevo DF para poder hacer el join con el df original
df2_aeropuertos = df2_aeropuertos.selectExpr('aeropuertos_key','fecha_construccion as fecha_vigencia_inicial','Ano as Ano_3')
#Realiza left join entre df_aeropuertos y df2_aeropuertos
df = df.join(df2_aeropuertos, how = 'left', on ='aeropuertos_key')
#estado_inicial = No, registros posteriores de modificación del aerorpuerto
#estado_inicial = Si, primer registro de construcción del aeropuerto
df = df.withColumn('estado_inicial', f.when(df['Ano_3'].isNull(), 'No').otherwise('Si'))
df = df.withColumn('fecha_vigencia_inicial', f.when(df['estado_inicial'] == 'Si', df['fecha_construccion']).
                   otherwise(f.to_date(concat(col('Ano'),f.lit('-01-01')), 'yyyy-MM-dd')))
```
## Parte 2: Mostrar el estado final de la base de datos.
### Dimensión fecha:
    +-------+-----------------+-----------------+------------------+
    |summary|              ano|              mes|         fecha_key|
    +-------+-----------------+-----------------+------------------+
    |  count|               84|               84|                84|
    |   mean|           2013.0|              6.5|              42.5|
    | stddev|2.012012120014435|3.472785764174839|24.392621835300936|
    |    min|             2010|                1|                 1|
    |    25%|           2011.0|                3|                21|
    |    50%|           2013.0|                6|                42|
    |    75%|           2015.0|                9|                63|
    |    max|             2016|               12|                84|
    +-------+-----------------+-----------------+------------------+
    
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
    +-------+--------------------+------------------+
    |summary|             empresa|       empresa_key|
    +-------+--------------------+------------------+
    |  count|                  86|                86|
    |   mean|                null|              43.5|
    | stddev|                null|24.969981978367546|
    |    min| AER CARIBE LIMITADA|                 1|
    |    25%|                null|                22|
    |    50%|                null|                43|
    |    75%|                null|                65|
    |    max|VIAS AEREAS NACIO...|                86|
    +-------+--------------------+------------------+
    
    [Row(empresa='AER CARIBE LIMITADA', empresa_key=1),
     Row(empresa='AERO APOYO', empresa_key=2),
     Row(empresa='AERO SERVICIOS ESPECIALIZADOS ASES LTDA.', empresa_key=3),
     Row(empresa='AERO TAXI GUAYMARAL ATG S.A.S', empresa_key=4),
     Row(empresa='AEROCHARTER ANDINA S.A.S.', empresa_key=5)]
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
    +-------+-------+-----------+
    |summary|trafico|trafico_key|
    +-------+-------+-----------+
    |  count|      1|          1|
    |   mean|   null|        1.0|
    | stddev|   null|       null|
    |    min|      N|          1|
    |    25%|   null|          1|
    |    50%|   null|          1|
    |    75%|   null|          1|
    |    max|      N|          1|
    +-------+-------+-----------+
    
    [Row(trafico='N', trafico_key=1)]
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
    
    +-------+------------------+----+-----+---------+---------+-----+---------+---------+------------+------------------+-----------------+----------+------------------+------------------+-----------------+------------------+--------------------+------------------+------------------+------------------+-------------+
    |summary|   aeropuertos_key|iata|sigla|   nombre|categoria|clase|     tipo|municipio|departamento|       propietario|       explotador|resolucion|               Ano|           latitud|         longitud|         elevacion|numero_vuelos_origen|    longitud_pista|       ancho_pista|              pbmo|estado_actual|
    +-------+------------------+----+-----+---------+---------+-----+---------+---------+------------+------------------+-----------------+----------+------------------+------------------+-----------------+------------------+--------------------+------------------+------------------+------------------+-------------+
    |  count|               863| 193|  863|      863|      863|  863|      863|      863|         863|               863|              863|       863|               863|               863|              863|               863|                 863|               863|               863|               863|          863|
    |   mean|             432.0|null| null|     null|     null|  4.0|     null|     null|        null|               0.0|             null|       0.0| 2015.039397450753| 5.657383791886503|-73.0966733753474| 989.0509849362688|   15449.79258400927|1209.7891077636152|22.850521436848204|3986.2352259559675|         null|
    | stddev|249.27093693409185|null| null|     null|     null|  0.0|     null|     null|        null|               0.0|             null|       0.0|0.8079222633477788|2.3430940969388563|2.223490900280854|1460.8062833235344|   199820.2607216021| 1550.062194552524| 26.08280845805478| 7151.184757946366|         null|
    |    min|                 1| ACD|  7FO| ACAPULCO|Aeródromo|   0B|Aerocivil|  Acacías|    Amazonas|                 0|             ACAF|     2,279|              2014|           -1.7525|         -81.7113|               0.0|                   0|               0.0|               0.0|               0.0|           No|
    |    25%|               216|null| null|     null|     null|  4.0|     null|     null|        null|               0.0|             null|       0.0|            2014.0|            4.3625|         -74.8308|             367.0|                   0|             179.0|               3.0|             500.0|         null|
    |    50%|               432|null| null|     null|     null|  4.0|     null|     null|        null|               0.0|             null|       0.0|            2015.0|            5.2897|         -72.7478|             568.0|                   2|             671.0|              15.0|            2000.0|         null|
    |    75%|               648|null| null|     null|     null|  4.0|     null|     null|        null|               0.0|             null|       0.0|            2016.0|            6.8964|         -71.6004|             797.0|                 258|            1598.0|              34.0|            3500.0|         null|
    |    max|               863| VVC|  ZPS|YARIGUIES| Regional|   UL|  Público| Zapatoca|     Vichada|YOLANDA CAMACHO V.|VITIS OLEI S.A.S.|         0|              2016|           13.3572|         -67.0776|             992.0|             5057074|           12279.0|             163.0|           63196.0|           Si|
    +-------+------------------+----+-----+---------+---------+-----+---------+---------+------------+------------------+-----------------+----------+------------------+------------------+-----------------+------------------+--------------------+------------------+------------------+------------------+-------------+
    
    [Row(aeropuertos_key=1, iata=None, sigla='ACP', nombre='ACAPULCO', categoria='Aeródromo', clase='1A', tipo='Aerocivil', municipio='Nunchía', departamento='Casanare', propietario='YOLANDA CAMACHO V.', explotador='MARIA A. PACHECO OCHOA', resolucion=' 4895,000', fecha_construccion=datetime.date(2011, 1, 6), fecha_vigencia=datetime.date(2014, 1, 9), Ano='2014', latitud=5.408599853515625, longitud=-71.86940002441406, elevacion='656.0', numero_vuelos_origen=0, longitud_pista=84.0, ancho_pista=15.0, pbmo=2000.0, estado_actual='No', fecha_vigencia_inicial=datetime.date(2011, 1, 6), fecha_vigencia_final=datetime.date(2014, 12, 31)),
     Row(aeropuertos_key=2, iata=None, sigla='ACP', nombre='ACAPULCO', categoria='Aeródromo', clase='1A', tipo='Privado', municipio='Nunchía', departamento='Casanare', propietario='YOLANDA CAMACHO V.', explotador='MARIA A. PACHECO OCHOA', resolucion=' 4895,000', fecha_construccion=datetime.date(2011, 1, 6), fecha_vigencia=datetime.date(2014, 1, 9), Ano='2015', latitud=5.408599853515625, longitud=-71.86940002441406, elevacion='656.0', numero_vuelos_origen=0, longitud_pista=43.0, ancho_pista=15.0, pbmo=2000.0, estado_actual='No', fecha_vigencia_inicial=datetime.date(2015, 1, 1), fecha_vigencia_final=datetime.date(2015, 12, 31)),
     Row(aeropuertos_key=3, iata=None, sigla='ACP', nombre='ACAPULCO', categoria='Aeródromo', clase='1A', tipo='Público', municipio='Nunchía', departamento='Casanare', propietario='YOLANDA CAMACHO V.', explotador='MARIA A. PACHECO OCHOA', resolucion=' 4895,000', fecha_construccion=datetime.date(2011, 1, 6), fecha_vigencia=datetime.date(2014, 1, 9), Ano='2016', latitud=5.408599853515625, longitud=-71.86940002441406, elevacion='656.0', numero_vuelos_origen=0, longitud_pista=10.0, ancho_pista=23.0, pbmo=2000.0, estado_actual='Si', fecha_vigencia_inicial=datetime.date(2016, 1, 1), fecha_vigencia_final=datetime.date(2199, 12, 31)),
     Row(aeropuertos_key=4, iata=None, sigla='AER', nombre='AEROFLANDES - C.A.', categoria='Aeródromo', clase='UL', tipo='Fumigación', municipio='Flandes', departamento='Tolima', propietario='AEROFLANDES', explotador='CLUB.ULTR-LA LIBELULA', resolucion=' 1211,000', fecha_construccion=datetime.date(2013, 1, 20), fecha_vigencia=datetime.date(2016, 1, 10), Ano='2014', latitud=4.217100143432617, longitud=-74.84539794921875, elevacion='1049.0', numero_vuelos_origen=0, longitud_pista=417.0, ancho_pista=17.0, pbmo=500.0, estado_actual='No', fecha_vigencia_inicial=datetime.date(2013, 1, 20), fecha_vigencia_final=datetime.date(2014, 12, 31)),
     Row(aeropuertos_key=5, iata=None, sigla='AER', nombre='AEROFLANDES - C.A.', categoria='Aeródromo', clase='UL', tipo='Público', municipio='Flandes', departamento='Tolima', propietario='AEROFLANDES', explotador='CLUB.ULTR-LA LIBELULA', resolucion=' 1211,000', fecha_construccion=datetime.date(2013, 1, 20), fecha_vigencia=datetime.date(2016, 1, 10), Ano='2015', latitud=4.217100143432617, longitud=-74.84539794921875, elevacion='1049.0', numero_vuelos_origen=0, longitud_pista=526.0, ancho_pista=29.0, pbmo=500.0, estado_actual='No', fecha_vigencia_inicial=datetime.date(2015, 1, 1), fecha_vigencia_final=datetime.date(2015, 12, 31))]
### Tabla de hechos vuelos
    +-------+-----------------+------------------+-----------------+-----------------+------------------+------------------+------------------+------------------+-----------+------------------+------------------+------------------+
    |summary|           vuelos|            sillas|        pasajeros|   carga_ofrecida|       carga_bordo|         fecha_key|       empresa_key| tipo_de_vuelo_key|trafico_key|        origen_key|       destino_key|        vuelos_key|
    +-------+-----------------+------------------+-----------------+-----------------+------------------+------------------+------------------+------------------+-----------+------------------+------------------+------------------+
    |  count|            64549|             64549|            64549|            64549|             64547|             64549|             64549|             64549|      64549|             64549|             64549|             64549|
    |   mean|16.46507304528343|1543.3161319307812|1238.868410045082|71542.61464933616| 7295.497234573257|43.578165424716104| 45.74134378534137|3.4863901842011495|        1.0|373.69259012533115| 371.3757920339587|           32275.0|
    | stddev|39.89520621436528| 5338.531635449673|4310.495696844025|292430.1092424489|28123.531934056602| 23.71689526086281|24.734097310071046|0.6172834198028179|        0.0| 269.4230441328778|267.54393113633483|18633.835599968857|
    |    min|                0|                 0|                0|              0.0|               0.0|                 1|                 1|                 1|          1|                28|                28|                 1|
    |    25%|                1|                 0|                2|              0.0|               0.0|                24|                24|                 3|          1|               208|               208|             16134|
    |    50%|                2|                 0|               12|              0.0|             100.0|                44|                49|                 4|          1|               247|               247|             32269|
    |    75%|               12|               512|              375|          17751.0|            1722.0|                64|                71|                 4|          1|               689|               674|             48407|
    |    max|             2004|             81019|            65195|        4758000.0|          467438.0|                84|                86|                 4|          1|               863|               863|             64549|
    +-------+-----------------+------------------+-----------------+-----------------+------------------+------------------+------------------+------------------+-----------+------------------+------------------+------------------+
    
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
     |-- vuelos_key: integer (nullable = true)
    
    [Row(vuelos=1, sillas=0, pasajeros=0, carga_ofrecida=0.0, carga_bordo=0.0, fecha_key=67, empresa_key=48, tipo_de_vuelo_key=4, trafico_key=1, origen_key=702, destino_key=711, vuelos_key=1),
     Row(vuelos=1, sillas=0, pasajeros=0, carga_ofrecida=0.0, carga_bordo=0.0, fecha_key=56, empresa_key=76, tipo_de_vuelo_key=4, trafico_key=1, origen_key=34, destino_key=710, vuelos_key=2),
     Row(vuelos=1, sillas=18, pasajeros=1, carga_ofrecida=209.0, carga_bordo=0.0, fecha_key=37, empresa_key=10, tipo_de_vuelo_key=3, trafico_key=1, origen_key=223, destino_key=710, vuelos_key=3),
     Row(vuelos=1, sillas=16, pasajeros=1, carga_ofrecida=195.0, carga_bordo=0.0, fecha_key=37, empresa_key=10, tipo_de_vuelo_key=3, trafico_key=1, origen_key=223, destino_key=710, vuelos_key=4),
     Row(vuelos=1, sillas=0, pasajeros=0, carga_ofrecida=0.0, carga_bordo=140.0, fecha_key=3, empresa_key=83, tipo_de_vuelo_key=4, trafico_key=1, origen_key=132, destino_key=710, vuelos_key=5)]
## Parte 3: Código asociado al proceso de ELT
[Enlace al código asociado al proceso de ETL](https://github.com/mroverssi/Recursos/blob/f71f2a4d787498357d682de5f41820fc65fe615a/historia/ETL%20con%20historia.py)