# Fundamentos de monitoreo

**Categoría:** Observabilidad, SRE y operación profesional
**Nivel:** avanzado
**Duración estimada:** 3 horas

---

## Objetivos de aprendizaje

Al finalizar este tema, el estudiante será capaz de:

- Distinguir métricas, logs y eventos y saber cuándo usar cada señal.
- Diseñar alertas útiles basadas en síntomas y SLIs, no en ruido.
- Construir dashboards accionables con Prometheus y Grafana.

---

## 1. Métricas, logs y alertas

**Monitorear** es responder con datos a "¿está sano el sistema y, si no, por qué?".
Tres señales cubren la mayoría de necesidades:

| Señal | Naturaleza | Fortaleza | Coste |
|-------|-----------|-----------|-------|
| **Métricas** | Series temporales numéricas | Agregación y tendencias baratas | Cardinalidad alta encarece |
| **Logs** | Eventos textuales | Detalle y contexto por evento | Volumen y almacenamiento |
| **Eventos/Trazas** | Flujos y causalidad | Depurar latencia entre servicios | Instrumentación |

Las métricas se consultan con un lenguaje de consulta. Prometheus usa **PromQL**:

```promql
# Tasa de peticiones por segundo en los últimos 5 minutos
sum(rate(http_requests_total[5m]))

# Porcentaje de respuestas 5xx
sum(rate(http_requests_total{status=~"5.."}[5m]))
  / sum(rate(http_requests_total[5m])) * 100
```

### Un panel no es un dashboard

Un buen dashboard responde preguntas concretas: ¿los usuarios están afectados?,
¿qué servicio falla?, ¿desde cuándo? Evita las "paredes de gráficos". Estructura por
niveles: salud global → servicios → instancia.

```text
+----------------------------------------------------+
|  SERVICIO     ERROR %   p95 LAT   RPS   SATURACIÓN |
|  checkout      0.4%      210ms   120    62%        |
|  pagos         0.1%      180ms    45    31%        |
|  catalogo      2.7%      980ms   310    88%  <-- ! |
+----------------------------------------------------+
```

### Alertas basadas en síntomas

Alerta cuando **el usuario sufre**, no cuando una métrica secundaria se mueve. Una alerta
de "CPU al 80%" sin impacto real genera fatiga. Prefiere: "tasa de error > 5% durante 5 min"
o "p95 de latencia > 1s durante 10 min".

```yaml
groups:
  - name: disponibilidad
    rules:
      - alert: ErroresAltos
        expr: |
          sum(rate(http_requests_total{status=~"5.."}[5m]))
            / sum(rate(http_requests_total[5m])) > 0.05
        for: 5m
        labels:
          severity: critical
        annotations:
          summary: "Más del 5% de errores 5xx"
          description: "El servicio {{ $labels.job }} supera el umbral de error."
```

---

## 2. El stack: Prometheus y Grafana

**Prometheus** recolecta métricas por *scraping* (pulls HTTP en `/metrics`) y las guarda
en su base de series temporales. **Grafana** consulta esas métricas y dibuja dashboards y
alertas visuales. Junto a **Alertmanager** se enrutan y agrupan notificaciones.

```text
Aplicación (exporter) --scrape /metrics--> Prometheus (TSDB)
                                                |
                    +---------------------------+------------------+
                    v                                              v
            Grafana (dashboards, PromQL)              Alertmanager -> Slack/PagerDuty
```

Configuración mínima de scrape:

```yaml
global:
  scrape_interval: 15s
scrape_configs:
  - job_name: "api"
    metrics_path: /metrics
    static_configs:
      - targets: ["api:8080"]
```

Buenas prácticas del stack:

- Instrumenta con **histogramas** para latencia (permite cuantiles) y **counters** para
  peticiones/errores; evita *labels* de alta cardinalidad (user_id, request_id).
- Define **retención** y grabación de reglas para consultas costosas.
- Usa **Alertmanager** para agrupar, silenciar e inhibir alertas relacionadas.
- Separa entornos y usa `external_labels` para identificar el clúster.

---

## 3. Del monitoreo reactivo al proactivo

Monitorear no es solo reaccionar. Combina:

- **Umbrales** para fallos claros (disco lleno, error rate alto).
- **Tendencias** para anticipar (crecimiento de disco, agotamiento de conexiones).
- **SLOs** (ver temas siguientes) para medir fiabilidad de forma objetiva.

Un error frecuente es medir solo "infraestructura" (CPU, RAM) y olvidar la **experiencia
del usuario** (latencia, errores, disponibilidad). Las métricas de recursos son causas;
las de negocio y latencia son efectos. Alerta sobre efectos, investiga con causas.

---

## Actividad práctica

- Instrumenta una API pequeña para exponer `/metrics` (counter de peticiones e histograma
  de latencia) y verifica que Prometheus la scrapea.
- Escribe una regla de alerta de tasa de error > 5% durante 5 minutos y pruébala forzando
  errores; visualiza el estado en Grafana y en Alertmanager.

## Resumen

- Métricas para tendencias y agregación; logs para detalle; trazas para causalidad.
- Alerta sobre síntomas que afectan al usuario, no sobre métricas internas ruidosas.
- Prometheus recolecta y consulta (PromQL); Grafana visualiza; Alertmanager notifica.
- Dashboards deben responder preguntas concretas, no acumular gráficos.

## Recursos recomendados

- Documentación oficial de Prometheus: *Getting started* y *Alerting rules*.
- Documentación oficial de Grafana: *Dashboards*.
- Documentación oficial de Alertmanager: *Configuration*.
- Libro *Site Reliability Engineering* de Google (capítulos de monitoreo).
