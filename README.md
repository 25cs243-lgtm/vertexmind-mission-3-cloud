# VertexMind Mission 3: Cloud Security & Networking

## Architecture & VPC Layout
- VPC CIDR: 10.0.0.0/16 across 2 Availability Zones (ap-south-1a, ap-south-1b)
- Public subnets: 10.0.1.0/24 (Internet Gateway route for web tier)
- Private subnets: 10.0.11.0/24 (app tier; no NAT Gateway used for cost control)

## Security Groups
- web-sg: Allow TCP 80 from 0.0.0.0/0 (HTTP ingress)
- app-sg: Allow TCP 8080 from web-sg only (no public SSH/0.0.0.0/0)

## Connectivity Tests
- web -> app:8080: Allowed
- web -> app:22: Blocked / Timed out
- internet -> app: Blocked / Timed out

## IAM & Best Practices
- IAM groups for people, IAM roles for services (no hardcoded keys), least-privilege ARNs
- MFA enabled, encryption at rest/in transit, VPC Flow Logs & CloudTrail reviewed

## Top 3 Findings & Fixes
1. App tier exposed broadly -> Restricted to web-sg
2. Overly broad IAM actions -> Scoped to specific ARNs & actions
3. Missing log check -> Verified flow/audit logs & before/after risk ratings
