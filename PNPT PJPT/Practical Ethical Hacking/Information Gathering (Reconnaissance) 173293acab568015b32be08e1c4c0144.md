# Information Gathering (Reconnaissance)

## Passive Recon

### Physical/Social

Going on site and doing a physical engagement or also to doing a phishing exercise. We can have location information by using satellite pictures or drones on site. Doing talk with an employee and doing tailgate. Pictures can also have information about batches, desks, etc. 

![image.png](Information%20Gathering%20(Reconnaissance)/image.png)

### Web/Host

Target Validation: check that information is really from the person or company you want to attack and not by mistake from someone else.

Finding Subdomains: with google, nmap, etc.

Fingerprinting: what services are running on the host and website. Version of the services, ports open, etc.

Data Breaches: most common way to get into networks. 

The better enumeration and recon the better the hacker. 

![image.png](Information%20Gathering%20(Reconnaissance)/image%201.png)

## **Identifying Our Target**

For this exercise we are working with Tesla from [bugcrowd.com](http://bugcrowd.com)  Important to read the available targets and out of scopes. 

## **Discovering Email Addresses**

It is important to know, who the people I need to contact is? 

[Hunter.io](http://Hunter.io)  can help with the search of important emails from a company. 

[Phonebook.cz](http://Phonebook.cz) another tool to search for email addresses. 

[Voilanorbert.com](http://Voilanorbert.com) same as [hunter.io](http://hunter.io) 

clearbit connect extension for chrome also available to search for emails. 

emailhippo can help to verify that the emails are real.

[email-checker.net](http://email-checker.net) also can help reviewing the email.

Important to also use forgot password to link another email or number with the current email. 

## **Gathering Breached Credentials with Breach-Parse**

With the breach-parse data and tool we can search for potential breached people with their credentials and passwords. To do an attack spraying. 

```bash
Install: 
sudo ./install.sh

If you don't store the password list (BreachCompilation) in
/opt/breach-parse, specify the location like:

breach-parse @gmail.com gmail.txt "~/Downloads/BreachCompilation/data"

Run breach-parse for instructions
```

## **Hunting Breached Credentials with DeHashed**

Web pages used: Dehashed. 

Methodology:  search by different items of someone we know and check if they have been breached. If so we can check if the breach information is still the one used and also we are able to tight it to more information.  If I can start seeing patterns I can be able to break into that persons account. If we get a hash instead of a password we can look into web pages that can break hashes or try to break it ourselves too. 

## **Hunting Subdomains**

![image.png](Information%20Gathering%20(Reconnaissance)/image%202.png)

This is one of the attack surfaces that can be used. Making the wildcard * know that everything before [tesla.com](http://tesla.com) can be in scope for testing. Ex: testsite.tesla.com

One good way to review more subdomains is using the tool sublist3r

```bash
#Install
apt install sublist3r
#For running
sublist3r
#Ex:
sublist3r -d tesla.com
```

Another option for listing domains is to use [crt.sh](http://crt.sh) 

Ex: %.tesla.com

Other option is OWASP Amass, it is even more complete than the other options but it can take more time to run. 

After all you can test if a web site is alive with a tool like tomnomnom/httprobe

## **Identifying Website Technologies**

[Buildwith.com](http://Buildwith.com) can be use to check what type of tech the page is using for running and frameworks. 

Wappalyzer extension can also be use to check on what type of tech the page is using. 

Other option:

```bash
whatweb
#Ex:
whatweb https://tesla.com
```

## **Information Gathering with Burp Suite**

This is a web proxy, that can intercept web traffic for us. By default it is installed the community edition which is the free and more limited version of Burpsuite. 

To start using burpsuite. The app should be open and started the default process. Then open Firefox and configure the proxy as the following:

![image.png](Information%20Gathering%20(Reconnaissance)/image%203.png)

Once configured on a new tab search for https://burp, then download the certificate and import it on the certificates configuration from Firefox. Once done turn on the intercept options and it will start intercepting the traffic. 

## Google Fu

Be good at searching at google. Use google search syntax.

![image.png](Information%20Gathering%20(Reconnaissance)/image%204.png)

## Utilizing Social Media

We can also use websites like LinkedIn and twitter to obtain more information. For example looking for batch, unlock pcs, software, peoples names, etc. 

## Web Page Source Code

Another thing to do is to look for source code of the web page and see if there is any extra information like comments.