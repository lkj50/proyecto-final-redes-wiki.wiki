# 9. Retos y soluciones

| # | Reto | Diagnóstico | Solución |
|---|---|---|---|
| 1 | OSPF y EIGRP no formaban vecinos por el túnel GRE | En Simulación, el 2811 descartaba los hellos multicast en Tunnel0: *"The Router drops the frame because there is no active VLAN interface"*. Tampoco aceptaba `ip ospf network non-broadcast` ni vecinos estáticos | Rutas **estáticas** por los túneles, **redistribuidas** en R2_ESP hacia OSPFv2/EIGRPv6 de Madrid |
| 2 | IPv6 no pasaba por el túnel GRE | El router intentaba resolver el siguiente salto con Neighbor Discovery (multicast) y lo descartaba | Se probó en un **laboratorio aislado** de 2 routers un túnel `ipv6ip`, que funcionó. Se implementó **Tunnel1 (6in4)** solo para IPv6 |
| 3 | Packet Tracer no acepta `access-list 110 permit 41 ...` (protocolo IPv6-in-IPv4) | Sintaxis no soportada | ACL de tráfico interesante `permit ip host A host B`, que cifra GRE y 6in4 a la vez |
| 4 | Los comandos dejaban de aplicarse en algunos routers | La consola (con `login`) cerraba la sesión por inactividad y pedía contraseña | `exec-timeout 0 0` en `line console 0` (solo laboratorio) y verificación sistemática con `show running-config` |
| 5 | Packet Tracer no acepta ACL en `snmp-server community`, ni `location/contact`, ni `ip access-group` en interfaces Tunnel | Comandos no soportados en esta versión | Restricción de SNMP con ACL extendidas en las interfaces de las VLAN |
| 6 | El MIB Browser de PC7 no obtenía respuesta del MLSW 3650 | Configuración correcta (comunidad, ACL con matches); en Simulación el PC ni siquiera emitía la solicitud | Gestión de la intranet de Madrid sobre **R2_ESP** (10.2.255.1), que respondió GET y SET |
| 7 | Los programas del Tracker solo mostraban el mensaje de inicio | Packet Tracer había quedado en modo **Simulation**, donde el tiempo no avanza solo | Volver a **Realtime** y reiniciar en orden: Dashboard → Relay → App |
| 8 | Bonus web: *"HTTP server not supported on this device"* en PC7 | El servidor HTTP programable solo existe en dispositivos SBC | Se descartó el bonus para no alterar la topología pedida |
| 9 | El primer ping entre sedes se pierde | El primer paquete dispara la negociación IKE | Comportamiento esperado de IPsec |
| 10 | El MIB Browser de un PC no "heredaba" la configuración de otro | Las opciones *Advanced* (comunidades) son propias de cada PC | Configurar las comunidades en cada PC gestor |
