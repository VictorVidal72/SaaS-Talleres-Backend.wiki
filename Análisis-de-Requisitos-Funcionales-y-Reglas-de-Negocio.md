# 03. Análisis de Requisitos Funcionales y Reglas de Negocio — MVP

Documentación técnica de especificación funcional para la plataforma SaaS B2B de gestión operativa y reservas de talleres mecánicos[cite: 2, 4].

---

## 1. Introducción y Alcance del Sistema (MVP)

El objetivo del sistema es validar la viabilidad operativa y mitigar los cuellos de botella habituales en talleres mecánicos independientes (gestión manual de agenda en papel, saturación de atención telefónica y desorganización en la asignación física de puestos) mediante dos componentes principales[cite: 2, 6]:
1. **Directorio Local y Reserva Pública:** Portal web responsivo —focalizado inicialmente en la localidad de **Sanlúcar de Barrameda**— que permite a cualquier conductor consultar talleres disponibles y solicitar cita previa sin necesidad de descargar aplicaciones ni registrarse con contraseña[cite: 2, 4].
2. **Panel de Gestión del Taller:** Entorno operativo unificado para el personal del taller donde gestionar solicitudes de entrada, agendar citas directas y organizar los elevadores o boxes disponibles para evitar colisiones horarias[cite: 2, 4].

---

## 2. Actores del Sistema (Roles)

* **Personal del Taller (`ROLE_TALLER`):** Usuario operativo del taller (dueño, mecánico o recepcionista) con acceso al panel de control para gestionar la disponibilidad de elevadores, procesar solicitudes de citas online y registrar citas telefónicas o presenciales[cite: 2, 4].
* **Conductor / Cliente Final (Acceso sin Credenciales):** Usuario que accede al portal público local, explora los talleres de Sanlúcar de Barrameda y solicita cita completando los datos básicos de contacto y de su vehículo[cite: 2, 4].

---

## 3. Catálogo de Requisitos Funcionales

### Módulo 1: Catálogo Local (Sanlúcar de Barrameda) y Reserva Pública
* **RF-01 — Directorio Público de Talleres:** El sistema debe proporcionar una interfaz pública con el listado de talleres activos de Sanlúcar de Barrameda, detallando nombre comercial, dirección, horario comercial y servicios disponibles[cite: 2, 4].
* **RF-02 — Acceso Directo por Slug URL:** Cada taller dispondrá de un identificador de texto único en la URL (ej. `.../talleres-perez`) para su integración directa en perfiles de Google Maps, tarjetas comerciales o redes sociales[cite: 2, 4].
* **RF-03 — Formulario de Solicitud de Cita:** El conductor debe poder seleccionar el taller, el tipo de servicio requerido, el día y la franja horaria preferida, completando la solicitud con su nombre, teléfono de contacto y matrícula del vehículo[cite: 2, 4].
* **RF-04 — Estado de Reserva Inicial:** Toda solicitud externa registrada desde el portal público debe crearse automáticamente en estado `PENDIENTE_CONFIRMACION`, quedando a la espera de la validación del personal del taller[cite: 2, 4].

### Módulo 2: Panel Operativo del Taller y Control de Concurrencia
* **RF-05 — Configuración de Capacidad Física (Boxes/Elevadores):** El personal del taller debe poder definir, modificar y gestionar la cantidad de elevadores o puestos de trabajo físicos disponibles para controlar la carga simultánea de vehículos[cite: 2, 4].
* **RF-06 — Procesamiento de Citas Entrantes:** El personal del taller debe visualizar las solicitudes en espera y disponer de acciones para **Aceptar**, **Rechazar** (especificando motivo) o **Proponer nuevo horario**[cite: 2, 4].
* **RF-07 — Asignación y Bloqueo Anti-Solapamiento:** Al aceptar una cita, el sistema debe asignarla a un elevador disponible y bloquear dicho intervalo temporal, impidiendo a nivel transaccional y relacional la coincidencia de dos vehículos en el mismo box del mismo taller (`EXCLUDE USING gist`)[cite: 2, 4].
* **RF-08 — Registro de Citas Manuales (Agenda Interna):** El personal del taller debe poder registrar citas introducidas presencialmente o por teléfono, bloqueando el elevador y la franja horaria con las mismas restricciones de concurrencia[cite: 2, 4].
* **RF-09 — Gestión Diferenciada de Tiempos:**
  * *Servicios Estándar:* Ocupan el bloque exacto estimado en el elevador (ej. 45 min para cambio de aceite y filtros)[cite: 2].
  * *Averías y Diagnósticos:* Se agendan bajo un intervalo acotado de "Recepción / Diagnosis" (ej. 30 min) para no colapsar la agenda de citas rápidas mientras se evalúa el alcance de la reparación[cite: 2].
