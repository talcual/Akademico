# Ecosistema y seguridad de contenedores

**Categoría:** Contenedores y virtualización
**Nivel:** intermedio
**Duración estimada:** 3 horas

---

## Objetivos de aprendizaje

Al finalizar este tema, el estudiante será capaz de:

- Comparar Docker, Podman y containerd según su arquitectura y caso de uso.
- Integrar el escaneo de imágenes en un pipeline CI/CD.
- Construir imágenes mínimas y ejecutar contenedores como usuario no root.
- Firmar y verificar imágenes para garantizar su procedencia e integridad.

---

## 1. El ecosistema: Docker, Podman, containerd

Docker popularizó los contenedores, pero hoy el ecosistema está modularizado en torno a estándares OCI.

| Herramienta | Rol | Daemon | Rootless | Notas |
|-------------|-----|--------|----------|-------|
| Docker Engine | Build + runtime + CLI | Sí (`dockerd`) | Parcial | Compose maduro |
| Podman | Runtime + CLI compatible | No (daemonless) | Sí | Drop-in de `docker`, pods |
| containerd | Runtime de bajo/medio nivel | Sí | — | Usado por Docker y K8s |
| CRI-O | Runtime para Kubernetes | No | Sí | Implementa CRI |

**Podman** ejecuta contenedores sin daemon central: cada comando lanza el proceso directamente. Esto reduce la superficie de ataque (no hay un daemon root permanente) y facilita el modo *rootless*. La cadena es `CLI -> conmon -> runc`, frente a `CLI -> dockerd -> containerd -> runc` en Docker.

```bash
podman run -d --name web -p 8080:80 nginx:alpine
podman pod create --name mipod             # agrupa contenedores
podman generate systemd --new --name web   # integración con systemd
```

La compatibilidad de CLI permite `alias docker=podman` para muchos flujos.
---

## 2. Escaneo de imágenes

Las imágenes arrastran dependencias con CVEs conocidos. Escanear en CI detecta vulnerabilidades antes de desplegar. Herramientas habituales: **Trivy** (imágenes, IaC y SBOM), **Grype** (basado en SBOM), **Docker Scout** y **Clair** (para registries).

```bash
trivy image --severity HIGH,CRITICAL nginx:1.25
trivy image --exit-code 1 --severity CRITICAL app:1.0   # falla el job si hay CRITICAL
```

Integración en CI (GitHub Actions):

```yaml
- name: Escanear imagen
  uses: aquasecurity/trivy-action@master
  with:
    image-ref: app:${{ github.sha }}
    severity: HIGH,CRITICAL
    exit-code: '1'
```

Buenas prácticas:

- Falla el pipeline ante CRITICAL sin parche disponible.
- Escanea la imagen base y las dependencias de la app.
- Actualiza imágenes base con regularidad (rebuild periódico).
- Genera un **SBOM** para auditoría: `trivy image --format spdx-json -o sbom.json app:1.0`.

---

## 3. Imágenes mínimas

Menos software = menos vulnerabilidades y menor tamaño. Opciones:

| Base | Tamaño aprox. | Contiene |
|------|---------------|----------|
| `ubuntu` | ~78 MB | Shell, gestor de paquetes |
| `alpine` | ~7 MB | BusyBox, apk |
| `gcr.io/distroless/*` | ~2–20 MB | Solo runtime, sin shell |
| `scratch` | 0 MB | Nada; binario estático |

Ejemplo distroless (sin shell ni package manager):

```dockerfile
FROM golang:1.22 AS build
WORKDIR /src
COPY . .
RUN CGO_ENABLED=0 go build -o /app ./cmd/server

FROM gcr.io/distroless/static-debian12
COPY --from=build /app /app
USER nonroot:nonroot
ENTRYPOINT ["/app"]
```

Con `scratch` basta copiar el binario estático: `FROM scratch` + `COPY server /` + `ENTRYPOINT ["/server"]`.

Ventajas: superficie de ataque mínima, arranque rápido, sin CVEs de shell. Desventaja: difícil de depurar (no hay `sh`); mitígalo con una imagen de debug separada.

---

## 4. Usuario no root

Por defecto muchos contenedores corren como root. Si un atacante escapa del contenedor, hereda privilegios elevados. Ejecutar como usuario sin privilegios es fundamental.

```dockerfile
FROM node:20-alpine
WORKDIR /app
COPY --chown=node:node . .
USER node
CMD ["node", "server.js"]
```

En runtime, refuerza con `docker run --user 1000:1000 --read-only --cap-drop ALL --security-opt no-new-privileges app:1.0`. Cada medida aporta: `--read-only` deja el sistema de archivos inmutable, `--cap-drop ALL` elimina capabilities, `no-new-privileges` impide escalada vía setuid y los límites de cgroups contienen el impacto de un abuso.

---

## 5. Firmas y procedencia

Firmar imágenes garantiza que provienen de una fuente confiable y no fueron alteradas. El estándar emergente es **Sigstore** (Cosign) y la **procedencia SLSA**.

```bash
cosign sign --key cosign.key registry.ejemplo.com/app:1.0   # firmar
cosign verify --key cosign.pub registry.ejemplo.com/app:1.0 # verificar
cosign sign registry.ejemplo.com/app:1.0                    # keyless (OIDC)
```

Fijar por **digest** (`image: registry.ejemplo.com/app@sha256:abc123...`) evita que un tag mutable apunte a otra imagen. Un pipeline seguro encadena `build -> scan -> sign -> push`, y el despliegue hace `verify` antes de admitir la imagen. Así solo se despliega lo construido, escaneado y firmado por tu pipeline.

---

## Actividad práctica

- Ejecuta `trivy image` sobre `nginx:1.25` y sobre una imagen distroless; compara el número de vulnerabilidades y explica la diferencia.
- Convierte un Dockerfile que corre como root a uno con `USER` no privilegiado y `--read-only`, y verifica con `docker inspect` que el UID efectivo es distinto de 0. Opcional: firma la imagen con `cosign` y verifícala.

## Resumen

- Podman y containerd compiten/complementan a Docker; el estándar OCI garantiza interoperabilidad.
- El escaneo en CI detecta CVEs antes del despliegue; genera SBOM para auditoría.
- Imágenes mínimas (distroless, scratch) reducen superficie de ataque.
- Usuario no root, capabilities reducidas y firmas con Cosign endurecen la cadena de suministro.

## Recursos recomendados

- Documentación oficial de Podman y de containerd.
- Documentación de Trivy (Aqua Security) y de Sigstore/Cosign.
- Proyecto distroless de Google (repositorio `distroless`).
- Especificación SLSA (Supply-chain Levels for Software Artifacts).
