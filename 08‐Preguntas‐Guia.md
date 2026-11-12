# 8. Respuestas a las preguntas guía del procedimiento

**1) Esquema de direccionamiento IPv6 e IPv4.** Ver [Direccionamiento](02-Direccionamiento). Se usó X = 1: VLSM /30 para la WAN IPv4, /64 por segmento IPv6 e IPv4 privado /24 por VLAN.

**2) ¿Cómo se configura un switch de capa 3 (MLSW)?** Con `ip routing` e `ipv6 unicast-routing`, SVI por VLAN (`interface VlanX` con IP y `no shutdown`), troncales hacia los switches de acceso y `no switchport` en el puerto hacia el router, para convertirlo en puerto L3. Ver [Montaje](03-Montaje-y-Enrutamiento).

**3) ¿Qué métodos de asignación? ¿En qué terminales?**
- **DHCPv4** para los PC: en Bogotá lo sirve el DHCP_Server, con relay (`ip helper-address`) en R1. En Madrid lo sirve el propio MLSW.
- **SLAAC + DHCPv6 sin estado** para IPv6. Los routers y el MLSW envían RA con el flag O y entregan el DNS y el dominio.
- **Estático** en servidores, impresoras e interfaces de infraestructura.

**4) ¿Qué servicio de red se configura para los filtros? ¿Dónde se ubican las ACL?** Listas de control de acceso **IPv6 extendidas**, aplicadas **de entrada en la interfaz gateway de cada VLAN** de usuario (R1 Fa0/1.10 y .20; MLSW Vlan40 y Vlan50), es decir, lo más cerca del origen. Además, **DNS** (`www.sstv.net`) y **HTTP/HTTPS** en el Web_Server con página personalizada. Ver [Servicios y ACL](04-Servicios-y-ACL).

**5) Protocolos intra e inter-VLAN, enrutamiento y redistribución.**
- **IEEE 802.1Q** en los troncales [10], router-on-a-stick en BOG y SVI en MAD.
- **EIGRP AS 100** y **OSPFv2 área 0** en Internet, con redistribución mutua en ISP_BOG e ISP_ESP.
- **OSPFv2 (IPv4) y EIGRPv6 (IPv6)** entre R2 y el MLSW, con redistribución de las estáticas del túnel en R2.
- No se usa RIP ni RIPng.

**6) ¿Qué servicios de migración? ¿Qué servicios para la comunicación segura? ¿Dónde se configuran?**
- Migración: **dual-stack** y **túnel manual 6in4** (IPv6 sobre IPv4), además de un **túnel GRE** para el IPv4 privado.
- Seguridad: **VPN IPsec site-to-site** (IKE fase 1 AES-256/SHA/PSK/DH5, ESP AES-256/SHA).
- Ambos se configuran en los **routers de borde R1_BOG y R2_ESP**. Ver [VPN y migración](05-VPN-y-Migracion-IPv6).

**7) ¿Qué servicio se configura para denegar SNMP a las demás VLAN?** **ACL extendidas IPv4** que bloquean UDP 161/162 de entrada en las VLAN no internas, más ACL en las VLAN internas para que cada sede gestione solo su propia intranet. Ver [SNMP](06-SNMP).

**8) Servicios adicionales y justificación.**
- **IPv4 privado (dual-stack) en las intranets y la DMZ.** El Server-PT solo entrega DHCPv4, el MIB Browser (SNMP) trabaja sobre IPv4 y los sockets de *Programming* también. Sin IPv4 no se podrían cumplir los puntos 3, 7 y 9.
- **DHCP relay (`ip helper-address`).** El DHCP_Server está en la VLAN 30 y los clientes en otras VLAN.
- **DHCPv6 sin estado.** Entrega el DNS IPv6 y el dominio a los hosts que usan SLAAC.
- **Túnel GRE adicional al 6in4.** Transporta el IPv4 privado (Employee Tracker) entre sedes.
- **Rutas estáticas + redistribución entre sedes.** El 2811 de Packet Tracer no forma adyacencias OSPF/EIGRP sobre túneles (ver [Retos](09-Retos)).
- **Spanning-tree con root bridge definido** en SW1 y MLSW, por los triángulos de switches.
- **`exec-timeout 0 0` en consola**, solo para el laboratorio.

**9) Employee Tracker.** Ver [Employee Tracker](07-Employee-Tracker).

**10) Configuraciones.** Los `show running-config` de los 13 routers y switches están en `configs/*.txt` del repositorio, junto con la configuración de los servidores.
