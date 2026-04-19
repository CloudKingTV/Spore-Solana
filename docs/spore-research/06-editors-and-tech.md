# Spore — Editors & Technology

Every editor in Spore shares a consistent grammar: a **3D viewport** with a rotatable creation on a brass-and-wood "workshop" pedestal, **part palettes** organized into tabbed categories, **drag-and-drop placement with instant snapping to implicit surfaces**, a **budget meter** (DNA, Sporebucks, or "complexity"), a **paint mode** with base/coat/detail layers, and a **test mode** that runs procedurally generated idle animations.

---

## 1. Editors (In Exhaustive Detail)

### 1.1 Cell Editor

The Cell Editor is the simplest of the creature editors. A cell is **a flat 2D-ish disk** (no true spine; all parts attach radially to a single soft-body blob). Parts are **stackable** — unique among Spore editors — so adding two Flagella is twice as effective as one. The budget is **DNA Points**, which are earned by eating during the Cell Stage (each successful bite or pellet gives DNA).

**Cell-stage part categories:**

- **Mouths (diet-defining, mutually exclusive in effect)**:
  - **Jaw** — carnivore mouth, deals damage to other cells, eats meat chunks
  - **Filter Mouth** — herbivore mouth, eats green plant motes
  - **Proboscis** — omnivore mouth, eats both meat and plants (and eggs)
- **Movement parts**:
  - **Flagella** (~15 DNA) — steady, smooth propulsion; cheap
  - **Cilia** (~15 DNA) — same speed as flagella but sharp, responsive turning
  - **Jet** (~25 DNA) — burst propulsion, roughly twice the top speed
- **Offensive/defensive parts**:
  - **Spike** — contact damage and the only way to break open meteor fragments that hide hidden parts
  - **Poison (Spit)** — expels a green cloud that damages pursuers
  - **Electric** — shock arcs zap nearby predators; excellent defensive perimeter
- **Sensory/cosmetic parts** — Eyes (various), decorative nubs

**Symmetry** is enforced but loosely radial. **No spine**; sculpting is limited to scaling the cell body as a whole. Paint mode exposes a limited palette of wet/translucent color schemes.

### 1.2 Creature Editor (Creature Creator)

The famous one. The **entire creature is grown from a single manipulable spine of metaballs**.

**Workflow:**

1. **Start with a trunk** — the editor opens with a small floating blob of putty defined by a short segmented spine. Vertebra nodes appear as yellow dots when you hover.
2. **Sculpt by dragging** — drag a vertebra to reposition it. Drag the tips of the spine to extend or shorten. Drag perpendicular to the spine to fatten or thin segments. Holding Shift constrains to axis; scrolling a vertebra scales it. **New vertebrae are automatically inserted** (or welded).
3. **Metaball body** — along the spine and limbs, the editor distributes spherical **metaballs** (implicit blobs defined by a radial field function — when two are near, their fields sum and the iso-surface merges into one smooth mass). This is what lets arbitrary-topology creatures still have unified skin.
4. **Skin & tessellate** — the iso-surface is polygonized at runtime. **Skin weights are derived automatically** from which body part contributed each metaball.
5. **Attach parts** — every part snaps along the surface; limbs are drawn as ball-and-socket chains that auto-extend with intermediate segments.

**Symmetry toggle** — by default mirrored across the sagittal plane. **Holding the `A` key** (introduced in patch 1.05) bypasses symmetry, allowing a single asymmetrical part.

**Part categories** (seven tabs displayed around the bottom of the screen):

1. **Mouths** — Reptilian, Insectoid, Fish, Bird-of-Prey, Primate, Amphibian, Lamprey, Mammalian, Swine, Herbivorous Bird. Each part sets the creature's diet and contributes levels of **Bite** and **Sing**.
2. **Eyes** — Orb, Bug, Cartoon, Mammal, Reptile, Stalk-eyes, and many variants. Eyes do not give ability points but affect "identity."
3. **Ear/Sensor (Details subgroup)** — noses, antennae, ears; often cosmetic but some contribute to Sneak/Sense.
4. **Graspers (hands)** — Amphibian, Primate, Normal/Scary Insect, Normal/Scary Reptilian, Normal/Scary Mammalian. Hands unlock **Strike**, **Charm**, **Pose**, and the ability to pick up objects and use tribal tools later.
5. **Feet (and Arm/Leg segments)** — Reptilian, Pawed, Bird-like, Primate. Feet contribute **Speed**, **Jump**, **Sprint**, **Stealth**, and **Dance** ratings. Each limb segment costs **1.5 complexity** and is drawn by clicking a limb root then a tip point.
6. **Weapons (Offensive Details)** — spikes, claws, pincers, tusks, electric sacs, spitters. Contribute **Bite**, **Charge**, **Strike**, or **Spit** (the four combat abilities), each rated 1–5.
7. **Details (Plumage / Cosmetic + Social)** — **fronds, back fins, tail flags, frills, horns, manes, feathers, bioluminescent spots**. Contribute Sing / Dance / Charm / Pose, plus the **Glide** ability if wing-shaped parts are used.

