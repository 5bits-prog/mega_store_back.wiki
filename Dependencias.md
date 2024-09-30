# Documentación del FrontEnd
## 1. Dependencias y Librerías Utilizadas
El FrontEnd del proyecto utiliza las siguientes tecnologías y librerías:
### React
* Versión: ^18.3.1
* Descripción: Framework para construir interfaces de usuario con componentes reutilizables y reactivos.
### Vite
* Descripción: Herramienta de desarrollo rápida que ofrece recarga en caliente y una compilación optimizada para producción.
### Material-UI (MUI)
* Versión: ^6.1.0 (MUI Core) y ^6.1.1 (MUI Icons)
* Descripción: Biblioteca que sigue las directrices de Material Design para proporcionar componentes estilizados y accesibles.

### @emotion/react y @emotion/styled
* Versión: @emotion/react (^11.13.3) y @emotion/styled (^11.13.0)
* Descripción: Librerías para aplicar CSS a los componentes React utilizando la técnica CSS-in-JS.

### react-hook-form
* Versión: ^7.53.0
* Descripción: Librería para gestionar formularios en React, facilitando la validación de datos y la integración con resolvers.

### @hookform/resolvers
* Versión: ^3.9.0
* Descripción: Conector entre react-hook-form y librerías de validación como Zod.

### react-router-dom
* Versión: ^6.26.2
* Descripción: Herramienta para gestionar la navegación entre páginas en una SPA (Single Page Application).

### Zod
* Versión: ^3.23.8
* Descripción: Librería para la validación de esquemas de datos en formularios, utilizada junto a react-hook-form para validar entradas.

## 2. Estructura del Proyecto y Consideraciones
### Arquitectura de Módulos
El proyecto está dividido en dos tipos principales de directorios:
* components: Contiene los componentes reutilizables en la aplicación.
* pages: Incluye las vistas específicas que representan páginas completas de la aplicación.

### Estilos CSS
* Uso de módulos CSS (.module.css): Se emplean archivos .module.css para evitar la colisión de estilos entre diferentes componentes.
* Convención de nombres de clases: Todas las clases de CSS se nombran en inglés para mantener consistencia y claridad en el código.

## 3. Integración con el Backend
### Consultas al Backend
Fetch API: Para interactuar con el backend, se utiliza Fetch API. Se hacen peticiones HTTP para realizar operaciones CRUD con los datos, usando fetch para manejar las solicitudes asíncronas.
       
Manejo de errores: Si ocurre un error desde el backend, se capturan los detalles de la respuesta y se muestran mensajes adecuados en el FrontEnd, para mejorar la experiencia de usuario.

## 4. Validaciones del FrontEnd

### react-hook-form con Zod: 
Se utiliza Zod para definir los esquemas de validación de los formularios. Esto asegura que los datos enviados cumplan con los requisitos establecidos antes de ser procesados por el servidor.