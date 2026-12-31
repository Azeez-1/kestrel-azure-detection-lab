# Setup Note: Exposed PAT to Key Vault + Managed Identity (Incident 3 / D4)

## Goal
Recreate Kestrel Incident 3 — a developer's Personal Access Token exposed
via a phished laptop, which produced no detectable alert — then remediate
it the way D4 requires: no plaintext token in any repository, Key Vault
access via Managed Identity, with an access log entry showing retrieval.

## The flaw (before)
A fake PAT was stored in a local .env file, correctly listed in
.gitignore so it was never pushed to GitHub. The .gitignore rule only
stops Git from committing the file — it does nothing to protect the
plaintext value if the machine itself is compromised, which is exactly
how Incident 3 happened: the attacker read the token directly from disk
after phishing the laptop, not from a Git repository.
See screenshots/03-plaintext-token-before.png.

## Remediation (after)
- Secret moved into Key Vault: kv-kestrel-secure (RBAC permission model),
  secret name azure-devops-pat
- App Service kestrel-quotes-app given a System-assigned Managed Identity
- Managed Identity granted the Key Vault Secrets User role, scoped to
  the vault only
- App Service references the secret via a Key Vault reference
  (@Microsoft.KeyVault(SecretUri=...)) in its environment variables,
  rather than holding the value itself
- Key Vault diagnostic logging (Audit Logs) enabled, streaming to
  law-kestrel-sentinel

## Verification
- Environment variable AZURE_DEVOPS_PAT resolves successfully with no
  error, proving the Managed Identity can read the secret without any
  stored credential. See
  screenshots/04-keyvault-managed-identity-after.png.
- A KQL query against AzureDiagnostics confirms a logged SecretGet
  event, ResultType: Success, attributed to the App Service's identity
  (identity_claim_appid_g), not a human account. See
  screenshots/05-keyvault-access-log-after.png.

## Why this closes the gap in Incident 3
The original incident produced no alert because nothing was monitoring
credential use. Here, every retrieval of the secret is logged and
attributable to a specific identity, so the same attack pattern today
would leave direct evidence in Sentinel.