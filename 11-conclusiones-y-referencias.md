## 11.1 Conclusiones
 
- La red SOHO cumple con los requisitos de direccionamiento, VLANs, OSPF, NAT, DHCP, DNS y HTTP del PDF, y lo verificamos con evidencia real (`show running-config`, `show ip route`, `show spanning-tree`, ping y Telnet) en los routers y switches de la topología.
- El diseño de NAT con PAT sobre la interfaz serial pública de R_SOHO es coherente con que OSPF no propague las redes privadas de la SOHO — un router externo nunca ve ni necesita ver 172.20.x.x.
- STP protege correctamente contra el bucle del triángulo de switches, con SW1 como raíz por tener la MAC más baja, y el enlace SW2–SW3 bloqueado en el extremo de SW3.
- La configuración lógica de la red inalámbrica es correcta según todas las verificaciones que hicimos, pero el AP no logra transmitir señal detectable bajo ninguna de las variables que probamos — concluimos que es una limitación del entorno de simulación, no un error de configuración nuestro.
- Dos comportamientos del simulador (inestabilidad inicial de ping, fallo de navegador sin protocolo explícito) se pueden confundir con errores reales si no se investigan a fondo.
## 11.2 Recomendaciones
 
- Consultar con el profesor sobre el problema de WiFi antes de la entrega, aportando la evidencia de la Página 7.
- Al grabar el video de sustentación, escribir siempre `http://jagrsaggjfmp.net` con el protocolo explícito.
- Al capturar comandos `ping`, correr el comando dos veces y usar la segunda tanda como evidencia.
- Guardar copias de seguridad periódicas del `.pkt` durante sesiones largas de trabajo — vimos pérdida de configuración IP en al menos una PC durante el desarrollo.
## 11.3 Referencias
 
- Internet Engineering Task Force, "Address Allocation for Private Internets," RFC 1918, 1996.
- R. Droms, "Dynamic Host Configuration Protocol," RFC 2131, 1997.
- J. Moy, "OSPF Version 2," RFC 2328, 1998.
- IEEE Std 802.1Q, "IEEE Standard for Local and Metropolitan Area Networks—Bridges and Bridged Networks."
- IEEE Std 802.1D, "IEEE Standard for Local and Metropolitan Area Networks—Media Access Control (MAC) Bridges" (Spanning Tree Protocol).
- Cisco Systems, "Packet Tracer" [Software], documentación oficial de comandos IOS.
- Cisco Learning Network, "Packet Tracer 8.2.2 and WLC, LAP, CAPWAP don't connect" — hilo que consultamos sobre el bug de certificado CAPWAP por fecha del sistema.
- Cisco Community, "SSID in Packet Tracer not Visible" — hilo sobre síntomas de WLAN no detectada por clientes con WLC + LAP.
- Juan M. Aranda, notas de clase y slides de configuración básica de switches Cisco, referenciadas en la guía del laboratorio.