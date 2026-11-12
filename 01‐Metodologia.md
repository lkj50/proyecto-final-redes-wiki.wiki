# 1. Metodología

Se siguió una metodología de **diseño estructurado descendente (top-down)** [1], en cuatro fases, verificando cada servicio con evidencias del simulador antes de pasar al siguiente.

## Fase 1 – Análisis de requerimientos
Lectura del enunciado y de la Figura 1 para identificar: sedes y segmentos, protocolos exigidos (OSPF/EIGRP, sin RIP), servicios (DHCP, DNS, HTTP/HTTPS, VPN IPsec, migración IPv6, SNMP), filtros de tráfico por tipo de usuario y la aplicación Employee Tracker.

## Fase 2 – Diseño lógico
- Esquema de direccionamiento IPv4 (VLSM sobre 86.106.77.0/24) e IPv6 (/64 por segmento a partir de los /48 dados), con X = 1.
- Definición de VLAN por tipo de usuario y VLAN nativa distinta de la 1.
- Selección de protocolos de enrutamiento y puntos de redistribución.
- Diseño de la VPN (túneles GRE + 6in4 protegidos con IPsec) y de las políticas de ACL y SNMP.
- Decisión de **dual-stack** en las intranets (ver [Preguntas guía, punto 8](08-Preguntas-Guia)).

## Fase 3 – Diseño físico y montaje
Montaje en Packet Tracer con los modelos exigidos: routers **2811** (módulos NM-4A/S y WIC-2T para los enlaces seriales), switches **2960-24TT** y switch multicapa **3650-24PS**. Cableado: serial para la WAN, cobre directo host–switch y cruzado switch–switch.

## Fase 4 – Configuración y verificación
Configuración incremental, en este orden:
1. Configuración básica (hostname, contraseñas, banner, `exec-timeout`).
2. Enrutamiento de Internet (EIGRP/OSPF + redistribución).
3. VLAN, troncales 802.1Q, router-on-a-stick y SVI del MLSW.
4. Túneles + IPsec y rutas entre sedes.
5. DHCP/SLAAC/DHCPv6, DNS y Web.
6. ACL de web y SNMP.
7. Employee Tracker.

Cada paso se validó con comandos `show`, pruebas de conectividad (ping, navegador, MIB Browser) y el **modo Simulación** con filtros de paquetes. Las capturas se identifican como **EV-xx** a lo largo de la wiki.
