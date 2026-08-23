# Arquitectura Backend e Inicialización del Sistema

Documentación técnica oficial del módulo `saas-talleres-backend` para la Wiki del repositorio y el seguimiento del desarrollo de ingeniería.

## 1. Fundamentos y Filosofía de Arquitectura

El backend del proyecto **SaaS Talleres** está concebido como una **API REST Stateless desacoplada**, diseñada bajo estándares empresariales para centralizar toda la lógica del dominio de automoción, garantizar la persistencia relacional y blindar la seguridad del sistema.

### Pilares de Diseño del Sistema

* **Aislamiento Multi-Tenant Estricto:** La plataforma utiliza un modelo de base de datos relacional compartida con columna discriminadora (`taller_id`). Toda consulta SQL y operación de escritura queda restringida al contexto del taller autenticado, impidiendo que cualquier usuario acceda a registros ajenos.

* **Control de Concurrencia Transaccional:** El sistema gestiona la asignación de recursos físicos (elevadores y mecánicos) evitando el doble agendamiento simultáneo de citas.

* **Autenticación Stateless y Acceso por Roles (RBAC):** La seguridad perimetral valida permisos mediante tokens criptográficos JWT, distinguiendo perfiles de acceso (`ADMIN_TALLER`, `MECANICO`).

* **Soporte Multi-Cliente:** Al exponer una interfaz REST estándar sobre HTTP/JSON, la API suministra datos al panel web en Next.js y queda lista para ser consumida directamente por una futura aplicación móvil nativa en Flutter sin requerir adaptaciones en el servidor.

## 2. Tecnologías Nucleares del Backend y Justificación Técnica

* **Java 21 (LTS):** Lenguaje base que aporta tipado estricto, robustez en operaciones concurrentes y acceso a las optimizaciones de rendimiento de la máquina virtual (JVM).

* **Spring Boot 3:** Framework sobre el que se articulan los controladores REST, la inyección de dependencias y el ciclo de vida de los componentes del servidor.

* **Spring Data JPA & Hibernate:** Capa de abstracción de datos que simplifica las consultas relacionales y permite la aplicación automática de filtros de aislamiento por `taller_id`.

* **PostgreSQL 16:** Motor de base de datos relacional transaccional (ACID). Proporciona soporte para extensiones espaciotemporales (`btree_gist` / `EXCLUDE USING gist`) para impedir colisiones horarias en elevadores directamente a nivel de motor SQL.

* **Flyway Migration:** Sistema de control de versiones del esquema DDL, permitiendo migraciones de base de datos automatizadas, trazables e idénticas en todos los entornos.

* **Spring Security:** Módulo encargado del filtrado perimetral de peticiones HTTP, extracción de identidad en tokens JWT y evaluación de permisos en capa de servicios (`@PreAuthorize`).

* **Redis:** Almacén clave-valor en memoria utilizado para bloqueos distribuidos transitorios y encolado asíncrono de mensajes (alertas de WhatsApp, SMS y recordatorios de ITV).

* **Jakarta Bean Validation:** Validación declarativa en capa DTO (`@NotNull`, `@NotBlank`, `@Size`) para verificar la integridad de las entradas antes de ejecutar lógica de negocio.

* **Project Lombok:** Librería para la reducción de código repetitivo (*boilerplate*), generando constructores, getters y setters en tiempo de compilación.

## 3. Registro de Acciones e Inicialización Ejecutadas

### A. Repositorio Remoto y Espacio Local

Se creó el repositorio privado `SaaS-Talleres-Backend` en GitHub y se procedió a su clonación local dentro del directorio general de trabajo:

```bash
git clone https://github.com/VictorVidal72/SaaS-Talleres-Backend.git
cd SaaS-Talleres-Backend
```

### B. Generación del Esqueleto con Spring Initializr

Se configuró y generó la estructura base con Maven como gestor de dependencias bajo los siguientes parámetros técnicos:

* **Group:** `com.saastalleres`

* **Artifact:** `backend`

* **Name:** `saas-talleres-backend`

* **Package Name:** `com.saastalleres.backend`

* **Packaging:** `Jar`

* **Java Version:** `21`

* **Dependencias Nucleares Vinculadas:** `Spring Web`, `Spring Data JPA`, `PostgreSQL Driver`, `Flyway Migration`, `Spring Security`, `Validation` y `Lombok`.
