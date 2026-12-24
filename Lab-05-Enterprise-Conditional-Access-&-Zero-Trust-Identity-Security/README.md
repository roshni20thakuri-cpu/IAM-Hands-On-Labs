# Lab 05: Enterprise Conditional Access & Zero Trust Identity Security

## Project Overview

This hands-on project demonstrates the implementation and validation of Microsoft Entra ID Conditional Access policies to strengthen identity security using Zero Trust principles.

I configured and tested three Conditional Access policies covering employee multi-factor authentication (MFA), phishing-resistant authentication, and legacy authentication blocking.

The project focuses on secure authentication, policy enforcement, access control, and sign-in monitoring in a Microsoft Entra ID lab environment.

## Technologies Used

- Microsoft Entra ID
- Microsoft Entra Conditional Access
- Microsoft Authenticator
- Passkeys (FIDO2)
- Microsoft 365
- Microsoft Entra Sign-in Logs
- Conditional Access What If Tool

## Business Scenario

Organizations need to protect employee accounts and administrative resources against credential theft, phishing attacks, and insecure authentication methods.

This lab addresses three security requirements:

1. Require MFA for employee access.
2. Require phishing-resistant authentication for administrator portal access.
3. Block legacy authentication clients that cannot support modern authentication controls.

---

## Lab Environment

| Component | Configuration |
|---|---|
| Identity platform | Microsoft Entra ID |
| Test user | Mike |
| Administrator | Roshani |
| Security group | CA-Lab-Employees |
| Emergency access account | Emergencyadmin |
| Authentication methods | Microsoft Authenticator, Passkey |
| Testing methods | Report-only, What If, Sign-in Logs |

## 1. Lab Preparation

Created a dedicated security group for employee MFA testing and configured an emergency administrator account exclusion to reduce the risk of administrative lockout.

### Employee Security Group

### Emergency Administrator Role Assignment

**Note:** An emergency administrator portal access test returned an access error. The role assignment was documented, but successful emergency administrative recovery was not verified.

---

# 2. CA01: Require MFA for Employees

**Policy:** `CA01-Require-MFA-Employees`

### Objective

Require multi-factor authentication for members of the employee security group when accessing Microsoft 365 resources.

### Configuration

- Included: CA-Lab-Employees security group
- Excluded: Emergency administrator and lab administrator
- Target resource: Office 365
- Grant control: Require multifactor authentication
- Testing approach: Report-only followed by enforcement

### Policy Configuration

**Employee group assignment**

![Employee Group Assignment](screenshots/CA01-Employee-MFA/01-Employee-Group-Targeting.png)

**MFA requirement**

![MFA Requirement](screenshots/CA01-Employee-MFA/04-Require-MFA.png)

### Authentication Testing

Registered Microsoft Authenticator for the test account and performed an interactive sign-in.

Microsoft Entra prompted the user to approve the authentication request using Microsoft Authenticator.

![Microsoft Authenticator Challenge](screenshots/CA01-Employee-MFA/08-Authenticator-Challenge.png)

### Enforcement Verification

After enabling CA01, I reviewed the Microsoft Entra sign-in logs.

The Conditional Access evaluation confirmed:

- Policy state: Enabled
- User assignment: Matched
- Resource assignment: Matched
- Grant controls: Satisfied
- Conditional Access result: Success

![CA01 Enforcement Success](screenshots/CA01-Employee-MFA/09-Enforced-MFA-Success.png)

**Result:** Successfully configured and enforced employee MFA for the targeted lab account.

---

# 3. CA02: Phishing-Resistant MFA

**Policy:** `CA02-Phishing-Resistant-MFA-Admins`

### Objective

Strengthen administrator portal authentication by requiring phishing-resistant MFA rather than relying solely on traditional MFA methods.

### Configuration

- Included user: Mike
- Excluded: Emergency administrator
- Target resource: Microsoft Admin Portals
- Grant control: Require authentication strength
- Authentication strength: Phishing-resistant MFA
- Authentication method tested: Passkey

### Authentication Strength Configuration

Configured the Conditional Access grant control to require phishing-resistant MFA.

![Phishing Resistant Authentication Strength](screenshots/CA02-Phishing-Resistant-MFA/03-Phishing-Resistant-Strength.png)

### Passkey Registration

Registered a synced passkey for the test account using Microsoft Password Manager.

![Passkey Registration](screenshots/CA02-Phishing-Resistant-MFA/05-Registered-Passkey.png)

### Report-Only Testing

Initially evaluated the policy in Report-only mode.

An earlier evaluation showed the authentication strength requirement was not satisfied.

