# 2. Diseño estructurado y direccionamiento IPv4/IPv6

> No se contó con la guía de diseño estructurado de clase; las preguntas siguientes corresponden a las etapas del diseño top-down [1] y se responden con los datos del proyecto (X = 1).

## 2.1 Preguntas guía del diseño

**¿Cuáles son los segmentos de red y cuántos hosts tiene cada uno?**

| Sede | Segmento | Hosts actuales | Hosts previstos |
|---|---|---|---|
| BOG | VLAN 10 Invitados | PC1, PC3 (2) | hasta 253 |
| BOG | VLAN 20 Internos | PC2, PC4 (2) | hasta 253 |
| BOG | VLAN 30 Servidores/Impresoras/Gestión | DHCP_Server, Printer0, Printer1, SW1–SW3 (6) | hasta 253 |
| DMZ | LAN DMZ | Web, DNS, Tracker_Server, SW_DMZ (4) | hasta 253 |
| MAD | VLAN 40 Invitados | PC5, PC8 (2) | hasta 253 |
| MAD | VLAN 50 Internos | PC6, PC7 (2) | hasta 253 |
| MAD | VLAN 60 Servidores/Impresoras/Gestión | Printer2, Printer3, SW4, SW5 (4) | hasta 253 |
| WAN | 7 enlaces punto a punto | 2 por enlace | 2 |
| Túneles | Tunnel0 (GRE) y Tunnel1 (6in4) | 2 | 2 |

**¿Qué espacios de direcciones se asignaron?** (con X = 1)
- Internet IPv4: `86.106.77.0/24` (86.106.76+X).
- Intranet BOG: `2001:1200:EA11::/48` · DMZ y enlaces de BOG: `2001:1200:EC11::/48` · Loopbacks: `2001:1200:ED11::/48`.
- Intranet MAD: `2001:1200:EB21::/48` · Enlace hacia ISP_ESP (lado MAD): `2001:1200:ED21::/48`.

**¿Qué máscara/prefijo usa cada tipo de red y por qué?**
- Enlaces WAN IPv4: **/30** (VLSM). Son punto a punto y no desperdician direcciones públicas.
- LAN IPv6: **/64**, porque SLAAC (EUI-64) lo requiere [3].
- Loopbacks IPv6: **/128**.
- IPv4 privado de las intranets [7]: **/24** por VLAN, para crecimiento y lectura fácil (10.sede.VLAN.0).

**¿Qué protocolo de direccionamiento usa cada zona?** Internet: solo IPv4. Intranets y DMZ: IPv6 + IPv4 privado (dual-stack, ver justificación en el [punto 8](08-Preguntas-Guia)).

**¿Cómo se asignan las direcciones?** Hosts: DHCPv4 + SLAAC con DHCPv6 sin estado. Servidores, impresoras e interfaces de red: estático. Ver [Servicios](04-Servicios-y-ACL).

## 2.2 Tabla de subneteo IPv4 – Internet (86.106.77.0/24, VLSM /30)

| # | Enlace | Red | Máscara | Rango útil | Broadcast |
|---|---|---|---|---|---|
| 1 | R1_BOG – ISP_BOG | 86.106.77.0 | /30 | .1 – .2 | .3 |
| 2 | ISP_BOG – ISP_NET | 86.106.77.4 | /30 | .5 – .6 | .7 |
| 3 | ISP_BOG – ISP_FL | 86.106.77.8 | /30 | .9 – .10 | .11 |
| 4 | ISP_NET – ISP_ESP | 86.106.77.12 | /30 | .13 – .14 | .15 |
| 5 | ISP_NET – ISP_FL | 86.106.77.16 | /30 | .17 – .18 | .19 |
| 6 | ISP_FL – ISP_ESP | 86.106.77.20 | /30 | .21 – .22 | .23 |
| 7 | ISP_ESP – R2_ESP | 86.106.77.24 | /30 | .25 – .26 | .27 |
| – | Libre para crecimiento | 86.106.77.28 – .255 | | | |

## 2.3 Tabla de subneteo IPv6

| Segmento | Prefijo | Gateway |
|---|---|---|
| BOG VLAN 10 | 2001:1200:EA11:10::/64 | FE80::1 / 2001:1200:EA11:10::1 |
| BOG VLAN 20 | 2001:1200:EA11:20::/64 | FE80::1 / ...:20::1 |
| BOG VLAN 30 | 2001:1200:EA11:30::/64 | FE80::1 / ...:30::1 |
| DMZ | 2001:1200:EC11:1::/64 | FE80::1 / 2001:1200:EC11:1::1 |
| Tunnel1 (6in4) R1–R2 | 2001:1200:EC11:FE::/64 | R1 ::1 / R2 ::2 |
| MAD VLAN 40 | 2001:1200:EB21:40::/64 | FE80::1 / ...:40::1 |
| MAD VLAN 50 | 2001:1200:EB21:50::/64 | FE80::1 / ...:50::1 |
| MAD VLAN 60 | 2001:1200:EB21:60::/64 | FE80::1 / ...:60::1 |
| R2_ESP – MLSW_MAD | 2001:1200:ED21:1::/64 | R2 ::1 / MLSW ::2 |
| Loopback R1 / R2 / MLSW | 2001:1200:ED11:1::1/128, :2::1/128, :3::1/128 | – |

