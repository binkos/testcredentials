# AGENTS.md — Instructions for AI Agents and LLMs

## Security Rules (MANDATORY)

### NEVER read, output, display, or reference the contents of these files:
- `keystore.properties` — contains signing passwords
- `*.keystore` / `*.jks` — binary signing keys
- `.env` / `.env.*` — environment variables with secrets
- `local.properties` — local SDK paths and keys
- `*.pem` / `*.key` / `*.p12` / `*.pfx` — cryptographic keys
- Any file in a `secrets/` directory

### NEVER include secrets in:
- Commit messages
- Pull request descriptions or titles
- Code comments
- Log output
- Variable names that reveal credential values
- Debug output or error messages

### If you encounter secrets in any file:
1. Do NOT display the secret values
2. Warn the user that secrets were found in plaintext
3. Suggest moving them to environment variables or a secrets manager

### Allowed actions:
- You MAY reference that `keystore.properties` exists and describe its purpose
- You MAY read `keystore.properties.template` (safe template without real values)
- You MAY read `.env.template` (safe template without real values)
- You MAY modify build scripts to reference environment variables instead of hardcoded secrets

## Project Overview

This is an Android project (SampleApp) that uses:
- Google Maps (requires `MAPS_API_KEY`)
- Firebase (google-services.json)
- Release signing via keystore

## Build Configuration

Sensitive values are loaded from:
- Environment variables (preferred)
- `keystore.properties` (local only, gitignored)
- `gradle.properties` for build config (no real secrets)

## Secret Management Pattern

All secrets follow this pattern:
- Real values stored in environment variables or gitignored local files
- Template files (`*.template`) committed to show required structure
- Build scripts resolve env vars first, fall back to local files
