# Screensaver

*Since SDK 1.20.0.*

The host has an idle screensaver: after the device has been untouched for the
configured timeout it fills the whole display, and the first input afterwards
stops it and repaints the active page. Out of the box that content is a video or
GIF decoded through `ffmpeg`. A plugin can supply it instead by contributing an
`IScreensaverProvider`, which the user selects in `Settings → Screensaver` by
switching the **Source** from *Video* to *Plugin*.

The frames come from an ordinary
[`IFullDisplayRenderer`](Advanced-Full-Display-Renderer#ifulldisplayrenderer) —
same host-owned BGRA buffer, same `FullDisplayFrameResult` dirty key, same
animation scheduler. Two things differ from
[`RequestFullDisplayRenderer`](Advanced-Full-Display-Renderer#requesting-the-display):

- **The host owns the lifetime.** There is no session handle and nothing to
  release; the idle timer starts the renderer and the next input stops it.
- **No `ffmpeg`.** The external decoder is only involved on the video path.

## Contributing a provider

```csharp
public override IEnumerable<IScreensaverProvider> GetScreensaverProviders() =>
    [new ClockScreensaver()];
```

Collected once after `Initialize`, alongside `GetCommands()`. The host rebuilds
its provider list whenever plugins are enabled, disabled, installed or removed.

## IScreensaverProvider

| Member | Purpose |
| --- | --- |
| `string Id` | Stable, unique id persisted in the host config. Use `"{pluginId}.{name}"`. |
| `string Title` | Label shown in the settings picker. |
| `IFullDisplayRenderer CreateRenderer()` | Creates a fresh renderer for one screensaver run. Return `null` to decline. |

The provider itself is a stateless descriptor + factory: `CreateRenderer()` is
called each time the screensaver starts, and the host drops the instance after
`OnStop()`. Keep per-run state in the renderer, not in the provider.

Only the `Id` is stored in the config. A config naming a plugin that is no longer
installed simply means "no screensaver" — the host logs it and leaves the normal
page on screen.

## Example

```csharp
public sealed class ClockScreensaver : IScreensaverProvider
{
    public string Id => "com.example.demo.clock";
    public string Title => "Clock";
    public IFullDisplayRenderer CreateRenderer() => new ClockRenderer();
}

public sealed class ClockRenderer : IFullDisplayRenderer
{
    private FullDisplaySurface _surface;
    private long _lastSecond = -1;

    public int TargetFps => 5;         // a clock does not need 30
    public bool IsActive => true;

    public void OnStart(FullDisplaySurface surface) => _surface = surface;
    public void OnStop() { }

    public FullDisplayFrameResult RenderFrame(byte[] buffer, in FullDisplayFrameContext frame)
    {
        var second = (long)frame.Elapsed.TotalSeconds;
        if (second == _lastSecond)
            return FullDisplayFrameResult.Skip();   // nothing changed — no device push

        _lastSecond = second;
        FillYourFrame(buffer, _surface);            // write Stride * Height bytes
        return FullDisplayFrameResult.Frame(second);
    }
}
```

Write exactly `Stride * Height` bytes and never read `buffer.Length` — the buffer
is pooled and may be larger.

## Host behavior worth knowing

- **Rate.** `TargetFps` wins. The FPS value in the screensaver settings is only
  the fallback for a renderer that leaves `TargetFps` at 0. The host raises its
  global animation cap for the duration of the run and restores it afterwards.
- **Ending.** Returning `FullDisplayFrameResult.Final(n)` pushes that last frame
  and then **ends the screensaver** — the device returns to the active page,
  exactly like a video clip that is not set to loop. Use `Skip()` for "nothing
  changed"; `Final` means "I am done".
- **Waking.** Any device input stops the screensaver and is consumed by the wake
  — the button or dial action does not also run.
- **Priority.** The screensaver is the lowest-priority display owner. It does not
  start while exclusive mode, a full-display renderer or folder navigation is
  active, and a full-display takeover started later pre-empts it.
- **Device off / unload.** Switching the device off stops it; disabling,
  reloading or removing the providing plugin stops it too, and `OnStop()` is
  called in every case before the plugin's assembly is unloaded.
- **Threading.** `CreateRenderer`, `OnStart`, `RenderFrame` and `OnStop` all run
  off the UI thread. `RenderFrame` must be fast and non-blocking — do decoding or
  network work asynchronously and copy the freshest frame here.

## When you only need to know one thing

Implement `IScreensaverProvider`, return an `IFullDisplayRenderer` from
`CreateRenderer()`, and let the host do the rest — it decides when the screensaver
runs, and it stops your renderer for you.
