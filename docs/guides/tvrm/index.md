---
title: ThinkVantage Repository Manager
description: GUI tool and PowerShell module for building and maintaining local Lenovo update repositories as a replacement for ThinkVantage Update Retriever.
---

# ThinkVantage Repository Manager

ThinkVantage Repository Manager (TVRM) is a WPF graphical interface and PowerShell module for building, maintaining, and publishing local Lenovo device update repositories. It replaces ThinkVantage Update Retriever with a modern, scriptable workflow that supports multiple repositories, per-model targeting, digital signature verification, and an audit trail.

The tool ships as a single PowerShell script (`ThinkVantageRepositoryManager.ps1`) that wraps the `Lenovo.Client.RepositoryManager` module. The GUI is the primary interface for day-to-day repository work; the module cmdlets are available for scripted or automated workflows.

## Requirements

- Windows 11
- PowerShell 5.1
- Internet access to Lenovo download servers (for catalog queries and package downloads), either directly or through a proxy. See [Network and Proxy Settings](#network-and-proxy-settings).

## Installation and Launch

The script looks for the `Lenovo.Client.RepositoryManager` module in this order and uses the first copy that meets its minimum version:

1. Already installed on the system (newest version found via `Get-Module -ListAvailable`)
2. Bundled copy in the same folder as the script
3. Installed from the PowerShell Gallery (requires internet access; the NuGet provider is installed if needed)

For local manual installation, download the [script and module from here](https://download.lenovo.com/cdrt/tools/ThinkVantageRepositoryManager_1.0.5.zip).

To install the module manually from the PowerShell Gallery:

```powershell
Install-Module -Name Lenovo.Client.RepositoryManager -Scope CurrentUser
```

To launch the GUI from an elevated PowerShell session:

```powershell
.\ThinkVantageRepositoryManager.ps1
```

The script re-launches itself in STA mode if needed - WPF requires a single-threaded apartment.

---

## Interface Overview

The window has three main areas: the header bar at the top, the tabbed content area in the center, and the status bar at the bottom.

![ThinkVantage Repository Manager launch screen](https://cdrt.github.io/mk_docs/img/guides/tvrm/tvrm_launch.png)

### Header Bar

The header shows the application title and these controls on the right:

- **Theme toggle** (sun/moon icon) - switches between light and dark themes
- **Models** - opens the settings dialog on the **Models** tab
- **Repository** - opens the settings dialog on the **Repositories** tab
- **Network** - opens the settings dialog on the **Network** tab for proxy settings and sign-in

The application detects the Windows light/dark preference on launch and applies the matching theme automatically.

### Status Bar

The status bar at the bottom displays:

- Active repository name and mode (Full or Hybrid)
- Number of configured models
- A ready or progress message
- A progress bar during active downloads

### Main Tabs

The two main tabs are **Search Updates** and **Repository**. The Repository tab header updates to show the active repository name once one is configured.

---

## First-Time Setup

Before searching or downloading, configure at least one repository and one model in the settings dialog. If your network uses a proxy, also check the [Network and Proxy Settings](#network-and-proxy-settings).

### Open Settings

Click **Models**, **Repository**, or **Network** in the header bar to open the settings dialog on the matching tab. The dialog has three tabs: **Models**, **Repositories**, and **Network**.

### Add a Repository

1. Select the **Repositories** tab in Settings.
2. In the **ADD REPOSITORY** form, enter a friendly name and a local folder path, or click **...** to browse.
3. Select a mode:
    - **Full** - Downloads the complete update package (installer, descriptor XML, readme, and any external files). Use Full for repositories that serve as a local deployment source.
    - **Hybrid** - Downloads metadata only (descriptor XML and readme). Client devices fetch installers directly from the Lenovo CDN at install time. Use Hybrid to reduce repository storage while still controlling which updates are available.
4. Click **Create**.

To make a repository the active target for searches and downloads, select it in the list and click **Set Active**.

!!! note "Files on disk are not deleted when removing a repository"
    Clicking **Remove** on a repository unregisters it from the configuration. The folder and its contents on disk are not touched. Re-register the same path later with `New-LnvRMRepository` or by adding it again in Settings to pick it back up.

![Repository added](https://cdrt.github.io/mk_docs/img/guides/tvrm/tvrm_settings_repositories.png)

### Add Models

1. Select the **Models** tab in Settings.
2. In the **ADD MODEL** form, enter:
    - **Type** - The 4-character Lenovo Machine Type code (for example, `21NT` for ThinkPad X1 Carbon Gen 11). The field enforces uppercase and a 4-character limit.
    - **Name** - A friendly display name (for example, `ThinkPad X1 Carbon Gen 11`).
    - **OS** - `Win 11` or `Win 10` (Note: new systems no longer have a Win10 catalog so only select Win11)
3. Click **Add**.

![Models added](https://cdrt.github.io/mk_docs/img/guides/tvrm/tvrm_settings_models.png)

Repeat for each model family you want to track. Models appear in the MODEL filter dropdown on the Search Updates tab.

To find a Machine Type code, check the system label on the device and take the first four characters of the Type Number, run `(Get-WmiObject Win32_ComputerSystemProduct).Name.Substring(0,4)` on the device, or look it up on the Lenovo support site.

### Download Method

The **DOWNLOAD METHOD** toggle at the bottom of Settings controls how package files are transferred:

- **WebClient** (default) - Direct HTTP download. Faster in most environments with stable connectivity.
- **BITS** - Background Intelligent Transfer Service. Transfers resume after network interruptions and run at low priority in the background. Prefer BITS in environments where downloads may be interrupted or when bandwidth throttling is needed or when caching is implemented.

This setting persists across sessions.

---

## Network and Proxy Settings

TVRM can reach Lenovo's servers through a proxy. One set of proxy settings covers catalog searches and package downloads, with either download method (WebClient or BITS). By default, TVRM uses the Windows proxy settings and signs in to the proxy with your Windows account, so many networks need no setup.

!!! note "Version requirement"
    Proxy settings require GUI and module version 1.0.5 or later. The **Network** button is hidden when an older module is loaded.

### Configure the Proxy

1. Click **Network** in the header bar.
2. Select a **Mode**:

    | Mode | Behavior |
    | --- | --- |
    | **System (Windows settings)** | Default. Uses the current user's Windows proxy settings, including a setup script (PAC) or automatic detection. |
    | **None (direct connection)** | Connects directly and ignores any Windows proxy settings. |
    | **Manual** | Uses the address and bypass list you enter. |

3. For **Manual**, fill in the proxy details:
    - **Address** - The proxy's address and port, for example `http://proxy.contoso.com:8080`. Don't include a path or user name.
    - **Bypass** - Optional. Hosts that skip the proxy, separated by `;`. Wildcards are allowed, and `<local>` means host names without a dot. Example: `*.contoso.local;<local>`
4. Choose a **Sign-in** option, described in [Proxy Sign-in](#proxy-sign-in).
5. Click **Save**. The settings apply to searches and downloads right away.
6. Click **Test connection** to request a catalog file from `download.lenovo.com` with the saved settings. The result shows the proxy used, or the reason the test failed.

The mode, address, and bypass list are stored in the TVRM configuration file, `%ProgramData%\Lenovo\TVRM\config.json`, and apply to everyone who uses that configuration.

!!! warning "System mode follows the account running TVRM"
    If you start TVRM with a separate administrator account, **System** mode uses that account's Windows proxy settings, not those of the user signed in to the desktop. Use **Manual** mode if the administrator account has no proxy configured.

### Proxy Sign-in

| Option | Behavior |
| --- | --- |
| **My Windows account** | Default. Answers NTLM or Kerberos sign-in requests with the Windows account running TVRM. No password is stored. |
| **A different account** | Signs in with the user name and password you enter. Use this when the proxy doesn't accept your Windows account. User names can be `user`, `DOMAIN\user`, or `user@domain`. |

With **A different account**, the **Remember my credentials** checkbox controls how long the account is kept:

- **Cleared** (default) - The account is held in memory until TVRM closes. Any account saved earlier is removed.
- **Selected** - The account is saved, encrypted, in Windows Credential Manager for your Windows account on this PC and is used again next time.

The password is never written to `config.json`. To keep the current account when you change other settings, leave **Password** blank. To remove a saved account, select **My Windows account** and click **Save**.

### When the Proxy Asks for Sign-in

If the proxy refuses a search, download, or connection test with HTTP 407 (Proxy Authentication Required), TVRM opens a **Proxy Sign-in** window. After you sign in, TVRM tries the same operation again. A download batch continues from the update that was refused.

If you cancel the sign-in during a download, the batch stops, because the proxy would refuse the remaining downloads too. A summary shows what was downloaded, refused, and not attempted. Updates that already downloaded stay in the repository and are skipped when you run the batch again.

### Scripts and the SYSTEM Account

The same settings are available from PowerShell. See [`Set-LnvRMPreference`](./module_reference.md#set-lnvrmpreference), [`Set-LnvRMProxyCredential`](./module_reference.md#set-lnvrmproxycredential), and [Configuring a Proxy](./module_reference.md#configuring-a-proxy) in the module reference.

When the module runs as SYSTEM, for example from Configuration Manager, Intune, or a scheduled task, **System** mode uses the machine-wide WinHTTP proxy (`netsh winhttp set proxy`) if one is set.

### Troubleshooting

Select a problem to see the cause and the fix.

??? failure "Proxy authentication required (HTTP 407)"
    The proxy was reached but didn't accept the sign-in. If **My Windows account** is selected, the proxy may not support NTLM or Kerberos, or may not allow that account. Select **A different account**, enter an account the proxy accepts, click **Save**, and then click **Test connection**.

??? failure "Nothing answered at the proxy address"
    The address was found, but no proxy is listening on that port. Check the port number and confirm that the proxy is running.

??? failure "The proxy address could not be found"
    The proxy's host name didn't resolve. Check the address for typos. It should look like `http://proxy.contoso.com:8080`.

??? failure "Could not reach the server"
    TVRM couldn't connect to Lenovo's servers. If your network requires a proxy, set it in **Network**. If a proxy is already set, confirm that it allows HTTPS traffic to `download.lenovo.com`.

??? failure "The proxy settings in 'config.json' were ignored"
    TVRM ignores the proxy settings in `config.json`, and uses the Windows proxy settings, when an account that isn't an administrator owns the file or can change it. This prevents a standard user from redirecting an administrator's traffic. The warning appears in the PowerShell window and names the account.

    1. Remove write access for non-administrators from `config.json` and its folder.
    2. Set the proxy again as an administrator, which replaces the file.

??? failure "The module can't be installed from the PowerShell Gallery through the proxy"
    If the module isn't on the PC, the script tries to install it from the PowerShell Gallery before the full proxy support is available. That step signs in with your Windows account only, so it fails if the proxy needs a different account. Keep the module folder from the downloaded package next to the script so the Gallery isn't needed.

---

## Search Updates

The **Search Updates** tab queries Lenovo's online catalogs and shows available updates for your configured models.

### Run a Search

1. In the **MODEL** dropdown, select a specific model or leave it on **(All Models)** to search all configured models at once.
2. Optionally enter a keyword in the **FILTER** text box, or use the **Severity** and **Type** dropdowns to narrow results before or after searching.
3. Click **Search**.

The tool fetches catalog XML files for each applicable model in parallel, then downloads and parses the individual package descriptor files. The result count appears in the lower-left corner of the tab.

### Search Results Grid

| Column | Description |
| --- | --- |
| Title | Package display name. Hover for full text if truncated. |
| Version | Package version string |
| Type | Application, Driver, BIOS, or Firmware |
| Severity | Critical, Recommended, or Optional |
| Reboot | Reboot behavior: No Reboot, Requires Reboot, Forces Reboot, Delayed Reboot, or Shutdown After Install |
| Released | Package release date |
| Size | Download size in MB |
| Models | Machine types this update applies to. Hover for full list if truncated. |
| In Repo | **Yes** if the package is already in the active repository |

Rows where **In Repo** is **Yes** are highlighted green. These packages are already downloaded - selecting them for download will skip the download and instead sync any new model associations.

![Search results](https://cdrt.github.io/mk_docs/img/guides/tvrm/tvrm_search_results.png)

### Download Updates

1. Select one or more rows in the results grid. Use ++ctrl++ or ++shift++ to select multiple rows.
2. In the **STATUS** dropdown, choose **Test** or **Active** to set the initial status for downloaded packages. Most workflows start packages at **Test** for validation before promoting them to **Active**.
3. Click **Download Selected**.

The tool downloads each package sequentially, verifying the SHA-256 checksum and checking the Lenovo digital signature on the installer and descriptor XML. Packages that fail signature verification are rejected and not added to the repository. The status bar shows progress.

To cancel an in-progress download batch, click the **Cancel** button that appears during the download.

!!! note "Supported Systems sync on re-search"
    When a search runs and finds updates already in the repository (green rows), the tool automatically updates the supported systems list in `database.xml` for those packages to include any new model associations found in the current search. No re-download is needed. This keeps the repository metadata accurate as you add new models over time.

### View Readme

Select a single row and click **View Readme** to open the package readme in the default text editor. The readme file must be present in the repository or available from Lenovo's servers.

---

## Repository

The **Repository** tab shows the contents of the active repository and lets you manage update status, view readmes, and remove packages.

### Filter the Repository View

Use the toolbar at the top of the tab to filter the displayed packages:

- **Text box** - Filter by title keyword
- **Status** - All, Test, or Active
- **Severity** - All, Critical, Recommended, or Optional
- **Model** - Filter to packages compatible with a specific configured model

Click **Refresh** to reload the repository contents from disk.

### Repository Grid

| Column | Description |
| --- | --- |
| Title | Package description. Hover for full text if truncated. |
| Package ID | Unique package identifier (used with cmdlets) |
| Version | Package version |
| Status | Test or Active |
| Severity | Critical, Recommended, or Optional |
| Released | Release date |
| Size | Installer size in MB |
| Models | Compatible machine types. Hover for full list. |
| Superseded | ID of the package that supersedes this one, if any |

Packages that have been superseded by a newer version appear dimmed and in italic. The **Superseded** column shows which package replaces them. Review and remove superseded packages periodically to keep the repository clean.

![Repository contents view](https://cdrt.github.io/mk_docs/img/guides/tvrm/tvrm_repository_view.png)

### Promote or Demote Update Status

Status controls which packages a client deployment tool (such as Lenovo Commercial Vantage or Thin Installer pointed at this repository) will install.

1. Select a single package row.
2. Use the **Test / Active** toggle slider in the action bar. When the toggle shows **Test** highlighted, the package is in Test status; when **Active** is highlighted, it is Active.
3. The toggle animates and writes the status change to `database.xml` immediately.

### Delete an Update

1. Select one or more packages.
2. Click **Delete**.
3. Confirm the prompt.

The tool moves the package folder to the Windows Recycle Bin and removes the entry from `database.xml`. If the Recycle Bin move fails (for example, on a network path), the operation is aborted and the database entry is preserved. Use the `Remove-LnvRMUpdate -Force` cmdlet to permanently delete in that case.

---

## Common Workflows

### Initial Repository Population

1. Add models in Settings.
2. Create a Full repository targeting a local or network share.
3. Run a Search for all models.
4. Filter by **Severity: Critical**, select all results, and download with **Status: Test**.
5. Review the Repository tab, promote tested packages to **Active**.

### Adding a New Model to an Existing Repository

1. Add the new model in Settings.
2. Run a Search. Green rows (already in repository) will have their supported systems updated automatically to include the new model.
3. For packages not yet in the repository, select and download them.

### Cleaning Up Superseded Packages

1. Open the **Repository** tab.
2. Sort or filter to review the **Superseded** column.
3. Select superseded packages and click **Delete**.

---

## Version History

- *GUI version/Module version (Release date)*
- 1.0.5/1.0.5 (Release date TBD)
    - GUI
        - Proxy support: a new Network button opens the proxy settings, with System, None and Manual modes, a bypass list, and a Test connection button.
        - Proxy sign-in with your Windows account or a different account. A different account can be kept until TVRM closes or saved in Windows Credential Manager.
        - If the proxy refuses a search, download or connection test (HTTP 407), TVRM asks you to sign in and then tries again.
        - Download errors are now listed in the Download Summary instead of only in the PowerShell window.
    - Module
        - New cmdlets: Test-LnvRMConnection, Set-LnvRMProxyCredential, Get-LnvRMProxyCredential and Remove-LnvRMProxyCredential.
        - New preferences: ProxyMode, ProxyUrl, ProxyBypass and ProxyUseDefaultCredentials.
        - Save-LnvRMUpdate stops the batch when the proxy refuses a download, and reports which updates were not attempted.
        - Network errors now include a hint about the likely proxy or connection problem.
        - Proxy settings are ignored if a non-administrator can change the configuration file.
- 1.0.3/1.0.3 (October 01, 2026)
    - GUI
        - Import models from a CSV: a new Import CSV... button in the Models dialog adds many models at once. You can choose to check each machine type against Lenovo's online catalog first. When it finishes, a summary shows how many rows were added, skipped or invalid, and why rows weren't added.
        - Stays responsive during searches and downloads: the window no longer shows "(Not Responding)" during long catalog searches or downloads. A spinning indicator appears next to Search and next to Cancel while work is in progress.
        - Hide superseded packages: a new checkbox on the Repository tab hides packages that a newer version has replaced.
        - New menu layout: the single Settings button is replaced by separate Models and Repository buttons. Each opens the matching tab.
        - Faster with large repositories: grids only draw the rows on screen, filtering is quicker, and the text filters wait until you stop typing before refreshing.
        - Better module loading:
            - The GUI now requires module 1.0.2 or later.
            - It looks for the module in this order: installed on the system, then bundled next to the script, then the PowerShell Gallery. Offline machines no longer wait for a Gallery timeout.
            - It unblocks bundled files that came from a downloaded zip.
            - If the module can't be loaded, it explains why and gives the exact install command.
        - Safer during downloads: while a download is running, the app won't start another download, reload the repository, change package status or open the settings dialog.
    - Module
        - New cmdlet Import-LnvRMModel: adds models in bulk from a CSV file.
        - Required columns are MachineType, FriendlyName and OS. Common header names like "MTM" and "Model" are also accepted.
        - OS shorthand such as Win11 or 11 is understood.
        - Every row is checked before anything is saved, and each row comes back as Added, Skipped or Invalid with a reason.
        - Supports -WhatIf, plus -ValidateMachineType to check each machine type against Lenovo's catalog.
        - One configuration shared by all users: settings are now stored in %ProgramData%\Lenovo\TVRM\config.json instead of per user.
        - Existing settings in the old LCU-RM folders move over automatically. Any folder permissions are kept where possible.
        - If the shared folder can't be written, the module uses %LocalAppData%\Lenovo\TVRM and shows a warning explaining how to grant access.
        - New -OnProgress parameter on Save-LnvRMUpdate and Search-LnvRMUpdate: runs a script block of your choice at regular intervals during long transfers. This is what keeps the GUI responsive.
        - Fix: -WhatIf and -Confirm no longer stop the default configuration file from being created on first run.
        - Fix: download connections are now always closed, even when a download fails.
        - Naming: messages and help text now say "TVRM" instead of "LCU-RM".
- 1.0.2/1.0.2 (July 29, 2026):
    - Added Category in Search and Repository views
    - Added highlight to active Repository in the Settings dialog
    - Can now double-click a repository on the Repositories tab of the Settings dialog to set it as the Active repository
    - Fixed the identification of superseded packages for certain culture date formats
    - Picked up new LenovoCertificateValidation.dll
- 1.0.1/1.0.1 (June 1, 2026): Initial release

---

## See Also

- [Lenovo.Client.RepositoryManager Module Reference](./module_reference.md)

!!! question "Need Help?"
    Have questions? Visit the [Enterprise Client Management Forum](https://forums.lenovo.com/t5/Enterprise-Client-Management/bd-p/sa01_eg).
