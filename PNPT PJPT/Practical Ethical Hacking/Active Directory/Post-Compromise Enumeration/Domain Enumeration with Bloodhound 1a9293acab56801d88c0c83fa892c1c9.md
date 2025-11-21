# Domain Enumeration with Bloodhound

We need to run neo4j to be able to use bloodhound, this will open a console.

```bash
sudo neo4j console
```

![image.png](Domain%20Enumeration%20with%20Bloodhound/image.png)

This will give me the link code that we should open to be able to access the neo4j interface. 

User: neo4j Password neo4j1

Now in a new Console we can run:

```bash
sudo bloodhound
```

This will open Bloodhound

![image.png](Domain%20Enumeration%20with%20Bloodhound/image%201.png)

Use the neo4j user and password neo4j1

Clear the dash from bloodhound if something else has been ran before. 

Create a new directory for Bloodhound and move into it. 

Now we can run the following code to recollect information.

```bash
sudo bloodhound-python -d MARVEL.local -u fcastle -p Password1 -ns 192.168.137.136 -c all
```

![image.png](Domain%20Enumeration%20with%20Bloodhound/image%202.png)

All this information was saved on the Bloodhound folder, now with the Bloodhound app we can upload that data into the app to make it more interactive. 

![image.png](Domain%20Enumeration%20with%20Bloodhound/image%203.png)

Select all the saved files from the folder and click on open. 

![image.png](Domain%20Enumeration%20with%20Bloodhound/image%204.png)

---

If we want to clear data previously stored in bloodhound.

![image.png](Domain%20Enumeration%20with%20Bloodhound/image%205.png)