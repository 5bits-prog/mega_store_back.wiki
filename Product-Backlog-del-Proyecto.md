**HISTORIAS DE USUARIO**

### **GESTIÓN DE PRODUCTOS**
### USER 1 : ABM producto

Como administrador, quiero poder agregar, modificar y eliminar productos al catálogo, incluyendo información detallada y fotos, para mantener actualizado el inventario.

Criterios de Aceptación:

- El formulario de creación de productos debe permitir ingresar: nombre, descripción, precio, foto, peso.
- El formulario de creación debe poder permitir seleccionar una categoría, una o más sucursales, una marca, un talle y un color
- Se deberá guardar automáticamente la fecha y hora de creación
- Las imágenes deben poder cargarse y previsualizarse antes de guardarlas.
- Los productos deben ser listados en el catálogo después de ser agregados y guardados.
- Antes de eliminar, se debe mostrar una confirmación para evitar eliminaciones accidentales.
- Los productos eliminados no se deben mostrar en pantalla.
- Debe ser posible eliminar productos incluso si tienen stock.
- Si se elimina un producto, se debe guardar la fecha y hora de eliminación y el usuario que lo realizó.
- Si se crea un nuevo producto que ya fue eliminado anteriormente, se recuperará solo el nombre del mismo, es decir, no se creará uno distinto para evitar duplicaciones.  
- Se deberá especificar un stock mínimo y un stock medio y estos podrán ser editados.
- Se deberá poder obtener el valor actual del stock de un producto, el mismo no es directamente modificable, deberá hacerse mediante una entrada o salida de dicho producto.
- La foto ingresada en la creación del producto no debe superar los 5 Mb (Mega bytes) y deberá ser .jpg o .png
- No se podrá ingresar mas de una foto por producto.
- Nombre, precio, peso, stock mínimo, stock medio y categoría serán campos obligatorios.
- Nombre y descripción deben tener un caracter como mínimo y 100 como máximo
- Nombre y descripción deberán ser un campo alfanumérico.
- Precio y peso deberán ser campos decimales y deberán tomar valores > 0.
- Stock mínimo y medio deberán ser campos enteros y ≥ 0.
- El stock medio debe ser >stock mínimo.
- Al crear un nuevo producto al stock actual se le asignará valor 0 por defecto.
- Se debe guardar el usuario que elimine un producto.
 
Esfuerzo: Alto
Complejidad: Alta
Incertidumbre: Baja
Puntos: 8

### USER 2: ABM categoría

Como administrador quiero registrar una nueva categoría de producto para poder categorizarlos.

Criterios de aceptación:

- Se debe verificar que la categoría no se encuentre previamente registrada.
- El nombre de categoría debe ser una cadena de caracteres.
- El número de caracteres deberá ser mínimo 1 y máximo 100.
- No debe ser posible eliminar una categoría que se encuentre asignada a un producto.
- Si se crea una nueva categoría con el mismo nombre de una ya eliminada anteriormente, se recuperará solo el nombre de la misma, es decir, no se creará una distinta (para evitar duplicaciones). 
- Si alguna categoría es eliminada, solo se ocultará el nombre de esta para poder ser recuperada en un futuro.
- Si se elimina una categoría, se debe guardar la fecha y hora de eliminación.
- Debe ser posible editar una categoría.
 
Esfuerzo: Medio
Complejidad: Baja
Incertidumbre: Baja
Puntos: 3

### USER 3: ABM marca

Como administrador quiero registrar una nueva marca para poder clasificar los productos en base a su marca.

Criterios de aceptación:

- Se debe verificar que la marca no se encuentre previamente registrada.
- El número de caracteres deberá ser mínimo 1 y máximo 100.
- La marca debe ser una cadena de caracteres.
- No debe ser posible eliminar una marca que se encuentre asignada a un producto.
- Si alguna marca es eliminada, solo se ocultará el nombre de esta para poder ser recuperada en un futuro.
- Si se crea una nueva marca con el mismo nombre de una ya eliminada anteriormente, se recuperará solo el nombre de la misma, es decir, no se creará una distinta (para evitar duplicaciones). 
- Si se elimina una marca, se debe guardar la fecha y hora de eliminación.
- Debe ser posible editar una marca.
 
Esfuerzo: Medio
Complejidad: Baja
Incertidumbre: Baja
Puntos: 3

### USER 4: ABM talle

Como administrador quiero registrar una nuevo talle de producto para poder categorizarlos.

