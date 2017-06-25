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

### Requisitos

Para utilizar DjangoRest, necesitamos tener algunas requisitos instalados, los cuales son:

* **Librerias:** debemos tener instaladas las librerias de python (python-setuptools y python-dev). Se los puede instalar con los siguientes comandos:
* sudo apt-get install python-setuptools
* sudo apt-get install python-dev

### Entornos Virtuales
Un entorno virtual de Python es un espacio completamente independiente de otros entornos virtuales y de los paquetes instalados globalmente en el sistema. Este nos servira para instalar la version 1.8 de Django. Se lo puede instalar y crear de la siguiente forma:

* **Instalar:** sudo apt-get install virtualenv python-virtualenv
* **Crear un entorno:** virtualenv nombre_entorno
* **Activar el entorno:** Primero debemos ubicarnos en la direccion en donde se encuentra el entorno virtual creado y en la consola digitamos: virtualenv nombre_entorno
* **Cerrar un entorno:** deactivate

Para instalar librerias o paquetes dentro de nuestro entorno virtual lo hacemos median "PIP" el cual es un administrador de paquetes de Python.

* **Instalar paquete:**pip install nombre_paquete

Como haremos uso de la base de datos postgres, instalamos la libreria "pyscopg2" que es indispensable para poder crear la conexion con nuestra base de datos. Su instalacion seria de la siguiente manera:

* **Agregamos la libreria al sistema:** `sudo apt-get build-dep python-psycopg2`
* **Instalamos psycopg2:** pip install psycopg2

PAra instalar todos los requerimientos aparte de los ya mencionados se puede acceder al siguiente link, el cual nos permitira descargar un archivo .txt que contiene la lista de librerias faltantes. [Link](https://www.dropbox.com/s/s7urbcunto8nsdp/requirements.txt?dl=0). A este se lo puede instalar con el siguiente comando:

* **Instalar requirements.txt:** `pip install -r requeriments.txt`

Ahora ya tenemos todos los requisitos necesarios para realizar la aplicacion.

### DJANGO-REST

Para crear nuestra Api Rest con django, primero debemos crear un proyecto, lo hacemos de la siguiente manera:
* `mkdir Proyecto-ac`
* `cd Proyecto-ac`
* `django-admin startproject nombre_proyecto`
* `cd nombre_proyecto`

Despues cambiamos los archivos urls y el settings con nuestros valores, y procedemos a crear una aplicacion para el proyecto que contendra las Apis.

* `python manage.py startapp escuela`

En la aplicacion debemos configurar algunos archivos para que corra con nuestros datos y por ultimo le actualizamos y corremos la aplicacion con los siguientes comandos:

* `python manage.py makemigrations escuela`
* `python manage.py migrate`
* `python manage.py createsuperuser`
* `python manage.py runserver`

----------
```xml
   xmlns:dct="http://purl.org/dc/terms/"
   xmlns:rdf="http://www.w3.org/1999/02/22-rdf-syntax-ns#"
   xmlns:owl="http://www.w3.org/2002/07/owl#"
   xmlns:dbo="http://dbpedia.org/ontology/"
   xmlns:skos="http://www.w3.org/2004/02/skos/core#"
   xmlns:dbr="http://dbpedia.org/resource/"
   xmlns:dbp="http://dbpedia.org/property/"
```
```xml
xmlns:onto="http://www.floraecuador.com/ontology/">
```

Prefijo utilizado para
```xml
xmlns:dwo="http://www.bbc.co.uk/ontologies/wo/"
```

Prefijo 
```xml
xmlns:data="http://www.floraecuador.com/resource/"
```

* `xmlns:dct="http://purl.org/dc/terms/"`
* `xmlns:rdf="http://www.w3.org/1999/02/22-rdf-syntax-ns#"`
* `xmlns:owl="http://www.w3.org/2002/07/owl#"`
* `xmlns:dbo="http://dbpedia.org/ontology/"`
* `xmlns:skos="http://www.w3.org/2004/02/skos/core#"`
* `xmlns:dbr="http://dbpedia.org/resource/"`
* `xmlns:dbp="http://dbpedia.org/property/"`

* `xmlns:onto="http://www.floraecuador.com/ontology/">`

* `xmlns:dwo="http://www.bbc.co.uk/ontologies/wo/"`

* `xmlns:data="http://www.floraecuador.com/resource/"`
a
ab
abc
```xml
<onto:Plant rdf:about="http://www.floraecuador.com/resource/137_Acacia_macracantha">
   <p> CODIGO </p>
</onto:Plant>
```
a
```xml
<dbo:minimumElevation>0</dbo:minimumElevation>
```
a
```xml
<dbp:details>La madera se emplea para fabricar carbon.</dbp:details>
```
a

```xml
<onto:produce>
  <onto:Producto rdf:about="http://www.floraecuador.com/resource/brea">
    <dct:title>brea</dct:title>
  </onto:Producto>
</onto:produce>`
```
a
```xml
<onto:used>
  <onto:Part_of_Plant rdf:about="http://www.floraecuador.com/resource/Tallo">
    <dct:title>Tallo</dct:title>
  </onto:Part_of_Plant>
</onto:used>
```
a
```xml
<dwo:scientific_name>Algarrobo</dwo:scientific_name>
```
a
```xml
<dbo:maximumElevation>2000</dbo:maximumElevation>
```
a
```xml
<onto:origin>local </onto:origin>
```
a
```xml
<onto:province>
  <onto:Province rdf:about="http://www.floraecuador.com/resource/Esmeraldas">
    <owl:sameAs rdf:resource="http://dbpedia.org/resource/Esmeraldas_Province"/>
    <onto:region>
      <onto:Region rdf:about="http://www.floraecuador.com/resource/RegionCosta">
        <dct:title>Costa</dct:title>
      </onto:Region>
    </onto:region>
    <dct:title>Esmeraldas</dct:title>
  </onto:Province>
</onto:province>
```
a
```xml
<onto:family>
  <dwo:Family rdf:about="http://www.floraecuador.com/resource/F_Fabaceae">
    <dct:title>Fabaceae</dct:title>
  </dwo:Family>
</onto:family>
```
a
```xml
<dct:subject>
  <skos:Concept rdf:about="http://www.floraecuador.com/resource/Combustibles">
    <skos:definition>Plantas usadas como sustitutos de petróleo</skos:definition>
    <skos:prefLabel>Combustibles</skos:prefLabel>
  </skos:Concept>
</dct:subject>
```
a
```xml
<onto:commercialization>Combustibles</onto:commercialization>
```
a
```xml
<onto:protected_area>
  <onto:Protected_area rdf:about="http://www.floraecuador.com/resource/ParamoCajas">
    <dct:title>Paramo del Cajas</dct:title>
  </onto:Protected_area>
</onto:protected_area>
```
a
```xml
```
a
```xml
```