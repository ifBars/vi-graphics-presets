# VI Graphics Presets

An experimental [Palmhook](https://ifbars.github.io/palmhook/) mod for VIctory and compatible runtimes. It adjusts selected graphics settings for offline single-player play.

It changes selected title settings after the game loads its visual configuration and before the game publishes that table. Presets use the active Series S or Series X row when one exists, then fall back to the shared row.

## Current status

The plugin checks the original title executable hash and the graphics parser call site before enabling a preset. The original prototype was tested through the legacy ScarlettPort 0.4.3 adapter on Windows 10, an RTX 3060 Ti 8 GB, and NVIDIA driver 621.40.

The Palmhook companion has passed bounded startup checks on ScarlettPort 0.5.7. Inspect mode planned both tree-distance changes. Applying the smoke preset on the published Palmhook v0.1.0 runtime changed the tree SLOD scale from `1.0` to `0.75` and verified the value by readback. Story performance on this integration still needs a comparison run.

Earlier results from the legacy adapter:

- Ten CPU tests pass, including the authored Win64 call-relay test and the complete eight-setting experimental plan.
- A bounded title dry run found the real visual table and planned changes without writing them.
- The applying run changed `imposter.trees.SLODDistanceScale` from 1.0 to 0.75. A separate read-only process check confirmed 0.75 in the title's consuming global; the unmodified imposter-distance global remained 1.0.
- The expanded inspect preset left all eight consumer globals at their original values. The aggressive preset then changed all eight to the values below, confirmed by independent read-only checks of those globals. Its Story rendering and FPS comparison are pending.

The opening Story world renders. The first test had dark surfaces and missing objects, with about 3 FPS reported (1–7 FPS), and stopped at its physical-memory guard. A later run with a smaller runtime render-target reserve completed its time limit; the tester saw substantially fewer dark surfaces and missing objects as the sequence progressed. That run also had a warmer pipeline cache, so neither the rendering change nor a small measured FPS difference can be attributed to the preset alone. Both configurations are preserved locally. Other forks, other game builds, Windows 11, and AMD hardware remain untested. This is not a full Low graphics preset.

## Presets

| File | Changes |
| --- | --- |
| `inspect-tree-distance.json` | Plans both tree-distance changes and logs them, with no table writes. |
| `smoke-tree-distance.json` | Multiplies tree SLOD distance by 0.75. |
| `low-tree-distance.json` | Multiplies tree SLOD and imposter distances by 0.75. |
| `inspect-aggressive-distance.json` | Plans the eight experimental changes below without table writes. |
| `aggressive-distance.json` | Multiplies eight distance and coverage settings by 0.5. Experimental; workload reduction is unverified. |

For example:

```json
{
  "schema_version": 1,
  "id": "smoke-tree-distance",
  "dry_run": false,
  "settings": [
    { "key": "imposter.trees.SLODDistanceScale", "multiply": 0.75 }
  ]
}
```

Version 1 accepts the following keys, with finite multipliers from 0.25 through 1.0. The multiplier applies to the effective platform value. Unsupported keys and ambiguous or missing rows reject the complete plan.

| Key | Shared default → aggressive value | Scope |
| --- | --- | --- |
| `imposter.trees.imposterDistScale` | 1 → 0.5 | Tree imposter distance scale. |
| `imposter.trees.SLODDistanceScale` | 1 → 0.5 | Tree SLOD distance scale. |
| `terrain.approximate_vegetation.distance_max` | 50 → 25 | Approximate terrain vegetation fade. |
| `terrain.approximate_vegetation.grass.distance_max` | 20 → 10 | Approximate terrain grass fade. |
| `tessellation.water.near` | 52 → 26 | Water tessellation threshold; paired with `far`. |
| `tessellation.water.far` | 55 → 27.5 | Water tessellation threshold; paired with `near`. |
| `misc.fog.distance_coverage` | 22,000 → 11,000 | Fog renderer coverage constants. |
| `lights.cutoff.volumetric.distance` | 1,003 → 501.5 | Default volumetric light cutoff; individual lights may override it. |

These keys have traced scalar consumers in the supported executable. Vegetation fades affect approximate terrain rendering, rather than all vegetation. Moving water thresholds or reducing fog coverage may change appearance without reducing work. Keep the authored water pair together. Check the log for actual values: platform rows can differ from these shared defaults. Shadow settings and terrain geometry transitions remain outside the allowlist.

## Build and run

Build on Windows x64 with the Rust MSVC toolchain:

```powershell
cargo test --locked --lib
cargo build --release --locked
```

Install [Palmhook](https://ifbars.github.io/palmhook/docs/index.html) for your runtime. Copy `target\release\vi_graphics_presets.dll` into the Palmhook-enabled runtime's `mods` folder. The mod uses companion ABI v3 and can run without the Palmhook menu or Lua companion.

Set the preset and log paths in PowerShell, then launch your Palmhook-enabled runtime from that session.

```powershell
$env:VICTORY_GRAPHICS_PRESET = 'D:\Mods\VI-Graphics-Presets\presets\inspect-tree-distance.json'
$env:VICTORY_GRAPHICS_PRESET_LOG = 'D:\Logs\preset-inspect.jsonl'
& '.\Play with Palmhook.cmd'
```

Create the log's parent directory first. Start with an inspect preset. `planned` records contain the selected row, original value and proposed value. To apply a preset, select a file with `"dry_run": false` and set `$env:VI_COMPANION_MUTATION = '1'` before launch. An applying preset emits `applied` after value readback succeeds. Check the runtime console and log if the companion declines.

If your runtime needs launch arguments, pass them through the Palmhook launcher or use your normal launcher from that PowerShell session.

Clear `VICTORY_GRAPHICS_PRESET` to leave the companion idle. Changes exist only in the running title's memory. Restart the runtime after changing presets.

## Runtime integration

Palmhook loads the mod before title execution through [companion ABI v3](https://ifbars.github.io/palmhook/docs/companion-abi.html). The plugin uses that startup callback to validate and install the parser hook. It invokes the original parser once, preserves its return value, and applies the preset before the title publishes the visual table. There is no per-frame preset work.

For older ScarlettPort builds, the [legacy adapter](adapters/scarlettport) still uses [`gp_install_v1`](include/vi_graphics_presets.h). Use one loading path per launch. New runtime integrations can follow the [Palmhook integration guide](https://ifbars.github.io/palmhook/docs/install-other-forks.html).

## Comparing a preset

Keep the runtime, driver, console profile, save, output size and prepared-cache provenance together. Use the same scene for the baseline and preset runs. Record the effective values, rendering differences, actual frame intervals, compile stalls and resource limits. A lower setting value alone does not establish a speed gain.

## License and credits

GPL-3.0-or-later. See [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md). This repository contains plugin source, adapter source, authored presets and compatibility metadata. Users supply their own game files and runtime.

AI assistance: Codex / GPT-6-family agents helped inspect the local build, implement the prototype, and run the recorded checks. The repository owner is responsible for the changes.
