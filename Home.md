# SaaS Talleres Backend

## Proposito de la wiki

Esta wiki documenta el estado tecnico real del backend de SaaS Talleres. Su objetivo no es describir una vision idealizada del producto, sino dejar trazable que esta implementado, que esta modelado parcialmente y que permanece pendiente. La documentacion combina especificacion de requisitos estilo IEEE 830 / ISO 29148, descripcion arquitectonica inspirada en arc42 y notas de calidad utiles para evolucionar el proyecto sin perder coherencia.

El repositorio contiene una API REST Java 21 / Spring Boot 4 para un SaaS B2B dirigido a talleres mecanicos. El producto se apoya en un modelo multi-tenant de base de datos compartida con columna discriminadora `taller_id`, autenticacion JWT para usuarios internos, contratos HTTP mediante DTOs inmutables y persistencia PostgreSQL versionada con Flyway.

## Sincronizacion documental

| Fecha | Rango Git inspeccionado | Resultado |
| --- | --- | --- |
| 2026-10-26 | `HEAD` | Módulo Catálogo Público de Talleres (RF-01) implementado: DTOs inmutables (`TallerPublicoResponseDTO`), `TallerMapper`, `TallerService`, repositorio ampliado (`findByActivoTrue`) y `TallerPublicoController` expuesto en `/api/v1/public/talleres`. |
| 2026-10-18 | `aba6a21..HEAD` | Modulo OrdenTrabajo implementado: DTOs inmutables, Mapper, OrdenTrabajoService, controladores publico/interno y 18 tests automatizados (8 unitarios de servicio y 10 MockMvc). |
| 2026-10-22 | `HEAD` | Modulo AutorizacionOperacion implementado: DTOs inmutables, Mapper, AutorizacionOperacionService, controladores publico/interno, sellado legal RN-07 (IP/User-Agent) y 20 tests automatizados (11 unitarios de servicio y 9 MockMvc). |
| 2026-12-13 | `HEAD` | Autenticacion endurecida con `AuthMapper`: soporte seguro de `tallerId` nulo cuando el usuario no tiene taller asignado (`SUPERADMIN`). |

## Resumen ejecutivo

SaaS Talleres resuelve un problema operativo recurrente en talleres: controlar vehiculos, puestos fisicos, citas, ordenes de trabajo y autorizaciones de clientes sin mezclar informacion entre talleres independientes. El backend esta disenado como nucleo API-First para que el panel web, futuras aplicaciones moviles y enlaces publicos de conductor consuman la misma fuente de verdad.

La implementacion actual ya establece las decisiones fundacionales: entidades JPA, migraciones Flyway, seguridad stateless, modulo de vehiculos, modulo de puestos, modulo de citas, modulo de ordenes de trabajo, modulo de autorizaciones de operacion y pruebas unitarias/web. La gestion operativa del taller dispone de recepcion fisica (check-in), transicion Kanban, control de odometro, consulta por token UUID para conductores, flujo de aprobacion remota de imprevistos con sellado legal (IP y User-Agent) y blindaje perimetral multi-tenant con `@PreAuthorize`. Presupuestos, lineas de presupuesto y notificaciones se mantienen como parte de la hoja de ruta y se documentan como proyectados, no como disponibles.

## Alcance real del proyecto

| Categoria | Estado | Evidencia en codigo |
| --- | --- | --- |
| Base tecnica | Implementado | `pom.xml`, `BackendApplication`, `application.yml`, Flyway, PostgreSQL, Spring Security, Spring Data JPA. |
| Autenticacion interna | Implementado | `AuthController`, `AuthService`, `AuthMapper`, `AuthResponseDTO`, `JwtService`, `SecurityConfig`; `application.yml` mapea `jwt.secret` y `jwt.expiration` desde variables de entorno (`tallerId` nulo soportado para `SUPERADMIN`). |
| Modelo comun | Implementado | `BaseEntity` con `id` y `creadoEn`; entidades `Taller`, `Usuario`, `Vehiculo`, `Puesto`, `Cita`, `OrdenTrabajo`, `AutorizacionOperacion`. |
| Talleres (Catálogo Público) | Implementado | `TallerPublicoResponseDTO`, `TallerMapper`, `TallerService`, `TallerRepository` (`findByActivoTrue`), y `TallerPublicoController` (`/api/v1/public/talleres`). |
| Vehiculos | Implementado | DTOs, mapper, repositorio, servicio, controller y pruebas. |
| Puestos | Implementado | DTOs, mapper, repositorio, servicio, controller y pruebas. |
| Citas | Implementado | Entidad, repositorio, DTOs, mapper, servicio, controladores publico/interno y pruebas. |
| Ordenes de trabajo | Implementado | Entidad, repositorio, DTOs, mapper, `OrdenTrabajoService`, `OrdenTrabajoPublicaController`, `OrdenTrabajoInternaController` y pruebas unitarias/MockMvc. |
| Autorizaciones | Implementado | DTOs inmutables, mapper, `AutorizacionOperacionService`, controladores publico/interno y pruebas unitarias/MockMvc. |
| Presupuestos | Proyectado | No hay entidad ni migracion actual. |
| Notificaciones | Proyectado | No hay entidad ni migracion actual. |

