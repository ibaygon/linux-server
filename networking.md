# Redes TCP/IP, DNS y DHCP

## Conceptos básicos

Una **dirección IP** identifica un dispositivo en la red. En IPv4 son cuatro octetos separados por puntos: 192.168.1.10.

La **máscara de subred** define qué parte de la IP es la red y qué parte es el host. Una máscara /24 (255.255.255.0) significa que los primeros 24 bits son la red y los últimos 8 identifican el host dentro de ella.

La **puerta de enlace** (gateway) es el router que conecta la red local con el exterior. Todo el tráfico hacia IPs fuera de la subred se envía a la gateway.

## Resolución DNS

El proceso de resolución DNS sigue estos pasos: el cliente pregunta al resolver local, que consulta al servidor raíz, que redirige al servidor TLD (.com, .es), que redirige al servidor autoritativo del dominio, que devuelve la IP.

Un servidor **recursivo** hace todo el trabajo de consultar la cadena de servidores por cuenta del cliente. Un servidor **autoritativo** es el que tiene la respuesta final para un dominio concreto.

## Protocolo DHCP

El proceso de concesión DHCP usa cuatro mensajes:
1. **DISCOVER** — el cliente manda un broadcast buscando servidores DHCP
2. **OFFER** — el servidor responde ofreciendo una IP disponible
3. **REQUEST** — el cliente acepta la oferta y la solicita formalmente
4. **ACK** — el servidor confirma la concesión con IP, máscara, gateway y DNS

## Comandos de diagnóstico

```bash
ip addr show              # interfaces y direcciones IP
ip route show             # tabla de enrutamiento
ping 8.8.8.8              # comprueba conectividad
traceroute 8.8.8.8        # traza la ruta hasta el destino
dig google.com            # consulta DNS detallada
nslookup google.com       # resolución DNS simple
ss -tuln                  # puertos abiertos
curl -I https://google.com # cabeceras HTTP
```