**Complete list of creature stats** (each 1–5):

- **Combat**: Bite, Charge, Strike, Spit
- **Social**: Sing, Dance, Charm, Pose
- **Movement**: Speed, Jump, Sprint, Glide
- **Utility/Survival**: Health, Stealth, Sneak

**Key rule**: Max level 5 in a stat is determined by the **highest-level part in that category**, not the sum. This means a smart player stacks a variety of stat categories rather than duplicating the same part.

**DNA Points (currency)** — parts cost between **5 and 250 DNA** each depending on tier. Starting budget is **125 DNA** for an "Early Creature" or **2,000 DNA** for a "Normal Creature" created outside stage play. The `adddna` cheat adds 150 per use.

**Complexity Meter** — Independent of DNA, caps the total structural cost. Each arm/leg segment is 1.5; most detail parts are 1. The cap exists to guarantee creatures load inside a few kilobytes and render smoothly on 2008 consumer PCs. The `freedom` cheat disables it. In the full Creature Editor there are **~400 parts** across the tabs.

**Paint Tool** — Paint mode is a sequence of three procedural layers — **Base, Coat, Detail** — each chosen from a gallery of patterns (stripes, spots, gradients, tribal, scales, etc.). A Spore part's UV map is internally divided into **five regions**: Base, Coat, Detail, Textured (non-color-mapped zones like mouth interiors), and Identity (team color in Civ/Tribal). Rather than the user dragging a brush, **particle painters run across the creature's surface**, extruding stamps along their paths. System presented at SIGGRAPH 2007 under "Player-Driven Procedural Texturing" with its backbone being **Andrew Willmott's Swarm particle system**.

**Testing mode** — cycles the creature through the full procedural animation library: **idle, strut (walk), run, dance, sing, pose, charm, attack, eat, sleep**.

### 1.3 Outfit Editor (Tribal Outfitter → Civilization Outfitter → Captain Outfitter)

Introduced in Tribal Stage, the **Outfitter** re-opens the creature's base model (locked: no body sculpting, no body parts — only clothing) and lets the player add accessories to **six body slots**:

1. **Hats** — 10+ options
2. **Masks** — 6+ options (face pieces)
3. **Chest** — 8 body coverings
4. **Shoulders (Spaulders)** — 6 options
5. **Symbols** — 6 symbol patches (team iconography)
6. **Details** — 10 small adornments (belts, wristbands, anklets)

The **Tribal Outfitter** has roughly **46 accessories** total and a **200-point outfit budget**. Each accessory grants one of four ratings: **Gathering, Combat, Social, Health**.

In the **Civilization stage**, the same outfitter returns (now with uniforms for city inhabitants) and accessories grant combat/social/economic biases appropriate to your city's philosophy.

### 1.4 Building Editor

Activated at the start of the Civilization Stage. The Building Editor has the same metaball-like assembly grammar as the Creature Editor but operates on **rigid structural parts** (walls, roofs, towers, domes, vents, antennas, banners, etc.) attached to a rectangular footprint. Budget is "complexity."

Cities hold exactly **one of each of four functional building types**, plus Turrets:

- **City Hall** — designed first; marks the city center; raises the **vehicle limit** by 5 per hall
- **House** — boosts happiness; placed near Factories mitigates unhappiness; placed near Entertainment amplifies both buildings' positive effects
- **Factory** — generates Sporebucks per minute; generates **unhappiness** in surrounding houses if placed too close
- **Entertainment** — generates happiness; boosts nearby House output
- **Turrets** — are **not** player-designed; they come with a pre-chosen Maxis model

### 1.5 Vehicle Editor

Unlocked in Civilization. **Three vehicle domains × three civic archetypes = nine distinct vehicle editors**.

**Domains:**
- **Land** — first unlocked; the only units that can claim land-based Spice geysers
- **Sea** — unlocked with coastal cities; claims aquatic Spice geysers
- **Air** — unlocked after capturing the fourth city; cannot claim geysers but ignores terrain

