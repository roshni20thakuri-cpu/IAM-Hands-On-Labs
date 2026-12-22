# 🔐 Lab 04: Privileged Identity Management (PIM)
### Implementing Just-in-Time Privileged Access with Microsoft Entra ID

## 📌 Project Overview

Implemented Microsoft Entra Privileged Identity Management (PIM) in a lab environment to demonstrate secure, time-limited administrative access.

This project simulates an enterprise IAM scenario where an IT administrator requires temporary elevated permissions to perform authorized administrative tasks.

Instead of granting permanent active privileges, Microsoft Entra PIM provides eligible role assignments, approval-controlled activation, and automatic privilege expiration.

**Key Achievement:** Successfully tested two separate privileged role activations, including approval workflows and automatic expiration of the first activation, with timestamped audit evidence.

---

## 🎯 Business Scenario

An IT administrator occasionally requires elevated permissions to manage Microsoft Entra security groups.

Maintaining permanently active administrative privileges increases security exposure if an account becomes compromised.

To address this risk, I implemented a Just-in-Time (JIT) privileged access workflow using Microsoft Entra PIM.

### Security Requirements

- Assign administrative privileges through eligibility.
- Require MFA during activation.
- Require a business justification.
- Enforce approval before activation.
- Limit privileged access to 30 minutes.
- Automatically remove privileges when activation expires.
- Allow repeated activation requests while eligibility remains valid.
- Maintain audit evidence of privileged access activities.

---

## 🛠️ Technologies & Concepts

| Technology / Concept | Purpose |
|---|---|
| Microsoft Entra ID P2 | Identity governance and privileged access |
| Microsoft Entra PIM | Privileged role management |
| Role-Based Access Control (RBAC) | Administrative permission management |
| Just-in-Time (JIT) Access | Temporary privileged access |
| Multi-Factor Authentication (MFA) | Authentication security |
| Approval Workflow | Authorization of privileged access |
| Microsoft Entra Audit Logs | Monitoring and verification |
| Least Privilege | Reducing standing administrative access |

---

## ⚙️ Lab Configuration

| Configuration | Value |
|---|---|
| Test User | Mike |
| Approver | Roshani |
| Privileged Role | Groups Administrator |
| Assignment Type | Eligible |
| Eligible Assignment Policy | Maximum 6 months |
| Actual Eligibility Expiration | June 20, 2027 |
| Maximum Activation Duration | 30 minutes |
| MFA Requirement | Enabled |
| Business Justification | Required |
| Approval Requirement | Enabled |
| Repeat Activation | Allowed while eligible |

---

# 🔧 Implementation & Verification

## Phase 1: Configure Privileged Role Security

### Step 1: Review Existing PIM Settings

Reviewed the initial Groups Administrator role settings to identify the existing activation and assignment policies.

![Initial PIM Role Settings](01-Before-PIM-Role-Policy.png)

### Step 2: Configure Activation Requirements

Configured the Groups Administrator activation policy with:

- Maximum activation duration of 30 minutes
- Azure MFA requirement
- Mandatory business justification
- Approval required before activation
- Roshani designated as the approver

![PIM Activation Policy](02-Activation-Policy-MFA-Approval-30min.png)

### Step 3: Configure Assignment Restrictions

Configured eligible assignments to expire after a maximum of six months rather than allowing permanent eligibility.

Also configured restrictions for active role assignments.

![PIM Assignment Policy](03-Assignment-Policy-Six-Months.png)

### Step 4: Review Notification Settings

Reviewed notification settings for eligible assignments, active assignments, and privileged role activation requests.

![PIM Notification Settings](04-Notification-Policy.png)

---

## Phase 2: Configure Eligible Privileged Access

### Step 5: Assign Groups Administrator Eligibility

Assigned Mike the Groups Administrator role using an Eligible assignment.

This allows Mike to request temporary administrative access without automatically receiving active privileges.

The eligible assignment was configured to expire on June 20, 2027.

![Eligible Role Assignment](05-Eligible-Assignment-Confirmed.png)

---

## Phase 3: Test Approval-Based Role Activation

### Step 6: Submit First Activation Request

Signed in using Mike's test account and submitted a Groups Administrator activation request.

The activation duration was configured for 30 minutes with a business justification.

![First PIM Activation Request](06-First-Activation-Form.png)

### Step 7: Verify Pending Approval

Verified that the activation request entered Pending approval status.

Administrative privileges were not activated immediately upon submission.

![Pending Approval Request](07-First-Request-Pending.png)

### Step 8: Review and Approve Activation

Signed in using the designated approver account.

Reviewed Mike's activation request and submitted approval.

![PIM Approval Workflow](08-Approver-Review.png)

