[INSERT PLANTTEXT DIagram]@startuml
nwdiag {

    internet [ shape = cloud ];

internet -- firewall;
internet [address = "10.0.17.X (WAN)"];

firewall-- dc1
firewall [address = "172.16.1.2];
   dc1 -- mgmt1
   mgmt1 [address = "172.16.1.14"];
   
   network LAN {
           address = "172.16.1.x/24"
           
           dc1 [address = "172.16.1.12"];
           
           w1 [address = "172.16.1.100"];
           w2 [address = "172.16.1.160"];
@enduml