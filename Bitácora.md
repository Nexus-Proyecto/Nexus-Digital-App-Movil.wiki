#### Aquí se recopilan las anotaciones, reuniones, acuerdos, decisiones, avances, evidencias y documentos colaborativos generados durante el desarrollo del Sprint 1 y 2.
| [Póster ABP Proyecto Integrador II](https://drive.google.com/file/d/1B9SOY9us8h4w80mqtbyZCBTOhP7RlP6L/view?usp=sharing)          | Póster ABP Proyecto Integrador II       |

### Participantes:
* Griselda Leonor Aguirre(Scrum Master/Developer), 
* Juan Ignacio Alonso(Product Owner/Developer), 
* Laura Molina(Developer), 
* Auguso Andres Raffaeli(Developer), 
* Yohana Eugenia Grosso(Developer), 
* María Soledad Scarlata(Developer).

## Evidencias
* ISSUES: Planning Poker - Evidencia 5 - Sprint 1: https://github.com/Nexus-Proyecto/Nexus-Digital-App-Movil/issues/26
* [Captura de pantalla de Projects](https://drive.google.com/file/d/1P0I37QCpHUDz0XQsf488ikj_3yK4Ff0v/view?usp=sharing)
* [Actualización en GitHub Projects:](https://drive.google.com/file/d/1CfjQ3Kwz5vtrBvjVXXgAdKdGxZ-VrAYV/view?usp=sharing)

| [Video de Funcionalidades](https://drive.google.com/file/d/18gnJZlmdBUVXGpsA9yHPK_AiOX9njtQc/view?usp=sharing)          | Video demostración de Funcionalidades y Activities        |

| [Video de Navegabilidad](https://drive.google.com/file/d/1-UqFG84ApBHhBXm07iltmaf6i0g06G1O/view?usp=sharing)          | Video de navegabilidad entre Activities        |


### Votaciones individuales:
* [Captura de pantalla](https://drive.google.com/file/d/1Hjbs_iQedUHTRAqPLjYuEksft-VqePjZ/view?usp=sharing)
* [Captura de pantalla](https://drive.google.com/file/d/1Sc1NVIe2B3uJf8-kQDwHrs5GIGOk0d43/view?usp=sharing)
* [Captura de pantalla](https://drive.google.com/file/d/1BCC4aeZjQCAz9Jju-rM3iQiKKo8kftsY/view?usp=sharing)
* [Captura de pantalla](https://drive.google.com/file/d/132bWpZr8G6KEewEJ09g1i0WTBbsYhM9-/view?usp=sharing)

### Consenso final:
* [Captura de pantalla](https://drive.google.com/file/d/1yVtnPqyVgONcsBrwZwCxxYuOJUiq1BRg/view?usp=sharing)



## Reuniones

- Reunión de equipo: 08/09/26 

* Temas tratados: Se realizó el reparto el reparto de pantallasv(Activities) del proyecto Nexus Digital entre los integrantes del equipo, definiendo para cada uno la clase Java, el archivo de layout XML correspondiente y sus responsabilidad dentro de la app.

### Decisiones / acuerdos:
Se acordó el siguiente reparto de tareas:
**Laura** quedo a cargo de la pantalla Splash/Bienvenida (splashActivity), **Soledad** se encargará de la Autenticación/Login (LoginActivity), **Juan** trabajara en Registro de Usuario (RegisterActivity), **Yohana** desarrollará el Catálogo/Listado Principal (HomeActivity),** Griselda** se ocupará del Detalle del Recurso (DetailActivity) y **Andrés** hará la pantalla Perfíl/Configuración (ProfileActivity).
- Reunión de equipo: 16/09/26
- Reunión de equipo:

## Documentación

* Documentos colaborativos: 
* Drive de trabajo y distribución de tareas de proyecto de ABP Nexus Digital: https://docs.google.com/document/d/1BlKQp_mmywXlsXCOWGcQqXDcKfE3Ho54/edit?usp=sharing&ouid=114668432770852752745&rtpof=true&sd=true

* Evidencia Evaluativa 5 - Proyecto Integrador ll: https://docs.google.com/document/d/1PTdIaTdBGUtPTeHJ_9AjTgk-EPPz59Oj/edit?usp=sharing&ouid=114668432770852752745&rtpof=true&sd=true




### Tareas de Integrantes
* Mi Pull Request (README completo + HomeActivity):(https://github.com/Nexus-Proyecto/Nexus-Digital-App-Movil/pull/13)
* Casos de prueba CP-05 y CP-06 (Planilla Test Case): completados
* Justificación de autenticación JWT: agregada al Documento de Ciberseguridad

## Decisiones técnicas
* Para la pantalla de Catálogo (HomeActivity) se usó un RecyclerView con datos de ejemplo (mock), con los mismos campos que va a devolver el backend real (id_producto, nombre, descripcion, precio, stock, id_usuario, vendedor_nombre), obtenidos de la actividad de identificación de JSON de Aplicaciones Móviles.
* La navegación desde el Catálogo hacia el Detalle de producto se resolvió mediante Intent, enviando el id_producto como extra.
* Se eligió JWT como mecanismo de autenticación para la app (ver justificación completa en el documento de Ciberseguridad).

# Reunion - Puesta en marcha Sprint 2 y Navegabilidad

## Información general
* **Fecha:** 22 de septiembre de 2026
* **Tipo de evento:** Reunión de equipo (Meet)
* **Objetivo principal:** Coordinar la navegabilidad de la aplicación e iniciar formalmente el Sprint 2.

---

## Puntos tratados y acuerdos
* **Flujo de navegabilidad:** Se revisó y definió la estructura de navegación de la app para asegurar una experiencia de usuario fluida y coherente entre pantallas.
* **Inicio del Sprint 2:** Se establecieron las prioridades, tareas clave y distribución de responsabilidades para dar comienzo a este nuevo ciclo de desarrollo.
* **Alineación del equipo:** Se aclararon dudas técnicas y organizativas para mantener un ritmo de trabajo coordinado.

---

## Próximos pasos
* Iniciar el desarrollo de las tareas asignadas para el Sprint 2.
* Validar la implementación de la navegabilidad en los prototipos/código base.
* Realizar seguimiento de avances en las reuniones diarias (Dailies).

----

## Flujo de trabajo con Git
* Se recuerdan los pasos de trabajo con las ramas personales para evitar conflictos con las tareas a realizar. Cada integrante debe trabajar en su propia rama, haciendo commits específicos para cada tarea. Una vez verificado el funcionamiento local, se envía un PR hacia la rama develop, donde el Scrum Master revisará los cambios y, si es necesario, resolverá conflictos o solicitará su corrección al autor. Finalmente, cuando develop esté estable y probado, el Scrum Master integrará los cambios en main.
