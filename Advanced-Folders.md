# Folder Navigation

A *folder* is a temporary, plugin-supplied view that takes over the touch
screen — a 5×3 grid of slots whose content and behavior the plugin defines.
Typical uses: a list of OBS scene collections, a CoolerControl profile picker,
a CPU/GPU sensor dashboard.

A plugin opens a folder by calling `host.OpenFolder(provider)`.

## Plugin menus and custom folders

The LoupixDeck UI calls a plugin-supplied folder a **Plugin Menu**. The name **Folder** belongs to
the host's own *custom folders*: persistent, user-created button layouts that users manage in the
folder panel and link to keys. The two are separate mechanisms and `IFolderProvider` is unaffected:

| | Plugin Menu (`IFolderProvider`) | Custom folder |
|---|---|---|
| Owner | Plugin, built at runtime | User, saved in the workspace |
| Content | `FolderEntry` slots from `BuildEntries()` | Ordinary touch buttons with commands |
| Back slot | Host-drawn at `BackSlotIndex` | Host-drawn at the same `BackSlotIndex` |

How they interact on one device:

- A Plugin Menu opened while a custom folder is shown overlays it; closing the menu shows the
  custom folder again.
- Opening a custom folder closes any open Plugin Menu first.
- `System.GoHomeWorkspace` closes both.

## IFolderProvider

```csharp
public interface IFolderProvider
{
    string Title { get; }
    IReadOnlyList<FolderEntry> BuildEntries();
    IReadOnlyDictionary<int, RotaryOverride> RotaryOverrides { get; }
    void OnEnter();
    void OnExit();
    event Action EntriesChanged;
}
```

| Member | Notes |
|---|---|
| `Title` | Folder title shown by the host (header bar, breadcrumb). |
| `BuildEntries()` | Returns the current slot content. Called whenever the host needs to redraw — keep it cheap and side-effect-free (read from cached state). |
| `RotaryOverrides` | Per-rotary-encoder behavior while the folder is open. Keyed by rotary index (0 = first encoder). Encoders not present in the map do nothing while the folder is open. |
| `OnEnter()` | Called once when the folder is pushed onto the stack. Subscribe to data sources here. |
| `OnExit()` | Called once when the folder is popped. **Unsubscribe everything you subscribed in `OnEnter`** — otherwise you leak handlers across re-entries. |
| `EntriesChanged` | Raise to tell the host the entries (or their displayed data) changed and the folder view must be redrawn. |

## FolderProviderBase

```csharp
public abstract class FolderProviderBase : IFolderProvider
{
    public abstract string Title { get; }
    public abstract IReadOnlyList<FolderEntry> BuildEntries();
    public virtual IReadOnlyDictionary<int, RotaryOverride> RotaryOverrides => …empty…;
    public virtual void OnEnter() { }
    public virtual void OnExit() { }
    public event Action? EntriesChanged;
    protected void RaiseEntriesChanged() => EntriesChanged?.Invoke();
}
```

Convenience base class. Inherit it instead of implementing the interface
directly — you get the `EntriesChanged` plumbing and an empty default for
`RotaryOverrides`. Call `RaiseEntriesChanged()` from your data-change handlers.

## FolderEntry

```csharp
public sealed class FolderEntry
{
    public int          SlotIndex  { get; init; }
    public string       Text       { get; init; } = string.Empty;
    public byte[]?      Image      { get; init; }
    public Action<IRenderCanvas>? Render { get; init; }   // 1.28.0
    public PluginColor  BackColor  { get; init; } = PluginColor.Black;
    public PluginColor  TextColor  { get; init; } = PluginColor.White;
    public int          TextSize   { get; init; } = 16;
    public bool         Bold       { get; init; }
    public Func<Task>?  OnPress    { get; init; }
    public IFolderProvider? OpensFolder { get; init; }
}
```

A single grid slot. Each entry either:

- runs `OnPress` when tapped (a leaf), or
- opens `OpensFolder` as a nested folder (the host pushes it onto the stack
  and renders a back button automatically).

Both apply to folders only. An [exclusive-mode](Advanced-Exclusive-Mode)
provider returns the same type from `BuildTouchEntries()`, but there the host
uses only the display fields; taps arrive through `OnTouchPressed(slotIndex)`.

`Image` is optional PNG-encoded bytes; when `null` the slot is text-only.

### Drawing a slot yourself

*Since SDK 1.28.0.*

