# Commands

A *command* is the unit a user assigns to a hardware button, simple key, or
rotary encoder. This page covers the four types that describe and execute a
command: `IPluginCommand`, `IDisplayCommand`, `CommandDescriptor`,
`CommandContext`, and the `ButtonTargets` enum.

## IPluginCommand

```csharp
public interface IPluginCommand
{
    CommandDescriptor Descriptor       { get; }
    ButtonTargets     SupportedTargets { get; }
    Task              Execute(CommandContext ctx);
}
```

A single user-assignable action. The host runs commands on a background worker
queue — `Execute` is invoked on a thread-pool thread, not on the UI thread.
Two consequences:

- Do **not** touch UI objects directly from `Execute`. If you need to interact
  with anything Avalonia-owned, marshal back through the host (e.g. by raising
  an event the host listens on, or by calling `Dispatcher.UIThread.Post` in
  code you own).
- Do **not** `.Wait()` or `.Result` on the returned `Task`. Block the worker
  and you stall every following command in the queue — return the `Task` and
  let the host await it.

Exceptions thrown by `Execute` are caught and logged by the host but do **not**
unload the plugin. Wrap risky calls in `try/catch` and call
`ctx.Host.Logger.Error(msg, ex)` so the failure is attributed to your command
rather than appearing as a generic host error.

### Example

```csharp
internal sealed class HelloCommand : IPluginCommand
{
    public CommandDescriptor Descriptor { get; } = new()
    {
        CommandName = "Hello.SayHello",
        DisplayName = "Say hello",
        Group       = "Hello"
    };

    public ButtonTargets SupportedTargets => ButtonTargets.TouchButton | ButtonTargets.SimpleButton;

    public Task Execute(CommandContext ctx)
    {
        try { ctx.Host.Logger.Info($"Hello from {ctx.Target}!"); }
        catch (Exception ex) { ctx.Host.Logger.Error("SayHello failed", ex); }
        return Task.CompletedTask;
    }
}
```

## IDisplayCommand

```csharp
public interface IDisplayCommand : IPluginCommand
{
    TimeSpan UpdateInterval { get; }
    string   GetText(CommandContext ctx);
}
```

Extends `IPluginCommand` with text that is polled and re-rendered on the touch
button. Use it for clocks, sensor readings, current scene names, queue depths,
etc.

- Set `SupportedTargets` to `ButtonTargets.TouchButton` — only touch buttons
  render text.
- `UpdateInterval` is the polling cadence. Pick the longest interval that still
  feels live; 1–5 seconds is usually right.
- `GetText` runs on the polling timer and must be **fast and synchronous**.
  Cache the latest value in a field that your async data path updates, and
  just return that field here.

If your data arrives via push (event subscription) and you want an immediate
redraw without waiting for the next poll, call
`host.RequestButtonRefresh(Descriptor.CommandName)`.

### Example

```csharp
internal sealed class HelloDisplayCommand : IDisplayCommand
{
    public CommandDescriptor Descriptor { get; } = new()
    {
        CommandName = "Hello.Display",
        DisplayName = "Hello display",
        Group       = "Hello"
    };

    public ButtonTargets SupportedTargets => ButtonTargets.TouchButton;
    public TimeSpan      UpdateInterval   => TimeSpan.FromSeconds(1);

    public string GetText(CommandContext ctx) => $"Hello {DateTime.Now:HH:mm:ss}";

    public Task Execute(CommandContext ctx) => Task.CompletedTask; // tap = no-op
}
```

## IAdjustmentCommand

```csharp
public interface IAdjustmentCommand : IPluginCommand
{
    Task             ApplyAdjustment(CommandContext ctx, int ticks);
    Task             ApplyReset     (CommandContext ctx);
    AdjustmentValue? GetValue       (CommandContext ctx) => null;                // 1.25.0
    string?          GetValueText   (CommandContext ctx) => GetValue(ctx)?.Text; // 1.25.0
}

public readonly record struct AdjustmentValue(double Normalized, string? Text)  // 1.25.0
{
    public string? Detail { get; init; }                                          // 1.29.0
}
```

