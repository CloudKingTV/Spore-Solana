# Spore — Civilization Stage

The fourth stage. A planetary-scale RTS / 4X-lite where the player's single village has expanded into a city, and the goal is to unify the entire planet by controlling every other city through one of three paths: Military conquest, Economic buyout, or Religious conversion.

Design inspiration: *Civilization* (global map), *SimCity* (city building), *Command & Conquer* (vehicle squads), *Rise of Nations* (mixed economic/military pressure).

---

## Transition: One Village to One City

At the start of Civilization, the tribal village has expanded into a single city centered on a brand-new **City Hall** (HP 3,600, automatically provided). The map zooms to a rotating, spherical planet divided among up to ~10–12 cities controlled by rival nations. Each rival has its own capital city and its own archetype. As nations capture uncolonized territory, additional cities are founded on strategic spice geysers.

The starting city's archetype is derived from the Tribal Stage trait:

- **Friendly (allied)** → Religious City
- **Industrious / mixed** → Economic City
- **Aggressive (destroyed)** → Military City

The archetype dictates which vehicle editor, which buildings, and which capture mechanic are prioritized — but all three paths are available to all archetypes. The archetype just gets bonuses and the matching superweapon.

---

## The Three Paths

### Military

- **Capture by destruction.** Select a rival city and click "capture." Military vehicles travel there and bombard buildings; if the city hall falls below a threshold, the city surrenders.
- Vehicles trade away speed and health for **power**
- Fastest route to domination if your vehicles can outproduce rivals'

### Economic

- **Capture by buyout.** Establish trade routes from your city to a peaceful neighbor's city by sending an economic vehicle to their city hall and selecting "trade route." The trade bar fills, then you can offer a lump-sum Sporebuck payment to buy the city outright.
- Economic vehicles **lack weapons** (defenseless) — rely on turrets and diplomacy
- Rivals can still attack your trade routes and cities

### Religious

- **Capture by conversion.** Religious vehicles emit a giant hologram of your chief singing/preaching. Entertainment buildings in the target city shut down, citizen happiness plummets, and a religion meter slowly fills. When full, the city converts peacefully.
- Religious vehicles deal colored-beam AoE damage, weaker than military but with conversion side effect
- In combat religious vehicles can hold their own briefly but are outclassed by military

---

## City Building Mechanics

Each city has a fixed plot divided into building slots radiating out from the City Hall. Five building types:

- **City Hall (HP 3,600)** — automatic, one per city. Linked to adjacent houses, doubles factory/entertainment production. Raises the vehicle cap by +5 per city hall.
- **House** — generates citizens/population and connects factories and entertainment. Links shown as green (happiness) or red (unhappiness) beams between buildings.
- **Factory** — produces Sporebucks per link to a house. Each factory generates 1 unhappiness baseline, +1 per link to entertainment.
- **Entertainment** — generates happiness; propagates through houses to offset factory unhappiness.
- **Turret** — defensive structure, 600 HP in Civ Stage, costs 2,000 Sporebucks each. Flavors match archetypes (Military/Religious/Economic/Space/Grox). Strong-defense cities have 6–8 turrets.

### Happiness Mechanics

Citizens sit on a happiness scale driven by the green/red link graph. Unhappy cities produce less income, may refuse to spawn new units, and can revolt. Balance is usually "1 factory per 1 entertainment per 2 houses" near City Hall, repeated in satellite clusters.

### City Specialization

- **Industrial** — factory-heavy, maximum Sporebuck output. Requires imported happiness and strong turrets.
- **Economic / Trade** — balanced.
- **Entertainment / Happy** — entertainment-heavy, low production but hard to convert (religious conversion exploits unhappiness, so max-happiness cities resist it).

Min-max players run one dedicated industrial city (accepting protest), one dedicated "fortress" military/religious city, and mixed cities.

---

## Spice & Planetary Economy

Spice is Spore's planetary resource. Each planet hosts roughly **16–18 spice geysers** on land and sea. A land vehicle drives onto a land geyser; a sea vehicle docks on aquatic ones. Claiming wires it to the nearest friendly city and starts producing Sporebucks.

### Spice Colors and Values (Civ / Space)

Six colors, approximate market value ordered cheap to expensive:

