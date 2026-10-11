# 03. Modelo de Datos y Persistencia

## Vision general

El modelo de datos combina entidades maestras (`talleres`, `usuarios`, `puestos`, `vehiculos`) con entidades transaccionales (`citas`, `ordenes_trabajo`, `autorizaciones_operacion`). La estrategia multi-tenant usa `taller_id` en tablas operativas y una relacion N:M entre talleres y vehiculos para permitir que el mismo vehiculo sea atendido por distintos talleres sin duplicar su ficha global.

## Diagrama entidad-relacion

```mermaid
erDiagram
    TALLERES ||--o{ USUARIOS : contiene
    TALLERES ||--o{ PUESTOS : dispone
    TALLERES ||--o{ TALLERES_VEHICULOS : historico
    VEHICULOS ||--o{ TALLERES_VEHICULOS : vinculo
    TALLERES ||--o{ CITAS : agenda
    VEHICULOS ||--o{ CITAS : solicita
    PUESTOS ||--o{ CITAS : reserva
    TALLERES ||--o{ ORDENES_TRABAJO : gestiona
    VEHICULOS ||--o{ ORDENES_TRABAJO : repara
    CITAS ||--o| ORDENES_TRABAJO : origina
    ORDENES_TRABAJO ||--o{ AUTORIZACIONES_OPERACION : solicita
```

## Convenciones persistentes

| Convencion | Aplicacion |
| --- | --- |
| PK tecnica | `BIGINT GENERATED ALWAYS AS IDENTITY` en SQL, `Long id` en Java. |
| Auditoria base | `creado_en TIMESTAMPTZ` y `OffsetDateTime creadoEn`. |
| Tiempo | Usar `TIMESTAMPTZ` para datos temporales transaccionales. |
| Dinero | `NUMERIC(10, 2)` en DB y `BigDecimal` en Java. |
| Estados | Enums Java persistidos como `EnumType.STRING` y checks SQL. |
| Texto libre | `TEXT` para diagnosticos, motivos y user-agent. |
| Tokens publicos | `UUID NOT NULL UNIQUE`. |

## Diccionario de tablas

### `talleres`

| Columna | Tipo | Restricciones | Uso |
| --- | --- | --- | --- |
| `id` | `BIGINT` | PK identity | Tenant raiz. |
| `nombre_comercial` | `VARCHAR(150)` | `NOT NULL` | Nombre visible del taller. |
| `cif` | `VARCHAR(20)` | `NOT NULL UNIQUE` | Identificador fiscal. |
| `slug` | `VARCHAR(100)` | `NOT NULL UNIQUE` | Identificador legible para URLs futuras. |
| `telefono` | `VARCHAR(20)` | `NOT NULL` | Contacto. |
| `email` | `VARCHAR(150)` | `NOT NULL` | Contacto. |
| `direccion` | `TEXT` | `NOT NULL` | Direccion postal. |
| `ciudad` | `VARCHAR(100)` | `NOT NULL DEFAULT` | Ciudad operacional. |
| `horario` | `TEXT` | Nullable | Horario descriptivo. |
| `hora_apertura_manana` | `TIME` | `NOT NULL DEFAULT '08:30:00'` | Inicio de turno de manana para disponibilidad. |
| `hora_cierre_manana` | `TIME` | `NOT NULL DEFAULT '13:30:00'` | Fin de turno de manana. |
| `hora_apertura_tarde` | `TIME` | `NOT NULL DEFAULT '15:30:00'` | Inicio de turno de tarde. |
| `hora_cierre_tarde` | `TIME` | `NOT NULL DEFAULT '19:30:00'` | Fin de turno de tarde. |
| `activo` | `BOOLEAN` | `NOT NULL DEFAULT TRUE` | Habilitacion del tenant. |
| `creado_en` | `TIMESTAMPTZ` | `NOT NULL DEFAULT CURRENT_TIMESTAMP` | Auditoria. |

Constraints V2: `chk_taller_horario_manana`, `chk_taller_horario_tarde` y `chk_taller_intermedio` garantizan que los cierres sean posteriores a las aperturas y que el turno de tarde no comience antes del cierre de manana.

