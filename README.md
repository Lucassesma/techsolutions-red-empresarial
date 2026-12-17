# TechSolutions: red empresarial con VLAN, OSPF, DHCP y DNS

Práctica integradora de Redes de 2º de ASIR. Es la red de una empresa ficticia, TechSolutions, montada en Cisco Packet Tracer. Las configuraciones están versionadas en este repositorio como si las mantuviera un equipo de sistemas: cada cambio va en su rama y entra en `main` por Pull Request.

Autor: Lucas Sesma Vinck

## Qué hay en la red

- Tres departamentos separados por VLAN: Administración (10), Ventas (20) y Servicios (30). Más adelante se añade Recursos Humanos (40).
- Un switch multicapa (MLS) que enruta entre VLAN con SVI.
- Un router (R1) unido al MLS por un enlace /30, con OSPF en el área 0.
- Un servidor DHCP con un pool por departamento y relay en el MLS para las VLAN que no están en su subred.
- Un servidor DNS con los registros `empresa.local` y `dhcp.local`.

Los servidores tienen IP fija y todos los PCs reciben la suya por DHCP.

## Topología

| Origen | Destino | Tipo de puerto |
|--------|---------|----------------|
| R1 G0/0 | MLS G0/1 | Enlace de capa 3 (10.0.0.0/30) |
| MLS Fa0/1 | PC-Admin | Acceso VLAN 10 |
| MLS Fa0/2 | PC-Ventas | Acceso VLAN 20 |
| MLS Fa0/24 | SW1 Fa0/24 | Trunk 802.1Q (solo VLAN 30) |
| SW1 Fa0/1 | Servidor DHCP | Acceso VLAN 30 |
| SW1 Fa0/2 | Servidor DNS | Acceso VLAN 30 |
| SW1 Fa0/3 | PC-SRV | Acceso VLAN 30 |

## Direccionamiento

| Segmento | Red | Gateway |
|----------|-----|---------|
| VLAN 10, Administración | 192.168.10.0/24 | 192.168.10.1 |
| VLAN 20, Ventas | 192.168.20.0/24 | 192.168.20.1 |
| VLAN 30, Servicios | 192.168.30.0/24 | 192.168.30.1 |
| Enlace R1–MLS | 10.0.0.0/30 | MLS 10.0.0.1, R1 10.0.0.2 |
| Servidor DNS | 192.168.30.10 | 192.168.30.1 |
| Servidor DHCP | 192.168.30.20 | 192.168.30.1 |

## Estructura del repositorio

```
configuraciones/   running-config exportada de MLS, R1 y SW1
servidores/        configuración y pruebas de los servidores DHCP y DNS
documentacion/     direccionamiento, topología e incidencias
evidencias/        capturas de los comandos y las pruebas
packet-tracer/     archivo .pkt con la red
```

Git guarda copias de las configuraciones, pero no las aplica en Packet Tracer. Cada vez que cambio algo en un equipo, exporto su running-config y la subo en el mismo commit.

## Cómo se ha trabajado

Cada fase tiene su rama. Cuando la configuración funciona y está comprobada, se hace commit con las configs y las capturas, se abre una Pull Request contra `main` y se fusiona.

| Fase | Rama | Contenido | Estado |
|------|------|-----------|--------|
| 1 | `main` | Estructura del repositorio y topología física | Hecha |
| 2 | `feature/vlans` | VLAN 10, 20 y 30, puertos de acceso y trunk | Hecha |
| 3 | `feature/inter-vlan` | SVI e `ip routing` en el MLS | Hecha |
| 4 | `feature/ospf` | Enlace MLS–R1 y OSPF área 0 | Hecha |
| 5 | `feature/dhcp-dns` | Pools DHCP, relay y registros DNS | Hecha |
| 6 | `bugfix/incidencia-ventas` | Fallo provocado, diagnóstico y corrección | Pendiente |
| 7 | `feature/documentacion-*` | Conflicto, merge `--no-ff` y rebase | Pendiente |
| 8 | `feature/vlan40-rrhh` | Ampliación con la VLAN 40 de RRHH | Pendiente |

## Algunas decisiones de diseño

- El trunk entre MLS y SW1 solo deja pasar la VLAN 30. En SW1 solo hay equipos de Servicios, y el tráfico de Administración y Ventas hacia los servidores lo enruta antes el MLS, así que cruza el trunk ya etiquetado como VLAN 30.
- En OSPF, las SVI de usuarios son `passive-interface`. Las redes se anuncian igual, pero no se mandan Hellos por donde no hay ningún router.
- Los pools DHCP empiezan en la .50. De la .1 a la .49 queda reservado para el gateway, los servidores y equipos que necesiten IP fija en el futuro.
- El relay (`ip helper-address`) solo está en las VLAN 10 y 20. En la 30 el servidor DHCP está en la misma subred que los clientes y le llega el broadcast directamente.

## Cómo abrirlo

Abre el `.pkt` de `packet-tracer/` con Cisco Packet Tracer. Las capturas de cada fase están en `evidencias/` y la explicación de los servidores en `servidores/DHCP.md` y `servidores/DNS.md`.
