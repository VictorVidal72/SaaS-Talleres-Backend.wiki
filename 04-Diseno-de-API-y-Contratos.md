# 04. Diseno de API y Contratos

## Principios REST

La API se versiona bajo `/api/v1` y representa recursos multi-tenant bajo `/talleres/{tallerId}` cuando el recurso pertenece a un taller. El `tallerId` de la ruta no es decorativo: forma parte de la autorizacion y debe coincidir con el claim del JWT salvo privilegios de superadministrador.

Convencion principal:

```text
/api/v1/talleres/{tallerId}/{recurso}
```

Los endpoints publicos para conductor deben ubicarse preferentemente bajo `/api/v1/public/**` para alinearse con `SecurityConfig`. El endpoint actual de recuperacion de vehiculo esta dentro de la ruta de taller y no tiene `@PreAuthorize`; funciona como publico por configuracion de metodo, pero conviene normalizarlo.

## Politica de errores y codigos HTTP

| Codigo | Uso esperado | Estado actual |
| --- | --- | --- |
| `200 OK` | Lecturas, busquedas y mutaciones no creativas. | Implementado. |
| `201 Created` | Creacion de recurso; idealmente con `Location`. | Puesto incluye `Location`; Vehiculo retorna 201 sin `Location`. |
| `400 Bad Request` | Validacion Jakarta o argumentos invalidos. | Validacion web cubierta en tests; handler global incompleto. |
| `401 Unauthorized` | Login fallido, token ausente o invalido. | Implementado para credenciales. |
| `403 Forbidden` | Usuario autenticado sin permiso sobre tenant/recurso. | Esperado por Spring Security. |
| `404 Not Found` | Recurso inexistente o no visible para el tenant. | Parcial; falta handler para `NoSuchElementException`. |
| `409 Conflict` | Duplicados de negocio, solapes o constraints. | Recomendado; hoy algunos duplicados lanzan `IllegalArgumentException`. |

Header `Location`: actualmente esta implementado en alta de Puesto. Las altas de Vehiculo y Cita devuelven `201 Created` con body, pero no generan `Location`; si se estabiliza el contrato publico, conviene homogeneizar este comportamiento.

## Endpoints implementados

