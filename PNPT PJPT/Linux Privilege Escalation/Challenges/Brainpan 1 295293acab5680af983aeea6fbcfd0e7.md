# Brainpan 1

nmap -p22,80 -sCV -Pn 10.10.223.154    

nmap -p9999,10000 -sCV -Pn 10.10.39.220
gobuster dir -u [http://10.10.39.220:10000](http://10.10.39.220:10000/) -w /usr/share/wordlists/dirb/common.txt -t 15 -x php,html,txt -q

![image.png](Brainpan%201/image.png)

![image.png](Brainpan%201/image%201.png)

nc 10.10.39.220 9999

![image.png](Brainpan%201/image%202.png)