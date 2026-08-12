# Alcance y requisitos

## Alcance del sistema

DibujadorProcesosWeb está orientado a la gestión, visualización y edición de procesos empresariales dentro de un entorno multiempresa.

Cada empresa contará con su propio espacio de trabajo, sus propios usuarios y sus propios procesos. La información perteneciente a una organización deberá mantenerse separada de la información de las demás empresas.

El sistema permitirá administrar la información necesaria para representar y mantener procesos empresariales, ofreciendo funcionalidades para su consulta, creación, modificación y organización.

## Enfoque multiempresa

La separación entre organizaciones es una característica central del proyecto.

Los usuarios estarán asociados a una empresa y deberán trabajar únicamente con la información correspondiente a esa organización. Los procesos creados o gestionados por una empresa serán independientes de los procesos de las demás.

Este aislamiento deberá mantenerse en las diferentes capas de la aplicación y se reforzará posteriormente mediante mecanismos de autenticación y autorización.

## Funcionalidades dentro del alcance

Entre las capacidades principales contempladas por el proyecto se encuentran:

- gestión de empresas;
- gestión de usuarios asociados a una empresa;
- creación y consulta de procesos empresariales;
- modificación y organización de procesos;
- representación de los elementos que conforman un proceso;
- visualización de la información mediante una interfaz web;
- persistencia de la información en base de datos;
- aislamiento de información entre organizaciones.

Las funcionalidades concretas se desarrollarán de manera incremental de acuerdo con las Historias de Usuario definidas para el proyecto.

## Fuera del alcance

DibujadorProcesosWeb no está diseñado como un motor de ejecución de procesos.

El sistema no tendrá como objetivo:

- ejecutar automáticamente procesos empresariales;
- iniciar instancias de procesos;
- ejecutar tareas automáticas;
- orquestar flujos de trabajo;
- procesar actividades de negocio de forma automática.

Su responsabilidad se limita a la representación, consulta, creación, edición y organización de los procesos.

## Requisitos técnicos generales

El proyecto seguirá una arquitectura web estructurada y una separación clara de responsabilidades.

Durante su evolución se trabajará con:

- persistencia mediante JPA y PostgreSQL;
- aplicación web server-side con Spring Boot, Spring MVC y Thymeleaf;
- servicios REST;
- frontend con Angular;
- autenticación y autorización con Spring Security;
- pruebas automatizadas;
- contenedores Docker;
- análisis de calidad de código;
- despliegue de la solución.

Cada grupo de tecnologías se incorporará según la entrega académica correspondiente.

## Reglas generales del proyecto

La implementación deberá procurar:

- separación de responsabilidades entre las capas de la aplicación;
- consistencia de los datos;
- validación de la información recibida;
- manejo adecuado de errores y excepciones;
- aislamiento de información entre empresas;
- código claro y mantenible;
- uso adecuado de Git y control de versiones;
- posibilidad de ejecutar y desplegar correctamente la aplicación.

Los detalles específicos de cada funcionalidad estarán determinados por las Historias de Usuario oficiales del proyecto.