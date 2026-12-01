# Gestión y automatización de infraestructura

**Categoría:** Cloud Computing e infraestructura como código
**Nivel:** intermedio
**Duración estimada:** 3 horas

---

## Objetivos de aprendizaje

Al finalizar este tema, el estudiante será capaz de:

- Diferenciar aprovisionamiento de configuración y elegir la herramienta adecuada.
- Automatizar configuración de servidores con Ansible.
- Detectar y corregir drift, y diseñar entornos efímeros.

---

## 1. Aprovisionamiento vs. configuración

Hay dos capas complementarias en la gestión de infraestructura:

| Capa | Qué hace | Herramientas típicas |
|------|----------|----------------------|
| Aprovisionamiento | Crea los recursos (VMs, redes, BD) | Terraform, CloudFormation |
| Configuración | Prepara el software dentro (paquetes, servicios) | Ansible, Chef, Puppet |

Ambas se combinan: primero aprovisionas (Terraform crea la VM y la red), luego configuras (Ansible instala nginx y arranca el servicio). Intentar hacer todo con una sola herramienta suele ser menos claro que separar responsabilidades.

---

## 2. Ansible: automatización sin agente

**Ansible** es una herramienta de configuración **sin agente** (agentless): se conecta por SSH (o WinRM) y ejecuta tareas. No requiere instalar software en los nodos gestionados, lo que simplifica el arranque.

Conceptos clave:

- **Inventario**: lista de hosts a gestionar.
- **Playbook**: archivo YAML con la secuencia de tareas.
- **Tarea (task)**: una acción concreta (instalar paquete, copiar archivo).
- **Módulo**: unidad reutilizable que implementa una acción.
- **Rol**: conjunto organizado de tareas, variables y plantillas.

El inventario (`inventory.ini`) agrupa los hosts por rol, por ejemplo un grupo `[web]` con `web1.example.com` y `web2.example.com`, y un grupo `[db]`.

---

## 3. Un playbook real

```yaml
# playbook.yml — instalar y arrancar nginx en los servidores web
- name: Configurar servidores web
  hosts: web
  become: true
  tasks:
    - name: Instalar nginx
      apt: { name: nginx, state: present, update_cache: true }

    - name: Copiar configuración
      template:
        src: nginx.conf.j2
        dest: /etc/nginx/nginx.conf
      notify: Reiniciar nginx

    - name: Asegurar que nginx está activo
      service: { name: nginx, state: started, enabled: true }

  handlers:
    - name: Reiniciar nginx
      service: { name: nginx, state: restarted }
```

```bash
ansible-playbook -i inventory.ini playbook.yml
```

Puntos importantes:

- Los **handlers** solo se ejecutan si una tarea notifica un cambio (aquí, solo si cambia la config).
- Los módulos (`apt`, `service`, `template`) son **idempotentes**: si ya está instalado, no hacen nada.
- `--check` simula la ejecución sin cambiar nada; `--diff` muestra las diferencias.

---

## 4. Inventarios dinámicos

En la nube los servidores nacen y mueren; un inventario estático queda obsoleto al instante. Los **inventarios dinámicos** consultan al proveedor para obtener los hosts actuales.

```yaml
# plugin de inventario dinámico para AWS (concepto)
plugin: amazon.aws.aws_ec2
regions: [eu-west-1]
filters: { tag:Environment: prod, instance-state-name: running }
```

Así, cuando Terraform crea una nueva instancia con la etiqueta `Environment=prod`, Ansible la descubre automáticamente en la siguiente ejecución.

---

## 5. Drift: cuando la realidad se desvía del código

El **drift** (deriva de configuración) ocurre cuando la infraestructura real difiere de lo declarado, normalmente por cambios manuales. Ejemplo: alguien abre un puerto a mano en la consola del proveedor; el código no lo refleja.

| Fuente de drift | Detección | Corrección |
|-----------------|-----------|------------|
| Cambios manuales | `terraform plan` muestra diferencias | `apply` reconcilia |
| Config editada a mano | `ansible-playbook --check` | Re-ejecutar playbook |
| Recursos huérfanos | Auditoría de inventario | Importar o destruir |

```bash
# Detectar drift en Terraform: si hay cambios, algo se modificó fuera del código
terraform plan -detailed-exitcode
# exit 0 = sin cambios | exit 2 = hay drift
```

**Estrategia:** minimiza el acceso manual a producción, aplica todo por pipeline y ejecuta detecciones de drift programadas (por ejemplo, `plan` nocturno que alerta si hay diferencias).

---

## 6. Entornos efímeros

Un **entorno efímero** se crea bajo demanda y se destruye al terminar. Es la aplicación extrema de IaC: cada rama o pull request puede tener su propia infraestructura temporal (un `terraform apply` al abrir el PR y un `terraform destroy` al cerrarlo).

Beneficios:

- **Pruebas realistas**: cada cambio se valida en un entorno completo.
- **Aislamiento**: sin conflictos entre ramas.
- **Coste controlado**: solo existe mientras se necesita.

Requisitos: IaC completo, nombres únicos por entorno y destrucción automática fiable. Si el `destroy` falla, se acumulan costes: monitorízalo.

---

## Actividad práctica

- Escribe un playbook de Ansible que instale un servidor web y configura un handler que reinicie el servicio solo cuando cambie la configuración.
- Ejecuta `terraform plan -detailed-exitcode`, modifica un recurso a mano en la nube (o simúlalo) y demuestra que el plan detecta el drift.

## Resumen

- Aprovisionamiento (Terraform) y configuración (Ansible) son capas complementarias.
- Ansible es agentless, idempotente y se apoya en inventarios, playbooks, roles y handlers.
- El drift se detecta con `plan`/`--check` y se corrige volviendo al estado declarado; los entornos efímeros aplican IaC al extremo.

## Recursos recomendados

- Documentación oficial de Ansible ("Playbooks", "Inventory", "Handlers").
- Documentación oficial de Terraform ("Detecting drift", "State").
- Libro *Ansible for DevOps* de Jeff Geerling.
