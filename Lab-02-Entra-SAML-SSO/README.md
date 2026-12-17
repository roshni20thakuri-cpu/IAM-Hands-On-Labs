# Lab 02 - Microsoft Entra ID SAML 2.0 SSO Integration

## Overview

This hands-on IAM lab demonstrates SAML 2.0 Single Sign-On (SSO)
integration between Microsoft Entra ID and Microsoft Entra SAML Toolkit.

Microsoft Entra ID acts as the Identity Provider (IdP), while
Microsoft Entra SAML Toolkit acts as the Service Provider (SP).

The objective was to configure SAML authentication, establish trust
between both applications, assign a test user, and verify successful
authentication.

## Technologies Used

- Microsoft Entra ID
- Microsoft Entra SAML Toolkit
- SAML 2.0
- Enterprise Applications
- SAML Signing Certificates
- Microsoft My Apps
- Microsoft Entra Sign-in Logs

## Lab Environment

| Component | Configuration |
|-----------|---------------|
| Identity Provider | Microsoft Entra ID |
| Service Provider | Microsoft Entra SAML Toolkit |
| Protocol | SAML 2.0 |
| Test User | Mike |
| Environment | Personal Entra ID Lab |

---

## 1. Create Enterprise Application

Added Microsoft Entra SAML Toolkit from the Microsoft Entra
Enterprise Application gallery.

01-Enterprise-App-Overview.png

## 2. Configure Identity Provider Settings

Configured the Microsoft Entra ID Login URL, Identifier,
Logout URL, and SAML signing certificate in the SAML Toolkit.

03-Toolkit-IdP-Settings.png

## 3. Obtain Service Provider URLs

Created the SAML connection and obtained the Entity ID,
Assertion Consumer Service (ACS) URL, and SP-Initiated Login URL.

04-Toolkit-SP-URLs.png

## 4. Configure SAML in Microsoft Entra ID

Configured the following settings:

| Setting | Value |
|---------|-------|
| Entity ID | `https://samltoolkit.azurewebsites.net` |
| ACS URL | `https://samltoolkit.azurewebsites.net/SAML/Consume/25665` |
| Sign-on URL | `https://samltoolkit.azurewebsites.net/SAML/Login/25665` |

05-Entra-Basic-SAML-Settings.png

Verified that the configuration was saved successfully.

06-Entra-SAML-Saved.png

## 5. Assign Test User

Assigned the test user Mike to Microsoft Entra SAML Toolkit
through Enterprise Applications > Users and Groups.

08-Toolkit-User-Assigned.png

## 6. Test SAML Single Sign-On

Verified that Microsoft Entra SAML Toolkit appeared
in Mike's Microsoft My Apps dashboard.

09-Toolkit-In-My-Apps.png

Opened the SP-Initiated Login URL and tested authentication.

10-SP-Initiated-Login.png

## 7. Verify Successful Authentication

Reviewed Microsoft Entra ID sign-in logs for Mike.

The sign-in event confirmed:

- Application: Microsoft Entra SAML Toolkit
- User: Mike
- Authentication Status: Success
- Authentication Requirement: Single-factor authentication

14-Toolkit-Signin-Verified.png

## Results

| Test | Result |
|------|--------|
| Enterprise Application Created | Passed |
| SAML Configuration Saved | Passed |
| User Assigned | Passed |
| Application Visible in My Apps | Passed |
| Authentication Verified in Sign-in Logs | Passed |

## Key Learnings

- Configuring SAML 2.0 Single Sign-On
- Understanding Identity Provider and Service Provider relationships
- Configuring Entity ID and ACS URL
- Establishing trust using SAML signing certificates
- Managing Enterprise Application assignments
- Verifying authentication using Microsoft Entra sign-in logs

## Reference

[Microsoft Entra SAML Toolkit Configuration Guide](https://learn.microsoft.com/en-us/entra/identity/saas-apps/saml-toolkit-tutorial)

---

**Author:** Roshani Thapa  
**Certification:** Microsoft SC-300 | CompTIA Security+  
**Project Type:** Personal IAM Hands-on Lab
