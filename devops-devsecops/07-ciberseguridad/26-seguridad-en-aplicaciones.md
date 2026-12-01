# Seguridad en aplicaciones

**Categoría:** Fundamentos de ciberseguridad aplicada al desarrollo
**Nivel:** intermedio
**Duración estimada:** 3 horas

---

## Objetivos de aprendizaje

Al finalizar este tema, el estudiante será capaz de:

- Identificar las categorías del OWASP Top 10 y su impacto en aplicaciones web.
- Reconocer y mitigar inyecciones SQL, XSS y CSRF con ejemplos de código.
- Implementar control de acceso y validación de entrada robustos en el servidor.

---

## 1. OWASP Top 10: el mapa de riesgos web

El OWASP Top 10 es la referencia más usada para priorizar riesgos en aplicaciones. Resume las categorías de mayor impacto observadas en la industria:

| # | Categoría | Riesgo principal |
|---|-----------|------------------|
| A01 | Broken Access Control | Acceso a recursos sin permiso |
| A02 | Cryptographic Failures | Datos sensibles sin cifrar |
| A03 | Injection | SQL, comandos, LDAP inyectados |
| A04 | Insecure Design | Fallos de arquitectura, no de implementación |
| A05 | Security Misconfiguration | Defaults inseguros, puertos abiertos |
| A06 | Vulnerable Components | Dependencias desactualizadas |
| A07 | Identification/Auth Failures | Sesiones y credenciales débiles |
| A08 | Software/Data Integrity Failures | Deserialización, pipelines sin firmar |
| A09 | Logging/Monitoring Failures | Sin detección de ataques |
| A10 | SSRF | Peticiones forjadas del servidor |

No es una lista exhaustiva sino un punto de partida: cada item debe traducirse a controles concretos en tu aplicación y a verificaciones automatizadas en el pipeline.

---

## 2. Inyecciones: SQL, comandos y más

La inyección ocurre cuando datos no confiables se interpretan como código. El ejemplo clásico de SQL:

```python
# VULNERABLE: concatenación directa
query = "SELECT * FROM users WHERE name = '" + name + "'"
cursor.execute(query)
# Con name = "' OR '1'='1" se devuelven todos los usuarios

# SEGURO: consultas parametrizadas
cursor.execute("SELECT * FROM users WHERE name = %s", (name,))
```

La mitigación universal es **separar datos de instrucciones**: consultas parametrizadas, ORM, y validación de entrada. Para comandos del sistema, evita construir cadenas y usa APIs que no invoquen shell:

```bash
# VULNERABLE: inyección de comandos
# ping $HOST  -> si HOST="; rm -rf /" catástrofe

# SEGURO: validar y pasar argumentos como lista (nunca con shell=True)
python3 -c "import subprocess; subprocess.run(['ping','-c','1','127.0.0.1'])"
```

Aplica **allow-list** de caracteres y formatos esperados (emails, UUIDs, enteros) y rechaza lo que no cumpla, en lugar de intentar "limpiar" entradas complejas.

---

## 3. XSS y CSRF

**XSS (Cross-Site Scripting)** inyecta JavaScript en páginas vistas por otros usuarios. Existen tres variantes: reflejado, almacenado y basado en DOM. La defensa se basa en **escapado contextual** de la salida y **Content Security Policy (CSP)**.

```html
<!-- VULNERABLE: insertar input sin escapar -->
<div>Bienvenido, <span id="u"></span></div>
<script>document.getElementById('u').innerHTML = location.hash.slice(1)</script>

<!-- SEGURO: usar textContent (no interpreta HTML) -->
<script>document.getElementById('u').textContent = location.hash.slice(1)</script>
```

```text
Content-Security-Policy: default-src 'self'; script-src 'self'; object-src 'none'
```

**CSRF (Cross-Site Request Forgery)** hace que el navegador del usuario envíe peticiones autenticadas sin su intención. Mitigaciones:

| Control | Descripción |
|---------|-------------|
| Token anti-CSRF | Token único por sesión validado en el servidor |
| Cookies SameSite | `SameSite=Lax` o `Strict` bloquea envíos cross-site |
| Verificación de Origin/Referer | Rechaza peticiones de orígenes no esperados |
| Reautenticación | Pedir contraseña/MFA en acciones críticas |

```text
Set-Cookie: session=abc123; Secure; HttpOnly; SameSite=Lax; Path=/
```

---

## 4. Control de acceso y validación de entrada

El **broken access control** es el riesgo #1 en OWASP. Ocurre cuando un usuario accede a recursos que no le corresponden (IDOR: cambiar `/factura/123` por `/factura/124`).

```python
# VULNERABLE: confía solo en el ID de la URL
factura = db.get_factura(request.args['id'])
return factura

# SEGURO: verifica propiedad y rol en servidor
factura = db.get_factura(request.args['id'])
if factura.owner_id != current_user.id and not current_user.is_admin:
    abort(403)
return factura
```

Principios:

- **Deny by default**: todo acceso prohibido salvo permiso explícito.
- **Autorización en el servidor** por cada recurso, no solo en el menú de la UI.
- **Mínimo privilegio** en cuentas de servicio y base de datos.
- **Validación de entrada** estricta (tipo, longitud, rango, formato) y **codificación de salida** según contexto (HTML, JS, SQL, URL).

La validación de entrada sola no basta; debe combinarse con codificación de salida y autorización. Piensa en capas, igual que en defensa en profundidad.

---

## Actividad práctica

- Reproduce una inyección SQL en un entorno de laboratorio local y luego corrígela con consultas parametrizadas.
- Explota un XSS almacenado en una app de práctica (por ejemplo, DVWA o Juice Shop) y mitígalo con escapado y CSP.
- Implementa protección CSRF con token y cookies `SameSite`, y verifica que una petición cross-site es rechazada.

## Resumen

- OWASP Top 10 prioriza los riesgos web más frecuentes e impactantes.
- La defensa contra inyecciones es separar datos de instrucciones.
- XSS se combate escapando salida y con CSP; CSRF con tokens y SameSite.
- El control de acceso debe validarse en el servidor recurso por recurso.

## Recursos recomendados

- OWASP Top 10
- OWASP Cheat Sheet Series (Injection, XSS, CSRF, Access Control)
- OWASP Juice Shop y DVWA (laboratorios de práctica)
- MDN Web Docs: Content Security Policy
