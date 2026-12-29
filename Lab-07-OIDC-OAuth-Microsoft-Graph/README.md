# Lab 07 | Enterprise Identity Integration with Microsoft Entra ID

### OpenID Connect (OIDC) • OAuth 2.0 • Microsoft Graph • Application Access Governance

![Microsoft Entra ID](https://img.shields.io/badge/Microsoft-Entra_ID-0078D4?style=for-the-badge)
![OAuth 2.0](https://img.shields.io/badge/OAuth-2.0-2E8B57?style=for-the-badge)
![OpenID Connect](https://img.shields.io/badge/OpenID-Connect-F7941D?style=for-the-badge)
![Microsoft Graph](https://img.shields.io/badge/Microsoft-Graph-5C2D91?style=for-the-badge)

**Project Type:** Hands-on IAM Engineering Lab  
**Environment:** Microsoft Entra ID | ASP.NET Core | Microsoft Graph  
**Focus:** Identity Integration, Authentication, Authorization & Application Access Governance

---

## Executive Summary

Implemented and validated an enterprise identity integration using **Microsoft Entra ID, OpenID Connect (OIDC), OAuth 2.0, and Microsoft Graph**.

Using an ASP.NET Core sample application, I configured centralized authentication, delegated API permissions, user consent, administrator consent, and application-level access restrictions.

The implementation included both positive and negative security testing to verify that authorized users could authenticate while unassigned users were denied access.

### Key Outcomes

- **Centralized Authentication:** Integrated an ASP.NET Core web application with Microsoft Entra ID using OpenID Connect.
- **Delegated API Authorization:** Configured Microsoft Graph `User.Read` permission to retrieve authenticated user profile information.
- **Application Access Governance:** Enforced explicit user assignments through Microsoft Entra Enterprise Applications.
- **Consent Management:** Reviewed delegated user consent and granted administrator consent.
- **Security Validation:** Confirmed that an unassigned user was blocked with `AADSTS50105`.
- **Access Remediation:** Verified successful authentication after assigning the previously blocked user.
- **Audit Verification:** Reviewed Microsoft Entra sign-in logs to validate authentication activity.

---

## Business Problem

Organizations integrating internal applications with Microsoft Entra ID need to address several identity security requirements:

1. Centralize user authentication.
2. Avoid maintaining separate application passwords.
3. Control application access through assigned identities.
4. Limit API access to authorized permissions.
5. Govern application consent.
6. Monitor authentication activity.
7. Validate that unauthorized users cannot access protected applications.

Without appropriate identity controls, users may gain access to applications that are not intended for them, and administrators may have limited visibility into application permissions.

### Implemented Solution

Configured an ASP.NET Core sample application to use Microsoft Entra ID for authentication and Microsoft Graph for authorized user-profile retrieval.

Application access was controlled through enterprise application assignments, and access restrictions were validated using assigned and unassigned test accounts.

---

## Technology Stack

| Technology | Implementation |
|---|---|
| Microsoft Entra ID | Centralized identity provider |
| OpenID Connect | User authentication |
| OAuth 2.0 | Delegated API authorization |
| Microsoft Graph API | Authenticated user profile retrieval |
| ASP.NET Core | Web application integration |
| Microsoft Entra App Registrations | Application identity configuration |
| Enterprise Applications | User assignment and access restrictions |
| Consent Management | User and administrator permission governance |
| Entra Sign-in Logs | Authentication auditing and troubleshooting |

---

# Implementation & Technical Evidence

## 1. Application Identity Registration

Registered the application `IAM-Lab07-OIDC-OAuth-Graph` in Microsoft Entra ID.

Configured the application for single-tenant authentication and identified the client and tenant identifiers required by the ASP.NET Core application.

**Evidence: Application registration and configuration**

![Application Registration](./01-Entra-App-Registration.png)

![Application Registration Overview](./02-App-Registration-Overview.png)

### Client Authentication

Created a client secret for local development and authentication testing.

The client secret was used as an application credential during the confidential-client authentication process.

> **Security Note:** The client secret value is concealed in the published evidence. Production applications should use appropriate secret management and preferably stronger credential options, such as managed identities or certificates where supported.

![Client Secret Configuration](./03-Client-Secret-Configuration.png)

---

## 2. OpenID Connect Authentication Integration

Configured the web application's redirect URI:

`https://localhost:44321/signin-oidc`

This redirect URI allows Microsoft Entra ID to return the authentication response to the ASP.NET Core application.

The integration uses OpenID Connect for user authentication.

![OIDC Redirect URI](./04-OIDC-Redirect-URI.png)

### Microsoft Graph Delegated Permissions

Configured the delegated Microsoft Graph permission:

`User.Read`

This permission enables the application to retrieve basic information about the authenticated user.

![Microsoft Graph API Permissions](./05-Microsoft-Graph-API-Permissions.png)

---

## 3. Authentication and OAuth 2.0 Consent

Initiated authentication through the ASP.NET Core application.

The user was redirected to Microsoft Entra ID to select an account and authenticate.

![Entra ID Account Selection](./06-Entra-ID-Account-Selection.png)

### OAuth Consent

Reviewed the permissions requested by the application during authentication.

The consent process demonstrated how users are informed about application access to protected resources.

![OAuth User Consent](./07-OAuth-User-Consent.png)

### Authentication Validation

Successfully authenticated using a Microsoft Entra ID test account.

The application displayed the authenticated user's identity, confirming successful sign-in.

![Successful OIDC Authentication](./08-Successful-OIDC-Authentication.png)

**Result: Authentication successful.**

---

## 4. Microsoft Graph API Integration

Validated the application's ability to retrieve authenticated user information through Microsoft Graph.

The application used the Microsoft Graph `/me` endpoint with delegated `User.Read` permission.

Retrieved information included:

- User object ID
- Display name
- User principal name
- Available profile attributes

![Microsoft Graph User Profile](./09-Microsoft-Graph-User-Profile.png)

### Authentication Audit Verification

Reviewed Microsoft Entra ID sign-in logs to verify the successful authentication event.

The logs provided visibility into the user, application, authentication status, and sign-in activity.

![Entra ID Sign-In Logs](./10-Entra-ID-Sign-In-Logs.png)

**Result: Successful authentication recorded and user profile retrieved.**

---

## 5. Enterprise Application Access Governance

### Enforcing Explicit User Assignment

Configured the enterprise application property:

**Assignment required: Yes**

This configuration restricts application sign-in to explicitly assigned users or groups.

![Enterprise Application Assignment Required](./11-Enterprise-App-Assignment-Required.png)

### Managing Authorized Users

Verified the initial assigned user and added another test account to the enterprise application.

![Initial User Assignment](./12-Initial-User-Assignment.png)

![Additional User Assignment](./13-Additional-User-Assignment.png)

**Security Objective:** Restrict application authentication to authorized identities.

---

## 6. OAuth Permission and Consent Governance

### Delegated User Consent

Reviewed delegated Microsoft Graph consent records, including:

| Permission | Purpose |
|---|---|
| `openid` | OpenID Connect sign-in |
| `profile` | Basic user profile claims |
| `offline_access` | Request refresh-token-based access |
| `User.Read` | Read the authenticated user's profile |

![OAuth Delegated User Consent](./14-OAuth-Delegated-User-Consent.png)

### Tenant Consent Configuration

Reviewed the organization's user consent settings in Microsoft Entra ID.

These settings determine when users can approve application permissions and when administrator approval is required.

![Tenant User Consent Settings](./15-Tenant-User-Consent-Settings.png)

### Administrator Consent

Granted tenant-wide administrator consent for the application's configured delegated `User.Read` permission.

Verified that Microsoft Entra ID displayed the permission as granted for the directory.

![Administrator Consent Granted](./16-Admin-Consent-Granted.png)

**Result: Delegated permission and administrator consent configuration verified.**

---

# Security Validation: Authorized vs. Unauthorized Access

This phase tested whether Microsoft Entra ID enforced the application's assignment requirement.

## Test 1: Assigned User Authentication

**Scenario:** An assigned test user attempts to access the application.

**Expected:** Authentication succeeds.

**Observed:** The assigned user successfully authenticated and reached the application's home page.

![Assigned User Successful Sign-In](./17-Assigned-User-Successful-Sign-In.png)

**Result: PASS**

---

## Test 2: Unassigned User Access Attempt

**Scenario:** An unassigned test user attempts to authenticate.

**Expected:** Microsoft Entra ID denies application access.

**Observed:** Authentication was blocked with the following error:

`AADSTS50105`

The error indicated that the user had not been assigned access to the application.

![Unassigned User Access Denied](./18-Unassigned-User-Access-Denied.png)

**Result: PASS**

The test confirmed that the application assignment requirement was enforced.

---

## Test 3: Access Granted After Assignment

**Scenario:** Assign the previously blocked user and repeat authentication.

**Expected:** The user can authenticate after receiving an application assignment.

### Assignment Update

Added the previously blocked user to the enterprise application's assigned users.

![Enterprise Application User Assignments](./19-Enterprise-App-User-Assignments.png)

### Authentication Retest

Repeatedful event verified | PASS |
| Application Assignment | Require explicit assignment | Configuration enabled | PASS |
| Assigned User | Allow authentication | Access granted | PASS |
| Unassigned User | Deny authentication | AADSTS50105 | PASS |
| User Assignment Update | Assign previously blocked user | Assignment verified | PASS |
| Access Retest | Permit newly assigned user | Access granted | PASS |
| Administrator Consent | Grant configured API permission | Consent granted | PASS |

---

# IAM Security Principles Demonstrated

### Centralized Identity Management

Integrated application authentication with Microsoft Entra ID instead of maintaining separate application credentials for users.

### Authentication and Authorization Separation

Used OpenID Connect for authentication, OAuth 2.0 for delegated API authorization, and enterprise application assignments for access control.

### Least-Privilege API Permissions

Configured delegated `User.Read` permission for basic authenticated user profile retrieval.

### Application Access Governance

Restricted application access through explicit user assignments and verified enforcement through negative testing.

### Consent Governance

Reviewed user consent configuration and granted administrator consent for the configured delegated permission.

### Auditability

Used Microsoft Entra ID sign-in logs to validate authentication events and support troubleshooting.

---

# Troubleshooting & Technical Findings

During testing, I encountered application access and consent-related behavior that required reviewing Microsoft Entra ID configurations.

### Application Consent Requirements

Reviewed Microsoft Graph delegated permissions, tenant user consent settings, and administrator consent configuration.

Verified the granted `User.Read` permission.

### Unauthorized Application Access

An unassigned test account received `AADSTS50105`.

After assigning the account to the enterprise application, authentication succeeded.

**Key Finding:** Successful identity authentication does not automatically mean a user is authorized to access every enterprise application. Application assignment policies provide an additional access-control layer.

---

# Project Outcome

Successfully configured and validated a Microsoft Entra ID identity integration using an ASP.NET Core sample application, OpenID Connect, OAuth 2.0, and Microsoft Graph.

The implementation demonstrated:

- Centralized application authentication
- Delegated Microsoft Graph authorization
- User and administrator consent management
- Enterprise application assignment enforcement
- Unauthorized access prevention
- Access restoration through authorized assignment
- Authentication monitoring and troubleshooting

**The most significant security validation was confirming that an unassigned user was denied access and subsequently gained access only after being assigned to the application.**

This project provides practical evidence of identity integration, enterprise application governance, and access-control testing relevant to IAM Analyst and Junior IAM Engineer responsibilities.

---

## Project Information

**Lab:** 07  
**Category:** Identity and Access Management  
**Platform:** Microsoft Entra ID  
**Protocols:** OpenID Connect / OAuth 2.0  
**API:** Microsoft Graph  
**Application:** ASP.NET Core Sample Application  
**Status:** Completed

---

*Part of my IAM Hands-On Labs portfolio, documenting practical experience with Microsoft Entra ID, authentication, authorization, and identity governance.*
