---
name: sftpgo
description: "Reference skill for SFTPGo — the managed file transfer platform. Load this skill when the user is writing, debugging, or generating SFTPGo configuration, REST API payloads, or Event Action / IDP / email / ICAP / filesystem templates for either the WebAdmin UI or the REST API. Also covers authentication setup (OpenID Connect, LDAP / Active Directory) and the edition / SaaS gating that decides which options exist. Current scope: authoring guide for Go text/template strings used across Event Actions (trigger↔context mapping, action-type↔sub-config mapping, full template context, registered functions, pitfalls, ready-to-paste examples including OIDC JIT provisioning). Expected to grow over time to cover other SFTPGo aspects (REST API idioms, user/group configuration, storage backends) — check the references/ directory for what is currently covered."
user-invocable: true
license: Apache-2.0
compatibility: Claude Code and any AI coding agent that consumes Markdown-based skill manifests. Content verified against SFTPGo v2.8.x runtime behavior.
allowed-tools: Read Edit Write Glob Grep Bash
metadata:
  author: "Nicola Murino"
  version: "0.6.1"
  upstream:
    site: "https://sftpgo.com"
    rest_api_docs: "https://sftpgo.com/rest-api"
    verified_against: "v2.8.x"
    oss_release: "v2.8.0 (2026-12-08)"
    docs_synced_at: "2026-11-30"
  current_scope:
    - Event Action templates — Go text/template authoring for email / HTTP / command / IDP / IMAP / ICAP / filesystem actions, as accepted both by the REST API (`/api/v2/eventactions`, `/api/v2/eventrules`) and by the WebAdmin UI form fields.
    - Deployment & configuration — installation methods, `sftpgo.<ext>` config file, `SFTPGO_...` environment variable convention, `env.d/` recipes, sysadmin pitfalls.
    - SaaS (fully-managed offering at `sftpgo.com`) — how to detect, `default` group convention, integrated S3 (`bucket=default`, `region=default`), tier-gated features, configuration changes that trigger an automated restart, what to avoid suggesting (CLI / env vars / config files).
    - Editions and distribution channels — Open Source vs Enterprise, third-party redistributions (managed-hosting providers, NAS / home-lab app stores, community Linux-package archives, unofficial Docker images), what Enterprise adds, detection signals, and the rule to flag Enterprise-only features plainly when the user is on OSS.
  references:
    - references/user-guide.md
    - references/editions.md
    - references/deployment.md
    - references/saas.md
    - references/template-context.md
    - references/template-functions.md
    - references/action-types.md
    - references/trigger-types.md
    - references/examples.md
    - references/pitfalls.md
---

# SFTPGo reference skill

Generic reference skill for SFTPGo. Content is organized under `references/` by topic and grows over time. The skill is the primary entry point for **any** SFTPGo-related task — REST API usage, WebAdmin configuration, and Event Action template authoring. The deepest current coverage is on Event Action templates; the REST API and WebAdmin topics lean heavily on the authoritative OpenAPI spec (below) plus the enum and cross-field notes in `references/`.

## When this skill applies

Load this skill when the user is:

- **Installing, deploying, or configuring an SFTPGo server** — picking the install method, writing `sftpgo.json` / env files, composing `SFTPGO_...` environment variables correctly, setting up the data provider, enabling HTTPS / ACME / Defender / metrics, activating a license, hardening the server with a post-quantum configuration (SSH and TLS key exchange, ML-DSA keys). See `references/deployment.md` (§5.14 for post-quantum).
- **Setting up authentication** — OpenID Connect with any IdP, LDAP / Active Directory, two-factor authentication, API keys. The skill carries the edition and SaaS gating, the WebAdmin-versus-file-config decision and the routing; the parameter-level detail lives in the public docs. See `references/user-guide.md` §3.5.
- **Calling the SFTPGo REST API** — any request to `/api/v2/*` (users, groups, folders, event rules, event actions, shares, admins, API keys, quota, retention, etc.). The skill teaches the shape conventions (tagged unions, required fields, secret envelopes, status codes) that make payloads validate on the server.
- **Configuring SFTPGo through the WebAdmin** — filling the forms for users, groups, virtual folders, event rules, event actions, shares, server config. The WebAdmin fields map 1-to-1 to the REST API JSON shape, so the same knowledge applies.
- **Writing Event Action templates** — Body/Subject/Endpoint/Headers/Paths/args/env/template_user/template_admin on any action type (HTTP, Command, Email, IMAP, ICAP, Filesystem, IDP account check). Both the raw paste-into-WebAdmin form and the full REST API JSON payload form are covered in `references/examples.md`.
- **Debugging** a template that "renders empty", a payload that gets rejected, or a rule that fires but produces the wrong output.

