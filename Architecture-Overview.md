# Architecture Overview

La **Spring Security Template** está diseñada siguiendo una combinación de **Clean Architecture**, **Hexagonal Architecture** y principios de diseño modernos orientados a seguridad, mantenibilidad y extensibilidad.

El objetivo es garantizar:

- Un dominio limpio y libre de dependencias.
- Casos de uso expresivos y fáciles de testear.
- Adaptadores reemplazables sin afectar la lógica central.
- Cross-cutting concerns desacoplados con AOP.
- Seguridad gestionada mediante filtros, policies, scopes y roles.
- Observabilidad lista para producción.

---

# 🧩 Principios Fundamentales

La arquitectura se apoya en estos principios:

### ✔ Single Responsibility Principle (SRP)
Cada clase tiene una única responsabilidad clara.

### ✔ Dependency Inversion
La aplicación depende de **interfaces**, no implementaciones concretas.

### ✔ Domain-Driven Design (DDD)
Aunque el proyecto no adopta DDD completo, sí usa:

- Policies  
- Value Objects  
- Domain services  
- Modelos con invariantes  

### ✔ Clean Architecture
Separación estricta entre:

- **Domain**
- **Application**
- **Infrastructure**
- **Web**

---

# 🏗️ Diagrama de Arquitectura (alto nivel)

```text
                 +-----------------------------+
                 |         Web Layer           |
                 |   (Controllers + DTOs)      |
                 +-----------------------------+
                              |
                              v
                 +-----------------------------+
                 |      Application Layer      |
                 |   (Use Cases / Services)    |
                 +-----------------------------+
                  /                        \
                 v                          v
      +-------------------+        +-------------------+
      |    Domain Model   |        |      Policies     |
      | (Entities, VO,    |        | (Token, Session,  |
      |   Domain Rules)   |        |  Rotation, Scope) |
      +-------------------+        +-------------------+
                  \                        /
                   \                      /
                    v                    v
                 +-----------------------------+
                 |     Infrastructure Layer    |
                 |  (Adapters, Persistence,    |
                 |   AOP, Filters, Security)   |
                 +-----------------------------+
```
## 📦 Capas en detalle

### 🟦 1. Domain Layer
La capa más importante. No depende de nada externo.

Contiene:

- Policies
  * TokenPolicy
  * SessionPolicy
  * RotationPolicy
  * ScopePolicy

- Value Objects
  * Email
  * Username
  * PasswordHash

- Domain Models
  * User
  * UserStatus
  * Session

- Domain Services
  * Lógica pura, sin frameworks ni anotaciones.

### Características:

- 100% testable sin mocks.
- No conoce base de datos, HTTP ni frameworks.
- No contiene anotaciones de Spring.


## 🟦 2. Application Layer

La capa que contiene la orquestación del negocio.

### Contiene:

- Use Cases
  * LoginService
  * RefreshService
  * MeService
  * LogoutService
  * ChangePasswordService
  * RegisterService

- Ports (interfaces)
  * RoleProvider
  * RefreshTokenStore
  * TokenBlacklistGateway
  * SessionRegistry
  * TokenIssuer

### Responsabilidades:
- Ejecutar casos de uso.
- Coordinar policies del dominio.
- Llamar a los puertos (gateways).
- NO realizar lógica de infraestructura.
- NO incluir acceso a DB, HTTP, ni lógica técnica.

Ejemplo:
```text
login() → valida credenciales → emite tokens → registra sesión → retorna DTO
```

## 🟦 3. Infrastructure Layer

Todo lo que depende de tecnología vive aquí:
### Incluye:
- Adaptadores JPA
- Adaptadores Redis
- Implementaciones de puertos (gateways)
- TokenIssuer (Nimbus JOSE + JWT)
- PasswordHasher
- Blacklist adapter
- Rate Limiting adapter
- AOP (logging, métricas, auditoría)
- Filtros de seguridad (JWT, headers, correlation ID)

### Características:

- Implementa interfaces definidas en Application.
- No contiene lógica de negocio.
- Se puede reemplazar el almacenamiento sin tocar nada más.
- Contiene cross-cutting real.

## 🟦 4. Web Layer

### Contiene:

- Controladores REST
- DTOs de entrada / salida
- Mapeos de endpoints
- Manejo de excepciones (ControllerAdvice)

### Responsabilidades:
- Recibir la request
- Validar DTOs
- Delegar al use case correspondiente
- Formatear la respuesta

### Nunca deben contener:

- Lógica de negocio
- Acceso a DB
- Emisión o validación de tokens
- Autorización compleja (eso es un filtro/policy)



## 🔐 Seguridad: visión de arquitectura

La seguridad se implementa con una combinación de:

### ✔ Filters en cadena

* CorrelationIdFilter
* SecurityHeadersFilter
* AuthNoCacheFilter
* LoginRateLimitingFilter
* JwtAuthorizationFilter

### ✔ Policies

Aplicadas en el dominio:

* scopePolicy
* rotationPolicy
* tokenPolicy
* sessionPolicy

### ✔ Scopes + Roles

* Autorización granular.

### ✔ TokenIssuer

* Basado en Nimbus JOSE + JWT.


## 🎭 Cross-Cutting con AOP

### AOP se utiliza exclusivamente para:

* Logging estructurado
* Auditoría de seguridad
* Métricas de rendimiento
* Manejo uniforme de excepciones

Con esto:

* Los use cases quedan limpios.
* El dominio permanece puro.
* La observabilidad mejora sin mezclar capas.

## 📊 Observabilidad

### Incluye:

* ✔ Logging con correlation ID
* ✔ Métricas Prometheus
* ✔ Auditoría
* ✔ Trazabilidad unificada

Todo sin escribir código repetido en cada caso de uso.

## 🧪 Testabilidad

Gracias a la separación de capas:

* Domain: test 100% sin mocks
* Application: tests con doubles de puertos
* Infrastructure: tests de integración
* Web: tests de controlador


# 🚀 Beneficios Principales

* Arquitectura profesional y escalable
* Seguridad moderna basada en políticas
* Dominios limpios
* Observabilidad integrada
* Perfecto para microservicios reales
* Fácil de extender

# ✨ Conclusión

Esta arquitectura está pensada para empresas y proyectos serios que necesitan:

* seguridad sólida
* código limpio
* alta mantenibilidad
* facilidad para auditar
* separaciones claras de responsabilidad

La plantilla te permite construir microservicios de forma coherente, escalable y profesional.
