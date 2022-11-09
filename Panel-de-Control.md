---
Title: Panel de Control (Dashboard)
---

Al entrar en el módulo DataScribe, el Panel de Control (Dashboard) será la primera estación visible de DataScribe. El Panel de Control permite explorar los proyectos existentes, agregar un nuevo proyecto y continuar trabajando en un proyecto ya iniciado.

En la parte superior derecha de la página hay dos botones. Explorar proyectos (browse projects) lo llevará a la página de exploración del proyecto. Agregar nuevo proyecto (add new project) iniciará el proceso de agregar un nuevo proyecto.

El panel de control tiene dos áreas de contenido: una tabla con listado de títulos bajo el encabezado "Mis proyectos", que incluye los proyectos en los que el usuario ha sido agregado con algún rol específico; y una tabla con un listado que incluye todos los proyectos de DataScribe.

> [[/images/dsDash_main.png|DataScribe dashboard with two sections. On the left is "My Projects" with one project called "Account books". On the right is "All Projects" listing the Account book projects and another called "test".]]

## Mis Proyectos

El área de mis proyectos muestra una tabla para cada proyecto creado por el usuario, y también los proyectos en los que el usuario ha sido agregado como revisor o transcriptor. Las opciones visibles en Mis Proyectos dependen de el rol asignado al usuario en los proyectos de DataScribe. Los roles pueden ser: propietario (owner), revisor (reviewer), y transcriptor (transcriber).

El encabezado de cada tabla muestra el nombre de cada proyecto, seguido del rol asignado al usuario entre paréntesis. Por ejemplo, el título de un proyecto denominado "Proyecto de Datos Estructurados” está acompañado del rol del usuario entre paréntesis “(propietario/revisor)"; un proyecto titulado "Registros del Censo”, muestra el rol del usuario como “(transcriptor)".

Es importante tener en cuenta que los administradores globales de Omeka S tendrán acceso  completo a las acciones a nivel de transcriptor y creador en todos los proyectos, independientemente del rol asignado.

### Proyectos en los que el usuario ha sido asignado con el rol de revisor

Inmediatamente debajo del título del proyecto, el panel muestra el o los conjuntos de datos (datasets) pertenecientes al proyecto. Este panel ofrece un enlace directo con las páginas de los conjuntos de datos.
Para cada conjunto de datos, usted verá las siguientes opciones y enlaces:

- Items desbloqueados (unlocked items):fichas que actualmente no están asignados para ningún usuario. Haga clic para ver los ítems Nuevo o los que están En progreso
- Mis artículos (asignados  para mí) (My items (locked to me)): ítems que usted mismo ha asignado o que le han sido asignados. Haga clic para ver Nuevo (New), En curso (In progress) o No aprobado (Not Approved).
- Ítems que necesitan revisión (Ítems need reviewing): Ítems que se han marcado como que necesitan revisión. Haga clic para ver Todo (All) o Necesita mi nueva revisión (Needs re-review)
- Registros que necesitan revisión (Records need reviewing): cualquier registro --no un ítem-- que se haya marcado para revisión. Haga clic para ver Todo.

### Proyectos en los que el usuario ha sido asignado con el rol de transcriptor

Inmediatamente después de los proyectos asignados como revisor, el panel muestra los proyectos en los que el usuario ha sido asignado como transcriptor. Debajo del título del proyecto, el panel muestra los conjuntos de datos a los que el usuario tiene acceso bajo el rol de transcriptor. Esta sección funciona como enlace a la página del conjunto de datos.

Para cada conjunto de datos, verá las siguientes opciones y enlaces:

- Ítems desbloqueados(unlocked items): ítems que actualmente no están asignados a ningún usuario. Haga clic para ver Nuevo o En progreso
- Mis artículos (asignados para mí) (My items (locked to me)): artículos que usted mismo ha asignado o que le han sido asignados. Haga clic para ver Nuevo (New), En curso (In progress) o No aprobado (Not Approved).

> [[/images/dsDash_transcriber.png|Close up of dataset view for a project on which the user is a transcriber, showing the options as described]]

## Todos los proyectos

El panel Todos los Proyectos, (All projects) muestra un listado con todos los proyectos en DataScribe. La tabla tiene dos columnas, una para el título del proyecto y otra para el creador del proyecto.

Al hacer clic en el título del proyecto, usted tendrá acceso a los conjuntos de datos para buscar esa página. 

Al hacer clic en el nombre del creador, usted podrá acceder a la página de administración de Omeka S para ese usuario y saldrá de las funciones del módulo DataScribe.
