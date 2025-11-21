# Practical Ethical Hacking

[Network Refresher](Practical%20Ethical%20Hacking/Network%20Refresher%20171293acab5680bbac1de6d2e12bf487.md)

[Information Gathering (Reconnaissance)](Practical%20Ethical%20Hacking/Information%20Gathering%20(Reconnaissance)%20173293acab568015b32be08e1c4c0144.md)

[**Scanning & Enumeration**](Practical%20Ethical%20Hacking/Scanning%20&%20Enumeration%20174293acab568034b1d8ce5c7f83182e.md)

[Exploitation Basics](Practical%20Ethical%20Hacking/Exploitation%20Basics%20175293acab5680718ce0d37230ef69ac.md)

[Hacks Walkthroughs](Practical%20Ethical%20Hacking/Hacks%20Walkthroughs%2017a293acab5680a28ad2e8c48eacbaff.md)

[Active Directory](Practical%20Ethical%20Hacking/Active%20Directory%2017c293acab5680eba792fd1d8ec1c1cd.md)

[Web Application ](Practical%20Ethical%20Hacking/Web%20Application%201de293acab5680b399d7ede2db22e006.md)

[Wireless Penetration Testing](Practical%20Ethical%20Hacking/Wireless%20Penetration%20Testing%20200293acab568043b3abd6ceafa29129.md)

[Legal Documents and Report Writing](Practical%20Ethical%20Hacking/Legal%20Documents%20and%20Report%20Writing%20200293acab56808dbe0edb9b0f6d606c.md)

# Foundational Skills

## What is Ethical Hacking?

Hacking ethically for companies that require assessment over their security. Authorization to do this job. Ex: break into a building, hack a car, hack a web page, etc.

## A Day in the Life of an Ethical Hacker

### Types of Pentest

- External Network Pentest: assessing an org from the outside looking in. Methodology focuses on OSINT gathering. We should gather as much intel about the org as possible. Can last from 32 to 40 hours + 8 to 16 for report creation. Most common pentest done. Tend to be a little bit cheaper than other types of pentests.
- Internal Network Pentest: security from inside of the network. Methodology focuses heavily on Active Directory Attacks as all companies use active directory. Can last between 32 to 40 hours with another 8- 16 for report.
- Web application Pentest: second most done pentest. Most certainly there are more web pages than home networks. Methodology focuses heavily on web based attacks and the OWASP testing guidelines. Typically last 32 to 40 hours with 8 to 16 for report writing.
- Wireless Pentest: assessing an organization's wireless network security. Methodology depends on wireless type being used (guest vs WPA2-PSK vs WPA2.Typically last 4 to 8 hours per SSID and 2 to 4 for report writing. One of the initial types of pentest done.
- Physical Pentest and Social Engineering: assessing an organization's physical security and or end user training. The methodology can depend on the goal of the testing and goal. Can last between 16 to 40 hours with another 4 to 8 for report writing.
- Other Types:
    - Mobile Penetration Testing
    - IoT Penetration Testing
    - Red Team Engagements
    - Purple Team Engagements

### Report Writing

Good with writing and presentation skills so both can be understood by non technical and technical users. Executive summary for the non technical and technical findings for the people that will remediate the issues. Recommendations should be clear for both executives and technical staff.

### Debrief

A walk through your report findings, this can be technical and non technical staff present. It gives an opportunity for the client to ask questions and address any concerns before a final report is released. Last opportunity from the client to address the assessment.

## **The Five Stages of Ethical Hacking**

Ethical hacking, also known as penetration testing or white-hat hacking, follows a structured approach to identify and address vulnerabilities in computer systems and networks. The ethical hacking process typically involves the following five stages:

**Reconnaissance:**

The reconnaissance stage involves gathering information about the target system or network. It includes passive information gathering techniques such as searching publicly available information, browsing websites, and examining DNS records. The goal is to collect as much information as possible to understand the target and identify potential entry points. Also includes active which is connected to the scanning face.

**Scanning:**

In the scanning stage, the ethical hacker actively probes the target system or network to discover open ports, services, and vulnerabilities. Various tools and techniques are employed, such as port scanning, network mapping, and vulnerability scanning. This stage helps identify potential weaknesses that can be exploited.

**Gaining Access:**

In this stage, the ethical hacker attempts to gain unauthorized access to the target system or network. The focus is on exploiting vulnerabilities discovered during the scanning stage. Techniques such as password cracking, social engineering, and exploiting software vulnerabilities may be employed to gain access to the target system.

**Maintaining Access:**

Once access is gained, the ethical hacker aims to maintain access to the compromised system or network. This stage involves bypassing security mechanisms, setting up backdoors or remote access tools, and establishing persistent access. The objective is to mimic the actions of a real attacker and assess the potential impact of a successful compromise.

**Covering Tracks:**

In the final stage, the ethical hacker removes any traces of their activities from the target system or network. This includes deleting logs, modifying or removing files, and restoring the system to its original state. The goal is to ensure that the ethical hacking activity remains undetected, leaving no evidence of the penetration testing activity behind.

It's important to note that ethical hacking should always be performed with proper authorization and within the bounds of the law. Ethical hackers are responsible for following strict ethical guidelines, maintaining confidentiality, and obtaining necessary permissions from the system or network owners before conducting any penetration testing activities.

![image.png](Practical%20Ethical%20Hacking/image.png)