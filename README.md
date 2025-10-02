# 🐇 RabbitMQ - Guía Básica

RabbitMQ es un **message broker** (intermediario de mensajes) que permite la comunicación entre aplicaciones o microservicios de manera **asíncrona**, **segura** y **desacoplada**.  

Es como un **cartero digital** 📬: recibe mensajes de una aplicación (Productor) y los entrega a otra (Consumidor).

---

## 🔹 Conceptos Clave

### 📨 Producer (Productor)
El **Producer** es quien **envía los mensajes** al sistema de RabbitMQ.  
Ejemplo: un **servicio de cuentas bancarias** que envía un mensaje cuando un cliente realiza un retiro.  

---

### 🔄 Exchange (Intercambio)
El **Exchange** es el **intermediario** que recibe los mensajes del Producer y decide **a qué cola** se deben enviar.  
- **Direct** 🎯 → entrega a la cola con la `routing key` exacta.  
- **Topic** 🧩 → entrega a una o más colas según un patrón.  
- **Fanout** 📢 → envía el mensaje a **todas** las colas conectadas.  
- **Headers** 📑 → enruta en base a los **headers** del mensaje.  

---

### 🏷️ Routing Key (Clave de Enrutamiento)
Es como la **dirección en un sobre de carta** ✉️.  
El Exchange usa esta clave para decidir en qué cola dejar el mensaje.  

Ejemplo:  
- `"notificacion.sms"`  
- `"cuenta.retiro"`  

---

### 📦 Queue (Cola)
La **Queue** (cola) es el lugar donde se almacenan los mensajes 🗃️ hasta que un consumidor los procese.  
- Puede ser **durable** (persistente) para no perder mensajes.  
- Varias colas pueden recibir el mismo mensaje si el Exchange así lo decide.  

---

### 👨‍💻 Consumer (Consumidor)
El **Consumer** es la aplicación o servicio que **recibe los mensajes de la cola** y los procesa.  
Ejemplo: un **servicio de notificaciones** 📲 que recibe un mensaje y envía un SMS al cliente.  

---

## 🔹 Flujo de Mensajes

```text
Producer → Exchange → (Routing Key) → Queue → Consumer