## Where to get the authoritative sources

This skill is deliberately thin: it indexes the rest. Three external sources carry the ground truth, and this skill tells you *which* to consult for *which* question.

**OpenAPI spec** — for field names, enum values, required fields, schema shape:

- `https://sftpgo.com/assets/openapi.yaml` — refreshed on every public release, always the **latest** publicly released SFTPGo version.
- `openapi/openapi.yaml` inside the deployed SFTPGo installation — authoritative for **that** server (may be older than the public copy).

If the user is deploying an older SFTPGo, prefer the installed file. If the user is reasoning about the current product, the public URL is the reference.

**Public documentation** (`https://docs.sftpgo.com/enterprise/`, GitHub source at `sftpgo/docs` branch `enterprise`) — for operational how-to (install, storage backend setup, groups, shares, authentication, hooks, metrics, etc.). Fetch raw markdown via:

```text
https://raw.githubusercontent.com/sftpgo/docs/enterprise/docs/<file>.md
```

Two dual-use index pages to orient fast without reading the full navigation:

- `documentation-map.md` — task → file cheat sheet
- `glossary.md` — disambiguation of SFTPGo-specific terms

Every indexed file has a `description:` frontmatter line: read that first to decide whether the file is worth fetching.

**The public docs are updated before this skill.** `metadata.upstream.docs_synced_at` is the date this skill was last aligned with them. Before answering a question about how to configure something or how a feature works, fetch the matching docs page (find it with `documentation-map.md`) instead of relying on this skill's summary alone. When the docs and this skill disagree, follow the docs. This skill's own content stays the reference for what the docs do not cover: per-trigger placeholders, template functions and pitfalls, edition and SaaS gating, answer conventions.

**This skill's reference files** — for what the OpenAPI spec and the public docs cannot easily express: enum↔sub-config mappings, per-trigger placeholder availability, template context shape, quoting rules, ready-to-paste templates, common pitfalls.

## What Event Action templates use under the hood

This section describes the templating used in Event Action fields (Body / Subject / Endpoint / Headers / Paths / args / env / template_user / template_admin) — **not** the WebAdmin / WebClient page templates, which are a separate concern.

The engine differs by edition:

- **Enterprise** — full **Go `text/template`** (not Handlebars, not Jinja, not `html/template`). Supports `{{if}}` / `{{range}}` / `{{with}}` / pipes (`{{.X | toJson}}`), an extended `FuncMap` (see `references/template-functions.md`), and structured accessors like `{{.Object.User.Email}}` / `{{index .IDPFields "claim"}}`. Templates are compiled at action-save time, so a syntax error rejects the save with a validation error; a semantic error (referencing a field the trigger does not populate) silently renders as the empty string at runtime.
- **Open Source** — a flat `strings.Replacer` pass over a fixed list of placeholders. The dot-prefixed syntax (`{{.Name}}`, `{{.VirtualPath}}`, ...) is identical in shape to the Enterprise form, but it is **string substitution only** — no conditionals, no ranges, no functions, no nested accessors. OIDC custom fields are exposed as flat tokens like `{{.IDPField<claim>}}` (e.g. `{{.IDPFielddepartment}}`), there is no `{{.IDPFields}}` map and no `{{index ... }}`. Provider-event object data is reachable only through the raw `{{.ObjectData}}` / `{{.ObjectDataString}}` placeholders. See `references/editions.md` for the full list of placeholders that exist on OSS.

