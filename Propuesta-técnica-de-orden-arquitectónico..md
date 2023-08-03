## Arquitectura General de Alto Nivel.

La arquitectura del sistema estará diseñada para ser escalable, segura y modular, permitiendo el crecimiento y la incorporación de nuevas funcionalidades en el futuro. Se basará en una arquitectura de microservicios, que facilita la separación de responsabilidades y la independencia entre los diferentes componentes del sistema.

### Componentes Principales:

* **a) Frontend (Interfaz de Usuario):** El frontend será la capa visible del sistema y proporcionará la interfaz de usuario para los usuarios finales. Utilizará tecnologías web modernas como React con una arquitectura atómica para crear una interfaz atractiva y fácil de usar. La arquitectura atómica en React consiste en dividir los componentes en átomos (los elementos más básicos), moléculas (combinaciones de átomos) y organismos (combinaciones de moléculas). Esto mejora la reutilización y mantenibilidad del código.

* **b) Backend (Microservicios):** El backend estará compuesto por una serie de microservicios que se encargarán de las diferentes funcionalidades del sistema. Cada microservicio será responsable de un dominio específico, como la gestión de eventos, la administración de usuarios, la generación de campañas, el proceso de compra, entre otros. Se utilizarán microservicios desarrollados en Python con frameworks como FastAPI o Flask para asegurar una implementación eficiente y ágil.

>  **API Gateway:** El API Gateway es un componente esencial en la arquitectura de microservicios. Se ubicará entre el frontend y los microservicios individuales, y actuará como un punto de entrada único para todas las solicitudes del cliente. Su principal función será gestionar y enrutar las peticiones a los microservicios correspondientes.

> **Microservicio de Usuarios:** 
> Responsable de gestionar el registro, inicio de sesión y la autenticación de los usuarios.
> Almacena y recupera la información de usuarios en la base de datos de usuarios.
> Ofrece funcionalidades para agregar, editar y eliminar datos de usuarios.

> **Microservicio de Eventos:**
> Se encarga de la gestión de eventos, como la creación, actualización y eliminación de eventos.
> Proporciona información sobre los eventos disponibles en el Marketplace.
> Interactúa con la base de datos de eventos para almacenar y recuperar información relacionada con los eventos.

> **Microservicio de Compra:**
> Gestiona el proceso de compra de boletos y la transacción de pago.
> Se comunica con el servicio de pago externo para procesar las transacciones.
> Almacena los detalles de la compra en la base de datos de transacciones.
> Gestiona la persistencia de los carritos de compra de los usuarios.
> Almacena y recupera la información de los carritos de compra en la base de datos de carritos.
> Proporciona funcionalidades para agregar, editar y eliminar elementos del carrito.

> **Microservicio de Campañas:**
> Genera campañas personalizadas en función de las preferencias de los usuarios y los eventos disponibles.
> Accede a la información de preferencias de los usuarios y a los eventos almacenados en la base de datos para crear campañas.
> Almacena las campañas generadas en la base de datos de campañas.

> **Microservicio de Estadísticas:**
> Recolecta y procesa datos de uso, visualización y ventas de eventos en tiempo real.
> Genera estadísticas relevantes, como cantidad de visitas, ventas, comentarios y clasificaciones por evento.
> Ofrece acceso a estas estadísticas para su visualización en el dashboard.


> **Microservicio de Aprobación de Publicaciones:**
> Gestiona la aprobación o rechazo de las publicaciones de eventos realizadas por los promotores.
> Verifica que las publicaciones cumplan con los criterios establecidos antes de aprobarlas para su visualización en el Marketplace.

* **c) Base de Datos:** Para el almacenamiento de datos, se utilizará una base de datos relacional como MySQL o PostgreSQL para datos transaccionales y una base de datos NoSQL como MongoDB, Cassandra, Redis o Firebase Realtime Database para datos más volátiles o de alta velocidad de escritura y lectura. Cada microservicio tendrá su propia base de datos, lo que facilitará la escalabilidad y la gestión de datos.

* **d) Sistema de Cola de Mensajes:** Se implementará un sistema de cola de mensajes como RabbitMQ para gestionar eventos asincrónicos y procesos en segundo plano, como el envío de notificaciones o la generación de estadísticas. Esto ayudará a mantener una arquitectura desacoplada y resiliente, evitando puntos de bloqueo en el flujo del sistema.

* **e) Autenticación y Seguridad:** Se utilizará un mecanismo de autenticación robusto y seguro, como OAuth o JWT, para proteger las rutas y asegurar el acceso a las funcionalidades restringidas. Además, se implementarán prácticas de seguridad, como cifrado de datos y prevención de ataques comunes, para garantizar la confidencialidad e integridad de la información.

## Casos de Uso.

### Usuario Final o Cliente:

**Registro e Inicio de Sesión:**

* Interactúa con el frontend para registrarse o iniciar sesión.
* El frontend se comunica con el microservicio de usuarios para gestionar el registro y la autenticación.
* El microservicio de usuarios almacena y recupera la información de usuarios en la base de datos de usuarios.

