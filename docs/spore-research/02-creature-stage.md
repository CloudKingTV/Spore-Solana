# Spore — Creature Stage

The second stage. Third-person action-adventure / RPG hybrid where the player roams a single planet, befriending or destroying rival species, mating to evolve, and filling a brain meter to advance to sentience.

---

## Landing on Land

The Creature Stage begins with your newly-limbed creature dropping from its mother's egg at the family nest, or walking out of the tidepool, depending on which cutscene plays. The camera cuts to a low third-person perspective behind the creature. A tutorial overlay introduces walking, the minimap, the local nest marker, and the first food source.

---

## World Design

The stage is played in a continuous 3D open world on the surface of a single planet. The map is about the size of a continent with visible biomes — grassland, desert, mountains, snowy peaks — though biomes are purely visual in Creature Stage (they don't gate access).

Key landmarks:

- **Your Home Nest** — marked with a house icon on the minimap. Anchors your species and your spawn point.
- **Other Species Nests** — dozens of other creature species dot the map, each with its own nest, pack of individuals, alphas, and babies.
- **Bone Piles (Fossils)** — scattered fossilized carcasses of extinct creatures guarded by Epic Creatures; yield rare Creature Editor parts.
- **Epic Creature roaming zones** — each epic has a rough territory it patrols.
- **UFO Sightings** — cosmetic scripted events where a Space Stage UFO flies overhead and sometimes abducts an NPC creature.

---

## Controls and Combat

Movement uses WASD or click-to-move; camera is mouse-look. The four combat verbs and the four social verbs are both mapped to the same keys (1-4), selected by whether you are in "attack stance" or "social stance" (which you switch between via the target-lock toggle).

**Combat abilities:**

- **Bite** — granted by mouth parts. Quick recharge, low damage. Stat scales 1–5 by mouth tier.
- **Charge** — granted by weapon parts plus feet. A lunging rush that can stun.
- **Strike** — granted by graspers/hands and claw weapons. Wide arc that hits multiple enemies; slow recharge; best for swarms.
- **Spit (Poison)** — granted by weapon/mouth parts. Long-range projectile; typically poison damage-over-time.

A fifth **consequence ability** (Siren Song, Raging Roar, or Summon Flock, depending on Cell diet) acts as an ultimate.

---

## Social Abilities (Befriending)

Social abilities mirror combat — four verbs, mapped to the same 1–4 keys while in social stance:

- **Sing** — mouth-driven. Musical notes float out of the creature's mouth.
- **Dance** — feet-driven. The creature sways side to side to a beat.
- **Charm** — grasper/hand-driven. A chime sounds and yellow particles spiral.
- **Pose** — detail/body-driven. A dramatic posture with a "ta-da" sound.

Each rating runs 1–5. To befriend a creature, you target-lock the other species' alpha or scout and watch what they do. They'll perform one of the four moves; **you must perform the matching move before their bar fills**. A "friendship meter" rises with each correct mimic; fill it completely and the target species becomes Allied (colored green on the minimap). Mismatching the move or using an attack drops the meter.

If your Sing stat is 4 and the target's Sing stat is 1, you dominate that exchange and the bar fills faster — so higher stats make befriending cheaper and fewer rounds of mimicry are needed.

---

## Make Friend vs Attack

Every encounter is a binary: Befriend (Allied = green aura) or Destroy (Extinct species = red skull icon). Each choice awards DNA. Befriending each species scales up the **Social** alignment; wiping each species scales up the **Predator** alignment. Mix of both = **Adaptable**. The three alignments are the Creature Stage consequence traits that carry into Tribal Stage.

---

## Brain Size, Pack Size, and DNA

DNA is the leveling currency. You earn it by befriending, killing, eating, finding bone piles, and hatching eggs. As DNA accrues, your species' brain grows — this is shown on the HUD as a segmented brain meter at top-right. Brain-growth milestones unlock:

- **Pack Member Slots** — start with 0, grow to 3 by stage end. Each slot lets you recruit one allied creature to follow you.
- **Migration** — every major brain tick triggers a species migration, moving your nest to a new biome.
- **Body Size** — your creature grows a little each level.
- **Health** — max HP grows proportionally with brain.

Pack members can be recruited by befriending a species and then calling them over, or by completing certain nest mate interactions. Allied creatures follow you into combat, mimicking your attacks.

---

## The Nest

The nest is your home base. Functions:

- **Respawn** — on death you respawn at your home nest
- **Healing** — standing inside the nest regenerates HP quickly
- **Nest Mates** — 3–5 same-species creatures live here; they follow you if there's a slot open or stay to defend the nest
- **Mating** — approaching a nest mate and pressing the heart button triggers the mating dance. Eggs appear under your creature; each egg you lay spawns a new same-species member.
- **Editor Trigger** — mating invokes the Creature Editor. Everything spent on the prior creature is preserved; you spend accumulated DNA on new or upgraded parts.

---

## Creature Editor Stats

The Creature Editor has seven part categories:

1. **Mouths** — Herbivore mouths, Carnivore mouths (Jaws), Omnivore mouths (Proboscis/versatile). Each grants Bite, Sing, and a diet classification.
2. **Eyes** — pure cosmetic — stalks, beady, sensor-pods. No stat impact.
3. **Arms & Legs (Limbs)** — the rig skeleton; added as pairs. Only the end-caps (hands/feet) give stats.
4. **Graspers / Hands** — Give Strike, Charm, and sometimes Sing/Pose.
5. **Feet** — Give Speed, Dance, Sprint, Jump, Glide, Stealth.
   - E.g., "Stubbtoe" grants Speed 2 / Dance 1 / Sprint 2
   - "Twopaw" grants Speed 2 / Dance 2 / Sprint 1
   - "Webwaddle" grants Speed 2 / Jump 1 / Charge 1
   - High-tier "Scareclaw" (75 DNA) grants Speed 3 / Dance 2 / Sprint 3
6. **Weapons** — dedicated combat parts — claws, horns, venom glands. Give tier-5 Bite/Charge/Strike/Spit.
7. **Details** — cosmetic frills, fins, feathers, spots. Some grant small Charm or Pose stat boosts.

**Complete stat list** (each 1–5):

- **Combat:** Bite, Charge, Strike, Spit
- **Social:** Sing, Dance, Charm, Pose
- **Movement:** Speed, Jump, Sprint, Glide
- **Utility/Survival:** Health, Stealth, Sneak

Max level 5 in a stat caps the ability's damage/appeal; the level is determined by the **highest-level part in that category**, not the sum. This means a smart player stacks a variety of stat categories rather than duplicating the same part.

Every part has a 1–5 tier. Higher tier = higher DNA cost (roughly 15–150 DNA) and higher single-stat contribution. Sneak turns the creature half-transparent; Glide lets it ride on wings after a jump.

---

## Epic Creatures

Epics are the signature hazard. They are randomly generated, enormous versions (roughly 10× the player's stage-1 size) of other species, carrying **~1,000 HP** and one-shotting most creatures. Each map usually has 2–4 epic zones. Approaching triggers ominous music and a camera shake.

Defeating one takes either a full pack coordinated assault or a long kite/poison routine, and rewards heavy DNA plus often a rare part. Befriending an epic is possible but extremely slow; it requires maxed-out social stats and many mimic rounds. Epics guard bone-pile sites.

---

## Rogue Creatures

Rogues are individual mini-epics: unique recolored, buffed versions of a normal species, typically ~250 HP and slightly larger. They roam solo rather than in a pack. Killing a rogue awards moderate DNA; befriending one awards 100 DNA and sometimes a part.

---

## Alpha Species

Each nest has an Alpha — the biggest, toughest member. They have higher HP/stats than siblings. To befriend or extinction a species you must ultimately handle the alpha. Befriending the alpha gives a new Creature Editor part as a reward.

---

## UFO Sightings: First Glimpse of Space

Approximately once per biome visit, a Space Stage UFO flies overhead, often tractor-beaming a nearby creature into the sky before warping away. This is a foreshadowing flourish Wright added to signal the scale escalation coming in later stages. It cannot be interacted with in Creature Stage but contributes to the "alien life exists" feeling.

---

## Archaeological Bone Collectibles

Scattered on the map are **bone piles** — skeletal remains of extinct creatures. Approaching and pressing the interact key causes your creature to dig; a cinematic puzzle reveals a Creature Editor part that gets permanently unlocked. Some bone piles are behind Epic guardians.

**Community wikis count 228 total Creature Editor parts**, many of which are gated behind bone piles. Bone piles are non-respawning; once emptied they stay empty.

---

## Migration to Tribal Stage

When the brain meter completely fills (after roughly the 10th or 11th brain-level), the game triggers the Tribal migration cutscene: your creature gathers around a newly-lit campfire with its entire pack and nest, stands on two legs if not already bipedal, and a narrator voice-over signals the dawn of intelligence.

**Creature Editor is no longer accessible after this point** — future body changes are cosmetic only in Tribal/Civ/Space (the creature is now "locked" as a species).

---

## Consequence Traits: Social / Predator / Adaptable

Exit classification is based on cumulative behavior:

- **Social** (mostly befriended species) — unlocks **Fireworks** in Tribal Stage (an impressing tool alongside instruments), and Shaman/Bard-lineage archetypes later.
- **Predator** (mostly hunted species) — unlocks **Throw Bombs** in Tribal Stage (the chieftain spews mini-bombs in a circle for melee defense).
- **Adaptable** (balanced behavior) — unlocks **Beastmaster** in Tribal Stage (enchant wild animals to follow your chief into battle).

---

## Length, Tips, and Strategies

Creature Stage typically runs 45–90 minutes for a first-time player. An achievement rewards finishing it in under an hour. Community strategies:

- Mate early and often to spend DNA on upgrades before migration
- Use pack members as tanks; they draw Epic aggro while you kite with spit
- Build at least Sing 3 + Dance 3 by mid-stage so befriending is cheap
- Keep a few high-speed feet for escape from Epics
- Visit bone piles in packs; the Epic guarding the pile can sometimes be kited in circles
- Avoid combat while your brain meter is close to the next segment — dying respawns you at the nest and you lose progress momentum
- "Pause boost" and "super jump" glitches are known to speedrunners, exploiting pause-timing to refresh abilities

---

## Sources

- [Creature Stage — SporeWiki (Fandom)](https://spore.fandom.com/wiki/Creature_Stage)
- [Spore/Creature Stage — StrategyWiki](https://strategywiki.org/wiki/Spore/Creature_Stage)
- [Social — SporeWiki](https://spore.fandom.com/wiki/Social)
- [Nest — SporeWiki](https://spore.fandom.com/wiki/Nest)
- [Egg — SporeWiki](https://spore.fandom.com/wiki/Egg)
- [Hyper Epic Creature — SporeWiki](https://spore.fandom.com/wiki/Hyper_Epic_Creature)
- [Epic creature — SporeWiki](https://spore.fandom.com/wiki/Epic_creature)
- [Creature stage walkthrough — sporecheatsandtips](https://sporecheatsandtips.wordpress.com/creature-stage-walkthrough/)
- [Spore Spot: Creature Phase Walkthrough Guide](http://www.sporespot.net/2008/09/creature-phase.html)
- [Spore: Creature Stage — gamepressure.com](https://www.gamepressure.com/spore/creature-stage/zb1505)
- [Making friends | Creature Stage — gamepressure](https://guides.gamepressure.com/spore/guide.asp?ID=5385)
- [Spore Post #2 – Creature Stage — legoless](https://legoless.wordpress.com/2009/04/19/spore-post-2/)
- [Spore Creature Creator's Part Stats + Stacking Stats — DavoOnline](https://www.davoonline.com/phpBB3/viewtopic.php?style=5&t=10992)
- [Spore Trait Tiers guide — Steam Community](https://steamcommunity.com/sharedfiles/filedetails/?id=1483135847)