### `usuarios`

| Columna | Tipo | Restricciones | Uso |
| --- | --- | --- | --- |
| `id` | `BIGINT` | PK identity | Identidad interna. |
| `taller_id` | `BIGINT` | FK `talleres(id)` nullable | Taller asociado; nullable permite superadmin. |
| `email` | `VARCHAR(150)` | `NOT NULL UNIQUE` | Login. |
| `password_hash` | `VARCHAR(255)` | `NOT NULL` | Hash BCrypt, nunca password plano. |
| `nombre` | `VARCHAR(100)` | `NOT NULL` | Nombre funcional. |
| `rol` | `VARCHAR(30)` | `NOT NULL` | Rol RBAC. |
| `activo` | `BOOLEAN` | `NOT NULL DEFAULT TRUE` | Bloqueo logico. |
| `creado_en` | `TIMESTAMPTZ` | `NOT NULL` | Auditoria. |

### `puestos`

| Columna | Tipo | Restricciones | Uso |
| --- | --- | --- | --- |
| `id` | `BIGINT` | PK identity | Recurso fisico. |
| `taller_id` | `BIGINT` | FK `talleres(id)`, `NOT NULL` | Tenant propietario. |
| `nombre` | `VARCHAR(50)` | `NOT NULL` | Nombre operativo del box/elevador. |
| `activo` | `BOOLEAN` | `NOT NULL DEFAULT TRUE` | Disponible para agenda. |
| `creado_en` | `TIMESTAMPTZ` | `NOT NULL` | Auditoria. |

Recomendacion pendiente: reforzar en DB la unicidad `(taller_id, nombre)`, hoy validada en `PuestoService`.

### `vehiculos`

| Columna | Tipo | Restricciones | Uso |
| --- | --- | --- | --- |
| `id` | `BIGINT` | PK identity | Ficha global. |
| `matricula` | `VARCHAR(20)` | `NOT NULL UNIQUE` | Clave natural global. |
| `marca` | `VARCHAR(50)` | Nullable | Dato tecnico. |
| `modelo` | `VARCHAR(50)` | Nullable | Dato tecnico. |
| `color` | `VARCHAR(30)` | Nullable | Dato visual. |
| `nombre_contacto` | `VARCHAR(100)` | `NOT NULL` | Conductor/contacto habitual. |
| `telefono_contacto` | `VARCHAR(20)` | `NOT NULL` | Recuperacion y contacto. |
| `email_contacto` | `VARCHAR(150)` | Nullable | Contacto opcional. |
| `creado_en` | `TIMESTAMPTZ` | `NOT NULL` | Auditoria. |

### `talleres_vehiculos`

| Columna | Tipo | Restricciones | Uso |
| --- | --- | --- | --- |
| `id` | `BIGINT` | PK identity | Asociacion. |
| `taller_id` | `BIGINT` | FK, `NOT NULL` | Taller. |
| `vehiculo_id` | `BIGINT` | FK, `NOT NULL` | Vehiculo. |
| `primera_visita` | `TIMESTAMPTZ` | `NOT NULL` | Trazabilidad historica. |
| `ultima_visita` | `TIMESTAMPTZ` | `NOT NULL` | Trazabilidad operativa. |
| `creado_en` | `TIMESTAMPTZ` | `NOT NULL` | Auditoria. |

Constraint: `UNIQUE (taller_id, vehiculo_id)`.

### `citas`

