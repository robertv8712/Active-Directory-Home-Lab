# Active Directory Home Lab - Troubleshooting

## Overview 

This document outlines the issues encountered while completing the Active Directory Home Lab, along with the steps taken to resolve them. Troubleshooting these issues provided practical experience with Windows Server, Active Directory, networking, Group Policy, file sharing, and user management. 

---

## Issue 1 - Windows 11 Client Setup Required an Internet Connection

### Problem

Windows 11 setup required an internet connection before allowing the installation to continue.

### Cause

The Windows 11 setup process requires an internet connection unless a local account is created using an alternative setup method. 

### Resolution

1. Disabled the virtual machine’s network adapter in VirtualBox.
2. Used the `start ms-cxh:localonly` command to create a local administrator account.
3. Re-enabled the network adapter after Windows installation was complete. 

### Result 

Windows 11 was installed successfully using a local administrator account. 

---

## Issue 2 - Client Could Not Communicate with the Domain Controller

### Problem 

CLIENT01 could not communicate with DC01.

### Cause 

The Domain Controller was powered off, preventing communication between the client and server.

### Resolution

1. Powered on DC01.
2. Verified both virtual machines were connected to the same Internal Network.
3. Tested connectivity using `ping`.

### Result

CLIENT01 successfully communicated with DC01.

---

## Issue 3 - DNS Name Resolution

### Problem

The client initially could not resolve the domain correctly.

### Cause

The preferred DNS server needed to be verified after joining the domain.

### Resolution

1. Verified the preferred DNS server pointed to DC01.
2. Tested DNS using `nslookup homelab.local`.
3. Verified connectivity with `ping homelab.local`.

### Result

The client successfully resolved the domain and communicated with the Domain Controller. 

---

## Issue 4 - Access Denied to CompanyShare

### Problem

Users received an “Access Denied” message when attempting to access the shared folder.

### Cause

Users had not yet been added to the appropriate Active Directory security groups.

### Resolution

1. Added users to the correct security groups.
2. Verified group memberships.
3. Signed out and signed back in.

### Result

Users received the correct permissions based on their department.

---

## Issue 5 - Network Drive Mapping Did Not Appear

### Problem

The mapped T: drive did not appear after applying the Group Policy.

### Cause

The Group Policy Object was linked to the wrong Organizational Unit.

### Resolution

1. Created a new Drive Mapping GPO. 
2. Linked it to the Company Organizational Unit. 
3. Ran `gpupdate /force`.
4. Signed out and signed back in.

### Result 

The T: drive was automatically mapped for domain users.

---

## Lesson Learned

This project provided practical experience building and administering an Active Directory environment using Windows Server 2022 and a Windows 11 client. Troubleshooting and completing each Help Desk ticket helped me better understand how Active Directory components work together in a Windows domain. 

Key lessons included:

- Configuring Active Directory Domain Services (AD DS).
- Creating and managing Organizational Units (OUs).
- Managing domain users and security groups.
- Configuring and testing Group Policy Objects (GPOs).
- Managing shared folders, Share permissions, and NTFS permissions. 
- Verifying DNS and network connectivity in a domain environment.
- Using PowerShell to manage Active Directory objects.
- Documenting the setup process and troubleshooting steps for future reference. 

---

## Summary

The issues encountered during this project were successfully resolved through systematic troubleshooting and testing. Completing this lab provided hands-on experience with Windows Server 2022, Active Directory Domain Services (AD DS), Group Policy, PowerShell, shared folder permissions, and domain administration, helping build practical skills used in enterprise IT environments. 
