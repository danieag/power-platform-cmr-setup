# Media Bank — Complete Onboarding, Connection & Router Walkthrough

[Back to README](../README.md) · [Detailed Technical Guide](advanced-setup.md)

This media bank is the **single visual walkthrough and screenshot catalog** for the repository—indexing the [2-minute animated overview (`media-bank/setup-overview.webp`)](media-bank/setup-overview.webp) and every screen with descriptive names, paths, and dimensions for reuse in **PDF guides, slide decks, or video walkthroughs**. *(All `.png`/`.webp` media files are excluded from `.zip` downloads via `.gitattributes` and `New-Release.ps1` so user downloads stay under 100 KB.)*

All tenant URLs, sign-in emails, Tenant/Environment/Organization GUIDs, and one-time device codes have been permanently redacted and verified clean with OCR.

---

## Part 1 — End-to-End Agentic Flow (`docs/media-bank/01..23`)

This curated 23-screenshot sequence reflects the **`v2.0.3`** onboarding flow—removing outdated prompts (such as upfront Tenant ID lookups, external PowerShell MCP commands, and device-code-only sign-ins) and showcasing interactive OAuth, auto-detected Tenant ID, Task Manager restart, and 5-surface verification (**PAC**, **Azure CLI**, **Dataverse MCP**, **Copilot Studio MCP**, and **FlowAgent MCP**) through `power-platform-router`.

### Chapter 1: Opening the Repository & Starting Setup (`01–04`)

| # | Descriptive Name | File | Size | What It Shows |
|---|---|---|---|---|
| 01 | **Copilot Desktop App — New Session `+` Menu** | [`media-bank/01-copilot-app-new-session-add-menu.png`](media-bank/01-copilot-app-new-session-add-menu.png) | `1386×858` | GitHub Copilot desktop app sidebar `+` menu showing **Add from GitHub**, **Add from URL**, and **Add local folder or repository**. |
| 02 | **Copilot Desktop App — Search & Select `power-platform-cmr-setup`** | [`media-bank/02-copilot-app-add-from-github-search.png`](media-bank/02-copilot-app-add-from-github-search.png) | `1384×839` | Selecting `danieag / power-platform-cmr-setup` from the GitHub repository picker. |
| 03 | **Copilot Desktop App — Send Short Start Prompt** | [`media-bank/03-copilot-app-new-session-start-setup.png`](media-bank/03-copilot-app-new-session-start-setup.png) | `1387×837` | New session in `power-platform-cmr-setup` with the short `start setup` prompt in the composer. |
| 04 | **Copilot Desktop App — Trust Repository Prompt** | [`media-bank/04-copilot-app-trust-repository-prompt.png`](media-bank/04-copilot-app-trust-repository-prompt.png) | `1195×239` | Prompt to trust `power-platform-cmr-setup` so the workspace setup skill loads automatically. |

<details>
<summary>Preview Chapter 1 screenshots (01–04)</summary>

#### 01 — Copilot Desktop App — New Session `+` Menu
![Copilot Desktop App New Session Menu](media-bank/01-copilot-app-new-session-add-menu.png)

#### 02 — Copilot Desktop App — Search & Select `power-platform-cmr-setup`
![Copilot Desktop App Add from GitHub Search](media-bank/02-copilot-app-add-from-github-search.png)

#### 03 — Copilot Desktop App — Send Short Start Prompt
![Copilot Desktop App New Session Start Setup](media-bank/03-copilot-app-new-session-start-setup.png)

#### 04 — Copilot Desktop App — Trust Repository Prompt
![Copilot Desktop App Trust Repository Prompt](media-bank/04-copilot-app-trust-repository-prompt.png)

</details>

---

### Chapter 2: Choosing Workloads, Prerequisites, Marketplace & Plugins (`05–12`)

