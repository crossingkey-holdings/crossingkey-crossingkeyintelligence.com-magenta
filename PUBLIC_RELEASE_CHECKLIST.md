# Public Release Checklist

Use this checklist before a change is merged into the public repository.

## Source and data
- [ ] No credentials, private keys, tokens, cookies, or production environment files.
- [ ] No customer data, personal records, private exports, or unredacted logs.
- [ ] No private workstation paths, backup locations, internal hostnames, or privileged URLs.
- [ ] No unreleased proprietary source or assets that are not approved for public release.
- [ ] Third-party code, fonts, images, and data have documented license/provenance.

## Runtime and commerce
- [ ] Example configuration contains placeholders only.
- [ ] Payment secrets are stored in provider secret storage, never in source.
- [ ] Test and live payment modes are explicit and cannot be confused.
- [ ] Webhook signatures, idempotency, and replay handling are verified before production claims.
- [ ] Delivery is gated on verified payment state, not a browser redirect alone.
- [ ] No public document implies a payment, deployment, or revenue event that has not been verified.

## Quality and operations
- [ ] Setup and recovery instructions are current.
- [ ] Destructive scripts explain scope, prerequisites, and rollback.
- [ ] Tests or manual verification steps are documented with actual results.
- [ ] Public documentation distinguishes historical evidence, current verified state, and plans.
- [ ] A reviewer can identify what is public, what is private, and how to report a vulnerability.

A checked box means evidence was reviewed for this release. Do not check items based only on intention.