Criterios de aceptación:

- Se debe verificar que el talle no se encuentre previamente registrado.
- El número de caracteres deberá ser mínimo 1 y máximo 100.
- El talle debe ser una cadena de caracteres alfanuméricos.
- No debe ser posible eliminar un talle que se encuentre asignado a un producto existente.
- Si se crea un nuevo talle con el mismo nombre de uno ya eliminado anteriormente, se recuperará solo el nombre del mismo, es decir, no se creará uno distinto (para evitar duplicaciones). 
- Si algún talle es eliminado, solo se ocultará el nombre de este para poder recuperarlo en un futuro.
- Si se elimina un talle, se debe guardar la fecha y hora de eliminación.
- Debe ser posible editar un talle.
 
Esfuerzo: Medio
Complejidad: Baja
Incertidumbre: Baja
Puntos: 3

### USER 5: ABM color

Como administrador quiero registrar un color de producto para poder categorizarlos.

Criterios de aceptación:

- Se debe verificar que el color no se encuentre previamente registrado.
- El número de caracteres deberá ser mínimo 1 y máximo 100.
- El color debe ser una cadena de caracteres alfanuméricos.
- No debe ser posible eliminar un color que se encuentre asignado a un producto existente.
- Si algún color es eliminado, solo se ocultará el nombre de este para poder recuperarlo en un futuro.
- Si se elimina un color, se debe guardar la fecha y hora de eliminación.
- Si se crea un nuevo color con el mismo nombre de uno ya eliminado anteriormente, se recuperará solo el nombre del mismo, es decir, no se creará uno distinto (para evitar duplicaciones). 
- Debe ser posible editar un color.
 
Esfuerzo: Medio
Complejidad: Baja
Incertidumbre: Baja
Puntos: 3

### USER 6: Historial de precios

Como administrador quiero tener un detalle de los cambios de precio de los productos para tener un mayor control.

Criterios de Aceptación:

- Se deberá poder visualizar todos los cambios de precio realizados a un producto.
- Se deberá mostrar la fecha de modificación, el monto y el usuario que realizó el cambio.
- Se podrá filtrar por fecha y usuario.
- La lista se ordenará por defecto cronológicamente (del cambio más reciente al más antiguo).
 
Esfuerzo: Baja
Complejidad: Baja
Incertidumbre: Baja
Puntos: 1

### GESTIÓN DE SUCURSALES

### USER 7: ABM sucursal

Como administrador quiero poder registrar las distintas sucursales en la plataforma para poder asignar productos a ellas para poder obtener estadísticas sobre las ventas por sucursal.

Criterios de Aceptación:

- Debe existir un formulario de registro que incluya: Nombre, descripción.
- El número de caracteres deberá ser mínimo 1 y máximo 100.
- Nombre y descripción deben ser campos de caracteres alfanuméricos.
- Nombre es un campo obligatorio.
- El nombre de la sucursal debe ser único.
- Se debe poder eliminar una sucursal a la cual no haya ningún producto asociado.
- Se debe poder recuperar una sucursal eliminada.
- Se debe poder modificar una sucursal.
- Si se crea una nueva sucursal con el mismo nombre de una ya eliminada anteriormente, se recuperará solo el nombre de la misma, es decir, no se creará una distinta (para evitar duplicaciones). 
- Si se elimina una sucursal, se debe guardar la fecha y hora de eliminación.
 
Esfuerzo: Medio
Complejidad: Baja
Incertidumbre: Baja
Puntos: 3

### **GESTIÓN DE USUARIOS**

### USER 8: Registro de usuario

Como cliente, quiero poder registrarme y crear una cuenta en la plataforma para realizar compras y acceder a mi historial de pedidos.

Criterios de Aceptación:

- Debe existir un formulario de registro que incluya: nombre, dirección de correo electrónico, dirección de envío, número de teléfono, contraseña y confirmación de contraseña.
- Nombre y número de teléfono deberán ser una cadena de caracteres.
- Nombre deberá tener mínimo 1 y máximo 100 caracteres.
- Dirección de envío deberá ser una cadena alfanumérica de máximo 100 caracteres.
- Todos los campos son obligatorios exceptuando número de teléfono y dirección de envío.
- El correo electrónico debe ser único (que no exista en la BD nuestra) y validado (que tenga formato email).
- Después del registro se implementa como control de seguridad adicional la verificación en dos pasos. Después de ingresar la contraseña, el sistema enviará un código de verificación único al correo electrónico registrado del usuario. El usuario deberá ingresar este código en la aplicación para completar el inicio de sesión. Este código será válido por un tiempo limitado (15 minutos) y solo podrá usarse una vez.
- Los clientes deben poder iniciar sesión con sus credenciales después de activar su cuenta.
- Un usuario podrá eliminarse lógicamente siempre y cuando no tenga asociado una compra.
 
