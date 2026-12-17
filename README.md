# IAM-Hands-On-Labs
# Microsoft Entra ID - Automated User Lifecycle Management Lab

## Overview
This hands-on IAM lab demonstrates automated Joiner, Mover, and Leaver (JML) lifecycle management using Microsoft Entra ID Dynamic Security Groups.

I created a test user named Mike and configured dynamic group membership rules to automatically manage department-based group membership.

The lab demonstrates:
- Joiner: Automatically assigning a new employee to the Finance group.
- Mover: Automatically transferring group membership from Finance to IT.
- Leaver: Disabling the employee account and automatically removing department-based group membership.

## Tools
- Microsoft Entra Admin Center
- Personal Microsoft Entra ID P2 Tenant
- Dynamic Security Groups
- Attribute-Based Membership Rules

## Lab Environment
- Test User: Mike
- Finance Group: AusCyber-Finance-Employees
- IT Group: AusCyber-IT-Department
- Initial Department: Finance
- New Department: IT

## 1. Configure Finance Dynamic Security Group

Created a dynamic security group named **AusCyber-Finance-Employees**.

Configured the following dynamic membership rule:

    (user.department -eq "Finance") -and (user.accountEnabled -eq true)

This rule automatically adds enabled users whose department is Finance.

![Finance Dynamic Membership Rule](screenshots/01-Finance-Dynamic-Rule.png)

### Finance Group Overview

Verified that the Finance security group was configured with Dynamic membership.

![Finance Group Overview](screenshots/02-Finance-Group-Overview.png)

## 2. Configure IT Dynamic Security Group

Created a second dynamic security group named **AusCyber-IT-Department**.

Configured the following dynamic membership rule:

    (user.department -eq "IT") -and (user.accountEnabled -eq true)

This rule automatically adds enabled users whose department is IT.

![IT Dynamic Membership Rule](screenshots/03-IT-Dynamic-Rule.png)

### IT Group Overview

Verified that the IT security group was configured with Dynamic membership.

![IT Group Overview](screenshots/04-IT-Group-Overview.png)

## 3. Joiner - Employee Onboarding

Created a test user named Mike in Microsoft Entra ID.

Configured the user with:
- Department: Finance
- Account Status: Enabled

![Test User Created](screenshots/05-Test-User-Mike.png)

### Automatic Finance Group Membership

After the dynamic membership rule was processed, Mike was automatically added to the Finance security group.

![Finance Group Membership](screenshots/06-Joiner-Finance-Membership.png)

**Result:** Mike successfully became a member of AusCyber-Finance-Employees without manual group assignment.

## 4. Mover - Department Transfer

Simulated an employee department transfer from Finance to IT.

Updated Mike's department attribute:
- Previous Department: Finance
- New Department: IT

After saving the changes, Microsoft Entra ID reevaluated the dynamic membership rules.

### Automatic IT Group Membership

Mike was automatically added to AusCyber-IT-Department.

![IT Group Membership](screenshots/07-Mover-IT-Membership.png)

### Automatic Removal from Finance Group

Verified that Mike's group membership showed only the IT dynamic security group.

![Updated Group Membership](screenshots/08-Mover-Group-Transition.png)

**Result:** Mike was automatically removed from the Finance group and added to the IT group.

No manual group membership changes were required.

## 5. Leaver - Employee Offboarding

Simulated employee offboarding by disabling Mike's account.

Navigated to:
Microsoft Entra ID > Users > Mike > Properties

Changed the account status to Disabled.

![Account Disabled Setting](screenshots/09-Leaver-Account-Disabled-Setting.png)

### Verify Disabled Account

Confirmed that Mike's account status displayed Disabled.

![Disabled Account Status](screenshots/10-Leaver-Account-Disabled.png)

### Automatic Group Membership Removal

Because the dynamic membership rules require accountEnabled to equal true, Mike no longer qualified for either department group.

Verified that Mike was no longer a member of any groups.

![Group Membership Removed](screenshots/11-Leaver-Group-Removal.png)

**Result:** Mike's account was disabled and his department-based dynamic group membership was automatically removed.

## 6. Session Revocation

As part of the offboarding process, I opened the Revoke Sessions option for Mike.

This action is used to invalidate the user's existing refresh sessions and require reauthentication.

![Revoke Sessions Confirmation](screenshots/12-Revoke-Sessions.png)

**Note:** The screenshot shows the confirmation prompt. It does not verify that session revocation was completed.

## 7. Testing and Validation

| Scenario | Expected Result | Actual Result |
|----------|-----------------|---------------|
| Joiner | Mike added to Finance group | Passed |
| Mover | Mike removed from Finance group | Passed |
| Mover | Mike added to IT group | Passed |
| Leaver | Mike's account disabled | Passed |
| Leaver | Dynamic group memberships removed | Passed |
| Session Revocation | Sessions revoked | Not verified |

## 8. Security Considerations

- Dynamic group membership is based on user attributes.
- Group membership updates are not instantaneous.
- Disabled accounts are excluded from the department groups.
- Department attributes should be managed by authorized administrators.
- Disabling an account does not automatically revoke all active sessions.
- Complete offboarding also requires reviewing application access and privileged permissions.

## 9. Key Learnings

Through this project, I gained hands-on experience with:

- Microsoft Entra ID administration
- Joiner, Mover, Leaver lifecycle management
- Dynamic Security Groups
- Attribute-Based Group Membership
- Automated department transfers
- User account disabling
- Group membership validation
- Identity lifecycle security

## 10. Future Improvements

- Automate onboarding using Microsoft Graph PowerShell.
- Implement group-based application assignments.
- Configure Microsoft Entra Lifecycle Workflows.
- Implement access reviews.
- Explore SCIM provisioning.
- Automate additional offboarding activities.

## Author

**Roshani Thapa**

- Microsoft SC-300 Certified
- CompTIA Security+ Certified

**Project Type:** Personal IAM Hands-on Lab
