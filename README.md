# CET1024 Case Study
For this Case Study our group has been assigned to configure a secure, reliable, and scalable enterprise network that allows employees from all three different sites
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

####  Site & Vlan Subnet Table 
  |     Site    |     Vlan ID    |     Description    |     IP Address Range     |     Subnet Mask & Citation       |
|-------------|----------------|--------------------|--------------------------|----------------------------------|
|     HQ      |     10         |     Faculty        |     192.168.0.0-63       |     255.255.255.192     (/26)    |
|     HQ      |     20         |     Staff          |     192.168.0.64-127     |     255.255.255.192     (/26)    |
|     HQ      |     30         |     IT             |     192.168.0.128-191    |     255.255.255.192     (/26)    |
|     B1      |     10         |     Faculty        |     192.168.1.0-63       |     255.255.255.192     (/26)    |
|     B1      |     20         |     Staff          |     192.168.1.64-127     |     255.255.255.192     (/26)    |
|     B1      |     30         |     IT             |     192.168.1.128-191    |     255.255.255.192     (/26)    |
|     B2      |     10         |     Faculty        |     192.168.2.0-63       |     255.255.255.192     (/26)    |
|     B2      |     20         |     Staff          |     192.168.2.64-127     |     255.255.255.192     (/26)    |
|     B2      |     30         |     IT             |     192.168.2.128-191    |     255.255.255.192     (/26)    |

#### Layer 3 Device Addressing Table
|     Source Device     |     Source Address    |     Destination Device    |     Destination Address    |     Netmask            |
|-----------------------|-----------------------|---------------------------|----------------------------|------------------------|
|     HQ-D1 G1/0/2      |     192.168.99.1      |     HQ-D2 G1/0/2          |     192.168.99.2           |     255.255.255.252    |
|     HQ-D1 G1/0/1      |     192.168.99.5      |     HQ-CORE G1/0/11       |     192.168.99.6           |     255.255.255.252    |
|     HQ-D2 G1/0/1      |     192.168.99.9      |     HQ-CORE G1/0/12       |     192.168.99.10          |     255.255.255.252    |
|     B1-D1 G1/0/2      |     192.168.99.13     |     B1-D2     G1/0/2      |     192.168.99.14          |     255.255.255.252    |
|     B1-D1 G1/0/1      |     192.168.99.17     |     B1-CORE G1/0/11       |     192.168.99.18          |     255.255.255.252    |
|     B1-D2 G1/0/1      |     192.168.99.21     |     B1-CORE G1/0/12       |     192.168.99.22          |     255.255.255.252    |
|     HQ-CORE G1/0/2    |     192.168.99.25     |     B1-CORE G1/0/2        |     192.168.99.26          |     255.255.255.252    |
|     HQ-CORE G1/0/1    |     192.168.99.29     |     HQ-RTR G0/0/1         |     192.168.99.30          |     255.255.255.252    |
|     B1-CORE G1/0/1    |     192.168.99.33     |     HQ-RTR G0/0/2         |     192.168.99.34          |     255.255.255.252    |
|     HQ-RTR G0/0/0     |     209.165.10.1      |     ISP     G0/0/0        |     209.165.10.2           |     255.255.255.252    |
|     B2-D1 G1/0/2      |     192.168.99.37     |     B2-D2 G1/0/2          |     192.168.99.38          |     255.255.255.252    |
|     B2-D1 G1/0/1      |     192.168.99.41     |     B1-D1 G1/0/11         |     192.168.99.42          |     255.255.255.252    |
|     B2-D2 G1/0/1      |     192.168.99.45     |     B1-D1 G1/0/12         |     192.168.99.46          |     255.255.255.252    |
|     ISP               |     209.165.10.2      |     N/A                   |     N/A                    |     255.255.255.252    |