# 02. Arquitectura del Sistema y Decisiones

## Introduccion arc42

El backend se organiza como una API REST stateless, multi-tenant y transaccional. Su arquitectura prioriza integridad de datos, separacion de capas y contratos estables. Este documento describe el contexto, los bloques de construccion, decisiones ADR, seguridad, concurrencia y despliegue local.

## Contexto del sistema

```mermaid
flowchart LR
    Taller[Usuario interno de taller] -->|JWT| API[SaaS Talleres Backend]
    Superadmin[Superadmin] -->|JWT| API
    Conductor[Conductor] -->|UUID / datos minimos| API
    API --> DB[(PostgreSQL)]
    API --> Flyway[Flyway migrations]
    Web[Frontend Next.js proyectado] --> API
    Mobile[Flutter proyectado] --> API
```

El backend es la autoridad de reglas de negocio y persistencia. Los clientes no deben decidir disponibilidad de agenda, pertenencia multi-tenant ni autorizacion de recursos. Esas decisiones pertenecen al backend y, cuando son invariantes criticas, a PostgreSQL.

## Vista de contenedores

| Contenedor | Estado | Responsabilidad |
| --- | --- | --- |
| API Spring Boot | Implementado | Expone REST, valida DTOs, aplica seguridad, ejecuta servicios y persiste entidades. |
| PostgreSQL 16 | Implementado | Guarda datos maestros y transaccionales, constraints, indices y exclusion GiST. |
| Flyway | Implementado | Versiona el esquema y garantiza reproducibilidad. |
| Frontend Web Next.js | Proyectado | Panel operativo de taller y vistas publicas. |
| App Flutter | Proyectado | Extension movil para taller/conductor. |

## Vista de componentes backend

| Capa | Paquete | Responsabilidad | Regla de dependencia |
| --- | --- | --- | --- |
| Controller | `controller` | Adaptador HTTP, status codes, `@PreAuthorize`, validacion de entrada. | No debe contener reglas persistentes complejas. |
| DTO | `dto.*` | Contratos inmutables de entrada/salida y mappers. | No debe exponer entidades JPA al exterior. |
| Service | `service` | Casos de uso, transacciones, pertenencia multi-tenant, orquestacion de repositorios. | Es la capa principal de negocio. |
| Repository | `repository` | Acceso a datos con Spring Data JPA. | Debe expresar consultas por `taller_id` cuando aplique. |
| Domain | `domain.entity`, `domain.enums` | Entidades persistentes y estados. | No debe depender de controllers ni DTOs. |
| Security | `security` | JWT, filtros, detalles de usuario y config de autorizacion. | Debe centralizar autenticacion/autorizacion transversal. |
| Exception | `exception` | Traduccion uniforme de excepciones. | Actualmente parcial. |

## Principios arquitectonicos

1. API-First: el backend define contratos independientes del cliente.
2. Multi-tenant discriminado: cada recurso operativo pertenece a un `taller_id`.
3. Fail-fast perimetral: payloads invalidos se rechazan con Jakarta Validation antes de negocio.
4. Inmutabilidad de contratos: Java Records para requests/responses.
5. Mappers desacoplados: transformacion explicita entre HTTP y JPA.
6. Integridad en profundidad: reglas criticas en servicio y base de datos.
7. Stateless por defecto: JWT en lugar de sesiones de servidor.

## Modelo multi-tenant

La decision actual es usar una base de datos compartida con discriminador `taller_id`. Es adecuada para el MVP porque simplifica despliegue, migraciones y operacion. El aislamiento se aplica en varias capas:

| Capa | Mecanismo |
| --- | --- |
| DDL | Foreign keys a `talleres(id)` e indices por `taller_id`. |
| Repositorio | Metodos como `findByTallerId`, `findByIdAndTallerId`, `existsByTallerIdAndNombre`. |
| Servicio | Comprobacion de existencia y pertenencia antes de mutar recursos. |
| Seguridad | JWT con claim `tallerId`; SpEL compara path variable y principal. |
| API | Rutas jerarquicas `/api/v1/talleres/{tallerId}/...`. |

Riesgo: cualquier nuevo endpoint que use `findById` directo sobre una entidad multi-tenant puede abrir acceso cruzado. La norma es que las queries de mutacion y lectura privada incluyan `taller_id`.

## Runtime principal

```mermaid
sequenceDiagram
    participant C as Cliente taller
    participant F as JwtAuthenticationFilter
    participant Ctrl as Controller
    participant S as Service
    participant R as Repository
    participant DB as PostgreSQL

    C->>F: Request con Bearer JWT
    F->>F: Valida firma y carga principal
    F->>Ctrl: Continua si autenticado
    Ctrl->>Ctrl: Jakarta Validation + @PreAuthorize
    Ctrl->>S: Caso de uso con tallerId
    S->>R: Query filtrada por tenant
    R->>DB: SQL transaccional
    DB-->>R: Resultado / constraint violation
    R-->>S: Entidad
    S-->>Ctrl: DTO inmutable
    Ctrl-->>C: HTTP response
```

## Control de concurrencia espaciotemporal

La disponibilidad de un puesto no puede resolverse solo con "leer y luego insertar", porque dos transacciones concurrentes podrian leer el mismo hueco. Por eso RF-07/RN-02 deben imponerse en PostgreSQL.

