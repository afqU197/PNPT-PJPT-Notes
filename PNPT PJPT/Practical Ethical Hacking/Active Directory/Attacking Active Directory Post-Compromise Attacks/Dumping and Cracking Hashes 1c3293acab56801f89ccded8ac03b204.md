# Dumping and Cracking Hashes

```bash
impacket-secretsdump MARVEL.local/fcastle:'Password1'@192.168.137.137

```

![image.png](Dumping%20and%20Cracking%20Hashes/image.png)

Primary capture the SAM hashes. Important to only try to crack the ones from the users and admin. 

Wdigest is avaible on Windows 8 and Windows Server 2012 and older versions. This will show the password on cleartext. Also wdigest can be switch on with an attack, but this generates the risk of leaving it on for a pentest making it more vulnerable. 

Try to dump every single secret for all the machines that previous got access and collect everything that is not duplicate. 

```bash
impacket-secretsdump administrator:@192.168.137.137 -hashes aad3b435b51404eeaad3b435b51404ee:7facdc498ed1680c4fd1448319a8c04f

```

![image.png](Dumping%20and%20Cracking%20Hashes/image%201.png)

To break the hash from an NTLM we only need the NT portion. After the “:”