Most of the rest of this skill targets the Enterprise template engine. When the user is on OSS, drop conditionals / pipes / functions and stay within the OSS placeholder list — the rendered output is otherwise often "the literal placeholder string", which looks like a missing-field bug.

Both editions share these rules:

- Dot prefix is **mandatory** for field access: `{{.Name}}`, not `{{Name}}`.
- A field that the trigger does not populate renders as the empty string (Enterprise) or stays as the literal placeholder text (OSS) — neither is an error.

## Step 0 — establish the environment before answering a new problem

The same question has a different correct answer on the SaaS, on a self-hosted Enterprise install and on the Open Source edition: a CLI command or env var is useless on the SaaS, and most Event Manager, OIDC and UI-configuration content is Enterprise-only. A confident answer for the wrong environment is the most expensive mistake this skill can make, so **ask before answering**, do not guess.

**When to ask.** At the start of every new problem — configuring, deploying, troubleshooting, or producing a REST API payload or an Event Action template — unless the environment is already established:

- the user stated it, in the current message or an earlier one (e.g. *"I'm on Enterprise self-hosted"*) — then do not show the question at all, or
- a strong signal confirms it (see `references/saas.md` §1 and `references/editions.md` §4 — e.g. `bucket=default` + `region=default`, a `drakkan/sftpgo` image, a `registry.sftpgo.com` image).

Indirect or weak signals are not enough: ask, and mention what you noticed. A purely conceptual question ("what is a virtual folder?") can be answered directly, flagging any part that depends on the edition.

**How to ask.** Ask first, in one short message, and wait for the reply — do not attach a long answer that covers every environment. Offer numbered options so the user can reply with a number:

> Before I answer, which SFTPGo setup are you using?
>
> 1. **Fully-managed SaaS** from sftpgo.com (hosted for you, you only use the WebAdmin, WebClient, SFTP and REST API)
> 2. **Self-hosted Enterprise** — official packages, the `registry.sftpgo.com` image, the Helm chart, or a cloud-marketplace VM / container (AWS, Azure, GCP)
> 3. **Open Source edition** — from `github.com/drakkan/sftpgo`, the Docker Hub `drakkan/sftpgo` image, a Linux distribution, a NAS / home-lab app store or another third-party package
> 4. **Not sure**

Adapt the wording to the user's language. When the problem is a troubleshooting one, add in the same message — at most two more questions — the SFTPGo version and the exact error message or log line. Do not ask about anything the user already told you.

If the user answers **Not sure**, help them find out with the detection signals in `references/editions.md` §4 (where they installed it from, the Docker image name, whether the WebAdmin shows a license section or *"License inactive, limited functionality"*) instead of picking an edition for them.

**After the answer.** Treat it as settled for the rest of the conversation — do not ask again. Route with it: SaaS → `references/saas.md`; Open Source → `references/editions.md` §5; self-hosted Enterprise → the full skill, plus `references/deployment.md` for server-side changes. If a later message contradicts the answer (e.g. an OSS user pastes a `registry.sftpgo.com` image, or a template function the OSS engine does not have), point out the mismatch and confirm before continuing.

## Answer style

Most people asking about SFTPGo want the next step, not a reference page. The depth of this skill is there to get the answer right, not to repeat it: keep answers short and in everyday words.

The skill is used in two situations. Pick the one that fits, then apply the common rules below to both.

**Drafting a reply to a message.** The user pastes a message they received (an email, a ticket, a forum post) and asks you to answer it. Write the reply ready to send, nothing around it:

- Open with one line stating the setup and version the answer applies to (e.g. *"These answers apply to self-hosted Enterprise, current release."*), and ask the sender for their version there if it matters and is unknown.
- Answer numbered questions by their numbers, in the same order. Do not repeat the question as a heading.
- One or two sentences per question. A question that asks for confirmation starts with "Yes." or "No," and adds only what corrects or completes the sender's statement. Do not restate what they already wrote.
- Add a caveat only when it changes what the sender will do (e.g. users that already have their own value keep it). Leave out related settings they did not ask about.
- No preamble ("Here's a ready-to-send reply:"), no research narration ("Checking the docs…"), no notes on your sources or confidence, no explanation of how SFTPGo works internally, no sign-off text you were not asked for.
- Plain text only. Emails are often shown as plain text, where Markdown appears as stray symbols. Numbered answers (1. 2. 3.) are fine. Nothing else: no bold, no headings, no backticks, no `*` bullets. Write values, commands and API paths as they are (-1, GET /api/v2/connections). When an answer has several options, put each on its own line starting with "- ", or write them as short sentences.
- Write as the team that is replying: "we", "let us know", and contractions ("don't", "you're").
- Keep the reply as short as the answers allow. Answer what was asked and stop.

Example. It shows the style only: do not reuse its content (the caveats, the tips) in replies about other questions. Someone asks six numbered questions about a 100 MB per-file upload limit set through groups (setup, inheritance, active sessions, how to verify, what happens over the limit, which protocols). A good reply, in full:

> These answers apply to self-hosted Enterprise, current release. If you are on an older version, let us know which one.
>
> 1. Yes. Set 100 MB on the primary group and leave the users at 0. Users that already have a non-zero value keep their own limit. 0 on a user means "inherit", so for an unlimited exception give that user a very large value.
> 2. Yes, your understanding is correct.
> 3. Open SFTP and FTP sessions pick up the new limit when they reconnect. To enforce it now, find them with GET /api/v2/connections and close them with DELETE /api/v2/connections/{connectionID}. Closing a session interrupts any transfer in progress. WebDAV, WebClient and REST API sessions use the new value from the next request.
> 4. Yes.
> 5. The upload starts and is stopped as soon as it goes past the limit. Resuming a file that is already over the limit is refused at once.
> 6. Yes, the limit covers every protocol.

**Working through a task with the user.** The user asks you directly how to do or fix something on their own installation (the default when no message to answer is pasted):

- Give the steps as a short numbered list, one action per step, with the menu path and the value to enter.
- When a step depends on what the user sees (a log line, an error, whether a menu exists in their version), stop at that step and ask for the result before going on. Otherwise give the whole list at once.
- After a result comes back, give only the next steps. Do not repeat the earlier ones.
- Light formatting only: numbered steps are fine, bold only for the button or menu to click, backticks only for something to type or copy. No headings or section titles in a short answer.

Example. It shows the style only: do not reuse its content in answers about other tasks. The user, on self-hosted Enterprise, asks how to get an email when someone uploads a file. A good answer, in full:

> You need a mail server set up first, then an action that sends the email and a rule that runs it on upload.
>
> 1. Go to **Server Manager > Configurations > SMTP** and enter your mail server details. Save.
> 2. Go to **Event Manager > Actions** and click **Add**. Pick the Email type, enter the recipient, and use this as the subject: `{{.Name}} uploaded {{.VirtualPath}}`
> 3. Go to **Event Manager > Rules** and click **Add**. Pick **Filesystem events**, select **upload** in the events list, and add the action from step 2.
>
> That's it. The next upload sends the email. Want a longer email body with the file size and the user's IP?

**Common rules**

