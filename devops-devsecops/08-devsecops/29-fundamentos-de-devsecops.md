# Fundamentos de DevSecOps

**Categoría:** Arquitectura DevSecOps y automatización de seguridad
**Nivel:** avanzado
**Duración estimada:** 4 horas

---

## Objetivos de aprendizaje

Al finalizar este tema, el estudiante será capaz de:

- Explicar el modelo DevSecOps y el principio shift-left aplicado a la seguridad.
- Implementar seguridad como código y su integración en el ciclo CI/CD.
- Definir métricas y una cultura que sostenga la seguridad continua.

---

## 1. De DevOps a DevSecOps

DevOps acelera la entrega; DevSecOps garantiza que esa velocidad no abra brechas. La seguridad deja de ser una puerta final y se convierte en una responsabilidad compartida y automatizada en todo el ciclo.

```text
DevOps:        Plan -> Code -> Build -> Test -> Release -> Deploy -> Operate
DevSecOps:     Plan -> Code -> Build -> Test -> Release -> Deploy -> Operate
                |       |       |       |        |          |         |
              threat  secret  SAST    DAST     sign      policy    monitor
              model    scan   + SCA   + SCA    artifacts  gates    + respond
```

**Shift-left** significa mover los controles de seguridad hacia las fases tempranas: revisar el diseño, analizar el código, escanear dependencias y secretos en cada commit. Detectar un defecto en el IDE cuesta mucho menos que en producción.

**Shift-right** complementa: observabilidad de seguridad, detección de amenazas en runtime, y respuesta ante incidentes. Un modelo completo es *shift-left + shift-right*.

---

## 2. Seguridad como código (Security as Code)

La seguridad como código expresa políticas, controles y configuraciones en archivos versionados, revisables y ejecutables por máquinas. Ventajas: reproducibilidad, auditoría, consistencia y automatización.

Ejemplos de artefactos "como código":

| Artefacto | Herramienta/ejemplo |
|-----------|---------------------|
| Políticas de seguridad | Open Policy Agent (Rego) |
| Infraestructura segura | Terraform + checkov |
| Configuración de CI | Workflows versionados |
| Definición de gates | Archivos de configuración en repo |
| Reglas de detección | Reglas SIEM versionadas |

```rego
# Política OPA: prohibir contenedores privilegiados
package kubernetes.admission
deny[msg] {
  input.request.kind.kind == "Pod"
  some c in input.request.object.spec.containers
  c.securityContext.privileged == true
  msg := "Los contenedores privilegiados no están permitidos"
}
```

Con seguridad como código, las decisiones de seguridad son **explícitas, versionadas y testables**, y dejan de depender del conocimiento tribal de un individuo.

---

## 3. Integración en el ciclo y quality gates

Cada etapa del pipeline puede incorporar controles automatizados que fallan el build si se incumple una política:

```yaml
# Ejemplo conceptual de pipeline DevSecOps
stages:
  - commit
  - build
  - test
  - release

commit:
  script:
    - gitleaks detect --no-git          # secret scanning
    - semgrep --config p/security-audit # SAST
build:
  script:
    - trivy fs --exit-code 1 --severity HIGH,CRITICAL .
test:
  script:
    - trivy image --exit-code 1 --severity CRITICAL mi-app:latest
release:
  script:
    - cosign sign mi-app:latest          # firma de artefacto
```

**Quality gates de seguridad**: umbrales que determinan si el pipeline continúa. Deben ser proporcionales al riesgo y revisables; un gate demasiado estricto bloquea la entrega, uno demasiado laxo no protege. Define qué severidades bloquean, cuáles generan warning y cuáles van a backlog con SLA.

---

## 4. Cultura y métricas

DevSecOps es tanto cultural como técnico. Claves culturales:

- **Responsabilidad compartida**: el equipo de producto es dueño de su seguridad.
- **Seguridad sin culpa**: los hallazgos se reportan y corrigen, no se penaliza al autor.
- **Champions de seguridad**: referentes por equipo que difunden prácticas.
- **Feedback rápido**: controles integrados que dan respuesta en minutos, no semanas.

Métricas que demuestran madurez (no solo actividad):

| Métrica | Interpretación |
|---------|----------------|
| Tiempo de detección (MTTD) | Rapidez para descubrir problemas |
| Tiempo de remediación (MTTR) | Rapidez para corregir |
| % de pipelines con gates | Cobertura de controles |
| Vulnerabilidades por release | Tendencia de calidad de seguridad |
| Tasa de falsos positivos | Salud de las herramientas |
| Cobertura de SBOM/firma | Integridad de la cadena |

Evita métricas que incentiven comportamientos perversos (p. ej. "número de hallazgos" premia generar ruido). Mide resultados de riesgo y flujo, no vanidad.

---

## Actividad práctica

- Diagrama el pipeline de un proyecto real e inserta al menos cuatro controles de seguridad, indicando qué gate bloquea qué.
- Escribe una política OPA que impida desplegar imágenes sin etiqueta de versión fija.
- Define un cuadro de métricas DevSecOps para un trimestre con objetivos concretos.

## Resumen

- DevSecOps integra seguridad automatizada en todo el ciclo, no al final.
- Shift-left detecta temprano; shift-right detecta en runtime.
- La seguridad como código hace controles versionados, auditables y reproducibles.
- Los quality gates y una cultura de responsabilidad compartida sostienen el modelo.

## Recursos recomendados

- OWASP DevSecOps Guideline
- Open Policy Agent (OPA) y su documentación de Rego
- NIST SP 800-218 (SSDF)
- Google SRE Workbook (cultura y post-mortems)
