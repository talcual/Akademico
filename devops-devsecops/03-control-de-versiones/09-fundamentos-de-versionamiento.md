# Fundamentos de versionamiento

**Categoría:** Control de versiones y colaboración
**Nivel:** principiante
**Duración estimada:** 2.5 horas

---

## Objetivos de aprendizaje

Al finalizar este tema, el estudiante será capaz de:

- Explicar por qué es indispensable versionar el código y los artefactos de un proyecto.
- Diferenciar un sistema de control de versiones centralizado (CVCS) de uno distribuido (DVCS).
- Manejar con soltura los conceptos de repositorio, commit, rama y merge.
- Interpretar el historial de cambios de un proyecto y navegar entre versiones.

---

## 1. ¿Por qué versionar?

Antes de versionar, el equipo suele vivir el infierno de las copias manuales:

```text
proyecto_final/
proyecto_final_v2/
proyecto_final_v2_bueno/
proyecto_final_v2_bueno_CORREGIDO/
proyecto_entrega_ayer/
```

Este enfoque falla por varias razones: nadie sabe qué copia es la válida, no se puede volver atrás con seguridad, no hay trazabilidad de quién cambió qué, y colaborar significa pisarse el trabajo entre personas.

Un **sistema de control de versiones (VCS, Version Control System)** resuelve esto guardando un historial completo de cambios, con autoría, fecha y mensaje, y permitiendo restaurar cualquier estado anterior. En DevOps el versionamiento no se limita al código: también versionamos infraestructura (IaC), configuración, pipelines y documentación.

Beneficios clave:

| Beneficio | Qué aporta |
|-----------|------------|
| Historial | Sabes qué cambió, cuándo y quién lo hizo |
| Reversibilidad | Puedes volver a un estado estable en segundos |
| Colaboración | Varias personas trabajan en paralelo sin bloquearse |
| Auditoría | Trazabilidad para cumplimiento y seguridad |
| Automatización | Los pipelines se disparan a partir de eventos del repo |

---

## 2. VCS centralizado vs distribuido

**Centralizado (CVCS).** Existe un único servidor que guarda el historial. Cada desarrollador se conecta para hacer *checkout* de archivos y para confirmar cambios. Ejemplos históricos: CVS, Subversion (SVN). Si el servidor cae, el equipo se detiene y el historial depende de una sola copia.

**Distribuido (DVCS).** Cada clon del repositorio contiene **todo el historial**, no solo la última versión. Puedes hacer commits, ver el log y crear ramas sin conexión. Ejemplos: Git, Mercurial. El servidor remoto (GitHub, GitLab) es solo un punto de sincronización, no la única fuente de verdad.

```text
CENTRALIZADO (SVN)                DISTRIBUIDO (Git)
+-----------+                     +-----------+   +-----------+
| Servidor  |<--- commit ---      | Remoto    |<->| Clon A    |
| (historial)|                     | (origin)  |   | (historial|
+-----------+      --- pull --->   +-----------+   |  completo)|
      ^                                 ^         +-----------+
      |                                 |
  +---+---+                        +----+----+
  | Dev 1 |  (sin historial local) | Clon B  | (historial completo)
  +-------+                        +---------+
```

| Característica | Centralizado | Distribuido |
|----------------|--------------|-------------|
| Historial local | No | Sí, completo |
| Trabajo offline | Limitado | Total |
| Punto único de fallo | Sí | No |
| Velocidad de operaciones | Depende de red | Local, rápido |
| Complejidad de modelo | Baja | Media |

---

## 3. Conceptos fundamentales

**Repositorio (repo).** Es el contenedor del proyecto versionado: archivos más el historial de cambios. Puede ser local (en tu disco) o remoto (en un servidor).

**Commit.** Es una *fotografía* inmutable del estado del proyecto en un momento dado. Cada commit tiene un identificador único (hash), un autor, una fecha y un mensaje. Los commits forman una cadena: cada uno apunta a su padre.

```text
A --- B --- C --- D   (rama main)
              \
               E --- F (rama feature)
```

**Rama (branch).** Es una línea de desarrollo independiente. Permite trabajar en una funcionalidad o corrección sin afectar la línea principal. En Git una rama es simplemente un puntero móvil a un commit.

**Merge.** Es la operación que integra los cambios de una rama en otra, combinando sus historiales. Si ambas ramas modificaron las mismas líneas, aparece un **conflicto** que debe resolverse manualmente.

**Otros términos útiles:**

| Término | Significado |
|---------|-------------|
| Working directory | Los archivos tal como los ves y editas |
| Staging area | Zona intermedia donde preparas lo que irá al commit |
| HEAD | Puntero al commit actual de tu rama |
| Tag | Etiqueta fija sobre un commit (ej. `v1.0.0`) |
| Remote | Referencia a un repositorio en otro lugar (ej. `origin`) |

---

## 4. El ciclo básico de trabajo

Independientemente de la herramienta, el flujo es siempre parecido:

```text
1. Actualizar      -> traer cambios del remoto
2. Crear rama      -> aislar el trabajo
3. Editar          -> modificar archivos en el working directory
4. Preparar        -> seleccionar cambios para el commit (staging)
5. Confirmar       -> crear el commit con un mensaje claro
6. Publicar        -> subir la rama al remoto
7. Integrar        -> merge/pull request hacia la rama principal
```

La disciplina de commits pequeños y con mensajes descriptivos es lo que hace útil el historial. Un buen mensaje responde *qué* y *por qué*, no *cómo*.

---

## Actividad práctica

- Dibuja en papel el grafo de commits de un proyecto imaginario con una rama `main`, una rama `feature/login` y un merge de vuelta a `main`. Marca dónde estaría `HEAD` en cada paso.
- Crea una carpeta `proyecto/`, simula tres "versiones" con copias manuales y luego explica por escrito qué problemas tendrías al intentar saber qué cambió entre la primera y la tercera sin un VCS.

## Resumen

- Versionar evita perder trabajo, da trazabilidad y habilita la colaboración y la automatización.
- Un DVCS como Git guarda el historial completo en cada clon; un CVCS depende de un servidor central.
- Repositorio, commit, rama y merge son los ladrillos conceptuales de cualquier flujo de trabajo.
- El ciclo editar → preparar → confirmar → publicar → integrar se repite en todo proyecto.

## Recursos recomendados

- Libro *Pro Git* (Chacon y Straub), capítulos 1 y 2.
- Documentación oficial de Git, sección "Getting Started".
- Artículo "Version Control Systems" de la documentación de Atlassian (por nombre del recurso).
