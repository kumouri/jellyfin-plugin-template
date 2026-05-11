# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project intent

This repo is the upstream Jellyfin plugin template, being adapted into a plugin that:

1. Automatically attaches actors to imported movies based on pattern matching (e.g. filename / path / metadata patterns → actor list).
2. Adds advanced actor support to Jellyfin — filtering libraries by actor, etc.
3. (Stretch / likely upstream) Adds regex support to Jellyfin's search. This almost certainly cannot live in a plugin — Jellyfin's search is in the server core, so this would need a contribution to `jellyfin/jellyfin` rather than this repo. Flag it if the user asks to implement it here.

The current code in `Jellyfin.Plugin.Template/` is still the unmodified template (placeholder `Name = "Template"`, default GUID, demo `SomeOptions` / `AnInteger` / `AString` config). Treat it as a starting skeleton, not as production code — early work will involve renaming the plugin, replacing the GUID, and replacing the demo config with actor-matching rules.

## Build, run, debug

The `.sln` lives at the repo root; the project is in `Jellyfin.Plugin.Template/`.

- Build (matches CI): `dotnet publish Jellyfin.Plugin.Template.sln /property:GenerateFullPaths=true /consoleloggerparameters:NoSummary`
- Debug build + deploy to local Jellyfin: VS Code task `build-and-copy` (chains `build` → `make-plugin-dir` → `copy-dll`). It publishes Debug and copies `Jellyfin.Plugin.Template/bin/Debug/net9.0/publish/*` into `${LOCALAPPDATA}/jellyfin/plugins/Jellyfin.Plugin.Template/` on Windows (or `$HOME/.local/share/jellyfin/plugins/...` on Linux).
- Launch Jellyfin under the debugger: VS Code `Launch` config in `.vscode/launch.json`. It expects sibling clones of `jellyfin` and `jellyfin-web` (paths configurable in `.vscode/settings.json` via `jellyfinDir`, `jellyfinWebDir`, `jellyfinWindowsDataDir`, `jellyfinLinuxDataDir`).
- Tests: none currently. CI runs `.github/workflows/test.yaml` (the shared `jellyfin-meta-plugins` test workflow), but no test project exists yet — adding one means a new `*.Tests` csproj added to the solution. Once added, `dotnet test Jellyfin.Plugin.Template.sln` will run it, and a single test is `dotnet test --filter "FullyQualifiedName~TestName"`.

## Version pinning — read this before touching csproj or build.yaml

Four places pin Jellyfin / .NET versions and must stay in lockstep. Currently all aligned on **Jellyfin 10.11.8 / net9.0**:

| File | What it pins | Current value |
|---|---|---|
| `Jellyfin.Plugin.Template/Jellyfin.Plugin.Template.csproj` | `TargetFramework` + `Jellyfin.Controller` / `Jellyfin.Model` NuGet versions | `net9.0`, Jellyfin `10.11.8` |
| `build.yaml` (the plugin manifest, **not** the GitHub workflow) | `framework` + `targetAbi` Jellyfin advertises to the server | `net9.0`, `10.11.0.0` |
| `.vscode/tasks.json` + `.vscode/launch.json` | The `bin/.../netX.0/publish` paths it copies from / the jellyfin.dll path it launches | `net9.0` |
| `README.md` | Example versions shown to new authors | `.NET SDK 9.0`, Jellyfin `10.11.8` |

The Jellyfin server enforces `targetAbi` at load — if `targetAbi` is greater than the user's server version, the plugin shows as `NotSupported` and won't register. `targetAbi: 10.11.0.0` is the minimum-compatible baseline (any 10.11.x server can load this), while `Jellyfin.Controller`/`Jellyfin.Model` are pinned to the latest patch (`10.11.8`) for compile-time API surface. When bumping Jellyfin: update all four locations together, then `dotnet build Jellyfin.Plugin.Template.sln` to verify (the latest NuGet versions are at https://www.nuget.org/packages/Jellyfin.Controller). Also: `Jellyfin.Controller`/`Jellyfin.Model` package references **must** have `<ExcludeAssets>runtime</ExcludeAssets>` — without it the plugin won't register correctly (this was the fix in commit 6277846).

## Plugin architecture (Jellyfin-specific big picture)

A Jellyfin plugin is a netX.0 class library that the server discovers at startup, instantiates, and integrates via DI. The shape is fixed by the framework:

- **`Plugin.cs`** — single entry point inheriting `BasePlugin<PluginConfiguration>`. Must override `Name` and `Id` (a stable GUID — changing it disconnects the plugin from previously-saved config). Stores itself in `static Plugin? Instance` so the rest of the codebase can reach config without DI. Implements `IHasWebPages` to expose `Configuration/configPage.html` (registered as an `EmbeddedResource` in the csproj — note the resource path uses the project's root namespace and dotted folder path).
- **`Configuration/PluginConfiguration.cs`** — inherits `BasePluginConfiguration`. Public properties become serialized settings; defaults go in the constructor. Jellyfin handles persistence (XML in the server's plugin config dir). For this project's actor-matching plugin, the demo `TrueFalseSetting` / `AnInteger` / `AString` / `SomeOptions` will be replaced with the rule list (patterns → actors) and feature toggles.
- **`Configuration/configPage.html`** — the dashboard config UI. Renders inside the Jellyfin admin shell, talks to its config via the Jellyfin web API (`ApiClient.getPluginConfiguration` / `updatePluginConfiguration`).
- **Functionality is wired by implementing interfaces** the server scans for. The template implements none yet. For the planned features, the likely interfaces are:
  - `ILibraryPostScanTask` or `IServerEntryPoint` / `IHostedService` (for actor auto-attach after import). Note: `IHostedService` registration goes via `IPluginServiceRegistrator` — the main `Plugin` class itself cannot also be `IHostedService`.
  - `ControllerBase` REST controllers (for advanced actor filtering APIs that the web UI calls).
  - Inject `ILibraryManager`, `IUserManager`, `IItemRepository`, `ILogger<T>` etc. via constructor — these are populated by Jellyfin's DI container.

## Code style enforcement

- `TreatWarningsAsErrors`, `AnalysisMode=AllEnabledByDefault`, `Nullable=enable`, `GenerateDocumentationFile=true` are all on in the csproj. **A missing XML doc comment is a build failure**, as is any analyzer warning. Public APIs need `///` comments.
- Active analyzers: `StyleCop.Analyzers`, `SerilogAnalyzer`, `SmartAnalyzers.MultithreadingAnalyzer`. The shared Jellyfin ruleset is at `../jellyfin.ruleset` (project-relative, lives at repo root).
- `.editorconfig` at repo root governs whitespace / brace style — respect it.

## CI

`.github/workflows/build.yaml` and `test.yaml` both delegate to reusable workflows in `jellyfin/jellyfin-meta-plugins`. They trigger on push/PR to `master` (skipping `**/*.md`). The publish workflow uses `build.yaml` (the manifest) metadata.
