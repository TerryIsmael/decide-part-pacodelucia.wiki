# Apartados del documento

### Indicadores del proyecto

Miembro del equipo  | Horas | Commits | LoC | Test | Issues | Incremento |
------------- | ------------- | ------------- | ------------- | ------------- | ------------- |  ------------- | 
[Alcobendas Santos, José Javier](https://github.com/JoseJavierAlcobendas) | 42:40:00 | 31 | 483  | 8 | 3 | Autenticación por correo electrónico
[Lorenzo Casas, Angel](https://github.com/anglorcas) | 32:16:42 | 13 | 268 | 6 | 6 | Estudio de datos 
[Ruiz Aguilar, Pedro Jesús](https://github.com/PedroRuizAguilar) | 35:20:34 | 13 | 226  | 6 | 9 | Estadística de votación
[Ruiz Jurado, Ismael](https://github.com/IsmaelRuizJurado) | 31:30:45 | 12 | 118  | 6 | 4 | Estadística de votación 
[Sánchez San José, Iván](https://github.com/Yuuta094) | 33:50:02 | 22 | 304 | 6 | 6 | Pintado de gráficas
[Sosa Corral, Alejando](https://github.com/AleSosa13) | 36:43:12 | 13 | 321 | 6 | 3 | Registro de usuarios y página de registro
**TOTAL** | 212:21:15  | 104 | 1720 | 38 | 31 | TOTAL |

La tabla contiene la información de cada miembro del proyecto y el total de la siguiente forma: 
  * Horas: número de horas empleadas en el proyecto
  * Commits: solo contar los commits hechos por miembros del equipo, no lo commits previos
  * LoC (líneas de código): solo contar las líneas producidas por el equipo y no las que ya existían o las que se producen al incluir código de terceros
  * Test: solo contar los test realizados por el equipo nuevos
  * Issues: solo contar las issues gestionadas dentro del proyecto y que hayan sido gestionadas por el equipo
  * Incremento: principal incremento funcional del que se ha hecho cargo el miembro del proyecto

### Integración con otros equipos

* [decide-part-pacodelucia-1](https://github.com/users/TerryIsmael/projects/2): interfaces, votaciones nuevas e integración del proyecto. Dentro de las interfaces que elabora se encuentra la del censo creando una dependencia con nuestro equipo. 
* [decide-part-pacodelucia-3](https://github.com/nombredeusuariodegithub): la integración realizada se basa en la dependencia entre la funcionalidad de censo y nuestras interfaces y votaciones nuevas. 




## Palabras clave: Autentificación, registro, inicio de sesión, datos, estadísticas, gráfica, tests

El proyecto realizado por el equipo decide-part-pacodelucia-2 durante el desarrollo de la asignatura de EGC se ha centrado en el subsistema de Autentificación y pintado de gráficas:

* Autenticación por email (F)
* Registro de usuarios. Formulario de registro que crea nuevos usuarios
* Pintado de gráficas y estudio de datos (F) (2 Personas)
* Mostrar información relevante en tiempo real, como el número de votos, porcentaje del censo, estadísticas de votantes, según perfiles, etc. (F) (2 Personas) 

## Resumen ejecutivo

El proyecto llevado a cabo por el equipo "decide-part-pacodelucia-2" como parte del desarrollo de la asignatura de EGC (Entornos Gráficos de Computadoras) se enfocó en dos áreas clave: Autenticación, Estadísticas y Visualización de Datos a través de gráficas. Este proyecto se centró en mejorar la experiencia del usuario en términos de seguridad y proporcionar información visualmente atractiva y útil en tiempo real.

### **Autenticación por Email y Registro de Usuarios:**

El componente de autenticación por correo electrónico fue una de las prioridades del equipo. Esta función permite a los usuarios autenticarse de manera segura a través de sus direcciones de correo electrónico. La autenticación por correo electrónico es una medida efectiva para garantizar la seguridad y la integridad del sistema, y se espera que mejore la confianza de los usuarios en la plataforma.

El formulario de registro, otra parte fundamental del proyecto, posibilita la creación de nuevos usuarios de manera eficiente. Este formulario se diseñó con la finalidad de recopilar la información necesaria para garantizar la identidad del usuario y proporcionar un acceso seguro al sistema. Un proceso de registro efectivo es esencial para garantizar que solo usuarios legítimos tengan acceso a la plataforma, contribuyendo así a la integridad del sistema.

### **Pintado de Gráficas y Estudio de Datos:**

El segundo enfoque del equipo fue el pintado de gráficas y el estudio de datos en tiempo real. Dos personas se encargaron de esta tarea crucial, que tenía como objetivo principal mejorar la presentación visual de la información y proporcionar datos relevantes de manera clara y comprensible.

### **Estadísticas en tiempo real:**

El equipo trabajó en mostrar información en tiempo real, como el número de votos, el porcentaje del censo, estadísticas de votantes, entre otros datos relevantes. Esta función es esencial para ofrecer a los usuarios una visión instantánea y actualizada del estado de la plataforma. Además, se destacó el enfoque de estadísticas según perfiles, brindando a los usuarios la capacidad de ver datos específicos que se alinean con sus intereses y roles en la plataforma.

La visualización de datos a través de gráficas no solo mejora la estética de la plataforma, sino que también facilita la interpretación de información compleja. Las gráficas se utilizaron como una herramienta efectiva para representar datos de manera visualmente atractiva, permitiendo a los usuarios comprender fácilmente las tendencias y patrones en los datos presentados.



***
### Descripción del sistema 

En este apartado, vamos a explicar el sistema desarrollado tanto desde un punto de vista funcional como arquitectónico. Se va a hacer una descripción tanto funcional como técnica de sus componentes y su relación con el resto de subsistemas. Después de esto, habrá una sección que enumera explícitamente cuáles son los cambios que se han desarrollado para el proyecto.

Primero, vamos a dar una detallada descripción del sistema base sobre el que se ha estado iterando, conocido como "decide". Como hemos mencionado, se realizará una explicación desde una perspectiva funcional y arquitectónica, seguida de una descripción técnica de cada uno de sus componentes, así como la relación que estos tienen con otros subsistemas de decide.

Poniendo en práctica los conceptos aprendidos en las clases teóricas y prácticas de la asignatura de EGC ("Evaluación y Gestión de la Configuración"), trabajaremos sobre esta versión educativa de la aplicación Agora, especializada en el voto electrónico. Esta aplicación es de código abierto, estando disponible en GitHub [https://github.com/wadobo/decide].

Decide es una aplicación programada en Python, no obstante, mediante la interconexión entre sus diversos módulos mediante una API, podemos implementar distintas funcionalidades en distintos lenguajes de programación (Por ejemplo, podemos hacer uso de Vue, un framework de JavaScript para desarrollar el frontend de la aplicación separado del backend. Esto permite que despleguemos cada una de estas partes por separado, distribuyendo la carga entre cada una de estas. Los módulos que compone decide son:

* Núcleo (base): Este constituye el componente principal predeterminado dentro del framework de Django y alberga funciones compartidas por el resto de módulos.

* Autenticación (auth): Aquí se gestiona la autenticación de los votantes, incluyendo registro, inicio y cierre de sesión. Una de las tareas de nuestro sub-grupo fue aumentar la funcionalidad de este módulo y hacerlo funcional para el usuario.

* Censo (census): Contiene la lista de usuarios con votos específicos, permitiéndoles acceder y votar. Guarda una estrecha relación con el módulo de autenticación.

* Votación (voting): En este módulo se generan los votos. Originalmente, los votos eran de respuesta única entre varias opciones, pero en el trabajo de otros sub-grupos (en concreto, pacodelucia-1) se han incorporado dos nuevos tipos de votación: uno que permite establecer un orden de preferencia entre las opciones y otro con opciones de tipo Sí o No.

* Cabina de Votación (booth): Maneja la fase en la que los usuarios emiten su voto. Se requiere estar autenticado y pertenecer al censo de la votación específica de la cabina.

* Mixnet: Se encarga de la parte de seguridad criptográfica del sistema. Su función consiste en generar una clave compartida entre una red de computadoras de 1 a n para el cifro de votos. Este sistema garantiza el anonimato del votante al desvincular dicho votante de su voto. Los administradores no pueden modificar los datos de las votaciones sin alertar al sistema, ya que este detectaría el cambio.

* Postprocesado (postproc): Encargado del recuento de votos para obtener un resultado. Se aplican diversas reglas según el tipo de votación para con el objetivo de realizar un recuento preciso. Por ejemplo, en las previamente mencionadas votaciones de Sí o No de pacodelucia-1, simplemente se cuenta la frecuencia de elección de Sí y No. Sin embargo, para las votaciones por orden de preferencia, se requiere una función más compleja que asigna una puntuación según el orden de preferencia elegido por los votantes.

* Visualizador (Visualizer): Es un interfaz simple que muestra en una tabla los resultados, como el número de participantes o el resultado mismo de la votación. Nuestro sub-grupo se dedicó a mostrar los resultados de esta de manera más elegante, mediante la generación de gráficas, así como la muestra de información a tiempo real.

Como podemos observar, el sistema está compuesto por varios módulos separados, permitiendo trabajar en distintas mejoras para las funcionalidades existentes y nuevas funcionalidades, pudiendo cada sub-grupo centrarse en distintas partes del sistema sin pisar demasiado el trabajo de los demás, reduciendo los conflictos.

Ahora nos centraremos en las funcionalidades que ha añadido el equipo de trabajo a los distintos subsistemas del proyecto. Comenzando por el módulo de autenticación:

* Registro de usuario: El sistema base de decide permitía el registro básico de usuarios mediante una llamada POST a la API de el sistema. No obstante, no existía ninguna interfaz gráfica que permitiera este registro a el usuario promedio, ni forma de acceder a este registro sin conocer las direcciones a las que mandar estas POST requests. Nuestro grupo ha diseñado una página de registro funcional y accesible desde la página de inicio del sistema (también añadida por nuestro grupo), permitiendo a cualquier votante potencial registrarse en el sistema proporcionando un nombre de usuario, un correo electrónico (utilizado en la autenticación descrita más abajo), y una contraseña, la cual por seguridad deberá repetir. Esta página es dinámica (cambiando sus colores según el sistema del usuario esté en modo claro o modo oscuro), y está adaptada a la estética del resto de la aplicación. Una vez realizado el registro, se procederá a la autenticación por correo, descrita a continuación:


* Autenticación por correo: Como medida de seguridad y que al registrarse usuarios nos aseguraremos que el usuario tenía acceso a al correo electrónico introducido y confirmase su identidad.
Para ello una vez realizado el registro, al usuario le es enviado un correo con un código el cual deberá introducir en el formulario al que es redirigido junto al nombre de usuario que ha registrado, en caso de que sea incorrecto el usuario no podrá iniciar sesion con ese usuario hasta que la autenticación sea realizada correctamente y este será redirigido hacia la pantalla de login para su acceso a la aplicación.

* Mostrar información relevante de las votaciones: Es interesante conocer datos relevantes sobre las diferentes votaciones del sistema, como pueden ser el número de votos, el porcentaje del censo que ha votado, estadísticas como la varianza, entre otras.
Por este motivo, incluimos en el módulo Visualizer el modelo Stats, que mediante una votación dada, calcula tanto el número de votos como el porcentaje del censo, para que posteriormente sean mostrados en el frontend. Originalmente planteamos incluir más datos, como puede ser la diferencia de tiempo media entre un voto y el siguiente pero que acabaron dificultando severamente el proceso de testeo del modelo mencionado, por lo que se optó por remover esta funcionalidad extra.

* Mostrar información de las votaciones de todo el sistema desde la vista de un administrador: Es interesante conocer datos relevantes sobre las diferentes votaciones del sistema desde la vista de un administrador, como pueden ser el número de votaciones, el porcentaje de votaciones abiertas, porcentaje de votaciones cerradas, entre otros.
Por este motivo, incluimos en el menú de administrador la opción de Admin Stats, que proporciona acceso a datos importantes de las votaciones del sistema en una vista general para el administrador o administradores.



***
### Visión global del proceso de desarrollo 
En este apartado vamos a dar una visión general del proceso de desarrollo de el proyecto seguido y las herramientas que nuestro sub-grupo ha utilizado durante este.

Durante el proceso hemos estado usando como guía las ideas y pautas vistas durante las lecturas y prácticas de la asignatura. A la hora de dividir el trabajo nos decidimos por módulos interconectados que permitieran la mayor interactividad entre el trabajo de cada subgrupo, aumentando el número de mejoras posibles y haciendo más importante el proceso de integración y resolución de conflictos. Una vez decididos los módulos en los que se iba a trabajar y los cambios que se iban a realizar en cada uno de estos, nos comunicamos con los otros sub-grupos para poner actividades en común y ver cómo cada una de nuestras actividades dependían de las actividades de los demás, ya que una importante parte de la asignatura es el entender y practicar la integración Continua. De estas reuniones se sacaron conclusiones y se realizaron ajustes para determinar las tareas finales que se acabarían implementando. Así fue como decidimos implementar un registro de usuarios, la autenticación por correo, las gráficas de las votaciones y la información relevante de las mismas, ya que estos módulos estaban muy relacionados con lo de los demás grupos y la hora de realizar la integración se iban a generar dependencias y conflictos a resolver.

Para estas comunicaciones principalmente utilizamos un servidor de Discord del grupo, donde se establecen fechas para reuniones (tanto en el propio servidor como presenciales) en las que discutimos estos temas y tras las cuales se generaban actas (las cuales se pueden encontrar en el diario de equipo). En este servidor es donde también se pueden encontrar plantillas para los mensajes de los commits, estructura de las issues y nombramiento de ramas. Estas plantillas fueron más tarde añadidas al repositorio del grupo.

En un principio todo este se iba a realizar con Django tanto la parte de backend como la de frontend, sin embargo debido a la decisión del grupo de implementar la interfaz de usuario con Vue.js, nos cambió todos los planes ya que esto suponía una serie de cambios en la configuración del proyecto, el despliegue del frontend y el backend por separado y el tiempo de adaptación a la nueva tecnología.

 Con las tareas a realizar claras faltaba informar al resto de equipos y consensuar aspectos como la gestión de código, incidencias y política de commits. Se ofrecieron varias alternativas a la hora de establecer una política de ramas las cuales fueron sometidas a votación entre todos los grupos y finalmente se decidió usar la política establecida en el diario de equipo, la cual consiste en utilizar una estrategia similar a GitFlow.

Para realizar los test para las diferentes implementaciones se optó por una estrategia de errores conocidos y cobertura CRUD, creando así los diferentes tests unitarios y de vista que se han implementado en el proyecto. Además se realizaron pruebas de sistemas para las  información relevante de las votaciones,además de pruebas de carga en las estadísticas de las votaciones y varias pruebas de interfaz tanto del registro como de las gráficas sin embargo estas al desplegar la aplicación no se pudieron subir.

Ya hemos visto todo lo relacionado con la gestión del repositorio y qué componentes fueron los candidatos a desarrollar, falta ver qué proceso de cambio ha seguido el equipo. Para explicar dicho proceso tendremos en cuenta un hipotético caso de petición de cambio ficticio. Los pasos que se deberían realizar para procesar dicha petición es el siguiente:

* Aprobación de la solicitud: Lo primero que se debe hacer es recibir una solicitud de cambio la cual será estudiada minuciosamente para comprobar el posible impacto que pueda implicar en la aplicación de manera que se pueda decidir sobre si aprobarla o rechazarla si procede. El equipo tiene mucho cuidado viendo los motivos por los que se solicita el cambio para ver si realmente es necesario para continuar con el desarrollo para evitar retrasos por cambios continuos. En caso de finalmente ser aprobada se pasa a la siguiente fase.

* Creación de una issue: Se creará una issue asociada al cambio solicitado y si procede a la épica con la que presente relación. En caso de pertenecer a una épica la rama que se cree para integrar el cambio vendrá de la rama épica correspondiente. Sólo entonces el desarrollador asignado podrá comenzar a incorporar el cambio.

* Aceptación del cambio: Una vez desarrollado pasará una serie de test asociados al cambio realizado para asegurarnos de que la funcionalidad trabaja como se esperaba y se creará una pull request para integrar el cambio en la rama épica. En caso de que la pull request pase el análisis de codacy y no se detecten problemas por parte del revisor, la rama del cambio será mergeada a la rama épica para posteriormente integrarse en develop una vez finalizada la épica a la que pertenece.

* Cierre de épica: cuando la épica se completa se procede a solicitar una pull request para integrar la funcionalidad en la rama develop. Dicha pull request debe ser aprobada por Codacy y por un miembro del equipo, una vez cumpla dichos requisitos se procede a aceptar la pull request permitiendo la integración de esta funcionalidad en develop, donde se activará el workflow para comprobar que los elementos incluidos no rompen la funcionalidad anterior y se puede crear la build.

* Release: cuando hay suficiente funcionalidad en develop se genera una release y se mergea la rama develop a main finalizando con el proceso de cambio en el entorno de producción.

En el siguiente apartado se ofrece un ejemplo de cambio hipotético para poder ver más en detalle todo el proceso descrito anteriormente.



***
### Entorno de desarrollo 

En este apartado, se detallará la información relativa al contexto empleado por el equipo decide-part-pacodelucia-2 para realizar ajustes en el sistema Decide, junto con los pasos fundamentales para la instalación del sistema en la máquina local.

Respecto al entorno de desarrollo, se ha utilizado Python 3.10 en conjunto con las dependencias específicas especificadas en el archivo [requirements.txt](https://github.com/TerryIsmael/decide-part-pacodelucia/blob/develop/requirements.txt):

* Django==4.1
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
* pynose==1.4.8
* python-decouple==3.8

El equipo ha decidido emplear Visual Studio Code debido a las ventajas que ofrece en comparación con otros entornos de desarrollo similares. Este entorno de desarrollo integrado (IDE) destaca por su simplicidad, ya que solo requiere la instalación de las extensiones necesarias para trabajar con Python y otras extensiones útiles que facilitan la colaboración. Estas extensiones han optimizado la programación en tareas asignadas por parejas y han simplificado la resolución de errores al posibilitar la colaboración simultánea de múltiples personas.

En contraste con la versión original de Decide, que solo incluía un backend, la versión de decide-part-pacodelucia incorpora tanto un backend como un frontend, lo cual ha impactado la configuración predeterminada para poner en funcionamiento Decide.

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
      * Creamos nuestro archivo local_settings.py a la altura del archivo [local_settings.example.py](https://github.com/TerryIsmael/decide-part-pacodelucia/blob/develop/decide/local_settings.example.py) creado como referencia para ajustarlo a nuestra propia configuración. Concretamente cambiaremos los sigiuentes campos:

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
      * Utilizamos el archivo [.env.example](https://github.com/TerryIsmael/decide-part-pacodelucia/blob/develop/decide/.env.example) para crear nuestro archivo .env .
3. Ejecutar el proyecto:
      * ./manage.py runserver

Con los cambios mencionados anteriormente su máquina podrá levantar el servidor de decide sin problemas para que pueda ser utilizado.



***
### Propuesta de cambio.

Se propone como ejercicio la creación de un nuevo tipo de estadística que mida el tiempo entre votaciones y que tenga interacción con el módulo Visualizer. Para llevar a cabo esta tarea, se pueden seguir los siguientes pasos:

1. Crear una rama en el repositorio de tipo Epic que contenga todas las ramas relacionadas con la nueva funcionalidad. Esto puede hacerse desde GitHub o ejecutando el comando "git checkout -b rama_nueva".

2. Crear una nueva rama de tipo Feat para añadir las nuevas funcionalidades y los tests. Este proceso es similar al paso 1.

3. Abrir el entorno de desarrollo, se recomienda Visual Studio Code por comodidad.

4. Dentro del entorno, buscar el módulo Visualizer para crear las nuevas clases necesarias para la estadística de tiempo entre votaciones. Estas clases serán esenciales para el nuevo tipo de estadística.

5. Tras crear los módulos, realizar migraciones en la base de datos utilizando los comandos "./manage.py makemigrations" y "./manage.py migrate".

6. Ejecutar "./manage.py runserver" para comprobar que las nuevas estadísticas ya se pueden crear, aunque aún faltan funciones para su correcto funcionamiento.

7. Crear la función en views.py que recoja los datos de la nueva estadística haga las operaciones y pase los resultados al fronted  

8. Crear plantillas HTML para el módulo Visualizer que muestren los resultados de las estadísticas en una tabla simple.

Una vez completadas las funcionalidades, agregar los cambios con "git add .", realizar un commit con "git commit -m "mensaje"" y enviar los cambios al repositorio con "git push".


***
### Conclusiones y trabajo futuro

En conclusión para nuestro equipo decide-part-pacodelucia-2, es relevante destacar la implementación exitosa de todas las funcionalidades, incluido el despliegue, y gestión efectiva del repositorio. Sin embargo, como áreas de mejora, sería beneficioso aumentar el empeño en la gestión de la comunicación con los otros grupos que participaron en el proyecto, ya que se experimentaron dificultades durante el desarrollo y dificultades a la hora de integrarnos con otros equipos debido a esta carencia de comunicación. No obstante, en nuestra opinión, hemos realizado un gran trabajo adaptándonos a nuestros dos equipos compañeros.