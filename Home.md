# SaaS Talleres — Backend Wiki

Bienvenido a la documentación técnica oficial del backend de **SaaS Talleres**, una plataforma SaaS B2B para la gestión operativa, agendamiento concurrente de citas por elevador y presupuestos digitales con firma remota para talleres mecánicos.

---

## 📌 Descripción General del Módulo

El repositorio `SaaS-Talleres-Backend` aloja la API REST stateless desacoplada del sistema, desarrollada en **Java 21 LTS** y **Spring Boot 3**, conectada a **PostgreSQL 16** con soporte multi-tenant y colas asíncronas en **Redis**.

---

## 📚 Índice de Documentación

* **[01. Arquitectura e Inicialización](01.-Arquitectura-e-Inicialización):** Filosofía de diseño, justificación del stack, estructura base y primer commit.
* **02. Infraestructura y Docker (Próximamente):** Configuración de contenedores locales para base de datos y caché.
* **03. Esquema Relacional y Flyway (Próximamente):** Tablas maestras, aislamiento multi-tenant y restricciones de concurrencia (`btree_gist`).
* **04. Seguridad y Autenticación (Próximamente):** Implementación de JWT, roles RBAC y filtros de seguridad.