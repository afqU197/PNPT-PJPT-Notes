# Initial Attack Vectors

# Initial AD Attack Vectors

[**LLMNR (Link Local Multitask Name Resolution) Poisoning Overview**](Initial%20Attack%20Vectors/LLMNR%20(Link%20Local%20Multitask%20Name%20Resolution)%20Poiso%2018a293acab56802fb4aaf57d75cbe8b9.md)

[SMB Relay Attack Overview](Initial%20Attack%20Vectors/SMB%20Relay%20Attack%20Overview%2018b293acab568056b525c212c3022bce.md)

[Gaining Shell Access](Initial%20Attack%20Vectors/Gaining%20Shell%20Access%201a7293acab5680cabab3e3b4f759e67a.md)

[IPv6 Attacks Overview](Initial%20Attack%20Vectors/IPv6%20Attacks%20Overview%201a7293acab56800b8816e5802f3370a8.md)

[Passback Attacks](Initial%20Attack%20Vectors/Passback%20Attacks%201a9293acab56803aa355ee88ddb791a2.md)

# Initial Internal Attack Strategy

- Always do multitasking
- First begin with Mitm6 or Responder. Ideally first responder as it is more light and wont cause any outages.
- Run Scans to generate some traffic, like Nessus scans and vulnerability scans.
- If scans are taking too long, look for websites in scope (http_version)
- Look for default credentials on web logins
    - Printers, IoT devices
    - Jenkins
- Think outside the box.

![image.png](Initial%20Attack%20Vectors/image.png)