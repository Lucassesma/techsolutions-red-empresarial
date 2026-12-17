# Servidor DHCP

## Datos del servidor

| Parámetro | Valor |
|-----------|-------|
| Nombre | Servidor DHCP |
| Puerto | SW1 Fa0/1 (VLAN 30, Servicios) |
| IP fija | 192.168.30.20 |
| Máscara | 255.255.255.0 (/24) |
| Puerta de enlace | 192.168.30.1 |
| DNS | 192.168.30.10 |

Le he puesto IP fija porque el `ip helper-address` del MLS apunta a 192.168.30.20. Si el servidor cogiera su IP por DHCP y le tocara otra, el relay dejaría de funcionar.

## Pools

| Pool | Red | Puerta de enlace | DNS | IP inicial | Máx. usuarios | Rango |
|------|-----|------------------|-----|------------|---------------|-------|
| ADMIN | 192.168.10.0/24 | 192.168.10.1 | 192.168.30.10 | 192.168.10.50 | 205 | .50 a .254 |
| VENTAS | 192.168.20.0/24 | 192.168.20.1 | 192.168.30.10 | 192.168.20.50 | 205 | .50 a .254 |
| SERVICIOS | 192.168.30.0/24 | 192.168.30.1 | 192.168.30.10 | 192.168.30.50 | 205 | .50 a .254 |

### Direcciones reservadas

Los tres pools empiezan en la .50, así que de la .1 a la .49 el DHCP no reparte nada. En ese hueco están:

- La .1 de cada red, que es el gateway (la SVI del MLS).
- 192.168.30.10, el servidor DNS.
- 192.168.30.20, este servidor.

Lo que sobra hasta la .49 queda libre por si más adelante hay que meter equipos con IP fija, como una impresora u otro servidor. De esta forma nunca se reparte una IP que ya esté usando alguien.

En el servidor DNS he dejado el servicio DHCP apagado para que solo haya un servidor repartiendo IP en la red.

## DHCP relay

Cuando un PC arranca sin IP, la pide con un DHCP Discover que se envía por broadcast. Un broadcast no pasa de una VLAN a otra porque el MLS no lo enruta. Sin hacer nada más, la petición de un PC de Administración o de Ventas se quedaría en su VLAN y el servidor, que está en la 30, no se enteraría.

Por eso en el MLS configuré el relay en las SVI de las VLAN 10 y 20:

```
interface Vlan10
 ip helper-address 192.168.30.20
interface Vlan20
 ip helper-address 192.168.30.20
```

El MLS coge el broadcast y se lo manda al servidor en unicast. En el paquete mete la IP de la SVI por la que entró la petición (el campo giaddr), y con eso el servidor sabe de qué pool tiene que sacar la dirección.

### Por qué no hace falta en la VLAN 30

El servidor está en la misma VLAN y la misma subred que los equipos de Servicios. El broadcast de PC-SRV llega al servidor directamente por SW1 sin pasar por el MLS, así que no hay nada que reenviar.

## Pruebas

Los tres PCs están en modo DHCP. Esto es lo que recibió cada uno:

| Equipo | VLAN | IP | Puerta de enlace | DNS | Servidor DHCP |
|--------|------|----|------------------|-----|---------------|
| PC-Admin | 10 | 192.168.10.50 | 192.168.10.1 | 192.168.30.10 | 192.168.30.20 |
| PC-Ventas | 20 | 192.168.20.50 | 192.168.20.1 | 192.168.30.10 | 192.168.30.20 |
| PC-SRV | 30 | 192.168.30.50 | 192.168.30.1 | 192.168.30.10 | 192.168.30.20 |

En PC-Admin y PC-Ventas el campo "DHCP Servers" pone 192.168.30.20, que es de otra red. Es la prueba de que la petición llegó al servidor gracias al relay.

### Capturas

<!-- Cambia los nombres por los de tus archivos en evidencias/ -->
![Pools del servidor DHCP](../evidencias/fase5-dhcp-pools.png)
![ipconfig /all PC-Admin](../evidencias/fase5-pc-admin-ipconfig.png)
![ipconfig /all PC-Ventas](../evidencias/fase5-pc-ventas-ipconfig.png)
![ipconfig /all PC-SRV](../evidencias/fase5-pc-srv-ipconfig.png)
![Pings a los servidores](../evidencias/fase5-pings-servidores.png)
