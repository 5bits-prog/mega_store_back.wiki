# SPRINT PLANNING N°2
* Fecha realización: 03/10/2024
* Fecha finalización: 04/11/2024

## 1. OBJETIVO DEL SPRINT:
Terminar la deuda técnica generada en el sprint anterior (Terminar frontend de los abm simples). Desarrollar el ABM de producto, junto con su historial de precios, la autenticación de usuarios, roles, el registro de usuarios y actualización de su información personal. También se trabajara la recuperación de la contraseña de un usuario. Realizar el testing correspondiente para validar que el backend y frontend funcionan según lo esperado.

## 2. USERS INCLUIDAS:

**USER 1 : 
ABM producto (13 puntos)**
Como administrador, quiero poder agregar, modificar y eliminar productos al catálogo, incluyendo información detallada y fotos, para mantener actualizado el inventario.

Criterios de Aceptación:

* El formulario de creación de productos debe permitir ingresar: nombre, descripción, precio, foto, peso.
* El formulario de creación debe poder permitir seleccionar una categoría, una sucursal, una marca, un talle y un color.
* Se deberá guardar automáticamente la fecha y hora de creación
* Las imágenes deben poder cargarse y previsualizarse antes de guardarlas.
* Los productos deben ser listados en el catálogo después de ser agregados y guardados.
* Antes de eliminar, se debe mostrar una confirmación para evitar eliminaciones accidentales.
* Los productos eliminados no deben aparecer en el catálogo de productos para los clientes.
* Debe ser posible eliminar productos incluso si tienen stock.
* Si se elimina un producto, se debe guardar la fecha y hora de eliminación y el usuario que lo realizó.
* Si se crea un nuevo producto que ya fue eliminado anteriormente, se recuperará solo el nombre del mismo, es decir, no se creará uno distinto para evitar duplicaciones.
* Se deberá especificar un stock mínimo y un stock medio y estos podrán ser editados.
* Se deberá poder obtener el valor actual del stock de un producto, el mismo no es directamente modificable, deberá hacerse mediante una entrada o salida de dicho producto.
* La foto ingresada en la creación del producto no debe superar los 5 Mb (Mega bytes) y deberá ser .jpg o .png
* No se podrá ingresar mas de una foto por producto.
* Nombre, precio, peso y categoría serán campos obligatorios.
* Nombre y descripción deberán ser un campo alfanumérico.
* Precio y peso deberán ser campos decimales con hasta dos decimales y deberán tomar valores > 0.
* Stock mínimo y medio deberán ser campos enteros y ≥ 0.
* El stock medio debe ser >stock mínimo.
* Al crear un nuevo producto por defecto se le asigna valor 0.
* Se debe guardar el usuario que elimine un producto.

**USER 6: 
Historial de precios (1 punto)**
Como administrador quiero tener un detalle de los cambios de precio de los productos para tener un mayor control.

Criterios de Aceptación:

* Se deberá poder visualizar todos los cambios de precio realizados a un producto.
* Se deberá mostrar la fecha de modificación, el monto y el usuario que realizó el cambio.
* Se podrá filtrar por fecha y usuario.
* La lista se ordenará por defecto cronológicamente (del cambio más reciente al más antiguo).

**USER 8: 
Registro de usuario (8 puntos)**
Como cliente, quiero poder registrarme y crear una cuenta en la plataforma para realizar compras y acceder a mi historial de pedidos.

Criterios de Aceptación:

* Debe existir un formulario de registro que incluya: nombre, dirección de correo electrónico, dirección de envío, número de teléfono, contraseña y confirmación de contraseña.
* Nombre y número de teléfono deberán ser una cadena de caracteres.
* Dirección de envío deberá ser una cadena alfanumérica
* Todos los campos son obligatorios exceptuando número de teléfono y dirección de envío.
* El correo electrónico debe ser único (que no exista en la BD nuestra) y validado (que tenga formato email).
* Después del registro se implementa como control de seguridad adicional la verificación en dos pasos. Después de ingresar la contraseña, el sistema enviará un código de verificación único al correo electrónico registrado del usuario. El usuario deberá ingresar este código en la aplicación para completar el inicio de sesión. Este código será válido por un tiempo limitado (15 minutos) y solo podrá usarse una vez.
* Los clientes deben poder iniciar sesión con sus credenciales después de activar su cuenta.
* Un usuario podrá eliminarse lógicamente siempre y cuando no tenga asociado una compra.

