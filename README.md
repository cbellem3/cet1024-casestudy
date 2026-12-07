# CET1024 Case Study
For this Case Study our group has been assigned to configure a securre, reliable,
and scalable enterprise network that allows employees from all three different sites
to communicate with one another. 

## 1) Summary of Requirements Configured
- HQ & B1 - Use a traditional three-tier network architecture
- B2 - Use a simplified two-tier achitecture
- PAT configured on the HQ-RTR Edge Router 
- SSH enabled on all devices, while Telnet is disabled. 
  Only IT users are permitted to remotely connect to network devices

Domain **CET1017.com** with the users, 'Admin' and 'chamelin'.

## 2) Important Notes
Additionally, in each site the end devices receive an IP address from DHCP given by the
sites first Distribution L3 switch. 
  - All three VLANs have a DHCP pool configured. 
