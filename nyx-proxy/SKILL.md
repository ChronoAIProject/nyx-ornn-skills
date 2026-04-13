---
name: nyx-proxy
description: "General-purpose NyxID proxy skill. Discover services, make authenticated API requests, and manage credentials through the nyxid CLI."
version: 1.0.0
metadata:
  category: plain
  tag:
    - nyxid
    - proxy
    - credentials
    - api
  requires:
    bins: ["nyxid"]
---

# nyx-proxy

General-purpose NyxID proxy skill. Discover any service the user has connected to their NyxID account, make authenticated API requests, and manage credential lifecycle — all through `nyxid proxy request`.

## 1. Prerequisites

Verify the CLI is installed and authenticated:

```bash
# Must be v0.2.0 or later
nyxid --version

# Must show a logged-in identity
nyxid whoami
```

If the version is below 0.2.0, upgrade first:

```bash
nyxid update
```

## 2. Service Discovery

Find out what the user has connected and what is available to connect:

```bash
# List the user's connected services
nyxid service list

# Same thing, machine-readable
nyxid service list --output json

# Browse all available service templates in the catalog
nyxid catalog list --all

# Show details for a specific service template
nyxid catalog show <slug>

# List all proxyable services with their base URLs
nyxid proxy discover
```

## 3. Making Requests

All requests go through `nyxid proxy request`. NyxID injects credentials automatically.

```bash
# GET (default method)
nyxid proxy request <slug> <path>

# POST with a JSON body
nyxid proxy request <slug> <path> -m POST -d '{"key":"value"}'

# PUT with a JSON body
nyxid proxy request <slug> <path> -m PUT -d '{"updated":"data"}'

# DELETE
nyxid proxy request <slug> <path> -m DELETE

# Streaming (SSE, large file downloads)
nyxid proxy request <slug> <path> --stream
```

Replace `<slug>` with the service slug from `nyxid service list` and `<path>` with the API endpoint path relative to the service's base URL.

## 4. Auth Models

NyxID supports two authentication models. Choosing the right one depends on whether the downstream API expects a bot/service identity or a user identity.

### 4a. API Key / Token Exchange (bot or service identity)

Use this when the downstream service authenticates via app credentials (app_id + app_secret, API key, etc.). NyxID handles token exchange transparently.

```bash
nyxid service add api-lark-bot
# CLI v0.2.0+ prompts for JSON credentials:
# {"app_id": "cli_xxx", "app_secret": "xxx"}
```

NyxID caches the exchanged token (e.g. Lark's `tenant_access_token`, valid ~2 hours) and refreshes it automatically on subsequent requests.

**Common pitfall:** CLI versions before 0.2.0 only prompt for a single string instead of a JSON object. The error message is `"credential must be a JSON object"`. Fix: run `nyxid update`.

### 4b. OAuth (user identity)

Use this when the downstream API requires user consent (accessing personal calendars, sending messages as a user, etc.).

```bash
nyxid service add api-lark --oauth --scope "calendar:calendar:read,im:message"
# Opens browser for user consent
```

Key details:

- **`--scope` is critical.** Omitting it yields only default permissions. Most APIs will return 403.
- **Max 32 scopes per request.** Exceeding this limit returns a `validation_error` from the server.
- **Bot scopes differ from user scopes.** For example, `contact:contact.base:readonly` is bot-level while `contact:user.base:readonly` is user-level. Check the service's API docs for the correct scope names.

## 5. Error Handling Decision Tree

When a downstream API returns an error, walk through this tree:

```
Error from downstream API
|
+-- Scope insufficient (e.g. Lark error 99991672 / 99991679)
|   +-- Bot side: extract error.helps[].url -> open in browser -> scopes take effect immediately
|   +-- User side: add scope in app console, then re-OAuth:
|       1. nyxid external-key list -> find old OAuth credentials
|       2. nyxid external-key delete <id> for ALL old tokens (they share a refresh token)
|       3. nyxid service add <slug> --oauth --scope "new,scopes,here"
|
+-- HTTP 401 / Token expired
|   +-- OAuth: nyxid external-key list -> check expires_at -> re-add with --oauth
|   +-- API Key: nyxid service rotate-credential <service-id>
|
+-- HTTP 404 / Path not found
|   +-- Check path prefix (some services need /open-apis/, some don't -- depends on base URL)
|
+-- "credential must be a JSON object"
|   +-- CLI too old -> nyxid update
|
+-- Stale refresh token (new OAuth silently reuses old scopes)
    +-- Root cause: old OAuth tokens share a single refresh token. A new OAuth flow
    |   gets the same old token back with the original scopes.
    +-- Fix: nyxid external-key delete ALL old tokens for this provider, then re-add service
```

## 6. Credential Lifecycle

Inspect, rotate, and clean up credentials:

```bash
# List all stored credentials
nyxid external-key list

# JSON output with status, expires_at, and provider info
nyxid external-key list --output json

# Remove a stale or revoked credential
nyxid external-key delete <id>

# Rotate a service's secret (API Key model)
nyxid service rotate-credential <id>

# Remove a service entirely
nyxid service delete <id>
```

## 7. Reference

See `references/playbook.md` for the full CLI command reference, including all flags, output formats, and advanced usage patterns.
