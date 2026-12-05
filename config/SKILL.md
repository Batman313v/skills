---
name: config
description: "Configuration management for applications, tools, and environments. Use when setting up or modifying configs."
---

# Configuration

## Structure
- Group related settings together
- Use consistent naming conventions (UPPER_SNAKE_CASE for env vars)
- Separate environments (dev, test, prod)
- Keep secrets out of version control

## Files and sources
- `.env` files for local development; `.env.example` as the committed template — never commit a real `.env`
- Precedence: command line > env vars > config files; support both and document which wins
- Formats by audience: JSON for APIs, YAML for manifests, TOML for build tools (Cargo), INI for legacy
- Validate all config at startup and fail fast on missing required values

## Patterns
- Twelve-factor app config (env vars)
- Configuration as code
- Schema validation for config files
- Feature flags for gradual rollout
- Hot reload for config changes

## Secrets
- Environment variables or a secret manager (Doppler, HashiCorp Vault, cloud provider secret stores) for real secrets
- Kubernetes: secrets as objects, never in manifests or ConfigMaps
- Never commit secrets; rotate credentials regularly; audit who has access to what
