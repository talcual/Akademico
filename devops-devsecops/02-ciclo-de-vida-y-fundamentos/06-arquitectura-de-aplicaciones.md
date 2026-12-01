# Arquitectura de aplicaciones

**Categoría:** Ciclo de vida del software y fundamentos tecnológicos
**Nivel:** principiante
**Duración estimada:** 3 horas

---

## Objetivos de aprendizaje

Al finalizar este tema, el estudiante será capaz de:

- Comparar arquitecturas monolíticas y de microservicios y sus compromisos.
- Explicar el patrón de capas y el diseño de APIs REST.
- Aplicar los doce factores (12-Factor App) a una aplicación moderna.

---

## 1. Monolito vs microservicios

La arquitectura define cómo se estructura una aplicación. La primera gran decisión es monolito o microservicios.

```text
Monolito                        Microservicios
┌─────────────────────┐         ┌──────┐ ┌──────┐ ┌──────┐
│  UI                 │         │ Auth │ │Orders│ │Users │
│  Lógica de negocio  │   vs    └──┬───┘ └──┬───┘ └──┬───┘
│  Acceso a datos     │            │        │        │
└─────────┬───────────┘            ▼        ▼        ▼
          ▼                     [BD]     [BD]     [BD]
       [1 base de datos]         comunicación por red
```

| Criterio | Monolito | Microservicios |
|----------|----------|----------------|
| Despliegue | Único | Independiente por servicio |
| Escalado | Vertical / réplicas | Horizontal por servicio |
| Complejidad | Baja al inicio | Alta (red, consistencia) |
| Equipos | Acoplados | Autónomos |
| Fallos | Afectan a todo | Aislados (con resiliencia) |
| Ideal para | Startups, MVPs | Dominios grandes y equipos múltiples |

Ninguno es "mejor": el monolito bien modularizado es una elección válida y a menudo correcta al inicio. Los microservicios resuelven problemas **organizativos** antes que técnicos.

---

## 2. Arquitectura en capas

Un patrón clásico separa responsabilidades en capas:

```text
┌─────────────────────────────┐
│ Presentación (UI / API)     │  recibe y responde
├─────────────────────────────┤
│ Lógica de negocio (dominio) │  reglas y casos de uso
├─────────────────────────────┤
│ Acceso a datos (repos)      │  persistencia
├─────────────────────────────┤
│ Base de datos / servicios   │  almacenamiento
└─────────────────────────────┘
```

Regla de oro: las dependencias apuntan **hacia abajo**; cada capa conoce solo la inmediata inferior. Patrones relacionados: **MVC** (Modelo-Vista-Controlador), **hexagonal** (puertos y adaptadores, el dominio no depende de frameworks) y **Clean Architecture** (reglas de negocio en el centro, infraestructura en el borde).

---

## 3. Diseño de APIs REST

REST es un estilo arquitectónico para servicios web basado en recursos y verbos HTTP.

Principios: recursos identificados por URL (`/usuarios/42`), verbos con semántica (GET lee, POST crea, PUT/PATCH actualiza, DELETE borra), peticiones sin estado y respuestas con códigos de estado claros.

| Código | Significado |
|--------|-------------|
| 200 | OK |
| 201 | Creado |
| 400 | Petición inválida |
| 401 / 403 | No autenticado / no autorizado |
| 404 | No encontrado |
| 500 | Error del servidor |

Ejemplo de endpoint bien diseñado:

```http
GET /api/v1/productos?categoria=libros&limit=20 HTTP/1.1
Host: tienda.example.com
Accept: application/json

HTTP/1.1 200 OK
Content-Type: application/json

{
  "data": [
    { "id": 7, "nombre": "Clean Code", "precio": 29.9 }
  ],
  "meta": { "total": 1, "limit": 20 }
}
```

Buenas prácticas: versionar (`/v1`), paginar, usar JSON, documentar con OpenAPI y devolver errores consistentes.

---

## 4. Los doce factores (12-Factor App)

Conjunto de principios para aplicaciones portables y operables en la nube, muy relevantes en DevOps:

1. **Código base** único versionado en Git.
2. **Dependencias** declaradas y aisladas.
3. **Configuración** en variables de entorno, no en el código.
4. **Servicios externos** tratados como recursos conectables.
5. **Build, release, run** separados y reproducibles.
6. **Procesos sin estado** (estado en servicios externos).
7. **Puertos** expuestos mediante binding.
8. **Concurrencia** por escalado horizontal de procesos.
9. **Descartabilidad**: arranque rápido y apagado limpio.
10. **Paridad dev/prod** en el entorno.
11. **Logs** como flujo de eventos.
12. **Procesos administrativos** como tareas puntuales.

```bash
# Factor 3: configuración por entorno
export DATABASE_URL="postgres://user:pass@db:5432/app"
export APP_PORT="8080"
# nunca hardcodear credenciales en el código
```

---

## Actividad práctica

- Dibuja la arquitectura de una tienda en línea y decide qué partes serían monolito y qué partes justificarían microservicios.
- Diseña tres endpoints REST para gestionar tareas (listar, crear, actualizar) con sus verbos, rutas y códigos de estado.

## Resumen

- Monolito y microservicios tienen compromisos: elegir depende de escala y organización.
- La arquitectura en capas separa responsabilidades con dependencias descendentes.
- REST usa recursos, verbos HTTP y códigos de estado estándar.
- Los 12-Factor App guían aplicaciones portables y compatibles con DevOps.

## Recursos recomendados

- *Building Microservices* (Sam Newman).
- *Designing Data-Intensive Applications* (Martin Kleppmann).
- Documento "The Twelve-Factor App" (12factor.net).
- Especificación OpenAPI y guías REST de Microsoft y Google.
