## Testing

### POST

Feature: Crear una categoría
  Como administrador
  Quiero crear una categoría
  Para que esté disponible en el sistema

  Background:
    Given El servicio de categorías está disponible

  Scenario: Enviar una categoría válida
    Given Que el cuerpo del request contiene un nombre válido
    When Realizo un POST a "/products/categoria" con los datos
    Then La respuesta debe ser un código 201
    And La respuesta debe contener un objeto de categoría creado
    And El mensaje de respuesta debe ser "Created."

  Scenario: Enviar un cuerpo sin un nombre
    Given Que el cuerpo del request no contiene un nombre
    When Realizo un POST a "/products/categoria"
    Then La respuesta debe ser un código 400
    And El mensaje de respuesta debe ser "No se envio un nombre para la categoria."

  Scenario: Enviar un nombre con caracteres no válidos
    Given Que el cuerpo del request contiene un nombre con caracteres no permitidos
    When Realizo un POST a "/products/categoria"
    Then La respuesta debe ser un código 400
    And El mensaje de respuesta debe ser "El nombre debe estar formado unicamente por letras."

  Scenario: Enviar un nombre que ya existe y está eliminado
    Given Que el cuerpo del request contiene un nombre de una categoría eliminada
    When Realizo un POST a "/products/categoria"
    Then La respuesta debe ser un código 201
    And La categoría debe ser recuperada
    And El mensaje de respuesta debe ser "Created."

  Scenario: Enviar un nombre que ya existe y no está eliminado
    Given Que el cuerpo del request contiene un nombre de una categoría existente no eliminada
    When Realizo un POST a "/products/categoria"
    Then La respuesta debe ser un código 400
    And El mensaje de respuesta debe ser "Ya existe una categoria con este nombre."

  Scenario: Enviar una categoría sin formato correcto en el nombre
    Given Que el cuerpo del request contiene un nombre con formato incorrecto (espacios extra)
    When Realizo un POST a "/products/categoria"
    Then La respuesta debe ser un código 200
    And El nombre debe ser capitalizado y corregido
    And La respuesta debe ser "Created."

  Scenario: Error inesperado durante la creación
    Given Que el servicio de categorías falla inesperadamente
    When Realizo un POST a "/products/categoria"
    Then La respuesta debe ser un código 400
    And El mensaje de respuesta debe ser "Error: Error inesperado."

  Scenario: Enviar un argumento de tipo incorrecto
    Given Que el nombre no es del tipo correcto en el cuerpo del request
    When Realizo un POST a "/products/categoria"
    Then La respuesta debe ser un código 400
    And El mensaje de respuesta debe ser "El parámetro debe ser un número entero válido."

### PUT

Feature: Actualizar una categoría
  Como administrador
  Quiero actualizar una categoría existente
  Para mantener los datos actualizados en el sistema

  Background:
    Given El servicio de categorías está disponible

  Scenario: Actualizar una categoría válida
    Given Que el cuerpo del request contiene un ID válido y un nombre válido
    When Realizo un PUT a "/products/categoria" con los datos
    Then La respuesta debe ser un código 201
    And La respuesta debe contener un objeto de categoría actualizado
    And El mensaje de respuesta debe ser "Created."

  Scenario: Enviar una categoría sin ID
    Given Que el cuerpo del request no contiene un ID
    When Realizo un PUT a "/products/categoria"
    Then La respuesta debe ser un código 404
    And El mensaje de respuesta debe ser "El id no corresponde a ninguna categoria."

  Scenario: Enviar una categoría con ID de una categoría eliminada
    Given Que el cuerpo del request contiene un ID de una categoría eliminada
    When Realizo un PUT a "/products/categoria"
    Then La respuesta debe ser un código 400
    And El mensaje de respuesta debe ser "La categoria no se puede modificar debido a que se encuentra eliminada."

  Scenario: Enviar una categoría sin nombre
    Given Que el cuerpo del request contiene un ID válido pero sin nombre
    When Realizo un PUT a "/products/categoria"
    Then La respuesta debe ser un código 400
    And El mensaje de respuesta debe ser "La categoria debe tener un nombre."

  Scenario: Enviar un nombre con caracteres no válidos
    Given Que el cuerpo del request contiene un ID válido y un nombre con caracteres no permitidos
    When Realizo un PUT a "/products/categoria"
    Then La respuesta debe ser un código 400
    And El mensaje de respuesta debe ser "El nombre debe estar formado unicamente por letras."

  Scenario: Enviar un nombre de una categoría que ya existe
    Given Que el cuerpo del request contiene un ID válido y un nombre de una categoría existente
    When Realizo un PUT a "/products/categoria"
    Then La respuesta debe ser un código 400
    And El mensaje de respuesta debe ser "Ya existe una categoria con este nombre."

  Scenario: Error inesperado durante la actualización
    Given Que el servicio de categorías falla inesperadamente
    When Realizo un PUT a "/products/categoria"
    Then La respuesta debe ser un código 400
    And El mensaje de respuesta debe ser "Error: Error inesperado."

