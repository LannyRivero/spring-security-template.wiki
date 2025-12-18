# Authentication & Authorization

Este módulo define cómo los usuarios se autentican y cómo se autorizan las acciones dentro del sistema.  
La plantilla implementa un enfoque moderno basado en **JWT + Roles + Scopes + Policies**, permitiendo granularidad, auditabilidad y un diseño centrado en la seguridad.

---

# 🔐 Autenticación (Authentication)

La autenticación tiene como objetivo **verificar la identidad del usuario** utilizando:

- Credenciales (username + password)
- Hash seguro de contraseñas
- Tokens firmados digitalmente (JWT)
- Sesiones controladas con políticas

La autenticación se realiza principalmente en el **Use Case de Login**:

```text
LoginService → autentica credenciales → genera tokens → registra sesión → retorna tokens
```
## 🧱 Flujo de Autenticación
```text
[HTTP Request]
      |
      v
[LoginController]
      |
      v
[LoginService (Use Case)]
      |
      v
[RoleProvider, TokenIssuer, SessionRegistry]
      |
      v
[JWT Access Token + Refresh Token]
```

## 🧩 Componentes Clave
### ❯ Credential Validation

* Validación del username
* Comparación del hash de contraseña
* Manejo seguro de errores (sin revelar información sensible)

### ❯ Token Issuing

Implementado por:

* TokenIssuer (application port)
* NimbusJwtTokenIssuer (infrastructure)

El sistema genera:

### ✔ Access Token

* Short-lived
*  Contiene scopes y roles
*  Se usa para autorizar llamadas1. 1. Short-lived
*  Contiene scopes y roles
*  Se usa para autorizar llamadas

### ✔ Refresh Token

* Long-lived
* Se rota con cada uso
* Se almacena en un RefreshTokenStore
* Permite obtener un nuevo access token sin reenviar la contraseña


## 🛡 Autorización (Authorization)

Una vez autenticado, el usuario solo puede realizar acciones permitidas según:

1. Roles
2. Scopes
3. Policies de dominio
4. Filtros y reglas técnicas

## 🏷 Roles

Los roles definen permisos globales de alto nivel.
Ejemplos:

* ADMIN
* USER
* SUPPORT
* READ_ONLY

Los roles viven en el dominio como un Value Object y se asocian al usuario.


## 🎯 Scopes

Los scopes proporcionan autorización granular, como en OAuth2.

Ejemplos:

* auth:read
* auth:write
* user:read
* user:update
* roles:assign

Los scopes permiten:

* Controlar qué puede hacer un usuario.
* Autorizar casos de uso específicos.
* Evitar privilegios excesivos.

El ScopePolicy del dominio decide:

```text
¿Tiene el token los scopes necesarios para este caso de uso?
```

## 🧠 Roles vs Scopes

<html>
<body>
<!--StartFragment-->
Característica | Roles | Scopes
-- | -- | --
Granularidad | Baja | Alta
Uso típico | perfiles globales | permisos específicos
Nivel | usuario | acción
Ejemplo | ADMIN, USER | auth:write, user:read

<!--EndFragment-->
</body>
</html>

Ambos se complementan.

## 📦 JWT Tokens

La plantilla utiliza JWT firmados con HMAC o RSA (según configuración).

### El Access Token contiene:

```text
{
  "sub": "user123",
  "roles": ["USER"],
  "scopes": ["auth:read", "auth:write"],
  "exp": 1700000000,
  "iat": 1699990000,
  "jti": "unique-id"
}
```
### El Refresh Token contiene:

```text
{
  "sub": "user123",
  "type": "refresh",
  "exp": 1700500000
}

```

### Beneficios del JWT:

* Stateless
* rápido
* seguro
* compatible con microservicios
* fácil de auditar

## 🔑 Gestión de Claves RSA (RsaKeyProvider)

La plantilla define una abstracción específica (`RsaKeyProvider`) responsable de
proveer el material criptográfico RSA utilizado para la **firma y verificación**
de tokens JWT.