| Metodo | Ruta | Seguridad | Request | Response | Notas |
| --- | --- | --- | --- | --- | --- |
| `POST` | `/api/v1/auth/login` | Publico | `LoginRequestDTO` | `AuthResponseDTO` | Emite JWT Bearer; mapeo vía AuthMapper (tallerId nulo si es SUPERADMIN). |
| `POST` | `/api/v1/talleres/{tallerId}/vehiculos` | `ROLE_TALLER`/`ROLE_SUPERADMIN` y tenant | `VehiculoCreateRequestDTO` | `201` + `VehiculoResponseDTO` | Alta idempotente. |
| `GET` | `/api/v1/talleres/{tallerId}/vehiculos` | `ROLE_TALLER`/`ROLE_SUPERADMIN` y tenant | - | Lista de vehiculos | Flota vinculada al taller. |
| `GET` | `/api/v1/talleres/{tallerId}/vehiculos/buscar` | `ROLE_TALLER`/`ROLE_SUPERADMIN` y tenant | Query `matricula` | Vehiculo o `404` | Busqueda restringida por asociacion. |
| `GET` | `/api/v1/talleres/{tallerId}/vehiculos/recuperar` | Publico | Query `matricula`, `telefono` | Vehiculo o `404` | Recuperacion limitada para conductor. |
| `POST` | `/api/v1/talleres/{tallerId}/puestos` | `ROLE_SUPERADMIN` o taller propietario | `PuestoCreateRequestDTO` | `201` + `Location` + `PuestoResponseDTO` | Crea activo por defecto. |
| `GET` | `/api/v1/talleres/{tallerId}/puestos` | `ROLE_SUPERADMIN` o taller propietario | - | Lista completa | Incluye activos e inactivos. |
| `GET` | `/api/v1/talleres/{tallerId}/puestos/activos` | `ROLE_SUPERADMIN` o taller propietario | - | Lista activa | Para agenda/disponibilidad. |
| `PATCH` | `/api/v1/talleres/{tallerId}/puestos/{puestoId}/estado` | `ROLE_SUPERADMIN` o taller propietario | Query `activo` | `PuestoResponseDTO` | Mutacion protegida por `findByIdAndTallerId`. |
| `GET` | `/api/v1/public/talleres/{tallerId}/disponibilidad` | Publico | Query `fecha`, `tipoServicio` | `DisponibilidadDiaDTO` | Calcula slots libres por horario, duracion y capacidad. |
| `POST` | `/api/v1/public/talleres/{tallerId}/citas` | Publico | `CitaPublicaCreateRequestDTO` | `201` + `CitaResponseDTO` | Crea cita `PENDIENTE_CONFIRMACION` sin puesto asignado. |
| `GET` | `/api/v1/public/citas/{tokenUuid}` | Publico por UUID | - | `CitaResponseDTO` | Seguimiento publico de estado. |
| `PATCH` | `/api/v1/public/citas/{tokenUuid}/cancelar` | Publico por UUID | Body opcional `{ "motivo": "..." }` | `CitaResponseDTO` | Cancelacion publica si la cita no esta en estado final. |
| `GET` | `/api/v1/talleres/{tallerId}/citas` | JWT + SpEL tenant | Query `inicio`, `fin` | Lista de `CitaResponseDTO` | Calendario interno por rango temporal. |
| `POST` | `/api/v1/talleres/{tallerId}/citas` | JWT + SpEL tenant | `CitaInternaCreateRequestDTO` | `201` + `CitaResponseDTO` | Creacion manual/telefonica, puede preasignar puesto. |
| `PATCH` | `/api/v1/talleres/{tallerId}/citas/{citaId}/confirmar` | JWT + SpEL tenant | Query `puestoId` | `CitaResponseDTO` | Confirma cita publica y asigna puesto libre. |
| `PATCH` | `/api/v1/talleres/{tallerId}/citas/{citaId}/cancelar` | JWT + SpEL tenant | Body opcional `{ "motivo": "..." }` | `CitaResponseDTO` | Cancelacion interna. |
| `POST` | `/api/v1/talleres/{tallerId}/ordenes` | JWT + SpEL tenant | `OrdenTrabajoCreateRequestDTO` | `201` + `OrdenTrabajoResponseDTO` | Apertura/Check-in fisico. Si proviene de cita, transiciona a FINALIZADA. |
| `PATCH` | `/api/v1/talleres/{tallerId}/ordenes/{ordenId}/estado` | JWT + SpEL tenant | `OrdenTrabajoEstadoUpdateRequestDTO` | `OrdenTrabajoResponseDTO` | Transicion en Kanban. Sella fecha de entrega si pasa a ENTREGADO. |
| `GET` | `/api/v1/talleres/{tallerId}/ordenes/{ordenId}` | JWT + SpEL tenant | - | `OrdenTrabajoResponseDTO` o `404` | Ficha detallada de la orden en el taller. |
| `GET` | `/api/v1/talleres/{tallerId}/ordenes` | JWT + SpEL tenant | Query opcional `estados` | Lista de `OrdenTrabajoResponseDTO` | Listado general o filtrado por columnas del Kanban. |
| `GET` | `/api/v1/talleres/{tallerId}/ordenes/vehiculos/{vehiculoId}` | JWT + SpEL tenant | - | Lista de `OrdenTrabajoResponseDTO` | Historial clinico completo de reparaciones del vehiculo. |
| `GET` | `/api/v1/public/ordenes/{tokenUuid}` | Publico por UUID | - | `OrdenTrabajoResponseDTO` o `404` | Seguimiento de avance para el conductor (estilo ITV) sin login. |
| `POST` | `/api/v1/talleres/{tallerId}/autorizaciones` | JWT + SpEL tenant | `AutorizacionCreateRequestDTO` | `201` + `AutorizacionResponseDTO` | Registro de coste extra imprevisto por el taller. |
| `GET` | `/api/v1/talleres/{tallerId}/autorizaciones/ordenes/{ordenTrabajoId}` | JWT + SpEL tenant | - | Lista de `AutorizacionResponseDTO` | Listado de imprevistos de una orden para el panel. |
| `GET` | `/api/v1/talleres/{tallerId}/autorizaciones/{autorizacionId}` | JWT + SpEL tenant | - | `AutorizacionResponseDTO` o `404` | Consulta unitaria aislada por tenant. |
| `GET` | `/api/v1/public/autorizaciones/{tokenUuid}` | Publico por UUID | - | `AutorizacionResponseDTO` o `404` | Consulta del imprevisto por el conductor sin login. |
| `POST` | `/api/v1/public/autorizaciones/{tokenUuid}/resolver` | Publico por UUID | `AutorizacionResolverRequestDTO` | `200` + `AutorizacionResponseDTO` | Resolucion con sellado legal RN-07 (IP y User-Agent). |
| `GET` | `/api/v1/public/talleres` | Publico | - | Lista de `TallerPublicoResponseDTO` | Catálogo general de talleres activos para la Home / Directorio local (RF-01). |
| `POST` | `/api/v1/public/talleres/{slug}` | Publico | - |  `TallerPublicoResponseDTO` o  `404` | Detalle corporativo y horarios del taller por su slug URL amigable (RF-01/RF-02). |


## Contratos implementados

### `LoginRequestDTO`

