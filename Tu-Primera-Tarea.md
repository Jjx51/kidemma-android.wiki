[En Progreso]

### To do
- 

### Incluir
- Tabla de contenido (si es posible)
- Introducción
- Configuracion Inicial (Plugins Recomendados, Configuraciones de Android Studio Recomendadas)
- Primeros Pasos de una Tarea (Tracking de la Task, Nombrando la rama)
- Programando (Hacer Rebase, Creando Commits, MVI)
- Unit Testing (Archivos asociados, naming conventions, ejecutando los unit tests)
- Creando tu Pull Request
- Siguientes Pasos

### Hacer referencia a
- Clean Arquitecture
- Screaming Arquitechture
- Teconologías Usadas
- Componentes comunes
- Magic Numbers
- Buenas Prácticas (Nomenclaturas, UI, Navegación)
- Cook Book (Navegación, Estilos, Validaciones)
- Gitmoji
- Plugins Recomendados
- Configuraciones de Android Studio Recomendadas
- Prototipo
- Assets
- Detekt
- Gemini

***
# Tu Primera Tarea


# Tabla de Contenido

# Primeros Pasos de una Tarea
- Una vez que tienes asignada una tarea en la cual debas trabajar, y hayas tenido claro el problema a resolver, puedes cambiar el estado de tu tarea a __In Progress__.
- A continuación, puedes Abrir Android Studio.
- Ahora lo primero que necesitas, antes de crear la rama para trabajar en tu task, es tener actualizada la rama remota _develop_, que será la base de tu rama.
- Antes de crear tu rama e ir a ella, ejecuta git fetch para que tu rama tenga los cambios remotos mas actuales. Puedes hacerlo de varias maneras, pero mi preferida es mediante la tab de git incluida en Android Studio (Usa __CMD + 9__), y haciendo click en el ícono de la flecha punteada que apunta hacia abajo y hacia la izquierda.
- Ahora busca la rama _develop_ en la carpeta remote (este detalle es muy importante) y haz clic derecho sobre ella. En el menu que aparece, haz click sobre _New branch from 'origin/develop'..._
- Nombra tu rama. Incluye el prefijo de acuerdo al tipo de task en la que estarás trabajando. En este ejemplo usaremos _feature/_.
A continuación, coloca un nombre sencillo, pero descriptivo (ej. _feature/language-setup_).
> Puedes conocer mas acerca de las ramas que se usan en Git Workflow aquí.
