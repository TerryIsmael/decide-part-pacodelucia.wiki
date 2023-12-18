
# decide-part-pacodelucia-1

* Grupo 3
* Curso escolar: 2023/2024
* Asignatura: Evolución y gestión de la configuración
## Miembros del grupo: 
* [Arriaza Arriaza, Daniel](https://github.com/darkgigi)
* [Barrera García, Ismael](https://github.com/TerryIsmael) 
* [González Castillero, Rafael](https://github.com/rafgoncas1) 
* [Márquez Soldán, María](https://github.com/marmarsol4)
* [Morato Navarro, Juan Carlos](https://github.com/juamornav3)
* [Morato Navarro, Olegario ](https://github.com/olemornav)

# Resumen de total de reuniones empleadas en el equipo
* Total de reuniones: 2
* Total de reuniones presenciales: 0
* Total de reuniones virtuales: 2
* Total de tiempo empleado en reuniones presenciales: 0
* Total de tiempo empleado en reuniones virtuales: 4

# Actas de acuerdos de las reuniones en las que se tomaron decisiones importantes
## ACTA 2023-01

* ### Asistentes: Daniel Arriaza Arriaza, Ismael Barrera García, Rafael González Castillero, María Márquez Soldán, Juan Carlos Morato Navarro y Olegario Morato Navarro.
* ### Acuerdos tomados:
  * ### Acuerdo 2023-01-01: La gestión de código del repositorio se hará conforme se describe a continuación:
    * #### Para tablero de GitHub (decide-part-pacodelucia-X) para que sigamos todos el mismo formato: 

    * Cada equipo tiene su propio tablero, va a servir para todos los milestones. 
    * Nomenclatura de este tipo:
      *  [GX] Id Descripción_sin_verbo
      *  X es el grupo de Paco de Lucía, para identificar en la sección de issues bien qué tareas son de cada grupo
      *  Id el que decidido internamente
      * Tipos: Epic o Feat. Se ponen mediante labels de GitHub con ese valor

    * #### Ejemplo:
    * [G1] 1 Interfaz mejorada para votar (pongamos que en Github se le pone la id #1, con label Epic)
    * [G1] 1.01 Enrutamiento (pongamos que en Github se le pone la id #2, con label Feat)

    * #### Nomenclatura de ramas:
    * TipoRama/IdGitHub-NombreIssue
    * Tipo de ramas: Epic, Feat, Hotfix

    * #### Ejemplo:
    * Epic/1-Interfaz mejorada para votar
    * Feat/2-Enrutamiento

    * Reaccionad si estáis de acuerdo y si no os parece, dad vuestra propuesta completa. El M2 es la semana que viene y deberíamos empezar ya porque hay que llevar un 60% de las funcionalidades hechas de cada grupo.

  * ### Acuerdo 2023-01-02: Para la gestión de commits se seguirá el formato propuesto a continuación:
    * #### La estructura es --> tipo: asunto #id
    * cuerpo
      * tipo
      * feat (nueva funcionalidad)
      * fix (corrección de bugs)
      * research (incorporación de código experimental, puede ser no funcional)
      * refactor (refactorización de código)
      * docs (actualización de documentación)
      * test (incorporación o modificación de tests)
      * conf (modificación de archivos de configuración)
      * other (por si hay algo que no encaje)

      * asunto
      * Consiste en una breve descripción del problema que se ha tratado y que debe de comenzar con un verbo en participio. 
      * Se referenciará la issue correspondiente (en caso de existir) tal que: `#<ID_issue>`

      * cuerpo (opcional)
      * Se utilizará en caso de que el asunto no sea suficientemente descriptivo.

      * Ejemplo
      * conf : Actualizado docker-compose.yml #1
      
  * ### Acuerdo 2023-01-03: La gestión de incidencias seguirá el formato propuesto en la siguiente plantilla:
    * Nombre de la issue: CI-[Tipo]-Descripción_breve
    * Debe ser único. 
    * Descripción: 
    * Descripción breve del fallo.
    * Configuración utilizada.
    * Lugar del fallo o cambio (módulo). 
    * Pasos para reproducirlo para fallos.
    * Información adicional, si procede.
    * Prioridad de la incidencia: 1 – 5
    * Estado en la que se encuentra: 
    * Abierto
    * En progreso
    * Revisión
    * Cerrada
    * Tipo de incidencia [Solo va en el título]:
    * Bugs: BUG
    * Solicitudes de funcionalidad: FEAT
    * Problemas de interfaz de usuario: INTERFACE
    * Problemas de integración: INTEGRATION
    * Rol:
    * Programador
    * DevOps
    * Tester
 

## ACTA 2023-02
* ### Asistentes: Daniel Arriaza Arriaza, Ismael Barrera García, Rafael González Castillero, María Márquez Soldán, Juan Carlos Morato Navarro y Olegario Morato Navarro.
* ### Acuerdos tomados:
  * ### Acuerdo 2023-02-01: las tareas a realizar quedan repartidas de la siguiente forma:
    * Implementar una interfaz mejorada con tecnología javascript moderna,
    * React, angular, etc. (M) para votar (podemos añadir la interfaz de votación si / no y preferencia) 
    *  Subtareas:
       *  Crear el enrutamiento y las funciones asociadas - Dani
       *  Crear la página web, implementar reactividad - Rafa
    * Implementar una interfaz mejorada con tecnología javascript moderna, React, angular, etc. (M) para administración  - María / Ismael
    * Subtareas:
      * Crear el enrutamiento y las funciones asociadas
      * Crear la página web, implementar reactividad

    * Definición/Administración Votación Sí/No (M) - Olegario
    * Definición/Administración Votación por preferencia, definir una ordenación (M) - JC
    * URL de votación configurable/personalizable - Rafa  