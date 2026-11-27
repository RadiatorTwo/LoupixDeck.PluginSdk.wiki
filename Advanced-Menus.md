# Dynamic Menus

Sometimes the list of useful commands isn't known at compile time — OBS scenes,
CoolerControl profiles, currently visible monitors, etc. `IMenuContributor`
lets a plugin contribute submenu entries that are built at the moment the user
opens the command-selection menu.

## IMenuContributor

```csharp
public interface IMenuContributor
{
    Task<IReadOnlyList<MenuNode>> GetMenuNodes(ButtonTargets target);
}
```

Implemented on the same class as your `LoupixPlugin` subclass (or any class
the plugin returns — the host detects the capability via `is IMenuContributor`).
The host calls it when building the menu for a specific button type.

**Implementations must be resilient.** The host applies a **5-second timeout**
per contributor and treats timeouts or thrown exceptions as an empty
contribution, so a slow or offline integration cannot block the UI. Catch your
own exceptions and log them, and budget any external calls (HTTP, IPC) to
finish well inside the 5 s window.

## MenuNode

```csharp
public sealed class MenuNode
{
    public required string Name { get; init; }
    public string? CommandName { get; init; }
    public IReadOnlyDictionary<string, string> Parameters { get; init; }
        = new Dictionary<string, string>();
    public IReadOnlyList<MenuNode> Children { get; init; } = [];

    public IReadOnlyDictionary<RotaryAction, MenuCommandRef>? RotaryGroup { get; init; }
}
```

A node is one of:

- A **leaf** — has `CommandName` set (and optional `Parameters`). Selecting it
  builds the command string `CommandName(p1,p2,…)` and assigns it to the
  button.
- A **folder** — has `Children`, no `CommandName`. Selecting it opens a nested
  submenu.
- A **rotary command group** — has `RotaryGroup`, no `CommandName` and no
  `Children`. See below.

`Parameters` are baked into the persisted command string in the order the
descriptor's `CommandParameter` list declares them. Each key is matched to a
parameter **by name**, case-insensitively. Per parameter the host takes:

1. the `Parameters` value whose key matches the parameter name,
2. otherwise the parameter's declared default,
3. otherwise a type default (an empty string for `string`).

Keys that match no parameter are ignored (and logged). For compatibility, a
dictionary whose keys match **no** parameter at all is read the legacy way: its
first value fills the first parameter.

```csharp
new MenuNode
{
    Name = "Office light on",
    CommandName = "HomeAssistant.CallService",
    Parameters = new Dictionary<string, string>
    {
        ["EntityId"] = "light.office",
        ["Service"]  = "turn_on"
    }
}
```

> **Older hosts** apply only the first value and fill every other parameter
> from its default. Name matching needs a LoupixDeck release that includes it
> (see [Changelog](Changelog)).

A host that ships SDK 1.38 stores the values of a menu node, a dial preset or a
command migration as they are. Each value reaches `Execute` exactly, including
`,`, `(`, `)`, `&&`, leading or trailing spaces and line breaks; no encoding is
needed.

> **Older hosts** build a command string without quoting or escaping. There a
> value containing `,`, `(`, `)` or `&&` splits the value, ends the parameter
> list or breaks the command chain, and edge spaces are trimmed. To support
> those hosts, keep encoding structured data (e.g. JSON) on the plugin side —
> Base64 or a lookup key — and decode it in `Execute`.

An empty value keeps its position, so `Execute` sees `["", "turn_on"]` for
`(,turn_on)`. Trailing empty values are dropped: guard `parameters.Length`
before indexing. Older hosts drop every empty value, which shifts the ones
after it, and write the literal text `string` for an unset string parameter.

## RotaryGroup: assigning a whole encoder at once

*Since 1.13.0.* Commands that belong together on an encoder — turn left, turn
right, press — are tedious to assign one slot at a time. A group node fills all
three in a single selection:

```csharp
new MenuNode
{
    Name = "Volume Control",
    RotaryGroup = new Dictionary<RotaryAction, MenuCommandRef>
    {
        [RotaryAction.CounterClockwise] = new() { CommandName = "Audio.VolumeDown" },
        [RotaryAction.Clockwise]        = new() { CommandName = "Audio.VolumeUp"   },
        [RotaryAction.Press]            = new() { CommandName = "Audio.ToggleMute" },
    }
}
```

| Type | Notes |
|---|---|
| `RotaryAction` | `CounterClockwise` → the encoder's left slot, `Clockwise` → right, `Press` → press. |
| `MenuCommandRef` | `CommandName` + `Parameters` — the same shape as a leaf; the host bakes it into the same command string it would build for that leaf. |

- Actions you **omit leave their slot untouched** — a two-entry group only
  rewrites two slots.
- Emit group nodes **only for the `ButtonTargets.RotaryEncoder` target**. The
  individual commands stay available for separate assignment, so nothing is lost
  for users who want a different layout.

A group node lives in *your* branch of the command tree and is rebuilt on every
menu request, so it can list live state. For a fixed, named configuration that
belongs in the host's own preset lists instead, see
[dial presets](Advanced-Dial-Presets) — the two are complementary, not
alternatives.

## Pattern: hide the command from the flat list

Dynamic submenu commands almost always set `HiddenFromMenu = true` on their
descriptor so they don't appear twice (once as a generic leaf, once per
dynamic node).

```csharp
public CommandDescriptor Descriptor { get; } = new()
{
    CommandName = "Obs.SwitchScene",
    DisplayName = "Switch scene",
    Group       = "OBS",
    HiddenFromMenu = true,                         // hidden from the flat list
    ParameterTemplate = "({SceneName})",
    Parameters = [ new CommandParameter("SceneName", typeof(string)) ]
};
```

## Example: one entry per OBS scene

```csharp
public sealed class ObsPlugin : LoupixPlugin, IMenuContributor
{
    private IPluginHost _host = null!;

    public override PluginMetadata Metadata { get; } = new()
    {
        Id = "obs", Name = "OBS Studio",
        Version = new Version(1, 0, 0), SdkVersion = SdkInfo.Version
    };

    public override void Initialize(IPluginHost host) => _host = host;

    public override IEnumerable<IPluginCommand> GetCommands()
        => [ new SwitchSceneCommand(() => _host) ];

    public async Task<IReadOnlyList<MenuNode>> GetMenuNodes(ButtonTargets target)
    {
        try
        {
            var scenes = await ObsClient.GetScenesAsync();
            return [
                new MenuNode
                {
                    Name = "OBS scenes",
                    Children = scenes.Select(s => new MenuNode
                    {
                        Name = s,
                        CommandName = "Obs.SwitchScene",
                        Parameters = new Dictionary<string, string> { ["SceneName"] = s }
                    }).ToList()
                }
            ];
        }
        catch (Exception ex)
        {
            _host.Logger.Warn($"Could not list OBS scenes: {ex.Message}");
            return [];
        }
    }
}
```

The user opens the menu on a touch button → sees **OBS scenes ▸** → expands it
→ picks "Main" → the host persists `Obs.SwitchScene(Main)` to that button.

## Refreshing the menu

The host does not poll `GetMenuNodes`. The command list in "Apps and Commands"
is built once and rebuilt when the command set or the configuration changes —
not when the application behind your menu changes. When what your menu lists
changes (the application connected, a scene was added or renamed), ask for a
rebuild with [`IPluginHost.RequestMenuRefresh`](API-Host-Services#ipluginhost):

```csharp
_client.Connected     += () => RequestMenuRefresh();
_client.ScenesChanged += () => RequestMenuRefresh();

private void RequestMenuRefresh()
{
    try
    {
        _host.RequestMenuRefresh();
    }
    catch (MissingMethodException)
    {
        // Host older than SDK 1.36: the menu refreshes on a manual reload only.
    }
}
```

- Call it freely: the host merges calls in quick succession into one rebuild,
  so a burst of change events costs one `GetMenuNodes` round.
- The user's selection survives the rebuild — the selected group, the open
  submenus and the selected entry, as long as it still exists.
- Only a device that has the plugin enabled rebuilds its list.

*Since SDK 1.36.0.*
