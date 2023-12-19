# Apartados del documento

### Indicadores del proyecto

Miembro del equipo  | Horas | Commits | LoC | Test | Issues | Incremento |
------------- | ------------- | ------------- | ------------- | ------------- | ------------- |  ------------- | 
[Alcobendas Santos, José Javier](https://github.com/JoseJavierAlcobendas) | 42:40:00 | 31 | 483  | 8 | 3 | Registro de usuarios y página de registro
[Lorenzo Casas, Angel](https://github.com/anglorcas) | 32:16:42 | 13 | 268 | 6 | 6 | Estudio de datos 
[Ruiz Aguilar, Pedro Jesús](https://github.com/PedroRuizAguilar) | 35:20:34 | 13 | 226  | 6 | 9 | Estadística de votación
[Ruiz Jurado, Ismael](https://github.com/IsmaelRuizJurado) | 31:30:45 | 12 | 118  | 6 | 4 | Estadística de votación 
[Sánchez San José, Iván](https://github.com/Yuuta094) | 33:50:02 | 22 | 304 | 6 | 6 | Pintado de gráficas
[Sosa Corral, Alejando](https://github.com/AleSosa13) | HH | 13 | 321 | 6 | 3 | Registro de usuarios y página de registro
**TOTAL** | tHH  | tXX | tYY | tZZ | tII | Descripción breve |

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
### Descripción del sistema (1.500 palabras aproximadamente)

----
Se explicará el sistema desarrollado desde un punto de vista funcional y arquitectónico. Se hará una descripción tanto funcional como técnica de sus componentes y su relación con el resto de subsistemas. Habrá una sección que enumere explícitamente cuáles son los cambios que se han desarrollado para el proyecto.
----



***
### Visión global del proceso de desarrollo (1.500 palabras aproximadamente)

----
Debe dar una visión general del proceso que ha seguido enlazándolo con las herramientas que ha utilizado. Ponga un ejemplo de un cambio que se proponga al sistema y cómo abordaría todo el ciclo hasta tener ese cambio en producción. Los detalles de cómo hacer el cambio vendrán en el apartado correspondiente.
----


***
### Entorno de desarrollo (800 palabras aproximadamente)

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