

## Prerequisite : 
- install a second Domain Controller (same as the third lab but instead of creating a new domain, we add the newly domain controller to the existing domain).



## Scenarios : 

The domain controller that holds the Schema Master role is turned off.
=> If the schema master is unavaible the other Domain Controller cannot change the schema. They can still access it because they have a copy of it but the only one that has a read/write autorization is the schema master.

Tools > ADSI Edit, connect to the Schema Naming Context.

In ADSI Edit: Connect to... > Select a well known Naming Context > Schema

Add a New Attribute by right-clicking on Attributes > Create Attribute

It will display an error