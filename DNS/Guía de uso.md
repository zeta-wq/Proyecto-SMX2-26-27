# Introducción al servicio
### ¿Qué es el DNS y el DHCP?


El DNS (Domain Name System) es el traductor que facilita a las personas buscar servidores con texto legible. El usuario introduce un dominio "google.com" y el servidor de resolución de DNS traduce el dominio introducido a una IP, la cual los servidores si entienden para comunicarse, existen diferentes tipos de servidores DNS.

- **Servidor raíz**: Contiene todos los TLD(Top Level Domain) que son los .com, .es, .uk...
- **Servidor TLD**: Este servidor contiene la dirección de un dominio con el TLD de ese servidor, por ejemplo, todos los servidores .com, están en el servidor TLD de .com
- **Servidor autoritativo**: Es el que tiene la información real de un dominio (los registros) y devuelve la IP al final de la resolución.
- **Servidor recursivo**: Es el que recibe tu petición para resolver un nombre, y desde ahí "pregunta" a los demás servidores hasta completar la resolución. O también pueden darte la respuesta si la tienen guardada en caché por otra resolución hecha hace poco tiempo.

# Nuestro servidor DNS y DHCP

Vamos a utilizar DNSMASQ una herramienta gratuita y ligera con DHCP y DNS en el mismo programa.
<img src=../imagenes/dnsmasq.png>
