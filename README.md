! ============================================================================
! NOTA: Las lineas que empiezan con "!" son comentarios. IOS las ignora, asi
! que puedes copiar y pegar todo el bloque de cada dispositivo sin problema.
! ============================================================================

! ============================================================================
! SW1 - SWITCH DE ACCESO/DISTRIBUCION (EDIFICIO ACADEMICO)
! ----------------------------------------------------------------------------
! Pertenece a la red del edificio academico, que usa otro esquema de VLANs:
! 300 Docentes-Estudiantes, 500 Academicos y 999 Admin-Nativa.
!  - Spanning tree Rapid-PVST con prioridad 8192: es el root secundario; el
!    root principal es SW2 (prioridad 4096).
!  - Todos los puertos se ponen primero en acceso a la VLAN 999 (VLAN nativa
!    sin uso, buena practica de seguridad para puertos libres). Luego se
!    reasignan f0/9 y f0/17 a la VLAN 500 (Academicos).
!  - f0/23-24 forman un EtherChannel (port-channel 1, LACP) hacia SW2, en
!    trunk con nativa 999 y VLANs 300, 500 y 999.
!  - g0/1 es el trunk hacia R1 (el router de esta red), con las mismas VLANs.
! ============================================================================
===================================
SW1 
================
enable
configure terminal
hostname SW1
banner motd # Mayker Rafael Pimentel Padilla - 20242390 #
spanning-tree mode rapid-pvst
spanning-tree vlan 300,500,999 priority 8192
vlan 300
name Docentes-Estudiantes
vlan 500
name Academicos
vlan 999
name Admin-Nativa
exit
interface range f0/1-24, g0/1-2
switchport mode access
switchport access vlan 999
interface range f0/9, f0/17
switchport mode access
switchport access vlan 500
exit
interface range f0/23-24
channel-group 1 mode active
exit
interface port-channel 1 
switchport mode trunk
switchport trunk native vlan 999
switchport trunk allowed vlan 300,500,999
exit
interface g0/1
switchport mode trunk
switchport trunk native vlan 999
switchport trunk allowed vlan 300,500,999
end
wr
======


! ============================================================================
! SW2 - SWITCH DE ACCESO/DISTRIBUCION (EDIFICIO ACADEMICO) - ROOT BRIDGE
! ----------------------------------------------------------------------------
! Gemelo de SW1, con las mismas VLANs (300, 500, 999) y la misma estructura.
!  - Prioridad 4096 en Rapid-PVST: es el Root Bridge de la red academica, asi
!    el trafico fluye hacia SW2 como camino principal.
!  - Puertos libres en la VLAN 999; f0/5-6 y f0/20 pasan a la VLAN 300
!    (Docentes-Estudiantes), donde se conectan esos usuarios.
!  - EtherChannel f0/23-24 (port-channel 1) hacia SW1 y trunk g0/1 hacia R2.
!  - Tener dos switches y dos routers da redundancia: si uno falla, el otro
!    mantiene el servicio.
! ============================================================================
===================================
SW2
================
enable
configure terminal
hostname SW2
banner motd # Mayker Rafael Pimentel Padilla - 20242390 #
spanning-tree mode rapid-pvst
spanning-tree vlan 300,500,999 priority 4096
vlan 300
name Docentes-Estudiantes
vlan 500
name Academicos
vlan 999
name Admin-Nativa
exit
interface range f0/1-24, g0/1-2
switchport mode access
switchport access vlan 999
interface range f0/5-6, f0/20
switchport mode access
switchport access vlan 300
exit
interface range f0/23-24
channel-group 1 mode active
exit
interface port-channel 1 
switchport mode trunk
switchport trunk native vlan 999
switchport trunk allowed vlan 300,500,999
exit
interface g0/1
switchport mode trunk
switchport trunk native vlan 999
switchport trunk allowed vlan 300,500,999
end
wr


