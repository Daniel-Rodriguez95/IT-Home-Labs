# IT Home Labs

Hands-on IT support labs built in Microsoft Azure by me, Daniel Rodriguez. Each lab is a step-by-step walkthrough with screenshots, covering the everyday work of a help desk or desktop support technician: managing users in Active Directory, applying Group Policy, controlling file share access, troubleshooting DNS and network traffic, and running a ticketing system.

**Environments:** Microsoft Azure (Virtual Machines, Virtual Networks, Network Security Groups), Windows Server 2025, Windows 11 Pro, Ubuntu Linux
**Languages:** PowerShell
**Tools and services:** Active Directory Domain Services, Group Policy Management, DNS Manager, Remote Desktop, Wireshark, IIS, PHP, MySQL, HeidiSQL, osTicket

## Active Directory

| Lab | What it covers |
| --- | --- |
| [1. Preparing AD Infrastructure in Azure](Active-Directory/Preparing-AD-Infra-Azure/) | Create a resource group, virtual network, a Windows Server domain controller (DC-1) and a Windows 11 client (Client-1); set a static IP and point the client's DNS at the domain controller |
| [2. Deploying Active Directory](Active-Directory/Deploying-AD/) | Install AD DS, promote DC-1 to a domain controller, create OUs and a domain admin, and join Client-1 to the domain |
| [3. Creating Users with PowerShell](Active-Directory/Create-Users-PowerShell/) | Allow domain users to use Remote Desktop and bulk-create user accounts with a PowerShell script |
| [4. Group Policy and Managing Accounts](Active-Directory/Group-Policy-Managing-Accounts/) | Set an account lockout policy; lock, unlock, disable, enable and reset accounts; review security logs in Event Viewer |
| [5. Network File Shares and Permissions](Network-File-Shares-Permissions/) | Create shared folders, set read-only and read/write permissions, and control access with a security group |
| [6. DNS](DNS/) | Create A and CNAME records, verify name resolution, and inspect the local DNS cache and hosts file |

## Networking

| Lab | What it covers |
| --- | --- |
| [7. Azure Compute and Networking](Azure-Compute-Networking/) | Inspect traffic between Azure VMs with Wireshark (ICMP, SSH, DHCP, DNS, RDP) and block or allow it with Network Security Groups |

## Ticketing Systems

| Lab | What it covers |
| --- | --- |
| [8. osTicket Installation](Ticketing-Systems/osTicket-Installation/) | Install osTicket on Windows with IIS, PHP and MySQL, and create its database in HeidiSQL |
| [9. osTicket Configuration](Ticketing-Systems/Post-Installation/) | Set up roles, departments, teams, agents, users, SLA plans and help topics to model a real help desk |

## Contact

[LinkedIn](https://www.linkedin.com/in/rodriguezdanielrv)
