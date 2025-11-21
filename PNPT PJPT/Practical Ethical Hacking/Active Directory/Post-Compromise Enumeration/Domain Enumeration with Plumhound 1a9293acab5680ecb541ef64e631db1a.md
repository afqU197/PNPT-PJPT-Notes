# Domain Enumeration with Plumhound

For plumhoud to work, Bloodhound should be running.

Move to the folder for Plumhound

```bash
cd /opt/Plumhound
```

From there it can be run the following command

```bash
sudo python3 PlumHound.py --easy -p neo4j1
```

![image.png](Domain%20Enumeration%20with%20Plumhound/image.png)

Now run the following task:

```bash
sudo python3 PlumHound.py -x tasks/default.tasks -p neo4j1
```

This command will save up a report into the following path:

![image.png](Domain%20Enumeration%20with%20Plumhound/image%201.png)

In the path the Index.html is the easiest way to look what we have in there.

sudo python3 [PlumHound.py](http://plumhound.py/) --easy -p neo4j1