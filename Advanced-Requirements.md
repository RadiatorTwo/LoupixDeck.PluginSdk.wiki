# Requirements

*Since SDK 1.27.0.*

A plugin that needs something from the system — an external tool, a service, a
package the distribution does not install by default — can tell the host what is
missing. Without it the plugin loads, registers nothing useful and looks like it
does nothing; with it the user sees why and how to fix it. A plugin opts in by
implementing `IPluginRequirements` on its `LoupixPlugin` subclass. Plugins that
do not implement it behave exactly as before.

```csharp
public sealed class AudioPlugin : LoupixPlugin, IPluginRequirements
{
    public IReadOnlyList<PluginRequirement> GetRequirements() =>
    [
        new PluginRequirement
        {
            Id = "pactl",
            Name = "pactl (PulseAudio utilities)",
            IsMet = OperatingSystem.IsWindows() || ToolExists("pactl"),
            Message = "pactl is missing, so audio commands are unavailable.",
            InstallHint = "Install the package pulseaudio-utils."
        }
    ];

    // ...
}
```

## IPluginRequirements

| Member | Purpose |
| --- | --- |
| `IReadOnlyList<PluginRequirement> GetRequirements()` | Evaluates the requirements right now. Include met requirements too; only unmet ones raise anything. |

The host calls it after the plugin has loaded and again on demand — when the
Plugins page opens or the Linux Doctor runs — always on a worker thread, never
on the startup path. Keep it quick, and do not throw: a call that throws is
treated as "no requirements reported". Probe the system inside the call instead
of caching the answer, so a fixed requirement reads as met on the next check
without restarting LoupixDeck.

## PluginRequirement

| Member | Purpose |
| --- | --- |
| `string Id` | Stable identifier, for example `pactl`. The host remembers which unmet requirements it already told the user about by id; do not change it between releases. |
| `string Name` | Short display name. |
| `bool IsMet` | Whether the requirement is satisfied right now. |
| `string? Message` | What is wrong. Ignored when met. |
| `string? InstallHint` | How to fix it, for example the package to install. |

Write `Name`, `Message` and `InstallHint` in English. The host translates them
through the plugin's own `strings.<code>.json`, keyed by the English text, the
same way as command descriptors (see [`Tr`](API-Host-Services#translating-runtime-text)).

## Where the user sees it

| Place | What happens |
| --- | --- |
| Plugins page | The plugin's row shows *Needs attention* instead of a plain loaded state, and its details list every unmet requirement with the message and the install hint, and a **Check again** button evaluates them once more — the way to confirm a fix on Windows, where there is no Doctor. |
| Main window | A dismissible notice in the strip under the device switcher, one per affected plugin, with a **Details** button that opens the plugin's page. A dismissed notice stays hidden until the set of unmet requirements of that plugin changes — a new one appears, or everything was fixed and something went missing again. |
| Linux Doctor | One warning check per unmet requirement in the *Plugins* category, with the install hint as the fix text. |

Plugins cannot post free-form notices; requirements are the only way for a
plugin to put a message in the main window.
