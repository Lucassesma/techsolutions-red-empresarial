# Servidor DNS

## Datos del servidor

| Parámetro | Valor |
|-----------|-------|
| Nombre | Servidor DNS |
| Puerto | SW1 Fa0/2 (VLAN 30, Servicios) |
| IP fija | 192.168.30.10 |
| Máscara | 255.255.255.0 (/24) |
| Puerta de enlace | 192.168.30.1 |
| DNS | 192.168.30.10 (él mismo) |

Tiene IP fija porque el DHCP les dice a todos los PCs que su DNS es 192.168.30.10. Si el servidor cambiara de IP, nadie podría resolver nombres.

## Registros

| Nombre | Tipo | IP |
|--------|------|----|
| empresa.local | A | 192.168.30.10 |
| dhcp.local | A | 192.168.30.20 |

Un registro A relaciona un nombre con una IPv4. Al hacer `ping empresa.local`, el PC le pregunta primero al servidor DNS qué IP tiene ese nombre y luego hace el ping a esa IP.

El dominio `.local` lo uso solo porque es una práctica de clase. En una red de verdad está reservado para mDNS, y lo normal sería usar un dominio propio o `home.arpa`.

## Cómo reciben los PCs el DNS

Ningún PC tiene el DNS puesto a mano. Se lo da el DHCP, porque los pools ADMIN, VENTAS y SERVICIOS reparten 192.168.30.10 como servidor DNS. Los PCs de las VLAN 10 y 20 llegan hasta él porque el MLS enruta entre VLAN.

## Pruebas

He probado los dos nombres desde un PC de cada departamento:

| Equipo | VLAN | `ping empresa.local` | `ping dhcp.local` |
|--------|------|----------------------|-------------------|
| PC-Admin | 10 | 192.168.30.10, responde | 192.168.30.20, responde |
| PC-Ventas | 20 | 192.168.30.10, responde | 192.168.30.20, responde |
| PC-SRV | 30 | 192.168.30.10, responde | 192.168.30.20, responde |

### Capturas

<!-- Cambia los nombres por los de tus archivos en evidencias/ -->
![Registros del servidor DNS](../evidencias/fase5-dns-registros.png)
![Resolución desde PC-Admin](../evidencias/fase5-pc-admin-dns.png)
![Resolución desde PC-Ventas](../evidencias/fase5-pc-ventas-dns.png)
![Resolución desde PC-SRV](../evidencias/fase5-pc-srv-dns.png)
