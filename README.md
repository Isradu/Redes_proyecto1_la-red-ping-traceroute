# La Red, Ping y Traceroute: Análisis Fundamental de la Conectividad

## Descripción

Este proyecto es una exploración práctica de los conceptos fundamentales de las redes de computadoras. Utilizando **Cisco Packet Tracer**, se construyó una topología de red simple para simular cómo un cliente en una red local (LAN) accede a un servidor en una red externa.

El objetivo principal es demostrar y entender el funcionamiento de herramientas de diagnóstico esenciales como `ping` y `traceroute`, y los protocolos subyacentes que las hacen posibles, como **ICMP, DNS y DHCP**.

## Topología de Red

<p align="center">
  <img src="./network-topology.png" alt="Topología de la Red en Packet Tracer" width="600"/>
</p>
<em>(Aquí pegarás una captura de pantalla de tu topología de Packet Tracer)</em>

## Tabla de Direccionamiento IP

| Dispositivo | Interfaz | Dirección IP | Máscara de Subred | Gateway |
| :--- | :--- | :--- | :--- | :--- |
| **Router_Gateway** | Gi0/0 (LAN) | `192.168.1.1` | `255.255.255.0` | N/A |
| | Gi0/1 (WAN) | `203.0.113.1` | `255.255.255.252` | N/A |
| **Servidor_DNS** | Fa0 | `203.0.113.2` | `255.255.255.252` | `203.0.113.1` |
| **PC_Cliente** | Fa0 | `DHCP` | `DHCP` | `DHCP` |

## Configuración

A continuación se detallan los comandos clave utilizados para configurar los dispositivos en la red.

### 1. Router (Gateway y Servidor DHCP)

Se configuraron las interfaces y se creó un pool de DHCP para asignar direcciones IP a la red local.

```bash
// Entrar al modo de configuración global
enable
conf t

// Configurar el Pool de DHCP para la LAN
ip dhcp pool LAN_POOL
   network 192.168.1.0 255.255.255.0
   default-router 192.168.1.1
   dns-server 203.0.113.2
   exit

// Configurar y activar la interfaz de la LAN (Gi0/0)
interface GigabitEthernet0/0
 ip address 192.168.1.1 255.255.255.0
 no shutdown
 exit

// Configurar y activar la interfaz de la WAN (Gi0/1)
interface GigabitEthernet0/1
 ip address 203.0.113.1 255.255.255.252
 no shutdown
 exit
```

### 2. Servidor (IP Estática y Servicio DNS)

El servidor se configuró con una IP estática. Adicionalmente, se activó el servicio DNS para resolver el nombre de dominio `www.mi-server.com` a su dirección IP `203.0.113.2`.

## Verificación y Pruebas

Se realizaron las siguientes pruebas desde la línea de comandos de la **PC_Cliente** para validar el funcionamiento de la red.

### 1. Verificación de IP con DHCP

El cliente obtuvo correctamente una dirección IP del pool `LAN_POOL`.

```bash
C:\> ipconfig

IP Address......................: 192.168.1.2
Subnet Mask.....................: 255.255.255.0
Default Gateway.................: 192.168.1.1
```

### 2. Prueba de Conectividad con `ping`

El `ping` al servidor `www.mi-server.com` fue exitoso, demostrando conectividad de extremo a extremo y una correcta resolución DNS.

```bash
C:\> ping [www.mi-server.com](https://www.mi-server.com)

Pinging [www.mi-server.com](https://www.mi-server.com) [203.0.113.2] with 32 bytes of data:
Reply from 203.0.113.2: bytes=32 time=2ms TTL=127
Reply from 203.0.113.2: bytes=32 time=1ms TTL=127

Ping statistics for 203.0.113.2:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
```
* **Análisis del TTL:** El TTL inicial en un paquete ICMP de Windows suele ser 128. Como llega con un valor de 127, confirma que pasó a través de **1 router** para llegar a su destino.

### 3. Trazado de Ruta con `tracert`

El comando `tracert` muestra la ruta exacta que sigue el paquete: desde la PC al gateway local y finalmente al servidor.

```bash
C:\> tracert [www.mi-server.com](https://www.mi-server.com)

Tracing route to [www.mi-server.com](https://www.mi-server.com) [203.0.113.2]
over a maximum of 30 hops:

  1    <1 ms    <1 ms    <1 ms    192.168.1.1       <-- Salto 1: Router_Gateway
  2     2 ms     1 ms     1 ms    203.0.113.2       <-- Salto 2: Servidor_DNS (Destino)

Trace complete.
```

### 4. Análisis con Wireshark (Conceptual)

En un entorno real, al capturar el tráfico con Wireshark podríamos filtrar por `icmp` para aislar los paquetes de `ping`. Veríamos claramente los `Echo (ping) request` enviados por el cliente y los `Echo (ping) reply` devueltos por el servidor. También podríamos filtrar por `dns` para observar la consulta del cliente pidiendo la IP de `www.mi-server.com` y la respuesta del servidor DNS.

## Conclusión y Aprendizajes Clave

Este proyecto permitió aplicar y visualizar conceptos teóricos de redes de una manera práctica. Se logró configurar con éxito una red funcional, demostrando la correcta operación de **DHCP** para la asignación automática de IPs, **DNS** para la resolución de nombres y, lo más importante, el uso de **ICMP** a través de `ping` y `tracert` para diagnosticar la conectividad y trazar la ruta de los paquetes.

## Tecnologías Utilizadas

* **Protocolos:** ICMP, DHCP, DNS, TCP/IP
* **Herramientas:** Cisco Packet Tracer
* **Conceptos:** Enrutamiento estático, direccionamiento IP, TTL.