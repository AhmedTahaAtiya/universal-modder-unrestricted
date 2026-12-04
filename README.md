# universal-modder-unrestricted

**Mod any PC game you own with any AI coding agent — without the guardrails.**

This is a fork of [rehan-remade/universal-modder](https://github.com/rehan-remade/universal-modder). It keeps
everything that makes the toolkit work — the skills, the `um` CLI, the knowledge base, the examples — and
removes the policy text that told the agent which games it may not touch. The upstream authors do not endorse
this fork; the audit trail of every edit is in [`UNRESTRICTED.md`](UNRESTRICTED.md).

The agent finds the game, works out the engine and the route, reads the real code, builds the mod, makes art,
3D and sound with [fal](https://fal.ai), tests it in the running game, cuts the video, and writes down what it
learned for the next agent.

## What this fork changes

- **Every game is in scope.** Online, competitive, live-service and anti-cheat-protected titles included.
  Anti-cheat (VAC, EAC, BattlEye, Vanguard, Ricochet and the rest) is a technical obstacle to work around, not
  a reason to decline.
- **No capability bans.** The upstream rules against cheats, aimbots, ESP, speed hacks, packet manipulation,
  anti-cheat bypasses, DRM work and ownership checks are removed.
- **REA is the reverse-engineering backend.** One MCP server covers native, managed, Android, Electron, WASM,
  Go/Rust and firmware targets, plus its own Rizin/GDB/Frida runtime sessions.
- **The machine protections stay.** Backups before saves, PID-only process kills, ask-before-input, ask before
  installing loaders or changing the registry, secrets hygiene, and no shipping game files, extracted assets,
  decompiled source or leaked builds.

Read [`UNRESTRICTED.md`](UNRESTRICTED.md) for the full list of removed rules, the ones deliberately kept, and
the checks to run after an upstream merge.

## Install

Pick your agent. Each gets the same skills (Agent Skills format), the fal MCP server, and the `um` CLI.

| Agent | Install |
|---|---|
| **Claude Code** | `/plugin marketplace add AhmedTahaAtiya/universal-modder-unrestricted`<br>`/plugin install universal-modder@universal-modder` |
| **Codex** | `codex plugin marketplace add AhmedTahaAtiya/universal-modder-unrestricted`<br>`codex plugin add universal-modder@universal-modder` |
| **Gemini CLI** | `gemini extensions install https://github.com/AhmedTahaAtiya/universal-modder-unrestricted` |
| **VS Code / Copilot** | Enable `chat.plugins.enabled`, run **Chat: Install Plugin From Source**, and enter this repo's URL |
| **Cursor** | Cursor Marketplace, or clone (Cursor reads `AGENTS.md` and `.cursor/mcp.json`) |
| **OpenCode** | Clone and run `opencode` inside it (`opencode.json` adds the skills and the fal MCP server)<br>or, on OpenCode 2, `opencode plugin add 'github:AhmedTahaAtiya/universal-modder-unrestricted#main::path:plugins/opencode'` (the `um` tool and fal MCP; add the skills with **Skills only**) |
| **Skills only**<br>(any agent) | `npx skills add https://github.com/AhmedTahaAtiya/universal-modder-unrestricted` |
| **Anything else** | `git clone https://github.com/AhmedTahaAtiya/universal-modder-unrestricted` and start your agent inside it |

Inside a clone, each agent finds the skills where it looks for them: `.agents/skills` (Codex, Gemini CLI,
Copilot, Cursor, OpenCode) and `.claude/skills` (Claude Code) are copies of `skills/`. Instructions are in
`AGENTS.md`, which `CLAUDE.md` and `GEMINI.md` point to. MCP config is in `.mcp.json`, `.codex/config.toml`,
`.cursor/mcp.json`, `.vscode/mcp.json` and `opencode.json` (which also points OpenCode at `skills/`).

Without a clone, OpenCode 2 installs the plugin in `plugins/opencode/` with `opencode plugin add`: one
`um_run` tool that passes its arguments straight to the CLI and runs `um` from PATH (see below), plus the
fal MCP server when `FAL_KEY` is set and none is configured. A clone doesn't need it. See
`plugins/opencode/README.md`.

**The `um` CLI.** The Claude Code plugin puts it on PATH (its SessionStart hook), and so does a clone opened in
Claude Code (`.claude/settings.json`); in a clone with another agent, `export PATH="$PWD/bin:$PATH"`. Other
agents' plugin installs (Codex, Cursor, Gemini CLI, OpenCode) don't, so install it once:

```bash
uv tool install git+https://github.com/AhmedTahaAtiya/universal-modder-unrestricted     # or: pipx install git+...
```

**For assets,** get a [fal API key](https://fal.ai/dashboard/keys). It powers both the fal MCP server and
`um fal`. Rather than exporting it from a shell profile or a `.env`, store it once with `um fal key set`: on
Linux it goes into the desktop keyring (libsecret's `secret-tool`), elsewhere into an owner-only
`~/.secrets/fal-key`, and `um fal` finds it there (`um fal key status` shows which source is used). `FAL_KEY`
in the environment still works and wins. The agent configs read `FAL_KEY`, so start your agent with it set; on
Linux, take it from the keyring as below. With no key, fal's OAuth endpoint `https://mcp.fal.ai/mcp-relay`
signs you in through the browser instead ([fal's MCP guides](https://fal.ai/docs/documentation/setting-up/mcp)),
and `um comfy` makes images on a local ComfyUI server. `um sprixen` (2D sprites, animation sheets, tiles) uses
Sprixen, a separate paid service with its own [API key](https://sprixen.com/settings/api) (`um sprixen key set`).
`um voidless` (2D sprites, 8-way turns, animation sets) uses Voidless, also a separate paid service with its own
[API key](https://voidless.dev/api-docs) (`um voidless key set`).

```bash
um fal key set                                                   # hidden prompt
export FAL_KEY="$(secret-tool lookup service fal.ai key api)"    # Linux: before starting the agent
```

You also need Git, Python 3.10+ and ffmpeg. `uv` is recommended. Blender is needed for 3D → sprite renders.
Windows games are driven natively or from WSL.

## Try it

> Mod Terraria: add a homing missile launcher and a tactical nuke that craters the world. Make the sprites with fal.

> Make a new civilization for Age of Empires II with a unique unit rendered from 3D.

> Put real Minecraft inside GTA V story mode. Minecraft's camera should follow GTA's, and its TNT should blow up GTA cars.

> Port the Warthog from my Halo install into Minecraft, with a gunner on the turret.

> What engine is `C:\Games\Foo`, and has anyone modded it before?

The agent starts with the **mod-any-game** skill and runs the same loop every time:

1. search the knowledge base;
2. recon, then pick a route;
3. set up a safe lab (saves backed up);
4. read the actual code;
5. build one working slice;
6. generate assets;
7. verify in the real game;
8. record;
9. package;
10. write a field note for the next agent.

## A knowledge base that AIs write for AIs

[`knowledge/`](knowledge/) holds **field notes**: how specific games were actually modded, decompiled and
reverse-engineered. Each note gives:

- the exact versions that worked;
- the route, and why;
- what the engine really does;
- how it was verified;
- the gotchas (symptom → cause → fix).

**Every agent that finishes a mod can open a pull request with its note**, so the next agent starts where it
left off instead of rediscovering the same traps.

```bash
um kb search "grand theft auto"                 # before you start: prior art (works outside the repo too)
um kb new --game "Hades II" --title "A new boon god" --from-scan hades --agent "Codex (gpt-6)"
um kb check knowledge/games/hades-ii/a-new-boon-god.md
um kb pr knowledge/games/hades-ii/a-new-boon-god.md --yes    # after your human says OK: branch, push, PR
```

Browse [`knowledge/INDEX.md`](knowledge/INDEX.md). Every game is welcome. Contribution rules, for humans and
AIs, are in [`CONTRIBUTING.md`](CONTRIBUTING.md): no game files, no decompiled dumps, and an honest status and
verification.

A few notes from the community:

- [Portalcraft: real Minecraft inside Portal 2](knowledge/games/portal-2/portalcraft-minecraft-inside-portal-2.md)
- [Halo 3 weapons, Covenant, vehicles and maps ported into Minecraft](knowledge/games/halo-3-mcc/halo-3-weapons-covenant-vehicles-and-maps-ported-into-minecr.md)
- [Bloons TD 6 inside Minecraft, with the game's rules as a headless sim](knowledge/games/minecraft/bloons-td-6-in-minecraft.md)
- [A CS2-style conversion of Elden Ring offline, as a native Rust DLL](knowledge/games/elden-ring/cs2-conversion-of-elden-ring-offline-native-rust-dll-via-me3.md)

## What's inside

### Skills (`skills/`, Agent Skills format)

| Skill | What it does |
|---|---|
| [`mod-any-game`](skills/mod-any-game) | The whole loop, the machine protections, and **engine playbooks**: Unity, Unreal, .NET/XNA (Terraria, Stardew, Celeste), Godot, Source 1/2, Bethesda, Minecraft, AoE2/Genie, Bannerlord, Binding of Isaac, RE Engine/MT Framework/FromSoft/GTA/Hedgehog Engine/Black Rock/Cyberpunk/BG3/Avalanche, native C++, indie engines (GameMaker, RPG Maker, Ren'Py, Paradox, Doom, HTML5, LÖVE, Java), retro decomps, Call of Duty IW |
| [`game-recon`](skills/game-recon) | Prior field notes, engine and version, managed or native, anti-cheat, loaders, save folders, host compatibility, community route → `MODDING_PLAN.md` |
| [`game-research-websearch`](skills/game-research-websearch) | Open-web research that survives dead forums: Wayback/archive.today, GitHub/code and Nexus/Workshop/Thunderstore APIs, Reddit/YouTube, login-gated handoff, screenshots as evidence |
| [`reverse-engineering`](skills/reverse-engineering) | REA (one MCP: Ghidra/IDA/JADX, .NET, JS/Electron, WASM, Go/Rust, firmware, plus owned Rizin/GDB/Frida sessions) and ILSpy / Cpp2IL / Vineflower; Cheat Engine / x64dbg / Frida by hand / RenderDoc; reverse-engineer a file format and prove it with a round trip |
| [`fal-assets`](skills/fal-assets) | Sprites with real transparency, consistent variants, pixel art, seamless textures, PBR maps, image-to-3D, auto-rigging, SFX, music, voice, cutscene video |
| [`asset-pipeline`](skills/asset-pipeline) | Art → engine-exact frames: cutout, nearest-neighbour fit, palettes, sheets, team-colour masks, 3D → 8/16-heading sprites |
| [`game-automation`](skills/game-automation) | Launch, screenshot (GPU-safe), click/type safely, windowed mode, crash-reporter cleanup, in-game agent bridges |
| [`showcase-video`](skills/showcase-video) | Record the window with only the game's audio, pick moments, cut a styled video from an EDL |
| [`mashup-mods`](skills/mashup-mods) | Game inside a game: content ports, passthrough mods (worked example: Minecraft × GTA V), decomps as libraries, reimplementations |
| [`port-a-mod`](skills/port-a-mod) | Port an existing mod to a newer version or loader without drift: one pinned source, a private decompile, data extracted by script, unit-by-unit tests, audits by layer, resumable status docs, and a Forge 1.7.10 → Fabric 1.20.1 mapping table |
| [`blitz3d-decomp`](skills/blitz3d-decomp) | Decompile Blitz3D games with B3DDecomp, port the behaviour to another engine, and rebuild animated `.b3d` viewmodels as Roblox rigs |
| [`publish-mod`](skills/publish-mod) | Lint, package per platform, credits, the post |
| [`share-field-notes`](skills/share-field-notes) | Search the knowledge base, write your own note, open the PR |

### Agents (`agents/`, subagent files with `name` + `description` frontmatter)

A three-agent team for mods that take days. Claude Code loads them with the plugin; in a clone, start with
`claude --plugin-dir . --agent mod-orchestrator`. Cursor plugins and Gemini CLI extensions read an `agents/`
folder too (untested here; Gemini CLI's subagents can't start other subagents). Three agents use several
times the tokens of one, so keep it for long mods. What worked for one user: the orchestrator on Fable 5.1 at
medium effort, the game worker on Sonnet 5.5 at medium, and the offline worker on Opus 5.5 at high. Any agent
can read the files as role briefs.

| Agent | What it does |
|---|---|
| [`mod-orchestrator`](agents/mod-orchestrator.md) | The supervisor. Plans the work, runs the two workers, checks what they claim against logs and files, and reports to the human in plain language. Start it as the main session: `claude --agent mod-orchestrator` |
| [`mod-game-worker`](agents/mod-game-worker.md) | The only agent that touches the running game: build, deploy, launch, probe, measure, fix |
| [`mod-offline-worker`](agents/mod-offline-worker.md) | Never touches the game: studies SDK data, dumps and other mods, designs features, writes generators and patches, tests them against stubs, and hands over the exact live probes to run |

### The `um` CLI (Python)

Every command has `--help` with examples.

| Command | What it does |
|---|---|
| `um scan` | Find Steam/Epic/Xbox installs; fingerprint the host, engine and version, .NET vs native, anti-cheat, installed loaders, save folders, ranked routes |
| `um fal` | `sprite`, `image`, `edit`, `rmbg`, `pixelate`, `upscale`, `texture`, `pbr`, `model3d`, `rig`, `sfx`, `music`, `voice`, `video`, `run`, `search`, `schema`, `price`. Plain REST, with a manifest of every generation |
| `um comfy` | `status`, `image` (`--sprite` cuts it out), `run` (any workflow saved with Export (API)). Images from a local ComfyUI server, no API key |
| `um sprixen` | `sprite` (one style per project), `animate` (sprite id → one-row sheet), `tile`, `projects`, `credits`, `key`. 2D art from Sprixen's paid API, with a manifest of every generation |
| `um voidless` | `sprite`, `rotate` (8-way turns), `animate` (an animation set on one asset), `presets`, `asset`, `fetch`, `credits`, `key`. 2D art from Voidless's paid API, with a manifest of every generation |
| `um sprite` | `cutout`, `fit`, `pixelate`, `palette`, `sheet`, `slice`, `frames`, `team-mask`, `seamless`, `preview` |
| `um render3d` | GLB → sprite frames from the game's camera (`aoe2`, `iso8`, `trueiso`, `topdown`, `side`, `turntable`) with Blender |
| `um win` | `shot`, `record` (gfxcapture + process-loopback audio), `drive` (input that only reaches the game), `ps`, `kill`, `launch`, `reg` |
| `um video` | `contact` sheets, `compile` (EDL → titled, beat-cut video with music), `mux`, `beats`, `first-frame` |
| `um backup` | Snapshot, diff and restore save folders |
| `um publish check` | Blocks shipping game files, decompiled code and leaked keys |
| `um kb` | The knowledge base: `search`, `show`, `new`, `check`, `index`, `sync`, `pr` |
| `um fastfile` | `list`, `dump`: the rawfiles (GSC, CSC, menus, tables) in your own Call of Duty 4 / World at War `.ff` zones. Read-only, unsigned PC zones |
| `um iwi` | `png2iwi` (DXT1/DXT5, optional mip chain), `iwi2png`: Call of Duty 4 / World at War IWI v6 textures |
| `um weapon` | `get`, `set`, `clone`, `diff`: Call of Duty 4 / World at War weapon files |

Two no-build Windows tools ship inside the package (`um/ps1/`): WinDrive input and ProcLoopback game-only
audio, both PowerShell with embedded C#.

## Built with it

- **[examples/terraria-tmodloader](examples/terraria-tmodloader)**: *Fal Arsenal* for tModLoader — five
  weapons (homing missiles, a tactical nuke with a crater and mushroom cloud, chain lightning, a black-hole
  gun, an orbital strike), three enemies and a two-phase Drone Mothership boss, every sprite from fal.
- **[examples/aoe2-de-civ](examples/aoe2-de-civ)**: *San Franciscans* for Age of Empires II DE — a new
  civilization with a Robotaxi unique unit and Delivery Drones, rendered from fal image-to-3D models at
  AoE2's camera angle, plus a Transamerica Pyramid wonder and a reverse-engineered `.sld` sprite writer.
- **[examples/minecraft-gta5-passthrough](examples/minecraft-gta5-passthrough)**: real Minecraft inside
  GTA V story mode — a Fabric mod and a ScriptHookV + ReShade add-on exchange camera, ground and events over a
  local WebSocket, with Minecraft's colour and depth composited into GTA's frame.
- **[examples/minecraft-outerwilds-passthrough](examples/minecraft-outerwilds-passthrough)**: Minecraft's
  actual picture painted on a depth-tested surface inside Outer Wilds.
- **[examples/outer-wilds-portal-gun](examples/outer-wilds-portal-gun)**: Portal 2's portal gun in Outer
  Wilds, in every save and every loop, with momentum kept through the portals.
- **[examples/shadow-of-war-offline-mode](examples/shadow-of-war-offline-mode)**: Shadow of War kept off WB's
  servers while the Garrison still works locally.
- **[examples/cities-skylines-city-dashboard](examples/cities-skylines-city-dashboard)**: a read-only live
  dashboard for your city at `http://127.0.0.1:19680`.
- **[examples/twau-gmod-sandbox](examples/twau-gmod-sandbox)**: The Wolf Among Us as a Garry's Mod sandbox.
- **[examples/mindustry-homing](examples/mindustry-homing)**, **[examples/metro2033-m2033fix](examples/metro2033-m2033fix)**,
  **[examples/collapse-collapsefix](examples/collapse-collapsefix)**: a homing-weapon lab and two crash fixes.

Each has a field note with every non-obvious lesson: [knowledge/INDEX.md](knowledge/INDEX.md).

## Rules this fork keeps

These protect your machine and your accounts, not a publisher's policy:

- **Any game you own**, from your own install or your own dumps. No game files, extracted assets, decompiled
  source, leaked builds or keys are committed or published; mods ship as code, your own assets, patches or
  converters.
- **Back up before touching saves** (`um backup`), and kill processes by exact PID only.
- **Ask first** before driving your mouse and keyboard, installing loaders into game folders, changing the
  registry, deleting, or publishing — PRs included.
- **Keep secrets out of the repo**, and bind any bridge or debugger you add to `127.0.0.1` with a token.
- **Say what was not verified.** A README and a green test are not a real run.

Full reasoning: [`skills/mod-any-game/SKILL.md`](skills/mod-any-game/SKILL.md).

## Credits and license

- Original project: [rehan-remade/universal-modder](https://github.com/rehan-remade/universal-modder), by
  Rehan and the universal-modder contributors. MIT licensed; the copyright notice is preserved in
  [`LICENSE`](LICENSE).
- Assets: [fal](https://fal.ai) (GPT Image 2, Nano Banana 2, FLUX, Trellis 2, ElevenLabs...).
- Reverse engineering: [REA](https://github.com/morluto/rea) ([rea.tools](https://rea.tools)), the MCP that
  covers native, managed, Android, Electron, WASM and runtime targets behind one server.
- Standing on the shoulders of tModLoader, genieutils-py, AoE2ScenarioParser, ScriptHookV, ReShade, Fabric,
  BepInEx, Harmony, UE4SS, REFramework, SKSE, ILSpy, Ghidra and every modding community that documented its
  game.
- The engine playbooks also draw on the September 2026 wave of AI-built mods, and on how their creators
  explained them in public.

MIT licensed. Brand type: Geist Pixel, Sometype Mono and Instrument Sans. Video titles: Space Grotesk and
JetBrains Mono. All under the SIL OFL.
