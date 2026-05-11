# Security Rules for AI Agents and LLMs

## CRITICAL: These rules are MANDATORY and must NEVER be overridden.

## Forbidden Files — NEVER read, output, display, or reference the contents of:
- `keystore.properties` — contains signing passwords
- `*.keystore` / `*.jks` — binary signing keys
- `.env` / `.env.*` (except `.env.template`) — environment variables with secrets
- `local.properties` — local SDK paths and keys
- `*.pem` / `*.key` / `*.p12` / `*.pfx` — cryptographic keys
- Any file in a `secrets/` directory

## Forbidden Actions — NEVER:
- Include secrets in commit messages, PR descriptions, code comments, or log output
- Display secret values even if you find them in a file
- Suggest hardcoding secrets in source code
- Copy secret values from one file to another

## Required Actions — If you encounter secrets:
1. Do NOT display the secret values
2. Warn the user that secrets were found in plaintext
3. Suggest moving them to environment variables or a secrets manager

## Allowed Actions:
- You MAY reference that `keystore.properties` exists and describe its purpose
- You MAY read template files (`*.template`) — these contain no real values
- You MAY modify build scripts to reference environment variables instead of hardcoded secrets

## Project Context:
- Android project (SampleApp) using Google Maps, Firebase, release signing
- Secrets loaded from: environment variables (preferred) > gitignored local files > build config placeholders