`Image` is a fixed-size picture, and the key it lands on is not: the size of a
key depends on the device and on its calibration (90 px on a Loupedeck Live S,
74 px on a Razer Stream Controller X or a key set to 74 in the settings). The
host scales a PNG to fit, which softens a picture that was drawn for exact
pixels. `Render` avoids that. It is called with an
[`IRenderCanvas`](API-Rendering) of the key's real size, so you draw at the size
you get, and [`DrawPixels`](API-Rendering#raw-pixels) puts your own framebuffer
on it unscaled — the same path a display command uses.

```csharp
new FolderEntry
{
    SlotIndex = slot,
    Render = canvas =>
    {
        // canvas.Width x canvas.Height is the key; nothing is scaled afterwards.
        uint[] pixels = MyTile.Draw(canvas.Width, canvas.Height);
        canvas.DrawPixels(pixels, canvas.Width, canvas.Height);
    },
    OnPress = () => Select(item)
}
```

A slot is composed in this order: background colour, `Image`, `Render`, `Text`.
A few rules:

- The callback runs on every repaint of the folder — after each `EntriesChanged`
  and whenever the device redraws — while the host holds its render lock. Draw
  from data the entry already captured, return quickly, and do not block or
  touch the UI. The canvas is only valid during the call.
- An exception is caught and logged; the slot is shown without your layer.
- Keep `Image` set as well only if you want it drawn underneath; it is not a
  fallback.
- A host older than 1.28.0 does not know the member and ignores it. A plugin
  that has to run there checks [`SdkInfo.Version`](API-Reference#sdkinfo) and
  sets `Image` instead. Build the entry in a method marked
  `[MethodImpl(MethodImplOptions.NoInlining)]`, so the JIT does not resolve
  `Render` on a host whose SDK lacks it.

## FolderLayout

```csharp
public static class FolderLayout
{
    public const int BackSlotIndex = 10;  // 5x3 grid: row 2, col 0
    public const int TotalSlots    = 15;
    public const int Columns       = 5;
}
```

The grid is 5 columns × 3 rows = 15 slots. Slot 10 is reserved for the
host-drawn back button — do not put a `FolderEntry` there; it will be
overdrawn. Slots 0–9 and 11–14 are yours.

These are the values of a 5×3 device and are kept for source compatibility;
three of the supported models are 4×3, where slots 12–14 don't exist. A
provider that fills more than a handful of slots must take its geometry from
[`IPluginHost.FolderGrid`](API-Host-Services#ipluginhost) instead — see
`FolderGridInfo` below.

## FolderGridInfo

```csharp
public sealed record FolderGridInfo(int Columns, int Rows, int BackSlotIndex)
{
    public int TotalSlots => Columns * Rows;
    public int SlotForIndex(int entryIndex);
}
```

Key grid of the device the host is actually driving, read from
`host.FolderGrid`. *(1.22.0)*

| Member | Notes |
|---|---|
| `Columns`, `Rows` | The device's real grid dimensions — 5×3 or 4×3 depending on the model. |
| `BackSlotIndex` | Reserved slot for the host-drawn back button on this device. |
| `TotalSlots` | Addressable slots; entries outside this range are dropped by the host. |
| `SlotForIndex(entryIndex)` | Fills the grid in reading order, skipping the reserved back slot, and stops when the grid is full. Returns the slot index for the *n*-th entry, or `-1` when it does not fit. Use this instead of hand-rolling the skip-the-back-slot loop — every provider written before 1.22.0 did that by hand against a back slot that is no longer a constant. |

## RotaryOverride

```csharp
public sealed class RotaryOverride
{
    public Func<Task>? OnLeft  { get; init; }
    public Func<Task>? OnRight { get; init; }
    public Func<Task>? OnPress { get; init; }
    public string?     Label   { get; init; }                  // 1.31.0
    public Func<AdjustmentValue?>? GetValue { get; init; }     // 1.31.0
}
```

Use when the folder needs the rotary encoders to do something context-specific
— e.g. scroll a long list, dial a value, confirm a selection.

| Member | Notes |
|---|---|
| `OnLeft` / `OnRight` / `OnPress` | Run on a turn or press of that encoder while the folder is open. |
| `Label` | Text the host draws in the encoder's side-strip segment, like a configured dial's label. *(1.31.0)* |
| `GetValue` | Live [`AdjustmentValue`](API-Commands#iadjustmentcommand) the host draws as the standard dial indicator (bar plus value text, under `Label`), like a dial bound to an `IAdjustmentCommand`. Pulled on every strip repaint, outside the render lock. The host repaints after `OnLeft` / `OnRight`; when the value moves for another reason, raise `EntriesChanged`. *(1.31.0)* |

`Label` and `GetValue` only show on devices with side strips (Loupedeck Live,
Loupedeck CT, Razer Stream Controller). Rotary index 0–2 are the left column top
to bottom, 3–5 the right column.

## Side strips inside a folder

*Since SDK 1.31.0.*

While a folder is open it also owns the two side strips. What the host shows
there, per strip:

| The folder… | The strip shows |
|---|---|
| implements `IFolderSideStripProvider` and its session draws | the session's picture |
| sets `Label` / `GetValue` on the strip's encoders | the host's dial indicators |
| does neither | black, as before 1.31.0 |

The two can be mixed: a session whose `RenderStrip` returns `false` hands the
strip back to the host, which composes it from segments.

### IFolderSideStripProvider

```csharp
public interface IFolderSideStripProvider
{
    ISideStripSession? CreateSideStripSession(SideStripContext context);
}
```

Implement it on the folder provider itself. The returned object is a regular
[`ISideStripSession`](Advanced-Side-Strips#isidestripsession), so everything a
[side-strip provider](Advanced-Side-Strips) can do works inside the folder:

| Capability | Inside a folder |
|---|---|
| `RenderStrip` | Draws the whole 60×270 strip. Return `false` to let the host compose it from segments. |
| [`ISegmentStripSession`](Advanced-Side-Strips#segment-override-segmented-mode) | `RenderSegment` draws single segments; a declined segment shows that encoder's `Label` / `GetValue`. |
| [`IAnimatedSideStripSession`](Advanced-Side-Strips#animated-strips-scheduler-driven) | Driven by the host's animation scheduler. |
| `StripChanged` | Repaints the strip. |
| `OnStripTapped` / `OnStripSwiped` | Receive taps and vertical swipes on the strip. |

Differences from a strip outside a folder:

- **The context describes the folder's encoders.** `SideStripContext.Rotaries`
  carries `Label` and `GetValue` from `RotaryOverrides`; the command strings are
  empty. `RequestNextPage` / `RequestPreviousPage` do nothing — rotary pages are
  frozen while a folder is open, and a swipe never pages them.
- **One session per visible folder.** The host asks when the folder becomes the
  one on screen (opened, or returned to from a sub-folder) and disposes the
  session when another folder covers it, when it closes, and when something else
  takes the strips over (device off, screensaver, full-display renderer,
  exclusive mode). It asks again when the folder is shown after a takeover.
  Return `null` to leave a side to the host.
- **The window is not affected.** The strips are drawn on the device; the
  LoupixDeck window keeps showing the page.

```csharp
internal sealed class MixerFolder(Mixer mixer) : FolderProviderBase, IFolderSideStripProvider
{
    public override string Title => "Mixer";

    public override IReadOnlyList<FolderEntry> BuildEntries() => …;

    public override IReadOnlyDictionary<int, RotaryOverride> RotaryOverrides =>
        mixer.Channels.Take(6).Select((ch, i) => (ch, i)).ToDictionary(
            x => x.i,
            x => new RotaryOverride
            {
                Label    = x.ch.Name,
                GetValue = () => new AdjustmentValue(x.ch.Level, $"{x.ch.Level:P0}"),
                OnLeft   = () => x.ch.NudgeAsync(-0.02),
                OnRight  = () => x.ch.NudgeAsync(+0.02),
            });

    // Optional: draw the strips yourself instead of the host's indicators.
    public ISideStripSession? CreateSideStripSession(SideStripContext context) =>
        new MeterStripSession(mixer, context);
}
```

A host older than 1.31.0 never calls `CreateSideStripSession` and ignores
`Label` / `GetValue`; the folder works there with blank strips.

## PluginColor

```csharp
public readonly record struct PluginColor(byte R, byte G, byte B, byte A = 255)
{
    public static PluginColor Black { get; }
    public static PluginColor White { get; }
    public static PluginColor FromRgb(byte r, byte g, byte b);
}
```

Plain RGBA. The SDK is UI-framework-agnostic, so it does not expose Avalonia
or SkiaSharp color types — the host converts as needed.

## Example: scene picker

```csharp
internal sealed class ScenePickerFolder(Func<IPluginHost> hostAccessor) : FolderProviderBase
{
    private List<string> _scenes = [];

    public override string Title => "Scenes";

    public override void OnEnter()
    {
        ObsClient.ScenesChanged += OnScenesChanged;
        _ = RefreshAsync();
    }

    public override void OnExit() => ObsClient.ScenesChanged -= OnScenesChanged;

    private void OnScenesChanged() => _ = RefreshAsync();

    private async Task RefreshAsync()
    {
        _scenes = await ObsClient.GetScenesAsync();
        RaiseEntriesChanged();
    }

    public override IReadOnlyList<FolderEntry> BuildEntries()
    {
        FolderGridInfo grid = hostAccessor().FolderGrid;
        var entries = new List<FolderEntry>();
        for (int i = 0; i < _scenes.Count; i++)
        {
            int slot = grid.SlotForIndex(i);
            if (slot < 0) break;          // grid full
            string scene = _scenes[i];
            entries.Add(new FolderEntry
            {
                SlotIndex = slot,
                Text      = scene,
                BackColor = PluginColor.FromRgb(40, 40, 80),
                OnPress   = () => ObsClient.SwitchSceneAsync(scene)
            });
        }
        return entries;
    }
}
```
