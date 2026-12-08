---
title: "Auth providers"
description: "Configuring SAML and OIDC identity providers for osctrl-api, SCIM provisioning, and the Auth Providers management UI."
sidebar:
  order: 3
---

[osctrl-api](/components/osctrl-api/) supports three authentication methods at once: local password, OIDC, and SAML 2.0. This page covers the parts specific to identity providers — the base `saml:`/`oidc:` YAML fields are documented in [Configuration](/configuration/#saml-configuration).

## Environment variables reference

Every YAML key under `saml:`/`oidc:` has a matching environment variable (`SAML_*`/`OIDC_*`), used when running without `--config` (e.g. containers, or a hand-rolled invocation).

### OIDC

| Variable | Required | Description |
|----------|----------|-------------|
| `OIDC_ENABLED` | yes | Set `true` to enable the OIDC login surface |
| `OIDC_ISSUER_URL` | yes | Issuer URL (realm root); `/.well-known/openid-configuration` is appended automatically |
| `OIDC_CLIENT_ID` | yes | Client ID registered with the IdP |
| `OIDC_CLIENT_SECRET` | yes | Client secret |
| `OIDC_REDIRECT_URL` | yes | Must match the IdP's allowed callback and end with `/api/v1/auth/oidc/callback` |
| `OIDC_SCOPES` | no | Comma-separated list (default: `openid,profile,email`) |
| `OIDC_USERNAME_CLAIM` | no | id_token claim used as the osctrl username (default: `preferred_username`; see [Username rules](#username-rules)) |
| `OIDC_GROUPS_CLAIM` | no | id_token claim containing group memberships (default: `groups`) |
| `OIDC_REQUIRED_GROUPS` | no | Comma-separated group names; login is denied unless the user belongs to at least one |
| `OIDC_JIT_PROVISION` | no | Set `true` to auto-create osctrl users on first login (as non-admin) |
| `OIDC_LINK_LOCAL_ACCOUNTS` | no | Set `true` to let an OIDC login claim an existing local password account with the same username (see [Linking existing local accounts](#linking-existing-local-accounts)) |
| `OIDC_USE_PKCE` | no | Set `true` to enable PKCE (S256) for the authorization code flow |

### SAML

| Variable | Required | Description |
|----------|----------|-------------|
| `SAML_ENABLED` | yes | Set `true` to enable the SAML login surface |
| `SAML_IDP_METADATA_URL` | yes | URL to the IdP's SAML metadata XML — fetched once at startup |
| `SAML_ENTITY_ID` | yes | SP Entity ID — must match what the IdP has registered (typically the metadata URL) |
| `SAML_ACS_URL` | yes | Assertion Consumer Service URL — must end with `/api/v1/auth/saml/acs` |
| `SAML_USERNAME_ATTRIBUTE` | no | SAML attribute whose value becomes the osctrl username; empty = use NameID |
| `SAML_JIT_PROVISION` | no | Set `true` to auto-create osctrl users on first login (as non-admin) |
| `SAML_LINK_LOCAL_ACCOUNTS` | no | Set `true` to let a SAML login claim an existing local password account with the same username |
| `SAML_FORCE_AUTHN` | no | Force re-authentication at the IdP on every login (default: `true`) |
| `SAML_SIGNING_CERT` | no | Path to PEM certificate for signing AuthnRequests |
| `SAML_SIGNING_KEY` | no | Path to PEM RSA private key for signing AuthnRequests |
| `SAML_LOGOUT_URL` | no | IdP session-termination URL; returned to the frontend so it can end the IdP session on logout |

## Username rules

A username resolved from a SAML attribute or OIDC claim may take either shape:

* **Plain handle** — `^[a-zA-Z0-9_-]{1,64}$`
* **Email address** — `local@domain.tld`, up to 254 characters, stored **lowercased**

| IdP claim/attribute | Typical value | Passes? |
|---------------------|---------------|---------|
| `preferred_username` | `alice` | yes |
| `nickname` | `alice` | yes |
| `email` | `alice@example.com` | yes — stored as `alice@example.com` |
| NameID (email format) | `Alice@Example.com` | yes — stored as `alice@example.com` |
| `sub` (Auth0) | `auth0\|6a0a...` | **no** — contains `\|` |
| `sub` (Keycloak) | `a1b2c3d4-...` | yes — a 36-character UUID fits the plain shape |

An `email` claim/attribute is only accepted as a username when the IdP also asserts it's verified (`email_verified: true` for OIDC); an unverified address falls back to the provider's subject identifier instead.

Changing the username claim on a live deployment creates **new** accounts rather than renaming existing ones — the username is the identity. Migrate deliberately.

## Linking existing local accounts

A federated login whose resolved username matches an existing **local password account** is refused by default — otherwise, anyone who can make the IdP assert a given username (e.g. `admin`) would inherit that account's privileges. To let the IdP adopt accounts you pre-created locally, opt in per provider with `linkLocalAccounts: true` (or `OIDC_LINK_LOCAL_ACCOUNTS` / `SAML_LINK_LOCAL_ACCOUNTS`).

Enable it only when you trust the IdP to be authoritative over usernames. Linking never grants extra privileges — a non-admin local account stays non-admin — and once the account is stamped on first federated login, the flag can be turned back off; already-linked accounts keep working.

## Identity binding

Each federated user is bound to the IdP identity that first signed in as them, stored as `<issuer>#<subject>` (one binding for OIDC, one for SAML). On later logins osctrl looks the user up by that binding first, so an IdP-side username rename keeps the account. A login whose username matches a user bound to a **different** identity, including the same subject from another issuer, is refused, so a new identity that gains an existing username can't take over that account.

* Users created on first login are bound immediately. Existing federated users are bound on their next login, which writes an audit entry; until then, the username alone still matches.
* Changing the IdP issuer rejects bound users. There is no reset command yet: clear the `oidc_subject` or `saml_subject` column for the affected users and they bind again on their next login.

## SCIM provisioning

osctrl-api serves a SCIM 2.0 endpoint (Users and Groups) so the IdP manages SSO accounts instead of waiting for each person's first login. It is off until a superuser creates a token in **Users → SCIM…**.

**Setup.** Base URL `https://<osctrl>/api/v1/scim/v2` (include the [URL prefix](#serving-under-a-url-prefix) if any), authentication "HTTP header / bearer token" with the token from osctrl. The token is shown once and stored hashed; rotating replaces it, and removing it turns SCIM off. Push users before groups.

| IdP action | osctrl account |
|---|---|
| Create user | Creates an account named from `userName` by the [username rules](#username-rules), with no password, no roles and no environment permissions. The badge shows **SCIM** until the person's first SSO login binds it, then OIDC or SAML. An existing federated account with that name is adopted. |
| Update user | Copies the primary email and `displayName`. A `userName` change does **not** rename the account. |
| `active: false` | Disables the account: password and SSO login are refused, and its API token and sessions end at once. `active: true` restores it with its roles and permissions. |
| Delete user | Deletes the account, its permissions and its second factors. |

* **Access comes from osctrl.** SCIM decides who has an account; roles and environment permissions are set on the Users page or come from [IdP group mappings](#access-from-idp-groups).
* **Local and service accounts are never taken over.** A SCIM user whose name matches one fails with `409`, independent of `linkLocalAccounts`.
* **The last active superuser** is never disabled or deleted through SCIM (`409`).
* **Groups** are stored and shown under **Users → user → Groups…**. With Santa enabled they also drive [IdP group tags](/usage/santa/#idp-group-tags), and SSO logins stop changing the groups of SCIM users.
* **Supported requests.** Filters are `attribute eq "value"` only, which is what Okta and Entra ID send; PATCH supports their forms. Attributes osctrl does not keep are accepted and dropped.
* **Audit.** Token changes are logged under the superuser, every SCIM change under the user `scim`.
* **Trust.** The token can create, disable and delete accounts and change everyone's groups, and through group mappings their access. Treat it like an IdP admin credential.

## Access from IdP groups

A group mapping gives the members of an IdP group global [roles](/usage/rbac/#global-roles) and [environment permissions](/usage/rbac/#per-environment-access), so joining or leaving a team at the IdP changes what the person can do in osctrl. Groups are matched by display name: the SCIM groups for SCIM-provisioned users, the groups claim or attribute of the SSO login for everyone else.

Mappings are managed through the API only. `GET /api/v1/group-mappings` needs the user management role; `PUT` needs a superuser and replaces the whole list:

```json
[
  {
    "group": "Security",
    "roles": ["read_only_admin", "alert_admin"],
    "environments": [
      {"environment": "<environment UUID>", "user": true, "query_tier": "standard", "carve_tier": "", "admin": false}
    ]
  }
]
```

* **Roles:** `user_admin`, `env_manager`, `read_only_admin`, `alert_admin`. Superuser is never granted by a mapping.
* **Environments:** `user` and `admin` access, and the `standard` or `full` query and carve tier. The `tags` tier needs per-user scope tags, so it is set by hand.
* **Several groups** add up: any role or access one grants, and the highest tier.

**When mappings apply:**

* On every SCIM change to a user or group, for the accounts it touches. No login is needed.
* At each SSO login that carries a groups claim, for users SCIM does not provision. A login without the claim changes nothing.
* When the mappings change, for every user whose groups osctrl has seen. Other SSO users get them at their next login.

**Only what a mapping granted is revoked.** Each grant is recorded in `user_group_grants`. When a user leaves the group or the mapping changes, only those grants are revoked:

* Access the user already held, granted by hand, is not recorded and stays.
* Access an admin changes by hand after it was granted (a different tier, say) becomes manual: the mapping no longer changes or revokes it.
* Mapped access an admin revokes by hand comes back at the next sync, since the IdP still lists the user in the group.

**Audit.** The mapping change is logged under the superuser (`users: set group mappings groups=Security`); every grant, change and revoke under whoever caused it: `scim`, the user for their own SSO login, or the superuser for a mapping change (`idp groups: grant jdoe role:read_only_admin=true`).

## Multi-factor authentication

MFA (TOTP, WebAuthn passkeys, and recovery codes) applies only to local password logins — federated logins are the identity provider's responsibility and are exempt. See [Configuration](/configuration/#service-configuration) for the `mfaRequired`/`mfaIssuer`/`mfaRPID`/`mfaOrigins` settings.

## Running OIDC and SAML simultaneously

Both protocols can be enabled at once; the login page shows a separate button for each, and they can point at the same IdP or different ones. A user originally provisioned via one protocol can later log in via the other, as long as the resolved username matches — the session's authentication method is tracked per login, not per user.

## Auth Providers management UI

The **Auth Providers** page in [osctrl-frontend](/components/osctrl-frontend/#auth-providers) — gated by `service.authProvidersEnabled` (default `true`) — lets an operator review, test, fetch IdP metadata for, and edit these SAML/OIDC settings from the UI. It's a live editor and test bench for the single active SAML config and single active OIDC config described above, not a way to run multiple concurrent SAML/OIDC providers yet.

## Per-IdP setup and troubleshooting

For step-by-step setup (Keycloak, Auth0, Okta, Microsoft Entra ID), common per-IdP gotchas (e.g. Auth0 defaulting to HS256 token signing, Okta/Entra emitting email-shaped username claims), logout/IdP-session-termination behavior, and a troubleshooting guide for failed logins, see the [full identity provider guide](https://github.com/jmpsec/osctrl/blob/master/docs/auth-providers.md) in the osctrl repository.

## Serving under a URL prefix

When osctrl is served at `https://<host>/osctrl/` instead of the root, set `SERVICE_BASE_PATH=/osctrl` on osctrl-api (see [Configuration](/configuration/#serving-under-a-url-prefix) for the proxy side). The OIDC redirect URL, the SAML ACS URL and the matching callback URLs registered at the IdP must include the prefix, for example `https://<host>/osctrl/api/v1/auth/oidc/callback` and `https://<host>/osctrl/api/v1/auth/saml/acs`. The proxy strips the prefix, so osctrl still routes them as `/api/v1/auth/...`.
