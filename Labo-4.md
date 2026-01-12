Team members : 
- Théo Cahuzac
- Bastien Eloin
- Nathan Brico
- Robin Clarembaux


## Prerequisite : 
- install a second Domain Controller (same as the third lab but instead of creating a new domain, we add the newly domain controller to the existing forest but in a new domain).
For the first 4 scenarios it is better to have both the 2 DC in the same domain or you won't be able to do them. however, for the last scenario you need to have each of the D in a different Domain (but still in the same forest).
(both the DC need to have FSMO roles for their domain. there are FSMO roles for the entire forest (Schema Master) and some are just for the domain (RID / PDC / Infrastructure) ) TODO : change it if i'm wrong


<img width="863" height="636" alt="Capture d&#39;écran 2025-12-21 170632" src="https://github.com/user-attachments/assets/23fa2fdf-0d2b-468d-afcb-d33a7103f5a9" />



***



## Scenarios : 

### scenario 1

The domain controller that holds the Schema Master role is turned off.
=> If the schema master is unavaible the other Domain Controller cannot change the schema. They can still access it because they have a copy of it but the only one that has a read/write autorization is the schema master.

Tools > ADSI Edit, connect to the Schema Naming Context.
In ADSI Edit: Connect to... > Select a well known Naming Context > Schema

Add a New Attribute by right-clicking on Attributes > Create Attribute
It display an error



### Scenario 2

The domain controller that holds the Domain Naming Master role is turned off
Tools > ADDT Edit, It displays an error

it fails because the only one who can modify the forest is the "Domain Naming Master" and since it is offline, we can not reach it

<img width="470" height="209" alt="Capture d&#39;écran 2025-12-21 113110" src="https://github.com/user-attachments/assets/984f69d0-7e2e-425d-8232-593369e7cb2a" />


### Scenario 3 
The domain controller that holds the role of RID Master is turned off

Tools > ADUC > user > create new user. At first it works because each DC has a pool of SID (Security Identifier) used to create new user, once the pool has no more SID avaible it cannot create other without the RID Master.


### Scenario 4

The domain controller that holds the PDC Emulator role is turned off.
Tools > ADUC > user > change password. When we change the password, it works but only localy. It means that if the user connect to this DC the new password will be correct. but if he connects to another, the new one won't work (it will take time for the password change to take effect amongs all the DC if the PDC Emulator is offline, the service won't be down).


### Scenario 5

The domain controller that holds the Infrastructure Master role is turned off.
The Infrastructure Master is responsible for maintaining references to object located in other domain but in the same forest.

When we move the object (user in this case) the object is not imeddiately updated and the SID still points to the old domain.



***


## Failover

Before transfering FMSO roles : 
<img width="750" height="362" alt="Capture d&#39;écran 2025-12-21 112756" src="https://github.com/user-attachments/assets/05e6ea9e-8c6c-4047-a690-39e5adc08b7a" />

After : 


### Steps

On the second DC, open the terminal and enter theses commands :

```
ntdsutil
roles
connections
connect to server DC2
quit
transfer rid master
transfer pdc
quit
quit
```
Confirm each transfer when prompted.

ou faire avec le GUI pour transferer les rôles (au niveau du domaine)
<img width="826" height="710" alt="Capture d&#39;écran 2026-01-12 180104" src="https://github.com/user-attachments/assets/958890f9-1ea7-4c51-89ad-af9768d74ecb" />
<img width="535" height="620" alt="Capture d&#39;écran 2026-01-12 180112" src="https://github.com/user-attachments/assets/f484cf8d-584a-4f2b-9aa5-682d6e35f019" />




To verify : `netdom query fsmo`


**Questions**

1. Impacts of Each FSMO Role Crashing

**Schema Master**
- Cannot modify the schema (add, remove anything)

**Domain Naming Master**
- Cannot create or delete any domain in the forest


**RID Master**
- Cannot create new user/group when the local pool is empty

**PDC Emulator**
- Password changes are not replicated immediatly
- Time synchronization issues

**Infrastructure Master**
- Issues referencing object between domains
