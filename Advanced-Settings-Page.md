# Settings Page

`IPluginSettingsPage` lets a plugin declare its user-editable settings
*declaratively* — the host renders the editor, persists the values into the
plugin's `IPluginSettings`, and tells the plugin when something changed. No
UI code in the plugin.

Implement the interface on the same class as your `LoupixPlugin` subclass.

## IPluginSettingsPage

```csharp
public interface IPluginSettingsPage
{
    IReadOnlyList<PluginSettingDescriptor> SettingsSchema  { get; }
    IReadOnlyList<PluginSettingAction>     SettingsActions { get; }
    void OnSettingsSaved();
}
```

| Member | Notes |
|---|---|
| `SettingsSchema` | Editable settings in display order. |
| `SettingsActions` | Optional buttons (e.g. "Test connection"). |
| `OnSettingsSaved()` | Called after the user's edits have been written to `IPluginSettings` and persisted to disk. Reconnect, restart polling, re-validate here — values you cached in fields during `Initialize` are now stale. |

## PluginSettingDescriptor

```csharp
public sealed class PluginSettingDescriptor
{
    public required string             Key          { get; init; }
    public required string             Label        { get; init; }
    public PluginSettingKind           Kind         { get; init; } = PluginSettingKind.Text;
    public string                      Description  { get; init; } = string.Empty;
    public object?                     DefaultValue { get; init; }
    public PluginSettingStatus         Status       { get; init; } = PluginSettingStatus.None; // 1.39
}
```

One editable field.

- `Key` — storage key in `IPluginSettings`. Read the value back with
  `host.Settings.Get<T>(key)` using the type implied by `Kind` (see below).