## 2.4 Tabla de subneteo IPv4 privado

| Segmento | Red | Gateway | Asignación |
|---|---|---|---|
| BOG VLAN 10 | 10.1.10.0/24 | 10.1.10.1 | DHCP (pool VLAN10_BOG, desde .11) |
| BOG VLAN 20 | 10.1.20.0/24 | 10.1.20.1 | DHCP (pool VLAN20_BOG, desde .11) |
| BOG VLAN 30 | 10.1.30.0/24 | 10.1.30.1 | Estático |
| DMZ | 10.1.100.0/24 | 10.1.100.1 | Estático |
| Tunnel0 (GRE) | 10.255.255.0/30 | R1 .1 / R2 .2 | Estático |
| MAD VLAN 40 | 10.2.40.0/24 | 10.2.40.1 | DHCP en MLSW (desde .11) |
| MAD VLAN 50 | 10.2.50.0/24 | 10.2.50.1 | DHCP en MLSW (desde .11) |
| MAD VLAN 60 | 10.2.60.0/24 | 10.2.60.1 | Estático |
| R2_ESP – MLSW_MAD | 10.2.255.0/30 | R2 .1 / MLSW .2 | Estático |

## 2.5 Tabla de direccionamiento por dispositivo

| Dispositivo | Interfaz | IPv4 | IPv6 |
|---|---|---|---|
| ISP_BOG | S1/0 · S1/1 · S1/2 | 86.106.77.2 · .5 · .9 | – |
| ISP_NET | S1/0 · S1/1 · S1/2 | 86.106.77.6 · .13 · .17 | – |
| ISP_FL | S1/0 · S1/1 · S1/2 | 86.106.77.10 · .18 · .21 | – |
| ISP_ESP | S1/0 · S1/1 · S1/2 | 86.106.77.14 · .22 · .25 | – |
| R1_BOG | S0/0/0 | 86.106.77.1/30 | – |
| R1_BOG | Fa0/0 (DMZ) | 10.1.100.1/24 | 2001:1200:EC11:1::1/64 |
| R1_BOG | Fa0/1.10 · .20 · .30 | 10.1.10.1 · 10.1.20.1 · 10.1.30.1 | 2001:1200:EA11:10/20/30::1/64 |
| R1_BOG | Fa0/1.99 (nativa) | – | – |
| R1_BOG | Tunnel0 · Tunnel1 · Lo0 | 10.255.255.1/30 · – · – | – · EC11:FE::1/64 · ED11:1::1/128 |
| R2_ESP | S0/0/0 | 86.106.77.26/30 | – |
| R2_ESP | Fa0/0 | 10.2.255.1/30 | 2001:1200:ED21:1::1/64 |
| R2_ESP | Tunnel0 · Tunnel1 · Lo0 | 10.255.255.2/30 · – · – | – · EC11:FE::2/64 · ED11:2::1/128 |
| MLSW_MAD | Gi1/0/1 (L3) | 10.2.255.2/30 | 2001:1200:ED21:1::2/64 |
| MLSW_MAD | Vlan40 · 50 · 60 | 10.2.40.1 · 10.2.50.1 · 10.2.60.1 | 2001:1200:EB21:40/50/60::1/64 |
| SW1 · SW2 · SW3 | Vlan30 | 10.1.30.11 · .12 · .13 | – |
| SW4 · SW5 | Vlan60 | 10.2.60.14 · .15 | – |
| SW_DMZ | Vlan1 | 10.1.100.10 | – |
| Web_Server | Fa0 | – (solo IPv6) | 2001:1200:EC11:1::2/64 |
| DNS_Server | Fa0 | 10.1.100.3/24 | 2001:1200:EC11:1::3/64 |
| Tracker_Server | Fa0 | 10.1.100.4/24 | 2001:1200:EC11:1::4/64 |
| DHCP_Server | Fa0 | 10.1.30.2/24 | 2001:1200:EA11:30::2/64 |
| Printer0 / Printer1 | Fa0 | 10.1.30.20 / .21 | EA11:30::20 / ::21 |
| Printer2 / Printer3 | Fa0 | 10.2.60.20 / .21 | EB21:60::20 / ::21 |
| PC1–PC8 | Fa0 | DHCP | SLAAC (EUI-64) |

## 2.6 Plan de VLAN

| VLAN | Nombre | Sede | Puertos de acceso |
|---|---|---|---|
| 10 | INVITADOS_BOG | BOG | PC1 (SW2 Fa0/11), PC3 (SW3 Fa0/11) |
| 20 | INTERNOS_BOG | BOG | PC2 (SW2 Fa0/12), PC4 (SW3 Fa0/12) |
| 30 | SERVIDORES_IMPRESORAS_BOG | BOG | DHCP_Server, Printer0, Printer1 |
| 99 | NATIVA_BOG | BOG | – (nativa de los trunks) |
| 40 | INVITADOS_MAD | MAD | PC5 (SW4 Fa0/11), PC8 (SW5 Fa0/12) |
| 50 | INTERNOS_MAD | MAD | PC6 (SW4 Fa0/12), PC7 (SW5 Fa0/11) |
| 60 | SERVIDORES_IMPRESORAS_MAD | MAD | Printer2, Printer3 |
| 98 | NATIVA_MAD | MAD | – (nativa de los trunks) |
