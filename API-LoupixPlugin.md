# LoupixPlugin

The abstract base class every plugin subclasses. The host expects **exactly one
concrete `LoupixPlugin` subclass per assembly** — additional subclasses are
ignored.

```csharp
public abstract class LoupixPlugin
{
    public abstract PluginMetadata Metadata { get; }
    public virtual  void Initialize(IPluginHost host) { }
    public virtual  void Shutdown() { }
    public abstract IEnumerable<IPluginCommand> GetCommands();
    public virtual  IEnumerable<DialPresetDescriptor> GetDialPresets() => [];
    public virtual  IEnumerable<CommandMigration> GetCommandMigrations() => [];
    public virtual  IEnumerable<ISideStripProvider> GetSideStripProviders() => [];
    public virtual  IEnumerable<IScreensaverProvider> GetScreensaverProviders() => [];
}
```

## Members

### `Metadata` (abstract)

Identity and versioning. See [PluginMetadata](#pluginmetadata) below. Must be
populated; the host reads it before instantiating any commands.

### `Initialize(IPluginHost host)`

Called once after the plugin is instantiated, **before** `GetCommands()`. Store
the `host` reference — it is the only sanctioned way back into the core. Wire
up background work, open connections, subscribe to external events here.

Exceptions thrown from `Initialize` are caught by the host and logged; the
plugin is then treated as failed and its commands are not registered. Use
`host.Logger.Error(...)` to add context before re-throwing.

### `GetCommands()` (abstract)

Returns all commands the plugin contributes. Called once per load. Yielding
zero commands is legal (e.g. a plugin that only contributes settings or a
folder view).

### `GetDialPresets()`

*Since 1.23.0.* Returns the [dial presets](Advanced-Dial-Presets) this plugin
contributes — ready-made rotary configurations listed next to the host's own,
which the user applies in one step. Default returns none.

Called every time a preset surface is built, not once per load, so the list may
follow live state — one preset per device, per scene, per sensor. It is
synchronous and untimed: return promptly and cache anything expensive yourself.

The host validates each descriptor and drops the ones it cannot offer, so an
invalid preset never keeps the plugin from loading. Contributed presets are
read-only for the user.

### `GetCommandMigrations()`

*Since 1.25.0.* Returns the [command migrations](Advanced-Command-Migrations)
this plugin wants applied to dials its users already configured — the rewrite
rules that move an old per-gesture binding onto the command that replaced it.
Default returns none.

Read once per device after the command registry is built. The host applies a rule
only to a dial that carries exactly the old binding, records each rule so it never
runs twice, and backs the config up before writing. Keep the old commands
registered: a migration moves dials, it does not retire an API.

### `GetSideStripProviders()`

Returns the [side-strip providers](Advanced-Side-Strips) this plugin contributes
— renderers a user can bind to a Razer side display strip in plugin-override
mode. Collected after `Initialize`, alongside `GetCommands`. Default returns
none; override only if your plugin draws side strips.

### `GetScreensaverProviders()`

*Since 1.20.0.* Returns the [screensaver providers](Advanced-Screensaver) this
plugin contributes — idle-triggered full-display animations a user can select in
`Settings → Screensaver`. Collected after `Initialize`, alongside `GetCommands`.
Default returns none.

### `GetCommandGroups()`

*Since 1.16.0.* Returns card metadata for the command categories this plugin
contributes, so the command picker shows a proper icon, description and section
instead of the generic fallback. Default returns none; entirely cosmetic — a
group without a descriptor still works.

```csharp
public override IReadOnlyList<CommandGroupDescriptor> GetCommandGroups() =>
[
    new CommandGroupDescriptor
    {
        Group       = "ImageStream",              // matches CommandDescriptor.Group
        Description = "Stream live content to the display",
        Icon        = "\U000F0567",               // Material Design Icons code point
        Section     = CommandGroupSection.Plugins // default
    }
];
```

`Section` files the category under `Core`, `Macros` or `Plugins`; plugins
normally leave it at `Plugins`.

### `Shutdown()`

Called on plugin unload or application exit. Release resources, cancel timers,
close sockets. Default implementation does nothing.

> Release any [full-display session](Advanced-Full-Display-Renderer) and
> exclusive mode you still hold here. The host force-releases a leftover
> full-display session afterwards, but doing it yourself means `OnStop` runs
> while your code is fully alive.

## Lifecycle ordering

```
ctor → Initialize(host) → GetCommands() → … → Shutdown()
```

The host never calls `Initialize` twice. `Shutdown` runs at most once and may
not run at all if the process is killed.

---

## PluginMetadata

```csharp
public sealed class PluginMetadata
{
    public required string  Id          { get; init; }
    public required string  Name        { get; init; }
    public required Version Version     { get; init; }
    public required Version SdkVersion  { get; init; }
    public string  Author      { get; init; } = string.Empty;
    public string  Description { get; init; } = string.Empty;
    public byte[]? Icon        { get; init; }
}
```

| Member | Notes |
|---|---|
| `Id` | Stable, filesystem-safe identifier (e.g. `obs`). Scopes the plugin's settings directory `plugins/<id>/settings.json`. Do **not** change after the plugin has shipped. |
| `Name` | Human-readable name; also used to alphabetize plugin groups in the command-selection menu. |
| `Version` | The plugin's own version. Bump when you ship. |
| `SdkVersion` | Always assign `SdkInfo.Version`. The host loads the plugin only when the `Major` component matches its own SDK. |
| `Author` | Display only. |
| `Description` | Shown in the plugin manager. |
| `Icon` | Optional raw PNG/SVG bytes. `null` means "no icon"; the host falls back to a generic placeholder. |

## Minimal subclass

```csharp
public sealed class MyPlugin : LoupixPlugin
{
    public override PluginMetadata Metadata { get; } = new()
    {
        Id         = "myplugin",
        Name       = "My Plugin",
        Version    = new Version(1, 0, 0),
        SdkVersion = SdkInfo.Version
    };

    public override IEnumerable<IPluginCommand> GetCommands() => [];
}
```
