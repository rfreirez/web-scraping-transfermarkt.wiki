# Práctica 1 - Web Scraping

## Descripción

Este proyecto se implementó como parte de la tarea Práctica 1: Web scraping correspondiente a la asignatura Tipología y Ciclo de Vida de los Datos. La práctica consiste aplicar esta técnica para poder obtener datos de mercado y rendimiento de futbolistas que conforman las nóminas de los 20 clubes más costosos de todo el mundo de la presente temporada.

## Instalación
    * pip install requests
    * pip install beautifulsoup4
    * pip install selenium

## Créditos
* Manuel García Guillén
* Renán Freire Zurita

## Ficheros

* **estadistica_jugadores.py:** este es un script python, donde se ha codificado todo el flujo de navegación entre las paginas hasta llegar a obtener los datos del jugador con las librerías Beautifulsoap y requests. El flujo consiste en:
	- La primera página (A) de scraping presenta un ranking de los clubess más valiosos del mundo.
	- La segunda página (B) presenta un listado de la nómina del equipo seleccionado en la página A.
	- La tercera página (C) presenta los datos informativos del jugador seleccionado en la página B.
	- La cuarta página (D) presenta un listado de datos de rendimiento del jugador. El proceso de scraping se lo realiza en el siguiente script.
* **rendimiento_jugadores.py:** este script python permite realizar el scraping mediante la librería Selenium para extraer los datos de rendimiento de los jugadores filtrado por todas las temporadas y todas las competencias. La clase implementada en este script es instanciada en el archivo estadistica_jugadores.py
* **driver/chromedriver:** Driver utilizado por Selenium para captar todos los comandos o acciones ejecutadas sobre el navegador.
* **dataset/estadisticas-futbolistas:** Conjunto de datos relevantes de jugadores de fútbol extraídos de la página web transfermarkt.
* **M2.851_20202_Practica1_Manuel_Renan-V0.2:** Documento descriptivo acerca del proyecto implementado.