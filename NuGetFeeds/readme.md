# Private NuGet Feeds

This folder holds local NuGet feeds for third-party packages Camelot uses that are not published to nuget.org. Each subfolder is one feed. KAT Policies installs the GemFire feed under `C:\BTR\NuGetFeeds\GemFire`.

## Updating the GemFire feed

Add new, approved `.nupkg` files directly to `NuGetFeeds\GemFire` in the Policies repository. Keep older versions so branches that still reference them can restore. Do not include vendor ZIPs, loose DLLs, or symbol packages. Edit this README in Policies, not in the destination.

Run `scripts\update.ps1` from Policies to copy the README and packages and register `GemFire Packages` in the user-level NuGet config (`%APPDATA%\NuGet\NuGet.Config`). If those files or the matching source already exist outside KAT ownership, run `scripts\update.ps1 -Overwrite` to adopt them. A same-name source pointing elsewhere is never replaced.

Setting `nugetFeeds.gemFire` to `false` in the KAT Policies metadata removes KAT-owned packages and the KAT-owned source registration. It leaves the README, unmanaged files, and unrelated sources alone.

## Registering GemFire on TFS build agents

The TFS job uses the Windows account running the agent service, not the account signed in through Remote Desktop. Copy the approved `.nupkg` files to `D:\tfs.agent\utilities\NuGetFeeds\GemFire` on each build server and make sure the service account can read that folder.

In elevated PowerShell, set `$config` for the server's agent account. If the service account has changed, use its actual profile instead.

**EW.QA (`NT AUTHORITY\NETWORK SERVICE`)**

```powershell
$config = "$env:windir\ServiceProfiles\NetworkService\AppData\Roaming\NuGet\NuGet.Config"
```

**NG.QA (`LocalSystem`)**

```powershell
$config = "$env:windir\System32\config\systemprofile\AppData\Roaming\NuGet\NuGet.Config"
```

Check the selected config:

```powershell
dotnet nuget list source --configfile $config
```

If the config exists and `GemFire Packages` is not listed, add it without replacing the existing sources or proxy settings:

```powershell
dotnet nuget add source 'D:\tfs.agent\utilities\NuGetFeeds\GemFire' --name 'GemFire Packages' --configfile $config
```

If the config file does not exist, run the `add source` command without `--configfile $config` from a one-time PowerShell step in the TFS job on that agent. Rerun the build after registering the source. No agent restart is needed.

## Checking the feed

```powershell
dotnet nuget list source
dotnet package search GemFire --source "C:\BTR\NuGetFeeds\GemFire"
```

Registering a feed does not install packages or modify projects. To change the package version a project uses, update its package reference or central package version, then run `dotnet restore`. The NuGet Gallery VS Code extension does not browse local folder feeds.
