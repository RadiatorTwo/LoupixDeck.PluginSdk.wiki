# Plugin Tool

`loupix` is a .NET tool for plugin development. It creates a new plugin
project, packs a plugin in the [Plugin Store](Plugin-Store) format and installs
it into a local LoupixDeck for testing. It is released together with the SDK
and carries the same version number.

`loupix` is a single native executable (NativeAOT) with no DLLs and no .NET
runtime dependency, published for `win-x64`, `linux-x64`, `osx-x64` and
`osx-arm64`. `dotnet tool install` picks the package for the current machine;
it needs the **.NET 10 SDK** or later.

```bash
dotnet tool install -g LoupixDeck.PluginTool
dotnet tool update -g LoupixDeck.PluginTool   # later, to pick up a new release
```

The tool lands in `~/.dotnet/tools` (`%USERPROFILE%\.dotnet\tools` on
Windows); add that folder to `PATH` if `loupix` is not found.

## `loupix new`

```bash
loupix new SpotifyPremium [--platform All|Windows|Linux|macOS] [--author <name>] [-o <dir>] [--git]
```

Creates `LoupixDeck.Plugin.SpotifyPremium/` from the one PascalCase name:

| Derived | Value |
| --- | --- |
| Project, assembly, namespace | `LoupixDeck.Plugin.SpotifyPremium` |
| Plugin class | `SpotifyPremiumPlugin` |
| `id` (`plugin.json`, `Metadata.Id`, plugin folder) | `spotifypremium` |
| `Group` / display name | `SpotifyPremium` |

The project references the **latest stable `LoupixDeck.PluginSdk` on
nuget.org**, and `plugin.json#sdkVersion` names that version. When nuget.org
cannot be reached, the tool uses the SDK version it was released with.
`--sdk-version x.y.z` pins a version instead.

Generated files: `.csproj` and `.slnx`, the plugin class, `plugin.json`,
`.gitignore`, `README.md`, `CLAUDE.md`, `.github/workflows/release.yml` and a
`Directory.Build.props`. The last one keeps build settings of parent folders
(`Directory.Build.props`/`.targets`, central package management in
`Directory.Packages.props`) out of the plugin, so it builds the same wherever it
is created.
The workflow calls the [release workflow](Plugin-Store#release-workflow), so
the plugin can be released to the store as it is.

An existing folder is never overwritten. `--local-feed <sdk>/nupkg` adds a
`nuget.config` for a locally built SDK. Delete that file before a store
release, so CI restores the SDK from nuget.org.

## `loupix pack`

```bash
loupix pack [--project <dir>] [-o <dir>]
```

Validates `plugin.json` with the rules the loader and the store apply (`id` and
`entryAssembly` present, `id` a valid folder name, `version` as
`major.minor.patch`, a known `platform`, `architectures` listing only `x64` and
`arm64`). It then builds in Release and writes
the three release files to `dist/`:

| File | Content |
| --- | --- |
| `<id>-<version>-<platform>.zip` | `plugin.json` and the build output at the zip root, without `.pdb`, `*.runtimeconfig.json` and the SDK DLL |
| `plugin.json` | the manifest |
| `SHA256SUMS` | `sha256sum` output for both files |

These are the same files `plugin-release.yml` attaches to a release, so a
package can be checked locally before tagging. Without a `--project` folder, the
current folder is used.

## `loupix install`

```bash
loupix install [--project <dir>] [--debug]
```

Packs the plugin and installs it into the user plugins folder,
`~/.config/LoupixDeck/plugins/<id>/` (`--debug`:
`~/.config/LoupixDeck/debug/plugins/<id>/`, the folder a Debug build of the
host reads). `settings.json` and `store.json` already in that folder are kept,
as with an in-app update. Restart LoupixDeck afterwards; on Windows, close it
first so the old DLL is not locked.
