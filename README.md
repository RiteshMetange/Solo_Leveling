# Solo Leveling System — Operation Placement 2027

A personal, single-player career preparation app built with HTML, CSS, vanilla JavaScript, and browser LocalStorage. It works offline and requires no account or backend.

## Launch

Open `index.html` in a modern browser. If the browser blocks LocalStorage for local files, open PowerShell in this folder and run:

```powershell
python -m http.server 8000
```

Then open `http://localhost:8000`.

## Save and backup

Progress saves automatically in LocalStorage. Use **System Settings → Export JSON Backup** to save a copy. Importing a supported version 1 backup replaces the current save after confirmation. Reset All Progress also asks for confirmation.

The save loader validates the schema, repairs XP from the transaction ledger, removes rewards whose source completion is no longer present, and falls back to defaults when stored data is invalid.

## Main files

- `index.html` loads classic scripts in order; there is no build step or module loader.
- `js/storage.js` owns the versioned state, defaults, validation, and LocalStorage persistence.
- `js/progression.js` handles XP, level, rank, rewards, and reward reversal.
- `js/quests.js` and `js/skills.js` handle quest completion and skill mastery.
- `js/app.js` renders the interface and connects navigation, forms, timers, projects, dungeons, bosses, analytics, and settings.
- `css/styles.css` and `css/animations.css` contain the responsive visual design.
- `assets/videoplayback.m4a` is the local audio played by the header music button.

## Progress rules

Next-level XP is 100 times the current level, with overflow carried forward. Completed records have a confirmed Remove action that reverses their XP and recalculates level and rank. Project XP is removed if a completed project milestone is unchecked. Skill prerequisite XP is reversed if its prerequisite is unmastered. Mastery requires 100% progress and a passed assessment. Dungeon and boss clears require a recorded passing attempt; Final Placement also requires confirming a genuine offer.

## Completed Things and progress displays

Completed project milestones are grouped by artifact. A group shows the project XP transaction date when present; partial milestone records without a saved date are labeled as unrecorded. The dashboard shows daily quest completion progress, overall progress from C-Rank toward S-Rank, and a six-axis player attribute radar chart.

All quests, including the default recurring quests, can be permanently deleted from Daily Quests after confirmation. Deletion removes that quest's completion history, reverses its XP, and recalculates daily completion bonuses and streaks.

Delete actions are available for quests, skills, dungeons, bosses, projects and roadmap milestones. They ask for confirmation, remove linked XP where applicable, and refresh rank requirements. Deleting a prerequisite skill also deletes its dependent skills and reverses their mastery XP.
