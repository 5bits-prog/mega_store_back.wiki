# Modelo `Categoria`

El modelo `Categoria` representa una entidad de una categoría en el sistema. A continuación, se describen sus atributos y métodos.

## Atributos

- **`id`** (`Integer`):
  - Clave primaria de la categoría.
  - Se genera automáticamente con la estrategia `GenerationType.IDENTITY`.

- **`nombre`** (`String`):
  - Nombre de la categoría.
  - Tiene una longitud mínima de 1 carácter y máxima de 100 caracteres.
  - No puede ser nulo.

- **`fechaEliminacion`** (`LocalDateTime`):
  - Representa la fecha en la que la categoría fue eliminada (si es que lo fue).
  - Puede ser `null` si la categoría no está eliminada.

---

# Endpoints

## 1. Crear una Categoría

- **Endpoint:** `POST /products/categoria`
- **Descripción:** Crea una nueva categoría en el sistema.
- **Cuerpo de la Solicitud:**
  - `nombre`: string (obligatorio, máximo 100 caracteres)
- **Respuestas:**
  - **201 Created**: Categoría creada exitosamente.
  - **400 Bad Request**: 
    - No se envió un nombre para la categoría.
    - El nombre contiene caracteres no permitidos.
    - Ya existe una categoría con este nombre.
  - **400 Error inesperado**: Error en el servicio.

---

## 2. Actualizar una Categoría

- **Endpoint:** `PUT /products/categoria`
- **Descripción:** Actualiza una categoría existente en el sistema.
- **Cuerpo de la Solicitud:**
  - `id`: integer (obligatorio)
  - `nombre`: string (obligatorio, máximo 100 caracteres)
- **Respuestas:**
  - **201 Created**: Categoría actualizada exitosamente.
  - **404 Not Found**: El ID no corresponde a ninguna categoría.
  - **400 Bad Request**: 
    - La categoría no se puede modificar porque está eliminada.
    - La categoría debe tener un nombre.
    - El nombre contiene caracteres no permitidos.
    - Ya existe una categoría con este nombre.
  - **400 Error inesperado**: Error en el servicio.

---

## 3. Recuperar una Categoría Eliminada

- **Endpoint:** `PUT /products/categoria/recuperar/{id}`
- **Descripción:** Recupera una categoría que ha sido eliminada.
- **Parámetros de Ruta:**
  - `id`: integer (obligatorio)
- **Respuestas:**
  - **200 OK**: Categoría recuperada exitosamente.
  - **400 Bad Request**: 
    - La categoría no está eliminada.
  - **404 Not Found**: El ID no corresponde a ninguna categoría.
  - **400 Error inesperado**: Error en el servicio.

---

## 4. Obtener Todas las Categorías

- **Endpoint:** `GET /products/categorias`
- **Descripción:** Obtiene una lista de todas las categorías.
- **Respuestas:**
  - **200 OK**: Lista de categorías devuelta exitosamente.

---

## 5. Obtener Categoría por ID

- **Endpoint:** `GET /products/categoria/{id}`
- **Descripción:** Obtiene una categoría específica por su ID.
- **Parámetros de Ruta:**
  - `id`: integer (obligatorio)
- **Respuestas:**
  - **200 OK**: Categoría devuelta exitosamente.
  - **400 Bad Request**: 
    - No se encontró la categoría con el ID.
    - No se puede traer un objeto que está eliminado.
  - **400 Error inesperado**: Error en el servicio.


# Testing

## 1. POST: Crear una categoría

### **Feature**: Crear una categoría  
  Como administrador, quiero crear una categoría para que esté disponible en el sistema.

### **Background**:
  - **Given** El servicio de categorías está disponible

### **Escenarios**:

- **Scenario**: Enviar una categoría válida  
  - **Given** Que el cuerpo del request contiene un nombre válido  
  - **When** Realizo un POST a `/products/categoria` con los datos  
  - **Then** La respuesta debe ser un código 201  
  - **And** La respuesta debe contener un objeto de categoría creado  
  - **And** El mensaje de respuesta debe ser "Created."
**Probado **

- **Scenario**: Enviar un cuerpo sin un nombre  
  - **Given** Que el cuerpo del request no contiene un nombre  
  - **When** Realizo un POST a `/products/categoria`  
  - **Then** La respuesta debe ser un código 400  
  - **And** El mensaje de respuesta debe ser "No se envió un nombre para la categoría."
**Probado (pasa) **

- **Scenario**: Enviar un nombre con caracteres no válidos  
  - **Given** Que el cuerpo del request contiene un nombre con caracteres no permitidos (comas, puntos, signos matemáticos, caracteres especiales)
  - **When** Realizo un POST a `/products/categoria`  
  - **Then** La respuesta debe ser un código 400  
  - **And** El mensaje de respuesta debe ser "El nombre debe estar formado únicamente por letras y números."
**probado (corregir)**

