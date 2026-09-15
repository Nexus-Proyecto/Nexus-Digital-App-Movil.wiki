## Ceremonias Sprint 1

### Detalle de las ceremonias
## Sprint Planning
* Fecha: 07/09/2026

#### Participantes:
* Griselda Leonor Aguirre (Scrum Master/ Developer)
* Juan Ignacio Alonso (Product Owner/ Developer)
* Yohana Eugenia Grosso (Developer)
* Maria Soledad Scarlata (Developer)
* Augusto Andrés Raffaeli (Developer)
* Laura Molina (Developer)

## Requerimientos Funcionales


| Código   | Requisito Funcional                                                                                                                                                                                        |
| -------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **RF01** | La aplicación debe permitir a los usuarios registrarse ingresando sus datos personales y credenciales.                                                                                                     |
| **RF02** | La aplicación debe permitir a los usuarios iniciar sesión mediante sus credenciales.                                                                                                                       |
| **RF03** | La aplicación debe permitir visualizar el catálogo de productos disponibles.                                                                                                                               |
| **RF04** | La aplicación debe permitir al usuario seleccionar un producto desde el catálogo y visualizar su información detallada, transfiriendo el identificador del producto entre las Activities correspondientes. |
| **RF05** | La aplicación debe permitir visualizar la información del usuario autenticado.                                                                                                                             |
| **RF06** | La aplicación debe permitir cerrar la sesión del usuario.                                                                                                                                                  |
| **RF07** | La aplicación debe permitir comunicarse con el backend mediante una API REST para obtener y enviar información.                                                                                            |
| **RF08** | La aplicación debe permitir navegar entre las distintas Activities y regresar desde una Activity hija a su Activity padre correspondiente.                                                                 |




## Requerimientos No Funcionales


| Código    | Requisito No Funcional                                                                                                         |
| --------- | ------------------------------------------------------------------------------------------------------------------------------ |
| **RNF01** | La aplicación debe adaptarse correctamente a diferentes tamaños y resoluciones de dispositivos Android.                        |
| **RNF02** | La aplicación debe ofrecer una interfaz intuitiva y adecuada para la interacción mediante pantalla táctil.                     |
| **RNF03** | La aplicación debe proteger las credenciales y los datos sensibles de los usuarios.                                            |
| **RNF04** | La aplicación debe presentar una estructura modular y organizada que facilite su mantenimiento y futuras modificaciones.       |
| **RNF05** | La aplicación debe gestionar adecuadamente los errores de comunicación con la API y proporcionar información clara al usuario. |
| **RNF06** | La aplicación debe ofrecer tiempos de respuesta adecuados durante las operaciones realizadas por el usuario.                   |


#### Objetivo del Sprint:

Organizar y planificar el desarrollo inicial de la aplicación móvil de Nexus Digital, definiendo los requerimientos, historias de usuario, tareas y responsabilidades del equipo para el Sprint 1.

Durante este Sprint se contempla la preparación de la estructura del proyecto Android, la navegación entre Activities y la incorporación de la pantalla de contacto. En el caso del frontend, las Activities se presentan inicialmente con navegación, sin implementar todavía toda la funcionalidad.

También se contempla la revisión del backend existente para determinar si es necesario realizar modificaciones en el modelo relacional, script de base de datos o APIs desarrolladas previamente.

##### Historias de Usuario seleccionadas:

* US01 – Registrarse 
* US02 – Iniciar sesión
* US03 – Visualizar catálogo
* US04 – Consultar detalle de producto
* US05 – Acceder al perfil
* US06 – Cerrar sesión
* US07 – Navegar entre las pantallas
* US08 – Pantalla de contacto


Las historias se distribuyen entre los integrantes de acuerdo con las Activities asignadas.


