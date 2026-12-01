# Proveedores cloud

**Categoría:** Cloud Computing e infraestructura como código
**Nivel:** intermedio
**Duración estimada:** 3 horas

---

## Objetivos de aprendizaje

Al finalizar este tema, el estudiante será capaz de:

- Identificar los servicios clave equivalentes en AWS, Azure y GCP.
- Explicar las ventajas y retos de una arquitectura multicloud.
- Aplicar criterios objetivos para elegir un proveedor cloud.

---

## 1. El panorama de proveedores

Tres hiperescaladores dominan el mercado: **Amazon Web Services (AWS)**, **Microsoft Azure** y **Google Cloud Platform (GCP)**. Cada uno ofrece cientos de servicios, pero las categorías funcionales son equivalentes.

| Categoría | AWS | Azure | GCP |
|-----------|-----|-------|-----|
| Máquinas virtuales | EC2 | Virtual Machines | Compute Engine |
| Contenedores gestionados | ECS / EKS | AKS | GKE |
| Serverless (funciones) | Lambda | Azure Functions | Cloud Functions |
| Almacenamiento de objetos | S3 | Blob Storage | Cloud Storage |
| Base de datos relacional | RDS | Azure SQL / Database | Cloud SQL |
| Red virtual | VPC | Virtual Network | VPC |
| CDN | CloudFront | Front Door / CDN | Cloud CDN |
| Identidad | IAM | Entra ID | Cloud IAM |

Conocer las equivalencias permite trasladar conceptos entre nubes sin empezar de cero.

---

## 2. AWS en breve

El pionero y el de mayor cuota de mercado. Fortalezas:

- **Amplitud de servicios**: prácticamente cualquier categoría está cubierta.
- **Ecosistema y documentación**: enorme comunidad y material de aprendizaje.
- **Madurez**: servicios muy probados en producción a escala global.

Servicios de entrada típicos: EC2 (cómputo), S3 (almacenamiento), RDS (base de datos), IAM (permisos), VPC (redes).

---

## 3. Azure en breve

Fuerte en entornos empresariales y en integración con el ecosistema Microsoft (Windows, Active Directory, Office).

- **Integración empresarial**: Entra ID (antes Azure AD), licencias corporativas.
- **Híbrido**: Azure Arc y ExpressRoute facilitan conectar datacenters propios.
- **DevOps**: Azure DevOps y GitHub (mismo propietario) muy integrados.

Servicios de entrada: Virtual Machines, AKS, Blob Storage, Azure SQL, Entra ID.

---

## 4. GCP en breve

Destaca en datos, analítica, machine learning y redes globales.

- **Datos y ML**: BigQuery, Vertex AI son referentes del sector.
- **Kubernetes**: GKE es considerado el servicio gestionado de K8s más maduro (Google creó Kubernetes).
- **Red global**: su red privada de fibra ofrece latencia muy baja entre regiones.

Servicios de entrada: Compute Engine, GKE, Cloud Storage, Cloud SQL, Cloud IAM.

---

## 5. Multicloud y sus matices

**Multicloud** es usar más de un proveedor público. **Híbrido** es combinar nube pública con infraestructura propia. No son sinónimos.

| Ventaja | Reto |
|---------|------|
| Evitar dependencia (vendor lock-in) | Complejidad operativa duplicada |
| Elegir el mejor servicio por carga | Distintas identidades y redes |
| Cumplir requisitos geográficos | Costes de egreso entre nubes |
| Resiliencia ante caída de un proveedor | Equipo debe dominar varias plataformas |

**Advertencia:** multicloud no es gratis. Solo tiene sentido si hay una razón concreta (regulación, mejor servicio para una carga, continuidad). Para la mayoría de equipos, dominar **una** nube bien es mejor que usar tres a medias.

---

## 6. Criterios de elección de proveedor

No elijas por moda. Evalúa con criterios concretos:

| Criterio | Preguntas clave |
|----------|-----------------|
| Requisitos técnicos | ¿El servicio que necesito existe y es maduro? |
| Coste total (TCO) | ¿Precio, egreso de datos, soporte? |
| Cumplimiento | ¿Cumple la regulación de mi sector/país? |
| Latencia/regiones | ¿Hay región cerca de mis usuarios? |
| Ecosistema existente | ¿Mi equipo ya domina alguna plataforma? |
| Portabilidad | ¿Puedo migrar si es necesario? |

```text
 Proceso de decisión
 1. Listar requisitos técnicos y regulatorios
 2. Comparar servicios equivalentes y precios
 3. Estimar coste real (incluye egreso y soporte)
 4. Probar con una carga piloto (PoC)
 5. Decidir y documentar la justificación
```

**Consejo práctico:** reduce el lock-in usando estándares abiertos (Kubernetes, Terraform, contenedores) y evitando servicios propietarios en las capas críticas, salvo que aporten valor claro.

---

## Actividad práctica

- Construye una tabla de equivalencias para cinco servicios que necesite una app web (cómputo, BD, almacenamiento, CDN, identidad) en los tres proveedores.
- Elige un proveedor para un caso hipotético (startup europea con poco equipo y datos de salud) aplicando los seis criterios y justifica la decisión por escrito.

## Resumen

- AWS, Azure y GCP ofrecen servicios equivalentes con fortalezas distintas (amplitud, empresa, datos/ML).
- Multicloud aporta resiliencia y evita lock-in, pero multiplica la complejidad operativa.
- La elección debe basarse en requisitos técnicos, coste total, cumplimiento y ecosistema existente.

## Recursos recomendados

- Documentación oficial de AWS ("AWS Cloud Products").
- Documentación oficial de Microsoft Azure ("Azure product directory").
- Documentación oficial de Google Cloud ("Google Cloud products").
- Informes trimestrales de cuota de mercado de Synergy Research Group.
