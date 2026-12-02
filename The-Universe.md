# The Universe

<img width="488" height="486" alt="image" src="https://github.com/user-attachments/assets/ab2e23e6-46ee-4fb5-8ac2-529963779523" />

## Galactic geography

### World Generation

UniCom uses a deterministic, seed-based galaxy generator, currently supporting galaxies of 100, 500 or 1,000 star systems. The galaxy exists on a continuous two-dimensional plane, with stars distributed randomly across a circular area and a minimum separation of 69,000 Stellar Units (SU) between systems. The overall diameter of the galaxy scales with the square root of the number of systems, maintaining a relatively consistent stellar density.

The galaxy is divided geographically into three concentric regions of equal radial thickness called the Core, Mids and Rim. These contain 12, 24 and 36 sectors respectively, distributed across four quadrants (Alpha, Beta, Gamma and Delta). At the galactic centre is a separate circular region called Sector 001, containing the partially handcrafted Unity system, the capital planet Unity Prime and Unity Stardock, a unique Terminus Station.

Eight types of stars are generated according to weighted probabilities: Red Dwarfs (55%), Orange Dwarfs (25%), Yellow Stars (10%), Red Giants (2.5%), White Dwarfs (2.5%), Neutron Stars (2.5%), Protostars (2%) and Blue Giants (0.5%). Each has its own physical dimensions and visual characteristics. Procedural systems contain between two and five planets, with rocky planets occupying inner orbits and gas giants occupying outer orbits. Each gas giant can have up to two moons. There are eight planetary classifications, including airless, desert, barren, ice, temperate, oceanic, extreme and gas giant worlds. Stars, planets and moons generate gravity wells based on their physical size, which interfere with FTL travel.

## Civilization

After stellar generation, an interconnected network of Jump Bridges is generated using a minimum spanning tree, supplemented by additional connections between nearby systems to introduce loops, shortcuts and alternative routes. Each connection generates two physical Jump Bridges near the outer boundaries of their respective systems, preferably facing towards the destination system. A proportion of systems are deliberately excluded from this network, with approximately 70% of isolated systems allocated to the Rim, 25% to the Mids and 5% to the Core. Neutron Stars and Protostars receive higher priority for isolation. Connected systems receive procedural names, while isolated systems receive numerical designations such as Uncharted-037. Players can travel between any systems using their ship's FTL drive regardless of Jump Bridge connectivity.

Colonization is then generated across connected systems. Rocky planets and moons, excluding extreme Class-Y worlds, undergo a 50% initial colonization eligibility roll followed by a regionally weighted development roll. Colonies have five economic development levels, with higher-level colonies concentrated towards the Core and lower-level colonies more common towards the Rim. The Rim cannot naturally generate Level 4 or 5 colonies, while Unity Prime is always Level 5. Isolated systems do not generate colonies.

### Stations

Each colony has an independent chance of generating an orbital station: 25% for Level 1 colonies, 50% for Level 2 colonies and 100% for Level 3 or higher, provided a suitable orbital position can be found. This allows systems to contain multiple stations with distinct economic functions. There are nine conventional station archetypes:

- **Mining Stations** export Raw Materials and primarily import Fuel and Provisions.
- **Volatile Extraction Plants** export Volatiles and import Fuel and Provisions.
- **Manufacturing Facilities** export Manufactured Goods and import Raw Materials and Fuel.
- **High-Tech Manufacturing Facilities** export Advanced Components and import Manufactured Goods and Raw Materials.
- **Fuel Refineries** export Fuel and import Volatiles.
- **Agricultural Stations** export Provisions and import Manufactured Goods and Fuel.
- **Shipyards** specialize in ship sales, equipment and upgrades, importing Manufactured Goods and Advanced Components.
- **Research Outposts** import Advanced Components and Provisions and provide specialized equipment and upgrades.
- **Commercial Hubs** have less specialized commodity markets and provide banking services.

Station archetypes are selected using weighted probabilities influenced by the classification of their parent planet or moon. Agricultural Stations, for example, are considerably more likely to appear around temperate or oceanic planets, while Volatile Extraction Plants and Fuel Refineries are favoured around certain planetary types and moons of gas giants.

### Economy

