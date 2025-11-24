Team members : 
- Théo Cahuzac
- Bastien Eloin
- Nathan Brico
- Robin Clarembaux


## Our Infrastructure : 

<img width="1393" height="693" alt="image" src="https://github.com/user-attachments/assets/b860752b-e400-4730-8509-75ff9bafa6c7" />


### fwns1401

| Name       | IPv4           | MAC address          |
|------------|----------------|-----------------------|
| stuMgm     | 172.31.80.214  | bc:24:11:D5:27:9F     |
| stuWan     | 172.31.90.14   | bc:24:11:4D:C1:25     |
| stuVmNet   | /              | bc:24:11:09:02:23     |
| vmnets.140 | 10.14.0.254    |                       |


### hyp1401

| Name       | IPv4          | MAC address          |
|------------|---------------|-----------------------|
| stuMgm     | 172.31.80.14  | bc:24:11:85:98:1E     |
| stuMig     | /             | bc:24:11:78:91:46     |
| stuVmNet   | /             | bc:24:11:41:bc:86     |
| vmnets.140 | 10.14.0.253   |                       |
| stuSan     | /             | bc:24:11:17:E1:DD     |


## How to complete the first lab : 
Before diving into the setup, we first need to access the virtual machine on the hypervisor using proxmox.

There are 2 possible ways to do this : 
1. With RDP connection from an EPHEC computer (we will use that)
2. With web access using https://hyp-01.lab.ephec-ti.be/

We belong to group 14, which means that our assigned IP address to access proxmox via rdp is : 
193.190.65.82:33893

### Getting started : 
The first step toward a solid infrastructure is setting up a firewall.
For this lab, we will use pfSense, which will only act as a router for now.

Once connected to proxmox : 
1. Select the hypervisor 3 (it is the one associated to our group)
2. Choose the node fwns1401
3. Start the virtual machine and open the Console tab to install pfSense

<img width="1800" height="965" alt="pfSense installation screen" src="https://github.com/user-attachments/assets/a56cc0ae-ff39-46b0-a6d4-1612427fa508" />

We already configured pfSense beforehand, but for clarity we will include screenshots from the PDF from moodle to make the setup easier to follow.

Like the pdf : when prompted, we assigned the following configuration to the WAN interface (attached to stuWan) : 

- IP address : 172.31.90.14/24 (14 is our group id)
- Gateway : 172.31.90.254
- DNS Server : 172.31.90.254

<img width="851" height="492" alt="pfSense WAN configuration" src="https://github.com/user-attachments/assets/92077e0c-5097-494c-9def-093d62a6ea26" />

***

After setting up the interfaces, we skipped the remaining steps until pfSense installation was complete.

Once PfSense is installed and running, we will assign each interface to a different network (LAN, WAN, OPT1)

<img width="895" height="438" alt="Capture d'écran 2025-10-22 150651" src="https://github.com/user-attachments/assets/db7a9e88-5f2f-4b8d-b4da-99cf431bf305" />

And we need to type y (yes) to continue the configuration process.

the next interface looks like this : 

<img width="896" height="535" alt="Capture d'écran 2025-10-22 151022" src="https://github.com/user-attachments/assets/d778352d-2b13-4058-9fed-4fccaf5c39e9" />

The newt step is to Assign ip addresses, to do so w'll select the 2 options and enter 2 in the console.

The ip address for the different interfaces : 
- WAN interface : 172.31.90.14/24 (14 is the Group id)
- LAN interface : 192.31.90.254/24 (=> it is the gateway for our local network, when given the choice to set it as default, enter "y").
- OPT1

Enter n for all choices (revert http, dhcp, etc.) except to set the gateway as default-gateway, and never activate dhcp anywhere.

Once finished with WAN, you are back to the choice screen, this time we will configure the lan, enter 2 and then 2 again to select the LAN interface.

The ip addresse for the LAN is 172.31.80.214/24 (once again, 14 is the group id)
And type n for erverything else (except when they ask for a subnet, put 24)

Your screen should look like this now (with a different number instead of 14 in the ip addresses)
<img width="879" height="501" alt="Capture d'écran 2025-10-22 152650" src="https://github.com/user-attachments/assets/464847b8-19a7-42ce-af86-fa9208e5db1a" />



Now that the basics are covered, we can access the GUI of the firewall and configure it.

