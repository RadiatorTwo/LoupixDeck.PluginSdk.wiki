# API Reference

The SDK ships a small, stable surface — one base class, a handful of
interfaces, and a few value types. Everything lives in the
`LoupixDeck.PluginSdk` namespace.

## Core (required for every plugin)

| Type | Page | Purpose |
|---|---|---|
| `LoupixPlugin` | [LoupixPlugin](API-LoupixPlugin) | Abstract entry point — exactly one concrete subclass per plugin assembly. |
| `PluginMetadata` | [LoupixPlugin](API-LoupixPlugin#pluginmetadata) | Identity, versioning, author, icon. |
| `IPluginCommand` | [Commands](API-Commands#ipluginCommand) | A single user-assignable action. |
| `CommandDescriptor` | [Commands](API-Commands#commanddescriptor) | Declarative command metadata (name, group, parameters). |
| `CommandParameter` | [Commands](API-Commands#commanddescriptor) | One positional parameter on a `CommandDescriptor` — name + CLR type. |
| `ButtonStateDescriptor` | [Command States](Advanced-Command-States#declaring-the-states) | One button state a command declares in `CommandDescriptor.States` (1.21.0), optionally with its own starting `Layout` (1.30.0). |
| `CommandContext` | [Commands](API-Commands#commandcontext) | Execution context (parameters, target, device, host, sequence siblings). |
| `SequenceCommand` | [Commands](API-Commands#commandcontext) | One command of the button's `&&`-joined sequence (name + parsed parameters). |
| `ButtonTargets` | [Commands](API-Commands#buttontargets) | Flags enum filtering which button types accept the command. |
| `SdkInfo` | here | Static `Version` — always assign to `PluginMetadata.SdkVersion`. |

## Host bridge

| Type | Page | Purpose |
|---|---|---|
| `IPluginHost` | [Host Services](API-Host-Services#ipluginhost) | Bridge handed to the plugin in `Initialize`. Carries `CurrentLanguage` and `Tr` for [translating runtime text](API-Host-Services#translating-runtime-text) (1.24.0). |
| `IPluginLogger` | [Host Services](API-Host-Services#ipluginlogger) | Scoped log sink. |
| `IPluginSettings` | [Host Services](API-Host-Services#ipluginsettings) | Per-plugin JSON-backed key/value store. |
| `DeviceInfo` | [Host Services](API-Host-Services#deviceinfo) | Read-only description of the active device. |
| `HapticPattern` | [Host Services](API-Host-Services#haptic-feedback) | Haptic effect for `IPluginHost.Vibrate` (1.38.0). |
| `IPluginInput` | [Host Services](API-Host-Services#keyboard-and-mouse-input) | Keyboard and mouse output, from `IPluginHost.Input` (1.39.0). |

## Optional capabilities

| Type | Page | Purpose |
|---|---|---|
| `IDisplayCommand` | [Commands](API-Commands#idisplaycommand) | A command that also renders dynamic text on a touch button. |
| `IAdjustmentCommand` | [Commands](API-Commands#iadjustmentcommand) | A rotary-encoder value adjustment (turn = `ApplyAdjustment`, press = `ApplyReset`, dial indicator = `GetValue`). |
| `AdjustmentValue` | [Commands](API-Commands#iadjustmentcommand) | An adjustment's current value: `Normalized` (0–1) plus short `Text`. Domain-free by design (1.25.0). Optional `Detail` text (1.29.0). |
| `IValueDisplayCommand` | [Commands](API-Commands#ivaluedisplaycommand) | A command that reports a value the touch button's own indicator and text layers draw (1.29.0). |
| `IParameterFormCommand` / `ParameterForm` / `FormField` | [Parameter forms](Advanced-Parameter-Forms) | A parameter whose fields the command describes at runtime; the host draws them and stores the values as JSON (1.39.0). |
| `IButtonStateCommand` | [Command States](Advanced-Command-States#a-state-per-button) | A command with declared states that tells the host, per button, which one to show (1.34.0). |
| `ButtonLayoutDescriptor` / `ButtonLayerDescriptor` | [Commands](API-Commands#buttonlayout) | The layers a command creates on a touch button (1.27.0); `Indicator` layers, `ButtonTextSource` and `BackgroundColor` (1.29.0). |
| `CommandMigration` | [Command migrations](Advanced-Command-Migrations) | A rewrite rule moving an old rotary triad onto the command that replaced it, applied once per config (1.25.0). |
| `IDisplayImageCommand` | [Commands](API-Commands#idisplayimagecommand) | A command that draws a dynamic touch-button image onto an `IRenderCanvas`. |
| `IAnimatedDisplayCommand` | [Commands](API-Commands#ianimateddisplaycommand) | A command that draws an *animated* touch button, driven by the host's animation scheduler at a `TargetFps`. |
| `AnimationFrameContext` | [Commands](API-Commands#ianimateddisplaycommand) | Per-frame timing snapshot (`FrameNumber`, `Elapsed`, `Delta`, `EffectiveFps`) handed to `RenderAnimatedFrame`. |
| `AnimationFrameInfo` | [Commands](API-Commands#ianimateddisplaycommand) | Return value of `RenderAnimatedFrame` — `Skip` / `Frame` / `Final`, with a frame number the host uses as the device-push dirty key. |
| `IRenderCanvas` | [Rendering](API-Rendering) | Host drawing surface for side strips, segments and touch-button images (shapes, text, symbols, images, raw pixels, transforms). |
| `PluginColor` | [Rendering](API-Rendering#plugincolor) | UI-framework-agnostic RGBA color. |
| `SymbolStyle` | [Rendering](API-Rendering#symbolstyle) | Outline/shadow/gradient/rotation styling for `DrawSymbol`. |
| `TextHAlign` / `TextVAlign` | [Rendering](API-Rendering#texthalign--textvalign) | Independent text alignment for the box `DrawText` overload. |
| `ISideStripProvider` / `ISideStripSession` | [Side Strips](Advanced-Side-Strips) | Plugin-override renderer + live session for a Razer side display strip. |
| `ISegmentStripProvider` / `ISegmentStripSession` | [Side Strips](Advanced-Side-Strips#segment-override-segmented-mode) | Per-segment rendering of a single dial's strip cell in segmented mode. |
| `IAnimatedSideStripSession` | [Side Strips](Advanced-Side-Strips#animated-strips-scheduler-driven) | Optional per-frame animation capability for a strip session, driven by the host's animation scheduler. |
| `SideStripContext` / `SideStripRotary` | [Side Strips](Advanced-Side-Strips#sidestripcontext) | Strip geometry, adjacent-dial bindings and paging callbacks handed to a session. |
| `StripSide` / `StripSwipeDirection` | [Side Strips](Advanced-Side-Strips) | Which strip a session drives; vertical swipe direction. |
| `IMenuContributor` | [Dynamic Menus](Advanced-Menus) | Contributes dynamically built submenu entries. |
| `MenuNode` | [Dynamic Menus](Advanced-Menus#menunode) | Folder, leaf or rotary-group node in a dynamic submenu. |
| `RotaryAction` / `MenuCommandRef` | [Dynamic Menus](Advanced-Menus#rotarygroup-assigning-a-whole-encoder-at-once) | Encoder slot (left / right / press) and the command reference bound to it by a rotary command group. |
| `DialPresetDescriptor` | [Dial Presets](Advanced-Dial-Presets) | A ready-made rotary configuration the plugin contributes to the host's dial-preset lists (1.23.0). |
| `CommandGroupDescriptor` / `CommandGroupSection` | [LoupixPlugin](API-LoupixPlugin#getcommandgroups) | Card metadata for a command category in the command picker. |
| `IFolderProvider` | [Folder Navigation](Advanced-Folders#ifolderprovider) | Supplies a folder view on the touch screen. |
| `FolderProviderBase` | [Folder Navigation](Advanced-Folders#folderproviderbase) | Convenience base class. |
| `FolderEntry` | [Folder Navigation](Advanced-Folders#folderentry) | A single grid slot in a folder. |
| `FolderLayout` | [Folder Navigation](Advanced-Folders#folderlayout) | 5×3 grid geometry constants, kept for source compatibility. |
| `FolderGridInfo` | [Folder Navigation](Advanced-Folders#foldergridinfo) | Real key grid of the active device, from `IPluginHost.FolderGrid` (1.22.0). |
| `RotaryOverride` | [Folder Navigation](Advanced-Folders#rotaryoverride) | Per-encoder behavior while a folder is open, plus the label and value its side-strip segment shows (1.31.0). |
| `IFolderSideStripProvider` | [Folder Navigation](Advanced-Folders#ifoldersidestripprovider) | Lets an open folder drive the side strips with a regular strip session (1.31.0). |
| `IWheelRenderer` / `WheelRenderContext` | [Wheel](Advanced-Wheel#iwheelrenderer) | Lets a command bound to the Loupedeck CT's wheel draw the wheel screen (1.32.0). |
| `WheelSplitMode` / `WheelSegmentInfo` | [Wheel](Advanced-Wheel#split-wheel) | How a CT wheel mode splits its screen into pressable segments, and the segment a command runs on (`CommandContext.WheelSegment`, 1.35.0). |
| `IWheelInputHandler` / `WheelTouch` / `WheelSwipeDirection` | [Wheel](Advanced-Wheel#wheel-input) | Delivers touches with coordinates and swipes on the Loupedeck CT's wheel screen to the bound command (1.32.0). |
| `IExclusiveModeProvider` | [Exclusive Mode](Advanced-Exclusive-Mode#iexclusivemodeprovider) | Device takeover (HUD, screensaver, video). |
| `ExclusiveControlScope` | [Exclusive Mode](Advanced-Exclusive-Mode#selective-control-override-scope) | Flags enum selecting which control categories a provider overrides; the rest keep their normal assignments. `Wheel` claims the Loupedeck CT wheel on its own (1.32.0). |
| `ExclusiveRenderMode` | [Exclusive Mode](Advanced-Exclusive-Mode#exclusiverendermode) | How the host pushes a provider's frames (full screen / grid / dirty tiles / single tile / none). |
| `IFullDisplayRenderer` | [Full-Display Renderer](Advanced-Full-Display-Renderer#ifulldisplayrenderer) | Streams raw BGRA frames to the whole display (video, visualizers). |
| `IFullDisplayRenderSession` | [Full-Display Renderer](Advanced-Full-Display-Renderer#requesting-the-display) | Ownership handle for an active full-display takeover. |
| `FullDisplaySurface` / `FullDisplayPixelFormat` | [Full-Display Renderer](Advanced-Full-Display-Renderer#the-frame-buffer) | Geometry and pixel layout of the frame buffer. |
| `FullDisplayFrameContext` | [Full-Display Renderer](Advanced-Full-Display-Renderer#timing) | Per-frame timing snapshot. |
| `FullDisplayFrameResult` | [Full-Display Renderer](Advanced-Full-Display-Renderer#renderframe-must-be-fast) | What the renderer did this tick — `Skip` / `Frame` / `Final`. |
| `IScreensaverProvider` | [Screensaver](Advanced-Screensaver#iscreensaverprovider) | Supplies the host's idle screensaver as an `IFullDisplayRenderer`. |
| `IPluginRequirements` / `PluginRequirement` | [Requirements](Advanced-Requirements#ipluginrequirements) | Optional: reports missing system requirements so the host can show them to the user. |
| `IPluginSettingsPage` | [Settings Page](Advanced-Settings-Page#ipluginsettingspage) | Exposes user-editable settings. |
| `PluginSettingDescriptor` | [Settings Page](Advanced-Settings-Page#pluginsettingdescriptor) | One editable setting. |
| `PluginSettingKind` | [Settings Page](Advanced-Settings-Page#pluginsettingkind) | Editor kind enum. |
| `PluginSettingAction` | [Settings Page](Advanced-Settings-Page#pluginsettingaction) | Action button on the settings form. |
| `PluginFilePick` | [Settings Page](Advanced-Settings-Page#picking-a-file) | The open-file dialog a button shows before it runs. |
| `PluginSettingStatus` | [Settings Page](Advanced-Settings-Page#cards-for-things-the-plugin-manages) | Status marker of a heading's card. |

## SdkInfo

```csharp
public static class SdkInfo
{
    public static readonly Version Version = new(1, 38, 0);
}
```

Always set `PluginMetadata.SdkVersion = SdkInfo.Version`. The host loads a
plugin only when `SdkVersion.Major` matches its own — within a major version,
the contracts are guaranteed source- and binary-compatible.
