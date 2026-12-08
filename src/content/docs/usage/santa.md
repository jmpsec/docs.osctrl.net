---
title: "Santa sync server"
description: "Using osctrl as the sync server for Santa on macOS: rules, client modes, events, approval requests, approvers, voting, risk checks, reports and rollout."
sidebar:
  order: 5
---

osctrl can act as the sync server for [Santa](https://github.com/northpolesec/santa), the macOS binary-authorization agent, so it can push allow/block rules and collect execution events without a separate sync server. It reuses osctrl's environments and osquery enrollment: a Mac syncs as the osquery node it already is.

Off by default. Enable it with `santaEnabled: true` (flag `--santa-enabled`, env `SERVICE_SANTA_ENABLED`) on **both** osctrl-tls and osctrl-api, then restart them. When off, no Santa tables are created, no routes are registered and `/api/v1/features` reports `santa: false`.

## How it works

* **osctrl-tls** serves the stable Santa sync protocol (v1, `santa.sync.v1`) at `POST /{env}/santa/sync/{stage}/{machineid}`, with `stage` one of `preflight`, `eventupload`, `ruledownload` and `postflight`. `{env}` is the environment UUID and `{machineid}` the node UUID. Requests may be JSON or protobuf, optionally gzip or zlib compressed; responses use the request's encoding.
* **osctrl-api** manages it under `/api/v1/santa/{env}/` (`config`, `token`, `rules`, `modes`, `machines`, `events`, `binaries`, `reports`, `requests`, `votes`, `file-access-events`, `access`). Management routes need env admin and write an audit line (`santa: <action>`); the request routes also accept [approvers](#approvers). The environment's **Santa** page in the frontend has Rules, Events, Machines, Requests, Reports, File access, Changes and Settings tabs. The open tab and binary details are in the page URL (`/_app/env/{env}/santa?tab=requests&binary={sha256}`), so a view can be shared.
* **Rules** are scoped to the environment, a tag, or a node; for each rule type and identifier the most specific scope wins (node over tag over environment). Rule types are BINARY, CERTIFICATE, TEAMID, SIGNINGID and CDHASH; policies are ALLOWLIST, ALLOWLIST_COMPILER, BLOCKLIST, SILENT_BLOCKLIST and CEL. A duplicate rule returns 409. Rules can be edited in place (`PUT rules/{id}`), with the same validation as create; the audit line records the rule before and after.
* **Rule sync** uses a digest. At preflight osctrl computes a SHA-256 of the machine's effective rules; if it differs from the last applied one, the client gets `CLEAN_RULES` and downloads the full set (500 rules per page), otherwise `NORMAL`. If rules change mid-sync, `ruledownload` returns 409 and the client picks the change up on its next sync, so it never applies a mixed rule set.
* **Events** uploaded by clients are kept for 30 days by default. The osctrl-api setting `santa_event_retention_days` changes the window (0 keeps them forever, at most 36500); it also covers file access events and pending requests. osctrl-api prunes at startup and then daily. `GET events` takes optional `machine_id`, `decision` (a name or a prefix, so `BLOCK` matches every block) and `sha256` filters. `GET machines/{machineid}/rules` returns the rules and client mode one node gets after scope resolution.

## Client mode

The environment sets the default mode, MONITOR or LOCKDOWN. A tag or a single node can be given a different one under **Settings > Mode overrides** (`PUT /api/v1/santa/{env}/modes` with `scope`, `scope_value` and `client_mode`). A node override wins over a tag override, which wins over the environment; if a node's tags disagree, LOCKDOWN wins. A change applies at the client's next sync. The **Machines** tab shows the mode each machine got at its last preflight and where it came from (`env`, `tag` or `node`). The page of a macOS node shows its own override under **Santa mode**, for env admins, with the same actions as **Settings**.

**Temporary MONITOR mode.** A machine can leave LOCKDOWN for 1 to 24 hours and go back on its own. An env admin grants it as a node override with `hours`, or a user asks for it from the request page and it goes through the approval queue. Expiry is server-side: osctrl-api removes expired overrides every minute and audits each one. The machine switches at its next preflight and switches back at its first preflight after the expiry.

* **Longest temporary MONITOR** (`max_monitor_hours`, 0 is 24) lowers the maximum for the environment; grants, requests and extensions above it get 400.
* **End now** (`DELETE modes/{id}`) removes the override and emails the requester, if any (see [Approval requests](#approval-requests)). **Extend** (`POST modes/{id}/extend` with `hours`) adds hours to the expiry, which can then be at most the maximum from now. Both are under **Settings > Mode overrides** and audited (`end temporary MONITOR`, `extend temporary MONITOR`).

**Sync interval.** Rule and setting changes reach a machine at its next full sync. **Settings > Sync interval** (`full_sync_interval_seconds`) is `0` (Santa's own 600 seconds) or 60 to 86400 seconds. Each full sync is three or four requests per machine, so 1,000 Macs at 60 seconds is 50 to 67 requests a second. There is no push: Santa's push and NATS are tied to North Pole Security, so a shorter interval is the only lever.

## Settings

All of these live in the Santa **Settings** tab (and the config API) and are sent at every preflight.

* **Removable media** (`removable_media_policy`): `ALLOW` (default), `BLOCK`, or `REMOUNT` with options (`rdonly`, `noexec`, `nosuid`, `nodev`, `nobrowse`, `noowners`, `async`, `-j`). An optional **Encrypted removable media** policy takes the same values. Older clients get the deprecated `block_usb_mount`/`remount_usb_mode`, derived from the main policy; configs with `block_usb_mount: true` are migrated to `BLOCK`.
* **Bundles** (`enable_bundles`): when Santa blocks a binary inside an app bundle, osctrl asks for every binary of the bundle once, and they appear in **Events** as `BUNDLE_BINARY` events.
* **Upload all execution events** (`enable_all_event_upload`) and **Skip would-be blocks** (`disable_unknown_event_upload`) widen or narrow what clients upload.
* **Allowed and blocked path regexes** (`allowed_path_regex`, `blocked_path_regex`): decide executions that match no rule, by path. Blocked is checked first. Use the subset of ICU that Go's RE2 accepts (no lookaround or backreferences), at most 1024 characters. A writable path in the allowed regex lets anyone run anything from it.
* **Block dialog URL and button label** (`event_detail_url`, `event_detail_text`): an `https` URL, with Santa placeholders such as `%file_sha%` and `%machine_id%`. It overrides the approval request link.
* **File access rules override** (`override_file_access_action`): unset (default, nothing sent), `NONE`, `AUDIT_ONLY` or `DISABLE`. Choosing unset again does not undo an override a client already received; choose `NONE`.

## Events in log sinks and alert rules

After an upload is stored, osctrl-tls forwards its execution and file access events to the [log sinks](/components/osctrl-frontend/#log-sinks) and [alert rules](/components/osctrl-frontend/#alerts), with no Santa-specific setting:

* **Log sinks** get each upload as one JSON array under the category `santa`. A sink with no category filter receives it; a filtered sink needs `santa` in its categories. File access events go the same way under the category `santa.file_access`. The DB sink ignores both, since the events are already stored. A failing sink is logged and does not fail the upload.
* **Alert rules** with the source `santa_event` match on `decision`, `file_sha256`, `file_path`, `file_name`, `executing_user`, `team_id`, `signing_id`, `cd_hash`, `bundle_id`, `bundle_name`, `bundle_version`, `bundle_path`, `bundle_hash`, or the leaf certificate (`cert_sha256`, `cert_cn`, `cert_org`, `cert_ou`). For example, field `decision` with pattern `BLOCK` alerts on every blocked execution. A rule alerts once per node and file hash within its cooldown.
* **Alert rules** with the source `santa_file_access` match file access events on `decision`, `target` (the accessed path), `rule_name`, `rule_version`, `process_path`, `process_sha256`, `process_signing_id`, `process_team_id` or `process_cd_hash`. For example, field `target` with pattern `/.ssh/` alerts on access to SSH keys. A rule alerts once per node and path within its cooldown. Execution rules never see file access events, and the other way round.
* Both sources need the same permission as log-content rules (superuser or full query tier), and osctrl-tls needs `alertsEnabled`.
* The osquery log endpoint accepts only `result` and `status` logs, so an osquery node cannot forge Santa events (or query and carve logs) into the sinks.

## Binary details and retrieval

The file name in **Events**, **Reports** or the approval queue opens a detail view for that hash (`GET binaries/{sha256}`): name, path, team ID, signing ID, CDHash, bundle and signing chain from its newest kept event; first and last seen; event, block and machine counts; the 100 machines that reported it most recently (`machine_list`, with hostname, first and last seen and event count); and every rule in the environment that names the file, its team ID, signing ID, CDHash or leaf certificate. 404 means osctrl never received an event for the hash in the environment. Everything there is written by Santa clients, so it is context for a decision, not proof of who signed the file.

**History beyond retention.** Each event upload also updates `santa_binary_machines`, one row per environment, file and machine, which is never pruned. First and last seen, the machine count and the machine list survive event pruning; after it, the identity fields and the event and block counts are empty. The times are when osctrl received the events, so a client cannot backdate them. `BUNDLE_BINARY` listings are left out.

**Retrieve file** on an event (`POST events/{id}/carve`), on a request in the approval queue (from the event it was made from) or in binary details (from the machine that last ran it) starts an osquery carve of the event's path on that machine. **Retrieve again** starts a new carve; the newest is kept on the event. Carve access, sensitive paths, node scope and carve auditing apply as for any carve, and the event row links to the carve. Approvers who are not env admins get no carve button. The machine must be an osquery node of the same environment (409 otherwise).

## Reports

The **Reports** tab (`GET reports?days=N`, 1 to 30, default 14) answers when machines can move to LOCKDOWN:

* **Ready for lockdown:** every MONITOR machine with its count of `ALLOW_UNKNOWN` executions, the ones LOCKDOWN would have blocked. A machine with none and a sync in the window is ready.
* **Top blocked:** binaries and team IDs ranked by `BLOCK_*` events, with machine counts.
* **Rule coverage gaps:** the most executed binaries no rule decided, the first candidates for a rule. A binary that an environment-wide rule now names by hash, team ID, signing ID or CDHash is left out; certificate, tag and node rules are not checked.
* **Over time** (`trend`): per UTC day, the blocked executions, the would-be blocks and the machines that had any.

**Export CSV** downloads `GET reports?days=N&format=csv`, one table whose `list` column names the section of each row (`lockdown_ready`, `coverage_gaps`, `top_blocked`, `top_blocked_teams`, `trend`). **Export JSON** saves the report as shown.

**Apply LOCKDOWN** gives the selected ready machines (or **Select all ready**) a permanent LOCKDOWN node override through `PUT modes`, replacing any temporary MONITOR override. It needs env admin, is audited per machine like any override, and failures are listed per machine without stopping the others.

## Bulk import and export

Rule sets can be moved between environments or kept in git. **Export JSON** and **Export CSV** on the Rules tab write the portable fields, sorted so the file diffs cleanly (`GET rules?format=csv` for CSV). **Import** (`POST rules/import`, at most 4 MiB) takes a JSON list or CSV (`Content-Type: text/csv`, columns matched by header name, `identifier`, `rule_type` and `policy` required) and classifies each rule as new, duplicate (skipped), conflict (same type, identifier and scope with a different policy, message, URL or CEL) or invalid. With `?dry_run=true` only the report is returned. Otherwise new rules are stored in one transaction, but only if nothing conflicts or is invalid; existing rules are never changed. With `?skip_conflicts=true` the clean rules are stored and the conflicts listed and left out; invalid rules still block. The UI always runs the dry run first and offers to skip conflicts when they are the only issue. From the CLI, see [`osctrl-cli santa`](/usage/osctrl-cli/santa/).

## Approval requests

A user whose software was blocked can ask for it to be allowed from the Santa block dialog. Off by default.

**Turn it on** by setting **Approval request URL** to the osctrl UI address, for example `https://osctrl.example.com` (`approval_url`). The block dialog then shows a **Request approval** button that opens `https://osctrl.example.com/santa/request/ENVIRONMENT-UUID?sha256=%file_sha%&machine_id=%machine_id%`. Emptying the setting removes the link and turns the request routes off.

**The request.** The page asks the user to sign in and for a justification. A request is stored only when osctrl holds a `BLOCK` event for that file on that machine; until Santa uploads it the answer is 404. A pending request for the same file and machine is reused, one account can hold 20 pending requests per environment, and pending requests expire with the event retention window (30 days by default). Any signed-in account can request, with no environment permission: a requester is usually an account with no permissions created at first SSO login by JIT provisioning. Requesters see only their own requests.

:::caution
osctrl does not check that the person signing in is the user of the Mac in the link. Anyone with an account who knows a machine UUID and a file hash blocked on it can file the request. The request records who asked.
:::

**Deciding.** Env admins and [approvers](#approvers) decide in the **Requests** tab, one at a time or in bulk. Approving creates one `ALLOWLIST` rule in the scope the approver picks (`node`, `tag` or `env`), or points at an existing allow rule for the same identifier and scope. A block rule for the same identifier and scope returns 409. Denying needs a reason. The requester sees the status and reason on the request page.

* By default the rule is `BINARY`, for the file's hash. An env admin deciding one request can pick a broader `rule_type`: `SIGNINGID`, `TEAMID` or `CERTIFICATE`, taken from the blocked event, never from the request body (400 if the file has none).
* With `bundle` (and `BINARY`), an env admin also allows every binary the client uploaded for the file's bundle, in the same scope and transaction (needs **Bundles**, at most 500). Only the blocked file goes through the risk checks.
* Approvers, notification links and Slack buttons always create a hash rule.

**Notifications.** With `alertsEnabled` on osctrl-api, **Notify about new requests** sends each new request to alert channels (email, webhook or Slack) with **Approve** and **Deny** links. A link only opens the decision page; the approver still signs in as an env admin or approver and confirms. Each link works once, for its action, for 72 hours. Choosing channels needs a superuser.

**Deciding in Slack.** A Slack alert channel with the app's signing secret posts each request with **Approve (this machine)** and **Deny** buttons.

* The Slack app needs a bot token with `chat:write` and `users:read.email`, the bot invited to the channel, and **Interactivity** pointed at `https://<osctrl-api>/api/v1/slack/interact/<alert channel ID>`. Slack must reach osctrl-api. Without the signing secret the messages have no buttons.
* Callbacks need a valid signature and a timestamp at most 5 minutes old (401 otherwise). Each button carries a one-time link token, so a replay finds the link used. A button only works for an environment that notifies that channel.
* The clicker is matched by the email Slack confirmed for them to exactly one osctrl account (any case, not a service account), which must be an env admin or approver of the environment. Anyone else gets a private note and nothing is decided.
* **Approve** allows the file on the requester's machine (scope `node`) or grants the MONITOR request; **Deny** uses the reason "Denied in Slack". A flagged file cannot be approved from Slack; use the links for another scope, a risk override or a written reason.
* Decisions are audited with ` via Slack`, and the message is replaced with the outcome. osctrl MFA does not apply to Slack; rely on Slack's own sign-in policies.

**Notifying requesters.** Off until an env admin picks an email channel under **Settings > Email requesters** (`requester_channel`; 0 is off). It must be an email channel that is global or belongs to the environment. Only its SMTP relay and sender are used: the email goes to the requester's osctrl account address, never to the channel's recipients. The requester is told who decided and why; an approved MONITOR request says when the window ends, and a second email follows when it ends. A failed email is logged, not retried, and never fails the decision.

**Voting.** For software many people use, votes can allow a file without an approver. Set a **local** and a **global** threshold (`vote_local_threshold`, `vote_global_threshold`; 0 is off). Any signed-in account can vote once per file from the request page, and withdraw the vote there (`DELETE votes?sha256=...`). At the local threshold every voter's machine gets a node-scoped allow rule; at the global threshold the file gets an environment-scoped one. Rules made this way have `votes` as their creator. Only files Santa blocked as unknown can be voted for, and a block rule on the file, its team ID, signing ID or CDHash stops a vote, as does a denied request for the file: votes do not overrule an approver. Accounts are the unit, so choose thresholds with the number of accounts in mind.

* Env admins see who voted, from which machine and when, in binary details (`GET votes/{sha256}`).
* **Days until votes expire** (`vote_expiry_days`, at most 3650; 0 keeps them): osctrl-api deletes older votes daily. Withdrawn or expired votes leave the rules they created in place.
* Deleting a rule made by votes also deletes the file's votes, so one new vote does not bring it back. The audit line records `votes_cleared`.

## Approvers

A team such as IT helpdesk can decide requests without being env admins. **Settings > Approvers** lists osctrl users (`approver_users`, any case, each must exist) and IdP groups (`approver_groups`, matched exactly against the groups stored from SCIM or the last SSO login), at most 100 each.

* Approvers see the Santa page with only the **Requests** tab, and can use notification links and Slack buttons. `GET access` tells the UI whether the caller is an admin or an approver.
* They list, read, approve and deny requests with any scope, but cannot override a flagged risk check, pick a broader rule type or bundle, or approve their own request (403). Every other Santa route answers 403, and the queue shows them machine IDs instead of host names.
* Group membership is checked on every call, so removal in the IdP takes effect at the user's next SCIM update or SSO login.
* Adding approvers is held for a second admin when the environment [requires one](#second-admin-approval); removing them is not.

## Risk checks

Before a vote or an approval allows a file, osctrl-api can ask reputation services about its hash. The service-wide checks are configured on **osctrl-api**, and every environment uses them unless it [chooses otherwise](#per-environment-checks):

| Setting | Flag / environment | Default |
| --- | --- | --- |
| VirusTotal API key | `--santa-virustotal-key` / `SANTA_VIRUSTOTAL_KEY` | off |
| Engines that must flag a file | `--santa-virustotal-threshold` / `SANTA_VIRUSTOTAL_THRESHOLD` | 3 |
| Custom webhook URL | `--santa-risk-webhook-url` / `SANTA_RISK_WEBHOOK_URL` | off |
| Webhook HMAC secret | `--santa-risk-webhook-secret` / `SANTA_RISK_WEBHOOK_SECRET` | none |
| Verdict cache | `--santa-risk-ttl-hours` / `SANTA_RISK_TTL_HOURS` | 24 |
| Timeout per check | `--santa-risk-timeout-seconds` / `SANTA_RISK_TIMEOUT_SECONDS` | 10 |

* **Secrets** of the service-wide checks (key, webhook URL and secret) come from the environment, flags or YAML only, and are never stored in `service_config`, returned or logged. Prefer environment variables.
* **Only hashes are sent.** The webhook gets `POST {"sha256": "..."}`, signed with `X-Osctrl-Signature` (HMAC-SHA256, hex) when a secret is set, and answers `{"verdict": "clean" | "flagged" | "unknown", "detail": "..."}`.
* **Votes fail closed:** a vote for a flagged file is refused (409), and so is one while a check cannot answer (503). **Approvals** of a flagged file need `override` and a reason, which is recorded and audited.
* **Allow votes anyway** in binary details (`PUT binaries/{sha256}/risk-override` with `reason`; `DELETE` removes it) lets votes for one file skip the checks in that environment despite a `flagged` or `error` verdict. Approvals keep their own override. Both are audited, and it is held for a second admin when the environment requires one.
* Verdicts show in the approval queue, the decision link page and binary details, which has a **Check now** button. Failed checks are cached for 5 minutes. VirusTotal's free tier allows 4 lookups a minute, so keep the TTL long.

### Per-environment checks

**Settings > Risk checks** (`risk_checks` in the config API) picks the checks of one environment:

* **Service-wide** (`""`, default): the checks above.
* **None** (`none`): no check runs; votes and approvals go ahead without a verdict.
* **This environment's own** (`env`): a VirusTotal key and threshold (`risk_virustotal_key`, `risk_virustotal_threshold`) and/or a webhook (`risk_webhook_url`, `risk_webhook_secret`). Their verdicts are cached apart from the service-wide ones and dropped when the settings change.

Changing these needs a superuser and is audited (`update config risk_checks=...`), but is not held for a second admin; a request that carries a secret together with a change that is held gets 400, so save them apart. The key, URL and secret are stored in the database, write-only: the config returns `risk_virustotal_key_set`, `risk_webhook_url_set` and `risk_webhook_secret_set`, an empty value keeps the stored one, and `risk_clear_virustotal_key` / `risk_clear_webhook` remove them. An environment webhook must be `https`; osctrl-api calls it directly (not through `HTTP_PROXY`), refuses loopback, private and link-local addresses, and does not follow redirects. ReversingLabs has no native check; front it with the webhook.

## IdP group tags

Tag-scoped rules and mode overrides can follow department membership. **Settings > IdP group tags** maps IdP groups to existing tags of the environment; at each preflight the machine gets the tags of its primary user's groups and loses the ones it no longer qualifies for.

* **Groups come from SSO login or [SCIM](/usage/auth-providers/#scim-provisioning).** Each OIDC or SAML login stores the user's groups from the provider's groups claim. With SCIM the IdP pushes changes without a login, and SSO logins stop changing the groups of SCIM users. **Users > user > Groups…** shows what is stored.
* **Matching** compares Santa's `primary_user` with osctrl users, ignoring case. **Match the primary user to** (`group_match`) picks the whole username (default), the username before `@` (`local_part`), or the account email (`email`). A primary user matching more than one osctrl user gets no group tags.
* Only tags the mapping added are removed; a tag set by hand stays.
* **Trust.** `primary_user` is reported by the client, so a host holding the environment token can claim any user and get that user's group tags. Prefer mapping groups to tags that tighten rules.

## Second admin approval

With **Settings > Require a second admin** (`require_second_admin`), one compromised admin cannot switch enforcement off alone. These actions are held instead of applied:

* switching the environment to MONITOR, or a new `allowed_path_regex`;
* turning `require_second_admin` off (turning it on is immediate);
* any MONITOR mode override, permanent or temporary, and extending a temporary one;
* adding [approvers](#approvers), or a risk check override for votes;
* creating or changing an environment-wide rule that can allow (`ALLOWLIST`, `ALLOWLIST_COMPILER`, `CEL`), including through an import;
* rotating the sync token.

A held action answers 202 and appears in **Santa > Changes** (`GET /api/v1/changes/{env}`), where another admin of the environment approves or denies it. The requester then applies it with **Apply**, or by sending the exact same request again. A change expires 24 hours after it was requested. The request, decision and apply are each audited. With the setting on, an admin also cannot approve their own MONITOR or environment-wide approval request. Deleting rules, LOCKDOWN overrides, other settings and vote-created rules are not held.

## File access rules

Santa can restrict which processes read or write sensitive files such as browser cookies, keychains or SSH keys. The v1 sync protocol cannot deliver these rules, so deploy them with MDM (`FileAccessPolicy` or `FileAccessPolicyPlist` in the `com.northpolesec.santa` payload). osctrl stores the violations clients upload and shows them in the **File access** tab (`GET file-access-events`), pruned with the execution events, and sends the override action set in [Settings](#settings). Start a new policy with `AuditOnly`, check the tab for legitimate access, then remove it. The tab and API filter by `machine_id`, a substring of the path (`target`) or of any process path in the chain (`process`), and the exact `decision`. They are forwarded to [log sinks and alert rules](#events-in-log-sinks-and-alert-rules).

## MCP tools

[osctrl-mcp](/usage/osctrl-mcp/) has read tools (`list_santa_rules`, `list_santa_machines`, `list_santa_events`, `get_santa_node_rules`, `get_santa_config`, `list_santa_mode_overrides`, `get_santa_report`, `list_santa_file_access_events`, `get_santa_binary`) and, behind the write opt-in, `create_santa_rule`, `delete_santa_rule`, `set_santa_mode_override` and `delete_santa_mode_override`. They need env admin like the Santa page.

## Authentication

* Each environment has one token, sent by Santa in the `X-Osctrl-Santa-Token` header. Only its SHA-256 is stored. Generating a new one returns the plaintext once and the old token stops working immediately.
* The machine ID must be the UUID of a node already enrolled in osquery in the same environment. A malformed machine ID gets 400; unknown machines, unknown environments and wrong tokens all get 403.
* Requests are not IP rate limited. Failed authentications are audited, capped at 60 per hour per environment (drops are counted in `santa_auth_audit_dropped_total`).
* Bodies are capped at 10 MiB raw and 20 MiB decompressed (413).

:::caution
The token is shared by every Santa host in the environment, and hardware UUIDs are not secret, so any host holding the token can sync as any enrolled node in that environment. Where that matters, require client mTLS at the reverse proxy in front of osctrl-tls (Santa's `ClientAuthCertificate*` keys); osctrl does not verify client certificates itself.
:::

## Rolling out to a Mac

### osctrl side

1. Set `santaEnabled: true` on osctrl-tls and osctrl-api and restart both.
2. Enroll the Mac in osquery in the target environment.
3. Open the environment's **Santa** page, then **Settings**: set the mode to **MONITOR** to start, click **Rotate token** and copy it (it is shown only once), and copy the `SyncBaseURL` shown under client setup.

### Mac side, through MDM

1. Install Santa from [North Pole Security's releases](https://github.com/northpolesec/santa/releases).
2. Deploy the profiles that pre-approve Santa: a system extension policy for its Endpoint Security extension, a PPPC profile granting Full Disk Access to the Santa daemon and, optionally, notification settings. Take the team ID and bundle identifiers from Santa's documentation.
3. Deploy a `com.northpolesec.santa` configuration profile:

```xml
<key>SyncBaseURL</key>
<string>https://osctrl.example.com/ENVIRONMENT-UUID/santa/sync/</string>
<key>SyncExtraHeaders</key>
<dict>
    <key>X-Osctrl-Santa-Token</key>
    <string>TOKEN-FROM-THE-UI</string>
</dict>
<!-- Optional: protobuf transfers instead of JSON -->
<key>SyncEnableProtoTransfer</key>
<true/>
```

The trailing slash on `SyncBaseURL` is required. Leave `MachineIDKey` unset so the machine ID is the hardware UUID, which matches the osquery node UUID, and leave `ClientMode` unset so the mode chosen in osctrl applies. The Mac must trust the certificate served by osctrl-tls; deploy a private CA through MDM if needed.

### Verify

* On the Mac, run `santactl sync` and then `santactl status`.
* In osctrl, the Mac shows under **Santa > Machines** with its last sync time.
* Optionally enable the `santa_agent` posture check (seeded disabled), which reports whether the Santa system extension is active on each macOS node.

### Move to enforcement

1. Run in MONITOR mode, review **Events**, and use **Allow** for legitimate binaries. Allowing by TEAMID covers a whole vendor with far fewer rules than per-binary hashes.
2. Use tag- or node-scoped rules for exceptions.
3. Pilot enforcement on a few Macs: under **Settings > Mode overrides**, set **LOCKDOWN** for a tag or node while the environment stays in MONITOR. **Reports > Ready for lockdown** shows which machines would block nothing.
4. When no new legitimate binaries show up, switch the environment to **LOCKDOWN** and remove the pilot override.

## Not implemented

The `commands`, `metrics` and `signalupload` stages; push notifications; delivering file access rules through sync (deploy them with MDM); network-flow, telemetry signal and package rules; Santa-side mode transitions; telemetry export; one-step rules for a whole bundle.