Every station generates its own commodity market, with finite buy and sell orders, randomized prices and inventory quantities influenced by colonial development. Stations cannot simultaneously buy and sell the same commodity. Stock gradually replenishes, orders expire and new orders are generated during gameplay. Station archetype and colony level also determine the availability of hangars, ships, upgrades, equipment modules and other services. These economic differences provide the foundation for civilian shipping routes and player trading opportunities.

## Politics

### The United Commonwealth

The United Commonwealth, or UniCom for short, is the dominant political power in the game, and serves simultaneously as an antagonistic police force, benefactor and source of unique missions and rewards for players. There are four primary agencies within UniCom:

* PACE (Port Authority & Customs Enforcement) keeps on the lookout for smuggling operations, black marketeering and other economic crimes.
* ComSec (Commonwealth Security) patrols systems, guards stations and other infrastructure and responds to security threats and criminal incidents.
* UCN (United Commonwealth Navy) function as the military might of UniCom, operating the largest ships and able to bring extremely powerful forces to bear.

Every system in the galaxy is assigned a UniCom Authority rating based on its geographical location, number of Jump Bridge connections, number of colonies, combined colonial development and station count. Authority ranges from 8–10 in the Core, 4–8 in the Mids and 1–4 in the Rim. Unity always has an Authority rating of 10, while isolated systems have an Authority rating of 0. These values influence subsequent military, security and civilian activity.

### Outlaws

Outlaws are an NPC faction that serve as antagonists to both UniCom and the Player. They are universally and mutually hostile with UniCom, and operate outside of the normal confines and rules of UniCom's Authority. There are two types of Outlaw: Bandits and Pirates.

Bandits represent small gangs of outlaws out to victimize and exploit anyone not them. They can not be bargained with, traded with or even parlayed with. They will attack the Player on sight.

Pirates are more organized opportunistic groups of outlaws. They operate similarly to Bandits, but can be bargained with: though they are initially hostile towards the player at the start of their career, they can become neutral and even friendly if the player has established themselves as a known criminal and outlaw via a low enough Standing. Besides not being openly attacked by them, being on neutral terms with the various Pirate Outfits allows players to dock at special pirate stations called Pirate Havens.

Pirate Havens are generated separately from conventional infrastructure. The generator attempts to place three Havens, one for each of the three Pirate Outfits: the Jolly Rogers, the Reavers and the Void Angels. They are exclusively placed in isolated, uncharted systems with no colonies, conventional stations or UniCom Authority. They cannot appear in neutron-star systems or orbit extreme planets. Smaller galaxies restrict Havens to the Rim, while larger galaxies allow up to one in the Mids. Placement favours maximizing the geographical distance between Havens. Each receives a unique pirate-themed name and has its own economy equivalent to a Level 3 colony, including a market that purchases Black Market Goods.

## Other Phenomenon 

Wormholes are also generated at world creation. Each wormhole connection consists of two endpoints placed at random positions in interstellar space, subject to minimum separation requirements and exclusion from solar systems. The number of pairs scales with galaxy size, resulting in two pairs in a 100-system galaxy, six in a 500-system galaxy and eleven in a 1,000-system galaxy, assuming sufficient placement space. These connections are initially hidden and can be discovered through exploration, creating potentially valuable shortcuts across otherwise vast distances.

## Galactic Generation Rules & Settings

System boundaries are calculated from the outermost extent of their celestial bodies and infrastructure, with additional surrounding space. Sector and quadrant jurisdiction follows the central star of each system, preventing a single system from being divided between multiple geographical jurisdictions.

Players can choose to begin in Sector 001 or near a randomly selected conventional station in the Mids or Rim. Other objects, such as asteroids, comets, derelicts and wrecks, are generated dynamically during gameplay rather than being permanently distributed across the galaxy at world creation.

The objective is to generate a galaxy with interconnected geographical, economic and political structures. Rather than generating trade routes, security zones and piracy hotspots as entirely separate features, these emerge from the relationships between stellar geography, transport infrastructure, colonial development, economic specialization and the distribution of Commonwealth authority.

See also [Navigation & Exploration](Navigation-and-Exploration) and [Economy & Commerce](Economy-and-Commerce).
