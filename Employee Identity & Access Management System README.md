# IAM Lab 2 — Employee Identity & Access Management System

## 1. Project Overview

This project simulates an enterprise Identity and Access Management (IAM) environment using Windows Server and Active Directory.
The objective was to build a centralized identity and access management structure for a fictional company with 35 employees across four departments: IT, HR, Finance, and Sales.

I created departmental Organizational Units (OUs), provisioned employee accounts, configured Global and Domain Local Security Groups, implemented AGDLP group nesting, and assigned NTFS permissions to departmental shared folders.
The project demonstrates how organizations manage employee identities, control access to company resources, and enforce the principle of least privilege.

## 2. Objectives

- Establish a structured Active Directory environment.
- Create and organize employee identities.
- Implement standardized username conventions.
- Organize users based on departments and job responsibilities.
- Configure Global and Domain Local Security Groups.
- Implement the AGDLP group nesting model.
- Assign NTFS permissions to departmental shared folders.
- Apply Role-Based Access Control (RBAC).
- Enforce the principle of least privilege.

## 3. Tools & Technologies

| Tool / Technology                           | Purpose                                 |
| ------------------------------------------- | --------------------------------------- |
| Windows Server 2025                         | Server operating system                 |
| Active Directory Domain Services (AD DS)    | Centralized identity management         |
| Active Directory Users and Computers (ADUC) | User, OU, and group administration      |
| Security Groups                             | Centralized access management           |
| AGDLP                                       | Group nesting and permission management |
| NTFS Permissions                            | File and folder access control          |
| File Server (FS01)                          | Departmental shared resources           |
| VirtualBox                                  | Virtualized lab environment             |

## 4. Implementation

### Step 1 — Create Departmental Organizational Units

Created four Organizational Units in Active Directory to organize employee accounts by department:

- IT
- HR
- Finance
- Sales

### Step 2 — Provision Employee Accounts

Created 35 individual employee accounts and placed them in their corresponding departmental OUs.

Implemented a standardized username convention using the employee's first initial followed by their last name.

Example: Marcus Ellis → `mellis`

Configured temporary passwords and enabled the requirement for users to change their password at the next logon.

### Step 3 — Create Global Security Groups

Created Global Security Groups to organize employees according to department and job responsibilities.

Each department received two groups:

| Department | Employee Group   | Manager Group       |
| ---------- | ---------------- | ------------------- |
| IT         | GG.IT_Users      | GG.IT_Managers      |
| HR         | GG.HR_Users      | GG.HR_Managers      |
| Finance    | GG.Finance_Users | GG.Finance_Managers |
| Sales      | GG.Sales_Users   | GG.Sales_Managers   |

Added employee accounts to their corresponding groups.

### Step 4 — Create Domain Local Security Groups

Created Domain Local Security Groups to control access to specific departmental resources.

Examples:

- DL.IT_Modify
- DL.IT_FullControl
- DL.HR_Modify
- DL.Finance_Modify
- DL.Sales_Modify

### Step 5 — Implement AGDLP Group Nesting

Implemented the AGDLP model to separate employee identities from resource permissions.

**AGDLP: Accounts → Global Groups → Domain Local Groups → Permissions**

Example:

`HR Employee Account`

↓

`GG.HR_Users`

↓

`DL.HR_Modify`

↓

`HR Shared Folder (Modify)`

Applied the same structure to the remaining departments and manager groups.

This allows administrators to manage resource access through group membership instead of assigning permissions directly to individual users.

### Step 6 — Configure NTFS Permissions

Configured NTFS permissions on FS01, the company's file server.

Assigned permissions to the appropriate Domain Local Security Groups.

| Department | Employee Access | Manager Access        |
| ---------- | --------------- | --------------------- |
| IT         | Modify          | Modify / Full Control |
| HR         | Modify          | Modify                |
| Finance    | Modify          | Modify                |
| Sales      | Modify          | Modify                |

The IT Manager group received Full Control due to its additional administrative responsibilities.

### Step 7 — Organize Security Groups

Created dedicated Organizational Units to separate security groups from employee accounts.

Organized Global and Domain Local Security Groups into their respective locations within Active Directory to improve administration and maintain a structured directory environment.

## 5. IAM Concepts Demonstrated

| IAM Concept                      | Implementation                                                                |
| -------------------------------- | ----------------------------------------------------------------------------- |
| Identity Provisioning            | Created 35 employee accounts.                                                 |
| Identity Lifecycle Management    | Configured initial account creation and password-change requirements.         |
| Role-Based Access Control (RBAC) | Organized access according to departments and job roles.                      |
| Least Privilege                  | Assigned only the permissions required for departmental responsibilities.     |
| Access Control                   | Used security groups and NTFS permissions to control resource access.         |
| Group-Based Access Management    | Assigned permissions through security groups rather than individual accounts. |
| Authentication                   | Configured domain user accounts and initial password requirements.            |
| Authorization                    | Used group membership and NTFS permissions to determine resource access.      |
| AGDLP                            | Implemented structured group nesting for centralized permission management.   |
| Directory Services               | Organized identities and groups using Active Directory OUs.                   |

## 7. Skills Demonstrated

Through this project, I developed practical experience with:

- Active Directory administration
- Employee identity provisioning
- User and group management
- Organizational Unit administration
- Global and Domain Local Security Groups
- AGDLP group nesting
- Role-Based Access Control (RBAC)
- NTFS permission configuration
- File server access management
- Authentication and authorization fundamentals
- Least privilege implementation
- Centralized identity and access management
