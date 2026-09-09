# 03. Análisis de Requisitos Funcionales y Reglas de Negocio

Documentación técnica de especificación funcional para la plataforma SaaS B2B de gestión de talleres mecánicos y portal público de reservas.

---

## 1. Introducción y Alcance del Sistema (MVP)

El objetivo del sistema es mitigar los cuellos de botella habituales en talleres mecánicos independientes (gestión manual de agenda en papel, saturación de atención telefónica e inseguridad jurídica en autorizaciones verbales) mediante dos componentes acoplados a un único backend:
1. **Panel SaaS de Gestión Interna:** Espacio privado para el taller que centraliza la asignación de citas por elevador sin colisiones, la recepción express del vehículo y la emisión de presupuestos con firma táctil digital vinculante.
2. **Directorio y Reserva Pública Local:** Portal web responsivo —focalizado inicialmente en la localidad de **Sanlúcar de Barrameda**— que permite consultar talleres disponibles, solicitar citas y tramitar aprobaciones sin necesidad de autenticación ni descargas.

---

## 2. Actores del Sistema (Roles)

* **Administrador / Dueño del Taller (`ROLE_ADMIN_TALLER`):** Configura los datos fiscales del negocio, define los elevadores/boxes físicos, horarios de atención, gestiona las cuentas del personal y supervisa la facturación y presupuestos.
* **Mecánico / Recepcionista (`ROLE_MECANICO`):** Registra el check-in express de vehículos, gestiona las solicitudes de citas en agenda, elabora presupuestos con evidencias fotográficas y actualiza los estados en el tablero operativo.
* **Conductor / Cliente Final (Acceso sin Credenciales):** Accede al catálogo público local, solicita cita previa mediante formulario web ligero y aprueba presupuestos mediante enlaces seguros efímeros.
* **Superadministrador de la Plataforma (`ROLE_SUPERADMIN`):** Gestiona el aprovisionamiento de inquilinos (*tenants*) y monitoriza el estado global del servicio SaaS.

---

## 3. Catálogo de Requisitos Funcionales

### Módulo 1: Catálogo Local y Acceso Público
* **RF-01 — Catálogo de Talleres de Sanlúcar de Barrameda:** El sistema debe proporcionar una interfaz pública con el listado de talleres activos de la localidad, detallando nombre comercial, dirección, horario laboral y catálogo de servicios ofrecidos.
* **RF-02 — Acceso Directo por Slug URL:** Cada taller dispondrá de un identificador de texto único en la URL (ej. `.../talleres-perez`) para su inserción directa en Google Maps, tarjetas comerciales o redes sociales.
* **RF-03 — Solicitud de Cita Online:** El conductor debe poder seleccionar taller, servicio requerido, fecha y franja horaria disponible, completando la solicitud con su nombre, teléfono de contacto y matrícula del vehículo.
* **RF-04 — Estado de Reserva Inicial:** Toda solicitud externa de cita debe crearse automáticamente en estado `PENDIENTE_CONFIRMACION`, notificando al taller para su procesamiento.

### Módulo 2: Panel Privado del Taller y Control de Concurrencia
* **RF-05 — Configuración de Recursos Físicos (Boxes/Elevadores):** El administrador del taller debe dar de alta, modificar y dar de baja lógica los puestos físicos de trabajo del taller.
* **RF-06 — Procesamiento de Citas Entrantes:** El personal del taller debe poder gestionar las solicitudes pendientes mediante tres acciones: **Confirmar**, **Rechazar** (especificando motivo) o **Proponer nuevo horario**.
* **RF-07 — Prevención Física de Solapamientos:** Al confirmar o agendar una cita, el sistema debe asignarle un elevador y bloquear dicho intervalo temporal, impidiendo a nivel transaccional y relacional la coincidencia de dos reservas en el mismo box.
* **RF-08 — Registro de Citas Presenciales / Telefónicas:** El personal del taller debe poder crear citas directamente desde el panel interno, reservando el elevador correspondiente con las mismas restricciones de concurrencia.
* **RF-09 — Gestión Diferenciada de Tiempos Operativos:**
  * *Servicios Estandarizados:* Bloquean un intervalo predefinido en el elevador (ej. 45 min para sustitución de aceite y filtros).
  * *Averías y Diagnósticos:* Se agendan como un bloque acotado de "Recepción / Diagnosis" (ej. 30 min). Tras la inspección, la estancia prolongada del vehículo se gestiona en el flujo de trabajo interno sin saturar la agenda de citas rápidas.

