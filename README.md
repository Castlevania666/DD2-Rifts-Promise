# Rift's Promise — Dragon's Dogma 2 Main Pawn Romance & Narrative Expansion (REFramework Mod)

**Rift's Promise — Main Pawn Romance & Narrative Expansion (v1.0.1)** is a standalone **Dragon's Dogma 2** **REFramework** mod (English & Italiano) with **zero external mod frameworks required** — featuring Dynamic Main Pawn Affinity, a multi-chapter branching Romance & Deep Friendship storyline, 41 moral reflections, a contextual Radial Wheel, a clean-room Standalone Pawn Chronicle (`F7`), and full New Game Plus (NG+) continuity.

> *Your Main Pawn has crossed worlds to stand beside you — now that bond finally has weight, memory, and consequence.*

**Download:** Grab `DD2_Rifts_Promise_v1.0.1_Fluffy.zip` and verify integrity with `MANIFEST_v1.0.1_SHA256.json` in the **Releases → `v1.0.1`** section.

---

## English

### Overview
**Rift's Promise — Main Pawn Romance & Narrative Expansion** transforms the relationship between your Arisen and your Main Pawn into both a reactive gameplay system and a full, grounded narrative expansion — seamlessly integrated into *Dragon's Dogma 2* with **zero external mod frameworks required** (REFramework only).

### Two Integrated Modules (Independently Toggleable)

#### 1. Dynamic Main Pawn Affinity System
Every journey leaves a mark. Your Main Pawn's affinity evolves naturally through live gameplay instead of relying purely on gift spam:
- **Combat rescues & grab breaks:** pulling your Pawn free from monster clutches and stepping in when they are threatened.
- **Battlefield synergy:** finishing downed threats, supporting your Pawn in tough fights, and keeping them on their feet.
- **Camp & travel camaraderie:** organic bonding moments along the road.
- **Smart safeguards:** reversible native writer, strict actor/save identity validation, and protection against accidental affinity loss during transitions.

#### 2. Authored Romance & Devotion Narrative Expansion
A complete, character-driven arc written specifically for the Arisen and their Main Pawn:
- **Multi-chapter authored questline** spanning *Nameless Village*, *Sacred Arbor*, *Harve*, and *Nera'Battahl Windrift*.
- **Two-path Medusa climax:** distinct narrative branches depending on how your journey unfolds, leading to a meaningful resolution.
- **True choice — Romance or Deep Friendship:** choose a devoted romantic bond or an unbreakable friendship; the world, interactions, and ending dialogue respect your decision.
- **41 moral conversation topics:** reactive reflections tied to key vanilla quests across Vermund and Battahl.
- **Living camp, tavern & home interactions:** spontaneous Pawn-initiated declarations, quiet evening moments, and contextual **Radial Wheel** actions featuring gifts, warm embraces, and procedural kisses.
- **Power of Love buff:** earned through heartfelt moments and reflected directly in combat survivability.
- **Endgame continuity (Dark World & Unmoored World):** contextual dialogue variants tailored to where you are, the time of day, and the state of your bond.
- **New Game Plus (NG+) continuity:** cleanly preserves and transitions campaign state into your next cycle.

### Standalone Pawn Chronicle Engine (`v1.0.1`)
Built completely from scratch as a **100% clean-room, self-contained chronicle**:
- **Zero external quest frameworks** and **zero hooks on `app.QuestLogManager`**.
- **Crisp centered HUD update banners** rendered via REFramework's `draw` surface (cleanly positioned below the *Power of Love* bar, queued safely while dialogues are open and shown immediately once the dialogue ends).
- **`F7` Pawn Chronicle Reader (keyboard-first):**
  - Press **`F7`** to open or close the chronicle anytime in gameplay (also closes cleanly if the `Insert` overlay is open).
  - Use **`↑ / ↓`** (or **`← / →`**) to browse all active, completed, and interrupted chapters with wrap-around — no mouse required.
  - Full step details and completed recollections stay always visible.
  - Under REFramework's `Insert` overlay, mouse **`< Previous`**, **`Next >`**, and **`Close`** buttons are also available.
