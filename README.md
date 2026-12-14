# TO DO · Backend

API REST de tareas con Spring Boot y PostgreSQL (Sprint 4). El frontend está en https://github.com/Cristiannet/TO-DO y todavía no está conectado a esta API.

## Cómo ejecutar

Necesitas Java 21 o superior y PostgreSQL.

1. Crea la base de datos en pgAdmin (Query Tool) o en `psql`:

   ```sql
   CREATE DATABASE tasks_db;
   ```

2. Copia `local.properties.example` como `local.properties` y escribe tu clave de PostgreSQL. Ese archivo no se sube a GitHub. El usuario por defecto es `postgres` y el puerto `5432`.

3. En IntelliJ, ejecuta `TasksApplication`. Desde la terminal:

   ```bash
   ./mvnw spring-boot:run
   ```

La API queda en http://localhost:8080/api/tasks.

## API

| Método | Ruta | Respuesta |
|---|---|---|
| GET | `/api/tasks` | 200 |
| POST | `/api/tasks` | 201, o 400 si los datos no son válidos |
| PUT | `/api/tasks/{id}` | 200, 400 o 404 |
| DELETE | `/api/tasks/{id}` | 200 o 404 |

Cuerpo para POST y PUT (en Postman: Body → raw → JSON):

```json
{ "name": "Estudiar", "description": "Repasar JPA", "dueDate": "2026-12-20", "status": "PENDING" }
```

`status` puede ser `PENDING`, `IN_PROGRESS` o `DONE`. CORS solo permite páginas servidas desde `localhost` o `127.0.0.1`.
