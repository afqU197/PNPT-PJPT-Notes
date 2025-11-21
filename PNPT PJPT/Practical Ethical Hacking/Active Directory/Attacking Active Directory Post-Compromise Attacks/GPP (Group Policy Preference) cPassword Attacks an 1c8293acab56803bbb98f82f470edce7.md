# GPP (Group Policy Preference)/ cPassword Attacks and Mitigations

Older attack, but still can be seen in some pentests. 

GPP allowed admins to create policies using embedded credentials. These credentials were encrypted and placed in a cPassword, the key was accidentally released  to this cPasswords so this can be encrypted. This was patched on MS14-025 but still can be use if the domain controller doesn't have the patch. 

Tool on kali:

![image.png](GPP%20(Group%20Policy%20Preference)%20cPassword%20Attacks%20an/image.png)

Also can be done with Metasploit.

It can be done with searching for GPP, we should use the following: smb_enum_gpp. If we have the credentials it will look for the users that were admins and see if they have cPasswords, it will decrypt it automatically. 

![image.png](GPP%20(Group%20Policy%20Preference)%20cPassword%20Attacks%20an/image%201.png)

# Mitigation

Do the patch for the non updated devices and delete the old GPP xml files stored in the SYSVOL.