**Archetypes:**
- **Military** — combat units
- **Economic** — trade convoys
- **Religious** — broadcast a conversion field

Each vehicle has three numeric stats (**Health, Power, Speed**) driven by the parts chosen. Parts include chassis, wheels/treads/hovers/floats/propellers/jets, weapons, religious loudspeakers, economic cargo, and cosmetic details.

### 1.6 UFO Editor (Space Stage)

The UFO Editor is essentially a union editor — **it exposes the parts palettes from all nine vehicle editors plus space-specific cosmetic parts**. The UFO is the player's avatar; its parts are cosmetic (gameplay tools like weapons, terraforming rays, and abduction beams are **Ship Tools** purchased separately).

Ship Tools are split into:

- **Permanent Tools** (always active — e.g., Interstellar Drive, Cargo upgrades)
- **Charged Tools** (limited-use consumables)
- **Standard Equipment** (passive bonuses)

Tool categories include **Planet Atmospheric tools** (atmosphere/temperature raising and lowering), **Planet Sculpting tools**, **Planet Coloring tools**, **Abduction Beam**, **Social tools** (Embassy, Super Happy Ray), and **Weapons** (missiles, lasers, proton bombs, anti-matter bombs, planet busters).

### 1.7 Flora Editor (cut; still present in data)

