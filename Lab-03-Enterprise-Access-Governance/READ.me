# Lab 03: Enterprise Access Request & Governance

## Project Overview

This hands-on project demonstrates an enterprise Identity and Access Management (IAM) workflow using Microsoft Entra ID Governance.

The lab simulates how an organization manages temporary employee access through request approvals, automated group provisioning, access reviews, revocation, and audit verification.

**Objective:** Implement a controlled access lifecycle that supports least privilege, separation of duties, and periodic access certification.

### Technologies Used

- Microsoft Entra ID
- Microsoft Entra ID Governance
- Entitlement Management
- Microsoft My Access
- Access Reviews
- Microsoft Entra Audit Logs

---

## Business Scenario

Mike, a test employee, requires temporary access to Finance Reporting resources for a business project.

Instead of granting access manually, the organization uses Microsoft Entra Entitlement Management to enforce an approval-based workflow.

After the project is completed, an access review is performed to determine whether Mike should retain access.

### Lab Configuration

| Component | Configuration |
|---|---|
| Security Group | `AusCyber-Finance-Access` |
| Access Package | `Finace-Reporting-Access-package` |
| Requestor | Mike |
| Approver | Roshani |
| Approval Process | Single-stage approval |
| Business Justification | Required |
| Access Duration | 30 days |
| Access Extension | Requires approval |
| Access Review | Semi-annually |

---

## Implementation

### Phase 1: Security Group Configuration

Created an assigned security group to represent Finance Reporting access.

The group initially contained no members. Membership would be provisioned through the access package after approval.

![Security Group Overview](01-Security-Group-Overview.png)

### Phase 2: Access Package Configuration

Created an access package in Microsoft Entra Entitlement Management.

Added the Finance security group with the **Member** resource role.

![Access Package Resource Role](02-Access-Package-Resource-Role.png)

Configured a request policy that:
- Limits eligible access to Mike.
- Requires business justification.
- Requires approval from Roshani.
- Uses a single approval stage.

![Request and Approval Policy](03-Request-and-Approval-Policy.png)

Added a required question to capture the business reason for requesting Finance Reporting access.

![Business Justification Question](04-Required-Justification-Question.png)

Configured a 30-day assignment expiration. Access extensions require approval.

![Access Lifecycle](05-30-Day-Lifecycle.png)

Verified that the access package was created successfully.

![Access Package Overview](06-Access-Package-Overview.png)

### Phase 3: Access Request Submission

Signed in to Microsoft My Access using Mike's test account.

Mike submitted a request for the Finance Reporting access package.

![Access Request Submitted](07-Request-Submitted.png)

The request entered **Pending approval** status.

![Request Pending Approval](08-Request-Pending-Approval.png)

### Phase 4: Approval and Access Provisioning

Roshani reviewed and approved Mike's access request.

![Approval Confirmation](09-Approval-Success.png)

After approval, Microsoft Entra Entitlement Management provisioned Mike's membership in the Finance security group.

Verified that Mike appeared as a group member.

![Group Membership Granted](10-Group-Membership-Granted.png)

**Result:** Approval-based access provisioning was successfully verified.

### Phase 5: Access Review

Created a resource-based access review for the Finance security group.

The review was configured to recur semi-annually.

![Access Review Overview](11-Access-Review-Overview.png)

Mike appeared in the list of users requiring an access review.

![Access Review Pending](12-Access-Review-Pending.png)

For the simulated scenario, Mike's temporary project had ended.

The reviewer recorded:

- **Decision:** Deny
- **Reason:** The project has been completed.

![Access Review Decision](13-Review-Denied-With-Reason.png)

**Result:** The access review recorded that continued access was no longer approved.

### Phase 6: Access Revocation and Troubleshooting

After the access review, Mike's access package assignment was still shown as Delivered.

![Assignment Before Revocation](14-Assignment-Delivered-Before-Revocation.png)

#### Issue Encountered

I initiated the access removal process but missed capturing the screenshot needed for my GitHub documentation.

When I attempted the removal operation again to capture evidence, Microsoft Entra displayed:

> Failed to remove. There is already an existing open request.
> Please cancel it and try again.

The second attempt was blocked because an existing request was already open.

This error occurred during my repeated attempt to capture documentation, rather than during the initial removal process.

![Duplicate Removal Attempt Error](15-Removal-Attempt-Error.png)

#### Access Verification

To verify the actual access state, I checked Mike's membership in the Finance security group.

The group displayed zero members, confirming that Mike no longer had Finance group membership.

![Group Membership Removed](16-Group-Membership-Removed.png)

**Result:** Group-level access removal was verified. The screenshots do not independently confirm the final access package assignment status.

### Phase 7: Audit Verification

Reviewed Microsoft Entra audit logs to validate the identity governance activities.

The logs recorded successful events related to:

- Access request processing
- Access approval
- Group membership provisioning
- Access review decisions
- Group membership removal

![Microsoft Entra Audit Logs](17-Audit-Logs.png)

**Result:** Audit evidence corroborated the access review decision and removal of Finance group membership.

---

## Key Results

| IAM Control | Outcome |
|---|---|
| Access Request | Successfully submitted |
| Approval Workflow | Successfully tested |
| Group Provisioning | Verified |
| Temporary Access Policy | Configured |
| Access Review | Deny decision recorded |
| Group Membership Removal | Verified |
| Audit Logging | Verified |

**Scope note:** The 30-day expiration policy was configured, but automatic expiration was not tested.

---

## Skills Demonstrated

- Identity Governance and Administration (IGA)
- Microsoft Entra Entitlement Management
- Access Request and Approval Workflows
- Group-Based Access Provisioning
- Access Reviews and Certification
- Least-Privilege Access Management
- Access Revocation Verification
- IAM Troubleshooting
- Audit Log Analysis

## Key Takeaways

This lab demonstrated how Microsoft Entra ID Governance can manage access throughout its lifecycle.

The most important lessons were:

1. Access should be granted based on an approved business need.
2. Temporary access should have a defined expiration policy.
3. Access reviews help identify permissions that are no longer required.
4. Review decisions and actual access removal are separate processes.
5. IAM administrators must verify access changes rather than assuming operations succeeded.
6. Audit logs provide evidence for troubleshooting and compliance.

---

## Conclusion

Successfully implemented and tested an approval-based access governance workflow using Microsoft Entra ID.

The project demonstrates practical experience with entitlement management, access provisioning, access certification, revocation verification, and audit evidence collection.

These are foundational responsibilities in IAM Analyst, Identity Governance Analyst, and Junior IAM Engineer roles.
