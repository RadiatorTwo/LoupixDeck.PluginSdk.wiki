# Host Services

`IPluginHost` is the only sanctioned bridge from a plugin back into the
LoupixDeck core. The host hands an instance to the plugin in `Initialize` and
exposes everything a plugin needs through it.

## IPluginHost

```csharp
public interface IPluginHost
{
    IPluginLogger   Logger          { get; }
    IPluginSettings Settings        { get; }
    DeviceInfo?     ActiveDevice    { get; }
    string          CurrentLanguage { get; }

    string Tr(string english);

    void RequestButtonRefresh(string commandName);
    void ExecuteCommand(string command);
    void ExecuteCommand(string name, IReadOnlyList<string> parameters);
    void OpenFolder(IFolderProvider provider);

    bool OpenBrowser(string url);
    void OverlayTouchText(int slot, string text, TimeSpan duration);
    int  GetTouchSlotForRotary(int rotaryIndex);

    bool RequestExclusiveMode(IExclusiveModeProvider provider);
    void ReleaseExclusiveMode(IExclusiveModeProvider provider);
    bool IsInExclusiveMode { get; }

    IFullDisplayRenderSession? RequestFullDisplayRenderer(IFullDisplayRenderer renderer);

    IReadOnlyList<string> GetButtonStates(string commandName);
    string?               GetActiveButtonState(string commandName);
    bool                  SetActiveButtonState(string commandName, string stateNameOrId);
    void                  RefreshButtonStates(string commandName);

    void SetAvailable(bool available);
    void RequestMenuRefresh();
    void RequestSettingsRefresh();

    bool Vibrate(HapticPattern pattern);

    IPluginInput Input { get; }

    FolderGridInfo FolderGrid { get; }
}
```

