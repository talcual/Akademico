# Observabilidad

**Categoría:** Observabilidad, SRE y operación profesional
**Nivel:** avanzado
**Duración estimada:** 4 horas

---

## Objetivos de aprendizaje

Al finalizar este tema, el estudiante será capaz de:

- Explicar los tres pilares de la observabilidad y cómo se complementan.
- Instrumentar servicios con OpenTelemetry y propagar contexto entre ellos.
- Usar trazas distribuidas y correlación para diagnosticar fallos complejos.

---

## 1. Los tres pilares

**Monitorear** responde preguntas que ya conoces. **Observar** permite responder preguntas
nuevas, incluso las que no anticipaste. Se apoya en tres pilares:

| Pilar | Responde | Ejemplo |
|-------|----------|---------|
| **Métricas** | ¿Cuánto y con qué tendencia? | p95 de latencia = 820ms |
| **Logs** | ¿Qué pasó exactamente? | `payment declined: card_expired` |
| **Trazas** | ¿Dónde se fue el tiempo? | 90% del tiempo en `inventory-service` |

Una métrica te dice *que* algo va mal, una traza te dice *dónde*, y un log te dice *por qué*.

```text
Usuario -> [API gateway] -> [checkout] -> [pagos] -> [banco externo]
             25ms            40ms          300ms        520ms  <-- cuello
```

Sin trazas, solo verías "checkout lento". Con trazas, identificas que la llamada al banco
externa consume 520ms.

---

## 2. Trazas distribuidas y contexto

Una **traza** modela una petición de extremo a extremo como un árbol de **spans**. Cada
span tiene: nombre, duración, atributos, estado, y un `trace_id` común. Los spans se
encadenan mediante `span_id` y `parent_span_id`.

```text
trace_id = 4bf92f3577b34da6
|
+-- span: GET /checkout          [0ms .. 905ms]  checkout
    |
    +-- span: GET /cart          [5ms .. 30ms]   checkout
    +-- span: POST /charge       [35ms .. 845ms] pagos
        |
        +-- span: HTTPS banco    [40ms .. 820ms] banco-externo  (ERROR)
```

**Propagación de contexto**: el `trace_id` viaja entre servicios por cabeceras HTTP
(normalmente W3C **traceparent**). Sin propagación, cada servicio crea una traza nueva y
pierdes la historia completa.

```text
traceparent: 00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01
             ^  ^                                ^                ^
          versión  trace-id                        parent-span-id  flags
```

### Muestreo

No se guardan todas las trazas (coste). Se aplica **sampling**:

- **Head-based**: se decide al inicio (simple, probabilístico; puede perder casos raros).
- **Tail-based**: se decide al final según el resultado (conserva errores y latencias altas).

---

## 3. OpenTelemetry y correlación

**OpenTelemetry (OTel)** es el estándar abierto y vendor-neutral para generar métricas,
logs y trazas con un solo SDK y protocolo (**OTLP**). Separa *instrumentación* de
*backend*: puedes cambiar de proveedor sin reescribir código.

```text
+--------------+   OTLP    +-------------------+        +------------------+
|  Servicio    | --------> | OTel Collector    | -----> | Backend (trazas, |
|  + SDK OTel  |           | (procesa/exporta) |        | métricas, logs)  |
+--------------+           +-------------------+        +------------------+
```

`otel-collector` centraliza recepción, procesamiento (batch, sampling, atributos) y
exportación a distintos backends. Es el patrón recomendado en producción.

Instrumentación mínima en Python con auto-instrumentación:

```bash
pip install opentelemetry-distro opentelemetry-exporter-otlp
opentelemetry-bootstrap -a install
OTEL_SERVICE_NAME=checkout \
OTEL_EXPORTER_OTLP_ENDPOINT=http://otel-collector:4317 \
opentelemetry-instrument python app.py
```

Variables clave del SDK:

```yaml
OTEL_SERVICE_NAME: "checkout"
OTEL_RESOURCE_ATTRIBUTES: "deployment.environment=prod,service.version=2.4.1"
OTEL_TRACES_SAMPLER: "parentbased_traceidratio"
OTEL_TRACES_SAMPLER_ARG: "0.1"
OTEL_EXPORTER_OTLP_ENDPOINT: "http://otel-collector:4317"
```

### Correlación: el pegamento

La observabilidad real ocurre al **correlacionar** señales:

- Incluye `trace_id` y `span_id` en cada línea de log (correlación logs ↔ trazas).
- Añade `trace_id` como *exemplar* en histogramas de métricas (métricas ↔ trazas).
- Propaga atributos comunes (`service.name`, `deployment.environment`, `version`).

Así puedes saltar de un pico de latencia en Grafana a la traza concreta y de ahí al log
exacto que explica el error. Sin correlación, tienes tres silos desconectados.

---

## Actividad práctica

- Instrumenta dos servicios que se llaman entre sí con OpenTelemetry, envía trazas a un
  OTel Collector y verifica que comparten el mismo `trace_id` en la vista de trazas.
- Inyecta un error en el servicio de aguas abajo y localízalo usando solo la traza;
  luego añade `trace_id` a los logs y encuentra la línea correspondiente.

## Resumen

- Métricas, logs y trazas responden preguntas distintas y se complementan.
- Las trazas distribuidas muestran dónde se consume el tiempo entre servicios.
- La propagación de contexto (W3C traceparent) es imprescindible para trazas completas.
- OpenTelemetry estandariza instrumentación y evita el lock-in del proveedor.
- Correlacionar señales (trace_id en logs y exemplars) convierte datos en diagnóstico.

## Recursos recomendados

- Documentación oficial de OpenTelemetry: *Concepts* y *Collector*.
- Especificación W3C *Trace Context*.
- Documentación de Grafana Tempo y Jaeger (backend de trazas).
- Libro *Observability Engineering* de Majors, Fong-Jones y Miranda.
