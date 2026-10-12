### Evidencia del Plan de Pruebas, Planilla de Test Cases, Evidencias, Reporte de Bugs, y tablero Kanban cargados los bugs asignados.

### Documentación y Enlaces de Nexus Digital


| Documentación | Descripción |
|---------------|------------|
|     [Plan de prueba inicial](https://docs.google.com/document/d/1-1DCJaahQf1c-pHOMnd6L5cjGA6Wxc48zVcVN53hTcI/edit?usp=sharing)         |   Plan de prueba inicial de la aplicación móvil Nexus Digital         |
| [Planilla Test Case](https://docs.google.com/spreadsheets/d/1KWaLanMqN4dkH3nO9CctmMT9GXXNToqD/edit?usp=sharing&ouid=114668432770852752745&rtpof=true&sd=true)          |   Planilla inicial de casos de prueba       |



<html><head></head><body><h1>Testing – Nexus Digital App Móvil</h1><h2>1. Objetivo</h2><p>Este documento describe la estrategia de pruebas de la aplicación móvil Nexus Digital, las herramientas utilizadas, los casos automatizados y los procedimientos necesarios para ejecutar los tests.</p><p>Durante el Sprint 2 se incorporaron pruebas unitarias locales, pruebas instrumentadas de interfaz de usuario y verificaciones de accesibilidad. Los resultados y las incidencias se registran mediante Issues de GitHub y evidencias de ejecución.</p><h2>2. Entorno de pruebas</h2><h3>Tecnologías y herramientas</h3><ul><li><p><strong>Aplicación:</strong> Android nativo desarrollado en Java.</p></li><li><p><strong>Entorno de desarrollo:</strong> Android Studio.</p></li><li><p><strong>JDK:</strong> versión 17.</p></li><li><p><strong>Pruebas unitarias:</strong> JUnit y Mockito, según el caso.</p></li><li><p><strong>Pruebas instrumentadas de interfaz:</strong> AndroidX Test y Espresso.</p></li><li><p><strong>Pruebas de integración de red:</strong> JUnit y MockWebServer.</p></li><li><p><strong>Accesibilidad:</strong> AccessibilityChecks y Accessibility Scanner.</p></li><li><p><strong>Control y seguimiento:</strong> GitHub, Issues y Pull Requests.</p></li></ul><h3>Requisitos previos</h3><ul><li><p>Tener instalado JDK 17 y configurado el entorno de Android Studio.</p></li><li><p>Disponer del Android SDK y de las herramientas de compilación requeridas por el proyecto.</p></li><li><p>Tener el proyecto abierto desde la carpeta raíz de la aplicación Android.</p></li><li><p>Para las pruebas unitarias locales, no es necesario iniciar un emulador ni conectar un dispositivo.</p></li><li><p>Para las pruebas instrumentadas, disponer de un emulador Android o un dispositivo físico con depuración USB habilitada.</p></li><li><p>Utilizar un dispositivo o emulador compatible con el <code inline="">minSdk</code> configurado en el proyecto. Actualmente, la aplicación tiene <code inline="">minSdk 24</code> (Android 7.0); se recomienda utilizar Android 11 (API 30) o una versión compatible posterior para reproducir el entorno de las pruebas registradas.</p></li></ul><h2>3. Cómo ejecutar los tests</h2><p>Los comandos deben ejecutarse desde la terminal, ubicándose en la carpeta raíz del proyecto Android, donde se encuentra el archivo <code inline="">gradlew</code>.</p><h3>3.1. Ejecutar pruebas unitarias locales</h3><p>En Windows, utilizando PowerShell o Git Bash:</p><pre><code class="language-bash">.\gradlew test
</code></pre><p>En Linux o macOS:</p><pre><code class="language-bash">./gradlew test
</code></pre><p>Este comando ejecuta las pruebas unitarias locales configuradas para el proyecto, sin necesidad de un dispositivo Android conectado.</p><h3>3.2. Ejecutar pruebas instrumentadas</h3><p>En Windows:</p><pre><code class="language-bash">.\gradlew connectedDebugAndroidTest
</code></pre><p>En Linux o macOS:</p><pre><code class="language-bash">./gradlew connectedDebugAndroidTest
</code></pre><p>Este comando ejecuta las pruebas instrumentadas de Android en un emulador iniciado o en un dispositivo físico conectado y reconocido por ADB.</p><p>Antes de ejecutarlo, verificar que el dispositivo esté disponible y que las opciones de desarrollador y la depuración USB estén habilitadas cuando corresponda.</p><h3>3.3. Consultar los reportes</h3><p>Después de la ejecución, los reportes HTML se generan normalmente en las siguientes ubicaciones:</p><ul><li><p>Pruebas unitarias: <code inline="">app/build/reports/tests/testDebugUnitTest/index.html</code></p></li><li><p>Pruebas instrumentadas: <code inline="">app/build/reports/androidTests/connected/index.html</code></p></li></ul><p>Las rutas pueden variar según la configuración de Gradle y las tareas ejecutadas. Si no se encuentra un reporte, revisar la salida de la terminal para comprobar si la tarea finalizó correctamente.</p><h2>4. Tipos de pruebas</h2>
Tipo | Objetivo | Herramientas
-- | -- | --
Unitarias locales | Verificar validaciones y lógica de negocio de manera aislada. | JUnit, Mockito
Instrumentadas de UI | Verificar interacciones y respuestas visibles en la interfaz Android. | AndroidX Test, Espresso
Integración de red | Verificar el comportamiento de los componentes que realizan solicitudes HTTP. | JUnit, MockWebServer
Accesibilidad automatizada | Detectar posibles problemas de accesibilidad durante la interacción con la interfaz. | Espresso, AccessibilityChecks
Accesibilidad manual | Revisar pantallas mediante análisis asistido. | Accessibility Scanner

<h3>Evidencia de AUT-UI-01</h3><p>La prueba instrumentada de login se implementó mediante Espresso, <code inline="">ActivityScenarioRule</code> y los archivos <code inline="">LoginFlowTest.java</code> y <code inline="">LoginScreen.java</code>.</p><p>El escenario registrado comprueba que, al tocar el botón de ingreso con email y contraseña vacíos, la aplicación muestra el mensaje:</p><p><code inline="">Completá email y contraseña</code></p><p>En la ejecución documentada se informaron dos tests ejecutados y cero fallos en un dispositivo con Android 11. Las evidencias se encuentran asociadas al Issue #64.</p><h2>6. Registro de resultados e incidencias</h2><p>Para cada caso se debe registrar:</p><ul><li><p>Identificador del caso de prueba.</p></li><li><p>Requerimiento o historia de usuario relacionada.</p></li><li><p>Tipo de prueba y responsable.</p></li><li><p>Resultado esperado y resultado obtenido.</p></li><li><p>Estado: PASS, FAIL, BLOCKED o pendiente de ejecución.</p></li><li><p>Evidencia, reporte o captura correspondiente.</p></li><li><p>Issue asociado, cuando exista.</p></li></ul><p>Una prueba solo debe marcarse como aprobada cuando su ejecución haya finalizado y el resultado coincida con el esperado.</p><h2>7. Criterios de entrada y salida</h2><h3>Criterios de entrada</h3><ul><li><p>Proyecto disponible y compilable.</p></li><li><p>Dependencias de testing configuradas.</p></li><li><p>Casos de prueba identificados.</p></li><li><p>Emulador o dispositivo disponible para las pruebas instrumentadas.</p></li></ul><h3>Criterios de salida</h3><ul><li><p>Resultados registrados para las pruebas planificadas.</p></li><li><p>Evidencias disponibles cuando correspondan.</p></li><li><p>Fallos e incidencias documentados.</p></li><li><p>Pruebas pendientes identificadas para su seguimiento en los siguientes Sprints.</p></li></ul><h2>8. Mantenimiento de la documentación</h2><p>Esta página se actualizará durante cada Sprint para reflejar nuevos casos, resultados de ejecución, cambios en las herramientas y evidencias generadas.</p><p>La documentación complementa los Issues de GitHub, los reportes de Gradle y la especificación de requisitos de software de Nexus Digital.</p></body></html># Testing – Nexus Digital App Móvil

## 1. Objetivo

Este documento describe la estrategia de pruebas de la aplicación móvil Nexus Digital, las herramientas utilizadas, los casos automatizados y los procedimientos necesarios para ejecutar los tests.

Durante el Sprint 2 se incorporaron pruebas unitarias locales, pruebas instrumentadas de interfaz de usuario y verificaciones de accesibilidad. Los resultados y las incidencias se registran mediante Issues de GitHub y evidencias de ejecución.

## 2. Entorno de pruebas

### Tecnologías y herramientas

* **Aplicación:** Android nativo desarrollado en Java.
* **Entorno de desarrollo:** Android Studio.
* **JDK:** versión 17.
* **Pruebas unitarias:** JUnit y Mockito, según el caso.
* **Pruebas instrumentadas de interfaz:** AndroidX Test y Espresso.
* **Pruebas de integración de red:** JUnit y MockWebServer.
* **Accesibilidad:** AccessibilityChecks y Accessibility Scanner.
* **Control y seguimiento:** GitHub, Issues y Pull Requests.

### Requisitos previos

* Tener instalado JDK 17 y configurado el entorno de Android Studio.
* Disponer del Android SDK y de las herramientas de compilación requeridas por el proyecto.
* Tener el proyecto abierto desde la carpeta raíz de la aplicación Android.
* Para las pruebas unitarias locales, no es necesario iniciar un emulador ni conectar un dispositivo.
* Para las pruebas instrumentadas, disponer de un emulador Android o un dispositivo físico con depuración USB habilitada.
* Utilizar un dispositivo o emulador compatible con el `minSdk` configurado en el proyecto. Actualmente, la aplicación tiene `minSdk 24` (Android 7.0); se recomienda utilizar Android 11 (API 30) o una versión compatible posterior para reproducir el entorno de las pruebas registradas.

## 3. Cómo ejecutar los tests

Los comandos deben ejecutarse desde la terminal, ubicándose en la carpeta raíz del proyecto Android, donde se encuentra el archivo `gradlew`.

### 3.1. Ejecutar pruebas unitarias locales

En Windows, utilizando PowerShell o Git Bash:

```bash
.\gradlew test
```

En Linux o macOS:

```bash
./gradlew test
```

Este comando ejecuta las pruebas unitarias locales configuradas para el proyecto, sin necesidad de un dispositivo Android conectado.

### 3.2. Ejecutar pruebas instrumentadas

En Windows:

```bash
.\gradlew connectedDebugAndroidTest
```

En Linux o macOS:

```bash
./gradlew connectedDebugAndroidTest
```

Este comando ejecuta las pruebas instrumentadas de Android en un emulador iniciado o en un dispositivo físico conectado y reconocido por ADB.

Antes de ejecutarlo, verificar que el dispositivo esté disponible y que las opciones de desarrollador y la depuración USB estén habilitadas cuando corresponda.

### 3.3. Consultar los reportes

Después de la ejecución, los reportes HTML se generan normalmente en las siguientes ubicaciones:

* Pruebas unitarias: `app/build/reports/tests/testDebugUnitTest/index.html`
* Pruebas instrumentadas: `app/build/reports/androidTests/connected/index.html`

Las rutas pueden variar según la configuración de Gradle y las tareas ejecutadas. Si no se encuentra un reporte, revisar la salida de la terminal para comprobar si la tarea finalizó correctamente.

## 4. Tipos de pruebas

| Tipo                       | Objetivo                                                                             | Herramientas                  |
| -------------------------- | ------------------------------------------------------------------------------------ | ----------------------------- |
| Unitarias locales          | Verificar validaciones y lógica de negocio de manera aislada.                        | JUnit, Mockito                |
| Instrumentadas de UI       | Verificar interacciones y respuestas visibles en la interfaz Android.                | AndroidX Test, Espresso       |
| Integración de red         | Verificar el comportamiento de los componentes que realizan solicitudes HTTP.        | JUnit, MockWebServer          |
| Accesibilidad automatizada | Detectar posibles problemas de accesibilidad durante la interacción con la interfaz. | Espresso, AccessibilityChecks |
| Accesibilidad manual       | Revisar pantallas mediante análisis asistido.                                        | Accessibility Scanner         |

## 5. Casos de prueba y resultados

Los estados indicados corresponden a los resultados documentados por el equipo. Los casos pendientes deben actualizarse cuando se implementen y ejecuten.

| Issue                                                                                                                                                                                                                              | Caso o finalidad                                             | Tipo                | Responsable             | Estado documentado       |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------ | ------------------- | ----------------------- | ------------------------ |
| [[#56](https://github.com/Nexus-Proyecto/Nexus-Digital-App-Movil/issues/56)](https://github.com/Nexus-Proyecto/Nexus-Digital-App-Movil/issues/56)                                                                                                                                                         | Validación de email válido.                                  | Unitaria local      | Juan Ignacio Alonso     | PASS                     |
| [[#57](https://github.com/Nexus-Proyecto/Nexus-Digital-App-Movil/issues/57)](https://github.com/Nexus-Proyecto/Nexus-Digital-App-Movil/issues/57)                                                                                                                                                         | Rechazo de campos obligatorios vacíos, con espacios o nulos. | Unitaria local      | Laura Molina            | PASS                     |
| [[#58](https://github.com/Nexus-Proyecto/Nexus-Digital-App-Movil/issues/58)](https://github.com/Nexus-Proyecto/Nexus-Digital-App-Movil/issues/58)                                                                                                                                                         | Caso negativo de validación.                                 | Unitaria local      | Juan Ignacio Alonso     | Pendiente de confirmar   |
| [[#59](https://github.com/Nexus-Proyecto/Nexus-Digital-App-Movil/issues/59)](https://github.com/Nexus-Proyecto/Nexus-Digital-App-Movil/issues/59)                                                                                                                                                         | Rechazo de emails con formato inválido.                      | Unitaria local      | Augusto Andrés Raffaeli | PASS                     |
| [[#60](https://github.com/Nexus-Proyecto/Nexus-Digital-App-Movil/issues/60)](https://github.com/Nexus-Proyecto/Nexus-Digital-App-Movil/issues/60)                                                                                                                                                         | Login exitoso, credenciales inválidas y falta de conexión.   | Unitaria local      | María Soledad Scarlata  | PASS                     |
| [[#61](https://github.com/Nexus-Proyecto/Nexus-Digital-App-Movil/issues/61)](https://github.com/Nexus-Proyecto/Nexus-Digital-App-Movil/issues/61)                                                                                                                                                         | Manejo de errores de autenticación y conexión.               | Unitaria local      | María Soledad Scarlata  | PASS                     |
| [[#62](https://github.com/Nexus-Proyecto/Nexus-Digital-App-Movil/issues/62)](https://github.com/Nexus-Proyecto/Nexus-Digital-App-Movil/issues/62)                                                                                                                                                         | Prueba de integración de red.                                | Integración         | Yohana Eugenia Grosso   | Pendiente de confirmar   |
| [[#63](https://github.com/Nexus-Proyecto/Nexus-Digital-App-Movil/issues/63)](https://github.com/Nexus-Proyecto/Nexus-Digital-App-Movil/issues/63)                                                                                                                                                         | Prueba de integración de red.                                | Integración         | Yohana Eugenia Grosso   | Pendiente de confirmar   |
| [[#64](https://github.com/Nexus-Proyecto/Nexus-Digital-App-Movil/issues/64)](https://github.com/Nexus-Proyecto/Nexus-Digital-App-Movil/issues/64)                                                                                                                                                         | Login: mostrar error cuando los campos están vacíos.         | Instrumentada de UI | Griselda Leonor Aguirre | IMPLEMENTADO y ejecutado |
| [[#73](https://github.com/Nexus-Proyecto/Nexus-Digital-App-Movil/issues/73)](https://github.com/Nexus-Proyecto/Nexus-Digital-App-Movil/issues/73)                                                                                                                                                         | Verificaciones automatizadas de accesibilidad.               | Instrumentada de UI | Augusto Andrés Raffaeli | Pendiente de confirmar   |
| [[#70](https://github.com/Nexus-Proyecto/Nexus-Digital-App-Movil/issues/70)](https://github.com/Nexus-Proyecto/Nexus-Digital-App-Movil/issues/70), [[#71](https://github.com/Nexus-Proyecto/Nexus-Digital-App-Movil/issues/71)](https://github.com/Nexus-Proyecto/Nexus-Digital-App-Movil/issues/71), [[#72](https://github.com/Nexus-Proyecto/Nexus-Digital-App-Movil/issues/72)](https://github.com/Nexus-Proyecto/Nexus-Digital-App-Movil/issues/72) | Análisis de accesibilidad de tres pantallas.                 | Manual asistida     | Griselda Leonor Aguirre | IMPLEMENTADO             |

### Evidencia de AUT-UI-01

La prueba instrumentada de login se implementó mediante Espresso, `ActivityScenarioRule` y los archivos `LoginFlowTest.java` y `LoginScreen.java`.

El escenario registrado comprueba que, al tocar el botón de ingreso con email y contraseña vacíos, la aplicación muestra el mensaje:

`Completá email y contraseña`

En la ejecución documentada se informaron dos tests ejecutados y cero fallos en un dispositivo con Android 11. Las evidencias se encuentran asociadas al Issue #64.

## 6. Registro de resultados e incidencias

Para cada caso se debe registrar:

* Identificador del caso de prueba.
* Requerimiento o historia de usuario relacionada.
* Tipo de prueba y responsable.
* Resultado esperado y resultado obtenido.
* Estado: PASS, FAIL, BLOCKED o pendiente de ejecución.
* Evidencia, reporte o captura correspondiente.
* Issue asociado, cuando exista.

Una prueba solo debe marcarse como aprobada cuando su ejecución haya finalizado y el resultado coincida con el esperado.

## 7. Criterios de entrada y salida

### Criterios de entrada

* Proyecto disponible y compilable.
* Dependencias de testing configuradas.
* Casos de prueba identificados.
* Emulador o dispositivo disponible para las pruebas instrumentadas.

### Criterios de salida

* Resultados registrados para las pruebas planificadas.
* Evidencias disponibles cuando correspondan.
* Fallos e incidencias documentados.
* Pruebas pendientes identificadas para su seguimiento en los siguientes Sprints.

## 8. Mantenimiento de la documentación

Esta página se actualizará durante cada Sprint para reflejar nuevos casos, resultados de ejecución, cambios en las herramientas y evidencias generadas.

La documentación complementa los Issues de GitHub, los reportes de Gradle y la especificación de requisitos de software de Nexus Digital.