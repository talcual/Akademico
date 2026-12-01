# Site Reliability Engineering

**Categoría:** Observabilidad, SRE y operación profesional
**Nivel:** avanzado
**Duración estimada:** 4 horas

---

## Objetivos de aprendizaje

Al finalizar este tema, el estudiante será capaz de:

- Definir SLIs, SLOs y SLAs y relacionarlos correctamente.
- Calcular y usar el presupuesto de error para priorizar trabajo.
- Reducir el *toil* mediante automatización y conducir postmortems sin culpa.

---

## 1. SLI, SLO y SLA

SRE aplica ingeniería de software a la operación. Su vocabulario central mide fiabilidad
de forma objetiva:

| Término | Definición | Ejemplo |
|---------|------------|---------|
| **SLI** | Indicador medido de la calidad del servicio | % de peticiones exitosas |
| **SLO** | Objetivo interno para ese indicador | 99.9% de éxito en 30 días |
| **SLA** | Compromiso contractual con el cliente | 99.5% o penalización |

Regla de oro: **SLA ≤ SLO**. El SLO interno debe ser más estricto que el contrato para
tener margen antes de incumplir legalmente.

Un SLI bien definido es una proporción de eventos buenos sobre eventos totales:

```text
SLI = (eventos buenos / eventos válidos) * 100

Ejemplo disponibilidad:
  buenos  = peticiones con código HTTP < 500
  válidos = todas las peticiones (excluyendo 4xx de cliente si aplica)

Ejemplo latencia:
  buenos  = peticiones servidas en < 300ms
  válidos = todas las peticiones
```

En PromQL:

```promql
# SLI de disponibilidad en 30 días
sum(rate(http_requests_total{status!~"5.."}[30d]))
  / sum(rate(http_requests_total[30d]))

# SLI de latencia: fracción bajo 300ms
sum(rate(http_request_duration_seconds_bucket{le="0.3"}[30d]))
  / sum(rate(http_request_duration_seconds_count[30d]))
```

---

## 2. Presupuesto de error

Si tu SLO es 99.9% en 30 días, tu **presupuesto de error** es el 0.1% restante:

```text
30 días = 43 200 minutos
99.9% SLO  ->  presupuesto de error = 43 200 * 0.001 = 43.2 min/mes
99.95% SLO ->  presupuesto = 21.6 min/mes
99.99% SLO ->  presupuesto = 4.3 min/mes
```

El presupuesto de error convierte "fiabilidad" en una moneda para decidir:

- **Con presupuesto disponible**: lanza features rápido, asume riesgo controlado.
- **Presupuesto agotado**: congela cambios riesgosos y prioriza estabilidad.

| % Disponibilidad | Tiempo caído/mes | Tipo de servicio |
|------------------|------------------|------------------|
| 99% | ~7h 18m | Interno / no crítico |
| 99.9% | ~43m | Estándar web |
| 99.95% | ~22m | Comercio importante |
| 99.99% | ~4m | Crítico / pagos |

Política de *error budget*: define umbrales accionables. Por ejemplo, si se consume el 50%
del presupuesto en la primera semana, se revisa la causa; al 100%, se bloquean despliegues
hasta recuperarse.

---

## 3. Toil, automatización y postmortems

### Toil

**Toil** es trabajo manual, repetitivo, automatizable y sin valor duradero (reiniciar
servicios a mano, rotar certificados manualmente, aprobar tickets triviales). La regla
habitual: si supera el **50% del tiempo** de un equipo, es un problema estructural.

Estrategia para reducirlo:

```text
1. Medir      -> registrar tareas repetitivas y su frecuencia
2. Priorizar  -> atacar lo de mayor frecuencia x coste
3. Automatizar-> scripts idempotentes, operadores, IaC, self-service
4. Validar    -> medir de nuevo y confirmar reducción
```

Automatización típica: aprovisionamiento con Terraform, autoescalado, rotación de
credenciales, runbooks ejecutables y pipelines que reemplazan pasos manuales.

### Postmortems sin culpa

Un postmortem es un análisis tras un incidente que busca **causas sistémicas**, no culpables.
Un buen postmortem contiene:

- **Resumen e impacto** (usuarios, duración, SLO afectado).
- **Línea de tiempo** de detección, respuesta y mitigación.
- **Causa raíz** y factores contribuyentes (técnicos, humanos, organizativos).
- **Acciones** concretas, con dueño y fecha, para prevenir recurrencia.
- **Lecciones** y detección temprana (¿por qué tardamos en detectar?).

Principio *blameless*: las personas actúan según la información y herramientas que tienen.
Si un humano cometió un error, el sistema permitió que ese error causara impacto. Se
corrige el sistema, no a la persona (sin ocultar responsabilidad de ejecución).

---

## Actividad práctica

- Define para una API un SLI de disponibilidad y otro de latencia, fija SLOs razonables y
  calcula el presupuesto de error mensual en minutos.
- Redacta un postmortem simulado de una caída de 12 minutos: línea de tiempo, causa raíz,
  tres acciones con dueño y cómo se habría detectado antes.

## Resumen

- SLI mide, SLO fija el objetivo interno, SLA es el contrato externo (SLA ≤ SLO).
- El presupuesto de error traduce el SLO en decisiones de riesgo y priorización.
- El toil debe medirse y automatizarse; superar el 50% del tiempo es señal de alarma.
- Los postmortems sin culpa buscan causas sistémicas y acciones con dueño.
- Fiabilidad es una disciplina de ingeniería, no solo de operación.

## Recursos recomendados

- Libro *Site Reliability Engineering* de Google (SLI/SLO, error budget, toil).
- Libro *The Site Reliability Workbook* de Google.
- Documentación de Google Cloud: *SRE fundamentals*.
- Guía pública de postmortems sin culpa (Etsy/Google SRE).
