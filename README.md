# basic-switch-configuration
Configuración Básica de un Switch Cisco (2960)


## Resumen del proyecto
En este laboratorio se realizará la configuración inicial y básica de un switch **Cisco Catalyst 2960** (IOS 15.0/15.2 `lanbasek9`) utilizando **IPv4**, abarcando la conexión mediante consola, la creación de una VLAN de administración dedicada (SVI VLAN 99), el aseguramiento de accesos locales y remotos (consola y VTY), la verificación de conectividad extremo a extremo y la gestión de la tabla de direcciones MAC.


### Objetivos
* Tender el cableado de red y verificar la configuración predeterminada del switch.
* Configurar parámetros básicos del switch y direccionamiento IPv4 en la PC-A.
* Verificar la conectividad de extremo a extremo (`ping`) y la administración remota (`Telnet`).
* Administrar la tabla de direcciones MAC (dinámicas y estáticas).


## Topología y Tabla de Direccionamiento
`PC-A (NIC)` ──── `[FastEthernet 0/6] S1 (Switch Cisco 2960)`

| Dispositivo | Interfaz | Dirección IP / Máscara | Gateway Predeterminado |
| **S1** | VLAN 99 (SVI) | `192.168.1.2 / 24`     | `192.168.1.1`|
| **PC-A** | NIC         | `192.168.1.10 / 24`    | `192.168.1.1` |


## Desarrollo Paso a Paso
### Parte 1: Conexión por consola y verificación inicial
1. Conexión inicial: Se conecta `PC-A` al puerto de consola de `S1` mediante un emulador de terminal (Cisco Packet Tracer) y *sin conectar aún el cable Ethernet* en `F0/6`.
   * *¿Por qué consola?* Porque un switch sin configuración inicial no tiene dirección IP, contraseñas ni servicios de acceso remoto habilitados, por lo que no es accesible por Telnet ni SSH.
2. **Verificación de configuración por defecto:**
   Switch> enable
   Switch# show running-config
   Switch# show startup-config
   Switch# show version
   Switch# show flash
   Switch# show vlan brief
   Switch# show interface vlan 1
   Switch# show interface fastethernet 0/6

### Parte 2: Configuración básica de los dispositivos
1. Parámetros básicos en S1
  Switch> enable
  Switch# configure terminal
  Switch(config)# hostname S1
  S1(config)# no ip domain-lookup
  S1(config)# enable secret class
  S1(config)# service password-encryption
  S1(config)# banner motd #Acceso autorizado unicamente. Actividad monitoreada.#

2. Configuración de la SVI en VLAN 99
  S1(config)# vlan 99
  S1(config-vlan)# name Management
  S1(config-vlan)# exit
  
  S1(config)# interface vlan 99
  S1(config-if)# ip address 192.168.1.2 255.255.255.0
  S1(config-if)# no shutdown
  S1(config-if)# exit
  
  S1(config)# interface range f0/1 - 24, g0/1 - 2
  S1(config-if-range)# switchport mode access
  S1(config-if-range)# switchport access vlan 99
  S1(config-if-range)# exit
  
  S1(config)# ip default-gateway 192.168.1.1

3. Seguridad de acceso en Consola y líneas VTY (Telnet)
  S1(config)# line con 0
  S1(config-line)# password cisco
  S1(config-line)# login
  S1(config-line)# logging synchronous
  S1(config-line)# exit
  
  S1(config)# line vty 0 15
  S1(config-line)# password cisco
  S1(config-line)# login
  S1(config-line)# transport input telnet
  S1(config-line)# exit

4. Configuración de IPv4 en PC-A
  En las propiedades del adaptador Ethernet en Windows (TCP/IPv4):
  Dirección IP: 192.168.1.10
  Máscara de subred: 255.255.255.0
  Puerta de enlace predeterminada: 192.168.1.1

### Parte 3: Verificación y pruebas de conectividad
1. Verificación de la interfaz VLAN 99
  S1# show interface vlan 99

2. Pruebas de conectividad (ICMP / Ping) desde PC-A:
  C:\> ping 192.168.1.10
  C:\> ping 192.168.1.2

3. Prueba de administración remota (Telnet) desde PC-A:
  Conexión a 192.168.1.2 por Telnet.
  Contraseña de línea: cisco → enable → contraseña secreta: class.
  Guardar la configuración en NVRAM: S1# copy running-config startup-config

### Parte 4: Administración de la tabla de direcciones MAC
1. Obtener la MAC de PC-A:
  C:\> ipconfig /all

2. Consultar la tabla MAC en S1:
  S1# show mac address-table
  S1# show mac address-table dynamic
  S1# show mac address-table address <MAC_DE_PC-A>

3. Limpiar la tabla dinámica y verificar re-aprendizaje:
  S1# clear mac address-table dynamic
  S1# show mac address-table

4. Configurar y luego eliminar una dirección MAC estática en F0/6:
  S1(config)# mac address-table static <MAC_DE_PC-A> vlan 99 interface fastethernet 0/6
  S1# show mac address-table

  S1(config)# no mac address-table static <MAC_DE_PC-A> vlan 99 interface fastethernet 0/6
  S1# show mac address-table
