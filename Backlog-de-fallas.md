# Casos de Prueba Fallidos

BACKEND

* Nro caso prueba: Scenario (I-U1PE-009): Verificar que al crear un producto con los datos correspondientes, toda la información se guarde correctamente en la base de datos.
* Motivos del fallo: El problema puede ser el test, la funcionalidad testeada a mano anda.
* Prioridad: Baja
* Estado: Abierto

FRONTEND

* Nro caso prueba:Scenario(S-U9PD-013): Guardar información con campos completos y formato válido.
* Nro caso prueba: Scenario(S-U9PD-014): Intentar guardar información con campos completos y formato inválido.
* Motivos del fallo:  Solo el registro del producto no permitía guardar, por el formato del precio, de los distintos stock (Mínimo, Medio, Actual) y el nombre alfanumérico que no aceptaba ninguno (menor, mayor o igual a 100 caracteres).
* Prioridad: alta
* Estado: Cerrado (20-02-2025)