In order to complete the next steps, we need to be on a EPHEC computer like said before.
We can either be at the EPHEC or use a virtual desktop (we are going to use that).

first, make a rdp connection to access the correct jump server : 

<img width="900" height="410" alt="Capture d'écran 2025-10-22 153422" src="https://github.com/user-attachments/assets/441ecff9-db8a-4064-a8e2-3ecafd6120f0" />

then we enter the correct infos
<img width="915" height="850" alt="Capture d'écran 2025-10-22 153436" src="https://github.com/user-attachments/assets/a5dd4f47-3da0-4e5f-8888-3edd2f64436c" />

and then we can enter the firewall ip in the browser to access the firewall
<img width="959" height="892" alt="Capture d'écran 2025-10-22 153508" src="https://github.com/user-attachments/assets/5ed3aa78-b175-4730-8130-8bc6ea1c4b49" />

onc connected we can see this : 
<img width="962" height="905" alt="Capture d'écran 2025-10-22 153845" src="https://github.com/user-attachments/assets/890a0a85-6071-4703-8bb0-4f04cdbf995c" />


Configuration : 
to access internet, we need to configure a VLAN interface (because we use a virtual machine)
to do so, we need to go to Interfaces/Assignements/VLANs and create a VLAN 140 (14 = group id) as the VLAN tag, and put OPT1 as the parent interface

Go back to Interfaces/Assignements and add the newly created interface, then click on it (OPT2) and select the "enable interface" option.
Then select "Static ipv4" for the "IPV4 Configuration Type" option. And enter a static ipv4 address : 10.14.0.254/24 (do not forget the /24).
Save and do not forget to apply the changes.

Go to Firewall/Rules, select OPT2 and create a new rule. For the protocol select "any"
now let's go to Services/DHCP server, select the option "enable DHCP server on the interface OPT2" and for the address pool range => 10.14.0.50 - 10.14.0.100




Now that our pfSense firewall is properly configured, we need to set up our Proxmox network. 

Firstly, we will set up the “linux bridge”. To do this, go to the network tab in the hypervisor: Create a new Linux Bridge named vmnets with the following settings:  

No IP address assigned 
VLAN aware: enabled 
Bridge port: Select the physical interface connected to the stuVmNet network 
The configuration is not directly applied, so click the “Apply configuration” on the top to apply it. 

<img width="535" height="292" alt="image" src="https://github.com/user-attachments/assets/ee1ae30a-9c55-49d6-8c9e-6b445025fe8b" />

After this, we will set up the ZFS storage. To do this: Go to Disks → ZFS tab. 

Create a ZFS volume using the two available disks 

This will provide redundant storage. 

<img width="488" height="271" alt="image" src="https://github.com/user-attachments/assets/c77d55cc-107e-421f-8863-6918a4205954" />


After, click on download from URL and paste the Debian ISO image. 

<img width="410" height="144" alt="image" src="https://github.com/user-attachments/assets/5c1e9e82-a3d5-4780-b063-9696fe23b588" />



### Validation 
To check if we did everything the rigth way,we create a linux vlan with the name vmNet.140 and the ip address 10.14.0.253/24
<img width="751" height="448" alt="Capture d&#39;écran 2025-11-23 144335" src="https://github.com/user-attachments/assets/280a5b3d-380b-4ee9-8e2a-b08cb1966a74" />

And now we test if we can ping 10.14.0.254 
<img width="1540" height="670" alt="Capture d&#39;écran 2025-11-23 144504" src="https://github.com/user-attachments/assets/a26cd1d2-cc56-41b3-8689-684f11069ef8" />


### Virtual machine 
And finally, the virutal machine. 
we can now deploy the first virtual machine. From proxmox gui, select "create vm" and use these specs :  8 GB VirtIO disk,  network bridge vmnets with VLAN tag 140. Disable the VM firewall for now.

<img width="940" height="695" alt="Capture d&#39;écran 2025-11-23 115401" src="https://github.com/user-attachments/assets/0e5f29c5-86f9-46c3-89cd-4977eea5d20e" />

***

Then install debian 13 and check if it can reach internet :
<img width="1588" height="762" alt="Capture d&#39;écran 2025-11-23 143731" src="https://github.com/user-attachments/assets/f87b5abf-33b1-411d-90eb-f6b50116eaf3" />





