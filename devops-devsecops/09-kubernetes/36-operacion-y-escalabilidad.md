# Operación y escalabilidad

**Categoría:** Kubernetes y orquestación de contenedores
**Nivel:** avanzado
**Duración estimada:** 4 horas

---

## Objetivos de aprendizaje

Al finalizar este tema, el estudiante será capaz de:

- Configurar requests/limits y probes para cargas resilientes.
- Aplicar escalado horizontal (HPA) y vertical (VPA) según la demanda.
- Gestionar despliegues con rolling updates y empaquetar aplicaciones con Helm.

---

## 1. Recursos, QoS y probes

Kubernetes programa Pods según `requests` (mínimo garantizado) y los limita con `limits`
(máximo permitido). Una mala configuración provoca *OOMKilled* o nodos sobrecargados.

```yaml
resources:
  requests: { cpu: 250m, memory: 256Mi }   # lo que el scheduler reserva
  limits:   { cpu: "1", memory: 512Mi }    # techo de consumo
```

La combinación define la **clase de QoS**:

| QoS | Condición | Bajo presión |
|-----|-----------|--------------|
| **Guaranteed** | requests == limits | Última en desalojarse |
| **Burstable** | requests < limits | Desalojo intermedio |
| **BestEffort** | Sin requests ni limits | Primera en desalojarse |

### Probes: salud real vs. aparente

- **livenessProbe**: si falla, el contenedor se reinicia.
- **readinessProbe**: si falla, se deja de enviar tráfico (no se reinicia).
- **startupProbe**: da tiempo de arranque a apps lentas antes de las otras probes.

```yaml
livenessProbe:
  httpGet: { path: /healthz, port: 8080 }
  initialDelaySeconds: 10
readinessProbe:
  httpGet: { path: /ready, port: 8080 }
startupProbe:
  httpGet: { path: /healthz, port: 8080 }
  failureThreshold: 30
```

Error común: usar la misma ruta para liveness y readiness. La liveness indica "proceso sano"; la readiness, "puedo recibir tráfico".

---

## 2. Escalabilidad: HPA y VPA

El **HorizontalPodAutoscaler (HPA)** ajusta el número de réplicas según métricas (CPU,
memoria o métricas custom vía Metrics Server / KEDA).

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata: { name: web, namespace: tienda }
spec:
  scaleTargetRef: { apiVersion: apps/v1, kind: Deployment, name: web }
  minReplicas: 2
  maxReplicas: 10
  metrics:
    - type: Resource
      resource:
        name: cpu
        target: { type: Utilization, averageUtilization: 70 }
```

El **VerticalPodAutoscaler (VPA)** ajusta requests/limits según uso real. Sirve para
dimensionar, pero puede requerir reinicios. **No combines HPA y VPA sobre la misma
métrica**: se pelearían. HPA escala con la carga entre `minReplicas` y `maxReplicas`;
VPA recalibra requests (prueba primero en modo "Off").

HPA requiere el **Metrics Server**; para métricas de negocio (cola, latencia) usa adaptadores como Prometheus Adapter o KEDA.

---

## 3. Despliegues seguros y empaquetado

### Rolling updates

El Deployment actualiza Pods gradualmente sin caída, controlado por `maxSurge` y `maxUnavailable`. `maxUnavailable: 0` garantiza no bajar de la capacidad deseada.

```yaml
strategy:
  type: RollingUpdate
  rollingUpdate: { maxSurge: 1, maxUnavailable: 0 }
```

```bash
kubectl set image deployment/web web=nginx:1.28 -n tienda
kubectl rollout status deployment/web -n tienda
kubectl rollout undo deployment/web -n tienda
```

### Operadores

Un **Operador** extiende Kubernetes con CRDs + un controlador que codifica conocimiento
operativo (backups, failover, upgrades). Ejemplos: Prometheus Operator, CloudNativePG,
cert-manager. Declaras un recurso (p. ej. un clúster de PostgreSQL) y el operador gestiona
el ciclo de vida.

### Helm

**Helm** es el gestor de paquetes de Kubernetes. Empaqueta manifiestos en *charts* con
plantillas y valores, facilitando instalar y versionar aplicaciones.

```bash
helm repo add bitnami https://charts.bitnami.com/bitnami
helm install mi-db bitnami/postgresql -n tienda --create-namespace
helm upgrade mi-db bitnami/postgresql -n tienda -f values.yaml
helm rollback mi-db 1 -n tienda
```

Un chart contiene `Chart.yaml` (metadatos), `values.yaml` (valores por defecto) y `templates/` con plantillas `{{ .Values... }}`.

---

## Actividad práctica

- Añade liveness/readiness probes a un Deployment y comprueba con `kubectl describe pod`
  cómo un endpoint roto reinicia o saca del balanceo al Pod.
- Configura un HPA sobre CPU, genera carga con un Pod `busybox` (`wget` en bucle) y observa
  el escalado con `kubectl get hpa -w`.
- Instala un chart de Helm en un namespace, personaliza `values.yaml` y ejecuta un rollback.

## Resumen

- Requests/limits y QoS determinan programación y comportamiento bajo presión.
- Liveness reinicia, readiness saca de tráfico, startup protege el arranque.
- HPA escala réplicas; VPA dimensiona recursos; no los mezcles en la misma métrica.
- Rolling updates y Helm permiten desplegar y revertir de forma controlada.
- Los operadores codifican operación experta como código declarativo.

## Recursos recomendados

- Documentación oficial de Kubernetes: *Horizontal Pod Autoscaling* y *Pod Lifecycle*.
- Documentación oficial de Kubernetes: *Deployments* (rolling updates).
- Documentación oficial de Helm: *Charts*.
- Documentación del Prometheus Operator y de KEDA.
