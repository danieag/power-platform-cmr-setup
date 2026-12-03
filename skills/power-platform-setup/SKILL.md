---
name: power-platform-setup
description: "Triggered by short start prompts ('start', 'set up', 'start setup', 'start set up with this repo', 'run setup', 'help me get set up') or any Power Platform / Copilot Managed Runtime setup request: guides one Windows onboarding conversation to choose Power Platform, Copilot Managed Runtime, or Both, install only required Windows prerequisites with approval, add approved marketplace(s)/plugins, and continue with separately approved connection onboarding."
---

# Power Platform and Copilot Managed Runtime setup

Guided onboarding wrapper for [`Setup.ps1`](../../Setup.ps1) in
<https://github.com/danieag/power-platform-cmr-setup>. Stay in one conversation
where possible and execute approved stages with terminal tools—each stage
(prerequisites, marketplace/plugins, optional Copilot Studio MCP, personal
skills, and environment sign-in) requires its own explicit user approval.

## Step 1: choose product track, host, and workloads

Read `AGENTS.md`, `README.md`, and `Setup.ps1` (`Get-SetupPluginCatalog` and
`Resolve-SetupPrerequisites`). Speak in **plain, everyday language**—never
require the user to know CLI flags or plugin IDs.

If the user already named their workload(s), map them directly without re-asking:

- **Copilot Managed Runtime / Managed Apps (`microsoft/Copilot-Managed-Runtime`):**
  - "Copilot Managed Runtime" / "Managed Apps" / "CMR" / "ms CLI" -> `copilot-managed-runtime` (`git` + GCM, `node >= 24.11.0`, `cmr` (`@microsoft/cmr-cli`))
- **Power Platform (`microsoft/power-platform-skills`):**
  - "Model-driven apps" / "generative pages" -> `model-apps` (`git, node, dotnet, pac, azure`)
  - "Canvas apps" -> `canvas-apps` (`git, dotnet`)
  - "Code apps" -> `code-apps-preview` (`git, node`)
  - "Power Automate" / "flows" -> `power-automate` (`git, node, azure`)
  - "Power Pages" / "website" / "portal" -> `power-pages` (`git, node, dotnet, pac, azure`)
  - "Dataverse" -> `dataverse` (`git, node, dotnet, pac, azure`)
  - "PCF" / "custom controls" -> `pcf` (`git, node, dotnet, pac, azure`)
  - "Process Intelligence" / "process mining" -> `process-intelligence` (`git, node, azure`)
  - "Mobile apps" -> `mobile-app` (`git, node, azure`)
  - "Mobile extensions" / "wrapped canvas" -> `power-apps-mobile-extension` (`git, node, dotnet, pac`)
  - "MCP apps" / "widgets" -> `mcp-apps` (`git, node, dotnet, pac`)
- **Other shortcuts:**
  - "Marketplace only" -> `-MarketplaceOnly` (`-Marketplace PowerPlatform|CopilotManagedRuntime|Both`, `git` only)
  - "Everything" / "full Power Platform setup" -> `-Prerequisites All` (`git, node, dotnet, pac, azure`; add `-IncludeCmr` if they also want CMR)