### Step 9: Verify Temporary Administrative Access

After approval, verified that Mike's Groups Administrator role appeared as Activated.

The activation was time-limited rather than permanently assigned.

![Activated Groups Administrator Role](09-First-Role-Activated.png)

---

## Phase 4: Verify Automatic Privilege Expiration

### Step 10: Review PIM Audit History

Reviewed Microsoft Entra PIM audit history to verify the privileged access lifecycle.

The audit logs recorded:

- Eligible role assignment
- Privileged activation request
- Approval decision
- Successful activation
- Automatic removal after activation expiration

![First PIM Audit Capture](10-PIM-Audit-History-First-Capture.png)

### Verification Result

Microsoft Entra PIM recorded the following event:

`Remove member from role (PIM activation expired)`

This confirmed that PIM automatically removed Mike's temporary Groups Administrator privileges after the configured activation period.

---

## Phase 5: Validate Repeatable Just-in-Time Access

### Step 11: Verify Continued Eligibility

After the first activation expired, verified that Mike remained eligible for the Groups Administrator role.

His eligibility assignment was still valid.

![Eligibility After Expiration](12-Eligible-Before-Second-Request.png)

### Step 12: Submit Second Activation Request

Mike submitted another activation request after the first privileged session expired.

![Second Activation Request](13-Second-Activation-Scheduled.png)

### Step 13: Verify Second Approval Requirement

The second activation request entered Pending approval status.

This demonstrated that another activation required authorization rather than automatically restoring privileges.

![Second Request Pending Approval](14-Second-Request-Pending.png)

### Step 14: Verify Second Activation in Audit Logs

Reviewed PIM audit history after the second approval.

The audit logs confirmed:

- Second activation requested
- Second activation approved by Roshani
- Groups Administrator role successfully activated again

![Second Activation Audit Verification](15-Second-Activation-Audit-Verification.png)

**Result:** Successfully verified repeatable Just-in-Time privileged access through two separate activation workflows.

---

# ⏱️ Privileged Access Audit Timeline

**Test Date: December 22, 2026**

## First Activation

| Time | Audit Event |
|---|---|
| 12:45:42 PM | Eligible role assignment requested |
| 12:45:43 PM | Eligible assignment completed |
| 12:47:53 PM | First activation requested |
| 12:47:54 PM | Approval requested |
| 1:02:48 PM | Roshani approved activation |
| 1:02:49 PM | Groups Administrator activation completed |
| 1:32:49 PM | PIM automatically removed temporary privileges |

**Outcome:** The first activation expired after approximately 30 minutes.

## Second Activation

| Time | Audit Event |
|---|---|
| 2:25:07 PM | Second activation requested |
| 2:27:31 PM | Roshani approved the second activation |
| 2:27:32 PM | Groups Administrator activation completed |

**Outcome:** The second activation was successfully approved and completed after the first activation expired.

The second activation's eventual expiration was not captured in the available audit evidence.

---

## ✅ Testing Results

| Test Case | Result |
|---|---|
| Eligible role assignment created | Passed |
| MFA requirement configured | Passed |
| Business justification required | Passed |
| Approval workflow enforced | Passed |
| First activation completed | Passed |
| Temporary role activation verified | Passed |
| First activation automatically expired | Passed |
| User remained eligible after expiration | Passed |
| Second activation request submitted | Passed |
| Second approval completed | Passed |
| Second activation confirmed in audit logs | Passed |

---

## 🔒 Security Outcomes

### 1. Reduced Standing Privileges
Used eligible role assignments instead of granting permanent active Groups Administrator access.

### 2. Just-in-Time Privileged Access
Configured temporary administrative role activation with a 30-minute maximum duration.

### 3. Approval-Based Access Control
Required approval before privileged access activation.

### 4. Automatic Privilege Expiration
Verified that PIM automatically removed temporary privileges after the first activation expired.

### 5. Repeatable Privileged Access
Demonstrated that an eligible user could request privileged access again after the previous activation expired.

### 6. Audit Monitoring
Used Microsoft Entra PIM audit history to verify role assignments, activation requests, approvals, activations, and expiration.

---

## 🏁 Conclusion

Successfully implemented and tested a Microsoft Entra Privileged Identity Management workflow that demonstrates enterprise privileged access security controls.

The project validated eligible role assignments, approval-controlled activation, temporary administrative privileges, automatic expiration, and repeatable Just-in-Time access.

Timestamped audit logs confirmed two successful privileged role activations and the automatic expiration of the first activation.

**IAM Skills Demonstrated:** Privileged Access Management (PAM), Microsoft Entra PIM, RBAC, JIT Access, Identity Governance, Approval Workflows, Least Privilege, and Audit Monitoring.
