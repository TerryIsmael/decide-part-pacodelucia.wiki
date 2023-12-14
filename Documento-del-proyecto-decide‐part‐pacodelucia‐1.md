# Apartados del documento

### Indicadores del proyecto

Miembro del equipo  | Horas | Commits | LoC | Test | Issues | Incremento |
------------- | ------------- | ------------- | ------------- | ------------- | ------------- |  ------------- | 
[Arriaza Arriaza, Daniel](https://github.com/darkgigi) | HH | XX | YY | ZZ | II | Descripción breve 
[Barrera García, Ismael](https://github.com/TerryIsmael) | HH | XX | YY | ZZ | II | Descripción breve 
[González Castillero, Rafael](https://github.com/rafgoncas1) | HH | XX | YY | ZZ | II | Descripción breve
[Márquez Soldán, María](https://github.com/marmarsol4) | HH | XX | YY | ZZ | II | Descripción breve 
[Morato Navarro, Juan Carlos](https://github.com/juamornav3) | 82 | 26 | 1257 | 06 | 02 | Implementación para modelo de votaciones por preferencia 
[Morato Navarro, Olegario](https://github.com/olemornav) | 80 | 24 | 1149 | 06 | 01 | Implementación de modelo para votaciones Sí/No  
**TOTAL** | tHH  | tXX | tYY | tZZ | tII | Descripción breve 

La tabla contiene la información de cada miembro del proyecto y el total de la siguiente forma: 
  * Horas: número de horas empleadas en el proyecto
  * Commits: solo contar los commits hechos por miembros del equipo, no lo commits previos
  * LoC (líneas de código): solo contar las líneas producidas por el equipo y no las que ya existían o las que se producen al incluir código de terceros
  * Test: solo contar los test realizados por el equipo nuevos
  * Issues: solo contar las issues gestionadas dentro del proyecto y que hayan sido gestionadas por el equipo
  * Incremento: principal incremento funcional del que se ha hecho cargo el miembro del proyecto

### Integración con otros equipos

* [decide-part-pacodelucia-2](https://github.com/nombredeusuariodegithub): el equipo ha realizado diferentes métodos de inicio de sesión para incluir en la solución final del proyecto. 
* [decide-part-pacodelucia-3](https://github.com/nombredeusuariodegithub): la integración realizada se basa en la dependencia entre la funcionalidad de censo y nuestras interfaces y votaciones nuevas. 


## Resumen ejecutivo (800 palabras aproximadamente)

## Palabras clave:

# Integración continua, sistema de votos, desarrollo, frontend, workflow, arquitectura

El proyecto realizado por el equipo decide-part-pacodelucia-1 durante el desarrollo de la asignatura de EGC ha sido un ejercicio integral que abarcó desde la simulación del proceso de integración continua hasta la mejora sustancial del sistema Decide, un sistema de votaciones basado en el framework Django. Este informe proporciona un resumen detallado de las contribuciones y logros del equipo en este proyecto.

Uno de los aspectos clave del proyecto fue la simulación de la integración continua, donde se integraron cambios de otros dos grupos, decide-part-pacodelucia-2 y decide-part-pacodelucia-3, ambas mencionadas anteriormente en este mismo documento. La coordinación de múltiples equipos en un mismo repositorio es un desafío, pero el equipo logró mantener una comunicación fluida y eficiente con ambos grupos, asegurando así el cumplimiento de los objetivos establecidos.

En cuanto al desarrollo del sistema Decide, el equipo se centró en mejorar sus funcionalidades. Una contribución destacada fue la implementación de un nuevo frontend utilizando la tecnología Vue. Este frontend, diseñado principalmente para el panel de administrador, introdujo la separación entre el backend y el frontend como dos proyectos independientes que deben interactuar para garantizar un funcionamiento óptimo. La decisión de utilizar Vue proporcionó reactividad a la interfaz, mejorando la experiencia del administrador al gestionar los diversos componentes presentes en Decide.

Además, se incorporaron dos tipos de votaciones para enriquecer las opciones disponibles en el sistema. Dichas votaciones son las votaciones de respuesta Sí/No, que ofrecen una opción clara y directa para los votantes, y las votaciones por preferencia las cuales permiten a los usuarios ordenar las opciones según sus preferencias, lo que luego permite representar los resultados como un ranking de las opciones presentadas. Estos añadidos no solo ampliaron la funcionalidad del sistema Decide, sino que también mejoraron la experiencia del usuario al proporcionar opciones más flexibles y accesibles.

La implementación del frontend con Vue implicó varios problemas de configuración para lograr que los test se comunicaran con ambos proyectos y además conseguir el correcto funcionamiento del workflow.Para las votaciones el equipo se vió obligado a la creación de nuevos modelos desde cero debido a las pequeñas diferencias con respecto a las votaciones normales. Este enfoque requirió cambios en diversos aspectos del proceso de votación, postprocesado, creación, tipos de preguntas, entre otros. A pesar de los desafíos, el equipo logró llevar a cabo estas modificaciones de manera efectiva, demostrando habilidades técnicas y capacidad para abordar problemas complejos.

Adicionalmente, el proyecto permitió al equipo adquirir un conocimiento profundo de los procesos relacionados con la integración continua, una habilidad valiosa en el desarrollo de software. La separación del frontend y el backend, llevando a cabo la integración de dos proyectos, representó una propuesta innovadora que se aparta de las convenciones presentadas en clases, mostrando la capacidad del equipo para pensar creativamente y aplicar conceptos aprendidos de manera práctica.

En los siguientes apartados de este documento, se explorarán en detalle los diferentes elementos que componen el sistema Decide, incluyendo configuraciones utilizadas, procesos de desarrollo específicos, lecciones aprendidas durante el proyecto, y conclusiones extraídas. Este proyecto ha sido una experiencia educativa valiosa que ha permitido al equipo aplicar y ampliar sus conocimientos en el desarrollo de software, integración continua y mejora de sistemas existentes.

### Descripción del sistema (1.500 palabras aproximadamente)
En el siguiente apartado, abordaremos de manera detallada una posible descripción del sistema en el que se ha estado tabajando como decide-part-pacodelucia-3. Para ello, se explicará el sistema desde un punto funcional y arquitectónico, seguido de una descripción técnica de sus componentes, terminando con la relación de los mismos con el resto de subsistemas.

El sistema es una versión eductiva cuya funcionalidad está basada en el voto electrónico, al cual se le han aplicado cambios para practicar lo visto en clases de la asignatura "Evaluación y gestión de la configuración"(EGC). Cabe destacar de que se trata de un software libre y público con código disponible en github y está basado en [agora-voting](https://github.com/agoravoting).

En su arquitectura, podemos destacar que decide cuenta con módulos independientes conectados mediante API, lo cual nos permite no depender de un solo lenguaje com Python, además de darnos la posibilidad de distribuir la carga en diferentes máquinas y paralelizar tareas entre los miembros del equipo. Dichos módulos son los siguientes:
* base: se trata del módulo principal por defecto del framework de Django.
* auth: en él, se guardan los autores de los votos.
* census: contiene el censo para añadir a usuarios con votaciones concretas para que puedan acceder y votar.
* voting: En este módulo se crean los votos, por defecto los votos eran de una única respuesta a elegir entre varias opciones, pero se han añadido dos nuevos tipos de votación, uno para colocar un orden de preferencia entre las opciones, y otro con opciones del tipo Si o No.
* booth: Se encarga de la parte en la que se realiza el voto por parte de los usuarios. Se requiere estar logueado y pertenecer al censo de una votación concreta.
* mixnet: Se encarga de la parte criptográfica del sistema. 
* postproc: se encarga del recuento de los votos para obtener un resultado.
* Visualizer: es un frontend simple, para mostrar en una tabla los resultados, tales como el número de participantes o el propio resultado de la votación.

Con esto cubrimos los módulos que contiene este sistema y como se puede comprobar, es una arquitectura simple pero que ofrece mucho juego para aprender añadiendo funcionalidades y gestionar el código con el equipo.

### Visión global del proceso de desarrollo (1.500 palabras aproximadamente)
Debe dar una visión general del proceso que ha seguido enlazándolo con las herramientas que ha utilizado. Ponga un ejemplo de un cambio que se proponga al sistema y cómo abordaría todo el ciclo hasta tener ese cambio en producción. Los detalles de cómo hacer el cambio vendrán en el apartado correspondiente. 

### Entorno de desarrollo (800 palabras aproximadamente)
Debe explicar cuál es el entorno de desarrollo que ha usado, cuáles son las versiones usadas y qué pasos hay que seguir para instalar tanto su sistema como los subsistemas relacionados para hacer funcionar el sistema al completo. Si se han usado distintos entornos de desarrollo por parte de distintos miembros del grupo, también debe referenciarlo aquí. 

### Ejercicio de propuesta de cambio
Se presentará un ejercicio con una propuesta concreta de cambio en la que a partir de un cambio que se requiera, se expliquen paso por paso (incluyendo comandos y uso de herramientas) lo que hay que hacer para realizar dicho cambio. Debe ser un ejercicio ilustrativo de todo el proceso de evolución y gestión de la configuración del proyecto. 

### Conclusiones y trabajo futuro
Se enunciarán algunas conclusiones y se presentará un apartado sobre las mejoras que se proponen para el futuro (curso siguiente) y que no han sido desarrolladas en el sistema que se entrega