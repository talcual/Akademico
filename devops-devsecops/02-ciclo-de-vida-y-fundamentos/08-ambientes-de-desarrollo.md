# Ambientes de desarrollo

**Categoría:** Ciclo de vida del software y fundamentos tecnológicos
**Nivel:** principiante
**Duración estimada:** 2 horas

---

## Objetivos de aprendizaje

Al finalizar este tema, el estudiante será capaz de:

- Distinguir los entornos de desarrollo, staging y producción y su propósito.
- Explicar la paridad de entornos y por qué evita el "funciona en mi máquina".
- Gestionar configuración y secretos de forma segura y reproducible.

---

## 1. Tipos de entornos

Un **entorno** es una copia del sistema (código + infraestructura + configuración) destinada a un fin. Los más comunes:

```text
Local ─► Dev ─► Staging ─► Producción
 (yo)   (equipo) (pre-prod)  (usuarios)
 riesgo ▲                   ▲ realismo
```

| Entorno | Propósito | Datos | Acceso |
|---------|-----------|-------|--------|
| Local | Desarrollo individual | Sintéticos | Desarrollador |
| Dev | Integración continua del equipo | Sintéticos | Equipo |
| QA/Test | Pruebas funcionales | Sintéticos | QA |
| Staging | Validación previa a producción | Anonimizados | Interno |
| Producción | Usuarios reales | Reales | Restringido |

### Staging como ensayo general

Staging debe parecerse a producción lo máximo posible: misma versión de sistema operativo, misma configuración y un volumen de datos representativo. Es donde se validan migraciones, rendimiento y despliegues antes del riesgo real.

---

## 2. Paridad de entornos

La **paridad** significa que todos los entornos se construyen de la misma forma, difiriendo solo en escala y datos. Es el antídoto contra el clásico:

> "En mi máquina funciona."

Fuentes de divergencia típicas: distintas versiones de lenguajes o dependencias, configuración manual, diferencias de red o base de datos y parches del sistema operativo distintos. Para lograr paridad se usa **infraestructura como código** en todos los entornos, **contenedores** con la misma imagen, **pipelines** idénticos que solo cambian variables y **datos** representativos anonimizados en staging.

```text
Misma imagen ─► mismo pipeline ─► distinta configuración
[Docker image]   [CI/CD]           [env vars por entorno]
```

---

## 3. Gestión de configuración

La configuración incluye todo lo que varía entre entornos: URLs, credenciales, límites, flags. Debe estar **fuera del código** y versionada de forma controlada.

Principios (reforzando 12-Factor): configuración por **variables de entorno**, archivos por entorno (dev, staging, prod) y nunca incluir valores específicos de entorno en la imagen.

Ejemplo con variables de entorno:

```bash
# .env.example (se versiona, sin secretos)
DATABASE_URL=postgres://localhost:5432/app
LOG_LEVEL=debug
FEATURE_NEW_CHECKOUT=false
```

```yaml
# docker-compose.yml (fragmento)
services:
  api:
    image: miapp:1.4.0
    environment:
      DATABASE_URL: ${DATABASE_URL}
      LOG_LEVEL: ${LOG_LEVEL}
```

---

## 4. Gestión de secretos

Un **secreto** es cualquier dato sensible: contraseñas, tokens, claves de API, certificados. Reglas de oro:

| Regla | Motivo |
|-------|--------|
| Nunca en Git | El historial es difícil de borrar |
| Cifrados en reposo | Evita exposición en backups |
| Acceso mínimo | Solo quien lo necesita |
| Rotación periódica | Limita el daño si se filtran |
| Auditoría | Saber quién accedió |

Herramientas habituales: gestores de secretos como **HashiCorp Vault**, **AWS Secrets Manager**, **Azure Key Vault**, **Google Secret Manager**, o los secretos nativos de Kubernetes y de la plataforma CI.

```bash
# Mal: secreto en texto plano en el repo
DB_PASSWORD=superSecreta123

# Bien: referenciar desde un gestor de secretos
export DB_PASSWORD="$(vault kv get -field=password secret/db)"
```

Buenas prácticas adicionales: escanear el repositorio en busca de secretos filtrados (gitleaks, trufflehog), usar identidades de corta duración en lugar de credenciales fijas y separar secretos por entorno.

---

## 5. Promoción entre entornos

El flujo de un artefacto debe ser ascendente y verificable:

```text
Build ─► Dev ─► QA ─► Staging ─► Producción
  1 vez    pruebas  validación  smoke    monitoreo
```

Idealmente, el **mismo artefacto** (misma imagen, mismo binario) se promueve entre entornos sin recompilar. Recompilar en cada entorno introduce diferencias invisibles y rompe la paridad.

---

## Actividad práctica

- Diseña la tabla de entornos de un proyecto con sus variables de configuración y qué datos usaría cada uno.
- Redacta una lista de cinco secretos de una aplicación ficticia y explica cómo los almacenarías y rotarías sin ponerlos en Git.

## Resumen

- Los entornos (local, dev, QA, staging, prod) tienen propósitos y datos distintos.
- La paridad elimina diferencias entre entornos y previene el "funciona en mi máquina".
- La configuración va en variables de entorno, nunca hardcodeada.
- Los secretos se gestionan cifrados, con acceso mínimo y rotación.
- Se promueve el mismo artefacto entre entornos para mantener consistencia.

## Recursos recomendados

- "The Twelve-Factor App" (12factor.net), factores de configuración y paridad.
- Documentación de HashiCorp Vault sobre gestión de secretos.
- *Continuous Delivery* (Humble y Farley), capítulo de gestión de configuración.
- Guías de Docker sobre variables de entorno y secretos.
