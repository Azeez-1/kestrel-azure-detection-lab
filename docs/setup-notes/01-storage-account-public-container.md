# Setup Note: Exposed Storage Account (Incident 1 replica)

## Goal
Recreate Kestrel Incident 1: a publicly readable Storage Account container
holding policy quote documents, discovered by an external researcher rather
than by Kestrel itself.

## Resources created
- Resource group: rg-kestrel-core (UK South)
- Storage account: kestrelpolicydocs
- Container: policy-quotes (anonymous read access: Blob)
- Fake blob: quote-0001.txt (synthetic data only, no real customer data)

## Policy obstacle and fix
The subscription has Microsoft Defender for Cloud's ASC Default initiative
assigned at subscription scope, which denies any storage account with
public network access enabled. A policy exemption (ex-kestrel-core-lab,
category: Waiver, 3-month expiry) was created scoped to rg-kestrel-core
only, so the deliberate misconfiguration could be deployed without
weakening the policy anywhere else in the subscription.

## Proof of exposure
A private (unauthenticated) browser session successfully read the blob
URL directly, confirming anonymous access. See
screenshots/01-storage-public-blob-before.png.

## Remediation (performed later, Group A)
See docs/setup-notes/02-storage-account-hardening.md for the fix:
disabling public access, enabling diagnostic logging, and the Azure
Policy guardrail (D5).