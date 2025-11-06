# Fullstack Starter (Nest + Angular)

Plantilla lista para duplicar y arrancar proyectos con NestJS 11, Angular 20 y Docker Compose.
Incluye un backend Nest configurado con TypeORM y un frontend Angular minimalista con routing.

## Estructura

- `angular-frontend`: aplicación Angular 20 generada con Standalone APIs.
- `nest-backend`: API NestJS 11 con ConfigModule + TypeORM listo para conectar a PostgreSQL.
- `docker-compose.yml`: orquestra base de datos, backend y frontend en modo desarrollo.

## Primeros pasos

```bash
cp .env.example .env
# Opcional: ajustar DB_* o FRONTEND_URL

# Construir contenedores y arrancar en caliente
docker compose up --build
```

Servicios por defecto:

- Angular: http://localhost:4200
- NestJS: http://localhost:3000/health
- PostgreSQL: `localhost:5432` (usuario/contraseña `starter`)

Para detener: `docker compose down` (añade `-v` si quieres descartar los datos de PostgreSQL).

## Desarrollo sin Docker

### Backend

```bash
cd nest-backend
npm install
cp .env.example .env
npm run start:dev
```

### Frontend

```bash
cd angular-frontend
npm install
npm start
```

La API expone un endpoint de salud (`GET /health`) y ya viene con CORS configurado leyendo `FRONTEND_URL`.
Cuando añadas entidades con `TypeOrmModule.forFeature`, se crearán automáticamente porque `synchronize` está activado por defecto.

## Siguientes pasos sugeridos

1. Añade tus módulos/servicios en `nest-backend/src` y registra las entidades en TypeORM.
2. Crea rutas y vistas en `angular-frontend/src/app` reemplazando la plantilla actual.
3. Ajusta los Dockerfiles a los requisitos de producción (por ejemplo, variables secretas y redes internas).

Duplica esta carpeta donde la necesites y renombra los contenedores/puertos si vas a ejecutar varias copias en paralelo.
