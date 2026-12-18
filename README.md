# aws-iam-guardrails-zero-cost-lab
Zero-cost AWS IAM governance and guardrail lab testing region restrictions, CloudTrail protection, permissions boundaries, least privilege, and policy evaluation alongside organization SCPs.
In AWS, effective permissions for an IAM principal require an explicit allow and **no explicit deny** across applicable guardrails—including Service Control Policies (SCPs), IAM Permissions Boundaries, and identity policies.
```mermaid
flowchart TD
    A["CLI / Console API Request<br/>(e.g., ca-central-1 or us-east-1)"] --> B{"Organization SCP<br/>(e.g., p-7heom97e)"}
    B -- "Explicit Deny" --> X["Denied by SCP"]
    B -- "Allowed" --> C{"IAM Permissions Boundary<br/>(BoundaryCanadaAndAudit)"}
    C -- "Explicit Deny / Not in Boundary" --> Y["Denied by Permissions Boundary"]
    C -- "Within Boundary" --> D{"Identity Policy<br/>(AdministratorAccess / ReadOnlyAccess)"}
    D -- "No Allow / Explicit Deny" --> Z["Denied by Identity Policy"]
    D -- "Allowed" --> E["Request Permitted"]
```
What Was Built & Tested
Permissions Boundary (BoundaryCanadaAndAudit): Tested explicit denial of protected audit actions such as cloudtrail:StopLogging and non-approved operations/regions.

Organization SCP Interaction: Observed how organization-level Service Control Policies can explicitly deny actions (such as ec2:DescribeVpcs and sts:AssumeRole) regardless of IAM identity policies or permissions boundaries.

Least-Privilege Verification: Switched lab-operator from AdministratorAccess to ReadOnlyAccess and verified that write actions like iam:CreatePolicy fail with AccessDenied when not permitted by the boundary and role.

Zero-Cost & Cleanup Discipline: Removed IAM test users (lab-operator), roles (LabDevOpsAdmin, LabReadOnlyAuditor), custom boundary policy (BoundaryCanadaAndAudit), and local AWS CLI credential files (~/.aws/credentials, ~/.aws/config).

Key Findings & Takeaways
Explicit deny wins across layers: An explicit deny in an SCP or permissions boundary overrides an allow in an identity policy.

Permissions boundaries cap max privileges: Even if a role or user has broad permissions, a permissions boundary restricts what actions can take effect.

Teardown matters: Detaching/removing permissions boundaries, deleting unused IAM identities/keys, and clearing local CLI credentials keeps the lab environment clean and at $0 cost.