Esfuerzo: Alto
Complejidad: Alta
Incertidumbre: Baja
Puntos: 8

### USER 9: Actualización de información personal

Como cliente, quiero actualizar mi información personal y de contacto para asegurarme de que mis datos estén correctos.

Criterios de Aceptación:

- Debe existir una sección de "Perfil" donde los clientes puedan ver y editar su información personal.
- Los campos editables deben incluir: nombre, dirección de correo electrónico, dirección de envío y número de teléfono.
- Los cambos deben cumplir con los mismos requisitos que en el registro en cuanto a cantidad máxima y mínima de caracteres, si se permiten números,etc.
- Los cambios deben ser guardados y actualizados en la base de datos.
- La información de contacto actualizada debe reflejarse en futuras órdenes y comunicaciones.
- El usuario debe tener permiso para editar los campos

Esfuerzo: Baja
Complejidad: Baja
Incertidumbre: Baja
Puntos: 1

### USER 10: Recuperación de contraseña

Como cliente, quiero recuperar mi contraseña en caso de olvido para acceder nuevamente a mi cuenta.

Criterios de Aceptación:

- Debe haber un enlace "¿Olvidaste tu contraseña?" en la página de inicio de sesión.
- El cliente debe poder ingresar su dirección de correo electrónico para recibir un enlace de restablecimiento.
- Al hacer clic en el enlace de restablecimiento, el cliente debe ser redirigido a una página donde pueda ingresar una nueva contraseña.
- La nueva contraseña debe cumplir con los requisitos de seguridad definidos: deberá tener longitud mínima de 8 caracteres, al menos una mayúscula, una minúscula y un número.
 
Esfuerzo: Alto
Complejidad: Media
Incertidumbre: Baja
Puntos: 5

### USER 11: Gestión de privacidad de usuario

Como cliente que se preocupa por su privacidad, quiero que mi sesión en la aplicación esté protegida contra posibles intentos de suplantación de identidad o secuestro de sesión, para poder utilizarla con confianza.

Criterios de aceptación:

- La sesión del usuario está protegida mediante técnicas de tokens de sesión seguros
- La sesión del usuario se cerrará cada vez que este salga de la página.
 
Esfuerzo: Medio
Complejidad: Media
Incertidumbre: Alta
Puntos: 8

### USER 12: Gestión de usuarios

Como administrador de la aplicación, quiero poder gestionar los roles de usuario y sus permisos correspondientes, para asegurar que cada usuario tenga acceso solo a las funcionalidades y datos necesarios para su trabajo.

Criterios de aceptación:

- El administrador puede asignar roles a los usuarios y modificar los permisos asociados a cada rol.
- Los cambios en los roles y permisos se reflejan correctamente en el sistema y afectan al acceso de los usuarios a las diferentes funcionalidades.
- El administrador puede crear, modificar y eliminar los roles.
- Un rol no se puede eliminar si tiene un usuario utilizando el mismo.
 
Esfuerzo: Alto
Complejidad: Alta
Incertidumbre: Baja
Puntos: 8

### USER 13: Gestión de actividad de usuarios

Como auditor de seguridad, quiero poder revisar un registro detallado de todas las actividades relacionadas con el inicio de sesión, para detectar y responder rápidamente a cualquier comportamiento anómalo o sospechoso.

Criterios de aceptación:

- Se deberá mantener un registro detallado de todas las actividades relacionadas con el inicio de sesión (fecha y hora de inicio de sesión, fecha hora en que se recuperó una contraseña, fecha y hora de inicios de sesión fallidos)
- Se proporcionan filtros por fecha y hora, nombre o email de usuario, actividad (inicio de sesión exitoso, inicio de sesión fallido, recuperación de contraseña)
 
Esfuerzo: Medio
Complejidad: Alto
Incertidumbre: Media
Puntos: 8

### USER 14: Gestión de historial de compras

Como administrador quiero visualizar el historial de compras de un usuario para tener un control sobre los movimientos del negocio

