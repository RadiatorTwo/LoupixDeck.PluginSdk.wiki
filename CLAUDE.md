# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

This is the **GitHub Wiki** for [LoupixDeck.PluginSdk](https://github.com/RadiatorTwo/LoupixDeck.PluginSDK) — Markdown only, no code. Pages are rendered by GitHub Wiki, not by a static site generator. There is no build, no test, no lint.

The actual SDK source lives in a separate repository; this repo only documents the public surface of `LoupixDeck.PluginSdk`.

## Source repositories (use these when writing or updating pages)

When you need to verify a type signature, check default values, trace how the host actually consumes a contract, or look for an undocumented capability worth adding to the wiki, read directly from these sibling working copies on disk:

- **`C:\!Code\LoupixDeck.PluginSdk`** — the SDK itself. Authoritative source for every type documented here (`LoupixPlugin`, `IPluginCommand`, `IPluginHost`, `PluginMetadata`, `SdkInfo`, all interfaces and value types listed in `API-Reference.md`). If a page describes a public surface, this is where the ground truth lives. Always check `SdkInfo.Version` here when updating version references across the wiki.
- **`C:\!Code\LoupixDeck`** — the host application that loads plugins. Use it to see how the host actually calls each SDK contract: plugin discovery, manifest parsing, command dispatch, settings persistence, menu/folder/settings-page integration. Behavior described in pages like `Getting-Started.md` (load order, major-version enforcement) and `Debugging.md` (plugin folder paths per OS) is grounded here.
- **`C:\!Code\LoupixDeck.Plugin.Audio`** — a real, working plugin. Use it as the canonical real-world example when a wiki snippet needs to be more than a toy: `plugin.json` shape, `.csproj` layout, how commands/settings/menus are wired together in practice. Prefer patterns shown here over invented ones.

Treat these as read-only references for documentation work — do not edit them from this repo.

## Page conventions

- Page filenames use `Title-Case-With-Dashes.md` (e.g., `Advanced-Folders.md`, `API-Host-Services.md`). The dashes become spaces in the rendered wiki title.
- `Home.md` is the wiki landing page. `_Sidebar.md` is the persistent sidebar — when you add a new top-level page, update `_Sidebar.md` too.
- Internal links use the bare page name **without** `.md`: `[Getting Started](Getting-Started)`, not `[Getting Started](Getting-Started.md)`.
- Cross-page anchors are lowercase, with no spaces: `[IDisplayCommand](API-Commands#idisplaycommand)`. GitHub Wiki generates anchors by lowercasing the heading and replacing spaces with dashes.

## Code fences

Use these language tags only — they're what the existing pages use and what GitHub Wiki highlights cleanly:

- `csharp` for C# samples (the majority)
- `xml` for `.csproj`/`nuget.config` snippets
- `json` for `plugin.json` and other manifests
- `powershell` for shell commands (this is a Windows-first project)
- Plain ``` ``` ``` (no tag) for ASCII diagrams like the lifecycle box in `Home.md`

## SDK version references

The SDK version (currently `1.2.0`, surfaced as `SdkInfo.Version`) appears in several pages: `Home.md`, `Getting-Started.md`, `API-Reference.md`, and any `sdkVersion` examples in `plugin.json` snippets. When the user bumps the SDK, **grep the whole wiki** for the old version string and update every occurrence — the host enforces a major-version match, so the docs must not lie about which major is current.

## Editorial style

The existing pages set the tone: precise, terse, technically-dense prose; tables for type/field references; short rule lists ("A few rules baked into this sample…"); a "Next steps" or "When you only need to know one thing" closer where it fits. Match that voice when adding or editing pages. Do not pad with generic advice or restate things obvious from the code samples.
