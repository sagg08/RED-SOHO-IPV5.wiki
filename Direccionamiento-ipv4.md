## 3.1 Bloques principales (X=4)
 
| Bloque | Rango |
|---|---|
| SOHO interno | 172.20.0.0/16 |
| Enlace R_SOHO–ISP_BOG | 201.250.4.0/30 |
| Enlaces Internet (triángulo ISP_BOG–ISP_NET–ISP_TX) | 97.110.84.0/24 (subneteado en /30) |
| Servidores + enlace ISP_TX–R_Servers | 203.0.116.0/23 |
 
## 3.2 VLANs de la red SOHO (VLSM)
 
VLAN 35 y 80 dimensionadas para 1022 clientes (bloques /22); VLAN 40 y 99 para 254 clientes (bloques /24).
 
| VLAN | Nombre | Red | Máscara | Gateway |
|---|---|---|---|---|
| 35 | Guest | 172.20.0.0/22 | 255.255.252.0 | 172.20.0.1 |
| 80 | Internal | 172.20.4.0/22 | 255.255.252.0 | 172.20.4.1 |
| 40 | Server/Printer/TIStaff | 172.20.8.0/24 | 255.255.255.0 | 172.20.8.1 |
| 99 | Native | 172.20.9.0/24 | 255.255.255.0 | 172.20.9.1 |
 
La VLAN 35 (Guest) agrupa PC1 y PC3; la VLAN 80 (Internal) agrupa PC2 y PC4, tal como muestra la Figura 1 ("VLAN 35 Guest: PC1-3, Smartphone" / "VLAN 80 Internal: PC2-4, Tablet"). Esto lo corregimos durante la reconstrucción de switches, porque PC3 estaba originalmente en VLAN 80.
 
## 3.3 Direccionamiento de routers WAN
 
| Router | Interfaz | IP | Hacia |
|---|---|---|---|
| R_SOHO | Serial0/0/0 | 201.250.4.1/30 | ISP_BOG |
| ISP_BOG | Serial0/0/0 | 201.250.4.2/30 | R_SOHO |
| ISP_BOG | Serial0/0/1 | 97.110.84.1/30 | ISP_NET |
| ISP_BOG | Serial0/1/0 | 97.110.84.9/30 | ISP_TX |
| ISP_NET | Serial0/0/1 | 97.110.84.2/30 | ISP_BOG |
| ISP_NET | Serial0/0/0 | 97.110.84.5/30 | ISP_TX |
| ISP_TX | Serial0/0/0 | 97.110.84.6/30 | ISP_NET |
| ISP_TX | Serial0/1/0 | 97.110.84.10/30 | ISP_BOG |
| ISP_TX | Serial0/0/1 | 203.0.116.1/30 | R_Servers |
| R_Servers | Serial0/0/1 | 203.0.116.2/30 | ISP_TX |
| R_Servers | FastEthernet0/0 | 203.0.116.17/28 | SW_DMZ |
 
El enlace ISP_NET–ISP_TX (red 97.110.84.4/30) estaba documentado en la referencia original con la misma IP (.6) en ambos extremos, lo cual es imposible en un mismo /30. Lo corregimos verificando la configuración real de ambos routers: ISP_NET usa `.5`, ISP_TX usa `.6`.
 
## 3.4 Direccionamiento de switches y servidores
 
| Equipo | IP | Máscara | Gateway |
|---|---|---|---|
| SW1_Intranet (Vlan99) | 172.20.9.2 | 255.255.255.0 | 172.20.9.1 |
| SW2_Intranet (Vlan99) | 172.20.9.3 | 255.255.255.0 | 172.20.9.1 |
| SW3_Intranet (Vlan99) | 172.20.9.4 | 255.255.255.0 | 172.20.9.1 |
| SW_DMZ | 203.0.116.20/28 | 255.255.255.240 | 203.0.116.17 |
| DHCP_Server | 172.20.8.2 | 255.255.255.0 | 172.20.8.1 |
| Web_Server | 203.0.116.18 | 255.255.255.240 | 203.0.116.17 |
| DNS_Server | 203.0.116.19 | 255.255.255.240 | 203.0.116.17 |
| WLC1 (management) | 172.20.8.3 | 255.255.255.0 | 172.20.8.1 |
| LAP1 (estática) | 172.20.8.6 | 255.255.255.0 | 172.20.8.1 |
| Printer0 | 172.20.8.4 | 255.255.255.0 | 172.20.8.1 |
| Printer1 | 172.20.8.5 | 255.255.255.0 | 172.20.8.1 |
 
## 3.5 Direccionamiento final verificado de las PCs (DHCP)
 
| PC | VLAN | IP obtenida | Máscara | Gateway |
|---|---|---|---|---|
| PC1 | 35 | 172.20.0.2 | 255.255.252.0 | 172.20.0.1 |
| PC2 | 80 | 172.20.4.2 | 255.255.252.0 | 172.20.4.1 |
| PC3 | 35 | 172.20.0.3 | 255.255.252.0 | 172.20.0.1 |
| PC4 | 80 | 172.20.4.4 | 255.255.252.0 | 172.20.4.1 |
 
Lo verificamos con `ipconfig` en las cuatro PCs — todas coherentes con su VLAN de acceso. Tablet0 y Smartphone0 se conectan por la red inalámbrica (ver Página 7).