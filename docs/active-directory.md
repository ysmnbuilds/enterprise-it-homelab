# Active Directory

## Active Directory Domain Services (AD DS)
Active Directory Domain Services (AD DS) is a Microsoft directory service used to centrally manage users, computers, groups and other network resources.

I installed the AD DS role on DC01 using Server Manager. After installing the role, I promoted the server to a Domain Controller and created a new forest.

The domain name for this lab environment is `corp.example.test`, with `CORP` as its NetBIOS name.
DC01 also acts as the DNS server for the domain, allowing domain-joined devices to locate Active Directory services.

## Organizational Unit Structure
```text
corp.example.test
└── Company
    ├── IT
    │   ├── Users
    │   ├── Computers
    │   └── Groups
    ├── HR
    │   ├── Users
    │   ├── Computers
    │   └── Groups
    ├── Finance
    │   ├── Users
    │   ├── Computers
    │   └── Groups
    └── Sales
        ├── Users
        ├── Computers
        └── Groups
```
The Organizational Unit (OU) structure was designed to reflect the different departments within a fictional company.

Each department has separate OUs for users, computers and groups. This structure makes it easier to organize directory objects and apply Group Policies to specific departments or organizational units.

OUs are used for administrative organization and policy management, while security groups are used to assign permissions to users.

## User Management
User accounts were created and organized within department-specific Organizational Units (OUs).

Two user accounts were created as examples: Emma Wilson in the HR department and Oliver Brown in the IT department.

Emma Wilson's account was created using Active Directory Users and Computers (ADUC), while Oliver Brown's account was created using PowerShell.

Both accounts were configured with department-specific information, including their names, usernames, departments and job titles. The option to change the password at the next logon was enabled for both accounts to ensure that users set their own passwords when logging in for the first time.

## Security Groups

Security groups were created to simplify user and permission management. Instead of assigning permissions to individual users, permissions can be assigned to groups.

Two Global Security Groups were created:

- `GG_HR_Users` – for HR department users.
- `GG_IT_Users` – for IT department users.

Emma Wilson was added to `GG_HR_Users`, and Oliver Brown was added to `GG_IT_Users`.

Both groups were created within their respective department's Groups OU. Group membership was verified using PowerShell.

## PowerShell Administration

PowerShell was used to manage Active Directory users and security groups through command-line administration.

The Active Directory PowerShell module provided cmdlets for creating user accounts, adding users to security groups and verifying directory objects.

Examples of tasks performed using PowerShell include:

- Creating a user account with `New-ADUser`.
- Adding a user to a security group with `Add-ADGroupMember`.
- Retrieving user accounts with `Get-ADUser`.
- Checking group membership with `Get-ADGroupMember`.

PowerShell makes repetitive administrative tasks easier to automate and provides an efficient way to manage multiple directory objects.

## Verification

Active Directory configuration was verified using PowerShell to ensure that user accounts were created successfully and that users were added to the correct security groups. This was also demonstrated using PowerShell as a learning exercise, although the same information can be viewed through the graphical interface in Active Directory Users and Computers (ADUC).

The following commands were used for verification:

**List all user accounts:**

```powershell
Get-ADUser -Filter * | Select-Object Name, SamAccountName, Enabled
```

**Check HR security group membership:**

```powershell
Get-ADGroupMember -Identity "GG_HR_Users" | Select-Object Name, SamAccountName
```

**Check IT security group membership:**

```powershell
Get-ADGroupMember -Identity "GG_IT_Users" | Select-Object Name, SamAccountName
```
