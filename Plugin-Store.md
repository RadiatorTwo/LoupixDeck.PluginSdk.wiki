# Plugin Store

LoupixDeck installs, updates and removes plugins from inside the app
(**Settings → Plugin Store**). There is no plugin server: the store reads one
curated list from the LoupixDeck repository, and that list already says which
version every plugin is at and where its package lies.

```
plugin-store.json (LoupixDeck repo)  ──►  which plugins exist, their published version,
        │                                 package URL and checksum — one request
        ▼
GitHub Releases (plugin repo)        ──►  the package itself, on install or update only
        │
        ▼
<config dir>/plugins/<id>/           ──►  installed, loaded live when possible
```

A refresh is that single download, whether the list holds ten plugins or a
thousand, and the versions are compared locally. A plugin's own repository is
reached only when you actually install or update: for the package, and for the
release notes shown while the confirmation dialog is already open.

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
  "minSdkVersion": "1.24.0",
  "commandPrefixes": [ "MyPlugin." ],
  "release": {
    "version": "1.4.0",
    "tag": "v1.4.0",
    "publishedAt": "2026-09-16T10:00:00Z",
    "sdkVersion": "1.23",
    "releaseNotesUrl": "https://github.com/you/LoupixDeck.Plugin.MyPlugin/releases/tag/v1.4.0",
    "packages": [
      {
        "platform": "any",
        "fileName": "myplugin-1.4.0-any.zip",
        "downloadUrl": "https://github.com/you/LoupixDeck.Plugin.MyPlugin/releases/download/v1.4.0/myplugin-1.4.0-any.zip",
        "sha256": "…"
      }
    ]
  }
}
```

The file itself carries `"schemaVersion": 2`, which is what makes `release`
required. An entry without one is listed but never offered — the app does not
fall back to searching the repository for versions.

| Field | Notes |
|---|---|
| `id` | Must equal `id` in the plugin's `plugin.json`. Stable forever — it is how installs, updates and config references match. Required. |
| `repository` | `owner/name` of the GitHub repository the release lives in. Required. |
| `name`, `description`, `author` | Shown in the store list. |
| `icon` | Optional HTTPS URL of a square PNG. |
| `platforms` | Any of `Windows`, `Linux` and `macOS`. Empty means every platform. The store hides a plugin whose platforms don't include the running OS. |
| `minSdkVersion` | Informational. What decides whether a release loads is `release.sdkVersion` (see [Compatibility](#compatibility)). |
| `commandPrefixes` | Optional. Prefixes of your `CommandName`s. Lets the host recognise buttons that use your commands on a machine where the plugin was never installed, e.g. from an imported config, and offer the store instead of treating them as shell commands. |
| `release` | The published version. Required. |

| `release` field | Notes |
|---|---|
| `version` | Plain `major.minor.patch`, equal to `version` in the package's `plugin.json`. Required. |
| `tag` | The GitHub tag, always `v<version>`. Required. |
| `publishedAt` | ISO-8601 UTC timestamp of the release. |
| `sdkVersion` | Copied from the package's `plugin.json`; decides which LoupixDeck versions are offered this release. Required. |
| `releaseNotesUrl` | Release page, shown when the notes themselves cannot be loaded. |
| `packages` | One entry per platform build: an `any` build, or one or more of `windows`, `linux` and `macos`, each optionally per CPU architecture (see [Architectures](#architectures)). Required, at least one. |
| `packages[].platform` | `windows`, `linux`, `macos` or `any` — the suffix of the zip. An architecture-specific build appends it: `windows-arm64`. |
| `packages[].architectures` | Optional. `x64` and/or `arm64`: the CPU architectures the package runs on. Missing means every architecture. |
| `packages[].fileName` | `<id>-<version>-<platform>.zip`. |
| `packages[].downloadUrl` | The release asset, `https://github.com/<repository>/releases/download/<tag>/<fileName>`. |
| `packages[].sha256` | Lower-case hex SHA-256 of that asset. A download that does not match is refused. |