! ============================================================================
! R1 - ROUTER DEL EDIFICIO ACADEMICO (HSRP STANDBY)
! ----------------------------------------------------------------------------
! Hace de gateway para las VLANs 300 y 500 usando router-on-a-stick:
! una sola interfaz fisica (g0/0) dividida en subinterfaces con dot1Q.
!  - g0/0.300 (23.90.64.2/21) y g0/0.500 (23.90.75.34/27) son las
!    subinterfaces; g0/0.999 es la VLAN nativa (sin IP).
!  - HSRP: IPs virtuales 23.90.64.1 (grupo 30) y 23.90.75.33 (grupo 50). R1
!    tiene prioridad 100 y R2 110, por lo que R1 queda en standby y toma el
!    control si R2 falla (preempt activado).
!  - ip helper-address 23.90.75.101 envia las peticiones DHCP de los clientes
!    hacia R3, que es el servidor DHCP.
!  - g0/0/0 (23.90.75.102/30) es el enlace punto a punto hacia R3.
!  - Rutas estaticas hacia las redes del edificio principal y enlaces via R3,
!    mas una ruta por defecto para salir a Internet.
! ============================================================================
======================
R1
======================
enable
configure terminal
hostname R1
banner motd # Mayker Rafael Pimentel Padilla - 20242390 #
interface g0/0
no shutdown 
exit
interface g0/0.300
encapsulation dot1Q 300
ip address  23.90.64.2 255.255.248.0
ip helper-address  23.90.75.101
standby 30 ip  23.90.64.1
standby 30 priority 100
standby 30 preempt 
exit
interface g0/0.500
encapsulation dot1Q 500
ip address  23.90.75.34 255.255.255.224
ip helper-address  23.90.75.101
standby 50 ip  23.90.75.33
standby 50 priority 100
standby 50 preempt 
exit
interface g0/0.999
encapsulation dot1Q 999 native
exit
interface g0/0/0
ip address  23.90.75.102 255.255.255.252
no shutdown
exit
ip route  23.90.74.0 255.255.255.128  23.90.75.101
ip route  23.90.74.128 255.255.255.128  23.90.75.101
ip route  23.90.75.0 255.255.255.224  23.90.75.101
ip route  23.90.75.64 255.255.255.224  23.90.75.101
ip route  23.90.72.0 255.255.254.0  23.90.75.101
ip route  23.90.75.96 255.255.255.252  23.90.75.101
ip route  23.90.75.104 255.255.255.252  23.90.75.101
ip route 0.0.0.0 0.0.0.0  23.90.75.101
end
wr


! ============================================================================
! R2 - ROUTER DEL EDIFICIO ACADEMICO (HSRP ACTIVO)
! ----------------------------------------------------------------------------
! Pareja redundante de R1, conectado a SW2 por g0/1 con subinterfaces dot1Q.
!  - Mismas VLANs (300, 500, 999) y mismas IPs virtuales HSRP que R1, pero con
!    prioridad 110: R2 es el router ACTIVO y reenvia el trafico de los
!    usuarios; R1 queda como respaldo.
!  - Sus IPs reales son 23.90.64.3 y 23.90.75.35.
!  - El helper-address apunta a 23.90.75.105 (su enlace con R3) para el DHCP.
!  - g0/1/0 (23.90.75.106/30) conecta con R3.
!  - Rutas estaticas hacia el edificio principal y ruta por defecto via R3.
! ============================================================================
=========================================
R2
======
enable
configure terminal
hostname R2
banner motd # Mayker Rafael Pimentel Padilla - 20242390 #
interface g0/1
no shutdown
exit
interface g0/1.300
encapsulation dot1Q 300
ip address  23.90.64.3 255.255.248.0
ip helper-address  23.90.75.105
standby 30 ip  23.90.64.1
standby 30 priority 110
standby 30 preempt 
exit
interface g0/1.500
encapsulation dot1Q 500
ip address  23.90.75.35 255.255.255.224
ip helper-address  23.90.75.105
standby 50 ip  23.90.75.33
standby 50 priority 110
standby 50 preempt 
exit
interface g0/1.999
encapsulation dot1Q 999 native
exit
interface g0/1/0
ip address  23.90.75.106 255.255.255.252
no shutdown
exit
ip route  23.90.74.0 255.255.255.128  23.90.75.105
ip route  23.90.74.128 255.255.255.128  23.90.75.105
ip route  23.90.75.0 255.255.255.224  23.90.75.105
ip route  23.90.75.64 255.255.255.224  23.90.75.105
ip route  23.90.72.0 255.255.254.0  23.90.75.105
ip route  23.90.75.96 255.255.255.252  23.90.75.105
ip route  23.90.75.100 255.255.255.252  23.90.75.105
ip route 0.0.0.0 0.0.0.0  23.90.75.105
end
wr


