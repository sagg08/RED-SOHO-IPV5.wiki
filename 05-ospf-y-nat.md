## 5.1 OSPF — redes anunciadas por router (área 0)
 
| Router | Redes anunciadas (`network ... area 0`) |
|---|---|
| R_SOHO | 201.250.4.0/30 (únicamente) |
| ISP_BOG | 201.250.4.0/30, 97.110.84.0/30, 97.110.84.8/30 |
| ISP_NET | 97.110.84.0/30, 97.110.84.4/30 |
| ISP_TX | 97.110.84.4/30, 97.110.84.8/30, 203.0.116.0/30 |
| R_Servers | 203.0.116.0/30, 203.0.116.16/28 |
 
R_SOHO no anuncia las redes internas de la SOHO (172.20.x.x) por OSPF, y eso es correcto por diseño: como el tráfico saliente se traduce por NAT/PAT antes de salir a la nube de Internet simulada, no hace falta —ni sería correcto— filtrar direccionamiento privado (RFC 1918) hacia el resto de los routers del ISP. Ningún router fuera de R_SOHO tiene ni necesita una ruta hacia 172.20.x.x.
 
## 5.2 NAT en R_SOHO
 
NAT dinámico con sobrecarga (PAT):
 
```
interface FastEthernet0/0.35 → ip nat inside
interface FastEthernet0/0.40 → ip nat inside
interface FastEthernet0/0.80 → ip nat inside
interface FastEthernet0/0.99 → ip nat inside
interface Serial0/0/0        → ip nat outside
 
access-list 1 permit 172.20.0.0 0.0.15.255
ip nat inside source list 1 interface Serial0/0/0 overload
```
 
La ACL con wildcard `0.0.15.255` cubre exactamente 172.20.0.0–172.20.15.255, donde caen las cuatro subredes reales de la SOHO — más ajustada que un `/16` genérico, porque solo traduce el espacio de direcciones que de verdad existe en la topología.
 
**Prueba de funcionamiento:** ping exitoso de R_SOHO a 203.0.116.2 (R_Servers) y de PC1 a Web_Server. Cuando PC1 (172.20.0.2) contacta a Web_Server (203.0.116.18), R_SOHO traduce el origen a 201.250.4.1 (overload) antes de enviarlo; Web_Server responde a esa IP pública, y R_SOHO traduce de vuelta al llegar la respuesta — el servidor nunca llega a conocer 172.20.x.x.
 
## 5.3 Tablas de enrutamiento
 
Las armamos a partir de las redes que cada router anuncia por OSPF (5.1). En los tramos donde dos caminos tienen el mismo número de saltos, y ninguna interfaz serial tiene `bandwidth` configurado a mano, OSPF calcula el mismo costo para ambos caminos y los balancea (ECMP — hasta 4 rutas de igual costo instaladas por defecto en IOS).
 
**R_SOHO**
 
| Red | Tipo | Next-hop |
|---|---|---|
| 172.20.0.0/22, 172.20.4.0/22, 172.20.8.0/24, 172.20.9.0/24 | Conectada | LAN local |
| 201.250.4.0/30 | Conectada | Serial0/0/0 |
| 97.110.84.0/30, 97.110.84.4/30, 97.110.84.8/30 | OSPF | 201.250.4.2 |
| 203.0.116.0/30, 203.0.116.16/28 | OSPF | 201.250.4.2 |
 
**ISP_BOG**
 
| Red | Tipo | Next-hop |
|---|---|---|
| 201.250.4.0/30, 97.110.84.0/30, 97.110.84.8/30 | Conectada | — |
| 97.110.84.4/30 | OSPF | Balanceo de carga entre 97.110.84.2 (ISP_NET) y 97.110.84.10 (ISP_TX) — mismo costo, un salto por cada camino |
| 203.0.116.0/30, 203.0.116.16/28 | OSPF | 97.110.84.10 (vía ISP_TX, camino más corto) |
| 172.20.x.x (SOHO) | No existe ruta | Oculta por NAT en R_SOHO — comportamiento esperado |
 
**ISP_NET**
 
| Red | Tipo | Next-hop |
|---|---|---|
| 97.110.84.0/30, 97.110.84.4/30 | Conectada | — |
| 201.250.4.0/30 | OSPF | 97.110.84.1 (vía ISP_BOG, único camino) |
| 97.110.84.8/30 | OSPF | Balanceo de carga entre 97.110.84.1 (ISP_BOG) y 97.110.84.6 (ISP_TX) — mismo costo |
| 203.0.116.0/30, 203.0.116.16/28 | OSPF | 97.110.84.6 (vía ISP_TX, camino más corto) |
 
**ISP_TX**
 
| Red | Tipo | Next-hop |
|---|---|---|
| 97.110.84.4/30, 97.110.84.8/30, 203.0.116.0/30 | Conectada | — |
| 201.250.4.0/30 | OSPF | 97.110.84.9 (vía ISP_BOG, camino más corto) |
| 97.110.84.0/30 | OSPF | Balanceo de carga entre 97.110.84.5 (ISP_NET) y 97.110.84.9 (ISP_BOG) — mismo costo |
| 203.0.116.16/28 | OSPF | 203.0.116.2 (vía R_Servers, único camino) |
 
**R_Servers**
 
| Red | Tipo | Next-hop |
|---|---|---|
| 203.0.116.0/30, 203.0.116.16/28 | Conectada | — |
| 97.110.84.4/30, 97.110.84.8/30, 201.250.4.0/30, 97.110.84.0/30 | OSPF | 203.0.116.1 (vía ISP_TX, único vecino) |