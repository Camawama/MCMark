# MCMark

A benchmark for Minecraft 1.20.1 mods and modpacks on Forge. It runs the same tests every time and gives a score, so you can compare a modpack with vanilla or with another version of itself.

A run takes about five minutes and has eight tests: warm-up, an idle world, chunk generation, many mobs, many items, redstone, flowing water and a rendering (FPS) test. Higher scores are better. About 1,000 is the reference machine with vanilla and MCMark.

## Running a benchmark

1. Click **MCMark** on the title screen, then **Create Benchmark World**.
2. The world loads and the run starts by itself after about ten seconds. `/mcmark abort` stops it.
3. At the end you get an overall score, a server score and a client score. The result is saved as JSON in `mcmark/results` in your game folder.

Compare results only from the same computer. Run a baseline with vanilla first, then your pack. A different world seed, open menus, other players or a dedicated server are noted in the result, because they make it less comparable.

A dedicated server can run the server tests on its own: start it with `-Dmcmark.autorun=standard` or `quick`, or set the environment variable `MCMARK_AUTORUN`.

## Installation

MCMark needs Forge 47.3.10 or later. Put the jar in the `mods` folder of the client, the server or both.

## Commands

The commands need operator level 2, which the benchmark world gives you.

| Command | What it does |
|---|---|
| `/mcmark run [standard\|quick] [mod\|modpack\|baseline]` | Starts a run. The quick run is short and less exact. |
| `/mcmark abort` | Stops the run or the automatic start. |
| `/mcmark status` | Shows what the benchmark is doing. |
| `/mcmark results` | Shows the latest results. |
| `/mcmark label <name>` | Names the latest result, for example after your pack. |
| `/mcmark mods` | Shows the performance mods it found. |
| `/mcmark env` | Shows your computer and game details that are saved with the result. |
| `/mcmark upload` | Uploads the latest result. The leaderboard isn't open yet. |

## Configuration

`config/mcmark-common.toml` and `config/mcmark-client.toml`. Every option is explained in the file. The ones people ask for:

- `defaultTargetName`: the name saved with every result.
- `autoStartInBenchmarkWorlds`: start a run when a benchmark world loads.
- `autoApplyStandardVideoSettings` (client): use standard video settings during the FPS test and put yours back afterwards.
- `showHud`, `titleScreenButton` (client): the progress display and the title screen button.

## For developers

The tests, scores and the JSON format are described in [docs/SPEC.md](docs/SPEC.md).

You need Java 17. Run `./gradlew build`. The jar is in `build/libs`.

## License

GPL-3.0, see [LICENSE.txt](LICENSE.txt).
