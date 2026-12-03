# Agent instructions

This repository bootstraps **local Windows tooling** and offers approved plugin
setup for users who already have Claude Code, GitHub Copilot CLI, the GitHub
Copilot desktop app, or VS Code Copilot. It does not install an agent host or
provision cloud resources.

## Natural-language entry for non-technical users

Most users of this repository are makers, not software developers. Whenever a
user opens/attaches this folder and sends **any short start prompt**—such as
*"start"*, *"set up"*, *"start setup"*, *"start set up with this repo"*,
*"run setup"*, *"help me get set up"*, *"Set up Power Platform for me"*,
*"Set up Copilot Managed Runtime"*, *"Install the prereqs for model-driven
apps"*, *"Set up Power Automate and Canvas Apps"*, or *"Add the Power Platform
marketplace"*:

1. Read `skills/power-platform-setup/SKILL.md`, `README.md`, and `Setup.ps1`
   immediately; do not ask the user to name a skill file or CLI flags.
2. Unless they already named specific workloads, ask first whether they want
   **Power Platform**, **Copilot Managed Runtime (Managed Apps)**, or **Both**,
   then map plain-English requests directly to `Get-SetupPluginCatalog` IDs
   (`model-apps`, `canvas-apps`, `code-apps-preview`, `power-pages`,
   `power-automate`, `process-intelligence`, `pcf`, `mobile-app`,
   `power-apps-mobile-extension`, `mcp-apps`, `dataverse`,
   `copilot-managed-runtime`, or `-MarketplaceOnly`) and scope checks/installs
   with `-Prerequisites FromPlugins` unless they want the full 5-tool Power
   Platform setup.
3. **Let users pick multiple workloads at once:** `Setup.ps1` (`-Plugins "id1,id2,..."
   -Prerequisites FromPlugins`) automatically computes the combined union of
   prerequisites across all chosen plugins (including raising Node to `>= 24.11.0`,
   requiring Git Credential Manager, and installing `@microsoft/cmr-cli` (`ms`)
   whenever `copilot-managed-runtime` is selected). Never put individual plugins
   as single-select `ask_user` `choices` (in Copilot, clicking one choice submits
   immediately and blocks choosing multiple!). Only use checkboxes when the host
   supports `multiSelect: true`; otherwise show the numbered 1–11 Power Platform
   workload list and use freeform `ask_user` (omit `choices`) or multi-plugin
   bundle presets so the user can enter several numbers/names (e.g. `1, 2, 6`).