## Alcance del MVP

El MVP debe permitir que un taller autenticado opere recursos basicos sin romper aislamiento multi-tenant. El alcance minimo viable queda delimitado asi:

| Bloque | Debe incluir | Criterio de salida |
| --- | --- | --- |
| Seguridad | Login, JWT, RBAC y comprobacion de `tallerId`. | Toda ruta privada requiere token valido y no permite acceso cruzado entre talleres. |
| Flota | Alta idempotente, busqueda, listado y recuperacion limitada por matricula/telefono. | Un vehiculo no se duplica por matricula y solo se lista si esta vinculado al taller. |
| Puestos | Alta, listado, filtrado activo y cambio de estado operativo. | No se puede modificar un puesto de otro taller. |
| Agenda | Crear/confirmar citas con disponibilidad publica, asignacion de puestos y exclusion de solapes. | El servicio calcula slots por duracion/horario y valida ocupacion antes de confirmar. |
| Seguimiento | Orden de trabajo con token UUID. | Un conductor puede consultar estado sin cuenta permanente mediante `GET /api/v1/public/ordenes/{tokenUuid}`. |
| Autorizaciones | Aprobacion/rechazo de coste extra por UUID. | La decision queda trazada con fecha, IP y user-agent. |

## Hoja de ruta

| Fase | Objetivo | Resultado |
| --- | --- | --- |
| Fase 0 | Fundacion tecnica | Proyecto Spring Boot 4, Java 21, PostgreSQL, Flyway, Docker Compose y esquema inicial. |
| Fase 1 | Operativa basica y Catálogo | Auth, Vehiculo, Puesto y Catálogo Público de Talleres (RF-01) con endpoints de directorio y detalle por slug. |
| Fase 2 | Agenda robusta | Implementada: Citas con canal publico, canal interno, disponibilidad por franjas, asignacion de puestos, cancelaciones y pruebas. |
| Fase 3 | Taller en ejecucion | Implementada: Ordenes de trabajo, check-in, seguimiento por UUID, transicion Kanban, control de kilometraje e historial por vehiculo con pruebas unitarias y MockMvc. |
| Fase 4 | Decision economica | Modulo Autorizaciones de imprevistos implementado (canal publico por UUID, resolucion con auditoria legal y panel interno). Presupuestos completos proyectados. |
| Fase 5 | Comunicacion | Notificaciones, outbox transaccional y auditoria de entregas. |
| Fase 6 | Canales | Frontend Angular y extension móvil Flutter. |

## Indice maestro

1. [Requisitos y Reglas de Negocio](01-Requisitos-y-Reglas-de-Negocio)
2. [Arquitectura del Sistema y Decisiones](02-Arquitectura-del-Sistema-y-Decisiones)
3. [Modelo de Datos y Persistencia](03-Modelo-de-Datos-y-Persistencia)
4. [Diseno de API y Contratos](04-Diseno-de-API-y-Contratos)
5. [Modulos Implementados y Calidad](05-Modulos-Implementados-y-Calidad)

## Politica de documentacion

La wiki debe mantenerse alineada con el codigo. Cada nuevo endpoint, entidad, migracion o regla de negocio debe actualizar al menos una de estas paginas. Si una funcionalidad esta solo proyectada, debe marcarse explicitamente como proyectada. Si existe entidad o DDL pero no capa API, debe marcarse como parcial. No se deben documentar credenciales reales, hashes, passwords, firmas JWT ni secretos operativos.

| Variable | Uso documentado |
| --- | --- |
| `${SPRING_DATASOURCE_URL}` | URL JDBC de PostgreSQL. |
| `${SPRING_DATASOURCE_USERNAME}` | Usuario tecnico de base de datos. |
| `${SPRING_DATASOURCE_PASSWORD}` | Password tecnico de base de datos. |
| `${JWT_SECRET_KEY}` / `${JWT_SECRET}` | Secreto HMAC de JWT, segun la convencion que se unifique en codigo. |
| `${JWT_EXPIRATION_MS}` / `${JWT_EXPIRATION}` | Tiempo de expiracion del token. |