Aquí puedes agregar las buenas prácticas que se consideren apropiadas para el proyecto Kidemma de Android.

## Nomenclaturas

- Usar nombres declarativos para las diferentes **clases**, para identificar inmediatamente su función. Ejemplo:
    - KidDTO (es un data transfer object)
    - FamilyBO (es un business object)
    - ParentModel (es un modelo de UI)
    - AddMemberUseCase (caso de uso)
    - RegisterScreen
    - etc.
- Cuando se vaya a crear una **clase** como un composable para cierta feature o pantalla, no incluir el nombre de la feature/pantalla en el nombre, esto para que sea mas sencilla la refactorización en caso de tener que mover estas clases a un folder común. Ejemplo:
    - SettingsDialogComposable -> incorrecto ❌
    - DialogComposable -> correcto ✅

## UI

- Todos los **composables** deben tener un preview lo mas cercano a su implementación final. Esto para poder encontrarlos fácilmente. Entonces cada composable debe tener asignado un modelo de UI para poder dibujar el composable de la manera requerida.

## Navegación

- Mantener la lógica de la navegación en `common/navigation/NavigationWrapper.kt`
- No pasar objetos personalizados como argumentos de una pantalla a otra, y buscar en cambio una alternativa como pasar el id de un registro de una tabla de bd.