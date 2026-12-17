# Lab 02: Enterprise SAML 2.0 Single Sign-On (SSO) Integration

### Microsoft Entra ID | Identity & Access Management (IAM)

## Project Overview

This hands-on lab demonstrates the implementation of SAML 2.0 Single Sign-On (SSO) between Microsoft Entra ID and Microsoft Entra SAML Toolkit.

The goal was to simulate an enterprise application integration where employees authenticate using their organization's centralized identity provider instead of managing separate application credentials.

In this environment:

- **Identity Provider (IdP):** Microsoft Entra ID
- **Service Provider (SP):** Microsoft Entra SAML Toolkit
- **Authentication Protocol:** SAML 2.0
- **Test User:** Mike

The project covers enterprise application onboarding, SAML federation configuration, user access assignment, and authentication verification.

---

## Technologies & Skills

- Microsoft Entra ID
- Enterprise Applications
- SAML 2.0 Federation
- Single Sign-On (SSO)
- Identity Provider / Service Provider Integration
- SAML Signing Certificates
- User Access Management
- Microsoft My Apps
- Authentication Logs

---

## Lab Architecture

The authentication flow follows this process:

**User → SAML Toolkit (SP) → Microsoft Entra ID (IdP) → SAML Response → SAML Toolkit**

1. The user initiates authentication from the SAML Toolkit.
2. The application redirects the user to Microsoft Entra ID.
3. Entra ID authenticates the user.
4. Entra ID issues a signed SAML assertion.
5. The Service Provider validates the assertion.
6. The application establishes an authenticated session.

---

## Implementation

### Step 1: Create the Enterprise Application

Added **Microsoft Entra SAML Toolkit** from the Microsoft Entra application gallery.

This created the Enterprise Application used for the SAML integration.

![Enterprise Application Overview](01-Enterprise-App-Overview.png)

### Step 2: Configure Identity Provider Settings

Configured the Microsoft Entra ID identity provider information in the SAML Toolkit.

The configuration included:

- Login URL
- Microsoft Entra Identifier
- Logout URL
- SAML signing certificate

The certificate allows the Service Provider to verify SAML assertions signed by Microsoft Entra ID.

![Identity Provider Configuration](03-Toolkit-IdP-Settings.png)

### Step 3: Obtain Service Provider URLs

Created the SAML connection in the Toolkit and obtained the application-specific authentication endpoints.

![Service Provider URLs](04-Toolkit-SP-URLs.png)

### Step 4: Configure SAML Single Sign-On

Navigated to:

**Microsoft Entra ID → Enterprise Applications → Microsoft Entra SAML Toolkit → Single Sign-On**

Configured the following settings:

| Setting | Configuration |
|---------|---------------|
| Identifier (Entity ID) | `https://samltoolkit.azurewebsites.net` |
| Reply URL (ACS) | `https://samltoolkit.azurewebsites.net/SAML/Consume/25665` |
| Sign-on URL | `https://samltoolkit.azurewebsites.net/SAML/Login/25665` |

**Entity ID:** Identifies the Service Provider.

**ACS URL:** Receives the SAML authentication response.

**Sign-on URL:** Initiates authentication from the Service Provider.

![Basic SAML Configuration](05-Entra-Basic-SAML-Settings.png)

The configuration was saved successfully.

![SAML Configuration Saved](06-Entra-SAML-Saved.png)

### Step 5: Assign Application Access

Assigned the test user **Mike** to Microsoft Entra SAML Toolkit through the Enterprise Application's **Users and Groups** settings.

![User Assignment](08-Toolkit-User-Assigned.png)

### Step 6: Test Single Sign-On

Verified that Microsoft Entra SAML Toolkit appeared in Mike's Microsoft My Apps dashboard.

![Microsoft My Apps](09-Toolkit-In-My-Apps.png)

Opened the Service Provider-initiated login URL to test the SAML authentication flow.

![SAML Login Page](10-SP-Initiated-Login.png)

### Step 7: Verify Authentication

Reviewed Microsoft Entra ID sign-in logs to confirm the authentication result.

The sign-in event recorded:

| Field | Result |
|-------|--------|
| User | Mike |
| Application | Microsoft Entra SAML Toolkit |
| Status | Success |
| Authentication Requirement | Single-factor authentication |
| Date | December 17, 2026 |

![Successful SAML Toolkit Sign-in](14-Toolkit-Signin-Verified.png)

**Validation:** Microsoft Entra ID recorded a successful authentication event for Microsoft Entra SAML Toolkit.

---

## Lab Results

| Validation Test | Result |
|-----------------|--------|
| Enterprise Application Created | Passed |
| Identity Provider Settings Configured | Passed |
| SAML Configuration Saved | Passed |
| Test User Assigned | Passed |
| Application Visible in My Apps | Passed |
| Application Sign-in Verified | Passed |

---

## Security Considerations

- SAML signing certificates establish trust and help verify assertion integrity.
- Entity ID and ACS URL values must match the Service Provider configuration.
- Enterprise Application assignments help control application access.
- Authentication events can be monitored using Microsoft Entra sign-in logs.
- SAML signing certificates should be monitored for expiration.
- The successful sign-in recorded single-factor authentication; MFA enforcement was not demonstrated in this lab.

---

## Key Takeaways

This project strengthened my practical understanding of:

- Enterprise SSO integration
- SAML 2.0 federation
- Identity Provider and Service Provider relationships
- Authentication trust configuration
- Application access assignments
- SAML authentication troubleshooting
- Sign-in log analysis

## Future Improvements

- Configure Conditional Access and MFA.
- Test unauthorized application access.
- Explore SAML NameID and attribute claims.
- Configure group-based application access.
- Practice troubleshooting SAML configuration errors.

---

## References

[Microsoft Learn: Configure Microsoft Entra SAML Toolkit for SSO](https://learn.microsoft.com/en-us/entra/identity/saas-apps/saml-toolkit-tutorial)

---

**Author:** Roshani Thapa  
**Certifications:** Microsoft SC-300 | CompTIA Security+  
**Project Type:** Personal IAM Hands-on Lab
