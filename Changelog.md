# Changelog

Release notes for `LoupixDeck.PluginSdk`. The version surfaced at runtime is
[`SdkInfo.Version`](API-Reference#sdkinfo); the host enforces a major-version
match against the value declared in `plugin.json` (`sdkVersion`).

## 1.39.0

A plugin can send keyboard and mouse input through the host's input path,
describe a parameter's fields at runtime as a form, and give the things it
manages their own cards on the settings page, with buttons that pick a file or
ask first. `DrawImage` draws SVG. Additive; existing plugins load unchanged.

**IPluginHost**

| Item | Purpose |
| --- | --- |
| [`Input`](API-Host-Services#keyboard-and-mouse-input) | Keyboard and mouse output through the backend macros use. Throws `MissingMethodException` on an older host. |
| [`RequestSettingsRefresh()`](Advanced-Settings-Page#keeping-the-page-current) | Rebuilds the plugin's open settings page; bursts are merged. Throws `MissingMethodException` on an older host. |

**New types**

| Item | Purpose |
| --- | --- |
| [`IPluginInput`](API-Host-Services#keyboard-and-mouse-input) | `SendKeyCombination`, `SendText`, `KeyDown`, `KeyUp` and `Scroll`; each returns `false` when the backend is not available or a key is unknown. |
| [`IParameterFormCommand`](Advanced-Parameter-Forms) | `GetForm` and `FormValueChanged` describe the fields of a form parameter while the user edits the command. |
| [`ParameterForm` / `FormField` / `FormFieldKind` / `FormChoice`](Advanced-Parameter-Forms#the-form) | The fields: text, numbers, choices, checkbox, slider, key, file and folder. |
| [`ParameterFormRequest`](Advanced-Parameter-Forms#the-request) | The command's parameters and the form's current values. |
| [`ParameterFormValues`](Advanced-Parameter-Forms#declaring-a-form) | `Parse` and `Format` for the parameter's JSON value. |
| [`PluginFilePick`](Advanced-Settings-Page#picking-a-file) | Title, filter name and extensions of the open-file dialog a settings button shows. |
| [`PluginSettingStatus`](Advanced-Settings-Page#cards-for-things-the-plugin-manages) | `None`, `Ok`, `Warning`, `Error`: the marker of a heading's card. |

**PluginSettingAction**

| Item | Purpose |
| --- | --- |
| [`Section`](Advanced-Settings-Page#cards-for-things-the-plugin-manages) | Shows the button in a heading's card instead of with the others. |
| [`PickFile` / `InvokeWithFile`](Advanced-Settings-Page#picking-a-file) | Shows an open-file dialog first and runs with the chosen path. An older host calls `Invoke`. |
| [`Confirm`](Advanced-Settings-Page#pluginsettingaction) | Asks a yes/no question before the button runs. |

**PluginSettingDescriptor**

| Item | Purpose |
| --- | --- |
| [`Status`](Advanced-Settings-Page#cards-for-things-the-plugin-manages) | Marker in a heading card's title line. |

**CommandParameter**

| Item | Purpose |
| --- | --- |
| [`IsForm`](Advanced-Parameter-Forms) | The parameter is a form the command describes. An older host shows its JSON in a text box. |

**IRenderCanvas**

| Item | Purpose |
| --- | --- |
| [`DrawImage`](API-Rendering#images) | Also draws SVG documents. An older host draws nothing for them, so check `SdkInfo.Version` first. |

## 1.38.0

A plugin can run a command with exact parameter values and play a haptic effect
on the device. Additive; existing plugins load unchanged.

**IPluginHost**

| Item | Purpose |
| --- | --- |
| [`ExecuteCommand(name, parameters)`](API-Host-Services#ipluginhost) | Runs a command without the string syntax, so values keep commas, parentheses, `&&`, edge spaces and line breaks. Throws `MissingMethodException` on an older host. |
| [`Vibrate(pattern)`](API-Host-Services#haptic-feedback) | Plays a haptic effect on the pressed button's device, or on the enabling device from a plugin thread. Returns `false` without a haptic motor. Throws `MissingMethodException` on an older host. |

**New types**

| Item | Purpose |
| --- | --- |
| [`HapticPattern`](API-Host-Services#haptic-feedback) | Ten named effects (clicks, buzz, alerts, ramps); the host maps them to the motor's effect ids. |

**Host behavior** (LoupixDeck release that ships 1.38)

| Item | Purpose |
| --- | --- |
| [Menu, preset and migration values](Advanced-Menus#menunode) | Stored and delivered exactly; the Base64 or lookup-key workaround is only needed for older hosts. |

## 1.37.0

A plugin setting can ask for a color picker. Additive; existing plugins load
unchanged.

**PluginSettingKind**

| Item | Purpose |
| --- | --- |
| [`Color`](Advanced-Settings-Page#pluginsettingkind) | Color picker, stored as a `#RRGGBB` string (empty when unset). An older host renders a text box instead. |

## 1.36.0

A plugin can report that it cannot do its work right now, and the host marks its
buttons; a plugin can ask for its dynamic menus to be rebuilt. Additive; existing
plugins load unchanged.

**IPluginHost**

| Item | Purpose |
| --- | --- |
| [`SetAvailable(available)`](API-Host-Services#reporting-that-the-plugin-is-unavailable) | While a plugin reports itself unavailable (e.g. disconnected), every touch button bound to one of its commands is drawn dimmed with a "disconnected" symbol. Throws `MissingMethodException` on an older host. |
| [`RequestMenuRefresh()`](Advanced-Menus#refreshing-the-menu) | Asks the host to rebuild the menus built from `IMenuContributor.GetMenuNodes`, keeping the user's selection; bursts are merged. Throws `MissingMethodException` on an older host. |

## 1.35.0

A Loupedeck CT wheel mode can split its screen into pressable segments, and a
command learns which segment it runs on. Additive; existing plugins load unchanged.

**CommandContext**

| Item | Purpose |
| --- | --- |
| [`WheelSegment`](API-Commands#commandcontext) | The segment of a split wheel the command is bound to, on press and on the live layer render path. `null` everywhere else. Throws `MissingMethodException` on an older host. |

**New types**

| Item | Purpose |
| --- | --- |
| [`WheelSplitMode`](Advanced-Wheel#split-wheel) | `None`, `Horizontal`, `Vertical`, `Diagonal`, `Cross`, with a fixed segment order per mode. |
| [`WheelSegmentInfo`](Advanced-Wheel#split-wheel) | Split mode, segment index and segment count. |

## 1.34.0

Per-button command states, and a plugin can ask for its requirements to be
re-checked. All additive; existing plugins load unchanged.

**New command contract**

| Item | Purpose |
| --- | --- |
| [`IButtonStateCommand`](Advanced-Command-States#a-state-per-button) | `GetButtonState(ctx)` names the declared state one button shows, with that button's parameters — so two buttons of one command (two sources, two scenes) show different states. Asked on assignment, on editor close and on `RefreshButtonStates`; never polled. |

**IPluginHost**

| Item | Purpose |
| --- | --- |
| [`RefreshButtonStates(commandName)`](API-Host-Services) | Asks the host to call `GetButtonState` for every button of the command. Throws `MissingMethodException` on an older host. |
| `RequestRequirementsRefresh()` | Asks the host to call `IPluginRequirements.GetRequirements` again because something the plugin reports there changed. Throws `MissingMethodException` on an older host. |

**ButtonLayerDescriptor**

| Item | Purpose |
| --- | --- |
| [`Text` placeholders](Advanced-Command-States#naming-the-button-in-the-caption) | `{ParameterName}` in a state layout's text layer is replaced with the button's parameter value when the layers are created. |

**CommandContext**

| Item | Purpose |
| --- | --- |
| `StateName` | Also set when the host asks `GetButtonState`. |

## 1.33.0

A plugin can ship one package per CPU architecture. No public SDK surface
changed; existing plugins load unchanged.

**Distribution**

| Item | Purpose |
| --- | --- |
| [Architectures](Plugin-Store#architectures) | Optional `architectures` in `plugin.json` (`x64`, `arm64`) for plugins with architecture-specific native code; the loader disables such a plugin on another architecture, with the reason. `plugin-release.yml` copies the list to the package entry, and its new `runtimes` input builds one package per runtime identifier (`win-x64` → `windows` with `architectures: [x64]`, `win-arm64` → `windows-arm64`). The store picks the package for the running OS and architecture, then the OS, then `any`. Existing plugins and packages are unaffected, and older LoupixDeck versions keep installing the plain `windows`/`linux`/`macos`/`any` packages. |

**Tooling**

| Item | Purpose |
| --- | --- |
| [`loupix pack`](Plugin-Tool) | Also validates the optional `architectures` list in `plugin.json`: it must be an array naming only `x64` and `arm64`, the values `plugin-release.yml` and the host accept. |

## Plugin Store and host changes

Not tied to an SDK release: the Plugin Store tooling ships through
`plugin-release.yml` and the LoupixDeck repository, the host behavior with
LoupixDeck itself. Plugins are distributed through the in-app
[Plugin Store](Plugin-Store) instead of being bundled with LoupixDeck. No public
SDK surface changed; existing plugins load unchanged.

**Distribution**

| Item | Purpose |
| --- | --- |
| [`plugin-release.yml`](Plugin-Store#release-workflow) | Reusable workflow in the SDK repository: builds a plugin and attaches `<id>-<version>-<platform>.zip`, `plugin.json` and `SHA256SUMS` to its GitHub release. |
| [`plugin-store.json`](Plugin-Store#getting-listed) | Curated catalog in the LoupixDeck repository; only listed plugins appear in the store. Schema 2 carries the published `release` of every plugin — version, tag, `sdkVersion` and one package per platform with its download URL and SHA-256 — so a refresh is a single request and versions are compared locally. Nothing is discovered by asking a plugin repository any more. |
| [`store-entry.json`](Plugin-Store#getting-the-store-entry) | A release run prints the plugin's catalog entry to the job summary and keeps it in the build artifact. Paste it into a pull request against `plugin-store.json`; there is no bot and no token. |
| [Validation](Plugin-Store#validation) | A pull request touching the catalog is checked against a JSON schema and against the real packages: the checksum, the `plugin.json` inside the zip, and a version newer than the published one. |
| [Compatibility](Plugin-Store#compatibility) | The store offers a release only when `release.sdkVersion` is not newer than the host's `SdkInfo.Version` and a package exists for the running OS. The loader keeps the major-version rule. |
| [macOS packages](Plugin-Store#release-format) | `"platform": "macOS"` in `plugin.json` is accepted by the loader and by `plugin-release.yml`, which publishes it as `<id>-<version>-macos.zip`. The catalog accepts `macOS` in `platforms` and `macos` in `packages`; a Mac host installs its `macos` package, else `any`. Plugins declaring `Windows`, `Linux` or `All` are unaffected. |

**Host behavior**

| Item | Purpose |
| --- | --- |
| [`MenuNode.Parameters`](Advanced-Menus#menunode) | Matched to the command's parameters by name, case-insensitively, and taking precedence over a declared default. Previously only the first value was applied and every other parameter fell back to its default. Also applies to `MenuCommandRef` in rotary groups and dial presets. A dictionary whose keys match no parameter keeps the legacy first-value behavior. |
| [`CommandDescriptor.Icon`](API-Commands#commanddescriptor) | Resolved against the full Material Design Icons catalog. Previously only the host's curated subset produced a symbol layer when the command was put on a button; any other glyph gave none. Curated glyphs resolve exactly as before. |
| [Empty parameters](Advanced-Menus#menunode) | An empty value in the middle of a parameter list keeps its position instead of being dropped and shifting the values after it; trailing empty values are still dropped. An unset `string` parameter is now empty instead of the literal text `string`. |

## 1.32.0

Plugins can draw on the Loupedeck CT's round wheel screen and receive its
touches. Until now a plugin reached it only indirectly, through the value arc the
host draws for an `IAdjustmentCommand` and the press the host makes of a tap.
Nothing changes for a plugin that implements none of the additions, and nothing
changes on devices without a wheel.

**New contract**

| Type | Purpose |
| --- | --- |
| [`IWheelRenderer`](Advanced-Wheel#iwheelrenderer) | Implemented by a command bound to the wheel. `RenderWheel(canvas, context)` draws the screen; `false` or an exception falls back to the user's wheel canvas or the automatic layout. `Interval` sets the repaint rate (zero = on demand). |
| [`WheelRenderContext`](Advanced-Wheel#iwheelrenderer) | The command's context, the screen `Size`, the wheel mode's `Label` and its current `AdjustmentValue`. |
| [`IWheelInputHandler`](Advanced-Wheel#wheel-input) | Implemented by a command bound to the wheel. `OnWheelTouch` gets every touch frame first; `true` claims the touch so the host runs no tap, swipe or mode menu. `OnWheelSwiped` gets unclaimed swipes; `true` skips the workspace switch or menu. |
| [`WheelTouch`](Advanced-Wheel#wheel-input) | `Phase` (`WheelTouchPhase`: `Start`, `Move`, `End`), `X` / `Y` in canvas space and the finger `Id`. |
| [`WheelSwipeDirection`](Advanced-Wheel#wheel-input) | `Left`, `Right`, `Up`, `Down`. |

**[`IExclusiveModeProvider`](Advanced-Exclusive-Mode#iexclusivemodeprovider) additions**

| Member | Purpose |
| --- | --- |
| [`RenderWheel(canvas)`](Advanced-Wheel#in-exclusive-mode) | Default-implemented (`false`). A takeover draws the wheel screen; repainted on enter, exit and `EntriesChanged`. |
| [`WheelFollowsRotaryScope`](Advanced-Exclusive-Mode#the-ct-wheel) | Default-implemented (`true`). Return `false` so `RotaryTurn` / `RotaryPress` cover the side dials only. |
| [`OnWheelTouch` / `OnWheelSwiped`](Advanced-Wheel#in-exclusive-mode) | Default-implemented (`false`). Wheel touches and swipes while the provider owns the wheel's press; a claimed touch raises no `OnRotaryPressed`. |

**[`ExclusiveControlScope`](Advanced-Exclusive-Mode#the-ct-wheel) additions**

| Member | Purpose |
| --- | --- |
| [`Wheel`](Advanced-Exclusive-Mode#the-ct-wheel) | `1 << 5`. Claims the CT wheel's turn, press and swipes independent of the rotary flags. `All` keeps its value and takes the wheel through `RotaryTurn` / `RotaryPress` as before. |

A host older than 1.32.0 calls none of the new members and ignores the `Wheel`
flag; the wheel keeps its normal look, tap, swipes and mode menu there and follows
`RotaryTurn` / `RotaryPress`.

## 1.31.1

Adds the [plugin tool](Plugin-Tool). The SDK contract is unchanged: plugins
built against 1.31.0 load as before.

**Tooling**

| Item | Purpose |
| --- | --- |
| [`loupix`](Plugin-Tool) | .NET tool `LoupixDeck.PluginTool`, released with the SDK under the same version. `loupix new <Name>` creates a plugin project against the latest SDK on nuget.org, `loupix pack` writes the store release files locally, `loupix install` installs a plugin into the local plugins folder. A single NativeAOT executable for win-x64, linux-x64, osx-x64 and osx-arm64; installing needs the .NET 10 SDK. |

## 1.31.0

A plugin folder can use the side strips. While a folder was open, the host
blanked both strips, so a folder could change a value with a dial but not show
it. Nothing changes for a folder that uses neither addition: its strips stay
black.

**New contract**

| Type | Purpose |
| --- | --- |
| [`IFolderSideStripProvider`](Advanced-Folders#ifoldersidestripprovider) | Implemented by a folder provider. `CreateSideStripSession(context)` returns a regular `ISideStripSession` per strip while the folder is on screen — whole strip, `ISegmentStripSession`, `IAnimatedSideStripSession`, taps and swipes all work as outside a folder. |

**[`RotaryOverride`](Advanced-Folders#rotaryoverride) additions**

| Member | Purpose |
| --- | --- |
| `Label` | `string?` — label drawn in the encoder's strip segment. |
| `GetValue` | `Func<AdjustmentValue?>?` — value drawn as the host's standard dial indicator; repainted after each turn. |

A host older than 1.31.0 ignores all three; the folder runs there with blank
strips.

## 1.30.0

A command that declares button states can give each state its own starting look.
Only the first state could get layers (`CommandDescriptor.ButtonLayout`); the
others started empty, so a status key had to draw itself to look different per
state. Nothing changes for a state without a layout.

**[`ButtonStateDescriptor`](Advanced-Command-States#declaring-the-states) additions**

| Member | Purpose |
| --- | --- |
| [`Layout`](Advanced-Command-States#a-starting-look-per-state) | `ButtonLayoutDescriptor?` — layers and background colour the state starts with on a touch button. Applied once, when the host creates the states, and only to a state that is still empty. |

A host older than 1.30.0 ignores the member.

## 1.29.0

A touch key can draw a command's value with its own, editable layers. A gauge on
a touch key had to be drawn by the plugin (`IDisplayImageCommand`), so the user
could not restyle its arc, text or background. The CT wheel already drew an
adjustment value with ordinary layers; this opens the same model to touch keys.
Existing plugins and layouts are unchanged.

**New contract**

| Type | Purpose |
| --- | --- |
| [`IValueDisplayCommand`](API-Commands#ivaluedisplaycommand) | A touch-key command reports an `AdjustmentValue` on a poll interval (`UpdateInterval`, `GetValue`) instead of drawing the key. Combines with `IDisplayCommand` / `IDisplayImageCommand`. |

**[`AdjustmentValue`](API-Commands#iadjustmentcommand) additions**

| Member | Purpose |
| --- | --- |
| `Detail` | `string?` — optional secondary text, e.g. `"resets in 3h12"`. Drawn only by text layers set to show it; dial indicators ignore it. |

**[`ButtonLayout`](API-Commands#buttonlayout) additions**

| Member | Purpose |
| --- | --- |
| `ButtonLayerKind.Indicator` | An arc layer showing an `IValueDisplayCommand` value: track over the sweep, fill up to the value. |
| `ButtonLayerDescriptor.TrackColor` / `Thickness` / `StartAngle` / `SweepAngle` | Style an indicator layer; null keeps the host's defaults (start 135°, sweep 270°). |
| `ButtonLayerDescriptor.TextSource` / `ButtonTextSource` | A text layer shows its own `Text`, the reported value's `Text` or its `Detail`. |
| `ButtonLayoutDescriptor.BackgroundColor` | The key's background colour, set with the layers in every mode. |

A host older than 1.29.0 leaves indicator layers out, shows `Text` for every text
layer and ignores `BackgroundColor`.

## 1.28.0

A folder slot can draw itself on a canvas of the key's real size. A `FolderEntry`
could only carry a PNG, which the host has to scale to the key — on a key that is
not 90 px (a calibrated 74 px key, for example) that softened any picture drawn
for exact pixels, and a plugin had no way to learn the key size. Nothing changes
for an entry that sets no `Render`.

**[`FolderEntry`](Advanced-Folders#folderentry) additions**

| Member | Purpose |
| --- | --- |
| [`Render`](Advanced-Folders#drawing-a-slot-yourself) | `Action<IRenderCanvas>?` — called with a canvas of the key's real size, after `Image` and before `Text`, so a plugin draws pixel-exact content (`DrawPixels` included) instead of handing over a picture to be scaled. |

A host older than 1.28.0 ignores the member; a plugin that must also run there
keeps setting `Image` and picks the path from `SdkInfo.Version`.

## 1.27.0

A command decides which layers the host creates when it is put on a touch
button, and what is in them. Until now the host always built an icon plus a
caption, so a command that draws the whole button itself — an
`IDisplayImageCommand` — got a caption on top of its own image. Nothing changes
for a command that declares no layout.

**[`CommandDescriptor`](API-Commands#commanddescriptor) additions**

| Member | Purpose |
| --- | --- |
| `ButtonLayoutDescriptor? ButtonLayout { get; init; }` | The layers created on assignment. Null (the default) keeps the standard icon-and-caption look. See [`ButtonLayout`](API-Commands#buttonlayout). |

**New types**

| Type | Purpose |
| --- | --- |
| [`ButtonLayoutDescriptor`](API-Commands#buttonlayout) | `Mode` plus the `Layers` used by `Custom`. |
| `ButtonLayoutMode` | `Default`, `None`, `IconOnly`, `CaptionOnly`, `IconAndCaption`, `Custom`. |
| `ButtonLayerDescriptor` | One layer of a `Custom` layout: kind, glyph, picture data or text, size, offset, colour. Sizes are relative to a 90 px key. `ImageData` carries an SVG or bitmap for an icon outside the built-in Material Design Icons catalog (`Symbol`) or a picture of its own (`Image`); the host stores it in its asset store on assignment. `KeepOriginalColors` decides whether a symbol drawn from `ImageData` is tinted. |
| `ButtonLayerKind` | `Symbol`, `Text` or `Image`. |

**Host behavior**

| Item | Purpose |
| --- | --- |
| Button editor | Picking a command that declares a `ButtonLayout` in the button editor now creates its layers the way the actions panel does, when the button's state has no layers yet. A command without a layout still creates nothing there. A button that already has layers is left untouched. |

**Requirements**

A plugin can report missing system requirements — for example a tool it needs
on Linux — so the user learns why it does nothing. Optional; a plugin that does
not implement it is unaffected.

| Type | Purpose |
| --- | --- |
| [`IPluginRequirements`](Advanced-Requirements#ipluginrequirements) | Optional interface on the `LoupixPlugin` subclass: `GetRequirements()` returns the plugin's requirements. The host evaluates it after load and on demand, off the startup path. |
| [`PluginRequirement`](Advanced-Requirements#pluginrequirement) | One requirement: stable `Id`, `Name`, `IsMet`, and an optional `Message` and `InstallHint`, translated through the plugin's `strings.<code>.json`. |

**Host behavior**

| Item | Purpose |
| --- | --- |
| [Where the user sees it](Advanced-Requirements#where-the-user-sees-it) | An unmet requirement marks the plugin *Needs attention* on the Plugins page, adds a dismissible notice to the main window (hidden until the set of unmet requirements changes) and a warning in the Linux Doctor. |

## 1.26.0

A command can tell which button it is running for. The render call already saw
the whole command sequence, but not *which* button it was drawing, and a touch
press reached `Execute` with nothing but that one command's parameters. A plugin
keeping per-button state — a tile that pages through views on each press — had
to key it on the parameters, so two buttons with the same parameters could not
be told apart.

**[`CommandContext`](API-Commands#commandcontext) additions**

| Member | Purpose |
| --- | --- |
| `string? ButtonKey { get; init; }` | Opaque runtime identity of the bound button. The same value reaches the render path (`IDisplayCommand`, `IDisplayImageCommand`, `IAnimatedDisplayCommand`) and `Execute` when the button is pressed. Not persisted: new after a restart or config reload. `null` without a button and on older hosts. |

Additive: plugins that ignore it are unaffected. A plugin reading it on an older
1.x host gets `null` and should fall back to a parameter-derived key.

A plugin that rasterizes its own frame can hand it over in one call. Until now
the only ways were one `FillRectangle` per color run or a PNG through
`DrawImage`, which encodes and decodes every frame and evicts other plugins'
images from the host's shared decode cache.

**[`IRenderCanvas`](API-Rendering#raw-pixels) additions**

| Member | Purpose |
| --- | --- |
| `void DrawPixels(ReadOnlySpan<uint> pixels, int width, int height, int x = 0, int y = 0)` | Copies a row-major `0xAARRGGBB` framebuffer 1:1 onto the canvas, composited over it; transparent pixels leave the canvas unchanged. No scaling, no decode, no cache. |

A default interface member, so an own `IRenderCanvas` implementation keeps
compiling and draws the pixels as rectangle runs. The member does not exist on a
host older than 1.26.0: guard the call with `SdkInfo.Version` and keep it in a
non-inlined method.

## 1.25.0

A rotary dial can say where its value sits, not just what it reads. `GetValueText`
returned a string, so the only indicator a host could draw was a line of text —
and a plugin rendering its own dial had to resolve the target out of the bound
command and ask its own backend a second time, which is the same value from two
sources that can disagree.

The value now belongs to the command. The host draws a generic bar from it, a
side-strip provider pulls the same value while it renders, and
[`IPluginHost.RequestButtonRefresh`](API-Host-Services#ipluginhost) repaints bound
dials as well as bound touch buttons. Separately, a plugin can now move bindings
its users already configured onto the command that replaced them.

**New contract (additive — existing plugins unaffected)**

| Type / member | Purpose |
| --- | --- |
| [`AdjustmentValue`](API-Commands#iadjustmentcommand) | An adjustment's current value: `Normalized` (0–1) plus short `Text`. Deliberately domain-free — a volume, a brightness and a fan speed reduce to the same two fields. |
| [`IAdjustmentCommand.GetValue`](API-Commands#iadjustmentcommand) | The dial indicator's source. A default interface member returning `null`, and `GetValueText` now defaults to its text, so a command implementing either one works. |
| [`SideStripRotary.GetValue`](Advanced-Side-Strips#sidestriprotary) | Reads the live value of the adjustment command bound to that dial. A pull, not a snapshot: call it while rendering. Never null. |
| [`CommandMigration`](Advanced-Command-Migrations) | A rewrite rule: the old command per gesture, the new command, and which of its parameters carry values over. |
| [`LoupixPlugin.GetCommandMigrations()`](API-LoupixPlugin#getcommandmigrations) | Contributes those rules. Virtual, returns none by default. |

**Host behavior**

| Item | Purpose |
| --- | --- |
| [Dial indicator](API-Commands#iadjustmentcommand) | Per segment: a segment provider that draws wins, otherwise the host's bar from `GetValue`, otherwise the dial's plain label. A command with only `GetValueText` gets its caption without a bar. |
| [Refresh reaches dials](API-Commands#iadjustmentcommand) | `RequestButtonRefresh(commandName)` now also repaints the side strips carrying a dial bound to that command — for a value that changed outside a turn. |
| [Migrations run once](Advanced-Command-Migrations) | Applied per device after the command registry is built, only to a dial carrying exactly the old binding, recorded so a rule never runs twice, and never without backing the config up first. |

**Source compatibility**

`GetValueText` became a default interface member. No local plugin implemented
`IAdjustmentCommand`, and the binary contract is unchanged (`AssemblyVersion`
stays `1.0.0.0`), but a plugin that already declared its own member named
`GetValue` with this signature would now collide.

## 1.24.0

A plugin can ship its own translations. Every string a plugin put on screen used
to be the English literal its author wrote, so a German or Spanish user saw a
translated application with untranslated islands wherever a plugin contributed
text. The host cannot translate that centrally — it does not know a plugin's
strings, and a third-party plugin can be installed at any time — so the
translations belong to the plugin while the mechanism belongs to the host.

A plugin places `strings.<code>.json` next to its `plugin.json`, keyed by the
English text, exactly like the host's own command catalog. Everything
*declarative* — command names, groups, descriptions, parameter names, setting
labels and descriptions, the plugin's name and description — is then translated
by the host at display time, with no plugin code and no restart on a language
switch. Text a plugin builds while *running* never reaches the host as a
descriptor, which is what the two new members are for. A plugin shipping no
files behaves exactly as before.

**New contract (additive — existing plugins unaffected)**

| Type / member | Purpose |
| --- | --- |
| [`IPluginHost.CurrentLanguage`](API-Host-Services#ipluginhost) | The active UI language code, e.g. `"de"`. The user can switch it at runtime, so read it on use rather than caching it at load. |
| [`IPluginHost.Tr(string)`](API-Host-Services#translating-runtime-text) | Translates free-form English text against the calling plugin's own files. Falls back to the plugin's `strings.en.json`, the host catalog, then the text itself, so it never returns blank. Safe from any thread. |

**Rules worth knowing**

| Item | Purpose |
| --- | --- |
| [Interpolated text is not a key](API-Host-Services#translating-runtime-text) | `$"Redirect URL: {url}"` differs on every call. Translate the fixed part and format after: `string.Format(Host.Tr("Redirect URL: {0}"), url)`. |
| [Already-drawn text](API-Host-Services#translating-runtime-text) | `Tr` resolves when called; text already pushed to a button keeps its old language until the plugin draws it again. |
| [Per-plugin scope](API-Host-Services#translating-runtime-text) | Two plugins can translate the same English string differently; one plugin cannot translate it two ways in two contexts. |
| [Packaging](Packaging-and-Distribution#folder-layout-for-distribution) | The files are read off disk from the plugin folder, so they must be copied to the output and into the release zip. |

`Tr` and `CurrentLanguage` need a host that implements them. A plugin declaring
`sdkVersion` 1.24.0 still loads on an older 1.x host — only the major version is
enforced — and the call, not the load, is what fails there.

The package is published on
[nuget.org](https://www.nuget.org/packages/LoupixDeck.PluginSdk) from this
version on.

## 1.23.0

A plugin can contribute its own dial presets. Built-in dial presets lived in the
host, so a ready-to-use rotary configuration for a plugin's commands had to be
added there — the host had to know plugin-specific command names, a preset
change needed a host release, and removing a plugin left its preset behind.
[`GetDialPresets()`](API-LoupixPlugin#getdialpresets) moves ownership to the
plugin that owns the commands. Additive: a plugin that does not override it
loads and behaves exactly as before, and
[`MenuNode.RotaryGroup`](Advanced-Menus#rotarygroup-assigning-a-whole-encoder-at-once)
is unchanged — a rotary group is one node of the plugin's command tree, a preset
is a reusable entry in the host's preset lists, and neither replaces the other.

**New contract (additive — existing plugins unaffected)**

| Type / member | Purpose |
| --- | --- |
| [`DialPresetDescriptor`](Advanced-Dial-Presets#defining-one) | One contributed preset: `Id`, `Name`, optional `Glyph`, and `Actions` mapping each `RotaryAction` to a `MenuCommandRef`. Reuses `MenuCommandRef`, so a preset's actions carry command parameters exactly as a rotary group's do. An action left out leaves that encoder slot untouched. |
| [`LoupixPlugin.GetDialPresets()`](API-LoupixPlugin#getdialpresets) | Virtual, returns none by default. Read every time a preset surface is built, so the set may follow live state — [one preset per device](Advanced-Dial-Presets#one-preset-per-thing). Synchronous and untimed: return promptly. |

**Host behavior**

| Item | Purpose |
| --- | --- |
| [Validation](Advanced-Dial-Presets#validation) | A descriptor that is blank, duplicated, or names a command that is not registered or not rotary-capable is dropped. A plugin that throws while listing loses its presets, not its load. |
| [Where they appear](Advanced-Dial-Presets#in-the-host-ui) | The encoder's *Presets* submenu and the action panel's *Dial presets* tab, both grouped under the plugin's name, drag and drop included. Presets appear and disappear with the plugin, per device, without a restart. |
| [Read-only](Advanced-Dial-Presets#in-the-host-ui) | The user can apply a contributed preset but not rename, edit or delete it. Applying is a one-shot copy: the dial keeps no reference to the preset. |

## 1.22.0

The host tells a plugin the real key grid of the device it is driving.
[`FolderLayout`](Advanced-Folders#folderlayout) hard-codes a 5×3 grid, which is
wrong on the three supported 4×3 models — a folder provider that fills more
than a handful of slots would paint into non-existent or side-strip slots.
`FolderLayout` keeps its current values unchanged for source compatibility. On
a 4×3 device the real back slot is 8, not `FolderLayout.BackSlotIndex` (10):
an entry a provider places at slot 8 is dropped (the host draws its back
button there), slot 10 is just an ordinary empty key, and slots 12-14 are
dropped by the host outright — before 1.22 those slots corrupted the side
strips, and slot 14 threw. A provider filling more than 8 slots should switch
to [`IPluginHost.FolderGrid`](API-Host-Services#ipluginhost).

**New contract (additive — existing plugins unaffected)**

| Type | Purpose |
| --- | --- |
| [`FolderGridInfo`](Advanced-Folders#foldergridinfo) | `Columns`, `Rows`, `BackSlotIndex` of the active device, plus `TotalSlots` and a `SlotForIndex` helper that fills the grid in reading order around the back slot. |

**[`IPluginHost`](API-Host-Services#ipluginhost) additions**

| Member | Purpose |
| --- | --- |
| `FolderGridInfo FolderGrid { get; }` | The active device's real grid. A folder provider that addresses more than a handful of slots should read this instead of the `FolderLayout` constants. |

## 1.21.0

A command can declare the **button states** it needs. The host materializes them
when the command is assigned, locks state management in the editor (the layers
inside each state stay the user's), keeps the button in external mode so a press
never advances the state on its own, and tells the render call which state it is
drawing. A plugin can finally address states by name instead of guessing at names
the user chose.

**New contract (additive — existing plugins unaffected)**

| Type | Purpose |
| --- | --- |
| [`ButtonStateDescriptor`](Advanced-Command-States#declaring-the-states) | One declared state: `Name` (persisted — the id used by `SetActiveButtonState` and `CommandContext.StateName`) and an optional `Description` shown in the editor. |

**[`CommandDescriptor`](API-Commands#commanddescriptor) additions**

| Member | Purpose |
| --- | --- |
| `IReadOnlyList<ButtonStateDescriptor> States { get; init; } = []` | The states this command brings along, in order. Empty keeps the previous behaviour: states stay the user's. |

**[`CommandContext`](API-Commands#commandcontext) additions**

| Member | Purpose |
| --- | --- |
| `string? StateName { get; init; }` | The state being rendered; `null` on the execute path and for commands that declare no states. |

Host behavior worth knowing: index 0 is the resting state and becomes the
button's default; every generated state carries the same command, so there is no
per-state action; all commands of a group must declare the same states, since the
button is addressed by whichever one the user assigned; a command-owned layer
lives in each state's own layer stack, and the host re-renders on a state switch
instead of waiting for the poll tick; clearing or replacing the owning command
asks the user whether the generated states are kept or discarded.

**Also in this release**

| Change | Purpose |
| --- | --- |
| [`ExclusiveRenderMode.None`](Advanced-Exclusive-Mode#none-input-without-pixels) | The host pushes no framebuffer at all while the provider owns the device: the page stays suppressed and input keeps flowing, but nothing is composited over what is on screen. Without it, a provider that returns no touch entries blanks the panel. Additive enum value. |
| [`PluginSettingDescriptor.DefaultValue`](Advanced-Settings-Page#pluginsettingdescriptor) is now `object?` | The descriptor may omit a default; the host already read a missing default as `null`. Source-compatible — existing initializers keep compiling. |
| The package multi-targets `net9.0` and `net10.0` | 1.20.0 was retargeted to `net10.0` only, which broke restore for plugins on `net9.0` (`NU1202`). Both frameworks are shipped again; the host resolves the `net10.0` asset. |

## 1.20.0

Two new plugin render targets, closing out the animated-renderer API: a plugin
can now supply the host's **idle screensaver**, and a side-strip session can be
driven by the animation scheduler at its own frame rate instead of only
redrawing on `StripChanged`. Both reuse existing machinery — the screensaver
takes an [`IFullDisplayRenderer`](Advanced-Full-Display-Renderer#ifulldisplayrenderer),
the animated strip reuses `AnimationFrameInfo` / `AnimationFrameContext` from the
animated button path.

**New contracts (additive — existing plugins unaffected)**

| Type | Purpose |
| --- | --- |
| [`IScreensaverProvider`](Advanced-Screensaver#iscreensaverprovider) | Discoverable screensaver source: `Id`, `Title`, `CreateRenderer()`. The host calls the factory once per run and owns the returned renderer's lifetime — no session handle, and no `ffmpeg` on this path. |
| [`IAnimatedSideStripSession`](Advanced-Side-Strips#animated-strips-scheduler-driven) | Optional capability implemented alongside `ISideStripSession`: `TargetFps` and `RenderStripFrame(canvas, frame)`. Ticked by the central scheduler; `Skip()` / `Frame(n)` / `Final(n)` is the dirty key for the device push. |

**[`LoupixPlugin`](API-LoupixPlugin#getscreensaverproviders) additions**

| Member | Purpose |
| --- | --- |
| `IEnumerable<IScreensaverProvider> GetScreensaverProviders() => []` | Contributes screensaver providers. Collected after `Initialize`, alongside `GetCommands`. |

Host behavior worth knowing — **screensaver:** the renderer's `TargetFps` wins,
with the user's FPS setting as the fallback for `0`; `Final(n)` pushes that frame
and then *ends* the screensaver (back to the active page), unlike the session
path where a final frame simply freezes; the screensaver stays the
lowest-priority display owner, so exclusive mode, a full-display renderer and
folder navigation all pre-empt it; disabling or reloading the providing plugin
stops it and calls `OnStop()` before the assembly unloads; a config naming a
missing provider just means "no screensaver".

**Animated strips:** `RenderStrip` remains mandatory and must draw the current
animation state (it is still used for the authoritative repaint on attach, page
change and after a takeover), while `StripChanged` turns into "render the next
frame now" and resumes a session that ended with `Final`; the host raises its
global animation cap and lowers the per-strip push floor for a session asking
above the 30 fps default, up to its 120 fps ceiling; ticking yields to the
screensaver, full-display renderers, folder navigation, an exclusive provider
owning `SideDisplays`, and to swipe/paging on that strip.

## 1.19.0

Selective control override for exclusive mode. A provider no longer has to take
the whole device: it declares which control categories it overrides, and every
control it leaves out keeps running the user's normal page assignments — dial
commands, hardware buttons, side-strip labels and plugin strips, swipe-paging.
See [Exclusive Mode](Advanced-Exclusive-Mode#selective-control-override-scope).

**New contracts (additive — existing plugins unaffected)**

| Type | Purpose |
| --- | --- |
| [`ExclusiveControlScope`](Advanced-Exclusive-Mode#selective-control-override-scope) | `[Flags]` enum over the five control categories: `TouchButtons` (the centre grid / main display area), `SideDisplays`, `RotaryTurn`, `RotaryPress`, `SimpleButtons`, plus `None` and `All`. Each flag covers that control's input *and* its rendering. |

**[`IExclusiveModeProvider`](Advanced-Exclusive-Mode#iexclusivemodeprovider) additions**

| Member | Purpose |
| --- | --- |
| `ExclusiveControlScope Scope => ExclusiveControlScope.All` | Which controls this provider overrides. Default-implemented as `All`, so a provider that declares nothing keeps the pre-1.19 whole-device takeover. |

Host behavior worth knowing: `Scope` is re-read on **every input and every
redraw** and never cached, so a provider can narrow or widen its override while
running — raise `EntriesChanged` afterwards to force the repaint. Input callbacks
are only raised for owned categories, `BuildTouchEntries()` is filtered against
the scope (grid slots need `TouchButtons`, the two side-strip slots need
`SideDisplays`), and unclaimed slots keep their normal page content instead of
being cleared. Ownership itself is unchanged: still exactly one provider at a
time, and a narrow scope does not let a second plugin claim the remainder. A
throwing `Scope` getter falls back to `All`.

## 1.18.0

Full-display renderers. A plugin can take the **entire display** over and stream
raw BGRA framebuffers on the host's animation scheduler — the high-throughput
path for video and continuously animated full-screen content, next to
[exclusive mode](Advanced-Exclusive-Mode)'s per-slot tiles. See
[Full-Display Renderer](Advanced-Full-Display-Renderer).

**New contracts (additive — existing plugins unaffected)**

| Type | Purpose |
| --- | --- |
| [`IFullDisplayRenderer`](Advanced-Full-Display-Renderer#ifulldisplayrenderer) | The plugin's renderer: `TargetFps`, `IsActive`, `OnStart(surface)`, `OnStop()`, and `RenderFrame(buffer, frame)`. Called off the UI thread; produce asynchronously and copy the freshest frame. |
| [`IFullDisplayRenderSession`](Advanced-Full-Display-Renderer#requesting-the-display) | Ownership handle. `Release()` (idempotent, also `IDisposable`) stops the loop, calls `OnStop()` and restores the normal page; `IsActive` reports whether it still owns the display. |
| [`FullDisplaySurface`](Advanced-Full-Display-Renderer#the-frame-buffer) | Target geometry and layout: `Width`, `Height`, `Stride`, `PixelFormat` (`FullDisplayPixelFormat.Bgra8888`). |
| [`FullDisplayFrameContext`](Advanced-Full-Display-Renderer#timing) | Per-frame snapshot: `FrameNumber`, `Elapsed`, `Delta`, `EffectiveFps`, `Surface`, `CancellationToken`. |
| [`FullDisplayFrameResult`](Advanced-Full-Display-Renderer#renderframe-must-be-fast) | Return value of `RenderFrame`: `Skip()`, `Frame(n)`, `Final(n)`. The frame number is the host's dirty key for the device push. |

**[`IPluginHost`](API-Host-Services#ipluginhost) additions**

| Member | Purpose |
| --- | --- |
| `IFullDisplayRenderSession? RequestFullDisplayRenderer(IFullDisplayRenderer renderer)` | Takes the display over. Returns `null` when another renderer or exclusive mode already owns it, when there is no active device, or when the renderer's `OnStart` threw. |

Host behavior worth knowing: the device is fully taken over (buttons inert, **any
press ends the session**), a profile/workspace switch ends it without
auto-restart, turning the device off only **pauses** frames (the session stays
open, so keep your producer warm), and the host force-releases any session a
plugin still holds after `Shutdown()` — release it yourself anyway, so `OnStop`
runs while your code is fully alive.

## 1.17.0

Command-defined parameter defaults. A command can now ship a sensible starting
value per parameter, so an adjustment command (a volume or brightness step, for
example) comes up pre-filled in the settings editor instead of blank.

**[`CommandParameter`](API-Commands#commanddescriptor) additions**

| Member | Purpose |
| --- | --- |
| `string? DefaultValue` | Optional command-defined default, pre-filled by the host as the command is inserted into a sequence. `null` means no default — plugins built against an earlier SDK simply leave it unset. |

## 1.16.0

Command-picker metadata. The core's card-based command picker can show a proper
icon, subtitle and section per command and per category instead of the generic
fallback. Entirely cosmetic and never persisted — a plugin that sets none of it
still works exactly as before.

**[`CommandDescriptor`](API-Commands#commanddescriptor) additions**

| Member | Purpose |
| --- | --- |
| `string? Icon` | Material Design Icons glyph (a single code point) shown next to the command. `null` falls back to the category's icon. |
| `string? Description` | One-line subtitle under the command's name. |

**New contracts**

| Type | Purpose |
| --- | --- |
| [`CommandGroupDescriptor`](API-LoupixPlugin#getcommandgroups) | Per-category card metadata: `Group` (matching the commands' `CommandDescriptor.Group`), `Description`, `Icon`, `Section`. |
| `CommandGroupSection` | Which high-level section a category is filed under: `Core`, `Macros`, `Plugins` (default). |

**[`LoupixPlugin`](API-LoupixPlugin) additions**

| Member | Purpose |
| --- | --- |
| `virtual IReadOnlyList<CommandGroupDescriptor> GetCommandGroups()` | Returns the plugin's category descriptors. Defaults to none. |

## 1.15.0

Sequence-aware display commands. The first command of a `&&`-joined button
sequence can now see its siblings, so one tile can compose a layout from several
commands (one row or bar per command) instead of rendering only its own value.

**[`CommandContext`](API-Commands#commandcontext) additions**

| Member | Purpose |
| --- | --- |
| `IReadOnlyList<SequenceCommand> SequenceCommands` | All commands of the button's sequence in order, this rendering command first. Empty for single-command buttons; populated on the display/render path only (only the first command of a sequence renders). |

**New contracts**

| Type | Purpose |
| --- | --- |
| `SequenceCommand` | `record SequenceCommand(string Name, string[] Parameters)` — one command of the sequence with its positional parameters as parsed from the persisted string. |

## 1.14.0

Externally driven stateful buttons. A plugin can read and set the active state
of the core's multi-state buttons, so a button's visible state can follow
external truth (a connection that dropped, a scene that changed in OBS) instead
of only toggling on press.

**[`IPluginHost`](API-Host-Services#ipluginhost) additions**

| Member | Purpose |
| --- | --- |
| `IReadOnlyList<string> GetButtonStates(string commandName)` | State names of the first stateful button bound to `commandName`, in list order; empty when there is none. |
| `string? GetActiveButtonState(string commandName)` | The active state's name for that button, or `null` when no such button exists. |
| `bool SetActiveButtonState(string commandName, string stateNameOrId)` | Sets the active state — by name (case-insensitive) or id — on **every** stateful button bound to `commandName`. Returns `true` when a button was updated. |

## 1.13.0

Rotary command groups. A dynamic submenu can offer a single entry that fills a
rotary's left / right / press slots at once, instead of making the user assign
three related commands by hand. See [Dynamic Menus](Advanced-Menus#rotarygroup-assigning-a-whole-encoder-at-once).

**[`MenuNode`](Advanced-Menus#menunode) additions**

| Member | Purpose |
| --- | --- |
| `IReadOnlyDictionary<RotaryAction, MenuCommandRef>? RotaryGroup` | Marks the node as a rotary command group. The host applies each action's command to the matching slot of the selected encoder; omitted actions leave their slot untouched. A group node has no `CommandName` and no `Children`. Emit it only for the `RotaryEncoder` target. |

**New contracts**

| Type | Purpose |
| --- | --- |
| `RotaryAction` | The three slots of an encoder: `CounterClockwise` (left), `Clockwise` (right), `Press`. |
| `MenuCommandRef` | `CommandName` + `Parameters` — the same shape as a normal menu leaf; the host bakes it into the same command string. |

## 1.12.0

Animated touch buttons. A command can now drive a touch button from the host's
central animation scheduler at a target frame rate, instead of the fixed polling
interval used by [`IDisplayImageCommand`](API-Commands#idisplayimagecommand). The
plugin draws each frame onto the same [`IRenderCanvas`](API-Rendering) (90×90) and
tells the host whether anything changed, so unchanged ticks cost no device I/O.

**New contracts (additive — existing plugins unaffected)**

| Type | Purpose |
| --- | --- |
| [`IAnimatedDisplayCommand`](API-Commands#ianimateddisplaycommand) | Optional, independent command interface for a genuinely animated touch button. Exposes `TargetFps` and `RenderAnimatedFrame(ctx, canvas, frame)`. A command may implement both this and `IDisplayImageCommand` — the host prefers the animated path. |
| [`AnimationFrameContext`](API-Commands#ianimateddisplaycommand) | Per-frame timing snapshot: `FrameNumber`, `Elapsed`, `Delta`, `EffectiveFps`. Drive the visual from `Elapsed` so playback stays correct even when the host clamps the rate. |
| [`AnimationFrameInfo`](API-Commands#ianimateddisplaycommand) | Return value of `RenderAnimatedFrame`. Factory helpers `Skip()` (nothing changed), `Frame(n)` (drew, continue) and `Final(n)` (last frame of a one-shot). The frame number is the host's dirty key for the device push. |

This is a purely additive release: the assembly's `Major` is unchanged and no
existing member changed, so every 1.x plugin keeps loading and rebuilding is
optional — only a command that wants animation needs the new interface. (The
release also fixes an `MSB4044` pack error when the core app is published; that is
build-tooling only and has no effect on the plugin contract.)

## 1.11.0

Canvas-based rendering. Plugin render paths no longer return PNG bytes — the host
hands the plugin an [`IRenderCanvas`](API-Rendering) it draws onto with the host's
own primitives, so plugin text and symbols match the core font and symbol library.
`DrawImage(bytes)` remains as the full-custom escape hatch. (Versions 1.9.0 and
1.10.0 were development steps folded into this release.)

**New contracts**

| Type | Purpose |
| --- | --- |
| [`IRenderCanvas`](API-Rendering) | The drawing surface: `Clear`; rectangles, rounded rectangles, circles, ellipses, arcs, lines; `DrawText` (centered or `TextHAlign`/`TextVAlign`) + `MeasureText`; `DrawSymbol` (tint or `SymbolStyle`); `DrawImage` (aspect-fit, + opacity/tint overload with same-array decode caching); a `PushTransform`/`PopTransform`/`Translate`/`Rotate`/`Scale` stack. |
| [`SymbolStyle`](API-Rendering#symbolstyle) | Outline / drop-shadow / linear-gradient / rotation styling for the `DrawSymbol` overload. |
| [`TextHAlign`](API-Rendering#texthalign--textvalign) / `TextVAlign` | Independent horizontal/vertical text alignment for the box `DrawText` overload. |

**Changed contracts (rebuild required)**

| Member | Change |
| --- | --- |
| [`IDisplayImageCommand`](API-Commands#idisplayimagecommand) | `byte[]? GetImage(ctx)` + `string? GetText(ctx)` replaced by `bool RenderImage(CommandContext ctx, IRenderCanvas canvas)`. The command's output is now a live, host-owned touch-button layer (movable/scalable in the editor, content read-only). |
| [`ISideStripSession.RenderStrip`](Advanced-Side-Strips#isidestripsession) | `byte[]? RenderStrip()` → `bool RenderStrip(IRenderCanvas canvas)`. |
| [`ISegmentStripSession.RenderSegment`](Advanced-Side-Strips#segment-override-segmented-mode) | `byte[]? RenderSegment(int)` → `bool RenderSegment(int rotaryIndex, IRenderCanvas canvas)`. |

[`PluginColor`](API-Rendering#plugincolor) gained `Transparent`. The assembly's
`Major` is unchanged, so non-rendering plugins keep loading; only a plugin that
implements one of the three changed render members must rebuild against 1.11.0.

## 1.8.0

Side strips. A plugin can render and own a Razer Stream Controller side display
strip (or a single dial segment of one) while the rest of the device keeps
working. See [Side Strips](Advanced-Side-Strips). (Version 1.7.0 was skipped.)

**New contracts**

| Type | Purpose |
| --- | --- |
| [`ISideStripProvider`](Advanced-Side-Strips#isidestripprovider) | Discoverable, stateless renderer + session factory bound to a strip in plugin-override mode. `Id` (persisted, orphan-safe) + `Title` + `CreateSession`. |
| [`ISideStripSession`](Advanced-Side-Strips#isidestripsession) | One live per-side attachment: `RenderStrip`, `StripChanged`, `OnStripTapped`, `OnStripSwiped`; `IDisposable`. |
| [`ISegmentStripProvider`](Advanced-Side-Strips#segment-override-segmented-mode) / `ISegmentStripSession` | Render an individual dial's strip segment in the host's segmented mode (`RenderSegment`); the rest stay host-rendered. |
| [`SideStripContext`](Advanced-Side-Strips#sidestripcontext) / `SideStripRotary` | Strip geometry (`Side`/`Width`/`Height`), the adjacent dials' labels + bound commands, and `RequestNextPage`/`RequestPreviousPage` callbacks. |
| `StripSide` / `StripSwipeDirection` | Which strip a session drives (`Left`/`Right`); vertical swipe direction (`Up`/`Down`). |

**[`LoupixPlugin`](API-LoupixPlugin) additions**

| Member | Purpose |
| --- | --- |
| `virtual IEnumerable<ISideStripProvider> GetSideStripProviders()` | Returns the plugin's side-strip providers; collected after `Initialize` alongside `GetCommands`. Defaults to none. |

## 1.6.0

Full-device takeover: a plugin can now seize the entire device for a HUD,
overlay, screensaver, or video, and pick how the host pushes frames to it.
(Version 1.5.0 was skipped — there is no 1.5.0 release.)

**New contracts**

| Type | Purpose |
| --- | --- |
| [`IExclusiveModeProvider`](Advanced-Exclusive-Mode#iexclusivemodeprovider) | Plugin-supplied controller for the global exclusive mode. While active, the host suppresses page mappings, freezes folder navigation, and routes every hardware input to the provider. `RenderMode` and `SingleTileSlot` are default-implemented, so the contract is forward-compatible. |
| [`ExclusiveRenderMode`](Advanced-Exclusive-Mode#exclusiverendermode) | How the host pushes a provider's frames: `FullScreen` (default — one composited blit + `DRAW`), `Grid`, `DirtyTiles` (only changed tiles), `SingleTile`. The lever for higher frame rates. |

**[`IPluginHost`](API-Host-Services#ipluginhost) additions**

| Member | Purpose |
| --- | --- |
| `bool RequestExclusiveMode(IExclusiveModeProvider provider)` | Hands the active device to `provider`. Returns `false` if another provider already owns it (no stealing); on success the host calls `provider.OnEnter()` before returning `true`. |
| `void ReleaseExclusiveMode(IExclusiveModeProvider provider)` | Releases exclusive mode. No-op unless `provider` is the current owner; on a match the host calls `provider.OnExit()` and restores the normal page. |
| `bool IsInExclusiveMode { get; }` | `true` while any provider currently owns the active device. |

## 1.4.0

Host surface for browser launches and transient touch feedback, plus two
forward-compatible command contracts.

**[`IPluginHost`](API-Host-Services#ipluginhost) additions**

| Member | Purpose |
| --- | --- |
| `bool OpenBrowser(string url)` | Opens `url` in the user's default browser. Host abstracts OS specifics (Windows shell-execute, Linux `xdg-open`) so OAuth flows don't need per-plugin platform branches. |
| `void OverlayTouchText(int slot, string text, TimeSpan duration)` | Temporarily paints `text` on the touch slot at `slot` and restores the slot's normal content after `duration`. Fire-and-forget; later calls on the same slot supersede pending restores. |
| `int GetTouchSlotForRotary(int rotaryIndex)` | Returns the touch slot adjacent to the rotary at `rotaryIndex`, or `-1` when the active device has no such neighbour. Pair with `OverlayTouchText` for value-flash feedback without hard-coding device geometry. |

**[`CommandContext`](API-Commands#commandcontext) additions**

| Member | Purpose |
| --- | --- |
| `int? SourceIndex` | Identifier of the originating control when `Target` denotes an indexed source (rotary index for `RotaryEncoder`, touch slot for `TouchButton`, simple-button index for `SimpleButton`). `null` for chained or CLI invocations. |

**New command contracts (forward-compatible)**

| Type | Purpose |
| --- | --- |
| [`IAdjustmentCommand`](API-Commands#iadjustmentcommand) | Rotary-encoder value adjustment — turn invokes `ApplyAdjustment`, press invokes `ApplyReset`. Safe to implement now; the host wires it up when available. |
| [`IDisplayImageCommand`](API-Commands#idisplayimagecommand) | Renders a dynamic PNG on a touch button. Safe to implement now alongside `IDisplayCommand` for graceful fallback. |

## 1.3.0

Display-only setting headers and persisted-key enumeration.

**[`PluginSettingKind`](Advanced-Settings-Page) additions**

| Member | Purpose |
| --- | --- |
| `Heading` | Display-only section header in dynamically built settings pages. Carries no value; used to group related controls. |

**[`IPluginSettings`](API-Host-Services#ipluginsettings) additions**

| Member | Purpose |
| --- | --- |
| `IEnumerable<string> Keys { get; }` | Enumerates every key currently present, in undefined order. Use it to discover prefixed entries — e.g. `Keys.Where(k => k.StartsWith("alias:"))` — without tracking them in a separate index. |
