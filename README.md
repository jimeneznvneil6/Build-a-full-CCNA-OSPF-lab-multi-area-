IP Addressing Scheme
🔹 AREA 1 (LAN1 - Left)
PC1: 192.168.1.10/24
R1 G0/0: 192.168.1.1/24
🔹 AREA 0 (Backbone)
R1 G0/1 ↔ R2 G0/0: 10.0.12.0/30
R1: 10.0.12.1
R2: 10.0.12.2
R2 G0/1 ↔ R3 G0/0: 10.0.23.0/30
R2: 10.0.23.1
R3: 10.0.23.2
🔹 AREA 2 (LAN2 - Right)
PC2: 192.168.2.10/24
R3 G0/1: 192.168.2.1/24

R1 

enable
conf t
hostname R1
interface g0/0
 ip address 192.168.1.1 255.255.255.0
 no shutdown
interface g0/1
 ip address 10.0.12.1 255.255.255.252
 no shutdown
router ospf 1
 router-id 1.1.1.1
network 192.168.1.0 0.0.0.255 area 1
 network 10.0.12.0 0.0.0.3 area 0

 R2

 enable
conf t
hostname R2
interface g0/0
 ip address 10.0.12.2 255.255.255.252
 no shutdown
interface g0/1
 ip address 10.0.23.1 255.255.255.252
 no shutdown
router ospf 1
 router-id 2.2.2.2
 network 10.0.12.0 0.0.0.3 area 0
 network 10.0.23.0 0.0.0.3 area 0

 R3

 enable
conf t
hostname R3
interface g0/0
 ip address 10.0.23.2 255.255.255.252
 no shutdown
interface g0/1
 ip address 192.168.2.1 255.255.255.0
 no shutdown
router ospf 1
 router-id 3.3.3.3
 network 10.0.23.0 0.0.0.3 area 0
 network 192.168.2.0 0.0.0.255 area 2

 Check OSPF neighbors-show ip ospf neighbor
 Check routing table-show ip route
 Check OSPF process-show ip ospf
 From PC1:-ping 192.168.2.10
 From R1:-ping 192.168.2.1

 SecureCRT Usage (Best Practice Setup)

For each router:

Create SSH sessions:
R1: 192.168.1.1
R2: 10.0.12.2
R3: 192.168.2.1
Save sessions:
R1-OSPF
R2-CORE
R3-EDGE
Use tabbed sessions for:

✔ simultaneous monitoring
✔ routing table comparison
✔ fast troubleshooting

On R3:
router ospf 1
area 2 stub

Troubleshooting Checklist

show ip ospf interface
show ip protocols
