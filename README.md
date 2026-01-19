# Cloud Infrastructure – Terraform

## Overview
This repository contains Terraform code used to provision cloud
infrastructure supporting the SRE Platform Lab.

The focus is on **secure, modular, and environment-aware infrastructure**
rather than one-off resource creation.

## Design Principles
- Modular infrastructure
- Least privilege by default
- Environment isolation
- Remote state management
- Reviewable and auditable changes

## Scope
- Network foundations
- Compute and cluster primitives
- Kubernetes infrastructure support

## Non-Goals
- Application deployment
- Manual resource management
- Environment-specific hacks

## Relationship to Platform
This repository provisions the underlying infrastructure consumed by
the `sre-platform-lab` platform and configured via Ansible automation.

## Author
Prashanth Shetty  
Senior Cloud / SRE Engineer
