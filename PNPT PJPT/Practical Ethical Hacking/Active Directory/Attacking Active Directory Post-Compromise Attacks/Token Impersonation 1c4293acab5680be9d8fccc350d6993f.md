# Token Impersonation

What is a token? This are like cookies for computer. This are temporary keys that allows you to access a system/network without having to provide credentials each time you access a file. 

2 types:

- Delegate: create for login into a machine or using a Remote Desktop
- Impersonate: “non-interactive” such as attaching a network drive or a domain logon script.

Why these tokens are bad? 

In metasploit we can run an Token Impersonation and see which tokens are available and also impersonate a user. 

1. Load Metasploit

```bash
msfconsole
```

1. Search for psexec and use the exploit/windows/smb/psexec. At this time it was “use 24”
2. Search for the options, and set the require fields, in this case RHOSTS, SMBDomain, SMBPass, SMBUser, and Payload

![image.png](Token%20Impersonation/image.png)

1. When run, it can be checked with the shell command if we access correctly. Also we can use “load” with a tab to see the different modules that load can use. 

![image.png](Token%20Impersonation/image%201.png)

1. Load incognito module and then list_tokens

![image.png](Token%20Impersonation/image%202.png)

1. We can impersonate a token

![image.png](Token%20Impersonation/image%203.png)

1. To get back to authority system we can use the “rev2self” command and check with the “getuid” command.
2. If the administrator logins into the machine we can see it now in the list_tokens -u, now we can impersonate the administrator

![image.png](Token%20Impersonation/image%204.png)

1. Create a new user, by using a shell and give it domain access:

```bash
shell
net user /add hawkeye Password1@ /domain
net group "Domain Admins" hawkeye /ADD /DOMAIN
```

1. In a new terminal use secrets dump on the new user to check it is created. NOTE: you should use the IP of the Domain Admin as none other user should have access. 

```bash
sudo impacket-secretsdump MARVEL.local/hawkeye:'Password1@'@192.168.137.136
```

# Mitigations

Limit the User/group token creation permission.

Account Tiering

Local Admin Restriction