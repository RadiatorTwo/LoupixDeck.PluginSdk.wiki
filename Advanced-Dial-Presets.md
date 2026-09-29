# Dial presets

*Since 1.23.0.*

A **dial preset** is a ready-made rotary configuration: one command per encoder
action, offered to the user as a single entry they apply in one step. The host
ships a handful of its own (touch pages, workspaces, display brightness, mouse
wheel), and users save their own off a dial they configured. A plugin can now
add to the same list.

`GetDialPresets()` exists so the plugin that owns the commands also owns the
presets built from them. Before it, a ready-to-use preset for a plugin's
commands had to be added to the host, which then had to know plugin-specific
command names and ship a release whenever a plugin changed one.

## Defining one

Override `GetDialPresets()` on your `LoupixPlugin`. The default returns none, so
an existing plugin needs no change.

**It is called every time a preset surface is built**, not once per load, so the
list may follow live state — one preset per device, per scene, per sensor. It is
synchronous and the host applies no timeout, unlike
[`GetMenuNodes`](Advanced-Menus): return promptly and keep anything expensive
behind a cache of your own.

```csharp
public override IEnumerable<DialPresetDescriptor> GetDialPresets()
{
    Dictionary<string, string> foreground = new(StringComparer.Ordinal)
    {
        ["appId"] = "@foreground",
    };

    yield return new DialPresetDescriptor
    {
        Id    = "foreground-app-volume",
        Name  = "Foreground app volume",
        Glyph = "\U000F057E",                       // mdi-volume-high
        Actions = new Dictionary<RotaryAction, MenuCommandRef>
        {
            [RotaryAction.CounterClockwise] = new()
            {
                CommandName = "Audio.AppVolumeDown",
                Parameters  = foreground,
            },
            [RotaryAction.Clockwise] = new()
            {
                CommandName = "Audio.AppVolumeUp",
                Parameters  = foreground,
            },
            [RotaryAction.Press] = new()
            {
                CommandName = "Audio.AppMuteToggle",
                Parameters  = foreground,
            },
        },
    };
}
```

| Member | Notes |
|---|---|
| `Id` | Identifies the preset **within your plugin**. The host derives the preset's stable identity from the plugin id and this value, so never change it and never reuse it for a different preset. |
| `Name` | What the user sees. Shown under your plugin's name, so it need not repeat it. |
| `Glyph` | Material Design Icons code point, as the literal character. Omit it and the host uses its generic preset glyph. |
| `Actions` | `RotaryAction` → `MenuCommandRef`. `CounterClockwise` is the encoder's left slot, `Clockwise` the right, `Press` the knob. |

`MenuCommandRef` is the same type a
[rotary command group](Advanced-Menus#rotarygroup-assigning-a-whole-encoder-at-once)
binds, so `Parameters` are baked into the command string exactly as they are for
a menu leaf: matched to the `CommandDescriptor.Parameters` by name, in the order
that list declares them (see [MenuNode](Advanced-Menus#menunode)).

**Leave an action out to leave that slot alone.** A two-entry preset rewrites
two slots and keeps whatever the third had, which is how a "page through" preset
avoids clobbering a press binding the user chose themselves.

Prefer parameter values that mean the same thing on every machine. A sentinel
like `@foreground` above, or no parameter at all, travels; a device id captured
on your machine does not — which is fine for a preset you *generate* from that
device, and wrong for a preset you hard-code.

## One preset per thing

Because the list is re-read, the natural shape for a plugin that owns devices is
one preset per device, generated:

```csharp
public override IEnumerable<DialPresetDescriptor> GetDialPresets()
{
    // "the speakers I am listening on" — a sentinel the command resolves at
    // execution time, so it survives the user switching their default output.
    yield return VolumePreset("master-volume", "Master volume", "@default");

    foreach (AudioEndpointInfo ep in _audio.GetEndpoints(AudioEndpointKind.Render))
        yield return VolumePreset($"output-{ep.Id}", _aliases.Resolve(ep), ep.Id);
}
```

Derive each `Id` from the thing's own stable id, never from its index or its
display name: the user renames a device, or it comes back in a different order,
and the preset must stay the same preset. A device that disappears simply stops
being yielded — nothing else is needed, and dials already configured from its
preset keep their commands.

Enumerating live state can fail. Catch it and yield what you have: the host
treats a throwing `GetDialPresets()` as no presets at all, which is a poor
trade for one unreachable device.

## Validation

The host checks every descriptor and silently drops the ones it cannot offer.
**An invalid preset never prevents the plugin from loading**, and a plugin that
throws from `GetDialPresets()` loses its presets, not its load. A preset is
dropped when:

- `Id` or `Name` is blank, or two of your descriptors share an `Id`;
- `Actions` names no command that resolves — an unknown command name, or one
  whose parameters cannot be built;
- one of the commands it names is **not registered** on that device, or does not
  list `ButtonTargets.RotaryEncoder` in its `SupportedTargets`.

The last rule is per device, because a plugin is loaded once for the whole
process but enabled per device: your presets appear only where your plugin is
switched on, and vanish again when it is switched off — no restart.

## Rotary groups and presets are not the same thing

Both bind three commands to one encoder, and both use `RotaryAction` and
`MenuCommandRef`. They differ in where they live, and neither replaces the
other — a plugin may offer both.

| | Rotary command group | Dial preset |
|---|---|---|
| Declared by | `MenuNode.RotaryGroup` in `GetMenuNodes` | `DialPresetDescriptor` in `GetDialPresets` |
| Appears in | your plugin's own branch of the command tree | the host's dial-preset surfaces, next to the built-in presets |
| Built | per menu request, so it can list live state (each running app, each OBS scene) | once per load, so it is a fixed, named configuration |
| Reached from | the command picker and the per-gesture submenus | the encoder's *Presets* submenu and the action panel's *Dial presets* tab, including drag and drop |

Use a group for "the volume of *this* app, out of the ones playing right now".
Use a preset for "the volume of whatever is in front" — one entry, always there.

## In the host UI

Contributed presets show up in both places the user picks a preset, grouped
under your plugin's name:

- **the encoder's context menu** → *Presets* → *&lt;your plugin&gt;*;
- **the action panel's *Dial presets* tab**, under a caption with your plugin's
  name. A row there can be dragged onto any dial.

They are **read-only**: the user can apply one, but cannot rename, edit or
delete it. Saving a dial they configured as a new preset of their own stays
available, which is the sanctioned way to start from yours and change it.

Applying a preset is a **one-shot copy** of its commands onto the dial. The dial
keeps no reference to the preset afterwards, so a dial configured from yours
keeps working unchanged when the preset changes, when the plugin is disabled, or
when it is removed — at which point the commands fall into the host's ordinary
missing-plugin-command handling.

## When you only need to know one thing

Give the preset a stable `Id`, bind commands that mean the same thing on every
machine, and let the host drop what it cannot run.