! ============================================================================
! R3 - ROUTER CENTRAL: SERVIDOR DHCP Y SALIDA A INTERNET
! ----------------------------------------------------------------------------
! Es el punto de union de toda la red. Tiene cuatro funciones:
!  1) Interconexion: un enlace /30 hacia R1 (23.90.75.101), otro hacia R2
!     (23.90.75.105), otro hacia SWM1 (23.90.75.97) y el enlace hacia el ISP
!     (209.165.200.225/29).
!  2) Servidor DHCP: excluye las IPs de gateways/HSRP/equipos fijos y crea un
!     pool por cada red (Docentes-Estudiantes, Academicos, Empleados,
!     Finanzas, TI y WIFI). Todos entregan el DNS 23.90.74.131. El pool WIFI
!     incluye la opcion 43 con la IP del WLC (23.90.72.2) para que los AP
!     lo descubran.
!  3) Enrutamiento estatico: las redes academicas (23.90.64.0/21 y
!     23.90.75.32/27) se alcanzan por R2 (ruta principal, AD 1) y por R1 como
!     respaldo con distancia administrativa 10 (ruta flotante). Las redes
!     del edificio principal se alcanzan por SWM1.
!  4) Ruta por defecto hacia el ISP (209.165.200.226) para salir a Internet.
! ============================================================================
=====================
R3
========
enable
configure terminal
hostname R3
banner motd # Mayker Rafael Pimentel Padilla - 20242390 #
interface g0/0/0
ip address  23.90.75.101 255.255.255.252
no shutdown
interface g0/1/0
ip address  23.90.75.105 255.255.255.252
no shutdown
interface g0/2/0
ip address  23.90.75.97 255.255.255.252
no shutdown
interface g0/3/0
ip address  209.165.200.225 255.255.255.248
no shutdown
exit
ip dhcp excluded-address  23.90.64.1  23.90.64.3
ip dhcp excluded-address  23.90.75.33  23.90.75.35
ip dhcp excluded-address  23.90.74.1
ip dhcp excluded-address  23.90.75.1
ip dhcp excluded-address  23.90.75.65
ip dhcp excluded-address  23.90.72.1  23.90.72.10
ip dhcp pool DOCENTES-ESTUDIANTES
network  23.90.64.0 255.255.248.0
default-router  23.90.64.1
dns-server  23.90.74.131
ip dhcp pool ACADEMICOS
network  23.90.75.32 255.255.255.224
default-router  23.90.75.33
dns-server  23.90.74.131
ip dhcp pool EMPLEADOS
network  23.90.74.0 255.255.255.128
default-router  23.90.74.1
dns-server  23.90.74.131
ip dhcp pool FINANZAS
network  23.90.75.0 255.255.255.224
default-router  23.90.75.1
dns-server  23.90.74.131
ip dhcp pool TI
network  23.90.75.64 255.255.255.224
default-router  23.90.75.65
dns-server  23.90.74.131
ip dhcp pool WIFI
network  23.90.72.0 255.255.254.0
default-router  23.90.72.1
dns-server  23.90.74.131
option 43 ip  23.90.72.2
exit
ip route  23.90.64.0 255.255.248.0  23.90.75.106
ip route  23.90.75.32 255.255.255.224  23.90.75.106
ip route  23.90.64.0 255.255.248.0  23.90.75.102 10
ip route  23.90.75.32 255.255.255.224  23.90.75.102 10
ip route  23.90.74.0 255.255.255.128  23.90.75.98
ip route  23.90.74.128 255.255.255.128  23.90.75.98
ip route  23.90.75.0 255.255.255.224  23.90.75.98 
ip route  23.90.75.64 255.255.255.224  23.90.75.98
ip route  23.90.72.0 255.255.254.0  23.90.75.98
ip route 0.0.0.0 0.0.0.0 209.165.200.226
end
wr


