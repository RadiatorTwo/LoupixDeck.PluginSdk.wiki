# Exclusive Mode

*Exclusive mode* is a device takeover. While a provider is active the host
suppresses the normal page mappings, freezes folder navigation, and routes the
hardware input of the active device to the provider. Use it for things that own
the device for a while: a telemetry HUD, a game overlay, a screensaver, or
streaming a video to the screen.

The takeover does not have to cover the whole device. Since SDK 1.19.0 a provider
declares which control categories it overrides through
[`Scope`](#selective-control-override-scope); everything it does not claim keeps
running the user's normal assignments.

It differs from a [folder](Advanced-Folders): a folder is a navigable sub-view
that coexists with the normal UI; an exclusive provider takes the controls it
claimed over until it is released.

A plugin enters exclusive mode through the [host bridge](API-Host-Services#ipluginhost):

```csharp
if (host.RequestExclusiveMode(myProvider))   // false if another provider already owns the device
{
    // we now own the device until ReleaseExclusiveMode(myProvider)
}
```

and leaves it with `host.ReleaseExclusiveMode(myProvider)`. `host.IsInExclusiveMode`
reports whether *any* provider is currently active. There is a single owner — the
host never steals an active provider's slot.

## IExclusiveModeProvider

```csharp
public interface IExclusiveModeProvider
{
    string Title { get; }

    void OnEnter();
    void OnExit();

    IReadOnlyList<FolderEntry> BuildTouchEntries();

    void OnSimpleButtonPressed(int index);
    void OnTouchPressed(int slotIndex);
    void OnRotaryPressed(int index);
    void OnRotated(int index, int delta);

    event EventHandler EntriesChanged;

    // Optional — default-implemented, so existing plugins need no changes:
    ExclusiveControlScope Scope => ExclusiveControlScope.All;   // 1.19.0
    ExclusiveRenderMode RenderMode => ExclusiveRenderMode.FullScreen;
    int SingleTileSlot => 0;
    bool RenderWheel(IRenderCanvas canvas) => false;            // 1.32.0
    bool WheelFollowsRotaryScope => true;                       // 1.32.0
    bool OnWheelTouch(WheelTouch touch) => false;               // 1.32.0
    bool OnWheelSwiped(WheelSwipeDirection direction) => false; // 1.32.0
}
```

| Member | Notes |
|---|---|
| `Title` | Shown by the host (status overlay). |
| `OnEnter()` | Called once when the host accepts the request. Subscribe to data sources here. |
| `OnExit()` | Called once when released (manually or at shutdown). **Unsubscribe everything from `OnEnter`.** |
| `BuildTouchEntries()` | Current touch-slot content (same [`FolderEntry`](Advanced-Folders#folderentry) type as folders). Slots you don't return are cleared to black; slots outside your `Scope` are ignored and keep their normal page content. Only the display fields are used: `OnPress` and `OpensFolder` are ignored, and a tap arrives through `OnTouchPressed` instead. Keep it cheap and side-effect-free — the host calls it on every redraw. |
| `OnSimpleButtonPressed` / `OnTouchPressed` / `OnRotaryPressed` / `OnRotated` | Raw hardware input while you own the control. Only raised for categories in your `Scope`. `OnTouchPressed` is the only way a slot tap reaches you; dispatch on `slotIndex` (e.g. for an exit button), because the entry's `OnPress` never runs here. Indices are zero-based; `delta` is positive for clockwise/right, negative for counter-clockwise/left. |
| `EntriesChanged` | Raise to tell the host the displayed data changed and the slots must be redrawn. Signature is `EventHandler` — invoke it as `EntriesChanged?.Invoke(this, EventArgs.Empty)`. |
| `Scope` | Which control categories you override. See below. Defaults to `All`. *(1.19.0)* |
| `RenderMode` | How the host pushes your frames to the device. See below. Defaults to `FullScreen`. |
| `SingleTileSlot` | Target slot for `SingleTile` mode only; ignored otherwise. Defaults to 0. |
| `RenderWheel` | Draws the Loupedeck CT's wheel screen while you are active; `false` (the default) leaves it to the page. See [Wheel](Advanced-Wheel#in-exclusive-mode). *(1.32.0)* |
| `WheelFollowsRotaryScope` | Whether `RotaryTurn` / `RotaryPress` include the CT wheel. `true` (the default) keeps the old behaviour; `false` makes them cover the side dials only. See [The CT wheel](#the-ct-wheel). *(1.32.0)* |
| `OnWheelTouch` / `OnWheelSwiped` | Raw touches and swipes on the Loupedeck CT's wheel screen while you own the wheel's press. `true` claims the touch, so no `OnRotaryPressed(6)` follows. `false` (the default) keeps the tap-as-press. See [Wheel](Advanced-Wheel#in-exclusive-mode). *(1.32.0)* |

The touch grid is the device's standard 5×3 layout (15 slots, see
[`FolderLayout`](Advanced-Folders#folderlayout)). Unlike folders, exclusive mode
has **no reserved back-button slot** — all 15 slots are yours.

## Selective control override (`Scope`)

*Since SDK 1.19.0.*

Claiming more of the device than you need costs the user their dial assignments,
their hardware buttons and their side strips for as long as you are active.
`ExclusiveControlScope` declares exactly what you take; the host keeps routing and
rendering everything else normally.

```csharp
[Flags]
public enum ExclusiveControlScope
{
    None          = 0,
    TouchButtons  = 1 << 0,  // centre grid: taps + slot rendering (the main display area)
    SideDisplays  = 1 << 1,  // left/right strips: rendering + strip taps and swipes
    RotaryTurn    = 1 << 2,
    RotaryPress   = 1 << 3,
    SimpleButtons = 1 << 4,  // hardware (LED) buttons
    Wheel         = 1 << 5,  // Loupedeck CT wheel: turn, press, swipes, mode menu (1.32.0)
    All = TouchButtons | SideDisplays | RotaryTurn | RotaryPress | SimpleButtons
}
```

Each flag covers that control's **input and its rendering**. The default is `All`,
the whole-device takeover exclusive mode always performed — a provider that says
nothing behaves exactly as before. Supported devices have no separate "main
display" surface: the main display area *is* the touch-button grid, covered by
`TouchButtons`. `SideDisplays` is a no-op on devices without side strips.

What "not claimed" means concretely:

| Left out of the scope | Keeps working |
| --- | --- |
| `TouchButtons` | The user's touch page renders and its commands run on tap; page-transition animations keep playing. |
| `SideDisplays` | Strip labels, free-draw canvases and [plugin-override strips](Advanced-Side-Strips) keep rendering and animating; strip taps and swipe-paging keep working. |
| `RotaryTurn` / `RotaryPress` | The dial's configured commands run as usual. |
| `SimpleButtons` | The hardware buttons run their assigned commands, including their LED state machine. |
| `Wheel` | See [The CT wheel](#the-ct-wheel): without the flag the wheel still follows `RotaryTurn` / `RotaryPress`, unless you opt out. |

A grid-only HUD that leaves the dials and the strips to the user:

```csharp
public ExclusiveControlScope Scope => ExclusiveControlScope.TouchButtons;
```

`BuildTouchEntries()` is filtered against the scope: grid slots need
`TouchButtons`, the two side-strip slots need `SideDisplays`. Entries for slots
you don't own are ignored, and those slots keep their normal content instead of
being cleared to black.

### The CT wheel

*Since SDK 1.32.0.*

The Loupedeck CT's centre wheel is rotary index 6. Before 1.32.0 it had no flag of
its own: `RotaryTurn` and `RotaryPress` covered it together with the six side
dials. Two additions let you claim one without the other:

- **`ExclusiveControlScope.Wheel`** claims the wheel: its turns reach `OnRotated(6, delta)`,
  its press reaches `OnRotaryPressed(6)`, and its swipes (workspace switch, mode
  menu) are blocked. Its touches and swipes reach
  [`OnWheelTouch` / `OnWheelSwiped`](Advanced-Wheel#in-exclusive-mode). It works regardless of the rotary flags.
- **`WheelFollowsRotaryScope`** decides whether `RotaryTurn` / `RotaryPress` still
  include the wheel. The default `true` keeps the old behaviour; return `false`
  to make the rotary flags cover the side dials only.

| `Scope` | `WheelFollowsRotaryScope` | Side dials | Wheel |
| --- | --- | --- | --- |
| `All` (default) | `true` (default) | Yours | Yours |
| `RotaryTurn \| RotaryPress` | `true` | Yours | Yours |
| `RotaryTurn \| RotaryPress` | `false` | Yours | The page's |
| `Wheel` | either | The page's | Yours |
| `RotaryTurn \| RotaryPress \| Wheel` | either | Yours | Yours |

The wheel takes turn and press together: a scope with `Wheel` owns both, and
without it each rotary flag decides for its own category. `All` keeps its value
and has no `Wheel` bit; it takes the wheel through the rotary flags, so a
provider that declares nothing behaves as before.

A wheel-only takeover:

```csharp
public ExclusiveControlScope Scope => ExclusiveControlScope.Wheel;
```

Side dials only, leaving the wheel to the user's page:

```csharp
public ExclusiveControlScope Scope =>
    ExclusiveControlScope.RotaryTurn | ExclusiveControlScope.RotaryPress;
public bool WheelFollowsRotaryScope => false;
```

The flag covers the wheel's input. Its screen is drawn through
[`RenderWheel`](Advanced-Wheel#in-exclusive-mode), which is independent of
`Scope`; returning `false` there leaves the page's wheel content on screen, even
while you own the input. Both have no effect on devices without a wheel.

A host older than 1.32.0 ignores both: the `Wheel` bit claims nothing, and
`RotaryTurn` / `RotaryPress` always include the wheel. Check
[`SdkInfo.Version`](API-Reference#sdkinfo) if your provider depends on them.

### Changing the scope at runtime

The host re-reads `Scope` on every input and every redraw and never caches it, so
a provider can change what it overrides when its mode or state changes. Input
routing follows the new value immediately; raise `EntriesChanged` to force the
repaint:

```csharp
private ExclusiveControlScope _scope = ExclusiveControlScope.TouchButtons;
public ExclusiveControlScope Scope => _scope;

public void EnterDialEditMode()
{
    _scope = ExclusiveControlScope.TouchButtons | ExclusiveControlScope.RotaryTurn;
    EntriesChanged?.Invoke(this, EventArgs.Empty);   // repaint under the new scope
}
```

Keep the getter cheap and non-throwing — it sits on the input path, and the host
falls back to `All` if it throws. Note that `Scope` does not change **who owns**
exclusive mode: there is still exactly one provider at a time, and a narrow scope
does not let a second plugin claim the rest.

## ExclusiveRenderMode

The device is bottlenecked by the serial transfer, not by drawing: a full
480×270 screen is ~259 KB on the wire, and a `DRAW` (display refresh) costs
almost nothing next to that. So the lever for higher frame rates is **sending
fewer / smaller framebuffers**. `RenderMode` picks the strategy:

```csharp
public enum ExclusiveRenderMode
{
    FullScreen,  // 0 — composite all slots, one full-screen blit + DRAW
    Grid,        // 1 — every slot as its own 90x90 tile, no DRAW
    DirtyTiles,  // 2 — only the tiles whose content changed, no DRAW
    SingleTile,  // 3 — one slot (SingleTileSlot), no DRAW
    None         // 4 — the host pushes nothing at all (1.21.0)
}
```

| Mode | What the host sends per frame | Best for |
|---|---|---|
| `FullScreen` *(default)* | One composited 480×270 framebuffer + a `DRAW` refresh. Safe and simple. | Low-frequency, whole-screen content — a **screensaver**, a static splash. |
| `Grid` | All 15 slots as individual 90×90 framebuffers, no `DRAW`. | Full-grid content that changes a lot every frame. |
| `DirtyTiles` | Only the slots whose **visible content changed** since the last frame, no `DRAW`. | Per-tile **live data** where just a few slots move each frame — telemetry HUDs, dashboards. |
| `SingleTile` | One 90×90 slot (`SingleTileSlot`), no `DRAW`. | Streaming a GIF/video onto a single button. |
| `None` *(1.21.0)* | Nothing. The host suppresses the page and routes input to you, but writes no pixels. | Takeovers whose pixels come from somewhere else, and input-only captures. |

Rough throughput on a Loupedeck Live S (≈115 kbit serial): a single 90×90 tile
reaches several hundred fps, while a full-screen blit tops out around ~44 fps.
`DirtyTiles` gets you close to the single-tile number whenever only a handful of
slots actually change.

### None: input without pixels

Every other mode composites your `BuildTouchEntries()` result over the display —
so a provider that returns no entries blanks the whole panel. `None` is the way
out: the host keeps the page suppressed and keeps routing hardware input to you,
but sends no framebuffer, and whatever was last drawn stays on screen. The
in-host display test uses it while it pushes its own test patterns.

`BuildTouchEntries()` is still called each redraw and its result discarded, so
return an empty list. `None` is not a route to raw pixels for a plugin: the SDK
exposes framebuffer streaming only through the
[full-display renderer](Advanced-Full-Display-Renderer), which owns the display
itself and cannot run alongside exclusive mode.

`RenderMode` and `SingleTileSlot` are read **per frame**, so you can switch
strategy at runtime — e.g. `Grid` on entry, `DirtyTiles` once the view is steady.

### How DirtyTiles decides what changed

The host compares each slot's **visible signature** between frames — the
[`FolderEntry`](Advanced-Folders#folderentry)'s `Text`, `BackColor`, `TextColor`,
`TextSize`, `Bold`, and a hash of `Image`. If the signature is identical, the tile
is skipped (no serial write at all). Two consequences for your
`BuildTouchEntries()`:

- **Quantize values you don't want to redraw.** Formatting a speed as
  `"{x:F0}"` means the tile only re-sends when the integer changes, not on every
  sub-unit jitter.
- **Anything that should animate must actually change a visible field.** A blink,
  for example, has to toggle a color (not rely on wall-clock time alone), or the
  host will see an identical signature and skip the redraw.

The cache resets automatically when the provider changes or re-enters, so the
first frame always repaints every slot.

## Example: a minimal HUD

```csharp
public sealed class SpeedHud : IExclusiveModeProvider
{
    private readonly IPluginHost _host;
    private int _speed;

    public SpeedHud(IPluginHost host) => _host = host;

    public string Title => "Speed HUD";

    // Only the grid is ours — dials, buttons and side strips stay the user's.
    public ExclusiveControlScope Scope => ExclusiveControlScope.TouchButtons;

    // Only a couple of tiles move each frame → DirtyTiles.
    public ExclusiveRenderMode RenderMode => ExclusiveRenderMode.DirtyTiles;

    public event EventHandler? EntriesChanged;

    public void Update(int speed)        // called by your data source
    {
        _speed = speed;
        EntriesChanged?.Invoke(this, EventArgs.Empty);   // ask the host to redraw
    }

    public IReadOnlyList<FolderEntry> BuildTouchEntries() => new[]
    {
        new FolderEntry { SlotIndex = 0, Text = "EXIT", BackColor = PluginColor.FromRgb(0x80, 0x10, 0x10), Bold = true },
        new FolderEntry { SlotIndex = 1, Text = $"{_speed:F0}\nkm/h", TextSize = 22, Bold = true },
    };

    public void OnEnter() { }
    public void OnExit()  { }

    // Slot 0 is the exit. The other three callbacks are never raised under this
    // scope — those controls still run the user's own assignments.
    public void OnTouchPressed(int slotIndex)    { if (slotIndex == 0) _host.ReleaseExclusiveMode(this); }
    public void OnSimpleButtonPressed(int index) { }
    public void OnRotaryPressed(int index) { }
    public void OnRotated(int index, int delta) { }
}
```

## A few rules baked into this design

- **Single owner.** `RequestExclusiveMode` returns `false` if another provider is
  already active — handle that instead of assuming success. The host calls
  `OnEnter()` before it returns `true`.
- **Always provide an exit.** The user can only leave via something you wire up on
  a control you actually own (a slot/button that calls `ReleaseExclusiveMode`) or a
  host-level toggle — a control outside your `Scope` runs the user's command, not
  your exit. `ReleaseExclusiveMode(provider)` is a no-op unless `provider` matches
  the active owner; releasing calls `OnExit()` and restores the normal page.
- **Claim the least you need.** A narrow `Scope` leaves the rest of the device
  usable, which is what a user expects from a HUD that only fills the grid.
- **Pick the cheapest mode that looks right.** `DirtyTiles` for live dashboards,
  `FullScreen` or `Grid` for a screensaver, `SingleTile` for one-button media.

## Next steps

- [Folder Navigation](Advanced-Folders) — the coexisting, navigable alternative when
  you don't need a full takeover.
- [Host Services](API-Host-Services#ipluginhost) — the `RequestExclusiveMode` /
  `ReleaseExclusiveMode` / `IsInExclusiveMode` bridge members.
