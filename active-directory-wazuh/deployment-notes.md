# Wazuh SIEM — Deployment Notes

## Project Overview

This document outlines the deployment of Wazuh SIEM within the Active Directory home lab.

The Wazuh manager runs on a dedicated Ubuntu Server virtual machine and receives security data from three monitored endpoints.

**Deployment Status:** Operational

## Wazuh Manager

The Wazuh manager was deployed on a dedicated Ubuntu Server virtual machine.

The manager serves as the central component responsible for receiving and processing security data from connected agents.

**Platform:**
- Operating System: Ubuntu Server
- Component: Wazuh Manager

## Monitored Endpoints

Wazuh agents were installed on three separate virtual machines.

| Endpoint | Operating System | Role |
|---|---|---|
| Domain Controller | Windows Server 2022 | Active Directory infrastructure |
| Windows Client | Windows 10 | Domain-joined endpoint |
| Linux Endpoint | Ubuntu Server | Linux endpoint monitoring |

Each endpoint runs a Wazuh agent configured to communicate with the centralized Wazuh manager.

## Agent Connectivity

All three monitored endpoints were successfully connected to the Wazuh manager.

The agents forward collected security information to the manager, allowing centralized monitoring through the Wazuh dashboard.

## Deployment Verification

Deployment functionality was verified by confirming:

- All three agents appeared in the Wazuh dashboard.
- All three agents established communication with the manager.
- Windows security event data was being collected.
- Authentication-related events were available for examination.

## Deployment Challenges

Network configuration and connectivity required attention during deployment to ensure that the monitored endpoints could communicate with the Wazuh manager.

These adjustments helped establish a functional centralized monitoring environment.

## Current State

The Wazuh deployment is operational, with three monitored endpoints reporting to the centralized manager.

Further development will focus on expanding monitoring capabilities, improving event visibility, and documenting security investigations.