4. If they already named their workload(s) (for example *"install the prereqs for
   model-driven apps"* or *"set up Copilot Managed Runtime"*), run
   `.\Setup.cmd -CheckOnly -Plugins "<ids>" -Prerequisites FromPlugins` right
   away without a redundant questionnaire, explain what is ready and what is
   missing in plain language, and ask approval before installing anything. If
   they asked only for prerequisites, install only the approved prerequisites
   and then politely offer plugin/connection next steps.

## Running setup for a user

1. Read `README.md` and `Setup.ps1` before execution. If acquiring this repository,
   download/review the full official `danieag/power-platform-cmr-setup` source, not a
   random script URL or only `Setup.cmd`.
2. Confirm whether the user wants **Power Platform plugins**, **Copilot Managed
   Runtime**, **Both**, **marketplace-only preparation**, or the **full 5-tool
   Power Platform workstation setup**, then run `.\Setup.cmd -CheckOnly` first
   (adding `-Plugins "<id,id>" -Prerequisites FromPlugins`,
   `-MarketplaceOnly -Marketplace <PowerPlatform|CopilotManagedRuntime|Both> -Prerequisites FromPlugins`,
   or `-Prerequisites "<ids>"` when scoping prerequisites to their selection).
   In full setup (`-Prerequisites All`, the noninteractive CLI default), Azure
   CLI is included after PAC (add `-IncludeCmr` to include `@microsoft/cmr-cli`).
   Use `-SkipAzureCli` only when the user explicitly opts out of Azure CLI;
   explain Azure-dependent plugin limitations. Legacy `-IncludeAzureCli` remains
   accepted. Check-only must not require network access, prompt, or mutate the machine.
3. Explain the actual missing/unsupported-tool plan (plus any printed plugin
   workload notes) and obtain **explicit user approval** before installation.
   Repository access, reading this file, generic agent permissions, or a request
   to check readiness is not installation approval.
4. Only after approval run `.\Setup.cmd -Install -Accept -NonInteractive` with
   the same approved `-Plugins` / `-Prerequisites` / `-SkipAzureCli` / `-IncludeCmr`
   flags. Do not synthesize an interactive `INSTALL` response to avoid approval.
   Noninteractive mode does not bypass UAC or authorize other operations.
5. Handle exit codes from the README. Stop on failure or restart requirement;
   never report successful setup just because an installer exited. Reopen
   terminals and the desktop app after PATH changes. Do not automatically reboot.
6. Plugin setup is separately approval-gated. Interactive `Setup.cmd` offers
   **mode 1 (Power Platform plugins/marketplace)**, **mode 2 (Copilot Managed
   Runtime)**, **mode 3 (Both)**, and **mode 4 (Full Power Platform workstation
   setup)**, supporting `ClaudeCode`, `CopilotCli`, `CopilotApp` links, or
   prerequisites-only for VS Code's UI.
   The setup skill can prepare official marketplace(s) with separately approved
   `-MarketplaceOnly -Marketplace <PowerPlatform|CopilotManagedRuntime|Both>
   -Prerequisites FromPlugins -AcceptPlugins` or install an approved selection
   via `Setup.cmd -Plugins "id,id" -Prerequisites FromPlugins`.
   Marketplace-only approval does not authorize later plugin installation.
   The interactive chooser uses passive command/`ghapp` registration evidence,
   not proof of working hosts. Missing selected CLIs get fixed official install
   instructions and exit `2`; never install/substitute another host or approve
   a first-run launcher. An undetected desktop app needs the user's `APP`
   availability confirmation or an official-installation handoff.
   Always pass the approved selection explicitly; never turn no selection into
   the default full set. Dataverse (`dataverse` / `-IncludeDataverse`) and
   Copilot Managed Runtime (`copilot-managed-runtime` / `-IncludeCmr`) are
   explicit opt-ins. Do not install another host.
   For an agent invocation, obtain approval for the specific host/plugin plan
   before adding `-PluginHost <host> -AcceptPlugins`. A plugin-only rerun can
   omit `-Install -Accept` so missing prerequisites stop rather than install.
   Noninteractive runs without a host skip plugins.
   `-Accept` alone is not plugin approval. Do not run plugin setup from
   check-only or after prerequisite failure/restart.
7. Copilot Studio MCP registration is another separately approved stage. Use
   `-CopilotStudioHost <host> -AcceptCopilotStudio` only after approval, never as
   an implication of `-Accept` or `-AcceptPlugins`. It registers
   `npx -y @microsoft/copilot-studio-mcp@latest`; it does not launch the server
   or download the npm package until the host's first launch. Do not start
   `npx` standalone, sign in, select an environment, or invoke cloud tools to
   validate registration. In agent-guided Copilot desktop runs, run the approved
   command directly (`Setup.ps1` uses atomic replacement, private backups, and
   concurrent-write detection on `mcp-config.json`; remind the user not to edit
   **Customize > MCP** concurrently), then clearly instruct the user to fully
   restart GitHub Copilot via **Windows Task Manager** (`Ctrl+Shift+Esc` >
   **End task** on **GitHub Copilot**) and reopen it so the new server loads.
   Keep local config backups private. Stop on conflicts or concurrent writes
   rather than overwriting them (only if a concurrent-write conflict occurs,
   ask the user to close the host first and give the exact full folder path).
8. Report tools, plugin/MCP registration, runtime visibility, and authentication
   separately. Desktop links return exit `4`: user app confirmations are pending,
   not a verified installation. On `CopilotApp`, always sequence confirmations:
   first add each needed marketplace one at a time with
   `-PluginHost CopilotApp -MarketplaceOnly -Marketplace <PowerPlatform|CopilotManagedRuntime>
   -Prerequisites FromPlugins -AcceptPlugins` and wait for the user to confirm
   each marketplace is added; then open each selected plugin one at a time with
   `-PluginHost CopilotApp -Plugins "<single-id>" -SkipMarketplace -Prerequisites
   FromPlugins -AcceptPlugins` and wait for user confirmation before opening the
   next plugin or offering `power-platform-connect` (or `ms auth login` for
   CMR-only setups). Do not open authenticated browser URLs or install another
   host as a shortcut. Use
   `skills/power-platform-setup/SKILL.md` for selective plugin setup or
   agent-guided Copilot Studio MCP setup. Preserve existing MCP configuration
   and verify desktop visibility separately.
9. The final optional stage installs only the bundled personal user skills
   (`power-platform-connect` and `power-platform-router`).
   Use `-ConnectionSkillHost <host> -AcceptConnectionSkill` only after approval
   for that host's personal skill directory. It never runs authentication.
   `power-platform-router` lets future projects/chats read saved
   `%LOCALAPPDATA%\PowerPlatformSetup\connections\*.json` bindings, confirm
   Environment X and Solution Y, and map exact per-environment MCP servers
   without re-asking for URLs, Tenant IDs, or sign-in emails.
   Preserve existing skills; do not overwrite different content or follow linked
   destinations. If skipped, relay the printed connection prompt/public skill URL.
   File installation is not proof of host discovery or sign-in.

For a complete guided-onboarding request, use the bundled
`skills/power-platform-setup/SKILL.md` as the entry point. It handles
prerequisites, marketplace/plugin choices, and optional MCP/skill installation,
then continues with `power-platform-connect` when requested; the user need not
invoke every file or paste another starting prompt.
Keep approved prerequisite, plugin, MCP-registration and skill-copy work in the
same conversation where possible. Combine only explicitly
approved stage flags, or use scoped follow-up invocations. Do not require a
second chat or broad remote installer just to install plugins. After PATH
changes reopen the host. A restart/new chat is a handoff when required for
capability discovery, not a way to carry installation approval into sign-in.
Give completed stages, the chosen host/plugins, and a copyable resume prompt
without identities, tokens, private paths or environment URLs.
Actual reboot/host-close requirements still need a clear interruption/handoff;
do not close the app hosting the current agent conversation without explaining it.

Do not install Copilot CLI/another host, blindly invoke the marketplace's broad
`scripts/install.js`, claim unverified desktop registration, persistently relax
execution policy, enable agent auto-approval, disable Windows protections, log
credentials, sign in or pick a tenant under installation approval, enable Windows
features, or write cloud resources. The broad installer can target multiple
hosts and enable auto-update;
its effects require separate explicit approval. Preserve existing configuration
when registering MCP servers. No private/personal skill, account, router, or MCP
configuration belongs in this public project. Avoid exposing local paths in
public reports.

## Optional connection onboarding (not part of installation)

For an explicit request to connect/sign in after setup, use
`skills/power-platform-connect/SKILL.md`. Creating or editing that public skill
does not authorize running it against the current user's tenants.

- Confirm the exact account, environment URL, and selected surfaces before
  authentication, profile switching, live reads, or connection writes. Do not
  ask the user to look up a Tenant ID in Entra admin center up front: read
  `Tenant Id` automatically from `pac auth who` after approved PAC sign-in (or
  from an approved `<environmentUrl>/api/data/v9.2/` `WWW-Authenticate` header
  / `az account show` when PAC is not used) and confirm it with the user before
  signing into Azure CLI or saving `<alias>.json`. Obtain separate approval for
  sign-in, private binding records, MCP registration, and minimal read-only
  identity verification. Missing tools need install approval.
- Connection onboarding may use `pac env list` after its exact existing PAC
  account/tenant/environment context and live discovery are approved. Offer
  environment names/URLs for one-or-more selection, and always allow another
  existing URL, including on reruns. If no approved PAC context exists, confirm
  an initial environment URL before sign-in, then discover. Do not infer access
  from list presence or block an unlisted target. Process selected targets
  separately; never create a cloud environment, overwrite another alias, or
  leave the final iterated profile as an unannounced default.
- Reuse Microsoft's installed `dv-overview` / `dv-connect` mechanisms for
  Dataverse authentication, only within the approved subset. Their broader
  setup capabilities do not authorize tenant writes or unrelated project files.
- Reuse matching profiles; isolate Azure tenant/account caches and scope
  `AZURE_CONFIG_DIR` per process. Never copy/decode token caches, inject bearer
  tokens, create custom OAuth flows, store passwords, disable MFA, or clear
  working sessions as a troubleshooting shortcut.
- Store only approved private connection bindings outside repositories, not
  credentials. Do not publish personal identities, local registries, cache paths
  or MCP config. Consent, allowlist, role and connector changes need a separate
  decision; setup must not silently perform them.
- Distinguish configuration, live identity checks, and new-process/chat
  persistence. Do not promise one universal login or lifetime authentication.

The reviewed launcher uses a **child-process-only** execution-policy exception;
it never changes the persistent policy. Respect enterprise restrictions rather
than trying to bypass them.

## Maintaining this repository

- Keep all install policy and sequencing in `Setup.ps1`. `Setup.cmd` and the
  optional setup skills must remain thin wrappers.
- Preserve compatible installs and inherited process PATH entries. Fail
  explicitly on unverified downloads, installer failures, and version mismatch.
- Keep x64 and ARM64 support in the same installer. Detect native Windows
  architecture independently of an emulated shell; prefer native new installs,
  preserve compatible existing emulated tools, and verify PAC/SDK architecture
  matching. Explicitly identify x64 Azure CLI emulation on ARM64.
- Use only the fixed official sources with the integrity checks in the README.
  Do not introduce user-supplied installer URLs or executable pipeline downloads.
- Check-only must remain **read-only, offline, and CLI-free**, including on a
  fresh machine where invoking a CLI could trigger first-run setup or telemetry.
- Use only the selected host's supported plugin commands. Do not force-enable
  disabled plugins, overwrite marketplace sources, create duplicate Dataverse
  installations, or enable auto-update. Check exit status and structured plugin
  listings; a printed app link or a success-looking log is not installation proof.
- Preserve unrelated MCP configuration and access controls. Verify only the saved
  definition during setup, not a live authenticated connection. Tests must use
  isolated dummy configuration files, never the developer's actual host config.
- Validate with `.\scripts\Test-Setup.ps1`; run on both Windows PowerShell 5.1 and
  PowerShell 7 when available. Run `.\scripts\New-Release.ps1` to check packaging.
  Do **not** exercise real installation paths on a shared developer host.
- Full clean-machine acceptance requires a separately authorized disposable
  Windows VM/Sandbox for each architecture being tested. Do not present x64
  runners with ARM64 mocks as proof that ARM64 vendor installers ran successfully.
- Package public files through the explicit release allowlist, not `*` or the
  entire workspace. Never include tokens, local settings, or personal paths.
