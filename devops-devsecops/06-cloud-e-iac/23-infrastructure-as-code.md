# Infrastructure as Code

**Categoría:** Cloud Computing e infraestructura como código
**Nivel:** intermedio
**Duración estimada:** 3 horas

---

## Objetivos de aprendizaje

Al finalizar este tema, el estudiante será capaz de:

- Diferenciar el enfoque declarativo del imperativo y explicar la idempotencia.
- Escribir y aplicar configuración de Terraform con gestión de estado.
- Reutilizar código con módulos y aplicar el modelo GitOps.

---

## 1. ¿Qué es Infrastructure as Code (IaC)?

**IaC** es gestionar la infraestructura (redes, servidores, bases de datos) mediante archivos de definición versionados, en lugar de hacerlo a mano por consola o interfaz web. La infraestructura se trata como código: se revisa, se prueba y se versiona.

Beneficios:

- **Reproducibilidad**: el mismo código crea el mismo entorno.
- **Versionado y auditoría**: el historial de Git explica quién cambió qué.
- **Automatización**: integrable en pipelines CI/CD.
- **Documentación viva**: el código describe la infraestructura real.

---

## 2. Declarativo vs. imperativo

| Enfoque | Cómo describes | Ejemplo | Idempotente |
|---------|----------------|---------|-------------|
| Imperativo | Los pasos a ejecutar | "crea VM, instala nginx, abre puerto" | No por defecto |
| Declarativo | El estado final deseado | "quiero 3 VMs con nginx" | Sí |

En el enfoque declarativo tú describes el **qué**; la herramienta (Terraform, Pulumi) calcula el **cómo** y reconcilia el estado actual con el deseado.

---

## 3. Idempotencia: el corazón de IaC

**Idempotencia** significa que aplicar la misma configuración varias veces produce el mismo resultado, sin efectos duplicados. Si ya existen los 3 servidores deseados, aplicar de nuevo no crea 6.

Esto permite ejecutar `apply` cuantas veces haga falta con seguridad: solo cambia lo que difiere del estado deseado (si ya hay 3 servidores, un nuevo `apply` reporta "No changes").

---

## 4. Terraform: el estándar de facto

Terraform es una herramienta declarativa y **agnóstica de proveedor**: usa el mismo lenguaje (HCL) para AWS, Azure, GCP y cientos de servicios.

```hcl
# provider.tf — proveedor y versión
terraform {
  required_providers {
    aws = { source = "hashicorp/aws", version = "~> 5.0" }
  }
}
provider "aws" { region = "eu-west-1" }
```

```hcl
# main.tf — recurso declarado
resource "aws_instance" "web" {
  ami           = "ami-0abcdef1234567890"
  instance_type = "t3.micro"
  tags          = { Name = "web-server", Environment = "dev" }
}
```

Ciclo de trabajo básico:

```bash
terraform init      # descarga providers y prepara el directorio
terraform plan      # muestra qué cambios se harían (sin aplicar)
terraform apply     # aplica los cambios (pide confirmación)
terraform destroy   # elimina toda la infraestructura gestionada
```

**Siempre revisa `plan` antes de `apply`.** Es la red de seguridad que evita destrucciones accidentales.

---

## 5. El estado de Terraform

Terraform guarda en un archivo de **estado** (`terraform.tfstate`) el mapeo entre tu código y los recursos reales. Ese archivo es la memoria de Terraform: sin él, no sabe qué gestiona.

| Problema | Solución |
|----------|----------|
| Estado local compartido por error | Usar **backend remoto** |
| Escrituras concurrentes | **Bloqueo de estado** (locking) |
| Estado con secretos en texto plano | Backend cifrado + acceso restringido |

Configura un backend remoto (por ejemplo, `s3` con `dynamodb_table` para el bloqueo y `encrypt = true`) para compartir el estado de forma segura.

**Regla crítica:** nunca edites el estado a mano ni lo subas a Git. Un estado corrupto puede dejar recursos huérfanos o duplicados.

---

## 6. Módulos: reutilización sin copiar y pegar

Un **módulo** es un conjunto de recursos empaquetados y parametrizables. Encapsula patrones (por ejemplo, "una VPC estándar") y evita duplicar código.

```hcl
# Uso de un módulo de red
module "vpc" {
  source = "./modules/vpc"
  cidr_block   = "10.0.0.0/16"
  environment  = "prod"
  azs          = ["eu-west-1a", "eu-west-1b"]
}
```

| Práctica | Recomendación |
|----------|---------------|
| Estructura | `modules/` para reutilizable, `environments/` por entorno |
| Variables | Con `description` y `type`; validar cuando aplique |
| Versiones | Fijar versiones de módulos y providers |

---

## 7. GitOps: Git como fuente de verdad

**GitOps** lleva IaC un paso más allá: el repositorio Git es la **única fuente de verdad** del estado deseado, y un agente (Argo CD o Flux) reconcilia continuamente el clúster con lo declarado, comparando el estado deseado con el real y aplicando las diferencias de forma automática.

- **Pull-based**: el agente lee del repo, no recibe pushes externos.
- **Auto-reparación**: si alguien cambia algo a mano, se revierte al estado de Git.
- **Auditoría**: cada cambio queda en el historial de commits.

---

## Actividad práctica

- Escribe un `main.tf` que cree un bucket de almacenamiento y ejecuta `plan` para verificar que no hay errores de sintaxis.
- Crea un módulo reutilizable que reciba un nombre y un entorno como variables, e instálalo desde dos configuraciones distintas.

## Resumen

- IaC declara el estado deseado de forma reproducible y versionada; la idempotencia garantiza resultados estables.
- Terraform usa HCL, requiere gestión cuidadosa del estado remoto y bloqueado, y se organiza con módulos.
- GitOps convierte Git en la fuente de verdad con reconciliación automática.

## Recursos recomendados

- Documentación oficial de Terraform ("Introduction", "State", "Modules").
- Documentación oficial de Argo CD y Flux (conceptos de GitOps).
- Libro *Terraform: Up & Running* de Yevgeniy Brikman.
