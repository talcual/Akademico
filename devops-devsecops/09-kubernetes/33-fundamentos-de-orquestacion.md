# Fundamentos de orquestación

**Categoría:** Kubernetes y orquestación de contenedores
**Nivel:** avanzado
**Duración estimada:** 3 horas

---

## Objetivos de aprendizaje

Al finalizar este tema, el estudiante será capaz de:

- Explicar por qué la orquestación de contenedores es necesaria en entornos con múltiples servicios y hosts.
- Describir el bucle de reconciliación y el concepto de estado deseado.
- Comparar Kubernetes con alternativas como Docker Swarm y HashiCorp Nomad.

---

## 1. Por qué orquestar contenedores

Ejecutar un contenedor con `docker run` es trivial. El problema aparece cuando tienes
decenas de servicios, varios hosts y tráfico variable. En ese punto necesitas responder
preguntas que Docker por sí solo no resuelve: ¿en qué máquina coloco cada contenedor?,
¿qué pasa si uno muere?, ¿cómo expongo el servicio?, ¿cómo escalo?, ¿dónde guardo la
configuración y los secretos?

La orquestación automatiza esas decisiones. Un orquestador es un sistema que **declara**
el estado que quieres y **converge** hacia él de forma continua.

| Tarea | Manual (`docker run`) | Con orquestador |
|-------|-----------------------|-----------------|
| Programar contenedores en hosts | A mano, SSH por máquina | Scheduler automático |
| Recuperación ante fallos | Reinicio manual | Auto-healing |
| Escalado | Crear/destruir a mano | Declarativo (réplicas) |
| Descubrimiento de servicios | IPs fijas | DNS interno + balanceo |
| Despliegues sin caída | Parar y arrancar | Rolling updates |
| Configuración y secretos | Variables sueltas | Objetos versionados |

Un ejemplo del enfoque manual, que no escala más allá de un laboratorio:

```bash
docker run -d --name api -p 8080:8080 mi-api:1.0
docker run -d --name db  -e POSTGRES_PASSWORD=secret postgres:16
```

Si el host cae, nadie vuelve a levantar esos contenedores. El orquestador sí, porque
observa el estado real y lo corrige.

---

## 2. Estado deseado, scheduler y reconciliación

El corazón de cualquier orquestador moderno es el **modelo de estado deseado**. Tú
describes *qué* quieres (por ejemplo, "3 réplicas de la API"), y el sistema se encarga
del *cómo*. Un **bucle de reconciliación** compara el estado deseado con el estado real
y ejecuta acciones para cerrar la diferencia.

```text
        +-------------------+        compara         +-------------------+
        |  ESTADO DESEADO   | <--------------------> |   ESTADO REAL     |
        |  (3 réplicas)     |                        |  (2 réplicas)     |
        +---------+---------+                        +---------+---------+
                  |                                              ^
                  |                    actúa                     |
                  +-------------------> [ crea 1 Pod ] ----------+
                             (reconciliación continua)
```

Este bucle nunca "termina": se repite cada pocos segundos. Si alguien borra un Pod,
el controlador lo recrea. Esa es la base del *auto-healing*.

El **scheduler** es el componente que decide *dónde* corre cada unidad de trabajo. Filtra
los nodos que cumplen los requisitos (CPU, memoria, etiquetas, afinidad) y puntúa los
candidatos para elegir el mejor. Los criterios típicos son:

- **Recursos disponibles**: no colocar un Pod de 2 GB en un nodo con 1 GB libre.
- **Restricciones (taints/tolerations, nodeSelector)**: evitar nodos reservados.
- **Afinidad y anti-afinidad**: acercar o separar cargas por rendimiento o alta disponibilidad.
- **Distribución**: repartir réplicas entre zonas para tolerar fallos.

Una declaración de estado deseado en Kubernetes luce así:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api
spec:
  replicas: 3
  selector:
    matchLabels:
      app: api
  template:
    metadata:
      labels:
        app: api
    spec:
      containers:
        - name: api
          image: mi-api:1.0
          resources:
            requests:
              cpu: 100m
              memory: 128Mi
```

Nadie le dice al scheduler "pon el Pod 2 en el nodo B". Solo declaramos "quiero 3" y
el sistema programa, ejecuta y reconcilia.

### Alternativas a Kubernetes

Kubernetes no es la única opción. La elección depende de complejidad, equipo y caso de uso.

| Orquestador | Fortalezas | Cuándo elegirlo |
|-------------|------------|-----------------|
| **Kubernetes** | Ecosistema enorme, portable, extensible (CRDs) | Estándar de facto, múltiples equipos, nube híbrida |
| **Docker Swarm** | Muy simple, integrado en Docker | Equipos pequeños, clústeres modestos |
| **HashiCorp Nomad** | Ligero, soporta contenedores y binarios, multi-región | Mezcla de cargas, entornos con infraestructura heterogénea |
| **Amazon ECS** | Gestionado, integración AWS | Todo el stack en AWS y poca necesidad de portabilidad |

La conclusión práctica: **si necesitas portabilidad, comunidad y un mercado de
operadores, Kubernetes gana**. Si buscas simplicidad extrema o cargas no contenedorizadas,
Nomad o Swarm pueden ser suficientes.

---

## Actividad práctica

- Levanta un contenedor manualmente con `docker run`, bórralo con `docker rm -f` y observa
  que nada lo recrea; documenta qué haría falta para automatizar la recuperación.
- Escribe un `Deployment` de 3 réplicas, elimina un Pod con `kubectl delete pod` y verifica
  con `kubectl get pods -w` cómo el controlador lo recrea (reconciliación en acción).

## Resumen

- La orquestación automatiza scheduling, recuperación, escalado y descubrimiento.
- El estado deseado + bucle de reconciliación es el modelo mental central.
- El scheduler decide dónde corre cada carga según recursos y restricciones.
- Kubernetes es el estándar, pero Swarm y Nomad son alternativas válidas según contexto.

## Recursos recomendados

- Documentación oficial de Kubernetes: concepto de *Controllers* y *Scheduling*.
- Documentación oficial de HashiCorp Nomad: *Nomad vs Kubernetes*.
- Documentación oficial de Docker: *Swarm mode*.