#### Tareas seleccionadas:
* Configurar la estructura base del proyecto Android.
* Configurar las ramas main, develop y las ramas personales/de desarrollo.
* Revisar los requerimientos funcionales y no funcionales para la aplicación móvil.
* Actualizar la documentación IEEE830.
* Crear las Activities correspondientes a cada funcionalidad.
* Implementar la navegación entre Activities.
* Preparar el traspaso de información entre Activities.
* Incorporar la pantalla de contacto.
* Revisar el modelo relacional y las APIs existentes del backend.
* Definir los casos iniciales de prueba.

#### Acuerdos:
* Trabajar utilizando develop como rama de integración.
* Mantener main como rama estable.
* Utilizar ramas individuales para el desarrollo de cada integrante.
* Distribuir las Activities entre los integrantes del equipo.
* Mantener actualizada la documentación del proyecto.
* Registrar las tareas y avances mediante GitHub Issues, Projects y Wiki.
*Realizar la integración de los trabajos en develop antes de llevar una versión estable a main.

#### Evidencia:

## Pantallas / Activities

La aplicación estará organizada inicialmente en las siguientes pantallas principales:


|Integrante | Pantalla / Activity    | Clase Java              | Layout XML              | Responsabilidad                                                     
| ---------- | ---------------------- | ----------------------- | ----------------------- | ------------------------------------------------------------------- |
| Laura Molina     | Splash / Bienvenida    | `SplashActivity.java`   | `activity_splash.xml`   | Pantalla inicial y validación de sesión.                            |
| Soledad Scarlata      | Login                  | `LoginActivity.java`    | `activity_login.xml`    | Autenticación del usuario mediante la API.                          |
| Juan Alonso    | Registro               | `RegisterActivity.java` | `activity_register.xml` | Registro de nuevos usuarios mediante la API.                        |
| Yohana Grosso     | Catálogo / Inicio      | `HomeActivity.java`     | `activity_home.xml`     | Visualización del catálogo de productos.                            |
| Griselda Aguirre       | Detalle del producto   | `DetailActivity.java`   | `activity_detail.xml`   | Visualización de la información completa del producto seleccionado. |
| Andrés Raffaelli   | Perfil / Configuración | `ProfileActivity.java`  | `activity_profile.xml`  | Visualización de los datos del usuario y cierre de sesión.          |


***




## Daily Scrum

#### Fecha: 08/09/2026

#### Participantes:
* Griselda Leonor Aguirre (Scrum Master/ Developer)
* Juan Ignacio Alonso (Product Owner/ Developer)
* Yohana Eugenia Grosso (Developer)
* Maria Soledad Scarlata (Developer)
* Augusto Andrés Raffaeli (Developer)
* Laura Molina (Developer)

#### Avances:

* Se configuró la estructura inicial del repositorio Nexus-Digital-App-Movil.
* Se crearon y organizaron las ramas de trabajo del proyecto.
* Se incorporó la configuración base de Android Studio al repositorio definitivo.
* Se creó la estructura inicial para trabajar con las Activities asignadas.
* Se comenzaron a definir las historias de usuario y tareas.
* Se avanzó en la documentación del IEEE830 y de la Wiki.
* Se revisó el backend existente para determinar si requiere modificaciones para la aplicación móvil.

#### Trabajo pendiente:

* Completar las Activities asignadas a cada integrante.
* Completar la navegación entre las diferentes pantallas.
* Incorporar y verificar la pantalla de contacto.
* Completar los casos de prueba y sus evidencias.
* Finalizar la revisión de los requerimientos y documentación.
* Integrar los trabajos de los integrantes en develop.
* Realizar las pruebas correspondientes.

#### Impedimentos:

* Se presentaron dificultades relacionadas con la organización inicial del repositorio y la adaptación de la estructura de Android Studio al nuevo proyecto.
* Fue necesario coordinar la distribución de Activities, historias de usuario y tareas entre los integrantes.

#### Acuerdos:

Continuar con el desarrollo de las tareas asignadas a cada integrante y mantener la comunicación del equipo para coordinar la integración de los avances en develop.

#### Evidencia:

