# 05. Modulos Implementados y Calidad

## Objetivo

Esta pagina documenta los modulos realmente implementados hasta ahora y el nivel de calidad asociado. Tambien registra brechas tecnicas que conviene resolver antes de ampliar funcionalidad, porque afectan seguridad, coherencia de contratos o integridad multi-tenant.

## Base comun de dominio

`BaseEntity` es una `@MappedSuperclass` con:

| Campo | Java | DB | Observacion |
| --- | --- | --- | --- |
| `id` | `Long` con `@GeneratedValue(strategy = IDENTITY)` | `BIGINT GENERATED ALWAYS AS IDENTITY` | Clave tecnica. |
| `creadoEn` | `OffsetDateTime` | `TIMESTAMPTZ DEFAULT CURRENT_TIMESTAMP` | Auditoria temporal. |

La entidad inicializa `creadoEn` con `OffsetDateTime.now()`. La base de datos tambien define valor por defecto. Esta doble fuente no es critica, pero conviene decidir si la auditoria nace siempre en Java o siempre en DB para evitar pequenas divergencias.

## Modulo Auth

### Responsabilidad

El modulo Auth gestiona la autenticacion interna mediante Spring Security y la emision de tokens JWT stateless para usuarios internos (`SUPERADMIN` y personal de taller). Delega la construccion de `AuthResponseDTO` en `AuthMapper` para resolver de forma segura `tallerId` cuando el usuario no tiene taller asociado (`taller == null`, como en `SUPERADMIN`).

### Componentes

| Capa | Clase | Responsabilidad |
| --- | --- | --- |
| Entity | `Usuario` | Credenciales (`email`, `passwordHash`), `rol`, `activo` y relacion opcional (`nullable`) con `Taller`. |
| Repository | `UsuarioRepository` | Consulta de usuario por `email`. |
| DTO | `LoginRequestDTO`, `AuthResponseDTO` | Contratos de entrada de login y salida con JWT y metadatos de sesion. |
| Mapper | `AuthMapper` | Convierte `Usuario` y token JWT en `AuthResponseDTO` resolviendo `tallerId` nulo si no hay taller. |
| Service | `AuthService` | Autentica credenciales, genera JWT y delega la respuesta en `AuthMapper`. |
| Controller | `AuthController` | Expone `POST /api/v1/auth/login`. |

### Reglas cubiertas

| Regla | Cobertura |
| --- | --- |
| Login seguro con BCrypt y JWT | Validacion mediante `AuthenticationManager` y emision de token con `JwtService`. |
| Usuario sin taller (`SUPERADMIN`) | `AuthMapper` asigna `tallerId = null` si `usuario.getTaller()` es `null` sin lanzar `NullPointerException`. |
| Usuario de taller | `AuthMapper` conserva `usuario.getTaller().getId()` cuando existe relacion con `Taller`. |

## Modulo Catálogo Público de Talleres 

### Responsabilidad
El módulo gestiona la exposición pública y el descubrimiento de los talleres activos de la plataforma (inquilinos/tenants) en Sanlúcar de Barrameda. Permite a los conductores listar y consultar la información corporativa, de contacto y los horarios operativos sin requerir autenticación previa.

### Componentes

| Capa | Clase | Responsabilidad |
| --- | --- | --- |
| Entity | `Taller` | Entidad raíz del tenant con datos comerciales, dirección, ciudad y horarios. |
| Repository | `TallerRepository` | Consultas optimizadas con `findByActivoTrue` y `findBySlug`. |
| DTO | `TallerPublicoResponseDTO` | Contrato inmutable (Record) para exponer únicamente los datos seguros al cliente. |
| Mapper | `TallerMapper` | Transformación explícita de la entidad `Taller` a `TallerPublicoResponseDTO`. |
| Service | `TallerService` | Lógica de negocio transaccional de solo lectura para el directorio y detalle por slug. |
| Controller | `TallerPublicoController` | Endpoints REST públicos expuestos bajo `/api/v1/public/talleres` sin requerir JWT. |

## Modulo Vehiculo

### Responsabilidad

