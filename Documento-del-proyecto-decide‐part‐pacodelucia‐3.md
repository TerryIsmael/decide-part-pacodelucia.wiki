# Apartados del documento

### Indicadores del proyecto

Miembro del equipo  | Horas | Commits | LoC | Test | Issues | Incremento |
------------- | ------------- | ------------- | ------------- | ------------- | ------------- |  ------------- | 
[Galeano de Paz, Guillermo](https://github.com/guigalde) | 62.5 | 16 | 393 ++    122 -- | 3 | 4| Censos de si o no y paralelización mixnet 
[Pérez Romero, Lucía](https://github.com/Lucperrom) | 64 | 10 |  1,228 ++    751 -- | 11 | 3 | Filtrado de censo, integración con decide-part-pacodelucia1
[Roldán García, Miguel Ángel](https://github.com/Miguel-Angel-Roldan-Garcia) | 71 | 42 | 453 ++ 101 -- | 2 | 16 | Importación/Exportación de censo. Render
[Romero González, Juan](https://github.com/juanrg8) | 63 | 7 |  447 ++ 081 -- | 8 | 6 | Censos con preferencia y reutilización de censo 
[Urquijo Martínez, Álvaro](https://github.com/Alvurqmar) |  |  | |  |  |  Descripción breve
**TOTAL** | 260,5  | 75 | 2521 | 24 | 29 | 

La tabla contiene la información de cada miembro del proyecto y el total de la siguiente forma: 
  * Horas: número de horas empleadas en el proyecto
  * Commits: solo contar los commits hechos por miembros del equipo, no lo commits previos
  * LoC (líneas de código): solo contar las líneas producidas por el equipo y no las que ya existían o las que se producen al incluir código de terceros
  * Test: solo contar los test realizados por el equipo nuevos
  * Issues: solo contar las issues gestionadas dentro del proyecto y que hayan sido gestionadas por el equipo
  * Incremento: principal incremento funcional del que se ha hecho cargo el miembro del proyecto

### Integración con otros equipos

* [decide-part-pacodelucia-1](https://github.com/users/TerryIsmael/projects/2): interfaces, votaciones nuevas e integración del proyecto. Dentro de las interfaces que elabora se encuentra la del censo creando una dependencia con nuestro equipo. 
* [decide-part-pacodelucia-2](https://github.com/users/TerryIsmael/projects/4): el equipo ha realizado diferentes métodos de inicio de sesión para incluir en la solución final del proyecto. 


## Resumen ejecutivo (800 palabras aproximadamente)

## Palabras clave: Censo, filtrado, mixnet, importación, exportación, tests 

El proyecto realizado por el equipo decide-part-pacodelucia-3 durante el desarrollo de la asignatura de EGC se ha centrado en el subsistema de censo:

* Reutilización de censo entre diferentes votaciones
* Grupos en censo para filtrado
* Importación de censo desde excel (F)
* Importación de censo de LDAP (M)
* Exportación de censo (F)
* Censos para votaciones si/no
* Censos para votaciones de preferencia

La única de las tareas propuestas para el subsistema  de  censo que no hemos realizado es la tarea del frontend, tarea asignada al grupo decide-part-pacodelucia-1.

Como tarea añadida que se sale de lo propuesto por la asignatura se encuentra:
* La paralelización de mixnet.

A  continuación se resume cada una de las tareas así como su utilidad:

### *Empezando por el filtrado:*
Se ha añadido una clase llamada UserData donde se recogen atributos como: 
Id del votante, (con el que se relacionan UserData con el usuario así como con el censo), género, estado civil, trabajo, religion, año de nacimiento, país. <br>
Añadir este tipo de atributos consta de considerable importancia ya que las muestras representativas aseguran la inclusión de todos los tipos de individuos en la muestra. Si la muestra carece de representatividad, esta será propensa a sesgos ya sea por raza, género, sociedad, edad o clase social.
Así mismo da la opción de hacer un estudio donde se puedan sacar conclusiones a cerca de si este tipo de características afectan a lo elegido en la votación como pueden ser relaciones entre preferencias políticas y clase social, tecnología y edad, etc.

Una vez se implemente la funcionalidad necesaria para poder crear, actualizar y filtrar por las características, todas ellas se testean antes de subirlo a la épica correspondiente, para asegurarse de que todo lo que se sube a dicha rama funciona correctamente. 

### *A continuación se comentará sobre el apartado de reutilización de censo para votaciones, censos de preferencia y censos de si o no:*

Debido al nuevo tipo de votación, las votaciones de preferencia, se ha propuesto la creación de un nuevo tipo de censo, los censos de preferencia. Al ser un tipo nuevo de votación, es necesario diferenciar los censos para distintos tipos de votaciones, por lo que la creación y uso de estos nuevos censos es necesaria para el uso de estas nuevas votaciones.

Además, con el objetivo de acelerar el proceso de creación de censos, se ha decidido implementar la función de poder reutilizar censos creados para otras votaciones. Gracias a esta funcionalidad, al crear una nueva votación el tiempo empleado en la creación de nuevos censos ha sido reducido considerablemente, y los pasos para esto se simplifican al ser simplemente seleccionar una votación existente y una votación objetivo.

Debido al nuevo tipo de votación, las votaciones de si o no, se ha propuesto la creación de un nuevo tipo de censo, los censos de si o no. Al ser un tipo nuevo de votación, es necesario diferenciar los censos para distintos tipos de votaciones, por lo que la creación y uso de estos nuevos censos es necesaria para el uso de estas nuevas votaciones.

### *Seguidamente se hablará de los apartados relacionados con la importación y exportación:*

Si se usara decide como un sistema real, donde se crean votaciones en las que van a participar potencialmente cientos de personas o más, no sería práctico tener que añadir los usuarios de uno en uno, creando un censo para cada persona. Por este motivo, hemos decidido realizar un proceso de importación y exportación de censos desde diferentes fuentes. Este sistema está centrado en Excel, pero también puede importar desde un servidor LDAP.

Este proceso garantiza que pueda llegar a automatizarse la creación de censos a gran escala en un futuro o incluso la importación de datos desde otros sistemas diferentes a decide, siempre que sus usuarios puedan traducirse de alguna forma a los de decide. Además, se habilita también la opción de reutilizar completamente el censo de una votación, mediante una exportación y más tarde una importación.

### *Para finalizar se explicará sobre los incrementos en el apartado de Mixnet:*
El módulo mixnet teniendo una gran cantidad de tareas CPU-Bond y bucles for en sus métodos, es un buen objetivo para realizar paralelización y optimización. Para ello he hecho uso de la librería de python multiprocessing y del método pool. Usando esto, cada bucle for en el que se ha podido, se ha convertido en un método separado que es llamado por poo.map() haciendo que el argumento que se le pasa se vaya evaluando por el método repartiendo esto en diferentes procesos. Esto deja fuera a dos métodos del archivo mixnet.py cuyos argumentos eran claves de El Gamal y no eran picklable, lo que imposibilita la paralelización.

En las secciones siguientes de este informe, se examinarán minuciosamente los distintos componentes que conforman el sistema Decide. Esto abarcará configuraciones empleadas, procedimientos de desarrollo particulares, enseñanzas adquiridas durante la ejecución del proyecto, y las deducciones resultantes. Este proyecto ha resultado ser una experiencia educativa enriquecedora que instruyó al equipo para aplicar y ampliar sus conocimientos en el ámbito del desarrollo de software, el perfeccionamiento de sistemas preexistentes y la integración continua.


***
### Descripción del sistema (1.500 palabras aproximadamente)

Se expondrá el sistema desarrollado desde una perspectiva funcional y arquitectónica, detallando tanto sus componentes como su relación con otros subsistemas. Se incluirá una sección que enumerará explícitamente los cambios implementados en el proyecto.

En la siguiente sección, nos adentraremos en una descripción del sistema conocido como decide-part-pacodelucia-3. Se abordará su análisis, seguido de una descripción técnica de sus componentes y su dependencia con los demás subsistemas.

Este sistema representa una versión educativa cuya funcionalidad se basa en el voto electrónico, al cual se le han aplicado modificaciones para poner en práctica los conceptos aprendidos en las clases de la asignatura "Evaluación y gestión de la configuración" (EGC). Es relevante destacar que se trata de un software de código libre y público, con su código fuente disponible en GitHub y fundamentado en [agora-voting](https://github.com/agoravoting).

En cuanto a su arquitectura, es destacable que Decide cuenta con módulos independientes conectados mediante una API, lo que brinda la ventaja de no depender exclusivamente de un único lenguaje como Python. Además, permite distribuir la carga en distintas máquinas y paralelizar tareas entre los miembros del equipo. Estos módulos incluyen:

-Base: Módulo principal por defecto del framework de Django, que contiene funcionalidades comunes a los demás módulos. <br>
-Auth: Encargado de gestionar la autenticación de los votantes. Se incluyen la autenticación por email, certificado digital y redes sociales. <br>
-Census: Contiene el censo para añadir a usuarios con votaciones específicas, permitiéndoles acceder y votar. Este a través de UserData opta de caracterícticas propias para el filtrado. También se han añadido nuevos censos para la nuevas votaciones que se mencionan debajo. <br>
-Voting: Crea los votos, originalmente de una única respuesta entre varias opciones. Se han añadido dos nuevos tipos de votación: uno para establecer un orden de preferencia entre opciones y otro con opciones de tipo Sí o No. <br>
-Booth: Responsable de la fase en la que los usuarios emiten su voto. Requiere que estén autenticados y pertenezcan al censo de una votación específica. <br>
-Mixnet: Encargado de la parte criptográfica del sistema, generando una clave compartida entre una red de ordenadores para cifrar votos. Este sistema garantiza el anonimato del votante y previene la manipulación de datos por parte de las autoridades. <br>
-Postproc: Se encarga del recuento de votos para obtener un resultado, aplicando reglas diferentes según el tipo de votación. Por ejemplo, para votos de Sí o No, simplemente cuenta cuántas veces se eligió cada opción, mientras que para votaciones por orden de preferencia, se requiere una función más compleja para asignar puntuaciones según el orden seleccionado por los votantes. <br>
-Visualizer: Un frontend simple que muestra los resultados en una tabla, incluyendo el número de participantes y el resultado de la votación. <br>

Con esto cubrimos los módulos que contiene este sistema y como se puede comprobar, es una arquitectura simple pero que ofrece mucho juego para aprender incrementando funcionalidades, solucionar errores, añadir seguridad y gestionar el código con el equipo.

A partir de ahora, nos centraremos con más detalle en las nuevas funcionalidades añadidas por parte del equipo para este proyecto. 

### *Empezando por filtrado tenemos que:*
Se ha añadido una clase llamada UserData donde se recogen atributos como: 
-Voter_id (id del  votante). Un tipo Positive Integer Field con el que se relacionan UserData con el usuario así como con el censo. <br>
-Gender (género). Un tipo choiceField con las siguientes opciones: "Male" (masculino), "Female" (femenino),  "Non binary" (no binario), "No response" (No responde). <br>
-Civil State (estado civil). Un tipo Choice Field con  las siguientes opciones: "Single" (soltero/a), "Married" (casado/a), "Divorced" (divorciado/a), "Widower" (viudo/a). <br>
-Works (trabajos). Un tipo Choice Field con las siguientes opciones: "Student" (estudiante), "Worker" (trabajador), "Unemployed" (desempleado). <br>
-Religion (religion). Un tipo Choice Field con las siguientes opciones: "Christianity" (cristianismo),"Islamism" (islamismo), "Hinduism" (hinduismo),"Buddhism" (budismo),"Agnosticism" (agnosticismo),"Atheism" (ateísmo),"Other" (otro). <br>
-Born Year (año de nacimiento). Un  tipo Positive Integer con una restricción añadida en el apartado del forms donde no se permite un año que sea 100 años antes que el año actual ni ningún año posterior al año actual. <br>
-Country (país). Un tipo Char Field de máximo 50 caracteres. <br>

Haciendo uso de estos nuevos atributos se han programado método que filtren por estos así como un método para poder crear objetos de tipo UserData y poder actualizarlos.
Los métodos de filtrado devuelven una lista con los usuarios que cumplan con la característica por la que se está filtrando.
Para finalizar se han hecho tests que prueban al 100% todo el código añadido teniendo en cuenta todos los posibles casos.

Este apartado tiene dependencia con el grupo decide-part-pacodelucia-1 ya que ellos se encargan de programar el frontend necesario para poder utilizar el filtrado añadido. 

### *A continuación se comentará sobre el apartado de reutilización de censo para votaciones, censos de preferencia y censos de si o no:*

Al existir un nuevo tipo de votación, ha sido necesario crear un nuevo tipo de censo, los censos de preferencia. Para la creación de los mismos, se ha creado un modelo en el models.py de la aplicación census, mediante una clase llamada CensusPreference, la cual contiene dos atributos, voting_preference_id que hace referencia a la id de la votación de preferencia, y voter_id, que se refiere a la id del votante perteneciente a esa votación. 

Para comprobar la correcta implementación de la clase se han diseñado varios tests, destinados a comprobar si se crean correctamente estos nuevos censos, si la aplicación, como se espera, no permite la creación de censos de preferencia con atributos inválidos (vacíos, demasiado gandes), o la creación de de censos sin estar logueados, sin ser administradores o repitiendo valores ya existentes; además también se comprueba que los censos de preferencia sean eliminados correctamente.

A petición de los miembros del grupo decide-part-pacodelucia-1 que querían hacer un tipo de votación nuevo para votaciones de si o no, decidí hacer un nuevo tipo de censo para estas votaciones. Este nuevo tipo de censo ha sido creado haciendo una nueva versión del censo original en el que se cambiaban aspectos clave de estos para adaptarlo a las necesidades del otro grupo. La clase CensusYesNo contiene dos atributos voter_id y voting_yesno_id, siendo este último el que sirve de relación con las votaciones de si o no hechas por el grupo decide-part-pacodelucia-1.

Para comprobar la correcta implementación de la clase se han diseñado varios tests, destinados a comprobar si se crean correctamente estos nuevos censos, si la aplicación, como se espera, no permite la creación de censos de si o no con atributos inválidos (vacíos, demasiado gandes), o la creación de de censos sin estar logueados, sin ser administradores o repitiendo valores ya existentes; además también se comprueba que los censos de preferencia sean eliminados correctamente.

Además de la creación de censos de preferencia, se ha implementado en la aplicación la funcionalidad que permite la reutilización de censos para que, a la hora de crear nuevas votaciones, no sea necesario crear los censos de uno en uno, sino reutilizar los censos existentes de otras votaciones y agilizar el proceso enormemente. 

Para ello, se ha implementado en el archivo admin.py de la aplicación census, la función reuse_census, dentro de la clase CensusAdmin. Esta función se encarga de, a partir de una selección de censos, y una id de votación, crear nuevos censos para la votación con la id seleccionada. Además, se ha creado en el archivo views.py, una función que permite que, accediendo al enlace ‘census/census-reuse/’ se pueda realizar esto de forma más cómoda, seleccionando una id de votación de la cual se quieren reusar los censos, y una id de votación para la cual quieren crearse estos censos, de forma que se recorren todos los censos de la votación origen y por cada uno se crea uno nuevo para la votación destino.


### *Seguidamente se expondrá en detalle los apartados relacionados con la importación y exportación:*

Para agilizar la creación de los censos, se ha creado un sistema de importación y exportación centrado en Excel. En concreto, se soportan archivos xlsx y xls en cuanto a la importación, y el archivo generado de la exportación se guardará como xlsx. 

La estructura del archivo contiene 2 columnas y tantas filas como censos contenga. Las cabeceras de las columnas serían: voting_id, voter_id. Tanto importación como exportación usan esta misma estructura de la hoja de cálculo.

Se podrá exportar el censo completo de la aplicación, o bien sólo el de votaciones individuales, para realizar esta distinción se añadirá la Id de la votación a exportar a la ruta de acceso.

Además, se ha realizado la importación sobre un servidor LDAP. Si se proveen los datos de acceso a un servidor LDAP accesible en red, el sistema podrá listar los usuarios que existan en la estructura de directorios siguiente: ‘dc=decide,dc=org’. Hay que tener en cuenta que los usuarios deberán ser de clase ‘inetOrgPerson’ y su uid será la id del usuario correspondiente dentro de decide. El listado de usuarios contiene sólo los cn de cada usuario detectado en el servidor.

Para importar a un usuario de LDAP como censo a una votación, se mandará una request con el id de la votación y el cn del usuario. Acto seguido se buscará el id del usuario y se creará un censo para esa votación. Esta operación acepta una lista de cns e importa todos ellos.

### *Para finalizar se explicará sobre los incrementos en el apartado de Mixnet:*

Se ha realizado la optimización del módulo mixnet mediante paralelización de los métodos contenidos en este. Para realizar la paralelización he usado la clase Pool() de la librería multiprocessing de python. El uso es simple, usar pool.map( function, args) en la función se debe poner el código a ejecutar en paralelo, y en args un iterable con los argumentos que se deben ir pasando al código a paralelizar. En la práctica, para aplicar esto, he usado el código de los bucles for en los que se debiera hacer. Este código se pasa a un método nuevo, este recibirá el nombre del método original terminado en _worker. Y como argumentos se le pasarán los datos que use que estén inicializados fuera del bucle. Esto presenta un pequeño problema, pool.map() solo permite que se le pase un único iterable como argumento. Para solucionar esto, simplemente incluyo tuplas en caso de ser necesario. Por ejemplo, si el worker necesita una lista de strings y dos integers, los cuales son iguales en todas las ejecuciones del bucle dentro de una misma llamada, convierto esto a una lista de tuplas de (string, integer1, integer2) y las separo dentro del worker.

Para comprobar esta funcionalidad, al ser una refactorización, he considerado necesario que pasara los tests existentes para este módulo, pero además, consideraba necesario comprobar las velocidades de ejecución ya que el objetivo es paralelizar. Ante esto surge un problema, con las limitaciones técnicas de las máquinas virtuales, el manejo de procesos y núcleos ralentizaba mucho la ejecución, además de no aportar tanto beneficio. Para compensar esto, he hecho un workflow que solo en los pushes a ramas relacionadas con la paralelización (es decir que sean de la épica 12) realiza todo lo necesario para al final ejecutar los tests de mixnet. Para que el resultado de los tests sean visibles, he tenido que cambiar la información de stderr que es la salida estándar del comando time a stdout.

***
### Visión global del proceso de desarrollo (1.500 palabras aproximadamente)

En esta sección, se proporcionará una visión general del proceso seguido y las herramientas utilizadas durante el desarrollo del proyecto. El equipo siguió un proceso guiado, basándose en las pautas ofrecidas por la asignatura. Al elegir el nivel de dificultad, se procedió a buscar módulos interesantes que permitieran una carga de trabajo esperada para la asignatura. Una vez identificados los módulos y los cambios a realizar, el equipo se comunicó con los otros dos grupos para coordinar actividades y determinar cómo generar dependencias de integración entre los grupos, ya que esto es crucial para comprender y practicar el proceso de integración continua. De esta reunión se extrajeron conclusiones y se realizaron ajustes para determinar las tareas finales a implementar. Así, el equipo decidió crear nuevos censos para las votaciones creadas por el grupo decide-part-pacodelucia-1, filtrado de censo, importación y exportación de censo, y paralelilzación de alguna de las funciones de mixnet.

Con las tareas definidas, era necesario informar a los demás equipos y consensuar aspectos como la gestión de incidencias, cambios, ramas y la gestión del código así como la política de commits.

**En cuanto a la gestión de incidencias:**
Para gestionar las incidencias usamos issues dentro de github.
Seguirán una plantilla donde se incluirá: Descripción breve, configuración utilizada, lugar del fallo (módulo), pasos para reproducirlo e información adicional, si procede.
Se puntuará la prioridad con un número de 1 a 5.
Se asignará un tipo a la indicencia: BUG, FEAT, INTERFACE, INTEGRATION, para bug, funcionalidad, interfaz de usuario ó integración, respectivamente.

**En cuanto a la gestión de cambios:** Se usarán issues de github, con una estructura similar a las incidencias. Se incluirá: Descripción breve, configuración a utilizar, lugar del cambio y cómo se planea hacer. Una vez tenemos la solicitud el proceso continuaría de la siguiente forma:

* Aprobación de la solicitud: lo primero que se debe hacer es recibir una solicitud de cambio la cual será estudiada minuciosamente para comprobar el posible impacto que pueda implicar en la aplicación de manera que se pueda decidir sobre si aprobarla o rechazarla. El equipo tiene mucho cuidado viendo los motivos por los que se solicita el cambio para ver si realmente es necesario para continuar con el desarrollo para evitar retrasos. Una vez se ha analizado la petición se llega a un consenso con los integrantes del equipo y si el cambio tuviese una gran trascendencia también necesitaría la aprobación de aquellos grupos afectados. En caso de finalmente ser aprobada se pasa a la siguiente fase.

* Creación de una issue: Se crea una issue asociada al cambio solicitado, vinculándola a la épica correspondiente si es necesario. Si pertenece a una épica, la rama que se cree para integrar el cambio provendrá de la rama épica correspondiente. Solo entonces el desarrollador asignado puede empezar a incorporar el cambio.

* Aceptación del cambio: una vez desarrollado pasará una serie de test asociados al cambio realizado para asegurarnos de que la funcionalidad trabaja como se esperaba y se creará una pull request para integrar el cambio en la rama épica. En caso de que la pull request pase el análisis de codacy y no se detecten problemas por parte del revisor, la rama del cambio será mergeada a la rama épica.

* Cierre de épica: cuando la épica se completa se procede a solicitar una pull request para integrar la funcionalidad en la rama develop. Dicha pull request debe ser aprobada por Codacy y por un miembro del equipo, una vez cumpla dichos requisitos se procede a aceptar la pull request permitiendo la integración de esta funcionalidad en develop. Una vez aquí se activará el workflow para comprobar que los elementos incluidos no rompen la funcionalidad anterior y se puede crear la build.

* Release: cuando hay suficiente funcionalidad en develop se genera una release y se mergea la rama develop a main finalizando con el proceso de cambio en el entorno de producción.

**En cuanto a la gestión de ramas**
Para realizar el branching usamos un sistema similar a git-flow con una jerarquía en la que se tiene la rama main y develop como ramas principales. Un nivel por debajo tenemos las ramas de las épicas y en el nivel más bajo, ramas por features. El proceso de subir cambios se hace así:
feature branch->epic branch->develop->main
Estos merges se realizan mediante pull request que deben ser aprobadas por otros compañeros diferentes a los que la crean así como pasar el test de Codacy y los tests propios que comprueben el correcto funcionamiento del código.

**En cuanto a la gestión del código y la política de commits:**
Para gestionar el código usamos: Un repositorio de github
Para gestionar el desarrollo del código usamos: Gitflow, Issues, Ramas por épica y por tareas, Versionado, Github actions -> Tests y coverage

El commit sigue la siguiente estructura: tipo: asunto #id cuerpo, donde los posibles tipos son: feat, fix, reserarch, refactor, docs, test, conf, other. 
Las siete reglas a usar para el mensaje de commit de git:

● Separa el título del cuerpo con una línea en blanco <br>
● Limita título a 50 caracteres <br>
● No termines el título con un punto <br>
● Utiliza el modo imperativo en el título <br>
● Limita el cuerpo a 72 caracteres <br>
● Utiliza el cuerpo para explicar qué, por qué y cómo. El cuerpo es opcional. <br>
Ejemplo -> conf: Actualizado docker-compose.yml #1


**Con las políticas establecidas, se procedió a la asignación de tareas del equipo decide-part-pacodelucia-3:** <br>
Guillermo Galeano de Paz -> Censo de votaciones de preferencia, paralelización de Mixnet <br>
Lucía Pérez Romero -> Filtrado de censo, integración con decide-part-pacodelucia1 <br>
Miguel Ángel Roldán García -> Importación de censo en LDAP, excel y exportación, despliegue con render. <br>
Juan Romero González -> Reutilización de censo para diferentes votaciones <br>
Álvaro Urquijo Martínez -> En un principio se iba a encargar del censo de votaciones si/no, una vez abandonó el proyecto esta tarea se reasignó a Juan Romero. <br>

**Una vez establecido el reparto de tareas se redactó la estrategia a seguir para el testing:** <br>
-Principalmente test unitarios. <br>
-Se buscará conseguir un coverage de pruebas de al menos un 80%. <br>
Pruebas a realizar: Testing de filtrado de censo según características del mismo como género, edad, estado civil… Para los censos nuevos para diferentes tipos de votación utilizamos las pruebas ya existentes para census modificando algunos elementos. Y en el caso de las pruebas de Mixnet:
comprobar los tiempos de ejecución del mismo suit de pruebas para el código de ejecución en serie y en paralelo. Se debe tener en cuenta que la paralelización puede resultar más lenta por ejecutarse en una máquina virtual con recursos muy limitados. A pesar de esto se considera que las tareas realizadas en este módulo son “CPU-bound tasks” por lo que teóricamente se benefician mucho de la paralelización y en una máquina con mayor potencia si supondría una mejora notable.

Después del reparto y la estrategia de testing, se crearon rápidamente las issues en GitHub y comenzó el desarrollo. Durante la implementación, surgieron diversas incidencias y dificultades, especialmente relacionadas con la integración con otros grupos, que implicó la modificación de varios archivos del proyecto, más concretamente, aquellos dentro de la carpeta census. <br>

**Esto resultó en dos lecciones aprendidas:** <br>
-La primera es una mejor comunicación entre los grupos implicados ya que al no haber organizado con antelación cómo iban a desarrollar sus tareas cada parte esto provocó que a la hora de hacer la integración fuesen incompatibles teniendo que reescribir gran parte del código. <br>
-La segunda es empezar con la integración con mayor antelación, siendo esta en concreto escasos días antes de la entrega provocó estrés en los integrantes.

**Así mismo también cabe destacar algunos aspectos positivos del equipo:** <br>
-Asignación de tareas de forma equitativa. <br>
-Se ha fomentado el trabajo en equipo. <br>
-Nos hemos adaptado correctamente a decide y el uso de django. <br>


***
### Entorno de desarrollo (800 palabras aproximadamente)

En esta sección se detallará el entorno empleado por el equipo decide-part-pacodelucia-3 para implementar modificaciones en Decide, así como los pasos necesarios para instalar el sistema en la propia máquina.

En cuanto al entorno de desarrollo, se ha empleado Python 3.10 junto con las dependencias específicas detalladas en el archivo [requirements.txt](https://github.com/TerryIsmael/decide-part-pacodelucia/blob/develop/requirements.txt):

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

Como entorno de desarrollo integrado (IDE), el equipo optó por utilizar Visual Studio Code debido a las ventajas que ofrece en comparación con otros IDE similares. Este IDE se destaca por su simplicidad, ya que solo es necesario instalar las extensiones necesarias para trabajar con Python y otras extensiones útiles para facilitar el trabajo colaborativo. Estas extensiones han permitido programar de manera más ágil en tareas asignadas por parejas, además de simplificar la resolución de errores al posibilitar la colaboración simultánea de múltiples personas. La versión original de Decide solo incluía un backend, mientras que la versión de decide-part-pacodelucia incorpora tanto un backend como un frontend, lo que ha afectado la configuración predeterminada para poner en marcha Decide.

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
### Propuesta de cambio
Se propone añadir estadísticas con las que se puede analizar en profundidad las votaciones según las características añadidas al usuario. De esta forma  se podrían hacer estudios sociales mediante el uso de la plataforma de decide.


***
### Conclusiones y trabajo futuro
En cuanto a las conclusiones, es relevante destacar el notable desempeño del equipo, logrando la implementación exitosa de todas las funcionalidades, incluido el despliegue, y gestionando efectivamente el repositorio. Sin embargo, como áreas de mejora, sería beneficioso hacer hincapié en la gestión de la comunicación con los otros grupos que participaron en el mismo proyecto, ya que se experimentaron dificultades durante el desarrollo debido a falta de comunicación con algunos miembros. A pesar de estos desafíos, consideramos que se ha logrado un avance significativo que se ajusta a lo propuesto al principio del proyecto.