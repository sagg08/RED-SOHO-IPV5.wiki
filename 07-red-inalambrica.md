A pesar de un diagnóstico exhaustivo, ningún cliente inalámbrico (Tablet PC0, Smartphone0, Laptop0) logró detectar la señal SSID que emite el Access Point, en ninguna de las configuraciones que probamos. Como consecuencia, estos tres equipos no llegaron a obtener direccionamiento IP ni conectividad, y no fue posible validar contra ellos las pruebas del resto de la wiki (conectividad, resolución DNS, navegación web). Escalamos este hallazgo al profesor como una limitación identificada del simulador, no como una falla de diseño de la red.
 
## 7.1 Configuración lógica
 
**WLC1:** conectado a SW1 Gi0/2 (VLAN nativa 40). Management: 172.20.8.3/24, gateway 172.20.8.1. Usuario `admin` / `Admin123`.
 
| Interfaz dinámica | VLAN | IP | Máscara | Gateway | DHCP primario |
|---|---|---|---|---|---|
| vlan35_guest | 35 | 172.20.3.254 | 255.255.252.0 | 172.20.0.1 | 172.20.8.2 |
| vlan80_internal | 80 | 172.20.7.254 | 255.255.252.0 | 172.20.4.1 | 172.20.8.2 |
 
| WLAN ID | Perfil/SSID | Interfaz | Seguridad | Estado |
|---|---|---|---|---|
| 1 | Internal | vlan80_internal | WPA2-PSK/AES, clave `cisco12345` | Enabled |
| 2 | Guest | vlan35_guest | WPA2-PSK, clave `guest12345` | Enabled |
 
**LAP1:** conectado a SW2 Fa0/3 (VLAN 40). IP estática 172.20.8.6/24, gateway 172.20.8.1, DNS 203.0.116.19, WLC en 172.20.8.3. Estado en el WLC: **REG** (registrado) en todo momento.
 
## 7.2 Diagnóstico realizado
 
Descartamos sistemáticamente 14 causas posibles: configuración de la WLAN, AP Group (default-group), registro CAPWAP (REG confirmado en ambos LAP), radio encendida (Dot11Radio0 On), SSID/clave en los clientes, pool DHCP, VLANs/troncales, ubicación física (rack, mesa, Sala de Redes), banda 2.4GHz vs 5GHz, seguridad activa vs. abierta, reinicio completo del WLC, reemplazo total de WLC y LAP por equipos nuevos, el bug conocido de certificado CAPWAP por fecha del sistema (probamos cambiando la fecha a 2024, sin cambio), y lo confirmamos con otros integrantes del equipo en sus propias instalaciones — les pasó exactamente lo mismo.