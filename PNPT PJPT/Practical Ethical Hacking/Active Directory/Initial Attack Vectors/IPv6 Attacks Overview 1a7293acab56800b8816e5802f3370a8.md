# IPv6 Attacks Overview

Most of the times in a windows environment the PC is using IPv4 and not IPv6, because of that usually nobody is doing DNS for IPv6. Because of that the DNS server for IPv6 can be spoofed. This might ask us to login to the Domain Controller which can be access with the NTLM information received from a machine being turn on and sending it through LDAP relay. This is called Man in the Middle 6. MitM6. Recommendation to do it in small sprints of 10 mins max. 

```bash
sudo impacket-ntlmrelayx -6 -t ldaps://192.168.137.136 -wh fakewpad.marvel.local -l lootme
sudo mitm6 -d marvel.local

```

![image.png](IPv6%20Attacks%20Overview/image.png)

![image.png](IPv6%20Attacks%20Overview/image%201.png)

After one machine is turn on again the tools begging listening and compiling the corresponding documents/”loot”.

![image.png](IPv6%20Attacks%20Overview/image%202.png)

If an account has never being log in it might be a honeypot attack. 

Also pay attention to older OS as they can be more vulnerable to attacks. 

Files that can have more important information are: domain_computers, domain_groups and domain_users

![image.png](IPv6%20Attacks%20Overview/image%203.png)

![image.png](IPv6%20Attacks%20Overview/image%204.png)

![image.png](IPv6%20Attacks%20Overview/image%205.png)

With that user created we can run secretsdump.py

## Mitigations

- Disable IPv6 internally. But not the best ideas as it can cause internal problems.
- Create blocks instead of allow prevents the attack from working.

![image.png](IPv6%20Attacks%20Overview/image%206.png)

- If WPAD is not being used it can be disable via group policy.
- Prevent the relay to LDAP and LADPS by enabling LDAP signing and LDAP channel binding, similar to SMB sing attack mitigation.
- Move administrative user to the protected users group or marking them as Account sensitive and cannot delegate, which will prevent any impersonation of that user via delegation.