## Our Infrastructure : 
**Status** : in progress

**Task**: Create the network schema


## How to complete de first lab : 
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

Once PfSense is installed and running, we will proceed to configure the internal interfaces and test connectivity between the components of our infrastructure.


