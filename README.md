# RSA Cloud Authentication Service Lab

A documented group lab deploying and evaluating RSA Cloud Authentication Service (CAS) with Active Directory, Windows multi-factor authentication, SAML single sign-on, and authentication load testing. The repository contains the demonstration slide deck and this README. It records an identity and access management deployment using RSA products; application source code and deployment automation are not included.

## What the demonstration covers

- Windows Server roles for Active Directory, DNS, and DHCP.
- RSA Identity Router setup, identity-source configuration, and user synchronization with CAS.
- RSA My Page configuration and authentication.
- RSA MFA Agent configuration on a domain-joined Windows VM, including online push authentication and offline tokencode fallback.
- RADIUS authentication testing with NTRadPing.
- IdP-initiated and SP-initiated SAML application access.
- Apache JMeter testing of CAS REST requests and Identity Router RADIUS authentication.

## Repository structure

| File | Contents |
| --- | --- |
| [RSA Cloud Authentication Project Demo.pdf](RSA%20Cloud%20Authentication%20Project%20Demo.pdf) | 46-page presentation with architecture notes, configuration screenshots, authentication demonstrations, and performance-test results. |
| [README.md](README.md) | Guide to the submitted demonstration and its reproduction requirements. |

## Read the demonstration

Open the [PDF](RSA%20Cloud%20Authentication%20Project%20Demo.pdf) in a PDF viewer. Page numbers below count from the first page of the file:

| Pages | Topic |
| --- | --- |
| 1-4 | Project overview, components, and milestone timeline. |
| 5-12 | Domain controller, Identity Router, identity synchronization, and My Page. |
| 13-22 | Windows MFA policies, API configuration, online/offline authentication, and NTRadPing. |
| 23-31 | SAML policies and IdP/SP-initiated application access. |
| 32-44 | JMeter setup, RADIUS and REST results, and protocol comparison. |
| 45-46 | Conclusions and closing slide. |

## Reproduction requirements

There is no repository build or application launch command. Recreating the demonstrated environment requires access to RSA CAS and Identity Router, Windows Server VMs with Active Directory/DNS/DHCP, a domain-joined Windows endpoint with RSA MFA Agent, a SAML service provider, NTRadPing, and Apache JMeter with a RADIUS plugin.

Follow the deck's milestone order: establish the directory and Identity Router, synchronize identities, configure endpoint MFA, configure SAML application access, and then recreate the REST/RADIUS test plans. Use your own tenant, identities, policies, endpoints, and credentials. VM images, exported RSA configuration, SAML application metadata, and JMeter `.jmx` plans are not committed, so the screenshots do not form a complete automated setup.

## Recorded results

The load-testing section describes a target of **50 requests per second for two minutes** and compares REST and RADIUS behavior. It includes request results, aggregate reports, and response-time graphs, with conclusions discussing lower RADIUS throughput and authentication delays. These are recorded lab observations; reproducing the same test requires rebuilding the missing test plans and environment.

## Tech stack

RSA Cloud Authentication Service, RSA Identity Router, RSA MFA Agent, Windows Server, Active Directory, DNS, DHCP, SAML, RADIUS, REST, NTRadPing, and Apache JMeter.

## Author and project credits

Abdelrahman Darwish ([GitHub @darwish012](https://github.com/darwish012)). The deck identifies Group 5 at GUC, instructor Dr. Minar El-Aasser, and supervisor Youssef Albert, dated 19 May 2025.