Criterios de aceptación:

- Se deberá listar todas las compras realizadas por el usuario junto con la fecha y hora, monto, dirección de envío.
- Se podrá filtrar por fecha, hora, monto, usuario, dirección de envío.
 
Esfuerzo: Bajo
Complejidad: Bajo
Incertidumbre: Bajo
Puntos: 1
Esta user se tomara como Canónica para poder estimar las demás.

### **GESTIÓN DE PEDIDOS**

### USER 15: Carrito de compras

Como cliente, quiero poder agregar productos a mi carrito de compras y proceder al pago para completar mi compra.

Criterios de Aceptación:

- Los clientes deben poder agregar productos al carrito de compras.
- El carrito de compras debe mostrar los productos agregados, incluyendo nombre, cantidad, precio y total.
- Debe haber una opción para revisar el carrito
- Los clientes deben poder eliminar productos o cambiar cantidades antes de proceder al pago.
- El cliente deberá seleccionar una forma de pago para luego confirmar la compra.
- Para confirmar la compra se deberá contar con al menos un producto dentro del carrito
- Se podrá seleccionar solo una forma de pago
 
Esfuerzo: Alto
Complejidad: Alta
Incertidumbre: Baja
Puntos: 13

### USER 16: Gestión de estado de pedidos

Como administrador, quiero ver y gestionar el estado de todos los pedidos para asegurarme de que se procesen correctamente.

Criterios de Aceptación:

- Debe haber un panel de administración para ver todos los pedidos con detalles como: ID del pedido, estado, cliente, y total del pedido.
- Debe ser posible actualizar el estado de un pedido (por ejemplo, "En proceso", "Enviado", "Completado").
- Los cambios en el estado del pedido deben notificarse a los clientes por correo electrónico.
- Debe existir la posibilidad de ver el historial de pedidos y detalles de cada pedido.
 
Esfuerzo: Medio
Complejidad: Media
Incertidumbre: Baja
Puntos: 3

### User 17: ABM estado

Como administrador quiero registrar, modificar o eliminar un estado de pedido para poder hacer un seguimiento del mismo.

Criterios de aceptación:

- Se debe verificar que el estado no se encuentre previamente registrado.
- El nombre del estado debe ser una cadena de caracteres.
- Debe ser posible eliminar un estado y ocultarlo del administrador.
- Debe ser posible editar un estado.
- Un estado eliminado debe poder ser recuperado.
- Si se elimina un estado se debe guardar la fecha y hora de eliminación.
- Si se crea un nuevo estado con el mismo nombre de uno ya eliminado anteriormente, se recuperará solo el nombre del mismo, es decir, no se creará uno distinto (para evitar duplicaciones). 
 
Esfuerzo: Medio
Complejidad: Medio
Incertidumbre: Baja
Puntos: 3

### **GESTIÓN DE STOCK**

### USER 18: Alertas de stock

Como administrador, quiero recibir alertas cuando los niveles de Stock de un producto sean bajos para reabastecer a tiempo.

Criterios de Aceptación:

- El sistema debe enviar alertas cuando el stock de un producto cae por debajo de un umbral definido.
- Cuando se ingrese al stock de un producto, se debe poder visualizar un cartel con una alerta por un nivel bajo de stock.
 
Esfuerzo: Medio
Complejidad: Bajo
Incertidumbre: Bajo
Puntos: 3

### USER 19: Registro de entradas y salidas de stock

Como administrador, quiero registrar entradas y salidas de stock para mantener un control preciso.

Criterios de Aceptación:

- Se deberá ingresar el ID o nombre del producto.
- Se deberá seleccionar un producto y la opción modificar stock.
- Se deberá seleccionar la opción de ingresar o egresar stock (solo se podrá elegir una).
- Debe haber un formulario con los campos: Cantidad a ingresar o egresar, razón del ajuste.
- Se deberá guardar la fecha y hora de modificación del stock de forma automática.
- Se deberá calcular y mostrar el nuevo stock del producto.
- Se debe confirmar la operación y actualizar el stock del producto en la base de datos.

Esfuerzo: Medio
Complejidad: Medio
Incertidumbre: Baja
Puntos: 5

### USER 20: Gestión de stock de variantes

Como administrador, quiero gestionar inventarios para productos con variantes como tamaños o colores diferentes.

Criterios de Aceptación:

