# Fundamentos de seguridad informática

**Categoría:** Fundamentos de ciberseguridad aplicada al desarrollo
**Nivel:** intermedio
**Duración estimada:** 3 horas

---

## Objetivos de aprendizaje

Al finalizar este tema, el estudiante será capaz de:

- Explicar la tríada CIA (Confidencialidad, Integridad, Disponibilidad) y aplicar cada pilar al diseño de sistemas.
- Diferenciar autenticación de autorización y elegir mecanismos adecuados en una aplicación real.
- Identificar la superficie de ataque de un sistema y proponer controles basados en defensa en profundidad.

---

## 1. La tríada CIA y los principios de seguridad

Toda decisión de seguridad se puede evaluar contra tres propiedades fundamentales:

| Pilar | Pregunta que responde | Ejemplo de control | Ejemplo de fallo |
|-------|-----------------------|-------------------|------------------|
| Confidencialidad | ¿Quién puede ver los datos? | Cifrado en reposo, control de acceso | Base de datos expuesta sin auth |
| Integridad | ¿Los datos son los correctos? | Hashes, firmas, validación | Cifrado que permite modificaciones |
| Disponibilidad | ¿El servicio responde cuando se necesita? | Réplicas, backups, WAF | DDoS tumba la API |

A esta tríada suele añadirse **No repudio** (nadie puede negar haber realizado una acción) y **Autenticidad** (el origen es genuino). En DevSecOps, incorporar estos pilares en la fase de diseño es más barato que parchear en producción: un defecto de diseño descubierto en producción cuesta órdenes de magnitud más que uno detectado en el modelado de amenazas.

Evalúa cada componente con la pregunta: *"si este control falla, qué pilar se rompe y qué impacto tiene"*. Eso convierte la seguridad en una conversación de riesgo, no de miedo.

---

## 2. Autenticación y autorización

Son conceptos distintos y a menudo se confunden:

```text
Autenticación  -> ¿QUIÉN eres?        (usuario + contraseña, MFA, certificado)
Autorización   -> ¿QUÉ puedes hacer?  (RBAC, ABAC, scopes de token)
Auditoría      -> ¿QUÉ hiciste?       (logs, trazas, registros inmutables)
```

**Buenas prácticas de autenticación:**

- Contraseñas con hash lento y salado (bcrypt, scrypt, Argon2), nunca SHA-256 simple.
- MFA obligatorio para acceso administrativo.
- Sesiones con tokens de vida corta y rotación (refresh tokens).
- Bloqueo progresivo o rate limiting frente a fuerza bruta.

**Modelos de autorización:**

| Modelo | Descripción | Uso típico |
|--------|-------------|------------|
| RBAC | Roles con permisos asignados | Aplicaciones empresariales |
| ABAC | Permisos según atributos (usuario, recurso, contexto) | Cloud, políticas dinámicas |
| ReBAC | Relaciones entre entidades | Colaboración tipo documentos |

```bash
# Generar un hash seguro con Argon2 en Python
python3 -c "from argon2 import PasswordHasher; print(PasswordHasher().hash('mi-clave'))"
```

Regla de oro: la autorización se valida **en el servidor, en cada petición**, jamás confiando en lo que envía el cliente (un campo `role: admin` en el token o en el body no es una decisión de seguridad válida si no se verifica en backend).

---

## 3. Criptografía básica aplicada

No necesitas ser criptógrafo, pero sí elegir primitivas correctas y no inventar protocolos.

| Necesidad | Primitiva correcta | Qué evitar |
|-----------|--------------------|------------|
| Cifrado simétrico | AES-256-GCM, ChaCha20-Poly1305 | ECB, claves embebidas en código |
| Cifrado asimétrico | RSA-2048+, ECDSA P-256, Ed25519 | RSA-1024, exponentes débiles |
| Hashing de contraseñas | Argon2id, bcrypt, scrypt | MD5, SHA-1 para contraseñas |
| Integridad de mensajes | HMAC-SHA256, firmas digitales | Comparar con `==` sin tiempo constante |
| Intercambio de claves | ECDHE | Diffic-Hellman estático sin PFS |

Conceptos clave: **cifrado en tránsito** (TLS 1.3 en todas las comunicaciones) y **en reposo** (discos, backups, columnas sensibles). La gestión de claves (KMS, Vault) es tan importante como el algoritmo: una clave filtrada anula cualquier criptografía.

```bash
# Cifrar un archivo con OpenSSL (AES-256 con salt)
openssl enc -aes-256-cbc -pbkdf2 -salt -in datos.txt -out datos.enc
# Descifrar
openssl enc -d -aes-256-cbc -pbkdf2 -in datos.enc -out datos.txt
```

---

## 4. Superficie de ataque y defensa en profundidad

La **superficie de ataque** es el conjunto de puntos donde un atacante puede interactuar con el sistema: puertos abiertos, endpoints, formularios, APIs, dependencias, credenciales, interfaces de administración. Reducirla es una de las acciones de mayor retorno.

```text
        Internet
           |
     [ WAF / CDN ]        <- capa 1: filtra tráfico malicioso
           |
   [ Load Balancer ]      <- capa 2: TLS, rate limiting
           |
   [ API Gateway ]        <- capa 3: authn/authz, throttling
           |
 [ App servers ]          <- capa 4: validación, sesiones seguras
           |
 [ Base de datos ]        <- capa 5: cifrado, red privada, mínimos privilegios
           |
 [ Backups / KMS ]        <- capa 6: integridad, acceso restringido
```

**Defensa en profundidad** significa que ninguna capa es la única barrera: si el WAF falla, la validación de la app sigue defendiendo; si la app falla, la base de datos aislada y cifrada limita el daño. Principios complementarios: **mínimo privilegio**, **separación de funciones** y **fallar de forma segura** (deny by default).

---

## Actividad práctica

- Enumera la superficie de ataque de una aplicación de ejemplo (frontend, API, base de datos) y clasifica cada punto por criticidad.
- Diseña un flujo de autenticación con MFA y un esquema RBAC para tres roles, indicando dónde se valida la autorización.
- Cifra un archivo con OpenSSL y verifica que el descifrado con clave incorrecta falla, documentando el resultado.

## Resumen

- La tríada CIA da un marco objetivo para evaluar controles de seguridad.
- Autenticación identifica; autorización decide; ambas se validan en el servidor.
- Usa primitivas criptográficas estándar y gestiona bien las claves.
- Reducir la superficie de ataque y aplicar defensa en profundidad limita el impacto de un fallo.

## Recursos recomendados

- NIST Cybersecurity Framework (CSF)
- OWASP Top 10 y OWASP ASVS (Application Security Verification Standard)
- NIST SP 800-63B (Digital Identity Guidelines)
- Documentación oficial de OpenSSL y del algoritmo Argon2