| Member | Notes |
|---|---|
| `Logger` | Log sink scoped to this plugin — output is tagged with the plugin's `Id`. See [IPluginLogger](#ipluginlogger). |
| `Settings` | Per-plugin JSON-backed key/value store under `plugins/<plugin-id>/settings.json`. See [IPluginSettings](#ipluginsettings). |
| `ActiveDevice` | Currently driven device, or `null` if none. Mirrored on `CommandContext.Device`. |
| `CurrentLanguage` | The active UI language code, e.g. `"en"` or `"de"`. The user can switch it while the plugin runs, so read it when you need it. *(1.24.0)* |
| `Tr(english)` | Translates text the plugin builds at runtime against its own [translation files](#translating-runtime-text). Falls back to the plugin's English file, the host catalog, and finally `english` itself, so it never returns blank. Safe from any thread. *(1.24.0)* |
| `RequestButtonRefresh(commandName)` | Asks the host to re-render everything bound to `commandName`: every touch button, and since 1.25.0 every [dial indicator](API-Commands#iadjustmentcommand) on a side strip. Use after data backing an `IDisplayCommand` or an `IAdjustmentCommand` changes via push, so the user sees the new value immediately instead of at the next poll tick. |
| `ExecuteCommand(command)` | Runs a command string through the host's command pipeline (`Plugin.Command(arg1,arg2)` syntax). Enables chaining across plugin boundaries — e.g. an action that triggers another plugin's command. The string has no quoting or escaping, so pass a value that comes from the user or another application through the overload below. |
| `ExecuteCommand(name, parameters)` | Runs the command `name` with these parameter values. Nothing is parsed: each value reaches `CommandContext.Parameters` exactly, including `,`, `(`, `)`, `&&`, edge spaces and line breaks; `null` arrives as `""`. Throws `MissingMethodException` on an older host. *(1.38.0)* |
| `OpenFolder(provider)` | Pushes a [folder navigation view](Advanced-Folders) onto the touch screen. The host calls `provider.OnEnter()` and starts rendering from `provider.BuildEntries()`. |
| `OpenBrowser(url)` | Opens `url` in the user's default browser. Returns `true` when the launch was dispatched. The host abstracts OS specifics (Windows: shell-execute, Linux: `xdg-open`) so OAuth and similar flows don't need per-plugin platform branches. |
| `OverlayTouchText(slot, text, duration)` | Temporarily paints `text` on the touch slot at `slot`, restoring the slot's normal content after `duration`. A later call on the same slot supersedes any pending restore — use it for transient feedback like a volume change or playback skip without dedicating a button. Fires and forgets; the host does the timing. |
| `GetTouchSlotForRotary(rotaryIndex)` | Returns the touch slot that visually sits next to the rotary encoder at `rotaryIndex`, or `-1` if the active device has no such neighbour. Pair with `OverlayTouchText` to flash a value (e.g. `"75 %"`) on the slot adjacent to the rotary that fired the command, without hard-coding per-device geometry. |
| `RequestExclusiveMode(provider)` | Asks the host to hand the active device to `provider` for a [device takeover](Advanced-Exclusive-Mode). Returns `false` if another provider already owns the device (the host never steals); on success it calls `provider.OnEnter()` before returning `true`. The provider decides how much of the device it takes via [`Scope`](Advanced-Exclusive-Mode#selective-control-override-scope) — a narrow scope still means single ownership. |
| `ReleaseExclusiveMode(provider)` | Releases exclusive mode. A no-op unless `provider` is the current owner; on a match the host calls `provider.OnExit()` and restores the normal page. |
| `IsInExclusiveMode` | `true` while *any* provider currently owns the active device. |
| `RequestFullDisplayRenderer(renderer)` | Takes the **whole display** over and streams raw BGRA frames from your [`IFullDisplayRenderer`](Advanced-Full-Display-Renderer) on the host's animation scheduler. Returns the ownership session, or `null` when another renderer or exclusive mode already owns the display, there is no active device, or `OnStart` threw. Release it in `Shutdown()`. *(1.18.0)* |
| `GetButtonStates(commandName)` | State names of the first [stateful button](#driving-a-stateful-button-from-outside) bound to `commandName`, in list order; empty when there is none. *(1.14.0)* |
| `GetActiveButtonState(commandName)` | The active state's name for that button, or `null` when no such button exists. *(1.14.0)* |
| `SetActiveButtonState(commandName, stateNameOrId)` | Sets the active state — by name (case-insensitive) or id — on **every** stateful button bound to `commandName`. Returns `true` when a button was updated. *(1.14.0)* |
| `RefreshButtonStates(commandName)` | Asks the host to call [`IButtonStateCommand.GetButtonState`](Advanced-Command-States#a-state-per-button) for every button bound to `commandName` — each with its own parameters — and show the state it reports. Call it when the data behind the states changed; nothing is polled. Runs off the calling thread; safe from any thread. *(1.34.0)* |
| `SetAvailable(available)` | Tells the host whether the plugin can do its work right now — typically whether it is connected to the application it controls. While unavailable, every touch button bound to one of the plugin's commands is drawn dimmed with a "disconnected" symbol; it keeps its content and still executes. Available until the plugin says otherwise; the mark is cleared on unload. Safe from any thread, repeating the current value does nothing. See [Reporting that the plugin is unavailable](#reporting-that-the-plugin-is-unavailable). Throws `MissingMethodException` on an older host. *(1.36.0)* |
| `RequestMenuRefresh()` | Asks the host to rebuild the menus it built from the plugin's [`IMenuContributor.GetMenuNodes`](Advanced-Menus#refreshing-the-menu), because what they list changed. The host calls `GetMenuNodes` again off the calling thread and keeps the user's selection in the command list. Calls in quick succession are merged into one rebuild. Safe from any thread. Throws `MissingMethodException` on an older host. *(1.36.0)* |
| `RequestSettingsRefresh()` | Asks the host to rebuild the plugin's [settings page](Advanced-Settings-Page#keeping-the-page-current) from `SettingsSchema` and `SettingsActions`, because what they show changed while it may be open. The host rebuilds only an open page without unsaved edits and no button still running. Calls in quick succession are merged into one rebuild. Safe from any thread. Throws `MissingMethodException` on an older host. *(1.39.0)* |
| `Vibrate(pattern)` | Plays a [`HapticPattern`](#haptic-feedback) on the device's haptic motor. During a button-triggered command the device the button is on vibrates; a call from the plugin's own thread vibrates the device that enabled the plugin. Returns `false` when that device has no motor or no device is connected. Does not block; safe from any thread. Throws `MissingMethodException` on an older host. *(1.38.0)* |
| `Input` | Keyboard and mouse output through the host's input path, the same backend macros use. See [Keyboard and mouse input](#keyboard-and-mouse-input). Reading it throws `MissingMethodException` on an older host. *(1.39.0)* |
| `FolderGrid` | Key grid of the active device, as [`FolderGridInfo`](Advanced-Folders#foldergridinfo). Use this instead of the `FolderLayout` constants when a folder provider must address more than a handful of slots — three of the supported device models are 4×3, not 5×3. *(1.22.0)* |

Keep the `IPluginHost` you received in `Initialize` for the plugin's lifetime —
do not try to access host services from a static field or before `Initialize`
runs.

### Reporting that the plugin is unavailable

A plugin that talks to another application (OBS, a smart-home bridge, a game)
should tell the user when that application is gone instead of leaving buttons
that silently do nothing. Report the connection state with `SetAvailable`; the
host dims every touch button bound to one of the plugin's commands and adds a
"disconnected" symbol in the bottom-right corner.

```csharp
public override void Initialize(IPluginHost host)
{
    _host = host;
    _client.ConnectionChanged += ReportAvailability;
    ReportAvailability(false);   // not connected yet
    _client.Connect();
}

private void ReportAvailability(bool connected)
{
    try
    {
        _host?.SetAvailable(connected);
    }
    catch (MissingMethodException)
    {
        // Host older than SDK 1.36: the buttons stay unmarked.
    }
}
```

- Calling it from `Initialize` is fine: the host applies the mark once the
  plugin's commands are registered.
- Only touch buttons are marked. The button editor shows the button unmarked.
- The mark covers every command the plugin returns from `GetCommands`, including
  plain actions without states.

### Flashing a value on the rotary's neighbour slot

The combination of [`CommandContext.SourceIndex`](API-Commands#commandcontext),
`GetTouchSlotForRotary`, and `OverlayTouchText` is the canonical way to show
transient feedback (volume, brightness, zoom level) next to the rotary the user
just turned, without dedicating a touch button to it:

```csharp
public Task Execute(CommandContext ctx)
{
    var newValue = AdjustValue(ctx);

    if (ctx.SourceIndex is int rotaryIdx)
    {
        var slot = ctx.Host.GetTouchSlotForRotary(rotaryIdx);
        if (slot >= 0)
            ctx.Host.OverlayTouchText(slot, $"{newValue} %", TimeSpan.FromSeconds(1.5));
    }
    return Task.CompletedTask;
}
```

### Haptic feedback

`Vibrate` lets the user feel which action ran, for example when a long press does
something else than a tap and the finger covers the button:

```csharp
// The stopwatch's reset command, which the user puts on a long press.
public Task Execute(CommandContext ctx)
{
    ResetStopwatch();
    ctx.Host.Vibrate(HapticPattern.DoubleClick);
    return Task.CompletedTask;
}
```

| `HapticPattern` | Effect |
|---|---|
| `Click` | One strong click. Good default to confirm an action. |
| `SoftClick` | One soft click, for frequent or minor feedback. |
| `SharpClick` | One short, sharp click. |
| `DoubleClick` | Two quick clicks. |
| `TripleClick` | Three quick clicks. |
| `Buzz` | A short, strong buzz. |
| `Alert` | An alert of about 750 ms, e.g. a timer that runs out. |
| `LongAlert` | An alert of about one second. |
| `RampUp` | A vibration that grows stronger. |
| `RampDown` | A vibration that fades out. |

A few rules:

- The host maps each value to an effect of the device's motor; a plugin never
  sends raw effect ids.
- The host's own touch vibration still plays on touch start, independently of
  this call. When the user lifts the finger from a touch button with vibration
  enabled, the host stops a running effect, so a long `Alert` started during a
  press can be cut short.
- The call ignores the user's vibration settings for touches. Offer a plugin
  setting if users may want to turn your feedback off.
- For an alarm, call `Vibrate` several times with a pause between the calls.
- Check `Vibrate`'s result instead of the device model: `false` means the device
  cannot vibrate.

### Keyboard and mouse input

`Input` sends keys, text and wheel turns to the focused application through the
host's own input path: uinput on Linux, SendInput or the Interception driver on
Windows (whichever the user chose for macros), Quartz events on macOS. The plugin
needs no platform code and no permissions of its own.

```csharp
public Task Execute(CommandContext ctx)
{
    if (!ctx.Host.Input.SendKeyCombination("Ctrl+Shift+T"))
        ctx.Host.Logger.Warn("Keyboard input is not available.");
    return Task.CompletedTask;
}
```

| `IPluginInput` member | Effect |
|---|---|
| `SendKeyCombination(combination)` | Presses the keys in order and releases them in reverse order. Separate keys with `+`; the plus key itself is `"Ctrl++"`. |
| `SendText(text)` | Types the text character by character. |
| `KeyDown(key)` / `KeyUp(key)` | Holds a key until the matching `KeyUp`. |
| `Scroll(clicks, horizontal = false)` | Turns the wheel by `clicks` detents; positive is up. The host has no horizontal wheel yet, so `horizontal: true` returns `false`. |

A few rules:

- Key names are the ones macros use: `Ctrl`, `Shift`, `Alt`, `AltGr`, `Win`,
  `Enter`, `Esc`, `Tab`, `F1`…`F12`, `Up`, `PageDown`, letters, digits, and single
  characters such as `ü` or `#`, which the host resolves against the active
  keyboard layout. Case does not matter.
- Every member returns `false` when the backend is not set up (for example uinput
  on Linux without the udev rule) or a key name is unknown. Nothing is sent then.
- Calls do not block and are safe from any thread. During a button-triggered
  command the pressed button's device decides the backend; from the plugin's own
  thread the device that enabled the plugin does.

### Translating runtime text

The host UI is translated, so a plugin that only ever emits English literals
leaves untranslated islands in a German or Spanish application. A plugin owns its
translations; the host owns the mechanism.

Ship one file per language next to `plugin.json`, same format as the host's own
command catalog — **the English text is the key**:

```
plugins/mydeck.example/
  plugin.json
  MyPlugin.dll
  strings.de.json
  strings.es.json
```

```json
{
  "Set Fan Speed": "Lüfterdrehzahl setzen",
  "Hardware Monitor": "Hardware-Überwachung",
  "Not connected": "Nicht verbunden"
}
```

Everything the plugin declares — command display names, groups, descriptions,
parameter names, setting labels and descriptions, the plugin's own name and
description — is translated by the host through these files at **display** time.
That needs no plugin code at all, and a language switch updates it without a
restart. Descriptors are built once at load, so translating them in your own code
would freeze them to the language that happened to be active at startup.

Text the plugin builds **while running** never reaches the host as a descriptor:
an action result, `OverlayTouchText`, a connection error on the settings page.
Look those up yourself, against the same files:

```csharp
_host.OverlayTouchText(slot, _host.Tr("Not connected"), TimeSpan.FromSeconds(2));
```

A few rules worth knowing before you sprinkle `Tr` around:

- **An interpolated string cannot be a key.** `$"Redirect URL: {url}"` is a
  different string on every call and will never match an entry. Translate the
  fixed part and format afterwards:
  ```csharp
  string.Format(_host.Tr("Redirect URL: {0}"), url)
  ```
- **Already-drawn text keeps its old language.** `Tr` resolves at the moment you
  call it. Text you have pushed to a button stays as-is until you draw it again —
  watch `CurrentLanguage` if a live switch has to be visible immediately.
- **The same English string gets one translation per plugin.** Scoping is
  per-plugin, so two plugins can translate `"Off"` differently, but one plugin
  cannot translate it two ways in two contexts.
- **A missing entry falls back, never blanks.** The chain is: the plugin's active
  language file, the plugin's `strings.en.json`, the host catalog, then the text
  you passed in. A plugin shipping no files behaves exactly as before.
- **`Tr` is safe from any thread**, unlike most host calls that touch the UI.

`Tr` and `CurrentLanguage` need a host that implements them (LoupixDeck's
phase-2 release for issue #264). A plugin declaring `sdkVersion` 1.24.0 still
loads on an older 1.x host, because only the major version is enforced — the call
is what fails there, not the load.

### Driving a stateful button from outside

A core *stateful button* normally advances its state when the user presses it.
The three state members let a plugin drive it from external truth instead — a
recording that stopped on its own, a connection that dropped — so the button
never shows a state the outside world has already left:

```csharp
private void OnRecordingChanged(bool recording)
{
    // States as configured by the user on the button, e.g. "Idle" / "Recording".
    _host.SetActiveButtonState("Obs.ToggleRecording", recording ? "Recording" : "Idle");
}
```

`GetButtonStates` tells you which names actually exist (the user names them), so
you can fall back gracefully instead of guessing:

```csharp
var states = _host.GetButtonStates("Obs.ToggleRecording");
if (states.Count >= 2)
    _host.SetActiveButtonState("Obs.ToggleRecording", states[recording ? 1 : 0]);
```

The visible state changes only when the plugin calls `SetActiveButtonState` —
the host does not infer it from your command's execution.

Since 1.21.0 a command can [declare the states it needs](Advanced-Command-States)
instead of adapting to whatever the user built: the host then creates exactly
those states, so `SetActiveButtonState` can address them by the name you
declared and the guessing above becomes unnecessary.

## IPluginLogger

```csharp
public interface IPluginLogger
{
    void Info(string message);
    void Warn(string message);
    void Error(string message, Exception? exception = null);
}
```

All log output is scoped to the owning plugin. Use `Error` with the actual
exception object (not just `ex.Message`) so the host can record the full stack
trace.

> **Always log inside `Execute`.** Exceptions thrown from `Execute` are caught
> by the host but appear as a generic execution failure without context. Wrap
> risky calls in `try/catch` and call `Logger.Error("what was being attempted", ex)`
> yourself.

## IPluginSettings

```csharp
public interface IPluginSettings
{
    T?                  Get<T>(string key, T? defaultValue = default);
    void                Set<T>(string key, T value);
    bool                Contains(string key);
    void                Remove(string key);
    IEnumerable<string> Keys { get; }
    void                Save();
}
```

Isolated per-plugin store backed by `plugins/<plugin-id>/settings.json`.
Plugins never write into the core's `config.json`.

- `Set<T>` updates the in-memory state; nothing is persisted until `Save()` is
  called.
- `Get<T>` returns `defaultValue` when the key is absent or the stored value
  cannot be deserialized to `T`.
- JSON numeric values come back as `long` / `double` — read `PluginSettingKind.Number`
  values with `Get<long>("key")`.
- `Keys` enumerates every key currently present, in undefined order. Use it to
  discover prefixed entries the schema doesn't list — e.g. aliases stored as
  `alias:<id>`, per-account tokens stored as `token:<account>` — and iterate
  without hard-coding the suffixes:

  ```csharp
  foreach (var key in host.Settings.Keys.Where(k => k.StartsWith("alias:")))
      RegisterAlias(key["alias:".Length..], host.Settings.Get<string>(key)!);
  ```

### Example

```csharp
public override void Initialize(IPluginHost host)
{
    _host = host;
    _endpoint = host.Settings.Get<string>("endpoint", "http://localhost:4455")!;
    _pollSec  = host.Settings.Get<long>("pollSec", 5L);
}

private void UpdateEndpoint(string newEndpoint)
{
    _host.Settings.Set("endpoint", newEndpoint);
    _host.Settings.Save();
}
```

For user-editable settings rendered by the host, expose them via
[`IPluginSettingsPage`](Advanced-Settings-Page) — the host then reads and writes
the same `IPluginSettings` keys for you.

## DeviceInfo

```csharp
public sealed record DeviceInfo(string Name, string VendorId, string ProductId, string Slug);
```

Read-only description of the currently driven device. The `Slug` is a stable,
filesystem-safe identifier (use it when caching per-device state). Plugins use
this to adapt to hardware variants without referencing any core type.
