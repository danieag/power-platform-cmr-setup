# Power Platform and Copilot Managed Runtime setup for Windows

Set up a Windows PC (Intel/AMD x64 or ARM64 Windows 11) for Microsoft's
[Power Platform plugins](https://github.com/microsoft/power-platform-skills)
and/or [Copilot Managed Runtime](https://github.com/microsoft/Copilot-Managed-Runtime)
(Managed Apps) in **GitHub Copilot** (desktop app, VS Code, or CLI) or **Claude Code**.

- **Pick your track & install only what you need:** choose **Power Platform**, **Copilot Managed Runtime**, or **Both**, and `Setup.cmd` checks and installs **only** the Windows prerequisites your selections require (or choose full 5-tool Power Platform workstation setup).
- **Approval-gated & safe:** checks are offline and read-only; every install, plugin, MCP server, and sign-in step asks before changing anything.
- **Persistent environment routing:** connect Power Platform environments once with `power-platform-connect`, and `power-platform-router` lets future projects confirm **Environment X and Solution Y** without re-asking for URLs, Tenant IDs, or emails.

![Power Platform and Copilot Managed Runtime Setup — visual overview](docs/media-bank/setup-overview.webp)

---

## Quick start

1. Click **Code > Download ZIP** on [this repository](https://github.com/danieag/power-platform-cmr-setup) *(or download the latest packaged `.zip` from [Releases](https://github.com/danieag/power-platform-cmr-setup/releases) — v1.0.0 is also archived there if you ever need the Power Platform-only baseline)*.
2. Right-click the downloaded ZIP, choose **Extract All**, and open the extracted folder.

Choose **Option A (use your AI agent)** or **Option B (double-click `Setup.cmd`)**—both run the same `Setup.ps1` script.

<a id="alternative-b-download-this-folder-and-run-one-prompt-in-your-agent"></a>

### Option A: ask your AI agent (easiest)

1. Open **GitHub Copilot** (desktop app, VS Code, or CLI) or **Claude Code** and **attach/open the extracted folder** (in the Copilot desktop app: **+ > Add local folder or repository**). You do not need Git installed first.
2. Type one short prompt:

> Start set up with this repo

*(Even `"Help me get set up"`, `"Start setup"`, or `"Set up"` works—opening this folder automatically loads the setup guide, so your agent knows to ask what you want to build, check/install only the missing tools with your approval, add your plugins, and guide you on connecting.)*

Or name what you want directly in plain English:

- *"Set up Copilot Managed Runtime."*
- *"Install the prerequisites for Model-driven apps."*
- *"Set up Canvas apps, Power Automate, and Copilot Managed Runtime."*
- *"Just add the Power Platform marketplace."*

**Full step-by-step screenshots:** see the **[Visual Walkthrough & Media Bank](docs/media-bank.md)** *(screenshots are viewable on GitHub and excluded from `.zip` downloads so the download stays tiny)*.

<details>
<summary>Preview screenshots: attach repository, select multiple workloads, confirm marketplace, and verified end result</summary>

Attach the setup repository and send the short prompt:

![Copilot menu option to add a GitHub repository or local folder](docs/media-bank/01-copilot-app-new-session-add-menu.png)

![GitHub Copilot desktop app with the short setup prompt in the composer](docs/media-bank/03-copilot-app-new-session-start-setup.png)

Pick one or multiple Power Platform workloads at once:

![Multi-workload selection prompt showing the numbered 1–11 Power Platform catalog](docs/media-bank/05-select-multiple-power-platform-workloads.png)

On the GitHub Copilot desktop app, Setup opens the native `Add plugin marketplace?` dialog directly inside the app (`Allow` -> `Add`), waits for your confirmation, and then opens each selected plugin's install prompt one by one before offering environment connection:

![Copilot desktop app Add plugin marketplace confirmation dialog](docs/media-bank/07-copilot-app-allow-marketplace-modal.png)

At the end of guided setup and environment connection, every selected prerequisite, plugin, personal skill, and MCP server is verified together:

![Completed Power Platform setup summary showing all five prerequisites, plugins, personal skills, and verified PAC, Azure CLI, Dataverse MCP, Copilot Studio MCP, and FlowAgent MCP](docs/media-bank/23-setup-completed-all-five-surfaces-verified.png)

</details>

<details>
<summary>What to expect: full step-by-step questions, recommended answers &amp; when to restart GitHub Copilot</summary>

#### When do you actually need to restart GitHub Copilot?

You need **at most 2 full restarts** (and **only 1** if you skip Dataverse MCP):

| Restart | When | Why it's required |
|---|---|---|
| **Restart #1** *(always required)* | End of **Phase 1** (after prerequisites, plugins, Copilot Studio MCP, and personal skills finish) | Batches everything into one reload so Copilot discovers: **(1)** new Windows `PATH` tools (`git`, `node`, `dotnet`, `pac`, `az`), **(2)** plugin-bundled MCPs like `flowagent`, **(3)** `copilot-studio` in `mcp-config.json`, and **(4)** personal skills in `~/.copilot/skills/`. |
| **Restart #2** *(only if `dataverse-<alias>` or multi-tenant `flowagent-<alias>` was added)* | End of **Phase 2** | Loads newly written `mcp-config.json` entries. **Not needed** if you skipped Dataverse MCP and used the standard `flowagent` on `%USERPROFILE%\.azure`. |

> **How to do a real restart on Windows:** Clicking **`X`** can leave GitHub Copilot running in the background tray so new skills or MCPs don't appear. Instead, press **`Ctrl+Shift+Esc`** to open **Windows Task Manager**, select **GitHub Copilot** → click **End task**, and reopen **GitHub Copilot**.

#### Phase 1 — Tools, plugins, Copilot Studio MCP &amp; personal skills (`power-platform-setup`)

| # | Question you will get | Recommended answer |
|---|---|---|
| **1** | **Which product track do you want to set up?** *(Power Platform / Copilot Managed Runtime / Both)* | **Power Platform** *(or **Both** if you also want Managed Apps / `ms` CLI)* |
| **2** | **Which app are you using?** *(GitHub Copilot desktop / Copilot CLI / Claude Code / VS Code)* | **GitHub Copilot desktop app** (`CopilotApp`) |
| **3** | **Which Power Platform workloads do you want?** *(numbered 1–11 list)* | Type all numbers you want in one reply, e.g. **`1, 2, 3, 5, 8`** *(Model-driven, Canvas, Code Apps, Power Automate, Dataverse)* |
| **4** | **Do you also want optional Copilot Studio MCP registered?** | **Yes** *(if you plan to build/manage Copilot Studio agents)* |
| **5** | *(After read-only check)* **Approve installing the missing Windows prerequisites?** | **Yes** *(approve Windows UAC prompts if Node / .NET / Azure CLI install)* |
| **6** | **Approve adding the official marketplace and your selected plugins?** | **Yes** |
| **7** | **In-app dialog: `Add plugin marketplace?` (`microsoft/power-platform-skills`)** + confirmation prompt | Click **Allow → Add** in the dialog, then reply **Done** *(repeat once for `Copilot-Managed-Runtime` if you picked **Both**)* |
| **8** | **In-app dialog for each selected plugin (one at a time)** + agent waits after each | Click **Install** in each dialog, confirm it appears under **Customize → Installed**, then reply **Done** for each |
| **9** | **Approve registering Copilot Studio MCP (`copilot-studio`)?** | **Yes** *(the agent runs `Setup.cmd` directly in chat — don't edit **Customize → MCP** while it saves)* |
| **10** | **Approve installing personal skills (`power-platform-connect` &amp; `power-platform-router`)?** | **Yes** *(copies both into `~/.copilot/skills/` so future projects remember your environment)* |

**Restart #1 (Required before Phase 2):**
1. **Task Manager (`Ctrl+Shift+Esc`) → GitHub Copilot → End task**, then reopen **GitHub Copilot**.
2. Open **Customize → Installed → Skills** and verify **`power-platform-connect`**, **`power-platform-router`**, and your plugin skills are toggled **on**.
3. Open a chat and paste the **resume prompt** the agent gave you at the end of Phase 1.

#### Phase 2 — Sign-in, environment binding &amp; all MCPs (`power-platform-connect`)

| # | Question you will get | Recommended answer |
|---|---|---|
| **11** | **How do you want to choose your environment?** *(Discover via PAC / Reuse saved / Enter URL manually)* | **Discover environments** *(or **Enter an existing environment URL manually** if you already have your URL handy)* |
| **12** | **What is your Environment URL?** *(manual URL or initial PAC sign-in context)* | Paste your Dataverse URL from Power Platform admin center, e.g. `https://yourorg.crm4.dynamics.com` *(not `make.powerapps.com`)* |
| **13** | **What is your work or school sign-in email?** | Your Microsoft work email (e.g. `name@company.com`) — no Tenant ID lookup needed; it is auto-detected from PAC |
| **14** | **Approve checking local PAC profiles and saved connections?** | **Yes** |
| **15** | **How would you like to sign in?** *(Browser/Windows OAuth vs Device code)* | **Browser / Windows sign-in (OAuth — recommended)** — works even when Conditional Access blocks device codes *(pick Device code only if you juggle multiple tenant Edge profiles and your org allows it)* |
| **16** | **Approve PAC CLI sign-in?** | **Yes** → check **Microsoft Edge / taskbar (`Alt+Tab`)** and pick your work account *(agent reads `Tenant Id`, `Environment Id`, and `Organization Id` from `pac auth who`)* |
| **17** | *(If discovering)* **Approve `pac env list` and choose which environment(s) to save?** | **Yes**, then pick the environment(s) from the list |
| **18** | **Confirm auto-detected Tenant ID, connection nickname (alias), and tools to connect** | Confirm the detected **Tenant ID**, enter a short nickname (e.g. `dev-env`), and confirm your tools (**PAC, Azure CLI, Dataverse MCP, Copilot Studio MCP, FlowAgent MCP**) |
| **19** | **Approve Azure CLI sign-in?** *(uses `%USERPROFILE%\.azure` on a clean/single-tenant PC so FlowAgent inherits it automatically)* | **Yes** → sign in via **Microsoft Edge / taskbar (`Alt+Tab`)** |
| **20** | **Optional Dataverse CLI (`@microsoft/dataverse`)** *(asked before Dataverse MCP if not already signed in)*: **Yes** *(local stdio proxy)* or **Skip** *(optional — can be set up later)*? | **Copilot Desktop App (recommended):** **Yes** (installs `@microsoft/dataverse`, signs in via `dataverse auth create`, avoids Desktop App HTTP OAuth issues). If your org blocks Dataverse CLI admin consent (`0c412cc3-...`) or npm, choose **Skip** — onboarding continues cleanly. |
| **21** | **Approve registering `dataverse-<alias>` in `mcp-config.json`?** | **Yes** *(saves `"type": "local"` stdio proxy if Step 20 succeeded, or `"type": "http"` if skipped; don't edit **Customize → MCP** while it saves)* |
| **22** | **Copilot Studio MCP:** Approve connecting &amp; selecting your environment | **Yes** → click **Sign in** under **Customize → Installed → `copilot-studio`** (or follow the server's sign-in prompt); the agent selects your environment automatically |
| **23** | **Power Automate FlowAgent MCP:** Approve read-only `whoami` / `doctor` check and linking `"flowagent"` into `<alias>.json`? | **Yes** *(reuses your `%USERPROFILE%\.azure` login automatically — no extra login or duplicate MCP on a clean/single-tenant PC)* |
| **24** | **Approve saving `%LOCALAPPDATA%\PowerPlatformSetup\connections\<alias>.json` &amp; running read-only checks?** | **Yes** *(saves all environment IDs, CLI profiles, and MCP mappings for `power-platform-router`)* |

#### Phase 3 — Final reload &amp; verification

**Restart #2 *(only if `dataverse-<alias>` — or a multi-tenant `flowagent-<alias>` — was added in Phase 2)*:**
*(Skip this if you skipped Dataverse MCP and only used standard `flowagent` + `copilot-studio`.)*

1. **Task Manager (`Ctrl+Shift+Esc`) → GitHub Copilot → End task**, then reopen **GitHub Copilot**.
2. *(Only if you skipped Dataverse CLI and chose Direct HTTP)*: open **Customize → Installed → `dataverse-<alias>` → Sign in**. *(The Dataverse CLI local proxy reuses your CLI sign-in automatically.)*
3. In a new chat, verify everything end-to-end:

```text
Use power-platform-router to verify my saved <alias> connection across PAC, Azure CLI, Dataverse MCP, Copilot Studio MCP, and FlowAgent MCP.
```

</details>

### Option B: double-click `Setup.cmd` yourself

1. Double-click **`Setup.cmd`** (shown in File Explorer as **Setup**). Start as your normal Windows user—Windows will prompt separately if an installer needs administrator permission.
2. Choose what you want to set up:
   - **`1` = Power Platform plugins or marketplace:** pick one or more numbers/IDs (e.g. `2, 3, 7`), `M` (marketplace only), or `A` (all 11), then pick your app. Setup installs **only** the prerequisites those plugins need.
   - **`2` = Copilot Managed Runtime (Managed Apps):** installs **Git (with Credential Manager)**, **Node.js 24.11+**, and **`@microsoft/cmr-cli` (`ms`)** (skipping .NET, PAC, and Azure CLI), then adds the `microsoft/Copilot-Managed-Runtime` marketplace and `copilot-managed-runtime` plugin.
   - **`3` = Both (Power Platform + Copilot Managed Runtime):** pick your Power Platform workloads and combine them with `copilot-managed-runtime` in one pass.
   - **`4` = Full Power Platform workstation setup:** checks and installs all 5 core Power Platform tools (**Git > Node.js/npm > .NET 10 SDK > PAC CLI > Azure CLI**).
3. Review the preflight summary and type **`INSTALL`** to approve any missing tools. For Power Platform workloads, existing Node **22.18+ (22.x), 24 or 26** with npm 10+ is preserved (fresh installs use **24 LTS**); when **Copilot Managed Runtime** is included, Node must be **24.11.0+** with Git Credential Manager. PAC CLI must be **newer than 2.10.0**.
4. Follow or press **Enter** to skip the optional stages:
   - **`PLUGINS` / `MARKETPLACE`:** adds the official marketplace(s) and your chosen plugins in Claude Code CLI, Copilot CLI, or the Copilot desktop app.
   - **`MCP`:** registers `@microsoft/copilot-studio-mcp@latest` (saves config only; does not sign in; restart GitHub Copilot via Task Manager > **End task** afterward so it loads).
   - **`SKILL`:** installs `power-platform-connect` and `power-platform-router` into your personal skills directory (`~/.copilot/skills/` or `~/.claude/skills/`).
5. Reopen your app and terminals if new Windows tools changed `PATH`.

---

## What each workload needs

When you choose one or several workloads, `Setup.ps1` computes the union of their required Windows tools automatically (including `.NET 10 SDK` whenever `PAC CLI` is needed, and Node **24.11.0+** + Git Credential Manager whenever **Copilot Managed Runtime** is included):

### Copilot Managed Runtime (`microsoft/Copilot-Managed-Runtime`)

| Plugin (`-Plugins`) | What it builds | Auto-installed Windows prerequisites | Workload notes |
|---|---|---|---|
| `copilot-managed-runtime` | Microsoft 365 Managed Apps (`ms` CLI, React/Vite) | Git (with GCM), Node.js **24.11.0+** / npm, `@microsoft/cmr-cli` (`ms`) | Skips .NET, PAC, and Azure CLI. Signs in separately via `ms auth login` to its personal developer environment; distinct from Power Apps Code Apps (`pa`). |

### Power Platform Skills (`microsoft/power-platform-skills`)

| Plugin (`-Plugins`) | What it builds | Auto-installed Windows prerequisites | Workload notes |
|---|---|---|---|
| `model-apps` | Model-driven apps & generative pages | Git, Node.js/npm, .NET 10 SDK, PAC CLI (`> 2.10.0`), Azure CLI | Uses PAC, Node 22+, and Azure CLI (`az account get-access-token`). |
| `canvas-apps` | Canvas Apps authoring | Git, .NET 10 SDK | Skips Node, PAC, and Azure CLI. Enable Studio coauthoring on the app. |
| `code-apps-preview` | Power Apps Code Apps (React/Vite) | Git, Node.js/npm | Skips .NET, PAC, and Azure CLI. Uses project-local `pa` CLI during scaffold. |
| `power-pages` | Power Pages websites & portals | Git, Node.js/npm, .NET 10 SDK, PAC CLI (`> 2.10.0`), Azure CLI | Full web, Dataverse, PAC, and Azure toolchain. |
| `power-automate` | Power Automate cloud & desktop flows | Git, Node.js/npm, Azure CLI | Skips .NET and PAC. Uses bundled FlowAgent + `az login`. |
| `process-intelligence` | Process Intelligence / process mining | Git, Node.js/npm, Azure CLI | Skips .NET and PAC. |
| `pcf` | Power Apps component framework controls | Git, Node.js/npm, .NET 10 SDK, PAC CLI (`> 2.10.0`), Azure CLI | Full PCF build, PAC push, and verification toolchain. |
| `dataverse` *(opt-in)* | Dataverse tables, schema, data & solutions | Git, Node.js/npm, .NET 10 SDK, PAC CLI (`> 2.10.0`), Azure CLI | On GitHub Copilot, Dataverse MCP connects directly over HTTP (`<envUrl>/api/mcp`) with no `@microsoft/dataverse` CLI install required; the CLI and optional Python SDK remain available on demand (or for Claude Code's stdio MCP proxy). |
| `mobile-app` | Standalone mobile apps (Private Preview) | Git, Node.js/npm, Azure CLI | Skips .NET and PAC. Upstream docs note Node 24 LTS, Git Bash/WSL, and Power Apps Mobile Preview. |
| `power-apps-mobile-extension` | Native extensions for wrapped Canvas Apps | Git, Node.js/npm, .NET 10 SDK, PAC CLI (`> 2.10.0`) | Skips Azure CLI. Native `.ppmplugin` builds also need JDK 17+ / Android SDK 35 (or macOS Xcode 16+). |
| `mcp-apps` | Codeful MCP server tools & HTML widgets | Git, Node.js/npm, .NET 10 SDK, PAC CLI (`> 2.10.0`) | Skips Azure CLI. PAC/.NET are used when querying Dataverse schemas. |
| *(Marketplace only)* | Add `power-platform-skills` and/or `Copilot-Managed-Runtime` | Git | `-MarketplaceOnly -Marketplace <PowerPlatform\|CopilotManagedRuntime\|Both> -Prerequisites FromPlugins` checks/installs only Git. |

---

## Manual option: add plugins in VS Code

VS Code Copilot users do not need Copilot CLI or Claude Code—only Git on `PATH` (fully exit and reopen VS Code if Git was just installed):

1. Open **Customizations** (or **Customize**) > **Browse**.
2. Open the source dropdown (**All Sources**) > **Configure Marketplaces**.
3. Select **Add Marketplace...**, enter **`microsoft/power-platform-skills`** and/or **`microsoft/Copilot-Managed-Runtime`**, and press **Enter**.
4. Select **power-platform-skills** or **Copilot-Managed-Runtime** in the source dropdown.
5. Click **Install** beside each plugin you want (Command Palette alternative: **Chat: Manage Plugin Marketplaces > Add Marketplace...**).

<details>
<summary>VS Code marketplace screenshots</summary>

![VS Code source dropdown showing Configure Marketplaces](docs/media-bank/vscode-01-configure-marketplaces.png)

![Manage Plugin Marketplaces dialog with Add Marketplace selected](docs/media-bank/vscode-02-add-marketplace.png)

![Add Plugin Marketplace dialog with microsoft/power-platform-skills entered](docs/media-bank/vscode-03-marketplace-source.png)

![Power Platform marketplace catalog with individual plugin Install buttons](docs/media-bank/vscode-04-plugin-catalog.png)

</details>

---

## Connect to your environment & reuse across projects

Once your plugins are installed, `power-platform-connect` guides persistent sign-in and saves a private, token-free binding record at `%LOCALAPPDATA%\PowerPlatformSetup\connections\<alias>.json`:

- **Checks what is installed:** connects **PAC CLI** (`pac env list` environment picker or manual URL) and **Azure CLI** (reusing `%USERPROFILE%\.azure` on clean/single-tenant PCs so FlowAgent works automatically, or isolated `AZURE_CONFIG_DIR` for additional tenants) when installed and used by your plugins. When the **`dataverse` plugin** is installed, it offers **optional Dataverse CLI (`@microsoft/dataverse`) first** (**Yes** or **Skip — optional, can be set up later**) and then registers `dataverse-<alias>` MCP using the matching transport (**local stdio proxy** if Dataverse CLI is signed in, or **Direct HTTP** `<environmentUrl>/api/mcp` on GitHub Copilot if skipped), before linking **Copilot Studio MCP** and **Power Automate FlowAgent MCP**.
- **Maps per-environment MCP servers:** records which Dataverse MCP, Power Automate FlowAgent MCP, and Copilot Studio MCP server belongs to each saved environment.
- **Automatic routing in future projects (`power-platform-router`):** when installed into your personal skills folder (`SKILL` stage or `-ConnectionSkillHost`), future chats, Projects (like Code Apps or Model Apps), and child sessions read your saved `<alias>.json` records automatically—asking you to confirm **Environment X and Solution Y** instead of re-asking for Environment URLs, Environment IDs, Tenant IDs, or sign-in emails.

**See Chapters 3–5 of the [Visual Walkthrough & Media Bank](docs/media-bank.md)** for curated, up-to-date screenshots of Task Manager restart, interactive OAuth sign-in, auto-detected Tenant ID, and 5-surface router verification.

---

## Included skills

| Skill | Scope | Purpose |
|---|---|---|
| [`skills/power-platform-setup`](skills/power-platform-setup/SKILL.md) | Workspace (auto-discovered in this folder) | Guides first-time Windows prerequisite checks/installs, marketplace & plugin selection, optional Copilot Studio MCP registration, and installing the two personal skills below. |
| [`skills/power-platform-connect`](skills/power-platform-connect/SKILL.md) | Personal (`~/.copilot/skills/` or `~/.claude/skills/`) | Discovers/connects Power Platform environments across PAC, Azure CLI, Dataverse CLI, and MCP servers, saving token-free `<alias>.json` binding records. |
| [`skills/power-platform-router`](skills/power-platform-router/SKILL.md) | Personal (`~/.copilot/skills/` or `~/.claude/skills/`) | Loads before/alongside Power Platform build skills (`create-code-app`, `model-apps`, `power-automate`, `dataverse`, etc.) to reuse saved environments, confirm **Environment X and Solution Y**, and route per-environment MCP servers. |

---

## Troubleshooting & technical reference

Run a read-only, offline check at any time without changing your PC:

```powershell
.\Setup.cmd -CheckOnly
```

- **Exit codes:** `0` = ready/completed, `1` = missing/unsupported prerequisites in `-CheckOnly`, `2` = cancelled or invalid options / missing CLI handoff, `3` = error (re-run `-CheckOnly` after any active installer finishes), `4` = Copilot desktop app confirmation pending, `3010` = Windows restart required.
- **Restarting the GitHub Copilot desktop app & enabling skills:** closing the window (`X`) can leave background processes running. If newly installed `PATH` tools, MCP servers, or personal skills (`power-platform-connect`, `power-platform-router`) don't appear, open **Windows Task Manager** (`Ctrl+Shift+Esc`), click **End task** on **GitHub Copilot**, reopen the app, and check **Customize > Installed** (under **Skills**) to ensure the skill toggles are switched **on**.
- **`"hook errored"` when saving `mcp-config.json`:** some plugins (such as `model-apps@power-platform-skills`) attach a pre-tool-use file-write hook that can error on Windows when writing `%USERPROFILE%\.copilot\mcp-config.json`. Temporarily toggle that plugin **off** in **Customize > Installed**, retry saving `mcp-config.json`, and toggle it back **on**.
- **Device code blocked by Conditional Access / OAuth sign-in window in background:** `power-platform-connect` asks once before the first sign-in and recommends **interactive browser / Windows sign-in (OAuth)**—which works when your organization's Conditional Access policy blocks device-code flow—while still offering **device code** when you juggle multiple tenant browser profiles. If an interactive sign-in tab opens behind Copilot, check **Microsoft Edge** or your taskbar (`Alt+Tab`); if the agent terminal cannot open the window, the agent gives you the exact PowerShell command (including `AZURE_CONFIG_DIR` for `az login`) to run in your own terminal.
- **Recovering from a transient installer lock (`exit code: 3`):** wait for any active background installer or Windows restart to finish, run `.\Setup.cmd -CheckOnly` to see what already completed, and rerun `Setup.cmd` (compatible installed tools are skipped automatically).
- **[Detailed Technical Guide](docs/advanced-setup.md):** all CLI flags, SHA256/SHA512 & Authenticode verification, ARM64 emulation details, weekly Node LTS review workflow, and contributor tests (`.\scripts\Test-Setup.ps1`).
- **[Visual Walkthrough & Media Bank](docs/media-bank.md):** complete, descriptively named screenshot library of the end-to-end onboarding, connection, MCP linking, and router workflow (kept out of `.zip` downloads so the download stays lightweight).
- **License:** [MIT](LICENSE) (vendor tools have their own licenses; community bootstrap, not an official Microsoft product).