**Visualización de Eventos en Redes Sociales:**

* Navega por sus redes sociales y encuentra eventos artísticos promocionados en publicaciones o anuncios.
* Al interesarse por un evento, es dirigido al Marketplace para obtener más detalles e información sobre el evento.
* El Marketplace muestra la información del evento, como la descripción, fechas, lugar, artistas, precios y disponibilidad de boletos.

**Compra de Boletos:**

* Selecciona un evento y desea comprar boletos en el frontend.
* El frontend se comunica con el microservicio de compra para gestionar la transacción de pago y almacenar los detalles de la compra.
* El microservicio de compra interactúa con el servicio de pago para procesar la transacción y con la base de datos de transacciones para almacenar los detalles.

**Generación de Campañas Personalizadas:**

* Configura sus preferencias en el frontend.
* El frontend se comunica con el microservicio de generación de campañas para crear campañas personalizadas.
* El microservicio de generación de campañas accede a la información de preferencias y a los eventos disponibles para crear campañas, que luego se almacenan en la base de datos de campañas.

### Promotor o Administrador:

**Publicación de Eventos en el Marketplace:**
* Desea publicar un evento en el Marketplace para promocionarlo y vender boletos.
* Interactúa con una interfaz específica en el sistema para crear una nueva publicación de evento.
* El sistema guía al promotor para completar todos los detalles del evento, como fechas, precios, ubicación, artistas participantes y promociones.
* Una vez completada la publicación, el sistema la somete a aprobación por parte del equipo de publicación para revisar la información y asegurar su calidad.

### Equipo de Publicación:

**Aprobación de Publicación de Eventos:**
* Recibe notificaciones de nuevas publicaciones de eventos pendientes de aprobación.
* Revisa la información proporcionada en las publicaciones y realiza cambios o solicita ajustes si es necesario.
* Aprueba las publicaciones una vez que se verifica que cumplen con los criterios establecidos.

### Administrador del Sistema:

**Gestión de Eventos y Espacios Disponibles:**
* Accede a una interfaz específica para administrar los eventos y los espacios disponibles en el Marketplace.
* Agrega, edita o elimina eventos y sus detalles, como la descripción, los artistas, los precios y las promociones.
* El sistema valida y asegura que la información sea coherente antes de guardar los cambios en la base de datos de eventos.

## Características Sistémicas.

### a) Rendimiento:

Se implementará un sistema de caché para almacenar datos frecuentemente solicitados y reducir la carga en la base de datos.
La arquitectura de microservicios permitirá escalar horizontalmente los componentes según sea necesario para manejar la carga de usuarios.

### b) Escalabilidad:

Los microservicios se diseñarán para ser independientes y escalables, lo que permitirá agregar nuevos componentes y aumentar la capacidad según las necesidades del producto.

### c) Disponibilidad:

Se implementará un enfoque de alta disponibilidad mediante la replicación de microservicios y el uso de sistemas de recuperación automática para minimizar el tiempo de inactividad.

## Escenarios de Calidad.

### a) Seguridad:

Se utilizarán prácticas de autenticación y autorización robustas, como OAuth o JWT, para proteger el acceso a funcionalidades restringidas y garantizar la seguridad de los datos del usuario.

### b) Rendimiento:

Se realizarán pruebas de carga y rendimiento para identificar cuellos de botella y mejorar el rendimiento general del sistema.
Se implementará un sistema de caché para mejorar la velocidad de respuesta en las operaciones frecuentes.

### c) Usabilidad:

Se realizarán pruebas de usabilidad para asegurarse de que la interfaz de usuario sea intuitiva y fácil de usar para los usuarios finales.

### d) Disponibilidad y Tolerancia a Fallos:

Se implementarán prácticas de alta disponibilidad, como la replicación de microservicios y el uso de sistemas de cola de mensajes para minimizar la pérdida de datos en caso de fallos.

> **Para una optima replicacíon de microservicios se tendrá en cuenta:**

>  * **Escalado Horizontal:** Se pueden utilizar herramientas de orquestación de contenedores como Kubernetes o Docker Swarm para escalar horizontalmente los microservicios. Estas herramientas permiten ejecutar múltiples réplicas del mismo microservicio en diferentes nodos o máquinas virtuales. Al replicar los microservicios, se puede manejar mejor la demanda de tráfico y se garantiza que el sistema pueda mantenerse en funcionamiento incluso si una instancia falla.

>   * **Balanceo de Carga**: Junto con el escalado horizontal, se pueden utilizar balanceadores de carga para distribuir el tráfico entrante entre las diferentes réplicas de un microservicio. Esto asegura que cada instancia reciba una cantidad equitativa de solicitudes y evita que una instancia se sobrecargue.

>   * **Respaldo de Datos:** En un entorno de replicación, es importante asegurarse de que los datos estén respaldados adecuadamente. Se pueden utilizar bases de datos distribuidas o mecanismos de replicación de bases de datos para garantizar que los datos estén disponibles y consistentes en todas las réplicas.