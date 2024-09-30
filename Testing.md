# ABMS
## 1. CATEGORÍA

### VALIDACIONES:
- **No ingresar caracteres especiales**: `/^[A-Za-z0-9áéíóúÁÉÍÓÚ\s]+$/`
- **Mínimo 1 carácter**.
-**No podrán ingresarse más de 100 caracteres**.
- **No podrán ingresarse espacios consecutivos**: `/^(?!.*\s{2,}).*$/`
- **No podrá ingresarse un espacio como único carácter**: `((val) => !(val.length === 1 && val === ' '))`

### TESTING

| Entrada         | Resultado esperado | Resultado testing |
|-----------------|--------------------|-------------------|
| **Hola**        | Pasa               | Pasa              |
| **H**           | Pasa               | Pasa              |
| **$$**          | Falla              | Falla             |
| **HOLA**        | Pasa               | Pasa              |
| **Categoría**   | Pasa               | Pasa              |
| **" "**         | Falla              | Falla             |
| **"   "**       | Falla              | Falla             |
| **Hol@**        | Falla              | Falla             |
| **Hola Mundo**  | Pasa               | Pasa              |
| **Hola++Mundo** | Falla              | Falla             |
|Categoria existente|Falla             | Falla


## 2.TALLE

### VALIDACIONES:
- **No ingresar caracteres especiales**: `/^[A-Za-z0-9áéíóúÁÉÍÓÚ\s]+$/`
- **Mínimo 1 carácter**.
- **No podrán ingresarse espacios consecutivos**: `/^(?!.*\s{2,}).*$/`
- **No podrá ingresarse un espacio como único carácter**: `((val) => !(val.length === 1 && val === ' '))`

### TESTING

| Entrada         | Resultado esperado | Resultado testing |
|-----------------|--------------------|-------------------|
| **S**           | Pasa               | Pasa              |
| **M**           | Pasa               | Pasa              |
| **$$**          | Falla              | Falla             |
| **L**           | Pasa               | Pasa              |
| **XL**          | Pasa               | Pasa              |
| **" "**         | Falla              | Falla             |
| **"   "**       | Falla              | Falla             |
| **S@**          | Falla              | Falla             |
| **XXL**         | Pasa               | Pasa              |
| **XX++L**        | Falla              | Falla             |


## 3.COLOR

### VALIDACIONES:
- **No ingresar caracteres especiales**: `/^[A-Za-z0-9áéíóúÁÉÍÓÚ\s]+$/`
- **Mínimo 1 carácter**.
- **No podrán ingresarse espacios consecutivos**: `/^(?!.*\s{2,}).*$/`
- **No podrá ingresarse un espacio como único carácter**: `((val) => !(val.length === 1 && val === ' '))`

### TESTING

| Entrada         | Resultado esperado | Resultado testing |
|-----------------|--------------------|-------------------|
| **Rojo**        | Pasa               | Pasa              |
| **Azul**        | Pasa               | Pasa              |
| **$$**          | Falla              | Falla             |
| **Verde**       | Pasa               | Pasa              |
| **Blanco**      | Pasa               | Pasa              |
| **" "**         | Falla              | Falla             |
| **"   "**       | Falla              | Falla             |
| **Negro!**      | Falla              | Falla             |
| **Azul Marino** | Pasa               | Pasa              |
| **Azul++Marino**| Falla              | Falla             |


## 4.SUCURSAL

### VALIDACIONES:
- **No ingresar caracteres especiales**: `/^[A-Za-z0-9áéíóúÁÉÍÓÚ\s]+$/`
- **Mínimo 1 carácter**.
- **No podrán ingresarse espacios consecutivos**: `/^(?!.*\s{2,}).*$/`
- **No podrá ingresarse un espacio como único carácter**: `((val) => !(val.length === 1 && val === ' '))`

### TESTING

| Entrada            | Resultado esperado | Resultado testing |
|--------------------|--------------------|-------------------|
| **Centro**         | Pasa               | Pasa              |
| **Norte**          | Pasa               | Pasa              |
| **$$**             | Falla              | Falla             |
| **Sur**            | Pasa               | Pasa              |
| **Sucursal 123**   | Pasa               | Pasa              |
| **" "**            | Falla              | Falla             |
| **"   "**          | Falla              | Falla             |
| **Sucursal!**      | Falla              | Falla             |
| **Sucursal Norte** | Pasa               | Pasa              |
| **Sucursal++Norte**| Falla              | Falla             |

## 5.MARCA

### VALIDACIONES:
- **No ingresar caracteres especiales**: `/^[A-Za-z0-9áéíóúÁÉÍÓÚ\s]+$/`
- **Mínimo 1 carácter**.
- **No podrán ingresarse espacios consecutivos**: `/^(?!.*\s{2,}).*$/`
- **No podrá ingresarse un espacio como único carácter**: `((val) => !(val.length === 1 && val === ' '))`

### TESTING

| Entrada         | Resultado esperado | Resultado testing |
|-----------------|--------------------|-------------------|
| **Nike**        | Pasa               | Pasa              |
| **Adidas**      | Pasa               | Pasa              |
| **$$**          | Falla              | Falla             |
| **Puma**        | Pasa               | Pasa              |
| **Reebok**      | Pasa               | Pasa              |
| **" "**         | Falla              | Falla             |
| **"   "**       | Falla              | Falla             |
| **Adidas!**     | Falla              | Falla             |
| **Nike Air**    | Pasa               | Pasa              |
| **Nike++Air**   | Falla              | Falla             |



