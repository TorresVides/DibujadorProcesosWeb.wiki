# Entregas del proyecto

## Organización general

DibujadorProcesosWeb se desarrollará de manera incremental a través de tres entregas principales.

Cada entrega incorpora nuevos conceptos y tecnologías sobre la base construida en la etapa anterior, hasta completar una solución web integrada con frontend, backend, seguridad, pruebas y despliegue.

---

## Primera entrega — Aplicación web con Spring Boot, Thymeleaf y JPA

**Fecha:** 14/09/2026  
**Peso:** 15% de la nota final

### Objetivo

Diseñar e implementar una aplicación web server-side estructurada, aplicando el patrón MVC, el modelo en capas y buenas prácticas de desarrollo.

En esta etapa se construirá la base funcional del sistema mediante:

- Spring Boot;
- Spring MVC;
- Thymeleaf;
- Spring Data JPA;
- PostgreSQL;
- validación de datos;
- persistencia;
- servicios;
- controladores;
- vistas dinámicas.

El objetivo principal es establecer el modelo de dominio y la arquitectura base sobre la cual se desarrollarán las siguientes entregas.

### Criterios de evaluación

| Criterio | Porcentaje |
| --- | ---: |
| Servicios | 18% |
| Entidades | 13% |
| Vistas con Thymeleaf | 13% |
| Repositorios | 11% |
| Quices | 10% |
| Controladores | 9% |
| Validación y manejo de excepciones | 9% |
| Ingeniería de software | 7% |
| Inicialización y consistencia de datos | 5% |
| Despliegue | 5% |

### Aspectos principales

La entrega deberá demostrar:

- correcta separación de responsabilidades;
- definición adecuada de entidades y relaciones;
- persistencia mediante JPA;
- uso de repositorios, JPQL y named queries cuando corresponda;
- lógica de negocio concentrada en servicios;
- controladores coherentes;
- vistas dinámicas con Thymeleaf;
- layouts y fragmentos reutilizables;
- validación de datos;
- manejo centralizado de errores;
- consistencia de datos y relaciones;
- calidad de código y uso adecuado de Git;
- aplicación compilable, ejecutable y disponible para revisión.

---

## Segunda entrega — API REST y frontend con Angular

**Fecha:** 21/10/2026  
**Peso:** 25% de la nota final

### Objetivo

Evolucionar la aplicación hacia una arquitectura con backend REST y frontend independiente.

La lógica del sistema será expuesta mediante servicios REST y consumida desde una aplicación Angular para permitir la visualización y edición de los procesos.

En esta etapa se incorporarán principalmente:

- API REST;
- Angular;
- RxJS;
- HttpClient;
- formularios;
- paginación;
- modelos e interfaces;
- Swagger/OpenAPI;
- Postman;
- Docker.

### Criterios de evaluación

| Criterio | Porcentaje |
| --- | ---: |
| API REST | 13% |
| Componentes | 13% |
| Servicios y RxJS | 13% |
| Despliegue con Docker | 12% |
| Formularios y paginación | 11% |
| Quices | 10% |
| Ingeniería de software | 9% |
| Modelos | 7% |
| Manejo de información entre componentes | 7% |
| Documentación de la API | 5% |

### Aspectos principales

La entrega deberá demostrar:

- endpoints REST funcionales;
- uso adecuado de códigos de estado HTTP;
- utilización apropiada de `ResponseEntity`;
- componentes Angular reutilizables;
- consumo de servicios mediante `HttpClient`;
- manejo correcto de observables con RxJS;
- formularios conectados al backend;
- consultas paginadas;
- modelos de datos claros;
- comunicación adecuada entre componentes;
- documentación mediante Swagger/OpenAPI;
- evidencia de pruebas de endpoints con Postman;
- integración correcta entre frontend, backend y Docker.

---

## Entrega final — Seguridad, pruebas y despliegue

**Fecha:** 25/11/2026  
**Peso:** 20% de la nota final

### Objetivo

Integrar completamente la solución y aplicar mecanismos de seguridad y aseguramiento de calidad en un escenario multiempresa.

Esta etapa deberá consolidar frontend, backend, persistencia y seguridad, garantizando que los usuarios accedan únicamente a la información correspondiente a su organización.

Se incorporarán principalmente:

- Spring Security;
- autenticación;
- autorización;
- control de acceso;
- aislamiento multiempresa;
- pruebas de integración;
- pruebas E2E;
- despliegue final.

### Criterios de evaluación

| Criterio | Porcentaje |
| --- | ---: |
| Autenticación | 18% |
| Autorización | 18% |
| Funcionalidad total | 13% |
| Pruebas de integración | 11% |
| Pruebas de sistema (E2E) | 11% |
| Quices | 10% |
| Despliegue final | 7% |
| Presentación | 7% |
| Ingeniería de software | 5% |

### Aspectos principales

La entrega final deberá demostrar:

- autenticación con Spring Security;
- generación y validación de mecanismos de autenticación;
- autorización por usuario y empresa;
- aislamiento de información entre organizaciones;
- integración funcional de frontend y backend;
- pruebas de integración sobre los servicios REST;
- pruebas E2E sobre los principales flujos;
- aplicación desplegada y accesible;
- presentación clara de la arquitectura y la solución;
- calidad, mantenibilidad y buenas prácticas de desarrollo.

---

## Evolución del proyecto

La evolución prevista puede resumirse de la siguiente manera:

```text
Primera entrega
Spring Boot + MVC + Thymeleaf + JPA
        ↓
Segunda entrega
API REST + Angular + RxJS + Docker
        ↓
Entrega final
Spring Security + Pruebas + Despliegue