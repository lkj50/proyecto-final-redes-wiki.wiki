# 5. VPN IPsec y migración IPv6

## 5.1 Problema
Las intranets y la DMZ trabajan en IPv6 (y con IPv4 privado), pero Internet es **solo IPv4**. Los paquetes IPv6 y las direcciones privadas no pueden atravesar Internet directamente, y el tráfico entre sedes debe ir **protegido**.

## 5.2 Servicios de migración: dual-stack + túneles
- **Dual-stack** en intranets y DMZ.
- **Tunnel1 – túnel manual 6in4** (`tunnel mode ipv6ip`, protocolo IP 41) [4]: transporta IPv6 entre R1_BOG y R2_ESP. Con este túnel Madrid llega al Web_Server IPv6 de la DMZ.
- **Tunnel0 – túnel GRE** [5]: transporta el IPv4 privado entre sedes (Employee Tracker y el resto del tráfico IPv4).
- **Rutas estáticas** por los túneles, redistribuidas en R2_ESP hacia OSPF/EIGRPv6 de Madrid.

```
interface Tunnel1
 ipv6 address 2001:1200:EC11:FE::1/64
 tunnel source Serial0/0/0
 tunnel destination 86.106.77.26
 tunnel mode ipv6ip
ipv6 route 2001:1200:EB21::/48 2001:1200:EC11:FE::2
```

## 5.3 Comunicación segura: VPN IPsec site-to-site
Se configura en los **routers de borde R1_BOG y R2_ESP**, con un *crypto map* aplicado a la interfaz WAN Serial0/0/0 [6]:

| Parámetro | Valor |
|---|---|
| Fase 1 (ISAKMP) | AES-256, SHA, pre-shared key, DH grupo 5, lifetime 86400 s |
| Fase 2 (IPsec) | transform-set `esp-aes 256 esp-sha-hmac` |
| Tráfico interesante | `access-list 110 permit ip host 86.106.77.1 host 86.106.77.26` (cubre GRE y 6in4) |
| Peer | IP pública del otro router de borde |

```
crypto isakmp policy 10
 encryption aes 256
 hash sha
 authentication pre-share
 group 5
crypto isakmp key ******** address 86.106.77.26
crypto ipsec transform-set TS_SSTV esp-aes 256 esp-sha-hmac
crypto map VPN_MAP 10 ipsec-isakmp
 set peer 86.106.77.26
 set transform-set TS_SSTV
 match address 110
interface Serial0/0/0
 crypto map VPN_MAP
```

## 5.4 Verificación

![EV-12](https://raw.githubusercontent.com/lkj50/proyecto-final-redes-wiki/main/img/EV-12.png)
*EV-12. ISAKMP SA en QM_IDLE/ACTIVE. Los contadores `#pkts encrypt/decrypt` suben y las SA de ESP están activas con AES-256 + SHA.*

![EV-13a](https://raw.githubusercontent.com/lkj50/proyecto-final-redes-wiki/main/img/EV-13a.png)
*EV-13a. Tunnel0 (GRE/IP) up/up, origen 86.106.77.1 y destino 86.106.77.26.*

![EV-13b](https://raw.githubusercontent.com/lkj50/proyecto-final-redes-wiki/main/img/EV-13b.png)
*EV-13b. Tunnel1 (IPv6/IP) up/up.*

![EV-14](https://raw.githubusercontent.com/lkj50/proyecto-final-redes-wiki/main/img/EV-14.png)
*EV-14. Conectividad PC4 → PC7 en IPv4 e IPv6 entre sedes.*

![EV-15](https://raw.githubusercontent.com/lkj50/proyecto-final-redes-wiki/main/img/EV-15.png)
*EV-15. Simulación en R2_ESP: el paquete PC7→PC4 (10.2.50.11 → 10.1.20.11) se encapsula en GRE, se cifra con ESP y sale con las IP públicas 86.106.77.26 → 86.106.77.1.*

**Análisis:** en EV-15, la cabecera interna (privada) queda oculta dentro de ESP. En Internet solo se ven las direcciones públicas de los extremos de la VPN, así que el tráfico privado nunca viaja en claro.
