# Consultas, Algoritmo y CRUD

Proyecto de ejercicios de certificación con consultas SQL, una sección de JDBC con menú de consola y una aplicación Spring MVC/JPA para operaciones relacionadas con alumnos. Incluye vistas Thymeleaf y validación.

## Tecnologías

- Java 17 y Spring Boot 3.4.0.
- Spring Web, Data JPA, Thymeleaf y Validation.
- MySQL; Maven Wrapper incluido.

## Configuración y ejecución

Prepara MySQL y configura `spring.datasource.*` en `src/main/resources/application.properties`. La parte JDBC también gestiona su propia conexión; revisa su configuración antes de usarla. No incluyas credenciales reales en documentación ni en el repositorio.

```bash
./mvnw spring-boot:run
```

Pruebas:

```bash
./mvnw test
```

## Estructura

- `src/main/java/.../parte1/`: consultas SQL de ejercicios.
- `src/main/java/.../parte2/`: conexión JDBC y menú de consola.
- `src/main/java/.../parte3/`: controladores, modelos, DTO y servicios de alumnos.
- `certificacionedu.sql`: script SQL en la raíz.
- `src/main/resources/`: configuración y recursos web.
