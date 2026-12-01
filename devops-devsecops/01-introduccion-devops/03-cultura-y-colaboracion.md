# Cultura y colaboración

**Categoría:** Introducción a DevOps
**Nivel:** principiante
**Duración estimada:** 2 horas

---

## Objetivos de aprendizaje

Al finalizar este tema, el estudiante será capaz de:

- Comparar el modelo de silos con el de equipos colaborativos y explicar sus consecuencias.
- Aplicar el concepto de cultura *blameless* ante un incidente real o simulado.
- Reconocer los elementos de la psicología de seguridad y las comunidades de práctica.

---

## 1. De silos a equipos colaborativos

Un **silo** es una división organizativa que optimiza sus métricas locales aunque perjudique al conjunto. En TI los silos clásicos son desarrollo, operaciones, QA, seguridad y redes.

```text
Modelo en silos                    Modelo DevOps
┌───────┐ ┌───────┐                ┌─────────────────────────┐
│  Dev  │ │  Ops  │                │  Equipo de producto      │
│ (su   │ │ (sus  │                │  Dev + Ops + QA + Sec    │
│ métrica)│ │métricas)│              │  objetivo compartido     │
└───┬───┘ └───┬───┘                └─────────────────────────┘
    │  muro    │                     Un solo flujo de valor
    ▼          ▼                     Métricas compartidas
  conflictos, retrasos              Ownership end-to-end
```

Síntomas de silos: tickets que rebotan, "no es mi responsabilidad", despliegues que esperan aprobaciones de tres áreas y ausencia de visión de extremo a extremo.

### Cómo romper los silos

- **Objetivos compartidos**: que Dev y Ops midan las mismas cosas (disponibilidad *y* velocidad).
- **Equipos de producto** con ownership completo del ciclo de vida.
- **Rotación y *shadowing***: que un desarrollador pase una semana en guardia.
- **Canales abiertos** de comunicación y documentación accesible.

---

## 2. Cultura blameless (sin culpa)

La cultura *blameless* sostiene que **los errores son consecuencias de sistemas, no de personas malas**. Cuando ocurre un incidente, en lugar de buscar culpables se busca entender las causas.

> "Un incidente es una oportunidad de aprendizaje, no un juicio."

Comparación de enfoques:

| Enfoque con culpa | Enfoque blameless |
|-------------------|-------------------|
| "¿Quién rompió producción?" | "¿Qué permitió que esto llegara a producción?" |
| Miedo a reportar errores | Transparencia y reporte rápido |
| Se ocultan fallos | Se documentan y comparten |
| Se despide a alguien | Se corrige el proceso y el sistema |

### La post-mortem blameless

Estructura típica de una reunión posterior a un incidente:

1. **Timeline**: qué ocurrió y cuándo, sin nombres propios.
2. **Impacto**: usuarios afectados, duración, servicios caídos.
3. **Causa raíz**: los factores técnicos y organizativos que lo hicieron posible.
4. **Acciones**: mejoras concretas con responsable y fecha.

```text
Incidente ─► Detección ─► Mitigación ─► Post-mortem ─► Acciones ─► menos incidentes
                │                                         ▲
                └──────────── aprendizaje ────────────────┘
```

---

## 3. Comunicación efectiva

La colaboración requiere canales y rituales claros. Algunas prácticas:

- **Stand-ups diarios** cortos para sincronizar y detectar bloqueos.
- **Documentación viva** (runbooks, ADRs, wikis) en lugar de conocimiento tribal.
- **Chat de equipo** con canales por servicio, no por persona.
- **Feedback bidireccional**: revisión de código como conversación, no como juicio.

Un error común es confundir "comunicar mucho" con "comunicar bien". Mejor pocos mensajes con contexto y acción que un ruido constante.

---

## 4. Psicología de seguridad

La **seguridad psicológica** (concepto estudiado por Amy Edmondson y popularizado por Google con Project Aristotle) es la creencia compartida de que uno puede expresarse, preguntar o admitir un error sin ser castigado.

Señales de un equipo con seguridad psicológica:

- La gente admite "no lo sé" sin vergüenza.
- Se cuestionan decisiones sin miedo a represalias.
- Los errores se reportan temprano.
- Las ideas de los junior se escuchan.

Sin seguridad psicológica no hay cultura blameless real: la gente simplemente aprende a esconder los problemas.

---

## 5. Comunidades de práctica

Una **comunidad de práctica (CoP)** es un grupo de personas que comparten un interés y aprenden juntas de forma continua. En DevOps son clave para difundir conocimiento entre equipos.

Ejemplos:

- Guild de Kubernetes que se reúne cada dos semanas.
- Canal de #seguridad donde se comparten hallazgos.
- Sesiones de *lunch and learn* sobre nuevas herramientas.
- Repositorio interno de plantillas y buenas prácticas.

```text
Equipo A ──┐
Equipo B ──┼──► Comunidad de Práctica ──► conocimiento compartido
Equipo C ──┘         (guild / CoP)          menos duplicación
```

Las CoP reducen la dependencia de "gurús" y aceleran la adopción de estándares.

---

## Actividad práctica

- Simula una post-mortem blameless de un incidente ficticio ("el sitio estuvo caído dos horas por un despliegue"). Redacta el timeline y tres acciones de mejora sin mencionar culpables.
- Identifica tres comportamientos que en tu entorno reducirían la seguridad psicológica y propone una alternativa para cada uno.

## Resumen

- Los silos generan conflictos y retrasos; DevOps promueve ownership compartido.
- La cultura blameless busca causas sistémicas, no culpables.
- La comunicación efectiva se apoya en rituales y documentación viva.
- La seguridad psicológica es la base para que la gente reporte y aprenda.
- Las comunidades de práctica difunden conocimiento y estandarizan.

## Recursos recomendados

- *The Ideal Team Player* y materiales de Amy Edmondson sobre seguridad psicológica.
- *Site Reliability Engineering* (Google), capítulo de post-mortems blameless.
- Estudio Project Aristotle de Google sobre equipos efectivos.
- *The DevOps Handbook*, sección de cultura y aprendizaje.
