# Wheel

The **Loupedeck CT** has a large centre wheel with its own round touchscreen. The
host treats the wheel as a seventh dial whose binding lives on the current touch
page. A page can hold several wheel modes. By default the host draws the screen
itself: either the user's wheel canvas, or the automatic layout. The automatic
layout is the mode's label plus, when the wheel is bound to an
[`IAdjustmentCommand`](API-Commands#iadjustmentcommand), a 270° value arc.

With `IWheelRenderer` a plugin draws the screen itself, for a custom gauge, a
compass or a mini dashboard. All drawing goes through
[`IRenderCanvas`](API-Rendering). A renderer never returns bytes. With
[`IWheelInputHandler`](#wheel-input) the same command receives the touches and
swipes on the screen, with their coordinates.

*Since SDK 1.32.0.*

> **CT only.** On a device without a wheel screen the renderer is never called.
> Guard nothing: the command still runs its turns and presses wherever it is bound.

## IWheelRenderer

```csharp
public interface IWheelRenderer
{
    TimeSpan Interval { get; }
    bool RenderWheel(IRenderCanvas canvas, WheelRenderContext context);
}

public sealed record WheelRenderContext(
    CommandContext   Command,   // parameters, Target = RotaryEncoder, SourceIndex = wheel index, Device, Host
    int              Size,      // side of the square screen in device pixels
    string?          Label,     // the wheel mode's label, null when it has none
    AdjustmentValue? Value);    // the wheel's adjustment value, null when none is reported
```

Implement it on a command the user binds to the wheel. Any of the wheel's three
slots works: left turn, right turn or press. It is usually the same class that
implements `IAdjustmentCommand`, just as `IDisplayImageCommand` lets a command draw
its own touch button.

| Member | Notes |
|---|---|
| `Interval` | How often the host repaints the wheel while the command is bound to the active wheel mode. `TimeSpan.Zero` repaints on demand only: page or mode change, every turn of the wheel, and [`RequestButtonRefresh`](API-Host-Services#ipluginhost) with the command's name. Capped at 30 repaints per second. Read once, when the plugin loads. |
| `RenderWheel` | Draws the screen. Return `true` to show the canvas, `false` to fall back to the normal look. |
| `context.Size` | Equals `canvas.Width` and `canvas.Height`. Only the inscribed circle is visible on the glass. **Derive every coordinate from it, never hard-code 240.** |
| `context.Value` | What `GetValue` reports for the wheel, resolved before the call, so the renderer does not need to call into its own adjustment code. |

## Which drawing wins

On every wheel repaint the host takes the first of these that produces a frame:

1. An active [exclusive-mode](Advanced-Exclusive-Mode) provider's `RenderWheel`.
2. The `IWheelRenderer` bound to the wheel. The left turn, right turn and press
   slots are checked in that order, the same order the adjustment value comes from.
   On a [split wheel](#split-wheel) only the turn slots count.
3. The segments of a [split wheel](#split-wheel), or the user's wheel canvas.
4. The automatic layout.

A renderer that returns `false` or throws falls through to the next step. The
exception is written to the plugin's log with the command name. A renderer that declines keeps its
`Interval`, so it can take over again on the next tick.

The wheel's mode menu (a vertical swipe on the screen) always draws over a
renderer. Repaints pause while it is open and resume when it closes.

## Rendering rules

- **The canvas is cleared to black** before the call. Paint only what you need.
- **The call is synchronous** and holds the host's render lock, exactly like
  `IDisplayImageCommand.RenderImage`. Never block in it. Fetch data elsewhere and
  draw the latest snapshot.
- **The canvas is valid only during the call.** Do not keep it.
- Ticks stop when the wheel shows another mode or page, when the binding changes,
  while the screensaver or a full-display renderer owns the device, and while the
  device is off.

## Example: a live gauge

```csharp
public sealed class VolumeWheel : IAdjustmentCommand, IWheelRenderer
{
    private double _volume = 0.5;

    public CommandDescriptor Descriptor { get; } = new()
    {
        CommandName = "MyPlugin.VolumeWheel",
        DisplayName = "Volume (gauge)",
        Group = "My Plugin"
    };

    public ButtonTargets SupportedTargets => ButtonTargets.RotaryEncoder;
    public Task Execute(CommandContext ctx) => Task.CompletedTask;

    public Task ApplyAdjustment(CommandContext ctx, int ticks)
    {
        _volume = Math.Clamp(_volume + ticks * 0.02, 0, 1);
        return Task.CompletedTask;
    }

    public Task ApplyReset(CommandContext ctx) => Task.CompletedTask;

    public AdjustmentValue? GetValue(CommandContext ctx) =>
        new AdjustmentValue(_volume, $"{_volume * 100:0}%");

    // Turns already repaint; the interval only keeps the peak meter moving.
    public TimeSpan Interval => TimeSpan.FromMilliseconds(100);

    public bool RenderWheel(IRenderCanvas canvas, WheelRenderContext context)
    {
        int s = context.Size;
        int c = s / 2;
        int stroke = s / 14;
        int r = c - stroke;
        double v = context.Value?.Normalized ?? _volume;

        canvas.DrawArc(c - r, c - r, 2 * r, 2 * r, 135, 270, stroke, new PluginColor(50, 50, 60));
        canvas.DrawArc(c - r, c - r, 2 * r, 2 * r, 135, (float)(270 * v), stroke, new PluginColor(0, 200, 255));

        canvas.DrawText(context.Value?.Text ?? "-", 0, c - s / 6, s, s / 3,
            PluginColor.White, s * 0.17f, TextHAlign.Center, TextVAlign.Middle, bold: true);
        canvas.DrawText(context.Label ?? "Volume", 0, c + s / 8, s, s / 7,
            new PluginColor(180, 180, 180), s * 0.07f, TextHAlign.Center, TextVAlign.Middle);
        return true;
    }
}
```

## Wheel input

By default the host turns every touch on the wheel screen into one of three
gestures: a short, still tap presses the wheel, a horizontal swipe switches the
workspace, and a vertical swipe opens the mode menu. A plugin only sees the
resulting press. `IWheelInputHandler` gets the raw touches first.

```csharp
public interface IWheelInputHandler
{
    bool OnWheelTouch(WheelTouch touch, CommandContext context);
    bool OnWheelSwiped(WheelSwipeDirection direction, CommandContext context);
}

public readonly record struct WheelTouch(WheelTouchPhase Phase, int X, int Y, int Id);
public enum WheelTouchPhase { Start, Move, End }
public enum WheelSwipeDirection { Left, Right, Up, Down }
```

Implement it on a command bound to the wheel, like `IWheelRenderer`. The host
uses the first of the left turn, right turn and press slots that implements it.
`context` is the same as for `WheelRenderContext.Command`.

| Member | Notes |
|---|---|
| `OnWheelTouch` | Called for every frame of a touch: `Start` when the finger goes down, `Move` while it moves, `End` at lift-off. Return `true` for **any** phase to claim the touch: the host then runs no tap, swipe or mode menu for it. |
| `OnWheelSwiped` | Called when the host recognises a swipe in a touch nobody claimed. Return `true` to skip the built-in action: left and right switch the workspace, up and down open the mode menu. |
| `X` / `Y` | Canvas space, `0` to `Size - 1`, the same coordinates `RenderWheel` draws in. Only the inscribed circle is touchable. |
| `Id` | The firmware's finger id. All frames of one touch carry the same id. |

A touch that is never claimed and is not a swipe still presses the wheel, so the
bound press command runs as before. Returning `false` everywhere keeps the normal
wheel behaviour.

The host withholds wheel input while the device is off, while the screensaver or a
full-display renderer owns the device (the touch only wakes or stops it), while the
mode menu is open, and while a folder is open. While an
[exclusive-mode](#in-exclusive-mode) provider owns the wheel, the provider receives
the input instead of the bound command.

Both methods run on the device input thread. Keep them fast, and call
[`RequestButtonRefresh`](API-Host-Services#ipluginhost) with the command's name to
repaint the wheel after a touch changed what it shows.

```csharp
public sealed class WheelPad : IPluginCommand, IWheelInputHandler, IWheelRenderer
{
    private readonly IPluginHost _host;
    private (int X, int Y)? _point;

    public WheelPad(IPluginHost host) => _host = host;

    public CommandDescriptor Descriptor { get; } = new()
    {
        CommandName = "MyPlugin.WheelPad",
        DisplayName = "Wheel pad",
        Group = "My Plugin"
    };

    public ButtonTargets SupportedTargets => ButtonTargets.RotaryEncoder;
    public Task Execute(CommandContext ctx) => Task.CompletedTask;

    // Claim every touch: the wheel becomes a touch pad; its press and swipes are off.
    public bool OnWheelTouch(WheelTouch touch, CommandContext context)
    {
        _point = touch.Phase == WheelTouchPhase.End ? null : (touch.X, touch.Y);
        _host.RequestButtonRefresh(Descriptor.CommandName);
        return true;
    }

    public bool OnWheelSwiped(WheelSwipeDirection direction, CommandContext context) => false;

    public TimeSpan Interval => TimeSpan.Zero;

    public bool RenderWheel(IRenderCanvas canvas, WheelRenderContext context)
    {
        if (_point is { } p)
            canvas.FillCircle(p.X, p.Y, context.Size / 16, new PluginColor(0, 200, 255));
        return true;
    }
}
```

To keep the wheel's press and gestures and react only to part of the screen,
claim a touch on `Start` when it lands in your area, and return `false` for the
others.

## Split wheel

The user can split a wheel mode's screen into two or four segments. Each segment
is pressed on its own, runs its own command sequence and has its own canvas, edited
in the wheel's appearance editor, so every segment can show its own text, image or
animation. Turning the
wheel stays shared by all segments: the turn slots belong to the mode, not to a
segment. An all-segments surface adds layers drawn over the whole wheel, unclipped,
each either behind the segments or over them.

```csharp
public enum WheelSplitMode { None, Horizontal, Vertical, Diagonal, Cross }

public readonly record struct WheelSegmentInfo(WheelSplitMode Mode, int Index, int Count);
```

| Mode | Segments (`Index` order) |
|---|---|
| `Horizontal` | 0 top, 1 bottom |
| `Vertical` | 0 left, 1 right |
| `Diagonal` (an X) | 0 top, 1 right, 2 bottom, 3 left |
| `Cross` (a +) | 0 top-left, 1 top-right, 2 bottom-left, 3 bottom-right |

A tap on a segment runs that segment's command with:

- [`CommandContext.WheelSegment`](API-Commands#commandcontext) set to the segment,
- `Target` = `ButtonTargets.RotaryEncoder` and `SourceIndex` = the wheel's rotary index, as for an unsplit press,
- a `ButtonKey` of its own per segment. The live text and image layers on that segment's canvas get the same key and the same `WheelSegment`, so per-button state works as on a touch key.

A segment canvas covers the whole wheel screen. The host clips it to the segment
when it draws, so a plugin image or text layer is rendered at its normal layer
size and only the part inside the segment shows. `WheelSegment` is `null` for the
turn commands, for live layers on the all-segments surface, on an unsplit wheel and on
every other control.

On a split wheel the mode's own press slot is ignored. The host resolves
`IWheelRenderer` and `IWheelInputHandler` from the turn slots only. A renderer
there still draws over the segments, and a handler there still gets the raw
touches before the segment tap, with the same precedence as above.

*Since SDK 1.35.0.*

## In exclusive mode

An [exclusive-mode](Advanced-Exclusive-Mode) provider draws the wheel through a
default-implemented member:

```csharp
bool RenderWheel(IRenderCanvas canvas) => false;   // 1.32.0
```

Override it to draw. The canvas is square and cleared to black, the same as for
`IWheelRenderer`. The host repaints the wheel when the provider enters and
leaves. While the provider draws the wheel, it also repaints on every
`EntriesChanged`. Returning `false` leaves the wheel to its page content. The
member is independent of `Scope`: claim
[`ExclusiveControlScope.Wheel`](Advanced-Exclusive-Mode#the-ct-wheel) as well if
the wheel's input should reach the provider too.

While the provider owns the wheel's press, wheel touches and swipes go to two
more default-implemented members instead of the bound command:

```csharp
bool OnWheelTouch(WheelTouch touch) => false;                    // 1.32.0
bool OnWheelSwiped(WheelSwipeDirection direction) => false;      // 1.32.0
```

They follow the [rules above](#wheel-input). A claimed touch raises no
`OnRotaryPressed(6)`; an unclaimed tap still does. The host's own swipe actions
are always blocked while the provider owns the wheel, so `OnWheelSwiped` only
reports the swipe. Before 1.32.0 a swipe was lost there.

## Compatibility

`IWheelRenderer`, `IWheelInputHandler` and the new `IExclusiveModeProvider`
members are new and optional. Plugins built against an older SDK load and behave
unchanged. A host older than 1.32.0 calls none of them: the wheel keeps its normal
look and its built-in tap, swipe and menu there. A plugin
that must look right on both keeps reporting `GetValue`, which gives the
automatic arc on an old host. If it depends on the custom drawing, it checks
[`SdkInfo.Version`](API-Reference#sdkinfo) at runtime.

`CommandContext.WheelSegment` does not exist on a host older than 1.35.0, and
such a host has no split wheel. Reading the property there throws
`MissingMethodException`, so a plugin that reads it declares `"sdkVersion": "1.35"`
or newer.

## Next steps

- [Rendering](API-Rendering): every `IRenderCanvas` primitive.
- [Commands](API-Commands#iadjustmentcommand): `IAdjustmentCommand` and `AdjustmentValue`.
- [Exclusive Mode](Advanced-Exclusive-Mode): device takeovers.
