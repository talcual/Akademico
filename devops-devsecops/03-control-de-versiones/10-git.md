# Git

**Categoría:** Control de versiones y colaboración
**Nivel:** principiante
**Duración estimada:** 3 horas

---

## Objetivos de aprendizaje

Al finalizar este tema, el estudiante será capaz de:

- Describir el modelo de objetos de Git (blob, tree, commit, tag) y qué representa cada uno.
- Ejecutar los comandos esenciales para inicializar un repo, hacer commits y gestionar ramas.
- Aplicar merge y rebase entendiendo la diferencia y cuándo conviene cada uno.
- Resolver conflictos de fusión de forma ordenada y segura.

---

## 1. El modelo de objetos de Git

Git no guarda *diffs* por archivo, sino **snapshots completos** referenciados por objetos inmutables identificados con un hash SHA-1/SHA-256. Existen cuatro tipos de objeto:

| Objeto | Representa | Contenido |
|--------|------------|-----------|
| `blob` | El contenido de un archivo | Bytes del archivo (sin nombre) |
| `tree` | Un directorio | Lista de nombres → blobs/subtrees |
| `commit` | Un snapshot en el tiempo | Apunta a un tree + commit padre + autor + mensaje |
| `tag` | Una referencia anotada | Apunta a un commit con metadatos |

```text
commit (hash)
 ├── tree (raíz)
 │    ├── blob  README.md
 │    └── tree  src/
 │         ├── blob  main.py
 │         └── blob  utils.py
 ├── parent: <hash del commit anterior>
 ├── author: Ana <ana@example.com>
 └── message: "Agrega parser de configuración"
```

Una **rama** es solo un archivo que contiene el hash de un commit. `HEAD` apunta a la rama actual. Por eso crear una rama en Git es instantáneo.

---

## 2. Comandos esenciales

Inicializar, configurar y hacer commits:

```bash
git init && git config --global user.name "Ana"   # repo local (.git/)
git config --global user.email "ana@example.com"
git status                          # qué cambió
git add .                           # prepara todo
git commit -m "Corrige cálculo de totales"
git log --oneline --graph --all     # historial visual
```

Inspeccionar y deshacer:

```bash
git diff --staged                  # cambios en staging
git restore --staged archivo.txt   # saca del staging
git reset --soft HEAD~1            # deshace el último commit, conserva cambios
git revert <hash>                  # commit que revierte otro (seguro en remoto)
```

---

## 3. Ramas, merge y rebase

Crear y moverse entre ramas:

```bash
git branch                        # lista ramas
git switch -c feature/login       # crea y cambia a la rama
git switch main                   # vuelve a main
git merge feature/login           # integra en la rama actual
```

**Merge** conserva el historial real: crea un commit de fusión con dos padres cuando hay divergencia. **Rebase** reescribe los commits de tu rama para aplicarlos sobre la base actual, produciendo un historial lineal:

```text
merge:   A --- B ------- M      rebase:  A --- B --- E --- C' --- D'
              \       /
               C --- D
```

| Aspecto | Merge | Rebase |
|---------|-------|--------|
| Historial | Conserva bifurcaciones | Lineal y limpio |
| Reescribe commits | No | Sí (cambia hashes) |
| Seguro en ramas públicas | Sí | No (evítalo en ramas compartidas) |
| Uso típico | Integrar feature en main | Actualizar tu feature local |

Regla práctica: **rebase para limpiar tu rama local, merge para integrar en la principal.**

---

## 4. Resolución de conflictos

Un conflicto ocurre cuando dos ramas modifican las mismas líneas. Git marca el archivo así:

```text
<<<<<<< HEAD
precio = subtotal * 1.21
=======
precio = subtotal * 1.19
>>>>>>> feature/iva
```

Pasos para resolver:

1. Ejecuta `git status` para ver los archivos en conflicto.
2. Abre cada archivo y decide el contenido final (elimina los marcadores).
3. `git add archivo` para marcar como resuelto.
4. `git commit` para completar el merge (o `git rebase --continue` si estabas en rebase). Si te bloqueas, usa `git merge --abort` o `git rebase --abort` para cancelar.

---

## 5. Buenas prácticas rápidas

- Commits pequeños y atómicos: un cambio lógico por commit.
- Mensajes en imperativo: "Agrega validación", no "agregué cosas".
- Revisa `git status` y `git diff` antes de commitear.
- Nunca subas secretos; usa `.gitignore` para excluir `.env`, claves y binarios.
- Evita reescribir historia en ramas compartidas.
- Añade un `.gitignore` con `.env`, `node_modules/`, `*.log` y `dist/`.

---

## Actividad práctica

- Inicializa un repo, crea un archivo, haz tres commits con mensajes descriptivos y revisa el grafo con `git log --oneline --graph --all`.
- Crea una rama `feature/saludo`, modifica la misma línea que en `main`, provoca un conflicto con `git merge` y resuélvelo. Repite el ejercicio usando `rebase` para comparar la experiencia.

## Resumen

- Git almacena snapshots como objetos (blob, tree, commit, tag) enlazados por hashes.
- El ciclo add → commit → branch → merge es la base de todo trabajo con Git.
- Merge preserva el historial; rebase lo linealiza pero reescribe hashes.
- Los conflictos se resuelven editando el archivo, marcando con `git add` y confirmando.

## Recursos recomendados

- Libro *Pro Git* (Chacon y Straub), capítulos 2, 3 y 7.
- Documentación oficial de Git (`git help <comando>`).
- "Git Cheat Sheet" oficial de GitHub Education.
