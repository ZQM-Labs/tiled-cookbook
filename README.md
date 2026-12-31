# Tiled Cookbook — author structured tile maps for location-game content

<!-- ZQM-START -->
<!-- markdownlint-disable MD033 -->
<p align="center">
  <strong>ZQM Labs</strong><br>
  <a href="https://github.com/ZQM-Labs">ZQM Labs</a>
</p>
<!-- markdownlint-enable MD033 -->
<!-- ZQM-END -->

![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)

## Purpose and scope

A **Tiled cookbook** for tile maps in location games: maps, tilesets, object layers for quests, and web export. Patterns are written for map-based games built on real places, where the map is the game board. It is intended for game developers and level designers working with tile maps. Validate each pattern against your own game, Tiled version, and operating environment before adopting it.

## Status

**Status:** Active, public — first structural map pattern implemented. Pattern status is marked individually below; static validation does not replace opening the map in Tiled or importing it into a game engine.

**What this repository is:** Tiled patterns — maps, tilesets, quest object layers, and web export.

**What it contributes:** Part of the ZQM Labs game-development portfolio, and a sibling to the ZQM Computing geospatial cookbook series.

**Standing:** This repository is maintained independently. Automated checks cover only the paths and environments configured in its workflows; they do not establish production readiness or operational certification.

## Who this is for

Game developers and level designers working with tile maps for location and quest games.

## Prerequisites

- Tiled (version pinned per pattern at fill time)
- A tile set (synthetic or openly licensed, with provenance noted)
- A web game client that can load the exported map format

## Quickstart

Requires Node.js 20 or newer to run the structural regression tests:

```sh
cd examples/01-first-map
npm test
```

Open `examples/01-first-map/first-map.tmj` in Tiled 1.10 or newer. The ground layer intentionally contains only empty GIDs; this starter focuses on quest-object metadata, not art, collision, or a playable scene. See the pattern README for scope and limitations.

## Examples / Patterns

| # | Example | Status | What it demonstrates |
|---|---------|--------|----------------------|
| 01 | `01-first-map` | Implemented scaffold | Orthogonal map dimensions, tile-layer structure, quest marker objects, stable checkpoint IDs, and fallback metadata; no art tileset yet |
| 02 | `02-tilesets` | Planned | Building and managing tilesets, including terrain transitions |
| 03 | `03-object-layers-quests` | Planned | Object layers as quest content: checkpoints, triggers, and objectives |
| 04 | `04-export-web` | Planned | Exporting maps for web delivery and loading them in a browser game |

## Repository layout

```text
tiled-cookbook/
├── .github/workflows/examples.yml
├── examples/01-first-map/
│   ├── first-map.tmj
│   ├── map-contract.test.mjs
│   ├── package.json
│   └── README.md
├── README.md
└── LICENSE
```

## Roadmap

- First pattern pass: first map (01), then tilesets (02)
- Second pass: quest object layers (03) and web export (04)

## Validation

The `examples.yml` workflow runs Node.js 20 tests in `examples/01-first-map`. The structural regression test validates the map contract, not the visual appearance in Tiled or import behavior in a game engine. The starter's ground layer intentionally contains only empty GIDs; it focuses on quest-object metadata, not art, collision, or a playable scene. Open the file in Tiled 1.10 or newer for editor inspection, then validate import in the intended runtime separately.

## Coordinate reference systems and spatial semantics

Tiled map coordinates are local tile/world coordinates, not automatically geographic coordinates. The current first-map pattern defines a map structure and quest-object metadata; it does not establish a real-world CRS, geodetic axis order, or metre-based distance. If a game later maps tile positions to real places, document the transform between tile coordinates and geographic coordinates, CRS/SRID, axis order, units, scale, and any projection distortion. Do not treat tile indices as latitude/longitude or infer real-world distances from tile dimensions without an explicit calibration.

## Data provenance and licensing

The first-map starter uses a structural map fixture and deliberately empty ground GIDs; it is not a real venue map or a redistributable tileset. The prerequisite requires synthetic or openly licensed tilesets with provenance recorded. For real map assets, retain source/provider, license, attribution, acquisition date, coordinate transform, and any location/privacy restrictions. Repository code and fixture are MIT-licensed; Tiled, tilesets, and external map data retain their own terms.

## Performance and operational limits

The current Node.js test validates structural metadata only. It does not measure map load time, tileset memory, rendering performance, collision complexity, mobile performance, or export size. The remaining tileset, quest-object, and web-export patterns are planned. Benchmark with representative map sizes and target devices before choosing chunking, atlas, or asset-delivery strategies.

## Security

Treat imported map files, custom properties, external tileset paths, and asset URLs as untrusted. Validate references and constrain asset paths to approved project roots before loading maps in a browser or build pipeline. Do not embed secrets or private venue coordinates in public map properties. Review location-bearing content and external asset licenses before publication. Structural tests do not establish runtime path safety or privacy controls.

## Relationships

- **Game runtime:** [quest-player](https://github.com/ZQM-Labs/quest-player) is the ZQM Labs browser player; no Tiled map importer or runtime dependency is established by this cookbook.
- **Game authoring:** [quest-authoring](https://github.com/ZQM-Labs/quest-authoring) defines quest-pack content and validation, a separate JSON contract from Tiled map files.
- **Rendering alternatives:** [Phaser cookbook](https://github.com/ZQM-Labs/phaser-cookbook) and [Godot cookbook](https://github.com/ZQM-Labs/godot-cookbook) document game-engine patterns; integration remains project-specific.

## Maintenance

Maintained independently by ZQM Labs. The first map is documented for Tiled 1.10 or newer; Node.js 20 runs the structural contract test. Recheck the editor/export version and runtime import behavior before adding tileset or web-export examples. Static validation does not replace editor/runtime review.

## Contributing

A contributing guide lands with the first pattern pass. Report security issues to <zqmcomputing@gmail.com> — please do not open a public issue for those.

## License

MIT — see [LICENSE](LICENSE). Tiled, tilesets, and external map data retain their own terms.


## ZQM maintainer workflow

ZQM maintainers and authorized agents must complete an institutional-governance pre-flight before every work unit and a post-flight after every outcome, including research, planning, audits, implementation, no-change, blocked, and deferred work. If required context is unavailable, affected work is blocked. The private institutional source is intentionally not linked from this public repository. Preserve the published contribution guidance; material changes use branches and pull requests. This notice does not authorize merges or deployments.
