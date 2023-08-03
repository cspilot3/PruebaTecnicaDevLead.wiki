## Identificación de funcionalidades y requisitos del producto.

### 1. Acceso al Marketplace de eventos artísticos.
* Visualización de eventos artísticos (musicales, conciertos, fiestas) promovidos desde redes sociales.
* Capacidad para adquirir tickets en línea mediante la aplicación.

### 2. Compra de boletos.
* Habilitar diferentes métodos de pago, como tarjeta de crédito y tarjeta de débito, para la compra de boletos.

### 3. Generación de campañas personalizadas.
* Recolectar y almacenar información sobre las preferencias de los usuarios.
* Generar campañas de marketing enfocadas en las preferencias de los usuarios.

### 4. Proceso de publicación de eventos.
* Registrar acuerdos comerciales con los artistas para la publicación de eventos.
* Generar copias de campañas, descripciones de eventos, espacios disponibles, cupos, valores de los boletos, fechas de apertura y cierre de ventas, promociones, códigos de redención, descuentos y productos relacionados.
* Permitir a un equipo de publicación revisar y aprobar las propuestas de publicación.
* Publicar eventos en el Marketplace.
* Generar estadísticas de uso y visualización de productos y promociones.
* Recibir comentarios de los usuarios.

### 5. Dashboard de estadísticas.
* Proporcionar un dashboard para visualizar las estadísticas de cada evento y producto ofrecido.

### 6. Persistencia de carritos de compra.
* Permitir a los usuarios agregar productos al carrito y mantenerlos para un futuro proceso de compra.
* Permitir al administrador acceder a estadísticas sobre el "churn" de los carritos para mejorar la tasa de conversión.

### 7. Registro y cuentas de usuario.
* Ofrecer a los usuarios la posibilidad de comprar boletos sin registrarse.
* Permitir a los usuarios registrarse y obtener cuentas para acceder a beneficios adicionales. 

### 8. Generación de tiquetes y recibos.
* Generar un recibo y un tiquete con un código para cada compra realizada.
* Permitir al usuario asignar una clave única para el tiquete generado.
* Proporcionar un mecanismo para que los usuarios puedan descargar o visualizar sus tiquetes utilizando la clave y el código de compra.

## Estrategia de desarrollo iterativa y ágil utilizando Scrum:

### 1. Formación del Equipo Scrum.

#### Roles y Habilidades Necesarias:
**Scrum Master:** El Scrum Master es el líder del equipo Scrum y su principal responsabilidad es asegurar que el equipo adopte y siga correctamente las prácticas ágiles de Scrum. Es un facilitador y coach que ayuda a eliminar obstáculos y promueve la colaboración y la autoorganización del equipo. También se encarga de organizar y facilitar las ceremonias de Scrum, como las reuniones diarias, las retrospectivas y las planificaciones de sprint.

**Development Lead:** Líder técnico del equipo responsable de guiar y coordinar el desarrollo del proyecto. Participar activamente en el diseño y desarrollo tanto del frontend como del backend, brindando orientación técnica al equipo.

**Desarrollador Frontend (React):** Se encargará de desarrollar y mantener el frontend de la aplicación utilizando React y siguiendo la arquitectura atómica. Debe tener experiencia en desarrollo web, conocimientos sólidos en HTML, CSS, JavaScript y React, así como experiencia en pruebas unitarias y buenas prácticas de desarrollo.

**Desarrollador Backend (Python):** Se encargará de desarrollar y mantener el backend de la aplicación utilizando uno de los frameworks de Python (Flask, FastAPI o Django) para construir la API RESTful. Debe tener experiencia en desarrollo de API, conocimientos en Python, bases de datos relacionales y no relacionales, y buenas prácticas de desarrollo.

**Especialista en Seguridad:** Será responsable de garantizar la seguridad del sistema y proteger los datos de los usuarios. Debe tener experiencia en seguridad informática, conocimientos en prácticas de autenticación y autorización, manejo de vulnerabilidades y herramientas de análisis de seguridad.

**Tester/QA:** Encargado de realizar pruebas funcionales, de rendimiento y de carga para garantizar la calidad del software. Debe tener experiencia en pruebas de software, conocimientos en herramientas de automatización de pruebas y habilidades para identificar y documentar problemas.

**Product Owner:** El Product Owner será el representante del cliente y estará a cargo de definir y priorizar el backlog del producto. Su función principal es asegurarse de que el equipo esté construyendo el producto correcto, alineado con los objetivos del negocio y las necesidades del usuario. Debe tener habilidades de comunicación, negociación y comprensión del dominio del negocio.

