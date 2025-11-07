# OKCUP R2 Practice Template

## Barad-dur Router 1

enable secret C1sc0R0cks
service password-encryption
hostname
int g0/0
ip address
no shut
int g0/1
ip address
no shut
int g0/2
ip address
no shut
exit
router ospf 1
network  0.0.0.0 area 0
network  0.0.0.0 area 0
network  0.0.0.0 area 0
exit
int g0/0
ip ospf cost 10
int g0/2
ip ospf cost 30
int g0/0
no desc
int g0/1
no desc



## Mordor Layer 3 Switch 1

enable secret C1sc0R0cks
service password-encryption
hostname
int g1/0/1
no switchport
ip address
no shut
int g1/0/2
no switchport
ip address
no shut
int g1/0/3
no switchport
ip address
no shut
int vlan 1
ip address
no shut
vlan 100
int vlan 100
ip address
no shut
vlan 200
int vlan 200
ip address
no shut
int g1/0/4
switchport mode trunk
switchport trunk allowed vlan 1,100,200
exit
ip routing
router ospf 1
network  0.0.0.0 area 0
network  0.0.0.0 area 0
network  0.0.0.0 area 0
network  0.0.0.0 area 0
network  0.0.0.0 area 0
network  0.0.0.0 area 0
exit
int g1/0/1
ip ospf cost 10
int g1/0/2
ip ospf cost 30



## Gondor Layer 3 Switch 2

enable secret C1sc0R0cks
service password-encryption
hostname
int g1/0/1
no switchport
ip address
no shut
int g1/0/2
no switchport
ip address
no shut
int g1/0/3
no switchport
ip address
no shut
int g1/0/10
no switchport
ip address
no shut
int g1/0/24
no switchport
ip address
no shut
int g1/0/23
no switchport
ip address
no shut
int g1/0/22
no switchport
ip address
no shut
exit
ip route 0.0.0.0 0.0.0.0
ip route 0.0.0.0 0.0.0.0  254
ip routing
router ospf 1
network  0.0.0.0 area 0
network  0.0.0.0 area 0
network  0.0.0.0 area 0
network  0.0.0.0 area 0
network  0.0.0.0 area 0
default-information originate



## Mordor Switch 2

enable secret C1sc0R0cks
service password-encryption
hostname
int vlan 1
ip address  
exit
ip default-gateway
int fa0/2
switchport mode access
switchport access vlan 200
int fa0/3
switchport mode access
switchport access vlan 100
Int range g0/1-2
switchport mode trunk
switchport trunk allowed vlan 1,100,200
int fa0/1
no switchport mode trunk
no switchport trunk allowed vlan
shutdown



## Numenor Switch 1

enable secret C1sc0R0cks
service password-encryption
hostname
vlan 2
int g0/1
switchport mode trunk
switchport trunk allowed vlan all
int fa0/2
switchport mode access
switchport access vlan 2
no shut



## Gondor Layer 3 Switch 1

enable secret C1sc0R0cks
service password-encryption
hostname
int g1/0/1
no switchport
ip address
no shut
int g1/0/2
no switchport
ip address
no shut
int g1/0/3
no switchport
ip address
no shut
int g1/0/10
no switchport
ip address
no shut
int g1/0/24
no switchport
ip address
no shut
int g1/0/23
no switchport
ip address
no shut
int g1/0/22
no switchport
ip address
no shut
exit
ip routing
ip route 0.0.0.0 0.0.0.0
ip route 0.0.0.0 0.0.0.0  254
router ospf 1
network  0.0.0.0 area 0
network  0.0.0.0 area 0
network  0.0.0.0 area 0
network  0.0.0.0 area 0
network  0.0.0.0 area 0
default-information originate



## Gondor Router 1

enable secret C1sc0R0cks
service password-encryption
hostname
int g0/0
ip address
no shut
int g0/1
ip address
no shut
int g0/2
ip address
no shut
exit
router ospf 1
network  0.0.0.0 area 0
network  0.0.0.0 area 0
network  0.0.0.0 area 0
exit
int g0/0
ip ospf cost 10
int g0/2
ip ospf cost 30
exit
ip ssh version 2
ip domain-name
crypto key generate rsa general-keys modulus
username  secret
line vty 0 4
transport input ssh
login local
line vty 5 15
shutdown



## Mordor Layer 3 Switch 2

enable secret C1sc0R0cks
service password-encryption
hostname
int g1/0/1
no switchport
ip address
no shut
int g1/0/2
no switchport
ip address
no shut
int g1/0/3
no switchport
ip address
no shut
int vlan 1
ip address
no shut
vlan 100
int vlan 100
ip address
no shut
vlan 200
int vlan 200
ip address
no shut
int g1/0/4
switchport mode trunk
switchport trunk allowed vlan 1,100,200
exit
ip routing
router ospf 1
network  0.0.0.0 area 0
network  0.0.0.0 area 0
network  0.0.0.0 area 0
network  0.0.0.0 area 0
network  0.0.0.0 area 0
network  0.0.0.0 area 0
exit
int g1/0/1
ip ospf cost 10
int g1/0/2
ip ospf cost 30



## Mordor Switch 1

enable secret C1sc0R0cks
service password-encryption
hostname
int vlan 1
ip address
no shut
exit
ip default-gateway
int fa0/2
switchport mode access
switchport access vlan 100
no shut
int fa0/3
switchport mode access
switchport access vlan 200
no shut
int range g0/1-2
switchport mode trunk
switchport trunk allowed vlan 1,100,200
int fa0/1
no switchport mode trunk
no switchport trunk allowed vlan
shutdown



## Numenor Router 1

enable secret C1sc0R0cks
service password-encryption
hostname
int g0/0
ip address
no shut
int g0/1
no shut
int g0/1.1
encapsulation dot1q 1
ip address
int g0/1.2
encapsulation dot1q 2
ip address
int g0/2
ip address
no shut
exit
router ospf 1
network  0.0.0.0 area 0
network  0.0.0.0 area 0
network  0.0.0.0 area 0
network  0.0.0.0 area 0
exit
int g0/0
ip ospf cost 10
int g0/2
ip ospf cost 30
int g0/0
no desc
exit
ip ssh version 2
ip domain-name
crypto key generate rsa general-keys modulus
username  secret
line vty 0 4
transport input ssh
login local
line vty 5 15
shutdown