- Debe ser posible definir y gestionar variantes de productos (talle y color).
- Cada variante debe tener su propio nivel de inventario.
- Las variantes deben ser visibles en la página de producto para que los clientes puedan seleccionarlas antes de agregar al carrito.

Esfuerzo: Medio
Complejidad: Alta
Incertidumbre: Medio
Puntos: 8

### USER 21: Consultar stock de productos

Como administrador quiero visualizar el un listado de productos con su respectivo stock y nivel de reposición de los mismos (bajo, medio, alto) de un usuario para tener un mayor control de inventario.

Criterios de aceptación:

- Se deberá listar todos los productos junto con su stock actual y su nivel de reposición.
- Se podrá filtrar por producto y por nivel de reposición.

Esfuerzo: Baja
Complejidad: Baja
Incertidumbre: Baja
Puntos: 1

### **GESTIÓN DE PROMOCIONES Y DESCUENTOS**

### USER 22: ABM promoción

Como administrador, quiero crear y gestionar promociones para aumentar las ventas en períodos específicos.

Criterios de Aceptación:

- Debe existir una sección en el panel de administración para crear y gestionar promociones.
- Las promociones deben incluir detalles como: tipo de descuento (porcentaje o cantidad fija), productos aplicables, y fechas de validez.
- Se deberá generar automáticamente un código alfanumérico asociado a la promoción.
- Las promociones deben ser aplicables automáticamente durante el período válido.
- Si se crea una nueva promoción con el mismo nombre de una ya eliminada anteriormente, se recuperará solo el nombre de la misma, es decir, no se creará una distinta (para evitar duplicaciones). 

Esfuerzo: Medio
Complejidad: Medio
Incertidumbre: Baja
Puntos: 3

### USER 23: Utilizar código promocional

Como cliente, quiero aplicar códigos promocionales en mi compra para obtener descuentos.

Criterios de Aceptación:

- Debe haber un campo en el carrito de compras para ingresar códigos promocionales.
- Los códigos válidos deben aplicar descuentos automáticamente al total del pedido.
- Los clientes deben recibir mensajes de error claros si ingresan códigos promocionales no válidos o caducados.

Esfuerzo: Medio
Complejidad: Medio
Incertidumbre: Baja
Puntos: 5

### USER 24: Gestionar promociones

Como administrador, quiero revisar el impacto de las promociones en las ventas para evaluar su efectividad.

Criterios de Aceptación:

- Debe haber informes en el panel de administración para revisar el impacto de las promociones.
- Los informes deben incluir métricas como ventas totales durante la promoción, productos más vendidos, y uso de códigos promocionales.
- Los informes deben ser exportables a formatos comunes como PDF o Excel.

Esfuerzo: Bajo
Complejidad: Medio
Incertidumbre: Baja
Puntos: 3

### **GESTIÓN DE PAGOS**

### USER 25: Pago con tarjeta de crédito/débito

Como cliente, quiero seleccionar pago con tarjeta de crédito/débito para finalizar mi pedido.

Criterios de Aceptación:

- Deben ingresarse los datos de la tarjeta de crédito: número, nombre del titular, fecha de vencimiento como MM/AAAA y código de verificación de 3 o 4 dígitos.
- Un cliente puede pagar un pedido con una única forma de pago.
- Al confirmar el pedido debe registrarse el pago con la tarjeta utilizada.
- Al confirmar el pedido exitosamente se mostrará un mensaje indicando la fecha aproximada de entrega y se enviará un email al cliente con los datos de su compra: productos comprados, precio unitario, precio total, costo del envío, dirección de entrega, fecha aproximada de entrega y los últimos 4 dígitos de la tarjeta utilizada.
- En caso de que al momento de confirmar el pedido algún producto no tenga stock, se mostrará un mensaje de error indicando que el producto no está disponible.
- Se deberá verificar la existencia, tipo y validez de la tarjeta ingresada (VISA, Mastercard).

Esfuerzo: Alto
Complejidad: Alto 
Incertidumbre: Medio
Puntos: 13

### USER 26: Pago con efectivo o transferencia

Como cliente quiero pagar en efectivo o transferencia el monto de mi compra para confirmar mi pedido.

Criterios de aceptación:

- Se deberá seleccionar entre la opción efectivo o transferencia.
- Solo podrá ser seleccionada una única forma de pago.
- Si se elige transferencia se deberá mostrar los datos bancarios a donde realizar la transferencia (CBU, alias, banco, nombre del titular).
- Al confirmar el pedido exitosamente se enviará un email al cliente con los datos de su compra: productos comprados, precio unitario, precio total.