- **Contextual Radial Wheel integration:** as soon as the first quest starts, **`Quest Journal`** (`Diario Missioni`) appears on the Radial Wheel whenever the wheel opens.
- **Full save compatibility:** `10/10` quest state parity with existing `v1.0.0` saves and automatic Cold-Boot SaveSync alignment.

### Requirements
- **REFramework** for *Dragon's Dogma 2* — **that's it.**
- Zero external mod frameworks, animation packs, or third-party script libraries required.

### Installation

#### Fluffy Mod Manager (Recommended)
1. Download `DD2_Rifts_Promise_v1.0.1_Fluffy.zip` from **Releases → `v1.0.1`**.
2. Drop the `.zip` into your Fluffy Mod Manager `Games/DragonsDogma2/Mods/` folder.
3. Enable **Rift's Promise - Main Pawn Romance & Narrative Expansion**.
4. Launch *Dragon's Dogma 2* and press `Insert` to open REFramework → **Romance Affinity v1.0.1**.

#### Manual Installation
1. Extract `reframework/` and `natives/` from `DD2_Rifts_Promise_v1.0.1_Fluffy.zip` directly into your *Dragon's Dogma 2* root folder (next to `DD2.exe`).
2. Confirm REFramework (`dinput8.dll`) is installed.
3. Launch *Dragon's Dogma 2* and select **English** or **Italiano** in the REFramework menu.

### Save Safety & Uninstall
- This mod **never** overwrites vanilla save files directly. All mod state lives inside `reframework/data/` and is aligned safely on cold boot.
- To uninstall, disable the mod in Fluffy Mod Manager (or remove `reframework/autorun/Johanne_*`, `reframework/autorun/00_JohanneRomance_LoadCapture.lua`, `reframework/autorun/JohanneRomance/`, and `natives/stm/gui/ui01/common/item/johanneromance/`).

### FAQ

**Can I install or update to `v1.0.1` mid-playthrough on an existing save?**  
Yes. Existing saves (including `v1.0.0` playthroughs) and New Game Plus (NG+) are fully supported. Always perform a full Cold Boot (close `DD2.exe` completely and relaunch) after installing or updating.

**Can I enable only Affinity or only the Romance expansion?**  
Yes. Both modules have independent toggles inside `Insert` → `Script Generated UI` → `Romance Affinity v1.0.1`.

**Does it work with any Arisen or Main Pawn gender?**  
Yes. Dialogue dynamically adapts to your Main Pawn's name and gender.

**When does the Radial Wheel open, and when does "Quest Journal" appear?**  
The contextual Radial Wheel opens on `F` over your Main Pawn in safe camps, taverns, and homes whenever at least one extra contextual action is available alongside *Talk* (moral topic, gift, kiss, breakup, or friendship path), so it never overrides native `F` talk unnecessarily. Once the first quest is active, **`Quest Journal`** appears on the wheel whenever it opens — and **`F7`** always opens the Pawn Chronicle directly from anywhere in gameplay.

**Why isn't "Kiss" showing on the Radial Wheel?**  
The radial-wheel *Kiss* option is exclusive to the **Romance** ending (not the Friendship ending). It unlocks in the Dark World / Unmoored World at high affinity (950+) with a 12–24h in-game cooldown.

**How do I browse chapters inside the `F7` Pawn Chronicle?**  
Press **`F7`** to open/close, and use **`↑ / ↓`** (or **`← / →`**) to switch chapters without needing the mouse. If you open REFramework's `Insert` overlay, you can also use the **`< Previous`**, **`Next >`**, and **`Close`** buttons.

**How do I switch language between English and Italian?**  
Press `Insert` → `Script Generated UI` → `Romance Affinity v1.0.1` → select **English** or **Italiano**.

### Troubleshooting & Bug Reporting (Mandatory Diagnostic Export)
1. **Do NOT close the game and do NOT reload a save** after encountering an issue — export immediately while the live state is still in memory.
2. Press `Insert` → **Script Generated UI** → **Romance Affinity v1.0.1**.
3. Expand **`Diagnostics and advanced settings [may contain spoilers]`**.
4. Click **`Export diagnostics (read-only game inspection)`**.
5. Close the overlay (`Insert`) for 1–2 seconds so the file is written, then reopen to confirm the *"saved"* message.
6. Attach `<Dragon's Dogma 2>\reframework\data\JohanneRomance_diagnostics.json` (zipped) to your issue report along with a brief description (and optionally `re2_framework_log.txt`).

