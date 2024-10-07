## SPRINT PLANNING N°1

Fecha realización: 02/09/2024
Fecha finalización: 30/09/2024


### **1. OBJETIVO DEL SPRINT:**

Desarrollar los ABM simples del proyecto, incluyendo sucursales, talle, color, categoría y marca. Implementar el backend con todas las operaciones CRUD (Crear, Leer, Actualizar y Eliminar) y validar los datos ingresados y crear las pantallas de registro en el frontend para permitir la interacción con las funcionalidades del backend. Realizar el testing correspondiente para validar que el backend y frontend funcionan según lo esperado.

### 2. USERS INCLUIDAS:

ABM sucursal (3 puntos)

Como administrador quiero poder registrar las distintas sucursales en la plataforma para poder asignar productos a ellas para poder obtener estadísticas sobre las ventas por sucursal.

Criterios de Aceptación

- Debe existir un formulario de registro que incluya: Nombre, descripción.
- El nombre de la sucursal debe ser único.
- Se debe poder eliminar una sucursal a la cual no haya ningún producto asociado.
- Se debe poder recuperar una sucursal eliminada.
- Se debe poder modificar una sucursal.

ABM talle (3 puntos)

Como administrador quiero registrar una nuevo talle de producto para poder categorizarlos.

Criterios de aceptación:

- Se debe verificar que el talle no se encuentre previamente registrado.
- El talla debe ser una cadena de caracteres alfanumérico.
- No debe ser posible eliminar un talle que se encuentre asignado a un producto existente.
- Si algun talle es eliminado, solo se ocultará el nombre de este para poder recuperarlo en un futuro.
- Debe ser posible editar una talle

ABM color (3 puntos)

Como administrador quiero registrar un color de producto para poder categorizarlos.

Criterios de aceptación:

- Se debe verificar que el color no se encuentre previamente registrado.
- El color debe ser una cadena alfanumérica.
- No debe ser posible eliminar un color que se encuentre asignado a un producto existente.
- Si algún color es eliminado, solo se ocultará el nombre de este para poder recuperarlo en un futuro.
- Debe ser posible editar un color.

ABM categoría (3 puntos)

Como administrador quiero registrar una nueva categoría de producto para poder categorizarlos.

Criterios de aceptación:

- Se debe verificar que la categoría no se encuentre previamente registrada.
- El nombre de categoría debe ser una cadena de caracteres.
- No debe ser posible eliminar una categoría que se encuentre asignada a un producto.
- Si alguna categoría es eliminada, solo se ocultará el nombre de esta para poder ser recuperada en un futuro.
- Debe ser posible editar una categoría.

ABM marca (3 puntos)

Como administrador quiero registrar una nueva marca para poder clasificar los productos en base a su marca.

Criterios de aceptación:

- Se debe verificar que la marca no se encuentre previamente registrada.
- El nombre de la marca debe ser una cadena de caracteres.
- No debe ser posible eliminar una marca que se encuentre asignada a un producto.
- Si alguna marca es eliminada, solo se ocultará el nombre de esta para poder ser recuperada en un futuro.

TOTAL DE PUNTOS: 15

## 3 DEFINITION OF DONE (DoD)

**Definition of Done (DoD):**

El Definition of Done es un conjunto de criterios que debe cumplir una tarea, historia de usuario o incremento de producto para considerarse completa. Este marco asegura que todos los aspectos necesarios para la finalización de un trabajo sean abordados antes de que se considere terminado. En el contexto de este proyecto, el DoD puede incluir:

1. **Código Completo:**
    - El código está implementado y revisado por pares.
    - Se han ejecutado y pasado todas las pruebas unitarias y de integración.
2. **Documentación:**
    - La documentación del código y del producto está actualizada.
    - Los requisitos y especificaciones están documentados y se han cumplido.
    - Las versiones del código están actualizadas en el repositorio correspondiente.
3. **Pruebas:**
    - Se han realizado pruebas funcionales, de integración y de aceptación.
    - Los defectos identificados durante las pruebas han sido resueltos.
4. **Cumplimiento de Requisitos:**
    - Todos los criterios de aceptación para la historia de usuario o tarea están cumplidos.
    - La funcionalidad implementada ha sido revisada y aprobada por el Product Owner.
5. **Despliegue:**
    - La funcionalidad está desplegada en el entorno de staging y ha pasado todas las pruebas previas al despliegue.
    - Se han realizado pruebas en el entorno de producción si es necesario.
6. **Revisión y Aprobación:**
    - La funcionalidad ha sido revisada y aceptada por el equipo de QA y el Product Owner.
    - Todos los stakeholders relevantes han revisado y aprobado la funcionalidad.
7. **Mantenimiento y Soporte:**
    - El equipo ha proporcionado instrucciones para el mantenimiento y el soporte, si es necesario.
    - Se han hecho los ajustes finales basados en feedback recibido en etapas finales del desarrollo.

## 4 DEFINITION OF READY (DoR)

**Definition of Ready (DoR):**

El Definition of Ready establece los criterios que deben cumplirse antes de que una tarea, historia de usuario o ítem del backlog pueda ser abordado por el equipo de desarrollo. Esto asegura que el trabajo esté suficientemente definido y claro para comenzar. En este proyecto, el DoR puede incluir:

1. **Claridad de Requisitos:**
    - Los requisitos están claramente definidos y comprendidos por el equipo.
    - La historia de usuario o tarea tiene criterios de aceptación específicos y medibles.
2. **Prioridad:**
    - La tarea está priorizada en el Product Backlog y tiene un valor claro para el negocio o el cliente.
3. **Dependencias:**
    - Todas las dependencias externas y bloqueos han sido identificados y resueltos.
    - No hay impedimentos que impidan comenzar el trabajo.
4. **Estimación:**
    - La tarea ha sido estimada por el equipo en términos de esfuerzo y tiempo.
    - Los detalles necesarios para la estimación han sido proporcionados.
5. **Recursos:**
    - Los recursos necesarios (humanos, técnicos y de soporte) están disponibles y asignados para la tarea.
    - El equipo tiene acceso a las herramientas y entornos necesarios para realizar el trabajo.
6. **Documentación:**
    - La historia de usuario o tarea está documentada en el formato adecuado (user stories).
    - Se han incluido detalles adicionales, como mocks, prototipos o documentos de diseño si es necesario.
7. **Aceptación del Product Owner:**
    - El Product Owner ha revisado y aceptado la historia de usuario o tarea para que se pueda comenzar a trabajar en ella.