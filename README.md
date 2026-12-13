# JiraRush

Proyecto académico de CodeGym para explorar el backend de un gestor de incidencias. El dominio incluye proyectos, tareas, sprints y reportes. La estructura del repositorio permite seguir cómo se conectan los controladores, la lógica de aplicación y la persistencia.

## Qué encontrarás

| Área | Implementación |
| --- | --- |
| Backend | Java 17, Spring Boot y Spring MVC. |
| Persistencia | Spring Data JPA, PostgreSQL y Liquibase. |
| Seguridad | Spring Security y cliente OAuth 2.0. |
| Interfaz y documentación de API | Thymeleaf y OpenAPI. |
| Pruebas | Spring Boot Test y Spring Security Test. |

## Desarrollo local

El [`pom.xml`](pom.xml) contiene las dependencias y la configuración de Maven. Para una ejecución local, prepara PostgreSQL y configura valores propios del entorno de desarrollo. Con la aplicación en ejecución, la documentación de la API está disponible en [`/doc`](http://localhost:8080/doc).

Las entidades de referencia usan códigos estables para evitar depender de identificadores que cambian entre bases. Las asociaciones de usuario con proyectos, tareas o sprints se representan mediante `UserBelong`.
