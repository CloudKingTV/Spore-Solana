# Spore — Tribal Stage

The third of Spore's five stages. A simplified real-time strategy (RTS) game: the player commands a small tribe of sentient tool-wielding creatures on a single continent with five rival tribes. The goal is to either ally or destroy all five rival tribes, after which the tribe ascends to Civilization Stage.

Design inspiration: *Populous*, *The Settlers*, early *Warcraft* / *Age of Empires*. Will Wright framed each stage as a "watered-down" tribute to a classic genre.

---

## Transition from Creature Stage

When the player maxes out the creature's brain meter, a scripted transition plays. The player's creature wanders back to its nest, picks up a stick, examines it, produces fire, and transforms the stick into an ornate shaman staff. The camera pulls back as the nest visually transforms into a small village: a primitive hut (the Tribal Hall/Chief's Hut) rises out of the ground, a central fire is lit, and new tribe members appear around it.

Important gameplay consequences:

- **The Creature Editor is permanently locked.** No more body, limb, or mouth modifications.
- **The Outfitter (Tribal Planner) is unlocked** in its place.
- **Camera perspective switches** from a chase/third-person creature camera to a top-down RTS camera.
- **Creature Stage abilities** (Bite, Charge, Charm, Sing, etc.) are replaced by tool use.
- **Pets from Creature Stage are preserved**: allied pack members appear as domesticated animals in the tribe's pen (a common min-max play is to keep allied pack creatures before triggering transition).

---

## RTS Gameplay: Perspective and Controls

Camera and controls follow standard RTS conventions:

- Left-click to select
- Left-click-drag for box selection
- Right-click to issue context-sensitive commands (gather, attack, socialize, return)
- Middle-mouse or edge-scroll to pan
- Mouse-wheel to zoom
- Ctrl+number to assign groups; number key to recall

Each tribe member is individually controllable but tiny — you are effectively playing with a squad rather than an army. **At most the player will field 12 living creatures at once**, so skirmishes feel closer to "command your elite RPG party" than Starcraft-style macro.

---

## Population, Hut, and Village Structure

- The tribe begins with a small number of members (typically three; scales with Creature Stage pack size)
- **Total maximum tribe population: 12 creatures.** Each time the tribe ally-defeats or destroys a rival tribe, the population cap rises.
- **Central Chief's Hut / Tribal Hall** is the anchor of the village and functions like a Town Center: source of new tribe members and the target of enemy raids. Destroying a tribe means taking its Hall down to zero HP.
- The village has **6 ancillary hut slots** arranged around the main hall. Each hut can be equipped with one tool type, which then lets any tribe member "pick up" two tools of those types from the hut at no cost.
- **Nine different tool types exist** in total, but only six huts can be present simultaneously — forcing strategic choices.
- New members spawn from the Chief's Hut at a cost in food.

---

## Food Gathering

Food is the sole resource. Deposited on a central "food mat" next to the Chief's Hut. Population, huts, and gifts all cost food.

Methods depend on the species' diet (carnivore/herbivore/omnivore):

- **Fishing** — members stand at a shoreline fishing spot. Carnivores/omnivores bring back fish; herbivores bring back seaweed. Fishing spears speed this up. Generally the most consistent early food source.
- **Hunting** — carnivore/omnivore tribes hunt wild creatures. Killed creatures drop meat.
- **Gathering fruit** — herbivores/omnivores harvest fruit-bearing trees/plants. Gathering canes increase stack size per trip. **Carnivores cannot use gathering canes** — the tool is diet-locked.
- **Farming / Domestication** — feeding a wild creature 15 food while selected via social stance tames it. Domesticated animals occupy the village pen, produce eggs (universal food), and defend the perimeter. Up to three species in the pen simultaneously.
- **Egg stealing** — rogue creature nests contain eggs. Risky if the parent creature is nearby.

**Diet-specific special abilities:**

- **Carnivores: Traps** — lay a trap that lures and kills wild creatures
- **Herbivores: Refreshing Storm** — summons rain that regrows fruit
- **Omnivores: Flying Fish** — summons a sea monster that hurls fish onto shore

---

## Tools

Each tribe member has **2 tool slots**. Any member can carry any two tools (except where diet locks one). Tools are free once their parent hut exists. Three categories: Weapons, Instruments, Support.

### Weapons

- **Stone Axe** — close-combat melee. Highest DPS vs creatures and enemy tribesmembers. Starting tool for carnivores.
- **Throwing Spear** — ranged. Lower per-hit damage; allows kiting. Starting tool for omnivores.
- **Flaming Torch** — anti-structure. Mediocre vs creatures (low DPS) but very effective against enemy huts — the tribe's primary way to raze a rival Chief's Hut. Starting tool for herbivores.

### Instruments (for allying)

- **Maracas** — percussion/shaker
- **Didgeridoo** — wind instrument
- **Wooden Horn / Drum** — third instrument

When attempting to ally a rival tribe, a speech bubble appears showing an icon of one of the three instruments. The player must have that instrument available and play it; successful performances fill a friendship meter. Ideal ally parties carry all three instruments.

Instruments deal no damage and are effectively worthless in combat.

### Support Tools

- **Healing Rod** — heals friendly tribe members
- **Fishing Spear** — speeds up fishing
- **Gathering Cane** — increases fruit carrying capacity (herbivore/omnivore only)

### Weapons vs Instruments Tradeoff

With only 6 hut slots out of 9 possible tools, the player must commit. Pure warriors run Axe + Spear + Torch + Healing Rod + Fishing/Gathering. Pure diplomats run the three instruments + Healing + Fishing/Gathering. Mixed ("Chief") tribes usually run one or two weapons plus two instruments.

You cannot simultaneously ally and attack — a tribe has to commit the trip to a friendly overture (instruments + gift) or a hostile one (weapons). Switching tools mid-mission requires running back to the village.

---

## Outfitter / Tribal Planner (Clothing Editor)

Body and limbs are locked, but the player can:

- Recolor the creature and apply new pattern textures
- Add clothing/accessories from **6 slot categories**: Hats, Masks, Chest, Shoulders, Symbols (emblems), Details

Part counts (base game):

- 10+ hats
- 6 masks
- 8 chest pieces
- 6 shoulder spaulders
- 6 symbol parts
- 10 detail parts
- **Total: ~46 tribal accessories**

Complexity/budget limit: approximately **200 points** shared across parts. Each accessory provides one or more ratings in four categories: **Gathering, Combat, Social, Health**. The outfitter acts as a mini "class build" interface — turn your species into a pacifist glass-cannon social build, a combat-max warrior build, or a balanced chief build.

---

## Combat vs Socializing

### Social (Ally) Path

1. Send a party carrying instruments (and optionally food) to the rival village
2. Right-click the rival tribe's food pile with the gift option to give food — **at least 10 food per gift**
3. When prompted via speech bubble, play the requested instrument. Multiple prompts may cycle.
4. Dancing around the rival tribe's central fire with tribe members selected provides bonus affinity
5. When the relationship fully fills, the tribe becomes **allied**. Allies periodically send food to your village but do not merge or give direct military aid.

Each ally adds a head/mask to the transition totem, and the tribe's effective population cap rises.

### Aggressive (Destroy) Path

1. Equip tribe members with weapons (axes/spears/torches)
2. March on the rival village. Kill their tribe members; optionally slay their domesticated animals
3. Torch the rival Chief's Hut until it collapses
4. The tribe is marked **destroyed**. A head is added to the totem.

Mixed strategies (ally some, destroy some) push the tribe toward the neutral **Chief** archetype.

---

## Rival Tribe Attacks and Hazards

- **Rival raids** — periodic raiding parties to steal food or torch huts. Power scales with progression.
- **Food-stealing raiders** — run in, pick up food, heal off it instantly if attacked, and run away.
- **Wild creatures** — aggressive fauna wanders into the village.
- **Rogue creatures** — boosted mini-epics (~250 HP). A carried-over pack ally from Creature Stage appears as a "pet rogue" at the start of Tribal Stage — very useful defense.
- **Epic creatures** — giants with thousands of HP; one-shot standard tribesmembers. Canonical tactic: kite with spears.

Pirate raids per se are a Space-Stage feature; in Tribal Stage, the equivalent hazards are raiding parties, wild creatures, and epics.

---

## Archetype Consequences (Shaman / Warrior / Chief)

The ratio of tribes allied vs destroyed determines the trait card:

- **Shaman** (all/mostly allied → Friendly trait) — starts Civilization as a Religious city. Feeds into Shaman Space archetype (Return Ticket ability) and related friendly branches.
- **Warrior** (all/mostly destroyed → Aggressive trait) — starts Civilization as a Military city. Feeds into Warrior Space archetype (Raider Rally ability).
- **Chief** (mixed → Industrious/Adaptable trait) — balanced/Economic-leaning Civilization start. Feeds into Trader/economic Space archetypes with Ad Blitz ability.

The Friendly→Religious, Industrious→Economic, Aggressive→Military chain is one of the game's explicit "consequence trait" mechanics.

---

## Transition to Civilization Stage

Collect 5 "heads" on the totem next to the Chief's Hut — one per rival tribe either allied or destroyed. When the fifth head is added, a cutscene plays: the village expands, buildings of stone and wood replace the huts, and the player's single village becomes a full-fledged city on a globe-view of the planet.

The player is dropped into Civilization Stage with 1 starting city of a type determined by how they played Tribal.

---

## Stage Length and Strategy

- **Typical casual playthrough**: ~30–60 minutes on Normal
- **Speedrun benchmarks**: under 4 minutes on Easy
- Aggressive runs are faster (razing a hut is quicker than filling an ally bar)
- Optimal strategies:
  - Secure food early via fishing
  - Build 2–3 huts before engaging any other tribe
  - Decide alignment early — mid-run tool swaps are expensive
  - Always keep at least one healer
  - Don't unlock all three instruments before maxing population (some hut slots are needed for weapons or support)

---

## Sources

- [Tribal Stage — SporeWiki (Fandom)](https://spore.fandom.com/wiki/Tribal_Stage)
- [Spore/Tribal Stage — StrategyWiki](https://strategywiki.org/wiki/Spore/Tribal_Stage)
- [Weapon (tribal tool) — SporeWiki](https://spore.fandom.com/wiki/Weapon_(tribal_tool))
- [Outfitters — SporeWiki](https://spore.fandom.com/wiki/Outfitters)
- [Tribal Planner — SporeWiki](https://spore.fandom.com/wiki/Tribal_Planner)
- [Domestication — SporeWiki](https://spore.fandom.com/wiki/Domestication)
- [Diet — SporeWiki](https://spore.fandom.com/wiki/Diet)
- [Tribal stage walkthrough — Spore Cheats and Tips](https://sporecheatsandtips.wordpress.com/tribal-stage-walkthrough/)
- [Spore Post #3 – Tribal Stage — legoless](https://legoless.wordpress.com/2009/07/26/spore-post-3/)
- [Traits, Consequences and Archetypes — Steam Guide](https://steamcommunity.com/sharedfiles/filedetails/?id=502655515)