- **Scenario**: Enviar un nombre que ya existe y está eliminado  
  - **Given** Que el cuerpo del request contiene un nombre de una categoría eliminada  
  - **When** Realizo un POST a `/products/categoria`  
  - **Then** La respuesta debe ser un código 201  
  - **And** La categoría debe ser recuperada  
  - **And** El mensaje de respuesta debe ser "Created."
****probado** (corregir que no se pone null la fecha de eliminación y cambiar el orden de las validaciones)**

- **Scenario**: Enviar un nombre que ya existe y no está eliminado  
  - **Given** Que el cuerpo del request contiene un nombre de una categoría existente no eliminada  
  - **When** Realizo un POST a `/products/categoria`  
  - **Then** La respuesta debe ser un código 400  
  - **And** El mensaje de respuesta debe ser "Ya existe una categoría con este nombre."
**probado (pasa)**

- **Scenario**: Enviar una categoría sin formato correcto en el nombre  
  - **Given** Que el cuerpo del request contiene un nombre con formato incorrecto (espacios extra)  
  - **When** Realizo un POST a `/products/categoria`  
  - **Then** La respuesta debe ser un código 200  
  - **And** El nombre debe ser capitalizado y corregido  
  - **And** El mensaje de respuesta debe ser "Created."
**probado (falla)**

- **Scenario**: Error inesperado durante la creación  
  - **Given** Que el servicio de categorías falla inesperadamente  
  - **When** Realizo un POST a `/products/categoria`  
  - **Then** La respuesta debe ser un código 400  
  - **And** El mensaje de respuesta debe ser "Error: Error inesperado."

- **Scenario**: Enviar un argumento de tipo incorrecto  
  - **Given** Que el nombre no es del tipo correcto en el cuerpo del request  
  - **When** Realizo un POST a `/products/categoria`  
  - **Then** La respuesta debe ser un código 400  
  - **And** El mensaje de respuesta debe ser "El parámetro debe ser un número entero válido."
**probado(cambiar el mensaje)**

---

## 2. PUT: Actualizar una categoría

### **Feature**: Actualizar una categoría  
  Como administrador, quiero actualizar una categoría existente para mantener los datos actualizados en el sistema.

### **Background**:
  - **Given** El servicio de categorías está disponible

### **Escenarios**:

- **Scenario**: Actualizar una categoría válida  
  - **Given** Que el cuerpo del request contiene un ID válido y un nombre válido  
  - **When** Realizo un PUT a `/products/categoria` con los datos  
  - **Then** La respuesta debe ser un código 201  
  - **And** La respuesta debe contener un objeto de categoría actualizado  
  - **And** El mensaje de respuesta debe ser "Created."
**probado** (pasa)
- **Scenario**: Enviar una categoría sin ID  
  - **Given** Que el cuerpo del request no contiene un ID  
  - **When** Realizo un PUT a `/products/categoria`  
  - **Then** La respuesta debe ser un código 404  
  - **And** El mensaje de respuesta debe ser "El ID no corresponde a ninguna categoría."
**probado** **(pasa)**

- **Scenario**: Enviar una categoría con ID de una categoría eliminada  
  - **Given** Que el cuerpo del request contiene un ID de una categoría eliminada  
  - **When** Realizo un PUT a `/products/categoria`  
  - **Then** La respuesta debe ser un código 400  
  - **And** El mensaje de respuesta debe ser "La categoría no se puede modificar debido a que se encuentra eliminada."
**probado (pasa)**

- **Scenario**: Enviar una categoría sin nombre  
  - **Given** Que el cuerpo del request contiene un ID válido pero sin nombre  
  - **When** Realizo un PUT a `/products/categoria`  
  - **Then** La respuesta debe ser un código 400  
  - **And** El mensaje de respuesta debe ser "La categoría debe tener un nombre."
**probado (pasa)**

- **Scenario**: Enviar un nombre con caracteres no válidos  
  - **Given** Que el cuerpo del request contiene un ID válido y un nombre con caracteres no permitidos  
  - **When** Realizo un PUT a `/products/categoria`  
  - **Then** La respuesta debe ser un código 400  
  - **And** El mensaje de respuesta debe ser "El nombre debe estar formado únicamente por letras."
**probado (corregir)**

- **Scenario**: Enviar un nombre de una categoría que ya existe  
  - **Given** Que el cuerpo del request contiene un ID válido y un nombre de una categoría existente  
  - **When** Realizo un PUT a `/products/categoria`  
  - **Then** La respuesta debe ser un código 400  
  - **And** El mensaje de respuesta debe ser "Ya existe una categoría con este nombre, no puede haber dos categorías con el mismo nombre."
**probado (pasa)**

- **Scenario**: Error inesperado durante la actualización  
  - **Given** Que el servicio de categorías falla inesperadamente  
  - **When** Realizo un PUT a `/products/categoria`  
  - **Then** La respuesta debe ser un código 400  
  - **And** El mensaje de respuesta debe ser "Error: Error inesperado."
**probado**

---

## 3. DELETE: Recuperar una categoría eliminada

