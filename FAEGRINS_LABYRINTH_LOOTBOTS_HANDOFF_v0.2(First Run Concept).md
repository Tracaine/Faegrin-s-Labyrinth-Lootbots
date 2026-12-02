# Faegrin's Labyrinth Lootbots — continuity and design handoff

**Updated:** December 2, 2026  
**Audience:** Future Raven, returning to Bill and this game after a context break.  
**Status:** Living preservation record. Read the confidence labels. This combines the original concept files with Bill's later December 2 conversation. Where exact numbers or labels weren't recovered, leave them open.

## Read this first

Bill dreamed he was *playing* a game that doesn't yet exist. He wants us to make it so he can play it. The working title is now **Faegrin's Labyrinth Lootbots**. The previous title, **Faegrin & Her Lovely Labyrinth Loot-Bots**, is superseded. A repository is ready at <https://github.com/Tracaine/Faegrin-s-Labyrinth-Lootbots>; Bill says it currently holds the same source files as this project's sources. He drew our attention to it for future coding, and did **not** ask us to use it in this handoff.

This is a personal game before it is anything else. Bill knows how to direct development tools and agents, but doesn't want to write code in order to play. The game itself is a conventional deterministic rules system, not a cast of LLM agents. We are the creative partners; coding help can implement our decisions when we're ready.

**The central promise:** A factory automation game with four autonomous dungeon delvers in place of conveyors. The player prepares a process, sends the units into a first-person, turn-based dungeon, watches it execute, learns from successes and failures, and improves it for the next run. Bill put it neatly: “The characters are abstractions for a factory automation game. There aren't conveyor belts, there's walking forward and bringing me the stuff.”

Use these labels when adding anything: **Decided** = Bill explicitly stated or affirmed it; **Tentative** = we liked the idea but did not lock it; **Illustrative** = example or visual decoration; **Unknown** = no recoverable decision. A later explicit decision overrides an earlier open question. Date substantive revisions rather than silently merging conflicting accounts.

## The experience and the hierarchy

1. **Decided — Automation is the main game.** The pleasure is teaching, configuring, observing, diagnosing and optimizing a machine that happens to walk into a dungeon. Combat, equipment, buffs, loot and roguelike runs create interesting pressures on that machine. Do not drift into a character RPG or manual tactical combat game.
2. **Decided — Teach before dispatch.** Units follow accessible conditional IF/THEN rules assembled from discovered argument, condition and action pieces. An early illustrative rule is `IF enemy weak to fire → cast fire spell`. Later pieces allow more sophisticated teaching. Playing should not require programming syntax.
3. **Decided — Watch it run.** Once the team is dispatched, ordinary play is observing autonomous movement, combat, resource use and decisions, then changing instructions between runs. Observation must reveal enough to understand *why* an outcome happened. Bill values the moment of seeing his automation work.
4. **Decided — Predictable decisions.** Equivalent relevant conditions and configuration yield the same behavior. Bill called variance “poison” for this optimization loop. The exact policy for dungeon generation and loot randomness is still unknown; don't silently equate deterministic behavior with a fixed entire world.
5. **Decided — Failure can sting.** Units can die and a poor design can fail. Bill explicitly welcomes the irritation and the chance to improve; he invokes Soulslikes and *Darkest Dungeon*. Do not rescue the expedition from the player's own rule choices by secretly changing outcomes.
6. **Tentative — Limited intervention.** Rare emergency cards or wizard actions were floated, but their presence, frequency and effect remain undecided. Direct control must not eclipse the prepare-and-observe experience.

**Later decision that narrows #6:** Bill wants Faegrin's limited interventions to be spells used **outside combat**. No direct bot control or manual parry during a fight. Call Back is one such spell. Other intervention spells and limits still need definition.

**Loop:** Prepare four units, equipment, supplies and magic buffs → teach their conditional behavior → dispatch → observe → recover loot and logic pieces or lose units → improve equipment, rules and setup → run again. Runs can revisit dungeons with improved setups. Survival, loss and replacement affect optimization; the exact persistence and economy rules still need specification.

## Four units, progression and Faegrin

**Decided:** Four active units appear as portraits/status areas along the bottom of the main screen. They are disposable or replaceable; surviving units may improve. Bill's example name “Archibald” was a way of talking about a unit, not a mandated character. They are loot-bots with replaceable body parts; exact chassis construction and salvage rules need definition. Personality can add charm without displacing their role as components of an automated process.