El modulo gestiona la ficha global de vehiculo y su vinculacion con talleres. La matricula es unica en toda la plataforma, pero la pertenencia operativa se modela con `TallerVehiculo`, lo que permite que varios talleres atiendan al mismo vehiculo sin duplicar ficha.

### Componentes

| Capa | Clase | Responsabilidad |
| --- | --- | --- |
| Entity | `Vehiculo` | Datos tecnicos y contacto habitual. |
| Entity asociativa | `TallerVehiculo` | Relacion N:M y trazabilidad de visitas. |
| Repository | `VehiculoRepository` | `findByMatricula`, `existsByMatricula`. |
| Repository | `TallerVehiculoRepository` | Asociacion y aislamiento por taller/vehiculo. |
| Mapper | `VehiculoMapper` | Traduce DTO de entrada a entidad y entidad a respuesta. |
| Service | `VehiculoService` | Alta idempotente, actualizacion de contacto, asociacion multi-tenant y busquedas restringidas. |
| Controller | `VehiculoController` | Endpoints REST de flota, busqueda y recuperacion. |

### Flujo de alta

```mermaid
sequenceDiagram
    participant API as VehiculoController
    participant S as VehiculoService
    participant TR as TallerRepository
    participant VR as VehiculoRepository
    participant TVR as TallerVehiculoRepository

    API->>S: registrarOActualizar(tallerId, dto)
    S->>TR: findById(tallerId)
    S->>VR: findByMatricula(dto.matricula)
    alt Vehiculo existe
        S->>S: actualizar datos de contacto
        S->>VR: save(vehiculo)
    else Vehiculo nuevo
        S->>VR: save(mapper.toEntity(dto))
    end
    S->>TVR: existsByTallerIdAndVehiculoId
    opt No vinculado
        S->>TVR: save(TallerVehiculo)
    end
    S-->>API: VehiculoResponseDTO
```

### Reglas cubiertas

| Regla | Cobertura |
| --- | --- |
| Matricula unica | Constraint DB y busqueda por matricula. |
| Validacion RN-04 | DTO con regex y test de controller. |
| Idempotencia | Si existe, actualiza contacto en lugar de duplicar. |
| Aislamiento RN-01 | Busquedas filtran por asociacion `taller_id` + `vehiculo_id`. |
| Acceso conductor | Recuperacion por matricula/telefono dentro del taller. |

### Riesgos especificos

| Riesgo | Accion recomendada |
| --- | --- |
| `VehiculoController` usa SpEL que exige coincidencia de `tallerId` incluso para `ROLE_SUPERADMIN`. | Ajustar expresion si superadmin debe operar transversalmente. |
| Endpoint `/recuperar` devuelve el mismo DTO completo que uso interno. | Crear DTO publico reducido si se exponen menos datos al conductor. |
| `ultima_visita` no se actualiza en el flujo actual cuando el vinculo ya existe. | Actualizar visita en recepcion express si es requisito operativo. |

## Modulo Puesto

### Responsabilidad

El modulo Puesto representa recursos fisicos del taller: elevadores, boxes o zonas de trabajo. Es la base de capacidad para la agenda y el control de concurrencia temporal.

### Componentes

| Capa | Clase | Responsabilidad |
| --- | --- | --- |
| Entity | `Puesto` | Recurso fisico con `taller`, `nombre`, `activo`. |
| Repository | `PuestoRepository` | Listados por taller, activos, unicidad y busqueda segura por tenant. |
| Mapper | `PuestoMapper` | Construye entidad y `PuestoResponseDTO`. |
| Service | `PuestoService` | Aplica caso de uso, transacciones y reglas de aislamiento. |
| Controller | `PuestoController` | Expone REST con `Location` en alta y SpEL de autorizacion. |

### Operaciones

| Operacion | Metodo de servicio | Reglas |
| --- | --- | --- |
| Crear | `crearPuesto` | Taller debe existir; nombre no duplicado en taller; activo por defecto. |
| Listar todos | `listarTodosPorTaller` | Devuelve activos e inactivos del tenant. |
| Listar activos | `listarActivosPorTaller` | Devuelve solo `activo=true`. |
| Cambiar estado | `cambiarEstadoOperativo` | Busca por `puestoId` + `tallerId`; falla si el recurso es ajeno. |

