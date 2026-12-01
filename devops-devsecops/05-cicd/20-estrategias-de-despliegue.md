# Estrategias de despliegue

**Categoría:** Integración y entrega continua (CI/CD)
**Nivel:** intermedio
**Duración estimada:** 3 horas

---

## Objetivos de aprendizaje

Al finalizar este tema, el estudiante será capaz de:

- Comparar las estrategias blue-green, canary y rolling y elegir la adecuada.
- Implementar feature flags para desacoplar despliegue de liberación.
- Diseñar un plan de rollback seguro y rápido.

---

## 1. Por qué importa la estrategia de despliegue

Desplegar no es solo "subir el código". La estrategia define **cómo** el nuevo código reemplaza al viejo y, sobre todo, **cómo se limita el impacto** si algo falla. El objetivo es reducir el radio de explosión y poder revertir en segundos.

Toda estrategia busca tres cosas: cero tiempo de inactividad, capacidad de rollback y validación progresiva con tráfico real.

---

## 2. Blue-green

Se mantienen dos entornos idénticos: **blue** (versión actual en producción) y **green** (versión nueva). El tráfico se cambia de golpe de blue a green mediante el balanceador.

```text
         ┌──────────────┐
 usuarios│ Load Balancer│
 ───────▶└──────┬───────┘
                │ 100 %
          ┌─────▼─────┐        ┌───────────┐
          │  BLUE     │        │  GREEN    │
          │  v1 (live)│        │  v2 (idle)│
          └───────────┘        └───────────┘
   tras validar: el LB apunta al GREEN; BLUE queda como rollback instantáneo
```

| Ventaja | Desventaja |
|---------|------------|
| Rollback inmediato (volver a blue) | Duplica el coste de infraestructura |
| Validación de green antes del corte | Cambio de golpe, no gradual |
| Cero downtime | Complicado con esquemas de BD compartidos |

---

## 3. Canary (canario)

Se envía una fracción pequeña del tráfico (por ejemplo, 5 %) a la versión nueva. Se monitorizan métricas; si son sanas, se incrementa el porcentaje de forma gradual hasta el 100 %.

```text
 tráfico ──┬── 95 % ──▶ v1 (estable)
           └──  5 % ──▶ v2 (canario)   ← se observa error rate y latencia
                        5% → 25% → 50% → 100% si las métricas son buenas
```

Es ideal para detectar regresiones con usuarios reales sin exponerlos todos. Requiere **métricas fiables** y automatización para decidir la promoción o el aborto.

---

## 4. Rolling (despliegue progresivo por lotes)

Se reemplazan instancias de una en una (o en lotes), manteniendo el resto sirviendo tráfico. Es el modelo por defecto de Kubernetes.

```yaml
# Deployment de Kubernetes con estrategia RollingUpdate
spec:
  replicas: 4
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 1   # cuántas pueden estar caídas
      maxSurge: 1         # cuántas extra se crean durante la transición
```

| Estrategia | Velocidad de corte | Coste extra | Rollback | Ideal para |
|------------|--------------------|-------------|----------|------------|
| Blue-green | Instantáneo | Alto (2x) | Inmediato | Apps con cambios grandes |
| Canary | Gradual | Bajo | Rápido | Detección fina con métricas |
| Rolling | Por lotes | Bajo | Medio | Servicios stateless en K8s |

---

## 5. Feature flags: desacoplar despliegue de liberación

Un **feature flag** (o toggle) permite activar o desactivar funcionalidad sin desplegar. Así el código puede estar en producción pero oculto, y liberarse después de forma controlada.

```yaml
# Configuración conceptual de flags
features:
  nuevo_checkout: false
  modo_oscuro: true
  rollout_nuevo_motor: 10%   # porcentaje de usuarios
```

Beneficios:

- **Despliegue ≠ liberación**: el código llega a producción apagado.
- **Rollback sin redeploy**: se apaga el flag y listo.
- **Pruebas A/B** y activación por segmento de usuarios.

Cuidado con la **deuda de flags**: elimina los flags obsoletos; si no, el código se llena de condicionales muertas.

---

## 6. Rollback: el plan que siempre debes tener

Ninguna estrategia está completa sin un rollback probado. Hay tres formas:

| Tipo | Cómo funciona | Cuándo usar |
|------|---------------|-------------|
| Reversión de artefacto | Redesplegar la versión anterior | Fallo de la nueva versión |
| Rollback de infraestructura | Volver a la revisión previa (blue, IaC) | Cambio de config/infra |
| Apagado de flag | Desactivar funcionalidad | Bug acotado a una feature |

```bash
# Rollback de Kubernetes a la revisión anterior
kubectl rollout undo deployment/mi-app
kubectl rollout status deployment/mi-app
```

**Requisito crítico:** las migraciones de base de datos deben ser **compatibles hacia atrás** (expand-contract), para que la versión vieja siga funcionando durante el rollback.

---

## Actividad práctica

- Diseña un despliegue canary con porcentajes 5 → 25 → 100 % y define qué métricas (error rate, latencia p95) provocarían abortar.
- Implementa un feature flag que active una función nueva y demuestra cómo revertirla sin redesplegar.

## Resumen

- Blue-green cambia de golpe con rollback instantáneo; canary y rolling reducen el riesgo de forma gradual.
- Los feature flags separan despliegue de liberación y permiten rollback sin redeploy.
- Todo despliegue necesita un rollback probado y migraciones compatibles hacia atrás.

## Recursos recomendados

- Documentación oficial de Kubernetes ("Deployments", "RollingUpdate").
- Libro *Continuous Delivery* de Jez Humble y David Farley (capítulo de patrones de despliegue).
- Documentación oficial de Martin Fowler sobre "Blue-Green Deployment", "Canary Release" y "Feature Toggles".
