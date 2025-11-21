# Enumeration

# Assetfinder

Also use to look for subdomains, and assets related to tesla.

```bash
Find and saved on the txt file.
assetfinder tesla.com >> tesla-subs.txt

Specify to only find subdomains
assetfinder --subs-only tesla.com    
```

# Amass

Also a tool for subdomain hunting. Created by OWASP. 

```bash
amass enum -d tesla.com
```

# HTTProbe

Use this to ensure that the host is alive. 

```bash
cat tesla.com/recon/final.txt | httprobe -s -p https:443 | sed 's/https\?:\/\///' | tr -d ':443'
```

![image.png](Enumeration/image.png)

# **GoWitness****

This tool goes and takes a screenshot of a website. 

```bash
gowitness scan single -u https://tesla.com https://tesla.com --write-screenshots 

```