* **RF-10 — Notificación de Estado al Cliente:** Al confirmarse o rechazarse la reserva, el sistema debe emitir o facilitar la comunicación del estado final de la cita al conductor[cite: 2, 4].

---

## 4. Reglas de Negocio (RN)

* **RN-01 — Aislamiento Multi-Tenant Estricto:** Ningún taller puede consultar, alterar ni listar datos pertenecientes a otro establecimiento. Toda consulta SQL y operación de persistencia debe incorporar de forma obligatoria el filtro `WHERE taller_id = ?`[cite: 2, 4, 8].
* **RN-02 — Restricción Anti-Solape en Elevadores:** Es físicamente inviable que un mismo elevador en un taller contenga dos citas confirmadas en rangos temporales que colisionen (`tstzrange` en PostgreSQL con operador `&&`)[cite: 2, 4].
* **RN-03 — Cero Barreras para el Conductor:** El cliente final no posee cuenta de usuario ni contraseña; la reserva se realiza directamente mediante sus datos de contacto y matrícula[cite: 2, 4].
* **RN-04 — Delimitación Geográfica Inicial:** Durante la fase MVP, el listado general público mostrará únicamente los talleres radicados en el término municipal de Sanlúcar de Barrameda[cite: 2].

---

## 5. Matriz de Priorización de Requisitos (MoSCoW)

| ID | Requisito Funcional | Actor Principal | Prioridad | Justificación |
| :--- | :--- | :--- | :--- | :--- |
| **RF-01** | Directorio Público de Talleres | Conductor | Must have | Núcleo de visibilidad local en Sanlúcar de Barrameda[cite: 2]. |
| **RF-02** | Acceso Directo por Slug URL | Taller / Conductor | Must have | Canal esencial para tráfico desde Google Maps y redes[cite: 2, 4]. |
| **RF-03** | Formulario de Solicitud de Cita | Conductor | Must have | Captura básica de peticiones de entrada[cite: 2, 4]. |
| **RF-04** | Estado de Reserva Pendiente | Sistema | Must have | Evita inserciones automáticas no supervisadas en la agenda[cite: 2]. |
| **RF-05** | Configuración de Elevadores/Boxes | Personal Taller | Must have | Base operativa para el control de capacidad del taller[cite: 2, 4]. |
| **RF-06** | Procesamiento de Citas Entrantes | Personal Taller | Must have | Flujo diario de aceptación y descarte de reservas[cite: 2]. |
| **RF-07** | Bloqueo Anti-Solapamiento | Sistema / BD | Must have | Integridad física de ocupación en boxes[cite: 2, 4]. |
| **RF-08** | Registro de Citas Manuales | Personal Taller | Must have | Soporte a llamadas telefónicas y clientes en ventanilla[cite: 2, 4]. |
| **RF-09** | Gestión Rápido vs Diagnosis | Personal Taller | Should have | Organización preventiva del flujo de trabajo[cite: 2]. |
| **RF-10** | Notificación de Estado al Cliente | Sistema / Taller | Should have | Confirmación del estado de la cita al usuario[cite: 2, 4]. |