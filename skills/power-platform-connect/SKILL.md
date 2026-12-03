---
name: power-platform-connect
description: Discover Dataverse environments with approved PAC context, choose one or more saved connections or enter an unlisted environment URL, and coordinate reusable CLI/MCP sessions with separate target and sign-in approvals. Add connections on later runs without replacing working profiles or copying tokens.
---

# Power Platform connection onboarding

Use after the local prerequisite/plugin setup when the user asks to connect,
sign in, remember an environment, switch an existing connection, or diagnose
repeated login prompts. This is an **agent-guided skill**, not an unattended
login script. Read the public setup repository's
[README](https://github.com/danieag/power-platform-cmr-setup/blob/main/README.md)
and [AGENTS.md](https://github.com/danieag/power-platform-cmr-setup/blob/main/AGENTS.md)
first. This skill can be installed standalone in a personal skills directory;
its source checkout is not necessarily the current working directory.

When the user started the complete guided flow, the bundled
`power-platform-setup` entry skill reads this file after the prerequisite and
plugin stages. Continue in that conversation if required capabilities are
available; a personal skill copy or a second user prompt is not required. Reopen the host
after prerequisite PATH changes, and use a clear pause/resume handoff if plugin
or MCP discovery needs a reload. None of the earlier installation/marketplace/
plugin approvals authorize this skill's authentication or configuration work.

The desired result is **one guided onboarding, then secure session reuse**.
It is not one shared token or a guarantee of no future MFA. Azure CLI, PAC,
Dataverse CLI, and Copilot Studio MCP can have separate authentication clients
and caches. Front-load only the sign-ins actually required; skip working ones.

## 1. Choose environments and confirm the approval boundary

The default guided sequence is **reuse/sign in with PAC > `pac env list` >
show environment names and URLs > choose one or more > set up only those
connections**. Do not start Dataverse CLI/MCP sign-ins before this choice just
to discover environments. A healthy existing PAC session needs no new login.
PAC discovery does not require installing Dataverse CLI, Python/SDK or an MCP
server, or signing into Azure; defer those choices until targets/tools are selected.

### Always offer discovery, saved connections, and a manual URL

On every run, including an already configured machine, offer:

- **Discover environments** using an approved PAC account/profile context.
- **Reuse a saved connection**, after permission to inspect the relevant private
  local binding/profile metadata.
- **Add another existing environment by URL**, whether or not discovery or a
  local saved-connection list contains it.

Do not treat "already connected" as a reason to ignore a request to add another
environment. "Add environment" here means **save a connection to an existing
environment**, not create/provision a Power Platform environment or register it
with a tenant. Manual entry remains available with zero results, partial
results, discovery failures, and previously saved connections.

### Discover with a confirmed PAC context, not an arbitrary active profile

First confirm the actual host, work sign-in account, and permission to inspect
local PAC profile/binding metadata (**do not** ask the user to hunt for a
Tenant ID in Microsoft Entra admin center up front—when PAC signs in or
inspects an existing profile, `pac auth who` returns the exact `Tenant Id`,
`Environment Id`, and `Organization Id` automatically). Complete step 2's
local prerequisite check before invoking PAC; missing tooling does not grant
installation consent. Ask one question at a time using the help below. Use only
supported profile commands, not token files or cache decoding:

```powershell
pac auth list
pac auth who
```

These are local profile checks, not proof of live access. Profile names alone
are insufficient. Before any profile switch, sign-in or live discovery request,
show and confirm the account, discovered tenant (if present in local metadata)
and **exact environment URL bound to the proposed existing discovery profile**.
Treat that environment as the explicitly approved discovery context, not an
automatically selected persistent target. If metadata cannot establish the
match, confirm the candidate with the user and obtain approval for a bounded
identity check before discovery. Stop on an identity/tenant/URL mismatch; never
silently use the default profile.

Ask permission for the specific discovery operation: list Dataverse environment
names/URLs through PAC under that confirmed context. It is an **authenticated
live metadata read**, not part of offline `Setup.cmd -CheckOnly`. Profile
selection, a needed sign-in/renewal, and discovery each need the corresponding
approval; do not make a network request just to populate an initial form.
Select an existing profile only with the user's approval, using the supported
`pac auth select` command, and recheck its metadata before listing.

After those approvals, use:

```powershell
pac env list
```

Microsoft documents this as Global Discovery Service discovery of **Dataverse
environments**. `pac org list` is a supported older alias; prefer `pac env list`.
Do not use `pac admin list`, change an environment, create one, or silently
fall back to Azure/other tenant-enumeration mechanisms. Do not invent a
`--tenant` or `--json` option for `pac env list`; check the installed version's
supported help/output and every exit code.

If there is **no matching authenticated PAC profile**, explain that live
discovery needs an approved sign-in. Confirm one existing environment URL as
the initial sign-in context together with the user's expected work sign-in
email (no upfront Tenant ID lookup is needed—`pac auth create --environment
<url>` does not require `--tenant` for interactive user sign-in), then approve
and perform only its PAC setup/sign-in through step 4, using a transient
confirmed plan rather than saving a binding for an unselected target.
Immediately after PAC sign-in succeeds, read `Tenant Id`, `User`,
`Environment Id`, and `Organization Id` from `pac auth who` and confirm them
with the user. Return to `pac env list` and the environment selection; the
initial context is not automatically a selected saved connection. Manual URL
setup without discovery is also always available. Do not run bare `pac auth
create`, which can choose a default environment, or bootstrap into an unknown
tenant just to obtain a list. A missing PAC CLI needs separate installation
approval; discovery does not authorize installing it.

Display a concise selection list with returned environment names and exact
URLs; include IDs only when the output explicitly identifies what they mean.
Show "already saved" only for an approved local binding with matching
account/tenant/URL. Do not treat cached profile presence, a discovery row, an
Organization ID or a friendly display name as full access verification.
Avoid publishing raw discovery/profile output or writing it into the repo.

Describe results as **environments returned by discovery in this context**,
not a guaranteed complete list across every tenant or every Power Platform
environment. Visibility, permissions, environment provisioning and service
availability can affect the result. Do not assign the confirmed tenant to a
row whose tenant is unknown; confirm it before onboarding. A different
directory requires its own context and approvals, not an automatic switch.

Ask which **one or more** environments the user wants saved connections for.
Use multi-select if supported, otherwise accept a numbered list. Always
include **Enter another environment URL** and **None / finish**. Resolve
duplicate display names by their exact URLs, then confirm the selected
account/tenant/URL mapping and tools before any target-specific changes.
An empty result or a failed discovery is not permission to invent targets,
declare that the user has no access, or disable manual entry.
If no targets are selected, create no further bindings/MCP definitions and
leave any earlier approved PAC sign-in/profile intact; do not delete it to
simulate rolling back discovery.

For manual entry, validate the existing environment's HTTPS origin and
confirm its account/tenant just as for discovered targets. An absent discovery
row or local registration does not bar setup, but neither proves access.
Reachability, identity and permissions still need approved verification.

### Ask in everyday language

Guide the user **one question at a time**, not through a six-question technical
form. Explain why each answer is needed and give a clearly fictional example.
Use details already supplied; do not make the user repeat them. Do not say
"per the skill" or expose implementation terms such as "exact HTTPS origin,"
"tenant GUID," "UPN," or "surfaces" without explaining them.

Use the following wording/help when a detail is missing:

| Detail | Plain-language question and explanation |
|---|---|
| Agent app | "Which app are you using for this connection?" Offer Copilot desktop, Copilot CLI, GitHub Copilot in VS Code, or Claude Code when it is not already clear. This determines where the connection is saved; VS Code and CLI are not interchangeable hosts. |
| Environment URL | For manual entry: "What is the web address of the existing Power Apps / Dataverse environment you want to connect to? For example, `https://yourorg.crm4.dynamics.com`." For discovery, let the user select returned URLs instead of typing them again. Explain that this is the environment's address, not `make.powerapps.com` or a link to a particular app/page. Help them find **Environment URL** in Power Platform admin center; the fictional example is not a target to use. |
| Sign-in email | "Which work or school email address do you use to sign in to that environment? For example, `alex@example.com`." Explain **UPN = sign-in username**, usually the work email address, but use the actual Microsoft sign-in name if their mailbox address differs. Never ask for a password. |
| Tenant ID *(auto-detected — do NOT ask up front)* | **Do not ask the user to look up a Tenant ID before signing in**—many makers do not have access to Microsoft Entra admin center. When PAC CLI is used, sign into PAC with the confirmed Environment URL and email first, then read **`Tenant Id`** automatically from **`pac auth who`** and show it to the user for quick confirmation (then pass that verified Tenant ID into `az login --tenant ...` and `<alias>.json`). When PAC is not used, either (a) with approval, read `login.microsoftonline.com/<tenantId>` from the unauthenticated `WWW-Authenticate` header of `<environmentUrl>/api/data/v9.2/` and confirm it, or (b) run approved interactive `az login --allow-no-subscriptions` and read `tenantId` from `az account show`. **Only as a fallback** (e.g. guest tenant without PAC, or if automatic detection fails) ask: *"What is the Tenant ID of the Microsoft organization that owns those environments? Find it in **Microsoft Entra admin center > Entra ID > Overview > Properties > Tenant ID** (after selecting the owning directory), or ask your IT admin."* Explain that Tenant ID (Directory ID, like `11111111-2222-3333-4444-555555555555`) is **not** an Azure Subscription ID, PPAC Environment ID, or Dataverse Organization ID. |
| Connection nickname | "What short name would you like to give this saved connection? For example, `my-demo-environment`." Explain that this **alias** is a local label so the agent can find the right saved setup later; it does **not** create or rename a Power Platform environment. Use lowercase letters, digits and hyphens, start with a letter, and keep it at most 30 characters. Suggest an alias and ask for confirmation rather than making it look like an ID the user must find. |
| Tools to connect | "Which tools would you like to connect?" Explain the selected choices: **PAC CLI** for Power Platform environment discovery, solutions, and deployment; **Azure CLI** for Azure-dependent plugin workflows; **Dataverse CLI** *(optional — asked before Dataverse MCP; skip anytime and set up later)* for headless `dataverse` commands and the local stdio MCP proxy; **Dataverse MCP** for Dataverse tables, schema, queries, and records directly in chat (uses the local CLI stdio proxy if Dataverse CLI was installed/signed in, or Direct HTTP `<environmentUrl>/api/mcp` on GitHub Copilot if Dataverse CLI was skipped); **Power Automate FlowAgent MCP** *(when the `power-automate` plugin is installed)* to build, run, and debug cloud flows using your Azure CLI sign-in; **Copilot Studio MCP** for Copilot Studio tools in chat. Do not silently select everything or label a choice "install via npm" before checking whether it is missing. |
| Sign-in method *(only when a new sign-in is needed)* | "How would you like to sign in to your Microsoft work account?" Offer **(1) Browser / Windows sign-in (OAuth — recommended):** opens your browser or Windows account picker so you can click your work account—works with corporate Conditional Access policies that block device codes; and **(2) Device code (`microsoft.com/devicelogin`):** displays a short one-time code to paste into a specific browser/Edge profile (useful if you juggle multiple tenant profiles and your organization permits device codes). Ask **once** right before the first needed CLI login (skip if existing sessions already work) and reuse that choice across `pac`, `dataverse`, and `az`. |

**Tenant ID is not Subscription ID.** An Azure subscription organizes/bills
Azure resources and has a different ID. Do not ask for a subscription ID during
this ordinary Power Platform connection flow, even if Azure CLI is selected.
Use the tenant-scoped `--allow-no-subscriptions` flow below. Ask about a
subscription only for a separately requested Azure-resource task that needs it.

Include each field's explanation and example **in the question/help text shown
to the user**, not just in a separate chat summary or a link they may not open.
Offer "Help me find it" when the user does not know a value.

If the user pastes Power Platform admin center **environment details**, use the
supplied **Environment URL** without re-asking; remember that **Organization ID**
and **Environment ID** are not the Tenant ID, and `"Trial (subscription-based)"`
is not an Azure Subscription ID. Do **not** pause to send them into Entra admin
center for a Tenant ID when PAC sign-in (or an approved URL header / `az login`
check) can detect and confirm it automatically. Only if manual Tenant ID entry
is genuinely needed as a fallback, guide them to **Microsoft Entra admin center
> Entra ID > Overview > Properties > Tenant ID** (or their IT admin—see
[Microsoft's tenant ID guide](https://learn.microsoft.com/en-us/entra/fundamentals/how-to-find-tenant)).
Do not log in, enumerate tenants, or query the environment before the user has
approved that step. Do not guess or swap in a subscription ID when the tenant
is unknown.

**Do not ask for permission to install software as one of these initial
questions.** First collect/confirm the discovery context or connection targets
and requested tools, then inspect
the local installation as described in step 2. Ask about an additional package
only when there is evidence that it is needed and missing, or that a separately
approved upgrade is required. Configuration/sign-in approvals remain separate.

### Confirm the technical target before acting

For the discovery step, establish and approve its exact profile context as
described above. For **each selected or manually entered connection target**,
before authentication, profile selection, installation or configuration writes,
establish:

- The actual local host: Copilot desktop app, Copilot CLI, VS Code or Claude Code.
- An existing Dataverse environment's exact HTTPS origin URL.
  Do not default to the active CLI profile, an example, a demo target, or a
  partially matched environment name. Reject credentials, query strings, and
  fragments in the URL. This Windows recipe targets the public Microsoft cloud;
  other clouds need their current official endpoint/authentication instructions.
- The expected work-account identity (email/UPN) and a short local connection
  alias matching `^[a-z][a-z0-9-]{0,29}$` (also safe for PAC's 30-character
  profile name). **Tenant ID** is captured automatically from `pac auth who`
  (or approved header / `az account show` discovery when PAC is not used) and
  confirmed with the user before saving `<alias>.json` or signing into Azure
  CLI.
- Which surfaces the user wants: PAC CLI, Azure CLI, Dataverse MCP (Direct HTTP
  default on Copilot), optional Dataverse CLI / Python SDK, Power Automate
  FlowAgent MCP (when `power-automate` is installed), and/or Copilot Studio MCP.

Collect missing details one question at a time. Show the proposed target,
account, surfaces, and local changes, then obtain explicit approval to sign in,
select/create named profiles, save private connection metadata, register the
requested MCP definition, and perform minimal **read-only identity checks**.
Installation approval is separate. Discovery approval does not authorize
persistent setup for every returned environment. An existing alias is a
candidate, not consent to its tenant or proof that cached authentication is valid.

For "status only" requests, inspect only approved local configuration/profile
metadata. Do not sign in, switch profiles, acquire tokens, launch servers, or
query an environment. State that local configuration does not prove live access.
The installer's `-CheckOnly` remains offline and does none of this onboarding.

For a test or rehearsal without an approved live target, use the repository's
isolated tests and instruction review only; do not run the authentication
examples against whatever account is already active. Installing this skill in
a temporary folder does not isolate PAC/Dataverse profiles, Windows account
brokers, or MCP servers under the same Windows user. Track explicitly approved
test additions and stop before removing anything not created by that test.
Never use broad logout/cache deletion as "cleanup."

No automatic environment creation, service principal, app registration, admin
consent, role grant, MCP allowlist change, connector creation, or cloud resource
write is part of this flow. A consent/403/policy blocker must be reported for a
separately approved admin action, not silently "fixed."

## 2. Check installed tools & plugins; gate surfaces cleanly

This skill is the **workstation-level connection router**—it works **with or
without** the `dataverse` plugin installed (unlike Microsoft's `dv-connect`,
which initializes a Python/`.env` coding workspace and does not configure Azure
CLI). Locate the reviewed, extracted setup repository and run an offline
`.\Setup.cmd -CheckOnly` (adding `-Prerequisites "<ids>"` or `-Plugins "<ids>"
-Prerequisites FromPlugins` when the user chose a selective setup) **from that
folder** first. If unavailable, ask where it was extracted or obtain and review
the full official source before running it; do not assume the script exists in
the current project or download a random launcher.

Before proposing connection tools to the user, check which prerequisites and
plugins are **actually installed** and gate each surface accordingly:

| Connection surface | Local prerequisite & plugin check | What to do when missing |
|---|---|---|
| **PAC CLI (`pac`)** | Check `pac` (`> 2.10.0`) from `-CheckOnly`. Needed by `model-apps`, `power-pages`, `pcf`, `power-apps-mobile-extension`, `mcp-apps`, and `dataverse`. | If intentionally omitted (for example `power-automate`, `process-intelligence`, `canvas-apps`, or `code-apps-preview`), **skip PAC** and use manual environment URL entry where needed; otherwise ask separate prerequisite install approval (`-Prerequisites "dotnet,pac"`). |
| **Azure CLI (`az`)** | Check `az` from `-CheckOnly`. Needed by `model-apps`, `power-pages`, `power-automate`, `process-intelligence`, `pcf`, `mobile-app`, and `dataverse`. | Do **not** skip Azure CLI merely because `dataverse` was not selected! If `az` is installed and relevant to their chosen plugins, offer tenant-isolated Azure CLI sign-in (`AZURE_CONFIG_DIR`). If `az` is missing and needed, ask separate prerequisite install approval (`-Prerequisites "azure"`), or skip Azure CLI if unneeded. |
| **Dataverse CLI (`@microsoft/dataverse`) *(optional — asked before `dataverse-<alias>` MCP)*** | Check only when the user wants Dataverse MCP/CLI and no working Dataverse MCP is already signed in for this environment (and Node/npm is `[READY]`). Required for Dataverse MCP on **Claude Code**; **optional** on **GitHub Copilot** (recommended on Copilot desktop app when Direct HTTP OAuth is unavailable, or for CLI/Python SDK reuse). | Ask cleanly **before** registering `dataverse-<alias>` MCP: **"Install / sign in to Dataverse CLI (`@microsoft/dataverse`) (Yes — uses local stdio MCP proxy) or Skip (optional, can be set up later — uses Direct HTTP MCP on Copilot)?"** Never force it; if installation or sign-in fails (for example due to missing tenant admin consent for Entra app `0c412cc3-0dd6-449b-987f-05b053db9457`), tell the user it is optional and can be set up later, fall back to Direct HTTP (on Copilot) or skip Dataverse MCP, and continue to Step 6. |
| **Dataverse MCP (`dataverse-<alias>`)** | Check whether the **`dataverse` plugin** is installed in the chosen host (via CLI `plugin list --json`, read-only host plugin inspection, or user confirmation on `CopilotApp`/VS Code) and whether a Dataverse MCP server for this environment is already signed in. | Register **right after** the optional Dataverse CLI step using the matching transport: **local stdio proxy** (`type: "local"`) if Dataverse CLI was installed & signed in, or **Direct HTTP** (`<environmentUrl>/api/mcp`) on GitHub Copilot if Dataverse CLI was skipped (on Claude Code, skip Dataverse MCP if Dataverse CLI was skipped). If the `dataverse` plugin is not installed, let the user cleanly skip Dataverse MCP, register Direct HTTP anyway (on Copilot), or install the `dataverse` plugin first. |
| **Power Automate FlowAgent MCP (`flowagent`)** | Check whether the **`power-automate` plugin** is installed or `flowagent` MCP tools (`whoami`, `doctor`, `get_current_env`) are visible in the host (bundled offline inside the plugin at `server\mcp.mjs`; no npm install required). | If installed/visible: **always include FlowAgent MCP** in Step 6—verify identity & Flow token access via FlowAgent's read-only `whoami`/`doctor` and link `"flowagent"` into `<alias>.json` before finishing! When `azureConfigDir` is default `%USERPROFILE%\.azure`, the plugin's bundled `flowagent` reuses it automatically; when `azureConfigDir` is an isolated multi-tenant directory, offer to register `flowagent-<alias>` with `AZURE_CONFIG_DIR` + `PA_LOGIN_HINT`. |
| **Private binding record (`connections\<alias>.json`)** | No extra binary required. | **Always offer and save** (with approval) for every connected environment—even PAC+Azure, PAC+Direct HTTP MCP, or PAC-only setups without Dataverse CLI—so `environmentUrl`, `environmentId`, `pacProfile`, `AZURE_CONFIG_DIR`, and `mcpServers` remain persistent across sessions! |

When the **`dataverse` plugin IS installed** (and Dataverse MCP or Dataverse
CLI was chosen), read its installed **`dv-overview`** and **`dv-connect`**
MCP/auth references to follow its current endpoint and attribution contracts.
Official source: [Microsoft Dataverse connection skill](https://github.com/microsoft/Dataverse-skills/blob/main/.github/plugins/dataverse/skills/dv-connect/SKILL.md).

Use that specialist's supported mechanisms; do not copy its auth helper or
implement another MSAL/device-code protocol. Its broader `dv-connect` flow can
propose `@microsoft/dataverse`, Python/`pandas` installs, workspace `.env`
files, SDK scaffolding, or tenant writes: do **only** the workstation subset
approved here (on GitHub Copilot, Direct HTTP Dataverse MCP does **not**
require installing `@microsoft/dataverse` or Python). Never write `.env` into
the setup repository or install Python just to authenticate CLIs or register
Dataverse MCP.

### Explain any optional Dataverse CLI installation (only when selected or required for Claude Code)

Skip this subsection completely when using **Direct HTTP Dataverse MCP** on
GitHub Copilot without Dataverse CLI. Only when the user selects **Dataverse
CLI** (or needs the stdio proxy on Claude Code) distinguish the three similarly
named components:

| Component | What the user may already have |
|---|---|
| Power Platform CLI (**PAC**, command `pac`) | Installed by Setup.cmd as a .NET global tool. It is not the separate `dataverse` command. |
| **Dataverse plugin** | Agent instructions/tools installed through the optional plugin stage or app links. Selecting Dataverse in that stage does not by itself install the npm CLI, and on GitHub Copilot you can use **Direct HTTP Dataverse MCP** without installing the npm CLI. |
| **Dataverse CLI**, command `dataverse` | The separate official npm package **`@microsoft/dataverse`**. It provides headless `dataverse` commands, shared MSAL cache for Python SDK scripts, and the stdio MCP proxy required by Claude Code. It uses its own Entra app (`0c412cc3-0dd6-449b-987f-05b053db9457`), which can require separate tenant admin consent. Check whether it is already installed before proposing it. |

First check the local application command without attempting sign-in:

```powershell
Get-Command dataverse -CommandType Application -ErrorAction SilentlyContinue
```

If the command exists, inspect its installed package/version through supported
local tooling and reuse it when compatible. **Do not ask to install it again
merely because onboarding was invoked or the Dataverse plugin was selected.**
If the command is missing, check the installed npm global package listing:

```powershell
npm.cmd list --global @microsoft/dataverse --depth=0 --json
```

Treat an empty package listing differently from a command failure. If the
package is installed but its launcher is not on PATH, explain that the app/
terminal may need restarting and resolve its actual installed launcher; do
not reinstall a second copy as a PATH fix. A broken or incompatible installation
needs a stated diagnosis and repair/upgrade approval, not a claim it is absent.

Only when the package is missing and Dataverse CLI/proxy was selected, inspect
the current package requirements and explain the additional installation:

> "The Dataverse command-line tool is not installed yet. Setup installed PAC,
> and the Dataverse plugin adds instructions for your agent; neither is this
> separate command-line tool. The official `@microsoft/dataverse` package adds
> the `dataverse` command and the MCP proxy so your chat tools can reuse its
> sign-in. May I download and install it for this computer? This does not sign
> you in or change your Power Platform environment."

Replace this example with the **actual finding**; do not claim that a plugin
or PAC is installed if it is not. Explain that **npm** is the package manager
included with Node.js, **`@microsoft/dataverse`** is Microsoft's package name,
and **global** means a reusable command outside one project, not access to
all tenants/environments. Inspect/show the configured npm install prefix when
proposing the change: a custom or machine-wide prefix can require additional
permission; do not promise it always affects only one user.

After that specific approval, use:

```powershell
npm.cmd install --global @microsoft/dataverse@latest
```

Install once when missing, not on every chat. Preserve the organization's npm
registry/policy and an existing working package; upgrades need approval.
Use supported command help for the installed version, check every exit code,
and report incompatible versions instead of guessing flags. `pac` prints its
version banner; do not assume `pac --version` is supported.

Python is optional: if requested, use `dv-connect`'s current SDK/helper setup
and shared-cache integration. It requires its own dependency/file-change
approval. Do not install Python just to authenticate these CLIs.

## 3. Remember bindings, not credentials

### Process the selected environments separately

Show the proposed target list: confirmed account/tenant/URL, one unique nickname
per environment, selected tools, existing matches and actual missing items.
Deduplicate repeated selections of the same normalized URL/account/tenant
across discovery, saved connections and manual entry. Do not merge distinct
environments merely because display names match, or merge different identities.
Obtain approval for the specific changes to those targets, separately from
discovery. A bounded batch approval may name several exact targets, but must
not include unselected environments or silently add another tenant/account.
Group only the same action category across that target set; this does not
combine separate sign-in, binding-write, MCP-registration and live-check gates.

Check/install shared prerequisites once, only when missing and approved.
Then perform steps 3-7 **for each selected environment**, serializing PAC and
Dataverse profile changes. Reuse working sessions rather than signing in
again merely because a second environment or another chat was selected.
Do not promise one universal login or a distinct new login for every target:
the official clients decide whether cached sessions can be reused.

Keep one binding and distinct Dataverse MCP entry per selected target. Reuse
actual matching profile names instead of creating duplicates; an existing alias must not be repointed
to another environment. Same-tenant/account targets can reuse the approved
Azure cache directory, while every live check still uses its explicit target.
Never copy caches to make profiles appear persistent.

Only one PAC/Dataverse profile is active in each CLI at a time; saved
connections do not make all targets simultaneously active. Explain the effect
of each approved switch on other sessions, and recheck identity before the
next target. At the end, ask which saved connection should be active for
continued work, or whether the previous selection should be restored, before
making that state change. Never leave the last iterated target as an
unannounced default.

With approval, keep one **private, user-local connection record** at:

```text
%LOCALAPPDATA%\PowerPlatformSetup\connections\<alias>.json
```

This is a binding record, not another token cache. A representative record
shape is below; placeholders must be replaced with user-confirmed/verified
values. Never save a placeholder as a working connection.
This schema remains one record per alias; multiple selected environments do
not require replacing old records with a combined credential store.

```json
{
  "schemaVersion": 1,
  "alias": "<connection-alias>",
  "host": "CopilotApp",
  "tenantId": "<confirmed-tenant-guid>",
  "account": "<confirmed-work-account>",
  "environmentUrl": "<confirmed-https-environment-origin>",
  "environmentId": "<verified-environment-guid>",
  "organizationId": "<verified-organization-guid>",
  "pacProfile": "<matching-existing-or-new-profile-name>",
  "dataverseProfile": "<matching-existing-or-new-profile-name>",
  "azureConfigDir": "<approved-existing-or-dedicated-cache-directory>",
  "mcpServers": {
    "dataverse": "<host-mcp-server-id>"
  }
}
```

Include **only** the surfaces and MCP servers actually connected to `<alias>`—do
not pad `<alias>.json` with `null` placeholders, and do not rewrite working
older records just to add optional keys. For example, when using **Direct HTTP
Dataverse MCP** on GitHub Copilot without Dataverse CLI, omit
`"dataverseProfile"` and still save `"pacProfile"`, `"environmentUrl"`,
`"environmentId"`, `"organizationId"`, `"tenantId"`, `"account"`,
`"azureConfigDir"` (if Azure CLI is connected), and
`"mcpServers": { "dataverse": "<host-mcp-server-id>" }` so
`power-platform-router` routes the environment and its Dataverse MCP
automatically. `mcpServers` is an **open `{ "<label>": "<host-mcp-server-id>" }`
map** that supports any current or future MCP server linked to this environment
(for example `"dataverse"`, `"flowagent"`, `"copilotStudio"`, `"canvas"`,
`"powerPages"`, `"erp"`, or any custom MCP server). If the user also wants a
preferred unmanaged solution remembered for this environment, add
`"defaultSolution": "<SolutionUniqueName>"` only when chosen.

When multiple environments are saved, map each environment's exact MCP server IDs:
- Give per-environment servers (such as Dataverse MCP `dataverse-<alias>` over
  Direct HTTP or stdio, or multi-tenant FlowAgent `flowagent-<alias>` bound to
  `AZURE_CONFIG_DIR`) distinct server IDs per environment.
- Shared stateful servers (such as `copilot-studio` or a shared same-tenant
  `flowagent`) persist sign-in across restarts while resetting their active
  environment per session; they can appear in multiple environments'
  `mcpServers` maps. Do **not** hardcode `PA_DEFAULT_ENVIRONMENT` on a shared
  `flowagent` entry (which breaks multi-environment switching); instead let
  `power-platform-router` pass the confirmed `environmentId` directly to
  `set_current_env` / `copilot_studio_select_environment` per session.

Initially save only confirmed bindings if onboarding is incomplete; do not
invent missing IDs or label that record verified. Save discovered
environment/organization IDs only after both identity and target have been
checked. Add no passwords, tokens, cookies, client secrets, exported profiles,
or credential-cache content.

The record includes account/environment metadata, so keep it private even
though it contains no credentials. Never write it into this public setup repo,
attach it to an issue, or include it in a release ZIP. Preserve local ACLs and
other records; do not overwrite malformed JSON, a mismatched alias binding, or
concurrent edits. Use safe atomic editing with a private recovery copy when
needed, running approved writes via direct file edits or **inline PowerShell
commands**—never create and execute a temporary `.ps1` script file, which
Windows' default `Restricted` execution policy blocks. Do not adopt another
user's or host's local registry.

If existing profiles match, record their actual names and cache location; do
not create duplicates to force them to use the alias. For Azure CLI cache
location (`azureConfigDir`), choose cleanly between single-tenant reuse and
multi-tenant isolation:

- **Default `%USERPROFILE%\.azure` (clean PC or matching primary tenant):**
  inspect `%USERPROFILE%\.azure` first. If it already matches this confirmed
  account/tenant **or has no signed-in profile yet** (typical on a fresh PC or
  single-company maker workstation), propose **`%USERPROFILE%\.azure`** as
  `azureConfigDir` (still scoped per command via `$env:AZURE_CONFIG_DIR` in
  `finally`). Using `%USERPROFILE%\.azure` for the user's primary tenant lets
  the `power-automate` plugin's bundled `flowagent` MCP server and other
  Azure-dependent plugins automatically inherit the sign-in with zero extra
  MCP config or second `az login`.
- **Dedicated isolated directory (multi-tenant or explicitly isolated):** if
  `%USERPROFILE%\.azure` is already authenticated to a **different** account or
  tenant (or the user explicitly wants separate cache isolation), reuse any
  existing approved cache directory for this account/tenant pairing, or propose
  a dedicated directory:

```text
%LOCALAPPDATA%\PowerPlatformSetup\azure\<alias>
```

An alias bound to another account/tenant must not be repointed without a new
decision. A new Azure directory will not magically reuse the default directory's
session: explain that it may require one initial sign-in (and when using the
`power-automate` plugin with an isolated directory, Step 6 will offer a
per-tenant `flowagent-<alias>` entry pointing to that `AZURE_CONFIG_DIR`).
Never move/copy cache files to populate an Azure directory.

## 4. Reuse or establish the selected sessions

Run the selected tools under the **same local Windows user**. Respect existing
`AZURE_CONFIG_DIR`, `COPILOT_HOME`, `CLAUDE_CONFIG_DIR`, and tool-specific
settings; inspect their effect and ask before changing a binding. Do not
permanently alter global environment variables or browser profiles.

### Choose the sign-in method before the first interactive login

If the selected CLIs already have working, matching profiles/sessions, **skip**
this question—no new sign-in is needed. Otherwise, right before the **first**
interactive sign-in (including an initial PAC sign-in needed for Step 1
discovery), ask the user once how they want to sign in and reuse that choice
across `pac`, `dataverse`, and `az` for the rest of the session:

1. **Interactive browser / Windows sign-in (OAuth — recommended default):**
   - Run the standard interactive commands (`pac auth create`,
     `dataverse auth create`, `az login --tenant ... --allow-no-subscriptions`)
     and **do not** pass `--deviceCode` or `--use-device-code`.
   - Satisfies enterprise Entra Conditional Access policies that block device
     code flow and works smoothly when the user's corporate work account is
     already signed in on Windows / Microsoft Edge.
   - **Background-window heads-up:** right before starting each interactive
     sign-in command, tell the user that a Microsoft sign-in window or browser
     tab will open—and if they do not see it immediately, check **Microsoft
     Edge** or their Windows taskbar (`Alt+Tab`) and select their work account.
     Wait patiently for completion rather than cancelling or retrying too early.
   - **Manual PowerShell fallback:** if the agent terminal cannot surface the
     browser/WAM sign-in dialog (for example in a headless session or after a
     confirmed timeout), do **not** silently switch to `--deviceCode` or
     `--use-device-code`. Instead, give the user the exact command to run in
     their own PowerShell window—including setting `$env:AZURE_CONFIG_DIR` for
     `az login`—and once they confirm sign-in completed, run the normal
     read-only verification and save the binding.
2. **Device code (only when explicitly chosen and allowed by tenant policy):**
   - Use `--deviceCode` (`pac` / `dataverse`, when supported by the installed
     version) or `--use-device-code` (`az`). Useful when the user keeps
     separate browser/Edge profiles for multiple tenants and their organization
     permits device code flow.
   - **Conditional Access recovery:** if device-code sign-in fails with a
     Conditional Access or blocked-flow error (for example `AADSTS53003`,
     `AADSTS50005`, or an error stating device code flow is blocked by policy),
     explain in plain language that their organization blocks device-code
     sign-in, stop retrying device code, and offer to switch immediately to
     **Interactive browser / Windows sign-in (OAuth)** (or give them the exact
     command to run in their own PowerShell window).

### Azure CLI, only when selected

**Run PAC CLI first when both PAC and Azure CLI are selected** and `tenantId`
has not yet been detected: `pac auth who` automatically supplies the exact
verified `Tenant Id` for the environment, so the user never has to look it up
in Entra admin center before signing into Azure CLI. If PAC is not used and
`tenantId` is still unknown, either read `login.microsoftonline.com/<tenantId>`
from an approved unauthenticated `HEAD <environmentUrl>/api/data/v9.2/`
`WWW-Authenticate` header, or run approved `az login --allow-no-subscriptions`
and confirm the `tenantId` returned by `az account show`.

For **every** Azure command, set the connection's `AZURE_CONFIG_DIR` in that
process. Terminal variables do not carry across separate agent shell calls.
Restore the inherited process value in `finally`; never use `setx`. For example,
given an already validated `$connection` record:

```powershell
$previousAzureConfigDir = $env:AZURE_CONFIG_DIR
try {
    $env:AZURE_CONFIG_DIR = $connection.azureConfigDir
    az account show --query "{tenant:tenantId,user:user.name}" --output json
} finally {
    $env:AZURE_CONFIG_DIR = $previousAzureConfigDir
}
```

Compare the returned tenant/account with the approved record. Do not accept
the default subscription as proof of the right Dataverse environment.
If the directory is already authenticated to another identity, stop; do not
clear it or silently use that account.

Only if sign-in is missing or renewal is genuinely required and the user has
approved that sign-in, run in the **same scoped directory** using the chosen
sign-in method (defaulting to standard interactive browser / Windows WAM OAuth):

```powershell
az login --tenant $connection.tenantId --allow-no-subscriptions
```

The user completes MFA. Recheck the tenant/account afterward. Azure
subscriptions are not required merely to authenticate to a Power Platform
tenant; selecting/managing subscriptions is a separate task.
Default Windows broker (WAM) SSO or interactive browser login works with
Conditional Access policies that block device code flow. Add
`--use-device-code` **only** when the user explicitly chose device code and
their tenant permits it; it is not an MFA/policy bypass. If the agent shell
cannot open the interactive sign-in window, give the user the exact scoped
command (`$env:AZURE_CONFIG_DIR = '<azureConfigDir>'; az login --tenant '<tenantId>' --allow-no-subscriptions`)
to run in their own PowerShell window, then verify in the scoped check above.

Never open an authentication URL in an arbitrary browser/profile: use the
user-confirmed Microsoft Edge profile, or the approved OS broker. If the
host/server's automatic browser launch cannot respect the intended account,
pause for the user rather than completing sign-in under the wrong identity.
Do not sign out an unrelated browser account or disable the Windows broker.

### PAC CLI and optional Dataverse CLI

Run only the CLI commands for the tools actually selected for this connection:
when using **Direct HTTP Dataverse MCP** on GitHub Copilot without Dataverse
CLI, run only the `pac` commands below and skip all `dataverse` CLI commands.

Inspect the existing profiles through the supported CLIs, not raw token files:

```powershell
pac auth list
# Only when Dataverse CLI is selected / required (e.g. Claude Code stdio MCP):
dataverse auth list
```

Inspect only the needed fields and do not publish account listings. Reuse a
profile only when its account, tenant, and environment match. Profile names
alone are not proof. No destructive `auth clear`, logout, profile deletion, or
credential injection is a normal setup step.
An expired access-token timestamp alone is not proof that a session needs a new
login: the official tool may refresh silently. Try its approved supported
identity check first; pause if interactive renewal is required.

For an existing match, select the recorded profile before using that CLI:

```powershell
pac auth select --name $connection.pacProfile
# Only when Dataverse CLI is selected:
dataverse auth select --name $connection.dataverseProfile
```

These are real tool-state changes: the user must approve switching, and other
concurrent sessions may share the active selection. Where a command supports
an explicit target, pass it as well. Serialize conflicting profile operations,
and recheck identity immediately before later environment operations; never
assume a prior chat's active profile is still selected.

Only if a required profile is missing/expired and its sign-in is approved,
create the missing profile. By default (when the user chose interactive browser
/ Windows OAuth), run without `--deviceCode`:

```powershell
pac auth create --name $connection.alias --environment $connection.environmentUrl
# Only when Dataverse CLI is selected (follow dv-connect's user-auth flow):
dataverse auth create --name $connection.alias --environment $connection.environmentUrl
```

Check name collisions before creating either profile. If the alias already
names a different binding, stop and agree a new name instead of replacing it.
Note that `pac auth create` can also replace an existing profile that has the
same account and environment URL, so reuse matching existing profiles instead
of creating duplicates. Pass `--deviceCode` **only** when the user explicitly
chose device-code sign-in, the installed version supports it, and tenant policy
permits it. PAC uses its own auth client/cache: a separate initial prompt can
be expected. Do not blindly choose PAC's `--managedIdentity` mode to make it
appear to share an Azure login; using that supported credential-chain mode is a
separate, explicitly verified choice.

**Device-code UX rule (only when device-code sign-in is chosen for `pac`,
`dataverse`, or `az`):** whenever a device-code sign-in runs, **read the shell
output first to extract the exact one-time code**—never tell the user *"enter
the code shown in the tool output above"* (terminal blocks are often collapsed
or easy to miss!). In your chat message and `ask_user` confirmation question,
**always display the extracted device code in bold** (for example
**`**ABCD12345**`**) together with the clickable markdown hyperlink
**`[Sign in to your account](https://login.microsoftonline.com/common/oauth2/deviceauth)`**
so the user can copy the bold code and click the sign-in link right inside the
prompt card.

On failure, distinguish Conditional Access / blocked device-code flow,
identity/MFA/consent, wrong profile, permissions, proxy, TLS, timeout, and
native-runtime errors. If Conditional Access blocks device code flow, offer to
switch to interactive browser / Windows OAuth rather than retrying device code.
A network failure is not a reason to log out working profiles or keep repeating
sign-in.

## 5. Optional Dataverse CLI & Register Dataverse MCP (`dataverse-<alias>`)

Follow this clean order so the right MCP transport is registered on the first
pass and onboarding never gets stuck before **Step 6 (Copilot Studio MCP &
Power Automate FlowAgent MCP)**:

### Step 5a — Optional Dataverse CLI choice (skip if Dataverse MCP is already signed in)

First check whether a Dataverse MCP server for this environment is **already**
registered and signed in. If it is already working, reuse it and skip to Step 6.

Otherwise, **before** registering `dataverse-<alias>` in `mcp-config.json`,
offer **Dataverse CLI (`@microsoft/dataverse`)** as a clear optional choice:

- **Yes — install / sign in to Dataverse CLI (uses local stdio MCP proxy):**
  - Check whether `dataverse` is already installed (`Get-Command dataverse` /
    `npm.cmd list --global @microsoft/dataverse`); install only if missing and
    approved, then sign in with `dataverse auth create` (reusing the sign-in
    method chosen in Step 4) and verify `dataverse auth who` / `dataverse org who`.
  - Recommended on **GitHub Copilot desktop app** (avoids desktop HTTP MCP
    OAuth issues while reusing the CLI's MSAL cache cleanly) and **required on
    Claude Code**.
  - **Non-blocking failure handling:** because `@microsoft/dataverse` uses its
    own Entra app (`0c412cc3-0dd6-449b-987f-05b053db9457`), sign-in or install
    can fail if tenant admin consent or npm registry access is restricted. If
    it fails, **do not block onboarding**—tell the user *"Dataverse CLI is
    optional and can be set up later,"* and let them either fall back to
    **Direct HTTP** `dataverse-<alias>` (on Copilot) or **skip Dataverse MCP
    for now** and move directly to Step 6.
- **Skip for now — *"This is optional and can be set up later"*:**
  - Do not install `@microsoft/dataverse` and omit `"dataverseProfile"` from
    `<alias>.json`.
  - On **GitHub Copilot** (desktop, CLI, VS Code), proceed to **Step 5b Option B
    (Direct HTTP)**—or skip Dataverse MCP entirely if the user prefers.
  - On **Claude Code** (which requires the stdio proxy for Dataverse MCP), skip
    Dataverse MCP and continue straight to Step 6.

### Step 5b — Register `dataverse-<alias>` using the matching transport

#### Option A — Local Dataverse CLI stdio proxy *(when Dataverse CLI was installed & signed in in Step 5a)*

Point directly to the installed official `@microsoft/dataverse` package rather
than fetching `@latest` on every MCP startup:

- Resolve `node.exe` and the installed package via `npm.cmd root --global` and
  the `dataverse.cmd` command location. Confirm the package identity and that
  `bin\dataverse.js` actually exists. Do not search arbitrary private host
  internals.
- Read the installed `dv-connect` reference for the current proxy invocation
  and required operation-context attribution (`DATAVERSE_OPERATION_CONTEXT`,
  for example `app=dataverse-skills/<ver>;skill=mcp-direct;agent=copilot`).
  Follow its supported contract; do not invent an OAuth client ID, token
  header, server URL, or attribution.
- Present the actual absolute paths, exact target URL, and config entry for
  approval before editing (for Copilot `mcp-config.json`, include
  `"type": "local"` and preserve existing tool restrictions or set
  `"tools": ["*"]`):

```json
{
  "mcpServers": {
    "dataverse-<alias>": {
      "type": "local",
      "command": "<resolved-node.exe>",
      "args": [
        "<installed-node_modules\\@microsoft\\dataverse\\bin\\dataverse.js>",
        "mcp",
        "<confirmed-environment-url>"
      ],
      "env": {
        "DATAVERSE_OPERATION_CONTEXT": "app=dataverse-skills/<plugin-version>;skill=mcp-direct;agent=copilot"
      },
      "tools": ["*"]
    }
  }
}
```

- This is a **host configuration**, not a command to leave running in a
  terminal. Save both `"dataverseProfile"` and
  `"mcpServers": { "dataverse": "dataverse-<alias>" }` in `<alias>.json`.
  After a full host restart, the proxy reuses the `dataverse auth create`
  sign-in with no separate HTTP OAuth popup.

#### Option B — Direct HTTP Dataverse MCP *(on GitHub Copilot when Dataverse CLI was skipped in Step 5a)*

On **GitHub Copilot** hosts, register Microsoft's official remote Dataverse MCP
endpoint (`<confirmed-environment-url>/api/mcp` for GA; only `/api/mcp_preview`
when explicitly requested) with **no `@microsoft/dataverse` npm CLI install**
and no `"dataverseProfile"` field:

- Uses Microsoft's built-in **Microsoft GitHub Copilot** MCP client
  (`aebc6443-996d-45c2-90f0-388ff96faa56`), which is already listed in Power
  Platform admin center's Dataverse MCP allowed clients—avoiding separate
  tenant admin consent for the Dataverse CLI app (`0c412cc3-0dd6-449b-987f-05b053db9457`).
- Present the exact target URL and config entry for approval before editing:

```json
{
  "mcpServers": {
    "dataverse-<alias>": {
      "type": "http",
      "url": "<confirmed-environment-url>/api/mcp"
    }
  }
}
```

- After saving and reloading the host, the user signs in via the host's native
  OAuth flow (in GitHub Copilot desktop app: **Customize > Installed >
  `dataverse-<alias>` > Sign in**; in VS Code: the server's sign-in prompt).
  Do not tell Copilot desktop users to run CLI-only `/mcp auth`.
- **If Direct HTTP sign-in fails or is skipped** (for example `AADSTS65002` in
  GitHub Copilot desktop app, or missing PPAC **Microsoft GitHub Copilot**
  client enablement under **Environments > Settings > Product > Features >
  Dataverse Model Context Protocol > Advanced Settings**): never leave the user
  blocked. Offer two clear choices:
  1. **Switch to Dataverse CLI + local stdio proxy (Step 5a / Option A):**
     install/sign in to `@microsoft/dataverse` and, with approval, replace the
     unauthenticated HTTP `dataverse-<alias>` entry in `mcp-config.json` with
     the `"type": "local"` stdio proxy (retaining the server name and tool
     restrictions).
  2. **Skip Dataverse MCP sign-in for now:** *"This is optional and can be set
     up later."* Keep PAC, Azure CLI, Copilot Studio MCP, and FlowAgent MCP
     saved and proceed straight to Step 6.
- Direct HTTP MCP uses the host's own OAuth session rather than a local CLI
  MSAL cache; do not promise it shares PAC's or Dataverse CLI's cache, and do
  not silently replace an existing working stdio or HTTP registration without
  explicit approval.

### Host registration rules (both HTTP and stdio)

- Choose a per-environment server name (for example `dataverse-<alias>`).
  Check existing host user/project/plugin registrations for an equivalent
  target URL. Reuse a match; stop on a conflicting source/URL or duplicate
  before modifying anything. Do not force-enable disabled or managed entries.
- Register with the chosen host's documented mechanism. Copilot desktop/CLI
  supports user-scope `%USERPROFILE%\.copilot\mcp-config.json`; Claude Code uses
  its supported `claude mcp add --scope user --transport stdio ...` form.
  For VS Code, use the actual selected harness's documented MCP configuration;
  do not assume the desktop/CLI file applies to every VS Code session.
  Preserve unrelated definitions, ACLs, tool restrictions and safe backups.
  Stop on malformed config, custom locations, or concurrent edits you cannot
  safely reconcile. A Copilot desktop user does not need another host installed.
- **Do not create and execute temporary `.ps1` helper scripts on Windows:**
  fresh and corporate-managed Windows PCs default to PowerShell's `Restricted`
  execution policy, which blocks invoking `& '...\helper.ps1'` even though
  inline PowerShell commands work cleanly. Perform approved updates to
  `%USERPROFILE%\.copilot\mcp-config.json` and
  `%LOCALAPPDATA%\PowerPlatformSetup\connections\<alias>.json` (including atomic
  backup/replacement) using **inline PowerShell commands** or direct file-edit
  tools—never change the user's execution policy, and only fall back to asking
  the user to add the server manually in **Customize > MCP** if direct/inline
  editing itself fails.
- **Windows plugin `PreToolUse` hook errors (`"hook errored"`):** some installed
  Power Platform plugins (notably `model-apps@power-platform-skills`, `pcf`,
  `power-pages`, and `mobile-app`) attach Unix-quoted `PreToolUse` hooks to
  `Write|Edit|MultiEdit` that can fail on Windows when writing
  `%USERPROFILE%\.copilot\mcp-config.json` or
  `%LOCALAPPDATA%\PowerPlatformSetup\connections\<alias>.json` outside the
  workspace folder. Never silently bypass a blocked hook: name the exact plugin
  reported in the error, ask the user to **temporarily toggle that plugin off in
  `Customize > Installed`** (or disable it briefly in the selected host), retry
  the approved configuration write once they confirm, and **remind them to turn
  the plugin back on afterward**.
- Do not read, decode, copy, export, or transplant MSAL/DPAPI token caches.
  Authentication reuse is performed by the official tools, never by the skill.

Registration is not proof of connectivity. Tell the user when a host restart
or new chat is required and leave that step pending until it actually happens.
**For the GitHub Copilot desktop app:** closing the window (`X`) can leave
background processes running in the tray; tell the user that if new `PATH`
tools, `mcp-config.json` servers, or personal skills do not appear after
reopening, they should open **Windows Task Manager** (`Ctrl+Shift+Esc`), choose
**End task** on **GitHub Copilot**, reopen the app, and check **Customize >
Installed** (under **Skills** / **Plugins** / **MCP**) to make sure newly added
skills/plugins are toggled **on** and, for Direct HTTP Dataverse MCP, click
**Sign in** on `dataverse-<alias>`.
For several approved targets, prepare their distinct definitions before one
host reload where supported, rather than demanding a restart after every
entry. Verify each named server against its own environment afterward.
If Dataverse MCP needs tenant consent or an environment client allowlist
change, report the exact missing prerequisite and approval boundary. Do not
run `dataverse mcp allow`, create an enterprise app, or change permissions
under sign-in/registration approval.

## 6. Optional Copilot Studio MCP and Power Automate FlowAgent MCP

Check **every** applicable installed MCP before proceeding to Step 7—do **not**
stop after Copilot Studio MCP if the `power-automate` plugin (`flowagent`) is
also installed!

### Copilot Studio MCP (when selected)

Reuse the server already registered by Setup.cmd. For missing registration,
use the repository's [setup skill](https://github.com/danieag/power-platform-cmr-setup/blob/main/skills/power-platform-setup/SKILL.md)
and separately approved `-CopilotStudioHost <host> -AcceptCopilotStudio` stage.
Never duplicate a working registration or run standalone `npx` as a login test.
For several selected environments, follow this server's actual advertised
connection model. Do not duplicate a registration or claim that every target
is simultaneously active; if only one active context is supported, ask which
approved target it should serve and report that limit.

After explicit approval to launch/connect, use the actual host's supported
MCP sign-in action. In Copilot desktop, prefer **Customize > Installed > the
server > Sign in**, or the actual server-provided sign-in flow; do not tell
desktop users to run CLI-only `/mcp auth`. Discover the current server status
and onboarding capabilities rather than guessing tools. A general CLI sign-in
does not authenticate Copilot Studio MCP.

The current package documents an OS-protected per-user cache across chats
(DPAPI on Windows). Inspect its advertised persistence status, when available,
without reading cache contents. If `credentialsPersisted` is false or memory-only
mode was deliberately selected, explain the consequence; do not override the
choice or write plaintext tokens. Older installed versions can differ; verify
the actual version before promising cross-chat reuse or proposing an update.

Confirm the selected account/environment using server status after sign-in.
Switching accounts/environments must retire stale tools/context as the host
requires. Do not disconnect/sign out a working server merely to "test" it:
disconnect can remove its remembered sign-in.

### Power Automate FlowAgent MCP (when the `power-automate` plugin is installed)

The `power-automate` plugin bundles its offline **FlowAgent** MCP server
(`server\mcp.mjs`) via `.mcp.json` and authenticates using **Azure CLI** (plus
a separate MSAL sign-in only when managing connector connections). Do **not**
run the plugin's separate `/setup` bare `az login` step (which omits
`--allow-no-subscriptions` and can duplicate sign-in); instead verify and link
FlowAgent right here:

1. **Check whether `flowagent` MCP tools (`whoami`, `doctor`, `get_current_env`)
   are visible in this session.**
   - If the `power-automate` plugin was just installed and `flowagent` tools
     are not visible yet, tell the user that a full host reload (on Copilot
     desktop: **Task Manager > End task on GitHub Copilot**, then reopen) is
     required for the plugin's bundled `.mcp.json` to load; only fall back to
     registering `server\mcp.mjs` manually (per the plugin's `/setup` Step 4)
     if `flowagent` is still missing after a full restart.
2. **Run approved read-only verification (`whoami` / `doctor` and
   `get_current_env`):**
   - `whoami` and `doctor` verify both the active Azure CLI account/tenant and
     live `https://service.flow.microsoft.com` token access without a second
     login.
   - **Single-tenant / default `%USERPROFILE%\.azure`:** if `whoami` matches
     the confirmed `<account>` and `<tenantId>` (note: `currentEnv: none` is
     expected on the shared server), ask approval to link
     **`"flowagent": "flowagent"`** inside `<alias>.json`'s `mcpServers` map.
     Do **not** hardcode `PA_DEFAULT_ENVIRONMENT` on the shared `flowagent`
     entry—`power-platform-router` will automatically pass `environmentId` to
     `set_current_env` each session.
   - **Multi-tenant / isolated `azureConfigDir` (not `%USERPROFILE%\.azure`):**
     the plugin's default `flowagent` only reads `%USERPROFILE%\.azure`, so
     `whoami` will show either no Azure profile or a different account/tenant.
     Locate the installed `power-automate` plugin's `server\mcp.mjs` path, show
     the exact definition for approval, and (using inline PowerShell or direct
     edit—never a temporary `.ps1` script) register a dedicated
     **`flowagent-<alias>`** stdio server in the host's MCP config with:
     - `command`: `"node"` (or resolved `node.exe`)
     - `args`: `["<installed-power-automate-plugin>\\server\\mcp.mjs"]`
     - `env`: `{ "AZURE_CONFIG_DIR": "<connection.azureConfigDir>", "PA_LOGIN_HINT": "<connection.account>" }`
     Then save **`"flowagent": "flowagent-<alias>"`** in `<alias>.json`'s
     `mcpServers` map (and verify `whoami` / `doctor` on `flowagent-<alias>`
     after reloading the host). Note clearly that FlowAgent's connector
     management tools (`list_connections`, `pick_or_create_connection`) use a
     separate MSAL prompt when first invoked (`PA_LOGIN_HINT` pre-selects the
     confirmed account).

Other MCP servers keep their own documented auth contracts. Do not copy
private wrappers, hardcode cache internals, or claim that Azure/Dataverse auth
automatically covers every server.

## 7. Verify identity, persistence, and honest completion

After the user has approved the **targeted read-only verification**, run only
the checks for the CLIs actually connected to this target:

```powershell
pac auth who
pac env who --environment $connection.environmentUrl --json
# Only when Dataverse CLI is connected:
dataverse auth who
dataverse org who
```

Include the installed Dataverse plugin's required operation context when
running `dataverse org who`. Compare account, tenant, exact URL, environment
and organization IDs where each command exposes them; resolve missing identity
fields through the specialist's documented read-only identity check, never by
guessing. Use supported command help for older PAC versions (`org` is the
documented alias for `env`); do not silently drop explicit target verification.
An account/tenant/environment mismatch stops the workflow, not an automatic
switch to a different target.

For Azure, `az account show` proves only selected metadata, not a live session.
If approved, request a token for the confirmed resource using the supported CLI,
with an output query restricted to expiry metadata (`--query expiresOn --output
tsv`), so the token is never printed. This does not prove Dataverse permissions.
PAC / Dataverse identity checks above establish their live environment access.

Verify Dataverse MCP **through the selected host**, after restart (and after
the user completes host OAuth **Sign in** for Direct HTTP MCP) if required.
Use one bounded read-only organization/identity request using the advertised
tools (for example reading `organizationid` or `describe`), not customer records
or an agent/workflow creation. Compare organization ID with the CLI-verified
target. A registration listing alone is not "connected."
For Copilot Studio, distinguish saved definition, running server, sign-in,
environment connection, and credential persistence in its reported status.
For Power Automate FlowAgent MCP (when `power-automate` is installed), verify
read-only `whoami` / `doctor` matches the confirmed account and tenant (and
confirm `"flowagent"` is linked in `<alias>.json`'s `mcpServers` map, or mark
`flowagent-<alias>` pending reload if newly registered for an isolated
`AZURE_CONFIG_DIR`).

Then test reuse in a fresh terminal/process and new host chat under the same
Windows user. Reload the approved private binding record, scope the Azure
directory, and select/recheck the matching CLI profiles. Skip new login when
the checks succeed. Record the restart check as **pending** until completed;
do not equate an existing cache file with proven persistence.

For multiple targets, verify and report **each alias/environment** separately,
including fresh-process/chat persistence. One working target does not verify
the others. Stop the batch on an identity/tenant mismatch; preserve completed
targets and report a per-target permission/reachability failure honestly,
asking before continuing with other approved targets. Do not label the whole
selection verified while any target remains blocked or pending.

Report a concise per-surface result for each target:

| Surface | Report separately |
|---|---|
| Azure CLI | Not selected / missing / matching local metadata / live auth checked / renewal needed |
| PAC CLI | Not selected / matching named profile / live identity verified / blocked |
| Dataverse CLI *(optional)* | Not selected (on-demand) / matching named profile / live identity verified / blocked |
| Dataverse MCP | Not selected / Direct HTTP or stdio definition saved / host restart or Sign in needed / live identity verified |
| Power Automate FlowAgent MCP | Not installed / `whoami` & `doctor` verified + linked in `<alias>.json` / `flowagent-<alias>` pending reload / blocked |
| Copilot Studio MCP | Not selected / registered / signed in / connected to target / persistence reported |
| Restart acceptance | Pending / verified in a new process and chat |

Never print secrets or full configuration, and redact identity/path details
before a public report. Do not claim single sign-on forever: consent, policy,
MFA, token revocation, different OAuth clients, or a different Windows user
can legitimately require authentication again.

When finished, keep **Add another existing environment** available: reuse the
saved-connection choice, repeat approved discovery, or enter another URL.
On a later invocation, "add another environment" must reach these choices
even when previous connections are healthy. Do not repeat installations,
overwrite existing aliases, remove other profiles or require the new target
to appear in a local registry before it can be added. If the user chooses
finish/stop, do not keep prompting or initiate another target.

In Windows Sandbox, caches can persist between processes **inside the same
running guest**, but closing/resetting Sandbox normally discards them. Do not
export protected caches to the host or enable plaintext caching to survive it.

## Current official contracts

- [Dataverse connection flow](https://github.com/microsoft/Dataverse-skills/blob/main/.github/plugins/dataverse/skills/dv-connect/SKILL.md)
- [Dataverse MCP with GitHub Copilot](https://learn.microsoft.com/en-us/power-apps/maker/data-platform/data-platform-mcp-vscode)
- [Configure Dataverse MCP allowed clients](https://learn.microsoft.com/en-us/power-apps/maker/data-platform/data-platform-mcp-disable)
- [PAC authentication profiles](https://learn.microsoft.com/en-us/power-platform/developer/cli/reference/auth)
- [PAC Dataverse environment discovery](https://learn.microsoft.com/en-us/power-platform/developer/cli/reference/env#pac-env-list)
- [Azure interactive authentication](https://learn.microsoft.com/en-us/cli/azure/authenticate-azure-cli-interactively)
- [Azure configuration directory](https://learn.microsoft.com/en-us/cli/azure/azure-cli-configuration)
- [Copilot MCP configuration](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-mcp-servers)
- [Claude Code MCP configuration](https://code.claude.com/docs/en/mcp)
- [Copilot Studio MCP source](https://github.com/microsoft/copilot-studio-mcp)
- [Current package persistence documentation](https://www.npmjs.com/package/@microsoft/copilot-studio-mcp)
