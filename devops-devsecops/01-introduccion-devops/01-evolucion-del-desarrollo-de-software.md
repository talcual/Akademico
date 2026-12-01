# Evolución del desarrollo de software

**Categoría:** Introducción a DevOps
**Nivel:** principiante
**Duración estimada:** 2 horas

---

## Objetivos de aprendizaje

Al finalizar este tema, el estudiante será capaz de:

- Explicar cómo evolucionó el desarrollo de software desde el modelo en cascada hasta las prácticas ágiles y DevOps.
- Identificar los problemas estructurales del modelo waterfall y por qué apareció DevOps como respuesta.
- Relacionar los hitos históricos clave con los principios que hoy sostienen la cultura DevOps.

---

## 1. El modelo en cascada (waterfall)

El desarrollo en cascada, popularizado en los años 70, organiza el proyecto en fases secuenciales: cada etapa debe completarse antes de iniciar la siguiente. Es un enfoque "predictivo": se asume que los requisitos se conocen por completo al inicio.

```text
Requisitos ──► Diseño ──► Implementación ──► Pruebas ──► Despliegue ──► Mantenimiento
   (meses)      (meses)        (meses)          (meses)      (semanas)
```

Características principales:

- Documentación exhaustiva como contrato entre equipos.
- Los equipos de desarrollo y operaciones trabajan separados.
- El feedback del usuario llega tarde, normalmente en producción.
- Cambiar algo a mitad del proyecto es caro y lento.

### Problemas del waterfall en la práctica

| Problema | Consecuencia |
|----------|--------------|
| Requisitos congelados al inicio | Se construye algo que el usuario ya no necesita |
| Integración al final | Defectos descubiertos tarde y caros |
| Equipos aislados | "Funciona en mi máquina" y culpas cruzadas |
| Releases espaciados | Riesgo alto en cada despliegue |
| Sin feedback rápido | Poca capacidad de adaptación |

---

## 2. La llegada de lo ágil

En 2001, diecisiete profesionales publicaron el **Manifiesto Ágil**, que prioriza:

- Individuos e interacciones sobre procesos y herramientas.
- Software funcionando sobre documentación exhaustiva.
- Colaboración con el cliente sobre negociación de contratos.
- Responder al cambio sobre seguir un plan.

Metodologías como **Scrum**, **Kanban** y **XP** (Extreme Programming) materializaron estas ideas con iteraciones cortas (sprints), entregas incrementales y feedback continuo. El software pasó de entregarse cada año a entregarse cada dos semanas.

Sin embargo, lo ágil resolvió el problema del **desarrollo**, pero no el de la **entrega**. Los equipos seguían lanzando "por encima del muro" a operaciones, que desplegaba manualmente, con miedo y sin automatización.

---

## 3. El muro del desarrollo y operaciones

El conflicto clásico se resume así:

```text
┌──────────────┐        ┌────────────────┐
│  Desarrollo  │        │   Operaciones  │
│              │        │                │
│ "Queremos    │  muro  │ "Queremos      │
│  cambiar"    │ ─────► │  estabilidad"  │
│              │        │                │
│ Métrica:     │        │ Métrica:       │
│ velocidad    │        │ uptime         │
└──────────────┘        └────────────────┘
```

- **Desarrollo** mide el cambio: nuevas funcionalidades, iteraciones.
- **Operaciones** mide la estabilidad: disponibilidad, cero incidentes.

Estas métricas opuestas generan fricción: los desarrolladores "tiran código por el muro" y los de operaciones se convierten en bomberos que apagan incendios cada viernes. La consecuencia es lentitud, errores repetidos y burnout.

---

## 4. El nacimiento de DevOps

En 2009, en la conferencia O'Reilly Velocity, Patrick Debois y Andrew Shafer acuñaron el término **DevOps** como fusión cultural y técnica de desarrollo y operaciones. La idea central: **romper el muro**, compartir responsabilidad sobre el ciclo de vida completo y automatizar el camino desde el commit hasta producción.

Hitos que aceleraron el movimiento:

| Año | Hito | Aporte |
|-----|------|--------|
| 2006 | AWS lanza EC2 | Infraestructura como servicio, elástica |
| 2009 | Nace el término DevOps | Marco cultural |
| 2010 | Se publica el primer "Estado de DevOps" | Métricas comunes |
| 2013 | Docker populariza contenedores | Portabilidad y consistencia |
| 2014 | Kubernetes se abre al público | Orquestación estándar |
| 2018 | DORA publica "Accelerate" | Métricas de rendimiento de software |

### La clave: entregar rápido *y* estable

DevOps demuestra que velocidad y estabilidad no son opuestas. Los equipos de alto rendimiento despliegan **más frecuente** y a la vez tienen **menos fallos**, gracias a la automatización, la observabilidad y la cultura de responsabilidad compartida.

```text
   Antes (muro)                Después (DevOps)
   
   Dev ──► Ops                 Dev ◄──► Ops
   lento, frágil               rápido, seguro
   releases trimestrales       varios al día
   alta tasa de fallo          bajo índice de fallos
```

---

## Actividad práctica

- Dibuja el flujo waterfall de un proyecto ficticio (por ejemplo, una app de reservas) y señala en qué fase aparecerían los tres problemas más costosos.
- Investiga el Manifiesto Ágil y escribe con tus palabras qué principio te parece más difícil de aplicar en una empresa real y por qué.

## Resumen

- El waterfall optimiza la predicción pero falla ante el cambio y la integración tardía.
- Lo ágil aceleró el desarrollo, pero dejó intacto el problema de la entrega.
- DevOps nace en 2009 para unir desarrollo y operaciones con automatización y responsabilidad compartida.
- Velocidad y estabilidad no son enemigas: los equipos DevOps logran ambas.

## Recursos recomendados

- *The Phoenix Project* (Gene Kim, Kevin Behr, George Spafford).
- *The DevOps Handbook* (Gene Kim, Jez Humble, Patrick Debois, John Willis).
- Manifiesto Ágil y sus doce principios (sitio oficial agilemanifesto.org).
- Documentación de AWS sobre historia de la computación en la nube.
