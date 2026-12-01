# Fundamentos de CI/CD

**Categoría:** Integración y entrega continua (CI/CD)
**Nivel:** principiante
**Duración estimada:** 3 horas

---

## Objetivos de aprendizaje

Al finalizar este tema, el estudiante será capaz de:

- Diferenciar con precisión integración continua, entrega continua y despliegue continuo.
- Explicar los beneficios técnicos y organizacionales de adoptar CI/CD.
- Identificar las etapas de un flujo típico de CI/CD y las herramientas asociadas.

---

## 1. ¿Qué es la integración continua (CI)?

La **integración continua** es la práctica de integrar el trabajo de todos los desarrolladores en una rama compartida varias veces al día. Cada integración dispara automáticamente una compilación y una batería de pruebas, de modo que los conflictos y errores se detectan en minutos, no en semanas.

Antes de CI, el clásico "merge hell": varias personas trabajaban aisladas durante días y al fusionar aparecían decenas de conflictos. CI reduce el tamaño del cambio y, por tanto, el riesgo.

Un flujo de CI mínimo hace esto por cada `push`:

1. Descargar el código del repositorio.
2. Instalar dependencias.
3. Compilar o empaquetar.
4. Ejecutar pruebas unitarias y de integración.
5. Publicar el resultado (artefacto) y notificar.

```bash
# Ejemplo local que simula lo que haría un pipeline de CI
git clone https://example.com/mi-app.git
cd mi-app
npm ci              # instalación reproducible desde el lockfile
npm run build       # compilación
npm test            # pruebas automatizadas
```

La regla de oro: **si rompes la build, la arreglas o la reviertes de inmediato**. La rama principal siempre debe estar en estado desplegable.

---

## 2. Entrega continua vs. despliegue continuo

Estos dos conceptos se confunden con frecuencia. La diferencia está en el **último paso**.

| Práctica | ¿Automatiza hasta producción? | ¿Quién decide el despliegue? | Resultado |
|----------|-------------------------------|------------------------------|-----------|
| Integración continua | No (solo valida) | — | Código probado e integrado |
| Entrega continua | Prepara todo, pero no ejecuta | Una persona pulsa "deploy" | Listo para producción, decisión humana |
| Despliegue continuo | Sí, automático | Nadie (o política automática) | Cada cambio válido llega a producción |

En **entrega continua** el artefacto está siempre listo y verificado; solo falta la aprobación manual. En **despliegue continuo** ese botón desaparece: si todas las puertas de calidad pasan, el cambio va a producción sin intervención humana.

```text
CI            →  build + test            (cada push)
Entrega cont. →  ... + deploy a staging   (cada push)
              →  [aprobación humana]
              →  deploy a producción
Despliegue c. →  ... + deploy a producción (automático, sin aprobación)
```

---

## 3. Beneficios de CI/CD

Adoptar CI/CD no es solo "automatizar comandos"; cambia la economía del desarrollo.

| Beneficio | Antes | Con CI/CD |
|-----------|-------|-----------|
| Detección de errores | Días o semanas después | Minutos después del push |
| Frecuencia de releases | Trimestral | Diaria o por hora |
| Tamaño de los cambios | Grandes y arriesgados | Pequeños y reversibles |
| Tiempo de recuperación | Horas | Minutos (rollback rápido) |
| Confianza del equipo | Baja | Alta, respaldada por pruebas |

Beneficios clave a recordar:

- **Feedback rápido**: menos tiempo entre escribir un error y descubrirlo.
- **Menor riesgo**: cambios pequeños son más fáciles de entender y revertir.
- **Reproducibilidad**: el pipeline ejecuta siempre los mismos pasos.
- **Liberación de tiempo**: la gente deja de hacer tareas manuales repetitivas.

---

## 4. Métricas que importan: las cuatro claves DORA

El estado de CI/CD se mide con las métricas del grupo de investigación DORA:

| Métrica | Qué mide | Dirección deseada |
|---------|----------|-------------------|
| Lead time for changes | Tiempo del commit al despliegue | Menor |
| Deployment frequency | Frecuencia de despliegues | Mayor |
| Change failure rate | % de despliegues que causan incidentes | Menor |
| Time to restore service | Tiempo para recuperarse de un fallo | Menor |

Estas cuatro métricas describen **velocidad** (las dos primeras) y **estabilidad** (las dos últimas). Un buen sistema CI/CD mejora ambas a la vez.

---

## 5. Antipatrones comunes

- **Pipeline que solo compila**: si no hay pruebas reales, CI no aporta valor.
- **Pruebas lentas o inestables**: un pipeline de 40 minutos o con tests "flaky" hace que el equipo lo ignore.
- **Rama principal rota durante días**: rompe el contrato de CI.
- **Despliegues manuales escondidos**: automatizar la build pero desplegar a mano anula gran parte del beneficio.

---

## Actividad práctica

- Toma un proyecto pequeño propio y escribe en un archivo `pipeline.md` las 5 etapas que ejecutarías en cada push, indicando qué comando concreto usarías en cada una.
- Clasifica tres flujos reales (por ejemplo, un blog estático, una API y una app móvil) como "solo CI", "entrega continua" o "despliegue continuo", y justifica la elección.

## Resumen

- CI integra y valida cada cambio automáticamente; la entrega y el despliegue continuos extienden la automatización hacia producción.
- La diferencia clave entre entrega y despliegue continuo es si el paso final a producción requiere aprobación humana.
- Los beneficios se miden con las cuatro métricas DORA: velocidad y estabilidad mejoran juntas.

## Recursos recomendados

- Libro *Continuous Delivery* de Jez Humble y David Farley.
- Libro *Accelerate* de Nicole Forsgren, Jez Humble y Gene Kim.
- Informe anual "State of DevOps" del proyecto DORA.
- Documentación oficial de GitHub Actions (sección "Understanding GitHub Actions").
