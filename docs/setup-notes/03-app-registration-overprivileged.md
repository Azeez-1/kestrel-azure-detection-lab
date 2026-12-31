# Setup Note: Over-Privileged App Registration (Incident 2 replica)

## Goal
Recreate Kestrel Incident 2: an Entra ID App Registration created for a
one-off migration task, granted excessive access "to move quickly," and
never reviewed or revoked afterwards.

## Resources created
- App Registration: kestrel-migration-tool
- Application (client) ID: f6bb8225-3497-4d65-9c5c-63205e84a59b
- Client secret: migration-2026 (180-day expiry)
- Role assignment: Contributor at subscription scope, granted to the
  service principal

## The flaw
The registration holds Contributor at subscription scope. Contributor can
create, modify, or delete almost any resource in the subscription. The
task it was created for — a one-off migration — needed access to a single
resource group for a limited time, not standing subscription-wide write
access with no expiry.

## Proof of over-privilege
Subscription Access Control (IAM) > Role assignments shows
kestrel-migration-tool as a Service principal with role Contributor,
scope: subscription. See
screenshots/02-app-registration-overprivileged-before.png.

## Remediation (performed later, Group A - D1)
See docs/setup-notes/04-identity-hardening.md: the role assignment is
reduced to least privilege, scoped to a single resource group, and
Conditional Access enforcing MFA is confirmed on admin accounts.