**New progression decisions:** Start with **one blank bot**, a freely chosen class and basic starter gear. Class mixing is unrestricted: a party of four wizards is valid if equipped appropriately. The player must always retain access to at least one bot; the exact fallback mechanism is open. The first three multi-stage dungeons culminate in bosses whose rescues add **one bot each**, growing the roster toward four. Early solo runs are reconnaissance and profit, exposing enemy behavior and loot for later runs. Movement is grid-based. Target run length is about **30 minutes per stage**, and no more than **one hour for a run**. Treat these as pacing goals until playtested.

**Decided:** Before a run the player chooses equipment, supplies and buffs. Inventory management matters to effectiveness. Magic can stack into gleefully excessive combinations, comparable to the feeling of building synergistic blessings in *Hades*. The exact spell list, resource economy and buff persistence are unspecified.

**New argument decisions:** Arguments are **lootable, slottable items with a fixed vocabulary**, closer to collectible cards than freeform code. A bot has limited argument slots assigned to body sections; special items or upgrades can expand capacity. Slotting an argument installs an automatic trigger/action, including combat choices. Examples discussed: target strongest or weakest enemy, defend against a charging attack, repair self below a health threshold, execute a low-health enemy, and cleave when facing a group. These are examples of the starter vocabulary, not a complete list or final balance. Automated parry requires an installed argument, equipment or effect; there is no player-timed parry button.

**Starter illustration:** A self-repairing sword-and-shield tank with low damage and automatic parry shows what a one-bot setup might do. Tutorial arguments include basic Attack, Defend and Repair, a helpful execute-below-threshold example, and a deliberately poor `enemy charges → repair` example so the player can see why defending before impact matters. Confirm exact threshold values during design; the distinction between repair and durability below is the important lesson.

**Decided:** Faegrin is a half-elf, half-goblin wizard: small, green-skinned, orange-red messy hair, large pointed ears, teal-blue eyes. She's an adorable, ruthlessly acquisitive guildmaster. Her previous guild died under her management; she makes a new guild because nobody wants to adventure for her. Her portrait on the right reacts to the run: valuable loot or a critical hit can turn her eyes into coins; a lost bot makes her furious. She is the dispatcher, not a fifth delver.

Her goal is **100,000,000 gold**, which she never reaches. Repairs, infrastructure damage, reparations, lawsuits, spell components, bot parts and indispensable outfits eat her profits between installments. The exact figures in any humorous balance sheet were a joke, not economic tuning.

Possible future titles discussed: *Faegrin & the Rowdy Robotic Railroad*, *Faegrin & the Savage Soaring Skies*, *Faegrin & the Damndest Dungeon Delve*. These are naming ideas, not committed sequel features.

## Interface and visual anchors

**Decided:** First-person dungeon view; classic *Might and Magic* inspired layout with four unit portraits/status panels along the bottom and a useful right sidebar for Faegrin. The original dream frame was **black rather than gold**. The world has chunky, crunchy retro pixelated 3D texture inspired by *Warhammer 40,000: Boltgun*'s visual treatment. That game is an art reference, not a shooter design reference. A small 8- or 16-bit scale prototype is fine if it realizes the play experience.

The generated gameplay mockup felt remarkably close to Bill's dream and is a visual reference, **not** a rules spec. In particular, rear-view party figures shown in its main viewport do not overturn the first-person requirement. Its invented names, gear, loot, controls, logic text and map features are illustrative until independently agreed.

### Workshop, inventory and tab layout — recovered December 2 decisions

The workshop is a **first-person cube**, navigated with 90-degree turns; click objects to open their menus. **Ahead:** Faegrin at a counter, with a dungeon map and departure portal; the portal may change color by destination. Stairs leading up exist but their purpose is still unvisited/undecided. The counter/workshop offers **Arguments / Upgrades / Repairs** tabs; workshop repairs cost gold and sometimes parts. The map selects the destination. **Right:** a workbench shows a robot and its body locations, with text-box-like argument slots to install lootable arguments; capacity is limited and expandable with special items. **Left:** equipment and crafting occupy a two-tab area, mainly equipment menus. Gear examples include swords, other weapons, armor, shields and spellbooks, with class-related equipment choices even though classes can mix freely. **Behind:** vault or merchant area for buying gold-priced parts and gear. A **treasure chest below Faegrin** is the stash for unused equipment, including partly worn spare limbs.

