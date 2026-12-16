# Lab de Red Corporativa con VLANs, Inter-VLAN Routing y DHCP



Armé este laboratorio en Cisco Packet Tracer para practicar la segmentación de una red chica de oficina en dos VLANs, enrutamiento entre subredes (*Router-on-a-Stick*), asignación automática de IPs por DHCP y pruebas básicas de conectividad.



## Entorno / Topología



- **Herramienta:** Cisco Packet Tracer (archivo del proyecto: `topologia-oficina-vlans.pkt`)

- **Dispositivos:** 1 router Cisco `2911` (`R1-CORP`), 1 switch Cisco `2960-24TT` (`SW-CORE`) y 4 PCs (`PC-ADM-01`, `PC-ADM-02`, `PC-IT-01`, `PC-IT-02`).

- **Enlace trunk:** `SW-CORE (Gig0/1)` <-> `R1-CORP (Gig0/0)`



| Área | VLAN | Subred | Gateway (`R1-CORP`) | Puertos en `SW-CORE` | Rango DHCP asignado |
| --- | --- | --- | --- | --- | --- |
| Administración | VLAN 10 | `192.168.10.0/24` | `192.168.10.1` (`Gig0/0.10`) | `Fa0/1`, `Fa0/2` | `192.168.10.11` en adelante |
| Soporte IT | VLAN 20 | `192.168.20.0/24` | `192.168.20.1` (`Gig0/0.20`) | `Fa0/3`, `Fa0/4` | `192.168.20.11` en adelante |



![Topología de red con VLAN 10 y VLAN 20](images/01-topologia-red.png)



## Configuración realizada



1. **Configuración base y seguridad inicial** en `SW-CORE` y `R1-CORP`: nombre de equipo (`hostname`), desactivación de búsquedas DNS por errores de tipeo (`no ip domain-lookup`), clave de modo privilegiado (`enable secret`) y mensaje de aviso (`banner motd`).

2. **VLANs y enlace trunk en `SW-CORE`:**

   - Creé `vlan 10` (`Administracion`) y `vlan 20` (`Soporte_IT`).

   - Configuré `Fa0/1 - 2` en modo `access` para la VLAN 10 y `Fa0/3 - 4` en modo `access` para la VLAN 20.

   - Configuré `Gig0/1` con `switchport mode trunk` para transportar ambas VLANs hacia el router y guardé la configuración con `write memory`.

3. **Inter-VLAN Routing (*Router-on-a-Stick*) en `R1-CORP`:**

   - Levanté la interfaz física `Gig0/0` (`no shutdown`).

   - Creé las subinterfaces `Gig0/0.10` (`encapsulation dot1Q 10`, IP `192.168.10.1/24`) y `Gig0/0.20` (`encapsulation dot1Q 20`, IP `192.168.20.1/24`).

4. **Servidor DHCP en `R1-CORP`:**

   - Excluí del `.1` al `.10` en ambas subredes (`ip dhcp excluded-address`) para reservar ese rango para gateways, servidores o impresoras con IP fija.

   - Creé los pools `VLAN10_ADMIN` y `VLAN20_SOPORTE` con su `network` y `default-router`, y activé DHCP en las 4 PCs.



## Pruebas y resultados



- **Verificación de VLANs y trunk en `SW-CORE`:** corrí `show vlan brief` y `show interfaces trunk`. Confirmé los puertos asignados a cada VLAN y el enlace `Gig0/1` en estado `trunking` (802.1Q) permitiendo las VLANs `1, 10, 20`.



![Verificación de VLANs y puerto trunk en SW-CORE](images/02-switch-vlans-trunk.png)



- **Verificación de subinterfaces y entregas DHCP en `R1-CORP`:** corrí `show ip interface brief` (subinterfaces `up/up`) y `show ip dhcp binding` para verificar las IPs asignadas automáticamente a los equipos.



![Subinterfaces activas y tabla DHCP en R1-CORP](images/03-router-subinterfaces-dhcp.png)



- **Conectividad desde `PC-ADM-01` (`192.168.10.11`):**

  - `ipconfig`: confirmó la IP, máscara y gateway (`192.168.10.1`) recibidos por DHCP.

  - `ping 192.168.10.12`: conectividad dentro de la misma VLAN (`0% loss`, `TTL=128`).

  - `ping 192.168.20.11`: conectividad hacia una PC de la VLAN 20 (`TTL=127` al atravesar el router).

  - `tracert 192.168.20.11`: mostró exactamente 2 saltos (`192.168.10.1` -> `192.168.20.11`), confirmando el enrutamiento inter-VLAN.



![Pruebas de ipconfig, ping y tracert desde PC-ADM-01](images/04-pruebas-conectividad.png)



## Notas / Problemas resueltos



- Al armar la topología inicialmente usé la conexión automática de Packet Tracer y el cable hacia el router quedó conectado en `Fa0/1` en lugar de `Gig0/1`, por lo que `show interfaces trunk` devolvía vacío. Activé las etiquetas de puertos en las preferencias de Packet Tracer, detecté el error y reconecté manualmente con cable directo (*Copper Straight-Through*) en los puertos correspondientes.

- En el primer `ping` hacia la VLAN 20 (`192.168.20.11`) el primer paquete dio `Request timed out` mientras se resolvía ARP, y los tres siguientes respondieron con normalidad.

- Reservé las primeras 10 IPs de cada subred en la configuración de DHCP como buena práctica para equipos de red o servicios con direccionamiento estático.
