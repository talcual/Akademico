# GitHub y GitLab

**Categoría:** Control de versiones y colaboración
**Nivel:** principiante
**Duración estimada:** 2.5 horas

---

## Objetivos de aprendizaje

Al finalizar este tema, el estudiante será capaz de:

- Configurar y sincronizar repositorios remotos en GitHub y GitLab.
- Crear pull requests y merge requests para revisar e integrar cambios.
- Gestionar issues y vincularlos a commits y PRs.
- Configurar protección de ramas y entender el rol de GitHub Actions y GitLab CI.

---

## 1. Repositorios remotos

GitHub y GitLab son plataformas que alojan repositorios Git y añaden colaboración: revisión de código, issues, CI/CD, permisos y automatización. Un **remoto** es un alias a la URL de un repositorio alojado.

```bash
git remote add origin https://github.com/usuario/proyecto.git
git remote -v                          # ver remotos
git push -u origin main                # sube y fija upstream
git pull origin main                   # trae e integra cambios
git fetch origin                       # trae sin integrar
```

El flujo colaborativo típico es `fork/clone -> rama -> commits -> push -> PR/MR -> revisión -> merge`. En GitHub se usa **fork** para contribuir a repos ajenos; en equipos internos, ramas directas sobre el repo compartido.

---

## 2. Pull requests y merge requests

Un **Pull Request (PR)** en GitHub o **Merge Request (MR)** en GitLab es una solicitud formal para integrar una rama en otra. No es un concepto de Git, sino una capa de la plataforma.

Un buen PR incluye:

| Elemento | Propósito |
|----------|-----------|
| Título claro | Resumen del cambio |
| Descripción | Qué, por qué y cómo probarlo |
| Cambios acotados | Fácil de revisar (idealmente < 400 líneas) |
| Tests/CI verde | Evidencia de que no rompe nada |
| Revisores | Personas asignadas para aprobar |

Ciclo de revisión:

```bash
git switch -c feature/nueva-api
git add . && git commit -m "Agrega endpoint /health"
git push -u origin feature/nueva-api   # abrir PR -> revisión -> merge
```

En GitLab el MR permite además aprobaciones obligatorias, *draft* y reglas de merge (fast-forward, squash).

---

## 3. Issues y trazabilidad

Los **issues** documentan tareas, bugs y propuestas. Se vinculan a PRs/MRs con palabras clave en el mensaje de commit o descripción (`Cierra #42`, `Fixes #42`, `Closes #42`). Al hacer merge, el issue se cierra automáticamente. Esta trazabilidad es clave para auditoría: cada cambio queda asociado a un problema concreto.

Buenas prácticas de issues:

- Título accionable y descripción con pasos para reproducir.
- Etiquetas (labels) para categorizar: `bug`, `enhancement`, `security`.
- Hitos (milestones) para agrupar por versión.
- Plantillas de issue para estandarizar la información.

---

## 4. CI/CD integrado: Actions y GitLab CI

**GitHub Actions** define flujos en `.github/workflows/*.yml`:

```yaml
name: CI
on:
  pull_request:
    branches: [main]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: '20' }
      - run: npm ci
      - run: npm test
```

**GitLab CI** define etapas en `.gitlab-ci.yml`:

```yaml
stages: [test, build]
test:
  stage: test
  image: node:20
  script: [npm ci, npm test]
build:
  stage: build
  script: [npm run build]
  only: [main]
```

| Aspecto | GitHub Actions | GitLab CI |
|---------|----------------|-----------|
| Archivo | `.github/workflows/*.yml` | `.gitlab-ci.yml` |
| Unidad | Workflow con jobs | Pipeline con stages |
| Reutilización | Actions del marketplace | `include` y templates |
| Runners | GitHub-hosted o self-hosted | Shared o específicos |

---

## 5. Protección de ramas

La protección de ramas impide cambios accidentales en ramas críticas como `main`. Se configura en la plataforma, no en Git.

Reglas habituales:

- Requerir PR/MR aprobado antes de mergear.
- Requerir que la CI pase (checks verdes).
- Prohibir push directo a `main`.
- Requerir rama actualizada con la base.
- Restringir quién puede mergear o forzar push.

Esto convierte a `main` en una rama siempre desplegable, pilar de cualquier flujo DevOps.

---

## Actividad práctica

- Crea un repo en GitHub (o GitLab), súbelo con `git push -u origin main` y abre un PR/MR desde una rama `feature/docs` que modifique el README.
- Añade un workflow `.github/workflows/ci.yml` (o `.gitlab-ci.yml`) que ejecute un `echo` y observa cómo aparece como *check* en el PR. Activa la protección de rama en `main` exigiendo ese check.

## Resumen

- GitHub y GitLab alojan repos remotos y añaden colaboración, CI/CD y gobernanza.
- PR/MR son el mecanismo de revisión e integración controlada de cambios.
- Los issues dan trazabilidad; las palabras clave los cierran automáticamente al mergear.
- Actions y GitLab CI automatizan pruebas y builds; la protección de ramas garantiza calidad en `main`.

## Recursos recomendados

- Documentación oficial de GitHub: "About pull requests" y "GitHub Actions quickstart".
- Documentación oficial de GitLab: "Merge requests" y "Get started with GitLab CI/CD".
- Guía "GitHub Flow" de GitHub Docs.
