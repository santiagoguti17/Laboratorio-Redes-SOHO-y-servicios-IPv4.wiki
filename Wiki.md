# **Implementación de Redes SOHO y Servicios IPv4**
## **Resumen**
El laboratorio de Redes SOHO y Servicios IPv4 tiene como objetivo fortalecer los conocimientos sobre redes LAN, WLAN, VLAN, IPv4 y subneteo. En este ejercicio, tuvimos que construir y configurar una red SOHO utilizando tecnologías LAN y WLAN, con interconexión WAN e IPv4, emulada en Cisco Packet Tracer. Se configuraron servicios esenciales como DHCP, DNS y NAT, además de implementar un protocolo de enrutamiento dinámico, EIGRP, para el enrutamiento de paquetes IP entre las redes WAN.

La topología de la red incluyó múltiples VLANs para gestionar hasta 1022 dispositivos en las VLAN 20 y 40, y 254 dispositivos en las VLAN 55 y 99. Se configuró un servicio de navegación HTTP para acceder a una página web personalizada a través de un servidor DNS y se analizaron los flujos de datos utilizando el simulador de Cisco Packet Tracer.

Durante el proceso, se configuraron y verificaron las VLANs, la asignación de direcciones IP mediante DHCP, el enrutamiento dinámico con EIGRP, y la conectividad entre dispositivos de la misma y diferentes VLANs. Finalmente, se documentaron los resultados, los retos encontrados durante el desarrollo del laboratorio, y las conclusiones obtenidas.

## **1. Introducción**
En el contexto de las redes empresariales y domésticas de pequeña oficina u oficina en casa (SOHO), es fundamental diseñar e implementar infraestructuras de red que soporten servicios básicos y avanzados de comunicación de datos. El presente laboratorio tiene como objetivo consolidar los conocimientos relacionados con la construcción y configuración de redes SOHO, utilizando tecnologías LAN, WLAN y WAN, interconectadas a través de la pila de protocolos IPv4 [1].

El laboratorio se desarrolló utilizando el simulador Cisco Packet Tracer, que permite emular la topología física y lógica de la red, así como configurar los dispositivos de red como switches, routers, controladores inalámbricos, puntos de acceso y dispositivos terminales. Las redes implementadas están basadas en el protocolo de enrutamiento EIGRP para la distribución y administración del tráfico IP, asegurando conectividad eficiente entre las diversas subredes.

El ejercicio plantea el desarrollo de una topología de red que incluye múltiples VLANs (Virtual LANs), cada una con diferentes requerimientos de capacidad. En particular, las VLANs 20 y 40 requieren admitir hasta 1022 dispositivos cada una, mientras que las VLANs 55 y 99 están destinadas a un máximo de 254 dispositivos cada una. A cada VLAN se le asignó un esquema de direccionamiento IPv4 adecuado, y se implementaron servicios esenciales como DHCP, DNS, y HTTP, junto con la traducción de direcciones de red (NAT) para la gestión de las conexiones a internet.

El protocolo de enrutamiento EIGRP se seleccionó por su capacidad para optimizar el enrutamiento en redes de tamaño mediano a grande, como las que típicamente se encuentran en entornos SOHO. El enrutamiento dinámico garantiza que los paquetes IP sean correctamente encaminados entre las distintas VLANs y redes externas, sin necesidad de configuraciones estáticas de rutas [2].

Finalmente, se configuró un servidor web accesible a través de un nombre de dominio gestionado por un servidor DNS dentro de la red SOHO. Este servicio de navegación basado en HTTP permite a todos los usuarios de la red acceder a una página web personalizada, simulando un entorno empresarial básico donde los servicios de red se integran de manera fluida.

La implementación de esta topología y sus servicios busca no solo afianzar los conceptos teóricos, sino también permitir la realización de pruebas y verificación el comportamiento del flujo de datos en tiempo real, mediante el uso de herramientas como simuladores de tráfico y análisis de paquetes de red.

## **2. Metodología**

### 2.1 Diseño del Esquema de Direccionamiento 
El diseño de direccionamiento IPv4 se basó en los requisitos de cada VLAN, garantizando suficiente capacidad para los hosts de cada red. Para cumplir con estos requisitos, se utilizaron diferentes tamaños de subredes. Las VLAN 20 y 40, que requieren soporte para hasta 1022 hosts, se configuraron con máscaras de subred /22, mientras que las VLAN 55 y 99, con una capacidad máxima de 254 hosts, se configuraron con máscaras de subred /24 [3].

La siguiente tabla resume el esquema de direccionamiento utilizado para cada VLAN, incluidas las direcciones de red, direcciones de broadcast, y las primeras direcciones IP utilizables en cada subred.

**Tabla de subneteo**