- **Red** — least valuable (~14,000 max)
- **Yellow** — ~21,000
- **Blue** — ~32,000
- **Pink** — ~54,000
- **Green** — ~61,000
- **Purple** — ~73,000, most valuable

Only one or two colors appear on any given planet. Purple is rare and always most valuable; red is always cheap and abundant.

### Sporebucks (§)

- **Civilization cap**: §999,999
- **Space cap**: §99,999,999

Income sources in Civ Stage:

- Factory output (scaled by house/city-hall links and happiness)
- Spice geysers (start at ~1,000 §/min per geyser, deplete over time to ~100 §/min)
- Trade routes with other nations
- Refined spice (factories convert raw geyser spice into tradable spice)

---

## Vehicle Editor

**Three domains × three archetypes = nine distinct vehicle editors.**

Domains:

- **Land** — available immediately; only units that can claim land geysers
- **Sea** — unlocks when the player owns ≥1 coastal city; only units that can claim aquatic geysers
- **Air** — unlocks after controlling 4 cities; cannot claim geysers but ignores terrain

Archetypes:

- **Military** — combat units
- **Economic** — trade convoys (generate Sporebucks when visiting cities)
- **Religious** — broadcast conversion via roof-mounted "holy horn"

### Stats

Three stats on 0–100% scales:

- **Health** — HP
- **Power** — damage / trade strength / conversion strength
- **Speed** — world travel speed

Zero-sum via parts: adding Power shaves Health/Speed. Each part has per-stat contribution shown in the editor sidebar. The editor also has a budget limit.

### Parts

- Chassis / body blocks
- Wheels (land), hydrofoils/hulls/fins (sea), wings/thrusters/rotors/propellers (air)
- Weapons: projectile cannons, pulse lasers, missile racks
- Religious broadcasters (preach-beams)
- Economic decorations, ad-banners
- Accents, flags, lights

Every part is a **rigblock** — Chris Hecker/Ken Perlin's SIGGRAPH 2007 term. A rigblock carries animation metadata and functional metadata so that when dropped on a vehicle body, the engine knows (a) how to animate it procedurally (wheels roll, thrusters fire, wings bank), and (b) what stat and function it contributes.

---

## Building Editor

Four sub-editors — **City Hall, House, Factory, Entertainment** — each cosmetically distinct (City Hall parts are grand and ornate; Factory parts are industrial with smokestacks; Entertainment parts are colorful and animated; Houses are modest) but share the same rigblock architecture as vehicles.

Parts placed on "basic items" (large geometric volumes) and connected with connectors. Categories: window blocks, door blocks, roof blocks, decorative elements, animated features (pumps, smokestacks, lights). Procedural animation: a smokestack puffs smoke automatically; a window glows at night; a rooftop crystal on an entertainment building spins.

Cosmetic freedom but no stat system — the building's performance comes from its functional category, not part selection. This is deliberate: lets players express identity without unbalancing the civ economy.

---

## Capturing Cities in Detail

- **Military Capture** — Send vehicles to target city; attack turrets first (long-range pulse/laser to snipe from outside their range), then buildings, then City Hall. Conquest bar fills as buildings fall.
- **Economic Capture** — Send an economic vehicle to establish a trade route. When full, click "Buy Out." Target accepts for Sporebucks (tens of thousands). Non-aggressive.
- **Religious Capture** — Send religious vehicles. Project holographic preacher; entertainment buildings cease to function; religion meter fills; city converts peacefully.

---

## Superweapons

Once the player controls enough cities (commonly 6+), a superweapon becomes purchasable. **Cost: ~§36,000.** Each archetype has its own:

- **Military — ICBM** — conventional intercontinental ballistic missile. Launches from capital, destroys any remaining rival cities in one strike. Aggressive trait (Warrior lineage).
- **Economic — Global Merger ("Ad Blast")** — blimps dispatched from capital to every remaining unowned city and instantly buy them out. Industrious trait. (The Ad Blitz Space ability is the micro version of this.)
- **Religious — Fanatical Uprising ("Ha-Ha Maker")** — giant holographic versions of your chief appear over every remaining rival city; populations peacefully convert. Friendly trait.

All three are effectively "auto-win" buttons that complete the stage regardless of remaining resistance.

---

## Global Domination and the UFO Reward

