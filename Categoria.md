1. POST: Crear una categoría
Feature: Crear una categoría
Como administrador, quiero crear una categoría para que esté disponible en el sistema.

Background:
Given El servicio de categorías está disponible
Escenarios:
Scenario: Enviar una categoría válida

Given Que el cuerpo del request contiene un nombre válido
When Realizo un POST a /products/categoria con los datos
Then La respuesta debe ser un código 201
And La respuesta debe contener un objeto de categoría creado
And El mensaje de respuesta debe ser "Created."
Scenario: Enviar un cuerpo sin un nombre

Given Que el cuerpo del request no contiene un nombre
When Realizo un POST a /products/categoria
Then La respuesta debe ser un código 400
And El mensaje de respuesta debe ser "No se envio un nombre para la categoria."
Scenario: Enviar un nombre con caracteres no válidos

Given Que el cuerpo del request contiene un nombre con caracteres no permitidos
When Realizo un POST a /products/categoria
Then La respuesta debe ser un código 400
And El mensaje de respuesta debe ser "El nombre debe estar formado unicamente por letras."
Scenario: Enviar un nombre que ya existe y está eliminado

Given Que el cuerpo del request contiene un nombre de una categoría eliminada
When Realizo un POST a /products/categoria
Then La respuesta debe ser un código 201
And La categoría debe ser recuperada
And El mensaje de respuesta debe ser "Created."
Scenario: Enviar un nombre que ya existe y no está eliminado

Given Que el cuerpo del request contiene un nombre de una categoría existente no eliminada
When Realizo un POST a /products/categoria
Then La respuesta debe ser un código 400
And El mensaje de respuesta debe ser "Ya existe una categoria con este nombre."
Scenario: Enviar una categoría sin formato correcto en el nombre

Given Que el cuerpo del request contiene un nombre con formato incorrecto (espacios extra)
When Realizo un POST a /products/categoria
Then La respuesta debe ser un código 200
And El nombre debe ser capitalizado y corregido
And El mensaje de respuesta debe ser "Created."
Scenario: Error inesperado durante la creación

Given Que el servicio de categorías falla inesperadamente
When Realizo un POST a /products/categoria
Then La respuesta debe ser un código 400
And El mensaje de respuesta debe ser "Error: Error inesperado."
Scenario: Enviar un argumento de tipo incorrecto

Given Que el nombre no es del tipo correcto en el cuerpo del request
When Realizo un POST a /products/categoria
Then La respuesta debe ser un código 400
And El mensaje de respuesta debe ser "El parámetro debe ser un número entero válido."
2. PUT: Actualizar una categoría
Feature: Actualizar una categoría
Como administrador, quiero actualizar una categoría existente para mantener los datos actualizados en el sistema.

Background:
Given El servicio de categorías está disponible
Escenarios:
Scenario: Actualizar una categoría válida

Given Que el cuerpo del request contiene un ID válido y un nombre válido
When Realizo un PUT a /products/categoria con los datos
Then La respuesta debe ser un código 201
And La respuesta debe contener un objeto de categoría actualizado
And El mensaje de respuesta debe ser "Created."
Scenario: Enviar una categoría sin ID

Given Que el cuerpo del request no contiene un ID
When Realizo un PUT a /products/categoria
Then La respuesta debe ser un código 404
And El mensaje de respuesta debe ser "El id no corresponde a ninguna categoria."
Scenario: Enviar una categoría con ID de una categoría eliminada

Given Que el cuerpo del request contiene un ID de una categoría eliminada
When Realizo un PUT a /products/categoria
Then La respuesta debe ser un código 400
And El mensaje de respuesta debe ser "La categoria no se puede modificar debido a que se encuentra eliminada."
Scenario: Enviar una categoría sin nombre

Given Que el cuerpo del request contiene un ID válido pero sin nombre
When Realizo un PUT a /products/categoria
Then La respuesta debe ser un código 400
And El mensaje de respuesta debe ser "La categoria debe tener un nombre."



