# Ingeniería de software y SDLC

**Categoría:** Ciclo de vida del software y fundamentos tecnológicos
**Nivel:** principiante
**Duración estimada:** 3 horas

---

## Objetivos de aprendizaje

Al finalizar este tema, el estudiante será capaz de:

- Describir las fases del ciclo de vida del desarrollo de software (SDLC).
- Comparar los modelos predictivos e iterativos y elegir uno según el contexto.
- Explicar cómo se gestionan requisitos y calidad dentro del SDLC.

---

## 1. ¿Qué es el SDLC?

El **SDLC** (Software Development Life Cycle) es el marco que describe las etapas por las que pasa un sistema de software desde su concepción hasta su retiro. No es un capricho académico: es la base para planificar, estimar y controlar la calidad.

Fases clásicas:

```text
1. Requisitos ─► 2. Diseño ─► 3. Implementación ─► 4. Pruebas
       ▲                                                  │
       │                                                  ▼
   7. Retiro ◄─ 6. Mantenimiento ◄───────────────── 5. Despliegue
```

| Fase | Entregable | Pregunta que responde |
|------|------------|-----------------------|
| Requisitos | Especificación | ¿Qué debe hacer el sistema? |
| Diseño | Arquitectura, modelos | ¿Cómo lo vamos a construir? |
| Implementación | Código fuente | Construcción real |
| Pruebas | Reportes de calidad | ¿Funciona como se espera? |
| Despliegue | Sistema en producción | ¿Cómo llega al usuario? |
| Mantenimiento | Parches y mejoras | ¿Cómo se mantiene sano? |
| Retiro | Plan de desmantelamiento | ¿Cómo se apaga? |

---

## 2. Modelos de SDLC

No existe un modelo único. La elección depende del riesgo, la estabilidad de los requisitos y la cultura del equipo.

| Modelo | Cuándo usarlo | Riesgo |
|--------|---------------|--------|
| Cascada | Requisitos estables, contratos fijos | Alto ante cambios |
| Iterativo | Requisitos parciales, feedback necesario | Gestión de iteraciones |
| Incremental | Entrega por módulos | Integración compleja |
| Espiral | Proyectos grandes con alto riesgo | Costoso de gestionar |
| Ágil | Cambio constante, producto digital | Requiere disciplina |
| DevOps | Entrega continua a escala | Requiere automatización |

Vista comparativa del ciclo de feedback:

```text
Cascada:  [==== año ====] ─► feedback al final
Ágil:     [sprint][sprint][sprint] ─► feedback cada 2 semanas
DevOps:   [día][día][día][día] ─► feedback continuo
```

A mayor frecuencia de feedback, menor costo de corregir errores.

---

## 3. Ingeniería de requisitos

Un requisito mal entendido es el defecto más caro: se descubre tarde y obliga a rehacer. Se distinguen dos tipos:

- **Requisitos funcionales**: qué hace el sistema ("el usuario puede recuperar su contraseña").
- **Requisitos no funcionales**: cómo lo hace ("la búsqueda responde en menos de 200 ms").

Buenas prácticas: escribir requisitos **verificables** (medibles, no ambiguos), usar **historias de usuario** con criterios de aceptación, involucrar al usuario en la validación temprana y versionar los requisitos como el código.

```text
Historia: "Como cliente quiero filtrar productos por precio
para encontrar opciones dentro de mi presupuesto."

Criterio de aceptación:
  - Dado un rango, la lista solo muestra productos en ese rango.
  - El filtro responde en < 500 ms.
```

---

## 4. Calidad y pruebas

La calidad no se "agrega al final": se construye con prevención y verificación continua. La pirámide de pruebas orienta el esfuerzo:

```text
        /\        Pruebas E2E (pocas, lentas, caras)
       /  \
      /────\      Pruebas de integración (algunas)
     /      \
    /────────\    Pruebas unitarias (muchas, rápidas, baratas)
```

| Nivel | Qué verifica | Velocidad |
|-------|--------------|-----------|
| Unitarias | Una función o clase aislada | Milisegundos |
| Integración | Interacción entre componentes | Segundos |
| E2E | Flujo completo de usuario | Minutos |
| No funcionales | Rendimiento, seguridad | Variable |

Otros conceptos relevantes: **cobertura** (código ejercitado por pruebas, no garantía por sí sola), **code review** (revisión por pares), **análisis estático** (linters, SAST) y **Definition of Done** (criterio acordado de terminado).

---

## 5. El SDLC en un mundo DevOps

En DevOps, las fases se **solapan** y automatizan en lugar de sucederse rígidamente. El pipeline de CI/CD materializa el SDLC:

```yaml
stages:
  - build       # implementación
  - test        # pruebas
  - security    # análisis de seguridad
  - deploy      # despliegue a staging
  - release     # promoción a producción
```

Cada commit dispara este ciclo: la calidad se verifica en minutos y no en la fase final.

---

## Actividad práctica

- Escribe dos historias de usuario con criterios de aceptación y clasifícalas en funcionales o no funcionales.
- Dibuja la pirámide de pruebas para una aplicación de notas y decide cuántas pruebas de cada nivel necesitarías.

## Resumen

- El SDLC describe las fases de un sistema desde requisitos hasta retiro.
- Cascada, iterativo, ágil y DevOps son modelos con distinto ritmo de feedback.
- Los requisitos deben ser verificables y validados temprano.
- La calidad se construye con pruebas en capas y revisión continua.
- En DevOps las fases se solapan y se automatizan en el pipeline.

## Recursos recomendados

- *Software Engineering* (Ian Sommerville).
- *Clean Code* (Robert C. Martin) para calidad de código.
- *Continuous Delivery* (Jez Humble y David Farley).
- Documentación de ISTQB sobre fundamentos de pruebas.