! ============================================================================
! SWM1 - SWITCH MULTICAPA (CAPA 3) DEL EDIFICIO PRINCIPAL
! ----------------------------------------------------------------------------
! Es el "cerebro" de la red interna de la sede principal. Al ser capa 3 hace
! el enrutamiento entre VLANs (inter-VLAN routing) con interfaces SVI, por eso
! se activa "ip routing".
!  - Seguridad basica: hostname, banner con nombre y matricula, enable secret,
!    cifrado de contrasenas, usuario local y acceso remoto solo por SSH v2
!    (dominio itla.local + llaves RSA de 1024 bits). Se desactiva el DNS lookup.
!  - Spanning tree: modo Rapid-PVST y prioridad 4096 en las VLANs 2-7 para que
!    SWM1 sea el Root Bridge de esa parte de la red.
!  - VLANs: 2 Servidores, 3 Empleados, 4 Finanzas, 5 TI, 6 WIFI, 7 Nativa.
!  - Enlaces: EtherChannel (port-channel 2, LACP) con g1/0/22-23 hacia SW3,
!    trunk en port-channel con nativa 7 y VLANs 2-7; g1/0/24 es trunk hacia SW4
!    y solo permite las VLANs 6 y 7 (WiFi y nativa).
!  - SVIs: cada VLAN tiene su IP como gateway. Las VLANs 3, 4, 5 y 6 llevan
!    "ip helper-address" apuntando a R3 (23.90.75.97) para reenviar las
!    peticiones DHCP al servidor. La VLAN 2 (servidores) usa IP fija.
!  - g1/1/1 se convierte en puerto enrutado (no switchport) y es el enlace
!    punto a punto hacia R3.
!  - Rutas estaticas: hacia la red academica (23.90.64.0/21 y 23.90.75.32/27),
!    hacia los enlaces entre routers, y ruta por defecto, todo via R3.
! ============================================================================
SWM1
===
enable
configure terminal
hostname SWM1
banner motd # Mayker Rafael Pimentel Padilla - 20242390 #
enable secret Cisco123
service password-encryption
no ip domain-lookup
ip routing
ip domain-name itla.local
username Admin secret Cisco123
username   secret Cisco123
crypto key generate rsa general-keys modulus 1024
ip ssh version 2
line vty 0 15
transport input	ssh
login local
exit
spanning-tree mode rapid-pvst
spanning-tree vlan 2-7 priority 4096
vlan 2
name Servidores
vlan 3
name Empleados
vlan 4 
name Finanzas
vlan 5
name TI
vlan 6 
name WIFI
vlan 7 
name Nativa
exit
interface range g1/0/22-23
channel-group 2 mode active
exit
interface port-channel 2
switchport mode trunk
switchport trunk native vlan 7
switchport trunk allowed vlan 2-7
exit 
interface g1/0/24
switchport mode trunk
switchport trunk native vlan 7
switchport trunk allowed vlan 6,7
interface vlan 2 
ip address  23.90.74.129 255.255.255.128
no shutdown
interface vlan 3 
ip address  23.90.74.1 255.255.255.128
ip helper-address  23.90.75.97
no shutdown
interface vlan 4 
ip address  23.90.75.1 255.255.255.224
ip helper-address  23.90.75.97
no shutdown
interface vlan 5 
ip address  23.90.75.65 255.255.255.224
ip helper-address  23.90.75.97
no shutdown
interface vlan 6 
ip address  23.90.72.1 255.255.254.0
ip helper-address  23.90.75.97
no shutdown
exit
interface g1/1/1
no switchport
ip address  23.90.75.98 255.255.255.252
no shutdown
exit
ip route  23.90.64.0 255.255.248.0  23.90.75.97
ip route  23.90.75.32 255.255.255.224  23.90.75.97
ip route  23.90.75.100 255.255.255.252  23.90.75.97
ip route  23.90.75.104 255.255.255.252  23.90.75.97
ip route 0.0.0.0 0.0.0.0  23.90.75.97
end
wr