Esfuerzo: Alto
Complejidad: Alto
Incertidumbre: Medio
Puntos: 13

### USER 27: Pago con billetera virtual

Como cliente quiero pagar con una billetera virtual (Mercado Pago o PayPal) el monto de mi compra para confirmar mi pedido.

Criterios de aceptación:

- Se deberá seleccionar entre la opción Mercado Pago o Paypal.
- Solo podrá ser seleccionada una única forma de pago.
- Se deberá mostrar los datos de la cuenta para realizar el pago (CVU, alias, nombre del titular).
- Se deberá generar y mostrar el QR asociado a la compra para que el cliente pueda escanearlo y abonar.
- Al confirmar el pedido exitosamente se enviará un email al cliente con los datos de su compra: productos comprados, precio unitario, precio total.

Esfuerzo: Alto
Complejidad: Alto
Incertidumbre: Medio
Puntos: 13

### USER 28: Gestión de cobros

Como administrador, quiero ver el estado de los pagos de los pedidos para asegurarme de que se han procesado correctamente.

Criterios de Aceptación:

- Debe haber una sección en el panel de administración para ver el estado de los pagos de todos los pedidos.
- Los estados deben incluir: "Pagado", "Pendiente", "Fallido".
- Debe ser posible revisar detalles del pago, incluyendo método de cobro, fecha, nombre y apellido del cliente.

Esfuerzo: Bajo
Complejidad: Baja
Incertidumbre: Baja
Puntos: 3

### USER 29: Gestión de errores transaccionales

Como administrador, quiero manejar transacciones fallidas o pagos rechazados para resolver problemas con los clientes.

Criterios de Aceptación:

- El sistema debe notificar automáticamente transacciones fallidas o rechazadas.
- Debe ser posible ver y gestionar transacciones fallidas en el panel de administración.
- Los clientes deben recibir notificaciones claras sobre problemas de pago y las acciones a seguir.

Esfuerzo: Medio
Complejidad: Medio
Incertidumbre: Baja
Puntos: 3

### USER 30: Registrar venta

Como administrador quiero registrar una venta para tener un control de stock y de salidas de productos.

Criterios de Aceptación:

- Se debe registrar la venta de forma automática una vez que se verifique que el pago fue realizado.
- Al registrarse la venta, automáticamente tiene que modificarse el stock de todos los productos vendidos.
- Se debe registrar fecha y hora de la venta, numero de venta (generado automáticamente en serie), cliente, monto total y subtotal, dirección de envío, código postal, monto del envío, detalle de forma de pago, detalle de promociones y descuentos.
- Una vez registrada la venta esta no podrá ser eliminada ni modificada.

Esfuerzo: Alto
Complejidad: Media
Incertidumbre: Bajo
Puntos: 5

### **GESTIÓN DE ENVÍOS**

### USER 31: Envío de pedido

Como cliente quiero seleccionar un método de envío para poder recibir mi pedido

Criterios de aceptación:

- Se deberá ingresar el código postal de la localidad en la que se quiere recibir el pedido.
- Se deberá listar las opciones de envío correspondientes a ese código postal mostrando el centro de distribución, el valor de cada una de ellas (tomando en cuenta dos parámetros: código postal y peso), el tipo de envío (exprés, estándar, etc.) y el tiempo de demora aproximado.
- Deberá ser obligatorio seleccionar una sola opción de envío.
- La opción seleccionada debe reflejarse en el resumen del pedido y la confirmación del pedido.

Esfuerzo: Alto
Complejidad: Alto
Incertidumbre: Medio
Puntos: 13

### USER 32: Retiro por sucursal

Como cliente quiero retirar mi pedido en una de las sucursales de MegaStore para poder buscar mi pedido

Criterios de aceptación:

- Se deberán listar todas las sucursales con sus correspondientes direcciones y horarios de atención.
- Deberá ser obligatorio seleccionar una sola opción de retiro.
- La opción seleccionada debe reflejarse en el resumen del pedido y la confirmación del pedido.

Esfuerzo: Medio
Complejidad: Meida
Incertidumbre: Baja
Puntos: 5

### USER 33: Seguimiento de pedido

Como cliente, quiero rastrear el estado de mi envío en tiempo real para saber cuándo llegará mi pedido.

Criterios de Aceptación:

- Los clientes deben recibir un número de seguimiento una vez que el pedido ha sido enviado.
- Debe haber una página de seguimiento donde los clientes puedan ingresar su número de seguimiento para ver el estado actual del envío.
- La información de seguimiento debe actualizarse en tiempo real a partir de los datos proporcionados por el servicio de mensajería.

Esfuerzo: Alto
Complejidad: Medio
Incertidumbre: Baja
Puntos: 5

### USER 34: Integración con servicio de distribución

Como administrador, quiero integrar el sistema con servicios de distribución para automatizar el cálculo de costos de envío y el seguimiento.

Criterios de Aceptación:

- El sistema debe estar integrado con al menos un servicio de distribución para calcular costos de envío en función del peso y la dirección de entrega.
- El cálculo del costo de envío debe ser preciso y reflejarse durante el proceso de pago.
- La información de seguimiento debe ser generada automáticamente y enviada a los clientes.

Esfuerzo: Alto
Complejidad: Alto
Incertidumbre: Medio
Puntos: 13

### **INFORMES Y ESTADÍSTICAS**

### USER 35: Generación de informes de ventas

Como administrador, quiero generar informes de ventas para analizar el rendimiento de la tienda

Criterios de Aceptación:

- Debe haber un panel de informes que permita generar reportes de ventas por período (diario, semanal, mensual, anual).
- Los informes deben incluir métricas como ventas totales y productos más vendidos.
- Los informes deben poder visualizarse en gráficos de barras.

Esfuerzo: Medio
Complejidad: Medio
Incertidumbre: Medio
Puntos: 8

### USER 36: Generación de informes de clientes

Como administrador, quiero ver estadísticas sobre el comportamiento de los clientes para identificar tendencias y patrones

Criterios de Aceptación:

- Debe haber una sección de análisis de clientes que muestre datos como frecuencia de compra, valor promedio de la venta, y productos favoritos.
- Las estadísticas deben ser visualizables en gráficos de barras para facilitar la identificación de tendencias.

Esfuerzo: Medio
Complejidad: Medio
Incertidumbre: Medio
Puntos: 8

### USER 37: Exportación de informes

Como administrador, quiero exportar informes en formatos comunes como PDF para compartirlos con otros equipos.

Criterios de Aceptación:

- Todos los informes deben tener una opción para ser exportados a formatos PDF.
- Los archivos exportados deben mantener la integridad de los datos y el formato.
- Debe ser posible programar la generación y exportación de informes


Esfuerzo: Bajo
Complejidad: Medio
Incertidumbre: Medio
Puntos: 5

### SOPORTE Y ATENCIÓN AL CLIENTE

### USER 38: Envío de quejas

Como cliente, quiero enviar consultas o quejas a través del sistema para recibir asistencia.

**Criterios de Aceptación:**

- Debe haber un formulario de contacto o una sección de soporte en la plataforma.
- Los clientes deben poder describir su consulta o queja, y adjuntar archivos si es necesario.
- Las consultas deben ser enviadas al equipo de soporte y el cliente debe recibir una confirmación de recepción por email.

Esfuerzo: Bajo
Complejidad: Bajo
Incertidumbre: Bajo
Puntos: 2

### USER 39: Estado de quejas

Como cliente, quiero revisar el estado de mis consultas o quejas para saber si han sido atendidas.

Criterios de Aceptación:

- Los clientes deben poder ver un historial de sus consultas, el estado actual de cada una y sus respectivas respuestas.
- Los estados deben incluir: "Recibida", "En proceso", "Resuelta".
- Los clientes deben recibir notificaciones de actualización del estado por email.
- Se debe permitir visualizar el listado de tickets de las compras realizadas por el cliente

Esfuerzo: Medio
Complejidad: Medio
Incertidumbre: Medio
Puntos: 5

### USER 40: Gestión de quejas

Como administrador, quiero gestionar las consultas y quejas recibidas para asegurarme de que se resuelvan de manera oportuna.

Criterios de Aceptación:

- Debe haber un panel de administración para ver y gestionar todas las consultas y quejas de los clientes.
- Cada consulta debe mostrar detalles como la fecha de envío, descripción del problema, el estado, nombre y DNI del cliente.
- Debe ser posible asignar consultas a miembros del equipo de soporte y actualizar el estado a medida que se resuelvan.

Esfuerzo: Medio
Complejidad: Medio
Incertidumbre: Medio
Puntos: 8

> TOTAL USERS: 40
>