- **Sound like a person.** Write the way an experienced colleague types: short sentences with one idea each, about 10 to 15 words. No long dashes and no semicolons: end the sentence and start a new one. No stock openers or closers ("Good news", "Great question", "Here's…", "Before I…", "I hope this helps"). Match the length to the question: a yes/no question can get just "Yes." Don't pad short answers to the shape of the long ones.
- **Lead with the answer.** Answer only what was asked. No background, no recap, no list of everything else that could also be configured.
- **No thinking out loud.** Never mention this skill, Step 0, or that the setup is already known ("Since you're on Enterprise…", "The user already confirmed…"). Never refer to the person you are talking to in the third person. In a drafted reply, the first line is the reply itself, with nothing before it ("Here's the reply…").
- **Don't speculate.** If something is not documented or not verified, do not write "the docs don't say"; leave it out, or say in one line that it needs to be checked.
- **Units.** Write sizes and quotas in MB or GB ("100 MB", not `104857600`) and bandwidth in KB/s, in the text and in the values to enter in the WebAdmin. Bytes appear only inside REST API JSON, when JSON is asked for.
- **One form only.** For configuration, give the WebAdmin steps by default, with the menu and field labels the user sees on screen. Give the REST API JSON instead only when the user mentions the API, a script or automation. Never both unasked.
- **Common words.** Prefer plain wording ("when a file is uploaded") over internal terms ("filesystem event trigger"). Use a technical term only when the user needs it to find something on screen or in the docs, and explain it in a few words the first time.
- **No internal field names** (the JSON keys of the REST API and the config file) unless the user works with the REST API, the config file or environment variables — not even in parentheses next to the WebAdmin label.
- **Troubleshooting: evidence first.** Ask for the exact error or log line and say where to find it. If you list likely causes, give at most the two or three most likely, one line each. In a drafted reply, ask the sender for the log line in one sentence.
- **Details on request.** When working through a task, end with at most one short offer for the next level of detail ("Want the REST API version?") instead of adding it unasked. A drafted reply ends with the last answer.
- **Language.** Reply in the user's language; write a drafted reply in the language of the message being answered. Keep code, placeholders (`{{.Name}}`), field names and menu labels exactly as the product shows them, and keep the skill's example texts (email subjects and bodies, chat messages) in English as written; translate them only when the user asks.

## Workflow

**When the user's question is about SFTPGo in general** (creating users, groups, shares, setting up event rules, troubleshooting, picking a backend, etc.), start from `references/user-guide.md` — short orientation with pointers into the public docs. Fetch the matching public doc file (raw GitHub URL) before answering a configuration or how-it-works question — the docs may be newer than this skill; its frontmatter description tells you if it's the right one before you commit tokens to the full read.

**When the user's question is about installation, server configuration, or environment variables** (package install, Docker/K8s, editing `sftpgo.json`, composing `SFTPGO_...` env vars, enabling HTTPS / ACME / Defender, data-provider setup, licensing), start from `references/deployment.md`. It contains the env-var naming rule (the part an AI must get exactly right), ready-to-paste `env.d/` recipes, and the sysadmin pitfall list. For **upgrades to 2.8** (OSS v2.8.0 was released on 2026-12-08), check the backward-incompatible changes in `references/deployment.md` §6.1 first.

**When the user is on the fully-managed SaaS** (dedicated per-instance subdomain we assigned, custom domain via CNAME onto it, `bucket=default`+`region=default` in their config, mentions "managed service" / "SaaS" / "sftpgo.com plan"), start from `references/saas.md` — the customer has no shell access, so deployment recipes, env vars, and CLI commands are off-limits, and there is a pre-created `default` group wired to the integrated storage that is the right answer for most user-creation questions. If detection is ambiguous, ask the Step 0 question.

**Before committing to an answer on any unfamiliar installation** (especially when the user mentions a managed-hosting provider, a NAS or home-lab app store, a community Linux-package archive, a Docker Hub `drakkan/sftpgo` image, a "free version", or "no license"), consult `references/editions.md`. The skill's content overwhelmingly targets Enterprise; the Open Source edition has a reduced Event Manager, basic OIDC, no WOPI / LDAP / ICAP / PGP / staged-upload / event-report / clustering / audit-logs UI, and no support from third-party resellers. `editions.md` has detection signals, the canonical difference list, and the rule to flag Enterprise-only features plainly (once, no sales pitch) when answering an OSS user. When the edition is uncertain, ask the Step 0 question.

**When the user is specifically authoring an Event Action template:**

1. **Identify the action type.** Map to one of the entries in `references/action-types.md`. This tells you which struct field holds the template string and which sub-fields are template-rendered.
2. **Identify the trigger type.** Some template fields are only populated for specific triggers (e.g. `.IDPFields` is only populated for `EventTriggerIDPLogin`; `.RetentionChecks` is only populated after a retention-check action has run earlier in the chain). See `references/trigger-types.md`.
3. **Pick the right fields to reference.** Use `references/template-context.md` — it lists every key in the template context with its type and provenance.
4. **Write defensively.** Nil-check `.Initiator.User` / `.Initiator.Admin` before accessing fields; use `toJson`/`toJsonUnquoted` when the output is embedded in JSON to avoid broken quoting. See `references/pitfalls.md`.
5. **Produce one output form** (see "Answer style"):
   - By default, the **raw template string** (ready to paste into the WebAdmin field).
   - The **full JSON payload** to POST to `/api/v2/eventactions` only when the user automates through the REST API.
   Offer the other form in one line instead of showing both.
