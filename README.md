# Azure-networking-protocols

*In this lab, I explore network traffic between Azure Virtual Machines using Wireshark, focusing on different protocols such as ICMP, SSH, DHCP, DNS, and RDP. I also experiment with Network Security Groups to control inbound and outbound traffic.*
 ---
 
## Operating Systems Used
 - Windows 10 (21H2)
 - Ubuntu Server 20.04

## Observing ICMP traffic
 - Use Remote desktop to connect to window 10 VM  in azure
 - In Window 10 VM install wireshark
 - open wireshark and start packet capture
 - filter for ICMP traffic only


 <img width="781" height="634" alt="image" src="https://github.com/user-attachments/assets/da21e73d-a2a5-49d8-bcb5-5ec2cc9f90c1" />

 
 - Retreive the private IP address of the Ubuntu VM and attempt to ping it from within WIndows 10 VM

   
    <img width="737" height="576" alt="image" src="https://github.com/user-attachments/assets/2321ac61-b656-407d-ac13-c0919bde726b" />

    ---
   
## Configuring a Firewall(Network Security Group)
  - Initciate a non-stop ping from Windows 10 VM to Ubuntu VM

   <img width="368" height="170" alt="image" src="https://github.com/user-attachments/assets/6da40a1d-98d1-4aff-9c14-fa0270af445d" />
   
   - Open the Network Security Group Ubuntu is using and disable incoming ICMP trafficIn Windows, observe the ICMP traffic in WireShark and the command line Ping activity
     
     <img width="551" height="774" alt="image" src="https://github.com/user-attachments/assets/81ca2041-9fae-4450-9e63-9a60b2e87f84" />
     
     <img width="340" height="353" alt="image" src="https://github.com/user-attachments/assets/e3e01846-770d-4304-854d-bbc3f2f48c49" />
     
     <img width="735" height="311" alt="image" src="https://github.com/user-attachments/assets/da186097-a41c-4ee7-a8b5-0484481b2638" />

   - re-enable ICMP traffic for the Network Security GRoup Ubuntu VM is using
   - In Windows 10 VM, observed the ICMP traffic in WireShark and the command line PIng activity resumed
     
     <img width="796" height="376" alt="image" src="https://github.com/user-attachments/assets/5ef09f75-bd99-4474-a283-f85d2b3a9009" />

   -  Stop the ping activity
  
  ---

  
    