### Calidad del diseno

El modulo esta razonablemente bien delimitado: controller fino, service transaccional, mapper desacoplado y DTOs records. La validacion de unicidad vive en servicio, pero deberia reforzarse con constraint unica `(taller_id, nombre)` para proteger concurrencia y escrituras externas.

## Modulo Cita

### Responsabilidad

El modulo Cita gestiona la agenda operativa del taller. Separa el canal publico del conductor, que opera sin login mediante rutas `/api/v1/public` y token UUID, del canal interno del taller, que opera con JWT y aislamiento multi-tenant mediante `/api/v1/talleres/{tallerId}/citas`.

### Componentes

| Capa | Clase | Responsabilidad |
| --- | --- | --- |
| Entity | `Cita` | Reserva temporal con taller, vehiculo, puesto opcional, rango horario, tipo de servicio, estado, origen y token UUID. |
| Repository | `CitaRepository` | Busqueda por UUID, busqueda tenant-safe, rango temporal, estados activos y comprobacion de solapamiento. |
| DTO | `CitaPublicaCreateRequestDTO` | Solicitud publica sin IDs internos ni puesto. |
| DTO | `CitaInternaCreateRequestDTO` | Solicitud interna con `puestoId` opcional para mostrador/telefono. |
| DTO | `CitaResponseDTO`, `DisponibilidadDiaDTO` | Contratos de salida para agenda, seguimiento y disponibilidad. |
| Mapper | `CitaMapper` | Construye citas `WEB/PENDIENTE_CONFIRMACION` o `MANUAL/CONFIRMADA`. |
| Service | `CitaService` | Disponibilidad, alta publica, alta interna, confirmacion, cancelacion, token UUID y asociacion vehiculo-taller. |
| Controller | `CitaPublicaController` | Consulta de disponibilidad, solicitud, consulta por token y cancelacion publica. |
| Controller | `CitaInternaController` | Listado por rango, alta interna, confirmacion y cancelacion privada. |

### Algoritmo de disponibilidad

`CitaService.obtenerDisponibilidadPublica` obtiene el taller, lista sus puestos y consulta citas confirmadas del dia. Para cada franja de manana y tarde configurada en `Taller`, proyecta slots con salto igual a `TipoServicio.getDuracionMinutos()`. Un slot es disponible si el numero de citas confirmadas que se solapan con `[slotInicio, slotFin)` es menor que la capacidad total de puestos.

Duraciones actuales:

| Tipo | Duracion |
| --- | --- |
| `ESTANDAR` | 45 minutos |
| `DIAGNOSIS` | 30 minutos |

### Reglas cubiertas

| Regla | Cobertura |
| --- | --- |
| Canal publico sin login | `/api/v1/public/talleres/{tallerId}/disponibilidad`, `/citas`, `/api/v1/public/citas/{tokenUuid}`. |
| Canal interno con JWT | `CitaInternaController` con `@PreAuthorize` de clase y comparacion de `tallerId`. |
| Anti-spam por vehiculo | `existsByTallerIdAndVehiculoMatriculaAndEstadoIn` bloquea nueva cita si hay cita activa. |
| Solapamiento de puesto | `existsByTallerIdAndPuestoIdAndEstadoInAndFechaInicioLessThanAndFechaFinGreaterThan`. |
| Cancelacion segura | Rechaza cancelacion si la cita ya esta en estado final. |
| Errores desacoplados | `ResourceNotFoundException` -> 404; `BusinessRuleException` -> 409. |

## Modulo OrdenTrabajo

### Responsabilidad

El modulo OrdenTrabajo gestiona el ciclo operativo de estancia y reparacion fisica del vehiculo dentro de las instalaciones del taller tras el check-in. Controla la transicion de estados en el tablero Kanban, la lectura de odometro de entrada, las notas tecnicas de diagnostico y el desacoplamiento entre el canal operativo interno (JWT) y el visor publico de seguimiento del conductor mediante token UUID (estilo ITV sin login).

