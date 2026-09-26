## 4.1 DHCP
 
El servicio DHCP está en DHCP_Server (172.20.8.2), con cuatro pools activos:
 
| Pool | Gateway | DNS | Rango inicial | Máscara |
|---|---|---|---|---|
| VLAN35_Guest | 172.20.0.1 | 203.0.116.19 | 172.20.0.2 | 255.255.252.0 |
| VLAN80_Internal | 172.20.4.1 | 203.0.116.19 | 172.20.4.2 | 255.255.252.0 |
| VLAN40_Infra | 172.20.8.1 | 203.0.116.19 | 172.20.8.10 | 255.255.255.0 |
| VLAN99_Native | 172.20.9.1 | 203.0.116.19 | 172.20.9.10 | 255.255.255.0 |
 
El pool `serverPool` quedó desactivado (Off) porque generaba conflicto con el pool de VLAN 35.
 
Configuramos `ip helper-address` en R_SOHO, en las subinterfaces Fa0/0.35, Fa0/0.80 y Fa0/0.99, apuntando a 172.20.8.2, para que las solicitudes DHCP puedan cruzar desde esas VLANs hasta el servidor. No hace falta en Fa0/0.40 porque DHCP_Server ya está en esa VLAN.
 
## 4.2 Contraseñas estándar
 
| Parámetro | Valor |
|---|---|
| Consola | cisco |
| Enable secret | cisco123 |
| VTY (Telnet) | cisco |
| Banner motd | #Acceso restringido - Uso academico Universidad# |
 
## 4.3 Enlaces troncales (topología final)
 
| Enlace | Puerto SW A | Puerto SW B | Nativa | VLANs permitidas |
|---|---|---|---|---|
| SW1 – SW2 | SW1 Fa0/1 | SW2 Fa0/1 | 99 | 35,40,80,99 |
| SW2 – SW3 | SW2 Fa0/2 | SW3 Fa0/2 | 99 | 35,40,80,99 |
| SW1 – SW3 | SW1 Fa0/4 | SW3 Fa0/4 | 99 | 35,40,80,99 |
| SW1 – R_SOHO | SW1 Gi0/1 | — | 99 | 35,40,80,99 |
| SW1 – WLC1 | SW1 Gi0/2 | — | 40 | 35,40,80,99 |
 
## 4.4 Puertos de acceso
 
| Switch | Puerto | Dispositivo | VLAN |
|---|---|---|---|
| SW2 | Fa0/3 | LAP1 | 40 |
| SW2 | Fa0/4 | PC2 | 80 |
| SW2 | Fa0/5 | PC1 | 35 |
| SW2 | Fa0/6 | Printer0 | 40 |
| SW3 | Fa0/3 | DHCP_Server | 40 |
| SW3 | Fa0/5 | PC3 | 35 |
| SW3 | Fa0/6 | PC4 | 80 |
| SW3 | Fa0/7 | Printer1 | 40 |
 
SW_DMZ, en el segmento de servidores, conecta en modo de acceso a Web_Server y DNS_Server.
 
## 4.5 Verificación de VLANs
 
Con `show vlan brief` confirmamos en los tres switches que las cuatro VLANs (35 Guest, 40 Server_Printer_TIStaff, 80 Internal, 99 Native) existen y tienen los puertos de acceso correctos. Los puertos troncales no salen en esta salida porque el comando solo muestra puertos en modo access.
 
## 4.6 Spanning Tree Protocol (STP)
 
Corrimos `show spanning-tree` en los tres switches.
 
**Puente raíz:** SW1_Intranet, confirmado en las 4 VLANs ("This bridge is the root"), con la MAC más baja entre los tres switches (`0001.4217.5157`) a igual prioridad de sistema (32768 + VLAN ID).
 
**Enlace redundante bloqueado:** SW3, puerto Fa0/2 (hacia SW2), en estado Altn/BLK, en las 4 VLANs.
 
**Por qué (respuesta al punto 10 del PDF):** entre SW2 y SW3 — el segmento del triángulo que no conecta directo con la raíz — STP compara los Bridge ID de ambos extremos para decidir cuál puerto queda designado (reenvía) y cuál alterno (bloquea). La MAC de SW2 (`000B.BEE4.D09A`) es numéricamente menor que la de SW3 (`0040.0B46.B630`), así que SW2 gana el puerto designado en ese segmento y SW3 tiene que bloquear su lado (Fa0/2) para evitar el bucle del triángulo.
 