# Introducción al servicio
### ¿Qué es el DNS y el DHCP?


El DNS (Domain Name System) es el traductor que facilita a las personas buscar servidores con texto legible. El usuario introduce un dominio "google.com" y el servidor de resolución de DNS traduce el dominio introducido a una IP, la cual los servidores si entienden para comunicarse, existen diferentes tipos de servidores DNS.

- **Servidor raíz**: Contiene todos los TLD(Top Level Domain) que son los .com, .es, .uk...
- **Servidor TLD**: Este servidor contiene la dirección de un dominio con el TLD de ese servidor, por ejemplo, todos los servidores .com, están en el servidor TLD de .com
- **Servidor autoritativo**: Es el que tiene la información real de un dominio (los registros) y devuelve la IP al final de la resolución.
- **Servidor recursivo**: Es el que recibe tu petición para resolver un nombre, y desde ahí "pregunta" a los demás servidores hasta completar la resolución. O también pueden darte la respuesta si la tienen guardada en caché por otra resolución hecha hace poco tiempo.

# Nuestro servidor DNS y DHCP
Le asignaremos la IP 192.168.67.20 a este servidor.

Vamos a utilizar DNSMASQ una herramienta libre y ligera con DHCP y DNS en el mismo programa, también ofrece TFTP y arranque PXE, pensada para redes pequeñas y medianas.

El DNS dispone de cache para búsquedas recientes, para reducir tiempo de latencía.

Servidor DHCP IPv4 e IPv6 con reservas de MAC y configuración de la gateway y el DNS.

El servidor TFTP para transferir archivos ligeros y PXE para encender equipos por la red "netboot".
<br><div align=center><img src="../imagenes/dnsmasq.png" width="200"></div>

### Detalles de la maquina

Vamos a utilizar un Ubuntu server con 2 CPU y 4GB de ram. 

## Configuración de los servicios

Primero instalamos el dnsmasq con el siguiente comando
```bash
sudo apt install dnsmasq -y
```
Para hablilitar el servidor DHCP entramos en `/etc/dnsmasq.conf` y modifica con tu rango de IP.
```text
# Configuración del DHCP
dhcp-range=192.168.67.50,192.168.67.100,255.255.255.0,12h
````
Nuestra red cerrada con los servicios tendrá la IP será 192.168.67.0 y nuestro rango de IP será de .50 a .100, con la mascará 255.255.255.0, las otras dos redes, la del DMZ y la de backups serán la 192.168.68.0 y 192.168.69.0, con IP fijas.

Y para habilitar el servidor DNS en el mismo archivo escribimos nuestro servidor DNS, el dominio, los servidores externos, el cache y los registros de las 3 redes.
````bash
# DNS
listen-address=127.0.0.1
listen-address=192.168.67.20

domain=zetavision.local
local=/zetavision.local/

domain-needed
bogus-priv

# DNS externos
no-resolv
server=1.1.1.1
server=8.8.8.8

# CACHE
cache-size=10000


# REGISTROS DNS - LAN 67
host-record=dns.zetavision.local,192.168.67.20


# REGISTROS DNS - LAN 68
host-record=web.zetavision.local,192.168.68.10
host-record=database.zetavision.local,192.168.68.20
host-record=dmz.zetavision.local,192.168.68.30

````
