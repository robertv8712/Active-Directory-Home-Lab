# Active Directory Home Lab - Lab Notes

## Project Information

| Item | Details |
| -----|---------|
| Project | Active Directory Home Lab |
| Purpose | Practice Windows Server and Active Directory administration tasks |
| Project Type | Windows Server Administration / Active Directory Home Lab |
| Host Operating System | Windows 11 |
| Guest Operating System | Windows Server 2022 Standard Evaluation (Desktop Experience) and Windows 11 Pro |
| Virtualization Software | Oracle VirtualBox 7.0 |
| Documentation | README.md, LAB-NOTES.md, TROUBLESHOOTING.md, LICENSE, and screenshots | 
---

## Lab Objective

Build and administer an Active Directory environment using Windows Server 2022 and a Windows 11 client. The lab focuses on common IT support and system administration tasks, including user and group management, Organizational Units (OUs), Group Policy, shared folders, permissions, PowerShell administration, and domain security policies. 

---

## Virtual Machine Configuration

### Domain Controller (DC01)

| Component | Details |
| ----------|---------|
| Host Operating System | Windows 11|
| Guest Operating System | Windows Server 2022 Standard Evaluation |
| Server Name | DC01 |
| Domain | homelab.local |
| Memory | 4096 MB |
| Processors | 2 |
| Graphics Controller | VBoxSVGA|
| Video Memory | 128 MB |

### Client Machine (CLIENT01)

| Component | Details |
| ----------|---------|
| Host Operating System | Windows 11|
| Guest Operating System | Windows 11 Pro |
| Computer Name | CLIENT01 |
| Domain | Joined to the homelab.local domain |
| Memory | 4096 MB |
| Processors | 2 |
| Graphics Controller | VBoxSVGA|
| Video Memory | 128 MB |

---

## User Accounts Created

Created domain user accounts for multiple departments:

| Name | Department | Notes | 
|------|------------|-------|
| Alex Johnson | IT | Created for IT administration and permission testing |
| Mary Davis | Sales → IT | Moved from Sales to IT to verify permissions changed after department transfer| 
| Emily Wilson | Managers | Used to represent the Managers department |
| Sarah Martinez | HR | Used to represent the HR department |
| David Chen | Sales | Used to represent the Sales department |
| John Smith | User | Used for account management testing (disable/enable) |

---

## Work Performed 

Completed all 6 Help Desk tickets covering:

### Windows Server Administration

- Install Windows Server 2022
- Configure a static IP address
- Rename the server to DC01
- Install Active Directory Domain Services (AD DS)
- Promote the server to a Domain Controller 
- Create the homelab.local domain

### Active Directory Administration

- Create Organizational Units (OUs)
- Create domain user accounts
- Create security groups
- Add users to security groups
- Manage user accounts
- Move users between departments
- Reset user passwords
- Disable and enable user accounts

### Windows Client Administration

- Install Windows 11 Pro
- Configure client networking
- Join CLIENT01 to the domain
- Verify domain logins
- Test DNS connectivity

### Group Policy Administration

- Configure an Interactive Logon Message
- Disable Control Panel
- Map a network drive using Group Policy
- Configure Account Lockout Policy
- Configure Password Policy
- Verify Group Policy deployment

### File Server Administration

- Create a shared folder
- Configure Share Permissions
- Configure NTFS Permissions
- Test department access 
- Verify read and write permissions

### PowerShell Administration

- View Active Directory users
- View security groups
- View Organizational Units
- Add users to security groups using PowerShell

---

## Administrative Tools Used

- Server Manager
- Active Directory Users and Computers
- Active Directory Administrative Center
- Active Directory Domains and Trusts
- DNS Manager
- Group Policy Management
- Computer Management
- PowerShell
- Command Prompt
- File Explorer
- System Properties
- Network Connections

---

## Commands Used 

### Command Prompt

```cmd
ipconfig 
ipconfig /all
hostname
ping 
nslookup
gpupdate /force
gpresult /h
```

### PowerShell

```powershell
Get-ADUser -Filter *
Get-ADGroup -Filter *
Get-ADOrganizationalUnit -Filter *
Add-ADGroupMember -Identity “IT” -Members “ajohnson”
```

---

## Challenges Encountered

Several technical issues were encountered while building and configuring the Active Directory environment.

- Configured networking between the Domain Controller and Windows 11 client. 
- Verified DNS name resolution after joining the domain.
- Configured Share Permissions and NTFS Permissions for departmental access.
- Verified security group memberships before testing shared folder permissions.
- Applied and tested multiple Group Policy Objects (GPOs).
- Used PowerShell to verify Active Directory objects and group memberships.

---

## Skills Gained

Through this project, I gained practical experience with:

- Windows Server Administration
- Active Directory Domain Services (AD DS)
- Organizational Unit (OU) Management
- User and Group Administration
- Group Policy Management
- Active Directory Administration
- DNS Configuration
- Shared Folder Administration
- NTFS Permissions
- Share Permissions
- PowerShell Administration
- Account Lockout Policy Configuration
- Password Policy Configuration
- Windows Client Administration
- IT Support Troubleshooting

---

## Project Outcome

Successfully deployed and administered an Active Directory environment using Windows Server 2022 and a Windows 11 client. Completed common system administration and IT support tasks involving Active Directory, Group Policy, PowerShell, shared folders, permissions, and domain security policies while gaining hands-on experience with enterprise Windows administration. 