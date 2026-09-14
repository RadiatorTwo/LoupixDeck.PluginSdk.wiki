# Plugin Store

LoupixDeck installs, updates and removes plugins from inside the app
(**Settings → Plugin Store**). There is no plugin server: the store reads a
curated list from the LoupixDeck repository and fetches each plugin's builds
from the **GitHub Releases of the plugin's own repository**.

```
plugin-store.json (LoupixDeck repo)  ──►  which plugins exist, where they live
        │
        ▼
GitHub Releases (plugin repo)        ──►  versions, packages, checksums, release notes
        │
        ▼
<config dir>/plugins/<id>/           ──►  installed, loaded live when possible
```

Plugins copied into the plugin folder by hand keep loading as before. The store
shows them as *manually installed* and never updates them.

## Getting listed

A plugin shows up in the store only when it has an entry in
[`plugin-store.json`](https://github.com/RadiatorTwo/LoupixDeck/blob/master/plugin-store.json)
at the root of the LoupixDeck repository. Adding a plugin means a pull request
to that file.

```json
{
  "id": "myplugin",
  "name": "My Plugin",
  "description": "One sentence about what it does.",
  "author": "you",
  "repository": "you/LoupixDeck.Plugin.MyPlugin",
  "icon": "https://raw.githubusercontent.com/you/LoupixDeck.Plugin.MyPlugin/master/icon.png",
  "platforms": [ "Windows", "Linux" ],
  "minSdkVersion": "1.22.0",
  "commandPrefixes": [ "MyPlugin." ]
}
```

| Field | Notes |
|---|---|
| `id` | Must equal `id` in the plugin's `plugin.json`. Stable forever — it is how installs, updates and config references match. Required. |
| `repository` | `owner/name` of the GitHub repository whose releases are the plugin's versions. Required. |
| `name`, `description`, `author` | Shown in the store list. |
| `icon` | Optional HTTPS URL of a square PNG. |
| `platforms` | `Windows` and/or `Linux`. Empty means both. The store hides a plugin whose platforms don't include the running OS. |
| `minSdkVersion` | Informational. Every release is checked against its own `plugin.json` (see [Compatibility](#compatibility)). |
| `commandPrefixes` | Optional. Prefixes of your `CommandName`s. Lets the host recognise buttons that use your commands on a machine where the plugin was never installed, e.g. from an imported config, and offer the store instead of treating them as shell commands. |

## Release format

Every **stable** GitHub release (not a draft, not a pre-release) with a tag
`vX.Y.Z` is a candidate. It must carry three assets:

| Asset | Content |
|---|---|
| `<id>-<version>-<platform>.zip` | `plugin.json` and the plugin files at the zip root. `<platform>` is `windows`, `linux` or `any`. |
| `plugin.json` | The same manifest, as a separate file, so the store can check compatibility without downloading the zip. |
| `SHA256SUMS` | `sha256sum` output covering the zip. The store verifies the download against it before unpacking and refuses a mismatch. |

Rules:

- `version` in `plugin.json` must be plain `major.minor.patch` and match the tag (`v1.4.0` ↔ `"1.4.0"`).
- The store looks for `-windows.zip` / `-linux.zip` first, then `-any.zip`.
- A release missing one of the assets, or whose `plugin.json` `id` differs from the catalog, is skipped.
- The release body is shown as the release notes (Markdown) before install and update.

## Release workflow

The SDK repository provides a reusable workflow that builds, packs and uploads
exactly that format. Add this as `.github/workflows/release.yml` to the plugin
repository:

```
name: Release Plugin

on:
  release:
    types: [published]
  workflow_dispatch:

permissions:
  contents: write

jobs:
  release:
    uses: RadiatorTwo/LoupixDeck.PluginSdk/.github/workflows/plugin-release.yml@master
```

Then publish a GitHub release with tag `v<version>`. The workflow checks out the
plugin next to the SDK (the layout your `nuget.config` expects), builds the SDK
package and the plugin, fails when the tag and `plugin.json` disagree, and
attaches the zip, `plugin.json` and `SHA256SUMS` to the release. A manual run
only produces the files as a build artifact.

| Input | Default | Use when |
|---|---|---|
| `project` | `<repository name>.csproj` | The project file is named differently (case matters on the Linux runner). |
| `dotnet-version` | `10.0.x` | The plugin needs another SDK to build. |

The package content is the build output minus `*.pdb`, `*.runtimeconfig.json`
and `LoupixDeck.PluginSdk.dll`, plus `plugin.json`.

## Compatibility

A release is offered only when its `plugin.json` passes both checks:

- `sdkVersion` has the host's major version **and is not newer** than the host's
  [`SdkInfo.Version`](API-Reference#sdkinfo). A plugin built against 1.22 is not
  offered to a host on 1.21 — it could call members that host doesn't have.
- `platform` matches the running OS.

When only a newer release fails the SDK check, the store says the plugin needs a
newer LoupixDeck instead of installing something that won't load. The loader
itself still applies only the major-version rule, so existing installs are
unaffected.

## Install, update, remove

| Action | What happens |
|---|---|
| Install | Download, SHA-256 check, unpack into `<config dir>/plugins/<id>/`, enable, load live. |
| Update | Same, replacing the folder. `settings.json` is kept. When the old version is loaded and its files are locked (Windows), the new files are staged and swapped in on the next start; the store shows *restart required*. |
| Remove | Unload and delete the folder (or on the next start when locked). |

The store writes a `store.json` marker into the folders it manages. A folder
without it is *manually installed*. Plugins that were bundled with older
LoupixDeck releases are adopted once, on the first start with a reachable
catalog, and get updates from then on.

Buttons and rules that use commands of a removed or missing plugin stay in the
config. The editor marks them unavailable, pressing them does nothing, and they
work again once the plugin is back. On startup, the host offers to open the
store when a config uses commands of a plugin that is not installed.

## Update check

After startup the host checks the store-managed plugins for newer compatible
releases in the background — only when the app's own update check is on, never
blocking, with no error dialogs. Results go to the log; available updates show
as a hint under the device switcher.