```json
{
  "email": "usuario@example.com",
  "password": "${PASSWORD}"
}
```

No se debe registrar ni documentar un password real. La validacion concreta depende del DTO actual.

### `AuthResponseDTO`

```json
{
  "token": "${JWT_TOKEN}",
  "tokenType": "Bearer",
  "usuarioId": 1,
  "tallerId": 10,
  "email": "usuario@example.com",
  "nombre": "Usuario Taller",
  "rol": "ROLE_TALLER"
}
```

`tallerId` es el ID del taller cuando el usuario pertenece a un taller y `null` cuando no tiene taller asociado (como `SUPERADMIN`).

### `VehiculoCreateRequestDTO`

```json
{
  "matricula": "1234BBB",
  "marca": "SEAT",
  "modelo": "Ibiza",
  "color": "Blanco",
  "nombreContacto": "Juan Perez",
  "telefonoContacto": "+34600112233",
  "emailContacto": "juan.perez@example.com"
}
```

| Campo | Reglas |
| --- | --- |
| `matricula` | Obligatoria, 6-10 caracteres, regex espanola, normalizacion trim + uppercase. |
| `marca` | Opcional, maximo 50. |
| `modelo` | Opcional, maximo 50. |
| `color` | Opcional, maximo 30. |
| `nombreContacto` | Obligatorio, maximo 100, trim. |
| `telefonoContacto` | Obligatorio, patron `+`, digitos y espacios, trim. |
| `emailContacto` | Opcional, email valido, maximo 150, lowercase. |

### `VehiculoResponseDTO`

```json
{
  "id": 100,
  "matricula": "1234BBB",
  "marca": "SEAT",
  "modelo": "Ibiza",
  "color": "Blanco",
  "nombreContacto": "Juan Perez",
  "telefonoContacto": "+34600112233",
  "emailContacto": "juan.perez@example.com",
  "creadoEn": "2026-10-08T10:15:30Z"
}
```

### `PuestoCreateRequestDTO`

```json
{
  "nombre": "Elevador 1"
}
```

Validaciones: `nombre` obligatorio, no blanco, maximo 50 caracteres.

### `PuestoResponseDTO`

```json
{
  "id": 10,
  "tallerId": 1,
  "nombre": "Elevador 1",
  "activo": true,
  "createdAt": "2026-10-08T10:15:30Z"
}
```

Nota de consistencia: el campo de salida se llama `createdAt`, mientras que la entidad usa `creadoEn` y otros DTOs usan `creadoEn`. Puede mantenerse por contrato si ya hay clientes, o unificarse antes de estabilizar API.

### `CitaPublicaCreateRequestDTO`

```json
{
  "matricula": "1234BBB",
  "nombreCliente": "Juan Perez",
  "telefonoCliente": "600111222",
  "fechaInicio": "2026-10-15T08:00:00+02:00",
  "tipoServicio": "ESTANDAR",
  "motivo": "Revision periodica"
}
```

No expone `puestoId` ni IDs internos. La cita nace como `PENDIENTE_CONFIRMACION`, `origen=WEB` y con `tokenUuid` publico.

### `CitaInternaCreateRequestDTO`

```json
{
  "matricula": "5678CCC",
  "nombreCliente": "Maria Gomez",
  "telefonoCliente": "611222333",
  "puestoId": 2,
  "fechaInicio": "2026-10-15T10:00:00+02:00",
  "tipoServicio": "DIAGNOSIS",
  "motivo": "Cambio de embrague"
}
```

Permite `puestoId` opcional. Si se informa, el servicio valida pertenencia al taller y ausencia de solape antes de confirmar.

### `DisponibilidadDiaDTO`

```json
{
  "fecha": "2026-10-15",
  "horasDisponibles": ["08:00:00", "08:45:00", "16:00:00"]
}
```

### `CitaResponseDTO`

```json
{
  "id": 100,
  "tokenUuid": "${UUID}",
  "tallerId": 1,
  "vehiculoId": 5,
  "vehiculoMatricula": "1234BBB",
  "puestoId": 2,
  "puestoNombre": "Elevador 1",
  "fechaInicio": "2026-10-15T08:00:00+02:00",
  "fechaFin": "2026-10-15T08:45:00+02:00",
  "tipoServicio": "ESTANDAR",
  "motivo": "Revision periodica",
  "estado": "CONFIRMADA",
  "motivoRechazoOPropuesta": null,
  "origen": "WEB",
  "creadoEn": "2026-10-11T10:15:30Z"
}
```

### `OrdenTrabajoCreateRequestDTO`

```json
{
  "vehiculoId": 10,
  "citaId": 5,
  "kilometrajeEntrada": 120000,
  "diagnostico": "Ruido metalico en eje delantero al frenar",
  "costeBase": 150.00
}
```

