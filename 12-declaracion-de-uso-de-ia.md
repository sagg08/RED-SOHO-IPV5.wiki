**Herramienta utilizada:** Claude (Anthropic), como asistente conversacional para apoyo técnico durante la configuración, depuración y documentación del laboratorio.
 
**En qué nos ayudó:**
- Guiarnos paso a paso en la configuración de switches, routers, WLC y LAP en Cisco Packet Tracer (comandos CLI y navegación de las interfaces de administración).
- Interpretar salidas de comandos de verificación (`show running-config`, `show spanning-tree`, `show ip route`, `show mac address-table`, entre otros) y compararlas contra la topología esperada.
- Diagnosticar de forma sistemática, por descarte, fallos de conectividad, incluyendo el proceso de depuración del módulo WiFi (Página 7) y de la configuración de EtherChannel (Página 10.2).
- Investigar en fuentes externas posibles bugs conocidos del simulador relacionados con los síntomas que vimos.
- Redactar y organizar esta documentación Wiki, así como un documento de referencia técnica interno del equipo.
**Cómo validamos lo que nos dio la IA:**
- Todas las instrucciones y comandos que nos sugirió los aplicamos y verificamos directamente en Cisco Packet Tracer; no aceptamos ninguna afirmación sin comprobación práctica.
- Cada configuración de switch y router la verificamos contra la salida real de `show running-config`, y corregimos discrepancias que encontramos frente al documento de referencia inicial (por ejemplo, la IP duplicada en el enlace ISP_NET–ISP_TX, Página 3.3).
- Las afirmaciones sobre el estado de la red (conectividad, STP, OSPF, NAT) se apoyan en comandos de verificación reales, no en supuestos.
- El problema de WiFi, después de un diagnóstico exhaustivo guiado por la IA sin éxito, lo tratamos como una limitación real del entorno de simulación (confirmada de forma independiente por otros integrantes en sus propias instalaciones), no como un problema resuelto artificialmente u omitido de la documentación.