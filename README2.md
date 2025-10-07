Sistema de Notificaciones Orientado a Objetos
Ejercicio 10 - Aplicación de Patrones de Diseño (Observer y Factory Method)
Este proyecto implementa un sistema de notificaciones que permite enviar mensajes a usuarios a través de diferentes medios (Email, SMS, Push). El objetivo principal es demostrar la aplicación práctica de los patrones de diseño Observer y Factory Method, y adherirse rigurosamente a los Principios SOLID para crear un código limpio, extensible y de bajo acoplamiento.

🚀 Estructura del Proyecto y Tecnologías
Lenguaje: Python 3.x

Patrones Implementados:

Observer: Para manejar la suscripción y notificación automática de múltiples usuarios ante un evento.

Factory Method: Para encapsular la lógica de creación de objetos de notificación concretos (Email, SMS, Push).

Principios Clave Aplicados: SOLID.

🏗️ Implementación de Patrones y Principios
1. Patrón Observer (Observador)
Define una relación uno-a-muchos, donde el sujeto (NotificacionSystem) notifica automáticamente a todos sus observadores (Usuario).

IObservador (Interfaz): Define el método actualizar(mensaje). Esto permite que el sujeto dependa de una abstracción (DIP - Dependency Inversion).

Usuario (Observador Concreto): Implementa IObservador. Cada usuario utiliza el método actualizar() para procesar la notificación entrante.

NotificacionSystem (Sujeto): Mantiene la lista de usuarios suscritos. Su responsabilidad única es gestionar esta lista y coordinar la notificación (SRP - Single Responsibility).

2. Patrón Factory Method (Fábrica)
Permite la creación de objetos de notificación sin exponer la lógica de instanciación.

INotificacion (Interfaz): Define el contrato enviar(mensaje, destino).

Clases Concretas: EmailNotificacion, SMSNotificacion, y PushNotificacion implementan INotificacion. Cada una tiene la única responsabilidad de su método de envío (SRP).

NotificacionFactory (Fábrica): Contiene el método crearNotificacion(tipo). Esto garantiza que el sistema esté abierto a la extensión (agregar un nuevo tipo de notificación) pero cerrado a la modificación (no se necesita tocar las clases de Usuario ni NotificacionSystem) (OCP - Open/Closed).

3. Principios SOLID
A continuación se resume la aplicación de los principios en el diseño:

SRP (Single Responsibility): Cada clase tiene un único propósito (e.g., EmailNotificacion solo envía correos).

OCP (Open/Closed): Se pueden agregar nuevos tipos de notificación modificando solo la NotificacionFactory (extensión), no el código cliente.

LSP (Liskov Substitution): Las clases concretas (EmailNotificacion, etc.) pueden sustituir a su abstracción (INotificacion) sin alterar el funcionamiento.

DIP (Dependency Inversion): Las clases de alto nivel (NotificacionSystem, Usuario) dependen de las interfaces (IObservador, INotificacion), no de las implementaciones concretas.

🧑‍💻 Evidencia de Funcionamiento (Simulación)
La simulación se encuentra en el bloque principal del código fuente y demuestra el flujo completo:

Se crea el NotificacionSystem.

Se crean cuatro **Usuario**s con diferentes preferencias de notificación (Email, SMS, Push).

Los usuarios se suscriben al sistema.

El sistema envía un primer mensaje general. Cada usuario lo procesa según su tipo usando el Factory Method.

Un usuario se da de baja.

Se envía un segundo mensaje urgente; el usuario dado de baja ya no lo recibe.

Salida de Consola (Ejemplo)
--- INICIALIZANDO SISTEMA DE NOTIFICACIONES ---
✔️ Suscripción exitosa: Usuario: Alice (Tipo: EMAIL)
...
--- INICIANDO NOTIFICACIÓN: '¡Nueva actualización disponible! ...' ---
[EMAIL] Enviando a alice@corp.com: '¡Hola Alice! ¡Nueva actualización disponible! ...'
[SMS] Enviando a 555-2002: '¡Hola Bob! ¡Nueva actualización disponible! ...'
...
--- FIN DE NOTIFICACIÓN ---

--- Diana se da de baja ---
❌ Baja exitosa: Usuario: Diana (Tipo: EMAIL)
...
--- INICIANDO NOTIFICACIÓN: '¡Alerta de Seguridad! ...' ---
[EMAIL] Enviando a alice@corp.com: '¡Hola Alice! ¡Alerta de Seguridad! ...'
...
🛠️ Cómo Ejecutar
Asegúrate de tener Python 3 instalado.

Guarda el código fuente proporcionado en un archivo (e.g., notificaciones.py).

Ejecuta desde tu terminal:

Bash

python notificaciones.py