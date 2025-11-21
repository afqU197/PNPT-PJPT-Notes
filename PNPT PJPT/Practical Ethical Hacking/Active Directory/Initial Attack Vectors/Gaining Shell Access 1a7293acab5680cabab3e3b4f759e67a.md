# Gaining Shell Access

Different methods to gain a shell

- One example is through metasploit with a password. Run msfconsole to open metasploit. Then search for psexec, we want to use the one of the screenshot : exploit/windows/smb/psexec. Payload to use can be x64 or x32.

![image.png](Gaining%20Shell%20Access/image.png)

![image.png](Gaining%20Shell%20Access/image%201.png)

![image.png](Gaining%20Shell%20Access/image%202.png)

To change the payload:

![image.png](Gaining%20Shell%20Access/image%203.png)

You can use unset or set “option”. to delete a configuration on metasploit, also you can use the command background on a shell to let the session open. 

![image.png](Gaining%20Shell%20Access/image%204.png)

---

- Another option is also through metasploit but with a hash instead.

![image.png](Gaining%20Shell%20Access/image%205.png)

Metasploit is noisy so very good chance to be pick up.

---

- Other option is with impacket [Psexec](http://Psexec.py) similar to metasploit but less noisy and also with a password.

```bash
impacket-psexec MARVEL/fcastle:'Password1'@192.168.137.137

```

![image.png](Gaining%20Shell%20Access/image%206.png)

---

- Same as with metasploit impacket [psexec](http://psexec.py) can also word with hashes

![image.png](Gaining%20Shell%20Access/image%207.png)

Other options in case the antivirus is catching your session use wmiexec or smbexec. 

For this options it should be use **impacket.**