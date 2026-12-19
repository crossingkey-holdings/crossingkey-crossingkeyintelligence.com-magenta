# Security Policy

## Reporting

Do not disclose suspected vulnerabilities, credentials, customer data, or sensitive operational details in public issues or pull requests. Use the private contact route published on https://crossingkeyintelligence.com to request a secure reporting channel.

Include the affected component and revision, a concise impact description, and reproduction details that do not expose third-party data. Do not probe systems without explicit authorization.

## Public repository boundary

Never commit API keys, access tokens, passwords, private keys, signing material, session cookies, production environment files, database exports, customer data, private hostnames, privileged URLs, internal rollback archives, operator runbooks, or unapproved proprietary source.

Use environment variables or the hosting provider's secret manager for runtime credentials. Example files must contain placeholders only.

## Incident response

If a credential may have been exposed, revoke or rotate it with its issuer immediately. Removing it from the latest commit does not remove it from Git history, forks, caches, or clones. Assess history cleanup separately after rotation.

## Scope

This policy applies to this repository. It does not authorize testing production services or other CrossingKey systems.
