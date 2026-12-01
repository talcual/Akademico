# Automatización de procesos

**Categoría:** Integración y entrega continua (CI/CD)
**Nivel:** intermedio
**Duración estimada:** 3 horas

---

## Objetivos de aprendizaje

Al finalizar este tema, el estudiante será capaz de:

- Automatizar tareas repetitivas mediante scripts dentro de un pipeline.
- Implementar quality gates que bloqueen cambios defectuosos.
- Integrar IaC en pipelines, definir triggers y configurar notificaciones.

---

## 1. Del comando manual al script versionado

La automatización empieza por convertir tareas manuales en **scripts versionados** dentro del repositorio. Un script en el repo es reproducible, revisable y auditable; un comando copiado del historial de la terminal no lo es.

```bash
#!/usr/bin/env bash
set -euo pipefail   # falla ante error, variable sin definir o pipe roto

echo "== Lint =="
shellcheck scripts/*.sh

echo "== Build =="
docker build -t app:ci .

echo "== Test =="
docker run --rm app:ci npm test
```

El encabezado `set -euo pipefail` es esencial: sin él, un script puede continuar tras un fallo y producir resultados engañosos.

---

## 2. Quality gates: puertas que no se cruzan sin calidad

Un **quality gate** es una condición obligatoria que debe cumplirse para avanzar en el pipeline. Si falla, el pipeline se detiene y el cambio no llega a producción.

| Gate | Herramienta ejemplo | Umbral típico |
|------|---------------------|---------------|
| Cobertura de pruebas | Jest, JaCoCo | ≥ 80 % |
| Análisis estático | SonarQube, ESLint | 0 issues bloqueantes |
| Vulnerabilidades | Trivy, Snyk | 0 críticas |
| Revisión de código | Pull request | ≥ 1 aprobación |
| Licencias | FOSSA | Sin licencias prohibidas |

```yaml
# Quality gate de cobertura en GitHub Actions
- name: Ejecutar pruebas con cobertura
  run: npm test -- --coverage
- name: Verificar umbral de cobertura
  run: |
    COVERAGE=$(node -p "require('./coverage/coverage-summary.json').total.lines.pct")
    if (( $(echo "$COVERAGE < 80" | bc -l) )); then
      echo "Cobertura $COVERAGE% < 80%"; exit 1
    fi
```

Un gate debe ser **objetivo y automático**; si depende de juicio humano sin criterios claros, se erosiona con el tiempo.

---

## 3. IaC dentro del pipeline

La infraestructura como código se ejecuta igual que el código de aplicación: se planifica, se revisa y se aplica desde el pipeline. El flujo canónico de Terraform:

```yaml
# Etapas de IaC en un pipeline
- name: terraform init
  run: terraform init
- name: terraform validate
  run: terraform validate
- name: terraform plan
  run: terraform plan -out=tfplan
- name: terraform apply
  if: github.ref == 'refs/heads/main'
  run: terraform apply -auto-approve tfplan
```

**Regla de oro:** `plan` se ejecuta en cada pull request para revisión; `apply` solo en la rama principal tras aprobación. El estado remoto debe estar bloqueado para evitar escrituras concurrentes.

---

## 4. Triggers: cuándo se ejecuta el pipeline

Un **trigger** define qué evento dispara el pipeline. Elegir bien evita ejecuciones innecesarias y ahorra minutos de cómputo.

| Trigger | Caso de uso |
|---------|-------------|
| `push` a rama | Validar cada integración |
| `pull_request` | Validar antes de fusionar |
| `schedule` (cron) | Tareas nocturnas, escaneos |
| `workflow_dispatch` / `tag` | Ejecución manual y publicación de releases |

```yaml
on:
  push: { branches: [main] }
  pull_request: { branches: [main] }
  schedule: [{ cron: '0 3 * * *' }]   # escaneo diario a las 03:00 UTC
  workflow_dispatch:
```

Usa **path filters** (`on.push.paths`) para no disparar todo cuando solo cambia documentación.

---

## 5. Notificaciones: cerrar el bucle de feedback

Un pipeline que falla en silencio es inútil. Las notificaciones informan al equipo del resultado y del responsable.

- **Canal de chat** (Slack, Teams, Mattermost) para el equipo.
- **Comentario en el pull request** con el resumen del resultado.
- **Correo** solo para fallos en producción.

```yaml
- name: Notificar a Slack
  if: failure()
  run: |
    curl -X POST "$SLACK_WEBHOOK" \
      -H 'Content-type: application/json' \
      -d '{"text":"Pipeline falló en '"$GITHUB_REPOSITORY"' commit '"$GITHUB_SHA"'"}'
```

Notifica **solo lo relevante**: demasiadas notificaciones generan fatiga de alertas y el equipo las ignora.

---

## Actividad práctica

- Escribe un script `ci.sh` con `set -euo pipefail` que ejecute lint, build y test, y hazlo fallar deliberadamente para comprobar que se detiene.
- Añade un quality gate de cobertura (≥ 80 %) y otro de vulnerabilidades críticas (0) a un pipeline de ejemplo, y verifica que bloquean el merge.

## Resumen

- Los scripts versionados con `set -euo pipefail` son la base reproducible de la automatización.
- Los quality gates convierten criterios de calidad en condiciones automáticas y objetivas.
- IaC, triggers selectivos y notificaciones relevantes completan un pipeline útil y eficiente.

## Recursos recomendados

- Documentación oficial de GitHub Actions ("Events that trigger workflows", "Environments").
- Documentación oficial de Terraform ("Terraform in automation", "Plan and apply").
- Documentación oficial de SonarQube ("Quality gates").
