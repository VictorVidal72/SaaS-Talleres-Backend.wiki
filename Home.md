# SaaS Talleres — Backend Wiki

Bienvenido a la documentación técnica oficial del backend de **SaaS Talleres**, una plataforma SaaS B2B para la gestión operativa, agendamiento concurrente de citas por elevador y presupuestos digitales con firma remota para talleres mecánicos.

---

## 📌 Descripción General del Módulo

El repositorio `SaaS-Talleres-Backend` aloja la API REST stateless desacoplada del sistema, desarrollada en **Java 21 LTS** y **Spring Boot 4**, conectada a **PostgreSQL 16** con soporte multi-tenant y tareas asíncronas en **Redis**.

---

## 📚 Índice de Documentación

* **[[01. Análisis de Requisitos Funcionales y Reglas de Negocio — MVP]]:** Catálogo de requisitos de la fase de análisis (RF-01 a RF-10), actores del sistema (`ROLE_TALLER` y Conductor) y delimitación local para Sanlúcar de Barrameda.
* **[[02. Arquitectura e Inicialización]]:** Filosofía de diseño API-First, justificación técnica del stack, estructura de paquetes y consolidación del commit base.
* **[[03. Infraestructura Local y Configuración Base]]:** Orquestación de contenedores Docker (`taller_postgres` y `taller_redis`), volúmenes persistentes y propiedades en `application.yml`.
* **[[04. Modelo Conceptual y Esquema Relacional]] (Próximamente):** Diagrama Entidad-Relación (E/R), diseño de tablas maestras y primera migración DDL de Flyway (`V1__init_schema.sql`).