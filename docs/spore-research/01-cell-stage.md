# Spore — Cell Stage

The first of Spore's five stages. Played in a 2D-on-a-plane tidepool. Serves as introduction to the game's core loops: eat, grow, unlock parts, mate, evolve.

---

## Opening Cinematic & Panspermia Premise

The game opens with a "zoom out to the cosmos" cinematic that Will Wright has repeatedly cited (IEEE Spectrum, Discover Magazine, GDC keynotes) as the emotional hook for Spore's scale-based design. A Monolith-like narrator explains that life can arrive on a planet from space. A meteor streaks through the galaxy, breaks apart in atmosphere, and crash-lands into the ocean of a young world, shattering into fragments that scatter microbes across the tidepool.

The concept is **panspermia** — the real scientific hypothesis, championed by Fred Hoyle and Svante Arrhenius, that life can travel the galaxy as hitchhikers on meteorites. Wright has said Maxis consulted astrobiologists precisely to ground Spore's origin in this idea, which is also why **meteor fragments appear throughout the Cell Stage as sources of evolutionary upgrade parts**.

Immediately after the impact cinematic, the player is prompted with a diet choice at the Cell Stage start screen — "What kind of cell are you?" — via an illustrated card showing a Carnivore (jaws) or Herbivore (plant-eater filter mouth).

---

## Diet Choice (Herbivore / Carnivore / Omnivore)

The diet card selects the default mouth you spawn with:

- **Herbivore** — spawn with a green "plant-eater" filter mouth. Food source: floating green plant matter, seaweed, and algae particles ejected from popped plant nodules.
- **Carnivore** — spawn with a red toothed jaw. Food source: red meat chunks dropped when you kill other cells, plus whole small prey cells.
- **Omnivore** — not offered at start. Unlocked by *behavior*: if you use a proboscis or keep adding both jaws and filter mouths and consistently eat both food types, the game awards the Omnivore consequence card at stage end.

A hidden ratio tracks "what the game thinks you are." Consuming meat/prey raises a carnivore meter; consuming plants raises an herbivore meter. A mix produces the omnivore flag.

At the end of the stage the game picks the dominant behavior and hands you a Trait Card in the Cell-to-Creature cinematic. This card:

- locks which mouth categories are available in the Creature Editor
- determines which "consequence ability" is unlocked later in the Creature Stage

---

## Tidepool Gameplay on a 2D Plane

The stage plays on a 2D horizontal slice — colloquially a "side-scroll on a plane" — of an underwater tidepool. The camera is top-down and zoomed very close at the start. As your cell grows, the camera pulls out, revealing more cells, more food, more predators, and eventually epic-sized cells of the same pond. This zoom-out is designed to convey evolutionary time-and-scale in a single continuous screen.

Light-colored microscopic debris drifts by. Meteor fragments orbit around. Plant nodules spawn green food. Blood chunks and corpse-meat spawn red food. There is no biome variety; the whole stage takes place in the one tidepool on the impact planet.

---

## Controls

Cell Stage has the simplest control set in Spore:

- **Move** — hold Left Mouse Button / point the mouse; the cell swims toward the cursor. WASD also pans.
- **Eat** — move your mouth-part into a plant or meat chunk; consumption is automatic.
- **Attack / Flee** — ramming a smaller cell with a spike or jaws auto-attacks. Holding Shift or tapping Spacebar triggers boost (if a jet is equipped). Right-clicking activates poison/electric if unlocked.
- **Mating Call** — click the "mate" icon when a compatible same-species cell is nearby. This opens the Cell Editor.
- **Dash / Burst** — holding the boost key spends a small speed reservoir. Jets increase max speed and let you outrun predators.

---

## Progression: DNA, Growth, and the Progress Bar

At the bottom of the screen a horizontal progress bar tracks the cell's maturation. There are roughly **ten micro-levels of growth**, but only five are marked with vertical dividers. Hitting a divider triggers a growth spurt: the cell gets visibly larger, gains a bit of health, the camera zooms out, and new (bigger, scarier) cells populate the pool. The final divider fills after the fifth growth — this plays a cutscene where the cell develops a proto-brain, and the game invites you to "Go Land" via the Creature Editor.

**DNA points** are the currency. You earn them by eating food and by killing/defeating predators. Baseline part costs:

| Part | DNA Cost | Function |
|------|----------|----------|
| Herbivore Mouth (Filter) | 15 | Eats green plant matter |
| Carnivore Mouth (Jaw) | 15 | Eats meat chunks; doubles as melee weapon |
| Omnivore Mouth (Proboscis) | 25 | Eats plants AND meat; can drain other cells like a straw |
| Spike | 10 | Melee-spike damage on contact; breaks meteor fragments |
| Poison (Toxin sac) | 15 | Grants Spit Poison; up to 6 can be equipped |
| Electric | 25 | Emits shock pulses when charged; up to 6 can be equipped |
| Cilia | 15 | Slow passive movement upgrade; responsive turning |
| Flagella / Tail | 15 | Faster swim; multiples stack |
| Jet | 25 | Powerful boost / ~2× top speed |
| Eye (various shapes) | 0 (cosmetic) | Visual only in Cell Stage |

**Key rule**: Poison and Electric do *not* damage other cells that already have the same part, creating simple rock-paper-scissors dynamics. The Proboscis is the only way to drink juice from seaweed stalks and siphon health from larger cells.

**Uniquely among Spore editors**: Cell Editor parts are stackable — adding two Flagella is twice as effective.

---

## Part Unlock Paths

Three acquisition paths run in parallel:

1. **Meteor Fragments** — periodically, broken meteorite shards drop in the pool. Ramming or eating one cracks it open, revealing a new part (shown as a glowing icon). Picking it up adds the part to your editor inventory permanently.
2. **Eating/Defeating Other Cells** — some cells carry parts you haven't unlocked. Killing the cell and consuming its body occasionally awards the part. Primary path for carnivores.
3. **Mating Call** — once you have found a mate of your own species, the bubble-heart icon appears; calling the mate opens the Cell Editor. You can then spend accumulated DNA to attach any parts you've collected.

---

## Enemies

Populating the pool alongside your cell:

- **Small neutral cells** — easy prey or passive food (floaters and flagellated drifters)
- **Aggressive same-size cells** — rush you when you come within detection range; armed with spikes or poison
- **Larger predators** — bigger than you for that growth tier; try to eat you and must be fled from until you grow
- **Giant epic-sized cell ("big cell")** — Spore's Cell-Stage equivalent of an Epic Creature. Always orders of magnitude bigger than you; can swallow your cell whole. Generally only defeatable after full growth, if at all; speedrun guides recommend avoiding it entirely.

---

## Mating, Reproduction, and the Cell Editor

When enough DNA accumulates, a floating pink/mauve heart icon appears in the UI. Clicking it triggers the mating call, which broadcasts a pulse; a same-species cell of opposite color swims over. The two cells nuzzle, and the **Cell Editor** opens.

In the editor you place parts around a top-down silhouette of your cell. Parts can be rotated but move only in 2D (XY) on the cell body. **Symmetry is automatic** when you place one part: a mirror copy appears on the opposite side, using the same DNA.

Clicking "Done" spends the DNA and spawns you back in the pool as a pair of gametes swimming out from the mother cell, now wielding the new configuration.

---

## Transition to Creature Stage

At full progress-bar, a cutscene plays: the cell develops a rudimentary brain lobe, a pair of proto-legs emerges, the camera pulls way out for the first time, and the game invites you to the **Creature Editor** with the prompt "Go Land."

The editor opens pre-loaded with the cell's final configuration. **Maxis deliberately hard-gates adding legs here**: the Creature Editor flashes the leg icon and won't let you leave the editor until at least one pair of limbs is attached. Once you confirm, a second cinematic plays — your creature crawls out of the surf onto the beach of the planet, plants a first footprint, and the third-person Creature Stage begins.

---

## Consequences Carried Forward

The trait awarded on exit determines:

- **Which mouth categories are unlocked** in the Creature Editor (herbivore-only, carnivore-only, or both for omnivores)
- **Which consequence ability** you will eventually get in the Creature Stage:
  - **Siren Song** (Herbivore) — pacifies nearby creatures
  - **Raging Roar** (Carnivore) — frightens nearby creatures
  - **Summon Flock** (Omnivore) — calls a flock of allies
- A hidden philosophical tag that propagates through every later stage. Cell-stage diet ultimately influences which Space Stage archetype you can roll into — e.g., pure-herbivore chains favor Zealot/Diplomat archetypes; pure-carnivore chains favor Warrior/Knight archetypes.

---

## Achievements Tied to Cell Stage

Documented community-logged Cell Stage achievements include:

- **Landfall** — finish the Cell Stage and walk onto land for the first time
- **Aluminum Cell** — finish the Cell Stage on Hard difficulty
- **Herbivore / Carnivore / Omnivore** — trait cards awarded and recorded on the player profile
- **Genesis** (sometimes listed) — complete a full campaign starting from Cell Stage

---

## Approximate Completion Time

Community consensus places Cell Stage at **roughly 10–20 minutes** for a first-time player on Normal difficulty. Speedrun guides on speedrun.com show sub-5-minute Cell Stage segments for experienced Any% runs. The full "cell to space" run takes 1–2 hours for experienced players, up to 15 hours for a deliberate player using the editors heavily.

---

## Design Notes

Will Wright framed the Cell Stage as:

- **A tribute to genres** — Cell Stage is an homage to *flOw* (Jenova Chen's student game).
- **Scale as protagonist** — the player's emotional journey is "I started as a speck and now I'm a creature that makes other species bow."
- **Inspirational, not educational** — "We didn't want it to be overtly educational. I wanted it to be inspirational and motivational." When real biology got in the way of fun (real single-cell life doesn't have eyes or poison sacs), Maxis diverged from it.

---

## Sources

- [Cell Stage — SporeWiki (Fandom)](https://spore.fandom.com/wiki/Cell_Stage)
- [Cell Stage — Unofficial Spore Wiki (Miraheze)](https://spore.miraheze.org/wiki/Cell_Stage)
- [Spore/Cell Stage — StrategyWiki](https://strategywiki.org/wiki/Spore/Cell_Stage)
- [Spore/Cell Creator — StrategyWiki](https://strategywiki.org/wiki/Spore/Cell_Creator)
- [Omnivore — SporeWiki](https://spore.fandom.com/wiki/Omnivore)
- [Diet — SporeWiki](https://spore.fandom.com/wiki/Diet)
- [Spore Post #1 – Cell Stage — legoless](https://legoless.wordpress.com/2009/02/19/spore-post-1/)
- [Spore: Cell Stage — gamepressure.com](https://www.gamepressure.com/spore/cell-stage/z61500)
- [Spore basics — sporecheatsandtips](https://sporecheatsandtips.wordpress.com/spore-basics/)
- [Any% Diplomat route — Speedrun.com Spore](https://www.speedrun.com/spore/guides/e0df9)
- [Speed Demos Archive — Spore](https://speeddemosarchive.com/Spore.html)
- [Q&A With Will Wright — IEEE Spectrum](https://spectrum.ieee.org/qa-with-spores-will-wright)
