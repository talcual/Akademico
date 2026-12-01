# Fundamentos de DevOps

**Categoría:** Introducción a DevOps
**Nivel:** principiante
**Duración estimada:** 2 horas

---

## Objetivos de aprendizaje

Al finalizar este tema, el estudiante será capaz de:

- Definir DevOps y explicar el acrónimo CALMS como marco de referencia.
- Describir el ciclo de vida DevOps y la función de cada etapa.
- Argumentar el valor de negocio que aporta la adopción de DevOps.

---

## 1. ¿Qué es DevOps?

DevOps no es una herramienta ni un puesto de trabajo aislado: es una **cultura, un conjunto de prácticas y un modelo de automatización** que busca unir el desarrollo de software (Dev) con las operaciones de TI (Ops) para entregar valor de forma continua, segura y confiable.

Una definición operativa:

> DevOps es la combinación de personas, procesos y tecnología que permite entregar software de alta calidad de manera rápida y sostenible.

Tres pilares inseparables:

- **Cultura**: colaboración, confianza y responsabilidad compartida.
- **Automatización**: reducir trabajo manual repetitivo y errores humanos.
- **Medición**: usar datos para mejorar el flujo y la calidad.

---

## 2. El marco CALMS

CALMS resume las cinco dimensiones de DevOps. Es útil como checklist de madurez.

| Letra | Concepto | Qué implica |
|-------|----------|-------------|
| **C** | Culture | Colaboración, blameless, ownership compartido |
| **A** | Automation | CI/CD, infraestructura como código, pruebas |
| **L** | Lean | Eliminar desperdicio, flujo continuo, lotes pequeños |
| **M** | Measurement | Métricas DORA, observabilidad, feedback |
| **S** | Sharing | Compartir conocimiento, comunidades de práctica |

### Cultura primero

Sin cultura, la automatización solo acelera el conflicto. La cultura DevOps promueve que quien escribe el código también se preocupe por cómo corre en producción ("you build it, you run it").

### Automatización con propósito

Automatizar todo lo repetible: builds, pruebas, despliegues, aprovisionamiento. El objetivo no es "automatizar por automatizar", sino **reducir el tiempo entre una idea y su entrega al usuario**.

---

## 3. El ciclo de vida DevOps

DevOps se representa habitualmente como un **infinito**, porque el flujo no termina en el despliegue: vuelve a empezar con el feedback.

```text
             ┌────────────────────────────────────────┐
             │                                        │
        PLAN │  CODE ─► BUILD ─► TEST ─► RELEASE ─► DEPLOY
             │    ▲                                  │
             │    │                                  ▼
             │  MONITOR ◄─ OPERATE ◄─────────────── (prod)
             │                                        │
             └────────────────────────────────────────┘
                        feedback continuo
```

| Etapa | Objetivo | Herramientas típicas |
|-------|----------|----------------------|
| Plan | Definir requisitos y prioridades | Jira, Trello |
| Code | Escribir y versionar código | Git, GitHub, GitLab |
| Build | Compilar y empaquetar | Maven, npm, Gradle |
| Test | Verificar calidad automáticamente | JUnit, pytest, Selenium |
| Release | Preparar artefactos versionados | Artifactory, Nexus |
| Deploy | Desplegar en entornos | Jenkins, GitLab CI, Argo CD |
| Operate | Mantener el sistema en marcha | Kubernetes, Terraform |
| Monitor | Observar salud y comportamiento | Prometheus, Grafana |

Cada transición idealmente es **automática y verificable**. Si una etapa requiere intervención manual, se convierte en cuello de botella.

---

## 4. Principios clave

- **Flujo**: mover el trabajo de idea a producción sin fricción (lotes pequeños, WIP limitado).
- **Feedback**: detectar problemas lo antes posible (pruebas, monitoreo, alertas).
- **Aprendizaje continuo**: experimentar, medir y mejorar sin miedo a fallar.
- **Todo como código**: infraestructura, configuración y políticas versionadas y revisables.
- **Seguridad integrada**: DevSecOps, no como fase final sino transversal.

---

## 5. El valor de negocio

DevOps no es un fin técnico; su justificación es económica. Los estudios de DORA y "Accelerate" muestran que los equipos de alto rendimiento:

- Despliegan **decenas de veces al día** en lugar de trimestralmente.
- Reducen el **tiempo medio de recuperación** (MTTR) a menos de una hora.
- Tienen **menor tasa de fallo** en los cambios.
- Liberan tiempo del equipo al eliminar trabajo manual.

```text
Más despliegues ─► feedback más rápido ─► producto mejor ─► clientes satisfechos
       ▲                                                         │
       └───────────── menos incidentes ◄─────────────────────────┘
```

Beneficios medibles: menor *time to market*, menor costo operativo, mayor disponibilidad y mejor moral del equipo.

---

## Actividad práctica

- Toma una aplicación sencilla que conozcas y ubica en el ciclo DevOps qué pasos son manuales hoy y cuáles automatizarías primero.
- Elabora una tabla CALMS para tu equipo o proyecto imaginario, anotando una acción concreta por cada letra.

## Resumen

- DevOps une personas, procesos y tecnología para entregar software rápido y confiable.
- CALMS (Cultura, Automatización, Lean, Medición, Sharing) es el marco de referencia.
- El ciclo de vida DevOps es un infinito con feedback continuo, no una línea recta.
- Su valor de negocio se mide en velocidad, estabilidad y costo.

## Recursos recomendados

- *The DevOps Handbook* (Gene Kim et al.).
- *Accelerate* (Nicole Forsgren, Jez Humble, Gene Kim).
- Informes anuales "State of DevOps" de DORA.
- Documentación oficial de GitLab sobre el ciclo de vida DevOps.
