# Windows Active Directory Lab
###

This project documents my practical experience using Windows Active Directory and Windows Server environments. It demonstrates foundational skills in setting up a domain, installing Active Directory Domain Services and Domain Name Services (DNS) roles and features, creating a new forest and domain, and setting the server as the local network DNS server. 

## Utilities Used
###
* Windows Active Directory
## Environments Used
###
* Windows Server 2025
* DNS
## Project walkthrough:
###
I started by changing the server's IPv4 address from dynamically configured to a static IP address. A static IP address for the domain controller is crucial as it helps maintain network reliability. 

<img width="991" height="494" alt="image" src="https://github.com/user-attachments/assets/be0d05c5-a5ec-4431-bb75-b9188d7f5630" />



In this step, I started the Add Roles and Features wizard to install Active Directory Domain Services and DNS server. I then clicked on the flag icon to promote the server to domain controller and followed the wizard. I made sure to click on the create a new forest setting and also named the domain. 

<img width="787" height="566" alt="image" src="https://github.com/user-attachments/assets/f3bf0747-0226-46ba-9ddb-fd32ad44cca0" />


This concluded the preliminary setup of the domain controller. I configured the server's IP address to a static IP address, installed Active Directory Domain Services, DNS server, and promoted the server to domain controller. Now that I've created the domain and domain controller, I can start adding users, groups, computers, and organizational units. 



