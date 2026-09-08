# Infraestructura Local y Configuración del Entorno

Documentación técnica del despliegue de servicios locales mediante contenedores y la parametrización del backend en Spring Boot.

---

## 1. Infraestructura Contenedorizada (Docker Compose)

Para evitar dependencias directas en el sistema operativo anfitrión y garantizar la paridad entre desarrollo y producción, los motores de persistencia y mensajería se ejecutan aislados mediante Docker Compose.

### Archivo de Orquestación (`docker-compose.yml`)
* **Ubicación:** Raíz del repositorio (`/docker-compose.yml`).
* **Servicios configurados:**
  * **`taller_postgres` (`postgres:16-alpine`):** Motor relacional principal. Expone el puerto `5432:5432`. Cuenta con volumen persistente nombrado `postgres_data` montado en `/var/lib/postgresql/data` y credenciales de acceso iniciales (`saas_admin`).
  * **`taller_redis` (`redis:7-alpine`):** Motor de estructuras de datos en memoria para tareas asíncronas y bloqueos distribuidos. Expone el puerto `6379:6379` con persistencia en `redis_data` montado en `/data`.
* **Políticas de servicio:**
  * Uso de imágenes basadas en **Alpine Linux** para reducir el consumo de recursos de memoria y disco.
  * Directiva `restart: unless-stopped` para tolerancia a reinicios accidentales del sistema.

### Procedimiento de Despliegue Local
```bash
# Inicialización de contenedores en segundo plano
docker compose up -d

# Inspección de estado y puertos activos
docker compose ps