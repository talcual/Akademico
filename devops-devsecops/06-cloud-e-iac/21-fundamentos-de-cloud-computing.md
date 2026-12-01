# Fundamentos de Cloud Computing

**Categoría:** Cloud Computing e infraestructura como código
**Nivel:** intermedio
**Duración estimada:** 3 horas

---

## Objetivos de aprendizaje

Al finalizar este tema, el estudiante será capaz de:

- Distinguir los modelos de servicio IaaS, PaaS y SaaS con ejemplos concretos.
- Explicar los modelos de despliegue (pública, privada, híbrida) y el concepto de región.
- Aplicar el modelo de responsabilidad compartida y el principio de elasticidad.

---

## 1. ¿Qué es el cloud computing?

El **cloud computing** es la entrega de recursos de cómputo (servidores, almacenamiento, redes, bases de datos) como servicio, bajo demanda y por internet, con pago por uso. En lugar de comprar hardware, se aprovisiona en minutos y se paga solo lo consumido.

Cinco características esenciales según NIST:

1. **Autoservicio bajo demanda**: aprovisionas sin intervención humana.
2. **Acceso amplio a la red**: disponible desde cualquier lugar.
3. **Multiusuario**: recursos compartidos entre clientes de forma aislada.
4. **Elasticidad rápida**: escala arriba y abajo según demanda.
5. **Servicio medido**: se paga por consumo.

---

## 2. Modelos de servicio: IaaS, PaaS, SaaS

La diferencia está en **cuánto gestiona el proveedor** y cuánto gestionas tú.

| Modelo | Tú gestionas | El proveedor gestiona | Ejemplo |
|--------|--------------|-----------------------|---------|
| IaaS | SO, runtime, apps, datos | Virtualización, hardware, red | Máquinas virtuales |
| PaaS | Apps y datos | SO, runtime, escalado | Plataforma de apps gestionada |
| SaaS | Solo tu configuración/uso | Todo lo demás | Correo, CRM en la nube |

```text
 Control ▲
         │  IaaS        PaaS        SaaS
 Apps    │   TÚ          TÚ          ──
 Runtime │   TÚ          ──          ──
 SO      │   TÚ          ──          ──
 Virt.   │   ──          ──          ──
 HW/Red  │   ──          ──          ──
         └────────────────────────────────
              (── = lo gestiona el proveedor)
```

- **IaaS**: máxima flexibilidad, máxima responsabilidad. Ideal para control total.
- **PaaS**: te centras en el código; el proveedor escala y parchea la plataforma.
- **SaaS**: consumes software terminado; no gestionas infraestructura.

---

## 3. Modelos de despliegue

| Modelo | Descripción | Cuándo usar |
|--------|-------------|-------------|
| Nube pública | Recursos de un proveedor, compartidos | Startups, carga variable |
| Nube privada | Infraestructura dedicada a una organización | Regulación estricta, datos sensibles |
| Nube híbrida | Mezcla de pública y privada | Datos sensibles on-prem + escala pública |
| Multicloud | Varios proveedores públicos | Evitar dependencia, requisitos geográficos |

La **nube híbrida** es común en empresas con sistemas legacy que no pueden migrar de golpe pero necesitan elasticidad para nuevas cargas.

---

## 4. Regiones, zonas de disponibilidad y latencia

Un proveedor organiza su infraestructura en geografía:

- **Región**: área geográfica (por ejemplo, Europa Occidental). Elige la más cercana a tus usuarios para reducir latencia y cumplir residencia de datos.
- **Zona de disponibilidad (AZ)**: uno o más datacenters aislados dentro de una región. Desplegar en varias AZ protege frente a fallos de un datacenter.

```text
 Región "eu-west"
 ┌──────────────────────────────────────────┐
 │  ┌─────────┐   ┌─────────┐   ┌─────────┐  │
 │  │  AZ-a   │   │  AZ-b   │   │  AZ-c   │  │
 │  └─────────┘   └─────────┘   └─────────┘  │
 │   datacenter   datacenter    datacenter   │
 └──────────────────────────────────────────┘
 Regla de alta disponibilidad: reparte cargas entre ≥ 2 AZ
```

**Latencia** depende de la distancia física: los datos no pueden viajar más rápido que la luz. Para usuarios en Europa, una región europea responde más rápido que una americana.

---

## 5. Elasticidad y escalabilidad

- **Escalabilidad**: capacidad de crecer (o decrecer) en recursos.
- **Elasticidad**: escalar **automáticamente** según la demanda, y volver atrás.

| Tipo de escalado | Cómo funciona |
|------------------|---------------|
| Vertical (scale up) | Más potencia a una máquina (CPU/RAM) |
| Horizontal (scale out) | Más instancias del servicio |

El escalado horizontal es preferible en la nube: es casi ilimitado y tolerante a fallos. El vertical tiene un techo físico y suele requerir reinicio.

```yaml
# Autoscaling conceptual: mantener CPU media cerca del 60 %
autoscaling:
  min_replicas: 2
  max_replicas: 20
  target_cpu_utilization: 60
```

---

## 6. Modelo de responsabilidad compartida

La seguridad **no es delegable por completo**. El proveedor y el cliente comparten responsabilidades, y el reparto cambia según el modelo de servicio.

| Capa | IaaS | PaaS | SaaS |
|------|------|------|------|
| Datos y accesos | Cliente | Cliente | Cliente |
| Aplicación | Cliente | Cliente | Proveedor |
| Runtime/SO | Cliente | Proveedor | Proveedor |
| Virtualización/red | Proveedor | Proveedor | Proveedor |
| Física | Proveedor | Proveedor | Proveedor |

**Idea clave:** el proveedor garantiza la seguridad *de* la nube; tú garantizas la seguridad *en* la nube (configuración, identidades, datos).

---

## Actividad práctica

- Clasifica cinco servicios que uses a diario (correo, base de datos gestionada, VM, contenedor gestionado, CRM) como IaaS, PaaS o SaaS y justifica.
- Dibuja un despliegue de alta disponibilidad que reparta una app entre dos zonas de disponibilidad e indica qué fallo tolera.

## Resumen

- IaaS, PaaS y SaaS difieren en cuánto gestionas tú frente al proveedor.
- Regiones y zonas de disponibilidad determinan latencia y tolerancia a fallos.
- La elasticidad escala automáticamente; la seguridad es una responsabilidad compartida donde tú proteges datos y configuración.

## Recursos recomendados

- Publicación "The NIST Definition of Cloud Computing" (NIST SP 800-145).
- Documentación oficial de AWS ("Overview of Amazon Web Services", "Regions and Availability Zones").
- Documentación oficial de Microsoft Azure ("Shared responsibility model").
