# Navigation & Exploration

## Flight and autopilot

**Implemented.** Flight takes place on a two-dimensional gameplay plane. Distances and speeds are expressed in Stellar Units (SU) and SU/s.

| Input | Function |
| --- | --- |
| W / S | Forward / reverse thrust |
| A / D | Rotate |
| Q / E | Lateral thrust |
| Mouse | Select objects and operate interface |

Autopilot complements direct flight, allowing travel toward selected objects or free points, approach and follow maneuvers, docking and gate traversal. Manual movement can interrupt automated travel or drive spool-up.

## Relativistic Drive

<img width="420" height="375" alt="image" src="https://github.com/user-attachments/assets/c788baee-e806-40ed-91ac-33c50b554380" />

The R-Drive enables rapid travel within and between systems. It requires a spool-up period (nominally five seconds), and gravity wells restrict its use. Travel speed changes between interstellar and in-system conditions. Actual speeds, spool and cooldown depend on ship specifications, upgrades and reactor allocation; there is no universal speed multiplier.

Jump gates provide an alternative network of connected routes. Players can travel independently of gates, while UniCom naval fleets are intended to use them exclusively. Hidden wormholes connect distant locations; traversing one is intended to chart both endpoints.

## Sensors, starmap and discovery

<img width="238" height="199" alt="image" src="https://github.com/user-attachments/assets/e4fc9158-821d-4c80-a50a-dc3af37572f5" />

The local sensor display shows nearby contacts and celestial geography. The starmap provides the larger galactic view, including regions, sectors and discovered infrastructure. The expanded sensor view supports ship-relative panning; selected contacts provide contextual information and actions.

Discovery distinguishes known, scanned and explored systems. Entering a system marks it explored and reveals connected star names. Unknown stars use neutral symbols. Trade leads can reveal a system without exploring it. Stations and gates are intended to become charted on visitation. Discovery currently exists in memory rather than durable saves.

## Points of interest

<img width="374" height="253" alt="image" src="https://github.com/user-attachments/assets/e412637c-e6aa-407e-b856-486d792c85c3" />

**In development.** Space between systems is intended to contain more than empty transit routes. Discoverable locations may include rogue bodies, wrecks, derelicts, hidden installations and pirate havens. Temporary sites can be instantiated near players rather than continuously simulated everywhere; permanent sites are intended to remain discoverable.

Initial recoverable contacts include wrecks from destroyed NPC ships, drifting asteroids and comets. Local resource contacts have finite lifetimes outside sensor range, with selection or extraction extending their availability. Their mass affects resource yield. Global persistent POI populations remain planned.

## Exploration equipment

Specialist modules extend discovery beyond ordinary sensors: Stellar Cartography Bay scans celestial objects, Probe Launcher sends a remote scout, Radiation Dampener protects against neutron-star hazards, and TransWarp provides a long-distance jump. See [Ships & Equipment](Ships-and-Equipment) for module details and limitations.
