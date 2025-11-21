# Active Directory

[Initial Attack Vectors](Active%20Directory/Initial%20Attack%20Vectors%2018a293acab56803495f2fe873bfe09dd.md)

[Post-Compromise Enumeration](Active%20Directory/Post-Compromise%20Enumeration%201a9293acab56805b8000cfcd5fb99335.md)

[**Attacking Active Directory: Post-Compromise Attacks**](Active%20Directory/Attacking%20Active%20Directory%20Post-Compromise%20Attacks%201bd293acab5680c3aa9aecd7635af853.md)

[**We've Compromised the Domain - Now What?**](Active%20Directory/We've%20Compromised%20the%20Domain%20-%20Now%20What%201c9293acab568051b3dff792ffe2991a.md)

[**Additional Active Directory Attacks**](Active%20Directory/Additional%20Active%20Directory%20Attacks%201db293acab56809aac78fa9a912d809b.md)

[**AD Case Study**](Active%20Directory/AD%20Case%20Study%201dc293acab56805993cad63fb7b7773c.md)

[**Post Exploitation**](Active%20Directory/Post%20Exploitation%201dd293acab5680bdb429cea86d001369.md)

![image.png](Active%20Directory/image.png)

Like a phone book for windows. Identity manager services created by Microsoft and the most popular. Identity happens through Kerberos tickets. Not only windows can work with active directory, this can authenticate to AD via RADIUS or LDAP. Most of the companies use active directory in their environment. It can be attack by their features, trust access and components. 

## Physical Active Directory Components

![image.png](Active%20Directory/image%201.png)

Domain Controller: most important physical controller. What controls everything, it host the phone book, and provides authorization and authentication. Provides administrative access. Like setting up group policies and changing user passwords. 

AD Data Store: contain all the database files and information for users, services and apps. Contains a file name **Ntds.dit** file. In the file it can be stored password hashes. 

## Logical Active Directory Components

![image.png](Active%20Directory/image%202.png)

AD Schema:  Rule book and blueprint defining every type of object that can be stored in the directory. 

![image.png](Active%20Directory/image%203.png)

Domains: are use to group and manage objects in an organization. It can be a web domain or a local domain. Boundary for applying policies. 

Domain Trees: hierarchy of domains. With parent and child domains. By default this creates a 2 way transitive trust with other domains. 

Forest: collection of domain trees. Share a common schema and common configuration partition. To get a Domain Admin in a forest doesn't necessary means that it is an enterprise admin, but if elevated to an enterprise admin it might be possible to cross forests. 

Organization Units (OUs): this are containers that contain users, groups, computers and other OU. It can be apply policies to those units. 

Trusts: 

![image.png](Active%20Directory/image%204.png)

Objects: 

![image.png](Active%20Directory/image%205.png)

P@$$w0rd!

Password!

MYpassword123#

Password1

Password2

Password1!