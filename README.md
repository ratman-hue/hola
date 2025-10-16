# Sistema de Notificaciones con Patrón Observer y Factory Method
Este proyecto demuestra la implementación de dos patrones de diseño: **Observer** y **Factory
Method**, aplicados en un sistema de notificaciones.
---
## Objetivo del Proyecto
Crear un sistema que permita enviar notificaciones a múltiples usuarios (observadores), cada uno con
su método de notificación preferido (Email, SMS o Push).
El sistema utiliza principios SOLID, especialmente **SRP**, **OCP** y **DIP**, para garantizar una
arquitectura extensible y mantenible.
---
## Patrones Utilizados
### 1. Patrón Observer
Permite que los objetos (usuarios) se suscriban al sistema de notificaciones.
Cuando ocurre un evento (nuevo mensaje), todos los observadores son notificados automáticamente.
**Clases principales:**
- `IObservador`: Interfaz abstracta para observadores.
- `Usuario`: Implementa la interfaz y define cómo recibe la notificación.
- `NotificacionSystem`: Gestiona la lista de observadores y envía las notificaciones.
### 2. Patrón Factory Method
Facilita la creación de objetos de notificación sin acoplar el código a clases concretas.
**Clases principales:**
- `INotificacion`: Interfaz que define el método `enviar()`.
- `EmailNotificacion`, `SMSNotificacion`, `PushNotificacion`: Implementaciones concretas.
- `NotificacionFactory`: Crea el tipo de notificación según el método del usuario.
---
## Funcionamiento
1. Se inicializa el sistema (`NotificacionSystem`).
2. Se crean varios usuarios (`Usuario`), cada uno con su método de notificación preferido.
3. Los usuarios se suscriben al sistema.
4. El sistema envía mensajes a todos los usuarios registrados.
5. Un usuario puede darse de baja, y el sistema deja de notificarlo.
---
## Ejemplo de Ejecución
```
--- INICIALIZANDO SISTEMA DE NOTIFICACIONES ---
✔■ Suscripción exitosa: Usuario: Alice (Tipo: EMAIL)
✔■ Suscripción exitosa: Usuario: Bob (Tipo: SMS)
✔■ Suscripción exitosa: Usuario: Charlie (Tipo: PUSH)
✔■ Suscripción exitosa: Usuario: Diana (Tipo: EMAIL)
--- INICIANDO NOTIFICACIÓN: '¡Nueva actualización disponible! Revisa las notas de la versión 2.0.'
---
[EMAIL] Enviando a alice@corp.com: '¡Hola Alice! ¡Nueva actualización disponible!...'
[SMS] Enviando a 555-2002: '¡Hola Bob!...'
[PUSH] Enviando a Charlie: '¡Hola Charlie!...'
--- FIN DE NOTIFICACIÓN ---
--- Diana se da de baja ---
■ Baja exitosa: Usuario: Diana (Tipo: EMAIL)
```
---
## Mejora Potencial
- Agregar nuevos tipos de notificaciones (por ejemplo, WhatsApp o Telegram).
- Registrar logs de envíos exitosos o fallidos.
- Enviar notificaciones reales mediante APIs externas.
