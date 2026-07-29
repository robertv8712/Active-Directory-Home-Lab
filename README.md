# Active Directory Home Lab

## Project Overview

This project demonstrates the deployment and administration of an Active Directory Domain Services (AD DS) environment using Windows Server 2022 and a Windows 11 client virtual machine. The lab simulates common IT support and system administration tasks, including creating users and groups, managing Organizational Units (OUs), configuring Group Policy Objects (GPOs), managing shared folders and permissions, and performing Active Directory administration with PowerShell. 

The goal of this project was to gain hands-on experience with Windows Server and Active Directory administration while building practical skills commonly used in enterprise environments. 

---

## Table of Contents

- [Project Overview](#project-overview)
- [Objectives](#objectives)
- [Skills Demonstrated](#skills-demonstrated)
- [Lab Environment](#lab-environment)
- [Administrative Tools Used](#administrative-tools-used)
- [Help Desk Tickets Completed](#help-desk-tickets-completed)
- [Lab Walkthrough](#lab-walkthrough)
- [Project Structure](#project-structure)
- [Group Policies Configured](#group-policies-configured)
- [PowerShell Commands Used](#powershell-commands-used)
- [Learning Outcomes](#learning-outcomes)
- [Future Improvements](#future-improvements)
- [License](#license)

---

## Objectives

- Install and configure Windows Server 2022.
- Deploy Active Directory Domain Services.
- Create and organize Organizational Units (OUs).
- Create and manage domain users and security groups.
- Join a Windows 11 client to the domain. 
- Configure and apply Group Policy Objects (GPOs). 
- Create and manage shared folders with NTFS and share permissions.
- Perform Active Directory administration using PowerShell.
- Complete common help desk administration tasks.
- Configure domain security policies.

---

## Skills Demonstrated

- Windows Server Administration
- Active Directory Domain Services (AD DS)
- DNS Configuration
- Organizational Unit (OU) Management
- User and Group Administration
- Group Policy Management
- Windows 11 Domain Join
- Shared Folder Administration
- NTFS Permissions
- Share Permissions
- Active Directory PowerShell
- Account Lockout Policy Configuration
- Password Policy Configuration
- Windows Client Administration
- Help Desk Troubleshooting

---

## Lab Environment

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

### Network Configuration

| Device | IP Address | Role |
| -------|------------|------|
| DC01 | 192.168.10.10 | Domain Controller / DNS Server |
| CLIENT01 | 192.168.10.20 | Domain Client |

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
- Network Connections

---

## Help Desk Tickets Completed

The following table summarizes all Help Desk tickets completed during the project. Representative tickets are explained in more detail in the Lab Walkthrough section below. 

| Ticket | Description | Status |
|--------|-------------|--------|
| 001 | Install and Configure AD DS | ✅ |
| 002 | Create Organizational Unit and Domain Users | ✅ | 
| 003 | Join Windows 11 Client to Domain | ✅ |
| 004 | Configure Shared Folder Permissions | ✅ |
| 005 | Manage AD with PowerShell | ✅ |
| 006 | Configure Group Policy and Security Policies  | ✅ |

---

## Lab Walkthrough

Below are representative Help Desk tickets completed during this project. Additional screenshots for every ticket are available in the `screenshots/` directory.

Representative PowerShell commands are included below for each ticket. A complete list of commands used during the lab is available in `LAB-NOTES.md`.

---

## Ticket 001 - Install and Configure Active Directory Domain Services

Installed Active Directory Domain Services (AD DS), promoted the server to a Domain Controller, and created the **homelab.local** domain.

### Skills Demonstrated

- Windows Server administration
- Active Directory installation
- Domain Controller configuration
- Server Manager

### Screenshots

```text
screenshots/Ticket-001-Install-and-Configure-AD-DS/
├── AD_DS_installation.png
├── created_homelab_local.png
├── creating_static_IP_address.png
├── host_name_and_ip_address.png
└── renaming_server_to_DC01.png
```

---

## Ticket 002 - Create Organizational Unit and Domain Users

Created the Company organizational structure by creating Organizational Units (OUs) and domain user accounts for each department. To keep the walkthrough concise, the screenshots below highlight representative examples of the completed configuration. 

### Skills Demonstrated

- Organizational Units Management
- Active Directory Users and Computers
- Domain user administration

### Screenshots

```text
screenshots/Ticket-002-Create-Organizational-Unit-and-Domain-Users/
├── creating_Alex_Johnson.png
├── creating_company_OU.png
├── creating_IT_OU.png
├── creating_Sarah_Martinez.png
├── group_members.png
├── IT_group_Members.png
└── Sarah_Martinez_in_HR.png
```

---

## Ticket 003 - Join Windows 11 Client to the Domain

Configured CLIENT01 with a static IP address, joined it to the **homelab.local** domain, and verified domain logins.

### Skills Demonstrated

- DNS configuration
- Domain join
- Network troubleshooting
- Windows client administration

### Commands Used

```powershell
ipconfig
ping DC01
ping homelab.local
nslookup homelab.local
```

### Screenshots

```text
screenshots/Ticket-003-Join-Windows-11-Client-to-Domain/
├── CLIENT01_appears_in_active_directory.png
├── CLIENT01_joins_domain.png
├── configure_static_IP_address.png
├── log_in_as_domain_user.png
├── nslookup_homelab_local.png
├── ping_dc01_homelab_local.png
└── rename_PC_to_CLIENT01.png
```

---

## Ticket 004 - Configure Shared Folder Permissions

Created the CompanyShare shared folder and configured Share and NTFS permissions using Active Directory security groups.

### Skills Demonstrated

- File sharing
- NTFS permissions
- Share permissions
- Security groups

### Screenshots

```text
screenshots/Ticket-004-Configure-Shared-Folder-Permissions/
├── HR_NTFS_permission.png
├── HR_share_permission.png
├── IT_creating_a_file.png
├── IT_NTFS_permission.png
├── IT_share_permission.png
├── manager_trying_to_create_file_but_doesn't_have_permission.png
├── Managers_NTFS_permission.png
├── Managers_share_permission.png
├── Sales_NTFS_permission.png
├── Sales_share_permission.png
└── T_drive_map.png
```

---

## Ticket 005 - Manage Active Directory with PowerShell

Used PowerShell to retrieve Active Directory users, groups, Organizational Units, and manage group memberships.

### Skills Demonstrated

- Windows PowerShell
- Active Directory module
- Command-line administration

### Commands Used

```powershell
Get-ADUser -Filter *
Get-ADGroup -Filter *
Get-ADOrganizationalUnit -Filter *
Add-ADGroupMember -Identity “IT” -Members “ajohnson”
```

### Screenshots

```text
screenshots/Ticket-005-Manage-AD-with-PowerShell/
├── add_adgroupmember.png
├── get_adgroup.png
├── get_adorganizationalunit.png
└── get_aduser.png
```

---

## Ticket 006 - Configure Group Policy and Security Policies

Configured Group Policy Objects (GPOs) to display an interactive logon message, map a network drive, and enforce account lockout and password policies.

### Skills Demonstrated

- Group Policy Management
- Password policies
- Account lockout policies
- Drive mapping

### Commands Used

```cmd
gpupdate /force
gpresult /h gp.html
```

### Screenshots

```text
screenshots/Ticket-006-Configure-Group-Policy-and-Security-Policies/
├── account_lockout_attempts.png
├── account_lockout_for_15_minutes.png
├── alex_account_lock.png
├── enable_password_complexity.png
├── gpupdate_force.png
├── interactive_logon_client.png
├── interactive_logon_gpo.png
├── map_company_share_GPO.png
├── maximum_password_age.png
├── minimum_password_age.png
├── password_history_5_passwords.png
├── password_minimum_length.png
└── reset_account_for_15_minutes.png
```

---

## Project Structure

```text
Active-Directory-Home-Lab/
|
├── README.md
├── LAB-NOTES.md
├── TROUBLESHOOTING.md
├── LICENSE
├── .gitignore
|
└── screenshots/
    ├── Ticket-001-Install-and-Configure-AD-DS/
    ├── Ticket-002-Create-Organizational-Unit-and-Domain-Users/
    ├── Ticket-003-Join-Windows-11-Client-to-Domain/
    ├── Ticket-004-Configure-Shared-Folder-Permissions/
    ├── Ticket-005-Manage-AD-with-PowerShell/
    └── Ticket-006-Configure-Group-Policy-and-Security-Policies/
```

---

## Group Policies Configured

- Interactive Logon Message
- Disable Control Panel
- Map CompanyShare Network Drive (T:)
- Account Lockout Policy
- Password Policy

---

## PowerShell Commands Used

```powershell
Get-ADUser -Filter *
Get-ADGroup -Filter *
Get-ADOrganizationalUnit -Filter *
Add-ADGroupMember -Identity “IT” -Members “ajohnson”
```

---

## Learning Outcomes

Through this project, I gained hands-on experience deploying and managing an Active Directory environment. I gained experience creating users, groups, Organizational Units, Group Policy Objects, shared folders, security policies, and PowerShell administration while completing tasks commonly performed by IT Support and System Administrators. 

---

## Future Improvements

- Configure DHCP on Windows Server
- Deploy a second Domain Controller
- Implement Roaming Profiles
- Configure Folder Redirection
- Create Logon Scripts
- Deploy software using Group Policy
- Explore Windows Server Update Services (WSUS)

---

## License

This project is licensed under the MIT License.