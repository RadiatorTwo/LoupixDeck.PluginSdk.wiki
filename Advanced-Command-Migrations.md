# Command migrations

*Since SDK 1.25.0.*

A plugin that replaces commands leaves its users behind. Say you had three
commands on a dial — `Foo.Up`, `Foo.Down`, `Foo.Mute` — and replace them with one
[`IAdjustmentCommand`](API-Commands#iadjustmentcommand). New assignments use the
new command, but every dial your users already configured keeps the old triad. It
still works, so nothing is broken; it also never gains the new behaviour, and you
can never retire the old shape.

`GetCommandMigrations()` describes that replacement once and lets the host rewrite
those dials.

```csharp
public override IEnumerable<CommandMigration> GetCommandMigrations()
{
    yield return new CommandMigration
    {
        Id   = "volume-dial",
        From = new Dictionary<RotaryAction, string>
        {
            [RotaryAction.CounterClockwise] = "Foo.Down",
            [RotaryAction.Clockwise]        = "Foo.Up",
            [RotaryAction.Press]            = "Foo.Mute",
        },
        To         = "Foo.Volume",
        Parameters = new Dictionary<string, string>
        {
            ["deviceId"] = "{deviceId}",   // carried over from the old binding
            ["step"]     = "{step}",
        },
    };
}
```

| Member | Notes |
|---|---|
| `Id` | Stable, unique within your plugin. The host records `"{pluginId}:{Id}"` in the device config once the rule has run. Never reuse an id for a different rule. |
| `From` | The old binding, one **command name** per gesture — no parameters. |
| `To` | The command name the whole dial is rewritten to, on all three gestures. |
| `Parameters` | Values for the new command's parameters, by name. `"{oldName}"` carries the value the old binding held for that parameter; anything else is a literal. A parameter you leave out falls back to the default the new command declares. |

## What the host guarantees

- **A rule runs at most once, ever.** The id is recorded even when the rule
  matched nothing, so a user who deliberately rebuilds the old binding by hand
  afterwards keeps it. That is also why the id must be stable.
- **Only an exact match is rewritten.** Every gesture named in `From` must carry
  that command *on its own* — not as part of a `&&` chain — and the parameter
  values they share must agree. A gesture the rule does not name must be empty.
  A dial with a macro on its press slot, a chain, or two gestures pointing at
  different targets is left alone.
- **The config is backed up first**, to `<config>.premigration.<timestamp>.bak`,
  before the only write.
- **Failure changes nothing.** A rule whose `To` is not registered is skipped
  (an incomplete install can never blank a dial), a throwing plugin contributes
  no rules, and a failed backup aborts the whole migration.
- **Scope is the rotary bindings** of every profile and workspace. Macros, the
  CLI, page wraps and touch or simple buttons are not touched — keep the old
  commands registered for those.

## Rules of thumb

- Keep the old commands. A migration moves dials; it does not delete an API.
  `CommandName` stays a stable public id (see [Commands](API-Commands)).
- One rule per replacement, not per release. Rules can stay in place forever:
  once a dial has been rewritten it no longer matches, and a user who never had
  the old binding is unaffected.
- Write the rule when you ship the replacement, not later — a user who assigns
  the old command in the meantime is a user you have decided not to migrate.
