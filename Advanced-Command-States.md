# Command-Declared Button States

*Since SDK 1.21.0.*

A *stateful button* holds several named states; the active one decides what the
button shows and what a press runs. Until now those states were entirely the
user's: they created them, named them, and a plugin could only guess which state
meant "recording" (see [driving a stateful button from
outside](API-Host-Services#driving-a-stateful-button-from-outside)).

A command can now bring its states along. Declare them on the descriptor and the
host does the rest:

- assigning the command to a button **creates exactly those states**, in order;
- the button switches to *external* mode — a press runs the command, it never
  advances the state on its own;
- the editor **locks state management** (add, duplicate, delete, reorder, rename,
  default, transition) while the command stays assigned. Layers inside a state
  remain fully editable, so the user still owns the look;
- your render call learns which state it is drawing through
  [`CommandContext.StateName`](API-Commands#commandcontext);
- `SetActiveButtonState` addresses states by the names you declared — no more
  synonym lists or positional fallbacks.

## Declaring the states

```csharp
internal sealed class ToggleRecordingCommand(IObsController obs) : IDisplayImageCommand
{
    public CommandDescriptor Descriptor { get; } = new()
    {
        CommandName = "Obs.ToggleRecording",
        DisplayName = "Toggle Recording",
        Group       = "OBS",
        States =
        [
            new ButtonStateDescriptor { Name = "Idle",      Description = "Not recording" },
            new ButtonStateDescriptor { Name = "Recording", Description = "Recording" },
        ],
    };

    public ButtonTargets SupportedTargets => ButtonTargets.All;

    public Task Execute(CommandContext ctx) => obs.ToggleRecording();
    // …rendering below
}
```

| Member | Purpose |
| --- | --- |
| `CommandDescriptor.States` | Ordered `IReadOnlyList<ButtonStateDescriptor>`; empty (the default) keeps the old behaviour — states stay the user's. |
| `ButtonStateDescriptor.Name` | The state's name. Persisted in the button config and the id `SetActiveButtonState` / `CommandContext.StateName` use — **never change it once shipped**. |
| `ButtonStateDescriptor.Description` | Optional one-line explanation shown in the editor. |
| `ButtonStateDescriptor.Layout` | Optional [`ButtonLayoutDescriptor`](API-Commands#buttonlayout) the state starts with on a touch button — [see below](#a-starting-look-per-state). *(1.30.0)* |
| `CommandContext.StateName` | The state currently being rendered; `null` on the execute path and on buttons with no declared states. |

A few rules baked into this:

- **Index 0 is the resting state.** The host activates it when the states are
  created, and it becomes the button's default state.
- **Every state runs the same command.** There is no per-state command — a
  toggle stays a toggle, and your plugin decides what pressing it means from its
  own view of the world.
- **All commands of a group declare the same states.** A button is addressed by
  the command that is bound to it, so if a user might assign *Start Recording*
  or *Stop Recording* to the state button, both must declare the recording
  states.

## A starting look per state

*Since SDK 1.30.0.*

[`CommandDescriptor.ButtonLayout`](API-Commands#buttonlayout) only gives the
first state its layers; without more, the other states start empty and a status
key has to draw itself to look different per state. `ButtonStateDescriptor.Layout`
gives each state its own layers and background colour — an hourglass while busy,
a bell while waiting:

```csharp
States =
[
    new ButtonStateDescriptor
    {
        Name   = "Busy",
        Layout = new ButtonLayoutDescriptor
        {
            Mode = ButtonLayoutMode.Custom,
            BackgroundColor = "#3A2A00",
            Layers = [ new ButtonLayerDescriptor { Kind = ButtonLayerKind.Symbol, Glyph = "\U000F051F" } ]
        }
    },
    new ButtonStateDescriptor
    {
        Name   = "Waiting",
        Layout = new ButtonLayoutDescriptor
        {
            Mode = ButtonLayoutMode.Custom,
            Layers = [ new ButtonLayerDescriptor { Kind = ButtonLayerKind.Symbol, Glyph = "\U000F009A" } ]
        }
    },
],
ButtonLayout = new ButtonLayoutDescriptor { Mode = ButtonLayoutMode.None },
```

- The host fills a state from its layout **once**, when it creates the command's
  states on a touch button, and only a state that has no layers yet. The user's
  artwork is never replaced; afterwards these are ordinary layers.
- A state without a layout behaves as before: the first state gets
  `ButtonLayout`, the others start empty.
- Set the command's `ButtonLayout` to `ButtonLayoutMode.None` when every state
  brings its own, so the first state does not get the standard look on top.
- A host older than 1.30.0 ignores the member.

## Rendering per state

Implement [`IDisplayCommand`](API-Commands#idisplaycommand),
[`IDisplayImageCommand`](API-Commands#idisplayimagecommand) or
[`IAnimatedDisplayCommand`](API-Commands#ianimateddisplaycommand) as usual and
branch on `ctx.StateName`:

```csharp
public TimeSpan UpdateInterval => TimeSpan.FromSeconds(5);

public bool RenderImage(CommandContext ctx, IRenderCanvas canvas)
{
    // A button whose states the user manages by hand has no declared state — draw nothing
    // and leave that content alone.
    if (ctx.StateName is not { } state)
        return false;

    bool recording = state == "Recording";
    canvas.Clear(PluginColor.FromRgb(0x14, 0x16, 0x1A));
    canvas.FillCircle(canvas.Width / 2, canvas.Height / 2, 14,
        recording ? PluginColor.FromRgb(0xE0, 0x3B, 0x3B) : PluginColor.FromRgb(0x60, 0x66, 0x70));
    return true;
}
```

The rendered content lands on a command-owned layer **inside that state's own
layer stack**, so each state keeps its own picture and the user can stack their own
layers around it. The host re-renders immediately when the state changes, so the
poll interval only needs to cover data that changes without a state switch.

## Driving the active state

Nothing changes in the mechanics — but the names are now yours, so the call is
exact:

```csharp
private void OnRecordingChanged(bool recording)
{
    _host.SetActiveButtonState("Obs.ToggleRecording", recording ? "Recording" : "Idle");
}
```

`SetActiveButtonState` returns `false` when no button offers that state — which
is exactly what happens on a button a user built by hand before your command
declared any. Treat that as "nothing to update", not as an error.

## A state per button

*Since SDK 1.34.0.*

`SetActiveButtonState` addresses **every** button of a command at once, so it
cannot tell *Toggle Source(Camera)* from *Toggle Source(Mic)*. Implement
`IButtonStateCommand` and the host asks the command instead — per button, with
that button's parameters:

```csharp
internal sealed class ToggleSourceCommand(SourceCache cache) : IButtonStateCommand
{
    public CommandDescriptor Descriptor { get; } = new()
    {
        CommandName       = "Obs.ToggleSource",
        DisplayName       = "Toggle Source",
        Group             = "OBS",
        ParameterTemplate = "({SourceName})",
        Parameters        = [new CommandParameter("SourceName", typeof(string))],
        States =
        [
            new ButtonStateDescriptor { Name = "Hidden" },
            new ButtonStateDescriptor { Name = "Shown" },
        ],
    };

    public ButtonTargets SupportedTargets => ButtonTargets.All;

    public Task Execute(CommandContext ctx) => cache.Toggle(ctx.Parameters[0]);

    // Fast and synchronous: answer from data your event handlers keep current.
    public string? GetButtonState(CommandContext ctx) =>
        cache.TryGetVisible(ctx.Parameters[0], out bool shown) ? (shown ? "Shown" : "Hidden") : null;
}
```

| Member | Purpose |
| --- | --- |
| `IButtonStateCommand.GetButtonState(ctx)` | The declared state name the button in `ctx` should show, or `null` to leave it. `ctx.Parameters` are that button's, `ctx.StateName` the state it shows now, `ctx.Target` `TouchButton` or `SimpleButton`. |
| [`IPluginHost.RefreshButtonStates(commandName)`](API-Host-Services) | Asks the host to call `GetButtonState` for every button of the command — call it when your data changed. |

Nothing is polled. The host asks only when a button may be wrong:

- when the command's states are created on a button (assignment);
- when the button editor closes — the editor switches the active state to show
  the state being edited, and the live state may have moved on meanwhile;
- when the plugin calls `RefreshButtonStates`. Call it once your data is first
  available (after connecting) and on every change; the refresh covers the
  touch pages of every workspace, so a workspace switched to later is right.

Rules:

- **Answer from a cache.** `GetButtonState` runs on any thread, once per bound
  button. When a value is not cached yet, return `null`, load it in the
  background and call `RefreshButtonStates` when it arrived.
- **`null` means "unknown", not "off".** The button keeps the state it shows.
- Only a command with declared states is asked; a stray implementation on a
  stateless command is ignored.
- An older host never calls `GetButtonState`; `RefreshButtonStates` throws
  `MissingMethodException` there. Declare `"sdkVersion": "1.34"` or newer.

### Naming the button in the caption

A text layer in a state layout may contain `{ParameterName}`. The host replaces
it with the button's value when it creates the layers, so a scene key starts
with the scene's name:

```csharp
new ButtonLayerDescriptor { Kind = ButtonLayerKind.Text, Text = "{SceneName}" }
```

Resolved once — afterwards it is plain text the user can edit. A host older than
1.34.0 shows the placeholder as written.

## Removing the command

When the user clears or replaces the owning command, the host asks whether the
generated states are kept as ordinary editable states or discarded down to a
single one. Either way the button becomes user-managed again, the lock is lifted,
and your command-owned layers are swept while the user's own layers survive.

## Backward compatibility

Both additions are optional. A command that declares no states behaves exactly
as it did before, buttons saved by earlier versions load unchanged, and plugins
built against an older 1.x SDK keep loading — the render interfaces did not
change.