```sql
CREATE EXTENSION IF NOT EXISTS btree_gist;

ALTER TABLE citas
ADD CONSTRAINT uq_no_solapamiento_puesto_taller
EXCLUDE USING gist (
    taller_id WITH =,
    puesto_id WITH =,
    tstzrange(fecha_inicio, fecha_fin) WITH &&
)
WHERE (estado = 'CONFIRMADA' AND puesto_id IS NOT NULL);
```

Estado actual: `V1__init_schema.sql` habilita `btree_gist` y define exclusion sobre `puesto_id` + `tstzrange`. Para consistencia documental y defensa multi-tenant explicita, se recomienda evolucionar la constraint incluyendo `taller_id`.

## Seguridad

| Area | Implementacion | Riesgo/Brecha |
| --- | --- | --- |
| Autenticacion | `AuthController` + `AuthService` + `AuthenticationManager`. | Depende de configuracion correcta de JWT. |
| Firma JWT | JJWT HMAC-SHA256. | `application.yml` expone `jwt.secret`/`jwt.expiration` y `application.security.jwt.*` desde variables de entorno. |
| Passwords | BCrypt `PasswordEncoder`. | No documentar hashes ni credenciales. |
| Sesiones | `SessionCreationPolicy.STATELESS`. | Correcto para API. |
| Metodo | `@EnableMethodSecurity` + `@PreAuthorize`. | Debe mantenerse en nuevos controllers. |
| Rutas publicas | `/api/v1/auth/**` y `/api/v1/public/**`. | Citas publicas y seguimiento de ordenes por token UUID se alinean con esta convencion. |

## ADRs

| ADR | Decision | Contexto | Consecuencia |
| --- | --- | --- | --- |
| ADR-001 | Java 21 LTS | Se requiere baseline moderno y estable. | Uso de Records en DTOs y runtime actual. |
| ADR-002 | Spring Boot 4 | El proyecto necesita MVC, Security, JPA, Validation y testing integrados. | Menor coste de infraestructura, fuerte acoplamiento al ecosistema Spring. |
| ADR-003 | PostgreSQL 16 | Reglas ACID, UUIDs, `TIMESTAMPTZ`, checks e indices GiST. | Permite invariantes que otros motores no resuelven con la misma expresividad. |
| ADR-004 | Flyway | El esquema no debe depender de `ddl-auto=create/update`. | Migraciones versionadas; Hibernate solo valida. |
| ADR-005 | Base compartida multi-tenant | MVP con menor complejidad operativa. | Requiere disciplina estricta con `taller_id`. |
| ADR-006 | JWT stateless | API consumible por web/movil sin sesiones de servidor. | La revocacion requiere estrategia adicional si se necesita logout fuerte. |
| ADR-007 | DTOs Records + Mappers | Contratos inmutables y JPA no expuesto. | Mas clases, pero menor acoplamiento. |
| ADR-008 | MockMvc standalone en tests web | Tests rapidos de controller. | No sustituye tests de seguridad integrados con contexto Spring. |
| ADR-009 | Separacion de canales de Citas | El conductor no debe tener cuenta ni JWT; el taller si opera en panel privado. | `CitaPublicaController` queda bajo `/api/v1/public` y opera por UUID/datos minimos; `CitaInternaController` queda bajo `/api/v1/talleres/{tallerId}/citas` con JWT y SpEL. |
| ADR-010 | Algoritmo de disponibilidad por proyeccion de slots | La disponibilidad publica debe reflejar duracion real del servicio y horario del taller. | `CitaService` proyecta franjas manana/tarde, usa `TipoServicio.getDuracionMinutos()` y excluye slots donde las citas confirmadas ocupan la capacidad total de puestos. |
| ADR-011 | Excepciones de negocio desacopladas | Los servicios no deben depender de `ResponseEntity` ni codigos HTTP. | `BusinessRuleException` y `ResourceNotFoundException` se traducen en `GlobalExceptionHandler` a 409 y 404. |
| ADR-012 | Desacoplamiento de Canales y Modelo Kanban en Ordenes de Trabajo | La recepcion fisica (check-in) y la transicion en el tablero son operativas de taller con JWT; el conductor solo requiere visibilidad de avance sin credenciales. | `OrdenTrabajoInternaController` bajo `/api/v1/talleres/{tallerId}/ordenes` con `@PreAuthorize` y transicion automatica de citas a `FINALIZADA`. Canal publico de solo lectura `GET /api/v1/public/ordenes/{tokenUuid}`. Inmutabilidad de ordenes al alcanzar `ENTREGADO`. |

## Despliegue local y configuracion

La aplicacion espera PostgreSQL y variables de entorno para datasource y JWT. La documentacion no debe fijar credenciales. La configuracion operativa debe resolverse con `.env` local, variables de entorno del entorno de despliegue o secretos del proveedor.

| Propiedad | Fuente esperada |
| --- | --- |
| `spring.datasource.url` | `${SPRING_DATASOURCE_URL}` |
| `spring.datasource.username` | `${SPRING_DATASOURCE_USERNAME}` |
| `spring.datasource.password` | `${SPRING_DATASOURCE_PASSWORD}` |
| JWT secret | `${JWT_SECRET_KEY}` o `${JWT_SECRET}` tras unificacion |
| JWT expiration | `${JWT_EXPIRATION_MS}` o `${JWT_EXPIRATION}` tras unificacion |

