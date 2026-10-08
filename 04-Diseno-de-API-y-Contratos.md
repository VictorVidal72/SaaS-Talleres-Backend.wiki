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

## Endpoints implementados

| Metodo | Ruta | Seguridad | Request | Response | Notas |
| --- | --- | --- | --- | --- | --- |
| `POST` | `/api/v1/auth/login` | Publico | `LoginRequestDTO` | `AuthResponseDTO` | Emite JWT Bearer. |
| `POST` | `/api/v1/talleres/{tallerId}/vehiculos` | `ROLE_TALLER`/`ROLE_SUPERADMIN` y tenant | `VehiculoCreateRequestDTO` | `201` + `VehiculoResponseDTO` | Alta idempotente. |
| `GET` | `/api/v1/talleres/{tallerId}/vehiculos` | `ROLE_TALLER`/`ROLE_SUPERADMIN` y tenant | - | Lista de vehiculos | Flota vinculada al taller. |
| `GET` | `/api/v1/talleres/{tallerId}/vehiculos/buscar` | `ROLE_TALLER`/`ROLE_SUPERADMIN` y tenant | Query `matricula` | Vehiculo o `404` | Busqueda restringida por asociacion. |
| `GET` | `/api/v1/talleres/{tallerId}/vehiculos/recuperar` | Publico | Query `matricula`, `telefono` | Vehiculo o `404` | Recuperacion limitada para conductor. |
| `POST` | `/api/v1/talleres/{tallerId}/puestos` | `ROLE_SUPERADMIN` o taller propietario | `PuestoCreateRequestDTO` | `201` + `Location` + `PuestoResponseDTO` | Crea activo por defecto. |
| `GET` | `/api/v1/talleres/{tallerId}/puestos` | `ROLE_SUPERADMIN` o taller propietario | - | Lista completa | Incluye activos e inactivos. |
| `GET` | `/api/v1/talleres/{tallerId}/puestos/activos` | `ROLE_SUPERADMIN` o taller propietario | - | Lista activa | Para agenda/disponibilidad. |
| `PATCH` | `/api/v1/talleres/{tallerId}/puestos/{puestoId}/estado` | `ROLE_SUPERADMIN` o taller propietario | Query `activo` | `PuestoResponseDTO` | Mutacion protegida por `findByIdAndTallerId`. |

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

## Endpoints proyectados

| Metodo | Ruta | Seguridad | Request | Resultado esperado |
| --- | --- | --- | --- | --- |
| `POST` | `/api/v1/talleres/{tallerId}/citas` | Publico controlado o taller | Crear cita | `201`, token UUID y estado `PENDIENTE_CONFIRMACION`. |
| `PATCH` | `/api/v1/talleres/{tallerId}/citas/{citaId}/confirmacion` | Taller propietario | Confirmar/rechazar/proponer | Cambia estado y respeta anti-solape. |
| `POST` | `/api/v1/talleres/{tallerId}/ordenes-trabajo` | Taller propietario | Crear orden | Orden recepcionada con UUID. |
| `GET` | `/api/v1/public/ordenes/{tokenUuid}` | Publico por UUID | - | Seguimiento limitado. |
| `POST` | `/api/v1/public/autorizaciones/{tokenUuid}/resolver` | Publico por UUID | Decision conductor | Autorizacion o rechazo trazado. |
| `POST` | `/api/v1/talleres/{tallerId}/presupuestos` | Taller propietario | Presupuesto | Cabecera economica. |
| `POST` | `/api/v1/talleres/{tallerId}/notificaciones` | Sistema/taller | Evento | Registro outbox. |

## Reglas de versionado de contratos

1. No cambiar nombres de campos publicados sin versionar.
2. Preferir anadir campos opcionales a romper contratos existentes.
3. Mantener errores con estructura uniforme.
4. Documentar codigos HTTP reales en tests de controller.
5. No devolver entidades JPA directamente.

