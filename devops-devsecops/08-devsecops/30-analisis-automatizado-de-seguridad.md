# Análisis automatizado de seguridad

**Categoría:** Arquitectura DevSecOps y automatización de seguridad
**Nivel:** avanzado
**Duración estimada:** 4 horas

---

## Objetivos de aprendizaje

Al finalizar este tema, el estudiante será capaz de:

- Diferenciar SAST, DAST, SCA, IAST y secret scanning y cuándo usar cada uno.
- Integrar análisis automatizado en un pipeline con quality gates efectivos.
- Gestionar falsos positivos y priorizar hallazgos con criterio de riesgo.

---

## 1. Panorama de técnicas de análisis

Cada técnica observa el software desde un ángulo distinto. Se complementan: ninguna detecta todo.

| Técnica | Qué analiza | Momento | Fortaleza | Limitación |
|---------|-------------|---------|-----------|------------|
| SAST | Código fuente (caja blanca) | Commit/build | Detecta temprano, señala la línea | Falsos positivos |
| DAST | App en ejecución (caja negra) | Staging | Encuentra fallos reales de runtime | No ve el código, cobertura limitada |
| SCA | Dependencias y librerías | Build | Detecta CVEs en terceros | Ruido por transitivas |
| IAST | App instrumentada en runtime | Pruebas | Baja tasa de falsos positivos | Requiere instrumentación |
| Secret scanning | Repositorios y commits | Commit | Evita filtraciones de credenciales | Solo secretos conocidos |

```text
Código fuente ----SAST----> defectos de código
Dependencias -----SCA-----> CVEs en librerías
App corriendo ----DAST----> vulnerabilidades reales
App instrumentada-IAST----> trazas de datos en runtime
Repos + commits --Secrets-> claves filtradas
```

---

## 2. SAST y SCA en la práctica

**SAST** analiza el código sin ejecutarlo. Ejemplos de herramientas: Semgrep, CodeQL, Bandit (Python), SonarQube.

```bash
# Semgrep: reglas de seguridad sobre el repo
semgrep --config p/security-audit --sarif --output results.sarif .

# Bandit: análisis específico de Python
bandit -r src/ -f json -o bandit.json -ll
```

**SCA** compara tus dependencias contra bases de vulnerabilidades. Ejemplos: Trivy, Snyk, OWASP Dependency-Check, Dependabot.

```bash
# Trivy sobre el sistema de archivos del proyecto
trivy fs --scanners vuln --severity HIGH,CRITICAL --format table .
```

Buenas prácticas:

- Ejecuta SAST en cada PR y SCA en cada build.
- Fija el umbral de severidad que bloquea el pipeline.
- Revisa las reglas activas: demasiadas generan ruido, pocas dejan escapar fallos.
- Versiona la configuración de las herramientas en el repo.

---

## 3. DAST, IAST y secret scanning

**DAST** prueba la aplicación desplegada como lo haría un atacante. Herramientas: OWASP ZAP, Burp Suite, Nuclei.

```bash
# OWASP ZAP en modo baseline contra staging
zap-baseline.py -t https://staging.mi-app.com -r zap-report.html
```

**IAST** instrumenta la app y observa el flujo de datos durante las pruebas funcionales, reduciendo falsos positivos. Se usa en entornos de test con cobertura de casos representativa.

**Secret scanning** busca credenciales en el código y el historial de Git. Herramientas: gitleaks, trufflehog, el scanning nativo de la plataforma.

```bash
# gitleaks sobre el historial de commits
gitleaks detect --source . --verbose --redact
```

Si se filtra un secreto, **rotarlo de inmediato** es prioritario: eliminarlo del último commit no lo borra del historial ni de los forks.

---

## 4. Quality gates y gestión de falsos positivos

Un **quality gate** decide si el pipeline continúa. Debe ser claro, proporcional y medible.

```yaml
# Ejemplo conceptual de gate de seguridad
security_gate:
  fail_on:
    - sast: critical, high
    - sca: critical
    - secrets: any
  warn_on:
    - sast: medium
    - sca: high
  ignore_file: .security-ignore   # excepciones justificadas y con caducidad
```

**Gestión de falsos positivos:**

| Estrategia | Descripción |
|------------|-------------|
| Supresión justificada | Archivo de ignore con comentario y fecha de revisión |
| Baseline | Aceptar deuda existente y bloquear solo hallazgos nuevos |
| Triage por riesgo | Priorizar por explotabilidad y exposición, no solo severidad |
| Deduplicación | Agrupar el mismo hallazgo de varias herramientas |

El objetivo no es cero hallazgos, sino **cero hallazgos sin decisión**: cada uno se corrige, se mitiga o se acepta con justificación documentada.

---

## Actividad práctica

- Configura Semgrep y Trivy en un repositorio de ejemplo y ejecútalos localmente sobre un fragmento con defectos intencionados.
- Levanta una app vulnerable (por ejemplo, OWASP Juice Shop) en local y ejecútale OWASP ZAP baseline.
- Define una política de quality gate para el pipeline, con umbrales y manejo de excepciones.

## Resumen

- SAST, DAST, SCA, IAST y secret scanning cubren ángulos distintos y se complementan.
- SAST y SCA corren temprano; DAST e IAST validan runtime; secret scanning protege credenciales.
- Los quality gates traducen políticas en decisiones automáticas del pipeline.
- Gestionar falsos positivos y priorizar por riesgo mantiene el análisis útil y sostenible.

## Recursos recomendados

- OWASP Source Code Analysis Tools y OWASP ZAP
- Semgrep Registry y documentación de CodeQL
- Trivy (Aqua Security) y OWASP Dependency-Check
- gitleaks y trufflehog
