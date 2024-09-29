# **Implementación de Redes SOHO y Servicios IPv4**

## **Resumen**
El laboratorio de Redes SOHO y Servicios IPv4 tiene como objetivo fortalecer los conocimientos sobre redes LAN, WLAN, VLAN, IPv4 y subneteo. En este ejercicio, tuvimos que construir y configurar una red SOHO utilizando tecnologías LAN y WLAN, con interconexión WAN e IPv4, emulada en Cisco Packet Tracer. Se configuraron servicios esenciales como DHCP, DNS y NAT, además de implementar un protocolo de enrutamiento dinámico, EIGRP, para el enrutamiento de paquetes IP entre las redes WAN.

La topología de la red incluyó múltiples VLANs para gestionar hasta 1022 dispositivos en las VLAN 20 y 40, y 254 dispositivos en las VLAN 55 y 99. Se configuró un servicio de navegación HTTP para acceder a una página web personalizada a través de un servidor DNS y se analizaron los flujos de datos utilizando el simulador de Cisco Packet Tracer.

Durante el proceso, se configuraron y verificaron las VLANs, la asignación de direcciones IP mediante DHCP, el enrutamiento dinámico con EIGRP, y la conectividad entre dispositivos de la misma y diferentes VLANs. Finalmente, se documentaron los resultados, los retos encontrados durante el desarrollo del laboratorio, y las conclusiones obtenidas.

## **1. Introducción**
En el contexto de las redes empresariales y domésticas de pequeña oficina u oficina en casa (SOHO), es fundamental diseñar e implementar infraestructuras de red que soporten servicios básicos y avanzados de comunicación de datos. El presente laboratorio tiene como objetivo consolidar los conocimientos relacionados con la construcción y configuración de redes SOHO, utilizando tecnologías LAN, WLAN y WAN, interconectadas a través de la pila de protocolos IPv4.

El laboratorio se desarrolló utilizando el simulador Cisco Packet Tracer, que permite emular la topología física y lógica de la red, así como configurar los dispositivos de red como switches, routers, controladores inalámbricos, puntos de acceso y dispositivos terminales. Las redes implementadas están basadas en el protocolo de enrutamiento EIGRP para la distribución y administración del tráfico IP, asegurando conectividad eficiente entre las diversas subredes.

El ejercicio plantea el desarrollo de una topología de red que incluye múltiples VLANs (Virtual LANs), cada una con diferentes requerimientos de capacidad. En particular, las VLANs 20 y 40 requieren admitir hasta 1022 dispositivos cada una, mientras que las VLANs 55 y 99 están destinadas a un máximo de 254 dispositivos cada una. A cada VLAN se le asignó un esquema de direccionamiento IPv4 adecuado, y se implementaron servicios esenciales como DHCP, DNS, y HTTP, junto con la traducción de direcciones de red (NAT) para la gestión de las conexiones a internet.

El protocolo de enrutamiento EIGRP se seleccionó por su capacidad para optimizar el enrutamiento en redes de tamaño medio, como las que típicamente se encuentran en entornos SOHO. El enrutamiento dinámico garantiza que los paquetes IP sean correctamente encaminados entre las distintas VLANs y redes externas, sin necesidad de configuraciones estáticas de rutas.

Finalmente, se configuró un servidor web accesible a través de un nombre de dominio gestionado por un servidor DNS dentro de la red SOHO. Este servicio de navegación basado en HTTP permite a todos los usuarios de la red acceder a una página web personalizada, simulando un entorno empresarial básico donde los servicios de red se integran de manera fluida.

La implementación de esta topología y sus servicios busca no solo afianzar los conceptos teóricos, sino también permitir a los estudiantes realizar pruebas y verificar el comportamiento del flujo de datos en tiempo real, mediante el uso de herramientas como simuladores de tráfico y análisis de paquetes de red.

## **2. Metodología**

### 2.1 Diseño del Esquema de Direccionamiento 
El diseño de direccionamiento IPv4 se basó en los requisitos de cada VLAN, garantizando suficiente capacidad para los hosts de cada red. Para cumplir con estos requisitos, se utilizaron diferentes tamaños de subredes. Las VLAN 20 y 40, que requieren soporte para hasta 1022 hosts, se configuraron con máscaras de subred /22, mientras que las VLAN 55 y 99, con una capacidad máxima de 254 hosts, se configuraron con máscaras de subred /24.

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
La topología de red fue configurada en Cisco Packet Tracer siguiendo las especificaciones del laboratorio para una red SOHO, la cual incluye interconexiones WAN e IPv4. La configuración empleó diversos dispositivos, entre ellos routers Cisco Serie 2811, switches Cisco 2960, un controlador inalámbrico (WLC) modelo 3504, y un punto de acceso inalámbrico 3702i. La siguiente imagen muestra la topología general de la red:

**Imagen de topología**

