# 🔐 Lab 01 - Automated Joiner, Mover, Leaver (JML) Lifecycle Management

**Platform:** Microsoft Entra ID  
**Project Type:** Hands-on Identity and Access Management Lab  
**Focus:** Automated Identity Lifecycle Management  
**Lab Environment:** Personal Microsoft Entra ID Tenant

---

## 📌 Project Overview

This hands-on lab demonstrates how Microsoft Entra ID can automate employee identity lifecycle management using Dynamic Security Groups.

The project simulates a real-world Joiner, Mover, Leaver (JML) process where an employee joins an organization, transfers between departments, and eventually leaves.

Instead of manually assigning and removing users from department security groups, I configured dynamic membership rules that automatically manage group membership based on user attributes.

The lab covers three stages:

- **Joiner:** Automatically assign a new employee to the Finance security group.
- **Mover:** Automatically transfer group membership when the employee changes departments.
- **Leaver:** Disable the employee account and automatically remove department-based group membership.

---

## 🎯 Project Objectives

- Create and manage employee identities in Microsoft Entra ID.
- Configure dynamic security groups.
- Implement attribute-based membership rules.
- Automate department-based group membership.
- Simulate employee onboarding and department transfers.
- Demonstrate account disabling during offboarding.
- Validate automatic group membership changes.
- Document configuration and testing results.

---

## 🛠️ Tools and Technologies

| Technology | Purpose |
|------------|---------|
| Microsoft Entra ID | Identity and access management |
| Microsoft Entra ID P2 | Lab licensing |
| Dynamic Security Groups | Automated group membership |
| User Attributes | Department-based membership |
| Microsoft Azure Portal | Identity administration |
| GitHub | Technical documentation |

---

## 🏢 Lab Environment

This project was completed in a personal Microsoft Entra ID lab environment.

### Test User

| Attribute | Value |
|-----------|-------|
| Display Name | Mike |
| Initial Department | Finance |
| New Department | IT |
| Account Type | Member |

### Dynamic Security Groups

| Group Name | Membership Type | Department |
|------------|-----------------|------------|
| AusCyber-Finance-Employees | Dynamic User | Finance |
| AusCyber-IT-Department | Dynamic User | IT |

---

# 🟢 Phase 1 - Dynamic Security Group Configuration

## Step 1: Create Finance Dynamic Security Group

Navigated to:

**Microsoft Entra ID → Groups → All Groups → New Group**

Created a security group with the following configuration:

- **Group Name:** AusCyber-Finance-Employees
- **Group Type:** Security
- **Membership Type:** Dynamic User

### Dynamic Membership Rule

```text
(user.department -eq "Finance") -and (user.accountEnabled -eq true)
```

### Rule Explanation

This rule automatically adds users to the Finance security group when:

1. Their department attribute equals Finance.
2. Their account is enabled.

If either condition becomes false, the user no longer qualifies for membership.

### 📸 Screenshot 1: Finance Dynamic Membership Rule

![Finance Dynamic Membership Rule](01-Finance-Dynamic-Rule.png)

### 📸 Screenshot 2: Finance Security Group Overview

![Finance Security Group Overview](02-Finance-Group-Overview.png)

---

## Step 2: Create IT Dynamic Security Group

Created another dynamic security group:

- **Group Name:** AusCyber-IT-Department
- **Group Type:** Security
- **Membership Type:** Dynamic User

### Dynamic Membership Rule

```text
(user.department -eq "IT") -and (user.accountEnabled -eq true)
```

### Rule Explanation

This rule automatically includes enabled users whose department attribute equals IT.

### 📸 Screenshot 3: IT Dynamic Membership Rule

![IT Dynamic Membership Rule](03-IT-Dynamic-Rule.png)

### 📸 Screenshot 4: IT Security Group Overview

![IT Security Group Overview](04-IT-Group-Overview.png)

---

# 🟢 Phase 2 - Joiner: Employee Onboarding

## Scenario

A new employee named Mike joins the Finance department.

The objective is to automatically assign Mike to the Finance security group without manually adding him.

## Implementation

1. Created a test user named Mike in Microsoft Entra ID.
2. Configured the Department attribute as Finance.
3. Enabled the user account.
4. Allowed Microsoft Entra ID to process the dynamic membership rule.
5. Verified Mike's membership in the Finance group.

### 📸 Screenshot 5: Test User Created

![Test User Mike](05-Test-User-Mike.png)

### 📸 Screenshot 6: Automatic Finance Group Membership

![Joiner Finance Membership](06-Joiner-Finance-Membership.png)

## Result

✅ Mike was automatically added to the Finance security group.

**Group:** AusCyber-Finance-Employees

This demonstrates automated department-based group assignment without manual group membership management.

---

