# Scanning & Enumeration

## **Scanning with Nmap**

We want to check on the kioptrix ip from our Kali machine. For this we need to check on our IP first.

 

```bash
#to check on our IP
ifconfig
#to scan the IPs connected to the same network with netdiscover
sudo netdiscover -r 192.168.137.0/24 
```

![image.png](Scanning%20&%20Enumeration/image.png)

![image.png](Scanning%20&%20Enumeration/image%201.png)

### NMAP

Network mapper use to scan open ports and services by doing something similar to the 3 way handshake. 

```bash
nmap -T4 -p- -A 192.168.137.130
nmap -p- --open -sS --min-rate 5000 -vvv -n -Pn 10.0.0.25
```

## Enumerating HTTP and HTTPS

It is not that common to attack SSH more than default credentials and some minor exploits so it is not ideal to take a lot of effort into attacking that port. Ideally if open to attack port 80 and 443.

First we can check on the IP address on both 80 and 443 port.

![image.png](Scanning%20&%20Enumeration/image%202.png)

If the user have this ports open then they don't have a good security hygiene and what else might be there.

![image.png](Scanning%20&%20Enumeration/image%203.png)

### Nikto

A scanner tool to find web vulnerabilities but it can have problems if the company has good security. 

```bash
nikto -h http://192.168.137.130 
```

![image.png](Scanning%20&%20Enumeration/image%204.png)

As the enumeration keeps advancing it is important to take screenshots and notes on the results we got. 

### Dirbuster/Dirb/FFUF/Gobuster

```bash
#Very similar options with some advantages
#Shell based similar to dirbuster/slow
dirb http://192.168.137.130
#GUI tool version/slow
dirbuster&
#Shell based, very quick but not as in deepth
ffuf -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt:FUZZ -u http://192.168.137.130/FUZZ
```

Looking for well know directories from an specific list and navigate to these.

  

![image.png](Scanning%20&%20Enumeration/image%205.png)

The search can take several minutes but once it if finished we can check the different tabs to see what it has found. Ex:

![image.png](Scanning%20&%20Enumeration/image%206.png)

In this case the usage folder opened a web page with some information. For a correct enumeration it should be check all of the links. 

## **Enumerating SMB**

### Metasploit

It is an exploitation framework. It can do exploits, also auxiliary modules that are like scanning an enumeration, post modules that can do post exploitation, payloads and much more.

```bash
#Activate
msfconsole
#looking for smb enumeration
search smb
#To use the module we want we can copy the path or the number and the use function
use auxiliary/scanner/smb/smb_versionInterrupt
use 390
#To gather more information on the module once inside
info
#For setting a parametter
set RHOSTS 192.168.137.130
#To start the command
run
```

![image.png](Scanning%20&%20Enumeration/image%207.png)

![image.png](Scanning%20&%20Enumeration/image%208.png)

### SMB Client

Potentially see files that might give information. 

```bash
smbclient -L \\\\192.168.137.130\\
smbclient \\\\192.168.137.130\\ADMIN$
smbclient \\\\192.168.137.130\\IPC$
```

## **Enumerating SSH**

If Nmap doesnt give the SSH information, we can try connecting through ssh to see if there are any banners with information. 

## **Researching Potential Vulnerabilities**

From the notes that we have from our enumeration we can prioritize the search on the possible exploits from the better ones to the less good ones. Starting with our port 80 and Apache server information, then our nikto info on possible remote exploitation, SMB info, Webalizer info from the subdomains search and finally SSH. For this we can look from google for the exploits. 

```bash
#To search from the shell in case the VM we are using doesnt have a GUI
searchsploit Samba 2
searchsploit openSSH
searchsploit mod ssl 2
```

## **Scanning with Nessus**

Scan private IP addresses for vulnerabilities and OS. Nessus can do different type of scans the most common are Basic Network Scan and Advanced Scan.

![image.png](Scanning%20&%20Enumeration/image%209.png)

For our scan on Kioptrix we found 27 critical vulnerabilities, 47 high, 55 medium, 8 low and 72 informative. In a vulnerability test, we only check for the low hanging fruits but we can attach the Nessus scan as part of the results with the connection checks to the enumeration info that we obtained before. 

```bash
sudo service nessusd start
/bin/systemctl start nessusd.service
https://kali:8834/#/
S42T-3UX8-7BZ2-5LHR-6KBU
```