[Captura de pantalla de Meet](https://drive.google.com/file/d/1xvP0EvppSrVKceI0n0iKKH2-OxsMP7d8/view?usp=sharing)


***


## Sprint Review

#### Fecha:

#### Participantes: 
* Griselda Leonor Aguirre (Scrum Master/ Developer)
* Juan Ignacio Alonso (Product Owner/ Developer) 
* Yohana Eugenia Grosso (Developer)
* Maria Soledad Scarlata (Developer)
* Augusto Andrés Raffaeli (Developer)
* Laura Molina (Developer)

#### Trabajo presentado:

* Estructura base del proyecto Android de Nexus Digital – Aplicación Móvil.
* Organización de las ramas del repositorio.
* Activities correspondientes a las funcionalidades asignadas.
* Navegación entre las distintas Activities.
* Pantalla de detalle de producto.
* Pantalla de contacto.
* Avances de la documentación IEEE830 y Wiki.

#### Plan inicial de pruebas y casos de prueba.

#### Historias de Usuario revisadas:

#US01 – Registrarse
#US02 – Iniciar sesión
#US03 – Visualizar catálogo
#US04 – Visualizar detalle de producto
#US05 – Consultar perfil
#US06 – Cerrar sesión
#US07 – Comunicación con el backend (proximo sprint)
#US08 – Navegar entre las Activities

#### Observaciones / feedback:
[Completar con las observaciones realizadas por el equipo, docente o Scrum Master durante la revisión.]
Se deberá verificar especialmente que la navegación entre Activities sea correcta, que cada pantalla corresponda con los requerimientos definidos y que el trabajo presentado coincida con el alcance establecido para el Sprint 1.

#### Resultado:
[Completar según la revisión.]
Las funcionalidades que no hayan sido finalizadas podrán continuar en el siguiente Sprint, registrándose las tareas pendientes correspondientes.
Evidencia:
[Agregar enlace o captura.]


***

## Sprint Retrospective

#### Fecha:

#### Participantes:
* Griselda Leonor Aguirre (Scrum Master/ Developer)
* Juan Ignacio Alonso (Product Owner/ Developer)
* Yohana Eugenia Grosso (Developer)
* Maria Soledad Scarlata (Developer)
* Augusto Andrés Raffaeli (Developer)
* Laura Molina (Developer)

#### ¿Qué salió bien?
* Se logró organizar el repositorio y establecer una estructura de trabajo mediante ramas.
* Se distribuyeron las Activities y responsabilidades entre los integrantes.
* Se avanzó en la documentación del proyecto.
* Se comenzó a trabajar de manera coordinada mediante GitHub Issues, Projects y Wiki.
* Se logró reutilizar la estructura existente del proyecto Android como base para el nuevo repositorio.

#### ¿Qué dificultades tuvimos?
* Coordinación de las tareas y responsabilidades entre los integrantes.
* Adaptación de la estructura del proyecto Android al nuevo repositorio.
* Necesidad de mantener sincronizados el código, la documentación y las tareas de GitHub.

### ¿Qué podemos mejorar?
* Mejorar la comunicación y coordinación entre los integrantes.
* Mantener actualizados los Issues y el tablero Kanban.
* Realizar commits frecuentes y claros.
* Coordinar previamente las integraciones hacia develop.
* Mantener actualizada la documentación a medida que se realizan los cambios.

#### Acuerdos para el próximo Sprint:
* Continuar trabajando mediante ramas individuales y realizar las integraciones en develop.
* Completar las tareas pendientes del Sprint anterior.
* Realizar pruebas sobre las funcionalidades desarrolladas.
* Registrar los casos de prueba y evidencias en la Wiki.
* Revisar los avances del backend y realizar modificaciones únicamente si fueran necesarias para los requerimientos de la aplicación móvil.
* Mantener actualizados el IEEE830, GitHub Project, Issues y Wiki.
 
Evidencia:
[Agregar enlace o captura.]