# 🟡 Phase 3 - Mover: Department Transfer

## Scenario

Mike transfers from the Finance department to the IT department.

The objective is to automatically update his group membership based on the new department attribute.

## Implementation

1. Opened Microsoft Entra ID.
2. Navigated to Users.
3. Selected Mike.
4. Opened the user's properties.
5. Changed the Department attribute from Finance to IT.
6. Saved the changes.
7. Allowed dynamic group membership processing to complete.
8. Verified the updated group memberships.

### Expected Behavior

When Mike's department changes from Finance to IT:

- Mike should be removed from AusCyber-Finance-Employees.
- Mike should be added to AusCyber-IT-Department.

### 📸 Screenshot 7: Mike Added to IT Group

![Mover IT Membership](07-Mover-IT-Membership.png)

### 📸 Screenshot 8: Automatic Group Membership Transition

![Mover Group Transition](08-Mover-Group-Transition.png)

## Result

✅ Mike was automatically added to the IT security group.

✅ Mike's group membership view showed only the IT department group.

This demonstrates automatic group membership updates when an employee transfers between departments.

No manual group membership changes were required.

---

# 🔴 Phase 4 - Leaver: Employee Offboarding

## Scenario

Mike leaves the organization.

The objective is to disable the employee account and automatically remove department-based group membership.

## Implementation

1. Opened Microsoft Entra ID.
2. Navigated to Users.
3. Selected Mike.
4. Opened the user's properties.
5. Disabled the account.
6. Saved the changes.
7. Allowed dynamic group membership processing to complete.
8. Verified the user's group membership status.

### 📸 Screenshot 9: Disable User Account

![Leaver Account Disabled Setting](09-Leaver-Account-Disabled-Setting.png)

### 📸 Screenshot 10: Account Status Disabled

![Leaver Account Disabled](10-Leaver-Account-Disabled.png)

### Automatic Group Membership Removal

Both dynamic security groups include the following condition:

```text
user.accountEnabled -eq true
```

When Mike's account was disabled, he no longer satisfied the dynamic membership rules.

### 📸 Screenshot 11: Group Membership Removed

![Leaver Group Removal](11-Leaver-Group-Removal.png)

## Result

✅ Mike's account was successfully disabled.

✅ Mike was automatically removed from the department-based dynamic security groups.

This demonstrates automated department group membership removal during employee offboarding.

---

# 🔒 Phase 5 - Session Revocation

As part of the offboarding process, I reviewed the session revocation option in Microsoft Entra ID.

Navigated to:

**Microsoft Entra ID → Users → Mike → Revoke Sessions**

### 📸 Screenshot 12: Revoke Sessions Confirmation

![Revoke Sessions Confirmation](12-Revoke-Sessions.png)

The screenshot shows the session revocation confirmation prompt.

**Note:** This screenshot does not independently verify that session revocation was completed.

---

# 🧪 Testing and Validation

| Lifecycle Stage | Test Scenario | Expected Result | Observed Result |
|-----------------|---------------|-----------------|-----------------|
| Joiner | Create Finance employee | Added to Finance group | ✅ Passed |
| Mover | Change department to IT | Removed from Finance group | ✅ Passed |
| Mover | Evaluate IT membership | Added to IT group | ✅ Passed |
| Leaver | Disable employee account | Account disabled | ✅ Passed |
| Leaver | Evaluate dynamic membership | Department memberships removed | ✅ Passed |
| Offboarding | Revoke sessions | Sessions revoked | Not independently verified |

---

# 🔐 Security Considerations

- Dynamic security groups automatically manage membership based on user attributes.
- Dynamic membership processing is asynchronous and may take time.
- Department attributes should be managed by authorized administrators.
- Disabled accounts no longer qualify for the configured department groups.
- Disabling an account does not automatically revoke all existing sessions.
- Complete employee offboarding also requires reviewing application assignments, privileged roles, and other access permissions.

---

# 📚 Key Learnings

Through this project, I gained hands-on experience with:

- Microsoft Entra ID identity administration
- Joiner, Mover, Leaver lifecycle management
- Dynamic security group configuration
- Attribute-based group membership
- Automated department-based access management
- Employee onboarding and department transfers
- Account disabling and offboarding
- Group membership validation
- IAM security documentation

---

# 🚀 Future Improvements

- Automate employee onboarding using Microsoft Graph PowerShell.
- Implement group-based application assignments.
- Configure Microsoft Entra Lifecycle Workflows.
- Implement entitlement management and access reviews.
- Explore SCIM provisioning.
- Automate additional employee offboarding tasks.

---

## 👩‍💻 Author

**Roshani Thapa**

- Microsoft SC-300 Certified
- CompTIA Security+ Certified

**Project Type:** Personal IAM Hands-on Lab
