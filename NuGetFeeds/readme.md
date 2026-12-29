# Private NuGet Feeds

This folder holds local NuGet feeds for third-party packages Camelot uses that are not published to nuget.org. Each subfolder is one feed. KAT Policies installs the GemFire feed under `C:\BTR\NuGetFeeds\GemFire`.

## Updating the GemFire feed

Add new, approved `.nupkg` files directly to `NuGetFeeds\GemFire` in the Policies repository. Keep older versions so branches that still reference them can restore. Do not include vendor ZIPs, loose DLLs, or symbol packages. Edit this README in Policies, not in the destination.

Run `scripts\update.ps1` from Policies to copy the README and packages and register `GemFire Packages` in the user-level NuGet config (`%APPDATA%\NuGet\NuGet.Config`). If those files or the matching source already exist outside KAT ownership, run `scripts\update.ps1 -Overwrite` to adopt them. A same-name source pointing elsewhere is never replaced.

Setting `nugetFeeds.gemFire` to `false` in the KAT Policies metadata removes KAT-owned packages and the KAT-owned source registration. It leaves the README, unmanaged files, and unrelated sources alone.

## Checking the feed

```powershell
dotnet nuget list source
dotnet package search GemFire --source "C:\BTR\NuGetFeeds\GemFire"
```

Registering a feed does not install packages or modify projects. To change the package version a project uses, update its package reference or central package version, then run `dotnet restore`. The NuGet Gallery VS Code extension does not browse local folder feeds.
