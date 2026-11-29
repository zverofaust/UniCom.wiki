# Economy & Commerce

**Implemented — prototype market.** The economy uses cedi (₵) and seven broad commodity categories. Cargo is measured by volume rather than weight. The objective is to make trade a contest of information, timing, capacity and risk rather than an unlimited repeatable income source.

## Commodities

| Commodity | Economic role |
| --- | --- |
| Raw Materials | Basic industrial inputs and asteroid extraction |
| Volatiles | Extracted gases and other volatile resources |
| Manufactured Goods | Industrial products and initial wreck salvage |
| Provisions | Supplies for settlements and operations |
| Fuel | Refined energy supplies |
| Advanced Components | Higher-technology industrial products |
| Black Market Goods | Illicit commerce and smuggling |

## Markets and trade

Stations maintain finite buy and sell orders. A station cannot simultaneously buy and sell the same commodity. Transactions change available quantities and prices; orders gradually replenish. Industrial archetypes create complementary trade opportunities, such as mining stations supplying raw materials and manufacturing facilities consuming them. NPC cargo exists independently, but contracted NPC commerce does not consume player orders.

Advertised market information is incomplete and can become stale. Docking reveals actual local orders. Market Leads identify particular stations with potential opportunities; selecting a lead reveals its destination without automatically beginning travel. The Galactic Market Receiver expands access to advertised opportunities but does not reveal every order in the galaxy.

## Station services

| Service | Function |
| --- | --- |
| Dock | Basic station access |
| Market | Commodities, ships, Market Leads and consumables |
| Hangar | Maintenance, upgrades and modules; prerequisite for ship sales |
| Contacts | Rumours, Job Board and Commissions |

Hangar availability depends on colony development and station archetype; shipyards and Unity are intended to guarantee access. Job Board and Commissions are placeholders. Service discovery and inventory tuning remain in development. Ship trade-in recovers part of factory value and upgrade expenditure; excess cargo can be credited during replacement.

## Mining and salvage

**In development.** A Mining Rig extracts raw materials from asteroids and volatiles from comets; a Salvage module recovers manufactured goods from wrecks in the initial implementation. Select the recoverable contact and approach within 50 SU. Extraction requires two reactor points and attempts occur every five seconds. Approved tuning starts at 50% success, increasing by five percentage points after failure. Yields vary with target mass; cargo overflow is lost. The ship log reports recovered quantities and commodity types. A tractor beam can tow eligible objects, with sale functionality still being refined.

## Illicit trade

**Planned / partial.** Black Market Goods are intended to be associated with criminal standing and illicit services. Customs inspections and jammer interactions have initial source implementations. Stolen cargo flags and anti-laundering rules are approved design intentions, not a complete system. See [Combat & Security](Combat-and-Security).
