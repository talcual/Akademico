# Arquitectura de pipelines

**Categoría:** Integración y entrega continua (CI/CD)
**Nivel:** intermedio
**Duración estimada:** 3 horas

---

## Objetivos de aprendizaje

Al finalizar este tema, el estudiante será capaz de:

- Diseñar un pipeline con etapas bien separadas: build, test, package y deploy.
- Explicar el rol de los artefactos, los runners y el caching en el rendimiento.
- Aplicar paralelización para reducir el tiempo total de ejecución.

---

## 1. Anatomía de un pipeline por etapas

Un pipeline es una secuencia de **etapas** (stages) donde cada una produce un resultado que consume la siguiente. El diseño clásico en cascada:

```text
 ┌────────┐   ┌────────┐   ┌──────────┐   ┌─────────┐
 │ build  │──▶│  test  │──▶│ package  │──▶│ deploy  │
 └────────┘   └────────┘   └──────────┘   └─────────┘
   compila     valida        empaqueta      publica/despliega
```

| Etapa | Objetivo | Salida típica |
|-------|----------|---------------|
| Build | Compilar y resolver dependencias | Binario o bundle |
| Test | Validar comportamiento | Reporte de pruebas |
| Package | Crear artefacto inmutable | Imagen Docker, `.jar`, `.zip` |
| Deploy | Publicar en un entorno | Servicio actualizado |

**Principio clave:** el mismo artefacto que se prueba es el que se despliega. Nunca recompiles entre entornos; eso introduce variables ocultas.

---

## 2. Artefactos: la unidad de entrega

Un **artefacto** es el resultado inmutable y versionado de la etapa de empaquetado. Se almacena en un repositorio de artefactos (Artifactory, Nexus, GitHub Packages, Amazon ECR).

Reglas de oro:

- **Inmutable**: el artefacto `app:1.4.2` nunca cambia; si hay un fix, es `1.4.3`.
- **Versionado**: usa SemVer o el SHA del commit para trazabilidad.
- **Autocontenido**: incluye todo lo necesario para ejecutarse.

```yaml
# Fragmento de GitHub Actions: construir y publicar un artefacto
jobs:
  package:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Construir imagen
        run: docker build -t registry.example.com/app:${{ github.sha }} .
      - name: Publicar imagen
        run: docker push registry.example.com/app:${{ github.sha }}
```

---

## 3. Runners y agentes

Un **runner** (o agente) es la máquina que ejecuta los jobs. Hay dos modelos:

| Modelo | Ventaja | Desventaja |
|--------|---------|------------|
| Hosted (gestionado) | Cero mantenimiento, efímero | Menos control, coste por minuto |
| Self-hosted | Control total, hardware propio | Debes mantenerlo y asegurarlo |

Los runners **efímeros** (uno por job, destruido al terminar) son la opción recomendada por seguridad: evitan que un job deje residuos que afecten al siguiente.

```bash
# Registrar un runner self-hosted de GitHub (ejemplo de flujo)
./config.sh --url https://github.com/ORG/REPO --token TOKEN
./run.sh
```

---

## 4. Caching: no repitas lo que no cambió

El caching guarda directorios costosos (dependencias, capas de build) entre ejecuciones. La clave del caché debe derivarse de los archivos de bloqueo (`package-lock.json`, `poetry.lock`, `go.sum`).

```yaml
# Caché de dependencias Node en GitHub Actions
- uses: actions/cache@v4
  with:
    path: ~/.npm
    key: npm-${{ hashFiles('**/package-lock.json') }}
    restore-keys: npm-
```

Si el lockfile no cambia, `hashFiles` produce la misma clave y se reutiliza el caché. Un buen caching puede reducir un pipeline de 12 a 4 minutos.

---

## 5. Paralelización: el tiempo es la suma del camino crítico

La paralelización ejecuta jobs independientes al mismo tiempo. El tiempo total no es la suma de todos, sino el del **camino crítico** (la rama más lenta).

```text
Sin paralelizar:   build(2m) → test(6m) → lint(2m) → deploy(3m) = 13 min
Paralelizando:     build(2m) ─┬─ test(6m) ─┐
                              ├─ lint(2m)  ├─ deploy(3m) = 11 min
                              └─ audit(2m)─┘
```

```yaml
jobs:
  build:   { runs-on: ubuntu-latest }
  test:    { needs: build, runs-on: ubuntu-latest }
  lint:    { needs: build, runs-on: ubuntu-latest }
  deploy:  { needs: [test, lint], runs-on: ubuntu-latest }
```

`needs` define dependencias: `test` y `lint` corren en paralelo tras `build`; `deploy` espera a ambos.

---

## 6. Diseño de una pipeline robusta

- **Fail fast**: lo más rápido y barato primero (lint antes que tests de integración).
- **Idempotencia y separación por entorno**: repetir etapas no corrompe; staging y producción usan etapas idénticas.
- **Observabilidad**: registra logs, duración por etapa y tasas de fallo.

---

## Actividad práctica

- Dibuja el grafo de un pipeline para una API con frontend y backend, indicando qué jobs pueden ir en paralelo y cuál es el camino crítico.
- Añade caching a un pipeline existente usando la clave derivada del lockfile y mide la mejora de tiempo antes y después.

## Resumen

- Un pipeline separa build, test, package y deploy; el artefacto inmutable viaja entre etapas sin recompilarse.
- Los runners efímeros y el caching bien diseñado mejoran seguridad y velocidad.
- Paralelizar reduce el tiempo al del camino crítico, no a la suma de jobs.

## Recursos recomendados

- Documentación oficial de GitHub Actions ("Workflow syntax", "Caching dependencies").
- Documentación oficial de GitLab CI/CD ("Pipeline architecture", "Caching").
- Libro *Continuous Delivery* de Jez Humble y David Farley (capítulo de pipeline de despliegue).
