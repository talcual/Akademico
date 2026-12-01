# Docker

**Categoría:** Contenedores y virtualización
**Nivel:** intermedio
**Duración estimada:** 3 horas

---

## Objetivos de aprendizaje

Al finalizar este tema, el estudiante será capaz de:

- Escribir Dockerfiles eficientes aprovechando la caché de capas.
- Gestionar imágenes, contenedores, volúmenes y redes con los comandos esenciales.
- Orquestar varios servicios localmente con Docker Compose y aplicar buenas prácticas.

---

## 1. Dockerfile

Un **Dockerfile** es la receta para construir una imagen. Cada instrucción genera una capa.

```dockerfile
FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM node:20-alpine
WORKDIR /app
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/node_modules ./node_modules
USER node
CMD ["node", "dist/main.js"]
```

Este ejemplo usa **multi-stage build**: la etapa `builder` compila y la etapa final solo copia lo necesario, reduciendo tamaño y superficie de ataque. Las instrucciones clave son `FROM`, `WORKDIR`, `COPY`, `RUN`, `ENV`, `USER`, `EXPOSE` y `CMD`/`ENTRYPOINT`.

---

## 2. Imágenes y contenedores

```bash
docker build -t app:1.0 .
docker run -d --name web -p 8080:3000 app:1.0
docker ps && docker logs -f web
docker exec -it web sh
docker stop web && docker rm web && docker rmi app:1.0
```

Ciclo de vida: `build -> run -> running -> stop -> exited -> rm`. Limpiar recursos huérfanos:

```bash
docker system df            # uso de disco
docker system prune -af     # elimina detenidos, redes e imágenes sin uso
```

---

## 3. Volúmenes

```bash
docker volume create datos
docker run -d -v datos:/var/lib/postgresql/data postgres:16
docker run -d -v "$(pwd)/html:/usr/share/nginx/html:ro" nginx:alpine  # bind mount
```

Los **volumes** los gestiona Docker en `/var/lib/docker` y sirven para datos persistentes; los **bind mounts** apuntan a una ruta del host (desarrollo, configs); **tmpfs** vive en RAM para datos temporales sensibles.

---

## 4. Redes

Docker crea redes virtuales que permiten a los contenedores comunicarse por nombre.

```bash
docker network create backend
docker run -d --name db --network backend postgres:16
docker run -d --name api --network backend -p 8080:3000 app:1.0
# 'api' puede resolver 'db' por DNS interno
```

| Driver | Comportamiento |
|--------|----------------|
| `bridge` | Red privada por defecto con NAT |
| `host` | Comparte la red del host (sin aislamiento) |
| `none` | Sin red |
| `overlay` | Multi-host (Swarm) |

Dentro de una red `bridge`, los contenedores se resuelven por nombre: `api` alcanza a `db` sin conocer su IP.

---

## 5. Docker Compose

Compose describe una aplicación multi-servicio en un único YAML.

```yaml
services:
  db:
    image: postgres:16
    environment: { POSTGRES_PASSWORD: ejemplo }
    volumes: [datos:/var/lib/postgresql/data]
    networks: [backend]
  api:
    build: .
    environment: { DATABASE_URL: postgres://postgres:ejemplo@db:5432/postgres }
    ports: ["8080:3000"]
    depends_on: [db]
    networks: [backend]
volumes: { datos: {} }
networks: { backend: {} }
```

```bash
docker compose up -d && docker compose ps      # levanta y muestra estado
docker compose logs -f api && docker compose down -v
```

---

## 6. Buenas prácticas

- Usa imágenes base mínimas (`alpine`, `distroless`, `slim`) y multi-stage para no arrastrar herramientas de build a producción.
- Ordena capas (dependencias antes que código) y fija versiones (`node:20.11-alpine`, no `latest`).
- Ejecuta como usuario no root con `USER`.
- Un proceso por contenedor; no uses el contenedor como máquina ni hornees secretos (inyéctalos en runtime).
- Incluye un `.dockerignore` con `node_modules`, `.git`, `.env`, `*.log` y `dist`.

---

## Actividad práctica

- Escribe un Dockerfile multi-stage para una app Node, compara el tamaño con y sin multi-stage usando `docker images`, y ordena las capas para que un cambio de código no invalide la instalación de dependencias.
- Crea un `docker-compose.yml` con una API y PostgreSQL, verifica que la API resuelve `db` por nombre dentro de la red, y persiste datos entre reinicios usando un volumen.

## Resumen

- El Dockerfile construye imágenes por capas; multi-stage reduce tamaño y superficie de ataque.
- Contenedores son efímeros: usa volúmenes para persistir y redes para comunicar servicios; Compose orquesta el entorno local.
- Imágenes mínimas, versiones fijas, usuario no root y `.dockerignore` son la base de un Docker seguro.

## Recursos recomendados

- Documentación oficial de Docker: "Dockerfile reference" y "Docker Compose".
- Guía "Best practices for writing Dockerfiles" de Docker Docs.
- Docker Hub, para explorar imágenes oficiales y sus Dockerfiles.
