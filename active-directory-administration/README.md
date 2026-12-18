
# Active Directory Administration

**Environment:** Windows Server 2025 — Microsoft Hyper-V  
**Domain:** lab.test  
**Domain Controller:** SERVER-01  
**Project Type:** Guided Hands-on Administration  
**Last Updated:** 18 December 2026.

## 1. Project Overview

This section documents practical Active Directory administration tasks performed in a virtualized small-business environment.

The objective is to develop practical skills in organizational unit management, user account provisioning, security group administration and centralized identity management.

## 2. Organizational Unit Structure

A departmental hierarchy was created using Active Directory Users and Computers (ADUC).

The structure separates employees into departments and provides a foundation for future Group Policy administration and access management.

### Organizational Hierarchy

```text
lab.test
└── Departments
    ├── Sales
    │   ├── James JM. Miller
    │   └── GG_Sales
    └── IT
        ├── Sarah Wilson
        └── GG_IT
```

## 3. User Account Provisioning

Two fictional employee accounts were created to simulate a small-business environment.

| Employee | Username | Organizational Unit |
|---|---|---|
| James JM. Miller | james.miller | Sales |
| Sarah Wilson | sarah.wilson | IT |

Practical tasks included:

- Creating domain user accounts.
- Configuring usernames and initial passwords.
- Managing first-logon password requirements.
- Testing domain authentication.
- Verifying account configuration.

## 4. Security Group Administration

Departmental security groups were created to establish a foundation for role-based access control.

| Security Group | Department | Assigned User |
|---|---|---|
| GG_Sales | Sales | James Miller |
| GG_IT | IT | Sarah Wilson |

Group memberships were verified through the Member Of tab in Active Directory Users and Computers.

Both employees retained Domain Users as their primary group.

No additional administrative privileges were granted during departmental group assignment.

## 5. Administration Principles

The following concepts were applied during the configuration:

- Organizational Units provide a logical directory structure and support Group Policy management.
- Security groups simplify permission and resource access management.
- OU placement and security group membership are managed independently.
- Departmental group membership provides a foundation for future file-sharing permissions.
- User accounts should receive only the privileges required for their responsibilities.

## 6. Visual Evidence

### Organizational Unit Structure

Departmental hierarchy containing the Sales and IT organizational units.

![Organizational Unit Structure](screenshots/ad-organizational-unit-structure.png)

---

### Sales Department

Sales organizational unit containing the employee account and departmental security group.

![Sales Department](screenshots/ad-sales-department.png)

---

### Sales Security Group Membership

Verification of James Miller's membership in GG_Sales and Domain Users.

![Sales Group Membership](screenshots/ad-sales-group-membership.png)

---

### IT Department

IT organizational unit containing the employee account and departmental security group.

![IT Department](screenshots/ad-it-department.png)

---

### IT Security Group Membership

Verification of Sarah Wilson's membership in GG_IT and Domain Users.

![IT Group Membership](screenshots/ad-it-group-membership.png)

## 7. Practical Skills Developed

- Active Directory Users and Computers (ADUC)
- Organizational Unit creation and management
- Domain user provisioning
- Security group creation
- Security group membership management
- Password management
- Domain authentication
- Account configuration verification
- Technical documentation

## 8. Project Status

| Task | Status |
|---|---|
| Organizational Unit hierarchy | Completed |
| Departmental user provisioning | Completed |
| Security group creation | Completed |
| Group membership verification | Completed |
| Domain authentication | Tested |
| Employee department transfers | Upcoming |
| Group Policy administration | Upcoming |
| File sharing and NTFS permissions | Upcoming |

This documentation represents the initial departmental configuration before subsequent employee transfer and access management exercises.

## 9. Employee Department Transfer

**IT Support Ticket:** #001  
**Date:** 28 November 2026  
**Status:** Resolved  
**Training Method:** Independent task execution with minimal guidance

### Scenario

A simulated Human Resources request required the transfer of an existing employee from the Sales department to the IT department.

The employee's existing account and password had to be preserved while updating departmental security group memberships.

### Administrative Changes

| Configuration | Before | After |
|---|---|---|
| Employee | James JM. Miller | James JM. Miller |
| Username | james.miller | Unchanged |
| Organizational Unit | Sales | IT |
| GG_Sales Membership | Assigned | Removed |
| GG_IT Membership | Not assigned | Assigned |
| Domain Users | Assigned | Unchanged |
| Password | Existing password | Unchanged |

### Implementation

The following administrative tasks were performed independently using Active Directory Users and Computers:

1. Moved the existing employee account to the IT OU.
2. Inspected existing security group memberships.
3. Removed membership from GG_Sales.
4. Added membership to GG_IT.
5. Verified the final account configuration.
6. Tested workstation authentication.
7. Verified the active security token.

### Workstation Verification

The following commands were executed on PC-01:

```cmd
whoami
whoami /groups
```

The results confirmed:

- Successful authentication as lab\james.miller.
- Active membership in LAB\GG_IT.
- Absence of LAB\GG_Sales from the displayed security token.
- Successful interactive console logon.

An intermittent Remote Desktop sign-in permission error occurred during the first login attempt. The subsequent login succeeded without modifying permissions. The underlying cause remains unconfirmed.

### Visual Evidence

#### Employee Transferred to IT OU

![Employee OU Transfer](screenshots/ad-employee-transfer-ou.png)

#### Updated IT Security Group Membership

![IT Security Group](screenshots/ad-employee-transfer-it-group.png)

#### Final Employee Group Memberships

![Membership Verification](screenshots/ad-employee-transfer-membership-verified.png)

#### Workstation Identity and Security Token

![Security Token Verification](screenshots/ad-employee-transfer-security-token.png)

### Outcome

The employee was successfully transferred to the IT department without recreating the account, resetting the password or granting unnecessary administrative privileges.

The updated departmental group membership was verified on both the domain controller and the client workstation.

### Lessons Learned

- Moving a user between OUs does not automatically update security group memberships.
- Departmental access requirements must be reviewed during employee transfers.
- Administrative changes should be verified from both the server and client perspective.
- Successful configuration alone does not replace end-user verification.

This exercise was completed with minimal guidance, with the administrative modifications performed independently.

---

## Employee Offboarding and Remote Session Management

Simulated an employee offboarding scenario in Active Directory, including account disabling, remote session termination and verification of restricted workstation access.

### Tasks Completed

- Disabled and re-enabled an Active Directory user account.
- Configured WinRM through Group Policy.
- Restricted remote management firewall access to SERVER-01.
- Troubleshot RPC, network connectivity and Kerberos authentication.
- Identified and terminated active user sessions remotely.
- Investigated cached domain credentials.
- Configured and verified a workstation logon security policy.

### Documentation

- [Full Exercise and Troubleshooting Evidence](employee-offboarding/31-employee-account-offboarding.md)
- [PowerShell Command Reference](employee-offboarding/31-powershell-reference.md)

---

## Related Case Study

[Active Directory Authentication Troubleshooting — Forced Password-Change Loop](../troubleshooting/password-change-loop/README.md)

---

[Return to Main Project](../README.md)