| Campo | Reglas |
| --- | --- |
| `vehiculoId` | Obligatorio (`@NotNull`). Identificador del vehiculo en el taller. |
| `citaId` | Opcional. Nulo si el vehiculo entra por urgencia o mostrador sin reserva previa. |
| `kilometrajeEntrada` | Obligatorio (`@NotNull`), no negativo (`@Min(0)`). |
| `diagnostico` | Opcional, maximo 2000 caracteres (`@Size(max = 2000)`). |
| `costeBase` | Opcional, valor no negativo (`@DecimalMin("0.00")`). |

### `OrdenTrabajoEstadoUpdateRequestDTO`
```json
{
  "nuevoEstado": "EN_REPARACION",
  "diagnostico": "Desmontadas pastillas delanteras con desgaste critico"
}
```

| Campo | Reglas |
| --- | --- |
| `nuevoEstado` | Obligatorio (`@NotNull`). Valor del enum `EstadoOrdenTrabajo`. |
| `diagnostico` | Opcional, maximo 2000 caracteres (`@Size(max = 2000)`). |

### `OrdenTrabajoResponseDTO`
```json
{
  "id": 100,
  "tokenUuid": "${UUID}",
  "tallerId": 1,
  "vehiculoId": 10,
  "matricula": "1234ABC",
  "marca": "Seat",
  "modelo": "Ibiza",
  "citaId": 5,
  "fechaLlegada": "2026-10-18T10:00:00+02:00",
  "fechaEntrega": null,
  "estado": "EN_REPARACION",
  "estadoDescripcion": "Mecanicos interviniendo activamente en el box",
  "diagnostico": "Sustitucion de pastillas delanteras",
  "kilometrajeEntrada": 120000,
  "costeBase": 150.00,
  "creadoEn": "2026-10-18T10:00:00+02:00"
}
```

### AutorizacionCreateRequestDTO
```json
{
  "ordenTrabajoId": 50,
  "descripcion": "Discos de freno delanteros con desgaste critico",
  "costeExtra": 150.00
}

```

| Campo | Reglas |
| --- | --- |
| `ordenTrabajoId` | Obligatorio (`@NotNull`). Identificador de la orden de trabajo. |
| `descripcion` | Obligatorio (`@NotBlank`), maximo 255 caracteres (`@Size(max = 2000)`). |
| `costeExtra` | Obligatorio (`@NotNull`), no negativo (`(@DecimalMin("0.00"))`). |


### AutorizacionResolverRequestDTO
```json
{
  "aprobado": true,
  "motivoRechazo": null
}
```

| Campo | Reglas |
| --- | --- |
| `aprobado` | Obligatorio (`@NotNull`). Booleano que indica aceptacion o rechazo del sobrecoste. |
| `motivoRechazo` | Opcional, maximo 500 caracteres (`@Size(max = 500)`). |


### AutorizacionResponseDTO
```json
{
  "id": 100,
  "tokenUuid": "${UUID}",
  "tallerId": 1,
  "ordenTrabajoId": 50,
  "matriculaVehiculo": "1234BBB",
  "descripcion": "Discos de freno delanteros con desgaste critico",
  "costeExtra": 150.00,
  "estado": "PENDIENTE",
  "estadoDescripcion": "Esperando aprobacion del cliente",
  "fechaResolucion": null,
  "creadoEn": "2026-10-22T11:00:00+02:00"
}
```

### TallerPublicoResponseDTO
```json
{
  "id": 1,
  "nombreComercial": "Talleres Pérez Sanlúcar",
  "slug": "talleres-perez",
  "direccion": "Av. de la Constitución, 12",
  "ciudad": "Sanlúcar de Barrameda",
  "telefono": "+34956000000",
  "email": "contacto@talleresperez.es",
  "horario": "Lunes a Viernes de 08:30 a 19:30",
  "horaAperturaManana": "08:30:00",
  "horaCierreManana": "13:30:00",
  "horaAperturaTarde": "15:30:00",
  "horaCierreTarde": "19:30:00"
}

```

## Endpoints proyectados

| Metodo | Ruta | Seguridad | Request | Resultado esperado |
| --- | --- | --- | --- | --- |
| `POST` | `/api/v1/talleres/{tallerId}/presupuestos` | Taller propietario | Presupuesto | Cabecera economica. |
| `POST` | `/api/v1/talleres/{tallerId}/notificaciones` | Sistema/taller | Evento | Registro outbox. |

## Reglas de versionado de contratos

1. No cambiar nombres de campos publicados sin versionar.
2. Preferir añadir campos opcionales a romper contratos existentes.
3. Mantener errores con estructura uniforme.
4. Documentar codigos HTTP reales en tests de controller.
5. No devolver entidades JPA directamente.

