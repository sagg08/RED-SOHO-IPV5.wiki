## 6.1 Sitio web con dominio personalizado (punto 13)
 
| Integrante | Iniciales |
|---|---|
| Galarza Rueda, Juan Andrés | jagr |
| Gerena Gómez, Samuel Alejandro | sagg |
| Mahecha Pardo, Juan Felipe | jfmp |
 
**Dominio resultante:** `jagrsaggjfmp.net` → registro DNS tipo A → `203.0.116.18` (Web_Server).
 
Lo verificamos desde las cuatro PCs (PC1, PC2, PC3, PC4), cubriendo ambas VLANs de usuarios (35 y 80).
 
### Un hallazgo: fallo por defecto a HTTPS
 
Al escribir solo `jagrsaggjfmp.net` (sin protocolo) el navegador de Packet Tracer fallaba por timeout. Diagnosticamos paso a paso: ping al DNS_Server (responde), registro DNS correcto, servicio HTTP y HTTPS ambos en On en Web_Server, `http://203.0.116.18` carga sin problema, `http://jagrsaggjfmp.net` carga sin problema.
 
**La causa:** el navegador de Packet Tracer, cuando no se especifica protocolo, intenta conectar por HTTPS de una vez (el servidor tiene ambos servicios prendidos), y esa ruta falla, probablemente por no tener certificado configurado. La solución es escribir siempre `http://` explícito, tanto en las pruebas como en el video de sustentación.
 
## 6.2 Telnet (punto 11)
 
Verificado con éxito desde PC1 hacia los tres switches de la intranet y hacia R_SOHO, con VTY (`cisco`) y luego enable (`cisco123`):
 
- `telnet 172.20.9.2` (SW1_Intranet) — exitoso
- `telnet 172.20.9.3` (SW2_Intranet) — exitoso
- `telnet 172.20.9.4` (SW3_Intranet) — exitoso
- `telnet 172.20.9.1` (R_SOHO) — exitoso
Este punto había estado bloqueado por el cableado físico de PC1 (ver Página 10), lo resolvimos en esta sesión.
 
## 6.3 Comportamientos del simulador
 
**Inestabilidad inicial en ping (60% de éxito):** vimos pérdidas del 25% al 100% en los primeros intentos de ping entre PCs de distintas VLANs, y también en ping directo entre switches desde la CLI. El patrón (`..!!!` — se pierden los primeros dos paquetes, los siguientes tres llegan bien) es consistente, no es pérdida aleatoria. Ya estaba reportado en las notas originales del equipo antes de esta sesión, con el mismo número exacto — lo que confirma que no lo causaron los cambios de esta sesión.
 
Lo interpretamos como un comportamiento propio del motor de simulación, al recalcular tablas internas (ARP, STP) después de periodos de inactividad de un flujo específico. VLANs, troncales, STP y tablas MAC ya están verificadas como correctas por otros medios.
 
**Recomendación práctica:** para las capturas de evidencia, corran cada ping dos veces y usen la segunda tanda, donde se estabiliza en 100%.
 
**Fallo de navegación sin protocolo explícito:** ver 6.1.