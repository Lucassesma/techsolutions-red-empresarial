# Incidencia: Ventas sin red

| Campo | Valor |
|-------|-------|
| Rama | `bugfix/incidencia-ventas` |
| Equipo afectado | PC-Ventas (VLAN 20) |
| Equipo con el fallo | MLS, interfaz Vlan20 |
| Commit que introdujo el fallo | `HASH_FALLO` |
| Commit que lo corrige | `HASH_CORRECCION` |

## Estado antes de la incidencia

La red funcionaba. PC-Ventas recibía por DHCP la IP 192.168.20.50, con gateway 192.168.20.1 y DNS 192.168.30.10, y resolvía `empresa.local` sin problema.

![Estado antes de la incidencia](../evidencias/fase6-antes.png)

## Síntomas

- Al pedir IP por DHCP, PC-Ventas no recibe respuesta y se queda con una dirección 169.254.x.x (APIPA). Windows se la pone sola cuando ningún servidor DHCP contesta.
- Sin una IP válida de su red, PC-Ventas no llega a su gateway ni a los servidores, y `ping empresa.local` falla.
- PC-Admin y PC-SRV siguen funcionando bien. El problema solo afecta a la VLAN 20.

![Síntomas en PC-Ventas](../evidencias/fase6-fallo.png)

## Diagnóstico

Como solo fallaba Ventas, empecé por lo que es propio de la VLAN 20 en el MLS.

| Comando | Qué buscaba | Resultado |
|---------|-------------|-----------|
| `show vlan brief` | Que Fa0/2 siguiera en la VLAN 20 | Correcto |
| `show ip interface brief` | Que la SVI Vlan20 estuviera up/up y con su IP | Correcto |
| `show running-config interface vlan 20` | La configuración completa de la SVI | Falta `ip helper-address` |
| `show running-config interface vlan 10` | Comparar con una VLAN que funciona | Vlan10 sí lo tiene |

La SVI estaba levantada, así que el enrutamiento no era el problema. Lo que fallaba era el DHCP. Sin el `ip helper-address`, el broadcast DHCP Discover de PC-Ventas se queda dentro de la VLAN 20 y nunca llega al servidor 192.168.30.20.

Para confirmarlo con Git comparé las dos últimas versiones de la configuración:

```
git log --oneline
git diff HEAD~1 HEAD
```

El diff de `configuraciones/MLS.txt` muestra que en la interfaz Vlan20 desapareció la línea `ip helper-address 192.168.30.20`, y que eso pasó en el commit `HASH_FALLO`.

![git diff con la línea eliminada](../evidencias/fase6-diff.png)

## Causa

Se eliminó el `ip helper-address 192.168.30.20` de la interfaz Vlan20 del MLS. Sin el relay, las peticiones DHCP de Ventas no salen de su VLAN.

## Corrección

En el MLS:

```
interface Vlan20
 ip helper-address 192.168.30.20
```

Después guardé con `wr`, exporté la running-config a `configuraciones/MLS.txt` y lo subí en el commit `HASH_CORRECCION`.

## Comprobación

PC-Ventas vuelve a recibir por DHCP la 192.168.20.50, con gateway 192.168.20.1 y DNS 192.168.30.10. El campo "DHCP Servers" vuelve a mostrar 192.168.30.20 y `ping empresa.local` responde.

![Estado después de la corrección](../evidencias/fase6-despues.png)

## Lo que he sacado de esto

Tener las configuraciones en Git hizo que encontrar el fallo fuera rápido. Con `git diff` se ve exactamente qué línea cambió y en qué commit, sin tener que revisar la configuración entera a mano.
