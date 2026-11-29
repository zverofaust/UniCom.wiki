# Development & Roadmap

UniCom is an actively evolving Unity prototype. This snapshot reflects the project design reference on 29 November 2026 and selected source inspection. Implemented features are source-level claims, not a guarantee of compilation or runtime correctness.

## Current state

| Area | Status | Scope |
| --- | --- | --- |
| Galaxy generation | Implemented | Seeded systems, regions, sectors, quadrants |
| Flight and navigation | Implemented | Direct control, autopilot, sensors, R-Drive, gates |
| Discovery | In development | In-memory charting, system and infrastructure discovery |
| NPC traffic | Implemented | Civilian roles, patrols, guards, fleets |
| Economy | Implemented | Finite orders, dynamic prices, cargo, station markets |
| Ship progression | Implemented | Class definitions, purchase comparisons, incremental upgrades |
| Combat | Implemented | Abstract ordnance, tactical orders, shields and hull |
| Modules | In development | Installation, power allocation, initial effects |
| Resource recovery | In development | Wrecks, asteroids, comets, mining and salvage |
| Crime and law | In development | Initial customs; full warrants, standing and bounties pending |
| Multiplayer | Planned | Networking and durable persistence not demonstrated |

## Interface

The unified flight HUD includes navigation and sensors, starmap, ship log, cargo, reactor and integrity, ordnance, module panels and selected-object information. The log supports Navigation, Systems, Commerce, Intelligence, Warnings and Communications filters. Station links select destinations rather than automatically navigating. Ship Info and purchase comparisons expose permanent ship statistics and comparative radar profiles. UI layout and interactions remain subject to regression testing.

## Art direction

The visual direction emphasizes distinctive silhouettes, industrial hard science fiction, restrained surface detail and readability at small scales. Top-down ship sprites are being refined into higher-definition assets while preserving their individual forms. A future transition to 3D models with planar gameplay is under consideration; the final rendering style is undecided.

## Development priorities

There is no committed release schedule or fixed implementation order. Candidate priorities include Unity compilation and regression testing; durable player and discovery state; complete criminal enforcement; refinement of modules, exploration and station services; economy and combat balancing; multiplayer architecture; and continuing art development.

## Project references

* [Source repository](https://github.com/zverofaust/UniCom)
* [Living design reference](https://github.com/zverofaust/UniCom/tree/main/Design)
* [Decision log](https://github.com/zverofaust/UniCom/blob/main/Design/DecisionLog.md)

The living design reference records approved, proposed, deprecated and verification-dependent decisions. It remains the technical companion to this player-facing Wiki.
