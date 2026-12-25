# Windows Server MFA Implementation | FortiAuthenticator

**Project period:** October - November 2026  
**Domain:** Privileged Access and Identity Security

## Project overview

Implemented multi-factor authentication (MFA) for administrative Windows Server access. The project added token-based identity verification for protected interactive logons, including Remote Desktop Protocol (RDP) and console access, through FortiAuthenticator and the Windows authentication agent.

## Objectives

- Reduce reliance on password-only administrative authentication.
- Enforce a second verification factor for protected server logons.
- Centralize token management and support repeatable agent deployment.

## Technology stack

| Component | Technology |
| --- | --- |
| Server platform | Microsoft Windows Server |
| Identity directory | Active Directory |
| MFA | FortiAuthenticator and FortiToken (OTP) |
| Windows integration | FortiAuthenticator Agent for Microsoft Windows |
| Deployment | PowerShell, trusted certificates |

## Conceptual architecture

~~~mermaid
flowchart LR
    A[Authorized administrator] -->|RDP or console logon| W[Windows Server with MFA agent]
    A -->|Second factor| W
    W -->|Authentication request| F[FortiAuthenticator]
    F -->|Identity validation| D[Active Directory]
    F -->|Verification result| W
    W -->|Access after required checks| S[Administrative session]
~~~

The diagram illustrates the logical authentication relationship only.

## Implementation

1. Integrated FortiAuthenticator with the enterprise identity directory and assigned tokens to authorized identities.
2. Prepared agent installation and certificate trust requirements for Windows Server.
3. Configured the agent to protect the intended administrative logon methods.
4. Used PowerShell to support repeatable agent deployment.
5. Coordinated firewall policy requirements for the authentication service.
6. Considered offline OTP behavior and controlled recovery procedures before wider deployment.

## Validation and results

- Verified enforcement of the MFA challenge during protected administrative logons.
- Confirmed valid token authentication and checked offline OTP behavior.
- Added a second verification factor to administrative server access, reducing exposure to compromised passwords alone.
- Established a repeatable agent deployment approach.

## Confidentiality

This portfolio case study excludes server names, addresses, credentials, token details, certificates, policy rules and recovery details. It is not a production deployment guide.
