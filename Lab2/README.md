 #  **Построение маршрутизации на основе протокола OSPF**
 
![Схема](OSPF.png)

 ##   *На основе данных лабораторной работы №1 производим настройки*

### *LEAF1*
    interface Ethernet1
     description to_Spine1
     no switchport
     ip address 10.20.0.0/31
     ip ospf network point-to-point
     ip ospf mtu-ignore
     ip ospf area 0.0.0.0
     
    interface Ethernet2
     description to_Spine2
     no switchport
     ip address 10.20.0.2/31
     ip ospf network point-to-point
     ip ospf mtu-ignore
     ip ospf area 0.0.0.0
     
    interface Ethernet3
     description to_Spine3
     no switchport
     ip address 10.20.0.4/31
     ip ospf network point-to-point
     ip ospf mtu-ignore
     ip ospf area 0.0.0.0
     
    interface Loopback0
     ip address 10.255.1.1/32

     router ospf 1
     router-id 10.255.1.1
     redistribute connected
     network 10.255.1.1/32 area 0.0.0.0
     
### *LEAF2*
    interface Ethernet1
     description to_Spine1
     no switchport
     ip address 10.20.0.6/31
     ip ospf network point-to-point
     ip1 ospf mtu-ignore
     ip ospf area 0.0.0.0
     
    interface Ethernet2
     description to_Spine2
     no switchport
     ip address 10.20.0.8/31
     ip ospf network point-to-point
     ip ospf mtu-ignore
     ip ospf area 0.0.0.0 
     
    interface Ethernet3
     description to_Spine3
     no switchport
     ip address 10.20.0.10/31
     ip ospf network point-to-point
     ip ospf mtu-ignore
     ip ospf area 0.0.0.0

    interface Loopback0
     ip address 10.255.1.2/32

    router ospf 1
     router-id 10.255.1.2
     redistribute connected
     network 10.255.1.2/32 area 0.0.0.0

 ### *LEAF3*
    interface Ethernet1
     description Spine1
     no switchport
     ip address 10.20.0.12/31
     ip ospf network point-to-point
     ip ospf mtu-ignore
     ip ospf area 0.0.0.0
    
    interface Ethernet2
     description Spine2
     no switchport
     ip address 10.20.0.14/31
     ip ospf network point-to-point
     ip ospf mtu-ignore
     ip ospf area 0.0.0.0

    interface Ethernet3
     description Spine3
     no switchport
     ip address 10.20.0.16/31
     ip ospf network point-to-point
     ip ospf mtu-ignore
     ip ospf area 0.0.0.0

    interface Loopback0
     ip address 10.255.1.3/32

    router ospf 1
     router-id 10.255.1.3
     redistribute connected
     network 10.255.1.3/32 area 0.0.0.0

  ### *SPINE1*
     interface Ethernet1
      description to_Leaf1
      no switchport
      ip address 10.20.0.1/31
      ip ospf network point-to-point
      ip ospf mtu-ignore
      ip ospf area 0.0.0.0

     interface Ethernet2
      description to_Leaf2
      no switchport
      ip address 10.20.0.7/31
      ip ospf network point-to-point
      ip ospf mtu-ignore
      ip ospf area 0.0.0.0

     interface Ethernet3
      description to_Leaf3
      no switchport
      ip address 10.20.0.13/31
      ip ospf network point-to-point
      ip ospf mtu-ignore
      ip ospf area 0.0.0.0

     interface Loopback0
      ip address 10.255.2.1/32
  
     router ospf 1
      router-id 10.255.2.1
      redistribute connected
      network 10.255.2.1/32 area 0.0.0.0

   ### *SPINE2*
      interface Ethernet1
       description to_Leaf1
       no switchport
       ip address 10.20.0.3/31
       ip ospf network point-to-point
       ip ospf mtu-ignore
       ip ospf area 0.0.0.0

      interface Ethernet2
       description to_Leaf2
       no switchport
       ip address 10.20.0.9/31
       ip ospf network point-to-point
       ip ospf mtu-ignore
       ip ospf area 0.0.0.0

      interface Ethernet3
       description to_Leaf3
       no switchport
       ip address 10.20.0.15/31
       ip ospf network point-to-point
       ip ospf mtu-ignore
       ip ospf area 0.0.0.0

   ### *SPINE3*
      interface Ethernet1
       description to_Leaf1
       no switchport
       ip address 10.20.0.5/31
       ip ospf network point-to-point
       ip ospf mtu-ignore
       ip ospf area 0.0.0.0

      interface Ethernet2
       description to_Leaf2
       no switchport
       ip address 10.20.0.11/31
       ip ospf network point-to-point
       ip ospf mtu-ignore
       ip ospf area 0.0.0.0

      interface Ethernet3
       description to_Leaf3
       no switchport
       ip address 10.20.0.17/31
       ip ospf network point-to-point
       ip ospf mtu-ignore
       ip ospf area 0.0.0.0

      interface Loopback0
       ip address 10.255.2.3/32

      router ospf 1
       router-id 10.255.2.3
       redistribute connected
       network 10.255.2.3/32 area 0.0.0.0

  # *Диагностика протокола OSPF на оборудовании*
  
  ## *Определение соседства OSPF*
   ##### Leaf1#sho ip osp neighbor
       Neighbor ID     Instance VRF      Pri State                  Dead Time   Address         Interface
       10.255.2.1      1        default  0   FULL                   00:00:34    10.20.0.1       Ethernet1
       10.255.2.2      1        default  0   FULL                   00:00:32    10.20.0.3       Ethernet2
       10.255.2.3      1        default  0   FULL                   00:00:36    10.20.0.5       Ethernet3

   ##### Leaf2#sho ip ospf neighbor
        Neighbor ID     Instance VRF      Pri State                  Dead Time   Address         Interface
        10.255.2.2      1        default  0   FULL                   00:00:29    10.20.0.9       Ethernet2
        10.255.2.1      1        default  0   FULL                   00:00:30    10.20.0.7       Ethernet1
        10.255.2.3      1        default  0   FULL                   00:00:33    10.20.0.11      Ethernet3

   ##### Leaf3#sho ip ospf neighbor 
         Neighbor ID     Instance VRF      Pri State                  Dead Time   Address         Interface
         10.255.2.2      1        default  0   FULL                   00:00:30    10.20.0.15      Ethernet2
         10.255.2.1      1        default  0   FULL                   00:00:29    10.20.0.13      Ethernet1
         10.255.2.3      1        default  0   FULL                   00:00:36    10.20.0.17      Ethernet3

   ##### Spine1#sho ip osp neighbor 
         Neighbor ID     Instance VRF      Pri State                  Dead Time   Address         Interface
         10.255.1.2      1        default  0   FULL                   00:00:36    10.20.0.6       Ethernet2
         10.255.1.1      1        default  0   FULL                   00:00:30    10.20.0.0       Ethernet1
         10.255.1.3      1        default  0   FULL                   00:00:34    10.20.0.12      Ethernet3

   ##### Spine2#sho ip ospf neighbor 
         Neighbor ID     Instance VRF      Pri State                  Dead Time   Address         Interface
         10.255.1.2      1        default  0   FULL                   00:00:38    10.20.0.8       Ethernet2
         10.255.1.1      1        default  0   FULL                   00:00:33    10.20.0.2       Ethernet1
         10.255.1.3      1        default  0   FULL                   00:00:38    10.20.0.14      Ethernet3

   ##### Spine3#sho ip ospf neighbor 
         Neighbor ID     Instance VRF      Pri State                  Dead Time   Address         Interface
         10.255.1.2      1        default  0   FULL                   00:00:30    10.20.0.10      Ethernet2
         10.255.1.1      1        default  0   FULL                   00:00:29    10.20.0.4       Ethernet1
         10.255.1.3      1        default  0   FULL                   00:00:33    10.20.0.16      Ethernet3
         

   ## *Таблица маршрутизации*
   ##### Leaf1#sho ip route 
       C        10.20.0.0/31
           directly connected, Ethernet1
       C        10.20.0.2/31
           directly connected, Ethernet2
       C        10.20.0.4/31
           directly connected, Ethernet3
       O        10.20.0.6/31 [110/20]
           via 10.20.0.1, Ethernet1
       O        10.20.0.8/31 [110/20]
           via 10.20.0.3, Ethernet2
       O        10.20.0.10/31 [110/20]
           via 10.20.0.5, Ethernet3
       O        10.20.0.12/31 [110/20]
           via 10.20.0.1, Ethernet1
       O        10.20.0.14/31 [110/20]
           via 10.20.0.3, Ethernet2
       O        10.20.0.16/31 [110/20]
           via 10.20.0.5, Ethernet3
       C        10.255.1.1/32
           directly connected, Loopback0
       O        10.255.1.2/32 [110/30]
           via 10.20.0.1, Ethernet1
           via 10.20.0.3, Ethernet2
           via 10.20.0.5, Ethernet3
       O        10.255.1.3/32 [110/30]
           via 10.20.0.1, Ethernet1
           via 10.20.0.3, Ethernet2
           via 10.20.0.5, Ethernet3
       O        10.255.2.1/32 [110/20]
           via 10.20.0.1, Ethernet1
       O        10.255.2.2/32 [110/20]
           via 10.20.0.3, Ethernet2
       O        10.255.2.3/32 [110/20]
           via 10.20.0.5, Ethernet3

  ##### Leaf2#sho ip route
       O        10.20.0.0/31 [110/20]
           via 10.20.0.7, Ethernet1
       O        10.20.0.2/31 [110/20]
           via 10.20.0.9, Ethernet2
       O        10.20.0.4/31 [110/20]
           via 10.20.0.11, Ethernet3
       C        10.20.0.6/31
           directly connected, Ethernet1
       C        10.20.0.8/31
           directly connected, Ethernet2
       C        10.20.0.10/31
           directly connected, Ethernet3
       O        10.20.0.12/31 [110/20]
           via 10.20.0.7, Ethernet1
       O        10.20.0.14/31 [110/20]
           via 10.20.0.9, Ethernet2
       O        10.20.0.16/31 [110/20]
           via 10.20.0.11, Ethernet3
       O        10.255.1.1/32 [110/30]
           via 10.20.0.7, Ethernet1
           via 10.20.0.9, Ethernet2
           via 10.20.0.11, Ethernet3
       C        10.255.1.2/32
           directly connected, Loopback0
       O        10.255.1.3/32 [110/30]
           via 10.20.0.7, Ethernet1
           via 10.20.0.9, Ethernet2
           via 10.20.0.11, Ethernet3
       O        10.255.2.1/32 [110/20]
           via 10.20.0.7, Ethernet1
       O        10.255.2.2/32 [110/20]
           via 10.20.0.9, Ethernet2
       O        10.255.2.3/32 [110/20]
           via 10.20.0.11, Ethernet3

   ##### Leaf3#sho ip route 
       O        10.20.0.0/31 [110/20]
           via 10.20.0.13, Ethernet1
       O        10.20.0.2/31 [110/20]
           via 10.20.0.15, Ethernet2
       O        10.20.0.4/31 [110/20]
           via 10.20.0.17, Ethernet3
       O        10.20.0.6/31 [110/20]
           via 10.20.0.13, Ethernet1
       O        10.20.0.8/31 [110/20]
           via 10.20.0.15, Ethernet2
       O        10.20.0.10/31 [110/20]
           via 10.20.0.17, Ethernet3
       C        10.20.0.12/31
           directly connected, Ethernet1
       C        10.20.0.14/31
           directly connected, Ethernet2
       C        10.20.0.16/31
           directly connected, Ethernet3
       O        10.255.1.1/32 [110/30]
           via 10.20.0.13, Ethernet1
           via 10.20.0.15, Ethernet2
           via 10.20.0.17, Ethernet3
       O        10.255.1.2/32 [110/30]
           via 10.20.0.13, Ethernet1
           via 10.20.0.15, Ethernet2
           via 10.20.0.17, Ethernet3
       C        10.255.1.3/32
           directly connected, Loopback0
       O        10.255.2.1/32 [110/20]
           via 10.20.0.13, Ethernet1
       O        10.255.2.2/32 [110/20]
           via 10.20.0.15, Ethernet2
       O        10.255.2.3/32 [110/20]
           via 10.20.0.17, Ethernet3

   ##### Spine1#sho ip route
       C        10.20.0.0/31
           directly connected, Ethernet1
       O        10.20.0.2/31 [110/20]
           via 10.20.0.0, Ethernet1
       O        10.20.0.4/31 [110/20]
           via 10.20.0.0, Ethernet1
       C        10.20.0.6/31
           directly connected, Ethernet2
       O        10.20.0.8/31 [110/20]
           via 10.20.0.6, Ethernet2
       O        10.20.0.10/31 [110/20]
           via 10.20.0.6, Ethernet2
       C        10.20.0.12/31
           directly connected, Ethernet3
       O        10.20.0.14/31 [110/20]
           via 10.20.0.12, Ethernet3
       O        10.20.0.16/31 [110/20]
           via 10.20.0.12, Ethernet3
       O        10.255.1.1/32 [110/20]
           via 10.20.0.0, Ethernet1
       O        10.255.1.2/32 [110/20]
           via 10.20.0.6, Ethernet2
       O        10.255.1.3/32 [110/20]
           via 10.20.0.12, Ethernet3
       C        10.255.2.1/32
           directly connected, Loopback0
       O        10.255.2.2/32 [110/30]
           via 10.20.0.0, Ethernet1
           via 10.20.0.6, Ethernet2
           via 10.20.0.12, Ethernet3
       O        10.255.2.3/32 [110/30]
           via 10.20.0.0, Ethernet1
           via 10.20.0.6, Ethernet2
           via 10.20.0.12, Ethernet3

 ##### Spine2#sho ip route 
       O        10.20.0.0/31 [110/20]
           via 10.20.0.2, Ethernet1
       C        10.20.0.2/31
           directly connected, Ethernet1
       O        10.20.0.4/31 [110/20]
           via 10.20.0.2, Ethernet1
       O        10.20.0.6/31 [110/20]
           via 10.20.0.8, Ethernet2
       C        10.20.0.8/31
           directly connected, Ethernet2
       O        10.20.0.10/31 [110/20]
           via 10.20.0.8, Ethernet2
       O        10.20.0.12/31 [110/20]
           via 10.20.0.14, Ethernet3
       C        10.20.0.14/31
           directly connected, Ethernet3
       O        10.20.0.16/31 [110/20]
           via 10.20.0.14, Ethernet3
       O        10.255.1.1/32 [110/20]
           via 10.20.0.2, Ethernet1
       O        10.255.1.2/32 [110/20]
           via 10.20.0.8, Ethernet2
       O        10.255.1.3/32 [110/20]
           via 10.20.0.14, Ethernet3
       O        10.255.2.1/32 [110/30]
           via 10.20.0.2, Ethernet1
           via 10.20.0.8, Ethernet2
           via 10.20.0.14, Ethernet3
       C        10.255.2.2/32
           directly connected, Loopback0
       O        10.255.2.3/32 [110/30]
           via 10.20.0.2, Ethernet1
           via 10.20.0.8, Ethernet2
           via 10.20.0.14, Ethernet3

  ##### Spine3#sho ip route
       O        10.20.0.0/31 [110/20]
           via 10.20.0.4, Ethernet1
       O        10.20.0.2/31 [110/20]
           via 10.20.0.4, Ethernet1
       C        10.20.0.4/31
           directly connected, Ethernet1
       O        10.20.0.6/31 [110/20]
           via 10.20.0.10, Ethernet2
       O        10.20.0.8/31 [110/20]
           via 10.20.0.10, Ethernet2
       C        10.20.0.10/31
           directly connected, Ethernet2
       O        10.20.0.12/31 [110/20]
           via 10.20.0.16, Ethernet3
       O        10.20.0.14/31 [110/20]
           via 10.20.0.16, Ethernet3
       C        10.20.0.16/31
           directly connected, Ethernet3
       O        10.255.1.1/32 [110/20]
           via 10.20.0.4, Ethernet1
       O        10.255.1.2/32 [110/20]
           via 10.20.0.10, Ethernet2
       O        10.255.1.3/32 [110/20]
           via 10.20.0.16, Ethernet3
       O        10.255.2.1/32 [110/30]
           via 10.20.0.4, Ethernet1
           via 10.20.0.10, Ethernet2
           via 10.20.0.16, Ethernet3
       O        10.255.2.2/32 [110/30]
           via 10.20.0.4, Ethernet1
           via 10.20.0.10, Ethernet2
           via 10.20.0.16, Ethernet3
       C        10.255.2.3/32
           directly connected, Loopback0

  ## Вывод:
 ###### По полученным данным мы видим, что соседство OSPF устанавливается. В таблице маршрутизации присутствуют маршруты, полученные по протоколу OSPF.
