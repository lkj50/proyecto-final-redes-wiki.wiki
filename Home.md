# Proyecto Final – Diseño e Implementación de una Red Empresarial

**Asignatura:** Redes y Comunicación de Datos (RCD) – 2026-2
**Herramienta:** Cisco Packet Tracer 9.0.1
**Dominio del proyecto:** `sstv.net` (iniciales de los integrantes)

| Integrante |
|---|
| Stephanie Guerrero |
| Samuel Hernández |
| Tatiana Mayorga |
| Valentina Garrido |

![Topología completa](https://raw.githubusercontent.com/lkj50/proyecto-final-redes-wiki/main/img/EV-01.png)
*EV-01. Topología implementada en Cisco Packet Tracer.*

## Resumen

Se diseñó, montó y verificó la red de una empresa con dos sedes (**Intranet Bogotá** e **Intranet Madrid**) y una **DMZ** con los servidores Web, DNS y Tracker. Las intranets y la DMZ trabajan en **IPv6** (dual-stack con IPv4 privado) y se interconectan a través de una **Internet 100 % IPv4** (EIGRP + OSPFv2 con redistribución) mediante una **VPN IPsec** que protege un túnel **GRE** (IPv4 privado) y un túnel **6in4** (IPv6 sobre IPv4). Se implementaron DHCP, SLAAC/DHCPv6, DNS, HTTP/HTTPS, ACL de filtrado por puerto, gestión SNMP restringida y la aplicación **Employee Tracker** con sockets TCP.

## Supuestos

- **X = 1.** El equipo no tenía número de laboratorio asignado; se usó X = 1 en todo el direccionamiento.
- **Switch multicapa:** se usó el **3650-24PS** que indica el texto del enunciado (la figura muestra un 3560).
- **Tracker Relay / Tracker Replay:** se interpretan como el mismo componente.

## Contenido de la wiki

1. [Metodología](01-Metodologia)
2. [Diseño estructurado y direccionamiento IPv4/IPv6](02-Direccionamiento)
3. [Montaje, VLAN y enrutamiento](03-Montaje-y-Enrutamiento)
4. [Servicios: DHCP, SLAAC, DNS, Web y ACL](04-Servicios-y-ACL)
5. [VPN IPsec y migración IPv6](05-VPN-y-Migracion-IPv6)
6. [Gestión SNMP y análisis del flujo](06-SNMP)
7. [Employee Tracker y análisis del flujo](07-Employee-Tracker)
8. [Respuestas a las preguntas guía del procedimiento](08-Preguntas-Guia)
9. [Retos y soluciones](09-Retos)
10. [Conclusiones, recomendaciones y referencias](10-Conclusiones-y-Referencias)
11. [Roles y contribuciones](11-Roles-y-Contribuciones)
12. [Uso de Inteligencia Artificial](12-Uso-de-IA)

## Archivos del repositorio

- `ProyectoFinal_RCD_sstv.pkt` – proyecto de Packet Tracer.
- `configs/` – `show running-config` de los 13 routers y switches y configuración de los servidores.
- `codigo/` – programas Python del Employee Tracker.