### Componentes

| Capa | Clase | Responsabilidad |
| --- | --- | --- |
| Entity | `OrdenTrabajo` | Estancia fisica, odometro, coste base, diagnostico, estados, fechas y token UUID. |
| Enum | `EstadoOrdenTrabajo` | Fases operativas (`RECEPCIONADO`, `ESPERANDO_PIEZA`, `PIEZA_RECIBIDA`, `EN_REPARACION`, `LISTO_PARA_ENTREGA`, `ENTREGADO`). |
| Repository | `OrdenTrabajoRepository` | Consultas multi-tenant por taller, filtrado por estados para Kanban, historico por vehiculo y token UUID. |
| DTO | `OrdenTrabajoCreateRequestDTO` | Contrato de apertura/check-in con validacion de odometro y vinculo opcional a cita. |
| DTO | `OrdenTrabajoEstadoUpdateRequestDTO` | Mutacion de estado operativo y diagnostico en tablero Kanban. |
| DTO | `OrdenTrabajoResponseDTO` | Contrato aplanado para panel Kanban y visor publico de conductor. |
| Mapper | `OrdenTrabajoMapper` | Traduce entidad JPA a `OrdenTrabajoResponseDTO`. |
| Service | `OrdenTrabajoService` | Apertura de orden, cierre atomico de cita a `FINALIZADA`, transicion Kanban, sellado de entrega e inmutabilidad. |
| Controller | `OrdenTrabajoPublicaController` | Endpoint publico `GET /api/v1/public/ordenes/{tokenUuid}` para seguimiento de cliente. |
| Controller | `OrdenTrabajoInternaController` | Endpoints protegidos con `@PreAuthorize` para check-in, Kanban, detalle e historiales. |

### Flujo de Check-in y Transicion

```mermaid
sequenceDiagram
    participant API as OrdenTrabajoInternaController
    participant S as OrdenTrabajoService
    participant TR as TallerRepository
    participant VR as VehiculoRepository
    participant CR as CitaRepository
    participant OR as OrdenTrabajoRepository

    API->>S: crearOrdenTrabajo(tallerId, dto)
    S->>TR: findById(tallerId)
    S->>VR: findById(dto.vehiculoId)
    opt Viene de cita previa
        S->>CR: findByIdAndTallerId(dto.citaId, tallerId)
        S->>OR: existsByCitaId(dto.citaId)
        S->>S: Transicionar cita a FINALIZADA
        S->>CR: save(cita)
    end
    S->>OR: save(nuevaOrden)
    S-->>API: OrdenTrabajoResponseDTO
```
### Reglas cubiertas

| Regla | Cobertura |
| --- | --- |
| Check-in fisico | Apertura valida con o sin cita previa; valida que el vehiculo exista y pertenezca al taller. |
| Consumo atomico de cita | Al recepcionar una orden vinculada a cita, la cita pasa automaticamente a `FINALIZADA`. |
| Unicidad de cita | `existsByCitaId` impide abrir dos ordenes sobre una misma cita previa. |
| Ciclo de vida Kanban | Transiciones operativas con validacion de no regresion desde estados terminales. |
| Inmutabilidad de orden entregada | Si la orden esta en `ENTREGADO`, cualquier intento de mutacion se rechaza con `BusinessRuleException` (409 Conflict). |
| Sellado de entrega | Al transicionar a `ENTREGADO`, el sistema sella `fechaEntrega` con `OffsetDateTime.now()`. |
| Aislamiento multi-tenant RN-01 | Consultas y mutaciones protegidas con `tallerId` en repositorio y `@PreAuthorize` en controlador. |
| Seguimiento sin credenciales RN-03 | Visor publico por `tokenUuid` en `OrdenTrabajoPublicaController` sin exigir JWT ni exponer IDs internos. |

## Modulo AutorizacionOperacion

### Responsabilidad

El modulo AutorizacionOperacion gestiona la aprobacion o rechazo remoto de sobrecostes y recambios imprevistos detectados durante la intervencion del vehiculo (RF-12). Separa el canal interno del taller (solicitud y seguimiento con JWT) del canal publico del conductor por token UUID sin credenciales (RN-03), capturando la IP y User-Agent para sellar la evidencia legal de consentimiento digital (RN-07).