! ============================================================================
! SW3 - SWITCH DE ACCESO (EDIFICIO PRINCIPAL)
! ----------------------------------------------------------------------------
! Es el switch donde se conectan los equipos de los usuarios y los servidores.
! Solo trabaja en capa 2.
!  - Crea las mismas VLANs (2 a 7) que SWM1, necesario para que los trunks
!    funcionen y las VLANs existan localmente.
!  - Asigna los puertos FastEthernet en modo acceso segun el departamento:
!    f0/1-3 Servidores (VLAN 2), f0/4-8 Empleados (3), f0/9-11 Finanzas (4),
!    f0/12-13 TI (5), f0/14-18 WIFI (6) y el resto a la VLAN nativa 7, que
!    funciona como VLAN "sin uso" para dejar puertos aislados.
!  - Une g0/1-2 en un EtherChannel (port-channel 2, LACP) hacia SWM1, en
!    trunk con nativa 7 y VLANs 2-7. Da mas ancho de banda y redundancia.
!  - Rapid-PVST para convergencia rapida de spanning tree; no es root porque
!    SWM1 tiene la prioridad mas baja.
! ============================================================================
================
SW3
=================
enable
configure terminal
hostname SW3
banner motd # Mayker Rafael Pimentel Padilla - 20242390 #
spanning-tree mode rapid-pvst
vlan 2
name Servidores
vlan 3
name Empleados
vlan 4 
name Finanzas
vlan 5
name TI
vlan 6 
name WIFI
vlan 7 
name Nativa
exit
interface range f0/1-3
switchport mode access
switchport access vlan 2
interface range f0/4-8
switchport mode access
switchport access vlan 3
interface range f0/9-11
switchport mode access
switchport access vlan 4
interface range f0/12-13
switchport mode access
switchport access vlan 5
interface range f0/14-18
switchport mode access
switchport access vlan 6
interface range f0/18-24
switchport mode access
switchport access vlan 7
exit
interface range g0/1-2
channel-group 2 mode active
exit
interface port-channel 2
switchport mode trunk
switchport trunk native vlan 7
switchport trunk allowed vlan 2-7
end 
wr


! ============================================================================
! SW4 - SWITCH DE ACCESO PARA LA RED INALAMBRICA (WIFI)
! ----------------------------------------------------------------------------
! Switch dedicado a conectar los puntos de acceso (AP) de la red WiFi.
!  - Crea las VLANs 2 a 7 (igual que el resto del edificio principal).
!  - g0/1 es el trunk hacia SWM1 (g1/0/24); solo permite las VLANs 6 (WIFI) y
!    7 (nativa), porque es lo unico que este switch necesita transportar.
!  - f0/2-3 y g0/2 quedan en modo acceso en la VLAN 6: ahi van los AP, que
!    reciben su IP por DHCP desde R3 y encuentran el WLC con la opcion 43.
! ============================================================================
===================
SW4
===================
enable
configure terminal
hostname SW4
banner motd # Mayker Rafael Pimentel Padilla - 20242390 #
spanning-tree mode rapid-pvst
vlan 2
name Servidores
vlan 3
name Empleados
vlan 4 
name Finanzas
vlan 5
name TI
vlan 6 
name WIFI
vlan 7 
name Nativa
exit
interface g0/1
switchport mode trunk
switchport trunk native vlan 7
switchport trunk allowed vlan 6,7
interface range f0/2-3
switchport mode access
switchport access vlan 6
interface range g0/2
switchport mode access
switchport access vlan 6
end 
wr


! ============================================================================
! ISP - ROUTER DEL PROVEEDOR DE INTERNET (SIMULADO)
! ----------------------------------------------------------------------------
! Representa la nube de Internet.
!  - g0/0/0 (209.165.200.226/29) es el enlace publico hacia R3.
!  - g0/0 (8.8.8.1/24) simula la red donde esta el servidor externo (por
!    ejemplo el DNS 8.8.8.8) para probar conectividad hacia afuera.
!  - Ruta estatica 23.90.0.0/16 hacia R3 (209.165.200.225): resume toda la red
!    de la empresa para que el ISP sepa devolver el trafico de respuesta.
! ============================================================================
==========================================================
ISP
=======================================================
enable
configure terminal
hostname ISP
banner motd # Mayker Rafael Pimentel Padilla - 20242390 #
interface g0/0/0
ip address 209.165.200.226 255.255.255.248
no shutdown
interface g0/0 
ip address 8.8.8.1 255.255.255.0
no shutdown 
exit
ip route  23.90.0.0 255.255.0.0 209.165.200.225
end
wr


===========================================================================
VIDEO 3 WLC Y CONEXIONES INALAMBRICAS
==================================================
