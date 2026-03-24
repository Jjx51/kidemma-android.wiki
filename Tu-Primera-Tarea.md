[En Progreso]

### To do
- Agregar imágenes
- Agregar enlaces
- Trabajar en el README para que _Tu Primera Tarea_ sea complemento y tenga secuencia.

### Incluir:
- Tabla de contenido
- Introducción
- Primeros Pasos de una Tarea (Tracking de la Task, Nombrando la rama)
- Programando (Hacer Rebase, Creando Commits, MVI)
- Unit Testing (Archivos asociados, naming conventions, ejecutando los unit tests)
- Creando tu Pull Request
- Siguientes Pasos

### Hacer referencia a
- Clean Arquitecture?
- Screaming Arquitechture?
- Teconologías Usadas
- Componentes comunes
- Magic Numbers
- Buenas Prácticas (Nomenclaturas, UI, Navegación, Git, Unit Tests)
- Cook Book (Navegación, Estilos, Validaciones)
- Gitmoji
- Plugins Recomendados
- Configuraciones de Android Studio Recomendadas
- Prototipo
- Assets
- Detekt
- Gemini? (sugerir colocar en el README)
- MVI

***
En este punto ya deberías conocer qué es la iniciativa Kidemma, qué problema resuelve, cuál es el objetivo. También, con ayuda del README del proyecto, deberías haber instalado y configurado Android Studio, y haber ejecutado la aplicación en un dispositivo Android (real o virtual). Además, seguramente ya habrás escuchado que cada uno de los proyectos mobile de Kidemma se construyen sobre la Clean Arquitecture, que la estructura de carpetas sigue la Screaming Arquitecture. Y por supuesto, ya sabes cuales son las features del proyecto, y qué función cumplen.

Ahora es momento de que trabajes en tu primera tarea. En este artículo te guiaré en ello...

# Tabla de Contenido
[To Do]

# Primeros Pasos de una Tarea
- Una vez que tienes asignada una tarea en la cual debas trabajar, y hayas tenido claro el problema a resolver, puedes cambiar el estado de tu tarea a __In Progress__.
- A continuación, puedes Abrir Android Studio.
- Ahora lo primero que necesitas, antes de crear la rama para trabajar en tu task, es tener actualizada la rama remota _develop_, que será la base de tu rama.
- Antes de crear tu rama e ir a ella, ejecuta git fetch para que tu rama tenga los cambios remotos mas actuales. Puedes hacerlo de varias maneras, pero mi preferida es mediante la tab de git incluida en Android Studio (Usa __CMD + 9__), y haciendo click en el ícono de la flecha punteada que apunta hacia abajo y hacia la izquierda.
- Ahora busca la rama _develop_ en la carpeta remote (este detalle es muy importante) y haz clic derecho sobre ella. En el menu que aparece, haz click sobre _New branch from 'origin/develop'..._
- Nombra tu rama. Incluye el prefijo de acuerdo al tipo de task en la que estarás trabajando. En este ejemplo usaremos _feature/_.
A continuación, coloca un nombre sencillo, pero descriptivo (ej. _feature/language-setup_).
> Puedes conocer mas acerca de las ramas que se usan en Git Workflow aquí.
