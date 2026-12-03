# Microsoft Entra ID – Identity Security Investigation and Incident Response Lab

## Project Overview

This hands-on cybersecurity lab demonstrates an end-to-end identity security investigation and simulated incident response using Microsoft Entra ID.

The project focuses on authentication troubleshooting, multifactor authentication (MFA), sign-in log analysis, identity containment, credential remediation, account recovery, and administrative audit log analysis.

The objective is to demonstrate practical Identity and Access Management (IAM) and Security Operations Center (SOC) Analyst competencies within a controlled cloud identity environment.

## Lab Environment

- Microsoft Entra ID
- Microsoft Entra Admin Center
- Microsoft Authenticator
- Microsoft Entra Security Defaults
- Interactive user sign-in logs
- Administrative audit logs
- Google Chrome Incognito sessions
- Cloud-only test environment

All activities were performed using fictional test identities in a personal lab environment.

## Test User

| Attribute | Value |
|---|---|
| Display Name | Marcus Bennett |
| Employee ID | LAB004 |
| Department | Accounting |
| Job Title | Account Specialist |
| User Type | Member |
| Administrative Roles | None |

## Project Objectives

- Create and configure a cloud-based test identity.
- Register and verify multifactor authentication.
- Investigate successful, interrupted, and failed authentication attempts.
- Analyze Microsoft Entra sign-in error codes.
- Investigate source IP addresses and device information.
- Simulate identity incident containment.
- Disable a user account and revoke sign-in sessions.
- Validate that unauthorized sign-in attempts are blocked.
- Perform password remediation and account recovery.
- Verify administrative actions through audit logs.
- Reconstruct an incident response timeline.

## Phase 1 – Identity Creation and MFA Registration

Created a standard cloud-based user account named Marcus Bennett.

Registered Microsoft Authenticator as the user's authentication method and verified its registration through the Microsoft Entra Admin Center.

Security Defaults remained enabled throughout the lab.

### Security Concepts

- Identity provisioning
- Multifactor authentication
- Authentication method registration
- Least privilege
- Identity security configuration

## Phase 2 – Interrupted Sign-In Investigation

Investigated an interrupted authentication attempt associated with error code 50055.

### Findings

- Sign-in status: Interrupted
- Error code: 50055
- Primary password validation: Successful
- Additional action required: Password change

The user's password was accepted, but the authentication process was interrupted because a password change was required.

This demonstrated that an interrupted sign-in does not necessarily indicate invalid credentials or malicious activity.

## Phase 3 – Successful Authentication Investigation

Reviewed a successful interactive sign-in.

### Findings

- Sign-in status: Success
- Authentication requirement: Multifactor authentication
- Authentication policy: Security Defaults
- MFA requirement satisfied by a claim in the token

The sign-in logs confirmed that the MFA requirement had been satisfied.

A previously satisfied MFA requirement does not necessarily indicate that a new MFA challenge occurred during that specific sign-in event.

## Phase 4 – Failed Authentication Investigation

Simulated unsuccessful authentication attempts by intentionally entering an incorrect password for the test identity.

### Findings

- Sign-in status: Failure
- Error code: 50126
- Authentication method: Password
- Authentication result: False
- Failure reason: Invalid username or password

Multiple failed authentication attempts were recorded in the sign-in logs.

### Error Code Comparison

| Error Code | Description |
|---|---|
| 50055 | Password expired or password change required |
| 50126 | Invalid username or password |
| 50057 | User account disabled |

This investigation demonstrated the importance of distinguishing between authentication failures, interrupted authentication, and administrative access restrictions.

Repeated failed authentication attempts may warrant further investigation but do not independently establish that an account has been compromised.

## Phase 5 – IP Address and Device Investigation

Reviewed additional sign-in log attributes to establish authentication context.

### Location Analysis

- Reported geographic location
- Source IP address
- Autonomous System Number (ASN)
- Network information

### Device Analysis

- Browser information
- Operating system information
- Device management status
- Device compliance status

The test sign-in originated from a browser session that was reported as unmanaged and noncompliant.

These attributes provide useful investigative context but do not independently establish malicious activity.

## Phase 6 – Identity Incident Containment

Simulated the containment of a potentially compromised identity.

### Containment Actions

1. Disabled the Marcus Bennett user account.
2. Verified the account status was disabled.
3. Revoked existing sign-in sessions.
4. Attempted to authenticate using the disabled identity.
5. Investigated the resulting sign-in failure.

### Containment Validation

- Sign-in status: Failure
- Error code: 50057
- Failure reason: The user account is disabled

The user-facing authentication message indicated that the account was locked. However, the Microsoft Entra sign-in logs confirmed that the actual cause was administrative account disablement.

