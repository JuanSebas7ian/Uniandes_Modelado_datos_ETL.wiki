https://app.powerbi.com/view?r=eyJrIjoiODk5ZDZjOGItYWYwMC00MDNlLWI2MDMtZjcyZTllODk2MzJkIiwidCI6ImZhYmQwNDdjLWZmNDgtNDkyYS04YmJiLThmOThiOWZiOWNjYSIsImMiOjR9

[Tablero de control Aeropuertos](https://app.powerbi.com/view?r=eyJrIjoiODk5ZDZjOGItYWYwMC00MDNlLWI2MDMtZjcyZTllODk2MzJkIiwidCI6ImZhYmQwNDdjLWZmNDgtNDkyYS04YmJiLThmOThiOWZiOWNjYSIsImMiOjR9)

El proceso seguido para la realizacion del informe fue el siguiente:

1. Desde Jupyter notebook, cargue los archivos:
                  *  Aeropuertos.csv
                  *  Vuelos.csv
                  *  Matriz de distancias entre aeropuertos y centros poblados de Colombia1.csv
                  *  Cobertura de Aerea de Centros Poblados por Categoria de Aeropuerto1.csv

2. Realice un perfilamiento y limpieza de datos y exporte los archivos:
                  *  airports_perfilado.csv
                  *  flights_perfilado.csv
                  *  Cobertura de Aerea de Centros Poblados por Categoria de Aeropuerto1.csv

4. Estructura del tablero de control
    > Tablero 1: CARGA-PASAJEROS, en el que se cuentran las visualizaciones y relacion entre los KPI de cantidad pasajeros y de carga en los vuelos
    > Tablero 2: COBERTURA, Visualizar el porcentaje de cobertura Internacional, por rango de fechas, nacional o regional por departamentos de Colombia
    > Tablero 3: INFRAESTRUCTURA, Visualizar la relación entre las características de infraestructura de cada aeropuerto y el número de vuelos

5. A continuacion se indican y se explican los KPI seleccionados 
   > En el Tablero 1, 
      * cuenta con dos stacked area chart, donde se podra visualizar la relacion entre, pasajeros, sillas y puestos desaprovechados, en el 
     intervalo entre 2010 y 2013. 
     * Dos graficos de barras donde se visualizan l arelacion entre la cantidad de pasajeros que salen y la cantidad de pasajeros que ingresa.
     * Dos Waterfall chart donde se puede visualizar la cantidad de carga en el tiempo y la cantidad de pasajeros en el tiempo
   > En el Tablero 2,
     *  Una tabla donde se visualiza la cantidad de vuelos por tipo y departamento, donde en la cantidad de vuelos se visualiza un KPI que cumple con los 
        siguiente 
                  1. Si el valor está por encima del promedio, asignarle un color verde.
                  2. Si el valor es el promedio, asignarle un color naranja.
                  3. Si el valor está por debajo del promedio, asignarle un color rojo.
     *  Un Dount Chart, donde se visualizan los porcentahes por tipo de vuelo (Internacional, regional, Nacional)
     *  Una Waterfall chart donde se puede visualizar la cantidad de vuelos en el tiempo, con el fin de analizar la cobertura
     *  Un Scatter Chart para visualizar los vuelos por mes
   > En el Tablero 3,
     *  Un Scatter Chart donde se visualiza la cantidad de vuelos 
     *  Un grafico de barras donde se visualiza la einfraestructura por aeropuerto
     *  Una tabla con diferentes KPI, en vuelo para visualizar el aeropuerto con el percentil superior de vuelos, intermedio y bajo; barras en las 
        columnas ancho de pista y longitud de pista para apreciar mejor la informacion 
                   