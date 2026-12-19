# Security Policy

## Reporting a vulnerability

Do not publish credentials, exploit details, customer data, or sensitive operational information in a public issue. Use the private contact route published on the official CrossingKey website to request a secure reporting channel.

Include the affected component, revision, impact, and a minimal reproduction that does not expose third-party data. Do not test against systems you do not own or have explicit permission to assess.

## Public repository boundary

Never commit:
- API keys, access tokens, passwords, private keys, signing material, session cookies, or recovery codes.
- Production environment files, secret values, database exports, customer records, or personal data.
- Private hostnames, privileged access URLs, internal rollback archives, or operator runbooks.
- Proprietary source, unreleased assets, or third-party material without permission.

Use environment variables or the hosting provider's secret manager. Keep example files limited to placeholder names and non-sensitive values.

## Incident response

If a credential may have been exposed, revoke or rotate it with its issuer immediately. Removing a value from the latest commit does not remove it from Git history, forks, caches, or clones. Review history cleanup separately after rotation.

## Scope

This policy covers this public repository. It does not grant permission to probe production services or other CrossingKey systems.