### Componentes

| Capa | Clase | Responsabilidad |
| --- | --- | --- |
| Entity | `AutorizacionOperacion` | Registro del imprevisto con token UUID, coste extra, estado, IP y User-Agent. |
| Enum | `EstadoAutorizacion` | Estados del flujo (`PENDIENTE`, `AUTORIZADO`, `RECHAZADO`). |
| Repository | `AutorizacionOperacionRepository` | Busqueda por token UUID, por orden de trabajo y con aislamiento tenant. |
| DTO | `AutorizacionCreateRequestDTO` | Contrato del taller para registrar la averia imprevista y su sobrecoste. |
| DTO | `AutorizacionResolverRequestDTO` | Contrato del conductor con decision booleana y motivo de rechazo. |
| DTO | `AutorizacionResponseDTO` | Contrato de salida con estado, coste extra y auditoria. |
| Mapper | `AutorizacionOperacionMapper` | Mapeo entre entidades y DTOs inmutables. |
| Service | `AutorizacionOperacionService` | Validacion de orden, generacion de token UUID, inmutabilidad y sellado legal (RN-07). |
| Controller | `AutorizacionOperacionPublicaController` | Endpoints publicos de consulta y resolucion `/api/v1/public/autorizaciones/{tokenUuid}`. |
| Controller | `AutorizacionOperacionInternaController` | Endpoints del taller `/api/v1/talleres/{tallerId}/autorizaciones` con `@PreAuthorize`. |

### Reglas cubiertas

| Regla | Cobertura |
| --- | --- |
| Solicitud por taller RF-12 | El taller registra imprevistos en estado `PENDIENTE` asociados a la orden activa. |
| Canal publico sin login RN-03 | El conductor consulta y resuelve el imprevisto via `tokenUuid` sin credenciales. |
| Evidencia digital RN-07 | Sellado forzoso de `ipConsentimiento` y `userAgentConsentimiento` en la resolucion. |
| Inmutabilidad de decision | Si la autorizacion no esta `PENDIENTE`, cualquier resolucion posterior se rechaza con 409 Conflict. |
| Aislamiento multi-tenant RN-01 | Comprobacion estricta de pertenencia del taller en todas las operaciones privadas. |

## Testing

### Puesto

| Test suite | Numero | Tipo | Cobertura |
| --- | --- | --- | --- |
| `PuestoServiceTest` | 7 | Unitario Mockito + mapper real con `@Spy` | Creacion valida, taller inexistente, nombre duplicado, listado completo, listado activo, cambio de estado y bloqueo por tenant ajeno. |
| `PuestoControllerTest` | 5 | MockMvc standalone | `201 Created` con `Location`, `400 Bad Request`, listados y patch de estado. |

### Vehiculo

| Test suite | Tipo | Cobertura |
| --- | --- | --- |
| `VehiculoServiceTest` | Unitario Mockito | Alta nueva, actualizacion de existente, aislamiento si no pertenece al taller, taller inexistente. |
| `VehiculoControllerTest` | MockMvc standalone | Alta correcta, matricula invalida, listado de flota y recuperacion conductor. |

### Cita

| Test suite | Numero | Tipo | Cobertura |
| --- | --- | --- | --- |
| `CitaServiceTest` | 11 | Unitario JUnit 5 + Mockito | Disponibilidad sin puestos, slots libres, exclusion por cita confirmada, anti-spam, alta publica, token inexistente, confirmacion invalida, puesto ocupado, confirmacion correcta, cancelacion final rechazada y cancelacion correcta. |
| `CitaPublicaControllerTest` | 4 | MockMvc standalone | Disponibilidad publica, creacion publica `201`, consulta por token y cancelacion publica. |
| `CitaInternaControllerTest` | 4 | MockMvc standalone | Listado por rango, creacion interna `201`, confirmacion con puesto y cancelacion interna. |

### OrdenTrabajo

