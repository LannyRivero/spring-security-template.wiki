# Spring Security Template — Documentation Home

Bienvenido/a a la documentación oficial del **Spring Security Template**, una plantilla de seguridad diseñada para microservicios modernos, escalables y altamente observables construidos con:

- **Java 21+**
- **Spring Boot 3.5+**
- **Hexagonal Architecture / Clean Architecture**
- **JWT con Roles + Scopes**
- **Policies configurables**
- **AOP para cross-cutting real**
- **Logging estructurado y métricas Prometheus**

---

## 🎯 Propósito

Este proyecto proporciona una base reusable y flexible para implementar seguridad empresarial en microservicios Java, con un enfoque claro en:

- Lógica de dominio limpia  
- Casos de uso puros  
- Adaptadores desacoplados  
- Observabilidad (logging, auditoría, métricas)  
- Seguridad moderna basada en tokens  
- Testabilidad completa  

---

## 📚 Tabla de Contenidos

1. **[Architecture Overview](Architecture-Overview)**
2. **[Authentication & Authorization](Authentication-&-Authorization)**
3. **[Token & Session Policies](Token-&-Session-Policies)**
4. **[AOP Overview](AOP-Overview)**
5. **[UseCase Logging Aspect](UseCase-Logging-Aspect)**
6. **[Security Audit Aspect](Security-Audit-Aspect)**
7. **[Metrics Aspect](Metrics-Aspect)**
8. **[Security Filters Pipeline](Security-Filters-Pipeline)**
9. **[Use Cases](Use-Cases)**
10. **[Observability](Observability)**
11. **[Extending the Template](Extending-the-Template)**
12. **[Testing Strategy](Testing-Strategy)**
13. **[Directory Structure](Directory-Structure)**
14. **[FAQ](FAQ)**
15. **[Release Notes](Release-Notes)**

---

## 🧩 ¿Por qué esta plantilla?

Porque construir seguridad desde cero cada vez es ineficiente y propenso a errores.  
Esta plantilla ofrece:

- Un diseño limpio y mantenible  
- Seguridad robusta con JWT + scopes  
- Políticas configurables en el dominio  
- Observabilidad lista para producción  
- Estructura tipo "enterprise" profesional  

---

## 🧠 Filosofía Principal

> **La seguridad es una capa transversal, no un parche.  
> Y la arquitectura limpia reduce complejidad, no la oculta.**

---

## 🛠 Tecnologías Incluidas

| Área | Tecnología |
|------|------------|
| Autenticación | JWT (Nimbus) |
| Autorización | Roles + Scopes |
| Seguridad | Filters + Policies |
| Lógica | Domain + Use Cases |
| Persistencia | JPA / Redis (opcional) |
| Observabilidad | AOP + Prometheus |
| Testing | JUnit 5 + Mockito |

---

## 👤 Público objetivo

Esta plantilla está pensada para:

- Microservicios empresariales  
- Equipos que usan DDD / Clean Architecture  
- Arquitectos y desarrolladores senior  
- Personas que quieran aprender seguridad moderna  

---

## 🚀 Cómo empezar

1. Clona el repositorio  
2. Configura las propiedades del token  
3. Implementa tus Use Cases  
4. Añade tus políticas  
5. Integra los filtros  
6. Extiende según tu dominio  

---
## 🧭 Cómo leer esta documentación

Si es la primera vez que utilizas la plantilla, te recomendamos seguir este orden:

1. **Architecture Overview**  
   Para entender la arquitectura hexagonal, la separación de capas y el flujo general de seguridad.

2. **Authentication & Authorization**  
   Para conocer cómo se implementan la autenticación con JWT y la autorización basada en roles y scopes.

3. **Security Filters Pipeline**  
   Para comprender el pipeline de filtros de seguridad y cómo se procesan las peticiones entrantes.

Si tu objetivo es **extender la plantilla o integrarla en un proyecto existente**, puedes ir directamente a:

- **Token & Session Pol**

---
## ⭐ Licencia

Este proyecto es libre y reutilizable para tus microservicios personales o empresariales.