**Diseñador de Experiencia de Usuario (UX Designer):** El diseñador de UX será responsable de crear una experiencia de usuario intuitiva y atractiva en el producto. Debe realizar investigaciones de usuarios, crear prototipos, diseñar interfaces y colaborar con el equipo de desarrollo para asegurar la implementación exitosa del diseño. Debe tener habilidades en diseño de interfaces, arquitectura de información y diseño centrado en el usuario.

### 2. Planificación Inicial.

* Se realizará una reunión inicial con el equipo Scrum para establecer los objetivos del proyecto, definir el alcance y priorizar las funcionalidades y requisitos del producto.
* Dividir las funcionalidades en historias de usuario que sean manejables y que puedan entregarse en iteraciones (Sprints).

### 3. Planificación de Sprints.

* Se establecerá una duración de Sprint adecuada para el proyecto en este caso 2 semanas (10 días habiles) para cada Sprint.
* En cada reunión de planificación de Sprint se seleccionarán las historias de usuario de mayor prioridad que se incluirán en el Sprint y se establece el objetivo del Sprint.

### 4. Desarrollo y Entrega de Sprints.

* Durante cada Sprint, el equipo Scrum trabajará en el desarrollo de las funcionalidades seleccionadas.
* Se realizará reuniones diarias de Scrum (Daily Standup) para mantener una comunicación cercana, identificar posibles obstáculos y ajustar el plan si es necesario.
* Al final de cada Sprint, el equipo entregará un incremento potencialmente desplegable del producto, lo que significa que cada Sprint entregará una versión funcional y utilizable del producto.

### 5. Revisión y Retrospectiva del Sprint.

* Al final de cada Sprint, se realizará una reunión de revisión con el equipo Scrum y el Product Owner para demostrar las funcionalidades completadas y recopilar feedback.
* Luego, se llevará a cabo una reunión de retrospectiva para analizar el desempeño del equipo y determinar mejoras para futuros Sprints.

### 6. Gestión del Backlog.

* El Product Owner será responsable de mantener y priorizar el Backlog del producto, asegurándose de que esté actualizado con las nuevas funcionalidades y requisitos identificados.
* El Backlog se revisará y ajustará regularmente en colaboración con el equipo Scrum.

### 7. Iteraciones y Mejora Continua.

* El proyecto avanzará en iteraciones (Sprints), asegurando que se entreguen funcionalidades valiosas de manera incremental.
* La mejora continua es fundamental. Después de cada Sprint, el equipo Scrum y el Product Owner deben reflexionar sobre el rendimiento y ajustar la estrategia según sea necesario.

(Nota: Debido a que el Sprint tiene una duración de 2 semanas, se asignarán 4 horas para la reunión de planificación, 2 horas para la revisión y 1 hora para la retrospectiva)

## Estimación del esfuerzo.

### 1.  Definición la escala de puntos de historia:

Es importante establecer una escala de puntos de historia que el equipo utilizará para asignar puntos a las funcionalidades. La escala podría ser, por ejemplo, 1, 2, 3, 5, 8, 13 donde 1 representa una tarea simple y 13 una tarea muy compleja.

### 2. Identificación de Historias de usuario.

Teniendo en cuenta la lista de funcionalidades previamente enumerada, se pueden separar historias de usuario para posteriormente Estimar.

### 3. Comparar las funcionalidades.

Se hará una comparación de las funcionalidades unas con otras para determinar su complejidad y tamaño relativo. Teniendo en cuenta factores como la cantidad de trabajo necesario, la complejidad técnica, la cantidad de interacciones con otros componentes y la experiencia requerida para implementar cada funcionalidad.

### 4. Establecer la referencia.

Se seleccionará una funcionalidad que se considere de tamaño medio o cuyo esfuerzo se estima en 5 puntos por ejemplo, luego se usará esta funcionalidad como referencia para comparar y estimar las demás.

### 5. Estimar las funcionalidades.

Cada funcionalidad se va a compárar con la referencia y asigna un número de puntos de historia basado en su complejidad relativa. Si una funcionalidad es más compleja que la referencia, se le asigna más puntos; si es menos compleja, se le asigna menos puntos.

### 6. Revisar y ajustar.

Una vez se haya asignado puntos de historia a todas las funcionalidades, se revisará la estimación en equipo. Se discutirá cualquier discrepancia o diferencia de opiniones y se realizara ajustes según sea necesario para llegar a un consenso.

