### Indicadores del proyecto

Miembro del equipo  | Horas | Commits | LoC | Test | Issues | Incremento |
------------- | ------------- | ------------- | ------------- | ------------- | ------------- |  ------------- | 
[Gámez Larrad, Jesús](https://github.com/jesgamlar) | 60 | 58 | 204 | 6 | 12 | Autentincación por github
[Grande Romero, José Antonio](https://github.com/josgrarom) | 60 | 40 | 237 | 6 | 10 | Autenticación por google
[Martín Avecilla, Mariano](https://github.com/marmarave) | 60 | 48 | 181 | 6 | 8 | Censo de votoación
[Rodríguez Gómez, Pablo](https://github.com/pakote13rg) | 60 | 12 | 153 | 6 | 7 | Autenticación por microsoft
**TOTAL** | 240  | 158 | 775 | 24 | 37 |

La tabla contiene la información de cada miembro del proyecto y el total de la siguiente forma: 
  * Commits: solo contar los commits hechos por miembros del equipo, no lo commits previos
  * LoC (líneas de código): solo contar las líneas producidas por el equipo y no las que ya existían o las que se producen al incluir código de terceros
  * Test: solo contar los test realizados por el equipo nuevos
  * Issues: solo contar las issues gestionadas dentro del proyecto y que hayan sido gestionadas por el equipo
  * Incremento: principal incremento funcional del que se ha hecho cargo el miembro del proyecto

### Integración con otros equipos
Equipos con los que se ha integrado y los motivos por lo que lo ha hecho y lugar en el que se ha dado la integración: 
* [Nombre-del-equipo](https://github.com/nombredeusuariodegithub): breve descripción de la integración 
* [Nombre-del-equipo](https://github.com/nombredeusuariodegithub): breve descripción de la integración 
* [Nombre-del-equipo](https://github.com/nombredeusuariodegithub): breve descripción de la integración 

## Resumen ejecutivo
Nuestro trabajo como equipo ha consistido en mejorar el sistema de Decide proporcionado por la asignatura a través de incrementos funcionales en los módulos de autenticación y censo. 

En primer lugar, describiremos superficialmente el proyecto base del que partimos. Decide es una plataforma de votos en la cual  determinados usuarios pueden acceder a diferentes votaciones siempre que se encuentren registrados en el censo correspondiente. Además de esto, cuenta con un administrador que es el usuario capaz de gestionar todo lo mencionado con anterioridad.

A continuación, vamos a proceder a describir nuestros incrementos funcionales, empezaremos por la parte de autenticación:

-Autenticación mediante Github: Los usuarios tendrán la posibilidad de hacer login mediante su cuenta de Github, sin necesidad de estar registrados en el sistema.

-Autenticación a través de Microsoft. Los usuarios podrán acceder al login mediante su cuenta de Microsoft, sin necesidad de estar registrados en el sistema.

-Autenticación a través de Google: Los usuarios dispondrán de un acceso al sistema mediante su cuenta de Google, sin necesidad de estar registrados en el sistema.

Por otra parte, vamos a proceder a describir nuestro otro incremento funcional relacionado con el módulo de censo:

-Exportación. Permite exportar un censo generando un archivo en diferentes formatos como csv, xls, json, etc.

-Importación. Permite importar un determinado censo siempre que siga un formato correcto. Acepta también diferentes tipos de archivo como la exportación.

Nuestro objetivo con estos incrementos es crear un plataforma más robusta y que ofrezca más servicio a los usuarios para proporcionarles facilidades y accesibilidad a los usuarios del sistema. Con esto hemos conseguido una aplicación más llamativa y más funcional a la vista de los usuarios actuales y nuevos usuarios.

Además de la implementación, nuestro equipo se ha encargado de realizar las pruebas de cada incremento. Las pruebas han sido de los siguientes tipos: unitarias, de modelo, de carga y de vistas. Para la implementación de vistas hemos usado Selenium, para poder simular el comportamiento del usuario en la interfaz gráfica.

Asimismo, hemos usado otras herramientas que se detallarán más adelante, para la integración continua con los otros equipos hemos usado Github Actions y el análisis de la calidad del código(Codacy). Hemos automatizado esta herramienta para analizar automáticamente cada push hecho a nuestro repositorio, sea la rama que sea. Gracias a esto hemos podido saber en todo momento cuando podíamos hacer un merge con master y cuando no. Los merge los realizamos a través de pull request revisadas por otro miembro del equipo. Se ha usado GitHub para la gestión del código fuente, herramientas de la misma para la creación de Issues que se explicará más detalladamente. Para trabajar cada uno en local, cada integrante creó una rama con un nombre descriptivo respecto al usuario y módulo en el que estaba trabajando. Los cambios se subían a esta rama y se mergeaban con master posteriormente tras haber resuelto conflictos, pasado las builds de Github actions con las versiones de python 3.5 y 3.8 y haber superado el análisis de Codacy y que otro compañero  asignado como revisor revisase los cambios y funcionalidades nuevas aportadas.

Finalmente, como estrategia de despliegue hemos usado docker y heroku en la integración con todos los grupos.
Para docker hemos usado docker-compose y para heroku lo hemos enlazado con una rama predeterminada. Para el despliegue en local hemos usado python.

En relación a los que nos hemos integrado, ellos detallarán sus incrementos en sus respectivos documentos, pero todos ellos tienen que ver con sus módulos elegidos y persiguiendo mejorar la aplicación de Decide para mejorar la experiencia de los usuarios.


### Descripción del sistema
En este apartado se explicará el sistema desarrollado desde un punto de vista funcional y arquitectónico. Se hará una descripción tanto funcional como técnica de sus componentes y su relación con el resto de subsistemas.

•	Autenticación por Google: Este componente ha sido diseñado para un usuario que posea una cuenta de Google y desee autenticarse en el sistema mediante esta sin la necesidad de tener registrado un usuario en la plataforma decide.
Para esto, hemos utilizado el protocolo OAuth2 de Google, observando su documentación. Para realizar el incremento se ha usado la dependencia django-allauth. Esta dependencia hace que la construcción de la URL de request sea casi automática. Para la correcta realización de este incremento, se ha tenido que incluir en la página HTML de Votings de Booth, un botón de login y otro de logout de Google. Además, hemos tenido que añadir en la ventana de administrador de la página, en social applications, el Client ID y el secret ID para cuando se haga la petición. Para esto, se ha hecho uso de la plataforma Google Cloud Platform, en la cual un miembro del equipo ha tenido que iniciar sesión y crear una nueva “apliación” dentro de esta para obtener así el Client y el secret ID. Dentro de Google Cloud Platform, se especifica una pantalla de consentimiento, así como la URL de origen y de callback.


•	Autenticación por Microsoft: Este componente ha sido diseñado para un usuario que posea una cuenta de Microsoft y desee autenticarse en el sistema mediante esta sin la necesidad de tener registrado un usuario en la plataforma decide.
Para esto, hemos utilizado el protocolo OAuth2 de Microsoft, observando su documentación. Para realizar el incremento se ha usado la dependencia django-allauth. Esta dependencia hace que la construcción de la URL de request sea casi automática. Para la correcta realización de este incremento, se ha tenido que incluir en la página HTML de Votings de Booth, un botón de login y otro de logout de Microsoft. Además, hemos tenido que añadir en la ventana de administrador de la página, en social applications, el Client ID y el secret ID para cuando se haga la petición. Para esto, se ha hecho uso del portal Microsoft Azure, en la cual un miembro del equipo ha tenido que iniciar sesión y crear una nueva “aplicación” dentro de esta para obtener así el Client y el secret ID. Dentro del Azure Active Directory de Microsoft Azure, se especifica la URL de origen y de callback.


•	Autenticación por Github: Este componente ha sido diseñado para un usuario que posea una cuenta de Microsoft y desee autenticarse en el sistema mediante esta sin la necesidad de tener registrado un usuario en la plataforma decide.
Para esto, hemos utilizado el protocolo OAuth2 de GitHub, observando su documentación. Para realizar el incremento se ha usado la dependencia django-allauth. Esta dependencia hace que la construcción de la URL de request sea casi automática. Para la correcta realización de este incremento, se ha tenido que incluir en la página HTML de Votings de Booth, un botón de login y otro de logout de GitHub. Además, hemos tenido que añadir en la ventana de administrador de la página, en social applications, el Client ID y el secret ID para cuando se haga la petición. Para esto, se ha hecho uso de la configuración de Github, en la cual un miembro del equipo ha tenido que entrar en la configuración de desarrollador y crear una nueva aplicación de OAuth dentro de esta para obtener así el Client y el secret ID. Dentro de la configuración de la aplicación , se especifica la URL de origen y de callback.


Exportación e importación de censos: Este componente se ha diseñado para un usuario que quiera acceder a los datos de censos creados y poder exportarlo como un documento en el formato que desee dentro de los que se le ofrece o por otro lado, importarlo si siguen un cierto formato de igual forma en el formato que considere dentro de las opciones que se le ofrece. El funcionamiento es el siguiente, se accede a un censo a través de administrador y se disponen de dos botones a la derecha de exportar e importar. Si accedemos a exportar, seleccionamos el formato y pulsamos el botón de exportar. Se procederá a una descarga con el formato indicado sobre el censo seleccionado en un principio. De la misma forma ocurre con la importación, se selecciona dentro del censo el botón de importación, se selecciona el formato que tiene el archivo que vamos a importar y se elige un archivo a través del explorador de archivos. Una vez la importación se ha realizado, se muestra un mensaje con la importación ha sido exitosa. Para el desarrollo se ha usado la librería import-export de django. Para su desarrollo ha sido necesario modificar el módulo de census.

Como se puede comprobar se ha hecho un ciclo funcional completo cumpliendo así con los estándares exigidos respecto a la funcionalidad de la aplicación.

A continuación, se enumeran explícitamente cuáles han sido los cambios que se han desarrollado para el proyecto:
1.	Autenticación por GitHub.
2.	Autenticación por Microsoft
3.	Autenticación por Google.
4.	Exportación e importación de censos.



# Visión global del proceso de desarrollo
En este apartado se dará una visión general del proceso que ha seguido enlazando con las herramientas que ha utilizado. 

Destacar también que el equipo estaba estructurado en tres subdivisiones distintas en la que cada uno se encargaba de un módulo diferente de la aplicación, siendo independientes entre ellos.

 Gestión de las comunicaciones

La comunicación entre los miembros del equipo se ha realizado generalmente por WhatsApp . Se disponía de dos grupos diferentes: uno en el cuál estaban los desarrolladores de cada módulo únicamente, y otro grupo general en el cuál estaban todos los integrantes que componían el equipo general. A través de estos grupos se comentaban los problemas, dificultades o cualquier otro tipo de incidencia o información relevante y se acordaron reuniones periódicas que se realizaban a través de la plataforma Discord. En estas reuniones cuando era de integración intentábamos que estuvieran todos los miembros pero al ser tantas personas era difícil llegar a un acuerdo, por lo que mientras estuviesen representantes de cada subgrupos se podía realizar las reuniones de integración. Cuando estas reuniones eran solo de los desarrolladores de cada subdivisión por norma general estábamos todos siempre presentes. A su vez cada subdivisión mantenía su propio grupo de WhatsApp con todos los integrantes para organización.

Con esta forma de gestión de la comunicación, hemos trabajado bastante bien y se ha mantenido una buena comunicación en todo momento ya que cualquier integrante podía comunicarse o bien con su equipo de desarrollo a través de un grupo o con los desarrolladores de otro módulo a través del otro grupo en función de para quien fuese relevante la información.

Es verdad que quizás WhatsApp es una herramienta poco profesional y no está enfocada a este tipo de trabajos. En un principio pensamos en usar Telegram que proporciona muchas más herramientas y facilidades para gestionar estos asuntos como hemos usado en las Jornadas ya que a través de esta plataforma se pueden realizar anuncios, encuestas, votaciones y en cierta manera esto es muy útil y cómo para equipos de gran calibre como podría ser el grupo completo, sin embargo, no todos los integrantes estaban tan familiarizados con esta plataforma por lo que finalmente decidimos usar WhatsApp.

Para futuros trabajos quizás tengamos en cuenta desde un principio usar la alternativa de Telegram o buscar otro tipo de plataforma que nos proporcione más herramientas para facilitar la comunicación. 

 Administración de trabajo

Para la administración y reparto del trabajo se ha usado el servicio que ofrece GitHub para la gestión de proyectos. Se ha creado un proyecto por cada subgrupo y se ha estructurado todo el trabajo por hacer en tareas, asignándose a su respectivo proyecto he integrante que la debe hacer. Dichas tareas se colocaban en el panel de issues del equipo en distintos estados: to do, in progress o done según estaban sin empezar, en proceso o terminadas. También registramos problemas o incidencias asignándole un tag específico.

En cuanto al repositorio, tenemos un repositorio del proyecto global donde están integrados todos los módulos de los grupos, y un repositorio por cada grupo donde se desarrolla cada incremento. 

La estructuración de ramas que hemos seguido ha sido la siguiente. En cada repositorio cada integrante tiene su rama con <uvus>-<modulo> que es donde se realiza su incremento, por otro lado, en el repositorio global tenemos una rama master, que es donde esta la versión completa del proyecto, una rama develop, donde realizamos cambios y cuando son revisados y no hay ningún error pasa a master, y una de deploy donde está la configuración del despliegue en heroku. 


### Entorno de desarrollo
El entorno de desarrollo se ha instalado en una partición de Ubuntu Desktop 20.04. Se ha instalado la última versión de Python y se ha creado y accedido a un entorno virtual de instalación con los siguientes comandos: 

- Creación de entorno: python3 -m venv <myenvname> 

- Activar entorno: source  <myenvname>/bin/activate 

- Desactivar entorno: deactivate 

Tras la creación del entorno, se han instalado las siguientes dependencias, que están indicados en el archivo requirements.txt: 

  Django==2.0 

  pycryptodome==3.6.6 

  djangorestframework==3.7.7 

  django-cors-headers==2.1.0 

  requests==2.18.4 

  django-filter==1.1.0 

  psycopg2-binary==2.8.4 

  django-rest-swagger==2.2.0 

  coverage==4.5.2 

  django-nose==1.4.6 

  jsonnet==0.12.1 

  django-heroku 

  gunicorn 

  django-allauth==0.43.0 

  django-import-export 

  selenium 

Dichas dependencias se instalan mediante el comando pip install –r requirements.txt 


Para poder desplegar localmente la aplicación, se debe crear una base de datos con anterioridad e inicializar el sistema como se haría en cualquier aplicación de decide. Para ello se deben de seguir los siguientes pasos: 

- Creación de la base de datos 

En la aplicación usaremos un base de datos postgres. Para configurarla se deben seguir los siguientes pasos con las credenciales que desee introducir en la base de datos (recuerdelas para luego):	 

	sudo su - postgres psql -c "create user decide with password 'decide'"  

psql -c "create database decide owner decide" 

Tras haber creado la base de datos, ahora se debe configurar la aplicación para que use la base de datos recién creada. Para ello se cambiará el archivo local_settings.py con los datos usados anteriormente como se indica: 

  DATABASES = {  

    'default': { 

    'ENGINE': 'django.db.backends.postgresql', 

    'NAME': 'postgres',  

    'USER': 'decide', 

    'PASSWORD': 'decide',  

    'HOST': '127.0.0.1',  

    'PORT': '5432', }} 

- Creación de superusuario e inicialización de la base de datos: 

Primero migraremos los modelos a la base de datos. Para ello se ejecutarán los siguientes comandos: 

  cd decide 

  ./manage.py makemigrations 

  ./manage.py migrate 

Tras tener inicializada la base de datos se deberá crear un nuevo superusuario para tener permisos de administrador en la aplicación: 

  ./manage.py createsuperuser 

Deberá seguir las indicaciones de la consola para establecer los datos del usuario. Al terminar ya puede inicializar la aplicación 

  ./manage.py runserver 

Si desea probar la autenticación mediante GitHub, Google o Microsoft deberá acudir al siguiente enlace http://localhost:8000/admin, autenticarse con sus datos de superusuario y seguir los pasos indicados en el apartado Descripción del sistema. 

Los entornos de despliegue usados son Docker como despliegue por contenedores, que se puede iniciar accediendo a la carpeta de Docker y ejecutando el comando docker-compose up, y Heroku como despliegue remoto, que se puede visitar en https://decide-penyagolosa.herokuapp.com/  


El entorno de programación usado por todos los miembros del equipo es Visual Code y para entorno de gestión de código e integración con otros equipos hemos usado Git para gestión local de código, GitHub como plataforma de gestión de trabajo y almacenamiento de código, y GitHub Actions como herramienta de integración automática propia y con otros equipos. 


En cuanto a nuestro entorno respecto a la organización del trabajo, se decidió realizar commits frecuentes siguiendo la siguiente plantilla: 

  <Tipo>: <Título> - <nº de issue> 

  <Cuerpo> 

  El Tipo indica que clase de commit sería (Feature, Test, Style, Fix, …) 
  El título es nombre descriptivo de la issue dónde se pueda reconocer facilmente. 
  El nº de issue es, como se indica, la id de la issue en la que se ha trabajado en ese commit. 
  El Cuerpo es una descripción detallada de los cambios realizados y el resultado de los mismos. 

Para la creación y gestión de issues se utilizaba la propia herramienta de GitHub, en la que decidimos organizarla de forma que, cada vez que se creara una, tuviera detallados los siguientes atributos: 

  Cabecera: Tiene la estructura Titulo – Prioridad, siendo El titulo un nombre descriptivo y la prioridad un número en el rango de 1 a 5 siendo las issues con un 5 las de mayor prioridad. 

  Cuerpo: Se debe hacer una descripción detallada de qué se debe hacer (no cómo). En caso de ser una issue de bug, se debe indicar que error se ha producido y cómo 
  Asignación: Se asignará aquel o aquellos que se dediquen a resolver la issue. 
  Etiqueta: Se usarán las etiquetas para indicar el tipo de issue que es, ya sea documentation, bug, etc. 
  Proyecto: Se definirá el proyecto creado en nuestro repositorio, y se definirá el estado en el que se encuentra (ToDo, InProgress, Done). 


Para la gestión de código con los otros equipos, decidimos realizar un fork desde el repositorio general hasta un repositorio de trabajo (uno por cada grupo). La gestión de ramas realizadas en los repositorios es la siguiente: 

- Repositorio general: 

	Master: Rama principal en la que se encuentra el código depurado y listo para la entrega. 

	Deploy: Rama desde Master en la que se encuentra el mismo contenido que Master pero 	con la configuración de despliegue. 

	Develop: Rama desde Master en la que se integra todos los cambios realizados por el equipo 	y se depura el código 

	Temporal: Rama desde Develop donde los equipos subirán sus cambios antes de 		introducirlos a Develop 

- Repositorio de Trabajo: 

	Master: Rama principal forkeada desde el repositorio general 

	<UVUS>-<Modulo>: Ramas desde Master en las que se los integrantes trabajarán y que más 	tarde, al implementar todo el código previsto, subirán a Master. 

 
La herramienta usada para las reuniones, ya fueran generales o de equipo, se realizaban en Discord, en el cual se creó un servidor que se podía usar siempre que alguien estuviera trabajando. 


# Ejercicio de propuesta de cambio
Realice un cambie en la parte de administrador de censo para que el formato del archivo exportado o a importar tenga otros parámetros distintos a id,voting_id,voter_id

Inicio el repositorio con git clone "https://github.com/Decide-Part-Penyagolosa-1/Decide".
Compruebo que estoy en la rama master con git checkout master
Me creo una nueva rama para realizar la tarea a partir de master con git branch uvus-census
Ahora para cambiar de rama a mi rama de trabajo hacemoos git checkout usus-census
Ya podemos trabajar en local. Nos vamos a la parte de decide/census/admin.py  y en la parte de CensusAdmin(ImportExportModelAdmin) cambiamos la list_display y le ponemos los parámetros que queramos.
Ahora hacemos un ./manage migrate y luego ./ runserver y comprobamos quee todo funciona correctamente.
Después de esto, procedemos a subir los cambios a git con git add census/admin.py para no subir las migraciones y posteriormente git commit y rellenamos el formulario del commit.
Para subir los cambios a remoto hacemos git push.
Por último, hacemos una pull request desde mi rama a master y tras comprobar que no hay conflictos  que pasa el actions y que no hay bad smells de codacy realizamos el merge.

# Conclusiones y trabajo futuro
### Conclusiones

* Proyecto
Tal como se nos ha indicado a lo largo de los cursos, trabajar con un proyecto que ha sido realizado por otros desarrolladores no es tarea fácil, ya que requiere del estudio a fondo de este, tanto de la implementación de los módulos que lo componen, como de la estructura que se le ha dado. Además de esto, antes de poder empezar a desarrollar los incrementos que componen el trabajo realizado por nuestro grupo, hemos tenido que realizar un estudio previo del propio framework, dado que para la mayoría de los miembros del equipo era la primera vez que se enfrentaban a Django o incluso al lenguaje en el que está desarrollado, Python. A pesar de esto, tras realizar este estudio previo, hemos sabido desenvolvernos en el entorno, tanto en las herramientas de desarrollo y framework, como en lo que se refiere a la parte de gestión de la integración de continua.

* Módulo de Authenticación
En lo que se refiere al módulo en el que hemos trabajado, que se corresponde con la parte de autenticación en el sistema hemos realizado dos tipos de tareas distintas. Un censo de votación que e inicio de sesión con Github, Microsoft y Google. Lo único realmente complicado ha sido entender cómo integrar las librerías externas como allouth a la hora de hacer los inicios de sesión. Sin embargo, una vez que pudimos realizar el primer login, se pudo reutilizar el código para resto. 

### Trabajo futuro
A continuación, vamos a proponer una posible que nos hemos planteado, pero no hemos podido implementar por cuestiones de tiempo:

* Roles

Se intentó que se puediese crear roles disntitos y asignar gente a esos roles, para luego asignar a todos los integrantes de ese rol asignarle un censo. Además que al logearte pudieses asignarte un rol. Al final este incremento se nos complicó y por problemas de tiempo tuvimos que desecharlo.
