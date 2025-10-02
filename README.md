# 🐇 RabbitMQ - Guía Básica

RabbitMQ es un **message broker** (intermediario de mensajes) que permite la comunicación entre aplicaciones o microservicios de manera **asíncrona**, **segura** y **desacoplada**.

---

## 🔹 Arquitectura Básica

Los elementos principales son:

1. **Producer (Productor)**  
   - Es el que envía mensajes al sistema de mensajería.
   - Ejemplo: un servicio de **cajero** que envía un mensaje de "retiro exitoso".

2. **Exchange (Intercambio)**  
   - Recibe los mensajes del productor.  
   - Se encarga de **rutar** (dirigir) el mensaje a una o varias **colas** según la configuración.  
   - Tipos más comunes de Exchange:
     - **Direct**: el mensaje va a la cola que tenga la misma `routing key`.
     - **Topic**: el mensaje se enruta a múltiples colas si la `routing key` coincide con un patrón.
     - **Fanout**: envía el mensaje a **todas** las colas enlazadas, sin importar la `routing key`.
     - **Headers**: enruta en base a los headers del mensaje.

3. **Routing Key (Clave de enrutamiento)**  
   - Es una cadena de texto que se usa para decidir a qué cola debe ir el mensaje.
   - Ejemplo: `"notificacion.sms"` o `"cuenta.retiro"`.

4. **Queue (Cola)**  
   - Lugar donde se almacenan los mensajes hasta que un **consumer** los procese.
   - Se pueden configurar como **durables** (persistentes) para que los mensajes no se pierdan.

5. **Consumer (Consumidor)**  
   - Es la aplicación o servicio que recibe los mensajes desde la cola y los procesa.
   - Ejemplo: un **servicio de notificaciones** que recibe mensajes de retiros y envía un SMS.

---

## 🔹 Flujo de Mensajes

```text
Producer → Exchange → (Routing Key) → Queue → Consumer