Maxis developed a **Flora Editor** with four part categories — **Trunks, Leaves, Details, Fruits** — but it was **cut from the final game** before ship. Its remnants still live in the data: `sporeApp.exe -state:FloraEditor` boots into the stripped editor, but **all part models are empty/invisible**, and creations cannot be saved nor uploaded. Fan communities (notably Rob55rod's Branching Evolution, and the later GitHub project `A-xesey/Flora-Editor-Reconstruction`) have reverse-engineered portions of it.

### 1.8 Galactic Adventures Captain Editor (2009 expansion)

*Spore: Galactic Adventures* introduced the **Captain Outfitter**, an expanded Outfit Editor for the single creature the player beams down to planets. **Captain Outfitter parts are functional**: each is a piece of equipment that grants an **ability** keyed to Q/E/R/F/etc. during adventures.

**32 new accessories** total, unlocked across **10 captain ranks** earned by completing missions for Captain Points.

Abilities include **Holo Charm, Stealth Field, Freeze Blast, Summon Swarm, Jump Pack, Shield Booster, Zealot Charge, Stam-Booster**, and more. New stats — **Energy** and **Shields** — are introduced because many parts consume energy.

---

## 2. Technology

### 2.1 The Maxis Spore Engine

Spore ran on an **in-house Maxis engine**, not Sims 2 or SimCity tech, purpose-built to handle dynamic mesh generation, procedural texturing, procedural animation, and seamless scale transitions from micron-level cells to galactic maps.

Targets **2008 consumer PCs** — rough spec of Pentium 4 2.0 GHz / 512 MB RAM / 128 MB VRAM (minimum) and dual-core with a GeForce 7-class GPU recommended.

**Key engine building blocks:**

- **Implicit surfaces (metaballs)** — for all creature and plant bodies, polygonized at runtime
- **Swarm** — Andrew Willmott's particle/effects system, the "lingua franca" for data-driven procedural systems at Maxis. Drove paint system, sparkle/spawn effects, and procedural texturing
- **Sean O'Neil's atmospheric scattering and fractal planet work** — O'Neil consulted on the "dynamic generation and rendering of a fractal-based world." His published work on GPU-side atmospheric scattering shows up in the space stage's planet haloes
- **ParticleMan** — simulation tool used to compute gravitational attraction between particles (repurposed for fluid-like effects during terraforming and bacterial swarms in cell stage)

### 2.2 Procedural Animation (Chris Hecker)

**Chris Hecker** joined Maxis in 2004. He was responsible for the technical pillars of creature **tessellation, painting, skinning, and animation** and for publishing the SIGGRAPH 2008 paper **"Real-time Motion Retargeting to Highly Varied User-Created Morphologies"** (alongside the 2007 GDC talk **"How to Animate a Character You've Never Seen Before"**).

**The problem**: animators cannot key-frame an animation for a creature shape the animator has never seen.

**The solution has two halves — an authoring tool and a runtime:**

- **Spasm** — a custom **OpenGL-based animation authoring tool** Hecker built in-house. In Spasm, animators pose and key-frame against an abstract reference skeleton, but data is stored in a **morphology-independent form**: not joint angles against a fixed skeleton, but **semantic constraints** (e.g., "left foot plants on ground here," "grasping hand gestures here at this amplitude," "head turns toward target").

- **Runtime IK solver** — when the game plays an animation on an arbitrary creature, the stored constraints are applied **through an inverse kinematics solver** that maps them onto whatever skeleton the creature actually has. For a creature with three legs or six legs or asymmetric legs, the system detects **footfall candidates** and phases them into a **gait** generated procedurally based on spine length, limb length, and count.

- **Gait generation** — the system infers a locomotion pattern from morphology: a two-legged creature gets a biped walk cycle, a four-legged creature gets a trot, a creature without legs gets a slither/inchworm. Creatures with wing-category parts unlock **Glide**.

- **Foot planting** — IK locks planted feet to their ground contact point; the rest of the body (spine, head, tail) continues with dynamic physics-like sway.

- **Grasping** — Graspers have special retargeting: the game places tribal tools and food into the hand closest to the action, and the IK adjusts the arm to reach.

- **Animation library sharing** — Because all animations are morphology-independent, **the same authored animation clip can drive a 1-legged snake-man, a 6-legged centipede, and a classical biped** with the identical semantic intent. This was the crucial innovation Wright credited as "advancing procedural animation by several years."

### 2.3 Procedural Skinning and Texturing

Spore creatures do not have authored UV maps; the engine must generate UV coordinates on the fly for each newly sculpted creature. Solution is a hybrid:

- Each **part** (a mouth, a wing, a foot) ships with **pre-authored UVs in its local coordinate system**
- The **body (metaball mass)** has UVs generated by a particle-based paint system. **Particles traverse the implicit surface**, stamping the base color, then the coat pattern, then the detail pattern, into a runtime texture map. Because particles respect surface geodesics, textures are continuous across arbitrary topology
- Bone weights are generated from the metaball-to-bone association

The SIGGRAPH 2007 sketch "Player-Driven Procedural Texturing" is the public reference.

### 2.4 Procedural Voices

Spore's creatures vocalize. The voice is **shaped by morphology**: larger creatures (more metaball volume) get deeper, slower voices; smaller creatures get higher, faster voices.

**Roger Jackson** (voice actor for Mojo Jojo and the Saw series' Jigsaw) provided many of the raw creature vocalizations, most of which are **pitch-shifted** up or down at runtime according to creature size. Audio director **Kent Jolly** assembled hundreds of animal recordings (both original field recordings and from libraries) and electronically sliced, filtered, and recombined them.

For sapient-stage speech (Tribal through Space), characters speak a **procedurally generated gibberish** with simulated prosody — short utterances pitched to the creature's voice. The result is an alien-but-emotive babble.

### 2.5 Pollinated Content and PNG Steganography

Every creation in Spore (creature, building, vehicle, UFO, flora, outfit) is saved as a **PNG image** displaying a screenshot of the creation, with the actual construction data hidden inside the PNG via **steganography**.

- The payload is the **DNA script** — a compact list of part IDs, spine control points, part positions/rotations/scales, and paint choices — typically **just a few kilobytes** per creation.
- Encoding uses **least-significant-bit (LSB) steganography**: the **LSBs of the RGB pixels** are replaced with payload bits.
- The **top bits (non-LSB)** of the image are hashed into an **encryption key**; the payload is encrypted against this key and then the resulting bits are permuted pseudo-randomly across pixel positions.
- The cleverness is that the key derives from the **upper bits** (bits untouched by the LSB replacement), so decoding can reconstruct the same key from the *encoded* image that was used to encrypt.
- The 3 least significant bits of each byte are excluded from the key hash, so LSB modifications don't disturb the key.
- Result: the PNG looks identical to a pristine screenshot, but dropping it back into Spore's editor instantly reconstructs the creature. Users can **drag-and-drop a downloaded PNG onto the Spore application window** and the creation materializes in their Sporepedia.

This is the core of the **Pollinated Content** system. Because every creation is just a tiny DNA payload the game already knows how to render, **the server never ships meshes or textures — only the script** — and thus hundreds of millions of creations cost the network almost nothing to distribute.

### 2.6 Sporepedia and Asynchronous Multiplayer

Spore has no real-time multiplayer; instead, the single-player universe is **asynchronously populated** from the cloud. This is the Pollinated Content model:

- Each player's game procedurally generates its galaxy on first boot (**~42,010 stars** across a **five-armed unbarred spiral galaxy** centered on a supermassive black hole, with red-dwarf, yellow-star, and blue-giant stars)
- As you play, the game **fetches creations from the Spore servers** and seeds them into your galaxy. The NPCs you fight, ally with, and meet in Space Stage are **other players' creatures, cities, and ships**
- The experiences those creatures accumulate in your galaxy (wins, losses, alliances, events) are **written back to the server** as metadata
- A **filter toggle** lets players choose: no user content (Maxis only), Maxis-approved only, only content from friends ("Buddies"), or any user content. Content flagged by the community is moderated
- Everything is cached locally in a single **`.pollination` file**
- **Sporecasts** are **RSS-feed-style curated collections** of creations; a Sporecast can be themed ("Dragons," "Steampunk," "Kawaii Cute") and subscribed to
- **Buddies** are other players you follow
- **My Spore Creations** is the local directory (default: `%userprofile%\Documents\My Spore Creations`) organized into subfolders **Creatures/, Buildings/, Vehicles/, UFOs/**

**Achievements/challenges** — the base game ships **100 achievements** ("badges"): stage-completion, difficulty, style-of-play (Pacifist — no kills in a stage; Speedfreak — sub-8-minute cell stage), and creation-popularity badges that fire when one of your creations is downloaded by enough other players. Galactic Adventures adds **50 more**.

### 2.7 Server Shutdown / Preservation

Spore's online presence degraded steadily after EA deprecated the spore.com frontend:

- **20 March 2017** — a server-side update broke the original disc-version launcher; Origin/Steam reinstalls were required to keep login working
- **2023** — sporadic maintenance outages; EA posted notices on Answer HQ acknowledging the servers were degraded

Fan preservation is led by the **Spore Community** (spore-community.github.io / sporecommunity.com) on GitHub. They:

- Fully reverse-engineered the PNG payload format (name, author, description, tags, all DNA data)
- Crawled and archived the Sporepedia, preserving **~191 million creations from over 5 million creators** into both a new database and the Internet Archive
- Are building a drop-in custom server (lead by "Rosalie") and the Spore ModAPI Launcher Kit for offline/community play

---

## Sources

- [DNA Points | SporeWiki](https://spore.fandom.com/wiki/DNA_Points)
- [Creature Creator | SporeWiki](https://spore.fandom.com/wiki/Creature_Creator)
- [Complexity Meter | SporeWiki](https://spore.fandom.com/wiki/Complexity_Meter)
- [Outfitters | SporeWiki](https://spore.fandom.com/wiki/Outfitters)
- [Captain Outfitter | SporeWiki](https://spore.fandom.com/wiki/Captain_Outfitter)
- [Vehicle Creator | SporeWiki](https://spore.fandom.com/wiki/Vehicle_Creator)
- [Ship Tools | SporeWiki](https://spore.fandom.com/wiki/Ship_Tools)
- [Flora Editor | SporeWiki](https://spore.fandom.com/wiki/Flora_Editor)
- [Asymmetrical creatures | SporeWiki](https://spore.fandom.com/wiki/Asymmetrical_creatures)
- [Sporecast | SporeWiki](https://spore.fandom.com/wiki/Sporecast)
- [Pollinated content | SporeWiki](https://spore.fandom.com/wiki/Pollinated_content)
- [Chris Hecker - Wikipedia](https://en.wikipedia.org/wiki/Chris_Hecker)
- [My Liner Notes for Spore - Chris Hecker](https://chrishecker.com/My_Liner_Notes_for_Spore)
- [Real-time Motion Retargeting (SIGGRAPH 2008 PDF)](http://www.chrishecker.com/images/c/cb/Sporeanim-siggraph08.pdf)
- [How To Animate a Character You've Never Seen Before](https://www.chrishecker.com/How_To_Animate_a_Character_You've_Never_Seen_Before)
- [GDC 2008: Kent Jolly "Procedural Music in SPORE" — Internet Archive](https://archive.org/details/GDC2008Jolly)
- [Spore Creature Creator and steganography — Ned Batchelder](https://nedbatchelder.com/blog/200806/spore_creature_creator_and_steganography.html)
- [Rouli.net: Spore's .png format (illustrated)](http://www.rouli.net/2008/08/spores-png-format-illustrated.html)
- [Spore Community Hub](https://spore-community.github.io/)
- [Spore ModAPI Launcher Kit](https://launcherkit.sporecommunity.com/support/game-save-data)
- [How The Spore Creature Creator Works — Rempton Games](https://remptongames.com/2022/08/07/how-the-spore-creature-creator-works/)