![subneteo](https://github.com/santiagoguti17/Laboratorio-Redes-SOHO-y-servicios-IPv4/blob/main/imagenes/subneteo.png)

**Información de direcciones IP de las VLANs de cada switch**

**Switch 1**

![sw1](https://github.com/santiagoguti17/Laboratorio-Redes-SOHO-y-servicios-IPv4/blob/main/imagenes/sw1-vlans.png)

**Switch 2**

![sw2](https://github.com/santiagoguti17/Laboratorio-Redes-SOHO-y-servicios-IPv4/blob/main/imagenes/sw2-vlans.png)

**Switch 3**

![sw3](https://github.com/santiagoguti17/Laboratorio-Redes-SOHO-y-servicios-IPv4/blob/main/imagenes/sw3-vlans.png)

**Switch 4**

![sw4](https://github.com/santiagoguti17/Laboratorio-Redes-SOHO-y-servicios-IPv4/blob/main/imagenes/sw4-vlans.png)


### 2.2 Configuración de la Topología de Red
La topología de red fue configurada en Cisco Packet Tracer siguiendo las especificaciones del laboratorio para una red SOHO, la cual incluye interconexiones WAN e IPv4. La configuración empleó diversos dispositivos, entre ellos routers Cisco Serie 2811, switches Cisco 2960, un controlador inalámbrico (WLC) modelo 3504, y un punto de acceso inalámbrico 3702i [2]. La siguiente imagen muestra la topología general de la red :

**Imagen de topología**

![topología](https://github.com/santiagoguti17/Laboratorio-Redes-SOHO-y-servicios-IPv4/blob/main/imagenes/topologia.png)


**Dispositivos y Conexiones**

**Routers:**

Se utilizaron routers Cisco 2811 en las ubicaciones R-SOHO y R-Servers, así como en las conexiones con el ISP.
Los routers están conectados entre sí mediante enlaces WAN simulados en Cisco Packet Tracer. La configuración incluyó el protocolo EIGRP como enrutamiento dinámico para la gestión eficiente del tráfico entre las diferentes subredes [2].

Switches:

Se emplearon switches Cisco 2960 para manejar las conexiones locales en las oficinas. Estos switches fueron configurados con las respectivas VLANs [4]: 

VLAN 20 (Guest), VLAN 40 (Internal), VLAN 55 (Server), y VLAN 99 (Native).
Las conexiones entre los switches y los dispositivos terminales (PCs, laptops, impresoras, etc.) se realizaron utilizando puertos Ethernet.
Controlador Inalámbrico y Punto de Acceso:

El Wireless LAN Controller (WLC) modelo 3504 fue configurado para gestionar la conectividad inalámbrica en la red, permitiendo la conexión de dispositivos móviles como smartphones y laptops.
El Access Point 3702i se integró con el WLC para proporcionar acceso a los dispositivos inalámbricos, dentro de las VLANs correspondientes.

Servicios de Red:

Se implementaron servicios esenciales como DHCP y DNS en el servidor dedicado para la gestión centralizada de direcciones IP y la resolución de nombres de dominio dentro de la red.
El servicio HTTP fue configurado en el servidor web (ServerWEB) para permitir el acceso a una página web personalizada, tal como se requería en el laboratorio.

**Configuración de las VLANs**

Cada switch fue configurado con las VLANs correspondientes, como se muestra a continuación:

* VLAN 20: Asignada a dispositivos de invitados (PC1-PC3, Smartphone).
* VLAN 40: Utilizada para dispositivos internos como laptops y tablets.
* VLAN 55: Destinada a servidores y dispositivos de TI (impresoras).
* VLAN 99: Configurada como VLAN nativa para el tráfico de administración.

La configuración de las VLANs en los switches se realizó con los siguientes comandos (ejemplo para dar accesso a VLAN 20):

```
Switch(config)# vlan 20
Switch(config-vlan)# name Guest
Switch(config)# interface range fa0/1-3
Switch(config-if-range)# switchport mode access
Switch(config-if-range)# switchport access vlan 20
```
(Ejemplo para establecer interfaz como troncal)
```
Switch(config)# interface fa0/5
Switch(config-if)# switchport mode trunk
Switch(config-if)# switchport trunk vlan 20,40,55,99
```

### 2.3 Configuración de Servicios de Red

**2.3.1 Configuración del Servicio DHCP**

El servicio DHCP se configuró en el servidor para asignar dinámicamente direcciones IP a los dispositivos en las VLANs 20, 40, 55 y 99. Se configuraron cuatro "pools" diferentes de direcciones IP, uno para cada VLAN, con los siguientes parámetros [2]:

**Configuración DHCP**

![DHCP](https://github.com/santiagoguti17/Laboratorio-Redes-SOHO-y-servicios-IPv4/blob/main/imagenes/DHCP%20config.png)

**2.3.2 Configuración del Servicio DNS**

El servidor DNS fue configurado para resolver nombres de dominio internos, permitiendo a los dispositivos en la red SOHO acceder a servicios mediante nombres en lugar de direcciones IP. Se añadió una entrada DNS para resolver el dominio personalizado [4].

**Configuración DNS**

![DNS](https://github.com/santiagoguti17/Laboratorio-Redes-SOHO-y-servicios-IPv4/blob/main/imagenes/DNS%20config.png)

**2.3.3 Configuración del Servicio HTTP**

El servicio HTTP fue habilitado en el servidor web para alojar una página web personalizada a la que pueden acceder todos los dispositivos de la red a través del dominio gestionado por el servidor DNS. Se configuró para aceptar conexiones en el puerto 80, que es el puerto estándar para tráfico HTTP [3].

**Configuración HTTP**

![HTTP](https://github.com/santiagoguti17/Laboratorio-Redes-SOHO-y-servicios-IPv4/blob/main/imagenes/HTTP%20config.png)

### 2.4 Configuración de EIGRP

El protocolo EIGRP fue implementado en todos los routers de la red para gestionar el enrutamiento dinámico entre las diferentes redes y VLANs. La configuración se realizó en cada router con las redes correspondientes a las interfaces conectadas, permitiendo el intercambio eficiente de rutas entre los routers de la red SOHO y la red externa a través del ISP [2].

A continuación se presenta la configuración de EIGRP para cada uno de los routers en la topología.

**2.4.1 Configuración del Router R_SOHO**

El router R-SOHO fue configurado para intercambiar rutas con el resto de la red a través del protocolo EIGRP, permitiendo el enrutamiento entre las VLANs locales (VLAN 20, VLAN 40, VLAN 55, y VLAN 99) y las redes externas conectadas a través del ISP [2].

Configuración de EIGRP en R_SOHO:

```
router eigrp 100
network 172.22.0.0 0.0.3.255
network 172.22.4.0 0.0.3.255
network 172.22.9.0 0.0.0.255
network 172.22.8.0 0.0.0.255
network 200.190.6.0
```

**2.4.2 Configuración del Router ISP_BOG** 

El router R-ISP-BOG gestiona la conexión hacia la red ISP, y fue configurado para intercambiar rutas tanto internas como externas, utilizando las siguientes redes [2]:

Configuración de EIGRP en R_ISP_BOG:

```
router eigrp 100
network 200.190.6.0
network 11.31.11.0 0.0.0.3
```

**2.4.3 Configuración del Router R_ISP_NET**

El router R-ISP-NET se encarga de gestionar la red en el lado del ISP. Su configuración incluye redes internas y de enlace hacia otros routers del ISP [2]:

Configuración de EIGRP en R_ISP_NET:

```
router eigrp 100
network 11.31.11.0 0.0.0.3
network 11.31.11.4 0.0.0.3
```

**2.4.4 Configuración del Router R_Servers**

El router R-Servers conecta la red SOHO con los servidores de DNS y Web. Su configuración EIGRP permite la propagación de rutas dentro del segmento de servidores [2]:

Configuración de EIGRP en R-Servers:

```
router eigrp 100
network 11.31.11.8 0.0.0.3
network 161.130.7.0 0.0.0.255
```

**2.4.5 Configuración del Router ISP_TX**

El router R-TX conecta varias subredes internas y externas. Se configuraron las redes correspondientes para permitir la comunicación fluida entre todos los routers y dispositivos conectados [2][4]:

Configuración de EIGRP en R-TX:

```
router eigrp 100
network 11.31.11.4 0.0.0.3
network 11.31.11.8 0.0.0.3
```

## 3. Resultados de Configuración y Verificación

### 3.1 Configuración de VLANs

Una vez configuradas las VLANs en los switches, es crucial verificar que la segmentación del tráfico se ha implementado correctamente. Esto se puede hacer con los siguientes comandos [2][4]:

**3.1.1 Comandos para Verificar la Configuración de VLANs en los Switches**

**Mostrar las VLANs Configuradas en el Switch**

Este comando lista todas las VLANs configuradas en el switch, junto con los puertos asignados a cada VLAN [1].

```
Switch# show vlan brief
```
Este comando te permitirá ver si las VLANs 20, 40, 55 y 99 están correctamente configuradas y si los puertos están asociados a la VLAN correcta.

**Verificar las Interfaces Trunk (Enlaces entre Switches)**

Este comando muestra el estado de los enlaces trunk, que son esenciales para permitir el tráfico entre VLANs a través de diferentes switches.

```
Switch# show interfaces trunk
```

El comando permite verificar si los enlaces trunk están permitiendo el tráfico de todas las VLANs necesarias (20, 40, 55, 99).

**Verificar la Tabla de Enrutamiento de VLANs (VTP)**

Si estás usando el protocolo de VTP (VLAN Trunking Protocol) para administrar las VLANs en toda la red, este comando te ayudará a verificar el estado.

```
Switch# show vtp status
```

**Verificar los Puertos Asignados a una VLAN Específica**

Si se desea verificar qué puertos están asignados a una VLAN específica (por ejemplo, VLAN 20), puedes utilizar el siguiente comando.

```
Switch# show vlan id 20
```

**3.1.2 Comandos para Verificar la Conectividad entre VLANs**

**Comprobar la Conectividad de los Dispositivos dentro de la Misma VLAN**

Se ejecuta un ping entre dos dispositivos que pertenezcan a la misma VLAN. Este comando debe ejecutarse desde un dispositivo conectado a la red [3]:

```
PC> ping 172.22.0.x
```

Si los dispositivos responden, significa que están correctamente configurados dentro de la misma VLAN.

**Comprobar la Conectividad entre Dispositivos de Diferentes VLANs**

Para verificar la conectividad entre VLANs, también se puede usar el comando ping entre dispositivos que estén en VLANs distintas, siempre que se haya configurado el enrutamiento inter-VLAN correctamente [4].

```
PC> ping 172.22.4.x
```

**Verificar la Configuración de Enrutamiento entre VLANs en el Router**

En caso de que se tenga un router configurado para enrutamiento inter-VLAN, puedes verificar su configuración con este comando:

```
Router# show ip route
```

**3.1.3 Comando para Verificar el Estado del Protocolo STP (Spanning Tree Protocol)**

El protocolo STP es crucial para prevenir bucles en la red. Para verificar el estado del STP y asegurarte de que está configurado correctamente en los switches [4]:

```
Switch# show spanning-tree
```

Este comando permitirá verificar si el protocolo STP está activo y qué switch ha sido elegido como bridge root (puente raíz) en la red.

### 3.2 Verificación de Servicios DHCP y DNS

**3.2.1 Verificación del Servicio DHCP**

El servicio DHCP asigna direcciones IP dinámicamente a los dispositivos en las diferentes VLANs. Para verificar que el servicio esté funcionando correctamente, se pueden realizar las siguientes verificaciones [3]:

**Verificar la asignación de direcciones IP a los dispositivos**

En un dispositivo cliente (como un PC o laptop), se puede verificar si ha recibido correctamente una dirección IP del servidor DHCP con el comando:

```
PC> ipconfig
```

Este comando debe mostrar una dirección IP válida dentro del rango asignado a la VLAN correspondiente, junto con la puerta de enlace y el servidor DNS.

**Comprobar los "bindings" de DHCP en el servidor**

En el servidor DHCP, puedes verificar qué direcciones IP han sido asignadas a los dispositivos conectados mediante el siguiente comando:

```
Server# show ip dhcp binding
```

Esto te permitirá ver las direcciones IP asignadas y las direcciones MAC de los dispositivos a los que se les ha proporcionado una IP.

**Ping a la puerta de enlace predeterminada**

Una vez que el cliente ha recibido una dirección IP, se debe verificar la conectividad con la puerta de enlace predeterminada para asegurarse de que el DHCP ha proporcionado la configuración de red correcta [3].

```
PC> ping 172.22.x.1
```

**3.2.2 Verificación del Servicio DNS**

El servicio DNS se utiliza para la resolución de nombres de dominio en la red. Para asegurarse de que el servidor DNS está funcionando correctamente, se realiza las siguientes verificaciones [3]:

**Verificar la configuración del DNS en el cliente**

En un dispositivo cliente, se verifica si la configuración DNS ha sido recibida correctamente a través del DHCP con el comando [5]:

```
PC> ipconfig /all
```

El campo "Servidor DNS" debe mostrar la dirección IP del servidor DNS configurado en la red.

**Probar la resolución de nombres de dominio**

Desde un dispositivo cliente, se puede usar el comando nslookup para verificar si el servidor DNS está resolviendo correctamente los nombres de dominio.

```
PC> nslookup lusara.net
```

Si el comando retorna la dirección IP correspondiente al dominio, significa que el servicio DNS está funcionando correctamente [4].

**Ping a un nombre de dominio**

Para verificar la conectividad y la correcta resolución de nombres, se realiza un ping a un nombre de dominio configurado en el servidor DNS [4].

```
PC> ping lusara.net
```

**3.2.3 Verificación del Servicio HTTP**

El servicio HTTP proporciona acceso a una página web alojada en el servidor web. Para verificar que el servicio HTTP esté funcionando correctamente, realizamos las siguientes verificaciones [4]:

**Acceder al servidor web desde un navegador**

Desde un dispositivo cliente, intenta acceder a la página web alojada en el servidor utilizando un navegador web y el nombre de dominio configurado (o la dirección IP del servidor).

```
URL: http://lusara.net
```

Si la página web carga correctamente, el servicio HTTP está funcionando.

**Verificar la conectividad con el servidor web**

Realiza un ping al servidor web desde un cliente para verificar que el cliente puede conectarse al servidor.

```
PC> ping 172.22.8.100
 ```
**Verificar el estado del servicio HTTP en el servidor**

En el servidor web, se puede verificar si el servicio HTTP está activo y corriendo con el siguiente comando (o desde la interfaz de Packet Tracer) [5]:

```
Server# show service http
```

### 3.3 Verificación del Enrutamiento EIGRP

El protocolo EIGRP se configuró en todos los routers de la red SOHO para facilitar el enrutamiento dinámico entre las VLANs y otras redes conectadas al ISP. Para asegurarnos de que el enrutamiento EIGRP está funcionando correctamente, realizaremos las siguientes dos verificaciones [2]:

**3.3.1 Verificación de las Vecindades EIGRP**

El primer paso es asegurarse de que los routers EIGRP han establecido vecindades con los routers vecinos. Esto significa que los routers pueden intercambiar rutas entre sí. Puedes usar el siguiente comando para verificar el estado de las vecindades [2]:

```
Router# show ip eigrp neighbors
```

Este comando mostrará una lista de los routers vecinos con los que se ha establecido una relación EIGRP. Si ves los vecinos esperados, significa que EIGRP está funcionando correctamente y que los routers están intercambiando rutas [2].

**3.3.2 Verificación de la Tabla de Rutas**

Una vez confirmada la vecindad EIGRP, es importante verificar que las rutas aprendidas a través de EIGRP han sido correctamente añadidas a la tabla de enrutamiento del router. Para ello, utilizamos el siguiente comando [2]:

```
Router# show ip route eigrp
```

Este comando mostrará todas las rutas que el router ha aprendido a través de EIGRP. Si las redes de todas las VLANs y otras redes externas están presentes en la tabla de rutas, esto confirma que EIGRP está funcionando y que los routers están encaminando el tráfico correctamente.

### 3.4 Pruebas de Conectividad

El objetivo de las pruebas de conectividad es verificar que los dispositivos dentro de la red puedan comunicarse entre sí, tanto dentro de la misma VLAN como entre diferentes VLANs. Estas pruebas aseguran que la configuración de las VLANs y el enrutamiento inter-VLAN a través de EIGRP se han implementado correctamente [5].

**3.4.1 Pruebas de Conectividad dentro de la misma VLAN**

Para verificar la conectividad entre dispositivos que pertenecen a la misma VLAN, se puede utilizar el comando ping. Esta prueba asegura que los dispositivos dentro de una misma VLAN pueden comunicarse directamente sin problemas.

**Comando**

Desde un dispositivo conectado a una VLAN, realiza un ping a otro dispositivo dentro de la misma VLAN. Por ejemplo, si tienes dos PCs en la VLAN 20:

```
PC1> ping 172.22.0.10
```

**Resultado esperado**

Si el ping es exitoso, significa que los dispositivos dentro de la VLAN 20 están correctamente configurados y pueden comunicarse entre sí.

**Justificación**

Este tipo de prueba asegura que los switches han configurado correctamente las VLANs y que no hay problemas de conectividad en la capa 2 (enlace de datos).

**3.4.2 Pruebas de Conectividad entre VLANs (Inter-VLAN Routing)**

Para verificar la conectividad entre dispositivos de diferentes VLANs, es necesario comprobar que el enrutamiento inter-VLAN está funcionando correctamente. Esto se hace mediante un ping entre dispositivos en VLANs diferentes, lo cual requiere que el enrutamiento a nivel de capa 3 (enrutamiento) esté correctamente configurado [5].

**Comando**

Desde un dispositivo en una VLAN, realiza un ping a un dispositivo en otra VLAN. Por ejemplo, realiza un ping desde un PC en la VLAN 20 a un PC en la VLAN 40:

```
PC1> ping 172.22.4.10
```

Resultado esperado: Si el ping es exitoso, significa que el enrutamiento inter-VLAN está funcionando correctamente, lo que confirma que los dispositivos en diferentes VLANs pueden comunicarse a través del router.

**Justificación**

Esta prueba asegura que el enrutamiento inter-VLAN (a través de EIGRP en este caso) está configurado correctamente y que los dispositivos en diferentes segmentos de red pueden comunicarse sin problemas[4].

## 4. Respuestas a las Preguntas del Procedimiento

**1. Evalúe y configure los servicios de red requeridos para la asignación eficiente del esquema de direccionamiento desarrollado. ¿Se requiere asignación dinámica y/o estática? ¿Dónde? ¿Traducción de direcciones de forma dinámica y/o estático y/o por puertos? ¿En qué terminales se deben configurar los servicios requeridos?**

* Asignación dinámica: Se implementa en las VLANs 20 (Guest), 40 (Internal) y 55 (Servers) para facilitar la gestión de direcciones IP mediante el servicio DHCP. Esto permite que los dispositivos conectados reciban automáticamente una dirección IP, así como las configuraciones de DNS y gateway [5].

* Asignación estática: Se utiliza para dispositivos críticos como los routers y los servidores (DNS, HTTP, DHCP) que requieren direcciones IP fijas para garantizar la estabilidad y el fácil acceso a sus servicios. Estos dispositivos necesitan direcciones IP estáticas debido a su papel clave en la infraestructura de red [5].

* Traducción de direcciones (NAT): La traducción de direcciones se realiza de forma dinámica en el router R-SOHO, utilizando NAT para permitir que los dispositivos de la red SOHO accedan a Internet. Las direcciones IP privadas internas se traducen a una única dirección pública proporcionada por el ISP[5].

Los servicios de DHCP, DNS, y NAT están configurados en el servidor dentro de la VLAN 55 (Servers), y el router R-SOHO maneja la traducción de direcciones y el enrutamiento inter-VLAN.

**2. Realice la asignación eficiente del esquema de direccionamiento desarrollado (tabla de direccionamiento). Verifique que se haya asignado correctamente las direcciones IP a cada uno de las interfaces de red de nodos terminales e intermedios. ¿Qué comando TCP/IP debe utilizar? Capture la verificación realizada.**

Para verificar que los dispositivos han recibido las direcciones IP correctamente a través del servicio DHCP, puedes utilizar el siguiente comando en los clientes (PCs, laptops):

```
PC> ipconfig
```

Este comando muestra la dirección IP, la máscara de subred, la puerta de enlace y el servidor DNS asignado.

**Imagen de confirmación**

![ipconfig PC1](https://github.com/santiagoguti17/Laboratorio-Redes-SOHO-y-servicios-IPv4/blob/main/imagenes/IPconfig%20de%20PC1.png)

**3. Verifique que se hayan creado y configurado correctamente las VLANs. ¿Qué comando CISCO debe utilizar? Capture la verificación realizada.**

El comando para verificar la correcta creación y configuración de las VLANs en un switch es:

```
Switch# show vlan brief
```

Este comando lista las VLANs configuradas y los puertos asignados a cada una.

**Imagen de confirmación del Switch 1**

![show vlan brief](https://github.com/santiagoguti17/Laboratorio-Redes-SOHO-y-servicios-IPv4/blob/main/imagenes/switch%20brief.png)

**4. Verifique que haya conectividad entre las PCs y dispositivos móviles pertenecientes a la misma VLAN. ¿Qué comandos TCP/IP debe utilizar? ¿Los PCs y dispositivos móviles tienen conectividad con su puerta de enlace? ¿Por qué? ¿Existe conectividad entre PCs pertenecientes a VLAN distintas? ¿Por qué? Capture la verificación realizada.**

Para verificar la conectividad entre los dispositivos de la misma VLAN, se utiliza el siguiente comando:

```
PC> ping [IP del otro dispositivo en la misma VLAN]
```

Para verificar la conectividad con la puerta de enlace:

```
PC> ping [IP de la puerta de enlace]
```

Para verificar la conectividad entre VLANs, se realiza un ping entre dispositivos de diferentes VLANs:

```
PC> ping [IP de un dispositivo en otra VLAN]
```

**Conectividad en la misma VLAN**

Si los dispositivos en la misma VLAN responden al ping, significa que la segmentación de red funciona correctamente y el tráfico dentro de la VLAN no está bloqueado [5].

**Conectividad entre VLANs**

Si los dispositivos en diferentes VLANs responden al ping, significa que el enrutamiento inter-VLAN está configurado correctamente y los dispositivos pueden comunicarse entre sí a través del router [5].

**Imagen de confirmación ping al mismo VLAN del PC1 al PC2**

![ping mismo VLAN](https://github.com/santiagoguti17/Laboratorio-Redes-SOHO-y-servicios-IPv4/blob/main/imagenes/ping%20PC1%20misma%20VLAN%20.png)

**Imagen de confirmación ping al diferente VLAN del PC1 al serverDNS**

![ping distinto VLAN](https://github.com/santiagoguti17/Laboratorio-Redes-SOHO-y-servicios-IPv4/blob/main/imagenes/ping%20PC1%20otra%20VLAN.png)

**5. Verifique que sea posible hacer Telnet desde un PC a los demás switches y al router R-SOHO. ¿Qué comando TCP/IP debe utilizar? Capture la verificación realizada.**

Para verificar que el acceso Telnet está disponible en los switches y routers, puedes utilizar el siguiente comando desde un PC [5]:

```
PC> telnet [IP del switch o router]
```

Si se establece la conexión, significa que Telnet está habilitado y que la autenticación ha sido correcta [5].

**Imagen de confirmación del telnet**

![telnet router SOHO](https://github.com/santiagoguti17/Laboratorio-Redes-SOHO-y-servicios-IPv4/blob/main/imagenes/telnet.png)

**6. Evalúe y configure el protocolo de enrutamiento en las interfaces de red que se requieran. Anexe la evidencia de configuración. ¿En qué interfaces se deben configurar OSPF o EIGRP (no RIP)?**

El protocolo de enrutamiento utilizado en este laboratorio fue EIGRP. Las interfaces que deben ser configuradas con EIGRP son aquellas que están conectadas a subredes internas y enlaces con routers vecinos. La configuración del protocolo de enrutamiento en el router R-SOHO fue:

```
router eigrp 100
network 172.22.0.0 0.0.3.255
network 172.22.4.0 0.0.3.255
network 172.22.8.0 0.0.0.255
network 172.22.9.0 0.0.0.255
network 200.190.6.0
```

**Imagen de confirmación en cisco de EIGRP del router R_SOHO**

![EIGRP](https://github.com/santiagoguti17/Laboratorio-Redes-SOHO-y-servicios-IPv4/blob/main/imagenes/R-SOHO.png)

**7. Todos los usuarios de la red SOHO deben tener acceso a la página web personalizada alojada en el Servidor Web. Las conexiones HTTP se deben realizar desde el puerto 80 y el nombre de dominio será gestionado por el servidor DNS. Este nombre debe tener el siguiente formato: Iniciales_nombres_estudiantes.net (e.g., jmalk.net). Valide que todos los usuarios accedan a la página web. Capture la validación realizada.**
**Para verificar que los usuarios tienen acceso a la página web alojada en el servidor web, puedes utilizar un navegador web en cualquier dispositivo dentro de la red y acceder a la URL:**

```
http://[nombre_de_dominio].net
```

Si la página web se carga correctamente, significa que el servidor DNS está resolviendo correctamente el nombre de dominio y el servidor web está respondiendo a las solicitudes HTTP en el puerto 80 [5].

**Imagen de confirmación de la pagina web**

![pagina web](https://github.com/santiagoguti17/Laboratorio-Redes-SOHO-y-servicios-IPv4/blob/main/imagenes/pagina%20web.png)

**4.1 Preguntas sobre diseño estructurado**

**1. ¿Cuántas subredes necesitas?**

Se requieren cuatro subredes, una para cada VLAN:

* VLAN 20: Dispositivos invitados.
* VLAN 40: Dispositivos internos.
* VLAN 55: Servidores y dispositivos TI.
* VLAN 99: VLAN nativa para administración.

**2. ¿Cuántos dispositivos/hosts necesita cada subred?**

* VLAN 20: 1022 hosts.
* VLAN 40: 1022 hosts.
* VLAN 55: 254 hosts.
* VLAN 99: 254 hosts.

**3. ¿Qué dispositivos/interfaces forman parte de la subred?**

* VLAN 20: PCs y smartphones de invitados.
* VLAN 40: Laptops, tablets y otros dispositivos internos de los empleados.
* VLAN 55: Servidores DNS, HTTP, DHCP y dispositivos de TI como impresoras.
* VLAN 99: Switches y otros dispositivos de administración.

**4. ¿Qué partes de tu red usan direcciones privadas y cuáles usan públicas?**

* Direcciones privadas: Todas las subredes dentro de la red SOHO (VLANs 20, 40, 55 y 99) utilizan direcciones privadas del rango 172.22.x.x [5].
* Direcciones públicas: Solo las conexiones hacia el ISP utilizan direcciones públicas (por ejemplo, la interfaz WAN con IP pública como 200.190.6.x)[5].

**5. ¿Dónde deberían conservarse las direcciones?**

Las direcciones privadas deben conservarse para los dispositivos internos (en las VLANs) y solo las conexiones salientes a Internet deben traducirse a una dirección pública mediante NAT en el router R-SOHO. Además, los servidores críticos deben tener direcciones IP estáticas para garantizar su accesibilidad [5].

**6. ¿Cómo se asignarán las direcciones a los dispositivos/interfaces?**
* DHCP: Para los dispositivos conectados a las VLANs 20, 40 y 55, el servidor DHCP asignará direcciones IP dinámicas de manera automática.
* Estática: Los dispositivos clave como los routers y servidores recibirán asignaciones de IP estáticas para asegurar su accesibilidad y estabilidad dentro de la red.

## 5. Retos Presentados

Durante el desarrollo de la práctica, se presentaron diversos retos que complicaron el proceso de configuración y puesta en marcha de la red SOHO. A continuación, se describen los principales inconvenientes encontrados y cómo fueron solucionados:

**5.1 Problemas con la Configuración del Wireless LAN Controller (WLC)**

Uno de los mayores desafíos se presentó al configurar el Wireless LAN Controller (WLC). Inicialmente, la versión de Cisco Packet Tracer que estábamos utilizando no reconocía correctamente las interfaces del WLC, lo que causaba que no se pudiera completar la configuración de los puntos de acceso inalámbricos y la red WLAN. Esto impedía la conectividad de los dispositivos móviles con la red [4].

**Solución:** La solución fue utilizar una versión anterior de Packet Tracer que no presentaba este error. Una vez que realizamos el cambio de versión, el controlador WLC funcionó como se esperaba y pudimos completar la configuración de la red inalámbrica sin mayores inconvenientes.

**5.2 Problemas de Conectividad entre VLANs**

Otro reto surgió al intentar habilitar la conectividad entre dispositivos pertenecientes a diferentes VLANs. Aunque la segmentación de las VLANs se configuró correctamente en los switches, los dispositivos no podían comunicarse entre VLANs. Inicialmente, esto fue causado por un problema en la configuración del enrutamiento inter-VLAN [5].

**Solución:** El problema se solucionó al revisar la configuración del router R-SOHO y habilitar el enrutamiento inter-VLAN correctamente utilizando el protocolo de enrutamiento EIGRP. Una vez implementado, los dispositivos en diferentes VLANs pudieron comunicarse sin problemas.

**5.3 Problemas en la Asignación de Direcciones IP mediante DHCP**

Durante las pruebas iniciales, algunos dispositivos no recibían direcciones IP correctas asignadas por el servidor DHCP. Después de investigar el problema, descubrimos que el rango de direcciones IP configurado para una de las VLANs no coincidía con la máscara de subred asignada, lo que provocaba errores en la asignación.

**Solución:** El problema fue resuelto ajustando los rangos de direcciones IP y las máscaras de subred en el servidor DHCP para que coincidieran correctamente con las VLANs configuradas. Tras la corrección, los dispositivos comenzaron a recibir direcciones IP válidas y la red operaba de manera estable [5].

## 6. Conclusiones

La implementación de la red SOHO descrita en este proyecto ha sido un ejercicio clave para reforzar los conocimientos sobre redes locales y su interconexión con redes externas, así como sobre la gestión de servicios esenciales como DHCP, DNS, HTTP y el enrutamiento dinámico mediante EIGRP. A lo largo de la práctica, se lograron importantes aprendizajes y se enfrentaron retos que permitieron profundizar en la comprensión de las tecnologías involucradas.

Entre los logros más significativos, se destaca la correcta configuración de VLANs, lo que permitió segmentar de manera eficiente el tráfico de la red, mejorando tanto la seguridad como el rendimiento. La configuración del protocolo de enrutamiento EIGRP facilitó la comunicación inter-VLAN, garantizando la conectividad entre dispositivos en diferentes subredes y proporcionando una gestión dinámica del enrutamiento en la red SOHO.

La configuración de servicios como DHCP y DNS también fue fundamental para la automatización y administración de direcciones IP y resolución de nombres de dominio, permitiendo una experiencia de red fluida para los usuarios. Por otro lado, el despliegue del servidor HTTP y su correcta integración con el servicio DNS permitió a todos los usuarios de la red acceder a la página web personalizada, cumpliendo así con los requisitos del laboratorio.

Finalmente, a pesar de los retos presentados, como los problemas de compatibilidad con el WLC y las dificultades iniciales con el enrutamiento inter-VLAN, el equipo fue capaz de superarlos mediante soluciones prácticas, como el uso de versiones anteriores de Packet Tracer y ajustes en la configuración del router.

En conclusión, la red SOHO fue implementada de manera exitosa, y los resultados obtenidos demuestran la capacidad de integración de diferentes tecnologías de red para ofrecer una solución completa y funcional. Este ejercicio no solo refuerza los conocimientos adquiridos, sino que también destaca la importancia de la resolución de problemas y la adaptabilidad en entornos de red reales.

## 7. Referencias

[1] Cisco Systems, "Cisco Packet Tracer," Cisco Networking Academy. [Online]. Available: https://www.netacad.com/courses/packet-tracer

[2] Cisco Systems, "Configuring EIGRP Routing Protocol," Cisco Documentation. [Online]. Available: https://www.cisco.com/c/en/us/support/docs/ip/enhanced-interior-gateway-routing-protocol-eigrp/16406-eigrp-toc.html

[3] J. F. Kurose, K. W. Ross, "Computer Networking: A Top-Down Approach," 7th ed., Pearson, 2017.

[4] "Subnetting and VLSM Guide," [Online]. Available: https://www.subnettingpractice.com/

[5] "Class Notes" Juan Manuel Aranda Lopez King, [Online]. Available: https://www.onenote.com/

