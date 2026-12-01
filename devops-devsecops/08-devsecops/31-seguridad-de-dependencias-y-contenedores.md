# Seguridad de dependencias y contenedores

**Categoría:** Arquitectura DevSecOps y automatización de seguridad
**Nivel:** avanzado
**Duración estimada:** 3 horas

---

## Objetivos de aprendizaje

Al finalizar este tema, el estudiante será capaz de:

- Generar y usar SBOM para conocer la composición del software.
- Escanear imágenes de contenedor e integrar su seguridad en el pipeline.
- Aplicar firma de imágenes y usar registries confiables para garantizar procedencia.

---

## 1. SBOM: la lista de ingredientes del software

Un **SBOM** (Software Bill of Materials) es un inventario legible por máquina de todos los componentes de un artefacto: librerías, versiones, licencias y relaciones. Permite responder rápido ante una CVE: *¿usamos la versión afectada?*

| Formato | Estándar | Uso |
|---------|----------|-----|
| SPDX | Linux Foundation / ISO | Amplio, orientado a licencias |
| CycloneDX | OWASP | Enfocado en seguridad y dependencias |
| SWID | NIST | Identificación de software instalado |

```bash
# Generar un SBOM con Syft en formato CycloneDX
syft mi-app:latest -o cyclonedx-json > sbom.json

# Escanear el SBOM en busca de vulnerabilidades con Grype
grype sbom:sbom.json --fail-on high
```

El SBOM debe generarse en el build y **adjuntarse al artefacto**, de modo que puedas auditar retroactivamente qué contenían las versiones desplegadas.

---

## 2. Escaneo de imágenes de contenedor

Una imagen incluye SO base, runtime y librerías: cada capa es una fuente potencial de CVEs. El escaneo busca vulnerabilidades en todas las capas.

```bash
# Escanear una imagen con Trivy
trivy image --severity HIGH,CRITICAL --exit-code 1 mi-app:latest

# Escanear la configuración del Dockerfile (misconfigurations)
trivy config ./Dockerfile
```

Buenas prácticas para reducir superficie:

```dockerfile
# Dockerfile mínimo y seguro (concepto)
FROM python:3.12-slim AS base
RUN useradd -m appuser
WORKDIR /app
COPY --chown=appuser requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY --chown=appuser . .
USER appuser
```

| Práctica | Beneficio |
|----------|-----------|
| Imagen base mínima (slim/distroless) | Menos paquetes = menos CVEs |
| Usuario no root | Reduce impacto de compromiso |
| Multi-stage build | Descarta toolchain de compilación |
| Pin de versiones por digest | Reproducibilidad e integridad |
| Escaneo en CI | Detecta antes de publicar |

---

## 3. Dependabot, Renovate y actualización continua

Las dependencias desactualizadas son la causa más común de vulnerabilidades explotables. Automatiza la actualización:

```yaml
# .github/dependabot.yml (ejemplo)
version: 2
updates:
  - package-ecosystem: "pip"
    directory: "/"
    schedule:
      interval: "weekly"
    open-pull-requests-limit: 10
  - package-ecosystem: "docker"
    directory: "/"
    schedule:
      interval: "weekly"
```

**Renovate** es una alternativa con reglas de agrupación y auto-merge por política. Combinado con un pipeline que ejecuta SCA y pruebas, las actualizaciones llegan con validación automática.

Reglas clave:

- Fija versiones exactas o con lockfile en producción.
- Revisa cambios mayores manualmente; auto-merge solo tras pasar tests.
- Nunca ignores un CVE crítico sin mitigación compensatoria documentada.

---

## 4. Firmas y registries confiables

La **procedencia** (provenance) garantiza que la imagen desplegada es la que construiste y no una alterada. Dos piezas: firma de artefactos y registry confiable.

```bash
# Firmar una imagen con cosign (Sigstore)
cosign sign --key cosign.key mi-registry/mi-app:1.0.0

# Verificar la firma antes del despliegue
cosign verify --key cosign.pub mi-registry/mi-app:1.0.0

# Verificar procedencia (attestation) de build
cosign verify-attestation --key cosign.pub --type slsaprovenance \
  mi-registry/mi-app:1.0.0
```

```yaml
# Admission policy conceptual: solo imágenes firmadas del registry interno
apiVersion: policy/v1
kind: AdmissionPolicy
spec:
  match:
    images:
      - "registry.interno.com/*"
  verify:
    signatures:
      - key: "k8s://prod/cosign-pub"
```

**Registry confiable** implica: acceso autenticado, imágenes escaneadas al subir, inmutabilidad de tags (por digest), y políticas de admisión que rechacen imágenes sin firma o de orígenes no permitidos. Esto cierra el círculo entre construir, firmar y desplegar.

---

## Actividad práctica

- Genera un SBOM CycloneDX de una imagen local con Syft y escanéalo con Grype.
- Escribe un Dockerfile mínimo con usuario no root y escanéalo con Trivy config e image.
- Configura Dependabot en un repo de ejemplo y revisa el primer PR de actualización generado.

## Resumen

- El SBOM da visibilidad de la composición del software y acelera la respuesta a CVEs.
- El escaneo de imágenes debe integrarse en CI y combinarse con bases mínimas y no root.
- Dependabot y Renovate automatizan la actualización de dependencias.
- Firmas y registries confiables garantizan procedencia e integridad de lo desplegado.

## Recursos recomendados

- OWASP CycloneDX y SPDX
- Syft y Grype (Anchore)
- Trivy (Aqua Security)
- Sigstore / cosign y la especificación SLSA
