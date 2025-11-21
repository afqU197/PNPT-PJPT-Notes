# Blue Virtual Machine Notes

Our IP from our Kali machine.

![image.png](Blue%20Virtual%20Machine%20Notes/image.png)

Looking for the connected virtual machine

![image.png](Blue%20Virtual%20Machine%20Notes/image%201.png)

Nmap results

![image.png](Blue%20Virtual%20Machine%20Notes/image%202.png)

We can see that the port 445 open which if we search is SMB.

Now we can scan for SMB using metasploit using the auxiliary SMB scanner and also SMB client.

Result from metasploit

![image.png](Blue%20Virtual%20Machine%20Notes/image%203.png)

SMBClient Results

![image.png](Blue%20Virtual%20Machine%20Notes/image%204.png)

Using SMB Client we were able to connect to IPC$. But using ls inside didn't gave any information. 

Searching for exploits on the windows 7 ultimate SP1 build 7601, we found that it was susceptible to eternalblue which is included on Metasploit.