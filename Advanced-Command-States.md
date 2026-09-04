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
