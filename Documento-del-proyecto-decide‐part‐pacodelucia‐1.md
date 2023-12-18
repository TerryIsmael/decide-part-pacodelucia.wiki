# Apartados del documento

### Indicadores del proyecto

Miembro del equipo  | Horas | Commits | LoC | Test | Issues | Incremento |
------------- | ------------- | ------------- | ------------- | ------------- | ------------- |  ------------- | 
[Arriaza Arriaza, Daniel](https://github.com/darkgigi) | HH | XX | YY | ZZ | II | Descripción breve 
[Barrera García, Ismael](https://github.com/TerryIsmael) | 120 | 44 | YY | ZZ | II | Frontend administrador: home, votaciones, preguntas, autoridades, censos, usuarios, datos de usuario, votos, mixnet. Integración de importación de censos y configuración inicial de frontend.
[González Castillero, Rafael](https://github.com/rafgoncas1) | 120 | XX | YY | 8 | 7 | Login, Home, 404, Navbar, Proceso votación y encriptado, custom_runner.py, Workflow, Docker 
[Márquez Soldán, María](https://github.com/marmarsol4) | 120 | 50 | YY | ZZ | II | Frontend administrador: home, votaciones, preguntas, autoridades, censos, usuarios, datos de usuario, votos, mixnet. Integración de importación de censos y configuración inicial de frontend.
[Morato Navarro, Juan Carlos](https://github.com/juamornav3) | 82 | 26 | 1257 | 06 | 06 | Implementación para modelo de votaciones por preferencia 
[Morato Navarro, Olegario](https://github.com/olemornav) | 80 | 33 | 1149 | 07 | 06 | Implementación de modelo para votaciones Sí/No  
**TOTAL** | tHH  | tXX | tYY | tZZ | tII | Descripción breve 

\* Nota: Los miembros Ismael Barrera García y María Márquez Soldán han hecho commits conjuntos dada la imposibilidad de uno de los miembros de trabajar de forma correcta sobre la máquina virtual.

La tabla contiene la información de cada miembro del proyecto y el total de la siguiente forma: 
  * Horas: Número de horas empleadas en el proyecto
  * Commits: Sólo contar los commits hechos por miembros del equipo, no lo commits previos
  * LoC (líneas de código): Sólo contar las líneas producidas por el equipo y no las que ya existían o las que se producen al incluir código de terceros
  * Test: Sólo contar los test realizados por el equipo nuevos
  * Issues: Sólo contar las issues de incidencias gestionadas dentro del proyecto y que hayan sido gestionadas por el equipo
  * Incremento: Principal incremento funcional del que se ha hecho cargo el miembro del proyecto

### Integración con otros equipos

* [decide-part-pacodelucia-2](https://github.com/nombredeusuariodegithub): El equipo ha realizado diferentes métodos de inicio de sesión para incluir en la solución final del proyecto. 
* [decide-part-pacodelucia-3](https://github.com/nombredeusuariodegithub): La integración realizada se basa en la dependencia entre la funcionalidad de censo y nuestras interfaces y votaciones nuevas. 


## Resumen ejecutivo (800 palabras aproximadamente)

## Palabras clave:

# Integración continua, sistema de votos, desarrollo, frontend, workflow, arquitectura

El proyecto realizado por el equipo decide-part-pacodelucia-1 durante el desarrollo de la asignatura de EGC ha sido un ejercicio integral que abarcó desde la simulación del proceso de integración continua hasta la mejora sustancial del sistema Decide, un sistema de votaciones basado en el framework Django. Este informe proporciona un resumen detallado de las contribuciones y logros del equipo en este proyecto.

Uno de los aspectos clave del proyecto fue la integración continua, donde se integraron cambios de otros dos grupos, decide-part-pacodelucia-2 y decide-part-pacodelucia-3, ambas mencionadas anteriormente en este mismo documento. La coordinación de múltiples equipos en un mismo repositorio es un desafío, pero el equipo logró mantener una comunicación fluida y eficiente con ambos grupos, asegurando así el cumplimiento de los objetivos establecidos.

En cuanto al desarrollo del sistema Decide, el equipo se centró en mejorar sus funcionalidades. Una contribución destacada fue la implementación de un nuevo frontend utilizando la tecnología Vue. Este frontend mejora tanto el panel de administrador como las cabinas de votación, haciendo que la experiencia de usuario sea más sencilla y guiada. Se ha implementado como dos proyectos independientes, backend y frontend, que deben interactuar para garantizar un funcionamiento óptimo. La decisión de utilizar Vue proporcionó reactividad a la interfaz, mejorando la fluidez del administrador al gestionar los diversos componentes presentes en Decide y de los usuarios a la hora de emitir un voto.

Además, se incorporaron dos tipos de votaciones para enriquecer las opciones disponibles en el sistema. Dichas votaciones son las de respuesta Sí/No, que ofrecen una opción clara y directa para los votantes, y las votaciones por preferencia las cuales permiten a los usuarios ordenar las opciones según un orden, lo que luego permite representar los resultados como un ranking de las opciones presentadas. Estos añadidos no sólo ampliaron la funcionalidad del sistema Decide, sino que también mejoraron la experiencia del usuario al proporcionar opciones más flexibles y accesibles.

La implementación del frontend con Vue implicó varios problemas de configuración para lograr que los tests se comunicaran con ambos proyectos y además conseguir el correcto funcionamiento del workflow y un correcto despliegue en Docker. Para las votaciones el equipo se vio obligado a crear nuevos modelos desde cero debido a las pequeñas diferencias con respecto a las votaciones normales. Este enfoque requirió cambios en diversos aspectos del proceso de votación, postprocesado, creación y tipos de preguntas, entre otros. A pesar de los desafíos, el equipo logró llevar a cabo estas modificaciones de manera efectiva, demostrando habilidades técnicas y capacidad para abordar problemas complejos.

Adicionalmente, el proyecto permitió al equipo adquirir un conocimiento profundo de los procesos relacionados con la integración continua, una habilidad valiosa en el desarrollo de software. La separación del frontend y backend, llevando a cabo la integración de dos proyectos, representó una propuesta innovadora que se aparta de las convenciones presentadas en clases, mostrando la capacidad del equipo para pensar creativamente y aplicar conceptos aprendidos de manera práctica.

En los siguientes apartados de este documento, se explorarán en detalle los diferentes elementos que componen el sistema Decide, incluyendo configuraciones utilizadas, procesos de desarrollo específicos, lecciones aprendidas durante el proyecto, y conclusiones extraídas. Este proyecto ha sido una experiencia educativa enriquecedora que ha permitido al equipo aplicar y ampliar sus conocimientos en el desarrollo de software, integración continua y mejora de sistemas existentes.

### Descripción del sistema (1.500 palabras aproximadamente)

Se explicará el sistema desarrollado desde un punto de vista funcional y arquitectónico. Se hará una descripción tanto funcional como técnica de sus componentes y su relación con el resto de subsistemas. Habrá una sección que enumere explícitamente cuáles son los cambios que se han desarrollado para el proyecto. 

En el siguiente apartado, abordaremos de manera detallada una posible descripción del sistema en el que se ha estado trabajando como decide-part-pacodelucia-1. Para ello, se explicará el sistema desde un punto funcional y arquitectónico, seguido de una descripción técnica de sus componentes, terminando con la relación de los mismos con el resto de subsistemas.

El sistema es una versión eductiva cuya funcionalidad está basada en el voto electrónico, al cual se le han aplicado cambios para practicar lo visto en clases de la asignatura "Evaluación y gestión de la configuración" (EGC). Cabe destacar de que se trata de un software libre y público con código disponible en GitHub y está basado en [agora-voting](https://github.com/agoravoting).

En su arquitectura, podemos destacar que decide cuenta con módulos independientes conectados mediante API, lo cual nos permite no depender de un solo lenguaje con Python, además de darnos la posibilidad de distribuir la carga en diferentes máquinas y paralelizar tareas entre los miembros del equipo. Dichos módulos son los siguientes:
* base: Se trata del módulo principal por defecto del framework de Django, el cual contiene funcionalidades comunes al resto de módulos.
* auth: En él, se guarda la autenticación de los votantes.
* census: Contiene el censo para añadir a usuarios con votaciones concretas para que puedan acceder y votar. Está fuertemente relacionado con el módulo anterior.
* voting: En este módulo se crean los votos, por defecto los votos eran de una única respuesta a elegir entre varias opciones, pero se han añadido dos nuevos tipos de votación, uno para colocar un orden de preferencia entre las opciones, y otro con opciones del tipo Sí o No.
* booth: Se encarga de la parte en la que se realiza el voto por parte de los usuarios. Se requiere estar logueado y pertenecer al censo de una votación concreta.
* mixnet: Se encarga de la parte criptográfica del sistema. Su funcionamiento consiste en la generación de una clave compartida entre una red de ordenadores de 1 a n, para cifrar votos. Esto es un buen sistema ya que para descifrar los votos es necesario que todas las máquinas se pongan de acuerdo con la clave. Se consigue desligar al votante del voto para mantener el anonimato. Las autoridades no podrían modificar los datos de las votaciones, ya que el sistema lo detectaría.
* postproc: Se encarga del recuento de los votos para obtener un resultado. Se aplican reglas distintas dependiendo del voto para poder realizar con exactitud el recuento. Por ejemplo, en un voto de sí o no, simplemente se necesita contar cuantas veces se escogió sí, y cuantas veces se escogió no. Pero para votaciones por orden de preferencia, es necesario una función algo más compleja para dar una puntuación en función del orden de preferencia escogido por los votantes. Se explica más adelante con más detalle.
* Visualizer: es un frontend simple, para mostrar en una tabla los resultados, tales como el número de participantes o el propio resultado de la votación.

Con esto cubrimos los módulos que contiene este sistema y como se puede comprobar, es una arquitectura simple pero que ofrece mucho juego para aprender añadiendo funcionalidades y gestionar el código con el equipo.

A partir de ahora, nos centraremos en las nuevas funcionalidades añadidas por parte del equipo para este proyecto. Empezamos por las nuevas opciones de voto:

* Votos Sí/No: Este tipo de voto, como su nombre indica nos ofrece dos únicas opciones a elegir. Se trata de una clase muy similar a la implementada por defecto en el módulo voting, la principal diferencia es que al crear las preguntas, estas ya contienen por defecto las dos únicas opciones, sin posibilidad de aumentar o disminuir el número. Ha sido necesario hacer modificaciones a la hora de realizar los votos y guardarlos, ya que por defecto, la función que realizaba estos cambios no convertía bien a formato json otros tipos de votaciones, esto se debe a que la función busca el módulo Voting, pero no la clase concreta dentro de ese módulo, lo cual es comprensible en el caso de que no se quieran añadir nuevos modos de votación, pero ha supuesto un pequeño inconveniente a la hora de desarrollar los nuevos modos.
* Votos por preferencia: En este tipo de voto, se permite crear el número de opciones que se desee al igual que ocurre con los votos por defecto, la diferencia aquí viene a la hora de realizar la votación, ya que en lugar de guardar la opción elegida, se debe guardar una lista con la preferencia escogida, es decir, si por ejemplo tenemos 4 opciones, el resultado de la votación sería una lista de la forma (2,3,4,1). Así, podemos ver más adelante que la opción 1 tenía preferencia 2 y así sucesivamente. Esto cambia mucho la función de postprocesado tal y como se mencionó antes, ya que hay que crear una forma de dar puntos a las opciones en función de su preferencia. La forma de solucionar esto ha sido crear un bucle en el cual se recorren el número de opciones y se guarda una puntuación invertida a la preferencia, es decir, si seguimos con el ejemplo anterior, la opción número 4, tenía una preferencia de 1, y por tanto su puntuación pasa a ser de 4, ya que tiene más importancia. De esta forma se permiten distintos números de opciones sin nigun problema. Al finalizar el proceso de votación, se puede observar en una tabla una clasificación de las opciones ordenadas por el orden de preferencia de los votantes.
* Interfaz mejorada de Vue para administración: Dado que el sistema contaba con la consola de administración de Django, el equipo se ha encargado de implementar un proyecto de Vue3, haciendo uso de la estructura de Composition API. Se ha implementado un total de 10 pantallas: home para admin, login para admin, votaciones, preguntas, autoridades, censos, usuarios, votos, tokens y mixnet. Además, se han integrado las nuevas funcionalidades de censo creadas por el grupo decide-part-pacodelucia-3, como la importación y exportación de censos desde archivos y el nuevo modelo UserData. Para las pantallas se han creado nuevos métodos de backend los cuales funcionan mediante una nueva función de permisos que verifica que el usuario sea administrador. Adicionalmente, se han añadido restricciones nuevas que el frontend Decide original no contemplaba, como la imposibilidad de la edición de una votación una vez se ha comenzado, poner nombres en blanco en los formularios (ej:   ) y modificar algunos campos como las claves públicas, que no deberían ser modificadas.    
* Interfaz mejorada con Vue para el usuario: Dado que la experiencia de usuario era bastante pobre, se realizó un diseño de una pantalla principal "Home" la cual es el punto inicial de nuestro frontend. En esta pantalla los usuarios loggeados podrán acceder fácilmente a todas las votaciones las cuales ellos formen parte del censo, dividiéndolas según su estado (Abiertas, Próximas y cerradas) pudiendo votar (o no) o visualizar el resultado de la votacion según el estado. En caso de que el usuario no esté registrado se muestra claramente que debe registrarse para ver las votaciones. Se ha creado un componente navbar desde el que el usuario podrá loggearse y desloggearse en cualquier punto de la aplicación donde este componente esté visible. La pantalla de login es simple y mostrará mensaje de error o éxito cuando corresponda. En cuanto a la cabina de votación, se ha mejorado la seguridad, comprobando el estado de la votación y mostrando mensaje de error en caso de que no sea una votación abierta. Tras enviar un voto, el usuario podrá comprobar la opción votada y volver a la página principal. Este voto se manda de forma encriptada usando el criptosistema asimétrico ElGamal. Finalmente, en caso de hacer peticiones a urls que no existen se muestra una pantalla de error 404. Para la implementación de estas funcionalidades ha sido necesario crear 2 endpoints en el backend, uno se encarga de devolver las votaciones de las cuales un usuario loggeado forma parte del censo y otra devuelve una votación según la id, pasando las claves públicas de ElGamal a cadena de texto para evitar problemas con los scripts de criptografía necesarios en javascript, además de aportar el número "KEYBITS" de la configuración.
* custom_runner.py: A la hora de realizar test de frontend (con selenium) nos percatamos de una carencia. ¿De qué forma lanzamos el frontend automáticamente al realizar los tests? No fue una solución sencilla ya que no existía demasiada información en internet sobre esta cuestión. Finalmente, Rafael González Castillero plantea crear una clase CustomNoseTestSuiteRunner que extiende a NoseTestSuiteRunner, y realiza las siguientes tareas:
  #### Setup
  1) Mata al proceso encargado de correr la aplicación de frontend de decide.
  2) Añade la variable de entorno necesaria en el frontend.
  3) Lanza el frontend en segundo plano y escribe la salida en un archivo "nohup.out" para debbuggear en caso de errores locales.
  4) Se realiza una llamada al setup de NoseTestSuiteRunner
  #### Teardown
  1) Mata al proceso encargado de correr la aplicación de frontend de decide.
  2) Se realiza una llamada al teardown de NoseTestSuiteRunner

  Para hacer esto configurable se han añadido dos variables en la configuración de decide, BACKEND_TEST_PORT el puerto en el que se iniciará el backend a la hora de hacer los test de selenium y FRONTEND_TEST_PORT el puerto en el que se iniciará el frontend.
* Workflow: Para que ahora el workflow fuese capaz de lanzar los test de selenium, tras haberse implementado el CustomNoseTestSuiteRunner, era necesario modificarlo para que instalara las dependencias necesarias al iniciar el proyecto de frontend. Para ello se realiza un setup en el workflow con la versión de 21 de node y posteriormente se instalan las dependencias. Además se reconfigura el archivo local_settings.gactions.py para que aporte la configuración nueva que necesita el CustomNoseTestSuiteRunner.
* Despliegue con Docker: Se ha creado un Dockerfile-front que se encarga de inicializar el contenedor para el proyecto frontend, y se ha reconfigurado el archivo docker-compose.yml para involucrar este nuevo contenedor en el entorno de manera adecuada.


### Visión global del proceso de desarrollo (1.500 palabras aproximadamente)

En este apartado se dará una visión general del proceso seguido y las herramientas utilizadas durante el desarrollo del proyecto. El proceso seguido ha estado siempre muy guiado basándose en las pautas que la asignatura ofrecía. Cuando se decidió elegir el nivel de dificultad rápidamente se comenzó a buscar módulos interesantes que permitieran una carga de trabajo esperada para la asignatura. Una vez detectados los módulos y los cambios que se iban a realizar, el equipo se comunicó con los otros dos grupos para poner actividades en común y ver de qué manera se podían generar dependencias de integración entre los grupos dado que este es uno de los principales objetivos del proyecto para poder comprender y practicar el proceso de integración continua. De esta reunión se sacaron conclusiones y se realizaron ajustes para determinar las tareas finales que se acabarían implementando. Fue así como el equipo decidió crear un frontend completo para el panel de administración y se escogieron dos cambios en votaciones para asegurarse funciones de backend para poder realizar test, parte esencial de la nota final del proyecto.
Para dicho frontend dos miembros del equipo, María Márquez Soldán e Ismael Barrera García, propusieron usar la tecnología de Vue dado que les parecía que podía ser una alternativa interesante y además querían aprovechar la oportunidad para aprender una nueva herramienta que no se había visto en la carrera. Esto al equipo le pareció bien y se tomó la decisión de definitivamente desarrollar un frontend con Vue. Con las tareas a realizar claras faltaba informar al resto de equipos y consensuar aspectos como la gestión de código, incidencias y política de commits. Se ofrecieron varias alternativas a la hora de establecer una política de ramas las cuales fueron sometidas a votación y finalmente se decidió usar la política establecida en el [diario de equipo](https://github.com/TerryIsmael/decide-part-pacodelucia/wiki/Diario-de-equipo-decide%E2%80%90part%E2%80%90pacodelucia%E2%80%901), la cual consiste en utilizar una estrategia similar a GitFlow.

Una vez establecidas las políticas de gestión de códigos e incidencias se proceció al reparto de las tareas que recayeron como responsabilidad del equipo decide-part-pacodelucia-1, el cual puede verse más en detalles en el [diario de equipo](https://github.com/TerryIsmael/decide-part-pacodelucia/wiki/Diario-de-equipo-decide%E2%80%90part%E2%80%90pacodelucia%E2%80%901). Tras dicho reparto, rápidamente se generaron las issues en GitHub y comenzó el desarrollo. Durante el proceso de implementación han ocurrido múltiples incidencias y dificultadades que el equipo tuvo que afrontar, especialmente generadas por la implementación del frontend de Vue ya que suponía tener que modificar varios archivos de configuración e incluso suponían la modificación del propio TestRunner y workflow de integración continua debido a que se tenían que levantar tanto backend como frontend para el correcto funcionamiento de las pruebas de integración continua.

Para realizar los test para las diferentes implementaciones se optó por una estrategia de errores conocidos y cobertura CRUD, creando así los diferentes tests unitarios y de vista que se han implementado en el proyecto. Además se realizaron pruebas de sistemas para las nuevas votaciones y animados por el profesor José Ángel Galindo se decidió intentar añadir pruebas de cargas, concretamente de las nuevas votaciones que el equipo había implementado. 

Ya hemos visto todo lo relacionado con la gestión del repositorio y qué componentes fueron los candidatos a desarrollar, falta ver qué proceso de cambio ha seguido el equipo. Para explicar dicho proceso tendremos en cuenta un hipotético caso de petición de cambio ficticio. Los pasos que se deberían realizar para procesar dicha petición es el siguiente:

* Aprobación de la solicitud: Lo primero que se debe hacer es recibir una solicitud de cambio la cual será estudiada minuciosamente para comprobar el posible impacto que pueda implicar en la aplicación de manera que se pueda decidir sobre si aprobarla o rechazarla si procede. El equipo tiene mucho cuidado viendo los motivos por los que se solicita el cambio para ver si realmente es necesario para continuar con el desarrollo para evitar retrasos por cambios continuos. En caso de finalmente ser aprobada se pasa a la siguiente fase.

* Creación de una issue: Se creará una issue asociada al cambio solicitado y si procede a la épica con la que presente relación. En caso de pertenecer a una épica la rama que se cree para integrar el cambio vendrá de la rama épica correspondiente. Sólo entonces el desarrollador asignado podrá comenzar a incorporar el cambio.

* Aceptación del cambio: Una vez desarrollado pasará una serie de test asociados al cambio realizado para asegurarnos de que la funcionalidad trabaja como se esperaba y se creará una pull request para integrar el cambio en la rama épica. En caso de que la pull request pase el análisis de codacy y no se detecten problemas por parte del revisor, la rama del cambio será mergeada a la rama épica para posteriormente integrarse en develop una vez finalizada la épica a la que pertenece.

* Cierre de épica: cuando la épica se completa se procede a solicitar una pull request para integrar la funcionalidad en la rama develop. Dicha pull request debe ser aprobada por Codacy y por un miembro del equipo, una vez cumpla dichos requisitos se procede a aceptar la pull request permitiendo la integración de esta funcionalidad en develop, donde se activará el workflow para comprobar que los elementos incluidos no rompen la funcionalidad anterior y se puede crear la build.

* Release: cuando hay suficiente funcionalidad en develop se genera una release y se mergea la rama develop a main finalizando con el proceso de cambio en el entorno de producción.

En el siguiente apartado se ofrece un ejemplo de cambio hipotético para poder ver más en detalle todo el proceso descrito anteriormente.

### Entorno de desarrollo (800 palabras aproximadamente)

En este apartado se explicará el entorno utilizado para desarrollar los cambios en decide por parte del equipo decide-part-pacodelucia-1, además de los pasos a seguir para poder levantar el sistema correctamente en su propia máquina.

Respecto al entorno de desarrollo se ha usado python 3.10 y las siguientes dependencias descritas en el archivo [requirements.txt](https://github.com/TerryIsmael/decide-part-pacodelucia/blob/develop/requirements.txt):

* Django==4.1
* pytest==7.3.0
* pycryptodome==3.15.0
* djangorestframework==3.14.0
* django-cors-headers==3.13.0
* requests==2.28.1
* django-filter==22.1
* psycopg2==2.9.4
* coverage==6.5.0
* jsonnet==0.18.0
* django-nose==1.4.6
* django-rest-swagger==2.2.0
* selenium==4.7.2
* dj_database_url==2.1.0
* pynose==1.4.8
* whitenoise==6.5.0
* gunicorn==21.2.0
* numpy==1.24.4
* pandas==2.0.3
* ldap3==2.9.1
* openpyxl==3.1.2
* python-decouple==3.8

Como IDE el equipo ha usado Visual Studio Code dadas las ventajas que ofrece con respecto a otros IDE similares, ya que simplemente se deben instalar las extensiones necesarias para trabajar con Python y otras muy útiles para poder realizar trabajo colaborativo, pues han permitido programar más rápido en tareas que se asignaron por parejas además de facilitar la solución de errores al poder participar más de una persona al mismo tiempo. La versión de Decide contenía únicamente un backend mientras que la versión de decide-part-pacodelucia posee un backend y un frontend con lo que la configuración por defecto para levantar decide se ha visto afectada.

El proceso que se debe realizar para configurar el entorno correctamente y permitir el funcionamiento del proyecto es el siguiente:
1. Creación y ejecución del entorno:
      * python3.10 -m venv egcenv
      * source egcenv/bin/activate
2. Instalación del proyecto:
      * Accedemos a la carpeta del proyecto e instalamos requirements.txt con el siguiente comando: pip install -r requirements.txt
      * Creamos nuestra base de datos siguiendo los siguientes pasos:
        * sudo su - postgres
        * psql -c "create user decide with password 'decide'"
        * psql -c "create database decide owner decide"
      * Realizamos las migraciones del proyecto:
        * ./manage.py makemigrations
        * ./manage.py migrate
      * Creamos un super usuario para acceder al panel de administración de admin:
        * ./manage.py createsuperuser
      * Creamos nuestro archivo local_settings.py a la altura del archivo [local_settings.example.py](https://github.com/TerryIsmael/decide-part-pacodelucia/blob/develop/decide/local_settings.example.py) creado como referencia para ajustarlo a nuestra propia configuración. Concretamente cambiaremos los siguientes campos:

```
      BASEURL = 'http://10.5.0.1:8000'
      APIS = {
      'authentication': BASEURL,
      'base': BASEURL,
      'booth': BASEURL,
      'census': BASEURL,
      'mixnet': BASEURL,
      'postproc': BASEURL,
      'store': BASEURL,
      'visualizer': BASEURL,
      'voting': BASEURL,
      }

      BACKEND_TEST_PORT = 8000
      FRONTEND_TEST_PORT = 5173
      ...
      DATABASES = {
      'default': {
        'ENGINE': 'django.db.backends.postgresql',
        'NAME': 'postgres',
        'USER': 'postgres',
        'HOST': 'db',
        'PORT': '5432',
      }
```

      * Utilizamos el archivo [.env.example](https://github.com/TerryIsmael/decide-part-pacodelucia/blob/develop/decide/.env.example) para crear nuestro archivo .env .
3. Ejecutar el proyecto:
      * ./manage.py runserver

Con los cambios mencionados anteriormente su máquina podrá levantar el servidor de decide sin problemas para que pueda ser utilizado.

### Ejercicio de propuesta de cambio
Un ejemplo de propuesta de cambio sería hacer un nuevo tipo de votación que permita varias respuestas. La forma de añadir esta función sería muy similar, ya que sería necesario crear primero una clase con este tipo de votación, así como las clases de preguntas. Después, se necesitaría tocar el módulo booth para permitir guardar varias respuestas en lugar de una única selección. Una forma viable de hacerlo sería como se hace en las votaciones por preferencia, se guarda una lista de 0 y 1, donde 0 significa que no se ha seleccionado, y 1 significa que sí se ha seleccionado. El módulo store sería distinto debido a que es necesario modificar la función de guardado y para terminar, el postprocesado debería guardar en un diccionario una suma de las diferentes opciones para poder colocarlas de mayor a menor en el módulo visualizer.

Se propone como ejercicio, realizar un nuevo tipo de votación, que permita el uso de selección múltiple. Para ello, se pueden realizar los siguientes pasos:

* 1: Crear una rama en el repositorio de tipo Epic, para poder contener todas las ramas relacionadas con la nueva funcionalidad. Podemos hacerlo desde githubm, o bien escribir el comando "git checkout -b rama_nueva" para crearla.
* 2: Se debe crear una nueva rama de tipo Feat para añadir las nuevas funcionalidades y los test. Este proceso es muy similar al paso 1. 
* 3: Una vez tenemos la rama, abrimos nuestro entorno de desarrollo, recomendamos Visual Studio Code por comodidad. 
* 4: Dentro del entorno, buscamos el módulo Voting, para crear las nuevas clases de nuestra votación múltiple. Estas clases serán necesarias para el nuevo tipo de pregunta y para el nuevo tipo de voto, ya que se trabajarán funciones como tally o postprocesado de formas distintas a los demás votos.
* 5: Una vez hemos creado estos módulos, es necesario realizar migraciones en la base datos. Esto se realizará utilizando el comando "./manage.py makemigrations", y posteriormente "./manage.py migrate". 
* 6: Si probamos a ejecutar "./manage.py runserver", podremos comprobar que las nuevas votaciones ya se pueden crear, pero aún faltan más funciones por añadir para que todo funcione correctamente.
* 7: Vamos a añadir una nueva función en el archivo .models del módulo Serializers, y Store.
* 8: En el módulo booth, se debe crear una nueva vista creando una nueva función en el archivo view, y en un archivo html para usar en el frontend de nuestra aplicación. Es importante guardar bien los datos de la selección múltiple desde la vista html en el formulario. Una posible forma de hacerlo, sería guardando una lista con 0 y 1, para indicar con 0 que no se ha elegido la opción, y con 1 que sí se ha elegido la opción.
* 9: Necesitamos añadir las funciones CRUD de la votación y para terminar, añadimos la función de tally y postprocesado. La función de postprocesado deberá recorrer la lista para asociar su posición, con claves de un diccionario que se utilizará para sumar las veces que se han elegido las distintas opciones.
* 10: Para finalizar, se debe crear una plantillas html para el módulo Visualizer, que muestre los resultados de las votaciones en una tabla simple.

Una vez terminadas las funcionalidades, se deben añadir con "git add .", crear un commit con "git commit -m "mensaje" " y enviar los cambios al repositorio con "git push".

### Conclusiones y trabajo futuro
Como conclusiones obtenidas, cabe destacar que se ha realizado un buen trabajo por parte del equipo, consiguiendo implementar todas las funcionalidades, además del despliegue, todo con una buena gestión del repositorio por parte de decide-part-pacodelucia-1. Como puntos a mejorar, se debería hacer un mayor énfasis en la gestión de comunicación con los demás grupos que han participado en este mismo proyecto, ya que se han encontrado problemas durante el desarrollo debidos a faltas de comunicación con algunos miembros de decide-part-pacodelucia-2. A pesar de todo esto, creemos que se ha llevado a cabo un buen incremento respecto a la aplicación por defecto que se ofrecía.