| # | Descriptive Name | File | Size | What It Shows |
|---|---|---|---|---|
| 05 | **Multi-Workload Picker — Select Power Platform Workloads (`1–11`)** | [`media-bank/05-select-multiple-power-platform-workloads.png`](media-bank/05-select-multiple-power-platform-workloads.png) | `1187×997` | Numbered 1–11 Power Platform catalog, target app selection (`GitHub Copilot desktop app`), and optional Copilot Studio connection tools (`Yes`). |
| 06 | **Offline Prerequisite Check Ready & Approve Marketplace + Plugins** | [`media-bank/06-prerequisites-ready-approve-marketplace-and-plugins.png`](media-bank/06-prerequisites-ready-approve-marketplace-and-plugins.png) | `1205×797` | Offline `-CheckOnly` confirming Git, Node.js, .NET, PAC, and Azure CLI are ready and asking separate approval before opening marketplace/plugin prompts. |
| 07 | **Copilot App — Allow Official Marketplace Modal (`ghapp://`)** | [`media-bank/07-copilot-app-allow-marketplace-modal.png`](media-bank/07-copilot-app-allow-marketplace-modal.png) | `1386×838` | Native `Add plugin marketplace?` dialog (`microsoft/power-platform-skills`) opened inside the Copilot app while the agent pauses at the wait gate. |
| 08 | **Manage Marketplaces — `power-platform-skills` Added (11 Plugins)** | [`media-bank/08-copilot-app-marketplace-added-confirmed.png`](media-bank/08-copilot-app-marketplace-added-confirmed.png) | `866×624` | Confirmation inside **Manage marketplaces** that `power-platform-skills` (11 plugins) is added. |
| 09 | **Marketplace Wait Gate — Confirm `Added successfully`** | [`media-bank/09-copilot-app-marketplace-wait-gate-confirm.png`](media-bank/09-copilot-app-marketplace-wait-gate-confirm.png) | `1387×837` | Agent wait gate confirming marketplace installation before launching individual plugin prompts. |
| 10 | **Install Plugin Allow Modal (`model-apps@power-platform-skills`, 1 of 5)** | [`media-bank/10-copilot-app-install-plugin-allow-modal.png`](media-bank/10-copilot-app-install-plugin-allow-modal.png) | `1241×822` | Native `Install plugin?` (`Allow`) dialog for the first selected plugin with its `(1 of 5)` confirmation card behind it. |
| 11 | **Install Plugin Confirmation Dialog (`Install`)** | [`media-bank/11-copilot-app-install-plugin-confirm-dialog.png`](media-bank/11-copilot-app-install-plugin-confirm-dialog.png) | `721×407` | Clicking **Install** in Copilot's plugin confirmation dialog (`model-apps@power-platform-skills`). |
| 12 | **Sequential Plugin Confirmation Log (`1 of 5` → `2 of 5`)** | [`media-bank/12-sequential-plugin-confirmation-log.png`](media-bank/12-sequential-plugin-confirmation-log.png) | `1163×1117` | Chat transcript demonstrating one-at-a-time plugin confirmation before offering personal skills or connection setup. |

<details>
<summary>Preview Chapter 2 screenshots (05–12)</summary>

#### 05 — Multi-Workload Picker — Select Power Platform Workloads (`1–11`)
![Select Multiple Power Platform Workloads](media-bank/05-select-multiple-power-platform-workloads.png)

#### 06 — Offline Prerequisite Check Ready & Approve Marketplace + Plugins
![Prerequisites Ready Approve Marketplace and Plugins](media-bank/06-prerequisites-ready-approve-marketplace-and-plugins.png)

#### 07 — Copilot App — Allow Official Marketplace Modal (`ghapp://`)
![Copilot App Allow Marketplace Modal](media-bank/07-copilot-app-allow-marketplace-modal.png)

#### 08 — Manage Marketplaces — `power-platform-skills` Added (11 Plugins)
![Copilot App Marketplace Added Confirmed](media-bank/08-copilot-app-marketplace-added-confirmed.png)

#### 09 — Marketplace Wait Gate — Confirm `Added successfully`
![Copilot App Marketplace Wait Gate Confirm](media-bank/09-copilot-app-marketplace-wait-gate-confirm.png)

#### 10 — Install Plugin Allow Modal (`model-apps@power-platform-skills`, 1 of 5)
![Copilot App Install Plugin Allow Modal](media-bank/10-copilot-app-install-plugin-allow-modal.png)

#### 11 — Install Plugin Confirmation Dialog (`Install`)
![Copilot App Install Plugin Confirm Dialog](media-bank/11-copilot-app-install-plugin-confirm-dialog.png)

#### 12 — Sequential Plugin Confirmation Log (`1 of 5` → `2 of 5`)
![Sequential Plugin Confirmation Log](media-bank/12-sequential-plugin-confirmation-log.png)

</details>

---

### Chapter 3: Task Manager Restart & Verifying Installed MCPs & Skills (`13–15`)

> **Important restart step:** Closing the GitHub Copilot desktop window (`X`) can leave background processes running in the tray. Press **`Ctrl+Shift+Esc`** to open **Windows Task Manager**, select **GitHub Copilot**, click **End task** (`#13`), reopen the app, and confirm MCP servers (`#14`) and personal/plugin skills (`#15`) appear and are toggled **on**.