Total planet domination — by any combination of capture methods or by superweapon — triggers a cinematic in which the player's civilization achieves spaceflight. A UFO rises from the capital. The player is given their first space vehicle and the game transitions to the galactic scale.

The **"Starman"** achievement fires on this event.

---

## Civ-Stage Archetype → Space Stage Consequence

- **Military completion** → **Warrior** Space archetype, **Raider Rally** (summons pirates)
- **Religious completion** → **Zealot** Space archetype, **Fanatical Frenzy** (mass-convert system)
- **Economic completion** → **Trader** Space archetype, **Ad Blitz** (summons blimp for rapid buyouts)

Mixed play awards **Wanderer**, **Diplomat** (Social-Economic), **Knight** (Social-Military), **Scientist** (Military-Economic), and other hybrids via the 3×3 philosophy matrix.

---

## Stage Length and Strategy

- **Typical casual playthrough**: 1–2 hours on Normal (often the longest stage before Space)
- **Speedrun benchmarks**: ~3:43 on Easy

Common strategies:

- **Military rush** — capture nearest spice geysers, spam cheap high-Power land vehicles, take the second city before AI builds air, leverage air superiority after 4-city unlock
- **Economic sprawl** — all-happy capital, trade routes to every non-hostile nation, pile Sporebucks, buy the planet. Build turrets and defense pacts; rely on allies for aggressors.
- **Religious slow-ball** — churn religious vehicles, convert target cities in waves, cash into Fanatical Uprising at 7 captured cities

Hard-mode advice universally stresses **early turret lines**, because the AI attempts to capture your cities while you push outward.

---

## Common Critiques

- **Three paths aren't mechanically very different.** All three involve building a vehicle type and sending it to a target city. Bomb/preach/trade differs cosmetically but the loop is identical.
- **Vehicle combat lacks depth.** Three stats + zero-sum budget means min-maxed designs converge.
- **Happiness is rudimentary.** Once you know the 1:1:2 pattern, city optimization is solved.
- **Air unlock is pacing-breaking.** Slow slog early, steamroll late.

---

## Sources

- [Civilization Stage — SporeWiki (Fandom)](https://spore.fandom.com/wiki/Civilization_Stage)
- [Civilization — SporeWiki](https://spore.fandom.com/wiki/Civilization)
- [Spore/Civilization Stage — StrategyWiki](https://strategywiki.org/wiki/Spore/Civilization_Stage)
- [Vehicle Creator — SporeWiki](https://spore.fandom.com/wiki/Vehicle_Creator)
- [Building Creator — SporeWiki](https://spore.fandom.com/wiki/Building_Creator)
- [City — SporeWiki](https://spore.fandom.com/wiki/City)
- [City hall — SporeWiki](https://spore.fandom.com/wiki/City_hall)
- [Factory — SporeWiki](https://spore.fandom.com/wiki/Factory)
- [Turret — SporeWiki](https://spore.fandom.com/wiki/Turret)
- [Shell — SporeWiki](https://spore.fandom.com/wiki/Shell)
- [Superweapon — SporeWiki](https://spore.fandom.com/wiki/Superweapon)
- [Spice — SporeWiki](https://spore.fandom.com/wiki/Spice)
- [Sporebuck — SporeWiki](https://spore.fandom.com/wiki/Sporebuck)
- [Philosophy (archetypes) — SporeWiki](https://spore.fandom.com/wiki/Philosophy)
- [Spore: Civilisation Stage Guide — gamepressure](https://www.gamepressure.com/spore/civilisation-stage/za1513)
- [City management — Gamepressure Spore Guide](https://guides.gamepressure.com/spore/guide.asp?ID=5398)
- [City conquest — Gamepressure Spore Guide](https://guides.gamepressure.com/spore/guide.asp?ID=5399)
- [Religious conversion mechanics — WorldBeliefs Blog](https://worldbeliefsblog.wordpress.com/2018/04/12/spore-series-post-2-how-does-religious-conversion-work-as-a-game-mechanic-how-do-religious-vehicles-attack/)
- [Easy Sporebucks Selling Spice — Steam Guide](https://steamcommunity.com/sharedfiles/filedetails/?id=575851894)
- [How to Make and Sell Spice Properly — Steam Guide](https://steamcommunity.com/sharedfiles/filedetails/?id=1082782355)
