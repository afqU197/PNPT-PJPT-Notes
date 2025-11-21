# Domain Enumeration with ldapdomaindump

What if IPv6 attack is not available but we gain access to an account?

First Make a directory and cd into the directory and run the command from ldapdomaindump. 

If we haven't move inside the directory we can select the directory with a “-o” indicating the directory. 

```bash
mkdir marvel.local
sudo ldapdomaindump ldaps://192.168.137.136 -u 'MARVEL\fcastle' -p Password1
```

With this we can look at the main groups and users, domain policies, users by groups and domain computers letting me know the architecture of the computers. Same as IPv6 attack.