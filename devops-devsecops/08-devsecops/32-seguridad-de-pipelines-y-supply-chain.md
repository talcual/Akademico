# Seguridad de pipelines y Supply Chain Security

**Categoría:** Arquitectura DevSecOps y automatización de seguridad
**Nivel:** avanzado
**Duración estimada:** 4 horas

---

## Objetivos de aprendizaje

Al finalizar este tema, el estudiante será capaz de:

- Explicar el marco SLSA y sus niveles de garantía de la cadena de suministro.
- Firmar artefactos y verificar su procedencia con Sigstore/cosign.
- Gestionar secretos en CI y defenderse de ataques a la cadena de suministro.

---

## 1. La cadena de suministro de software

Tu producto no es solo tu código: incluye dependencias, imágenes base, herramientas de build, runners de CI y registries. Cada eslabón es un vector de ataque.

```text
Desarrollador -> Repo -> CI Runner -> Build -> Artefacto -> Registry -> Deploy
     |            |         |           |          |           |          |
  credenciales  código   ejecución   toolchain   firma     integridad  política
  comprometidas alterado  maliciosa  troyanizada  y SBOM    y escaneo  de admisión
```

Ataques famosos: SolarWinds (build comprometido), event-stream (paquete npm malicioso), Codecov (script de CI alterado), y artefactos alterados en registries públicos. La lección común: **verifica, no confíes**.

---

## 2. SLSA: niveles de garantía

**SLSA** (Supply-chain Levels for Software Artifacts) define niveles crecientes de garantía sobre cómo se construyó un artefacto.

| Nivel | Garantía | Requisitos clave |
|-------|----------|------------------|
| SLSA 1 | Procedencia documentada | Build scripted, provenance generada |
| SLSA 2 | Build con servicio alojado | Build en plataforma, provenance firmada |
| SLSA 3 | Build endurecido | Aislamiento, no manipulable por el autor |
| SLSA 4 | Revisión y hermeticidad | Doble revisión, build hermético y reproducible |

La **provenance** es un documento firmado que describe: quién construyó, con qué código y fuente, con qué builder y parámetros. Permite verificar que el artefacto que despliegas corresponde al commit que revisaste.

```json
{
  "_type": "https://in-toto.io/Statement/v1",
  "subject": [{"name": "mi-app", "digest": {"sha256": "ab12..."}}],
  "predicateType": "https://slsa.dev/provenance/v1",
  "predicate": {
    "buildDefinition": {
      "buildType": "https://example.com/build",
      "externalParameters": {"source": "git+https://repo@commit"}
    },
    "runDetails": {"builder": {"id": "ci-builder@v1"}}
  }
}
```

---

## 3. Firmas de artefactos con Sigstore/cosign

**Sigstore** ofrece firma sin gestión manual de claves mediante identidad OIDC (keyless), transparencia (Rekor) y verificación.

```bash
# Firma keyless: usa la identidad OIDC del runner de CI
cosign sign mi-registry/mi-app:1.0.0

# Verificación contra la identidad esperada
cosign verify mi-registry/mi-app:1.0.0 \
  --certificate-identity="https://github.com/org/repo/.github/workflows/ci.yml@refs/heads/main" \
  --certificate-oidc-issuer="https://token.actions.githubusercontent.com"

# Adjuntar SBOM al artefacto y firmarlo
cosign attach sbom --sbom sbom.json mi-registry/mi-app:1.0.0
cosign sign --attachment sbom mi-registry/mi-app:1.0.0
```

La **transparencia** (Rekor) registra cada firma en un log público e inmutable, de modo que un artefacto firmado no puede negarse ni alterarse sin dejar rastro. En despliegue, una política de admisión (p. ej. Kyverno, OPA Gatekeeper) rechaza imágenes sin firma o provenance válida.

---

## 4. Secretos en CI y defensa de la cadena

**Gestión de secretos** en pipelines:

| Mala práctica | Buena práctica |
|---------------|----------------|
| Secretos en el YAML del repo | Secret store (Vault, KMS, secret manager) |
| Variables de entorno globales con acceso amplio | Secretos por entorno, scope mínimo |
| Tokens de larga vida | Tokens efímeros/OIDC federado |
| Secretos en logs | Enmascarado y redacción |
| Credenciales compartidas | Identidades por job/servicio |

```yaml
# Ejemplo conceptual: OIDC federado evita secretos estáticos
permissions:
  id-token: write     # permite obtener token OIDC efímero
  contents: read
steps:
  - uses: aws-actions/configure-aws-credentials@v4
    with:
      role-to-assume: arn:aws:iam::123:role/ci-deploy
      aws-region: us-east-1
```

**Defensas de cadena de suministro:**

- Fija acciones de GitHub por **SHA completo**, no por tag mutable.
- Usa runners efímeros y aislados por job.
- Aplica mínimo privilegio al token del CI.
- Verifica firmas y provenance en el despliegue.
- Monitorea dependencias (SCA) y bloquea paquetes typosquatting.
- Genera SBOM y guárdalo firmado junto al artefacto.

```text
Cadena segura = código revisado + build aislado + provenance firmada
              + artefacto firmado + despliegue con política de admisión
```

---

## Actividad práctica

- Configura cosign keyless en un workflow de CI y verifica la firma desde otro job con la identidad esperada.
- Escribe una política de admisión (Kyverno u OPA) que rechace imágenes sin firma válida.
- Audita un pipeline de ejemplo para detectar acciones fijadas por tag, secretos estáticos y permisos excesivos; propón correcciones.

## Resumen

- La cadena de suministro incluye muchos eslabones, todos atacables; verificar es esencial.
- SLSA define niveles de garantía sobre build y provenance.
- Sigstore/cosign permite firmar y verificar artefactos con transparencia.
- Secretos efímeros (OIDC), runners aislados y políticas de admisión cierran la cadena.

## Recursos recomendados

- SLSA (Supply-chain Levels for Software Artifacts)
- Sigstore y cosign
- in-toto (framework de integridad de la cadena de suministro)
- NIST SP 800-204D (Software Supply Chain Security)
