Implementación de Redes SOHO y Servicios IPv4
Resumen
Este documento presenta el proceso de configuración y verificación de una red SOHO utilizando Cisco Packet Tracer. Se describe el diseño de la topología de red, la configuración de servicios como DHCP, DNS, HTTP y el protocolo de enrutamiento EIGRP. Finalmente, se verificó la conectividad y funcionamiento de la red implementada.

1. Introducción
En este laboratorio, se desarrolló una topología de red SOHO que incluye la creación de VLANs y la configuración de servicios como DHCP, DNS y HTTP. Se empleó el protocolo de enrutamiento EIGRP para gestionar el tráfico entre las diferentes subredes. El objetivo principal es garantizar que los dispositivos conectados a la red puedan comunicarse eficazmente y acceder a servicios distribuidos, como un servidor web personalizado.

2. Metodología
2.1 Diseño del esquema de direccionamiento IPv4
El diseño del esquema de direccionamiento se basó en las necesidades específicas de las VLANs, que incluyen 1022 hosts para las VLANs 20 y 40, y 254 hosts para las VLANs 55 y 99. La tabla de subneteo se diseñó siguiendo los principios de eficiencia en el uso de direcciones IP.

2.2 Configuración de la topología
La red se configuró utilizando Cisco Packet Tracer. Se implementaron routers Cisco 2811 y switches 2960, además de un Wireless LAN Controller (WLC) 3504 para la conectividad inalámbrica. Los dispositivos finales incluyeron PCs, laptops, impresoras y smartphones. A cada dispositivo se le asignó una dirección IP de acuerdo con la VLAN a la que pertenece, y se configuraron las interfaces de red con los comandos adecuados.

2.3 Configuración de servicios de red
DHCP se configuró para asignar dinámicamente direcciones IP en las VLANs 20 y 40. La VLAN 55 se configuró con direcciones IP estáticas para los servidores.
DNS se configuró para permitir la resolución de nombres de dominio. El servidor DNS gestionaba el dominio personalizado utilizado en el laboratorio.
HTTP se implementó en un servidor web para permitir que todos los dispositivos de la red accedieran a una página web personalizada.
2.4 Configuración de EIGRP
El protocolo de enrutamiento EIGRP se habilitó para gestionar el tráfico entre las diferentes subredes. Se configuró en los routers de la red con los siguientes comandos:

bash
Copy code
Router(config)# router eigrp 1
Router(config-router)# network 192.168.20.0
Router(config-router)# network 192.168.40.0
2.5 Verificación de la configuración
La verificación del funcionamiento de la red se llevó a cabo mediante pruebas de ping entre dispositivos de la misma VLAN y de VLANs diferentes. Además, se verificó que todos los dispositivos pudieran acceder a la página web alojada en el servidor HTTP a través del servidor DNS.

3. Resultados de Configuración y Verificación
3.1 Configuración de VLANs
Se crearon y configuraron las VLANs correspondientes utilizando los siguientes comandos:

bash
Copy code
Switch(config)# vlan 20
Switch(config-vlan)# name Guest
Switch(config)# vlan 40
Switch(config-vlan)# name Internal
Switch(config)# vlan 55
Switch(config-vlan)# name Server
Switch(config)# vlan 99
Switch(config-vlan)# name Native
3.2 Servicios DHCP y DNS
El servicio DHCP fue configurado para asignar direcciones IP en las VLANs 20 y 40 de forma dinámica, y DNS para gestionar la resolución de nombres de dominio:

bash
Copy code
Router(config)# ip dhcp pool VLAN20
Router(dhcp-config)# network 192.168.20.0 255.255.254.0
Router(dhcp-config)# dns-server 192.168.55.10
3.3 Verificación del enrutamiento EIGRP
El protocolo EIGRP fue verificado con éxito, asegurando la correcta conectividad entre las VLANs. Las pruebas de ping confirmaron la comunicación entre los dispositivos.

3.4 Pruebas de Conectividad
Las pruebas de conectividad mediante ping entre dispositivos de las mismas y diferentes VLANs mostraron resultados satisfactorios. Todos los dispositivos de la red pudieron acceder a la página web personalizada a través del servidor DNS.

4. Preguntas del Procedimiento
¿Se requiere asignación dinámica o estática? Se utilizó asignación dinámica mediante DHCP en las VLANs 20 y 40, mientras que en la VLAN 55 se usó asignación estática para los servidores.

¿Qué dispositivos deben tener acceso a la página web personalizada? Todos los dispositivos dentro de la red SOHO tienen acceso a la página web alojada en el servidor HTTP mediante el dominio configurado en el servidor DNS.

5. Retos Presentados
El principal reto fue asegurar la correcta interconectividad entre las VLANs. Inicialmente, hubo problemas en la configuración de EIGRP, los cuales fueron solucionados ajustando la configuración en los routers para incluir correctamente todas las redes.

6. Conclusiones
La red SOHO fue configurada con éxito y su funcionalidad fue verificada mediante pruebas de conectividad. La implementación de EIGRP garantizó la correcta gestión del tráfico entre las diferentes VLANs. Los servicios DHCP, DNS y HTTP funcionaron adecuadamente, permitiendo la asignación dinámica de direcciones IP y el acceso a la página web personalizada. Se recomienda mantener una documentación detallada de cada paso del proceso de configuración para facilitar futuras modificaciones.

7. Referencias
[1] J. M. Aranda, “Cisco Switch - Basic configuration,” Slides. Disponible en OneNote.
[2] C. E. Hernández, Notas de clase: Configuración de redes SOHO.