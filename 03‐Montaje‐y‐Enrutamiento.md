# 3. Montaje, VLAN y enrutamiento

## 3.1 Montaje

- **Routers 2811:** los ISP con módulo **NM-4A/S** (4 seriales); R1_BOG y R2_ESP con **WIC-2T**.
- **Switches 2960-24TT** de acceso y **3650-24PS** como switch de capa 3 en Madrid.
- **Configuración básica en todos los equipos:** `hostname`, `enable secret`, contraseñas de consola y VTY, `service password-encryption`, `banner motd` y `no ip domain-lookup`.

## 3.2 VLAN y troncales 802.1Q

Los enlaces entre switches y hacia R1/MLSW son troncales 802.1Q con VLAN nativa 99 (BOG) / 98 (MAD) y lista de VLAN permitidas. Los puertos de usuario son de acceso con `spanning-tree portfast`. SW1 y MLSW_MAD son *root bridge* de sus VLAN.

```
interface FastEthernet0/1
 switchport mode trunk
 switchport trunk native vlan 99
 switchport trunk allowed vlan 10,20,30,99
```

![EV-05](https://raw.githubusercontent.com/lkj50/proyecto-final-redes-wiki/main/img/EV-05.png)
*EV-05. Troncales de SW1_Intranet con VLAN nativa 99.*

![EV-06](https://raw.githubusercontent.com/lkj50/proyecto-final-redes-wiki/main/img/EV-06.png)
*EV-06. VLAN y puertos de acceso en SW3_Intranet.*

## 3.3 Enrutamiento entre VLAN

**Bogotá – router-on-a-stick.** R1_BOG tiene una subinterfaz por VLAN:

```
interface FastEthernet0/1.20
 encapsulation dot1Q 20
 ip address 10.1.20.1 255.255.255.0
 ip helper-address 10.1.30.2
 ipv6 address 2001:1200:EA11:20::1/64
 ipv6 address FE80::1 link-local
 ipv6 nd other-config-flag
 ipv6 dhcp server DHCPV6_BOG
```

![EV-07](https://raw.githubusercontent.com/lkj50/proyecto-final-redes-wiki/main/img/EV-07.png)
*EV-07. Subinterfaces de R1_BOG, túneles y enlace WAN.*

**Madrid – switch multicapa 3650.** Procedimiento consultado e implementado:
1. Activar el enrutamiento: `ip routing` e `ipv6 unicast-routing`.
2. Crear las VLAN y las **SVI** (`interface Vlan40/50/60`) con sus direcciones IPv4/IPv6.
3. Configurar como troncales los puertos hacia SW4 y SW5.
4. Convertir el puerto hacia R2 en un **puerto enrutado** con `no switchport`.

![EV-08a](https://raw.githubusercontent.com/lkj50/proyecto-final-redes-wiki/main/img/EV-08a.png)
*EV-08a. Interfaces IPv4 del MLSW_MAD (SVI y puerto L3).*

![EV-08ba](https://raw.githubusercontent.com/lkj50/proyecto-final-redes-wiki/main/img/EV-08ba.png)
![EV-08bb](https://raw.githubusercontent.com/lkj50/proyecto-final-redes-wiki/main/img/EV-08bb.png)
*EV-08b. Interfaces IPv6 del MLSW_MAD.*

## 3.4 Enrutamiento en Internet

- **EIGRP AS 100:** ISP_BOG–ISP_NET, ISP_NET–ISP_ESP e ISP_NET–ISP_FL. Los enlaces hacia R1 y R2 se anuncian como pasivos.
- **OSPFv2 proceso 1, área 0** [8]: ISP_BOG–ISP_FL e ISP_FL–ISP_ESP.
- **Redistribución mutua** en ISP_BOG e ISP_ESP:

```
router eigrp 100
 redistribute ospf 1 metric 1544 20000 255 1 1500
router ospf 1
 redistribute eigrp 100 subnets
```

- R1_BOG y R2_ESP (routers de borde de la empresa) usan una **ruta por defecto estática** hacia su ISP.

![EV-02](https://raw.githubusercontent.com/lkj50/proyecto-final-redes-wiki/main/img/EV-02.png)
*EV-02. Tabla de ISP_BOG: rutas C, D (EIGRP) y O (OSPF).*

![EV-03](https://raw.githubusercontent.com/lkj50/proyecto-final-redes-wiki/main/img/EV-03.png)
*EV-03. Tabla de ISP_ESP.*

![EV-04](https://raw.githubusercontent.com/lkj50/proyecto-final-redes-wiki/main/img/EV-04.png)
*EV-04. Adyacencias OSPF de ISP_FL en estado FULL.*

## 3.5 Enrutamiento entre sedes y dentro de Madrid

- **Entre sedes:** rutas estáticas por los túneles (Tunnel0 para IPv4 y Tunnel1 para IPv6). Ver el [reto 1](09-Retos).
- **En Madrid:** R2_ESP y el MLSW corren **OSPFv2 proceso 10** (IPv4) y **EIGRPv6 AS 10** (IPv6). R2 **redistribuye** las estáticas del túnel:

```
router ospf 10
 redistribute static subnets
ipv6 router eigrp 10
 redistribute static metric 1544 2000 255 1 1500
```

![EV-16](https://raw.githubusercontent.com/lkj50/proyecto-final-redes-wiki/main/img/EV-16.png)
*EV-16. El MLSW aprende las redes de Bogotá como externas: O E2 (OSPF) y EX (EIGRPv6).*