> Bug reports without a freshly exported `JohanneRomance_diagnostics.json` cannot be verified or diagnosed.

---

## Italiano

### Panoramica
**Rift's Promise — Main Pawn Romance & Narrative Expansion (v1.0.1)** trasforma il legame tra Arisen e Pedina Principale in un'esperienza reattiva, persistente e profondamente narrativa, con **zero dipendenze esterne** (richiede **solo REFramework**).

- **Affinità dinamica della Pedina Principale:** salvataggi in combattimento, liberazione da prese, cure, cameratismo al campo, assist su mostri atterrati e protezioni anti-decadimento.
- **Espansione narrativa Romance & Devozione:** questline multi-capitolo tra *Villaggio senza nome*, *Selva Sacra*, *Harve* e *Nera'Battahl Windrift*, climax con Medusa a due percorsi distinti, scelta tra **Romance** o **Amicizia profonda**, **41 riflessioni morali**, dialoghi spontanei in campo/taverna/casa, ruota contestuale con regali, abbracci caldi e baci procedurali, buff *Potere dell'Amore*, continuità nel *Dark World / Unmoored World* e **New Game Plus (NG+)**.
- **Cronaca della Pedina standalone (`v1.0.1`):** motore 100% clean-room integrato, **zero hook su `QuestLogManager`**, banner HUD centrati via `draw` (in coda durante i dialoghi), lettore **`F7`** navigabile con **`↑ / ↓`** (o **`← / →`**) senza mouse, bottoni **`< Precedente` / `Successivo >`** aprendo `Insert`, e voce **`Diario Missioni`** sulla ruota radiale appena la prima quest è attiva.

### Download e Installazione
Scarica **`DD2_Rifts_Promise_v1.0.1_Fluffy.zip`** dalla sezione **Releases → `v1.0.1`** (file hash: `MANIFEST_v1.0.1_SHA256.json`).
- **Fluffy Mod Manager (consigliato):** copia lo `.zip` in `Games/DragonsDogma2/Mods/`, attiva la mod e avvia il gioco.
- **Manuale:** estrai `reframework/` e `natives/` nella cartella principale di *Dragon's Dogma 2* (accanto a `DD2.exe`).
- Apri REFramework (`Insert`) → **Romance Affinity v1.0.1** per scegliere lingua (`IT`/`EN`) e opzioni. Dopo ogni installazione o aggiornamento esegui sempre un **Cold Boot completo** (chiudi e riavvia `DD2.exe`).

### Segnalazione bug (obbligatorio)
In caso di problema, **non chiudere il gioco e non ricaricare**: apri `Insert` → `Script Generated UI` → `Romance Affinity v1.0.1` → **`Diagnostica e impostazioni avanzate [può contenere spoiler]`** → **`Esporta diagnostica (sola lettura del gioco)`** e allega `reframework/data/JohanneRomance_diagnostics.json` (compresso in `.zip`).

---

## Legal Notice, Authorship & Permissions

**Copyright © 2026 Castlevania666 — All Rights Reserved.**

- **Human authorship & AI transparency:** AI tools were used strictly as a technical development aid to help turn the author's ideas into a concrete, playable mod. The creative vision, storyline, characterization, branching choices, dialogue design, pacing, and gameplay rules are entirely the author's own creation.
- **Permissions:** Copying, extracting, adapting, translating, mirroring, re-uploading, or redistributing the story, dialogues, scripts, event triggers, gameplay mechanics, narrative sequences, or custom assets without the author's explicit prior written permission is strictly prohibited. See [`LICENSE`](LICENSE) for full terms.
- **Clean-room standalone architecture:** The `v1.0.1` Pawn Chronicle engine, HUD banners, Cold-Boot SaveSync verification, affinity system, contextual radial wheel, procedural embrace/kiss routines, *Power of Love* buff, and custom ring texture are independently built standalone modules containing zero external mod frameworks or copied third-party code.
- **Native interfaces:** Standard *Dragon's Dogma 2* / RE Engine runtime interfaces and REFramework remain the property of their respective owners.