If they asked **only** for prerequisites (e.g. *"install the prereqs for
model-driven apps"* or *"install the prereqs for Copilot Managed Runtime"*),
jump straight to Step 2 for those IDs, then politely offer plugin/connection
next steps afterward without forcing them.

Otherwise:
1. **Ask which product track they want to set up** (single-select `ask_user` is
   great here!):
   - **Power Platform** (Model-driven, Canvas, Code Apps, Power Automate, Dataverse, etc.)
   - **Copilot Managed Runtime (Managed Apps)** — automatically selects `copilot-managed-runtime` (its marketplace, plugin, and `@microsoft/cmr-cli` `ms`, skipping the 11-plugin Power Platform list!)
   - **Both (Power Platform + Copilot Managed Runtime)** — asks which Power Platform workloads to combine with `copilot-managed-runtime`
   *(Note clearly if they mention "apps" that **Managed Apps (CMR / `ms` CLI)** and **Power Apps Code Apps (`pa` CLI)** are separate products.)*
2. Confirm which existing host they use (`CopilotApp`, `CopilotCli`,
   `ClaudeCode`, or VS Code's manual UI). Never install or substitute another
   agent host, and never accept a `Install GitHub Copilot CLI? [y/N]` launcher
   prompt—if a selected CLI is missing, show `Setup.ps1`'s official install URL.
3. **If Power Platform or Both was chosen — Multi-select UI rule:** users
   commonly want **multiple** Power Platform workloads at once. **Never** list
   individual plugins as single-select `choices` in `ask_user` (in Copilot,
   clicking one choice submits immediately and blocks picking several). Use
   checkboxes only if the host natively supports `multiSelect: true`; otherwise
   display the numbered 1–11 Power Platform catalog in chat and ask via freeform
   `ask_user` (omit `choices`, e.g. *"Reply with one or more numbers or names
   such as `1, 2, 6`, `all`, or `marketplace`"*) or multi-plugin bundle presets.
   When **Both** was chosen, append `copilot-managed-runtime` to their chosen
   Power Platform plugin IDs (`-Plugins "<pp-ids>,copilot-managed-runtime"`) so
   `Setup.ps1` computes the combined union of prerequisites (automatically
   requiring Node 24.11.0+, Git with GCM, and `@microsoft/cmr-cli`).
4. If Power Platform or Both was chosen, confirm whether they also want optional
   **Copilot Studio MCP** registration (adds `node` to prerequisites if not
   already included).

## Step 2: check and install only the required prerequisites

Run an offline, read-only check scoped to their choice:

```powershell
# Copilot Managed Runtime only (checks Git + GCM, Node >= 24.11.0, and @microsoft/cmr-cli):
.\Setup.cmd -CheckOnly -Plugins "copilot-managed-runtime" -Prerequisites FromPlugins

# Power Platform + Copilot Managed Runtime combined:
.\Setup.cmd -CheckOnly -Plugins "model-apps,copilot-managed-runtime" -Prerequisites FromPlugins

# Selected Power Platform plugins (CLI, CopilotApp, or omit -PluginHost for VS Code UI):
.\Setup.cmd -CheckOnly -PluginHost CopilotCli -Plugins "canvas-apps,power-automate" -Prerequisites FromPlugins

# Marketplace only (PowerPlatform, CopilotManagedRuntime, or Both):
.\Setup.cmd -CheckOnly -PluginHost CopilotCli -MarketplaceOnly -Marketplace CopilotManagedRuntime -Prerequisites FromPlugins

# Full 5-tool Power Platform workstation setup (add -IncludeCmr to also include CMR CLI):
.\Setup.cmd -CheckOnly
```

Explain what is `[READY]`, what is missing, and any printed workload notes in
plain English. Obtain **explicit prerequisite approval**, then install only the
resolved prerequisites:

```powershell
.\Setup.cmd -Install -Accept -NonInteractive -Plugins "copilot-managed-runtime" -Prerequisites FromPlugins
```

(Pass the exact same approved `-Plugins` / `-Prerequisites` / `-IncludeCmr` flags.)
Stop on installer failure (`3`) or Windows reboot requirement (`3010`).

## Step 3: add the marketplace(s) and selected plugins

Keep `-Prerequisites FromPlugins` on selective reruns and omit `-Install -Accept`
so plugin-only approval never installs unapproved tools. Never run Microsoft's
broad remote `scripts/install.js`.

- **CLI hosts (`CopilotCli` or `ClaudeCode`):**
  Inspect `copilot/claude plugin marketplace list --json` and `plugin list --json`
  on the chosen CLI only, show the delta, obtain plugin approval, and run:
  ```powershell
  # Copilot Managed Runtime only:
  .\Setup.cmd -NonInteractive -PluginHost CopilotCli -Plugins "copilot-managed-runtime" -Prerequisites FromPlugins -AcceptPlugins

  # Power Platform + Copilot Managed Runtime combined (adds both official marketplaces):
  .\Setup.cmd -NonInteractive -PluginHost CopilotCli -Plugins "dataverse,model-apps,copilot-managed-runtime" -Prerequisites FromPlugins -AcceptPlugins

  # Marketplace-only preparation (-Marketplace PowerPlatform | CopilotManagedRuntime | Both):
  .\Setup.cmd -NonInteractive -PluginHost CopilotCli -MarketplaceOnly -Marketplace Both -Prerequisites FromPlugins -AcceptPlugins
  ```
  (Use `ClaudeCode` when Claude Code was chosen.)
- **GitHub Copilot desktop app (`CopilotApp` — confirm each dialog in order):**
  `ghapp://` prompts open asynchronous in-app modals (`exit 4`)—**never jump
  ahead to Step 4 while modals are unconfirmed!** Reuse the exact workloads
  chosen in Step 1:
  1. **Add each needed marketplace one at a time & wait:**
     - If Power Platform plugins are selected: run
       `.\Setup.cmd -NonInteractive -PluginHost CopilotApp -MarketplaceOnly -Marketplace PowerPlatform -Prerequisites FromPlugins -AcceptPlugins`
       and **pause with `ask_user`** until the user confirms clicking **Allow -> Add**
       (`✓ Added power-platform-skills marketplace`).
     - If Copilot Managed Runtime is selected: run
       `.\Setup.cmd -NonInteractive -PluginHost CopilotApp -MarketplaceOnly -Marketplace CopilotManagedRuntime -Prerequisites FromPlugins -AcceptPlugins`
       and **pause with `ask_user`** until the user confirms clicking **Allow -> Add**
       (`✓ Added Copilot-Managed-Runtime marketplace`).
  2. **Open each chosen plugin one at a time & wait:** run
     `.\Setup.cmd -NonInteractive -PluginHost CopilotApp -Plugins "<single-id>" -SkipMarketplace -Prerequisites FromPlugins -AcceptPlugins`
     for one plugin at a time (including `copilot-managed-runtime` when chosen;
     include the printed fallback link in chat) and **pause with `ask_user`
     after each plugin** until the user confirms it is installed under
     **Customize > Installed**.
- **VS Code without CLI:** guide **Customizations > Browse > Configure
  Marketplaces > Add Marketplace...** and enter `microsoft/power-platform-skills`
  and/or `microsoft/Copilot-Managed-Runtime`, then click **Install** beside each
  chosen plugin and wait for confirmation before Step 4.
- **Optional Copilot Studio MCP:** only if separately requested and approved,
  **run this directly in the same conversation** (do **not** send a Copilot
  desktop app user out to find the setup folder in a separate PowerShell
  window):
  ```powershell
  .\Setup.cmd -NonInteractive -CopilotStudioHost CopilotApp -AcceptCopilotStudio -Prerequisites "node"
  ```
  (Use `CopilotCli` or `ClaudeCode` for those hosts.) `Setup.ps1` edits
  `%USERPROFILE%\.copilot\mcp-config.json` with atomic replacement, a private
  backup, and concurrent-write detection—simply ask the user not to edit **Customize > MCP** at the same time. Only fall back to
  closing the host first (and print the exact full `cd "<setup-folder>"` path)
  if `Setup.ps1` stops on a concurrent-write conflict. Immediately after
  registration succeeds on `CopilotApp` (and after installing personal skills
  if also approved), **clearly tell the user to restart the GitHub Copilot
  desktop app via Windows Task Manager** (`Ctrl+Shift+Esc` > **End task** on
  **GitHub Copilot**, then reopen it) so the new MCP server and skills load.

## Step 4: environment connections & personal router skills (after Step 3!)

**Hard gate:** never ask to connect an environment while Step 3 confirmations
are still pending.

Once Step 3 is complete:
1. **If Copilot Managed Runtime ONLY was chosen:**
   - Explain clearly that CMR apps sign in separately to your personal developer
     environment via `ms auth login` (or when you run
     `/copilot-managed-runtime:create-app` / `/copilot-managed-runtime:init-app`).
   - Do **not** push PAC/Azure/Dataverse connection onboarding unless they say
     they also want to connect a Dataverse/Power Platform environment as a data
     source.
2. **If Power Platform or Both was chosen (or the user wants Dataverse data
   sources):** ask whether they want to run persistent connection setup now. If
   yes, **always read and follow
   [`skills/power-platform-connect/SKILL.md`](../power-platform-connect/SKILL.md)**
   end to end—never improvise a bare `pac auth create` one-liner:
   - Connect **PAC CLI** (`pac`) when installed and used by their plugins.
   - Connect **Azure CLI** (`az`—reusing `%USERPROFILE%\.azure` when empty or
     matching the primary tenant so bundled FlowAgent inherits it automatically,
     or isolating additional tenants in `%LOCALAPPDATA%\PowerPlatformSetup\azure\<alias>`)
     when installed and used by their plugins (`model-apps`, `power-pages`,
     `power-automate`, `process-intelligence`, `pcf`, `mobile-app`, `dataverse`).
   - Check whether the **`power-automate` plugin** (`flowagent` MCP) is
     installed: if visible, run approved read-only `whoami`/`doctor` and offer
     to link `"flowagent"` into `<alias>.json` (or register `flowagent-<alias>`
     with `AZURE_CONFIG_DIR` + `PA_LOGIN_HINT` when using an isolated
     multi-tenant Azure directory)—do not stop right after Copilot Studio MCP
     without checking FlowAgent.
   - Check whether the **`dataverse` plugin** is installed: if installed (and
     no working Dataverse MCP is already signed in for the environment), offer
     **optional Dataverse CLI (`@microsoft/dataverse`) first** (**Yes** or
     **Skip — optional, can be set up later**), then register
     `dataverse-<alias>` MCP using the matching transport: **local stdio
     proxy** (`type: "local"`) if Dataverse CLI was installed & signed in, or
     **Direct HTTP** (`<environmentUrl>/api/mcp`) on GitHub Copilot if
     Dataverse CLI was skipped (if either sign-in fails, let them skip
     cleanly as optional for later and continue to Copilot Studio & FlowAgent).
     If `dataverse` is not installed, let them cleanly skip Dataverse MCP, add
     Direct HTTP Dataverse MCP anyway, or install the `dataverse` plugin first.
   - Save the approved token-free `%LOCALAPPDATA%\PowerPlatformSetup\connections\<alias>.json`
     record (including mapped per-environment MCP server IDs). If an installed
     plugin's `PreToolUse` hook (e.g. `model-apps@power-platform-skills`) fails
     on Windows with `"hook errored"` while writing `mcp-config.json`, ask the
     user to toggle that plugin off temporarily in **Customize > Installed**,
     retry the approved write, and toggle it back on.
3. **Recommend installing the personal user skills** for Power Platform / Both
   users (whether connecting now or later, with separate approval):
   ```powershell
   .\Setup.cmd -NonInteractive -ConnectionSkillHost CopilotApp -AcceptConnectionSkill -Prerequisites "git"
   ```
   (Use `CopilotCli` or `ClaudeCode` for those hosts.) This installs both
   `power-platform-connect` and `power-platform-router` into `~/.copilot/skills/`
   (or `~/.claude/skills/`) so future Projects and child sessions automatically
   reuse saved environments and confirm **Environment X and Solution Y**.
4. **Restart handoff when needed:** if `PATH` changed or newly registered
   plugins, personal skills, or MCP servers (such as Copilot Studio MCP) need a
   host reload, explain why and give a short, PII-free resume prompt listing
   completed stages, chosen host, and plugin IDs. For the **GitHub Copilot
   desktop app**, always give explicit restart steps:
   - Tell the user to **fully restart GitHub Copilot via Windows Task Manager**—do
     not just click `X` (which often leaves background processes running in the
     tray so new `PATH` tools, MCP servers, or personal skills fail to load):
     1. Press **`Ctrl+Shift+Esc`** to open **Windows Task Manager**.
     2. Select **GitHub Copilot** and click **End task**.
     3. Reopen **GitHub Copilot**.
   - After reopening, check **Customize > Installed** (under **Skills** and
     **MCP**) and toggle `power-platform-connect`, `power-platform-router`, and
     plugin skills **on** if any appear switched off.
   - Before the first CLI sign-in in Step 4 (skip if existing sessions already
     work), ask the user once to choose **Interactive browser / Windows sign-in
     (OAuth — recommended, works with Conditional Access policies that block
     device codes)** or **Device code**. During interactive browser sign-in,
     remind them to check Microsoft Edge / their taskbar (`Alt+Tab`) if the
     window opens behind the app (or give them the exact command—including
     `$env:AZURE_CONFIG_DIR` for `az login`—to run in their own PowerShell
     window). Whenever device-code sign-in is chosen, extract the code from
     terminal output and display it **in bold** (`**CODE**`) with
     `[Sign in to your account](https://login.microsoftonline.com/common/oauth2/deviceauth)`
     directly inside the `ask_user` prompt.