- `Label` — field label rendered next to the editor.
- `Kind` — editor kind / stored type. See [PluginSettingKind](#pluginsettingkind).
- `Description` — optional helper text under the field.
- `DefaultValue` — value used when the key is absent; optional since 1.21.0,
  where omitting it is the same as `null`. Match the CLR type the kind stores.
- `Status` — only for `Heading`: a marker in the card's title line. See
  [Cards for things the plugin manages](#cards-for-things-the-plugin-manages).

## PluginSettingKind

```csharp
public enum PluginSettingKind
{
    Text,      // string
    Password,  // string (masked editor)
    Number,    // JSON integer — read with Get<long>
    Toggle,    // bool
    Heading,   // display-only section header, no stored value
    Color      // string "#RRGGBB" (since 1.37)
}
```

| Kind | Editor | Stored as | Read with |
|---|---|---|---|
| `Text` | Single-line text box | `string` | `Get<string>(key)` |
| `Password` | Masked text box | `string` | `Get<string>(key)` |
| `Number` | Numeric editor (integer) | JSON integer | `Get<long>(key)` |
| `Toggle` | On/off switch | `bool` | `Get<bool>(key)` |
| `Heading` | Bold section label (display only) | – | – |
| `Color` | Color picker | `string` `#RRGGBB`, empty when unset | `Get<string>(key)` |

`Heading` is useful when you build a dynamic schema and want to group fields
visually. The descriptor's `Label` is rendered as the heading, the optional
`Description` as a subtitle. `Key` is ignored for storage but must be unique
within the schema; `DefaultValue` is ignored.

`Color` stores an opaque color as `#RRGGBB`; use `string.Empty` as `DefaultValue`
for "no color set" and apply your own fallback. *Since SDK 1.37.0.* A host older
than 1.37 does not know the kind and shows a plain text box, where the user types
the value by hand — so parse leniently (with or without `#`, any case) and treat
anything unparseable as unset. A plugin that must still build against an older
SDK can declare the kind as `(PluginSettingKind)5`.

## PluginSettingAction

```csharp
public sealed class PluginSettingAction
{
    public required string                Label          { get; init; }
    public required Func<Task<string>>    Invoke         { get; init; }
    public string?                        Section        { get; init; } // 1.39
    public PluginFilePick?                PickFile       { get; init; } // 1.39
    public Func<string, Task<string>>?    InvokeWithFile { get; init; } // 1.39
    public string?                        Confirm        { get; init; } // 1.39
}
```

A button shown on the settings form. `Invoke` runs the action and returns a
short status message the host displays inline (e.g. `"Connected"`,
`"Failed: timeout"`). Keep the string short — the host has limited space.

| Member | Notes |
|---|---|
| `Section` | `Key` of a `Heading` in `SettingsSchema`. The button shows in that heading's card. Null, or a key that names no heading: the button shows at the top of the page. *(1.39.0)* |
| `PickFile` | The host first shows an open-file dialog and calls `InvokeWithFile` with the chosen path; cancelling calls nothing. See [Picking a file](#picking-a-file). *(1.39.0)* |
| `InvokeWithFile` | Runs the action with the picked file. Used only with `PickFile`. *(1.39.0)* |
| `Confirm` | A yes/no question the host asks before it runs the action, e.g. `"Remove VLC and its settings?"`. Use it for actions that cannot be undone. *(1.39.0)* |

The host writes pending field edits to disk before a button runs and rebuilds
the page from `SettingsSchema` and `SettingsActions` after it, so a button can
change both (a "Connect" that becomes "Disconnect"). A plugin whose buttons all
have no `Section` gets them in one card titled "Connection", as before 1.39.

An older host ignores the 1.39 members: it shows every button in that one card,
calls `Invoke` instead of showing a file dialog, and does not ask first.

## Cards for things the plugin manages

A plugin that manages several things — devices, accounts, installed packages —
declares a `Heading` per thing and gives each its buttons with `Section`. A
heading opens a card even when no fields follow it. `Status` puts a marker
before the card's title:

| `PluginSettingStatus` | Marker |
|---|---|
| `None` | none (default) |
| `Ok` | green |
| `Warning` | yellow — works, but needs attention |
| `Error` | red — does not work |

```csharp
public IReadOnlyList<PluginSettingDescriptor> SettingsSchema =>
    _devices.Select(d => new PluginSettingDescriptor
    {
        Key = "Device." + d.Id, Label = d.Name, Kind = PluginSettingKind.Heading,
        Description = d.Connected ? "Connected" : "Not reachable",
        Status = d.Connected ? PluginSettingStatus.Ok : PluginSettingStatus.Error,
    }).ToList();

public IReadOnlyList<PluginSettingAction> SettingsActions =>
    _devices.SelectMany(d => new[]
    {
        new PluginSettingAction { Label = "Reconnect", Section = "Device." + d.Id, Invoke = () => ReconnectAsync(d) },
        new PluginSettingAction { Label = "Forget", Section = "Device." + d.Id, Invoke = () => ForgetAsync(d),
                                  Confirm = $"Forget {d.Name}?" },
    }).ToList();
```

The card already names the thing, so keep button labels short ("Reconnect",
not "Reconnect Living Room"). A message from a button whose card is gone after
the rebuild — "Forget" removed it — shows at the top of the page.

## Picking a file

```csharp
public sealed class PluginFilePick
{
    public required string        Title      { get; init; }
    public string                 FilterName { get; init; } = string.Empty;
    public IReadOnlyList<string>  Extensions { get; init; } = []; // without the dot; empty: any file
}
```

```csharp
new PluginSettingAction
{
    Label = "Import…",
    PickFile = new PluginFilePick { Title = "Import a profile", FilterName = "Profile", Extensions = ["json"] },
    InvokeWithFile = path => ImportAsync(path),
    Invoke = () => ImportAsync(_host.Settings.Get<string>("importPath") ?? ""), // hosts before 1.39
}
```

`Invoke` stays required: an older host calls it instead of showing the dialog.
To support such hosts, keep a text setting for the path and read it there; to
show that setting only where it is needed, compare
[`SdkInfo.Version`](API-Reference#sdkinfo) — at run time it is the host's
version — with `new Version(1, 39)`.

## Keeping the page current

The page is rebuilt after every button. When what it shows changes on its own
— a device dropped, an account logged out — call
[`IPluginHost.RequestSettingsRefresh()`](API-Host-Services#ipluginhost). The
host rebuilds the page only if it is open, has no unsaved edits and no button
still running; bursts are merged. On a host before 1.39 the call throws
`MissingMethodException`:

```csharp
try { _host.RequestSettingsRefresh(); }
catch (MissingMethodException) { } // host before SDK 1.39
```

## Example: API token + endpoint + "Test connection"

```csharp
public sealed class MyPlugin : LoupixPlugin, IPluginSettingsPage
{
    private IPluginHost _host = null!;
    private MyClient?   _client;

    public override PluginMetadata Metadata { get; } = new()
    {
        Id = "myservice", Name = "My Service",
        Version = new Version(1, 0, 0), SdkVersion = SdkInfo.Version
    };

    public override void Initialize(IPluginHost host)
    {
        _host = host;
        RebuildClient();
    }

    public override IEnumerable<IPluginCommand> GetCommands() => [];

    // ---- IPluginSettingsPage ----

    public IReadOnlyList<PluginSettingDescriptor> SettingsSchema { get; } =
    [
        new PluginSettingDescriptor
        {
            Key = "endpoint", Label = "Endpoint URL",
            Kind = PluginSettingKind.Text,
            DefaultValue = "https://api.example.com"
        },
        new PluginSettingDescriptor
        {
            Key = "token", Label = "API token",
            Kind = PluginSettingKind.Password,
            DefaultValue = string.Empty,
            Description = "Generated in Account → Tokens."
        },
        new PluginSettingDescriptor
        {
            Key = "pollSec", Label = "Poll interval (s)",
            Kind = PluginSettingKind.Number,
            DefaultValue = 5L
        },
        new PluginSettingDescriptor
        {
            Key = "verbose", Label = "Verbose logging",
            Kind = PluginSettingKind.Toggle,
            DefaultValue = false
        }
    ];

    public IReadOnlyList<PluginSettingAction> SettingsActions => [
        new PluginSettingAction
        {
            Label  = "Test connection",
            Invoke = async () =>
            {
                try { return await _client!.PingAsync() ? "Connected" : "No response"; }
                catch (Exception ex) { return $"Failed: {ex.Message}"; }
            }
        }
    ];

    public void OnSettingsSaved() => RebuildClient();

    private void RebuildClient()
    {
        var endpoint = _host.Settings.Get<string>("endpoint")!;
        var token    = _host.Settings.Get<string>("token") ?? string.Empty;
        _client?.Dispose();
        _client = new MyClient(endpoint, token);
    }
}
```
