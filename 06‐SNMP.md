# 6. Gestión SNMP y análisis del flujo

## 6.1 Configuración

- **Agentes:** R1_BOG, SW1–SW3 y SW_DMZ (Bogotá); R2_ESP, MLSW_MAD, SW4 y SW5 (Madrid).
- **Comunidades** (SNMPv2c) [9]: `sstv_ro` de solo lectura (GET) y `sstv_rw` de lectura y escritura (SET), por mínimo privilegio.
- **Gestores:** solo los PC de la **VLAN interna** de cada sede (BOG VLAN 20, MAD VLAN 50).

```
snmp-server community sstv_ro RO
snmp-server community sstv_rw RW
```

## 6.2 ¿Qué servicio deniega SNMP a las demás VLAN?

**ACL extendidas IPv4** que filtran los puertos UDP 161/162:

| ACL | Dónde (entrada) | Función |
|---|---|---|
| ACL_NO_SNMP | R1 Fa0/1.10, Fa0/1.30, Fa0/0; MLSW Vlan40, Vlan60 | Invitados, servidores y DMZ no pueden hacer SNMP |
| ACL_INT_SNMP_BOG | R1 Fa0/1.20 | La VLAN interna de BOG no gestiona Madrid |
| ACL_INT_SNMP_MAD | MLSW Vlan50 | La VLAN interna de MAD no gestiona Bogotá |

```
ip access-list extended ACL_NO_SNMP
 deny udp any any eq 161
 deny udp any any eq 162
 permit ip any any
```

## 6.3 Pruebas GET / SET

| Prueba | Resultado | Evidencia |
|---|---|---|
| PC4 → R1_BOG, GET sysName (.1.3.6.1.2.1.1.5.0) | `R1_BOG` | EV-28 |
| PC4 → R1_BOG, SET sysLocation + GET (.1.3.6.1.2.1.1.6.0) | `Bogota-Rack1` | EV-29 |
| PC1 (invitado) → R1_BOG, GET | *SNMP request timed out* | EV-30 |
| PC7 → R2_ESP, GET sysName | `R2_ESP` | EV-31a |
| PC7 → R2_ESP, SET sysLocation + GET | `Madrid-Rack1` | EV-31b |

![EV-28](https://raw.githubusercontent.com/lkj50/proyecto-final-redes-wiki/main/img/EV-28.png)
*EV-28. GET de sysName desde PC4.*

![EV-29](https://raw.githubusercontent.com/lkj50/proyecto-final-redes-wiki/main/img/EV-29.png)
*EV-29. SET y verificación de sysLocation.*

![EV-30](https://raw.githubusercontent.com/lkj50/proyecto-final-redes-wiki/main/img/EV-30.png)
*EV-30. El invitado no puede gestionar el equipo (bloqueo por ACL).*

![EV-31a](https://raw.githubusercontent.com/lkj50/proyecto-final-redes-wiki/main/img/EV-31a.png)
*EV-31a. GET desde la intranet de Madrid.*

![EV-31b](https://raw.githubusercontent.com/lkj50/proyecto-final-redes-wiki/main/img/EV-31b.png)
*EV-31b. SET desde la intranet de Madrid.*

## 6.4 Análisis del flujo bidireccional (Simulación, filtro SNMP)

### Intranet Bogotá: PC4 ↔ R1_BOG (GET y SET sobre sysName/sysLocation)

1. **Solicitud (EV-32a, EV-32a2).** PC4 (10.1.20.11) envía un SNMP Request a 10.1.20.1 por **UDP con destino 161**. La trama sale por la VLAN 20 y llega a R1 por el trunk con cabecera **Dot1q**. En la capa 7, el agente "receives an SNMP request". Los detalles muestran SNMP **versión 2** y la comunidad.
2. **Respuesta (EV-32b, EV-32b3).** El agente de R1 genera la respuesta (*"The SNMP agent sends back an SNMP GET response"*) con **origen UDP 161**, IP 10.1.20.1 → 10.1.20.11, y la envía etiquetada (Dot1q) por Fa0/1.
3. **Camino de regreso (EV-32b2).** SW1_Intranet conmuta la respuesta en capa 2 hacia PC4 por el trunk.
4. **SET (EV-32c, EV-32c3, EV-32c2).** El SetRequest viaja con la comunidad de escritura `sstv_rw`. La respuesta del agente también es de tipo *Response* (GetResponse-PDU), como define SNMPv2 [9]: en SNMP la respuesta a cualquier operación usa ese PDU.

![EV-32a](https://raw.githubusercontent.com/lkj50/proyecto-final-redes-wiki/main/img/EV-32a.png)
*EV-32a. Solicitud SNMP llegando a R1_BOG (UDP 161, Dot1q).*

![EV-32a2](https://raw.githubusercontent.com/lkj50/proyecto-final-redes-wiki/main/img/EV-32a2.png)
*EV-32a2. Detalle del PDU: versión 2 y comunidad.*

![EV-32b](https://raw.githubusercontent.com/lkj50/proyecto-final-redes-wiki/main/img/EV-32b.png)
*EV-32b. R1_BOG envía la respuesta GET.*

![EV-32b3](https://raw.githubusercontent.com/lkj50/proyecto-final-redes-wiki/main/img/EV-32b3.png)
*EV-32b3. Detalle del PDU de respuesta.*

![EV-32b2](https://raw.githubusercontent.com/lkj50/proyecto-final-redes-wiki/main/img/EV-32b2.png)
*EV-32b2. La respuesta conmutada por SW1 de regreso a PC4.*

![EV-32c](https://raw.githubusercontent.com/lkj50/proyecto-final-redes-wiki/main/img/EV-32c.png)
*EV-32c. SetRequest recibido por el agente.*

![EV-32c3](https://raw.githubusercontent.com/lkj50/proyecto-final-redes-wiki/main/img/EV-32c3.png)
*EV-32c3. Detalle del SetRequest con la comunidad de escritura `sstv_rw`.*

![EV-32c2](https://raw.githubusercontent.com/lkj50/proyecto-final-redes-wiki/main/img/EV-32c2.png)
*EV-32c2. Respuesta del agente a la operación SET.*

### Intranet Madrid: PC7 ↔ R2_ESP

1. **Solicitud (EV-33a).** PC7 (10.2.50.11) → 10.2.255.1, UDP 161. El MLSW enruta el paquete de la VLAN 50 hacia su puerto L3, por lo que llega a R2 como **Ethernet II sin etiqueta**. Esta es la diferencia con Bogotá, donde llegaba por un trunk.
2. **Respuesta (EV-33b, EV-33c).** R2 responde con origen UDP 161 hacia 10.2.50.11. La comunidad usada es `sstv_ro`, porque fue un GET.

![EV-33a](https://raw.githubusercontent.com/lkj50/proyecto-final-redes-wiki/main/img/EV-33a.png)
*EV-33a. Solicitud SNMP llegando a R2_ESP.*

![EV-33b](https://raw.githubusercontent.com/lkj50/proyecto-final-redes-wiki/main/img/EV-33b.png)
*EV-33b. Respuesta GET de R2_ESP hacia PC7.*

![EV-33c](https://raw.githubusercontent.com/lkj50/proyecto-final-redes-wiki/main/img/EV-33c.png)
*EV-33c. Detalle del PDU de respuesta (comunidad de solo lectura).*

**Conclusión del flujo:** SNMP usa un modelo pregunta–respuesta sobre UDP. El gestor envía con destino al puerto 161 y el agente contesta desde el 161. El acceso se controla por la comunidad (RO/RW) y por las ACL que solo dejan pasar UDP 161 desde la VLAN interna de cada sede.
