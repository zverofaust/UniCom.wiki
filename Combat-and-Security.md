# Combat & Security

## Ordnance combat

**Implemented — experimental balance.** Combat uses an abstract finite Ordnance stockpile separate from cargo. Fire Control determines how much ordnance can be committed per cycle; reactor allocation influences capacity and range. Visual projectiles represent committed ordnance, not necessarily individual physical weapons. Conventional per-mount aiming is not the current combat model.

| Order | Offensive allocation | Defensive allocation |
| --- | ---: | ---: |
| Attack | 100% | 0% |
| Balanced | 50% | 50% |
| Defend | 25% | 75% |

All committed units are consumed. Defensive allocations intercept incoming ordnance with effectiveness dependent on both sides' orders. Attack provides no interception. The current cycle is six seconds, penetrating damage is 2.5 per unit, and resupply costs 25 cedi per unit. Projectiles resolve asynchronously, so opposing salvos need not arrive simultaneously. Shields absorb damage before overflow reaches hull. Base ranges vary by ship, roughly 100 SU for light civilian craft to 180 SU for battleships, modified by power.

Dedicated warships are intended to have meaningful combat superiority; commercial ships should be capable of repelling or escaping threats without becoming dominant combatants. Combat is an economic decision because ammunition and repairs cost money.

## Security organizations

| Organization | Role |
| --- | --- |
| PACE — Port Authority & Customs Enforcement | Local customs, station and gate patrols; light craft |
| ComSec — Commonwealth Security | Intermediate security, guards and patrols |
| UCN — UniCom Navy | Capital ships, escorted fleets and military presence |

Security presence varies with settlement and authority. PACE inspections have an initial implementation: approach and scan at 80 SU, with jammer concealment probabilities of 70% concealment, 20% one rescan and 10% detection. Contraband response is provisional. Full pursuit and criminal traffic remain planned.

## Standing, Wanted Levels and Warrants

**Planned — approved design.** Standing measures reputation from −100 (Outlaw) to +100 (Hero). It influences access to services and criminal opportunities. Wanted Level (1–5) measures immediate enforcement response strength; it is not a timer. Warrants are persistent criminal records intended to trigger the corresponding Wanted response when a ship is detected in the relevant jurisdiction.

| Warrant level | Duration |
| --- | --- |
| 1 | 24 hours |
| 2 | 3 days |
| 3 | 1 week |
| 4 | 1 month |
| 5 | Indefinite |

The approved baseline is system-specific warrants. Expansion to sectors, quadrants or galaxy-wide jurisdiction is a proposal, not a settled rule. Serious or repeated piracy, looting victims and attacking security are intended to incur consequences.

## Bounties and piracy

Level 4 and 5 warrants are intended to generate bounties and attract NPC bounty hunters. Players may collect bounties anywhere without a dedicated license. Piracy, smuggling and bounty hunting are intended to provide alternative careers with substantial risk. Full bounty, standing and warrant systems are not yet implemented.

Electronic warfare modules offer additional tactical options, including EMP, interdiction, cloaking and sensor jamming. See [Ships & Equipment](Ships-and-Equipment).
