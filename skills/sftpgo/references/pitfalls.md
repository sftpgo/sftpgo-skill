# Pitfalls

Mistakes that caused real issues, grouped by area. Each item gives the symptom or the broken form, the cause and the fix.

## Templates

### 1. Missing dot prefix — `{{Name}}` instead of `{{.Name}}`

```gotemplate
User {{Name}} uploaded {{VirtualPath}}     {{/* broken */}}
User {{.Name}} uploaded {{.VirtualPath}}   {{/* fixed  */}}
```

Go `text/template` parses `{{Name}}` as a call to a function named `Name`, which is not registered: the template fails to parse and the save returns a validation error. Some legacy examples, including a few in the OpenAPI spec, show the dotless form: they are wrong.

### 2. Unescaped dynamic content in a JSON body

```gotemplate
{"user":"{{.Name}}","path":"{{.VirtualPath}}"}                                  {{/* broken */}}
{"user":{{toJson .Name}},"path":{{toJson .VirtualPath}}}                        {{/* fixed  */}}
{"user":"{{.Name | toJsonUnquoted}}","path":"{{.VirtualPath | toJsonUnquoted}}"} {{/* inside quotes */}}
```

A `"` in a username or a `\` in a path breaks the JSON. Never hand-roll quoting for dynamic data.

### 3. Function signatures written from memory

- `stringReplace` is `(s, old, new)` and `stringJoin` is `(strs, sep)`, as in the `strings` package: `{{stringJoin .Errors ", "}}`. The separator first (`stringJoin "," .Errors`) is a runtime error.
- `pathJoin` takes one `[]string`, it is not variadic: `{{pathJoin (stringSlice "/home" .Name "inbox")}}`, not `{{pathJoin "/home" .Name "inbox"}}`.

## Event context

### 4. Template compiles but fields render empty: trigger and field mismatch

Every key always exists in the map, so the template compiles; the values are just zero for triggers that do not set them. A schedule rule has no `.VirtualPath` or `.ObjectName`: use chained data (`.RetentionChecks` after a retention action) or a filesystem/provider rule. `pre-*` events fire before the data is seen, so `.FileSize` and `.Elapsed` are `0`: condition size logic on `eq .Event "upload"`. Check every field against the "Populates" column of `trigger-types.md`.

### 5. `.Initiator.User.Email` without a guard

```gotemplate
{{- if .Initiator.Admin }}Changed by admin {{.Initiator.Admin.Username}}
{{- else if .Initiator.User }}Changed by user {{.Initiator.User.Username}}
{{- else }}Changed by: system{{ end }}
```

`.Initiator` is resolved for provider events only, and even there only one of `.User` / `.Admin` is set; a field read on nil renders empty. For filesystem events the acting user is `.Name`, `.Role`, `.Email`, `.Protocol`, `.IP`.

### 6. `.Object.Username` instead of `.Object.User.Username`

`.Object` is a lazy wrapper with typed accessors (`.User`, `.Admin`, `.Group`, `.Share`) and `.JSON`: write `{{if .Object.User}}{{.Object.User.Username}}{{end}}` or `{{.Object.JSON}}`.

### 7. `.IDPFields` misses a claim that is not in `custom_fields`

Symptom: an IDP login template always takes the `else` branch. `.IDPFields` contains only the claims listed in the OIDC binding's `custom_fields`; `.Role` and `.Email` are not populated from the role and email claims either. List every claim the template reads, e.g. `custom_fields: ["email", "sftpgo_role"]`. The most frequent OIDC integration issue.

### 8. `.IDPFields` claim is a string or a slice

Claims such as `groups` are a string for some users or IdPs and an array for others, so `eq (index .IDPFields "groups") "admins"` fails on arrays. Use `slicesContains`, or branch on the type:

```gotemplate
{{- $g := index .IDPFields "groups" -}}
{{- if eq (printf "%T" $g) "string" }}{{ if eq $g "admins" }}yes{{ end }}
{{- else }}{{ if slicesContains $g "admins" }}yes{{ end }}{{ end -}}
```

## Event Manager actions

### 9. Trailing slashes are semantic

- **Delete**: `/inbox/` deletes the contents and keeps the directory, `/inbox` deletes it recursively. `pathJoin` and `path.Clean` strip the trailing slash: write the literal path, or `{{printf "%s/" (pathJoin ...)}}`.
- **PGP target**: a target ending with `/` is a directory and the output name is derived (encrypt appends `.pgp`, decrypt strips the extension or appends `.dec`); without it the target is the literal output path. "Encrypt next to the source" needs `/{{ pathDir .VirtualPath }}/`: without the slash it works only for files at the root.
- **Copy with a glob source**: the target is always a directory and each match keeps its name, slash or not; there is no per-file rename with a wildcard.

### 10. Copy with a glob source

Target placeholders render once, before the pattern expands: `/dest/{{.Timestamp.Format "20060102T150405"}}` is one directory per run for the whole batch, the supported way to keep runs apart. A matched directory is copied with all its contents, and the disposition moves files only, so an emptied source directory is matched again at every run: keep the archive outside the globbed directory. The pattern applies to the last path component only (`/inbound/*/*` is invalid). On local storage the temporary `.sftpgo-upload.<id>.<name>` files of uploads in progress match `*` too: start the pattern with a negated class, e.g. `[^.]*.csv`.

### 11. Paths that reach further than intended

- A path condition `/**/batch_ok` also matches `/batch_ok`: `**` matches zero directories. Use `/*/**/batch_ok` to exclude the root.
- A templated Copy source such as `{{pathDir .VirtualPath}}` renders `/` for root uploads; with a target folder the run fails with `nested copy ... is not supported`. Exclude root uploads with a path condition like `/*/**/*`.

### 12. PGP or Compress with a source folder and no target folder

Rejected at save: the derived output has no per-user destination when the source is shared. For in-place processing inside a shared folder set both `folder` and `target_folder` to the same folder. Copy and Extract accept a source-only configuration: it distributes a shared resource into every user's home.

### 13. Actions run by the system do not trigger other rules

Filesystem changes made by actions or data retention, and provider changes made by the system (`__system__`: rules, JIT provisioning, automatic disables), do not fire other rules. Chain steps as ordered actions of the same rule, which share the event data; for "archive on delete/retention" use the retention **Archive folder** option.

### 14. User, role or group filters skip system actions

Symptom: `no <op> executed` after adding a name, role or group filter, or a scheduled rule on a virtual folder that never does anything. Filesystem actions with source and target folders (or a source folder for source-only operations), IMAP with a target folder and folder-scoped retention run as `__system__`, which has no name, role or groups to match. Scope these rules with trigger and status filters only.

### 15. The backup chain cannot delete or move the backup file

Actions chained after Backup get list and download access only on the backups directory: attachments can read the dump, delete/rename/copy are refused. Clean old dumps with a separate folder-scoped retention on the backups folder.

### 16. File-processing actions fail when the transfer limit is reached

Symptom: Copy, Compress, Extract, PGP, ICAP, IMAP, or email/HTTP actions with attachments fail under load, the log shows `task admission denied, total limit reached: N/M`. While reading or writing files an action holds a slot of the global transfer limit (`max_total_transfers`, or 2 in limited license mode), shared with client transfers and counted per node; there is no queue. Size the limit for both, use Copy retries, add a failure action for alerting.

### 17. Microsoft IMAP OAuth2: `AUTHENTICATE failed` after a successful token refresh

Exchange Online checks that the account that authorized the OAuth flow can access the mailbox in the action's `Username`. Signing in with **Get** as an admin without Full Access on a shared mailbox gives a valid token that IMAP refuses. Grant Full Access to a delegate (`Add-MailboxPermission -Identity inbound@domain.com -User delegate@domain.com -AccessRights FullAccess`), revoke the old consent from My Apps, run **Get** again as the delegate.

## Authentication

### 18. OIDC login refused: the username claim carries no value

The login page shows `Invalid OpenID token`; the log reads `username field "preferred_username" not found, empty or not a string, claims fields: [...]`. `username_field` takes the bare claim name: quotes or spaces never match (they are stripped by `env.d` files and systemd `EnvironmentFile`, kept by Docker `--env-file` and compose `environment:`). A claim returned only by UserInfo needs `query_userinfo`, one behind a scope needs it in `scopes`. `debug` logs the full token.

## Access control and storage

### 19. Directory rename denied when the two paths carry different restrictions

*Refusal applies from v2.7.20260910.*

A directory rename carries its entries, so they are authorized against both paths. When a rename-restricting permission applies inside either tree, or a file pattern filter governs only one path, backends that rename a directory in one operation (local, SFTP) refuse it; S3, GCS and Azure Blob with `rename_mode: 1` check each entry as it moves. Move the contents, or define the same restrictions on both paths. A rename checks only the rename permissions of the two parents, plus `overwrite` to replace a file.

### 20. Role resource isolation: role-less resources disappear, cross-role references deny the login

With `resource_isolation`, role admins see only groups and folders carrying their role; an account whose group or folder has another effective role is refused at login (HTTP 409 on the REST API, not scored by the defender), and a cross-role name answers *does not exist*. Assign the role to the team's groups and folders first, check `GET /api/v2/roles/{name}/storage-compliance` (`reference` rows are the accounts the flag locks out), then enable it.

### 21. A restriction is reached through another spelling of its path

*Applies from v2.8.20261028.*

Only Windows local storage applies the settings of a path to every spelling that resolves to it (and refuses `~` short names and names ending with a dot or space). Every other storage matches the path as written, and wildcard permissions and Event Manager path conditions are text comparisons. Put differing settings on separate virtual folders, whose mount paths match exactly; on Linux use shares that keep names distinct. Docs: [access-control.md](https://raw.githubusercontent.com/sftpgo/docs/enterprise/docs/access-control.md#names-that-reach-the-same-entry).

### 22. Two accounts share one generated home directory

`Bob` and `bob` are distinct usernames in most providers but one directory on storage that ignores case, when the home comes from `users_base_dir`, a role base directory or a group `%username%` template; a username with `~` gets no generated home. With externally provisioned usernames set `naming_rules` to `6` or set `home_dir` explicitly; give each isolated role its own base directory.

### 23. Copy, move or action refused: the target is another name of the source

*Applies from v2.8.20261028.*

`source and target cannot be the same`, WebDAV `COPY`/`MOVE` 403, or a failing PGP/Compress/Extract with different paths: on local storage the target is the source through a case variant, a hard link or a symbolic link. A WebDAV `MOVE` changing only the case is refused on Windows local storage: use SFTP, FTP, the WebClient or the REST API.

### 24. Symbolic links: creation refused, sub-path mount reports an error

*Applies to v2.8.20261130 and later.*

Clients cannot create symbolic links (`symlink_mode` and `create_symlinks` have no effect). A local sub-path opens inside its folder, so a link on it leading outside the folder is refused (on SFTP folders, any link on the sub-path). Map the link's target as its own folder. Docs: [config-file.md](https://raw.githubusercontent.com/sftpgo/docs/enterprise/docs/config-file.md#symbolic-links-and-permissions).