![topología](https://github.com/santiagoguti17/Laboratorio-Redes-SOHO-y-servicios-IPv4/blob/main/imagenes/topologia.png)


**Dispositivos y Conexiones**

**Routers:**

Se utilizaron routers Cisco 2811 en las ubicaciones R-SOHO y R-Servers, así como en las conexiones con el ISP.
Los routers están conectados entre sí mediante enlaces WAN simulados en Cisco Packet Tracer. La configuración incluyó el protocolo EIGRP como enrutamiento dinámico para la gestión eficiente del tráfico entre las diferentes subredes.
Switches:

Se emplearon switches Cisco 2960 para manejar las conexiones locales en las oficinas. Estos switches fueron configurados con las respectivas VLANs: VLAN 20 (Guest), VLAN 40 (Internal), VLAN 55 (Server), y VLAN 99 (Native).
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

La configuración de las VLANs en los switches se realizó con los siguientes comandos (ejemplo para VLAN 20):

```
Switch(config)# vlan 20
Switch(config-vlan)# name Guest
Switch(config)# interface range fa0/1-3
Switch(config-if-range)# switchport mode access
Switch(config-if-range)# switchport access vlan 20
```

### 2.3 Configuración de Servicios de Red

**2.3.1 Configuración del Servicio DHCP**

El servicio DHCP se configuró en el servidor para asignar dinámicamente direcciones IP a los dispositivos en las VLANs 20, 40, 55 y 99. Se configuraron cuatro "pools" diferentes de direcciones IP, uno para cada VLAN, con los siguientes parámetros:

**Configuración DHCP**

![DHCP](https://github.com/santiagoguti17/Laboratorio-Redes-SOHO-y-servicios-IPv4/blob/main/imagenes/DHCP%20config.png)

**2.3.2 Configuración del Servicio DNS**

El servidor DNS fue configurado para resolver nombres de dominio internos, permitiendo a los dispositivos en la red SOHO acceder a servicios mediante nombres en lugar de direcciones IP. Se añadió una entrada DNS para resolver el dominio personalizado.

**Configuración DNS**

![DNS](https://github.com/santiagoguti17/Laboratorio-Redes-SOHO-y-servicios-IPv4/blob/main/imagenes/DNS%20config.png)

**2.3.3 Configuración del Servicio HTTP**

El servicio HTTP fue habilitado en el servidor web para alojar una página web personalizada a la que pueden acceder todos los dispositivos de la red a través del dominio gestionado por el servidor DNS. Se configuró para aceptar conexiones en el puerto 80, que es el puerto estándar para tráfico HTTP.

**Configuración HTTP**

![HTTP](https://github.com/santiagoguti17/Laboratorio-Redes-SOHO-y-servicios-IPv4/blob/main/imagenes/HTTP%20config.png)

### 2.4 Configuración de EIGRP

El protocolo EIGRP fue implementado en todos los routers de la red para gestionar el enrutamiento dinámico entre las diferentes redes y VLANs. La configuración se realizó en cada router con las redes correspondientes a las interfaces conectadas, permitiendo el intercambio eficiente de rutas entre los routers de la red SOHO y la red externa a través del ISP.

A continuación se presenta la configuración de EIGRP para cada uno de los routers en la topología.

**2.4.1 Configuración del Router R_SOHO**

El router R-SOHO fue configurado para intercambiar rutas con el resto de la red a través del protocolo EIGRP, permitiendo el enrutamiento entre las VLANs locales (VLAN 20, VLAN 40, VLAN 55, y VLAN 99) y las redes externas conectadas a través del ISP.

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

El router R-ISP-BOG gestiona la conexión hacia la red ISP, y fue configurado para intercambiar rutas tanto internas como externas, utilizando las siguientes redes:

Configuración de EIGRP en R_ISP_BOG:

```
router eigrp 100
network 200.190.6.0
network 11.31.11.0 0.0.0.3
```

**2.4.3 Configuración del Router R_ISP_NET**

El router R-ISP-NET se encarga de gestionar la red en el lado del ISP. Su configuración incluye redes internas y de enlace hacia otros routers del ISP:

Configuración de EIGRP en R_ISP_NET:

```
router eigrp 100
network 11.31.11.0 0.0.0.3
network 11.31.11.4 0.0.0.3
```

**2.4.4 Configuración del Router R_Servers**

El router R-Servers conecta la red SOHO con los servidores de DNS y Web. Su configuración EIGRP permite la propagación de rutas dentro del segmento de servidores:

Configuración de EIGRP en R-Servers:

```
router eigrp 100
network 11.31.11.8 0.0.0.3
network 161.130.7.0 0.0.0.255
```

**2.4.5 Configuración del Router ISP_TX**

El router R-TX conecta varias subredes internas y externas. Se configuraron las redes correspondientes para permitir la comunicación fluida entre todos los routers y dispositivos conectados:

Configuración de EIGRP en R-TX:

```
router eigrp 100
network 11.31.11.4 0.0.0.3
network 11.31.11.8 0.0.0.3
```

## 3. Resultados de Configuración y Verificación

### 3.1 Configuración de VLANs

Una vez configuradas las VLANs en los switches, es crucial verificar que la segmentación del tráfico se ha implementado correctamente. Esto se puede hacer con los siguientes comandos:

**3.1.1 Comandos para Verificar la Configuración de VLANs en los Switches**

**Mostrar las VLANs Configuradas en el Switch**

Este comando lista todas las VLANs configuradas en el switch, junto con los puertos asignados a cada VLAN.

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

Se ejecuta un ping entre dos dispositivos que pertenezcan a la misma VLAN. Este comando debe ejecutarse desde un dispositivo conectado a la red:

```
PC> ping 172.22.0.x
```

Si los dispositivos responden, significa que están correctamente configurados dentro de la misma VLAN.

**Comprobar la Conectividad entre Dispositivos de Diferentes VLANs**

Para verificar la conectividad entre VLANs, también se puede usar el comando ping entre dispositivos que estén en VLANs distintas, siempre que se haya configurado el enrutamiento inter-VLAN correctamente.

```
PC> ping 172.22.4.x
```

**Verificar la Configuración de Enrutamiento entre VLANs en el Router**

En caso de que se tenga un router configurado para enrutamiento inter-VLAN, puedes verificar su configuración con este comando:

```
Router# show ip route
```

**3.1.3 Comando para Verificar el Estado del Protocolo STP (Spanning Tree Protocol)**

El protocolo STP es crucial para prevenir bucles en la red. Para verificar el estado del STP y asegurarte de que está configurado correctamente en los switches:

```
Switch# show spanning-tree
```

Este comando permitirá verificar si el protocolo STP está activo y qué switch ha sido elegido como bridge root (puente raíz) en la red.

### 3.2 Verificación de Servicios DHCP y DNS

**3.2.1 Verificación del Servicio DHCP**

El servicio DHCP asigna direcciones IP dinámicamente a los dispositivos en las diferentes VLANs. Para verificar que el servicio esté funcionando correctamente, se pueden realizar las siguientes verificaciones:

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

Una vez que el cliente ha recibido una dirección IP, se debe verificar la conectividad con la puerta de enlace predeterminada para asegurarse de que el DHCP ha proporcionado la configuración de red correcta.

```
PC> ping 172.22.x.1
```

**3.2.2 Verificación del Servicio DNS**

El servicio DNS se utiliza para la resolución de nombres de dominio en la red. Para asegurarse de que el servidor DNS está funcionando correctamente, se realiza las siguientes verificaciones:

**Verificar la configuración del DNS en el cliente**

En un dispositivo cliente, se verifica si la configuración DNS ha sido recibida correctamente a través del DHCP con el comando:

```
PC> ipconfig /all
```

El campo "Servidor DNS" debe mostrar la dirección IP del servidor DNS configurado en la red.

**Probar la resolución de nombres de dominio**

Desde un dispositivo cliente, se puede usar el comando nslookup para verificar si el servidor DNS está resolviendo correctamente los nombres de dominio.

```
PC> nslookup lusara.net
```

Si el comando retorna la dirección IP correspondiente al dominio, significa que el servicio DNS está funcionando correctamente.

**Ping a un nombre de dominio**

Para verificar la conectividad y la correcta resolución de nombres, se realiza un ping a un nombre de dominio configurado en el servidor DNS.

```
PC> ping lusara.net
```

**3.2.3 Verificación del Servicio HTTP**

El servicio HTTP proporciona acceso a una página web alojada en el servidor web. Para verificar que el servicio HTTP esté funcionando correctamente, realizamos las siguientes verificaciones:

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

En el servidor web, se puede verificar si el servicio HTTP está activo y corriendo con el siguiente comando (o desde la interfaz de Packet Tracer):

```
Server# show service http
```

### 3.3 Verificación del Enrutamiento EIGRP

Descripción de la verificación de la conectividad entre VLANs a través de EIGRP.
Imagen 9: Captura de pantalla del ping exitoso entre dispositivos de diferentes VLANs.

### 3.4 Pruebas de Conectividad
Descripción de las pruebas realizadas para asegurar la conectividad entre dispositivos de la misma y diferentes VLANs, así como el acceso al servidor web.
Imagen 10: Captura de pantalla de la página web accedida desde un dispositivo dentro de la red.

## 4. Respuestas a las Preguntas del Procedimiento
Respuestas a las preguntas formuladas en la guía del laboratorio, relacionadas con la configuración de direccionamiento, servicios y pruebas de conectividad.

## 5. Retos Presentados
Descripción de los principales desafíos encontrados durante el desarrollo de la práctica y cómo fueron superados (e.g., problemas con la configuración EIGRP, VLANs o servicios de red).

## 6. Conclusiones
Resumen de las conclusiones obtenidas del ejercicio, resaltando las lecciones aprendidas y las recomendaciones para futuras implementaciones de redes similares.

## 7. Referencias
Listado de referencias utilizadas para el desarrollo del laboratorio, citadas en el formato IEEE.