# Wazuh SIEM — Deployment Notes

## Project Overview

This document outlines the deployment of Wazuh SIEM within the Active Directory home lab.

The Wazuh manager was deployed on Ubuntu Server, with Windows agents installed on the domain controller and Windows client.

**Deployment Status:** Operational

## Wazuh Manager

The Wazuh manager was deployed on an Ubuntu Server virtual machine.

The manager serves as the central component responsible for receiving and processing security data from connected agents.

**Platform:**
- Operating System: Ubuntu Server
- Component: Wazuh Manager

## Windows Agent Deployment

Wazuh agents were installed on the following systems:

| Endpoint | Operating System | Role |
|---|---|---|
| Domain Controller | Windows Server 2022 | Active Directory infrastructure |
| Windows Client | Windows 10 | Domain-joined endpoint |

Both agents were configured to communicate with the Ubuntu-based Wazuh manager.

## Agent Connectivity

After installation and configuration, both Windows agents successfully connected to the Wazuh manager.

The manager receives security event data from both endpoints, allowing centralized monitoring through the Wazuh dashboard.

## Deployment Verification

Deployment functionality was verified by confirming:

- Both Windows agents appeared in the Wazuh dashboard.
- Both agents established communication with the manager.
- Windows security event data was being collected.
- Authentication-related events were available for examination.

## Deployment Challenges

During development, network configuration and connectivity required attention to ensure the Windows endpoints could communicate with the Ubuntu-based manager.

These configuration adjustments were part of establishing a functional centralized monitoring environment.

## Current State

The Wazuh deployment is operational, with both Windows endpoints reporting to the manager.

Further development will focus on expanding monitoring capabilities, improving event visibility, and documenting security investigations.
