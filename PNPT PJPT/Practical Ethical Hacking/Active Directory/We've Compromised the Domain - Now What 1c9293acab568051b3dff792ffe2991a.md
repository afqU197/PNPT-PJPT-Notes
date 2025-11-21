# We've Compromised the Domain - Now What?

Provide as much value to the client as possible:

- For example if we are able to compromise the servers on the first day, we can do it again from scratch to see what else we can find.
- Dump the NTDS.dit and crack the passwords
- Enumerate shares for sensitive information. ex: social security numbers or any information that we shouldn't be able to access. And telling the clients that they are storing sensitive data in locations that are not safe, check also who has access to that data.
- Create persistence for us, by creating a new Domain Admin Account, in case that the DA that we break into has a password change by the Admin. Also this will tell us about the detection of the DA account. ALWAYS DELETE THIS DA account before the Pentest is done.
- Create a Golden Ticket can be useful.

[**Dumping the NTDS.dit**](We've%20Compromised%20the%20Domain%20-%20Now%20What/Dumping%20the%20NTDS%20dit%201c9293acab568022aa74f8efeee3aa2b.md)

[**Golden Ticket Attacks/ If golden ticket doesnt work look for Silver Ticket**](We've%20Compromised%20the%20Domain%20-%20Now%20What/Golden%20Ticket%20Attacks%20If%20golden%20ticket%20doesnt%20work%201d9293acab56804baf62dcc378a20402.md)