### DELETE

Feature: Recuperar una categoría eliminada
  Como administrador
  Quiero recuperar una categoría eliminada
  Para reutilizarla en el sistema

  Background:
    Given El servicio de categorías está disponible

  Scenario: Recuperar una categoría eliminada correctamente
    Given Que la categoría con el ID proporcionado está eliminada
    When Realizo un PUT a "/products/categoria/recuperar/{id}"
    Then La respuesta debe ser un código 200
    And El mensaje de respuesta debe ser "OK."

  Scenario: Recuperar una categoría que no está eliminada
    Given Que la categoría con el ID proporcionado no está eliminada
    When Realizo un PUT a "/products/categoria/recuperar/{id}"
    Then La respuesta debe ser un código 400
    And El mensaje de respuesta debe ser "La categoria ya no se encuentra eliminada."

  Scenario: Recuperar una categoría con un ID inexistente
    Given Que no existe una categoría con el ID proporcionado
    When Realizo un PUT a "/products/categoria/recuperar/{id}"
    Then La respuesta debe ser un código 404
    And El mensaje de respuesta debe ser "El id no corresponde a ninguna categoria."

  Scenario: Error inesperado durante la recuperación
    Given Que el servicio de categorías falla inesperadamente
    When Realizo un PUT a "/products/categoria/recuperar/{id}"
    Then La respuesta debe ser un código 400
    And El mensaje de respuesta debe ser "Error: Error inesperado."

  Scenario: Enviar un parámetro de tipo incorrecto para el ID
    Given Que el ID proporcionado no es un entero
    When Realizo un PUT a "/products/categoria/recuperar/{id}"
    Then La respuesta debe ser un código 400
    And El mensaje de respuesta debe ser "El parámetro '{id}' debe ser un número entero válido."

### GET

#### GENERAL

Feature: Obtener todas las categorías
  As a client
  I want to retrieve all categories
  So that I can see the available categories in the system

  Scenario: Obtener todas las categorías exitosamente
    Given I am a client
    When I send a GET request to "/products/categorias"
    Then the response status should be 200
    And the response body should contain a list of categories
    And each category should have valid attributes like "id" and "nombre"

#### ESPECIFICO

Feature: Obtener categoría por ID
  As a client
  I want to retrieve a category by its ID
  So that I can see details of the specific category

  Scenario: Obtener categoría por ID exitosamente
    Given I am a client
    And a category with ID 1 exists
    When I send a GET request to "/products/categoria/1"
    Then the response status should be 200
    And the response body should contain the category with ID 1
    And the category should have a valid "nombre" attribute

  Scenario: Obtener categoría con ID inexistente
    Given I am a client
    And a category with ID 999 does not exist
    When I send a GET request to "/products/categoria/999"
    Then the response status should be 400
    And the response body should contain the message "No se encontró la categoría con el ID."

  Scenario: Obtener categoría eliminada
    Given I am a client
    And a category with ID 2 exists but is marked as deleted
    When I send a GET request to "/products/categoria/2"
    Then the response status should be 400
    And the response body should contain the message "No se puede traer un objeto que este eliminado."

  Scenario: Obtener categoría con ID inválido
    Given I am a client
    When I send a GET request to "/products/categoria/abc"
    Then the response status should be 400
    And the response body should contain the message "El parámetro 'id' debe ser un número entero válido."



