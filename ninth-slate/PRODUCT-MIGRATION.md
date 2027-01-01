# Ninth Slate — Product Migration Policy

This public document describes the migration method without identifying unreleased private products.

## Migration sequence

1. Confirm the product's intended public name and division privately.
2. Review ownership, permissions and any client obligations.
3. Map repository dependencies before changing remotes or transferring ownership.
4. Review in-product branding, screenshots, package identifiers and legal surfaces.
5. Keep existing application functionality and release workflows intact.
6. Verify build, deployment, authorization, privacy and regression checks.
7. Publish the product identity only after its release and disclosure gates pass.

## Repository-transfer gate

Before transferring any private repository, review:
- default branch and protections
- CI workflows and environments
- secrets and deployment integrations
- application and mobile package identifiers
- webhooks and release artifacts
- external references and local Git remotes

Do not transfer active repositories blindly.

## Confidentiality

Product names, private repository mappings, unreleased features, operational data and internal commercial plans must remain in private planning material.