| # | Descriptive Name | File | Size | What It Shows |
|---|---|---|---|---|
| 13 | **Windows Task Manager — End Task on Background `GitHub Copilot`** | [`media-bank/13-windows-task-manager-end-task-copilot.png`](media-bank/13-windows-task-manager-end-task-copilot.png) | `1140×860` | Windows Task Manager showing `GitHub Copilot` still running under Background processes after closing the window, ready for **End task**. |
| 14 | **Customize → Installed → MCP Servers (5 Loaded)** | [`media-bank/14-copilot-customize-installed-mcp-servers.png`](media-bank/14-copilot-customize-installed-mcp-servers.png) | `1385×547` | **Customize > Installed > MCP Servers** after reopening, confirming `copilot-studio`, `Playwright`, `canvas-authoring`, `flowagent`, and `microsoft-learn` are loaded. |
| 15 | **Customize → Installed → Skills (Personal & Plugin Toggles)** | [`media-bank/15-copilot-customize-installed-skills-toggles.png`](media-bank/15-copilot-customize-installed-skills-toggles.png) | `1387×773` | **Customize > Installed > Skills** showing `~/.copilot/skills` (`power-platform-connect`, `power-platform-router`) and all installed Power Platform plugin skill groups toggled **on**. |

<details>
<summary>Preview Chapter 3 screenshots (13–15)</summary>

#### 13 — Windows Task Manager — End Task on Background `GitHub Copilot`
![Windows Task Manager End Task Copilot](media-bank/13-windows-task-manager-end-task-copilot.png)

#### 14 — Customize → Installed → MCP Servers (5 Loaded)
![Copilot Customize Installed MCP Servers](media-bank/14-copilot-customize-installed-mcp-servers.png)

#### 15 — Customize → Installed → Skills (Personal & Plugin Toggles)
![Copilot Customize Installed Skills Toggles](media-bank/15-copilot-customize-installed-skills-toggles.png)

</details>

---

### Chapter 4: Connecting Your Environment — Interactive OAuth & Auto-Detected Tenant ID (`16–21`)

| # | Descriptive Name | File | Size | What It Shows |
|---|---|---|---|---|
| 16 | **Connect Step 1 — Copilot Studio Verified & Choose Environment Route** | [`media-bank/16-connect-choose-environment-route.png`](media-bank/16-connect-choose-environment-route.png) | `1187×1136` | Post-restart confirmation that `copilot-studio` is visible and prompt to discover environments via PAC, reuse saved connections, or enter an existing URL. |
| 17 | **Connect Step 2 — Enter Environment URL & Work Sign-In Email (No Tenant ID Prompt)** | [`media-bank/17-connect-enter-url-and-signin-email.png`](media-bank/17-connect-enter-url-and-signin-email.png) | `1184×830` | Plain-language URL and work email prompts—no upfront Microsoft Entra Tenant ID lookup required (URL and email redacted). |
| 18 | **Connect Step 3 — Approve Read-Only Local Connection Inspection** | [`media-bank/18-connect-approve-local-inspection.png`](media-bank/18-connect-approve-local-inspection.png) | `1191×690` | Explicit permission gate before inspecting local PAC profiles and saved connection records (URL and email redacted). |
| 19 | **Connect Step 4 — Choose Local Connection Nickname** | [`media-bank/19-connect-choose-connection-nickname.png`](media-bank/19-connect-choose-connection-nickname.png) | `1222×502` | Entering a short local alias (`demo-env`) so `power-platform-router` can reuse this environment in future chats (suggested subdomain and nickname redacted). |
| 20 | **Connect Step 5 — Choose Sign-In Method (Interactive OAuth Recommended vs Device Code)** | [`media-bank/20-connect-choose-oauth-or-device-code.png`](media-bank/20-connect-choose-oauth-or-device-code.png) | `1188×352` | Choosing **browser / Windows sign-in (Recommended)** (compatible with Conditional Access policies that block device codes) or **device code**. |
| 21 | **Connect Step 6 — Confirm Auto-Detected Tenant ID & Environment Identity** | [`media-bank/21-connect-pac-oauth-auto-detected-tenant-confirm.png`](media-bank/21-connect-pac-oauth-auto-detected-tenant-confirm.png) | `1177×655` | After PAC interactive OAuth completes, `pac auth who` automatically supplies the Tenant ID and account for quick confirmation before Azure CLI / MCP setup (URL, email, Tenant ID, and profile redacted). |

