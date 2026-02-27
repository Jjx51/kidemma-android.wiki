# Agregar Google Services a nuestro proyecto

![image.png](attachment:aa7817dc-32b7-4331-ad96-148ec973e63e:image.png)

Pudes encontrar el archivo en 

[[Secrets Firebase](https://www.notion.so/Secrets-Firebase-2353b68f29078029976ee451af4d6850?pvs=21)](https://www.notion.so/Secrets-Firebase-2353b68f29078029976ee451af4d6850?pvs=21)

# Agregar SDK de Firebase

Paso 1

Para que los SDK de Firebase puedan acceder a los valores de configuración de `google-services.json`, necesitas el complemento Gradle de los servicios de Google.

DSL de Kotlin (build.gradle.kts)

Configuración: Groovy (build.gradle)

Agrega el complemento como una dependencia a tu archivo `build.gradle.kts` **de nivel de proyecto**:

**Archivo de Gradle de nivel de raíz (nivel de proyecto) (`<project>/build.gradle.kts`):**

```groovy
plugins {
  // ...

  // Add the dependency for the Google services Gradle plugin
  id("com.google.gms.google-services") version "4.4.3" apply false

}
```

Paso 2

Luego, en el archivo `build.gradle.kts` del **módulo (nivel de la app)**, agrega el complemento `google-services` y cualquier SDK de Firebase que quieras usar en tu app:

**Archivo de Gradle del módulo (nivel de app) (`<project>/<app-module>/build.gradle.kts`):**

```groovy
plugins {
  id("com.android.application")

  // Add the Google services Gradle plugin
  id("com.google.gms.google-services")

  ...
}

dependencies {
  // Import the Firebase BoM
  implementation(platform("com.google.firebase:firebase-bom:33.16.0"))

  // TODO: Add the dependencies for Firebase products you want to use
  // When using the BoM, don't specify versions in Firebase dependencies
  implementation("com.google.firebase:firebase-analytics")

  // Add the dependencies for any other desired Firebase products
  // https://firebase.google.com/docs/android/setup#available-libraries
}
```

Paso 3

Después de agregar el complemento y los SDK deseados, sincroniza tu proyecto de Android con archivos de Gradle.

### Próximos pasos

¡Listo!

Asegúrate de revisar la [[documentación](https://firebase.google.com/docs/guides?hl=es-419&authuser=2)](https://firebase.google.com/docs/guides?hl=es-419&authuser=2) para conocer los primeros pasos con cada producto de Firebase que quieras usar en tu app.

También puedes explorar las [[apps de muestra de Firebase](https://firebase.google.com/docs/samples?hl=es-419&authuser=2)](https://firebase.google.com/docs/samples?hl=es-419&authuser=2).

También puedes ir a console para explorar Firebase