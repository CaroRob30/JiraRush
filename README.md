# JiraRush

Proyecto académico de CodeGym sobre el backend de un gestor de incidencias. El dominio incluye proyectos, tareas, sprints y reportes. Las asociaciones de usuarios con los elementos del proyecto se representan mediante `UserBelong`.

Usa Java 17, Spring Boot y Spring MVC. Spring Data JPA guarda los registros en PostgreSQL y Liquibase aplica los cambios de esquema. El [POM](pom.xml) declara Spring Security, el cliente OAuth 2.0, Thymeleaf, OpenAPI y las dependencias de prueba de Spring.

## Ejecución local

Prepara una base PostgreSQL local y configura tus propias variables antes de iniciar el servicio. Con la aplicación en marcha, la documentación OpenAPI se consulta en la ruta local `/doc`.
