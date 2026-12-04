# Visión del Proyecto: Sistema de Gestión para Taller Mecánico con IA

## 1. Propósito y Contexto
Desarrollar un sistema de registro y seguimiento para un taller mecánico asistido por Inteligencia Artificial que conecte la operación interna del mecánico (dueño) con el cliente final, permitiendo consultar el estatus del vehículo en tiempo real de forma sencilla.

### Gobernanza del Proyecto
* **Decisiones técnicas (arquitectura, herramientas, IA, infraestructura):** Adrián y Fátima.
* **Reglas del negocio (flujos operativos, políticas del taller, tiempos, cobros):** Dueño del taller (cliente).

---

## 2. Qué hace el usuario, paso a paso

### Flujo Principal
1. **Recepción y solicitud:** El cliente lleva su vehículo al taller e indica si requiere un **diagnóstico de fallas** o un **servicio específico**.
2. **Registro inicial (Mecánico):** El mecánico registra en la aplicación los datos del cliente, los datos del vehículo, una descripción de la solicitud inicial y carga fotografías del estado físico en que se recibe el automóvil.
3. **Acceso del cliente (Telegram):** El sistema envía al cliente un enlace único por **Telegram** para consultar el seguimiento sin fricción.
4. **Seguimiento en tiempo real (Cliente):** A través del enlace, el cliente visualiza el avance de su vehículo mediante los estados:
   * `En inspección`
   * `En reparación`
   * `Listo`
5. **Asistencia con Inteligencia Artificial:** *(Por precisar en la siguiente iteración: momento exacto de intervención de la IA, por ejemplo, traducción de notas técnicas del mecánico a lenguaje claro para el cliente, resumen de diagnóstico o asistente de consultas).*

---

## 3. Qué es lo mínimo que ya sirve (MVP)
* Registro rápido de cliente, vehículo, motivo de ingreso y evidencia fotográfica inicial por parte del mecánico.
* Generación y envío automático de enlace de seguimiento vía Telegram.
* Vista web de consulta en tiempo real para el cliente con los 3 estados (`En inspección`, `En reparación`, `Listo`) y la información básica de su orden.
* Cambio de estados ágil desde el panel del mecánico.
* *(Por confirmar)* Función mínima de IA integrada en el flujo de diagnóstico/reporte.

---

## 4. Qué pasa cuando sale mal (Manejo de errores y excepciones)
* *(Pendiente de definir)* Qué ocurre si falla el envío del mensaje por Telegram o el cliente no tiene Telegram instalado.
* *(Pendiente de definir)* Qué sucede si el mecánico sube fotos con mala conexión en el taller o necesita corregir un estado/dato capturado por error.
* *(Pendiente de definir)* Cómo responde el sistema si la IA no está disponible temporalmente (degradación controlada sin detener la operación del taller).

---

## 5. Qué queda fuera (Alcance excluido inicial)
* *(Pendiente de validar con reglas del negocio)* Pasarela de pagos en línea dentro de la app.
* *(Pendiente de validar con reglas del negocio)* Gestión de inventario de refacciones o contabilidad avanzada del taller.
* Apps nativas publicadas en tiendas (iOS/Android) para clientes, dado que el acceso se resuelve mediante enlace vía Telegram.

---

## 6. Con qué se construye (Stack técnico)
* *(Pendiente de definir por Adrián y Fátima)* Frontend / App web responsive.
* *(Pendiente de definir por Adrián y Fátima)* Backend, base de datos y almacenamiento de imágenes.
* *(Pendiente de definir por Adrián y Fátima)* API de Bot de Telegram y proveedor/modelo de Inteligencia Artificial.