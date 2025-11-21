# ZeroLogon DANGER

- What is ZeroLogon? - [https://www.trendmicro.com/en_us/what-is/zerologon.html](https://www.trendmicro.com/en_us/what-is/zerologon.html)
- dirkjanm CVE-2020-1472 - [https://github.com/dirkjanm/CVE-2020-1472](https://github.com/dirkjanm/CVE-2020-1472)
- SecuraBV ZeroLogon Checker - [https://github.com/SecuraBV/CVE-2020-1472](https://github.com/SecuraBV/CVE-2020-1472)

Critical bug, attacking the domain controller, setting the password to “null” and taking the domain controller. If we do not restored the password we will break the domain controller. 

## Attack

1. Google CVE-2020-1472
2. Do a gitclone form the code on github.
3. Save it on the opt folder.
4. And move to where the directory folder is.
5. Also download the Zerologon tester with SecuraBV ZeroLogon Checker - [https://github.com/SecuraBV/CVE-2020-1472](https://github.com/SecuraBV/CVE-2020-1472) and save it in the folder of the ZeroLogon
6. Do a check to see if the domain is vulnerable.10.0.0

![image.png](ZeroLogon%20DANGER/image.png)

1. If vulnerable, tell the client and be sure that the domain can be restore if not DO NOT PROCEED. 
2. Run the python3 command for the CVE.

![image.png](ZeroLogon%20DANGER/image%201.png)

1. To know if the machine is really exploited, run [secretsdump.py](http://secretsdump.py) 

![image.png](ZeroLogon%20DANGER/image%202.png)

1. Attack is done.

## Restore

1. Copy the administrator hash from the previous secretsdump. 

![image.png](ZeroLogon%20DANGER/image%203.png)

1. Using secrets dump input the following command. 

![image.png](ZeroLogon%20DANGER/image%204.png)

1. Look for a plain text password hex on the data as it will be use to restore the domain controller.

![image.png](ZeroLogon%20DANGER/image%205.png)

1. Run the python3 restore password code. 

![image.png](ZeroLogon%20DANGER/image%206.png)

![image.png](ZeroLogon%20DANGER/image%207.png)