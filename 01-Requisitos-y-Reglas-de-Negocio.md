# 01. Requisitos y Reglas de Negocio

## Alcance y metodo

Este documento especifica requisitos funcionales y reglas de negocio siguiendo una estructura compatible con IEEE 830 / ISO 29148. Cada requisito indica modulo, prioridad, estado y criterio verificable. Cuando el codigo actual no implementa completamente el requisito, se declara como parcial o proyectado.

| Estado | Significado |
| --- | --- |
| Implementado | Existe entidad/capa/API o prueba suficiente en el backend actual. |
| Parcial | Existe parte del modelo, persistencia o seguridad, pero falta algun caso de uso de aplicacion. |
| Proyectado | Requisito aceptado para roadmap, sin implementacion actual suficiente. |

## Actores

| Actor | Rol tecnico | Descripcion | Superficie de acceso |
| --- | --- | --- | --- |
| Superadministrador | `ROLE_SUPERADMIN` | Operador de plataforma con capacidad transversal. | API privada autenticada. |
| Administrador de taller | `ROLE_TALLER` / `ADMIN_TALLER` | Usuario interno que gestiona la operacion de un unico taller. | API privada autenticada y restringida por `tallerId`. |
| Conductor / cliente final | Sin rol persistente | Persona propietaria o usuaria del vehiculo. No tiene password en el sistema. | Endpoints publicos limitados, recuperacion por datos minimos y enlaces UUID. |
| Sistema | No interactivo | Procesos de persistencia, migraciones, validacion y futuras notificaciones. | Jobs internos o infraestructura. |

## Matriz de permisos

| Capacidad | Superadmin | Taller/Admin Taller | Conductor | Observaciones |
| --- | --- | --- | --- | --- |
| Login privado | Si | Si | No | `POST /api/v1/auth/login`. |
| Gestionar talleres | Si | No | No | Proyectado como API administrativa. |
| Crear/listar puestos | Si | Si, solo su taller | No | Implementado en `PuestoController`. |
| Cambiar estado de puesto | Si | Si, solo su taller | No | Implementado con `findByIdAndTallerId`. |
| Registrar vehiculo | Si | Si, solo su taller | No | Implementado en `VehiculoController`. |
| Listar flota | Si | Si, solo su taller | No | Implementado con tabla asociativa. |
| Recuperar acceso por matricula/telefono | No aplica | No aplica | Si | Implementado como endpoint publico limitado. |
| Crear/confirmar cita | Si | Si | Solicitar cita publica | Implementado con canales separado publico/interno. |
| Consultar orden por UUID | No aplica | No aplica | Si | Implementado en `OrdenTrabajoPublicaController`. |
| Check-in / Crear orden | Si | Si, solo su taller | No | Implementado en `OrdenTrabajoInternaController` (POST). |
| Gestionar Kanban / Estado de orden | Si | Si, solo su taller | No | Implementado en `OrdenTrabajoInternaController` (PATCH). |
| Consultar historial clínico de vehículo | Si | Si, solo su taller | No | Implementado en `OrdenTrabajoInternaController` (GET). |
| Solicitar autorizacion extra / imprevisto | Si | Si, solo su taller | No | Implementado en `AutorizacionOperacionInternaController` (POST). |
| Consultar autorizaciones de orden | Si | Si, solo su taller | No | Implementado en `AutorizacionOperacionInternaController` (GET). |
| Consultar autorizacion por UUID | No aplica | No aplica | Si | Implementado en `AutorizacionOperacionPublicaController` (GET). |
| Autorizar / rechazar coste extra | No aplica | No aplica | Si | Implementado en `AutorizacionOperacionPublicaController` (POST /resolver). |

## Requisitos funcionales

