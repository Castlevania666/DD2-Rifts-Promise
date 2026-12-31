# Rift's Promise — Dragon's Dogma 2 Main Pawn Romance Quest Chain & Expansion Mod (REFramework)

<p align="center">
  <a href="https://castlevania666.github.io/DD2-Rifts-Promise/">
    <img src="media/cover.png" alt="Rift's Promise — Dragon's Dogma 2 Main Pawn Romance & Narrative Expansion" width="100%" />
  </a>
</p>

<p align="center">
  <em>A grounded, lore-faithful romance quest chain and narrative expansion for your Main Pawn in Dragon's Dogma 2.</em><br />
  <sub>Full English & Italian Localization • From-Scratch Standalone Pawn Chronicle (<code>F7</code>) • Procedural FK/IK Animations • Endgame & NG+ Continuity</sub>
</p>

**Rift's Promise (v1.1.0)** is a standalone **Dragon's Dogma 2 Main Pawn romance quest chain and narrative expansion mod** for **REFramework** with **zero external mod frameworks required**.

> **Official Showcase Website (EN / IT):** [**castlevania666.github.io/DD2-Rifts-Promise**](https://castlevania666.github.io/DD2-Rifts-Promise/) *(interactive bilingual presentation, lightbox gallery & quick install)*  
> **Official Trailer (YouTube):** [**Watch the Trailer in 1080p (`youtu.be/nbwaqTy2e-c`)**](https://youtu.be/nbwaqTy2e-c) *(EN audio with optional EN / IT subtitles)*  
> **Download:** Grab **`DD2_Rifts_Promise_v1.1.0_Fluffy.zip`** from [**Releases → Latest (`v1.1.0`)**](https://github.com/Castlevania666/DD2-Rifts-Promise/releases/latest) *(verify integrity with `MANIFEST_v1.1.0_SHA256.json`)*.  
> **New to modding DD2?** Do **not** click the green `<> Code → Download ZIP` button — jump to [**First-Time Setup & Official Download Links ↓**](#first-time-setup--official-download-links-en--it) *(includes REFramework & Fluffy Mod Manager)*.

---

## Screenshots

| Contextual Radial Wheel | Standalone Pawn Chronicle (`F7`) |
| :---: | :---: |
| <img src="media/radial_wheel.png" alt="Contextual Radial Wheel showing Affinity, Talk, Gifts and Quest Journal" width="100%" /> | <img src="media/pawn_chronicle.jpg" alt="Standalone Pawn Chronicle reader opened with F7" width="100%" /> |
| *Affinity, Talk, Gifts & Quest Journal (zero overrides when single option)* | *Medieval Tome reader (`F7`, free mouse cursor without `Insert`, step history) — EN & IT* |

| Spontaneous Warm Embrace | Procedural Romantic Kiss |
| :---: | :---: |
| <img src="media/warm_embrace.png" alt="Spontaneous Warm Embrace with Main Pawn" width="100%" /> | <img src="media/romantic_kiss.png" alt="Procedural Romantic Kiss with Main Pawn" width="100%" /> |
| *Affectionate camp, tavern & home interactions* | *Procedural kiss animation (Romance ending / Dark World)* |

---

## Overview

In *Dragon's Dogma 2*, your Main Pawn walks every mile at your side — bleeding for you, remembering the road, and slowly discovering a will of their own — yet the vanilla game offers almost no room for that bond to grow into something personal.

**Rift's Promise — Main Pawn Romance & Narrative Expansion** transforms your Main Pawn from a silent combat asset into a companion with memory, agency, and weight. Through a **new quest line** built to feel indistinguishable from the base game, it weaves together dynamic combat-driven affinity, a multi-chapter narrative questline tracked inside a 100% from-scratch Standalone Pawn Chronicle (`F7` and Radial Wheel), moral confrontations tied to your Main Quest choices, branching outcomes (including true Romance, lasting Friendship, Voluntary Separation, and Reconciliation), custom procedural FK/IK animations, and full continuity into the Dark World and the Unmoored World.

No intrusive menus. No out-of-character gimmicks. Every scene, choice, and silence respects the tone of Vermund and Battahl.

---

## Core Features

### 1. Dynamic Main Pawn Affinity System (Integrated & Toggleable)
*(Evolved from **Pawn Affinity (Johanne edition)** — now built directly into Rift's Promise.)*
- Your bond grows organically through real gameplay — not just gift spam: timely rescues, breaking enemy grabs, felling large monsters together, surviving multi-kill skirmishes, and enduring prolonged hardships.
- Includes gradual inactivity decay if the bond is neglected, plus an independent toggle in the REFramework menu so you can enable or disable the affinity module separately at any time.

### 2. A Multi-Act Narrative Questline & Standalone Pawn Chronicle (`v1.1.0`)
- **Chapter I — Nameless Village:** Follow fragments of a forgotten past to a quiet house where your Pawn begins to question what belongs to them beyond the Arisen's will.
- **Chapter II — Sacred Arbor:** Beneath the elven boughs, share a quiet turning point where unspoken feelings first take shape.
- **Chapter III — Harve:** Standing where the broken tower meets the sea, decide whether what you share is duty, devotion, or a promise worth risking a future for.
- **Chapter IV — Medusa & The Choice (Two Divergent Routes):** Face the cavern of stone in Battahl and deal with the consequences of every decision you made along the way — whether through the full romantic ordeal (**Route A**) or the alternate path where your Pawn chooses to depart on their own terms (**Route B**).
- **100% From-Scratch Standalone Pawn Chronicle Engine (`v1.1.0`):** Self-contained quest tracking with **zero external quest frameworks** and **zero write/mutation hooks on `app.QuestLogManager`**:
  - **`F7` Medieval Tome reader (free mouse cursor without `Insert`):** Rendered via REFramework's `draw` surface with a **gilded virtual mouse cursor** (`via.hid.Mouse`) and an **isolated contextual pause** (`"JohanneRomance.Chronicle"`, never touching dialogue, Radial Wheel, or game pause-menu owners). Click chapters to expand/collapse inline, inspect **full step-by-step history** (`completed_steps` + `done_text`), toggle **`Premise & step details`** for archived summaries and past step notes, scroll with mouse wheel/`PgUp`/`PgDn`/scrollbar, browse with **`↑ / ↓`** (**`← / →`**), and close with **Right-Click** or **`F7`**.
  - **Radial Wheel access:** As soon as the first quest starts, **`Quest Journal`** (`Diario Missioni`) appears on the contextual Radial Wheel whenever the wheel opens.
  - **Crisp centered HUD update banners:** Rendered via REFramework's `draw` surface cleanly below the *Power of Love* bar (`6.5s` display, safely queued while dialogues are open and shown immediately once the dialogue finishes).
  - **Native yellow map, minimap & compass markers:** Full native DD2 objective markers across all chapters (cleared on completion/interruption and restored cleanly on reload), with zero write/mutation hooks on `app.QuestLogManager`.
  - **Live guidance & save protection:** Live destination distance in metres, active timers, completed recollections, Cold-Boot SaveSync alignment, and New Game Plus (NG+) continuity.

### 3. Deep Personal Confidences & Main Quest Moral Confrontations
- **Five Emotional Tiers** of branching camp and private-dwelling confidences that remember what you said, adapt to both the Arisen's and the Pawn's gender, and carry real consequences if you choose cruelty or indifference.
- **41 Moral Reflections on the Main Quest:** Your Pawn reacts to key story milestones across Vermund and Battahl, questioning your motives and confronting you during quiet moments at camp or in town.
- **Meaningful Outcomes:** Complete Romance, Genuine Friendship (without forced romance), Voluntary Breakup with lasting emotional aftermath, and earned Reconciliation.

### 4. Intimate & Natural Interactions (Zero UI Clutter)
- **Contextual Radial Wheel:** Press Interact (`F`) near your Main Pawn in quiet spaces (camps, homes, inns/taverns) to access talks, gifts, deferred moral reflections, **`Quest Journal`**, and — for completed romances in the Dark World / Unmoored World — intimate moments, seamlessly blended into the game.
- **Spontaneous Pawn Initiative:** Once your bond matures, your Main Pawn can take the initiative during rests in taverns, homes, and camps with multiple situational variations across the Normal World, Norgan (Dark World), and the Unmoored World.
- **Custom Procedural FK/IK Animations:** Bespoke warm embraces and kisses featuring live bone alignment, lip-servo fitting across different heights and body proportions, automatic weapon sheathing, and post-dialogue transitions.
- **Bridal Carry & Free Hug:** Unlocks natural physical affection that reflects the state of your relationship.

### 5. Custom Keepsake Item & "Power of Love" Blessing
- **Mother's Promise:** A custom keepsake ring with bespoke native UI artwork and lore, entrusted to you following the climax of the questline.
- **Power of Love:** Tender moments, romantic declarations, and thoughtful gifts grant a lore-friendly temporary blessing that reduces Loss Gauge accumulation while you fight side by side.

### 6. Endgame Continuity & New Game Plus
- Dedicated narrative continuity in both **Norgan (Dark World)** and the **Unmoored World**, reflecting the exact tier and outcome you reached before the sky broke.
- Resilient save-synchronization engine designed to handle manual saves, inn rests, reloads, and clean transitions into **New Game Plus**.

---

## A Companion With a Will of Their Own

Perhaps the most important evolution of this project is that your Main Pawn now has a story that can exist independently of romance. Your Pawn carries memories, fears, hopes, unresolved questions, and personal reasons to continue their journey.

You may choose to stand beside them, grow closer, make promises, and eventually build a romantic relationship — or you may neglect their hopes, withdraw from a promise, or decide that friendship is all you can offer. The story will not simply end because you choose not to pursue romance: your Pawn can make decisions of their own, pursue answers independently, and confront the consequences.

The Arisen's personality is shaped by your choices as well. Love, friendship, compassion, anger, hesitation, skepticism, remorse, and emotional distance all influence the story you experience. **Friendship is never treated as an inferior ending, and love is never an automatic reward for completing a quest.** The characters remember what actually happened between them.

> *"The central theme of this expansion is the difference between being destined to serve someone and freely choosing to love them."*

In many commercial RPGs, companion relationships are optional systems that exist alongside the main adventure. Here, the relationship itself becomes an adventure.

---

## The Scale Behind `v1.1.0`

What originally began as an affinity overhaul grew into an extensive, interconnected RPG narrative expansion engineered with rigorous automated testing and save-state protection:

- **`89` modular standalone Lua production scripts** (`92` verified release files including the custom ring icon texture, `modinfo.ini`, and `README.md`), featuring the 100% from-scratch Standalone Pawn Chronicle Engine.
- **`41` moral conversation topics** (`2,208` verified EN/IT dialogue sequences) connected to the events and decisions of the Main Quest.
- **`240` contextual variations** around the Medusa confrontation examined for narrative and contextual consistency.
- **`105+` recurring relationship & affectionate dialogue entries** across camps, taverns, homes, and Endgame states.
- **`2,760` pagination-verified dialogue pages** across complete Italian and English localization, with dynamic Main Pawn names and full gender adaptation for both Arisen and Pawn.
- **Dual-runtime automated validation** (**Lua 5.3** & **Lua 5.4**) covering save/load synchronization, cold-boot chronicle recovery, Endgame continuity, and New Game Plus transitions (`10/10` exact quest-state parity with `v1.0.0` saves).

---

## Narrative Quality & Creative Direction

Before the `v1.0.0` release freeze, a dedicated AI-assisted editorial review evaluated the project across eleven narrative and integration areas *(internal qualitative development assessments, not external review scores)*:

| Area | Score | Summary |
|---|---:|---|
| **Main Pawn Identity & Characterization** | **9.5 / 10** | Distinct personal history, memories of the Rift, and autonomous initiative consistent with DD2 lore across both Romance and Friendship. |
| **Romantic Progression** | **9.5 / 10** | Multi-chapter questline, interludes, thresholds, personal confidences, and procedural intimate scenes woven cleanly into natural gameplay pacing. |
| **Emotional Depth** | **9.5 / 10** | The theme of freely chosen love beyond the Rift's bond fulfilled across keepsakes, trials, breakup branches, and post-cataclysm reflection. |
| **Antagonist Characterization (Medusa)** | **9.0 / 10** | Lucid, cruel, and deeply aware of Pawn nature, with distinct confrontational nuances across each narrative route. |
| **Player Freedom of Interpretation** | **9.0 / 10** | Caution, hesitation, skepticism, restraint, explicit refusal, breakup, and earned reconciliation always honor the player's actual intent. |
| **Primary Route Coherence (Route A)** | **9.0 / 10** | Rest triggers, ambush encounter, rescue sequence, and Harve resolution tightly aligned in both storytelling and gameplay flow. |
| **Alternate Route Autonomy (Route B)** | **9.0 / 10** | Self-contained path when your Pawn acts independently, coherent even without prior romance chapters, with a dedicated non-romantic epilogue. |
| **Moral Confrontations** | **9.0 / 10** | 41 Main Quest reflections (2,208 EN/IT sequences) preserving choice memory, post-completion variants, and Endgame availability. |
| **Daily & Repeatable Interactions** | **9.0 / 10** | Contextual radial wheel, spontaneous Pawn-initiated moments, hugs, kisses, gifts, and the *Power of Love* blessing balanced with natural cooldowns. |
| **English & Italian Localization** | **9.5 / 10** | Full bilingual parity across 2,760 verified pages, dynamic Pawn names, and all Arisen/Pawn gender combinations. |
| **Endgame & Save Persistence** | **9.5 / 10** | Multi-tier continuity across the Dark World and Unmoored World with cold-boot SaveSync alignment and New Game Plus support. |

> **Overall Internal Editorial Assessment:** **9.2 / 10**  
> *Internal qualitative development assessment — not an external review score.*

---

## Requirements
- **REFramework** (*Dragon's Dogma 2* build) — **the ONLY requirement:** [GitHub Releases](https://github.com/praydog/REFramework/releases) • [Nightly Builds *(after game patches)*](https://github.com/praydog/REFramework-nightly/releases)
- **Fluffy Mod Manager** *(recommended for clean install/uninstall)*: [Official Direct Download (`modmanager.zip`)](https://fluffyquack.com/tools/modmanager.zip) • [Nexus Mods Page](https://www.nexusmods.com/site/mods/818)

*Zero external mod frameworks, animation packs, or third-party script libraries required.*

---

## Installation

### Fluffy Mod Manager (Recommended)
1. Download **`DD2_Rifts_Promise_v1.1.0_Fluffy.zip`** from [**Releases → Latest (`v1.1.0`)**](https://github.com/Castlevania666/DD2-Rifts-Promise/releases/latest) and drop it into `FluffyModManager\Games\DragonsDogma2\Mods\` (or drag-and-drop it onto Fluffy Mod Manager).
2. Refresh your mod list and enable **Rift's Promise - Main Pawn Romance & Narrative Expansion**.
3. Launch the game. Press `Insert` → **Script Generated UI** → **Rift's Promise v1.1.0** to switch language (EN / IT) or adjust optional toggles.

### Manual Installation
Extract the `reframework/` and `natives/` folders from `DD2_Rifts_Promise_v1.1.0_Fluffy.zip` directly into your *Dragon's Dogma 2* root directory (next to `DD2.exe`).

---

## Save Safety & Compatibility
- Safe to install mid-playthrough (including existing `v1.0.0` saves); new profiles activate automatically once you are in safe gameplay.
- All mod state is stored in dedicated JSON files inside `reframework/data/` and never modifies vanilla save files directly.
- If you ever choose to disable the Romance module, use the built-in toggle in the REFramework menu first so the mod can perform a clean, reversible teardown of its custom item and chronicle state.
- To uninstall completely, disable the mod in Fluffy Mod Manager (or remove `reframework/autorun/Johanne_*`, `reframework/autorun/00_JohanneRomance_LoadCapture.lua`, `reframework/autorun/JohanneRomance/`, and `natives/stm/gui/ui01/common/item/johanneromance/`).

---

## FAQ

**Is this the same project as "Beyond the Rift", "Pawn Romance Mod — Quest Chain", "Pawn Affinity (Johanne edition)", or "Romance Affinity"?**  
Yes. **Rift's Promise** supersedes the earlier standalone affinity mod *Pawn Affinity (Johanne edition)* — whose full dynamic combat affinity module is built in here with its own independent toggle — as well as the earlier titles *Beyond the Rift — Main Pawn Romance Narrative Expansion* and *Pawn Romance Mod — Quest Chain* (and internally *Romance Affinity — Main Pawn*). From `v1.0.1` onward, it was rebuilt as a 100% standalone from-scratch release officially hosted and maintained here on GitHub.

**Can I install or update to `v1.1.0` mid-playthrough on an existing save?**  
Yes. It supports existing saves (including `v1.0.0` playthroughs with `10/10` exact quest-state parity) as well as full New Game Plus (NG+) continuity. For the most natural pacing, starting earlier in a playthrough is recommended.

**Can I enable only Affinity or only the Romance expansion?**  
Yes. Both modules have independent toggles inside the REFramework menu (`Insert` → **Script Generated UI** → **Rift's Promise v1.1.0**).

**Does it work with any Arisen or Main Pawn gender?**  
Yes. Dialogue dynamically adapts to your Main Pawn's name and gender.

**When does the Radial Wheel open, and when does "Quest Journal" appear?**  
The contextual Radial Wheel opens on `F` over your Main Pawn in safe camps, taverns, and homes whenever at least one extra contextual action is available alongside *Talk* (moral topic, gift, kiss, breakup, friendship path, **or any active quest — including timed quests**), so **`Quest Journal`** is always reachable on `F` while a chapter is in progress and never overrides native `F` talk when no contextual action or active quest applies. **`F7`** always opens the Standalone Pawn Chronicle directly from anywhere in gameplay.

**How do I browse chapters inside the `F7` Pawn Chronicle?**  
Press **`F7`** to open/close the **Medieval Tome** directly in gameplay — an isolated contextual pause (`"JohanneRomance.Chronicle"`) freezes the camera so you can use the **gilded mouse cursor without pressing `Insert`**. Click chapters to expand/collapse, toggle **`Premise & step details`**, scroll with the mouse wheel/`PgUp`/`PgDn`/scrollbar, or browse with **`↑ / ↓`** (**`← / →`**). **Right-Click** or **`F7`** closes and resumes immediately. Active timed promises display a discreet `[TIMED HHh MMm]` *(IT: `[A TEMPO HHh MMm]`)* badge and countdown with subtle urgency color (`>12h` gold, `<=12h` amber, `<=6h` coral red).

**I finished the story — why isn't "Kiss" showing on the Radial Wheel?**  
The radial-wheel *Kiss* option is exclusive to the **Romance** ending (not the Friendship ending). It unlocks in the Dark World / Unmoored World at high affinity (950+) with a 12–24h in-game cooldown. In the normal world, Pawn-initiated declarations occur spontaneously in safe camps, taverns, and homes while radial-wheel gifts remain available.

**Do I need any external quest, dialogue, or script framework?**  
No. **REFramework is the ONLY requirement.** This mod ships with its own 100% from-scratch Standalone Pawn Chronicle Engine (`v1.1.0`).

**Is it safe for my save / safe to uninstall?**  
Yes. Vanilla save files are never edited directly. All mod data lives under `reframework/data/` and is aligned cleanly via Cold-Boot SaveSync.

**How do I switch language between English and Italian?**  
Press `Insert` → **Script Generated UI** → **Rift's Promise v1.1.0** → select **English** or **Italiano**.

---

## Troubleshooting & Bug Reporting (Mandatory Diagnostic Export)

### Quick Checks First
- Make sure **REFramework** is up to date and loaded cleanly.
- After installing or updating, always perform a **full Cold Boot** (close `DD2.exe` completely and relaunch — do not rely on REFramework *Reset Scripts* mid-session).
- Confirm that **Affinity** and/or **Romance** are enabled under **Rift's Promise v1.1.0**.
- If a chronicle entry or buff looks temporarily locked right after reloading a save, wait a few seconds in safe gameplay (outside menus, combat, or cutscenes) so cold-boot SaveSync alignment can finish.

### How to Export Diagnostics (REQUIRED for Every Bug Report)
1. **Do NOT close the game and do NOT reload a save** after encountering the issue — export immediately while the live state is still in memory.
2. Press `Insert` to open the **REFramework** overlay → **Script Generated UI** → **Rift's Promise v1.1.0**.
3. Expand **`Diagnostics and advanced settings [may contain spoilers]`** *(IT: `Diagnostica e impostazioni avanzate [può contenere spoiler]`)*.
4. Click **`Export diagnostics (read-only game inspection)`** *(IT: `Esporta diagnostica (sola lettura del gioco)`)*.
5. If the status says *"Export requested"*, close the REFramework overlay (`Insert`) for 1–2 seconds so the game processes a frame and writes the file, then reopen it to confirm the *"saved"* message.
6. Find `<Dragon's Dogma 2>\reframework\data\JohanneRomance_diagnostics.json` (zip it to reduce file size) and attach it to your bug report along with a brief description of what happened (and optionally `<Dragon's Dogma 2>\re2_framework_log.txt`).

> **Strict Bug Report Policy:** Due to the complexity of the mod, bug reports submitted **without** a freshly exported `JohanneRomance_diagnostics.json` (captured right after the issue occurred) **cannot be verified, reproduced, or fixed**, and cannot be investigated. RE Engine hooks, save-sync epochs, dialogue gates, and chronicle states cannot be diagnosed from a text description alone.

---

## Note (Italiano)

<p align="center">
  <a href="https://castlevania666.github.io/DD2-Rifts-Promise/">
    <img src="media/cover_it.jpg" alt="Promessa della Faglia — Una trama romantica tra Pedina e Arisen (Dragon's Dogma 2)" width="100%" />
  </a>
</p>

> **Sito Vetrina Ufficiale (IT / EN):** [**castlevania666.github.io/DD2-Rifts-Promise**](https://castlevania666.github.io/DD2-Rifts-Promise/) *(pagina dedicata in italiano e inglese con galleria e installazione rapida)*  
> **Trailer Ufficiale (YouTube):** [**Guarda il Trailer in 1080p (`youtu.be/nbwaqTy2e-c`)**](https://youtu.be/nbwaqTy2e-c) *(audio inglese con sottotitoli opzionali IT / EN)*

**Rift's Promise — Main Pawn Romance & Narrative Expansion (v1.1.0)** include localizzazione **completa in Italiano e Inglese** selezionabile direttamente dal menu REFramework (`Insert` → **Rift's Promise v1.1.0**). Richiede **esclusivamente REFramework** (zero dipendenze esterne) ed è compatibile con **Fluffy Mod Manager** e installazione manuale.

- **Funzionalità principali:** Affinità dinamica (combattimento, prese, mostri grandi, decadimento graduale, toggle separato), questline in **4 Capitoli** (*Villaggio senza nome*, *Selva Sacra*, *Harve*, *Medusa* con **Percorso A** e **Percorso B**), **5 livelli emotivi** e **41 riflessioni morali** (`2.208` combinazioni IT/EN, `2.760` pagine verificate), ruota contestuale + iniziativa spontanea della Pedina (Normale, Norgan, Unmoored World), animazioni procedurali **FK/IK** con lip-servo, *Bridal Carry* & *Free Hug*, anello *Mother's Promise* e buff *Potere dell'Amore* (riduzione *Loss Gauge*), continuità Endgame e **New Game Plus**.
- **Cronaca della Pedina standalone (`v1.1.0`):** **`89` script Lua modulari** (`92` file verificati), **zero hook di scrittura su `app.QuestLogManager`**, marcatori gialli nativi su mappa, minimappa e bussola per tutti i capitoli, banner HUD centrati via `draw` (`6.5s`, in coda durante i dialoghi), **Tomo medievale `F7`** con **cursore mouse dorato** (senza premere `Insert`), **pausa contestuale isolata** (`"JohanneRomance.Chronicle"`), capitoli espandibili con **cronologia step-by-step** (`done_text` e dettagli archiviati), rotella/`PgSu-PgGiu`/frecce e chiusura con **Tasto Destro** o `F7`, voce **`Diario Missioni`** sulla ruota radiale (che resta sempre accessibile su `F` finché c'è almeno una missione attiva, incluse quelle a tempo) e badge discreto **`[A TEMPO HHh MMm]`** con countdown cromatico sulle promesse a tempo.
- **Valutazione editoriale interna (assistita da IA):** **`9,2 / 10`** complessivo (**`9,5 / 10`** su identità della Pedina, progressione romantica, profondità emotiva, localizzazione EN/IT e continuità Endgame/persistenza; **`9,0 / 10`** su Medusa, libertà interpretativa dell'Arisen, percorso A, percorso B, confronti morali e interazioni giornaliere/ripetibili). *Valutazione qualitativa interna di sviluppo, non una recensione esterna.*
- **FAQ — È lo stesso progetto di *"Beyond the Rift"*, *"Pawn Romance Mod — Quest Chain"*, *"Pawn Affinity (Johanne edition)"* o *"Romance Affinity"*?** Sì: **Rift's Promise** (*Promessa della Faglia*) sostituisce la precedente mod standalone *Pawn Affinity (Johanne edition)* — il cui intero modulo di affinità dinamica da combattimento è integrato qui con toggle indipendente — oltre ai titoli precedenti *Beyond the Rift — Main Pawn Romance Narrative Expansion* e *Pawn Romance Mod — Quest Chain* (e internamente *Romance Affinity — Main Pawn*). Dalla `v1.0.1` in poi è stata ricostruita al 100% come release standalone indipendente ospitata e aggiornata ufficialmente qui su GitHub.

**Segnalazione bug (obbligatorio):** se riscontri un problema, **non chiudere il gioco e non ricaricare**: apri `Insert` → **Script Generated UI** → **Rift's Promise v1.1.0** → **`Diagnostica e impostazioni avanzate [può contenere spoiler]`** → **`Esporta diagnostica (sola lettura del gioco)`** e allega `reframework/data/JohanneRomance_diagnostics.json` (preferibilmente compresso in `.zip`). Le segnalazioni prive di diagnostica esportata non possono essere verificate né risolte.

---

## Legal Notice, Authorship & Permissions

**Rift's Promise — Main Pawn Romance & Narrative Expansion** is an independently developed, standalone project for *Dragon's Dogma 2*.

**Copyright © 2026 Castlevania666 — All Rights Reserved.**

- **Human authorship & AI transparency:** While AI tools were used strictly as a technical development aid — without which this work would not have been possible — to turn the author's ideas into a concrete, playable mod, the creative vision, storyline, character arc, branching choices, dialogues, event design, pacing, and gameplay rules are entirely the author's own creation, not the product of AI.
- **Permissions & All Rights Reserved:** Reusing, copying, extracting, adapting, translating, mirroring, re-uploading, or redistributing the story, dialogues, scripts, event triggers, gameplay mechanics, narrative sequences, or custom assets elsewhere is strictly prohibited without the author's explicit prior written permission. The scripts are protected not only because they contain the author's original texts, but also because they embody the bespoke events, interaction rules, progression structure, and narrative choreography of this mod. See [`LICENSE`](LICENSE) for full terms.
- **Original narrative & localization:** All quest chapters, branching romance and friendship routes, moral reflections, camp/tavern/endgame dialogues, and full English & Italian texts are original works written specifically for this mod.
- **From-scratch Standalone Pawn Chronicle & SaveSync engine:** The built-in Standalone Pawn Chronicle engine (`v1.1.0`), `draw`-based HUD banner integration, cold-boot SaveSync verification, and New Game Plus cycle handling are independently engineered from scratch — zero external quest frameworks, zero `app.QuestLogManager` write/mutation hooks, and zero copied third-party script libraries.
- **Original gameplay & procedural systems:** The real-time combat/rescue affinity module, contextual radial wheel, procedural FK/IK embrace and kiss routines, *Bridal Carry* / *Free Hug*, *Power of Love* blessing, and custom ring icon texture are original implementations containing zero third-party code, animation packs, or copied assets.
- **Native engine interfaces:** The mod interacts solely with **REFramework** and standard *Dragon's Dogma 2* / RE Engine runtime classes, methods, and fields verified through independent in-game inspection and public engine metadata. Native engine interfaces, class names, and game identifiers belong to the game's runtime and do not establish ownership by any third-party mod author.
- **Community conduct:** Constructive feedback and good-faith technical inquiries (accompanied by exported diagnostics) are always welcome via GitHub Issues. Harassment, knowingly false accusations, or abusive messages will be blocked and reported.

---

## First-Time Setup & Official Download Links (EN / IT)

New to modding *Dragon's Dogma 2* on PC or visiting this GitHub page for the first time? Follow this checklist — it takes **under 3 minutes**.

### Official Downloads

| Component | Status | Official Download Link(s) | What to Do With It |
| :--- | :--- | :--- | :--- |
| **REFramework** (*Dragon's Dogma 2*) | **Required** | [GitHub Official Releases](https://github.com/praydog/REFramework/releases) • [Nightly Builds *(after game patches)*](https://github.com/praydog/REFramework-nightly/releases) | Extract **ONLY `dinput8.dll`** into your *Dragon's Dogma 2* folder (next to `DD2.exe`). |
| **Fluffy Mod Manager** | Recommended *(optional)* | [Official Direct Download (`modmanager.zip`)](https://fluffyquack.com/tools/modmanager.zip) • [Nexus Mods Page](https://www.nexusmods.com/site/mods/818) | Extract outside `Program Files`, launch `modmanager.exe`, and select *Dragon's Dogma 2*. |
| **Rift's Promise (`v1.1.0`)** | **This Mod** | [Download `DD2_Rifts_Promise_v1.1.0_Fluffy.zip` *(Latest Release)*](https://github.com/Castlevania666/DD2-Rifts-Promise/releases/latest) | Drop the `.zip` into Fluffy Mod Manager (or extract `reframework/` + `natives/` next to `DD2.exe`). |

### English — Quick Start (4 Steps)
1. **Download the mod package from Releases (NOT the green `Code` button):**  
   Never click GitHub's green `<> Code → Download ZIP` button. Always download **`DD2_Rifts_Promise_v1.1.0_Fluffy.zip`** from [**Releases → Latest (`v1.1.0`)**](https://github.com/Castlevania666/DD2-Rifts-Promise/releases/latest) (also visible on the right sidebar under **Releases**).
2. **Install REFramework (required):**  
   Download the *Dragon's Dogma 2* build from [praydog/REFramework Releases](https://github.com/praydog/REFramework/releases) (use [REFramework-nightly](https://github.com/praydog/REFramework-nightly/releases) if a recent game patch broke compatibility). Extract **only `dinput8.dll`** into your game root folder (next to `DD2.exe`, e.g. `Steam\steamapps\common\Dragons Dogma 2\`).
3. **Install Rift's Promise:**  
   - **Recommended (Fluffy Mod Manager):** Download [modmanager.zip](https://fluffyquack.com/tools/modmanager.zip) (or grab it on [Nexus Mods](https://www.nexusmods.com/site/mods/818)), extract it outside `Program Files`, open `modmanager.exe`, select *Dragon's Dogma 2*, drag-and-drop **`DD2_Rifts_Promise_v1.1.0_Fluffy.zip`** onto the window, refresh, and toggle it **ON**.  
   - **Manual:** Extract the `reframework/` and `natives/` folders from `DD2_Rifts_Promise_v1.1.0_Fluffy.zip` directly into your *Dragon's Dogma 2* root folder (next to `DD2.exe`).
4. **Launch & Play:**  
   Start the game (full Cold Boot). Press **`Insert`** → **Script Generated UI** → **Rift's Promise v1.1.0** to choose **English / Italiano** or adjust toggles. Press **`F7`** anytime in gameplay to open the **Pawn Chronicle** (click directly with the **mouse cursor** without `Insert` or use **`↑ / ↓`**; right-click or `F7` closes and unpauses; timed promises display a discreet `[TIMED HHh MMm]` badge and countdown).

### Italiano — Guida rapida per chi apre la pagina per la prima volta
1. **Scarica il pacchetto dalla sezione Releases (NON dal pulsante verde `Code`):**  
   Non cliccare il pulsante verde `<> Code → Download ZIP` di GitHub. Scarica sempre **`DD2_Rifts_Promise_v1.1.0_Fluffy.zip`** da [**Releases → Latest (`v1.1.0`)**](https://github.com/Castlevania666/DD2-Rifts-Promise/releases/latest) (lo trovi anche nella barra laterale destra sotto **Releases**).
2. **Installa REFramework (obbligatorio):**  
   Scarica la build per *Dragon's Dogma 2* da [praydog/REFramework Releases](https://github.com/praydog/REFramework/releases) (oppure [REFramework-nightly](https://github.com/praydog/REFramework-nightly/releases) dopo un aggiornamento del gioco). Estrai **solo `dinput8.dll`** nella cartella principale del gioco (accanto a `DD2.exe`, es. `Steam\steamapps\common\Dragons Dogma 2\`).
3. **Installa Rift's Promise:**  
   - **Consigliata (Fluffy Mod Manager):** Scarica [modmanager.zip](https://fluffyquack.com/tools/modmanager.zip) (o da [Nexus Mods](https://www.nexusmods.com/site/mods/818)), estrailo fuori da `Program Files`, avvia `modmanager.exe`, seleziona *Dragon's Dogma 2*, trascina **`DD2_Rifts_Promise_v1.1.0_Fluffy.zip`** nella finestra, aggiorna la lista e attiva la mod.  
   - **Manuale:** Estrai le cartelle `reframework/` e `natives/` da `DD2_Rifts_Promise_v1.1.0_Fluffy.zip` direttamente nella cartella principale di *Dragon's Dogma 2* (accanto a `DD2.exe`).
4. **Avvia e gioca:**  
   Avvia il gioco da zero (Cold Boot). Premi **`Insert`** → **Script Generated UI** → **Rift's Promise v1.1.0** per scegliere la lingua (**Italiano / English**) o regolare i toggle. Premi **`F7`** in qualsiasi momento per aprire la **Cronaca della Pedina** (clicca direttamente col **cursore mouse** senza premere `Insert` oppure usa **`↑ / ↓`**; Tasto Destro o `F7` chiude e riprende il gioco; le promesse a tempo mostrano il badge discreto `[A TEMPO HHh MMm]` con il countdown).
