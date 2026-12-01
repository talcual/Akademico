# Arquitectura de contenedores

**Categoría:** Contenedores y virtualización
**Nivel:** intermedio
**Duración estimada:** 3 horas

---

## Objetivos de aprendizaje

Al finalizar este tema, el estudiante será capaz de:

- Explicar cómo los namespaces y cgroups aíslan y limitan procesos.
- Describir el modelo de imágenes por capas y su relación con el almacenamiento.
- Identificar las piezas de la especificación OCI (runtime, imagen, distribución).
- Entender el rol de un registry y el flujo de pull/push de imágenes.

---

## 1. Namespaces: el aislamiento

Un **namespace** de Linux envuelve un recurso global del kernel de modo que los procesos dentro de él ven una instancia aislada. Es lo que hace que un contenedor "crea" tener su propio sistema.

| Namespace | Aísla |
|-----------|-------|
| `pid` | Árbol de procesos (el proceso 1 del contenedor) |
| `net` | Interfaces, rutas, puertos, firewall |
| `mnt` | Puntos de montaje y sistema de archivos |
| `uts` | Hostname y nombre de dominio |
| `ipc` | Colas de mensajes, semáforos, memoria compartida |
| `user` | UIDs/GIDs (mapeo de root dentro/fuera) |
| `cgroup` | Vista de la jerarquía de cgroups |

Puedes observarlo directamente en el host:

```bash
ls -l /proc/self/ns          # namespaces del proceso actual
unshare --pid --fork --mount-proc bash
ps aux                       # dentro solo ves tus procesos
```

Un contenedor no es más que un proceso normal al que se le aplicaron varios namespaces y un `chroot`/`pivot_root` a una imagen.

---

## 2. Cgroups: los límites

Los **cgroups** (control groups) limitan y contabilizan el consumo de recursos: CPU, memoria, I/O de disco, número de procesos. Sin cgroups, un contenedor podría consumir todo el host.

```bash
# ver jerarquía de cgroups v2
cat /sys/fs/cgroup/cgroup.controllers
# limitar memoria y CPU manualmente (concepto)
echo 268435456 > /sys/fs/cgroup/demo/memory.max   # 256 MiB
echo "50000 100000" > /sys/fs/cgroup/demo/cpu.max # 50% de un núcleo
```

Cada contenedor vive en su propio cgroup: uno puede tener `cpu.max=50%` y `memory.max=256M`, otro `cpu.max=200%` y `memory.max=1G`, sin pisarse.

**Namespaces = aislamiento (qué ve el proceso). Cgroups = control (cuánto puede usar).** Juntos forman la base del contenedor.

---

## 3. Imágenes por capas

Una imagen es una pila de **capas de solo lectura**; cada instrucción de construcción crea una capa nueva. Las capas son inmutables y se comparten entre imágenes que las usan, ahorrando espacio y tiempo de descarga.

```text
Imagen: app:1.0
 ┌──────────────────────────────┐
 │ Capa 4: COPY app /app        │  (cambia en cada build)
 ├──────────────────────────────┤
 │ Capa 3: RUN npm install      │  (dependencias)
 ├──────────────────────────────┤
 │ Capa 2: RUN apt install ...  │  (paquetes del sistema)
 ├──────────────────────────────┤
 │ Capa 1: FROM node:20-alpine  │  (base compartida)
 └──────────────────────────────┘
```

Al ejecutar un contenedor se añade una **capa de escritura** (copy-on-write) encima. Los cambios van a esa capa efímera; al eliminar el contenedor, desaparecen. Por eso los datos persistentes requieren volúmenes.

Consecuencias prácticas:

- Ordena el Dockerfile de lo más estable a lo más cambiante para aprovechar la caché.
- Las capas se deduplican (100 contenedores de la misma imagen comparten las base); un `RUN` que borra archivos de otra capa no reduce el tamaño.

---

## 4. Runtime OCI

La **Open Container Initiative (OCI)** estandariza formatos para evitar lock-in. Define tres especificaciones principales:

| Especificación | Define |
|----------------|--------|
| Image spec | Formato de la imagen (capas, config, manifiesto) |
| Runtime spec | Cómo ejecutar el contenedor (bundle, config.json) |
| Distribution spec | API de registries (pull/push) |

El **runtime** ejecuta el contenedor a bajo nivel. Se distinguen dos niveles:

- **Runtime de alto nivel** (ej. containerd, CRI-O): gestiona imágenes, snapshots y llama al de bajo nivel.
- **Runtime de bajo nivel** (ej. runc): crea namespaces y cgroups, hace `exec` del proceso.

La cadena típica es `docker/kubectl -> containerd (alto nivel) -> runc (bajo nivel) -> proceso del contenedor`.

---

## 5. Registry

Un **registry** almacena y distribuye imágenes. Docker Hub, GitHub Container Registry (GHCR), GitLab Container Registry y Amazon ECR son ejemplos. Funciona con la API de distribución OCI: `docker build -> push -> pull -> run`.

Operaciones básicas:

```bash
docker login registry.ejemplo.com
docker tag app:1.0 registry.ejemplo.com/equipo/app:1.0
docker push registry.ejemplo.com/equipo/app:1.0
docker pull registry.ejemplo.com/equipo/app:1.0
```

Un manifiesto de imagen (simplificado) lista las capas y su digest:

```json
{ "schemaVersion": 2, "mediaType": "application/vnd.oci.image.manifest.v1+json",
  "config": { "digest": "sha256:abc...", "size": 7023 },
  "layers": [ { "digest": "sha256:def...", "size": 32654 },
              { "digest": "sha256:ghi...", "size": 16724 } ] }
```
Usar **digests** (`app@sha256:...`) en lugar de tags (`app:latest`) garantiza reproducibilidad.

---

## Actividad práctica

- Ejecuta `unshare --pid --fork --mount-proc bash` y comprueba con `ps aux` que solo ves tus procesos; luego sal y compara con el host.
- Con `docker history <imagen>` observa las capas de una imagen oficial (ej. `nginx:alpine`) e identifica qué instrucción generó cada una. Explica por qué `alpine` pesa menos que la versión completa.

## Resumen

- Los namespaces aíslan lo que un proceso ve; los cgroups limitan cuánto consume.
- Las imágenes son pilas de capas inmutables y compartidas, con una capa de escritura efímera al ejecutar.
- OCI estandariza imagen, runtime y distribución; containerd y runc son la cadena de ejecución habitual.
- El registry almacena y distribuye imágenes; los digests garantizan reproducibilidad.

## Recursos recomendados

- Documentación oficial de la OCI (Image, Runtime y Distribution specs).
- Página de manual de Linux `namespaces(7)` y `cgroups(7)`.
- Documentación de containerd: "Architecture" (por nombre).
