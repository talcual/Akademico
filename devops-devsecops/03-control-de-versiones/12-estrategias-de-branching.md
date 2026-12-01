# Estrategias de branching

**Categoría:** Control de versiones y colaboración
**Nivel:** principiante
**Duración estimada:** 2.5 horas

---

## Objetivos de aprendizaje

Al finalizar este tema, el estudiante será capaz de:

- Comparar Git Flow, GitHub Flow y trunk-based development.
- Elegir una estrategia de ramas adecuada al tamaño y ritmo del equipo.
- Implementar ramas de release y hotfix cuando el contexto lo requiera.
- Identificar antipatrones como ramas de larga vida y merges dolorosos.

---

## 1. Git Flow

Propuesto por Vincent Driessen en 2010, Git Flow usa varias ramas de larga vida con roles definidos.

```text
main      ●───────────────●──────────────● (producción, tags)
           \             / \            /
release     \     ●─────●   \          /
             \   /           \        /
develop   ●───●─●───●───●─────●──●───● (integración)
           \     /     \         /
feature     ●───●       ●───────●
hotfix        (desde main, merge a main y develop)
```

| Rama | Propósito | Origen | Destino |
|------|-----------|--------|---------|
| `main` | Código en producción | — | — |
| `develop` | Integración continua | `main` | `release` |
| `feature/*` | Nuevas funcionalidades | `develop` | `develop` |
| `release/*` | Estabilizar versión | `develop` | `main` + `develop` |
| `hotfix/*` | Corrección urgente | `main` | `main` + `develop` |

**Cuándo usarlo:** productos con versiones explícitas, ciclos de release planificados y necesidad de mantener varias versiones en paralelo (ej. software empaquetado, apps de escritorio).

---

## 2. GitHub Flow

Modelo simple: una sola rama de larga vida (`main`) siempre desplegable, y ramas cortas para cada cambio que se integran vía PR con CI verde.

Reglas:

1. `main` siempre está en estado desplegable.
2. Cualquier cambio nace de una rama descriptiva.
3. Se abre PR temprano para discusión.
4. Se requiere CI verde y revisión.
5. Se mergea a `main` y se despliega.

**Cuándo usarlo:** equipos que despliegan continuamente (web, SaaS, microservicios) y no necesitan mantener varias versiones.

---

## 3. Trunk-based development

Todos integran en una única rama (`trunk`/`main`) con mucha frecuencia, idealmente varias veces al día. Las ramas, si existen, duran horas o pocos días (`trunk ●─●─●─●─●`, ramas cortas que vuelven rápido).

Claves para que funcione:

- **Feature flags** para ocultar funcionalidades incompletas sin ramas largas.
- **CI robusta** que detecte roturas al instante.
- **Commits pequeños** y revisión rápida.
- Cultura de integración continua y *release on demand*.

**Cuándo usarlo:** equipos maduros con buena automatización, alto ritmo de despliegue (Google, Meta lo popularizaron).

---

## 4. Ramas de release y hotfix

Incluso en GitHub Flow o trunk-based, a veces necesitas congelar una versión.

**Release branch:** se corta desde `main` para estabilizar; solo recibe correcciones. Permite seguir desarrollando en `main` mientras se prepara el despliegue.

```bash
git switch -c release/2.4 main
# correcciones y ajustes de versión
git tag -a v2.4.0 -m "Release 2.4.0"
```

**Hotfix:** corrección urgente sobre producción.

```bash
git switch -c hotfix/login-crash main
git commit -am "Corrige crash en login"
git switch main && git merge hotfix/login-crash
git tag -a v2.4.1 -m "Hotfix 2.4.1"
```

---

## 5. Comparación y elección

| Criterio | Git Flow | GitHub Flow | Trunk-based |
|----------|----------|-------------|-------------|
| Ramas de larga vida | 2+ | 1 | 1 |
| Complejidad | Alta | Baja | Baja-media |
| Frecuencia de despliegue | Baja/media | Alta | Muy alta |
| Requiere feature flags | No | A veces | Sí |
| Mantener varias versiones | Sí | Difícil | Difícil |
| Curva de aprendizaje | Alta | Baja | Media |
| Riesgo de merges grandes | Alto | Bajo | Muy bajo |

Guía de decisión:

```text
¿Necesitas mantener varias versiones en producción?
 ├── Sí -> Git Flow (o release branches)
 └── No
      ¿Despliegas varias veces al día con CI madura?
       ├── Sí -> Trunk-based (+ feature flags)
       └── No -> GitHub Flow
```

**Antipatrones a evitar:**

- Ramas de feature que viven semanas → merges gigantes y conflictos.
- `develop` que nunca se despliega → integración ficticia.
- Mezclar estrategias sin acuerdo del equipo.
- Ramas personales como única copia del trabajo.

---

## Actividad práctica

- Modela con `git log --graph` un flujo GitHub Flow completo: rama `feature/x`, dos commits, PR, merge a `main`. Luego reproduce el mismo cambio con Git Flow incluyendo `develop` y una `release`.
- Simula un hotfix: crea un tag `v1.0.0`, introduce un bug en `main`, abre `hotfix/`, corrige, mergea y etiqueta `v1.0.1`.

## Resumen

- Git Flow estructura releases complejos pero añade sobrecarga; brilla con versiones múltiples.
- GitHub Flow simplifica: una rama principal desplegable y ramas cortas con PR.
- Trunk-based maximiza la integración continua y exige feature flags y CI fuerte.
- La estrategia correcta depende del ritmo de despliegue, la madurez de la CI y la necesidad de mantener versiones.

## Recursos recomendados

- Artículo "A successful Git branching model" de Vincent Driessen (por nombre).
- Guía "GitHub Flow" de GitHub Docs.
- Libro *Accelerate* (Forsgren, Humble, Kim) sobre trunk-based y rendimiento de entrega.
- Documentación de trunk-based development de trunkbaseddevelopment.com (por nombre).
