# Getting Started

This walkthrough builds a minimal LoupixDeck plugin that contributes a single
command — clicking the assigned button writes a line to the host log.

There are two ways to start:

- **[With the plugin tool](#with-the-plugin-tool-recommended)**: one command creates a
  build-ready project against the latest SDK. Recommended.
- **[Manual setup](#manual-setup)**: steps 1 to 6 create the same project by hand.
  You only need them without the tool, or to understand what it generates.

## With the plugin tool (recommended)

Prerequisites: the [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0)
and LoupixDeck installed locally.

1. Install the [plugin tool](Plugin-Tool) once:

   ```bash
   dotnet tool install -g LoupixDeck.PluginTool
   ```

   If `loupix` is not found afterwards, add `~/.dotnet/tools` to `PATH`
   (fish: `fish_add_path ~/.dotnet/tools`).

2. Create the plugin:

   ```bash
   loupix new Hello
   cd LoupixDeck.Plugin.Hello
   ```

   This creates the project, the plugin class `HelloPlugin`, `plugin.json` and a
   release workflow, all named after `Hello` and referencing the latest
   `LoupixDeck.PluginSdk` on nuget.org.

3. Add your commands in `HelloPlugin.cs`. The `SayHelloCommand` example in
   [3. Write the plugin](#3-write-the-plugin) shows a complete command.

4. Build, install and try it:

   ```bash
   dotnet build
   loupix install
   ```

   Restart LoupixDeck. The plugin's commands appear in the command-selection
   menu of any button.

Continue with [Next steps](#next-steps).

## Manual setup

> Only needed when you do **not** use the plugin tool. `loupix new` and
> `loupix install` do all of the following for you.

### Prerequisites

- [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0)
- An IDE that supports .NET 10 (Rider, Visual Studio 2026, or VS Code with
  the C# Dev Kit)
- LoupixDeck installed locally so you can drop the built plugin into its plugin
  folder and watch it load

### 1. Create the project

```powershell
dotnet new classlib -n MyPlugin -f net10.0
cd MyPlugin
```

The package multi-targets `net9.0` and `net10.0`, so a plugin on either
framework restores and loads. The host itself runs on `net10.0`; pick that for
new plugins and keep existing `net9.0` ones as they are. *(Multi-targeting since
1.21.0 — 1.20.0 was `net10.0`-only and failed to restore for `net9.0` plugins.)*

### 2. Reference the SDK

The SDK is published on [nuget.org](https://www.nuget.org/packages/LoupixDeck.PluginSdk).
Reference the latest version:

```powershell
dotnet add package LoupixDeck.PluginSdk
```

Then adjust the `.csproj` so the host can load the plugin:

```xml
<PropertyGroup>
  <!-- Produces a .deps.json and copies dependencies next to the plugin DLL. -->
  <EnableDynamicLoading>true</EnableDynamicLoading>
  <!-- Output goes to bin/Release/ instead of bin/Release/net10.0/. -->
  <AppendTargetFrameworkToOutputPath>false</AppendTargetFrameworkToOutputPath>
</PropertyGroup>

<ItemGroup>
  <PackageReference Include="LoupixDeck.PluginSdk" Version="1.38.0">
    <ExcludeAssets>runtime</ExcludeAssets>
  </PackageReference>
</ItemGroup>
```

> **Important:** Do **not** ship the SDK DLL with your plugin. The host
> provides the SDK assembly, and bundling it causes load conflicts.
> `<ExcludeAssets>runtime</ExcludeAssets>` keeps `LoupixDeck.PluginSdk.dll`
> out of the build output while you still compile against it.

If a plugin sits inside another repository that uses central package management
(`Directory.Packages.props`), restore fails with NU1008 on the versioned
`PackageReference`. Add a `Directory.Build.props` next to the `.csproj` that
stops the parent files, as [`loupix new`](Plugin-Tool#loupix-new) does:

```xml
<Project>
  <PropertyGroup>
    <ImportDirectoryBuildTargets>false</ImportDirectoryBuildTargets>
    <ImportDirectoryPackagesProps>false</ImportDirectoryPackagesProps>
  </PropertyGroup>
</Project>
```

### 3. Write the plugin

Replace the generated `Class1.cs` with `MyPlugin.cs`:

```csharp
using LoupixDeck.PluginSdk;

namespace MyPlugin;

public sealed class HelloPlugin : LoupixPlugin
{
    private IPluginHost _host = null!;

    public override PluginMetadata Metadata { get; } = new()
    {
        Id = "hello",
        Name = "Hello Plugin",
        Version = new Version(1, 0, 0),
        SdkVersion = SdkInfo.Version,
        Author = "you",
        Description = "Minimal example plugin."
    };

    public override void Initialize(IPluginHost host)
    {
        _host = host;
        _host.Logger.Info("Hello plugin loaded.");
    }

    public override IEnumerable<IPluginCommand> GetCommands()
    {
        yield return new SayHelloCommand(() => _host);
    }
}

internal sealed class SayHelloCommand(Func<IPluginHost> hostAccessor) : IPluginCommand
{
    public CommandDescriptor Descriptor { get; } = new()
    {
        CommandName = "Hello.SayHello",
        DisplayName = "Say hello",
        Group = "Hello"
    };

    public ButtonTargets SupportedTargets => ButtonTargets.All;

    public Task Execute(CommandContext ctx)
    {
        hostAccessor().Logger.Info($"Hello from {ctx.Target}!");
        return Task.CompletedTask;
    }
}
```

A few rules baked into this sample:

- Exactly **one** concrete `LoupixPlugin` subclass per assembly. The host picks
  it by reflection and ignores everything else.
- `Metadata.SdkVersion` is always `SdkInfo.Version`. The host refuses to load a
  plugin whose `SdkVersion.Major` doesn't match its own.
- `CommandDescriptor.CommandName` is the **stable identifier** persisted into
  user button configurations. Treat it as a public API — renaming it later
  breaks every config that referenced it.

### 4. Add the plugin manifest

Next to the `.csproj`, create a `plugin.json`. The host reads this file **before**
loading the assembly to determine the plugin's identity, SDK compatibility and
which DLL to load:

```json
{
  "id": "hello",
  "name": "Hello Plugin",
  "version": "1.0.0",
  "sdkVersion": "1.38",
  "entryAssembly": "MyPlugin.dll",
  "platform": "All"
}
```

| Field | Purpose |
|---|---|
| `id` | Stable plugin identifier. Must match the folder name under the host's plugin root and the `Metadata.Id` in your `LoupixPlugin` subclass. |
| `name` | Display name shown in the host UI. |
| `version` | Your plugin's version. Keep in sync with `PluginMetadata.Version`. |
| `sdkVersion` | SDK contract version you compiled against. The host enforces a **major-version match** (a host on SDK 2.x refuses a plugin built against 1.x). |
| `entryAssembly` | File name of the DLL containing your `LoupixPlugin` subclass. |
| `platform` | Target OS: `Windows`, `Linux`, `macOS`, or `All` for cross-platform plugins. Plugins for an OS the current host is not running on are skipped silently. |
| `architectures` | Optional. `x64` and/or `arm64` — the CPU architectures the plugin runs on, for plugins with architecture-specific native code. Missing means every architecture. On another architecture the plugin is listed as disabled with the reason. See [Architectures](Plugin-Store#architectures). |

Make sure the manifest is copied to the build output by adding the following to
your `.csproj`:

```xml
<ItemGroup>
  <None Update="plugin.json">
    <CopyToOutputDirectory>PreserveNewest</CopyToOutputDirectory>
  </None>
</ItemGroup>
```

### 5. Build

```powershell
dotnet build -c Release
```

The output lands in `bin/Release/` and contains `MyPlugin.dll`, its
`.deps.json` and `plugin.json`, but not `LoupixDeck.PluginSdk.dll`.

### 6. Install into LoupixDeck

Create a folder named after `Metadata.Id` in the user plugins folder and copy
the build output into it. The user plugins folder is
`~/.config/LoupixDeck/plugins/` on Linux and macOS, and
`%USERPROFILE%\.config\LoupixDeck\plugins\` on Windows. See
[Debugging](Debugging#where-the-host-looks-for-plugins) for all locations.

```
~/.config/LoupixDeck/plugins/hello/
├── MyPlugin.dll
├── MyPlugin.deps.json
└── plugin.json
```

Restart LoupixDeck if it is running. Open the command-selection menu on any button — the
**Hello → Say hello** entry should appear. Assign it, press the button, and the
host log shows the line.

## Next steps

- For text that updates on a button (clock, sensor value, scene name) → see
  [`IDisplayCommand`](API-Commands#idisplaycommand).
- For a dynamic image/gauge on a button, or drawing a Razer side strip → see
  [Rendering](API-Rendering) and [Side Strips](Advanced-Side-Strips).
- For settings UI (API keys, endpoints) → see
  [Settings Page](Advanced-Settings-Page).
- For dynamic menus listing remote state (OBS scenes, sensors) → see
  [Dynamic Menus](Advanced-Menus).
- To attach a debugger and iterate quickly → see [Debugging](Debugging).
