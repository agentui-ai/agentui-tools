---
name: agentui-ship-app
description: >-
    Create, edit, build and ship an AgentUI app end to end with the agentui CLI — from
    `project create` to a live URL. Use when the user wants a new hosted app, internal tool,
    dashboard, portal or prototype; when they want to change an existing AgentUI project
    (sync → edit → push → build); when they ask to deploy, publish, rebuild, or "make it live";
    or when they need serverless `/api` endpoints, app settings (login required, custom domain,
    home page), environments (staging vs production), secrets, or a shareable preview link;
    or when they ask whether the app is secure, or a push/build was refused with PUBLISH_BLOCKED.
---

# Ship an AgentUI app

## The mental model

A "project" in the CLI is one **workflow** on the platform (an `APP_V2` app). Its
components, pages, functions and entity schemas are server-side records. `sync` pulls
them down as plain files, `push` sends changes back, `build` makes them live.

**Push ≠ live.** A push only flags the app for a rebuild; the live app serves the
previous build until a rebuild runs. Close the gap deterministically with
`agentui build` (`--yes` on production) or `agentui project push --build`.

## Brand and project knowledge

When the workspace has a theme, the platform writes a **design package** into the app:
`brand.css` (the tokens, imported by the app) and `design/DESIGN.md` (the styling rules).
`sync` pulls them like any other file. Before styling a screen,
read `design/DESIGN.md` and use the classes it names; never paste colour values into
components. Also read `.agentui/WORKSPACE.md` (locale defaults, workspace instructions)
and `.agentui/PROJECT_KNOWLEDGE.md` (this app's standing requirements).

```bash
agentui design status --json               # current brand? which files did this app edit?
agentui design import <https-url|file> --save [--app]   # shadcn/tweakcn JSON or CSS → theme
agentui design sync --json                 # write the current brand into this app now
agentui design sync --force --yes          # also overwrite brand files this app edited
agentui project knowledge --json           # read Project Knowledge
agentui project knowledge --file notes.md  # replace it (--set "<text>", --clear)
```

Theme tokens in `brand.css` (`:root` / `.dark`) are rewritten on every theme change; rules
and custom variables you add there are kept. Change an app's colors with its theme, not by
editing token values. `design/DESIGN.md` is only rewritten if nobody edited it;
`design sync --force --yes` resets both files to the theme. `push --delete` never archives `brand.css` or `design/DESIGN.md`.

## New app

```bash
agentui project create --name "My App"      # creates the workflow AND scaffolds locally
cd my-app && cat AGENTS.md
```

Where it scaffolds: the current directory if empty, otherwise `./<project-name>`;
`--dir <path>` overrides, `--force` allows a non-empty directory, `--no-sync` creates
the project server-side only. `--workspace <id>` creates it in (and switches to)
another workspace.

Only `APP_V2` workflows can be created — legacy `APP`/`AUTOMATION`/`TOOL` types are
not executable end to end.

## Existing app

```bash
agentui workspace list && agentui workspace select <workspaceId>
agentui project list                  # the "Project ID" column IS the workflow id
mkdir my-project && cd my-project
agentui project sync <workflowId>     # pull it down
```

Cloned the repo from git and only missing the gitignored state files? Use
`agentui project init <workflowId>` — it writes `.agent.json` + `.agent-manifest.json`
and never touches your source files.

`sync` is 3-way-merge aware. If local edits would be overwritten it aborts and lists
the conflicts; re-run with `--theirs` (take server), `--ours` (keep local) or `--merge`
(write the server copy to `<path>.theirs` and leave your file alone).

## Project layout

```text
my-project/
├── .agent.json            # projectId (= workflow id), appId, environment  (gitignored)
├── .agent-manifest.json   # component ids, versions, codeHash per file     (gitignored)
├── AGENTS.md              # the platform's own build guide — READ IT
├── Layout.jsx             # optional app shell
├── components/*.jsx       # COMPONENT
├── pages/*.jsx            # PAGE        → routes
├── functions/*.jsx        # FUNCTION    → https://<app>/api/<name>
├── entities/*.json        # ENTITY      → real database tables
├── mcp/*.js               # custom MCP tools (see `agentui-mcp-tools`)
├── public/                # small text files served at the app root (robots.txt, sitemap.xml, verification files)
├── emails/*.html          # the app's own invite / password-reset / sign-in code emails
├── brand.css              # workspace brand tokens, generated — see "Brand and project knowledge"
├── design/DESIGN.md       # styling rules for this brand — generated
└── .agentui/              # WORKSPACE.md + PROJECT_KNOWLEDGE.md, refreshed by sync
```

`push` infers the component type from the directory and the name from the filename,
so creating `pages/Reports.jsx` creates a page called `Reports`.

`emails/<email>.<language>.html` (`invite`, `password-reset`, `mfa-code`) replaces the
email the platform sends the app's users. Plain HTML, the subject is the `<title>`,
values are `{{variables}}`. `agentui validate` and `push` refuse a file that breaks the
rules and say what to fix. For the format, run `agentui guide email-templates` and
`agentui skills info email-templates`; don't write it from memory. Never delete
`.agent.json` / `.agent-manifest.json` — they map local files back to server records.

Those four directories are the *typed* ones, not the whole story: the CLI walks the
entire tree, so shared code in `utils/`, `hooks/`, `context/` and nested paths like
`components/ui/Button.jsx` is pushed verbatim and `import … from "../utils/foo"`
resolves at build time. Anything outside a typed directory defaults to `COMPONENT`. The
project root's `index.html` ships too, but only when Custom index.html is enabled for
the project.

`public/` is the one folder of non-code files that ships: `.txt`, `.xml`, `.json`,
`.html` and `.webmanifest` files up to 256 KB, each served verbatim at the app root
(`public/robots.txt` → `/robots.txt`). Images, video, fonts and PDFs in `public/` are
never pushed — push lists them under "won't be pushed"; they belong in file storage
(`agentui-app-files`). `public/manifest.json` is merged over the generated
manifest instead of replacing it (`start_url`, `scope`, `display`, `id` are
refused). Published apps already serve a generated `sitemap.xml`,
`robots.txt` and `llms.txt`, so don't write one unless the user wants to change it:
`agentui skills info seo-public-files`.

**Before writing app code**, read `AGENTS.md` and pull the conventions from the
platform: `agentui skills list`, `agentui skills info <name>`,
`agentui packages list` (what you may import at runtime), `agentui guide new-project`.
Confirm the instructions are current with `agentui project instructions --check`.

## Edit → ship loop

```bash
agentui validate --all                 # the platform's own validator, server-side
agentui project push --dry-run         # exactly what would change
agentui project push --yes --build     # ship + rebuild + wait until live
agentui env status                     # this environment's URL + whether its build is fresh
```

`push` flags worth knowing:

- `--dry-run` — plan only, never changes server state (exempt from the prod guardrail).
- `--delete` — also delete components whose local files are gone. Off by default.
- `--yes` — required to push to production. **Ask the user before passing it.**
- `--build` / `--build-timeout <s>` — rebuild and wait (default 300s).
- `--no-create` — don't auto-create components for new local files.
- `--publish-anyway` — only after a `PUBLISH_BLOCKED` refusal (workspaces that block risky
  changes) and only on the person's explicit decision (see "App Security" below). Never pass
  it on your own. By default risky changes go live with `securityWarnings` instead.

The CLI packs operations into batches (50 ops / 1 MB each) and sends them in sequence,
so a large change does not need splitting by hand. Batches fail independently: read
`failed` in the result, not the exit code.

`agentui deploy` is `push` with a validation pass in front and deletions off: it
creates and updates, never deletes. Use it when you want the validator to gate the
ship; use `push` when you also need `--delete`. Neither one rebuilds — see below.

`agentui build` triggers the same rebuild the app's loading page does and waits for it.
**Building production needs `--yes`** — the same guardrail as `push`, because the build
is what actually puts the code in front of users. `--force` rebuilds from scratch,
`--no-wait` returns immediately, `--environment <name>` targets one environment. If the
build is already current it exits 0 with `upToDate: true`.

If the build half of `push --yes --build` fails, **do not just re-run the push** — with
the code already sent it reports "Nothing to push" and never rebuilds. Run
`agentui build --yes` on its own.

## App Security: check before it goes live

The platform checks each app for problems a person would not want live: tables anyone on
the internet can read or change, private data shown to the wrong people, private keys in
code the browser downloads. Run the check, fix what it finds, then ship.

```bash
agentui security scan --json                       # check the active environment, wait ≤25 s
agentui security scan --environment staging --json
agentui security fix <id> [<id>…] --yes --json     # one-click fixes; --yes needed on production
agentui security ignore <id> --reason intended --json
agentui security ignore <id> --reason later --for 30d --json
agentui security ignore <id> --reason other --note "why" --for forever --json
```

- `scan` **exits 0 even when it finds problems.** Read `valid`: `valid: false` means there
  is something to fix (`status` is `fixNow` or `check`), same rule as `agentui validate`.
  Exit 1 means the command itself failed: `{ ok:false, code }` with `NOT_AUTHENTICATED`,
  `NO_PROJECT`, `RATE_LIMITED` (5 checks a minute per app), `APP_NOT_BUILT`,
  `ENVIRONMENT_NOT_FOUND`. `pending: true` = still running; run `scan` again (it joins the
  running check instead of starting a second one).
- Each finding has `title`, `whatCouldHappen`, `level` (`fixNow` / `shouldFix` /
  `goodToKnow`), `fixKind`, `blocksPublish` and `fixLink`. Explain findings to the person
  with `title` + `whatCouldHappen` in plain words and give them the `fixLink`; the id is
  `fingerprint` (pass it to `fix` / `ignore`).
- `fix` applies only the one-click fixes (`fixKind: "free"`); the rest come back in
  `skipped` with a reason — fix those in the code. Production needs `--yes`
  (`PRODUCTION_REQUIRES_YES` without it) and changes who can see or change live data, so
  ask the person first. `SCAN_OUT_OF_DATE` = the app changed since the check: `scan`, then
  `fix`. `--environment <name>` targets another environment.
- `ignore` needs `--reason` (`intended` | `later` | `wrong` | `other`; `other` needs
  `--note`), optional `--for 7d|30d|forever`. Ignoring is the person's call, not yours, and
  it never lets a change through the publish block.

- A finding with `proof: "production"` is not a guess: real traffic did it (visitors who
  aren't signed in spending the app's credits, adding or deleting records, running a
  backend function that writes, or one visitor copying a table). `proofCount` and
  `proofWindow` (`today` / `7d`) say how much. Treat it as the first thing to fix, and say
  so to the person. These also print before every CLI command as notifications.
- The check also covers sign-in settings, the code libraries backend functions import
  (`npm:` / `esm.sh` with an exact version; a fix bumps the version), and whether other
  sites may show the app inside their page. That last one is `goodToKnow` and never part
  of the risk count.

For what each check means and how to write access rules that pass, read the live sources:
`agentui guide security`, `agentui skills info entity-rls`, and the project's `AGENTS.md`.

### Risky changes to the live app: warnings, and `PUBLISH_BLOCKED`

Every write that changes the live app — `project push`, `deploy`, `build`, `env promote`
into production, `project settings set` (e.g. turning sign-in off) — is checked. A risky
change is one that puts a private key in the browser's code, or lets anyone on the internet
change a table (or read private data) of a public app.

**By default the change goes live, with a warning.** The command exits 0; `push` and
`deploy` print one line per problem with its fix link (under `--json`: a `securityWarnings`
list, same items as `blocking` below), and the owner gets a notification, which the CLI
prints before later commands in the project (`agentui notifications`). Don't treat exit 0 as
"all good": read `securityWarnings`, tell the person what went live, and fix it — run
`agentui security scan` to see every problem and `agentui security fix` for the one-click ones.

**Refusal happens only when the workspace (Enterprise) has "Block risky changes to live
apps" on.** Then the change is refused, **nothing is written**, and the command exits 1 with:

```json
{ "ok": false, "code": "PUBLISH_BLOCKED", "error": "…", "blocking": [ … ], "fixLink": "agentui://…", "overrideAllowed": true }
```

What to do: fix the cause (move the key into a backend function, tighten the table's rule
— `agentui security scan` lists it), then run the same command again. `--publish-anyway`
(on `project push`, `deploy`, `build`, `env promote`, `project settings set`) ships it
regardless and is recorded against the person's account. **An AI agent must never pass
`--publish-anyway` on its own** — show the person the `error` and `fixLink`, and use it only
when they explicitly decide to publish anyway. Other codes: `PUBLISH_BLOCKED_BY_POLICY`
(only a workspace admin may publish anyway — `overrideAllowed: false`),
`SECURITY_CHECK_PENDING` (the check hasn't finished — retry in a moment),
`SECURITY_CHECK_TOO_LARGE` (push in smaller parts, or to a test environment and promote).

## Backend endpoints

```bash
agentui functions list
agentui functions invoke sendEmail --data '{"to":"a@b.c"}'
agentui functions logs <stepId>
agentui functions stats
```

`invoke` calls the deployed function the way a browser or webhook does
(`POST https://<app-domain>/api/<name>`). It **refuses to run when the app has unbuilt
changes** — run `agentui build --yes` first, or pass `--allow-stale` deliberately.

## Settings, environments, secrets

```bash
agentui project settings                              # every toggle the platform exposes
agentui project settings set requiresLogin false
agentui project settings set customDomain app.acme.com
agentui project settings set homePagePath Reports     # or pages/Reports.jsx; "none" to unpin
agentui project settings set googleLoginEnabled true  # "Continue with Google" on the login page
agentui project settings set microsoftLoginEnabled true
agentui project settings set securityHeaders '{"embedding":"none"}'       # no other site may show the app in a frame
agentui project settings set securityHeaders '{"embedding":"allowlist","allowedOrigins":["https://acme.com"]}'
agentui project settings set anonDailyCeiling 500     # built-in service calls a day from visitors who aren't signed in; "null" = default
```

`securityHeaders` and `anonDailyCeiling` are App Security settings: they show in their own
"App Security" block of `agentui project settings` (`security` under `--json`), apply
without a rebuild, and the builder's preview always keeps working. Ask the person before
setting `embedding` to `none`: an app embedded on their own site would stop showing there
(use `allowlist` with that site instead).

One key per invocation. Settings baked into the build only take effect on the next
**rebuild** — `agentui build` (`--yes` on production). `agentui deploy` will not do it
for you: with no code changes it exits immediately with "Nothing to deploy". Toggles include `requiresLogin`, `allowSelfSignup`, `ssoEnabled`,
`mfaEnabled`, `isFunctionAPIEnabled`, `isInstallableWebApp`, `isOfflineEnabled`,
`isCustomIndexHtmlEnabled`, `customDomain`, `googleLoginEnabled`, `microsoftLoginEnabled`.

**Sign in with Google / Microsoft is a setting, not code.** When a user asks for
Google or Microsoft login for their app's users, flip `googleLoginEnabled` /
`microsoftLoginEnabled` — do not write an OAuth flow, add a provider SDK or ask for
client IDs. The app's built-in login page then shows the button; these two take
effect **without a rebuild**. Apps created before 2026-11-17 start with both off,
newer apps with both on. Who gets in is unchanged: people already in the app's
Users list sign in with that account; a new person gets an account only when
`allowSelfSignup` is also on. An app with a **custom** login page does not get
the buttons automatically: tell the user, and have them ask the AI in the web
app's builder chat to add the buttons to that page.
The CLI has no command for a workspace's own Google / Microsoft credentials: an
admin adds those in the web app (Account Settings > SSO, Team plan).

Each environment is an **independent deploy with its own separate database**:

```bash
agentui env list
agentui env create staging
agentui env use staging
agentui env status                      # built / stale / building, served version
agentui env promote staging production --yes
```

Secrets: names and descriptions are visible, **values never leave the server**.

```bash
agentui secrets list
agentui secrets request STRIPE_API_KEY --description "Live key" --stdin   # value via stdin
```

When the value is the user's to supply and you should never see it, record the need
instead of asking for it:

```bash
agentui secrets request STRIPE_API_KEY --needed --description "Live key"
```

That registers the requirement and returns a link the user opens to fill it in from the
app's Secrets panel. Prefer it over asking for a key in chat.

**You cannot change the value of a secret that already exists.** `secrets request` with a
value for an existing name exits non-zero with `SECRET_EXISTS_VALUE_UNCHANGED` and writes
nothing — production's value is company-wide, so other apps may be using it. Rotating a
key (say, read-only → read-write) is the user's job: send them
`https://app.agentui.ai/dl?ns=platform&intent=provide-secret&name=<NAME>&projectId=<projectId>`, or tell them they can run `agentui secrets set <NAME>` themselves (it
asks before changing a secret other projects share). Never run that command for them.

Names are `UPPER_SNAKE_CASE`, 1–64 chars, values capped at 8 KB. Prefer `--stdin` or the
interactive prompt over `--value` so the secret stays out of shell history. **Scope is
this one workflow** — a sibling automation in the same app does not inherit the grant
(see ``agentui-automations``).

## Sharing it with the user

```bash
agentui project open                      # the editor, in the browser
agentui project open --preview --print    # the PRODUCTION app URL (see the warning below)
agentui open                              # what the project needs from a person, with links
agentui open setting ssoEnabled           # a link to one place in the web app (see below)
agentui project link                      # pre-authed LOGIN link to the preview, 7 days
agentui project link --scope iframe       # 1 hour, for embedding
agentui project icon logo.png --yes       # app icon → all PWA sizes + rebuild
```

`project open --preview` resolves the project's production/custom domain — it does not
consult `agentui env current`. **After building a non-production environment, do not
hand the user that URL**: take `previewUrl` from the `--build` output, or the
environment's own URL from `agentui env status`.

`agentui open <target> [value]` is how you point the user at a place in the web app —
a table, a setting, a panel, the box for a missing secret. Run `agentui open` alone for
the targets; an unknown table or setting is refused with the valid values.

A `project link` is a login token, not a pointer: anyone holding it acts as the user in
that workflow until it expires — hand it over only on a channel the user chose.

## Blueprints

`agentui blueprints list` / `info <id>` / `create <id>` — start from a starter template
instead of an empty app when one matches what the user asked for.
