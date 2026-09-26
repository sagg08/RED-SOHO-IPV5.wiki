Trabajamos en tres fases, partiendo de un montaje base (VLANs, direccionamiento, OSPF, DHCP, DNS, HTTP) que el equipo ya tenía construido.

**Fase 1 — Resolver lo que quedaba pendiente de conectividad interna**
- Diagnosticamos y corregimos un problema de Telnet/ping intermitente entre PC1 y SW1_Intranet (el cable estaba en el puerto RS232 en vez de FastEthernet0).
- Armamos un EtherChannel (LACP) entre los tres switches como ejercicio adicional, y luego lo revertimos por completo al confirmar que la Figura 1 del PDF pide un enlace simple entre cada par de switches.
- Corregimos errores de cableado que fueron apareciendo: impresoras que se habían borrado por accidente, y PC4 con la tarjeta de red equivocada.

**Fase 2 — Configurar la red inalámbrica (WLC + LAP + clientes)**
- Mapeamos las WLAN "Internal" y "Guest" del WLC1 a sus VLANs dinámicas (80 y 35).
- Hicimos un diagnóstico exhaustivo de por qué ningún cliente detectaba la señal WiFi, y no lo logramos resolver (ver Página 7).

**Fase 3 — Verificación final contra el PDF**
- Revisamos punto por punto los requisitos del PDF (direccionamiento, VLANs, conectividad, STP, Telnet, OSPF, NAT, acceso web) contra la configuración real de los routers y switches, y corregimos discrepancias que traía el documento de referencia inicial del equipo (por ejemplo, una IP duplicada en el enlace ISP_NET–ISP_TX).
- Identificamos dos comportamientos propios del simulador que no son errores de diseño: inestabilidad inicial de ping y fallo de navegación cuando no se escribe el protocolo explícito.
- Exportamos las configuraciones finales (`show running-config`) a `.txt` para el punto 15.