| Codigo | Nombre | Prioridad | Estado | Modulo | Precondicion | Descripcion tecnica | Criterio verificable |
| --- | --- | --- | --- | --- | --- | --- | --- |
| RF-00 | Autenticacion interna | Must | Implementado | Auth | Usuario activo con password hash | El sistema valida credenciales con Spring Security y emite un JWT stateless con claims de usuario, rol y `tallerId` (nulo si el usuario no tiene taller asignado, como `SUPERADMIN`), mapeando la respuesta mediante `AuthMapper`. | `AuthController.login` y `AuthMapper` devuelven `AuthResponseDTO` con `tallerId` nulo cuando no hay taller; `application.yml` mapea propiedades `jwt.*`. |
| RF-01 | Gestion de tenant taller | Must | Implementado | Taller | Plataforma inicializada | El taller es tenant raiz con `nombre_comercial`, `cif`, `slug`, contacto, direccion, ciudad, horario y estado activo. Incluye API pública de catálogo y detalle por slug | `TallerPublicoController`, `TallerService`, `TallerMapper`, `TallerPublicoResponseDTO` bajo `/api/v1/public/talleres` |
| RF-02 | Usuarios internos RBAC | Must | Parcial | Usuario | Taller opcional existente | Usuario interno con email unico, `password_hash`, nombre, rol y estado activo. | Entidad `Usuario`, repositorio y seguridad; falta CRUD de usuarios. |
| RF-03 | Alta idempotente de vehiculo | Must | Implementado | Vehiculo | Taller existente | Si la matricula no existe, crea vehiculo; si existe, actualiza datos de contacto y no duplica la clave natural. | `VehiculoService.registrarOActualizar`; tests de servicio. |
| RF-04 | Validacion sintactica de matricula | Must | Implementado | Vehiculo | Payload recibido | La matricula se normaliza a mayusculas y se valida contra formatos espanoles admitidos. | `VehiculoCreateRequestDTO` con `@Pattern`; test de 400 por matricula invalida. |
| RF-05 | Gestion de puestos fisicos | Must | Implementado | Puesto | Taller existente | Crea puestos activos por defecto, lista todos, lista activos y cambia estado operativo. | `PuestoController`, `PuestoService`, 7 tests de servicio y 5 de controller. |
| RF-06 | Unicidad de nombre de puesto por taller | Must | Implementado en servicio | Puesto | Taller existente | No debe existir un puesto con el mismo nombre dentro del mismo taller. | `existsByTallerIdAndNombre`; recomendable reforzar con unique DB `(taller_id, nombre)`. |
| RF-07 | Agenda con control anti-solape | Should | Implementado | Cita | Taller, vehiculo y opcionalmente puesto existentes | Cita con rango temporal, estado y puesto; las confirmadas no pueden solaparse en el mismo puesto. | `CitaService`, `CitaRepository`, `CitaPublicaController`, `CitaInternaController` y tests. |
| RF-08 | Recepcion express | Should | Implementado como vehiculo | Vehiculo | Taller autenticado | Permite registrar rapidamente vehiculo y conductor al llegar al taller. | `POST /vehiculos` retorna `201 Created`. |
| RF-09 | Canal publico de conductor | Should | Implementado | Cita/Vehiculo | Taller existente y datos publicos validos | El conductor consulta disponibilidad, solicita cita, consulta estado por UUID y cancela por UUID sin JWT. | `/api/v1/public/talleres/{tallerId}/disponibilidad`, `/citas` y `/api/v1/public/citas/{tokenUuid}`. |
| RF-10 | Orden de trabajo y check-in | Should | Implementado | OrdenTrabajo | Vehiculo recepcionado (con o sin cita previa) | Apertura de orden con transicion atomica de cita a FINALIZADA, kilometraje, diagnostico y aislamiento por taller. | `OrdenTrabajoService.crearOrdenTrabajo`, `OrdenTrabajoInternaController`, 8 tests unitarios y 7 tests MockMvc. |
| RF-11 | Seguimiento y avance Kanban | Should | Implementado | OrdenTrabajo | Orden existente | El taller transiciona estados en Kanban (PATCH) y el conductor consulta avance por token UUID sin login (GET). | `OrdenTrabajoPublicaController`, `OrdenTrabajoInternaController`, y 10 tests MockMvc en verde. |
| RF-12 | Autorizacion de imprevistos | Should | Implementado | AutorizacionOperacion | Orden existente | El taller solicita aprobacion de coste extra y el conductor autoriza o rechaza sellando evidencia digital. | `AutorizacionOperacionService`, `AutorizacionOperacionPublicaController`, `AutorizacionOperacionInternaController`, 11 tests unitarios y 9 tests MockMvc en verde. |

## Reglas de negocio

