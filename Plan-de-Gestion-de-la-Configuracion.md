<html><body>
<!--StartFragment--><h1>PLAN DE GESTIÓN DE LA CONFIGURACIÓN</h1>
<h2>1.0 OBJETIVO DEL DOCUMENTO</h2>
<p>El objetivo de este plan es establecer un conjunto de prácticas y procedimientos para gestionar de forma eficiente las configuraciones del proyecto, asegurando que los cambios realizados sean controlados y documentados adecuadamente. Esto permite mantener la coherencia entre las diferentes versiones del software, minimizar riesgos asociados a errores de configuración y facilitar la colaboración entre los miembros del equipo.</p>
<h2>2.0 PROCESO DE GESTIÓN DE CONFIGURACIÓN</h2>
<h3>2.1 IDENTIFICACIÓN DE CAMBIOS</h3>
<p>Todos los cambios identificados en el proyecto se registrarán en un Backlog de Cambios. Los cambios serán documentados con la siguiente información:</p>
<ul>
<li><strong>Versión:</strong> versión actual del sistema en el momento de la solicitud de cambio.</li>
<li><strong>Descripción del cambio:</strong> breve pero completa descripción del cambio solicitado.</li>
<li><strong>Nivel de prioridad:</strong> clasificación inicial de la prioridad del cambio (alta, media o baja).</li>
<li><strong>Propuesto por:</strong> nombre del miembro del equipo que propuso el cambio.</li>
</ul>
<p>El Backlog de Cambios será revisado semanalmente por el <strong>Scrum Master</strong>, quien determinará la prioridad final de cada cambio. Los cambios de alta prioridad deberán abordarse en el Sprint en curso o en el próximo, según su complejidad y esfuerzo estimado.
Cuando existan cambios con prioridad alta, se llevará a cabo una reunión donde el equipo, junto con el Scrum Master, revisará estos cambios. Durante la reunión se evaluarán el esfuerzo requerido y el impacto en el equipo para decidir si el cambio puede incluirse en el Sprint actual o si debe programarse para el próximo. Si un cambio es aprobado, se redactará formalmente como una User Story y deberá ser mostrado al cliente para ver si este lo aprueba. Una vez aprobado por el cliente, se añadirá al Product Backlog o al Sprint Backlog, según corresponda. En caso de no ser aprobado, deberá completarse la User y volver a presentarsela al cliente, hasta que este quede satisfecho.</p>
<p>Los cambios con prioridad media o baja se evaluarán durante la próxima planificación del Sprint.</p>
<h3>2.2 TABLA DE PRIORIDADES</h3>

PRIORIDAD | DESCRIPCIÓN
-- | --
Alta | Cambios que el cliente necesita con urgencia y considera críticos para su negocio
Media | Cambios que el cliente requiere con prontitud para mejorar la experiencia o solucionar problemas moderados, pero que no afectan el funcionamiento esencial del sistema
Baja | Cambios menores o mejoras adicionales, que no inciden en las funcionalidades críticas esperadas por el cliente.