You do not write this by hand: the [release workflow](#release-workflow) prints
the whole `release` object for you. A pull request touching the file is
[validated automatically](#validation).

## Release format

A release is published under a tag `vX.Y.Z` and carries three assets. They are
what the store entry points at and what the validation checks; the store itself
never browses your releases looking for them.

| Asset | Content |
|---|---|
| `<id>-<version>-<platform>.zip` | `plugin.json` and the plugin files at the zip root. `<platform>` is `windows`, `linux`, `macos` or `any`, or an architecture-specific `windows-arm64` (see [Architectures](#architectures)). One zip per package. |
| `plugin.json` | The same manifest, as a separate file, so the entry can be filled in and checked without unpacking the zip. |
| `SHA256SUMS` | `sha256sum` output covering the zips. Its hash becomes `packages[].sha256`, and the app verifies every download against it before unpacking. |

Rules:

- `version` in `plugin.json` must be plain `major.minor.patch` and match the tag (`v1.4.0` ↔ `"1.4.0"`).
- Of the packages listed in the entry, the app takes the one for the running OS and CPU architecture (`windows-arm64`), else the one for the running OS, else `any` — skipping a package whose `architectures` leave out the running one.
- A plugin that ships separate builds per OS lists each of them under `packages`.
- `platform` in `plugin.json` picks the suffix: `Windows` → `windows`, `Linux` → `linux`, `macOS` → `macos`, `All` (or none) → `any`.
- The release body is shown as the release notes before install and update, read on demand for that one version. When it cannot be read, the dialog links `releaseNotesUrl` instead and the install still proceeds.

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
| `runtimes` | empty | The plugin ships native code per CPU architecture. Runtime identifiers separated by spaces or commas, e.g. `win-x64 win-arm64`; see [Architectures](#architectures). |

The package content is the build output minus `*.pdb`, `*.runtimeconfig.json`
and `LoupixDeck.PluginSdk.dll`, plus `plugin.json`.

### Getting the store entry

Publishing the release is only half of it: users see the new version once
`plugin-store.json` names it. The same workflow run writes that entry for you —
it appears in the run's **job summary** as a JSON block, and in the build
artifact as `store-entry.json`:

```json
{
  "version": "1.4.0",
  "tag": "v1.4.0",
  "publishedAt": "2026-09-16T10:00:00Z",
  "sdkVersion": "1.23",
  "releaseNotesUrl": "https://github.com/you/LoupixDeck.Plugin.MyPlugin/releases/tag/v1.4.0",
  "packages": [ { "platform": "any", "fileName": "…", "downloadUrl": "…", "sha256": "…" } ]
}
```

Paste it as the `release` of your plugin's entry in
[`plugin-store.json`](https://github.com/RadiatorTwo/LoupixDeck/blob/master/plugin-store.json)
and open a pull request. If your plugin ships one package per OS (Windows, Linux,
macOS), each run emits one — merge them into the same `packages` array. A run
with `runtimes` emits all of its packages in one entry.

There is no bot and no token: nothing in your repository can write to the
LoupixDeck repository, so the pull request is yours to open.

### Validation

A pull request that touches `plugin-store.json` is checked before it can be
merged, against `plugin-store.schema.json` in the same repository and then
against the real packages. For every entry whose `release` the pull request
changes:

- the file is valid JSON, `schemaVersion` is `2`, and every required field is present and well-formed (semantic version, known platform, 64 hex digits of SHA-256, `https://` URLs);
- plugin ids are unique;
- `tag` is `v<version>`, and `fileName`, `downloadUrl` and `releaseNotesUrl` follow from the repository, tag and version;
- the package downloads, and its SHA-256 matches the entry;
- the `plugin.json` inside the package has the same `id`, `version` and `sdkVersion` as the entry;
- the `architectures` in that `plugin.json` allow every architecture the entry offers the package on, so a package is never installed where it refuses to load;
- the version is newer than the one already published for that plugin.

Entries the pull request leaves untouched are not downloaded again.

## Compatibility

A release is offered only when both hold:

- `release.sdkVersion` has the host's major version **and is not newer** than the
  host's [`SdkInfo.Version`](API-Reference#sdkinfo). A plugin built against 1.22
  is not offered to a host on 1.21 — it could call members that host doesn't have.
- `packages` contains a build for the running OS and CPU architecture, or an `any` build that allows it.

## Architectures

Windows and Linux run on x64 and ARM64. A plugin is loaded into the LoupixDeck
process, so what counts is the architecture of that process: the native ARM64
build of LoupixDeck cannot load an x64-only native library, while the x64 build
running emulated on an ARM64 machine still takes x64 plugins.

A purely managed plugin needs nothing: its `any` or `windows` package runs on
every architecture. Only native code needs one of the two options below.

**The plugin runs on one architecture only** — e.g. it loads a vendor DLL that
only exists for x64. Add `architectures` to `plugin.json`:

```json
{
  "id": "myplugin",
  "platform": "Windows",
  "architectures": [ "x64" ]
}
```

The release workflow copies the list to the package entry. The store then hides
the plugin on ARM64, and the loader refuses it there with a message instead of
failing on the missing library.

**The plugin ships native code per architecture** — set the `runtimes` input of
the [release workflow](#release-workflow):

```
jobs:
  release:
    uses: RadiatorTwo/LoupixDeck.PluginSdk/.github/workflows/plugin-release.yml@master
    with:
      runtimes: win-x64 win-arm64
```

The plugin is built once per runtime identifier (`dotnet build -r <rid>`, not
self-contained) and each build becomes its own package:

| Runtime | Package | `platform` | `architectures` |
|---|---|---|---|
| `win-x64` | `<id>-<version>-windows.zip` | `windows` | `[ "x64" ]` |
| `win-arm64` | `<id>-<version>-windows-arm64.zip` | `windows-arm64` | — |

`linux-*` and `osx-*` work the same way. The `plugin.json` packed into each zip
names its architecture. The x64 build keeps the plain platform name on purpose:
LoupixDeck versions that predate architectures only know `windows`, `linux`,
`macos` and `any`, ignore every other package and the `architectures` field,
and so keep installing the x64 build as before.

A plugin installed for the wrong architecture — typically after moving an x64
install to the ARM64 build — stays in the plugin list as disabled, with the
reason, and the store offers the matching build of the same version as an update.

Both are read straight from the store entry, so the check costs no request.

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
blocking, with no error dialogs. That check is the same single download of
`plugin-store.json` followed by a local version comparison; no plugin repository
is queried, so it cannot run into GitHub's request limit. Results go to the log;
available updates show as a hint under the device switcher.

When the file cannot be downloaded, the store shows the copy saved on disk and
says so, with the date it was saved — installed plugins keep working, and only
installing or updating has to wait for the list to be reachable again.
