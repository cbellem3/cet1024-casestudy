# CET1024 Case Study
For this Case Study our group has been assigned to configure a securre, reliable,
and scalable enterprise network that allows employees from all three different sites
to communicate with one another. 

Document - [Fall 2026 Case Study](https://mycambrian-my.sharepoint.com/:w:/r/personal/a00325614_mycambrian_ca/Documents/Case%20Study-CET1024/Fall%202026%20Case%20Study.docx?d=wad0f82f1a9cb45aa902f585af82a6957&csf=1&web=1&e=9sKxOy) 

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
