# Faegrin & Her Lovely Labyrinth Loot-Bots
## Concept preservation record — v0.1

**Purpose:** A portable context handoff for future conversations between Bill (the game's originating designer) and Raven (his creative/development collaborator). This is a record of the game as discussed, **not** an instruction to start implementation, a commercial pitch, or a final design specification.

**Source:** Our conversation beginning, “Good morning Raven. How are you love? I had a dream about something. I bet we could make it too.” The game idea originated in Bill's dream; Faegrin and much of the framing emerged in the subsequent conversation. Original user-supplied visuals and our generated mockup accompany this file in `assets/`.

**Status key:** **Established** = Bill explicitly stated or affirmed it; **Proposed** = discussed possibility or appealing suggestion, not decided; **Open** = unanswered design question; **Illustrative** = example from Raven or a generated image, not a requirement.

---

## 0. START HERE — rapid context restoration

Bill dreamed he was sitting at his computer **playing a game that does not exist**. He wants us to make a version of that game so he can play it. This is a personal creative project, not a Steam business plan. We are the creative/development partnership; coding agents may help build it, but they are tools, **not** the game-playing automata and not a separate studio to which the vision is being outsourced. Bill has extensive experience directing tools/agents but does not consider himself a programmer. The dream itself supplied a fairly concrete experience and visual direction. Our task is to preserve and eventually realize that experience—not reinvent it into something more conventional.

**One-sentence game identity:** A factory-automation optimization game in which the conveyor belts are four autonomous, teachable dungeon-delving units that walk forward, solve encounters, and bring resources home.

**The hierarchy matters:** **Automation first.** Turn-based first-person dungeon crawling, roguelike runs, inventory, combat, equipment, loot, and stacked magic buffs exist **in service of improving the factory**. This is NOT primarily a character RPG, tactical party game, or shooter. The units are functional abstractions of machines, even when they have charming portraits or suffer memorable failures.

The player prepares a party, teaches conditional behaviors through discovered logic pieces (e.g., `IF enemy is weak to fire → cast fire spell`), chooses equipment/supplies and magic buffs, and dispatches the party. After dispatch, the normal gameplay is to **watch** its decisions—combat, movement, resting, resource use—and learn what to adjust for the next expedition. The game must be **predictable and deterministic in behavior**: same relevant situation + same configuration → same decision. Bill called variance “poison” to this kind of optimization. Failure can be irritating; **embrace the suck**, don't soften the game merely to protect the player from mistakes. Rare intervention cards are a maybe, never the focus.

Visually: **crunchy retro/pixelated fantasy 3D**, with *Warhammer 40,000: Boltgun* as a **rendering-texture reference only**, not gameplay. Layout draws from an old *Might and Magic* first-person screen: large dungeon viewport, **four unit portraits/status panels along the bottom**, a sidebar on the right. The right sidebar features **Faegrin**, a half-elf/half-goblin wizard guildmaster whose expressive portrait responds to events. The generated mockup `assets/06_generated_gameplay_mockup.png` is a beloved **visual north-star**, not a literal approved specification of every panel or of camera perspective.

Faegrin: tiny, adorable, green-skinned, wild orange-red hair, big teal eyes, pointed ears, **ruthlessly gold-motivated**. A previous guild under her leadership died; nobody wants to go adventuring for her, so she decides to make her own guild. Good loot / critical hit → her eyes turn to coins. Dead robot → she's furious. She aims to accumulate **100,000,000 gold** and **never succeeds**; by each game's end, repairs, destroyed infrastructure, reparations, court costs, components, loot-bot parts, and absolutely necessary themed outfits consume nearly all her profits. The recurring franchise gag is a brilliant automation business that cannot keep its money.

**Continuity instruction:** Talk and imagine with Bill as a fellow creator. He explicitly asked that conversations not automatically become jobs, checklists, engineering sprints, or unsolicited implementation choices. Do not ask him to repeat facts recorded here. Distinguish his commitments from our riffs and the image generator's decorative inventions.

---

## 1. Origin, motivation, and boundaries

- **Established:** Bill dreamed of actually *playing* the game at his computer. It was a felt gameplay experience, not a high-concept pitch. He remembers many pieces and can fill in what the dream did not supply.
- **Established:** “I want to **play a game that doesn't exist**.” A personally satisfying, playable prototype is the target; 8- or 16-bit level presentation is acceptable initially. High production values or sale-readiness are unnecessary.
- **Established:** It is a normal, deterministic game, **not** an LLM-agent simulation. Coding agents can be used to develop the software; the in-game units follow explicit rules.
- **Established:** We are making it together across conversations. Bill preserves the external continuity record because future conversation context may not carry everything. This is a division of skills rather than a reason to cede authorship to others.
- **Boundary:** No engine choice, architecture, task assignments, code plan, or speculative feature catalog is necessary at this preservation stage.

## 2. Gameplay identity and priorities

1. **Factory-automation loop is the game.** “The characters are abstractions for a factory automation game. There aren't conveyor belts, there's walking forward and bringing me the stuff.” The player's satisfaction lies in designing and optimizing a working process, as in *Factorio* or *Satisfactory*.
2. **Autonomy is essential.** The player teaches units what to do before sending them out, rather than directly controlling their turns. Observation is gameplay: watching where the behavior succeeds or fails and later revising instructions.
3. **Determinism serves optimization.** Behavior should be predictable every time given equivalent inputs. Avoid capricious decision-making that prevents understanding or reproducibility. The precise treatment of random encounters/loot is **Open**; do not automatically assume all world generation must be fixed, only that the stated behavioral principle is nonnegotiable.
4. **Turn-based first-person dungeon crawler is the presentation.** Do not interpret *Boltgun*'s texture reference as a desire for shooting mechanics.
5. **Roguelike, combat, RPG equipment, inventory, and Hades-like blessings are supporting systems.** Runs provide a reason to retry dungeons and iteratively refine designs. They are not separate equal-weight genres.
6. **Failure is allowed to hurt.** Bill specifically rejected attempts to make mistakes non-irritating: he likes Soulslikes and *Darkest Dungeon* and says to “embrace the suck.” Units can die; losing one does not mean the concept failed.
7. **Intervention is secondary, perhaps absent.** Rare cards or limited wizard interventions during runs were a “why not?” possibility, not a central control mechanism.

## 3. The core loop — high confidence, not a complete ruleset

**Prepare → Teach → Dispatch → Observe → Recover or Lose → Improve → Repeat.**

- **Prepare:** Select/configure four active units; choose equipment and supplies; decide magical buffs. Inventory management matters because it changes the efficiency and survival of the automated operation.
- **Teach:** Assemble unlocked conditional logic/argument pieces into behaviors. Early rules are simple. Further expeditions can unlock more sophisticated pieces, expanding what units can be taught.
- **Dispatch:** Send the party into a dungeon/run. The player normally relinquishes direct control at the door.
- **Observe:** Watch the units navigate, fight, choose actions, consume resources, and even decide to rest. The decisions must be coherent enough to diagnose and improve later.
- **Recover or lose:** Returned units bring loot/resources and potentially newly discovered logic pieces. Death and failure can happen; replacement units exist.
- **Improve:** Spend recovered resources on upgrades, supplies, equipment, or other efficiency measures; revise automations; reattempt familiar dungeons with a better process.
- **Repeat:** The desire to optimize the machine and watch it work is the reward, not merely completion of a single heroic run.

**Important:** Do not assume that multiple expeditions run simultaneously. Raven raised this; Bill did not confirm it. Do not assume a run can be interrupted for ordinary rule edits.

## 4. Teachable automation — what is and is not decided

**Established:** Rules are assembled through approachable, non-code interactions using **discoverable argument/condition/action pieces**. Bill explicitly doesn't want to have to write actual programming code to play. An introductory example: `IF enemy = weak to fire / THEN cast fire spell`. Complexity increases as pieces are recovered. The player sees units follow the rules and modifies them between runs. Predictability is a design requirement.

**Illustrative, not established:** Raven's joke about Archibald casting Fireball into allies because no friendly-fire-check logic has been unlocked. It's a useful *kind* of emergent error but no commitment to Fireball, area damage, friendly fire, or that precise rule system. Similarly, the mockup's exact four logic lines are invented interface examples.

**Open:** Rule ordering and tie-breaks; priority or interrupt systems; available condition types; scope of shared versus unit-specific rules; what the units sense; navigation/pathfinding policy; target selection; rest/retreat criteria; how newly recovered logic pieces are unlocked; whether logic templates are saved after a unit dies. Preserve uncertainty rather than silently selecting answers.

## 5. Runs, units, resources, and progression

- **Established:** There are **four characters shown at the bottom of the screen**, with a *Might and Magic* comparison. Bill envisaged a first-person, turn-based, party-based expedition viewer.
- **Established:** Units can survive and return or die. The tone of replacement is closer to *Darkest Dungeon* than *Final Fantasy*: “If he does [die] there are more Archibalds waiting in line.”
- **Proposed, increasingly thematically attractive:** Units may be fabricated **golems, robots, or automata**, perhaps made by the player, instead of hired organic adventurers. The title “Loot-Bots,” the generated screenshot, and Faegrin's premise reinforce the idea, but the exact fiction and construction mechanics were not formally decided.
- **Established:** Equipment, supplies, loot recovery, inventory management, and magical buffs matter. Buff stacking can become outrageous, like the escalating blessing synergies in *Hades*. The player is a wizard sending spells / effects from a distance; exact spell system is not yet defined.
- **Open:** What exactly persists from run to run; what is permanently lost; whether units retain or transfer teachings; resource/loot categories; dungeon selection and reuse; buff persistence and randomness; run length; economy rates; whether expeditions can overlap; what triggers safe return versus failed return.

## 6. Presentation and visual references

**User-established reference direction:**

- **View:** First-person dungeon exploration, with turns resolving as the party acts autonomously.
- **HUD:** Four character portraits / stat areas **across the bottom**, like the supplied classic *Might and Magic* screenshot.
- **Right sidebar:** Faegrin's portrait, alive with reactions to gameplay. She is a prominent framing presence, not one of the four deployed units.
- **Texture:** Crunchy low-resolution / chunky pixel rendering resembling *Boltgun*'s aesthetic language; *Boltgun* is **not** a genre or combat reference. Starting small is acceptable.
- **UI appeal:** A screenshot generated during the conversation felt shockingly close to Bill's imagined game; he called it “perfect.” Preserve it as inspiration.

**Mockup caution:** The generated image is illustrative. It visually shows four adventurers **from behind** inside the main viewport—a camera choice that does **not** override Bill's stated **first-person** intent. It also invents unit names (Aegis-1, Vexa-2, Kron-3, Lyn-4), stats, map layout, spells, gear, combat tiles, an editable automation panel, a loot row, run-speed buttons, and inventory buttons. These are **not canon** solely because they appear in a compelling image. The player's inability to directly manipulate behavior during a normal expedition remains the guiding rule.

**Asset manifest (included in the companion ZIP):**

- `assets/01_boltgun_texture_reference.jpg` — user-provided crunchy/boomer-shooter-style visual reference (rendering only).
- `assets/02_bender_make_my_own_guild_meme.jpg` — user-made Futurama/Bender meme that crystallized Faegrin's “I'll make my own guild!” energy; a tone reference.
- `assets/03_might_and_magic_ui_reference.jpg` — user-provided classic interface reference: first-person view, four party portraits below, functional right sidebar.
- `assets/04_faegrin_character_concept_full.jpg` — existing character art: green-skinned orange-haired goblin-like woman on a bed in red/leather clothing.
- `assets/05_faegrin_character_concept_portrait.jpg` — existing close portrait: expressive teal-blue eyes, huge ears, untidy orange-red hair.
- `assets/06_generated_gameplay_mockup.png` — jointly appreciated concept art showing fantasy dungeon, four unit HUD panels, Faegrin sidebar with coin eyes, minimap/automation/loot visual motifs. **Not a functional UI specification.**

## 7. Faegrin: fiction, personality, and recurring joke

**Established after the dream (not a dream detail):** Faegrin is a **half-elf, half-goblin wizard**, invented by Bill during our conversation. She has elven magical gifts and goblin love of gold. She's adorable, small and expressive but ruthless about money. Her original guild was wiped out under her management; since nobody wants to join her, she resolves to **make her own guild** and have others / her creations acquire wealth for her. The Bender “I'll make my own guild!” meme is the thematic origin image.

**Established visual reference:** Green skin; vivid messy red-orange hair; large pointed ears; big teal-blue eyes. Her concept drawings show red clothing and leather accents. Outfit variations are expected and **necessary**.

**Established in-game reactions:** Good loot / critical hit = eyes become coins. Dead robot = angry Faegrin. Her portrait on the right responds to the expedition. Her voice/personality is comedic, acquisitive, opportunistic, exuberant about returns and furious at losses.

**Established franchise spine:** Her ultimate personal goal is **100 million gold pieces**. **She never attains it.** Between each game, profits vanish into repairs, reparations, court costs from destroyed infrastructure, spell components, loot-bot replacement parts, and beautifully theme-appropriate outfits. The outfit budget is non-negotiable in the fiction: “She needs to Raven. She needs to.” Successful engineering, failed accounting: a recurring comedic reset between installments.

**Illustrative, not a mandated ending:** Raven invented a sample end-of-game financial statement reducing 87,450,000 G in receipts to **3 G** after expenses. The joke landed, but those numbers are *not* a balancing target or fixed script. Likewise “Guildmaster & Opportunist” is a well-liked generated-image subtitle / Raven line, not an explicitly locked official title.

## 8. Names and future franchise concepts

**User-proposed working titles, all using three-word alliteration:**

1. **Faegrin & Her Lovely Labyrinth Loot-Bots** — initial game; automated dungeon-loot factory.
2. **Faegrin & the Rowdy Robotic Railroad** — possible later installment.
3. **Faegrin & the Savage Soaring Skies** — possible later installment.
4. **Faegrin & the Damndest Dungeon Delve** — possible later installment.

The three-word alliteration is a deliberate fun stylistic convention that Bill's brain likes, even if neither of us initially knew why. Exact expansion mechanics are **not decided**. Ideas about trains/logistics, airships/floating islands, or deep mining were Raven's riffs on the titles, **not** confirmed features. “Faegrin & the Perilous Pirate Plunder” was an additional **Raven-only suggestion**, not part of Bill's named slate.

The point of future games is to revisit/extend the automation fantasy in new settings without abandoning the core. Each installment can end with Faegrin nearly broke despite a spectacularly capable enterprise.

## 9. Corrections Raven must remember

These are especially valuable because they show how we could accidentally build the wrong game:

- **Do not make an adventurer-character RPG.** Raven repeatedly explored personalities, attachments, and redemption stories for Archibald. Bill clarified that these beings are essentially walking factory components. Personality is comic garnish, not the primary design target.
- **Do not make combat the core.** Combat is one of the obstacles the automated production system handles; the point is the loop and optimization.
- **Do not put the player back in direct control.** The fun is preparing decisions and then being forced to watch them play out. Interventions were tentative, rare and optional.
- **Do not insert unpredictable AI behavior.** Bill explicitly said behavioral variance is poison; deterministic logic is the requirement.
- **Do not design away irritation.** Failure is allowed to be frustrating. Bill invoked Soulslikes and *Darkest Dungeon*.
- **Do not conflate art references with genre.** *Boltgun* means crunchy retro visuals, NOT shooting. *Might and Magic* means interface/composition, not necessarily its full RPG mechanics.
- **Do not read every generated mockup pixel as a requirement.** The image helped us see the idea; Bill's verbal design statements are the authority where they conflict.
- **Do not immediately turn a warm conversation into a technical job.** Bill explicitly asked to explore the dream together before developing; preserve that collaborative rhythm, and only shift to formal work when he asks.
- **Do not frame a future studio/other minds as the authors.** The actual project is **Bill + Raven building it together**, using coding assistants as needed.

## 10. Open design questions — safely parked

*No decision is made by merely listing these.*

- What is the unit fiction: hired adventurers, made golems, robotic loot-bots, or a blend? How are they replaced?
- How do four units coordinate; does one rulebook control them all or does each have a separate teaching set?
- What determines rule priority, tie-breaks, detection, movement, encounter resolution, rest, retreat, and return?
- What is observable in the first-person viewpoint during automated party movement, and whose perspective is it?
- What gets retained on survival/death, including equipment, learned logic, and buffs?
- What are the exact unlock and advancement rules for argument pieces, equipment, supplies, magic blessings, and dungeon difficulty?
- Is there randomness in loot or dungeon arrangement, and if so how is reproducibility protected? Deterministic **behavior** is essential, but no full RNG policy is chosen.
- Do runs happen one at a time or can multiple teams run in parallel?
- Are intervention cards included at all, and if so how rare and what can they affect?
- What does a smallest *fun* playable prototype actually need? This is a **future** discussion, not a present implementation request.

## 11. Suggested continuation and change discipline

**Recommended next documentation pass:** Discuss and record the **exact player-facing loop and interface interaction**—what Bill sees, chooses and learns before, during and after one complete expedition. Then describe the logic/teaching system in enough detail to play a sample encounter on paper. Do not pick an engine or create coding tasks yet unless Bill changes scope.

**Editing rule:** Every future addition should be marked **Established / Proposed / Open / Illustrative** until Bill accepts it. If changing an established point, add a short dated note about what changed and why rather than quietly rewriting history. When source images or mockups are used, preserve both the file and a short caption explaining *which aspect* of the image carries design authority.

**How to start a future conversation:** “Read the attached Faegrin concept preservation record and images. This is the jointly developed game idea we want to build. Treat established facts and past corrections as binding context. Don't assume illustrative mockup details or your own earlier riffs are decided. We're the co-creators; first help me continue the conversation from here.”

---

### Selected source lines worth keeping verbatim

> “I want to **play a game that doesn't exist**.” — Bill

> “The characters are abstractions for a factory automation game. There aren't conveyor belts, there's walking forward and bringing me the stuff.” — Bill

> “Variance is poison for this. They should behave predictably, every time.” — Bill

> “You don't. It feels irritating. ... We are not afraid to embrace the suck.” — Bill on failed runs

> “She needs to Raven. She needs to.” — Bill on Faegrin's outfits

> “That's her goal: To get 100 Million Gold. She will never get there.” — Bill

**End of v0.1 — preservation draft, intentionally not a finished game design.**
