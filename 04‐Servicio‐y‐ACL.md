# 4. Servicios: DHCP, SLAAC, DNS, Web y ACL

## 4.1 Asignación de direcciones

| Protocolo | Método | Dónde se configura |
|---|---|---|
| IPv4 BOG | DHCP con **relay** | DHCP_Server (pools VLAN10_BOG, VLAN20_BOG) + `ip helper-address 10.1.30.2` en R1 Fa0/1.10 y .20 |
| IPv4 MAD | DHCP | MLSW_MAD (pools VLAN40_MAD, VLAN50_MAD) |
| IPv6 | **SLAAC** + **DHCPv6 sin estado** | R1 (subinterfaces) y MLSW (SVI): `ipv6 nd other-config-flag` + `ipv6 dhcp pool` con `dns-server` y `domain-name sstv.net` |
| Servidores, impresoras, red | Estático | Cada equipo |

![EV-11](https://raw.githubusercontent.com/lkj50/proyecto-final-redes-wiki/main/img/EV-11.png)
*EV-11. Pools del DHCP_Server.*

![EV-09](https://raw.githubusercontent.com/lkj50/proyecto-final-redes-wiki/main/img/EV-09.png)
*EV-09. PC4 (BOG, VLAN 20): IPv4 por DHCP, IPv6 por SLAAC, DNS IPv6 y sufijo sstv.net por DHCPv6.*

![EV-10](https://raw.githubusercontent.com/lkj50/proyecto-final-redes-wiki/main/img/EV-10.png)
*EV-10. PC7 (MAD, VLAN 50).*

## 4.2 DNS y servidor Web

- **DNS_Server** (10.1.100.3 / 2001:1200:EC11:1::3): `www.sstv.net` y `sstv.net` → 2001:1200:EC11:1::2; `tracker.sstv.net` → 10.1.100.4.
- **Web_Server** (solo IPv6, 2001:1200:EC11:1::2): HTTP y HTTPS activos, con el `index.html` personalizado.

![EV-17](https://raw.githubusercontent.com/lkj50/proyecto-final-redes-wiki/main/img/EV-17.png)
*EV-17. Registros del servidor DNS.*

![EV-18](https://raw.githubusercontent.com/lkj50/proyecto-final-redes-wiki/main/img/EV-18.png)
*EV-18. Servicios HTTP y HTTPS activos en el Web_Server.*

## 4.3 Filtros de paquetes (ACL IPv6)

**Servicio utilizado:** listas de control de acceso **IPv6 extendidas**. Se aplican **de entrada en la interfaz gateway de cada VLAN** (lo más cerca del origen), para descartar el tráfico antes de que cruce el router o la VPN.

| Usuarios | Interfaz | ACL | HTTP 80 | HTTPS 443 |
|---|---|---|---|---|
| Invitados BOG | R1_BOG Fa0/1.10 | ACL_INV_BOG | ✅ | ❌ |
| Internos BOG | R1_BOG Fa0/1.20 | ACL_INT_BOG | ❌ | ✅ |
| Invitados MAD | MLSW_MAD Vlan40 | ACL_INV_MAD | ✅ | ❌ |
| Internos MAD | MLSW_MAD Vlan50 | ACL_INT_MAD | ❌ | ✅ |

```
ipv6 access-list ACL_INT_BOG
 permit tcp any host 2001:1200:EC11:1::2 eq 443
 deny tcp any host 2001:1200:EC11:1::2 eq www
 permit ipv6 any any
interface FastEthernet0/1.20
 ipv6 traffic-filter ACL_INT_BOG in
```

El `permit ipv6 any any` final evita bloquear ND, DNS, ICMPv6 y el resto del tráfico.

### Verificación

| Prueba | Resultado | Evidencia |
|---|---|---|
| PC4 (interno BOG) → https://www.sstv.net | Carga | EV-19 |
| PC4 → http://www.sstv.net | Request Timeout | EV-20 |
| PC1 (invitado BOG) → http | Carga | EV-21 |
| PC1 → https | Request Timeout | EV-22 |
| PC7 (interno MAD) → https | Carga | EV-23 |
| PC7 → http | Request Timeout | EV-24 |
| PC5 (invitado MAD) → http | Carga | EV-25 |
| PC5 → https | Request Timeout | EV-26 |

![EV-19](https://raw.githubusercontent.com/lkj50/proyecto-final-redes-wiki/main/img/EV-19.png)
*EV-19. Interno BOG accede por HTTPS a la página personalizada.*

![EV-20](https://raw.githubusercontent.com/lkj50/proyecto-final-redes-wiki/main/img/EV-20.png)
*EV-20. Interno BOG bloqueado por HTTP.*

![EV-21](https://raw.githubusercontent.com/lkj50/proyecto-final-redes-wiki/main/img/EV-21.png)
*EV-21. Invitado BOG accede por HTTP.*

![EV-22](https://raw.githubusercontent.com/lkj50/proyecto-final-redes-wiki/main/img/EV-22.png)
*EV-22. Invitado BOG bloqueado por HTTPS.*

![EV-23](https://raw.githubusercontent.com/lkj50/proyecto-final-redes-wiki/main/img/EV-23.png)
*EV-23. Interno MAD accede por HTTPS (a través de la VPN y el túnel 6in4).*

![EV-24](https://raw.githubusercontent.com/lkj50/proyecto-final-redes-wiki/main/img/EV-24.png)
*EV-24. Interno MAD bloqueado por HTTP.*

![EV-25](https://raw.githubusercontent.com/lkj50/proyecto-final-redes-wiki/main/img/EV-25.png)
*EV-25. Invitado MAD accede por HTTP.*

![EV-26](https://raw.githubusercontent.com/lkj50/proyecto-final-redes-wiki/main/img/EV-26.png)
*EV-26. Invitado MAD bloqueado por HTTPS.*

![EV-27a](https://raw.githubusercontent.com/lkj50/proyecto-final-redes-wiki/main/img/EV-27a.png)
*EV-27a. Contadores de coincidencias de las ACL en R1_BOG.*

![EV-27b](https://raw.githubusercontent.com/lkj50/proyecto-final-redes-wiki/main/img/EV-27b.png)
*EV-27b. Contadores de coincidencias de las ACL en MLSW_MAD.*
