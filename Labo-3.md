Team members : 
- Théo Cahuzac
- Bastien Eloin
- Nathan Brico
- Robin Clarembaux

### Preriquisite 
before installing a windows server, we need to make some space in the storage. In order to do that we will wipe the ZFS disk and create a directory in the hyps1401 and the datacenter

<img width="379" height="265" alt="Capture d&#39;écran 2025-11-25 135532" src="https://github.com/user-attachments/assets/da7a9067-9b59-42d0-891f-c6924cc2d7b4" />





Installation
# 📘 Documentation : Déploiement d'un Contrôleur de Domaine Active Directory

## 1. Introduction
This document describes the full procedure to install and configure an Active Directory and Domain Controller on a windows server 2025 virtual machine on a proxmox.

* **Objectives :** 
- Deploy a functionnal Active Directory domain
- Configure a DNS, DHCP and file services
- Create a basic Organizational units, groups and users
* **Infrastructure :** Virtualisation (Proxmox).
* **OS :** Windows Server 2025.
* **Network :** static IP.

---

## 3. Server Preparation

### 3.1 Configuration Réseau
Before doing anything we need to go in the file explorer, go in the disk D: and execute the same file as the screenshot : 
<img width="926" height="707" alt="Capture d&#39;écran 2025-12-07 130906" src="https://github.com/user-attachments/assets/65d77356-57a5-493c-b573-d642ed5ef5b1" />


---

Assign a static IP address to the Domain COntroller.
We configure : 
- IP address 10.14.0.239/24
- Gateway : 10.14.0.254
- DNS server : 10.14.0.239 (we will configure the DNS later)

We also renamed the server using a meaningful hostname (must be set before promoting the machine).

TODO : change the screenshot with one that has the correct ip address.
<img width="600" alt="System Properties" src="https://github.com/user-attachments/assets/b3b513ea-eb49-407e-9c68-27bc3000ae40" />

---





to configure the domain name we have to click on the flag on the navigation bar and click to configure the domain.

Our domain is : 
**mycompany.lab**

## 4. Add roles and features wizard : 
To add roles we click on "add roles" and chose "role-based installation", select the server from the server pool (server0101) then like on the screenshots, add the roles the Domain controller will have (Active Directory Domain Service, DNS, DHCP, File Sharing).
After that we just need to complete the installation.

<img width="893" height="636" alt="Capture d&#39;écran 2025-12-07 131839" src="https://github.com/user-attachments/assets/f137c0df-6a75-4682-82e2-9464cba529d8" />

<img width="413" height="462" alt="Capture d&#39;écran 2025-12-07 132108" src="https://github.com/user-attachments/assets/df93aceb-2574-44be-9f96-e280730f37bd" />

---

If we go back to the control panel, we will se a flag with some notifications. We need to click on each of them to complete the installation.
<img width="1112" height="582" alt="Capture d&#39;écran 2025-12-07 134712" src="https://github.com/user-attachments/assets/9babe3c2-2015-4517-b614-1c527caebc29" />


5# Domain controller promotion  (DCPROMO equivalent)
After AD DS is installed, the server must be promoted to a Domain Controller.
In order to do that we need to create a new forest.

Choose : "Add a new forest" and enter the root domain "mycompany.local".

<img width="800" alt="Install Type" src="https://github.com/user-attachments/assets/71acb769-ff0d-4da3-92fb-c4ca403e9b81" />

---
The functionnal level of the new forest ist Windows Server 2025 (after the config it can be set higher but never lower).
We selected the DNS and Global Catalog option then entered a strong password.

<img width="800" alt="Select Role" src="https://github.com/user-attachments/assets/9760c90a-7f4e-456a-a4d7-4ff72c155052" />

---


A DNS delegation warning appears, this is normal since this is the first domain controller in the forest. Nothing has to be done here.
We continue until we can click the install button.

<img width="800" alt="Confirm Install" src="https://github.com/user-attachments/assets/51c3bfcb-3d04-4929-a5bc-a056cdf847f0" />

---

## 5. Creating an Organizational Unit, Group and User
Now we check the Organization units and we will create an OU "groups" because the OU "users" and "computers" already exists. (on the dashboard, click on tools and click on "Active directory Users and Computers"
We create the OU Groups, inside we create a group. then in the OU Users we create our user and we add him to the group recently created.


<img width="457" height="515" alt="Capture d&#39;écran 2025-12-09 200225" src="https://github.com/user-attachments/assets/b1577f62-038e-4674-8a88-fd5e6b2dbe30" />

---

As for now, we will go on the other windows server VM (the client). The procedure to install the vm is the same as the first VM.
Like the first VM, we give him a static ip (10.14.0.240/24, same gateway, same DNS).
To add the second vm in the domain, we need to go to "local server" (like when we change the name of the pc) and click on change workgroup/domain then put the domain name, enter the credentials and we are accepted in the domain.
To test if it worked, we can log into the client server with the previously created user (theo or stu14).
<img width="787" height="522" alt="Capture d&#39;écran 2025-12-09 210415" src="https://github.com/user-attachments/assets/c159b586-3574-4229-9b3d-9db7a16e36af" />

4 ## Domain Management


TODO : GPO (NPT, password, rdp)



1. What does the acronym "fsmo" stand for in this course? Briefly explain the
associated concept.

2. What is a GPO? What is it for?
=>  Group Policy Objet, set of rules and configurations automaticly applied to users and groups of a domain. To restraint, grant access, etc. to certain users.

3. In User Groups, what is the difference between a Security Group and a Distribution
Group? What are the possible scopes of a Security Group and what does each
scope mean?
=> A security group is used to assign permissions to ressources in an Active Directory, for exemple it can be used to gives access to files or apply other Group policies. "A distribution group is intended exclusively for email distribution to multiple users simultaneously and cannot be used to grant permissions or access rights."
