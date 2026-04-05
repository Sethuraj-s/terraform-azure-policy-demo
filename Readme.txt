Title
Terraform + Azure Policy Demo: End‑to‑End Governance Automation

Overview
Provision Azure resources with Terraform.

Secure authentication using Service Principal + environment variables.

Centralized state management with Azure Storage backend.

Governance enforcement with built‑in Azure Policy (Require Tag).

Compliance validation via Azure Portal.

Steps
Local Environment Setup

Installed Terraform CLI.

Configured Service Principal authentication.

Infrastructure Deployment

Created Resource Group + Storage Account.

Applied tags (env=dev).

Backend Migration

Configured Azure Storage backend for state.

Governance Enforcement

Assigned built‑in policy “Require a tag on resources” with deny effect.

Tested compliance with/without tags.

Validation

Captured compliance dashboard screenshots.

Verified deny messages in Terraform CLI.

Screenshots
Terraform run (success).

Terraform run (denied by policy).

Policy assignment screen.

Compliance dashboard.

Tech Stack
Terraform

Azure Resource Manager

Azure Policy

Service Principal Authentication