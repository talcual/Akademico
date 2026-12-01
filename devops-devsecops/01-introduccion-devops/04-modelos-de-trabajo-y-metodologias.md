# Modelos de trabajo y metodologías

**Categoría:** Introducción a DevOps
**Nivel:** principiante
**Duración estimada:** 2 horas

---

## Objetivos de aprendizaje

Al finalizar este tema, el estudiante será capaz de:

- Diferenciar Agile, Scrum, Kanban y Lean y saber cuándo aplicar cada uno.
- Explicar el concepto de flujo de valor y los desperdicios que lo frenan.
- Interpretar las cuatro métricas DORA para medir el rendimiento de entrega.

---

## 1. Agile, Scrum, Kanban y Lean

Estos términos se confunden a menudo. Conviene separarlos:

| Marco | Qué es | Foco |
|-------|--------|------|
| Agile | Filosofía y valores | Adaptación al cambio |
| Scrum | Marco con roles y sprints | Iteraciones fijas con inspección |
| Kanban | Método de flujo visual | Limitar WIP y flujo continuo |
| Lean | Filosofía de producción | Eliminar desperdicio |

### Scrum en una vista

Scrum organiza el trabajo en **sprints** (iteraciones de una a cuatro semanas) con tres roles (Product Owner, Scrum Master, Equipo) y ceremonias (planificación, daily, review, retrospectiva).

```text
Product Backlog ─► Sprint Backlog ─► [Sprint 2 semanas] ─► Incremento
     ▲                  │                   │                   │
     └──────── revision / feedback ◄────────┴──── review ◄───────┘
```

### Kanban en una vista

Kanban visualiza el flujo en un tablero con columnas y limita el trabajo en curso (WIP). No impone iteraciones: el trabajo fluye de forma continua.

```text
| Backlog | En progreso (WIP: 2) | En revisión | Hecho |
|---------|----------------------|-------------|-------|
|  Tarea5 | Tarea3, Tarea4       | Tarea2      | T1    |
```

| Criterio | Scrum | Kanban |
|----------|-------|--------|
| Iteraciones | Fijas (sprints) | Continuas |
| Rol de líder | Scrum Master | No obligatorio |
| Métrica clave | Velocidad | Lead time / cycle time |
| Ideal para | Productos nuevos | Soporte y operación |

---

## 2. Lean y el flujo de valor

Lean, heredado del Sistema de Producción Toyota, busca **maximizar el valor y eliminar el desperdicio**. Los siete desperdicios clásicos adaptados a software:

1. Trabajo parcialmente terminado (WIP).
2. Esperas y bloqueos.
3. Re-trabajo y defectos.
4. Cambio de contexto.
5. Sobre-producción (features no usadas).
6. Traspasos entre equipos.
7. Procesos innecesarios.

### Mapa de flujo de valor

Un **value stream map** muestra cuánto tiempo tarda una idea desde que se concibe hasta que llega al usuario, y dónde se pierde tiempo.

```text
Idea ─► Análisis ─► Dev ─► Pruebas ─► Deploy ─► Usuario
        2 días    5 días  3 días    1 día
        (espera)  (trabajo)(espera) (espera)
```

Si de 11 días solo 5 son trabajo real, el 55 % es espera: ahí está la mejora.

---

## 3. El flujo: lotes pequeños y límite de WIP

Dos principios transforman el rendimiento:

- **Lotes pequeños**: cambios reducidos son más fáciles de revisar, probar y revertir.
- **Límite de WIP**: terminar cosas vale más que empezar muchas.

```text
Sin límite WIP:   [A……][B…][C……]  → nada termina
Con límite WIP:   [A][B]          → A y B terminan pronto
```

La Ley de Little relaciona las variables del flujo:

```text
Lead Time = WIP / Throughput
```

Si tienes 10 tareas en curso y terminas 2 por día, el lead time promedio es 5 días. Reducir WIP mejora directamente el tiempo de entrega.

---

## 4. Métricas DORA

DORA (DevOps Research and Assessment) definió cuatro métricas que predicen el rendimiento de un equipo. Se dividen en **velocidad** y **estabilidad**.

| Métrica | Tipo | Qué mide |
|---------|------|----------|
| Deployment Frequency | Velocidad | Frecuencia de despliegues a producción |
| Lead Time for Changes | Velocidad | Tiempo de commit a producción |
| Change Failure Rate | Estabilidad | % de despliegues que causan fallo |
| Time to Restore (MTTR) | Estabilidad | Tiempo en recuperarse de un fallo |

Ejemplo de comparación:

| Nivel | Deploy freq. | Lead time | Change failure | MTTR |
|-------|--------------|-----------|----------------|------|
| Bajo | < 1/mes | > 1 mes | 15–30 % | > 1 semana |
| Medio | 1/semana | 1 semana | 10 % | 1 día |
| Alto | 1/día | < 1 día | 5 % | < 1 hora |
| Élite | múltiple/día | < 1 hora | < 5 % | < 1 hora |

Las métricas DORA no miden personas: miden el **sistema de entrega**. Sirven para identificar cuellos de botella objetivos.

---

## Actividad práctica

- Modela tu equipo actual como un tablero Kanban con límite de WIP y calcula el lead time usando la Ley de Little con datos ficticios.
- Estima las cuatro métricas DORA de un proyecto imaginario y clasifícalo en un nivel (bajo, medio, alto, élite).

## Resumen

- Agile es la filosofía; Scrum, Kanban y Lean son marcos concretos.
- Lean busca eliminar desperdicio y optimizar el flujo de valor.
- Lotes pequeños y WIP limitado mejoran el lead time (Ley de Little).
- Las cuatro métricas DORA miden velocidad y estabilidad del sistema de entrega.

## Recursos recomendados

- *Accelerate* (Forsgren, Humble, Kim) para métricas DORA.
- *Kanban* (David J. Anderson).
- *Scrum Guide* (Ken Schwaber y Jeff Sutherland).
- *Lean Software Development* (Mary y Tom Poppendieck).
