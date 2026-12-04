# Bitácora del Proyecto — Taller Mecánico con IA

**Responsables técnicos:** Adrián y Fátima  
**Cliente / Dueño de reglas de negocio:** Dueño del taller mecánico  

---

## Sesión 1 — Definición inicial y construcción de Visión (Guía 1 · Paso 3)

### Decisiones tomadas
1. **Separación de responsabilidades:**
   * Adrián y Fátima toman todas las decisiones de arquitectura, diseño técnico, herramientas e implementación.
   * El dueño del taller define exclusivamente las reglas del negocio.
2. **Flujo de recepción en taller:**
   * El cliente llega solicitando explícitamente un diagnóstico de fallas o un servicio puntual.
   * El mecánico registra al cliente, el vehículo, la descripción inicial y sube fotos del estado de recepción.
3. **Canal y visibilidad del cliente:**
   * La entrega de acceso al cliente se realiza mediante un **enlace enviado por Telegram**.
   * El cliente visualiza en tiempo real tres estados principales: **En inspección**, **En reparación** y **Listo**.

### Pendientes para completar la Visión
* [ ] Definir el rol y momento exacto en que actúa la IA dentro del flujo.
* [ ] Validar el alcance mínimo viable (MVP) y qué queda fuera de esta primera versión.
* [ ] Definir manejo de fallos (sin conexión en taller, fallo en Telegram o IA).
* [ ] Seleccionar el stack tecnológico definitivo (frontend, backend, base de datos, storage de fotos, bot de Telegram y API de IA).