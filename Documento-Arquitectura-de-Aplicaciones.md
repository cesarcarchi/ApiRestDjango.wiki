Bienvenido a mi Proyecto "ApiRestDjango" wiki!

# API REST CON DJANGO Y ANGULAR

## Introducción

El presente informe tiene como finalidad dar a conocer el proceso de desarrollo del proyecto denominado ApiRest con DJango y Angular, utilizando una base de datos postgres con las diferentes especies de Plantas en el Ecuador.

El proceso de inicio comenzó con la captura de información, seguidamente se desarrolló la base de datos, una vez con la base de datos lista, se procedio a diseñar el proyecto en Django, el cual creara el ApiRest que sera consumida desde una pagina web que ha sido diseñada utilizando el framework AngularJS.

LA pagina web ofrece una interfaz sencilla con el usuario final y realiza un CRUD de las plantas del Ecuador utilizando el Api Rest.

## Objetivo

Los objetivos de este proyecto son:

* Aplicar los conocimientos adquiridos en clase de la creacion de Apis y el consumo de las mismas.
* Fomentar el uso de Django para la creacion de APIs Rest con DjangoRest.
* Utilizar un framework, de preferencia angular, para el consumo de Apis diseñadas en Django.

## Marco Teórico
### Herramientas a utilizar
* **PostgreSQL:** Esta herramienta es utilizada para el almacenamiento de los datos de nuestra aplicación, es un sistema de administración de base de datos objeto – relación. 
* **Sublime Text:** Es un editor de texto y editor de código fuente, utilizado para la realización de desarrollo web.
* **MySQL Workbench:** Es un software diseñado para crear modelados de Base de Datos, Entidad-Relación.
* **Git:** Es un software de control de versiones diseñado, utilizado para guardar la información requerida para este proyecto.

## Tecnologias a Aplicar
### Lenguaje de Programación Python
**Python** es un lenguaje de código abierto, interpretado, interactivo y orientado a objetos que ofrece una gran cantidad de estructuras de datos de alto nivel por medio de un tipado dinámico. Actualmente es administrado por la Fundación de Software de Python.
### Framework DJANGO
**DJANGO** es un framework para aplicaciones web open source que está escrito en Python. Es un WEB framework, es decir, es un espacio de trabajo que nos brinda un conjunto de componentes que te ayudan a desarrollar sitios web más fácil y rápidamente. Este framework se basa en el diseño MTV (Modelo Plantilla Vista), siendo el modelo donde se asegura la persistencia de los datos, la plantilla que es una página html5 con ciertas etiquetas de Django, y la vista que es donde se establece la lógica del negocio.

### Framework AngularJS
**ANGULARJS**  es un framework MVC de código abierto desarrollado por Google y escrito en Javascript, que trabaja del lado del cliente (client-side) y nos permite hacer más dinámica nuestra aplicación web, trabajando de la mano con otras tecnologías como HTML y CSS, así como librerías de terceros.s

### API GOOGLE MAPS
**Google Maps** esta diseñado por HTML, CSS y JavaScript. Los mapas que se muestran son imágenes que se cargan en el fondo a través de consultas ejecutadas por la tecnología de AJAX, y se insertan en un en la página HTML. Mientras navegas en el mapa, el API envía información acerca de las nuevas coordenadas y los niveles de “zoom” del mapa a través de AJAX y esto retorna las imágenes.
### API GOOGLE CHARTS
El **API Google Charts** nos permite crear gráficos interactivos, como parte de Google Documentos, hojas de cálculo de y páginas web. Google Charts ofrece una forma perfecta para visualizar los datos en un sitio web. De los gráficos de líneas simples a los mapas de árboles jerárquicos complejos, la galería gráfica ofrece un gran número de tipos de gráficos y listas para su uso.
### HTML5
**HTML5** es la última versión de HTML. El término representa dos conceptos diferentes: Se trata de una nueva versión de HTML, con nuevos elementos, atributos y comportamientos. Contiene un conjunto más amplio de tecnologías que permite a los sitios Web y a las aplicaciones ser más diversas y de gran alcance.
### BOOTSTRAP
**Bootstrap**, es un framework originalmente creado por Twitter, que permite crear interfaces web con CSS y JavaScript, cuya particularidad es la de adaptar la interfaz del sitio web al tamaño del dispositivo en que se visualice.
***

## Metodología
### Recolección de Información
La información ya ha sido previamente almacenada en una base de datos postgres.

A continuación se describe cada entidad de la base de datos con sus respectivos atributos:

* **Plantas:** almacena información referente a cada planta, como por ejemplo: nombre común, nombre vernáculo, detalles,origen, comercialización.
* **Parte Usada:** almacena la información de la parte utilizada de las plantas.
* **Elevación:** almacena todas las elevaciones en las que pueden crecer las plantas.
* **Productos:** almacena los productos que pueden ser creados a partir de las plantas.