This demonstrated why security analysts should verify the underlying authentication error rather than relying solely on user-facing messages.

## Phase 7 – Credential Remediation

Attempted to reset the user's password while the account remained disabled.

The Microsoft Entra portal prevented the password reset.

Within this controlled lab, the account was subsequently re-enabled, and the administrative password reset was completed successfully.

### Remediation Actions

- Re-enabled the test identity.
- Successfully reset the user's password.
- Generated a temporary password.
- Required the user to change the temporary password.

In a production security incident, account restoration should follow approved incident response procedures to avoid exposing an account while potentially compromised credentials remain usable.

## Phase 8 – Account Recovery and Validation

Authenticated using the remediated test identity and completed the required password change.

Successfully restored access to the Microsoft Entra portal.

### Recovery Findings

- Account status: Enabled
- Password remediation: Successful
- Sign-in status: Success
- Authentication requirement: Multifactor authentication
- MFA requirement: Satisfied by claim in the token
- Administrative roles: None

The successful sign-in confirmed that authentication access had been restored without assigning additional administrative privileges.

## Phase 9 – Administrative Audit Log Investigation

Reviewed Microsoft Entra audit logs to establish administrative accountability and validate identity lifecycle changes.

### Account Disablement

| Property | Old Value | New Value |
|---|---|---|
| AccountEnabled | true | false |

Verified that the account disablement was successful and identified the administrator responsible for the action.

### Session Revocation

Reviewed the modified property:

`StsRefreshTokensValidFrom`

| Attribute | Value |
|---|---|
| Previous timestamp | 2026-12-02T20:51:05Z |
| Updated timestamp | 2026-12-02T22:15:48Z |

The updated timestamp demonstrated that the refresh token validity boundary had changed.

Previously issued refresh tokens are invalidated by session revocation. Existing access tokens may remain usable until expiration or earlier enforcement where supported.

The lab verified the timestamp change but did not independently test the replay of previously issued tokens.

### Account Re-enablement

| Property | Old Value | New Value |
|---|---|---|
| AccountEnabled | false | true |

Verified that the test identity was restored to an enabled state.

### Administrative Password Reset

- Activity: Reset password (by admin)
- Category: UserManagement
- Status: Success
- Status reason: Successfully completed reset
- Actor type: User

Additional audit events documented password change attempts, successful password changes, password profile updates, and refresh token validity timestamp updates.

## Incident Response Timeline

All times below are Central Time on December 2, 2026.

| Time | Event |
|---|---|
| 1:50 PM | Test identity created |
| 2:43 PM | Interrupted authentication investigated |
| 2:53 PM | Successful authentication verified |
| 3:32 PM | Failed authentication attempts investigated |
| 4:13 PM | Account administratively disabled |
| 4:15 PM | Session revocation timestamp updated |
| 4:20 PM | Disabled account sign-in failure verified |
| 4:36 PM | Successful administrative password reset recorded |
| 4:42 PM | Additional successful password reset recorded |
| 4:46 PM | Successful user password change recorded |
| 4:46 PM | Successful recovery sign-in verified |

## Incident Response Workflow

Investigation → Containment → Remediation → Recovery → Validation

The lab demonstrated how authentication telemetry and administrative audit evidence can be combined to reconstruct an identity security incident.

## Key Security Findings and Lessons Learned

- User-facing authentication messages may differ from the underlying sign-in failure reason.
- Interrupted authentication does not necessarily indicate invalid credentials.
- Failed authentication attempts require contextual investigation.
- MFA requirements can be satisfied by existing token claims.
- Account disablement prevents new successful authentication.
- Session revocation updates refresh token validity.
- Password remediation and account restoration require careful sequencing.
- Successful authentication does not automatically grant administrative privileges.
- Sign-in logs provide authentication evidence.
- Audit logs provide evidence of administrative actions and identity configuration changes.
- Administrative accountability is essential to incident response and identity governance.
- Successful recovery should be validated through authentication logs.

## IAM and Cybersecurity Competencies Demonstrated

- Identity and Access Management (IAM)
- Microsoft Entra ID administration
- Identity security investigations
- Authentication troubleshooting
- Multifactor authentication (MFA)
- Sign-in log analysis
- Administrative audit log analysis
- Incident containment
- Credential remediation
- Session revocation
- Account recovery
- Least privilege
- Administrative accountability
- Incident timeline reconstruction
- Security evidence collection
- Technical documentation

## Security Evidence

Supporting screenshots document the authentication investigation, containment actions, remediation process, account recovery, and administrative audit findings.

Sensitive information, including credentials, tenant identifiers, administrator identities, IP addresses, and unique identifiers, must be redacted before publication.