A rotary-encoder *value adjustment*: a continuous parameter the user dials
up/down (volume, brightness, zoom), with a press to reset or commit. Set
`SupportedTargets` to `ButtonTargets.RotaryEncoder`.

| Member | Notes |
|---|---|
| `ApplyAdjustment(ctx, ticks)` | Applies a relative change. `ticks` is positive for a right-turn and negative for a left-turn. Multiple physical detents within one host tick are summed, so `ticks` may be `±2`, `±3`… — don't assume `±1`. |
| `ApplyReset(ctx)` | Typically invoked by an encoder press. Snap the value back to a sensible default or commit a pending change. |
| `GetValue(ctx)` | Current value for the dial indicator: `Normalized` is the position on your own scale (`0`–`1`, the host clamps it), `Text` the short caption (`"75 %"`, `"-12 dB"`, a mute glyph) or `null` for none. Return `null` for no indicator at all. Called on the render path — fast, synchronous, no side effects, any thread. |
| `GetValueText(ctx)` | The caption alone. Defaults to `GetValue(ctx)?.Text`, so implementing `GetValue` gets it for free. Override it instead of `GetValue` when your value has no scale — the host then draws the caption without a bar. |

`AdjustmentValue` is deliberately domain-free: a volume, a brightness, a zoom
factor and a fan speed all reduce to a position and a caption, and a renderer that
knew which one it was drawing could not stay generic. Anything the position cannot
express — a mute state, a unit — belongs in `Text`, or in your own renderer.
`Detail` is an optional secondary text (`"resets in 3h12"` next to `"67%"`). Only
text layers set to show it draw it ([`IValueDisplayCommand`](#ivaluedisplaycommand));
dial indicators ignore it. *(1.29.0)*

**Host dispatch.** The rotary path routes an adjustment command away from
`Execute`: a turn calls `ApplyAdjustment` with the encoder's tick delta, a knob
press calls `ApplyReset`. Binding the command to one turn slot is enough — an
empty opposite turn slot and an empty press slot borrow it, so a single
assignment gives the user both directions and the reset. Only adjustment
commands are borrowed that way; a normal command bound to one direction still
does nothing in the other.

Every other target keeps calling `Execute`: a touch button, a simple button, a
macro step, the CLI, a chained `&&` part. Implement it as the non-dial fallback
rather than leaving it a no-op — a user can put the command on a key.

**The dial indicator.** On devices with side strips (Razer Stream Controller,
Loupedeck CT) the segmented strip draws your value: a bar filled to `Normalized`,
the `Text` above it, and the dial's static label above that when it has one. A
command that supplies only `GetValueText` gets the caption without a bar.

The order per segment is fixed:

1. an [`ISegmentStripProvider`](Advanced-Side-Strips#isegmentstripprovider) that
   draws the segment wins — it can read the same value through
   [`SideStripRotary.GetValue`](Advanced-Side-Strips#sidestriprotary);
2. otherwise the host's generic bar, from `GetValue`;
3. otherwise the dial's plain label.

The strip repaints after each `ApplyAdjustment` / `ApplyReset`, so a value your
own turn wrote needs no refresh call. When the value changes **elsewhere** — the
OS mixer moved the volume, a timer expired — call
[`IPluginHost.RequestButtonRefresh`](API-Host-Services#ipluginhost) with your
command name: it repaints the bound touch buttons *and* the dials bound to that
command.

### Example

```csharp
internal sealed class VolumeAdjustment : IAdjustmentCommand
{
    public CommandDescriptor Descriptor { get; } = new()
    {
        CommandName = "MyPlugin.Volume",
        DisplayName = "Volume",
        Group       = "MyPlugin"
    };

    public ButtonTargets SupportedTargets => ButtonTargets.RotaryEncoder;

    public Task ApplyAdjustment(CommandContext ctx, int ticks)
    {
        var step = ticks * 5;                     // 5 % per detent
        _value = Math.Clamp(_value + step, 0, 100);
        ctx.Host.RequestButtonRefresh(Descriptor.CommandName);
        return Task.CompletedTask;
    }

    public Task ApplyReset(CommandContext ctx)
    {
        _value = 50;
        ctx.Host.RequestButtonRefresh(Descriptor.CommandName);
        return Task.CompletedTask;
    }

    public AdjustmentValue? GetValue(CommandContext ctx) => new(_value / 100d, $"{_value} %");

    // Off a dial - a key, a macro, the CLI - there is no direction, so act as the press does.
    public Task Execute(CommandContext ctx) => ApplyReset(ctx);

    private int _value = 50;
}
```

## IDisplayImageCommand

```csharp
public interface IDisplayImageCommand : IPluginCommand
{
    TimeSpan UpdateInterval { get; }
    bool     RenderImage(CommandContext ctx, IRenderCanvas canvas);
}
```

Draws a dynamic touch-button image onto a host-provided
[`IRenderCanvas`](API-Rendering) (90×90), using the host's primitives so its
text and symbols stay visually consistent with the core. Use it for album art,
camera thumbnails, scene previews, gauges — any visual that changes at runtime.
Composite a fully custom bitmap with [`canvas.DrawImage(bytes, …)`](API-Rendering#images).

- Set `SupportedTargets` to `ButtonTargets.TouchButton` — only touch buttons
  render images.
- `UpdateInterval` is the polling cadence the host uses to call `RenderImage`.
- `RenderImage` must be **fast and synchronous** — it runs on a polling timer.
  Do any decoding/network work asynchronously (kick it off from
  `LoupixPlugin.Initialize` or an event handler) and cache the result; draw from
  the cache here. Return `true` when you drew, or `false` to leave the button
  unchanged (e.g. no data yet).
- For an immediate redraw outside the poll cadence, call
  `host.RequestButtonRefresh(Descriptor.CommandName)`.

> A command that draws the whole button itself should set
> [`CommandDescriptor.ButtonLayout`](#buttonlayout) to `ButtonLayoutMode.None`; otherwise the
> host still adds its caption layer when the command is put on a button.

> This command's output is owned by the host: it materializes as a managed layer
> on the touch button and is swept when the command is removed. The user can move,
> scale and reorder the layer in the button editor, but not edit its content.

### Example

```csharp
internal sealed class NowPlayingArt : IDisplayImageCommand
{
    private byte[]? _cachedArt;       // updated by the async data path; same array reused per frame
    private string  _caption = "";

    public CommandDescriptor Descriptor { get; } = new()
    {
        CommandName = "MyPlugin.NowPlaying",
        DisplayName = "Now playing",
        Group       = "MyPlugin"
    };

    public ButtonTargets SupportedTargets => ButtonTargets.TouchButton;
    public TimeSpan      UpdateInterval   => TimeSpan.FromSeconds(2);

    public bool RenderImage(CommandContext ctx, IRenderCanvas canvas)
    {
        if (_cachedArt is null) return false;                 // no data → leave button unchanged
        canvas.DrawImage(_cachedArt, 0, 0, canvas.Width, canvas.Height);
        if (_caption.Length > 0)
            canvas.DrawText(_caption, 0, canvas.Height - 20, canvas.Width, 20,
                PluginColor.White, fontSize: 12f, centered: true, outlined: true, outlineColor: PluginColor.Black);
        return true;
    }

    public Task Execute(CommandContext ctx) => Task.CompletedTask;

    // Called from your async data path:
    internal void Update(byte[] png, string caption, IPluginHost host)
    {
        _cachedArt = png;
        _caption   = caption;
        host.RequestButtonRefresh(Descriptor.CommandName);
    }
}
```

## IAnimatedDisplayCommand

```csharp
public interface IAnimatedDisplayCommand : IPluginCommand
{
    int TargetFps { get; }
    AnimationFrameInfo RenderAnimatedFrame(CommandContext ctx, IRenderCanvas canvas, AnimationFrameContext frame);
}
```

Draws an **animated** touch-button image onto a host-provided
[`IRenderCanvas`](API-Rendering) (90×90). Where [`IDisplayImageCommand`](#idisplayimagecommand)
is repainted on a slow polling timer, this command is driven by the host's
**central animation scheduler** at a target frame rate — use it for spinners,
progress sweeps, sprite loops, pulsing indicators, any genuine motion.

- Set `SupportedTargets` to `ButtonTargets.TouchButton` — only touch buttons
  render images.
- `RenderAnimatedFrame` is called **off the UI thread**, up to `TargetFps` times
  a second. It must be **fast and synchronous** — do decoding/network work
  asynchronously (kick it off from `LoupixPlugin.Initialize` or an event handler)
  and cache the result; draw from the cache here.
- Return one of the [`AnimationFrameInfo`](#animationframeinfo) factory results so
  the host knows whether to push the button to the device this tick.

> **Independent and optional — existing plugins are unaffected.** This is a
> separate interface, not a change to `IDisplayImageCommand`. A command that only
> needs a slow periodic redraw should keep implementing `IDisplayImageCommand`;
> implement this one only for real animation. A command may implement **both** —
> the host prefers the animated path.

### AnimationFrameContext

```csharp
public readonly struct AnimationFrameContext
{
    public long     FrameNumber  { get; init; }
    public TimeSpan Elapsed      { get; init; }
    public TimeSpan Delta        { get; init; }
    public int      EffectiveFps { get; init; }
}
```

The timing snapshot the host hands to each `RenderAnimatedFrame` call.

| Member | Notes |
|---|---|
| `FrameNumber` | Zero-based frame counter since the host started ticking this command. |
| `Elapsed` | Total wall-clock time since ticking started. **Drive your visual from this**, not from a tick count — playback then stays correct even when the host clamps the effective rate below `TargetFps`. |
| `Delta` | Wall-clock time since the previous frame. |
| `EffectiveFps` | The rate the host is *actually* ticking at, after clamping `TargetFps` to its global animation FPS limit. |

`TargetFps` is your desired rate; the host clamps it to a global limit, so the
real rate may be lower — read `EffectiveFps` for the truth. A value `<= 0` means
"use the host's default limit".

### AnimationFrameInfo

```csharp
public readonly struct AnimationFrameInfo
{
    public long FrameNumber { get; }
    public bool Drawn       { get; }
    public bool IsFinal     { get; }

    public static AnimationFrameInfo Skip();                  // nothing changed this tick
    public static AnimationFrameInfo Frame(long frameNumber); // drew a frame; keep animating
    public static AnimationFrameInfo Final(long frameNumber); // drew the last frame; stop & hold it
}
```

What `RenderAnimatedFrame` returns. Construct it with the factory helpers, not
directly:

| Result | Use when | Host behaviour |
|---|---|---|
| `Skip()` | You drew nothing this tick (e.g. data not ready yet). | Leaves the button unchanged — **no device push**. |
| `Frame(n)` | You drew a frame and the animation continues. | Pushes the button only if `n` differs from the last pushed number. |
| `Final(n)` | You drew the last frame of a one-shot animation. | Pushes it, then stops ticking the command and holds that frame on screen. |

> **The frame number is the host's dirty key.** The host only pushes the button
> to the device when the returned `FrameNumber` differs from the previously pushed
> one, so returning the *same* number twice costs no device I/O. For a discrete
> sprite loop, return the sprite index; for continuous motion, return a value that
> changes every frame (e.g. `frame.FrameNumber`).

### Example

```csharp
internal sealed class Spinner : IAnimatedDisplayCommand
{
    public CommandDescriptor Descriptor { get; } = new()
    {
        CommandName = "MyPlugin.Spinner",
        DisplayName = "Loading spinner",
        Group       = "MyPlugin"
    };

    public ButtonTargets SupportedTargets => ButtonTargets.TouchButton;
    public int           TargetFps        => 30;   // host clamps to its global limit

    public AnimationFrameInfo RenderAnimatedFrame(CommandContext ctx, IRenderCanvas canvas, AnimationFrameContext frame)
    {
        // Drive the angle from wall-clock time, so it spins at the right speed
        // even when the host ticks slower than TargetFps.
        var angle = (float)(frame.Elapsed.TotalSeconds * 180.0 % 360.0);   // 180°/s

        canvas.Clear(PluginColor.Transparent);
        canvas.PushTransform();
        canvas.Translate(canvas.Width / 2f, canvas.Height / 2f);
        canvas.Rotate(angle);
        canvas.DrawArc(-30, -30, 60, 60, startAngle: 0f, sweepAngle: 270f, strokeWidth: 6, PluginColor.White);
        canvas.PopTransform();

        return AnimationFrameInfo.Frame(frame.FrameNumber);   // continuous → never Final
    }

    public Task Execute(CommandContext ctx) => Task.CompletedTask;
}
```

For a **one-shot** animation, return `AnimationFrameInfo.Final(n)` on the last
frame so the host stops ticking and holds it; return `AnimationFrameInfo.Skip()`
on any tick where you have nothing new to draw.

## IValueDisplayCommand

*Since SDK 1.29.0.*

```csharp
public interface IValueDisplayCommand : IPluginCommand
{
    TimeSpan         UpdateInterval { get; }
    AdjustmentValue? GetValue(CommandContext ctx);
}
```

Reports a value that the touch button draws with its **own layers**, so the
user can restyle every part of it in the button editor — arc, text, background.
Use it for gauges, levels and progress. The plugin supplies only the numbers;
set `SupportedTargets` to `ButtonTargets.TouchButton`.

| Member | Notes |
|---|---|
| `UpdateInterval` | How often the host polls `GetValue`. |
| `GetValue(ctx)` | The current value, or `null` when there is none. Runs on the polling timer: fast, synchronous, no side effects — return a cached value that an asynchronous data path keeps up to date. |

Where the value goes:

- An **indicator** layer ([`ButtonLayerKind.Indicator`](#buttonlayout)) draws an
  arc filled to `AdjustmentValue.Normalized` (0–1). `double.NaN` means no arc.
- A text layer whose `TextSource` is **Value** shows `AdjustmentValue.Text`; one
  whose source is **Detail** shows `AdjustmentValue.Detail`.
- `null` draws neither.

Declare the layers the button starts with in
[`CommandDescriptor.ButtonLayout`](#buttonlayout). The user can then move,
restyle or delete them like any other layer:

```csharp
ButtonLayout = new ButtonLayoutDescriptor
{
    Mode = ButtonLayoutMode.Custom,
    BackgroundColor = "#FF551C",
    Layers =
    [
        new ButtonLayerDescriptor
        {
            Kind = ButtonLayerKind.Indicator, Name = "Usage arc", IconScale = 0.82,
            Color = "#FFFFFF", TrackColor = "#33000000", Thickness = 0.09,
            StartAngle = -90, SweepAngle = 360
        },
        new ButtonLayerDescriptor { Kind = ButtonLayerKind.Text, Name = "Percent", TextSource = ButtonTextSource.Value, TextSize = 18 },
        new ButtonLayerDescriptor { Kind = ButtonLayerKind.Text, Name = "Reset", TextSource = ButtonTextSource.Detail, TextSize = 9, OffsetY = 14 }
    ]
}
```

`host.RequestButtonRefresh(name)` re-reads the value immediately. The interface
combines with `IDisplayCommand` and `IDisplayImageCommand`: the value feeds the
button's layers and the display command still draws its own layer, both on
`UpdateInterval`.

## CommandDescriptor

```csharp
public sealed class CommandDescriptor
{
    public required string  CommandName       { get; init; }
    public required string  DisplayName       { get; init; }
    public required string  Group             { get; init; }
    public string?          Icon              { get; init; }
    public string?          Description       { get; init; }
    public string?          ParameterTemplate { get; init; }
    public IReadOnlyList<CommandParameter> Parameters { get; init; } = [];
    public IReadOnlyList<ButtonStateDescriptor> States { get; init; } = [];
    public ButtonLayoutDescriptor? ButtonLayout { get; init; }
    public bool             HiddenFromMenu    { get; init; }
}

public sealed class CommandParameter(string name, Type parameterType)
{
    public string  Name          { get; }
    public Type    ParameterType { get; }
    public string? DefaultValue  { get; init; }
    public bool    IsForm        { get; init; }
}
```

| Member | Notes |
|---|---|
| `CommandName` | **Stable identifier** persisted into user button configurations. Treat it as a public API — renaming it later breaks every saved config that referenced it. Convention: `<Plugin>.<Action>`, PascalCase. |
| `DisplayName` | Label in the command-selection menu. |
| `Group` | Submenu/category. Plugins usually use their `Metadata.Name`. |
| `Icon` | Material Design Icons glyph (a single code point, e.g. `"\U000F0567"`) shown next to the command in the command picker. Any glyph of the full Material Design Icons catalog works, not just the host's curated picker set; when the command is put on a button, the host turns the glyph into the matching symbol layer. Null falls back to the category's icon. Purely cosmetic, never persisted. *(1.16.0)* |
| `Description` | One-line subtitle under the command's name in the picker. Null shows none. Purely cosmetic, never persisted. *(1.16.0)* |
| `ParameterTemplate` | Placeholder rendered in the command builder, e.g. `({SceneName})`. Null when the command takes no parameters. |
| `Parameters` | Positional parameter definitions in declaration order. Used by the command builder for editors/validation. |
| `CommandParameter.DefaultValue` | Optional command-defined starting value, pre-filled by the host when the command is inserted into a sequence. Give adjustment commands (a volume or brightness step) a sensible default here instead of leaving the field blank. Null means no default. *(1.17.0)* |
| `CommandParameter.IsForm` | The parameter is a [form](Advanced-Parameter-Forms) whose fields the command describes through `IParameterFormCommand`. Its value is a JSON object of field values. *(1.39.0)* |
| `States` | The [button states this command declares](Advanced-Command-States), in order. Non-empty makes the host create exactly these states on any button the command is assigned to, lock state management in the editor and report the rendered state through `CommandContext.StateName`. Empty (the default) leaves states to the user. *(1.21.0)* |
| `ButtonLayout` | Which layers the host creates when the command is put on a touch button — [see below](#buttonlayout). Null (the default) keeps the host's standard icon-and-caption look. *(1.27.0)* |
| `HiddenFromMenu` | When `true` the command is not listed as a plain leaf; it surfaces only through dynamic submenus built by [`IMenuContributor`](Advanced-Menus) (e.g. one entry per OBS scene). The command stays fully registered and executable. |

### ButtonLayout

Putting a command on a touch button from the actions panel creates the button's layers: the
command's `Icon` as a symbol layer with the display name as a caption below it (the caption alone,
larger, when the command declares no icon). `ButtonLayout` lets the command decide instead — and
makes the button editor create them too. Without it the panel keeps this look and the editor
creates nothing, both exactly as before.

```csharp
public sealed class ButtonLayoutDescriptor
{
    public ButtonLayoutMode Mode { get; init; } = ButtonLayoutMode.Default;
    public IReadOnlyList<ButtonLayerDescriptor> Layers { get; init; } = [];   // Mode.Custom only
    public string? BackgroundColor { get; init; }   // "#RRGGBB"; null = unchanged (1.29.0)
}

public sealed class ButtonLayerDescriptor
{
    public ButtonLayerKind Kind { get; init; } = ButtonLayerKind.Symbol;
    public string? Name      { get; init; }   // editor layer name; null = display name
    public string? Glyph     { get; init; }   // Symbol: MDI glyph; null = CommandDescriptor.Icon
    public byte[]? ImageData { get; init; }   // Symbol / Image: SVG or bitmap file content
    public bool?   KeepOriginalColors { get; init; }   // Symbol from ImageData; null = auto
    public string? Text      { get; init; }   // Text: caption; null = display name
    public int     TextSize  { get; init; } = 14;
    public double  IconScale { get; init; } = 0.5;   // Symbol / Image: fraction of the key's short edge
    public int     OffsetX   { get; init; }
    public int     OffsetY   { get; init; }
    public int     BoxWidth  { get; init; }   // Text: 0 fills the key
    public int     BoxHeight { get; init; }
    public string? Color     { get; init; }   // "#RRGGBB" or "#AARRGGBB"; null = white; Indicator: the fill
    public ButtonTextSource TextSource { get; init; } = ButtonTextSource.Text;   // Text (1.29.0)
    public string? TrackColor { get; init; }  // Indicator: unfilled track (1.29.0)
    public double? Thickness  { get; init; }  // Indicator: stroke width, fraction of the arc's box (1.29.0)
    public double? StartAngle { get; init; }  // Indicator: degrees clockwise from 3 o'clock; default 135 (1.29.0)
    public double? SweepAngle { get; init; }  // Indicator: degrees; 360 = full ring; default 270 (1.29.0)
}

public enum ButtonTextSource { Text, Value, Detail }   // 1.29.0
```

| `Mode` | Layers created |
|---|---|
| `Default` | Standard look: icon with the caption below, or the caption alone without an icon. |
| `None` | None. Use it for a command that draws the whole button itself ([`IDisplayImageCommand`](#idisplayimagecommand)) so no caption ends up on top of its image. |
| `IconOnly` | The icon, centred. Falls back to the standard look when the icon cannot be resolved. |
| `CaptionOnly` | The display name, filling the key. |
| `IconAndCaption` | Same as `Default`, stated explicitly. |
| `Custom` | Exactly the `Layers` you list, bottom first. |

| `Kind` | Layer created |
|---|---|
| `Symbol` | An icon layer. `Glyph` names any glyph of the built-in Material Design Icons catalog — nothing is stored. With `ImageData` it is drawn from your SVG or bitmap instead (for an icon that is not in the catalog) and takes precedence over `Glyph`. Either way the user can tint it like any icon. |
| `Text` | A caption from `Text`, sized by `TextSize` and `BoxWidth`/`BoxHeight`. |
| `Image` | A picture from `ImageData`, always in its own colours, like an image the user added. |
| `Indicator` | An arc showing the value of an [`IValueDisplayCommand`](#ivaluedisplaycommand): a track (`TrackColor`) over the whole sweep and a fill (`Color`) up to the value. `IconScale` is the fraction of the key's short edge the arc's square box fills; `Thickness`, `StartAngle` and `SweepAngle` shape it. Draws nothing while the command reports no value. *(1.29.0)* |

A text layer's `TextSource` picks its text: `Text` (the layer's own `Text`, the
default), `Value` (`AdjustmentValue.Text`) or `Detail` (`AdjustmentValue.Detail`)
of an [`IValueDisplayCommand`](#ivaluedisplaycommand), so value text keeps every
styling option the user has for text. *(1.29.0)*

`BackgroundColor` sets the key's own background colour along with the layers, in
every mode; the user changes it like any other background. Null leaves the
background as it is. *(1.29.0)*

```csharp
Descriptor = new CommandDescriptor
{
    CommandName  = "HomeAssistant.Entity",
    DisplayName  = "Entity",
    Group        = "Home Assistant",
    ButtonLayout = new ButtonLayoutDescriptor { Mode = ButtonLayoutMode.None }
};

// A logo the catalog does not have, with a caption below it
ButtonLayout = new ButtonLayoutDescriptor
{
    Mode   = ButtonLayoutMode.Custom,
    Layers =
    [
        new ButtonLayerDescriptor { Kind = ButtonLayerKind.Symbol, ImageData = LogoSvgBytes, IconScale = 0.5, OffsetY = -8 },
        new ButtonLayerDescriptor { Kind = ButtonLayerKind.Text, TextSize = 11, OffsetY = 27, BoxWidth = 88, BoxHeight = 22 }
    ]
}
```

A few rules:

- Sizes and offsets are given for a 90 px key; the host scales them onto the key it writes to.
- The layers are created **once**, when the command is assigned. They are ordinary layers the
  user can edit or delete afterwards; nothing re-applies them. Runtime output of an
  `IDisplayCommand` / `IDisplayImageCommand` is drawn on top as before.
- The actions panel replaces the button's existing layers. For a command that declares a
  `ButtonLayout`, the button editor creates them only on
  a button whose state has no layers yet, so picking a command never overwrites the user's work.
- `ImageData` is the **file content** of an SVG, PNG, JPEG, GIF or WebP; the host recognises the
  format from the bytes. On assignment the host copies it into its asset store, so the button keeps
  working when the plugin is removed, and identical data is stored once. Keep it small — the bytes
  stay in memory with the descriptor while the plugin is loaded. Read it once (an embedded resource
  in a static field), not on every access.
- A symbol layer from `ImageData` tints a single-colour picture like a glyph and keeps the colours
  of a multi-colour one; set `KeepOriginalColors` to decide yourself.
- A layer the host cannot build — an unknown glyph, data it cannot decode, an image layer without
  data — is skipped; it never fails the assignment. A symbol layer whose `ImageData` fails falls back
  to its `Glyph`.
- On a host older than 1.27.0 the property is ignored and the standard look is created.
- On a host older than 1.29.0 an `Indicator` layer is left out, `TextSource` is ignored (the layer
  shows `Text`) and `BackgroundColor` has no effect.
- A command that declares [button states](Advanced-Command-States) can give each state its own
  starting layers with [`ButtonStateDescriptor.Layout`](Advanced-Command-States#a-starting-look-per-state). *(1.30.0)*

## CommandContext

```csharp
public sealed class CommandContext
{
    public required string[]      Parameters  { get; init; }
    public required ButtonTargets Target      { get; init; }
    public int?                   SourceIndex { get; init; }
    public DeviceInfo?            Device      { get; init; }
    public required IPluginHost   Host        { get; init; }
    public string?                StateName   { get; init; }

    public IReadOnlyList<SequenceCommand> SequenceCommands { get; init; } = [];
    public string?                ButtonKey   { get; init; }  // 1.26.0
    public WheelSegmentInfo?      WheelSegment { get; init; } // 1.35.0
}

public sealed record SequenceCommand(string Name, string[] Parameters);
```

Everything a command needs at execution time.

| Member | Notes |
|---|---|
| `Parameters` | Positional parameter values exactly as parsed from the persisted command string's parentheses. Never `null`; empty when the command takes none. Strings — parse to typed values yourself based on the declared `CommandParameter` types. |
| `Target` | Which button type triggered the command. Useful when a single command should behave differently on a rotary encoder vs. a touch button. |
| `SourceIndex` | Identifier of the originating control when `Target` denotes an indexed source — rotary index for `RotaryEncoder`, touch slot for `TouchButton`, simple-button index for `SimpleButton`. `null` when the command was invoked from a chained command or from the CLI. Pair with [`IPluginHost.GetTouchSlotForRotary`](API-Host-Services#ipluginhost) to address the touch slot next to the rotary that fired. |
| `Device` | The active device, or `null` if none. Mirrors `IPluginHost.ActiveDevice`. |
| `Host` | The plugin's `IPluginHost`. Convenient when a command instance is shared across plugins or when you do not want to capture the host in a closure. |
| `StateName` | The [button state](Advanced-Command-States) currently being rendered, for a command that declares its states. Set on the display/render path only — `null` on execution, on buttons without declared states, and for commands that declare none. *(1.21.0)* |
| `SequenceCommands` | All commands of the button's `&&`-joined sequence, in order, **this** command first. Empty for single-command buttons. Only the first command of a sequence renders, so this is populated on the display/render path — use it to compose a tile from its siblings (one row or bar per command) instead of showing just your own value. *(1.15.0)* |
| `ButtonKey` | Opaque identity of the bound button, handed identically to the render path and to `Execute` when that button is pressed. Keep per-button state under it — e.g. the page a paging tile shows — and advance exactly the pressed button; two buttons never share a key, even with identical commands. A runtime handle: stable while the button exists in this session, new after a restart or config reload, so never persist it. `null` without a button (rotary, CLI) and on hosts older than 1.26.0 — fall back to a key derived from `Parameters`. *(1.26.0)* |
| `WheelSegment` | The segment of a [split CT wheel](Advanced-Wheel#split-wheel) the command is bound to: split mode, segment index and segment count. Set when that segment is pressed and on the render path of a live layer on the segment's canvas. `null` on an unsplit wheel, for the wheel's turn commands and on every other control. Throws `MissingMethodException` on a host older than 1.35.0. *(1.35.0)* |

## ButtonTargets

```csharp
[Flags]
public enum ButtonTargets
{
    None          = 0,
    TouchButton   = 1,
    SimpleButton  = 2,
    RotaryEncoder = 4,
    All           = TouchButton | SimpleButton | RotaryEncoder
}
```

Flags enum. `SupportedTargets` filters the command-selection menu of each
button type:

- A user editing a touch button only sees commands whose `SupportedTargets`
  include `TouchButton`.
- `IDisplayCommand` makes no sense on a simple key (no display) — use
  `ButtonTargets.TouchButton`.
- `RotaryEncoder` covers all three rotation/press events; the host invokes
  `Execute` for each, and the command should branch on `ctx.Target` (or on a
  parameter) if it needs to distinguish.
