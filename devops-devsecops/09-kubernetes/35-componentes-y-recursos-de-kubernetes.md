# Componentes y recursos de Kubernetes

**Categoría:** Kubernetes y orquestación de contenedores
**Nivel:** avanzado
**Duración estimada:** 4 horas

---

## Objetivos de aprendizaje

Al finalizar este tema, el estudiante será capaz de:

- Diferenciar los objetos fundamentales de Kubernetes y cuándo usar cada uno.
- Escribir manifiestos para Pods, Deployments, Services, ConfigMaps y Secrets.
- Exponer aplicaciones con Ingress y persistir datos con PV/PVC.

---

## 1. Cargas de trabajo: Pod y Deployment

No ejecutas contenedores "sueltos": ejecutas **Pods**, la unidad mínima programable que agrupa uno o más contenedores con red y almacenamiento compartidos.

| Recurso | Propósito | Efímero |
|---------|-----------|---------|
| **Pod** | Unidad mínima; uno o varios contenedores | Sí |
| **Deployment** | Gestiona réplicas y actualizaciones de Pods | No |
| **StatefulSet** | Pods con identidad y almacenamiento estable | No |
| **DaemonSet** | Un Pod por nodo (agentes, logging) | No |
| **Job / CronJob** | Tareas puntuales o programadas | Terminan |

Casi nunca creas Pods directamente; usas un **Deployment**, que los gestiona y recrea si el nodo falla.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata: { name: web, namespace: tienda }
spec:
  replicas: 3
  selector: { matchLabels: { app: web } }
  template:
    metadata: { labels: { app: web } }
    spec:
      containers:
        - name: web
          image: nginx:1.27
          envFrom: [{ configMapRef: { name: web-config } }]
```

---

## 2. Configuración: ConfigMaps y Secrets

Separa la configuración del código: los **ConfigMaps** guardan datos no sensibles y los **Secrets** datos sensibles (base64, no cifrados por defecto: usa cifrado en reposo y RBAC). Se crean con `kubectl create configmap web-config --from-literal=APP_ENV=prod`.

```yaml
apiVersion: v1
kind: Secret
metadata: { name: db-credentials, namespace: tienda }
type: Opaque
stringData:            # se codifica solo; evita pegar base64 a mano
  POSTGRES_USER: tienda
  POSTGRES_PASSWORD: "s3cr3t-cambiar"
```

Se consumen como variables con `valueFrom.secretKeyRef` o `configMapKeyRef`, o como archivos montados con `volumes`.

---

## 3. Exposición: Services e Ingress

Los Pods son efímeros y cambian de IP; un **Service** ofrece una IP y DNS estables con balanceo hacia los Pods que coinciden con su selector.

| Tipo de Service | Acceso | Uso típico |
|-----------------|--------|------------|
| **ClusterIP** | Solo interno | Comunicación entre servicios |
| **NodePort** | Puerto en cada nodo | Pruebas, acceso directo |
| **LoadBalancer** | Balanceador del cloud | Exposición pública gestionada |

```yaml
apiVersion: v1
kind: Service
metadata: { name: web, namespace: tienda }
spec:
  type: ClusterIP
  selector: { app: web }
  ports: [{ port: 80, targetPort: 80 }]
```

El **Ingress** enruta HTTP/HTTPS hacia Services por host y ruta. Requiere un *Ingress Controller* (por ejemplo, ingress-nginx) instalado en el clúster.

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata: { name: tienda, namespace: tienda }
spec:
  rules:
    - host: tienda.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend: { service: { name: web, port: { number: 80 } } }
```

El flujo es: `Internet -> Ingress Controller -> (host/path) -> Service web -> Pods web`.

---

## 4. Aislamiento y almacenamiento

**Namespaces** separan lógicamente equipos y entornos, permiten cuotas y RBAC; no aíslan red por sí solos (para eso, NetworkPolicies). Se crean con `kubectl create namespace tienda`.

Los contenedores son efímeros; para persistir datos se usa **PV** (almacenamiento real) y **PVC** (solicitud del usuario). El clúster enlaza el PVC con un PV compatible.

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata: { name: datos-db, namespace: tienda }
spec:
  accessModes: [ReadWriteOnce]
  resources: { requests: { storage: 10Gi } }
```

El PVC se monta declarando un `volumes` con `persistentVolumeClaim.claimName` y un `volumeMounts` con el `mountPath` dentro del contenedor.

| Concepto | Quién lo crea | Descripción |
|----------|---------------|-------------|
| PV | Admin / StorageClass | Recurso de almacenamiento físico |
| PVC | Desarrollador | Solicitud de almacenamiento |
| StorageClass | Admin | Aprovisionamiento dinámico |

---

## Actividad práctica

- Despliega un Deployment `web` con ConfigMap, expónlo con un Service `ClusterIP` y accede mediante `kubectl port-forward`.
- Crea un PVC, móntalo en un Pod, escribe un archivo, borra y recrea el Pod y confirma que el dato persiste.

## Resumen

- El Pod es la unidad mínima; Deployment/StatefulSet/DaemonSet lo gestionan.
- ConfigMaps y Secrets desacoplan configuración y credenciales del código.
- Services dan red estable; Ingress enruta HTTP por host y ruta.
- Namespaces organizan; PV/PVC persisten datos más allá del Pod.

## Recursos recomendados

- Documentación oficial de Kubernetes: *Workloads* y *Services and Networking*.
- Documentación oficial de Kubernetes: *Configuration* y *Storage*.
- Documentación de ingress-nginx: *Basic usage*.
