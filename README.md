# oracle-auto-apply

A minimal GitHub Actions repository that automatically triggers an Oracle Cloud Infrastructure (OCI) Resource Manager Stack apply job every 15 minutes (`*/15 * * * *`), with support for manual runs via `workflow_dispatch`.

## Required GitHub Repository Secrets

Add the following 6 secrets manually under **Settings → Secrets and variables → Actions**:

- [ ] `OCI_USER`
- [ ] `OCI_FINGERPRINT`
- [ ] `OCI_TENANCY`
- [ ] `OCI_REGION`
- [ ] `OCI_KEY_CONTENT`
- [ ] `STACK_OCID`

## Important Reminder

> Once your Oracle Cloud VM has been successfully provisioned, **disable or delete this workflow (or delete the repository)** so it stops running scheduled apply jobs every 15 minutes.
