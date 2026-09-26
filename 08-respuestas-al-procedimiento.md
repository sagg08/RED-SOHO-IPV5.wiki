**Punto 1 — Esquema de direccionamiento:** ver Página 3 (VLSM completo con tabla de subneteo y direccionamiento).
 
**Punto 4 — ¿Asignación dinámica y/o estática? ¿Dónde? ¿Traducción de direcciones? ¿En qué terminales?**
Dinámica (DHCP) para los clientes finales de VLAN 35 y 80. Estática para infraestructura (servidores, WLC, LAP, impresoras, switches), reservando el inicio del rango de cada subred fuera del pool DHCP. La traducción de direcciones es NAT dinámico con sobrecarga (PAT), configurado en R_SOHO sobre su interfaz serial hacia el ISP (ver Página 5). Los servicios están así: DHCP_Server (DHCP), DNS_Server (DNS), Web_Server (HTTP), R_SOHO (NAT, `ip helper-address`).
 
**Punto 5 — ¿Qué comando TCP/IP para verificar direccionamiento?**
`ipconfig /all` en las PCs; `show ip interface brief` en switches y routers.
 
**Punto 7 — ¿Qué comando Cisco para verificar VLANs?**
`show vlan brief` (ver Página 4.5).
 
**Punto 8 — Conectividad misma VLAN, hacia el gateway, entre VLANs distintas.**
 
Comandos usados: `ipconfig` (verificación de IP/gateway) y `ping <IP destino>` (prueba de conectividad).
 
| Origen | Destino | Relación | Resultado |
|---|---|---|---|
| PC1 (172.20.0.2) | 172.20.0.1 (su gateway) | Gateway propio | 0% pérdida |
| PC2 (172.20.4.2) | 172.20.4.1 (su gateway) | Gateway propio | 0% pérdida |
| PC3 (172.20.0.3) | 172.20.0.1 (su gateway) | Gateway propio | 0% pérdida (tras estabilización, ver Página 6.3) |
| PC4 (172.20.4.4) | 172.20.4.1 (su gateway) | Gateway propio | 0% pérdida (tras estabilización) |
| PC1 (VLAN 35) | PC3 — 172.20.0.3 (VLAN 35) | Misma VLAN | Exitoso |
| PC2 (VLAN 80) | PC4 — 172.20.4.4 (VLAN 80) | Misma VLAN | Exitoso |
| PC1 (VLAN 35) | PC2 — 172.20.4.2 (VLAN 80) | VLAN distinta | Exitoso |
| PC1 (VLAN 35) | PC4 — 172.20.4.4 (VLAN 80) | VLAN distinta | Exitoso |
 
**¿Tienen conectividad con su puerta de enlace? ¿Por qué?** Sí, las cuatro PCs llegan a su gateway con 0% de pérdida de forma consistente. Es lo esperado: el gateway está en la misma VLAN y subred que la PC, así que la comunicación es puramente de Capa 2 más la resolución ARP hacia la subinterfaz del router — no hace falta enrutamiento.
 
**¿Existe conectividad entre PCs de la misma VLAN? ¿Por qué?** Sí. El tráfico se queda dentro de la infraestructura de switches (SW1, SW2, SW3), conmutado por Capa 2 según la tabla MAC de cada switch, sin pasar por R_SOHO — aunque si los dos extremos están en switches distintos, el tráfico puede pasar por el switch raíz (SW1) según la topología que define STP.
 
**¿Existe conectividad entre PCs de VLAN distinta? ¿Por qué?** Sí. Como están en subredes IP diferentes, el tráfico tiene que salir por el gateway de su VLAN, llegar a R_SOHO (configurado como router-on-a-stick con subinterfaces 802.1Q por cada VLAN), y R_SOHO lo enruta hacia la subinterfaz de la VLAN destino.
 
Tablet0 y Smartphone0 quedaron fuera de estas pruebas porque dependen de la red inalámbrica, que nunca llegó a transmitir señal (ver Página 7).
 
**Punto 9 — Solución a problemas de conectividad encontrados.**
Ver Página 10 (Retos): cable de PC1 en RS232, tarjeta de red incorrecta en PC4, impresoras recreadas. Después de cada corrección repetimos la prueba de conectividad correspondiente y confirmamos el resultado esperado.
 
**Punto 10 — STP: ¿comando? ¿cuál switch es raíz? ¿por qué?**
`show spanning-tree`. SW1_Intranet es el puente raíz en las 4 VLANs, por tener la MAC más baja (`0001.4217.5157`) entre los tres switches a igual prioridad (ver Página 4.6 para el detalle completo, incluyendo por qué SW3 bloquea su puerto hacia SW2).
 
**Punto 11 — Telnet desde PC a switches y router. ¿Comando?**
`telnet <IP>`. Ver Página 6.2 — exitoso a los 3 switches y a R_SOHO.
 
**Punto 12 — ¿En qué interfaces configurar OSPF/EIGRP?**
Usamos OSPF (no RIP), en las interfaces WAN de R_SOHO, ISP_BOG, ISP_NET, ISP_TX y R_Servers — ver tabla completa en Página 5.1.
 
**Punto 13 — Sitio web por dominio, validado por todos los usuarios.**
Ver Página 6.1 — dominio `jagrsaggjfmp.net`, validado desde las 4 PCs cableadas. Los dispositivos inalámbricos no se pudieron validar por el problema de WiFi de la Página 7.
 
**Punto 14 — ¿Se requiere algún servicio adicional? Justifique.**
La red SOHO funciona bien sin un servicio adicional obligatorio para su operación básica.
 
**Punto 15 — Exportar running-config a `.txt`.**
Exportamos la configuración final (`show running-config`) de los 5 routers (R_SOHO, ISP_BOG, ISP_NET, ISP_TX, R_Servers) y de los tres switches de la intranet (SW1_Intranet, SW2_Intranet, SW3_Intranet) a archivos `.txt` independientes.