| Codigo | Enunciado | Estado | Impacto tecnico |
| --- | --- | --- | --- |
| RN-00 | Toda entidad persistente tiene clave tecnica y auditoria temporal. | Implementado | `BaseEntity` define `id` y `creadoEn`; DDL usa `BIGINT GENERATED ALWAYS AS IDENTITY` y `TIMESTAMPTZ`. |
| RN-01 | Aislamiento discriminado multi-tenant obligatorio. | Implementado | Tablas operativas con `taller_id`; servicios usan queries compuestas por tenant (`existsByIdAndTallerId`, `findByIdAndTallerId`); controllers usan SpEL de validacion perimetral. |
| RN-02 | Las citas confirmadas no pueden solapar el mismo recurso fisico. | Implementado | Servicio comprueba ocupacion con `existsByTallerIdAndPuestoIdAndEstadoInAndFechaInicioLessThanAndFechaFinGreaterThan`; DDL mantiene exclusion GiST. |
| RN-03 | Los conductores no tienen credenciales permanentes. | Implementado en citas, ordenes y autorizaciones | Citas, ordenes de trabajo y autorizaciones publicas usan `tokenUuid` para consulta y resolucion sin requerir credenciales ni JWT. |
| RN-04 | Las matriculas deben cumplir formato sintactico espanol. | Implementado | Regex en DTO; normalizacion de entrada. |
| RN-05 | La matricula es clave natural global. | Implementado | `vehiculos.matricula` unique; alta idempotente. |
| RN-06 | Un vehiculo puede relacionarse con varios talleres. | Implementado | `talleres_vehiculos` N:M con unique `(taller_id, vehiculo_id)`. |
| RN-07 | La autorizacion economica debe ser trazable con evidencia digital. | Implementado | En `resolverAutorizacion`, el sistema sella `fechaResolucion`, `ipConsentimiento` y `userAgentConsentimiento`. Se bloquea cualquier mutacion posterior (inmutabilidad de decision). |
| RN-08 | Todo token publico debe ser opaco, caducable y revocable. | Parcial | Tokens generados como UUID v4 criptografico (128 bits); proyeccion futura para politicas de caducidad temporal estricta. |

## Requisitos no funcionales

| Codigo | Categoria | Requisito | Evidencia/implicacion |
| --- | --- | --- | --- |
| RNF-01 | Seguridad | No almacenar secretos en codigo ni documentacion. | Uso de variables de entorno; wiki sin valores reales. |
| RNF-02 | Integridad | Las invariantes criticas deben reforzarse en base de datos. | Unique, checks, foreign keys y exclusion GiST. |
| RNF-03 | Mantenibilidad | Las capas deben permanecer desacopladas. | Mapper dedicado, DTOs Records, servicios transaccionales. |
| RNF-04 | Testabilidad | Las reglas de negocio deben probarse sin infraestructura pesada cuando sea posible. | Mockito y MockMvc standalone. |
| RNF-05 | Observabilidad | Los errores deben ser uniformes y trazables. | `GlobalExceptionHandler` cubre credenciales, recurso no encontrado y conflicto de regla de negocio. |

## MoSCoW

| Prioridad | Elementos |
| --- | --- |
| Must | RF-00, RF-01, RF-02, RF-03, RF-04, RF-05, RF-06, RF-07, RF-09, RN-00, RN-01, RN-02, RN-03, RN-04, RN-05, RN-06 |
| Should | RF-08, RF-10, RF-11, RF-12, RN-07 |
| Could | RN-08, notificaciones, presupuestos completos, portal conductor unificado |
| Won't por ahora | Facturacion externa, integraciones con ERP, analitica avanzada, apps moviles offline |

## Trazabilidad resumida

| Requisito | Clases/tablas relacionadas |
| --- | --- |
| RF-00 | `AuthController`, `AuthService`, `AuthMapper`, `AuthResponseDTO`, `JwtService`, `SecurityConfig`, `usuarios`. |
| RF-01 | `Taller`, `TallerRepository`, `TallerService`, `TallerMapper`, `TallerPubicoController`, `TallerPublicoResposeDTO`, tabla `talleres`. |
| RF-03/RF-04/RF-08/RF-09 | `Vehiculo`, `TallerVehiculo`, `VehiculoRepository`, `VehiculoService`, `VehiculoController`, DTOs `vehiculo`. |
| RF-05/RF-06 | `Puesto`, `PuestoRepository`, `PuestoService`, `PuestoController`, DTOs `puesto`. |
| RF-07/RF-09 | `Cita`, `CitaRepository`, `CitaService`, `CitaPublicaController`, `CitaInternaController`, DTOs `cita`, tabla `citas`. |
| RF-10/RF-11 | `OrdenTrabajo`, `EstadoOrdenTrabajo`, `OrdenTrabajoRepository`, `OrdenTrabajoService`, `OrdenTrabajoPublicaController`, `OrdenTrabajoInternaController`, DTOs `ordentrabajo`, tabla `ordenes_trabajo`. |
| RF-12 | `AutorizacionOperacion`, `EstadoAutorizacion`, `AutorizacionOperacionRepository`, `AutorizacionOperacionService`, `AutorizacionOperacionPublicaController`, `AutorizacionOperacionInternaController`, DTOs `autorizacionoperacion`, tabla `autorizaciones_operacion`. |
```