Esta abstracción actúa como un **puerto de la arquitectura hexagonal**, separando
la gestión de claves de la lógica de negocio y de los casos de uso.

### 🧱 Rol de RsaKeyProvider en la arquitectura

`RsaKeyProvider` define un contrato mínimo y estable que permite:

- Obtener la **clave privada** para la firma de tokens
- Obtener la **clave pública** para la verificación
- Identificar la clave activa mediante un **Key ID (`kid`)**

La aplicación y el dominio **no conocen** cómo ni dónde se almacenan las claves.

### 🔁 Preparado para rotación de claves

El uso obligatorio de un `kid` permite:

- Identificar qué clave firmó un token
- Soportar múltiples claves activas en el futuro
- Facilitar rotaciones seguras sin invalidar tokens válidos
- Integración futura con JWK Sets y Gateways

### 🏗 Implementaciones disponibles

La plantilla incluye múltiples implementaciones de infraestructura:

- **ClasspathRsaKeyProvider**  
  Usado en perfiles `dev` y `test`.  
  Carga claves desde el classpath para facilitar desarrollo y testing.

- **FileSystemRsaKeyProvider**  
  Usado en producción simple.  
  Carga claves RSA desde ficheros montados en el sistema.

- **KeystoreRsaKeyProvider** *(recomendado)*  
  Usado en producción enterprise.  
  Carga claves desde un keystore PKCS12 con validaciones criptográficas estrictas.

La implementación activa se selecciona **por configuración**, no por código.

### ⚙️ Selección del proveedor en producción

```yaml
security:
  jwt:
    key-provider: keystore   # keystore | filesystem


## 🔄 Rotación Segura de Refresh Tokens

La plantilla implementa Refresh Token Rotation, una técnica moderna donde:

* Cada refresh token se usa solo una vez
* Cada uso genera un token nuevo
* El anterior se invalida
* Intentar reutilizar un token viejo → ataque detectado

Esto mejora la protección frente a robo de tokens.

## 🧪 Políticas de Autorización (Scope & Role Policies)

Las policies definen reglas de autorización en el dominio, no en infraestructura.

### ✔ ScopePolicy

Valida que el token tenga los scopes necesarios para un caso de uso.

### ✔ RoleProvider / RolePolicy

Devuelve roles del usuario y valida si tiene permisos globales.

### ✔ RotationPolicy

Controla cuándo rotar tokens para maximizar seguridad.


## 🛡 Cadena de Seguridad (Security Filters)

### Los filtros procesan la request antes del controlador:

* CorrelationIdFilter
* SecurityHeadersFilter
* AuthNoCacheFilter
* LoginRateLimitingFilter
* JwtAuthorizationFilter

Los filtros:

* Validan el access token
* Cargan roles y scopes
* Configuran el contexto de seguridad

## 🔍 Ejemplo de Autorización
### Caso de uso: cambiar contraseña

### Requiere:

* Scope → auth:write
* Usuario autenticado
* Token válido

Si no cumple → 403 Forbidden.

### Caso de uso: asignar rol

### Requiere:

* Rol global → ADMIN
* Scope → roles:assign


## 🚨 ¿Qué NO es parte de la autorización?

* La lógica del caso de uso
* Las políticas de dominio
* El control de contrasñas
* El almacenamiento de usuarios

La autorización se limita a:
¿Puede el usuario hacer esto?

## ✔ Beneficios de este modelo

* Granularidad profesional (roles + scopes)

* Control centralizado
* Mayor seguridad
* Fácil auditoría
* Soporte para microservicios distribuidos
* Código limpio y mantenible

# 🧩 Conclusión

La plantilla usa un modelo de autenticación y autorización inspirado en OAuth2 y prácticas enterprise:

* Autenticación → JWT + sesiones seguras
* Autorización → roles + scopes + policies
* Observabilidad → logs + métricas + auditoría

Esto permite construir microservicios seguros, escalables y fáciles de mantener.