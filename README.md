# Proyecto Learn Loop Backend

Este es un backend desarrollado en Node.js con Express y Prisma. Proporciona funcionalidades para la gestión de usuarios, tópicos, inscripciones, miembros de chats, mensajes, y autenticación.

## Requisitos previos

Asegúrate de tener instalado:
- [Node.js](https://nodejs.org/) (v16 o superior)
- [Docker](https://www.docker.com/) y [Docker Compose](https://docs.docker.com/compose/) (para ejecutar PostgreSQL en contenedor)
- [PostgreSQL](https://www.postgresql.org/) (opcional si usas Docker)
- [Prisma CLI](https://www.prisma.io/docs/getting-started/setup-prisma/start-from-scratch-typescript) (opcional, pero recomendado para trabajar con la base de datos)

## Configuración inicial

1. Clona el repositorio:
   ```bash
   git clone <URL_DEL_REPOSITORIO>
   cd learn-loop-backend
   ```

2. Instala las dependencias:
   ```bash
   npm install
   ```

3. Inicia la base de datos PostgreSQL con Docker:
   ```bash
   docker-compose up -d
   ```
   Esto iniciará un contenedor PostgreSQL con las siguientes credenciales:
   - Usuario: postgres
   - Contraseña: postgres
   - Base de datos: learn_loop_db
   - Puerto: 5432

4. Configura las variables de entorno:
    - Crea un archivo `.env` en la raíz del proyecto.
    - Agrega las siguientes variables:
      ```env
      DATABASE_URL=postgresql://postgres:postgres@localhost:5432/learn_loop_db
      SIGNATURE=abcd
      ```

5. Genera el cliente de Prisma:
   ```bash
   npx prisma generate
   ```

6. Ejecuta las migraciones para crear las tablas en la base de datos:
   ```bash
   npx prisma migrate dev
   ```

## Comandos disponibles

- **Construir el proyecto:**
  ```bash
  npm run build
  ```

- **Iniciar el servidor en producción:**
  ```bash
  npm start
  ```

- **Iniciar el servidor en desarrollo:**
  ```bash
  npm run serve
  ```

## Endpoints disponibles

API REST. Salvo `/auth` y `/public`, todas las rutas exigen `Authorization: Bearer <token>`.

| Método | Ruta | Descripción |
| --- | --- | --- |
| POST | `/auth/register` | Registrar usuario |
| POST | `/auth/login` | Iniciar sesión (devuelve el JWT) |
| GET | `/auth/me/:token` | Validar token y obtener el usuario |
| GET | `/public/topics/:id` | Vista previa pública de un tema (enlaces de invitación) |
| PUT | `/users/:id` | Editar usuario |
| DELETE | `/users/:id` | Eliminar la cuenta |
| GET | `/users/:userId/topics` | Temas de un usuario |
| GET | `/users/:userId/chats` | Chats de un usuario |
| GET | `/users/:userId/notifications` | Notificaciones de un usuario |
| POST | `/topics` | Crear tema |
| GET | `/topics` | Listar temas |
| GET | `/topics/:id` | Detalle de un tema |
| PUT | `/topics/:id` | Editar tema |
| DELETE | `/topics/:id` | Eliminar tema |
| GET | `/topics/:topicId/enrollments` | Solicitudes de inscripción pendientes |
| POST | `/topics/:topicId/exam` | Generar un examen con IA (Gemini) a partir de los posts y adjuntos. Solo el propietario. Cacheado mientras el material no cambie; `?fresh=1` fuerza uno nuevo (máx. 1 por minuto y tema) |
| POST | `/enrollments` | Solicitar inscripción |
| GET | `/enrollments` | Estado de una inscripción |
| PATCH | `/enrollments/:id` | Aceptar o rechazar inscripción |
| DELETE | `/notifications/:id` | Eliminar notificación |
| GET | `/chats/:id` | Detalle de un chat |
| GET | `/chats/:chatId/messages` | Mensajes de un chat |
| POST | `/chats/:chatId/messages` | Enviar mensaje (también se emite por Socket.IO) |
| POST | `/posts` | Crear post |
| GET | `/posts/:id` | Detalle de un post |

Los tests de integración (`src/**/*.routes.test.ts`, Vitest + Supertest) son la referencia de los cuerpos de petición y respuesta.

## Notas adicionales

- Todos los endpoints (excepto los de autenticación) requieren un token de autenticación válido en el encabezado `Authorization` con el formato: `Bearer <token>`.
- Asegúrate de que la base de datos esté correctamente configurada antes de iniciar el servidor.

## Uso de Docker

### Iniciar los contenedores
Para iniciar la base de datos PostgreSQL:
```bash
docker-compose up -d
```

### Detener los contenedores
Para detener y eliminar los contenedores:
```bash
docker-compose down
```

Para detener y eliminar los contenedores junto con los volúmenes (esto eliminará todos los datos de la base de datos):
```bash
docker-compose down -v
```

## Licencia

Este proyecto está bajo la Licencia ISC.