| Test suite | Numero | Tipo | Cobertura |
| --- | --- | --- | --- |
| `OrdenTrabajoServiceTest` | 8 | Unitario JUnit 5 + Mockito | Check-in sin cita, check-in con cita (transicion atomica a `FINALIZADA`), cita duplicada rechazada, transicion Kanban, sellado de fecha en `ENTREGADO`, rechazo de mutacion en orden entregada, busqueda por UUID y aislamiento multi-tenant. |
| `OrdenTrabajoPublicaControllerTest` | 3 | MockMvc standalone | `200 OK` por UUID, `404 Not Found` por recurso inexistente y `400 Bad Request` por UUID mal formado. |
| `OrdenTrabajoInternaControllerTest` | 7 | MockMvc standalone | Check-in `201 Created`, validacion `@Valid` con `400 Bad Request`, actualizacion Kanban `200 OK`, consulta por ID, listado general, listado filtrado por estados e historial por vehiculo. |

### AutorizacionOperacion

| Test suite | Numero | Tipo | Cobertura |
| --- | --- | --- | --- |
| `AutorizacionOperacionServiceTest` | 11 | Unitario JUnit 5 + Mockito | Solicitud correcta, taller/orden inexistente, pertenencia ajena, consulta por token, resolucion autorizada, resolucion rechazada, bloqueo por estado no pendiente, sellado de IP/User-Agent y listados. |
| `AutorizacionOperacionPublicaControllerTest` | 5 | MockMvc standalone | Consulta 200 OK, token inexistente 404, UUID invalido 400, resolucion con captura de IP/User-Agent 200 OK y validacion `@Valid` 400. |
| `AutorizacionOperacionInternaControllerTest` | 4 | MockMvc standalone | Creacion 201 Created, validacion perimetral 400 Bad Request, listado por orden 200 OK y consulta unitaria 200 OK. |

## Valoracion de calidad actual

| Area | Valoracion | Comentario |
| --- | --- | --- |
| Separacion de capas | Buena | No se exponen entidades en controllers. |
| Validacion de entrada | Buena en Vehiculo/Puesto | Jakarta Validation en DTOs. |
| Multi-tenant | Buena en modulos implementados | Usar patron en futuros modulos. |
| Seguridad | Buena para modulos implementados | JWT, SpEL multi-tenant y rutas publicas de citas bajo `/api/v1/public`. |
| Persistencia | Buena base | Flyway + validate; faltan constraints de unicidad adicionales. |
| Testing | Correcto para fase actual | Faltan tests integrados de seguridad y persistencia real. |
| Manejo de errores | Correcto para negocio base | Credenciales, recurso no encontrado y conflicto de regla de negocio tienen handler global. |

## Brechas tecnicas priorizadas

| Prioridad | Brecha | Impacto | Recomendacion |
| --- | --- | --- | --- |
| Alta | Constraint de puesto por nombre solo en servicio | Riesgo de duplicado bajo concurrencia. | Migracion unique `(taller_id, nombre)`. |
| Media | Exclusion de citas sin `taller_id` | Menor claridad multi-tenant; posible rigidez si puestos no fueran globalmente unicos. | Migracion para constraint objetivo. |
| Media | Endpoint publico de recuperacion dentro de ruta privada | Convencion de seguridad confusa. | Mover o duplicar bajo `/api/v1/public/...`. |
| Media | Falta test de seguridad con `@PreAuthorize` real | MockMvc standalone no ejecuta todo el contexto de seguridad. | Anadir tests con Spring Security Test. |
| Baja | Nombres temporales `createdAt`/`creadoEn` inconsistentes | Contratos menos uniformes. | Decidir idioma/nombre antes de estabilizar API. |

## Definicion de hecho para proximos modulos

Un nuevo modulo se considera completo cuando incluye:

1. Entidad y migracion Flyway.
2. Repositorio con queries tenant-safe.
3. DTOs Records de request/response.
4. Mapper dedicado.
5. Servicio transaccional con reglas de negocio.
6. Controller REST con `@PreAuthorize`.
7. Tests unitarios de servicio.
8. Tests web de controller.
9. Documentacion actualizada en esta wiki.