**USER 9: 
Actualización de información personal (1 punto)**
Como cliente, quiero actualizar mi información personal y de contacto para asegurarme de que mis datos estén correctos.

Criterios de Aceptación:

* Debe existir una sección de "Perfil" donde los clientes puedan ver y editar su información personal.
* Los campos editables deben incluir: nombre, dirección de correo electrónico, dirección de envío y número de teléfono.
* Los cambios deben ser guardados y actualizados en la base de datos.
* La información de contacto actualizada debe reflejarse en futuras órdenes y comunicaciones.

**Total de puntos: 23**

## 3. DEFINITION OF DONE (DoD)
Definition of Done (DoD):

El Definition of Done es un conjunto de criterios que debe cumplir una tarea, historia de usuario o incremento de producto para considerarse completa. Este marco asegura que todos los aspectos necesarios para la finalización de un trabajo sean abordados antes de que se considere terminado. En el contexto de este proyecto, el DoD puede incluir:

**Código Completo:**
* El código está implementado y revisado por pares.
* Se han ejecutado y pasado todas las pruebas unitarias y de integración.
* Documentación:
* La documentación del código y del producto está actualizada.
* Los requisitos y especificaciones están documentados y se han cumplido.
* Las versiones del código están actualizadas en el repositorio correspondiente.
**Pruebas:**
* Se han realizado pruebas funcionales, de integración y de aceptación.
* Los defectos identificados durante las pruebas han sido resueltos.
**Cumplimiento de Requisitos:**
* Todos los criterios de aceptación para la historia de usuario o tarea están cumplidos.
* La funcionalidad implementada ha sido revisada y aprobada por el Product Owner.
**Despliegue:**
* La funcionalidad está desplegada en el entorno de staging y ha pasado todas las pruebas previas al despliegue.
* Se han realizado pruebas en el entorno de producción si es necesario.
**Revisión y Aprobación:**
* La funcionalidad ha sido revisada y aceptada por el equipo de QA y el Product Owner.
* Todos los stakeholders relevantes han revisado y aprobado la funcionalidad.
**Mantenimiento y Soporte:**
* El equipo ha proporcionado instrucciones para el mantenimiento y el soporte, si es necesario.
* Se han hecho los ajustes finales basados en feedback recibido en etapas finales del desarrollo.
## 4. DEFINITION OF READY (DoR)


El Definition of Ready establece los criterios que deben cumplirse antes de que una tarea, historia de usuario o ítem del backlog pueda ser abordado por el equipo de desarrollo. Esto asegura que el trabajo esté suficientemente definido y claro para comenzar. En este proyecto, el DoR puede incluir:

**Claridad de Requisitos:**
* Los requisitos están claramente definidos y comprendidos por el equipo.
* La historia de usuario o tarea tiene criterios de aceptación específicos y medibles.
**Prioridad:**
* La tarea está priorizada en el Product Backlog y tiene un valor claro para el negocio o el cliente.
**Dependencias:**
* Todas las dependencias externas y bloqueos han sido identificados y resueltos.
* No hay impedimentos que impidan comenzar el trabajo.
**Estimación:**
* La tarea ha sido estimada por el equipo en términos de esfuerzo y tiempo.
* Los detalles necesarios para la estimación han sido proporcionados.
**Recursos:**
* Los recursos necesarios (humanos, técnicos y de soporte) están disponibles y asignados para la tarea.
* El equipo tiene acceso a las herramientas y entornos necesarios para realizar el trabajo.
**Documentación:**
* La historia de usuario o tarea está documentada en el formato adecuado (user stories).
* Se han incluido detalles adicionales, como mocks, prototipos o documentos de diseño si es necesario.
**Aceptación del Product Owner:**
* El Product Owner ha revisado y aceptado la historia de usuario o tarea para que se pueda comenzar a trabajar en ella.