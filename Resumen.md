Este repositorio ha sido creado para la realización de la Práctica 1 de la asignatura "Tipología y ciclo de vida de los datos" del Master Data Science de la UOC.

Los participantes en este proyecto han sido:

* Endika Momoitio Tomé
* Sergio Postigo Collado

Los ficheros de los que se compone el proyecto son:

**config.properties** - Archivo de configuración donde aparece la URL a la que se realizará scraping

**main.py** -  Archivo principal de la aplicación. Carga el archivo de configuración e invoca a la clase donde se realizará el scraping pasando la url de configuración.

**configuration.py** - Archivo para leer los campos del archivo config.properties

**boe.py** - Archivo con la clase Boe para encapsular el objeto "BOE" y Scraping para realizar el scraping del día actual y exportar los datos a un CSV con nombre "boe_fechaExtracción.csv" (donde fecha extracción es la fecha del día actual en formato "YYYYMMDD".
