# Gestión de incidentes, continuidad y FinOps

**Categoría:** Observabilidad, SRE y operación profesional
**Nivel:** avanzado
**Duración estimada:** 4 horas

---

## Objetivos de aprendizaje

Al finalizar este tema, el estudiante será capaz de:

- Clasificar incidentes por severidad y coordinar una respuesta eficaz.
- Diseñar planes de continuidad y recuperación con RTO/RPO definidos.
- Aplicar prácticas de FinOps para optimizar el gasto cloud sin sacrificar fiabilidad.

---

## 1. Gestión de incidentes y on-call

Un **incidente** es una interrupción o degradación que afecta a usuarios. La respuesta debe
ser rápida, coordinada y sin ambigüedad de roles. La severidad se define por **impacto**,
no por la causa.

| Severidad | Impacto | Respuesta | Ejemplo |
|-----------|---------|-----------|---------|
| **SEV1** | Caída total o pérdida de datos | Inmediata, 24/7, todos manos | Checkout caído |
| **SEV2** | Degradación grave de función clave | Inmediata con guardia | Pagos lentos |
| **SEV3** | Impacto parcial con workaround | Horario laboral | Un país sin login |
| **SEV4** | Molestia menor | Backlog | Error cosmético |

Roles durante un incidente:

- **Incident Commander (IC)**: coordina, decide y comunica. No depura en paralelo.
- **Communication Lead**: actualiza a stakeholders con cadencia fija.
- **Subject Matter Experts**: investigan y proponen mitigaciones.
- **Scribe**: documenta la línea de tiempo en tiempo real.

### On-call

La guardia debe ser **sostenible**: rotaciones claras, paginación solo para lo accionable,
y seguimiento de la carga (páginas por turno). Si la guardia se quema, aumentan los errores.
Buenas prácticas: acuse de recibo, escalado automático, y **no** paginar por alertas que
no requieren acción inmediata.

---

## 2. Runbooks y continuidad (DR / RTO / RPO)

Un **runbook** es el procedimiento paso a paso para detectar, mitigar y recuperar. Debe ser
ejecutable bajo presión y versionado. Si existe un único experto que "sabe qué hacer",
tienes un riesgo.

```text
RUNBOOK: Base de datos primaria inaccesible
1. Confirmar alcance:  SELECT 1; / métricas de conexiones
2. Verificar estado del clúster (dashboard db-health)
3. Si primaria caída > 2 min -> iniciar failover:
     pg_ctl promote -D /var/lib/postgresql/data
4. Actualizar DNS/Service hacia nueva primaria
5. Validar escritura y monitorear errores 5 min
6. Abrir postmortem y registrar línea de tiempo
```

### Continuidad y desastres

Define objetivos de recuperación cuantificables:

| Métrica | Pregunta que responde | Ejemplo |
|---------|-----------------------|---------|
| **RTO** | ¿Cuánto puedo estar caído? | 1 hora |
| **RPO** | ¿Cuántos datos puedo perder? | 15 minutos |
| **MTTR** | ¿Cuánto tardo en recuperar? | objetivo de operación |
| **MTBF** | ¿Cuánto entre fallos? | indicador de estabilidad |

Estrategias de recuperación, de más barata a más cara:

```text
Backup & restore  ->  Pilot light  ->  Warm standby  ->  Multi-región activo-activo
   RTO/RPO altos        medio             bajo               mínimo
```

Prueba los planes (game days) y los backups: un backup no verificado no es un backup. Considera escenarios de caída de región, corrupción de datos, borrado accidental y ransomware.

---

## 3. FinOps: coste como disciplina

**FinOps** alinea ingeniería, finanzas y negocio para maximizar el valor del gasto cloud: no es solo recortar, es gastar en lo que aporta y eliminar desperdicio. Ciclo continuo: *Informar → Optimizar → Operar*.

Palancas de ahorro más efectivas:

| Palanca | Qué hace | Ahorro típico |
|---------|----------|---------------|
| **Rightsizing** | Ajustar tamaño a uso real | Alto |
| **Autoscaling** | Escalar con la demanda | Medio-alto |
| **Instancias reservadas / savings plans** | Compromiso a 1-3 años | Alto en cargas estables |
| **Spot / preemptible** | Capacidad sobrante barata | Muy alto (tolerante a fallos) |
| **Apagar no-producción** | Horarios laborales | Medio |
| **Etiquetado (tags)** | Atribuir coste por equipo/servicio | Habilitador |

El etiquetado es la base: sin `team`, `service`, `environment`, no puedes atribuir ni responsabilizar el gasto.

Ejemplo de control de coste en Kubernetes:

```yaml
# Cuota por namespace para evitar sorpresas
apiVersion: v1
kind: ResourceQuota
metadata:
  name: cuota-equipo
  namespace: tienda
spec:
  hard:
    requests.cpu: "10"
    requests.memory: 20Gi
    limits.cpu: "20"
    limits.memory: 40Gi
    persistentvolumeclaims: "10"
```

En AWS/GCP/Azure, revisa periódicamente *cost explorer*, recursos huérfanos (volúmenes e
IPs sin usar) y entornos de desarrollo encendidos 24/7. Combina FinOps con los SLOs: no
recortes fiabilidad por ahorrar céntimos en un servicio crítico.

---

## Actividad práctica

- Clasifica tres escenarios por severidad, asigna roles y redacta la primera comunicación
  al stakeholder para uno de ellos.
- Define RTO/RPO para dos servicios (uno crítico, uno interno), elige estrategia de DR y
  describe cómo verificarías que el plan funciona.
- Audita un namespace: identifica Pods sobredimensionados, recursos sin `limits` y aplica
  una `ResourceQuota` o recomendación de rightsizing.

## Resumen

- La severidad se define por impacto; los roles claros aceleran la respuesta.
- El on-call debe ser sostenible y paginar solo lo accionable.
- Runbooks ejecutables y DR probado con RTO/RPO explícitos reducen el tiempo de caída.
- Un backup no verificado no es un backup; prueba con game days.
- FinOps busca valor: rightsizing, autoscaling, compromisos y etiquetado responsable.

## Recursos recomendados

- Libro *Site Reliability Engineering* de Google (gestión de incidentes, on-call).
- Documentación de PagerDuty: *Incident Response*.
- Framework oficial de FinOps (FinOps Foundation).
- Documentación de AWS Well-Architected: pilares de fiabilidad y optimización de costes.