### **Feature**: Recuperar una categoría eliminada  
  Como administrador, quiero recuperar una categoría eliminada para reutilizarla en el sistema.

### **Background**:
  - **Given** El servicio de categorías está disponible

### **Escenarios**:

- **Scenario**: Recuperar una categoría eliminada correctamente  
  - **Given** Que la categoría con el ID proporcionado está eliminada  
  - **When** Realizo un PUT a `/products/categoria/recuperar/{id}`  
  - **Then** La respuesta debe ser un código 200  
  - **And** El mensaje de respuesta debe ser "OK."
**Probado (pasa)**

- **Scenario**: Recuperar una categoría que no está eliminada  
  - **Given** Que la categoría con el ID proporcionado no está eliminada  
  - **When** Realizo un PUT a `/products/categoria/recuperar/{id}`  
  - **Then** La respuesta debe ser un código 400  
  - **And** El mensaje de respuesta debe ser "La categoría ya no se encuentra eliminada, se debe enviar el ID de una categoría eliminada."
**probado (pasa)**

- **Scenario**: Recuperar una categoría con un ID inexistente  
  - **Given** Que no existe una categoría con el ID proporcionado  
  - **When** Realizo un PUT a `/products/categoria/recuperar/{id}`  
  - **Then** La respuesta debe ser un código 404  
  - **And** El mensaje de respuesta debe ser "El ID no corresponde a ninguna categoría."
**probado (pasa)**

- **Scenario**: Error inesperado durante la recuperación  
  - **Given** Que el servicio de categorías falla inesperadamente  
  - **When** Realizo un PUT a `/products/categoria/recuperar/{id}`  
  - **Then** La respuesta debe ser un código 400  
  - **And** El mensaje de respuesta debe ser "Error: Error inesperado."

- **Scenario**: Enviar un parámetro de tipo incorrecto para el ID  
  - **Given** Que el ID proporcionado no es un entero  
  - **When** Realizo un PUT a `/products/categoria/recuperar/{id}`  
  - **Then** La respuesta debe ser un código 400  
  - **And** El mensaje de respuesta debe ser "El parámetro '{id}' debe ser un número entero válido."
**probado (pasa)**

---

## 4. GET: Obtener todas las categorías

### **Feature**: Obtener todas las categorías  
  Como cliente, quiero obtener todas las categorías para ver las disponibles en el sistema.

### **Escenarios**:

- **Scenario**: Obtener todas las categorías exitosamente.  
  - **Given** Soy un cliente  
  - **When** Envío un GET a `/products/categorias`  
  - **Then** La respuesta debe ser un código 200  
  - **And** El cuerpo de la respuesta debe contener una lista de categorías  
  - **And** Cada categoría debe tener atributos válidos como "id" y "nombre."
**probado (pasa)**
- **Scenario**: Obtener todas las categorías exitosamente  
  - **Given** Soy un cliente  
  - **And** No existe ninguna categoría
  - **When** Envío un GET a `/products/categoria/1`  
  - **Then** La respuesta debe ser un código 200  
  - **And** El cuerpo de la respuesta debe contener una lista vacía 
  - **And** El cuerpo de la respuesta debe contener el mensaje "No hay categorías creadas."
agregar

---

## 5. GET: Obtener categoría por ID

### **Feature**: Obtener categoría por ID  
  Como cliente, quiero obtener una categoría por su ID para ver los detalles de la categoría específica.

### **Escenarios**:

- **Scenario**: Obtener categoría por ID exitosamente  
  - **Given** Soy un cliente  
  - **And** Existe una categoría con el ID 1  
  - **When** Envío un GET a `/products/categoria/1`  
  - **Then** La respuesta debe ser un código 200  
  - **And** El cuerpo de la respuesta debe contener la categoría con ID 1  
  - **And** La categoría debe tener un atributo válido "nombre."
**probado (pasa)**

- **Scenario**: Obtener categoría con ID inexistente  
  - **Given** Soy un cliente  
  - **And** No existe una categoría con el ID 999  
  - **When** Envío un GET a `/products/categoria/999`  
  - **Then** La respuesta debe ser un código 400  
  - **And** El cuerpo de la respuesta debe contener el mensaje "No se encontró la categoría con el ID."
**probado (pasa)**

- **Scenario**: Obtener categoría eliminada  
  - **Given** Soy un cliente  
  - **And** Existe una categoría con el ID 2 pero está marcada como eliminada  
  - **When** Envío un GET a `/products/categoria/2`  
  - **Then** La respuesta debe ser un código 400  
  - **And** El cuerpo de la respuesta debe contener el mensaje "No se puede traer un objeto que esté eliminado."
**probado (pasa)**

- **Scenario**: Obtener categoría con ID inválido  
  - **Given** Soy un cliente  
  - **When** Envío un GET a `/products/categoria/abc`  
  - **Then** La respuesta debe ser un código 400  
  - **And** El cuerpo de la respuesta debe contener el mensaje "El parámetro 'id' debe ser un número entero válido."
**probado (pasa)**


