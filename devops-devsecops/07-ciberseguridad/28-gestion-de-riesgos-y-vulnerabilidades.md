# Gestión de riesgos y vulnerabilidades

**Categoría:** Fundamentos de ciberseguridad aplicada al desarrollo
**Nivel:** intermedio
**Duración estimada:** 3 horas

---

## Objetivos de aprendizaje

Al finalizar este tema, el estudiante será capaz de:

- Interpretar CVE y CVSS para evaluar vulnerabilidades con criterio.
- Diseñar un proceso de gestión de parches priorizado por riesgo real.
- Definir métricas y flujos de respuesta ante vulnerabilidades detectadas.

---

## 1. CVE, CVSS y el ecosistema de vulnerabilidades

Una **CVE** (Common Vulnerabilities and Exposures) es un identificador único de una vulnerabilidad pública, con formato `CVE-2024-12345`. Cada CVE puede tener una puntuación **CVSS** (Common Vulnerability Scoring System) que mide severidad de 0 a 10.

| Rango CVSS | Severidad | Acción típica |
|------------|-----------|---------------|
| 0.0 | Ninguna | Sin acción |
| 0.1 – 3.9 | Baja | Parche programado |
| 4.0 – 6.9 | Media | Parche en ventana normal |
| 7.0 – 8.9 | Alta | Priorizar, mitigar si no hay parche |
| 9.0 – 10.0 | Crítica | Responder de inmediato |

CVSS no es la única fuente: existen **CWE** (debilidad de software), **EPSS** (probabilidad de explotación), **KEV** (catálogo de vulnerabilidades explotadas activamente de CISA), y bases de datos como NVD y los advisories de cada proveedor.

```text
CVE-2023-XXXXX  -> CVSS 9.8 (Crítica)
   + EPSS 0.92 (alta probabilidad de explotación)
   + En KEV (se explota activamente)
   => Prioridad inmediata, aunque otra CVSS 8.0 no se haya explotado nunca
```

---

## 2. Del CVSS al riesgo real

El puntaje CVSS mide **severidad técnica**, no el riesgo de *tu* sistema. El riesgo real depende del contexto:

```text
Riesgo = f(severidad, explotabilidad, exposición, criticidad del activo, impacto de negocio)
```

Ejemplo: una vulnerabilidad crítica en una librería que solo se usa en un servicio interno sin acceso a datos sensibles puede ser menos urgente que una media en un servicio público que maneja pagos.

| Factor | Pregunta clave |
|--------|----------------|
| Explotabilidad | ¿Hay exploit público? ¿Requiere autenticación? |
| Exposición | ¿El componente está expuesto a Internet? |
| Criticidad del activo | ¿Maneja datos sensibles o dinero? |
| Compensación | ¿Hay WAF, segmentación, o mitigación? |

Por eso conviene combinar CVSS con EPSS y KEV, y añadir el contexto del inventario de activos.

---

## 3. Gestión de parches y priorización

Un proceso de parches maduro incluye: inventario, evaluación, prueba, despliegue y verificación.

```text
1. Descubrir    -> escaneo de dependencias y SO (SCA, vulnerability scanners)
2. Evaluar      -> CVSS + EPSS + KEV + contexto de exposición
3. Priorizar    -> matriz severidad x exposición
4. Probar       -> staging, regresión, canary
5. Desplegar    -> automatizado en ventanas definidas
6. Verificar    -> confirmar parche aplicado y sin regresiones
```

**Acuerdos de nivel de servicio (SLA) de parcheo** típicos:

| Severidad | Ventana de remediación |
|-----------|------------------------|
| Crítica (KEV/explotada) | 24–72 horas |
| Alta | 7 días |
| Media | 30 días |
| Baja | 90 días |

Automatiza el descubrimiento con SCA y el despliegue con CI/CD. Las herramientas como Dependabot o Renovate generan PRs de actualización; el pipeline valida y despliega. Para dependencias imposibles de actualizar de inmediato, documenta una **mitigación compensatoria** (regla WAF, aislamiento de red) y un plan con fecha.

---

## 4. Respuesta y métricas

El ciclo de **gestión de vulnerabilidades** es continuo: descubrir, priorizar, remediar, verificar y aprender. Métricas útiles:

| Métrica | Qué mide |
|---------|----------|
| MTTR (vulns) | Tiempo medio de remediación |
| % dentro de SLA | Cumplimiento de ventanas de parcheo |
| Backlog por severidad | Deuda de seguridad acumulada |
| Tasa de reincidencia | Vulnerabilidades que reaparecen |
| Cobertura de escaneo | Activos inventariados y escaneados |

Buenas prácticas de respuesta:

- **Runbook** para cada severidad con responsables y plazos.
- **Registro de excepciones** con justificación, aprobación y caducidad.
- **Comunicación** clara a stakeholders en incidentes críticos.
- **Post-mortem** sin culpa para mejorar detección y prevención.

```bash
# Consultar ignore de dependencias en un proyecto Node (ejemplo conceptual)
npm audit --json | jq '.vulnerabilities | to_entries[] | {pkg: .key, sev: .value.severity}'
```

---

## Actividad práctica

- Dado un listado de cinco CVE con CVSS, EPSS y exposición, prioriza su remediación y justifica el orden.
- Define una política de SLA de parcheo para una empresa con servicios públicos e internos.
- Automatiza un escaneo de dependencias en el pipeline y genera un reporte priorizado por severidad.

## Resumen

- CVE identifica vulnerabilidades; CVSS mide severidad técnica.
- El riesgo real combina severidad con exposición, explotabilidad y criticidad.
- Un proceso de parcheo maduro es automatizado y se rige por SLA.
- Métricas y respuesta estructurada convierten la gestión de vulnerabilidades en un ciclo medible.

## Recursos recomendados

- NVD (National Vulnerability Database) y FIRST CVSS
- CISA KEV (Known Exploited Vulnerabilities Catalog)
- EPSS (Exploit Prediction Scoring System)
- NIST SP 800-40 (Guide to Enterprise Patch Management)
