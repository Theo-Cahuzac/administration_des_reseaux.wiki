Team members : 

- Théo Cahuzac
- Bastien Eloin
- Nathan Brico
- Robin Clarembaux



**Addresse that needs to be noted for later use.**

| Adresse MAC           | Interface | Hyperviseur | Réseau        |
|-----------------------|-----------|-------------|----------------|
| bc:24:11:41:bc:86     | ens19     | hyp1401     | stuVmNets      |
| bc:24:11:AA:14:05     | ens19     | hyp1402     | stuVmNets      |


Quick look at what the network is going to look like once the labo 2 is finished. 

<img width="1073" height="606" alt="Capture d&#39;écran 2025-11-25 104419" src="https://github.com/user-attachments/assets/3c284558-8cf8-437e-88a2-8600f095da97" />


***



### Prerequisite : 
We had to install another debian vm, but we didn't have enough space for a full 8go GUI debian, so we installed a basic debian without GUI.
For the second proxmox, nothing too difficult. The only thing is to give it the IP -> 172.31.80.114/24 and put the ip address on the **Mgmt bridge**, not the lan.

### Configuration
First, we need to use RDP to connect throught the jump server. Then, on each hypervisor we need to create **3 linux bridges**. 
* Bridge named _san_
  * ip : 10.250.0.14 (hyps1401) and 10.250.0.114 (hyps1402)
  * link it with the ens21 (physical interface for **stuSan**
  * mtu = 9000

* Bridge named _migration_
  * ip : 10.250.1.14 (hyps1401) and 10.250.1.114 (hyps1402)
  * link it with the ens20 (physical interface for **stuMig**

* Bridge called vmNet (this one should already be created on the hyps1401)
  * no ip 
  * enable vlan
  * link it with ens19 (physical interface for stuVmNet)

Do not forget to apply the new config on each machine.

**The results** : 

<img width="1419" height="420" alt="Capture d&#39;écran 2025-11-24 181908" src="https://github.com/user-attachments/assets/4df6185e-9d03-40e6-b80d-2bc5858305c4" />


***


### Creation of the cluster 
In the first hypervisor we create the cluster, via : 
 Datacenter > Cluster > Create Cluster
we name it "**cluster-14**" and use the migration bridge for the cluster network.

Next, we need the required information to join the cluster with hyps1402 : 
Datacenter > Cluster > Join Information   => copy the really long token

<img width="1000" height="317" alt="Capture d&#39;écran 2025-11-24 182227" src="https://github.com/user-attachments/assets/4dd02d04-c2a2-4fa8-946d-c994e9c11e70" />

***

On hyps1402, instead of creating a cluster, choose "join Cluster" and paste the token.

Hooray the cluster is up : 
<img width="1336" height="333" alt="Capture d&#39;écran 2025-11-24 182432" src="https://github.com/user-attachments/assets/78c6e93c-f9c7-4307-bddd-003bba958342" />


***


Now that the cluster is up and the migration network is configured, we can set up the SAN.
=> datacenter machines > options > migration settings 

<img width="617" height="328" alt="Capture d&#39;écran 2025-11-24 182639" src="https://github.com/user-attachments/assets/48c3b6f7-cac2-4cda-8e37-9e0943e10e1a" />

***


### Configuring the SAN 
now that the cluster is up and the migrate network is also up, we can focus on the SAN. First create a new iSCSI by going in Datacenter  storage > add> iSCSI
The id can be set as you like, the portal is 10.250.0.203 (the id of the hypervisor our group is in so the 3), nodes set to ALL (no restrictions), and chose the target with the group id in it (for us it is 14).

<img width="754" height="321" alt="Capture d&#39;écran 2025-11-24 182911" src="https://github.com/user-attachments/assets/77fe4ea1-169e-4dbd-a430-549f6164a9b1" />

Secondly we need to create a new LVM : datacenter > storage > add > LVM

Once again, the id is free to chose. However, the base storage is the iSCSI disk that we created earlier, the base volume is the only available. chose the "Shared" option and again, the Node set to "ALL (No restriction)".

<img width="1600" height="683" alt="Capture d&#39;écran 2025-11-24 152016" src="https://github.com/user-attachments/assets/e493e687-5d22-46d8-bfd9-c0e1bbd15051" />


### Validation 
AMAZING, we have a fully functional cluster. BUT, before celebrating this wonderfull news we still have to check if everything works.
In order to do so, we migrated the debian2 virtual machine from the hyp1401 to the 1402 and it worked. Then we started a ping from debian1 virtual machine on hyp1401 to the debian2 on hyp1402.

<img width="374" height="689" alt="Capture d&#39;écran 2025-11-24 152053" src="https://github.com/user-attachments/assets/01bf5c49-0bc2-47d1-9f85-4bda3623c7f2" />

***


We encoutered an issue while trying to migrate the debian2 VM, to fix this issue we had to go to the settings and change the CD/DVD drive setting like on the screenshot : 

<img width="832" height="95" alt="Capture d&#39;écran 2025-11-24 183938" src="https://github.com/user-attachments/assets/923574bd-d61b-43b1-a20c-cea5c81ec77f" />


***

Then we migrated, and pinged. Everything works just fine.

<img width="746" height="380" alt="Capture d&#39;écran 2025-11-24 152223" src="https://github.com/user-attachments/assets/72a85491-a4c2-42d1-a891-f5420c754192" />
<img width="364" height="549" alt="Capture d&#39;écran 2025-11-24 180111" src="https://github.com/user-attachments/assets/a6dd82ae-30af-40e1-88f2-41214bf8a77e" />
<img width="835" height="551" alt="Capture d&#39;écran 2025-11-24 180443" src="https://github.com/user-attachments/assets/5ef19c87-c1cb-48d3-b63b-09bb9945ee3c" />