### Phase 1 – Identity Creation and MFA Registration

- [01 – Test User Creation](Leave completely blank01-Test-User-Creation.png)
- [02 – Microsoft Authenticator Registration](Leave completely blank02-Microsoft-Authenticator-Registration.png)
- [03 – Authentication Methods Verification](Leave completely blank03-Authentication-Methods-Verification.png)

### Phase 2 – Interrupted Sign-In Investigation

- [04 – Interrupted Sign In Analysis](Leave completely blank04-Interrupted-Sign-In-Analysis.png)
- [05 – Authentication Details Analysis](Leave completely blank05-Authentication-Details-Analysis.png)

### Phase 3 – Successful Authentication Investigation

- [06 – Successful Sign In](Leave completely blank06-Successful-Sign-In.png)
- [07 – Security Defaults Verification](Leave completely blank07-Security-Defaults-Verification.png)
- [08 – Successful Authentication Details](Leave completely blank08-Successful-Authentication-Details.png)

### Phase 4 – Failed Authentication Investigation

- [09 – Failed Sign In Attempt](Leave completely blank09-Failed-Sign-In-Attempt.png)
- [10 – Failed Sign In Logs](Leave completely blank10-Failed-Sign-In-Logs.png)
- [11 – Failed Sign In Basic Info](Leave completely blank11-Failed-Sign-In-Basic-Info.png)
- [12 – Failed Authentication Details](Leave completely blank12-Failed-Authentication-Details.png)

### Phase 5 – IP Address and Device Investigation

- [13 – Failed Sign In Location](Leave completely blank13-Failed-Sign-In-Location.png)
- [14 – Failed Sign In Device Information](Leave completely blank14-Failed-Sign-In-Device-Information.png)

### Phase 6 – Identity Incident Containment

- [15 – Account Disabled Containment](Leave completely blank15-Account-Disabled-Containment.png)
- [16 – Revoke Sessions Confirmation](Leave completely blank16-Revoke-Sessions-Confirmation.png)
- [17 – Disabled Account Sign In Blocked](Leave completely blank17-Disabled-Account-Sign-In-Blocked.png)
- [18 – Disabled Account Sign In Log](Leave completely blank18-Disabled-Account-Sign-In-Log.png)

### Phase 7 – Credential Remediation

- [19 – Password Reset Blocked](Leave completely blank19-Password-Reset-Blocked.png)
- [20 – Password Reset Success](Leave completely blank20-Password-Reset-Success.png)

### Phase 8 – Account Recovery and Validation

- [21 – Successful Account Recovery](Leave completely blank21-Successful-Account-Recovery.png)
- [22 – Recovery Sign In Verification](Leave completely blank22-Recovery-Sign-In-Verification.png)

### Phase 9 – Administrative Audit Log Investigation

- [23 – Administrative Audit Log Overview](Leave completely blank23-Administrative-Audit-Log-Overview.png)
- [24 – Audit Account Disablement](Leave completely blank24-Audit-Account-Disablement.png)
- [25 – Audit Account Disablement Activity](Leave completely blank25-Audit-Account-Disablement-Activity.png)
- [26 – Audit Session Revocation](Leave completely blank26-Audit-Session-Revocation.png)
- [27 – Audit Account Reenablement](Leave completely blank27-Audit-Account-Reenablement.png)
- [28 – Audit Password Reset Success](Leave completely blank28-Audit-Password-Reset-Success.png)

## Related IAM Projects

- [Project 1 – Microsoft Entra ID Joiner, Mover, Leaver Lifecycle Management](https://github.com/chowell-IAM/Microsoft-Entra-ID-JML-Lab)
- [Project 2 – Microsoft Entra ID RBAC and Least Privilege](https://github.com/chowell-IAM/Microsoft-Entra-ID-RBAC-Lab)
- Project 3 – Microsoft Entra ID Non-Human Identity Management
- Project 4 – Microsoft Entra ID Identity Security Investigation and Incident Response

## Professional Development

This project is part of my ongoing hands-on development in Identity and Access Management and cybersecurity, building upon 28 years of enterprise IT experience and my CompTIA Security+ certification.

My goal is to combine enterprise IT experience with practical cloud identity security, identity governance, authentication investigation, and incident response capabilities.

## Disclaimer

This project was conducted in a personal, controlled Microsoft Entra ID lab using fictional test identities.

No production systems, employer resources, customer information, or real compromised accounts were involved.

## Author

Corey Howell

CompTIA Security+ Certified | Identity and Access Management | Cybersecurity | Microsoft Entra ID | Active Directory

Never stop learning. Never stop growing.