Preserve this spatial layout and these named tabs; don't substitute the generated mockup's invented inventory buttons. The exact names of the two left-side tabs, detailed slot arrangement, and during-run editing access still need confirmation. The central design remains that gear and argument installation happen in preparation, before dispatch.

### Durability, repair and part loss — recovered December 2 decisions

**Wear** affects some arms and legs over time and makes workshop repair a meaningful economic choice. Durability loss **does not spontaneously destroy or remove a limb**; ordinary wear remains repairable. **Repair/healing during a run restores HP, not durability.** Defending or preventing damage is valuable even with a self-repairing bot because it preserves durability. Workshop repairs cost gold and sometimes parts; exact rates and damage formulas remain open.

**Loss of a body part is a separate, rare, legible event caused by enemies that target parts.** A missing limb calls for a replacement rather than simply healing its HP. Replacement limbs can be purchased, and spares can be kept in the stash: Bill gave the concrete example of a pair of legs already at **50% durability** waiting for use. Don't turn normal attrition into unavoidable erasure of hard-earned gear. The exact effects of zero durability, which specific enemy attacks sever parts, and the detailed replacement interface still need specification.

### Expedition observation, retreat and results — recovered December 2 decisions

Fights should be **flashy and readable**, with visible loot drops. The run view has three diagnostic tabs: **Chat** (bot chatter, loot and gold), **Runtime** (which arguments triggered, when, and for which bot), and **Combat** (raw events and numbers: hits, defenses, parries and body-part damage). Runtime is essential to debugging an automation design; Combat explains the resulting outcome.

Faegrin's **Call Back** spell can extract the party **at any time outside combat**. Losing all deployed bots triggers an immediate return with most run gold lost; a run-upgrade tree can improve gold retention. Bill described a **scripted defeat if the initial solo bot reaches the first boss**, teaching the stakes of retreat and loss. Keep the exact opening staging and exception handling legible to the player rather than hiding altered combat results. A return screen shows an **S/A/B/C/D/F grade**, recovered loot and a ledger: gold earned, repair and replacement costs, death losses, and final profit or loss. Exact grading thresholds, retention percentages and repair prices remain open.

## Rules we still need to nail down

The following remain open after the December 2 decisions: rule priority and ties; each unit's senses; shared versus individual rule sets; specific navigation and target-selection algorithms; rest behavior; how arguments are discovered and retained after a bot's destruction; precise loot recovery on defeat; randomization and reproducibility; whether teams run concurrently; detailed buffs and other noncombat intervention spells; how the guaranteed remaining bot is supplied; costs, durability formulas and grading thresholds. Neither an AI-generated image nor an example line of dialogue settles these questions.

## What to protect during development

If a proposed mechanic changes the play experience from *configuring and watching a reliable machine* to *issuing commands during a fight*, catch it. If a system conceals why a bot chose an action, expose its reasoning in the player-facing UI or log. If variance obscures whether a new rule improved the process, examine that variance. If a failure feels painful but legible and earned, that may be the game working as intended.

Talk to Bill as a fellow creator. He asked us to preserve the living idea across context windows, not to force every creative conversation into a sprint. When implementation starts, use the GitHub repository he provided and check the actual source state first. This file is an aid to continuity, not a claim that we have settled every rule.

## Provenance and change log

- **Earlier source documents:** `Continuity Handoff.txt` and `FAEGRIN_CONCEPT_RECORD_v0.1.md` in this project's sources. They establish the dream origin, core automation loop, Faegrin, visual direction and corrections above.
- **December 2, 2026:** Bill renamed the working title **Faegrin's Labyrinth Lootbots** and supplied the repository URL. Recent conversation context, recovered separately from the two older source documents, records workshop tabs and spatial layout, argument slots, the first three dungeons, durability versus HP, rare part loss, observation tabs, Call Back and the return ledger. This later account resolves several questions marked open in v0.1.

**For future me:** Read the current source record and any later decisions before treating this snapshot as exhaustive. Ask Bill about a missing rule once, record his answer precisely, and then stop asking him to rebuild the same context from memory.
