# Copilot instructions for NetApp Console local deployment documentation

## Repository overview
Product: NetApp Console local deployment


NetApp Console local deployment is the self-hosted deployment model of the NetApp Console control plane. This repository documents how to deploy, configure, administer, and troubleshoot NetApp Console local deployment, including IAM, storage management, monitoring, alerts, and related data services.

## Product-specific context

- Product name usage:
  - Use "NetApp Console" for the SaaS product and "NetApp Console local deployment" for the self-hosted option.
  - In headings, use "NetApp Console local deployment" without the article "the".
  - In body text, first reference should be "NetApp Console local deployment" and subsequent references can be "Console local deployment" with "Console" capitalized.

- Repository-specific concepts:
  - Self-hosted control plane and data boundaries: NetApp Console local deployment runs in customer-managed infrastructure, giving administrators control over deployment, connectivity, operational boundaries, and management traffic.
  - Hierarchy and delegated administration: organizations, folders, fleets, and associated resources define how access, ownership, and governance are scoped across the environment.
  - Identity and access management (IAM): administrators manage users, roles, permissions, Active Directory integration, service accounts, MFA, and assignment to folders or fleets.
  - Storage classes and drift: storage classes define approved storage standards, and drift refers to workloads that no longer match the class because configuration or performance has changed; Console local deployment monitors and helps remediate drift.
  - Audit and compliance: administrative actions generate audit records that can be reviewed and exported for governance, investigation, and compliance reporting.
  - Workload and storage monitoring: dashboards, alerts, performance analysis, and compliance categories help administrators assess health, risk, and capacity across managed resources.
  - API automation and service accounts: NetApp Console local deployment supports repeatable automation through scoped service accounts and role-based API access.
  - AI assistant guardrails: LLM-assisted operations are limited by RBAC, storage policies, user scope, and confirmation requirements before sensitive actions are executed.

## Typical user workflows

- Deployment workflow: plan the local deployment -> install and configure the environment -> add systems -> configure users, roles, and access -> validate connectivity and monitoring.
- Console administration workflow: manage organizations, folders, and fleets -> assign users and permissions 
- Storage administration workflow: define and manage storage classes -> monitor storage usage and performance -> remediate drift or misconfigurations -> optimize storage resources.
- Operations workflow: monitor health and compliance -> review alerts and metrics -> remediate drift or performance issues -> verify system status.

