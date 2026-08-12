# Arquitectura y tecnologías

## Enfoque arquitectónico

DibujadorProcesosWeb se desarrolla como una aplicación web estructurada con separación clara de responsabilidades.

Durante la primera entrega se utilizará un enfoque basado en Spring Boot, Spring MVC, Thymeleaf y JPA, organizado mediante una arquitectura por capas.

La estructura conceptual de la aplicación será:

```text
Cliente web
    ↓
Controller
    ↓
Service
    ↓
Repository
    ↓
JPA / Hibernate
    ↓
PostgreSQL