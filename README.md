# Queen Arts — Product Service

**Nombre del proyecto**: `qn-rts-msa-product-service`  
**Puerto**: `:3001`  
**Responsabilidad**: Catálogo de productos, búsqueda full-text, gestión de variantes y disponibilidad.

---

## 🎯 Responsabilidades

- CRUD completo de productos (QAProduct)
- Búsqueda full-text con Elasticsearch
- Gestión de variantes y atributos
- Validación de stock (integración con inventory-service)
- Cálculo de disponibilidad en tiempo real
- Auditoría de cambios de precio y stock

---

## 🏗️ Arquitectura

```
src/main/java/com/queenarts/productservice/
├── domain/                 # Entidades, value objects, reglas de negocio
│   ├── entity/
│   ├── valueobject/
│   └── repository/
├── application/            # Casos de uso, DTOs, servicios de aplicación
│   ├── dto/
│   ├── mapper/
│   ├── service/
│   └── event/
├── infrastructure/         # Implementaciones técnicas
│   ├── config/
│   ├── persistence/
│   ├── messaging/
│   ├── cache/
│   └── client/
└── interfaces/             # Controllers, handlers, middleware
    ├── rest/
    └── event/
```

---

## 🚀 Cómo ejecutar

### Desarrollo local

```bash
# Compilar
./gradlew build

# Ejecutar tests
./gradlew test

# Ejecutar con coverage
./gradlew jacocoTestReport

# Iniciar aplicación
./gradlew bootRun

# O usando el JAR
java -jar build/libs/*.jar
```

### Docker

```bash
# Construir imagen
./gradlew bootBuildImage

# O manualmente
docker build -t queenarts/product-service .
```

---

## 🔧 Variables de Entorno

| Variable | Descripción | Requerido | Default |
|----------|-------------|-----------|---------|
| `PORT` | Puerto del servicio | No | 3001 |
| `DB_URL` | JDBC URL de PostgreSQL | Sí | jdbc:postgresql://localhost:5433/queenarts_products |
| `DB_USER` | Usuario de PostgreSQL | Sí | queenarts |
| `DB_PASSWORD` | Contraseña de PostgreSQL | Sí | - |
| `REDIS_HOST` | Host de Redis | No | localhost |
| `REDIS_PORT` | Puerto de Redis | No | 6379 |
| `ELASTICSEARCH_URL` | URL de Elasticsearch | No | http://localhost:9200 |
| `RABBITMQ_HOST` | Host de RabbitMQ | No | localhost |
| `RABBITMQ_PORT` | Puerto de RabbitMQ | No | 5672 |
| `RABBITMQ_USER` | Usuario de RabbitMQ | Sí | queenarts |
| `RABBITMQ_PASSWORD` | Contraseña de RabbitMQ | Sí | - |
| `JWT_SECRET` | Secret para validación JWT | Sí | - |
| `INVENTORY_SERVICE_URL` | URL de inventory-service | No | http://localhost:3004 |

---

## 📡 Endpoints API

### Productos

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| GET | `/v1/products` | Listado con filtros |
| GET | `/v1/products/featured` | Productos destacados |
| GET | `/v1/products/new` | Novedades (30 días) |
| GET | `/v1/products/bestsellers` | Bestsellers |
| GET | `/v1/products/{slug}` | Detalle por slug |
| GET | `/v1/products/{slug}/related` | Productos relacionados |
| POST | `/v1/products` | Crear producto (admin) |
| PATCH | `/v1/products/{id}` | Actualizar producto |
| PATCH | `/v1/products/{id}/status` | Cambiar status |
| POST | `/v1/products/search` | Búsqueda full-text |

### Categorías y Tags

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| GET | `/v1/categories` | Lista categorías |
| GET | `/v1/tags` | Tags populares |

### Disponibilidad

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| POST | `/v1/products/{id}/availability-check` | Validar stock |

### Health Checks

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| GET | `/actuator/health` | Health check |
| GET | `/actuator/health/liveness` | Liveness probe |
| GET | `/actuator/health/readiness` | Readiness probe |
| GET | `/actuator/metrics` | Métricas Prometheus |

---

## 📨 Eventos (RabbitMQ)

### Publicados

| Evento | Routing Key | Descripción |
|--------|-------------|-------------|
| `product.created` | `product.created` | Producto creado |
| `product.updated` | `product.updated` | Producto actualizado |
| `product.archived` | `product.archived` | Producto archivado |
| `price.changed` | `price.changed` | Cambio de precio |

### Consumidos

| Evento | Origen | Acción |
|--------|--------|--------|
| `inventory.stock.updated` | inventory-service | Actualizar stock |

---

## 🧪 Testing

```bash
# Unit tests
./gradlew test

# Integration tests
./gradlew integrationTest

# Coverage report
./gradlew jacocoTestReport
# Reporte en: build/reports/jacoco/test/html/index.html
```

---

## 📚 Documentación

- **OpenAPI/Swagger UI**: `http://localhost:3001/swagger-ui.html`
- **API Docs**: `http://localhost:3001/v3/api-docs`

---

## 🏛️ Decisiones de Arquitectura (ADRs)

| ADR | Decisión | Rationale |
|-----|----------|-----------|
| ADR-001 | Spring Boot como framework | Ecosistema maduro, Java nativo, integración cloud |
| ADR-002 | Soft delete con status | SEO preservation, auditoría histórica |
| ADR-003 | Slug como identificador público | URLs legibles, SEO-friendly |
| ADR-004 | Elasticsearch para búsqueda | Full-text avanzado, faceting, rendimiento |
| ADR-005 | Eventos async con RabbitMQ | Desacoplamiento, resiliencia |

---

## 📝 Notas Ecuador 🇪🇨

- **Zona horaria**: America/Guayaquil (UTC-5, sin DST)
- **Formato fechas**: ISO 8601 con timezone — guardar UTC, mostrar local
- **Moneda**: USD (dolarización oficial)
- **Impuestos**: Preparar campo `taxRate` para IVA 15% futuro

---

## 🔗 Dependencias

```
product-service
├── PostgreSQL (base de datos)
├── Redis (caché)
├── Elasticsearch (búsqueda)
├── RabbitMQ (mensajería)
└── inventory-service (validación stock)
```

---

## 👥 Equipo

- **Maintainer**: Queen Arts Backend Team
- **Contact**: backend@queenarts.ec