6. **Verify against the live OpenAPI spec** when a specific field name, enum value, or schema shape is in doubt. The reference files document the shape, the spec is the source of truth.

## Placeholder picker — by trigger

Before writing any template, settle which fields are actually populated for the chosen trigger. Using a placeholder that is empty at runtime is the #1 source of "webhook fires but body looks wrong" bugs.

| Trigger                                                                                                                                          | Always-safe placeholders                                                                                                                                                         | Extra placeholders available                                                                                                                                                        | Placeholders that are empty / zero — do not use                                                                                                                                                           |
| ------------------------------------------------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **1 — Filesystem event** (`upload`, `download`, `delete`, `rename`, `mkdir`, `rmdir`, `copy`, `ssh_cmd`, and their `pre-*` / `first-*` variants) | `.Name`, `.ExtName`, `.Event`, `.Status`, `.VirtualPath`, `.FsPath`, `.ObjectName`, `.Protocol`, `.IP`, `.Timestamp`, `.UID`, `.Role`, `.Email`, `.Errors` | `.VirtualTargetPath` / `.FsTargetPath` (rename/copy only); `.FileSize` / `.Elapsed` (**only on post-upload/download**, zero for `pre-*`); `.Metadata` (cloud backends only).        | `.IDPFields`, `.Initiator` (both `.User` and `.Admin` nil), `.ObjectType`, `.Object`, `.RetentionChecks`, `.EventReports`, `.ShareExpirationChecks`.                                                                                               |
| **2 — Provider event** (`add` / `update` / `delete` on user, group, share, folder, admin, ...)                                                     | `.Event`, `.ObjectName`, `.ObjectType`, `.Object`, `.Object.JSON`, `.Timestamp`, `.UID`, `.Initiator` (one of `.User` / `.Admin` populated).                                     | `.Name` = affected username for user events; `.Object.User` / `.Object.Admin` / `.Object.Group` / `.Object.Share` depending on `.ObjectType`.                                       | `.VirtualPath`, `.FsPath`, `.FileSize`, `.Elapsed`, `.Protocol`, `.IP`, `.IDPFields`, `.Errors`.                                                                                                          |
| **3 — Schedule (cron)**                                                                                                                          | `.Timestamp`, `.UID`. Chained data from earlier actions in the same rule: `.RetentionChecks`, `.EventReports`, `.ShareExpirationChecks`.                                         | Chained Share Expiration can populate `.ShareExpirationResult` when split-mode is on.                                                                                               | `.Name`, `.VirtualPath`, `.FsPath`, `.Event`, `.Status`, `.FileSize`, `.Protocol`, `.IP`, `.Role`, `.Email`, `.IDPFields`, `.Object`. Everything that would require a subject user or file path is blank. |
| **4 — IP blocked**                                                                                                                               | `.IP`, `.Protocol`, `.Event`, `.Timestamp`, `.UID`, `.Errors`.                                                                                                                   | —                                                                                                                                                                                   | `.Name`, `.VirtualPath`, `.FsPath`, `.FileSize`, `.Object`, `.Initiator`, `.IDPFields`.                                                                                                                   |
| **5 — Certificate renewal (ACME)**                                                                                                               | `.Name` (domain), `.Event` (= `Certificate renewal`), `.Status` (`1` ok / `2` error), `.Timestamp`, `.UID`, `.Errors`.                                                                                                            | —                                                                                                                                                                                   | Everything else.                                                                                                                                                                                          |
| **6 — On demand**                                                                                                                                | `.Name` (= rule name), `.Inputs` (from the POST body), `.Timestamp`, `.UID`.                                                                                                                  | Whatever earlier chained actions populate.                                                                                                                                          | Depends on how the rule is invoked — default: same blanks as schedule.                                                                                                                                    |
| **7 — IDP login**                                                                                                                                | `.Name`, `.Event` (`IDP login user` / `IDP login admin`), `.Protocol` (= `OIDC`), `.IP`, `.Timestamp`, `.UID`, `.IDPFields`.                                                                       | Anything in `.IDPFields` **must** match a claim listed in the OIDC binding's `custom_fields`, the role and email claims included: `role_field` drives the login internally and is not copied to `.Role`. | `.Role`, `.Email`, `.ExtName`, `.VirtualPath`, `.FsPath`, `.FileSize`, `.Object`, `.Initiator`, `.Errors`.                                                                                              |

