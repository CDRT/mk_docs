---
title: Lenovo.Client.RepositoryManager Module Reference
description: Complete reference for the Lenovo.Client.RepositoryManager PowerShell module cmdlets, parameters, and usage patterns.
---

# Lenovo.Client.RepositoryManager PowerShell Module Reference

## Overview

The `Lenovo.Client.RepositoryManager` module provides cmdlets for building and maintaining local Lenovo update repositories. It queries Lenovo's online catalogs, downloads update packages with SHA-256 checksum and digital signature verification, manages a `database.xml` repository manifest, and tracks all operations in a per-repository audit log.

The module is the backend used by `ThinkVantageRepositoryManager.ps1`. All GUI operations map directly to module cmdlets and can be scripted or automated independently.

## Prerequisites

- Windows 11
- PowerShell 5.1
- Administrator rights for repository write operations
- Internet access to Lenovo download servers for catalog queries and package downloads, either directly or through a proxy

---

## Exported Cmdlets

### Quick Reference

| Cmdlet | Purpose |
| --- | --- |
| [`New-LnvRMRepository`](#new-lnvrmrepository) | Create a new local update repository |
| [`Get-LnvRMRepository`](#get-lnvrmrepository) | List registered repositories |
| [`Set-LnvRMRepository`](#set-lnvrmrepository) | Modify repository settings or switch the active repository |
| [`Remove-LnvRMRepository`](#remove-lnvrmrepository) | Unregister a repository from configuration |
| [`Add-LnvRMModel`](#add-lnvrmmodel) | Register a Lenovo model for update searches |
| [`Import-LnvRMModel`](#import-lnvrmmodel) | Add models in bulk from a CSV file |
| [`Get-LnvRMModel`](#get-lnvrmmodel) | List configured models |
| [`Remove-LnvRMModel`](#remove-lnvrmmodel) | Remove a model from the configuration |
| [`Search-LnvRMUpdate`](#search-lnvrmupdate) | Query Lenovo catalogs for available updates |
| [`Save-LnvRMUpdate`](#save-lnvrmupdate) | Download updates to the active repository |
| [`Get-LnvRMRepoContent`](#get-lnvrmrepocontent) | List packages currently in the repository |
| [`Set-LnvRMUpdateStatus`](#set-lnvrmupdatestatus) | Promote or demote a package between Test and Active |
| [`Remove-LnvRMUpdate`](#remove-lnvrmupdate) | Remove a package from the repository |
| [`Sync-LnvRMSupportedSystem`](#sync-lnvrmsupportedsystem) | Add missing model associations to existing packages |
| [`Update-LnvRMCategory`](#update-lnvrmcategory) | Record the category and package type of updates for a repository |
| [`Get-LnvRMAuditLog`](#get-lnvrmauditlog) | Read repository audit log entries |
| [`Get-LnvRMPreference`](#get-lnvrmpreference) | Read an application preference value |
| [`Set-LnvRMPreference`](#set-lnvrmpreference) | Write an application preference value |
| [`Test-LnvRMConnection`](#test-lnvrmconnection) | Test the connection to Lenovo's servers with the current proxy settings |
| [`Set-LnvRMProxyCredential`](#set-lnvrmproxycredential) | Set the account used to sign in to the proxy |
| [`Get-LnvRMProxyCredential`](#get-lnvrmproxycredential) | Show the proxy account in use |
| [`Remove-LnvRMProxyCredential`](#remove-lnvrmproxycredential) | Remove the proxy account |

---

### Cmdlet Reference

#### Repository Management

<a id="new-lnvrmrepository"></a>
??? note "New-LnvRMRepository"

    **Synopsis:** Creates a new local update repository.

    **Description:** Creates the folder structure, an empty `database.xml`, and the `database.xsd` schema file at the specified path. Registers the repository in the module configuration and optionally sets it as the active repository. If a `database.xml` already exists at the path, the existing packages are discovered and returned in the result object.

    **Parameters:**

    | Parameter | Type | Required | Description |
    | --- | --- | --- | --- |
    | `-Path` | String | Yes | Root folder path for the new repository. Created if it does not exist. |
    | `-Name` | String | Yes | Friendly name for this repository. Used in the GUI tab header and audit log. |
    | `-Mode` | String | No | `Full` (default) or `Hybrid`. Full downloads installers and metadata; Hybrid downloads metadata only. |
    | `-SetActive` | Switch | No | Sets this repository as the active target for searches and downloads. |

    **Supports:** `-WhatIf`, `-Confirm`

    **Output:** A repository object with `Name`, `Path`, `Mode`, `PackageCount`, and `DiscoveredModels` properties.

    **Examples:**

    ```powershell
    # Create a Full repository and make it active
    New-LnvRMRepository -Path 'D:\LenovoUpdates\Production' -Name 'Production' -SetActive

    # Create a Hybrid repository for metadata-only storage
    New-LnvRMRepository -Path 'D:\lenovo\hybrid' -Name 'HybridRepo' -Mode 'Hybrid'

    # Preview what would be created without making changes
    New-LnvRMRepository -Path 'D:\TestRepo' -Name 'Test' -WhatIf
    ```

<a id="get-lnvrmrepository"></a>
??? note "Get-LnvRMRepository"

    **Synopsis:** Lists registered repositories and indicates which is active.

    **Description:** Reads the module configuration and returns repository objects. Each returned object includes an `Active` property indicating whether that repository is the current active target.

    **Parameters:**

    | Parameter | Type | Required | Description |
    | --- | --- | --- | --- |
    | `-Name` | String | No | Filter results to the repository with this name. |
    | `-ActiveOnly` | Switch | No | Return only the active repository. |

    **Output:** Repository objects with `Name`, `Path`, `Mode`, and `Active` properties.

    **Examples:**

    ```powershell
    # List all registered repositories
    Get-LnvRMRepository

    # Get the currently active repository
    Get-LnvRMRepository -ActiveOnly

    # Check whether a specific repo is active
    (Get-LnvRMRepository -Name 'Production').Active
    ```

<a id="set-lnvrmrepository"></a>
??? note "Set-LnvRMRepository"

    **Synopsis:** Modifies repository settings or switches the active repository.

    **Description:** Identify the target repository by `-Name` or `-Path`, then apply one or more changes. You can set the repository active, change its mode, and rename it in a single call.

    **Parameters:**

    | Parameter | Type | Required | Description |
    | --- | --- | --- | --- |
    | `-Path` | String | Conditional | Path of the repository to modify. Required if `-Name` is not specified. |
    | `-Name` | String | Conditional | Name of the repository to modify. Required if `-Path` is not specified. |
    | `-SetActive` | Switch | No | Make this the active repository. |
    | `-Mode` | String | No | Change the mode: `Full` or `Hybrid`. |
    | `-NewName` | String | No | Rename the repository. |

    **Supports:** `-WhatIf`, `-Confirm`

    **Output:** The updated repository object.

    **Examples:**

    ```powershell
    # Switch the active repository
    Set-LnvRMRepository -Name 'Production' -SetActive

    # Convert an existing repository to Hybrid mode
    Set-LnvRMRepository -Name 'Production' -Mode 'Hybrid'

    # Rename a repository
    Set-LnvRMRepository -Name 'OldName' -NewName 'Production-2026'

    # Combine multiple changes in one call
    Set-LnvRMRepository -Name 'Staging' -SetActive -Mode 'Full'
    ```

<a id="remove-lnvrmrepository"></a>
??? note "Remove-LnvRMRepository"

    **Synopsis:** Unregisters a repository from the module configuration.

    **Description:** Removes the repository entry from configuration. Files on disk are not deleted. If the removed repository was the active one, the first remaining registered repository (if any) is promoted to active automatically.

    **Parameters:**

    | Parameter | Type | Required | Description |
    | --- | --- | --- | --- |
    | `-Path` | String | Conditional | Path of the repository to remove. Required if `-Name` is not specified. |
    | `-Name` | String | Conditional | Name of the repository to remove. Required if `-Path` is not specified. |

    **Supports:** `-WhatIf`, `-Confirm` (ConfirmImpact: High)

    !!! warning "Files are not deleted"
        This cmdlet only removes the configuration entry. The repository folder and all its contents remain on disk. Re-register the same path with `New-LnvRMRepository` to pick up an existing repository later.

    **Examples:**

    ```powershell
    # Remove by name
    Remove-LnvRMRepository -Name 'Test Lab'

    # Remove by path
    Remove-LnvRMRepository -Path 'D:\LenovoUpdates\Staging'

    # Preview without making changes
    Remove-LnvRMRepository -Name 'OldRepo' -WhatIf
    ```

---

#### Model Management

<a id="add-lnvrmmodel"></a>
??? note "Add-LnvRMModel"

    **Synopsis:** Registers a Lenovo model for update searches.

    **Description:** Adds a model entry to the configuration by Machine Type code, friendly name, and target OS. Configured models are searched when running `Search-LnvRMUpdate` without a `-MachineType` override.

    **Parameters:**

    | Parameter | Type | Required | Description |
    | --- | --- | --- | --- |
    | `-MachineType` | String | Yes | 4-character Lenovo Machine Type code. Case-insensitive; stored as uppercase. Example: `21NT`. |
    | `-FriendlyName` | String | Yes | Human-readable model name. Example: `ThinkPad X1 Carbon Gen 11`. |
    | `-OS` | String | Yes | Target operating system: `Windows 10` or `Windows 11`. |

    **Output:** The new model object with `MachineType`, `FriendlyName`, and `OS` properties.

    **Examples:**

    ```powershell
    # Add a ThinkPad for Windows 11
    Add-LnvRMModel -MachineType '21NT' -FriendlyName 'ThinkPad X1 Carbon Gen 11' -OS 'Windows 11'

    # Add the same model for both OS versions
    Add-LnvRMModel -MachineType '21NT' -FriendlyName 'ThinkPad X1 Carbon Gen 11' -OS 'Windows 10'
    Add-LnvRMModel -MachineType '21NT' -FriendlyName 'ThinkPad X1 Carbon Gen 11' -OS 'Windows 11'

    # Add a ThinkCentre
    Add-LnvRMModel -MachineType '11SX' -FriendlyName 'ThinkCentre M75q Gen 2' -OS 'Windows 11'
    ```

<a id="import-lnvrmmodel"></a>
??? note "Import-LnvRMModel"

    **Synopsis:** Adds models in bulk from a CSV file.

    **Description:** Checks every row in the file, then adds all valid rows to the configuration in a single write. Each row is returned with a status and, if it wasn't added, a reason.

    **Parameters:**

    | Parameter | Type | Required | Description |
    | --- | --- | --- | --- |
    | `-Path` | String | Yes | Path to the CSV file. |
    | `-Delimiter` | String | No | Delimiter used in the file. Default: `,`. |
    | `-ValidateMachineType` | Switch | No | Check each machine type and OS against Lenovo's online catalog before adding it. Requires internet access. |
    | `-MaxConcurrent` | Int | No | Maximum parallel catalog requests with `-ValidateMachineType`, from `1` to `32`. Default: `8`. |

    **CSV columns:** All three columns are required. Header names are not case-sensitive.

    | Column | Accepted header names | Valid values |
    | --- | --- | --- |
    | `MachineType` | `MachineType`, `Machine Type`, `MTM`, `MT`, `Type` | Exactly 4 letters or digits |
    | `FriendlyName` | `FriendlyName`, `Friendly Name`, `Name`, `Model`, `Description` | Letters, digits, spaces, and `' - _ . ( ) ,` |
    | `OS` | `OS`, `OperatingSystem`, `Operating System` | `Windows 10` or `Windows 11`. Short forms such as `Win11` and `11` are accepted. |

    ``` text title="models.csv"
    MachineType,FriendlyName,OS
    21NT,ThinkPad X1 Carbon Gen 11,Windows 11
    20FU,ThinkPad T470,Windows 10
    ```

    **Supports:** `-WhatIf`, `-Confirm`

    **Output:** One object per row with the following properties:

    | Property | Description |
    | --- | --- |
    | `Line` | Line number in the file. The header is line 1. |
    | `MachineType`, `FriendlyName`, `OS` | Values read from the row |
    | `Status` | `Added`, `Skipped` (already configured, repeated in the file, or not confirmed), or `Invalid` |
    | `Reason` | Why the row wasn't added |

    !!! note "Connection problems are reported as Invalid"
        With `-ValidateMachineType`, a row is also marked `Invalid` if the catalog request fails because of a network or proxy problem. Check the `Reason` text, and run [`Test-LnvRMConnection`](#test-lnvrmconnection) if many rows fail.

    **Examples:**

    ```powershell
    # Preview the import without changing the configuration
    Import-LnvRMModel -Path .\models.csv -WhatIf

    # Import all valid rows
    Import-LnvRMModel -Path .\models.csv

    # Check each machine type online and list only the rows that were not added
    Import-LnvRMModel -Path .\models.csv -ValidateMachineType |
        Where-Object { $_.Status -ne 'Added' }
    ```

<a id="get-lnvrmmodel"></a>
??? note "Get-LnvRMModel"

    **Synopsis:** Lists configured models.

    **Description:** Returns all models registered in the module configuration. Optionally filter by Machine Type code.

    **Parameters:**

    | Parameter | Type | Required | Description |
    | --- | --- | --- | --- |
    | `-MachineType` | String | No | Filter to entries matching this 4-character Machine Type code. |

    **Output:** Model objects with `MachineType`, `FriendlyName`, and `OS` properties.

    **Examples:**

    ```powershell
    # List all configured models
    Get-LnvRMModel

    # Check whether a specific machine type is registered
    Get-LnvRMModel -MachineType '21NT'
    ```

<a id="remove-lnvrmmodel"></a>
??? note "Remove-LnvRMModel"

    **Synopsis:** Removes a model from the configuration.

    **Description:** Deletes model entries by Machine Type. If `-OS` is omitted, all entries for that Machine Type (across all OS versions) are removed. If `-OS` is specified, only the matching Machine Type plus OS combination is removed.

    **Parameters:**

    | Parameter | Type | Required | Description |
    | --- | --- | --- | --- |
    | `-MachineType` | String | Yes | 4-character Machine Type code to remove. |
    | `-OS` | String | No | If specified, removes only the entry for this OS (`Windows 10` or `Windows 11`). If omitted, all OS entries for the Machine Type are removed. |

    **Supports:** `-WhatIf`, `-Confirm`

    **Examples:**

    ```powershell
    # Remove all OS entries for a machine type
    Remove-LnvRMModel -MachineType '20FU'

    # Remove only the Windows 10 entry
    Remove-LnvRMModel -MachineType '20FU' -OS 'Windows 10'
    ```

---

#### Update Operations

<a id="search-lnvrmupdate"></a>
??? note "Search-LnvRMUpdate"

    **Synopsis:** Queries Lenovo online catalogs for available updates.

    **Description:** Fetches catalog XML files for each configured model in parallel, parses the individual package descriptor XMLs, deduplicates packages that appear in multiple model catalogs, and returns structured update objects. By default, all configured models are searched. Use `-MachineType` and `-OS` together to search a single model without registering it.

    **Parameters:**

    | Parameter | Type | Required | Description |
    | --- | --- | --- | --- |
    | `-MachineType` | String | No | Override - search this specific Machine Type instead of all configured models. Requires `-OS`. |
    | `-OS` | String | Conditional | Required when `-MachineType` is used. `Windows 10` or `Windows 11`. |
    | `-MaxConcurrent` | Int | No | Maximum parallel HTTP requests. Default: `8`. |

    **Output:** Array of `LnvRM.CatalogUpdate` objects with the following properties:

    | Property | Description |
    | --- | --- |
    | `PackageID` | Unique package identifier |
    | `PackageName` | Short package name |
    | `Title` | Full package display name |
    | `Version` | Package version string |
    | `Category` | Update category from the catalog |
    | `Severity` | `Critical`, `Recommended`, or `Optional` |
    | `RebootType` | `No Reboot`, `Requires Reboot`, `Forces Reboot`, `Delayed Reboot`, or `Shutdown After Install` |
    | `PackageType` | `Application`, `Driver`, `BIOS`, or `Firmware` |
    | `ReleaseDate` | Package release date |
    | `InstallerFileName` | Installer file name |
    | `InstallerSize` | Installer size in bytes |
    | `InstallerSHA256` | Expected SHA-256 hash of the installer |
    | `DownloadURL` | Full download URL for the installer |
    | `ReadmeURL` | Full URL for the readme file |
    | `DescriptorURL` | Full URL for the descriptor XML |
    | `DescriptorSHA256` | Expected SHA-256 hash of the descriptor |
    | `ApplicableModels` | Array of machine type and OS objects this package applies to |

    If the proxy refuses the requests (HTTP 407), the search stops, returns no updates, and writes an error with the ErrorId `ProxyAuthRequired`. Set an account with [`Set-LnvRMProxyCredential`](#set-lnvrmproxycredential) and search again.

    **Examples:**

    ```powershell
    # Search all configured models
    $updates = Search-LnvRMUpdate

    # Search a single model without adding it to configuration
    $updates = Search-LnvRMUpdate -MachineType '21NT' -OS 'Windows 11'

    # Show only Critical updates
    Search-LnvRMUpdate | Where-Object { $_.Severity -eq 'Critical' }

    # Show a summary by package type
    Search-LnvRMUpdate | Group-Object PackageType | Select-Object Name, Count
    ```

<a id="save-lnvrmupdate"></a>
??? note "Save-LnvRMUpdate"

    **Synopsis:** Downloads updates to the active repository.

    **Description:** Accepts pipeline input from `Search-LnvRMUpdate`. For each update, creates a subfolder under the repository root named after the Package ID, then downloads the installer (Full mode only), descriptor XML, readme, and any external files referenced by the descriptor. Verifies SHA-256 checksums on all files and checks Lenovo digital signatures on the installer and descriptor XML. Packages that fail signature verification are removed and logged. All database writes are protected by a file lock to prevent concurrent modification.

    In Hybrid mode, only the descriptor XML and readme are downloaded. Installer files are omitted - client devices must have internet access to retrieve installers from the Lenovo CDN.

    **Parameters:**

    | Parameter | Type | Required | Description |
    | --- | --- | --- | --- |
    | `-Update` | Object[] | Yes | One or more `LnvRM.CatalogUpdate` objects from `Search-LnvRMUpdate`. Accepts pipeline input. |
    | `-Repository` | String | No | Override the active repository path. |
    | `-Status` | String | No | Initial status for downloaded packages: `Test` (default) or `Active`. |

    **Supports:** `-WhatIf`, `-Confirm`

    **Output:** A `LnvRM.SaveResult` object with:

    | Property | Description |
    | --- | --- |
    | `Downloaded` | Array of packages successfully written to the repository |
    | `SignatureSkipped` | Array of `LnvRM.SignatureFailure` objects for packages rejected due to signature failure |
    | `ExternalFileFailures` | Array of `LnvRM.ExternalFileFailure` objects for packages where a required external file could not be downloaded |
    | `ProxyAuthRequired` | `True` if the batch stopped because the proxy refused a download (HTTP 407) |
    | `ProxyAuthFailure` | `LnvRM.ProxyAuthFailure` object with the `PackageID`, `Title`, and `Reason` for the refused package, or empty |
    | `NotAttempted` | Array of updates that were not tried because the batch stopped |

    A proxy refusal stops the whole batch, because the proxy would refuse the remaining downloads too. The refused package's folder is removed, and packages that already downloaded stay in the repository.

    **Examples:**

    ```powershell
    # Download all Critical updates to the active repository at Test status
    Search-LnvRMUpdate | Where-Object { $_.Severity -eq 'Critical' } | Save-LnvRMUpdate

    # Download and immediately promote to Active
    Search-LnvRMUpdate | Where-Object { $_.PackageType -eq 'BIOS' } | Save-LnvRMUpdate -Status 'Active'

    # Download to a specific repository path
    $updates = Search-LnvRMUpdate
    Save-LnvRMUpdate -Update $updates -Repository 'D:\LenovoUpdates\Staging'

    # Check results for failures
    $result = Search-LnvRMUpdate | Save-LnvRMUpdate
    if ($result.SignatureSkipped.Count -gt 0) {
        $result.SignatureSkipped | Format-Table PackageID, Title, Reason
    }
    ```

<a id="get-lnvrmrepocontent"></a>
??? note "Get-LnvRMRepoContent"

    **Synopsis:** Lists all packages currently in the repository.

    **Description:** Reads `database.xml` from the active (or specified) repository and returns structured package objects. By default, also checks for superseded packages within the repository and adds `IsSuperseded` and `SupersededBy` properties to each result.

    **Parameters:**

    | Parameter | Type | Required | Description |
    | --- | --- | --- | --- |
    | `-Repository` | String | No | Override the active repository path. |
    | `-Status` | String | No | Filter by status: `Test` or `Active`. |
    | `-MachineType` | String | No | Filter to packages that include this Machine Type in their supported systems list. |
    | `-SkipSuperseded` | Switch | No | Skip superseded package detection for faster results when only package identity is needed. |

    **Output:** Package objects from `database.xml`, with `IsSuperseded` (bool) and `SupersededBy` (string) properties added unless `-SkipSuperseded` is used.

    **Examples:**

    ```powershell
    # List all packages in the active repository
    Get-LnvRMRepoContent

    # List only Active packages for a specific model
    Get-LnvRMRepoContent -Status 'Active' -MachineType '21NT'

    # Find superseded packages for cleanup
    Get-LnvRMRepoContent | Where-Object { $_.IsSuperseded } | Select-Object PackageID, Description, SupersededBy

    # Quick count without superseded detection overhead
    (Get-LnvRMRepoContent -SkipSuperseded).Count
    ```

<a id="set-lnvrmupdatestatus"></a>
??? note "Set-LnvRMUpdateStatus"

    **Synopsis:** Changes a package's status between Test and Active.

    **Description:** Updates the `Status` field for the specified package in `database.xml`. The previous status is preserved in `PreviousStatus` to allow tracking. The database lock is held during the read-modify-write operation.

    **Parameters:**

    | Parameter | Type | Required | Description |
    | --- | --- | --- | --- |
    | `-PackageID` | String | Yes | The Package ID of the update to modify. |
    | `-Status` | String | Yes | The new status: `Test` or `Active`. |
    | `-Repository` | String | No | Override the active repository path. |

    **Supports:** `-WhatIf`, `-Confirm`

    **Output:** The updated package object.

    **Examples:**

    ```powershell
    # Promote a single package to Active
    Set-LnvRMUpdateStatus -PackageID 'n4bce08w' -Status 'Active'

    # Promote all Test packages to Active
    Get-LnvRMRepoContent -Status 'Test' |
        ForEach-Object { Set-LnvRMUpdateStatus -PackageID $_.PackageID -Status 'Active' }

    # Demote a package back to Test
    Set-LnvRMUpdateStatus -PackageID 'n4bce08w' -Status 'Test'
    ```

<a id="remove-lnvrmupdate"></a>
??? note "Remove-LnvRMUpdate"

    **Synopsis:** Removes a package from the repository.

    **Description:** Moves the package folder to the Windows Recycle Bin and removes its entry from `database.xml`. If the Recycle Bin move fails (for example, on a network path that does not support the Recycle Bin), the operation aborts and the database entry is preserved. Use `-Force` to permanently delete instead when the Recycle Bin is unavailable.

    **Parameters:**

    | Parameter | Type | Required | Description |
    | --- | --- | --- | --- |
    | `-PackageID` | String | Yes | The Package ID of the update to remove. |
    | `-Repository` | String | No | Override the active repository path. |
    | `-Force` | Switch | No | If the Recycle Bin move fails, permanently delete the package folder instead of aborting. |

    **Supports:** `-WhatIf`, `-Confirm` (ConfirmImpact: High)

    **Examples:**

    ```powershell
    # Remove a single package (moves to Recycle Bin)
    Remove-LnvRMUpdate -PackageID 'n4bce08w'

    # Remove from a network share where Recycle Bin is unavailable
    Remove-LnvRMUpdate -PackageID 'n4bce08w' -Force

    # Remove all superseded packages
    Get-LnvRMRepoContent | Where-Object { $_.IsSuperseded } |
        ForEach-Object { Remove-LnvRMUpdate -PackageID $_.PackageID }
    ```

<a id="sync-lnvrmsupportedsystem"></a>
??? note "Sync-LnvRMSupportedSystem"

    **Synopsis:** Adds missing model associations to packages already in the repository.

    **Description:** Compares the `ApplicableModels` on each update object (from `Search-LnvRMUpdate`) against the existing `<SystemCompatibility>` entries in `database.xml`. For each Machine Type and OS combination not already recorded, adds a new `<System>` entry. Only packages whose Package ID already exists in the repository are processed.

    This cmdlet is called automatically by `Save-LnvRMUpdate` (for packages that were skipped as duplicates) and by the GUI after each search. You generally do not need to call it directly unless scripting a custom workflow.

    **Parameters:**

    | Parameter | Type | Required | Description |
    | --- | --- | --- | --- |
    | `-RepositoryPath` | String | Yes | Path to the repository root. |
    | `-Updates` | Object[] | Yes | Array of update objects from `Search-LnvRMUpdate`. Only updates whose Package ID is already in the repository are processed. |

    **Examples:**

    ```powershell
    # Manually sync after adding a new model
    $updates = Search-LnvRMUpdate
    Sync-LnvRMSupportedSystem -RepositoryPath (Get-LnvRMRepository -ActiveOnly).Path -Updates $updates
    ```

<a id="update-lnvrmcategory"></a>
??? note "Update-LnvRMCategory"

    **Synopsis:** Records the category and package type of updates for a repository.

    **Description:** Saves the `Category` and `PackageType` values from `Search-LnvRMUpdate` results to a `categories.json` file in the repository folder, because `database.xml` can't store them. Empty values are skipped, so they never overwrite a stored value. `database.xml` is not changed.

    `Save-LnvRMUpdate` calls this cmdlet automatically for packages it downloads, and the GUI calls it for packages already in the repository. If you manage a repository with scripts, run it yourself to fill in values for packages downloaded before categories were recorded.

    **Parameters:**

    | Parameter | Type | Required | Description |
    | --- | --- | --- | --- |
    | `-Update` | Object[] | Yes | One or more update objects from `Search-LnvRMUpdate`. Accepts pipeline input. |
    | `-Repository` | String | No | Override the active repository path. |

    **Supports:** `-WhatIf`, `-Confirm`

    **Output:** The number of category and type values added or changed.

    **Examples:**

    ```powershell
    # Record categories for the active repository
    Search-LnvRMUpdate | Update-LnvRMCategory

    # Record categories for a specific repository
    Search-LnvRMUpdate | Update-LnvRMCategory -Repository 'D:\LenovoUpdates\Staging'
    ```

---

#### Audit and Preferences

<a id="get-lnvrmauditlog"></a>
??? note "Get-LnvRMAuditLog"

    **Synopsis:** Reads audit log entries from the repository.

    **Description:** Reads daily audit log files (`audit_YYYY-MM-DD.log`) from the `logs` subfolder of the specified (or active) repository. Parses each line into structured objects. All significant operations - repository creation, downloads, deletions, status changes, and signature failures - are recorded here.

    **Parameters:**

    | Parameter | Type | Required | Description |
    | --- | --- | --- | --- |
    | `-Repository` | String | No | Override the active repository path. |
    | `-Date` | String | No | Read only the log file for this date in `YYYY-MM-DD` format. If omitted, all available log files are read. |
    | `-Last` | Int | No | Return only the last N entries across all matched log files. |

    **Output:** `LnvRM.AuditEntry` objects with the following properties:

    | Property | Description |
    | --- | --- |
    | `Timestamp` | Date and time of the operation |
    | `User` | Windows username that performed the operation |
    | `Action` | Operation code (see table below) |
    | `Message` | Human-readable description |
    | `LogFile` | Source log filename |

    **Action codes:**

    | Code | Description |
    | --- | --- |
    | `REPO_CREATE` | A new repository was created |
    | `REPO_CONFIG` | Repository settings were modified (set active, renamed, mode changed) |
    | `DOWNLOAD` | A package was downloaded to the repository |
    | `DELETE` | A package was removed from the repository |
    | `STATUS_CHANGE` | A package status was changed between Test and Active |
    | `SIGNATURE_FAIL` | A package was rejected because signature verification failed |
    | `EXTERNAL_FAIL` | A package was rejected because a required external file could not be downloaded |
    | `DOWNLOAD_FAIL` | The proxy refused a download (HTTP 407) and the batch was stopped |
    | `SYNC` | Supported systems were added to an existing package |

    **Examples:**

    ```powershell
    # Show all audit entries for the active repository
    Get-LnvRMAuditLog

    # Show the 20 most recent entries
    Get-LnvRMAuditLog -Last 20

    # Review today's activity
    Get-LnvRMAuditLog -Date (Get-Date -Format 'yyyy-MM-dd')

    # Find all signature failures
    Get-LnvRMAuditLog | Where-Object { $_.Action -eq 'SIGNATURE_FAIL' }

    # Show audit entries formatted as a table
    Get-LnvRMAuditLog -Last 50 | Format-Table Timestamp, User, Action, Message -AutoSize
    ```

<a id="get-lnvrmpreference"></a>
??? note "Get-LnvRMPreference"

    **Synopsis:** Reads an application preference value from the configuration.

    **Description:** Returns the value of a named preference from the module configuration. Returns `$null` if the preference has not been set.

    **Parameters:**

    | Parameter | Type | Required | Description |
    | --- | --- | --- | --- |
    | `-Name` | String | Yes | The preference name to retrieve. |

    **Known preferences:**

    | Name | Valid Values | Description |
    | --- | --- | --- |
    | `DownloadMethod` | `BITS`, `WebClient` | Controls how files are transferred during `Save-LnvRMUpdate` |
    | `ProxyMode` | `System`, `None`, `Manual` | `System` (default) uses the current user's Windows proxy settings, or the machine-wide WinHTTP proxy when running as SYSTEM. `None` connects directly. `Manual` uses `ProxyUrl` and `ProxyBypass`. |
    | `ProxyUrl` | Proxy address and port | Used in `Manual` mode. Example: `http://proxy.contoso.com:8080` |
    | `ProxyBypass` | Host names separated by `;` or `,` | Hosts that skip the proxy in `Manual` mode. Wildcards are allowed, and `<local>` means host names without a dot. Example: `*.contoso.local;<local>` |
    | `ProxyUseDefaultCredentials` | `true`, `false` | `true` (default) signs in to the proxy with the Windows account. Ignored while an account is set with `Set-LnvRMProxyCredential`. |

    **Examples:**

    ```powershell
    # Check the current download method
    Get-LnvRMPreference -Name 'DownloadMethod'

    # Check the current proxy mode
    Get-LnvRMPreference -Name 'ProxyMode'
    ```

<a id="set-lnvrmpreference"></a>
??? note "Set-LnvRMPreference"

    **Synopsis:** Writes an application preference value to the configuration.

    **Description:** Sets a named preference value. The `DownloadMethod` and proxy preferences are validated against the values listed under [`Get-LnvRMPreference`](#get-lnvrmpreference). Other names are accepted without validation for forward compatibility. The reserved names `ActiveRepository`, `Repositories`, and `Models` are rejected - use the appropriate cmdlets for those.

    **Parameters:**

    | Parameter | Type | Required | Description |
    | --- | --- | --- | --- |
    | `-Name` | String | Yes | The preference name to set. |
    | `-Value` | String | Yes | The value to assign. Use an empty string to clear `ProxyUrl` or `ProxyBypass`. |

    **Supports:** `-WhatIf`, `-Confirm` (ConfirmImpact: Low)

    Proxy preferences take effect immediately in the current session.

    !!! warning "Proxy preference behavior"
        - `ProxyUrl` must contain only the address and port. Values with a path, query, or user name are rejected. Use [`Set-LnvRMProxyCredential`](#set-lnvrmproxycredential) for the account.
        - Use an `http://` proxy address. An `https://` address is accepted, but BITS always contacts the proxy over HTTP.
        - If `ProxyMode` is `Manual` and `ProxyUrl` is empty, the Windows proxy settings are used.
        - Proxy preferences are ignored, with a warning, if a non-administrator owns `config.json` or can change it.

    **Examples:**

    ```powershell
    # Switch to BITS for download transfers
    Set-LnvRMPreference -Name 'DownloadMethod' -Value 'BITS'

    # Switch back to WebClient
    Set-LnvRMPreference -Name 'DownloadMethod' -Value 'WebClient'

    # Use a specific proxy
    Set-LnvRMPreference -Name 'ProxyUrl' -Value 'http://proxy.contoso.com:8080'
    Set-LnvRMPreference -Name 'ProxyMode' -Value 'Manual'

    # Go back to the Windows proxy settings
    Set-LnvRMPreference -Name 'ProxyMode' -Value 'System'
    ```

---

#### Proxy and Connectivity

These cmdlets require module version 1.0.5 or later. Set the proxy mode, address, and bypass list with [`Set-LnvRMPreference`](#set-lnvrmpreference).

<a id="test-lnvrmconnection"></a>
??? note "Test-LnvRMConnection"

    **Synopsis:** Tests whether Lenovo's download server is reachable with the current proxy settings.

    **Description:** Requests one catalog file from `download.lenovo.com` through the same proxy that searches and WebClient downloads use, then reports which proxy was used and the response. The catalog of the first configured model is used. If no models are configured, the catalog folder is requested instead.

    **Parameters:**

    | Parameter | Type | Required | Description |
    | --- | --- | --- | --- |
    | `-Uri` | Uri | No | Test this URL instead of the default catalog. |
    | `-TimeoutSeconds` | Int | No | How long to wait for a response, from `1` to `600`. Default: `30`. |

    **Output:** An object with the following properties:

    | Property | Description |
    | --- | --- |
    | `Uri` | The URL that was tested |
    | `Reachable` | `True` if the server answered. Any HTTP response other than 407 counts, including 403 and 404, because it shows that the route works. |
    | `StatusCode` | HTTP status code, or empty if there was no response |
    | `Message` | `OK`, or a description of the problem with a suggested fix |
    | `ProxyMode` | Mode in effect: `System`, `None`, or `Manual` |
    | `ProxySource` | Where the proxy came from: `System`, `None`, `Manual`, or `WinHttp` (the machine-wide proxy, used when running as SYSTEM) |
    | `ProxyAddress` | Proxy used for this URL, or `Direct` |
    | `UseDefaultCredentials` | `True` if the Windows account is used to sign in to the proxy |
    | `ProxyUserName` | The proxy account in use, if one is set |
    | `ElapsedMs` | Time taken in milliseconds |

    **Examples:**

    ```powershell
    # Test with the current settings
    Test-LnvRMConnection

    # Stop a script early if Lenovo's servers can't be reached
    $test = Test-LnvRMConnection -TimeoutSeconds 20
    if (-not $test.Reachable) { throw $test.Message }
    ```

<a id="set-lnvrmproxycredential"></a>
??? note "Set-LnvRMProxyCredential"

    **Synopsis:** Sets the account used to sign in to the proxy.

    **Description:** Use this when the proxy doesn't accept the Windows account that runs the module. By default, the account is saved, encrypted, in Windows Credential Manager (generic credential `Lenovo.TVRM:Proxy`) for the current Windows user on this PC, and is used again in later sessions. The password is never written to `config.json`.

    While an account is set, it is used instead of the Windows account for searches and for WebClient and BITS downloads. It takes effect immediately.

    **Parameters:**

    | Parameter | Type | Required | Description |
    | --- | --- | --- | --- |
    | `-Credential` | PSCredential | No | The proxy account. User names can be `user`, `DOMAIN\user`, or `user@domain`. Prompts if omitted. |
    | `-SessionOnly` | Switch | No | Keep the account in memory until PowerShell exits or the module is removed. An account that is already saved is kept, but the session account is used instead. |

    **Supports:** `-WhatIf`, `-Confirm` (ConfirmImpact: Low)

    !!! warning "Saved accounts belong to one Windows user"
        Other users on the same PC can't use the saved account. If the module runs as SYSTEM (Configuration Manager, Intune, or a scheduled task), run this cmdlet as SYSTEM too, and pass `-Credential` because SYSTEM can't answer a prompt.

    **Examples:**

    ```powershell
    # Prompt for the account and save it
    Set-LnvRMProxyCredential

    # Save a specific account
    Set-LnvRMProxyCredential -Credential (Get-Credential 'CONTOSO\svc-proxy')

    # Use an account for this session only
    Set-LnvRMProxyCredential -Credential (Get-Credential 'CONTOSO\jdoe') -SessionOnly
    ```

<a id="get-lnvrmproxycredential"></a>
??? note "Get-LnvRMProxyCredential"

    **Synopsis:** Shows which proxy account is in use for the current Windows user.

    **Description:** Returns the account set with `Set-LnvRMProxyCredential`, or nothing if none is set. If both a session-only and a saved account exist, the session-only account is returned because it is the one in use. The password is not returned.

    **Parameters:** None

    **Output:** An object with the following properties:

    | Property | Description |
    | --- | --- |
    | `UserName` | The proxy account name |
    | `Saved` | `True` if the account is saved in Windows Credential Manager, `False` if it is session-only |
    | `Target` | Credential Manager entry name, or empty for a session-only account |

    **Examples:**

    ```powershell
    # Show the proxy account in use
    Get-LnvRMProxyCredential
    ```

<a id="remove-lnvrmproxycredential"></a>
??? note "Remove-LnvRMProxyCredential"

    **Synopsis:** Removes the proxy account for the current Windows user.

    **Description:** Clears the session-only account and deletes the account saved in Windows Credential Manager. Proxy sign-in then goes back to the Windows account, or to no sign-in if `ProxyUseDefaultCredentials` is `false`. Does nothing if no account is set.

    **Parameters:** None

    **Supports:** `-WhatIf`, `-Confirm` (ConfirmImpact: Low)

    **Examples:**

    ```powershell
    # Remove the proxy account
    Remove-LnvRMProxyCredential
    ```

---

## Common Usage Patterns

### Quick Reference

| Pattern | Use Case | Key Cmdlets |
| --- | --- | --- |
| Initial population | Seed a new repository with Critical updates for all models | [`Search-LnvRMUpdate`](#search-lnvrmupdate), [`Save-LnvRMUpdate`](#save-lnvrmupdate) |
| Status promotion | Move validated packages from Test to Active | [`Get-LnvRMRepoContent`](#get-lnvrmrepocontent), [`Set-LnvRMUpdateStatus`](#set-lnvrmupdatestatus) |
| Model expansion | Add a new model and sync existing packages | [`Add-LnvRMModel`](#add-lnvrmmodel), [`Search-LnvRMUpdate`](#search-lnvrmupdate), [`Sync-LnvRMSupportedSystem`](#sync-lnvrmsupportedsystem) |
| Repository cleanup | Remove superseded packages | [`Get-LnvRMRepoContent`](#get-lnvrmrepocontent), [`Remove-LnvRMUpdate`](#remove-lnvrmupdate) |
| Proxy setup | Reach Lenovo's servers through a proxy | [`Set-LnvRMPreference`](#set-lnvrmpreference), [`Set-LnvRMProxyCredential`](#set-lnvrmproxycredential), [`Test-LnvRMConnection`](#test-lnvrmconnection) |
| Audit review | Review download and failure history | [`Get-LnvRMAuditLog`](#get-lnvrmauditlog) |

??? note "Initial Repository Population"

    **Scenario:** Seed a new repository with all Critical and Recommended updates for a set of configured models.

    ```powershell
    # Create the repository
    New-LnvRMRepository -Path 'D:\LenovoUpdates\Production' -Name 'Production' -SetActive

    # Add models
    Add-LnvRMModel -MachineType '21NT' -FriendlyName 'ThinkPad X1 Carbon Gen 13' -OS 'Windows 11'
    Add-LnvRMModel -MachineType '21AH' -FriendlyName 'ThinkPad T14s Gen 3' -OS 'Windows 11'

    # Search and download Critical and Recommended updates at Test status
    $updates = Search-LnvRMUpdate | Where-Object { $_.Severity -in 'Critical', 'Recommended' }
    $result = Save-LnvRMUpdate -Update $updates -Status 'Test'

    Write-Host "Downloaded: $($result.Downloaded.Count)"
    Write-Host "Signature failures: $($result.SignatureSkipped.Count)"
    ```

??? note "Status Promotion Workflow"

    **Scenario:** After validating a set of Test packages, promote them all to Active.

    ```powershell
    # Review what is currently at Test status
    Get-LnvRMRepoContent -Status 'Test' | Format-Table PackageID, Description, Severity, ReleaseDate

    # Promote all Test packages to Active
    Get-LnvRMRepoContent -Status 'Test' | ForEach-Object {
        Set-LnvRMUpdateStatus -PackageID $_.PackageID -Status 'Active'
        Write-Host "Promoted: $($_.PackageID) - $($_.Description)"
    }

    # Verify
    Get-LnvRMRepoContent -Status 'Active' | Measure-Object
    ```

??? note "Adding a New Model to an Existing Repository"

    **Scenario:** The fleet has grown to include a new ThinkPad model. Add it and ensure existing repository packages are associated with it.

    ```powershell
    # Register the new model
    Add-LnvRMModel -MachineType '21CQ' -FriendlyName 'ThinkPad T14s Gen 3 AMD' -OS 'Windows 11'

    # Search - updates already in the repo will be identified
    $updates = Search-LnvRMUpdate

    # Download genuinely new packages (Save-LnvRMUpdate calls Sync-LnvRMSupportedSystem
    # automatically for already-in-repo packages)
    $result = Save-LnvRMUpdate -Update $updates

    Write-Host "New packages downloaded: $($result.Downloaded.Count)"
    ```

??? note "Repository Cleanup - Removing Superseded Packages"

    **Scenario:** Clean up the repository by removing packages that have been superseded by newer versions.

    ```powershell
    # Find superseded packages
    $superseded = Get-LnvRMRepoContent | Where-Object { $_.IsSuperseded }

    Write-Host "Found $($superseded.Count) superseded package(s):"
    $superseded | Format-Table PackageID, Description, SupersededBy

    # Remove them
    foreach ($pkg in $superseded) {
        Write-Host "Removing $($pkg.PackageID) - $($pkg.Description)..."
        Remove-LnvRMUpdate -PackageID $pkg.PackageID
    }
    ```

<a id="configuring-a-proxy"></a>
??? note "Configuring a Proxy"

    **Scenario:** The repository server reaches the internet through a proxy that needs its own account.

    ```powershell
    # Set the address and bypass list, then switch to Manual mode
    Set-LnvRMPreference -Name 'ProxyUrl' -Value 'http://proxy.contoso.com:8080'
    Set-LnvRMPreference -Name 'ProxyBypass' -Value '*.contoso.local;<local>'
    Set-LnvRMPreference -Name 'ProxyMode' -Value 'Manual'

    # Only needed if the proxy doesn't accept the Windows account
    Set-LnvRMProxyCredential -Credential (Get-Credential 'CONTOSO\svc-proxy')

    # Confirm the connection
    Test-LnvRMConnection | Format-List
    ```

    Check for a proxy refusal in an unattended script:

    ```powershell
    $updates = Search-LnvRMUpdate -ErrorVariable searchErrors -ErrorAction SilentlyContinue
    if ($searchErrors.FullyQualifiedErrorId -like 'ProxyAuthRequired*') {
        throw 'The proxy refused the search (HTTP 407). Check the proxy account.'
    }

    if ($updates) {
        $result = Save-LnvRMUpdate -Update $updates
        if ($result.ProxyAuthRequired) {
            Write-Warning "Stopped at $($result.ProxyAuthFailure.PackageID). Not attempted: $($result.NotAttempted.Count)"
        }
    }
    ```

??? note "Audit Log Review"

    **Scenario:** Review repository activity for the past week and highlight any failures.

    ```powershell
    # Get all entries from the last 7 days
    $startDate = (Get-Date).AddDays(-7)
    $entries = Get-LnvRMAuditLog | Where-Object {
        [datetime]$_.Timestamp -ge $startDate
    }

    # Summary by action type
    $entries | Group-Object Action | Select-Object Name, Count | Sort-Object Count -Descending

    # Show any failures
    $failures = $entries | Where-Object { $_.Action -in 'SIGNATURE_FAIL', 'EXTERNAL_FAIL' }
    if ($failures) {
        Write-Warning "$($failures.Count) failure(s) found:"
        $failures | Format-Table Timestamp, Action, Message
    }
    else {
        Write-Host 'No failures found.'
    }
    ```

---

## See Also

- [ThinkVantage Repository Manager GUI Guide](./index.md)

!!! question "Need Help?"
    Have questions? Visit the [Enterprise Client Management Forum](https://forums.lenovo.com/t5/Enterprise-Client-Management/bd-p/sa01_eg).
