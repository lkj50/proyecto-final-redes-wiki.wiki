# 10. Conclusiones, recomendaciones y referencias

## Conclusiones
1. Se implementó una red empresarial funcional de dos sedes y una DMZ, con conectividad IPv4 e IPv6 de extremo a extremo, verificada con pruebas de conectividad y simulación.
2. Los mecanismos de transición (dual-stack y túneles 6in4/GRE) permiten operar intranets IPv6 aunque el proveedor de Internet siga siendo solo IPv4, sin depender de que el ISP migre.
3. La VPN IPsec garantiza confidencialidad e integridad del tráfico entre sedes. En la simulación se comprobó que el tráfico privado (incluido el Employee Tracker) solo viaja cifrado por Internet.
4. La redistribución permite integrar dominios con protocolos distintos (EIGRP y OSPF), siempre que se definan métricas compatibles al redistribuir hacia EIGRP.
5. La segmentación por VLAN, junto con ACL ubicadas cerca del origen, permite aplicar políticas distintas por tipo de usuario (HTTP/HTTPS y SNMP) con un control fino y verificable.
6. Los sockets TCP permitieron construir una aplicación distribuida (App → Relay → Dashboard) con confirmaciones de extremo a extremo, integrada a la infraestructura LAN-WAN y protegida por la VPN.
7. Un simulador tiene limitaciones propias (túneles en el 2811, SNMP del 3650, HTTP en PC). El diagnóstico en modo Simulación fue clave para separar errores de configuración de limitaciones de la herramienta.

## Recomendaciones
- Pedir al docente el número de equipo antes de diseñar, porque el valor de X afecta todo el direccionamiento.
- En una red real, usar un protocolo dinámico sobre el túnel (GRE/IPsec o VTI) y una política IKEv2 con DH ≥ 14, en lugar de rutas estáticas y DH 5.
- Para SNMP en producción, preferir **SNMPv3** con autenticación y cifrado.
- Mantener Packet Tracer en *Realtime* al ejecutar programas, y documentar cada cambio con `show running-config`.

## Referencias
[1] P. Oppenheimer, *Top-Down Network Design*, 3rd ed. Indianapolis, IN, USA: Cisco Press, 2011.
[2] R. Hinden y S. Deering, "IP Version 6 Addressing Architecture," IETF, RFC 4291, feb. 2006.
[3] S. Thomson, T. Narten y T. Jinmei, "IPv6 Stateless Address Autoconfiguration," IETF, RFC 4862, sep. 2007.
[4] E. Nordmark y R. Gilligan, "Basic Transition Mechanisms for IPv6 Hosts and Routers," IETF, RFC 4213, oct. 2005.
[5] D. Farinacci, T. Li, S. Hanks, D. Meyer y P. Traina, "Generic Routing Encapsulation (GRE)," IETF, RFC 2784, mar. 2000.
[6] S. Kent y K. Seo, "Security Architecture for the Internet Protocol," IETF, RFC 4301, dic. 2005.
[7] Y. Rekhter, B. Moskowitz, D. Karrenberg, G. J. de Groot y E. Lear, "Address Allocation for Private Internets," IETF, RFC 1918, feb. 1996.
[8] J. Moy, "OSPF Version 2," IETF, RFC 2328, abr. 1998.
[9] R. Presuhn, Ed., "Version 2 of the Protocol Operations for the Simple Network Management Protocol (SNMP)," IETF, RFC 3416, dic. 2002.
[10] *IEEE Standard for Local and Metropolitan Area Networks–Bridges and Bridged Networks*, IEEE Std 802.1Q-2022, 2022.
[11] D. Savage, J. Ng, S. Moore, D. Slice, P. Paluch y R. White, "Cisco's Enhanced Interior Gateway Routing Protocol (EIGRP)," IETF, RFC 7868, may. 2016.
[12] T. Mrugalski et al., "Dynamic Host Configuration Protocol for IPv6 (DHCPv6)," IETF, RFC 8415, nov. 2018.
[13] W. Eddy, Ed., "Transmission Control Protocol (TCP)," IETF, RFC 9293, ago. 2022.
[14] Cisco Systems, "Cisco Packet Tracer 9.0 – Python API (IoT Programming)," documentación incluida con Cisco Packet Tracer 9.0.1, 2025.
