# Wazuh SIEM — Security Monitoring

## Overview

This document describes the security monitoring capabilities configured within the Active Directory and Wazuh home lab.

The Wazuh deployment centralizes security event data from three monitored endpoints:

- Windows Server 2022 domain controller
- Windows 10 domain client
- Ubuntu endpoint

## Windows Security Event Monitoring

Wazuh agents collect Windows security event data from the Windows Server 2022 and Windows 10 systems.

The collected events are forwarded to the Wazuh manager for centralized analysis.

Monitoring focuses on Windows Security Event Logs and authentication-related activity.

## Authentication Monitoring

Authentication events are examined to understand login activity and identify potentially unusual authentication behavior.

Areas of interest include:

- Failed authentication attempts
- Successful authentication activity
- Account information associated with events
- Logon types
- Windows authentication status and substatus codes
- Event timestamps

## Wazuh Dashboard

Wazuh dashboard components have been configured to provide visibility into Windows security events and failed authentication activity.

The dashboard is used to examine collected events and identify patterns that warrant further investigation.

## Linux Endpoint Monitoring

The Ubuntu endpoint is connected to the Wazuh manager through a Wazuh agent.

This provides centralized visibility into security information collected from the Linux system alongside the Windows endpoints.

## Current Monitoring Capabilities

The current deployment provides:

- Centralized event collection from three endpoints
- Windows Security Event Log monitoring
- Authentication event visibility
- Failed login event examination
- Linux endpoint integration

## Planned Improvements

The following capabilities remain under consideration or development:

- File Integrity Monitoring (FIM)
- Expanded Linux security event monitoring
- Additional dashboard visualizations
- More detailed authentication investigations

## Project Status

The centralized monitoring environment is operational.

Monitoring capabilities are being expanded as the lab develops.