After testing passkey authentication, the Report-only evaluation returned Success.

![CA02 Report Only Success](screenshots/CA02-Phishing-Resistant-MFA/08-Report-Only-Success.png)

### Passkey Authentication

Tested administrator portal sign-in using the registered passkey and Windows security verification.

![Passkey Authentication](screenshots/CA02-Phishing-Resistant-MFA/09-Passkey-Manager-Prompt.png)

### Enforcement Verification

Changed the policy state to On and performed another sign-in.

Microsoft Entra sign-in logs confirmed:

- Policy: CA02-Phishing-Resistant-MFA-Admins
- Grant control: Require authentication strength
- Conditional Access result: Success

![CA02 Enforcement Success](screenshots/CA02-Phishing-Resistant-MFA/10-Enforced-Policy-Success.png)

**Result:** Successfully enforced the phishing-resistant authentication strength requirement for the targeted administrator portal sign-in.

---

# 4. CA03: Block Legacy Authentication

**Policy:** `CA03-Block-Legacy-Authentication`

### Objective

Restrict legacy authentication clients that do not support modern authentication security controls.

### Configuration

- Included user: Mike
- Excluded: Emergency administrator and lab administrator
- Target resources: All resources
- Client app conditions:
  - Exchange ActiveSync clients
  - Other clients
- Grant control: Block access

### Legacy Authentication Conditions

Configured the policy to target legacy authentication clients while excluding modern browser authentication from the selected client conditions.

![Legacy Authentication Conditions](screenshots/CA03-Block-Legacy-Authentication/03-Legacy-Client-Conditions.png)

### Block Access Configuration

Configured the policy with the Block access grant control and initially saved it in Report-only mode.

![CA03 Block Access](screenshots/CA03-Block-Legacy-Authentication/04-Block-Access-Report-Only.png)

### What If Simulation

Used the Microsoft Entra Conditional Access What If tool to simulate a legacy authentication scenario.

**Simulation parameters:**

| Parameter | Value |
|---|---|
| User | Mike |
| Target resource | Office 365 Exchange Online |
| Device platform | Windows |
| Client app | Other clients |

The simulation listed CA03 under **Policies that will apply**, with Block access as the grant control.

![CA03 What If Evaluation](screenshots/CA03-Block-Legacy-Authentication/07-What-If-Policy-Applies.png)

### Policy Enforcement

After validating the simulated policy applicability, changed CA03 from Report-only to On.

![CA03 Policy Enabled](screenshots/CA03-Block-Legacy-Authentication/09-Policy-On.png)

### Modern Authentication Verification

Reviewed a successful modern browser sign-in for the test user.

CA03 showed Not Applied because the browser sign-in did not match the selected legacy authentication client conditions.

![Modern Authentication Verification](screenshots/CA03-Block-Legacy-Authentication/10-Modern-Browser-Not-Applied.png)

**Result:** Configured and enabled legacy authentication blocking. The What If simulation confirmed policy applicability, while modern browser authentication remained available.

**Testing limitation:** An actual blocked legacy authentication sign-in was not generated. Blocking behavior was validated through simulation rather than a real failed legacy authentication attempt.

---

# 5. Final Results

| Security Control | Implementation | Validation |
|---|---|---|
| CA01: Employee MFA | Enabled | Successful enforced MFA evaluation |
| CA02: Phishing-Resistant MFA | Enabled | Successful enforced authentication strength evaluation |
| CA03: Block Legacy Authentication | Enabled | What If simulation and modern browser sign-in verification |

## Security Skills Demonstrated

- Microsoft Entra Conditional Access policy configuration
- Multi-factor authentication enforcement
- Phishing-resistant authentication and passkeys
- Authentication strength configuration
- User and group-based policy targeting
- Emergency-access exclusions
- Report-only policy evaluation
- Conditional Access What If simulations
- Microsoft Entra sign-in log analysis
- Legacy authentication restrictions
- Zero Trust identity security principles

## Key Takeaways

This project strengthened my practical understanding of how organizations implement identity-based security controls using Microsoft Entra ID.

I gained hands-on experience designing Conditional Access policies, configuring authentication requirements, validating sign-in behavior, troubleshooting policy evaluations, and reviewing enforcement results.

The lab also reinforced the importance of testing policies before enforcement, protecting emergency administrative access, and distinguishing simulated results from actual authentication events.

---

**Project Type:** Hands-on IAM / Identity Security Lab  
**Platform:** Microsoft Entra ID  
**Focus:** Conditional Access, MFA, Passkeys, Legacy Authentication, Zero Trust
