# Diagrama y descripción del modelo dimensional

[Primer version diagrama dimensional](https://github.com/JuanSebas7ian/Mi_primer_proceso-ETL_ajustado/blob/main/Diagrama_Dimensional1.jpg)

Para este Diagrama se partió de los archivos aeropuertos.csv y vuelos.csv, de donde se identificaron las variables características para crear dimensiones y los eventos para crear las tablas de hechos.

De las variables de cada uno de los Datasets se definieron 3 dimensiones en las cuales se definían y se delimitaban algunos aspectos o actores en el entendimiento del análisis de vuelos de los aeropuertos. Las cuales fueron: 

Dimension Vuelos, con las columnas :
id_vuelos, llave primaria de la tabla, se añade artificialmente, es un incremental
origen, aeropuerto de origen
destino, aeropuerto de destino
tipo_avion, modelo del avion
tipo_vuelo, el tipo de vuelo según lo definido en el diccionario
empresa_operadora. empresa que opera el vuelo

Dimension Fecha, con las columnas:
id_fecha, llave primaria de la tabla, se añade artificialmente, es un incremental
mes, mes en el que se realizaron los vuelos
anho, año en el que se realizaron los vuelos
fecha, fecha completa con el fin de realizar analisis con mes y año
fecha_vigencia, fecha de vigencia de operacion del aeropuerto, con el fin de tomar los aeropuertos con vigencia menor a 2014
fecha_construccion, fecha en que se construyo el aeropuerto

Dimension Aeropuerto, con las columnas:
id_aeropuerto, llave primaria de la tabla, se añade artificialmente, es un incremental
aeropuerto, nombre del aerodromo
nombre_aeropuerto, nombre segun la iata del aeropuerto
categoria_aeropuerto, tipo de aeropuerto que clasifica su operacion
clase, clase de aeropuerto
tipo, tipo de aeropuerto
municipio, municipio donde se ubica el aeropuerto
departamento, departamento donde se ubica el aeropuerto
latitud, coordenadas del aeropuerto
longitud, coordenadas del aeropuerto

Tabla de hechos, en esta tabla se construyó con el fin de dejar evidenciados los eventos de interes para el análisis que se presenta en el aeropuerto
registro_vuelo, llave primaria de la tabla, se añade artificialmente, es un incremental
num_vuelos, cantidad de vuelos en un trayecto
num_sillas, cantidad de sillas disponibles en el vuelo
cantidad_carga ofrecida, capacidad de carga de la aeronave para el vuelo,
num_pasajeros, numero de pasajeros por vuelos,
carga_abordo, carga en el avion
porc_vuelos, porcentaje de vuelos, se determina del total de vuelo con respecto al vuelo en cuestion
porc_carga_vuelos, es el porcentaje de la carga total ofrecida con respecto a la utilizada
porc_ocupacion_pasajeros: porcentaje total de pasajeros con respecto a las sillas disponibles
id_aeropuerto, llave primaria de la tabla, se añade artificialmente, es un incremental
id_vuelos, llave primaria de la tabla, se añade artificialmente, es un incremental
id_fecha, llave primaria de la tabla, se añade artificialmente, es un incremental
num_vuelos_origen, nuemor de vuelos en el ultimo año en el aeropuerto
longitud_pista, longitud de la pista del aeropuerto
ancho_pista, ancho de la pista del aeropuerto

Para esta oportunidad, se considera que la dimension del tiempo, aeropuerto y vuelos son suficientes aristas para contrastar los eventos que se presentan entre los tres y tener conclusiones claras suficientes para la respuesta de las diferentes preguntas

# Scripts de creación de las tablas que representan el modelo propuesto

Creacion de las tablas:

`CREATE TABLE Fecha(
mes DATE,
id_fecha INT NOT NULL,
anho DATE,
fecha DATE,
fecha_vigencia DATE,
fecha_construccion DATE,
PRIMARY KEY (id_fecha)
);

CREATE TABLE Aeropuerto(
aeropuerto VARCHAR(255),
id_aeropuerto INT NOT NULL,
nombre_aeropuerto VARCHAR(255),
categoria_aeropuerto VARCHAR(255),
clase VARCHAR(255),
tipo VARCHAR(255),
municipio VARCHAR(255),
departamento VARCHAR(255),
latitud Decimal(8,6),
longitud Decimal(9,6),
PRIMARY KEY(id_aeropuerto)
)

CREATE TABLE Vuelo (
origen VARCHAR(255),
destino VARCHAR(255),
tipo_avion VARCHAR(255),
tipo_vuelo VARCHAR(255),
empresa_operadora VARCHAR(255),
id_vuelos INT NOT NULL,
PRIMARY KEY(id_vuelos)
)


CREATE TABLE RegistroDeVuelos (
id_fecha INT,
id_aeropuerto INT,
registro_vuelo INT NOT NULL,
id_vuelos INT,
num_vuelos FLOAT,
longitud_pista FLOAT,
ancho_pista FLOAT,
num_vuelos_origen FLOAT,
num_sillas FLOAT,
cantidad_carga_ofrecida FLOAT,
num_pasajeros FLOAT,
carga_abordo FLOAT,
porc_vuelos FLOAT,
porc_carga_vuelos FLOAT,
porc_ocupacion_pasajeros FLOAT,
PRIMARY KEY (registro_vuelo),
FOREIGN KEY (id_fecha) REFERENCES Fecha(id_fecha),
FOREIGN KEY (id_aeropuerto) REFERENCES Aeropuerto(id_aeropuerto),
FOREIGN KEY (id_vuelos) REFERENCES Vuelo(id_vuelos),
)`
Script para alimentar las tablas

`bulk INSERT RegistroDeVuelos
    FROM 'C:\Users\estudiante\Downloads\RegistroDeVuelos.csv'
    WITH
    (
    FORMAT = 'CSV', 
	DATAFILETYPE = 'char',
    FIELDQUOTE = '"',
    FIRSTROW = 2,
    FIELDTERMINATOR = ',',  --CSV field delimiter
    ROWTERMINATOR = '\n',   --Use to shift the control to next row
    TABLOCK
    )`

# Scripts para la población de las tablas creadas con datos de prueba

`# Importando los datos para trabajar con ellos, esto debido a la imposibilidad de conectarme a sql Server
vuelos_e2 = spark.read.load(PATH+"vuelosEtapa2.csv",format="csv", sep=",", inferSchema="true", header="true")
acinfra = spark.read.load(PATH+"aeropuertos_cambios_infraestructura.csv",format="csv", sep=",", inferSchema="true", header="true")
matriz_dis = spark.read.load(PATH+"Matriz de distancias entre aeropuertos y centros poblados de Colombia1.csv",format="csv", sep=",", inferSchema="true", header="true")
cobertura_aerea = spark.read.load(PATH+"Cobertura Aerea de Centros poblados por categoria de AereopuertoConCodigoCentroPoblado.csv",format="csv", sep=",", inferSchema="true", header="true")

# Se convierte en tipo float para hacer operaciones ya que no funciona con tipo decimal
vuelos_e2 = vuelos_e2.withColumn("sillas",vuelos_e2["sillas"].cast(FloatType()))
vuelos_e2 = vuelos_e2.withColumn("carga_ofrecida",vuelos_e2["carga_ofrecida"].cast(FloatType()))
vuelos_e2 = vuelos_e2.withColumn("pasajeros",vuelos_e2["pasajeros"].cast(FloatType()))
vuelos_e2 = vuelos_e2.withColumn("carga_bordo",vuelos_e2["carga_bordo"].cast(FloatType()))

# Se convierte en tipo float para hacer operaciones ya que no funciona con tipo decimal
acinfra = acinfra.withColumn("longitud_pista",acinfra["longitud_pista"].cast(FloatType()))
acinfra = acinfra.withColumn("ancho_pista",acinfra["ancho_pista"].cast(FloatType()))
acinfra = acinfra.withColumn("longitud_pista",acinfra["longitud_pista"].cast(FloatType()))
acinfra = acinfra.withColumn("elevacion",acinfra["elevacion"].cast(FloatType()))
acinfra = acinfra.withColumn("numero_vuelos_origen",acinfra["numero_vuelos_origen"].cast(FloatType()))

#Filas de columnas para visualizar
l_cobertura_aerea=['Distancia(Km)', 'D_Aerodromo', 'D_Regional', 'D_Internacional']
l_vuelos_e2=['vuelos', 'sillas', 'carga_ofrecida', 'pasajeros','carga_bordo']
l_acinfra=['longitud_pista', 'ancho_pista', 'longitud_pista', 'elevacion', 'numero_vuelos_origen']

list_vuelos=[]
for i in range(len(vuelos_e2)):
    list_vuelos.append((vuelos_e2['vuelos'][i]/vuelos_e2['vuelos'].sum())*100)

capacidad_carga=[]
for i in range(len((vuelos_e2))):
    if vuelos_e2['carga_ofrecida'][i]>0:
        capacidad_carga.append((float(vuelos_e2['carga_bordo'][i])/float(vuelos_e2['carga_ofrecida'][i]))*100)
    else:
        capacidad_carga.append(0)
vuelos_e2['porc_carga_bordo']=capacidad_carga

capacidad_ocupacio=[]
for i in range(len((vuelos_e2))):
    if vuelos_e2['sillas'][i]>0:
        capacidad_ocupacio.append((float(vuelos_e2['pasajeros'][i])/float(vuelos_e2['sillas'][i]))*100)
    else:
        capacidad_ocupacio.append(0)
vuelos_e2['porc_ocupacion_pasajeros']=capacidad_ocupacio

#creacion de columna id
cont=0
lista=[]
for i in range(len(acinfra)):
    cont+=1
    lista.append(cont)
acinfra['id_aeropuerto']=lista

#creacion de columna id
cont=0
lista=[]
for i in range(len(vuelos_e2)):
    cont+=1
    lista.append(cont)
vuelos_e2['id_vuelos']=lista

# Eliminacion de columnas de la tabla de hechos
RegistroDeVuelos=RegistroDeVuelos.drop(['ano', 'mes', 'origen', 'destino', 'tipo_equipo', 'tipo_vuelo',
       'trafico', 'empresa','fecha','sigla',
       'iata', 'nombre', 'municipio', 'departamento', 'categoria', 'latitud',
       'longitud', 'propietario', 'explotador','pbmo', 'elevacion', 'resolucion', 'fecha_construccion',
       'fecha_vigencia', 'clase', 'tipo','gcd_departamento', 'gcd_municipio', 'Ano'], axis=1)

# Agregar de columnas de la tabla de hechos
RegistroDeVuelos['D_Regional']=cobertura_aerea['D_Regional']
RegistroDeVuelos['distancia']=cobertura_aerea['distancia']
RegistroDeVuelos['D_Aerodromo']=cobertura_aerea['D_Aerodromo']
RegistroDeVuelos['D_Nacional']=cobertura_aerea['D_Nacional']
RegistroDeVuelos['D_Internacional']=cobertura_aerea['D_Internacional']
RegistroDeVuelos['id_cobertura']=cobertura_aerea['Codigo_Centro_Poblado']

# Visualizacion de valores nulos
null_exploration(RegistroDeVuelos)

# Exportar tablas para posterior creacion de dimensiones
vuelos_e2.to_csv(PATH+'vuelos_e2f.csv')
acinfra.to_csv(PATH+'aeropuertos_c_infra.csv')
cobertura_aerea.to_csv(PATH+'cobertura_aerea.csv')
matriz_dis.toPandas().to_csv(PATH+'matriz_distancia.csv')
RegistroDeVuelos.to_csv(PATH+'RegistroDeVuelos.csv')
`
