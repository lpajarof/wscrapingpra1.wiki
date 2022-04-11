# Web Scraping CORABASTOS

El presente repositorio contiene código fuente en Python para el desarrollo de web scraping a la página de la Central de Abastos de Colombia CORABASTOS, con el objetivo de generar un conjunto de datos para realizar análisis del compartimiento de determinados alimentos.

***
## Descripción

La Corporación de Abastos de Bogotá S.A.- CORABASTOS, es una Sociedad del orden nacional, de economía mixta vinculada al Ministerio de Agricultura y Desarrollo Rural, la Gobernación de Cundinamarca y la Alcaldía de Bogotá - Colombia.  Esta sociedad es la encargada de organizar el sistema de mercadeo de alimentos, centralizar y racionalizar su distribución.  Su función principal es la de establecer los precios de los productos agroalimentarios reportándolos en un boletín diario a través de los diferentes medios de comunicación, los cuales orientan de manera adecuada las operaciones comerciales.
El sitio web [https://www.corabastos.com.co/](https://www.corabastos.com.co/) de CORABASTOS presenta toda la información de la empresa, directorio de restaurantes, directorio comercial, entre otra información.  Adicionalmente permite la realización de pagos en línea, recepción de peticiones, quejas, reclamos o sugerencias (PQRS).
Dentro de la información de interés CORABASTOS presenta el histórico de precios de los principales alimentos .  Los precios publicados son tomados como referencia por los distintos distribuidores y comercializadores de alimentos en el país.

La central de abastos CORABASTOS es la principal fuente de referencia de precios de alimentos en Colombia por lo anterior es el sitio elegido para realizar web scraping sobre los datos históricos de precios.

## Conjunto de datos obtenidos

El conjunto de datos obtenidos consiste la lista de precios de productos reportados por la central de abastos CORABASTOS.  Cada registro está compuesto por la fecha de consulta, el nombre del producto, la presentación y los precios en cada categoría en la cual se clasifican.  Las categorías son Extra, Primera y Corriente, cada una representa el nivel de calidad del producto siendo Extra la de mejora calidad y Corriente la de menos calidad.

El conjunto de datos obtenidos del sitio web de CORABASTOS en la sección [https://precios.precioscorabastos.com.co/#/](https://precios.precioscorabastos.com.co/#/) está constituido por los siguientes campos:
**Fecha**: día al cual corresponde el precio del producto
**Código**: Código único del producto
**Producto**: Nombre del producto
**Presentación**: La presentación del producto a la cual corresponde el precio, esta pude ser:  Atado, Bolsa, Bulto, Caja, Caja de madera, Canastilla, Docena, Kilo, Unidad
**Cantidad**: La cantidad del producto sobre la cual se presenta el precio del producto.
**Unidad**: La unidad de medida del producto.
**Extra**: Precio del producto en categoría extra
**Primera**: Precio del producto en categoría de primera
**Corriente**: Precio del producto en categoría corriente
Los datos obtenidos corresponden al intervalo de fechas comprendidas entre enero de 2016 y diciembre de 2021 y consta de 1694 registros.

**DOI Dataset**

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.6433329.svg)](https://doi.org/10.5281/zenodo.6433329)

## Representación gráfica

A continuación, se presenta una descripción grafica del proyecto y el conjunto de datos que se obtuvo.
![Esquema del proyecto](https://github.com/lpajarof/wscrapingpra1/blob/main/Esquema.jpg)
## Descripción de código fuente

El código Python está compuesto por la clase **Wspra1** la cual contiene los métodos para la realización del proceso de web scraping y la generación del conjunto de datos "precios.csv". Se han utilizado las librerías Selenium, Beautifulsoap para el proceso de generación de datos y exploración de documento HTML a partir del cual se genera un Dataframe con los datos de alimentos y precios

* main.py: Inicio del script
* wspra1.py: Clase principal con los métodos para la generación del conjunto de datos
* chromedriver.exe: Driver navegador Chrome usado por la funciones de Selenium en la generación de los datos
* precios.csv: Conjunto de datos generados

## Autores
* Leandro Pájaro Fuentes
* Edilson Vicente