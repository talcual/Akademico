# Infraestructura tecnológica

**Categoría:** Ciclo de vida del software y fundamentos tecnológicos
**Nivel:** principiante
**Duración estimada:** 3 horas

---

## Objetivos de aprendizaje

Al finalizar este tema, el estudiante será capaz de:

- Identificar los componentes básicos de una infraestructura: servidores, redes y almacenamiento.
- Explicar el papel de los balanceadores de carga y la segmentación de red.
- Comparar modelos on-premise, nube e híbrido y sus implicaciones operativas.

---

## 1. Componentes de una infraestructura

La infraestructura es la base física o virtual donde corren las aplicaciones. Sus bloques fundamentales:

```text
                ┌─────────────── Internet ───────────────┐
                │                                        │
          ┌─────▼─────┐                          ┌───────▼──────┐
          │ Balanceador│                          │   Firewall   │
          └─────┬─────┘                          └───────┬──────┘
                │                                        │
        ┌───────▼────────┐                       ┌───────▼──────┐
        │ Servidores app │◄──── Red interna ────►│  Servidores  │
        └───────┬────────┘                       │     BD       │
                │                                └───────┬──────┘
        ┌───────▼────────┐                       ┌───────▼──────┐
        │ Almacenamiento │                       │   Backups    │
        └────────────────┘                       └──────────────┘
```

| Componente | Función | Ejemplo |
|------------|---------|---------|
| Servidor | Ejecuta procesos/aplicaciones | VM Linux, instancia cloud |
| Red | Conecta componentes | VPC, subredes, DNS |
| Balanceador | Distribuye tráfico | Nginx, ALB, HAProxy |
| Almacenamiento | Persiste datos | SSD, S3, volúmenes EBS |
| Firewall | Filtra tráfico | Security groups, iptables |

---

## 2. Servidores: físicos, virtuales y contenedores

Un **servidor** es una máquina que ofrece servicios a otras. Hoy conviven varias formas:

| Tipo | Aislamiento | Arranque | Uso típico |
|------|-------------|----------|------------|
| Bare metal | Ninguno (físico) | Lento | Cargas intensivas |
| Máquina virtual | Hipervisor | Minutos | Aislamiento fuerte |
| Contenedor | Namespaces/cgroups | Segundos | Microservicios |
| Serverless | Plataforma | Milisegundos | Funciones event-driven |

La evolución del cómputo va de más control y menos densidad a más densidad y menos gestión:

```text
Bare metal ─► VM ─► Contenedor ─► Serverless
  control ▲                          ▲ densidad
```

---

## 3. Redes y balanceadores de carga

### Conceptos de red esenciales

Conceptos clave: **IP** (dirección de un host), **DNS** (traduce nombres a IPs), **subred/VPC** (segmento de red aislado), **puerto** (80 HTTP, 443 HTTPS, 22 SSH) y **NAT** (salida a internet desde redes privadas).

### Balanceo de carga

El balanceador reparte peticiones entre varios servidores para evitar sobrecarga y dar alta disponibilidad.

```text
                 ┌──────────────┐
Clientes ───────►│ Balanceador  │
                 └──┬────┬────┬─┘
                    ▼    ▼    ▼
                  [S1] [S2] [S3]
```

Algoritmos comunes:

| Algoritmo | Descripción |
|-----------|-------------|
| Round robin | Turnos equitativos |
| Least connections | Al de menos conexiones activas |
| IP hash | Misma IP → mismo servidor (sesión) |
| Weighted | Distribución por capacidad |

Conceptos asociados: **health checks** (detectar servidores caídos), **sticky sessions** (afinidad de sesión) y **terminación TLS** (descifrar HTTPS en el balanceador).

---

## 4. Almacenamiento

| Tipo | Acceso | Ejemplo | Uso |
|------|--------|---------|-----|
| Bloque | Disco a VM | EBS, SSD | Bases de datos |
| Archivo | Sistema compartido | NFS | Directorios compartidos |
| Objeto | Por API/clave | S3, GCS | Archivos, backups, media |

Reglas prácticas: los datos críticos necesitan **replicación** y **backups probados**. Un backup que nunca se restauró no es un backup, es una esperanza.

---

## 5. On-premise vs cloud vs híbrido

| Modelo | Control | Costo inicial | Escalabilidad | Gestión |
|--------|---------|---------------|---------------|---------|
| On-premise | Total | Alto (CAPEX) | Limitada | Propia |
| Cloud | Compartido | Bajo (OPEX) | Elástica | Proveedor |
| Híbrido | Mixto | Medio | Flexible | Mixta |

- **On-premise**: control total, pero alto costo de hardware y operación. **Cloud**: pago por uso y elasticidad, con atención al *vendor lock-in* y a los costos variables. **Híbrido**: combina ambos, con mayor complejidad de conectividad y gobierno.

Modelos de servicio cloud:

```text
IaaS: alquilas infraestructura (VMs, red)  ─► más control
PaaS: alquilas plataforma (runtime, BD)    ─► más productividad
SaaS: alquilas la aplicación completa       ─► menos gestión
```

---

## Actividad práctica

- Diseña en un diagrama ASCII una arquitectura de dos capas (balanceador + dos servidores web + una base de datos) explicando puertos y flujo.
- Compara los costos y riesgos de desplegar una aplicación pequeña on-premise frente a cloud usando una tabla.

## Resumen

- La infraestructura se compone de servidores, red, balanceadores y almacenamiento.
- Máquinas virtuales y contenedores ofrecen distintos niveles de aislamiento y densidad.
- Los balanceadores dan disponibilidad mediante algoritmos y health checks.
- El almacenamiento por bloques, archivos u objetos cubre necesidades distintas.
- On-prem, cloud e híbrido tienen compromisos de control, costo y escalabilidad.

## Recursos recomendados

- Documentación de AWS sobre arquitectura de redes y VPC.
- *Computer Networking: A Top-Down Approach* (Kurose y Ross).
- Guía de Nginx sobre balanceo de carga y proxies inversos.
- Documentación de Kubernetes sobre redes de servicios.
