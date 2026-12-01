# Fundamentos de virtualización

**Categoría:** Contenedores y virtualización
**Nivel:** intermedio
**Duración estimada:** 3 horas

---

## Objetivos de aprendizaje

Al finalizar este tema, el estudiante será capaz de:

- Explicar qué es la virtualización y qué problemas resuelve.
- Diferenciar hipervisores de tipo 1 y tipo 2 con ejemplos reales.
- Describir cómo funciona una máquina virtual y su ciclo de vida.
- Contrastar contenedores y VMs en términos de aislamiento, rendimiento y uso.

---

## 1. ¿Qué es la virtualización?

Virtualizar es abstraer recursos físicos (CPU, memoria, disco, red) para presentarlos como varios recursos lógicos independientes. Un único servidor físico puede ejecutar múltiples sistemas operativos aislados, cada uno creyendo que tiene hardware propio.

Sin virtualización, cada aplicación requería su propio servidor físico: infrautilización enorme (típicamente 10-15 % de uso) y aprovisionamiento lento (semanas). Con virtualización, consolidas cargas, reduces costos y provisionas en minutos.

```text
SIN VIRTUALIZACIÓN              CON VIRTUALIZACIÓN
+---------+---------+           +-------------------------+
| App A   | App B   |           | Host físico             |
| SO A    | SO B    |           | +-------+ +-------+     |
| HW A    | HW B    |           | | VM A  | | VM B  |     |
+---------+---------+           | | App+SO| | App+SO|     |
 2 servidores físicos           | +-------+ +-------+     |
                                | Hipervisor              |
                                +-------------------------+
                                 1 servidor físico
```

---

## 2. Hipervisores tipo 1 y tipo 2

El **hipervisor** es la capa que crea y gestiona máquinas virtuales, repartiendo los recursos físicos entre ellas.

**Tipo 1 (bare-metal).** Se ejecuta directamente sobre el hardware, sin sistema operativo anfitrión intermedio. Máximo rendimiento y seguridad; es lo estándar en centros de datos y nube (VMware ESXi, Hyper-V, Xen, KVM).

**Tipo 2 (hosted).** Se ejecuta como una aplicación sobre un SO anfitrión. Más fácil de instalar, ideal para escritorio y pruebas, pero con más sobrecarga (VirtualBox, VMware Workstation, Parallels, QEMU).

```text
TIPO 1 (bare-metal)          TIPO 2 (hosted)
+------------------+         +------------------+
|  VM  |  VM  | VM |         |  VM  |  VM      |
+------------------+         +------------------+
|   Hipervisor     |         |   Hipervisor     |
+------------------+         +------------------+
|   Hardware       |         | SO anfitrión     |
+------------------+         +------------------+
                             |   Hardware       |
                             +------------------+
```

| Característica | Tipo 1 | Tipo 2 |
|----------------|--------|--------|
| Ubicación | Sobre hardware | Sobre SO |
| Rendimiento | Alto | Medio |
| Uso típico | Datacenter, nube | Escritorio, desarrollo |
| Latencia | Baja | Mayor |
| Ejemplos | ESXi, KVM, Hyper-V | VirtualBox, VMware Workstation |

---

## 3. Anatomía de una máquina virtual

Una VM contiene un sistema operativo completo (kernel incluido) más la aplicación. El hipervisor emula hardware virtual: CPU virtual, RAM, discos virtuales (VMDK, qcow2), tarjetas de red virtuales.

Componentes clave:

| Componente | Función |
|------------|---------|
| vCPU | Núcleos virtuales asignados desde el host |
| vRAM | Memoria reservada o compartida |
| Disco virtual | Archivo que simula un disco (qcow2, VMDK, VHD) |
| vNIC | Interfaz de red virtual, a menudo puente o NAT |
| Snapshot | Estado congelado de la VM para rollback |

Ciclo de vida básico:

```bash
# ejemplo conceptual con virsh (KVM/libvirt)
virsh list --all              # listar VMs
virsh start mi-vm             # encender
virsh shutdown mi-vm          # apagar ordenadamente
virsh snapshot-create-as mi-vm snap1
virsh snapshot-revert mi-vm snap1
virsh destroy mi-vm           # forzar apagado
```

Las VMs ofrecen **aislamiento fuerte**: cada una tiene su propio kernel, por lo que un fallo o exploit en una no compromete directamente a las demás. El costo es el peso (GBs), el tiempo de arranque (decenas de segundos) y la duplicación de sistemas operativos.

---

## 4. Contenedores vs VMs

Un **contenedor** no virtualiza hardware, sino el sistema operativo: comparte el kernel del host y aísla procesos mediante namespaces y cgroups. No arranca un SO, arranca un proceso.

```text
MÁQUINAS VIRTUALES              CONTENEDORES
+------+ +------+ +------+      +------+ +------+ +------+
| App  | | App  | | App  |      | App  | | App  | | App  |
| Bins | | Bins | | Bins |      | Bins | | Bins | | Bins |
| SO   | | SO   | | SO   |      +------+ +------+ +------+
+------+ +------+ +------+      |     Motor de contenedores   |
|        Hipervisor       |      +----------------------------+
+-------------------------+      |   Kernel del host (compartido)
|        Hardware         |      +----------------------------+
+-------------------------+      |        Hardware            |
                                 +----------------------------+
```

| Criterio | Máquina virtual | Contenedor |
|----------|-----------------|------------|
| Aislamiento | Fuerte (kernel propio) | Medio (kernel compartido) |
| Peso | GB | MB |
| Arranque | 30 s – minutos | Milisegundos – segundos |
| Densidad | Decenas por host | Cientos por host |
| Portabilidad | Limitada por el hipervisor | Alta (imagen OCI) |
| Caso ideal | Distintos SO, cargas pesadas | Microservicios, apps cloud-native |

**Regla mental:** las VMs aíslan *máquinas*; los contenedores aíslan *procesos*. No son enemigos: en la práctica se combinan (contenedores dentro de VMs en la nube).

---

## Actividad práctica

- Instala VirtualBox o usa una VM en la nube, crea una máquina, toma un snapshot, modifica un archivo y revierte el snapshot para comprobar el rollback.
- Compara el arranque de una VM (mide el tiempo hasta el login) con el de un contenedor (`docker run alpine echo hola`). Registra ambos tiempos y explica la diferencia.

## Resumen

- La virtualización abstrae hardware y permite consolidar cargas en menos servidores.
- Los hipervisores tipo 1 corren sobre hardware (datacenter); los tipo 2 sobre un SO (escritorio).
- Una VM incluye un SO completo, lo que da aislamiento fuerte a cambio de peso y lentitud.
- Los contenedores comparten el kernel y aíslan procesos: más ligeros y densos, con aislamiento menor.

## Recursos recomendados

- Documentación de VMware sobre "Understanding virtualization" (por nombre).
- Documentación oficial de VirtualBox, capítulo "Virtualization basics".
- Documentación de KVM y libvirt en el sitio de Red Hat.
