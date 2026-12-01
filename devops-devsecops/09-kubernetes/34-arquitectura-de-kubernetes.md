# Arquitectura de Kubernetes

**Categoría:** Kubernetes y orquestación de contenedores
**Nivel:** avanzado
**Duración estimada:** 3 horas

---

## Objetivos de aprendizaje

Al finalizar este tema, el estudiante será capaz de:

- Identificar los componentes del control plane y de los nodos de trabajo.
- Explicar el flujo de una petición desde `kubectl` hasta la ejecución de un Pod.
- Describir el rol de etcd, el API server, el scheduler y los controladores.

---

## 1. Vista general: control plane y nodos

Un clúster se divide en dos planos: el **control plane** (el "cerebro", que toma
decisiones) y los **nodos de trabajo** (donde corren las cargas). En producción el
control plane suele estar replicado; los nodos, escalados horizontalmente.

```text
+--------------------- CONTROL PLANE ---------------------+
|  API Server <--> etcd          Scheduler                |
|        ^                          |                     |
|        +------ Controller Manager +                     |
+--------------------------------------------------------+
           |  API: watch / reconciliación
+----------------+              +----------------+
|     NODO 1     |              |     NODO 2     |
|  kubelet       |              |  kubelet       |
|  kube-proxy    |              |  kube-proxy    |
|  runtime (CRI) |              |  runtime (CRI) |
+----------------+              +----------------+
```

Todos los componentes se comunican **a través del API server**; nadie habla directamente
con etcd salvo el propio API server. Esto centraliza autenticación, autorización y validación.

---

## 2. Componentes del control plane

### etcd

Almacén clave-valor distribuido y consistente (basado en Raft). Guarda **todo el estado
del clúster**: objetos, configuración y secretos. Es el componente más crítico: si pierdes
etcd sin respaldo, pierdes el clúster. Buenas prácticas: número impar de miembros (3 o 5),
backups periódicos y discos rápidos.

```bash
# Respaldo típico de etcd (en un nodo del control plane)
ETCDCTL_API=3 etcdctl snapshot save /backup/etcd-$(date +%F).db \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key
```

### kube-apiserver

Es la **puerta de entrada** al clúster. Expone una API REST que valida y persiste objetos
en etcd. Hace autenticación (quién eres), autorización (RBAC: qué puedes hacer) y control
de admisión (webhooks que mutan o validan recursos).

### kube-scheduler

Observa los Pods que aún no tienen nodo asignado y decide dónde ubicarlos, aplicando
filtros (recursos, taints, afinidad) y scoring. **No crea** el Pod: solo escribe la
asignación `spec.nodeName` para que el kubelet del nodo lo recoja.

### kube-controller-manager

Ejecuta múltiples controladores en un solo proceso: Deployments, ReplicaSets, Node,
Endpoints, ServiceAccount, etc. Cada uno vigila un tipo de recurso y reconcilia el
estado real hacia el deseado.

| Controlador | Función |
|-------------|---------|
| Deployment | Gestiona ReplicaSets y rolling updates |
| ReplicaSet | Mantiene el número de réplicas de un Pod |
| Node | Detecta nodos caídos y los marca `NotReady` |
| EndpointSlice | Mantiene las IPs de los Pods detrás de un Service |

---

## 3. Componentes de los nodos

### kubelet

Agente que corre en cada nodo. Recibe las asignaciones del control plane y garantiza que
los contenedores descritos en los Pods estén corriendo y sanos. Ejecuta *probes* y reporta
el estado del nodo y de los Pods por el API server.

### kube-proxy

Implementa las reglas de red de los Services (iptables o IPVS): traduce la IP virtual
del Service hacia los Pods reales detrás, repartiendo tráfico.

### Container runtime

El motor que realmente ejecuta contenedores (containerd o CRI-O). Kubernetes habla con él
mediante la interfaz **CRI** (Container Runtime Interface).

### Flujo completo de una petición

```text
kubectl apply  -> kube-apiserver (valida, autoriza, admite)
               -> etcd (persiste el objeto)
               -> controller-manager (crea ReplicaSet y Pods)
               -> scheduler (asigna cada Pod a un nodo)
               -> kubelet + runtime CRI (crea los contenedores)
```

Verificación práctica:

```bash
kubectl get nodes -o wide
kubectl get pods -n kube-system
kubectl cluster-info
```

---

## Actividad práctica

- Inspecciona los Pods de `kube-system` e identifica cada componente del ejemplo
  (`kube-apiserver`, `etcd`, `kube-scheduler`, `kube-controller-manager`, `kube-proxy`).
- Simula el flujo: crea un Deployment, observa con `kubectl get events` el orden
  *Scheduled → Pulling → Created → Started* y explica qué componente actúa en cada paso.

## Resumen

- El control plane (API server, etcd, scheduler, controller manager) decide y persiste.
- etcd es la fuente de verdad; sin respaldo, no hay clúster.
- El API server es el único punto de comunicación con el estado.
- En el nodo, kubelet ejecuta, kube-proxy enruta y el runtime materializa contenedores.

## Recursos recomendados

- Documentación oficial de Kubernetes: *Cluster Architecture* (kubernetes.io).
- Documentación oficial de Kubernetes: *etcd* y *kube-apiserver*.
- Documentación oficial de containerd: *CRI*.
