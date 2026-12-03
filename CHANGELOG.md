# Changelog

## Unreleased

- Needs CLI 0.19.0 for `agentui security` and `--publish-anyway`.
- `agentui-app-data`: permissions are the `"rls"` key in each entity file, applied on
  `push` (the section still said rules are only proposed). When `data security` warns
  that another app uses the same database, the rules apply to this app's users only.
- `agentui-app-data`: optional `"sensitivity": "public" | "internal" | "private"` in
  `entities/<Name>.json` tells the security check what a table holds; any other value is
  an error in `agentui validate` and is refused on push.
- `agentui-ship-app`: two App Security settings, `securityHeaders` (who may show the app
  inside their page) and `anonDailyCeiling` (daily built-in service calls from visitors
  who aren't signed in), in their own `security` block of `project settings`. Findings
  with `proof: "production"` come from real traffic and go first. The check now also
  covers sign-in settings, backend function libraries and framing.

- `agentui-ship-app`: App Security. `agentui security scan | fix | ignore` (scan exits 0
  with `valid: false` when it finds problems), and what a `PUBLISH_BLOCKED` refusal of
  push / deploy / build / env promote / settings set means: fix first; `--publish-anyway`
  only on the person's explicit decision, never on the assistant's own. By default a risky
  change goes live with `securityWarnings` and an owner notification; `PUBLISH_BLOCKED`
  only when an Enterprise workspace turns on "Block risky changes to live apps".
- `agentui-ship-app` / `agentui-platform`: the new `emails/` folder. Files named
  `emails/<email>.<language>.html` replace an app's invite, password-reset and sign-in
  code emails. `push` and `sync` handle them, and `validate` checks them locally.
  Guide topic: `email-templates`.
- `agentui-ship-app`: two new project settings, `googleLoginEnabled` and
  `microsoftLoginEnabled` ("Continue with Google / Microsoft" for an app's own
  users). They are switches, not code, and apply without a rebuild.

## 0.3.2

- `agentui-ship-app`: the project's `public/` folder ships small text files
  (robots.txt, sitemap.xml, llms.txt, verification files, `.webmanifest`,
  `.json`) served at the app root; `public/manifest.json` is merged over the
  generated manifest. Published apps already serve a generated sitemap.xml,
  robots.txt and llms.txt. Needs CLI 0.17.2.
- `agentui-app-files`: images, video and other media the app shows go to file
  storage, never `public/`.

## 0.3.1

- Listing: the description now leads with what the plugin does (deploy and host apps
  through the agentui CLI), and the Cursor category is `infrastructure`.
- `agentui-mcp-tools`: documents the optional `openWorldHint` annotation.

## 0.3.0

- Windows installs without npm: `irm https://cdn.agentui.ai/cli/install.ps1 | iex`
  (the assistant runs it; `agentui` works on the next line) or the double-click
  `AgentUI-Setup.exe`. npm stays the route on macOS and Linux.
- `agentui update` updates a Windows install; npm installs still update with npm.
- Login: the email-code relay is spelled out as the assistant's job — ask for the
  email, run step 1, ask the user to paste the code, run step 2.
- `agentui open <target> [value]`: a link to the right place in the web app for this
  project (a table, a setting, a panel, a missing secret, an integration's connect
  screen), checked by the platform. `agentui open` alone lists targets and what the
  project is waiting on. Replaces "go to the dashboard" and hand-built `/dl` links.
- `agentui project link` is described as what it is: a preview login token.
- `agentui files delete` takes many ids and reports `deleted` / `notFound` / `failed`;
  it exits 1 if anything was not deleted.
- `agentui files list` filters: `--category`, `--since`, `--before`, `--min-size`,
  `--max-size`, `--visibility`, `--sort`, `--order`.

## 0.2.0

Catches up with `@agentuiai/cli` through 2026-09-27.

- Entities are `entities/<Name>.json`. The old `entities/<Name>.schema.json` files are
  table dumps an older `sync` wrote; `push` ignores them and `sync` deletes them.
- Brand and project knowledge: `agentui design` (status, import, sync), `brand.css`,
  `design/DESIGN.md`, `.agentui/WORKSPACE.md`, `agentui project knowledge`.
- Workspace skills: `custom/<name>` in `agentui skills list`, and `skills pull` / `push`
  to edit them as files.
- Automation steps can be a script with `return` or a module with `export default`;
  a pull backs up an untracked file it overwrites to `<file>.orig`.
- `agentui agent-skill` noted for users running the CLI without this plugin.

## 0.1.0

First release. Eight model-invoked skills covering the `@agentuiai/cli` surface:
app creation and shipping, hosted data and row-level security, workspace file storage,
custom and standalone MCP servers, integrations, automations, and troubleshooting.

Ships manifests for Cursor, Claude Code and the Agent Plugins format over one shared
`skills/` folder, plus a Claude Code `SessionStart` hook that recognises a synced
AgentUI project.