| Columna | Tipo | Restricciones | Uso |
| --- | --- | --- | --- |
| `id` | `BIGINT` | PK identity | Cita. |
| `token_uuid` | `UUID` | `NOT NULL UNIQUE` | Acceso publico opaco. |
| `taller_id` | `BIGINT` | FK, `NOT NULL` | Tenant. |
| `puesto_id` | `BIGINT` | FK nullable | Recurso reservado. |
| `vehiculo_id` | `BIGINT` | FK, `NOT NULL` | Vehiculo citado. |
| `fecha_inicio` | `TIMESTAMPTZ` | `NOT NULL` | Inicio. |
| `fecha_fin` | `TIMESTAMPTZ` | `NOT NULL`, check `> fecha_inicio` | Fin. |
| `tipo_servicio` | `VARCHAR(30)` | Check enum | `ESTANDAR`, `DIAGNOSIS`. |
| `motivo` | `TEXT` | `NOT NULL` | Motivo de la cita. |
| `estado` | `VARCHAR(30)` | Check enum | Ciclo de confirmacion. |
| `motivo_rechazo_o_propuesta` | `TEXT` | Nullable | Justificacion. |
| `origen` | `VARCHAR(20)` | Check enum | `WEB`, `MANUAL`. |
| `creado_en` | `TIMESTAMPTZ` | `NOT NULL` | Auditoria. |

Constraint critica: exclusion GiST anti-solape para citas confirmadas con `puesto_id`.

### `ordenes_trabajo`

Contiene el ciclo de reparacion posterior a recepcion: UUID, taller, vehiculo, cita opcional, llegada/entrega, estado, diagnostico, kilometraje y coste base. El estado se restringe a `RECEPCIONADO`, `ESPERANDO_PIEZA`, `PIEZA_RECIBIDA`, `EN_REPARACION`, `LISTO_PARA_ENTREGA`, `ENTREGADO`.

### `autorizaciones_operacion`

Registra micro-autorizaciones de coste extra. Persiste UUID, taller, orden, descripcion, coste, estado (`PENDIENTE`, `AUTORIZADO`, `RECHAZADO`), fecha de resolucion, IP y user-agent. Es la base de trazabilidad para consentimiento digital.

## Indices actuales

| Indice | Finalidad |
| --- | --- |
| `idx_usuarios_taller` | Busqueda de usuarios por tenant. |
| `idx_puestos_taller` | Listados de infraestructura por taller. |
| `idx_citas_taller`, `idx_citas_vehiculo`, `idx_citas_puesto`, `idx_citas_token` | Agenda, trazabilidad y acceso por UUID. |
| `idx_ordenes_taller`, `idx_ordenes_vehiculo`, `idx_ordenes_cita`, `idx_ordenes_token` | Seguimiento de ordenes. |
| `idx_autorizaciones_taller`, `idx_autorizaciones_orden`, `idx_autorizaciones_token` | Resolucion y consulta de autorizaciones. |

## Persistencia JPA

Las entidades usan Lombok para getters/setters/builders y JPA para mapeo. `BaseEntity` evita repetir `id` y `creadoEn`. Las relaciones se modelan con `@ManyToOne`, `@OneToOne` y fetch lazy cuando corresponde. Los enums se persisten como string para legibilidad y menor acoplamiento a ordinales.

## Estrategia Flyway

`spring.jpa.hibernate.ddl-auto=validate` implica que Hibernate no crea ni migra tablas. Todo cambio estructural debe entrar como migracion Flyway. Migraciones actuales:

| Migracion | Proposito |
| --- | --- |
| `V1__init_schema.sql` | Esquema relacional inicial con tenants, usuarios, puestos, vehiculos, citas, ordenes y autorizaciones. |
| `V2__agregar_horarios_operativos_taller.sql` | Horarios estructurados manana/tarde por taller para calculo de disponibilidad de citas. |

Reglas de evolucion:

1. Crear `V{n}__descripcion.sql`.
2. Mantener idempotencia solo donde sea seguro (`CREATE EXTENSION IF NOT EXISTS`).
3. No depender de datos locales.
4. Incluir migraciones de datos cuando una columna cambie de significado.
5. Probar arranque desde base vacia y validacion JPA.

## Tablas proyectadas

| Tabla | Motivo | Dependencias |
| --- | --- | --- |
| `presupuestos` | Cabecera economica vinculada a orden. | `ordenes_trabajo`, usuarios internos. |
| `lineas_presupuesto` | Detalle de piezas, mano de obra e impuestos. | `presupuestos`. |
| `notificaciones` | Outbox de comunicaciones al conductor. | Vehiculo, orden, autorizacion o cita. |

