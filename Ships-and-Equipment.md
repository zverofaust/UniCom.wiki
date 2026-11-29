# Ships & Equipment

Ships are the central unit of player progression. A **Ship Type** identifies a broad role; a **Ship Class** identifies a specific design, such as Frankfurt-class. Classes differ in speed, durability, cargo, Fire Control, ordnance and equipment compatibility. UniCom variants may have enhanced factory characteristics.

## Ship types

<img width="240" height="404" alt="image" src="https://github.com/user-attachments/assets/da4b0178-e1df-403c-9c4a-0bd2fcf1dd77" />

| Type | Role |
| --- | --- |
| Shuttle | Small, adaptable multipurpose craft |
| Cutter | Light security and system defence |
| Merchant | Balanced commercial vessel |
| Transport | Dedicated cargo carrier |
| Freighter | Heavy cargo specialist |
| Corvette | Light military combatant |
| Frigate | Medium military combatant |
| Cruiser | Heavy, versatile warship |
| Battlecruiser | Large military combatant |
| Battleship | Heaviest military category |

Examples of differentiated classes include the baseline Frankfurt, cargo-oriented Argo, fast offensive Valkyrie and durable Takara. The Vanguard is a balanced battlecruiser; the Valiant and Dreadnought are contrasting battleship designs. Dreadnought is a class name, not a separate type. Exact factory statistics are defined in the game data rather than duplicated here.

## Reactor and core systems

**Implemented.** Ships share a 12-point reactor budget. Propulsion, Shields, R-Drive and Fire Control can each receive 0–6 points, with three points each by default. Installed modules add allocation demands. Sensors do not have a dedicated reactor allocation. Power affects movement, shield performance, relativistic travel and combat capacity/range. Reallocation is temporary and distinct from permanent upgrades.

Hull integrity, shield charge and ordnance reserves are displayed in the flight HUD. Hull damage and depleted ordnance require recovery or resupply; shields recharge according to system performance.

## Permanent upgrades

| System | Improvement |
| --- | --- |
| Propulsion (Sublight Drive) | Speed, acceleration, braking and handling |
| R-Drive | Travel speed, spool and cooldown |
| Shields | Capacity and recharge |
| Sensors | Detection range |
| Cargohold | Cargo volume |

**Implemented, experimental balance.** Each class has independent factory-to-maximum ceilings. Cargo increases by one hold; other upgrades generally increase factory performance by approximately one percentage point per increment. Marginal costs rise as the ceiling approaches. Hull integrity, Fire Control, ordnance storage, reactor capacity and module slots cannot be permanently upgraded through this system. Upgrades belong to the ship and are reset on replacement; trade-in recovers a portion of expenditure.

## Modules

Modules add capabilities rather than simply improving existing statistics. Hulls have 0–3 fixed Module Slots; individual modules consume 1–3 slots and have class-specific compatibility. They are installed directly on the ship, cannot be transferred to a general inventory and cannot be duplicated. Each installed module receives its own HUD panel. Power, range, cooldown and consumable requirements constrain operation.

The following values describe current prototype tuning or approved targets; effects marked partial require further implementation and testing.

| Module | Power | Function / constraints | Status |
| --- | ---: | --- | --- |
| Self-Repair | 3 | Repairs 10 hull HP/s; other allocatable systems off | Initial |
| Mining Rig | 2 | Extracts asteroid/comet resources within 50 SU | Initial |
| Salvage | 2 | Recovers wreck commodities within 50 SU | Initial |
| Tractor Beam | 3 | Tows eligible targets within 80 SU; mass affects speed | Partial |
| Galactic Market Receiver | 2 | Advertised sale signals within 250,000 SU; 60 s display, 10 min cooldown | Initial |
| Stellar Cartography Bay | 2 | Celestial scan, 25° cone, 300,000 SU; 20 min cooldown | Partial |
| Probe Launcher | FC 2 | Remote FTL scout; one active, five-charge capacity | Partial |
| Radiation Dampener | 6 | Protects against neutron radiation; shields off | Partial |
| Sensor Jammer | 3 | Conceals contraband during customs inspection probabilistically | Initial |
| Cloak | 4 | Suppresses combat acquisition; full detection AI pending | Partial |
| EMP Pulse | 4 | 100 SU radius, 5 s stun, shields off; 5 min cooldown | Partial |
| Interdiction | 6 | 150 SU field, 120 s duration; 10 min cooldown | Partial |
| TransWarp | 6 | Map-selected jump within 150,000 SU; R-Drive off, 15 min cooldown | Initial |
| IFF Scrambler | TBD | Identity-related functionality | Planned |
| Ship-to-Ship Teleporter | TBD | Ship-to-ship interaction | Planned |
| Boarding Pods | TBD | Boarding capability | Planned |

The tractor beam cuts out beyond its range. It requires dedicated module power, not additional Fire Control power. At equal mass, towing speed is intended to be 75% of normal; at double mass it reaches zero. Tow sale and full traversal behavior remain under development. Probe physical destruction, full cloak AI and several visual effects are also incomplete.

## Ship information and acquisition

Ship Info compares permanent effective statistics against factory values; temporary reactor settings are excluded. Purchase comparisons show the candidate against the current ship. Ships are acquired through station markets where Hangar services permit sales. See [Economy & Commerce](Economy-and-Commerce).
