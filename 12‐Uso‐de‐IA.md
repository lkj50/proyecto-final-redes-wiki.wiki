# 12. Uso de Inteligencia Artificial

## IA consultada
**Claude (Anthropic)**, a través de la aplicación de escritorio de Claude.

## Alcance del uso
La IA tuvo un papel **amplio** en el desarrollo:
- Explicó el enunciado y propuso el diseño: direccionamiento, VLAN, protocolos, VPN y ACL.
- Escribió los programas del Employee Tracker.

El equipo:
- Tomó todas las capturas de evidencia en Packet Tracer.
- Ejecutó las pruebas (navegadores, MIB Browser, simulaciones).
- Creó y corrió los proyectos de programación.
- Reportó los resultados y errores observados, que la IA usó para corregir.

## Instrucciones enviadas a la IA (transcripción)
Instrucciones principales, en orden, tal como se escribieron:
1. "mira, tengo que hacer este proyecto, explícame primero cada detalle que tengo que tener en cuenta, pero no sobre lo que trata el proyecto, sino de la metodología y todo eso" (con el enunciado adjunto).
2. "no tengo número de equipo, los integrantes somos Stephanie Guerrero, Samuel Hernández, Tatiana Mayorga y Valentina Garrido, tampoco tengo la rúbrica, y ya tengo abierto Packet Tracer". La IA preguntó y el equipo eligió **X = 1** y el dominio **sstv.net**.
3. Envío de las capturas EV-01 a EV-41 con "revisa que todas estén bien".
4. Consultas durante las pruebas: "en el 28, ¿qué tengo que poner en OID?", "¿pero cuál de estos 4?", "las 2 EV-31 me marcaron timed out", "sigue sin funcionar", "¿está bien para el 32a?", "repíteme cómo tenía que hacer ese proceso", "¿no nos podemos saltar lo de la web?", "el tema es que ahora ninguno muestra nada más que la inicialización del código en la terminal", "¿puedes revisar si alguna de las consolas está dando lo que necesitas?".


## Cómo se validó la veracidad de las respuestas
- **Cada configuración se verificó en el simulador** con comandos `show` (tablas de rutas, troncales, SA de IPsec, ACL con contadores), pruebas de conectividad y el modo Simulación. Las 60 capturas EV-xx son esa validación.
- **Las pruebas destaparon errores reales que se corrigieron:**
  - Rutas dinámicas e IPv6 que no pasaban por el túnel GRE (retos 1 y 2).
  - Comandos no aplicados por el bloqueo de consola (reto 4).
  - El MLSW que no respondía SNMP (reto 6).
  - Los programas detenidos por el modo Simulación (reto 7).
- **Las afirmaciones conceptuales** (SLAAC /64, redistribución, IPsec, SNMP, 802.1Q) se contrastaron con las RFC y estándares citados en las [referencias](10-Conclusiones-y-Referencias) y con la documentación oficial de Packet Tracer (API de Python).
- **Las respuestas de la guía de estudio** se revisaron contra la configuración real (archivos de `configs/`) antes de usarlas en la sustentación.

## Cómo se aplicó a la solución
El diseño propuesto por la IA se implementó tal cual, salvo las modificaciones que forzaron las pruebas: túnel 6in4 adicional, rutas estáticas redistribuidas, gestión SNMP de Madrid sobre R2 y descarte del bonus web. Todas están documentadas en [Retos](09-Retos).