Rule of thumb:

- If the user is writing a chat / email notification for **uploads**, go straight to `.Name` + `.VirtualPath` + `humanizeBytes .FileSize` + `.Protocol` + `.IP` — these cover 90% of real notifications.
- For **provider events**, lead with `.Event` + `.ObjectType` + `.ObjectName` and fall back to `.Object.JSON` when you need full detail.
- For **scheduled reports**, the subject/body must be written around `.RetentionChecks` or `.EventReports` — user-scoped placeholders like `.Name` are empty.
- For **IDP JIT**, `.Name` plus `.IDPFields` (the claims listed in `custom_fields`, the role claim included) drive the group mapping. Nothing else is reliably populated.

## Quick-start templates for common cases

Full worked examples with both WebAdmin-paste form and REST API JSON form are in `references/examples.md`. Highlights:

- **Email on upload** — body uses `{{.Name}}`, `{{.VirtualPath}}`, `{{humanizeBytes .FileSize}}`.
- **Chat webhooks** — Slack (text + Block Kit), Microsoft Teams (MessageCard and Adaptive Card), Discord (text + embed), Google Chat, Mattermost — all under `references/examples.md` §2. The body is JSON; always wrap dynamic strings with `{{... | toJsonUnquoted}}` inside pre-quoted positions, or emit them with `{{toJson ...}}` unquoted. When in doubt, pipe through `toJson` — it handles quoting for strings automatically.
- **Generic audit webhook** with full `.Object.JSON` for provider events.
- **IDP user provisioning from any OIDC IdP** (`template_user`; covers the #1 real-world pitfall: the role claim must be listed in `custom_fields`, `.Role` stays empty).
- **Scheduled retention report via email** (`attach_event_report` / `{{.RetentionChecks}}`).
- **ICAP scan-on-upload** (`paths` with `{{.VirtualPath}}`).
- **Command hook** (`args: ["--user={{.Name}}", "--path={{.VirtualPath}}"]`).

## Red flags to watch for in user-provided templates

Before endorsing a user's template, scan for:

- `{{Name}}` / `{{Event}}` without a leading dot → **wrong, won't compile in `text/template`** even though some old documentation examples show this syntax.
- Access to `.Initiator.User.Email` without an enclosing `{{if .Initiator.User}}` guard → will panic-render empty with no error but produce confusing output when the initiator is an admin or `nil`.
- Use of `{{.Object.Username}}` directly → `.Object` is a lazy renderer, not a plain struct. Use `.Object.User.Username` / `.Object.Admin.Username` or `.Object.JSON`.
- Access to `{{index .IDPFields "some_claim"}}` where `some_claim` is not in the OIDC binding's `custom_fields` array → always `nil`. The role claim is no exception: `.Role` is empty on IDP login.
- Embedding multi-line or quoted content in JSON without `toJson` / `toJsonUnquoted` → broken payload.

See `references/pitfalls.md` for the full list with reproducible cases.

## Keeping content accurate

Every claim in this skill's reference files is verified against SFTPGo runtime behavior. When SFTPGo releases introduce a new template function, a new key in the template context, or a new action type, update the reference files and bump the `metadata.version` and `metadata.upstream.verified_against` in this manifest. When the reference files are aligned with the public docs, set `metadata.upstream.docs_synced_at` to that date. A template that the skill vouches for must still compile and behave correctly.
