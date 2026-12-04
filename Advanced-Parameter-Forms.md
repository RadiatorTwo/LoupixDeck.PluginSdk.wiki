# Parameter forms

A plain parameter is a text box, a checkbox or a fixed enum list. When the fields depend on
something only the plugin knows at runtime, such as the scenes an application has right now, or a
field that only applies once a checkbox is ticked, declare a **form parameter** instead. The plugin
describes the form's fields while the user edits the command. The host draws them and stores what
the user enters with the command. *(1.39.0)*

## Declaring a form

Mark one parameter with `IsForm` and implement `IParameterFormCommand` on the command:

```csharp
internal sealed class SwitchSceneCommand(ObsClient obs) : IParameterFormCommand
{
    public CommandDescriptor Descriptor { get; } = new()
    {
        CommandName = "Obs.SwitchSceneForm",
        DisplayName = "Switch scene",
        Group = "OBS",
        Parameters = [new CommandParameter("Options", typeof(string)) { IsForm = true }],
    };

    public ButtonTargets SupportedTargets => ButtonTargets.TouchButton | ButtonTargets.SimpleButton;

    public async Task<ParameterForm?> GetForm(ParameterFormRequest request)
    {
        IReadOnlyList<string> scenes = await obs.GetScenesAsync();
        bool fade = request.Values.TryGetValue("fade", out string? f) && f == "true";
        return new ParameterForm
        {
            Fields =
            [
                new FormField
                {
                    Name = "scene", Label = "Scene", Kind = FormFieldKind.Choice, Required = true,
                    Choices = scenes.Select(s => new FormChoice(s, s)).ToList(),
                },
                new FormField { Name = "fade", Label = "Fade", Kind = FormFieldKind.Check },
                new FormField
                {
                    Name = "duration", Label = "Fade time (ms)", Kind = FormFieldKind.Integer,
                    Minimum = 0, Maximum = 5000, Step = 100, Enabled = fade,
                },
            ],
        };
    }

    public Task Execute(CommandContext ctx)
    {
        IReadOnlyDictionary<string, string> options = ParameterFormValues.Parse(ctx.Parameters[0]);
        return options.TryGetValue("scene", out string? scene) ? obs.SwitchAsync(scene) : Task.CompletedTask;
    }
}
```

A few rules baked into this sample:

- The parameter's value is a JSON object of field name to string value, e.g.
  `{"scene":"Intro","fade":"true","duration":"300"}`. `ParameterFormValues.Parse` reads it and
  never throws. It returns an empty map for an empty or hand-broken value.
- `GetForm` runs when the user opens the command in the editor and whenever another parameter of
  the command changes. `FormValueChanged(request, fieldName)` runs after each edit of a field. By
  default it calls `GetForm` again, as here, so the duration field follows the checkbox.
- Return `null` when the command has no form for the current parameters. The host then hides the
  parameter.
- Field names are stored in saved commands. Keep them stable, as you keep `CommandName` stable.

## The form

| Member | Notes |
|---|---|
| `ParameterForm.Fields` | The fields, top to bottom. |
| `FormField.Name` | Key in the stored values. |
| `FormField.Label` / `Description` / `Placeholder` | Label next to the field, help text under it, hint in an empty text field. |
| `FormField.Kind` | How the host draws it — see below. |
| `FormField.Required` | Marks the field as one the user must fill in. The host does not block saving. |
| `FormField.Enabled` | `false` shows the field but locks it. |
| `FormField.Value` | The value to show. `null` keeps what the user entered. Set it to fill in a default or to change a value in answer to another field. The host stores a value you set. |
| `FormField.Choices` | `FormChoice(Value, Label)` items of a `Choice` field. A stored value that is not among them stays visible and selected. |
| `FormField.Minimum` / `Maximum` / `Step` | Bounds and step of a number or slider. A slider without `Maximum` ends at 100. |

| `FormFieldKind` | Drawn as | Stored value |
|---|---|---|
| `Text` | Text box | The text |
| `Integer` / `Number` | Number box | Invariant number, dot as separator |
| `Choice` | Drop-down | The chosen `FormChoice.Value` |
| `Check` | Checkbox | `true` / `false` |
| `Slider` | Slider with its value | Invariant number |
| `Key` | Text box with a record button | A key combination in `IPluginInput` syntax, e.g. `Ctrl+Shift+T` |
| `File` / `Directory` | Text box with a browse button | The local path |

## The request

| Member | Notes |
|---|---|
| `Parameters` | Every positional parameter as currently entered, the form's JSON included, in declaration order. Use it when the form depends on another parameter. |
| `ParameterName` | The form parameter the request is about. |
| `Values` | The form's current values, already parsed. In `FormValueChanged` it holds the new value of the changed field. |

## Timing and threads

The host calls both methods off the UI thread and waits up to five seconds. A timeout or an
exception is logged. The form then stays as it was, and an editor that is opening shows no form.
When the user types, the host sends one request per change and draws only the answer to the latest
request. Keep the methods fast, and cache slow lookups.

## On an older host

A host older than 1.39 does not know `IsForm`. It shows the parameter as a text box that holds the
JSON, and passes it to `Execute` unchanged. Old and new commands therefore keep working on either
host.

## Next steps

- [Commands](API-Commands) — `CommandDescriptor` and `CommandParameter`.
- [Dynamic menus](Advanced-Menus) — a menu entry can pre-fill the form's JSON as a parameter value.
