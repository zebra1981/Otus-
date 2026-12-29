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
   
 # *Диагностика протокола ISIS на оборудовании*
 ## *Определение соседства ISIS* 

    Leaf1#sho isis neighbors  
    Instance  VRF      System Id        Type Interface          SNPA              State Hold time   Circuit Id          
    lab       default  Spine1           L2   Ethernet1          P2P               UP    29          17                  
    lab       default  Spine2           L2   Ethernet2          P2P               UP    25          14                  
    lab       default  Spine3           L2   Ethernet3          P2P               UP    26          1B  

    Leaf2#show isis neighbors  
    Instance  VRF      System Id        Type Interface          SNPA              State Hold time   Circuit Id          
    lab       default  Spine1           L2   Ethernet1          P2P               UP    27          18                  
    lab       default  Spine2           L2   Ethernet2          P2P               UP    24          16                  
    lab       default  Spine3           L2   Ethernet3          P2P               UP    22          1D            

    Leaf3#show isis neighbors  
    Instance  VRF      System Id        Type Interface          SNPA              State Hold time   Circuit Id          
    lab       default  Spine1           L2   Ethernet1          P2P               UP    28          15                  
    lab       default  Spine2           L2   Ethernet2          P2P               UP    28          13                  
    lab       default  Spine3           L2   Ethernet3          P2P               UP    29          1F    

   ## *Таблица маршрутизации*
 
   #### Leaf1#sho ip route isis
    
     I L2     10.20.0.6/31 [115/20]
           via 10.20.0.1, Ethernet1
     I L2     10.20.0.8/31 [115/20]
           via 10.20.0.3, Ethernet2
     I L2     10.20.0.10/31 [115/20]
           via 10.20.0.5, Ethernet3
     I L2     10.20.0.12/31 [115/20]
           via 10.20.0.1, Ethernet1
     I L2     10.20.0.14/31 [115/20]
           via 10.20.0.3, Ethernet2
     I L2     10.20.0.16/31 [115/20]
           via 10.20.0.5, Ethernet3
     I L2     10.255.1.2/32 [115/30]
           via 10.20.0.1, Ethernet1
           via 10.20.0.3, Ethernet2
           via 10.20.0.5, Ethernet3
     I L2     10.255.1.3/32 [115/30]
           via 10.20.0.1, Ethernet1
           via 10.20.0.3, Ethernet2
           via 10.20.0.5, Ethernet3
     I L2     10.255.2.1/32 [115/20]
           via 10.20.0.1, Ethernet1
     I L2     10.255.2.2/32 [115/20]
           via 10.20.0.3, Ethernet2
     I L2     10.255.2.3/32 [115/20]
           via 10.20.0.5, Ethernet3

   ### Leaf2#sho ip route isis
     I L2     10.20.0.0/31 [115/20]
           via 10.20.0.7, Ethernet1
     I L2     10.20.0.2/31 [115/20]
           via 10.20.0.9, Ethernet2
     I L2     10.20.0.4/31 [115/20]
           via 10.20.0.11, Ethernet3
     I L2     10.20.0.12/31 [115/20]
           via 10.20.0.7, Ethernet1
     I L2     10.20.0.14/31 [115/20]
           via 10.20.0.9, Ethernet2
     I L2     10.20.0.16/31 [115/20]
           via 10.20.0.11, Ethernet3
     I L2     10.255.1.1/32 [115/30]
           via 10.20.0.7, Ethernet1
           via 10.20.0.9, Ethernet2
           via 10.20.0.11, Ethernet3
     I L2     10.255.1.3/32 [115/30]
           via 10.20.0.7, Ethernet1
           via 10.20.0.9, Ethernet2
           via 10.20.0.11, Ethernet3
     I L2     10.255.2.1/32 [115/20]
           via 10.20.0.7, Ethernet1
     I L2     10.255.2.2/32 [115/20]
           via 10.20.0.9, Ethernet2
     I L2     10.255.2.3/32 [115/20]
           via 10.20.0.11, Ethernet3

   ### Leaf3#sho ip route isis
            I L2     10.20.0.0/31 [115/20]
           via 10.20.0.13, Ethernet1
            I L2     10.20.0.2/31 [115/20]
           via 10.20.0.15, Ethernet2
            I L2     10.20.0.4/31 [115/20]
           via 10.20.0.17, Ethernet3
            I L2     10.20.0.6/31 [115/20]
           via 10.20.0.13, Ethernet1
            I L2     10.20.0.8/31 [115/20]
           via 10.20.0.15, Ethernet2
            I L2     10.20.0.10/31 [115/20]
           via 10.20.0.17, Ethernet3
            I L2     10.255.1.1/32 [115/30]
           via 10.20.0.13, Ethernet1
           via 10.20.0.15, Ethernet2
           via 10.20.0.17, Ethernet3
            I L2     10.255.1.2/32 [115/30]
           via 10.20.0.13, Ethernet1
           via 10.20.0.15, Ethernet2
           via 10.20.0.17, Ethernet3
            I L2     10.255.2.1/32 [115/20]
           via 10.20.0.13, Ethernet1
            I L2     10.255.2.2/32 [115/20]
           via 10.20.0.15, Ethernet2
            I L2     10.255.2.3/32 [115/20]
           via 10.20.0.17, Ethernet3

   #### Spine1#sho ip route isis
            I L2     10.20.0.2/31 [115/20]
           via 10.20.0.0, Ethernet1
            I L2     10.20.0.4/31 [115/20]
           via 10.20.0.0, Ethernet1
            I L2     10.20.0.8/31 [115/20]
           via 10.20.0.6, Ethernet2
            I L2     10.20.0.10/31 [115/20]
           via 10.20.0.6, Ethernet2
            I L2     10.20.0.14/31 [115/20]
           via 10.20.0.12, Ethernet3
            I L2     10.20.0.16/31 [115/20]
           via 10.20.0.12, Ethernet3
            I L2     10.255.1.1/32 [115/20]
           via 10.20.0.0, Ethernet1
            I L2     10.255.1.2/32 [115/20]
           via 10.20.0.6, Ethernet2
            I L2     10.255.1.3/32 [115/20]
           via 10.20.0.12, Ethernet3
            I L2     10.255.2.2/32 [115/30]
           via 10.20.0.0, Ethernet1
           via 10.20.0.6, Ethernet2
           via 10.20.0.12, Ethernet3
            I L2     10.255.2.3/32 [115/30]
           via 10.20.0.0, Ethernet1
           via 10.20.0.6, Ethernet2
           via 10.20.0.12, Ethernet3

   ### Spine2#show ip route
           I L2     10.20.0.0/31 [115/20]
           via 10.20.0.2, Ethernet1
           I L2     10.20.0.4/31 [115/20]
           via 10.20.0.2, Ethernet1
           I L2     10.20.0.6/31 [115/20]
           via 10.20.0.8, Ethernet2
           I L2     10.20.0.10/31 [115/20]
           via 10.20.0.8, Ethernet2
           I L2     10.20.0.12/31 [115/20]
           via 10.20.0.14, Ethernet3
           I L2     10.20.0.16/31 [115/20]
           via 10.20.0.14, Ethernet3
           I L2     10.255.1.1/32 [115/20]
           via 10.20.0.2, Ethernet1
           I L2     10.255.1.2/32 [115/20]
           via 10.20.0.8, Ethernet2
           I L2     10.255.1.3/32 [115/20]
           via 10.20.0.14, Ethernet3
           I L2     10.255.2.1/32 [115/30]
           via 10.20.0.2, Ethernet1
           via 10.20.0.8, Ethernet2
           via 10.20.0.14, Ethernet3
           I L2     10.255.2.3/32 [115/30]
           via 10.20.0.2, Ethernet1
           via 10.20.0.8, Ethernet2
           via 10.20.0.14, Ethernet3

   ### Spine3#show ip route 
           I L2     10.20.0.0/31 [115/20]
           via 10.20.0.4, Ethernet1
           I L2     10.20.0.2/31 [115/20]
           via 10.20.0.4, Ethernet1
           I L2     10.20.0.6/31 [115/20]
           via 10.20.0.10, Ethernet2
           I L2     10.20.0.8/31 [115/20]
           via 10.20.0.10, Ethernet2
           I L2     10.20.0.12/31 [115/20]
           via 10.20.0.16, Ethernet3
           I L2     10.20.0.14/31 [115/20]
           via 10.20.0.16, Ethernet3
           I L2     10.255.1.1/32 [115/20]
           via 10.20.0.4, Ethernet1
           I L2     10.255.1.2/32 [115/20]
           via 10.20.0.10, Ethernet2
           I L2     10.255.1.3/32 [115/20]
           via 10.20.0.16, Ethernet3
           I L2     10.255.2.1/32 [115/30]
           via 10.20.0.4, Ethernet1
           via 10.20.0.10, Ethernet2
           via 10.20.0.16, Ethernet3
           I L2     10.255.2.2/32 [115/30]
           via 10.20.0.4, Ethernet1
           via 10.20.0.10, Ethernet2
           via 10.20.0.16, Ethernet3
           
    


