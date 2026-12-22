# Contributing to PodcastTool

PodcastTool is a plugin tool of the AIOrchestrator engine: the hosts load it from
`Tools/PodcastTool/` at runtime. [README.md](README.md) covers what the tool does; this file lists
the rules a change must respect.

## AIOrchestrator contract

The plugin must remain compatible with the rules in `AGENT_TOOLS_GUIDE.md` of the AIOrchestrator
project (sibling checkout: `../AIOrchestrator/API/AGENT_TOOLS_GUIDE.md`). Whoever modifies the tool
must follow the checklist in `TOOL_CHECKLIST.md` of the AIOrchestrator project
(`../AIOrchestrator/API/TOOL_CHECKLIST.md`).

## Rules for this plugin

- The class derives from `BaseAgentTool` and keeps `[ToolPurpose(ToolPurpose.Podcast)]`.
- Public methods and their XML docs **are** the agent's surface: no public method without docs,
  and a public method is never renamed (the model calls it by that name).
- AnyCPU, no `RuntimeIdentifier`, `GenerateDocumentationFile` stays on.
- The plugin folder never carries `AIOrchestrator.dll` or its dependency graph; only the plugin's
  unique dependencies ship with it.
- No state is written into `Tools/PodcastTool/` or next to the host executable; persist under the
  sandbox workspace or the host's `PersistentData\`/app-data folders.
- A new metadata goes in a class attribute (or a `virtual` member with a default) — never an
  `abstract` member: the dlls already shipped must keep loading.
- Nested harness projects stay excluded from the library compile.
- The date-based version (`1.yy.MM.dd`) stays unchanged.
- **The TTS engine belongs to the host.** The plugin calls the shared `KokoroTts`; the
  `kokoro.onnx` model and the voices are provisioned by the host build. Never ship them in the
  plugin folder. The pipeline and audio-mixing notes are in `docs-dev/`.

## Build and run

```powershell
dotnet build PodcastTool.csproj
dotnet run --project PodcastTool.Harness/PodcastTool.Harness.csproj
```

`PodcastTool.Harness` is a console application, excluded from the library compile.

## Release

Publish a `v*` tag: `plugin-release.yml` creates the GitHub Release zip for the hosts and
`publish.yml` pushes the `Graphene.PodcastTool` NuGet package. Update this plugin's `version` in
`Graphene-Lab/AgentBridge-PluginStore` (`v1/plugins.json`) on every release. The GitHub Release zip
must exist before any host release that must ship it.
