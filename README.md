# MCMark

A benchmark for Minecraft mods and modpacks on Forge 1.20.1. MCMark runs the same deterministic workload inside the game every time, for everyone, and gives a comparable score: not a profiler (spark and Observable do that), a benchmark, so players can compare mods and packs and mod developers can compete on performance. Client and server, or either alone; no other mod needed. Mod id `mcmark`, package `net.camacraft.mcmark`.

## Install

The jar in `mods`. Configs: `config/mcmark-common.toml` and `config/mcmark-client.toml`.

## Features

### A run
1. **MCMark** on the title screen, **Create Benchmark World**: a world with the official seed and settings. The standard run starts by itself a few seconds after loading (`/mcmark abort` cancels it).
2. About five minutes through eight phases: warmup, idle tick, chunk generation, entity stress, item stress, redstone, fluids and a client render (FPS) test, with a HUD of the progress.
3. An **overall score** with server and client sub-scores, in chat and as JSON under `<instance>/mcmark/results/`. Higher is better; about 1000 is the reference machine on vanilla plus MCMark. Compare runs on the same machine: a vanilla `baseline`, then your pack.

A dedicated server runs the server phases headless (flagged as such). For automation, `-Dmcmark.autorun=standard|quick` (or the environment variable `MCMARK_AUTORUN`) starts a run shortly after the server starts; the summary goes to the server log.

### Fair by design
- **The workload is code, not config:** seeds, coordinates, counts and measurement windows are constants in `BenchmarkSpec`, versioned as the spec version in every result. A workload change bumps it, and scores across spec versions are never compared.
- **Deterministic:** the official seed, fixed populations and geometry, seeded random numbers, tick-counted windows, medians rather than means.
- **Flags:** anything that hurts comparability (the quick suite, another seed, a reused chunk-generation region, non-standard video settings, menus opened during the render test, more than one player, a dedicated server) is recorded; a flagged run is saved but not leaderboard-eligible.
- **Transparent:** every result embeds an environment fingerprint (OS, CPU, GPU, Java, JVM arguments, video settings), the full mod list with versions and a content hash.
- **Performance mods detected:** Embeddium, FerriteCore, ModernFix, Canary and the like are recognised and the run classed **PURE** or **OPTIMIZED**; profilers are noted.
- **The render test on equal terms:** standard video settings (render distance 12, vsync off, uncapped FPS, fancy graphics) are applied for the phase and restored after; your options file is never written.

### The leaderboard (not yet open)
Results are stored in the upload schema (`docs/SPEC.md`); `/mcmark upload` and the Upload button are implemented (`POST /v1/results`) and off until the site opens (`uploadEnabled`). Nothing leaves your machine until you upload.

## Configuration

| File | Key | Default | What it does |
| --- | --- | --- | --- |
| `mcmark-common.toml` | `apiBaseUrl` | the leaderboard's URL | Where results upload to. |
| | `uploadEnabled` | `false` | Whether uploading is allowed at all. |
| | `defaultTargetName` | | The label recorded on results (your pack's name). |
| | `autoStartInBenchmarkWorlds` | `true` | Start a standard run when an official benchmark world loads. |
| `mcmark-client.toml` | `titleScreenButton` | `true` | The MCMark button on the title screen. |
| | `showHud` | `true` | The progress HUD during a run. |
| | `autoApplyStandardVideoSettings` | `true` | Standard video settings during the render phase. |

## Commands

Every command asks for operator level 2 (in singleplayer a world with cheats on, as the benchmark world is).

| Command | What it does |
| --- | --- |
| `/mcmark run [standard\|quick] [mod\|modpack\|baseline]` | Start a run (quick is short and never leaderboard-eligible). |
| `/mcmark abort` | Stop the run, or cancel the auto-start. |
| `/mcmark status` · `/mcmark results` | The engine's state; the recent local results. |
| `/mcmark label <name>` | Name the latest result. |
| `/mcmark upload` | Upload the latest result (once the leaderboard opens). |
| `/mcmark mods` · `/mcmark env` | The performance mods detected and the run's class; the environment fingerprint. |

## Building

`./gradlew build` (Java 17, Forge 1.20.1); the jar lands in `build/libs`; `./gradlew runClient` starts a dev client. The result schema is `docs/SPEC.md`, the version history `changelog.txt`.

## Licence

GPL-3.0 (`LICENSE.txt`).
