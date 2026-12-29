#  **Построение маршрутизации на основе протокола ISIS**
![Схема](ISIS.png)

 ##   *На основе данных лабораторной работы №1 производим настройки*
#### Формирование net адреса ISIS производим на основе адреса Loopback0

### *LEAF1*
    interface Ethernet1
     description to_Spine1
     no switchport
     ip address 10.20.0.0/31
     isis enable lab
     isis network point-to-point
     
     
    interface Ethernet2
     description to_Spine2
     no switchport
     ip address 10.20.0.2/31
     isis enable lab
     isis network point-to-point
     
    interface Ethernet3
     description to_Spine3
     no switchport
     ip address 10.20.0.4/31
     isis enable lab
     isis network point-to-point  
     
    interface Loopback0
     ip address 10.255.1.1/32
     isis enable lab

     router isis lab
     net 49.0001.0102.5500.1001.00
     is-type level-2
      address-family ipv4 unicast
     
    
     
### *LEAF2*
    interface Ethernet1
     description to_Spine1
     no switchport
     ip address 10.20.0.6/31
     isis enable lab
     isis network point-to-point
     
    interface Ethernet2
     description to_Spine2
     no switchport
     ip address 10.20.0.8/31
     isis enable lab
     isis network point-to-point
     
    interface Ethernet3
     description to_Spine3
     no switchport
     ip address 10.20.0.10/31
     isis enable lab
     isis network point-to-point 

    interface Loopback0
     ip address 10.255.1.2/32
     isis enable lab

     router isis lab
     net 49.0001.0102.5500.1002.00
     is-type level-2
     address-family ipv4 unicast
    

 ### *LEAF3*
    interface Ethernet1
     description Spine1
     no switchport
     ip address 10.20.0.12/31
     isis enable lab
     isis network point-to-point
    
    
    interface Ethernet2
     description Spine2
     no switchport
     ip address 10.20.0.14/31
     isis enable lab
     isis network point-to-point
    

    interface Ethernet3
     description Spine3
     no switchport
     ip address 10.20.0.16/31
     isis enable lab
     isis network point-to-point
    

    interface Loopback0
     ip address 10.255.1.3/32
     isis enable lab

     router isis lab
     net 49.0001.0102.5500.1001.00
     is-type level-2
     address-family ipv4 unicast

    

  ### *SPINE1*
     interface Ethernet1
      description to_Leaf1
      no switchport
      ip address 10.20.0.1/31
      isis enable lab
      isis network point-to-point
     

     interface Ethernet2
      description to_Leaf2
      no switchport
      ip address 10.20.0.7/31
      isis enable lab
      isis network point-to-point
     

     interface Ethernet3
      description to_Leaf3
      no switchport
      ip address 10.20.0.13/31
      isis enable lab
      isis network point-to-point

     interface Loopback0
      ip address 10.255.2.1/32
      isis enable lab

      router isis lab
      net 49.0001.0102.5500.2001.00
      is-type level-2
      address-family ipv4 unicast
      
  
    

   ### *SPINE2*
      interface Ethernet1
       description to_Leaf1
       no switchport
       ip address 10.20.0.3/31
       isis enable lab
       isis network point-to-point
       

      interface Ethernet2
       description to_Leaf2
       no switchport
       ip address 10.20.0.9/31
       isis enable lab
       isis network point-to-point
      

      interface Ethernet3
       description to_Leaf3
       no switchport
       ip address 10.20.0.15/31
       isis enable lab
       isis network point-to-point

       interface Loopback0
       ip address 10.255.2.2/32
       isis enable lab

       router isis lab
       net 49.0001.0102.5500.2002.00
       is-type level-2
       address-family ipv4 unicast
       

   ### *SPINE3*
      interface Ethernet1
       description to_Leaf1
       no switchport
       ip address 10.20.0.5/31
       isis enable lab
       isis network point-to-point
       

      interface Ethernet2
       description to_Leaf2
       no switchport
       ip address 10.20.0.11/31
       isis enable lab
       isis network point-to-point
       

      interface Ethernet3
       description to_Leaf3
       no switchport
       ip address 10.20.0.17/31
       isis enable lab
       isis network point-to-point
      

      interface Loopback0
       ip address 10.255.2.3/32
       isis enable lab

       router isis lab
     
       net 49.0001.0102.5500.2003.00
       is-type level-2
       address-family ipv4 unicast
   

   