<h3>2.3 RESPONSABLES</h3>
<ul>
<li><strong>Propuesta de Cambios:</strong> cualquier miembro del equipo puede sugerir cambios.</li>
<li><strong>Revisión y Priorización de Cambios:</strong> el Scrum Master revisará y asignará la prioridad a los cambios propuestos teniendo en cuenta la opinión del Product Owner.</li>
<li><strong>Aprobación Final de Cambios:</strong> el equipo de desarrollo y el Scrum Master decidirán la inclusión de cambios en el backlog correspondiente.</li>
</ul>
<h2>3.0 CONTROL DE VERSIONES</h2>
<h3>3.1 POLÍTICAS</h3>
<p>Para gestionar las versiones del código y optimizar la colaboración del equipo, se utilizará <strong>GitHub</strong> como repositorio central. El repositorio será de tipo organización, lo que permitirá una mejor administración de los accesos y permisos de los diferentes colaboradores. Al momento de subir los cambios, se seguirá una estructura que incluirá:</p>
<ul>
<li><strong>Número de versión:</strong> Identificación única del cambio realizado.</li>
<li><strong>Descripción detallada:</strong> Explicación precisa de las modificaciones realizadas, incluyendo las funcionalidades codificadas y cualquier elemento pendiente de completar o mejorar.</li>
</ul>
<h3>3.2 MANEJO DE RAMAS, PULLS Y MERGES</h3>
<blockquote>
<p><strong>BACKEND:</strong></p>
</blockquote>
<p>Se trabajará usando la estrategia de Fork, en la que cada desarrollador trabajará en su propio fork o rama personal.</p>
<ul>
<li><strong>Revisión de cambios:</strong> antes de realizar un merge en la rama principal, los cambios deben ser revisados por al menos un miembro del equipo (distinto a quien realizó la funcionalidad, con el objetivo de obtener distintos puntos de vista), siguiendo el proceso de pull request. Esto ayuda a asegurar la calidad y consistencia del código.</li>
<li><strong>Aprobación:</strong> una vez revisados, los cambios deben ser aprobados por un miembro designado del equipo de desarrollo antes de su integración.</li>
</ul>
<blockquote>
<p><strong>FRONTEND</strong></p>
</blockquote>
<p>Por consenso del equipo de frontend, se decidió trabajar con un enfoque basado en ramas, donde cada rama se creará con el objetivo de desarrollar una funcionalidad o feature específica.</p>
<ul>
<li>
<p><strong>Nomenclatura de las ramas:</strong></p>
<p>Cada rama deberá tener un nombre descriptivo y relacionado con la funcionalidad a desarrollar. Por ejemplo: <code>login</code> para trabajar en todo lo relacionado con el inicio de sesión de usuario.</p>
</li>
<li>
<p><strong>Uso de la rama:</strong></p>
<p>Dentro de la rama, se desarrollará exclusivamente la funcionalidad asignada, asegurando que los cambios estén enfocados y organizados.</p>
</li>
<li>
<p><strong>Criterios para finalizar la rama:</strong></p>
<p>Antes de integrar la rama en la rama principal (<strong>Main</strong>), deberán cumplirse los siguientes criterios:</p>
<ol>
<li>La funcionalidad debe estar completa y cumplir con los requerimientos especificados.</li>
<li>Los criterios de aceptación definidos previamente deben estar validados.</li>
<li>La rama debe estar libre de conflictos y pasar todas las pruebas requeridas (unitarias, de integración, etc.).</li>
<li>Se deberán dcumentar los conflictos y sus respectivas soluciones.</li>
<li>Al subir los cambios se debe seguir la estructura correspondiente.</li>
</ol>
</li>
<li>
<p><strong>Integración al Main:</strong></p>
<p>Una vez cumplidos los criterios anteriores la rama será integrada a la rama principal (<strong>Main</strong>), utilizando un merge controlado.</p>
</li>
</ul>
<h3>3.3 REPOSITORIOS</h3>
<p>Se utilizarán dos repositorios diferentes: uno para el backend y otro para el frontend. A continuación se detallan los repositorios utilizados:</p>
<p><a href="https://github.com/5bits-prog/mega_store_front.git">https://github.com/5bits-prog/mega_store_front.git</a></p>
<p><a href="https://github.com/5bits-prog/mega_store_back.git">https://github.com/5bits-prog/mega_store_back.git</a></p>
<h2><strong>4.0 GESTIÓN DE ENTREGAS (Releases)</strong></h2>
<p><strong>Plan de Entrega:</strong> Cada release será planificada detalladamente, especificando los Sprints
necesarios y las users incluidas en ellos, las  correcciones incluidas, documentación de deuda técnica si hubiera y las pruebas necesarias.</p>
<h2>4.0 LIBERACIÓN DE VERSIONES DEL SOFTWARE</h2>
<p>Esto implica describir los pasos que se siguen para preparar, validar y publicar una nueva versión del software. A continuación detallaremos el proceso seguido por nuestro equipo:</p>
<blockquote>
<p><strong>PREPARACIÓN DE LA VERSIÓN</strong></p>
</blockquote>
<ol>
<li><strong>Ejecución de pruebas según el Plan de Testing:</strong> Realizar todas las pruebas completas que se encuentran detalladas en el Plan de Testing.</li>
<li><strong>Validación en entorno de staging:</strong> Desplegar la versión candidata en un entorno de staging que simule las condiciones de producción. Validar funcionalidades críticas y realizar pruebas de aceptación del usuario (UAT).</li>
<li><strong>Revisión interna:</strong> Solicitar la aprobación del equipo técnico y del <strong>Scrum Master</strong>. Asegurarse de que todos los defectos críticos hayan sido corregidos y que el producto sea estable.</li>
</ol>
<blockquote>
<p><strong>APROBACIONES</strong></p>
</blockquote>
<ol>
<li><strong>Revisión con el cliente:</strong> Presentar la versión candidata al cliente o stakeholder para su aprobación formal. Registrar los comentarios y realizar ajustes si es necesario.</li>
<li><strong>Autorización final:</strong> Obtener la aprobación definitiva del cliente y del Scrum Master para proceder con la liberación.</li>
</ol>
<blockquote>
<p><strong>GESTIÓN DEL REPOSITORIO Y ETIQUETADO</strong></p>
</blockquote>
<ol>
<li><strong>Creación de etiqueta en el repositorio:</strong> Utilizar Git para crear una etiqueta (tag) que identifique claramente la versión, por ejemplo: <code>v1.0.0</code>. Asegurarse de que el changelog esté actualizado con todas las nuevas funcionalidades, correcciones y mejoras.</li>
<li><strong>Actualización de la rama principal:</strong> Fusionar la rama de desarrollo con la rama principal (main/master) siguiendo las políticas de control de versiones. Confirmar que no existan conflictos pendientes. En caso de existir conflictos:
<ol>
<li>Notificar de inmediato a los miembros del equipo responsables de la funcionalidad involucrada que está dando conflictos.</li>
<li>Analizar conjuntamente el conflicto para identificar su causa (diferencias en lógica de negocio, estructura del código, etc.).</li>
<li>Resolver los conflictos directamente en la rama de desarrollo, asegurándose de mantener la consistencia del código y las funcionalidades.</li>
<li>Validar nuevamente la funcionalidad después de resolver los conflictos.</li>
<li>Una vez resueltos los conflictos y realizadas las validaciones necesarias, completar la fusión de manera controlada.</li>
</ol>
</li>
</ol>
<blockquote>
<p><strong>IMPLEMENTACIÓN</strong></p>
</blockquote>
<ol>
<li><strong>Preparación del entorno de producción:</strong> Verificar que las configuraciones específicas de producción estén actualizadas y libres de datos sensibles. Realizar backups del entorno actual en caso de que se requiera un rollback.</li>
<li><strong>Despliegue en producción:</strong> Utilizar herramientas de CI/CD (como Jenkins, GitHub Actions o GitLab CI) para automatizar el despliegue. Monitorear los logs y el rendimiento del sistema durante y después del despliegue para identificar problemas.</li>
</ol>
<blockquote>
<p><strong>POST-DESPLIEGUE</strong></p>
</blockquote>
<ol>
<li><strong>Validación post-liberación:</strong> Verificar que el software funcione correctamente en producción y que las funcionalidades principales estén operativas. Realizar pruebas rápidas para confirmar la estabilidad.</li>
<li><strong>Notificación a los stakeholders:</strong> Informar a los equipos internos, usuarios finales y al cliente sobre la liberación de la nueva versión. Incluir detalles relevantes como mejoras, nuevas características y posibles impactos.</li>
<li><strong>Actualización de la documentación:</strong> Actualizar manuales técnicos, de usuario y cualquier documentación asociada. Registrar el proceso y las lecciones aprendidas en una retrospectiva.</li>
<li><strong>Plan de rollback:</strong> Validar que el procedimiento de retroceso (rollback) esté documentado y pueda ejecutarse rápidamente en caso de fallas.</li>
</ol>
<h2>5.0 MANTENIMIENTO DE LA CONFIGURACIÓN</h2>
<p>El equipo mantendrá una lista de todas las configuraciones relevantes, como dependencias del sistema, configuraciones de entorno y versiones de herramientas, en un archivo de configuración centralizado (por ejemplo, <code>README.md</code> o un archivo <code>.env</code> para variables de entorno sensibles). Este archivo debe actualizarse conforme cambien las configuraciones o requisitos del proyecto.</p>
<h2>6.0 ESTRATEGIAS PARA GESTIONAR CONFIGURACIONES DE ENTORNOS DE DESARROLLO, TESTING Y PRODUCCIÓN</h2>
<h3>6.1 ENTORNO DE DESARROLLO</h3>
<blockquote>
<p><strong>FRONTEND</strong></p>
</blockquote>
<p><strong>Herramientas y Framework</strong>: Se utiliza <strong>React (</strong> <code>version: '18.3'</code>) como biblioteca principal para el desarrollo del frontend, junto con <strong>Vite (</strong><code>version: vite@5.4.6</code><strong>)</strong> como herramienta de construcción rápida y eficiente.
<strong>Configuración del Entorno de Desarrollo (Vite)</strong>:</p>
<ul>
<li><strong>Archivo <code>vite.config.js</code></strong>: Configurado para definir alias, proxies para la API del backend (por ejemplo, rutas hacia Spring Boot), y manejo de variables de entorno específicas del entorno de desarrollo.</li>
<li><strong>Variables de Entorno</strong>: Uso de un archivo <code>.env</code> para configurar variables específicas del entorno, como la URL del backend, claves API, y configuraciones personalizadas para el entorno de desarrollo.</li>
<li><strong>Gestión de Dependencias:</strong> Las dependencias del proyecto se manejan a través de <strong>npm.</strong></li>
<li><strong>Estilos y Diseño:</strong> Se incluye una configuración inicial para manejar estilos utilizando <strong>CSS Modules.</strong></li>
<li><strong>Lenguaje de desarrollo</strong>: Typescript.</li>
</ul>
<blockquote>
<p><strong>BACKEND</strong></p>
</blockquote>
<p><strong>Configuración del Entorno de Desarrollo (Spring Boot):</strong></p>
<ul>
<li><strong>Archivo <code>application.yml</code>: c</strong>onfigurado con las propiedades específicas del entorno de desarrollo, como:
<ul>
<li>Conexión a la base de datos PostgreSQL (por ejemplo, nombre de la base de datos, usuario y contraseña).</li>
<li>Configuración del puerto del servidor (por defecto, <code>8080</code>).</li>
</ul>
</li>
<li><strong>Base de Datos:</strong> Uso de una base de datos PostgreSQL.</li>
<li><strong>Gestión de Dependencias:</strong> Se utiliza <strong>Maven</strong> para gestionar las dependencias.</li>
<li><strong>Control de CORS:</strong> Configurado para permitir solicitudes desde el frontend durante el desarrollo (habilitando CORS para <code>http://localhost:5173</code>) .</li>
<li><strong>Variables de Entorno:</strong> Configuración de variables mediante un archivo <code>.env</code> para evitar exponer información sensible en los archivos del proyecto.</li>
<li>Lenguaje de desarrollo: Java</li>
</ul>
<blockquote>
<p><strong>TESTING</strong></p>
</blockquote>
<ul>
<li><strong>Frameworks de Testing Utilizados</strong>: Se utilizarán <strong>Mockito</strong> y <strong>JUnit</strong> para realizar pruebas unitarias y de integración en el backend.</li>
<li><strong>Pruebas Automáticas para el Frontend</strong>: Para el frontend, se empleará una combinación de <strong>Jest</strong> y <strong>React Testing Library</strong>.</li>
<li><strong>Ejecución y Automatización</strong>: Se automatizará el 60% de los tests documentados.</li>
</ul>
<p>Se especifica más información en <a href="https://github.com/5bits-prog/mega_store_back/wiki/Plan-de-Testing">PLAN DE TESTING.</a></p>
<blockquote>
<p><strong>PRODUCCIÓN</strong></p>
</blockquote>
<p>No aplica</p>
<!-- notionvc: 996ee771-1b99-4143-bc79-28bce8f591c6 --><!--EndFragment-->
</body>
</html># PLAN DE GESTIÓN DE LA CONFIGURACIÓN

## 1.0 OBJETIVO DEL DOCUMENTO

El objetivo de este plan es establecer un conjunto de prácticas y procedimientos para gestionar de forma eficiente las configuraciones del proyecto, asegurando que los cambios realizados sean controlados y documentados adecuadamente. Esto permite mantener la coherencia entre las diferentes versiones del software, minimizar riesgos asociados a errores de configuración y facilitar la colaboración entre los miembros del equipo.

## 2.0 PROCESO DE GESTIÓN DE CONFIGURACIÓN

### 2.1 IDENTIFICACIÓN DE CAMBIOS

Todos los cambios identificados en el proyecto se registrarán en un Backlog de Cambios. Los cambios serán documentados con la siguiente información:

- **Versión:** versión actual del sistema en el momento de la solicitud de cambio.
- **Descripción del cambio:** breve pero completa descripción del cambio solicitado.
- **Nivel de prioridad:** clasificación inicial de la prioridad del cambio (alta, media o baja).
- **Propuesto por:** nombre del miembro del equipo que propuso el cambio.

El Backlog de Cambios será revisado semanalmente por el **Scrum Master**, quien determinará la prioridad final de cada cambio. Los cambios de alta prioridad deberán abordarse en el Sprint en curso o en el próximo, según su complejidad y esfuerzo estimado.
Cuando existan cambios con prioridad alta, se llevará a cabo una reunión donde el equipo, junto con el Scrum Master, revisará estos cambios. Durante la reunión se evaluarán el esfuerzo requerido y el impacto en el equipo para decidir si el cambio puede incluirse en el Sprint actual o si debe programarse para el próximo. Si un cambio es aprobado, se redactará formalmente como una User Story y deberá ser mostrado al cliente para ver si este lo aprueba. Una vez aprobado por el cliente, se añadirá al Product Backlog o al Sprint Backlog, según corresponda. En caso de no ser aprobado, deberá completarse la User y volver a presentarsela al cliente, hasta que este quede satisfecho.

Los cambios con prioridad media o baja se evaluarán durante la próxima planificación del Sprint.

### 2.2 TABLA DE PRIORIDADES

| PRIORIDAD | DESCRIPCIÓN |
| --- | --- |
| Alta | Cambios que el cliente necesita con urgencia y considera críticos para su negocio |
| Media | Cambios que el cliente requiere con prontitud para mejorar la experiencia o solucionar problemas moderados, pero que no afectan el funcionamiento esencial del sistema  |
| Baja | Cambios menores o mejoras adicionales, que no inciden en las funcionalidades críticas esperadas por el cliente. |

### 2.3 RESPONSABLES

- **Propuesta de Cambios:** cualquier miembro del equipo puede sugerir cambios.
- **Revisión y Priorización de Cambios:** el Scrum Master revisará y asignará la prioridad a los cambios propuestos teniendo en cuenta la opinión del Product Owner.
- **Aprobación Final de Cambios:** el equipo de desarrollo y el Scrum Master decidirán la inclusión de cambios en el backlog correspondiente.

## 3.0 CONTROL DE VERSIONES

### 3.1 POLÍTICAS

Para gestionar las versiones del código y optimizar la colaboración del equipo, se utilizará **GitHub** como repositorio central. El repositorio será de tipo organización, lo que permitirá una mejor administración de los accesos y permisos de los diferentes colaboradores. Al momento de subir los cambios, se seguirá una estructura que incluirá:

- **Número de versión:** Identificación única del cambio realizado.
- **Descripción detallada:** Explicación precisa de las modificaciones realizadas, incluyendo las funcionalidades codificadas y cualquier elemento pendiente de completar o mejorar.

### 3.2 MANEJO DE RAMAS, PULLS Y MERGES

> **BACKEND:**
> 

Se trabajará usando la estrategia de Fork, en la que cada desarrollador trabajará en su propio fork o rama personal.

- **Revisión de cambios:** antes de realizar un merge en la rama principal, los cambios deben ser revisados por al menos un miembro del equipo (distinto a quien realizó la funcionalidad, con el objetivo de obtener distintos puntos de vista), siguiendo el proceso de pull request. Esto ayuda a asegurar la calidad y consistencia del código.
- **Aprobación:** una vez revisados, los cambios deben ser aprobados por un miembro designado del equipo de desarrollo antes de su integración.

> **FRONTEND**
> 

Por consenso del equipo de frontend, se decidió trabajar con un enfoque basado en ramas, donde cada rama se creará con el objetivo de desarrollar una funcionalidad o feature específica.

- **Nomenclatura de las ramas:**
    
    Cada rama deberá tener un nombre descriptivo y relacionado con la funcionalidad a desarrollar. Por ejemplo: `login` para trabajar en todo lo relacionado con el inicio de sesión de usuario.
    
- **Uso de la rama:**
    
    Dentro de la rama, se desarrollará exclusivamente la funcionalidad asignada, asegurando que los cambios estén enfocados y organizados.
    
- **Criterios para finalizar la rama:**
    
    Antes de integrar la rama en la rama principal (**Main**), deberán cumplirse los siguientes criterios:
    
    1. La funcionalidad debe estar completa y cumplir con los requerimientos especificados.
    2. Los criterios de aceptación definidos previamente deben estar validados.
    3. La rama debe estar libre de conflictos y pasar todas las pruebas requeridas (unitarias, de integración, etc.).
    4. Se deberán dcumentar los conflictos y sus respectivas soluciones.
    5. Al subir los cambios se debe seguir la estructura correspondiente.
- **Integración al Main:**
    
    Una vez cumplidos los criterios anteriores la rama será integrada a la rama principal (**Main**), utilizando un merge controlado.
    

### 3.3 REPOSITORIOS

Se utilizarán dos repositorios diferentes: uno para el backend y otro para el frontend. A continuación se detallan los repositorios utilizados:

https://github.com/5bits-prog/mega_store_front.git

https://github.com/5bits-prog/mega_store_back.git

## **4.0 GESTIÓN DE ENTREGAS (Releases)**

**Plan de Entrega:** Cada release será planificada detalladamente, especificando los Sprints
 necesarios y las users incluidas en ellos, las  correcciones incluidas, documentación de deuda técnica si hubiera y las pruebas necesarias.

## 4.0 LIBERACIÓN DE VERSIONES DEL SOFTWARE

Esto implica describir los pasos que se siguen para preparar, validar y publicar una nueva versión del software. A continuación detallaremos el proceso seguido por nuestro equipo:

> **PREPARACIÓN DE LA VERSIÓN**
> 
1. **Ejecución de pruebas según el Plan de Testing:** Realizar todas las pruebas completas que se encuentran detalladas en el Plan de Testing.
2. **Validación en entorno de staging:** Desplegar la versión candidata en un entorno de staging que simule las condiciones de producción. Validar funcionalidades críticas y realizar pruebas de aceptación del usuario (UAT).
3. **Revisión interna:** Solicitar la aprobación del equipo técnico y del **Scrum Master**. Asegurarse de que todos los defectos críticos hayan sido corregidos y que el producto sea estable.

> **APROBACIONES**
> 
1. **Revisión con el cliente:** Presentar la versión candidata al cliente o stakeholder para su aprobación formal. Registrar los comentarios y realizar ajustes si es necesario.
2. **Autorización final:** Obtener la aprobación definitiva del cliente y del Scrum Master para proceder con la liberación.

> **GESTIÓN DEL REPOSITORIO Y ETIQUETADO**
> 
1. **Creación de etiqueta en el repositorio:** Utilizar Git para crear una etiqueta (tag) que identifique claramente la versión, por ejemplo: `v1.0.0`. Asegurarse de que el changelog esté actualizado con todas las nuevas funcionalidades, correcciones y mejoras.
2. **Actualización de la rama principal:** Fusionar la rama de desarrollo con la rama principal (main/master) siguiendo las políticas de control de versiones. Confirmar que no existan conflictos pendientes. En caso de existir conflictos:
    1. Notificar de inmediato a los miembros del equipo responsables de la funcionalidad involucrada que está dando conflictos.
    2. Analizar conjuntamente el conflicto para identificar su causa (diferencias en lógica de negocio, estructura del código, etc.).
    3. Resolver los conflictos directamente en la rama de desarrollo, asegurándose de mantener la consistencia del código y las funcionalidades.
    4. Validar nuevamente la funcionalidad después de resolver los conflictos.
    5. Una vez resueltos los conflictos y realizadas las validaciones necesarias, completar la fusión de manera controlada.

> **IMPLEMENTACIÓN**
> 
1. **Preparación del entorno de producción:** Verificar que las configuraciones específicas de producción estén actualizadas y libres de datos sensibles. Realizar backups del entorno actual en caso de que se requiera un rollback.
2. **Despliegue en producción:** Utilizar herramientas de CI/CD (como Jenkins, GitHub Actions o GitLab CI) para automatizar el despliegue. Monitorear los logs y el rendimiento del sistema durante y después del despliegue para identificar problemas.

> **POST-DESPLIEGUE**
> 
1. **Validación post-liberación:** Verificar que el software funcione correctamente en producción y que las funcionalidades principales estén operativas. Realizar pruebas rápidas para confirmar la estabilidad.
2. **Notificación a los stakeholders:** Informar a los equipos internos, usuarios finales y al cliente sobre la liberación de la nueva versión. Incluir detalles relevantes como mejoras, nuevas características y posibles impactos.
3. **Actualización de la documentación:** Actualizar manuales técnicos, de usuario y cualquier documentación asociada. Registrar el proceso y las lecciones aprendidas en una retrospectiva.
4. **Plan de rollback:** Validar que el procedimiento de retroceso (rollback) esté documentado y pueda ejecutarse rápidamente en caso de fallas.

## 5.0 MANTENIMIENTO DE LA CONFIGURACIÓN

El equipo mantendrá una lista de todas las configuraciones relevantes, como dependencias del sistema, configuraciones de entorno y versiones de herramientas, en un archivo de configuración centralizado (por ejemplo, `README.md` o un archivo `.env` para variables de entorno sensibles). Este archivo debe actualizarse conforme cambien las configuraciones o requisitos del proyecto.

## 6.0 ESTRATEGIAS PARA GESTIONAR CONFIGURACIONES DE ENTORNOS DE DESARROLLO, TESTING Y PRODUCCIÓN

### 6.1 ENTORNO DE DESARROLLO

> **FRONTEND**
> 

**Herramientas y Framework**: Se utiliza **React (** `version: '18.3'`) como biblioteca principal para el desarrollo del frontend, junto con **Vite (**`version: vite@5.4.6`**)** como herramienta de construcción rápida y eficiente.
**Configuración del Entorno de Desarrollo (Vite)**:

- **Archivo `vite.config.js`**: Configurado para definir alias, proxies para la API del backend (por ejemplo, rutas hacia Spring Boot), y manejo de variables de entorno específicas del entorno de desarrollo.
- **Variables de Entorno**: Uso de un archivo `.env` para configurar variables específicas del entorno, como la URL del backend, claves API, y configuraciones personalizadas para el entorno de desarrollo.
- **Gestión de Dependencias:** Las dependencias del proyecto se manejan a través de **npm.**
- **Estilos y Diseño:** Se incluye una configuración inicial para manejar estilos utilizando **CSS Modules.**
- **Lenguaje de desarrollo**: Typescript.

> **BACKEND**
> 

**Configuración del Entorno de Desarrollo (Spring Boot):**

- **Archivo `application.yml`: c**onfigurado con las propiedades específicas del entorno de desarrollo, como:
    - Conexión a la base de datos PostgreSQL (por ejemplo, nombre de la base de datos, usuario y contraseña).
    - Configuración del puerto del servidor (por defecto, `8080`).
- **Base de Datos:** Uso de una base de datos PostgreSQL.
- **Gestión de Dependencias:** Se utiliza **Maven** para gestionar las dependencias.
- **Control de CORS:** Configurado para permitir solicitudes desde el frontend durante el desarrollo (habilitando CORS para `http://localhost:5173`) .
- **Variables de Entorno:** Configuración de variables mediante un archivo `.env` para evitar exponer información sensible en los archivos del proyecto.
- Lenguaje de desarrollo: Java

> **TESTING**
> 
- **Frameworks de Testing Utilizados**: Se utilizarán **Mockito** y **JUnit** para realizar pruebas unitarias y de integración en el backend.
- **Pruebas Automáticas para el Frontend**: Para el frontend, se empleará una combinación de **Jest** y **React Testing Library**.
- **Ejecución y Automatización**: Se automatizará el 60% de los tests documentados.

Se especifica más información en [[PLAN DE TESTING.](https://github.com/5bits-prog/mega_store_back/wiki/Plan-de-Testing)](https://github.com/5bits-prog/mega_store_back/wiki/Plan-de-Testing)

> **PRODUCCIÓN**
> 

No aplica