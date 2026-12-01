# Desarrollo seguro / Secure SDLC

**Categoría:** Fundamentos de ciberseguridad aplicada al desarrollo
**Nivel:** intermedio
**Duración estimada:** 3 horas

---

## Objetivos de aprendizaje

Al finalizar este tema, el estudiante será capaz de:

- Integrar actividades de seguridad en cada fase del SDLC.
- Realizar un modelado de amenazas básico con STRIDE.
- Aplicar principios de diseño seguro, revisión de código y pruebas de seguridad en el flujo de trabajo.

---

## 1. El Secure SDLC

El **Secure Software Development Lifecycle** incorpora la seguridad como actividad continua, no como auditoría final. Cada fase tiene controles propios:

```text
Requisitos -> Diseño -> Implementación -> Pruebas -> Despliegue -> Operación
   |            |            |             |            |            |
Req. seg.  Modelado     Revisión de    SAST/DAST   Gates de     Monitoreo
           de amenazas  código +       + pentest   seguridad    y respuesta
                        linters
```

El principio **secure by design** establece que la seguridad se diseña desde el inicio: un fallo de arquitectura (p. ej. falta de aislamiento entre inquilinos) no se corrige con un parche. Cuanto más a la izquierda se detecta un defecto, más barato es corregirlo:

| Fase de detección | Coste relativo de corrección |
|-------------------|------------------------------|
| Requisitos | 1x |
| Diseño | 5x |
| Implementación | 10x |
| Pruebas | 20x |
| Producción | 100x+ |

---

## 2. Modelado de amenazas con STRIDE

El modelado de amenazas responde: *¿qué construimos, qué puede salir mal, qué hacemos al respecto?* Microsoft propone el marco **STRIDE**:

| Letra | Amenaza | Pilar CIA afectado | Mitigación típica |
|-------|---------|--------------------|-------------------|
| S | Spoofing | Autenticidad | MFA, certificados |
| T | Tampering | Integridad | Firmas, checksums |
| R | Repudiation | No repudio | Logs firmados, auditoría |
| I | Information disclosure | Confidencialidad | Cifrado, ACLs |
| D | Denial of service | Disponibilidad | Rate limiting, réplicas |
| E | Elevation of privilege | Autorización | Mínimo privilegio, validación |

Proceso práctico:

1. Dibuja el **diagrama de flujo de datos** (usuarios, procesos, almacenes, fronteras de confianza).
2. Marca las **fronteras de confianza** (donde cambia el nivel de confianza).
3. Enumera amenazas por componente con STRIDE.
4. Prioriza por impacto y probabilidad, y define mitigaciones o aceptación de riesgo.

```text
[Usuario] --(1)--> | Frontera | --> [API] --> [DB]
                      ^ atacante controla el tráfico (1)
Amenaza: Tampering en (1) -> mitigación: TLS + validación de entrada
```

---

## 3. Diseño seguro y revisión de código

Principios de diseño seguro:

- **Mínimo privilegio**: cada componente solo tiene los permisos que necesita.
- **Separación de responsabilidades**: capas con funciones acotadas.
- **Fallar de forma segura**: ante error, denegar acceso (no abrir).
- **Economía de mecanismos**: menos complejidad = menos superficie de error.
- **No confiar en la entrada**: validar todo en el servidor.

Para **revisión de código** enfocada en seguridad, usa una checklist:

```text
[ ] ¿Se validan y escapan todas las entradas externas?
[ ] ¿Las consultas usan parametrización/ORM?
[ ] ¿La autorización se verifica en servidor por recurso?
[ ] ¿Hay secretos hardcodeados o en logs?
[ ] ¿Se usan dependencias actualizadas y fijadas?
[ ] ¿Los errores no filtran trazas ni datos internos?
```

Complementa con **linters y analizadores** en el IDE y en el pipeline (por ejemplo, Semgrep, Bandit, ESLint security plugins).

---

## 4. Pruebas de seguridad y capacitación

Las pruebas de seguridad se distribuyen en el ciclo:

| Tipo | Qué detecta | Cuándo |
|------|-------------|--------|
| SAST | Fallos en código estático | En cada commit |
| DAST | Fallos en app en ejecución | En staging |
| SCA | Dependencias vulnerables | En cada build |
| Pentest | Cadenas de explotación reales | Periódico / antes de releases |
| Fuzzing | Entradas que rompen el parser | Continuo |

La **capacitación del equipo** es un control con gran retorno: desarrolladores que conocen OWASP Top 10 y los patrones de su lenguaje introducen menos defectos. Complementa con **champions de seguridad** por equipo, sesiones de *threat modeling* periódicas y cultura de reporte sin culpa.

```yaml
# Ejemplo: gate de seguridad temprano en CI (concepto)
security:
  - stage: test
    script:
      - semgrep --config p/security-audit --error
      - bandit -r src/ -ll
    allow_failure: false
```

---

## Actividad práctica

- Realiza un modelado de amenazas STRIDE de un formulario de login y de una API de pagos, identificando fronteras de confianza.
- Revisa un fragmento de código con la checklist de seguridad y documenta hallazgos con severidad.
- Añade un linter de seguridad al pipeline y verifica que un defecto intencionado bloquea el build.

## Resumen

- El Secure SDLC distribuye la seguridad en todas las fases, no al final.
- El modelado de amenazas con STRIDE identifica riesgos antes de escribir código.
- Diseño seguro, revisión con checklist y pruebas automatizadas reducen defectos.
- La capacitación continua del equipo es un control de seguridad de alto impacto.

## Recursos recomendados

- OWASP SAMM (Software Assurance Maturity Model)
- OWASP Code Review Guide
- Microsoft Threat Modeling Tool y guía STRIDE
- NIST SP 800-218 (Secure Software Development Framework)
