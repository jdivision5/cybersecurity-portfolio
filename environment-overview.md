# Active Directory & Wazuh Home Lab — Environment Overview

## Project Overview

This project is a virtualized home lab designed to explore Windows infrastructure, Active Directory administration, and centralized security monitoring.

The environment combines a Windows domain with a Wazuh SIEM deployment to collect and examine security events from multiple systems.

**Project Status:** In Progress

## Lab Architecture

The environment consists of three primary virtual machines:

| System | Operating System | Role |
|---|---|---|
| Domain Controller | Windows Server 2022 | Active Directory and domain services |
| Windows Client | Windows 10 | Domain-joined endpoint |
| Wazuh Server | Ubuntu Server | Centralized security monitoring |

## Active Directory Configuration

An Active Directory domain was established using Windows Server 2022.

**Domain:** `lab.local`

The Windows Server 2022 machine functions as the domain controller, providing centralized domain authentication and directory services.

A Windows 10 client was joined to the domain to provide an endpoint for administration and security monitoring activities.

## Wazuh Deployment

Wazuh was deployed on an Ubuntu Server virtual machine.

The Wazuh manager serves as the centralized monitoring component of the environment.

Wazuh agents were installed on:

- Windows Server 2022 domain controller
- Windows 10 domain client

Both agents forward collected security information to the Wazuh manager for centralized analysis.

## Monitoring Objectives

The lab is being developed to explore:

- Windows Security Event Log collection
- Authentication activity monitoring
- Failed authentication events
- Security event analysis
- Centralized endpoint monitoring
- File integrity monitoring

## Technologies Used

- Windows Server 2022
- Windows 10
- Active Directory
- Ubuntu Server
- Wazuh SIEM
- Virtual machines

## Project Development

The environment is being expanded incrementally. Current work includes Windows event collection and authentication monitoring.

Additional monitoring capabilities and investigation documentation will be added as the project develops.
