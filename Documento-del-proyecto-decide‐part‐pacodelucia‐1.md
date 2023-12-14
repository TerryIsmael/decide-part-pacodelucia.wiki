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

En este primer apartado se proporciona un resumen del trabajo realizado por el equipo decide-part-pacodelucia-1 durante el desarrollo de la asignatura de EGC. En dicho proyecto se intenta simular y conocer el proceso de integración continua realizando cambios en el proyecto Decide, un pequeño sistema de votaciones desarrollado en el framework de Django. Para simular esta integración continua se han integrado cambios dependientes de otros dos grupos, decide-part-pacodelucia-2 y decide-part-pacodelucia-3, compartiendo un mismo repositorio y vigilando los cambios que se han ido realizando.  

Durante el desarrollo del proyecto, se ha puesto un especial énfasis en mejorar el sistema Decide mediante la implementación de nuevas características y funcionalidades, en colaboración con dos equipos adicionales. Uno de nuestros aportes destacados  introduce un nuevo frontend utilizando la tecnología Vue. Este frontend se diseñó principalmente para gestionar el panel de administrador, que anteriormente se basaba en el propio panel de Django.

Adicionalmente, se han incorporado dos tipos de votaciones. El primero consiste en votaciones de respuesta Sí/No, proporcionando una opción clara y directa para los votantes. El segundo tipo implica votaciones por preferencia, permitiendo a los votantes ordenar las opciones según sus preferencias. Este enfoque permite luego calcular un ranking de las opciones ofrecidas.

El uso de Vue ha permitido añadir reactividad a la interfaz y permite mayor accesibilidad para el administrador a la hora de gestionar los diferentes componentes presentes en Decide. Para las votaciones se ha optado por crear nuevos modelos desde 0 debido a las pequeñas diferencias que contenían con respecto a las votaciones normales, teniendo que realizar cambios en el proceso de votación, posprocesado, creación, tipos de preguntas, etc.

Estas mejoras y añadidos no solo amplían la funcionalidad del sistema Decide, sino que también enriquecen la experiencia del usuario al proporcionar opciones más flexibles y accesibles.

Gracias a este proyecto el equipo ha podido conocer los diferentes procesos que involucran a la integración continua vistos durante el desarrollo de la asignatura de EGC, además de haber conseguido ofrecer propuestas que se salen un poco de lo presentado en clases al separar el frontend del backend llevando en realidad la integración de dos proyectos.

### Descripción del sistema (1.500 palabras aproximadamente)
Se explicará el sistema desarrollado desde un punto de vista funcional y arquitectónico. Se hará una descripción tanto funcional como técnica de sus componentes y su relación con el resto de subsistemas. Habrá una sección que enumere explícitamente cuáles son los cambios que se han desarrollado para el proyecto. 

### Visión global del proceso de desarrollo (1.500 palabras aproximadamente)
Debe dar una visión general del proceso que ha seguido enlazándolo con las herramientas que ha utilizado. Ponga un ejemplo de un cambio que se proponga al sistema y cómo abordaría todo el ciclo hasta tener ese cambio en producción. Los detalles de cómo hacer el cambio vendrán en el apartado correspondiente. 

### Entorno de desarrollo (800 palabras aproximadamente)
Debe explicar cuál es el entorno de desarrollo que ha usado, cuáles son las versiones usadas y qué pasos hay que seguir para instalar tanto su sistema como los subsistemas relacionados para hacer funcionar el sistema al completo. Si se han usado distintos entornos de desarrollo por parte de distintos miembros del grupo, también debe referenciarlo aquí. 

### Ejercicio de propuesta de cambio
Se presentará un ejercicio con una propuesta concreta de cambio en la que a partir de un cambio que se requiera, se expliquen paso por paso (incluyendo comandos y uso de herramientas) lo que hay que hacer para realizar dicho cambio. Debe ser un ejercicio ilustrativo de todo el proceso de evolución y gestión de la configuración del proyecto. 

### Conclusiones y trabajo futuro
Se enunciarán algunas conclusiones y se presentará un apartado sobre las mejoras que se proponen para el futuro (curso siguiente) y que no han sido desarrolladas en el sistema que se entrega