<details>
<summary>Preview Chapter 4 screenshots (16–21)</summary>

#### 16 — Connect Step 1 — Copilot Studio Verified & Choose Environment Route
![Connect Choose Environment Route](media-bank/16-connect-choose-environment-route.png)

#### 17 — Connect Step 2 — Enter Environment URL & Work Sign-In Email
![Connect Enter URL and Sign-In Email](media-bank/17-connect-enter-url-and-signin-email.png)

#### 18 — Connect Step 3 — Approve Read-Only Local Connection Inspection
![Connect Approve Local Inspection](media-bank/18-connect-approve-local-inspection.png)

#### 19 — Connect Step 4 — Choose Local Connection Nickname
![Connect Choose Connection Nickname](media-bank/19-connect-choose-connection-nickname.png)

#### 20 — Connect Step 5 — Choose Sign-In Method (OAuth vs Device Code)
![Connect Choose OAuth or Device Code](media-bank/20-connect-choose-oauth-or-device-code.png)

#### 21 — Connect Step 6 — Confirm Auto-Detected Tenant ID & Environment Identity
![Connect PAC OAuth Auto-Detected Tenant Confirm](media-bank/21-connect-pac-oauth-auto-detected-tenant-confirm.png)

</details>

---

### Chapter 5: Final End-to-End Verification & Completed Setup Summary (`22–23`)

| # | Descriptive Name | File | Size | What It Shows |
|---|---|---|---|---|
| 22 | **`power-platform-router` — All 5 Surfaces Verified Against Saved Connection** | [`media-bank/22-router-verified-all-five-surfaces.png`](media-bank/22-router-verified-all-five-surfaces.png) | `984×687` | Running the single verification prompt through `power-platform-router` and confirming live access across **PAC**, **Azure CLI**, **Dataverse MCP**, **Copilot Studio MCP**, and **FlowAgent MCP** in one summary table (connection alias redacted). |
| 23 | **Completed Power Platform Setup Summary (All 5 Prerequisites, Plugins, Skills & MCPs)** | [`media-bank/23-setup-completed-all-five-surfaces-verified.png`](media-bank/23-setup-completed-all-five-surfaces-verified.png) | `992×747` | Complete end-state recap showing all five prerequisites ready, five plugins installed, both personal skills installed, Dataverse CLI + Copilot Studio MCP configured, and all five live surfaces verified (connection alias redacted). |

![power-platform-router All Five Surfaces Verified](media-bank/22-router-verified-all-five-surfaces.png)

![Completed Power Platform Setup Summary](media-bank/23-setup-completed-all-five-surfaces-verified.png)

---

## Part 2 — VS Code Native Marketplace UI (`vscode-01..04`)

| # | Descriptive Name | File | What It Shows |
|---|---|---|---|
| V1 | **VS Code — `Customizations > Browse > Configure Marketplaces`** | [`media-bank/vscode-01-configure-marketplaces.png`](media-bank/vscode-01-configure-marketplaces.png) | Opening the **All Sources** dropdown in VS Code Customizations and choosing **Configure Marketplaces**. |
| V2 | **VS Code — `Add Marketplace...` Action** | [`media-bank/vscode-02-add-marketplace.png`](media-bank/vscode-02-add-marketplace.png) | Selecting **Add Marketplace...** in the Manage Plugin Marketplaces dialog. |
| V3 | **VS Code — Enter `microsoft/power-platform-skills`** | [`media-bank/vscode-03-marketplace-source.png`](media-bank/vscode-03-marketplace-source.png) | Typing `microsoft/power-platform-skills` and pressing **Enter**. |
| V4 | **VS Code — Browse & Install Individual Power Platform Plugins** | [`media-bank/vscode-04-plugin-catalog.png`](media-bank/vscode-04-plugin-catalog.png) | Selecting **Install** beside individual plugins from the `power-platform-skills` catalog. |

<details>
<summary>Preview VS Code marketplace screenshots (V1–V4)</summary>

![VS Code Configure Marketplaces](media-bank/vscode-01-configure-marketplaces.png)

![VS Code Add Marketplace](media-bank/vscode-02-add-marketplace.png)

![VS Code Enter microsoft/power-platform-skills](media-bank/vscode-03-marketplace-source.png)

![VS Code Plugin Catalog](media-bank/vscode-04-plugin-catalog.png)

</details>