### Módulo 3: Recepción de Vehículos, Presupuestos y Firma Digital
* **RF-10 — Check-in Express de Vehículos:** El personal debe poder registrar la entrada del vehículo en menos de un minuto, capturando kilometraje, descripción del problema y fotografías del estado exterior de la carrocería.
* **RF-11 — Confección de Presupuesto con Evidencias:** El sistema debe permitir la creación de presupuestos detallando partidas de mano de obra y repuestos, asociando imágenes de las piezas con avería o desgaste.
* **RF-12 — Generación de Enlace Seguro Desacoplado:** El backend debe generar un enlace web con token criptográfico único (UUID) de un solo uso para que el conductor consulte su presupuesto en el navegador móvil sin registro previo.
* **RF-13 — Firma Táctil y Metadatos de Auditoría:** El conductor debe poder rubricar digitalmente sobre la pantalla táctil de su dispositivo. El sistema debe registrar la rúbrica, marca de tiempo ISO, dirección IP y User-Agent del navegador como evidencia probatoria.
* **RF-14 — Notificaciones Transaccionales:** El sistema debe notificar al conductor sobre la confirmación de su cita, la disponibilidad de su presupuesto y el aviso de vehículo listo para entrega.

---

## 4. Reglas de Negocio (RN)

* **RN-01 — Aislamiento Multi-Tenant:** Ningún taller puede consultar, alterar ni listar datos de otro taller. Toda consulta SQL y operación de persistencia debe incorporar el filtro del inquilino autenticado (`WHERE taller_id = ?`).
* **RN-02 — Restricción Anti-Solape:** Es físicamente inviable que un mismo elevador en un taller contenga dos citas confirmadas con solapamiento temporal (`EXCLUDE USING gist` sobre `tstzrange` en PostgreSQL).
* **RN-03 — Autenticación Efímera del Cliente Final:** El conductor no posee credenciales de acceso; su sesión en el portal se valida exclusivamente mediante tokens UUID temporales de un solo uso asociados a la orden.
* **RN-04 — Delimitación Geográfica del Catálogo:** Durante la fase MVP, el listado general público mostrará únicamente los talleres radicados en el término municipal de Sanlúcar de Barrameda.

---

## 5. Matriz de Priorización de Requisitos (MoSCoW)

| ID | Requisito Funcional | Actor | Prioridad | Justificación |
| :--- | :--- | :--- | :--- | :--- |
| **RF-01** | Catálogo Local de Talleres | Conductor | Must have | Núcleo del portal público en Sanlúcar de Barrameda. |
| **RF-02** | Acceso Directo por Slug URL | Taller / Conductor | Must have | Imprescindible para el canal de entrada desde Google Maps. |
| **RF-03** | Solicitud de Cita Online | Conductor | Must have | Interfaz esencial de captura de citas. |
| **RF-04** | Estado de Reserva Pendiente | Sistema | Must have | Evita inserciones no supervisadas en la agenda del taller. |
| **RF-05** | Configuración de Elevadores/Boxes | Admin Taller | Must have | Base operativa para el control de capacidad del taller. |
| **RF-06** | Aceptación / Rechazo de Citas | Personal Taller | Must have | Flujo básico de control de agenda. |
| **RF-07** | Bloqueo Anti-Solapamiento | Sistema / BD | Must have | Integridad física de reservas por elevador. |
| **RF-08** | Registro de Citas Manuales | Personal Taller | Must have | Soporte para llamadas telefónicas y clientes presenciales. |
| **RF-09** | Gestión Rápido vs Diagnosis | Personal Taller | Should have | Organización de tiempos de estancia en taller. |
| **RF-10** | Check-in Express con Fotos | Mecánico | Must have | Prevención de disputas por daños previos. |
| **RF-11** | Presupuesto con Evidencias | Mecánico | Must have | Generación del documento comercial y técnico. |
| **RF-12** | Enlace Seguro con Token UUID | Sistema | Must have | Acceso sin fricción para el conductor. |
| **RF-13** | Firma Táctil y Auditoría Legal | Conductor | Must have | Blindaje jurídico frente a autorizaciones verbales. |
| **RF-14** | Notificaciones Transaccionales | Sistema | Should have | Comunicación de estados de la reparación. |