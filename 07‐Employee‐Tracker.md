# 7. Employee Tracker

## 7.1 Arquitectura

| Componente | Equipo | IP | Rol | Socket |
|---|---|---|---|---|
| Beacon BLE | Beacon_Employee (junto a PC4) | – | Identifica al empleado | Bluetooth |
| **Tracker App** | PC4 (BOG, VLAN 20) | 10.1.20.11 | Detecta el beacon, simula X/Y (0–100 m) y la actividad, y envía 1 paquete/s | Cliente TCP → 10.1.100.4:**5000** |
| **Tracker Relay** | Tracker_Server (DMZ) | 10.1.100.4 | Recibe de la App y reenvía al Dashboard; devuelve los ACK | Servidor TCP 5000 + cliente → 10.2.50.11:**6000** |
| **Tracker Dashboard** | PC7 (MAD, VLAN 50) | 10.2.50.11 | Visualiza en tiempo real, genera alertas y responde con ACK | Servidor TCP 6000 |

Los programas están en Python (pestaña *Programming* de Packet Tracer) y en la carpeta `codigo/` del repositorio.

## 7.2 Funcionamiento

- **Mensaje (JSON, uno por línea):** `{"type":"DATA","seq":n,"beacon":...,"empleado":"EMP-001 ...","x":..,"y":..,"estado":"En reposo|En movimiento|Alta actividad","t":...}`
- **Movimiento:** el empleado se desplaza por el edificio y, aproximadamente cada 40 s, entra a la **Sala de servidores** (zona restringida: X e Y entre 70 y 100 m), donde permanece unos 90 s.
- **Actividad:** estado aleatorio, con un 25 % de probabilidad de cambio por segundo.
- **Alertas del Dashboard:**
  1. Permanencia **mayor a 60 s** en la zona restringida.
  2. Actividad anormal: cambio brusco de **"En reposo" a "Alta actividad"**.
- **ACK:** por cada paquete, el Dashboard responde `{"type":"ACK","seq":n,"alertas":[...]}`. El ACK vuelve por el Relay hasta la App, así que **las alertas también llegan a Bogotá**.

## 7.3 Evidencias de funcionamiento

![EV-34](https://raw.githubusercontent.com/lkj50/proyecto-final-redes-wiki/main/img/EV-34.png)
*EV-34. Tracker App (PC4): envíos [TX] y confirmaciones [ACK] del Dashboard.*

![EV-35](https://raw.githubusercontent.com/lkj50/proyecto-final-redes-wiki/main/img/EV-35.png)
*EV-35. Tracker Relay: reenvío App → Dashboard y ACK Dashboard → App.*

![EV-36a](https://raw.githubusercontent.com/lkj50/proyecto-final-redes-wiki/main/img/EV-36a.png)
![EV-36b](https://raw.githubusercontent.com/lkj50/proyecto-final-redes-wiki/main/img/EV-36b.png)
*EV-36. Dashboard (PC7): ubicación, zona, tiempo de permanencia y actividad en tiempo real.*

![EV-37a](https://raw.githubusercontent.com/lkj50/proyecto-final-redes-wiki/main/img/EV-37a.png)
*EV-37a. Alerta de permanencia en la zona restringida.*

![EV-37b](https://raw.githubusercontent.com/lkj50/proyecto-final-redes-wiki/main/img/EV-37b.png)
*EV-37b. Alerta de actividad física anormal.*

![EV-37c](https://raw.githubusercontent.com/lkj50/proyecto-final-redes-wiki/main/img/EV-37c.png)
*EV-37c. La alerta regresa dentro del ACK hasta la Tracker App en Bogotá.*

## 7.4 Análisis del flujo bidireccional (Simulación, filtro TCP)

1. **App → Relay (EV-39a, EV-39b).** PC4 (10.1.20.11, puerto efímero 1041) envía un segmento TCP al **puerto 5000** de 10.1.100.4. El tráfico es local a Bogotá: VLAN 20 → R1 → DMZ, sin pasar por la VPN.
2. **Relay → VPN (EV-40a).** El Relay (10.1.100.4) envía el dato a 10.2.50.11. En R1_BOG la ruta apunta a Tunnel0: el paquete se **encapsula en GRE**, se **cifra con ESP** y sale por Serial0/0/0 con IP públicas 86.106.77.1 → 86.106.77.26.
3. **Relay → Dashboard (EV-40b).** PC7 recibe el segmento en el **puerto 6000** (TCP PUSH+ACK, 213 bytes de datos).
4. **ACK Dashboard → Relay (EV-41a).** PC7 responde desde el puerto 6000 hacia 10.1.100.4. El ACK de aplicación (82 bytes) también cruza la VPN.
5. **ACK Relay → App (EV-41b).** El Relay devuelve el ACK a PC4 desde el puerto 5000 hacia el 1041.

En Packet Tracer, la capa 7 aparece vacía para los programas propios, así que el flujo se identifica por los puertos (5000 y 6000) y por los números de secuencia y ACK de TCP.

![EV-39a](https://raw.githubusercontent.com/lkj50/proyecto-final-redes-wiki/main/img/EV-39a.png)
*EV-39a. Segmento App → Relay (TCP 1041 → 5000).*

![EV-39b](https://raw.githubusercontent.com/lkj50/proyecto-final-redes-wiki/main/img/EV-39b.png)
*EV-39b. Detalle IP/TCP del segmento.*

![EV-40a](https://raw.githubusercontent.com/lkj50/proyecto-final-redes-wiki/main/img/EV-40a.png)
*EV-40a. En R1_BOG el dato del Relay se encapsula en GRE y se cifra con IPsec.*

![EV-40b](https://raw.githubusercontent.com/lkj50/proyecto-final-redes-wiki/main/img/EV-40b.png)
*EV-40b. El dato llega al Dashboard (TCP → 6000).*

![EV-41a](https://raw.githubusercontent.com/lkj50/proyecto-final-redes-wiki/main/img/EV-41a.png)
*EV-41a. ACK del Dashboard llegando al Relay.*

![EV-41b](https://raw.githubusercontent.com/lkj50/proyecto-final-redes-wiki/main/img/EV-41b.png)
*EV-41b. ACK del Relay llegando a la App.*
