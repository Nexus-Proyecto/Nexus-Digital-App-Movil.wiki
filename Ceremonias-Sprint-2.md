## Detalle de las ceremonias
# Sprint Planning
**Fecha:** 18/09/2026
**Hora:** 20.00 hs
**Modalidad:** Meet
**Participantes**:
* Griselda Leonor Aguirre (Product Owner / Developer)
* Juan Ignacio Alonso (Scrum Master / Developer)
* Yohana Eugenia Grosso (Developer)
* María Soledad Scarlata (Developer)
* Augusto Andrés Raffaeli (Developer)
* Laura Molina (Developer)

**Objetivo del Sprint:**

Integrar la aplicación móvil Nexus Digital con el backend existente mediante la API REST, avanzando desde la estructura y navegación desarrolladas durante el Sprint 1 hacia una aplicación funcional y conectada con los servicios del sistema.

Durante este Sprint se trabajará en la comunicación entre la aplicación Android y el backend desarrollado con Django REST Framework, la implementación de las funcionalidades correspondientes a las Historias de Usuario HU09 a HU13, las operaciones CRUD, la gestión del carrito de compras, la confirmación de compras, las validaciones, las pruebas funcionales y los aspectos de ciberseguridad.

También se continuará con la integración y prueba de las funcionalidades desarrolladas durante el Sprint 1.

**Historias de Usuario seleccionadas:**
HU01 – Registrarse
HU02 – Iniciar sesión
HU03 – Visualizar catálogo
HU04 – Consultar detalle de producto
HU05 – Acceder al perfil
HU06 – Cerrar sesión
HU07 – Navegar entre las pantallas
HU08 – Pantalla de contacto
HU09 – Comunicación con el servidor
HU10 – Gestión de productos
HU11 – Búsqueda de productos
HU12 – Gestión del carrito
HU13 – Confirmación de compra

Las HU01 a HU08 corresponden principalmente a funcionalidades estructurales y de navegación desarrolladas durante el Sprint 1, que serán integradas y verificadas durante este Sprint.

Las HU09 a HU13 representan las funcionalidades que requieren principalmente la integración con el backend y el desarrollo de nuevas operaciones de la aplicación móvil.

**Tareas seleccionadas:**
* Finalizar la conexión de la aplicación Android con la API REST.
* Revisar y utilizar los endpoints disponibles del backend.
*Implementar las solicitudes HTTP necesarias para las funcionalidades del Sprint.
* Integrar las funcionalidades existentes con el backend.
* Implementar las operaciones CRUD correspondientes a la gestión de productos.
* Implementar la búsqueda de productos por nombre.
* Implementar el filtrado mediante palabras clave.
* Implementar la funcionalidad del carrito.
* Permitir agregar productos al carrito.
* Permitir modificar las cantidades de productos.
* Permitir eliminar productos del carrito.
* Calcular subtotales y total de compra.
* Implementar el resumen de compra.
* Implementar la confirmación de compra.
* Generar la orden de compra mediante la API.
* Actualizar el stock luego de una compra realizada correctamente.
* Validar los datos ingresados por el usuario.
* Manejar respuestas exitosas y errores de la API.
* Realizar pruebas funcionales y de integración.
* Registrar los casos de prueba y sus evidencias.
* Revisar aspectos de ciberseguridad relacionados con la aplicación y la API.
* Mantener actualizados los Issues, Milestone y tablero Kanban.
* Actualizar la documentación IEEE830 y Wiki.
* Integrar los avances en la rama develop.

**Distribución de responsabilidades:**
Integrantes | Área principal | Tareas
-- | -- | --
Griselda Aguirre + María Soledad Scarlata | Aplicaciones para Móviles | Conexión final con la API REST, integración y operaciones CRUD.
Augusto Andrés Raffaeli + Laura Molina | Testeador de Software | Casos de prueba, ejecución de pruebas, detección de errores y evidencias.
Yohana Grosso + Juan Alonso | Ciberseguridad | Validaciones, revisión de seguridad y aspectos relacionados con las solicitudes y respuestas de la API.
Todo el equipo | Integración | Integración de funcionalidades, revisión general, documentación y pruebas conjuntas.

**Acuerdos:**
* Utilizar develop como rama de integración.
* Mantener main como rama estable.
* Trabajar mediante ramas individuales o de funcionalidad.
* Asociar las tareas de desarrollo a sus correspondientes Issues.
* Mantener actualizado el tablero Kanban.
* Realizar Pull Requests para integrar los cambios en develop.
* Realizar pruebas antes de considerar una tarea como terminada.
* Comunicar al equipo los cambios que puedan afectar la integración.
* Documentar los avances y dificultades encontradas.
* Mantener actualizados el IEEE830 y la Wiki.
* Integrar progresivamente las funcionalidades para reducir conflictos entre ramas.

**Evidencia**:

[Captura de pantalla de Meet]