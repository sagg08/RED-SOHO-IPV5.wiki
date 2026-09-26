## 10.1 Conectividad intermitente de Telnet/ping en PC1
El cable de PC1 estaba en el puerto RS232 (consola serial) en vez de FastEthernet0. Lo solucionamos recreando el cable como Copper Straight-Through al puerto correcto. El mismo tipo de error se repitió con PC4 (tarjeta de red incorrecta), y lo resolvimos reemplazando el módulo físico por un PT-HOST-NM-1CFE.
 
## 10.2 EtherChannel: construcción, depuración extensa y reversión
Armamos un EtherChannel (LACP) con dos cables por par de switches, como ejercicio adicional. En el camino se nos presentaron varios problemas encadenados, cada uno diagnosticado y corregido: mismatch de duplex/velocidad entre puertos del mismo canal, discrepancia de VLANs permitidas entre puertos del mismo canal (error `%EC-5-CANNOT_BUNDLE2`), cables conectados a puertos distintos de los planeados (lo detectamos comparando `show cdp neighbors` contra la tabla planeada), y un enlace SW1–SW3 con flapping continuo que resolvimos con un recorrido físico alternativo. Al confirmar que la Figura 1 pide un único enlace troncal por par de switches, revertimos todo el EtherChannel.
 
Aunque no forma parte de la entrega final, este proceso nos sirvió para practicar a fondo el diagnóstico de LACP, STP en topologías redundantes, y las particularidades del cableado en Packet Tracer (Cross-Over vs. Straight-Through en recorridos por patch panels).
 
## 10.3 Reconexión de impresoras borradas accidentalmente
Printer0 y Printer1 se borraron por error, así que las recreamos con IP en VLAN 40 (172.20.8.4 y .5) y las reconectamos a sus wall mounts, confirmando estado `connected` en SW2 Fa0/6 y SW3 Fa0/7.
 
## 10.4 Red inalámbrica sin resolver
Ver Página 7 completa — junto con el EtherChannel, fue el reto más grande que enfrentamos.
 
## 10.5 Comportamientos del simulador que parecían errores
Ver Página 6.3 — la inestabilidad inicial de ping y el fallo de navegación sin protocolo explícito los interpretamos al principio como posibles errores de configuración, hasta que un diagnóstico sistemático (aislando cada capa: DHCP, DNS, HTTP, conectividad) confirmó que eran comportamientos reproducibles del propio Packet Tracer.
 