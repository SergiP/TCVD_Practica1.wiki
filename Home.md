Este repositorio ha sido creado para la realización de la Práctica 1 de la asignatura "Tipología y ciclo de vida de los datos" del Master Data Science de la UOC.

Los participantes en este proyecto han sido:

* Sergio Postigo Collado
* Endika Momoitio Tomé

El proyecto se trata de una aplicación desarrollada en Python para hacer Web Scrapping en la web del BOE (Boletín Oficial del Estado) de forma que se obtengan todas las novedades publicadas en este mismo.

* Mediante web scrapping se realiza:
* Obtención de todo el contenido de la web a scrapear mediante la librería "requests"
* Tratamiento del contenido y búsqueda de la información necesaria con la librería "BeautifulSoup".
* Para hacerlo más dinámico la web viene dentro de un archivo de configuración y se lee mediante la librería "configparser".
* La exportación de los datos se hace mediante la librería "csv" en codificación UTF-8 y con separador pipe "|".
