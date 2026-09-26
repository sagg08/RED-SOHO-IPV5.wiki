## 9.1 Esquema de direccionamiento IPv4 — síntesis
 
El bloque `/16` que nos asignaron se subneteó con VLSM, ordenando los requerimientos de mayor a menor: dos `/22` para las VLANs de usuario (1022 hosts cada una) y dos `/24` para las VLANs de infraestructura (254 hosts cada una), sin desperdiciar espacio de direcciones. El detalle completo está en la Página 3.
 
## 9.2 Análisis de los servicios de red configurados
 
- **DHCP:** funciona para las 4 VLANs, con `ip helper-address` cruzando VLANs hacia el servidor centralizado en VLAN 40.
- **DNS/HTTP:** el dominio propio resuelve bien; validado desde las 4 PCs cableadas.
- **NAT:** PAT/overload en R_SOHO, con la ACL ajustada exactamente al espacio de direcciones real de la SOHO (no un `/16` genérico) — verificado con ping exitoso extremo a extremo.
- **OSPF:** funciona entre los 5 routers del backbone; R_SOHO no anuncia las redes privadas de la SOHO, lo cual es correcto porque NAT ya las esconde.
## 9.3 Flujo bidireccional de datos (DNS + HTTP)
 
Ejemplo para un PC en VLAN 35 accediendo a `jagrsaggjfmp.net`:
 
1. El PC consulta DNS a `203.0.116.19` (aprendida por DHCP).
2. La consulta sale por el gateway de VLAN 35 (172.20.0.1 en R_SOHO), se enruta vía OSPF a través de ISP_BOG → ISP_NET/ISP_TX → R_Servers, traduciendo el origen por NAT en R_SOHO.
3. `DNS_Server` responde con la IP de `Web_Server` (203.0.116.18).
4. El PC abre TCP puerto 80 hacia esa IP, con `http://` explícito (ver hallazgo de la Página 6.1).
5. `Web_Server` responde; el tráfico de vuelta hace el camino inverso y R_SOHO des-traduce (NAT) la dirección de destino de vuelta a la IP privada del PC.
### Cómo lo evidenciamos en modo Simulación
 
1. Cambiamos a **Simulation Mode** en Packet Tracer.
2. Abrimos el panel **Event List** y usamos **Edit Filters** para mostrar solo el protocolo a analizar (DNS y HTTP para el flujo hacia el sitio web, o ICMP para el ping entre VLANs).
3. Generamos el tráfico de prueba: abrimos `http://jagrsaggjfmp.net` desde PC1, y corrimos un ping entre VLANs.
4. Usamos **Capture/Forward** paso a paso, documentando cada salto: salida desde la PC origen, paso por el switch de acceso, paso por el troncal, decisión de enrutamiento en R_SOHO, llegada al destino, y el paquete de respuesta por el camino inverso.
**Flujos que documentamos:**
- **Flujo A:** PC1 → PC2 (ping, cruzando VLANs vía R_SOHO).
- **Flujo B:** PC1 → DNS_Server → Web_Server (resolución de nombre + solicitud HTTP), según el recorrido de arriba.