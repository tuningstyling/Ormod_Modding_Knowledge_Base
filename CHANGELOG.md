# Changelog

Newest first. "KB" is the version of this knowledge base; mod versions are the ones whose code or findings the entry covers.

## KB 1.5.0 - 2026-12-13

- Added `Ormod_Project_Inventory.md`, covering all active mod projects, shared standards/directive projects, archived work, patch snapshots and the incomplete `Heechee_StorageSizeX` placeholder.
- Integrated `Heechee_ArmorX` into the README, tutorial chapter 12, Notes Part J and Game Internals: runtime prefab cloning, separate clothing visual registration, scalar-versus-structural data, and multiplayer evidence limits.
- Covers: `Heechee_ArmorX` 0.1.19 and the workspace state inspected on 2026-12-13; existing mod coverage remains unchanged.

## KB 1.4.1 - 2026-12-11

- **Execution policy:** Notes G13 (unsigned scripts from a downloaded zip are blocked: signature, cause, the `.cmd` launcher fix), I15 (run the delivery the way the user will run it), standards section 15 (launchers), `UPDATING.md` item 6.
- Covers: Heechee_ExtraMusic 1.5.2 (unchanged).

## KB 1.4.0 - 2026-12-10

- **Crash analysis:** Notes D14 (an out-of-memory crash at world entry, what the player log proves and what it cannot), I14 (a crash log proves where, not who), tutorial section 7.6 (measuring what the music costs, with verbatim snippets), Internals section 8 (reading the Unity player log).
- **Apply scripts:** Notes G12 (an apply script must never stop on a missing earlier version; PowerShell 5.1 and native stderr), standards section 15 rewritten (per-mod `apply.ps1`, unified `apply-all.ps1`, patch sets by starting version, already-applied detection), AI guide rule 6 and `UPDATING.md` item 6.
- Tutorial section 7.3 re-quoted from the changed loader.
- Covers: Heechee_ExtraMusic 1.5.2.

## KB 1.3.0 - 2026-12-02

- **Delivery rule:** patches go into one bundle (a single zip, one subfolder per mod, the knowledge base and the standards, each with patches and changed files, plus a README and an apply script); added to the Notes (G11), the AI guide (standing rule 6), `UPDATING.md` and standards section 15.
- **Continuous playback:** new Notes entry D13 (a playlist must not stall on one bad file; shuffle in rounds), process rule I12 (answer "is it already in the code?" with a test), and tutorial section 7.5 (which track comes next: Fisher-Yates shuffle rounds, skipping broken files, waiting for a loading track), with verbatim snippets.
- Tutorial snippets re-verified (the verifier now checks the new ones).
- **Operator prompt merged** into `AGENTS.md` (verbatim, with integration rules, three surgical edits, conflicts resolved: see `ai_prompts/Operator_Prompt_Merge_Report.md`), into the new-project template, into standards section 16, into the AI guide (rule 8, section 3.1, appendices A and D) and into Notes I13 (status words). The reply format `[Heechee]` applies to every reply.
- Covers: Heechee_ExtraMusic 1.5.1.

## KB 1.2.0 - 2026-11-25

- **Input blocking** (Extra Music 1.5.0): new Notes entries B10 (block the game's input at the source) and a rewritten D12 (the player-window input leak: cause, fix, diagnostic signature, the rejected state-machine alternative); a new tutorial section 8.5 with verbatim snippets and the five-part explanation; Internals section 5b (the legacy `Input` API, the keybinds, how `PlayerInventory` reads and gates input).
- **Repository lessons:** G9 (LF patches vs CRLF working files and `core.autocrlf`), G10 (ask for the repository copy with `.git`), process rules I10 and I11 (prove a patch on a copy of the real repository; check that the user's tests match their code).
- D3 updated: the audio-device fix written by another agent was read in the repository (flag in the callback, resume in the next `Update`).
- Open question 1 now asks for a run of the input blocker in the game.
- Tutorial snippets re-verified against the user's real repository state (32 snippets).
- Covers: Heechee_ExtraMusic 1.5.0 (built on the user's repository copy at 1.4.2).

## KB 1.1.0 - 2026-11-25

- Read the Windrose Unreal SDK notes (supplied as a file) and adopted their working habits: a *Why this exists* and *generalization rule* preface, four milestones (load, patch, behave, feel right), flat **process rules** (new Part I of the Notes), worked examples (new tutorial chapter 11).
- Added `UPDATING.md` (when and how to update, entry templates, checklist, a prompt block), `tools/snippet.py` and `tools/verify_snippets.py` (verbatim snippets and a check that they still match the source), and this changelog.
- Added standard section 14 "Knowledge base upkeep" to `HEECHEE_MOD_STANDARDS.md` (and its copy in `ai_prompts/`).
- Status labels re-checked: a few were lowered from [IN-GAME] to [TESTED] or [ASSUMED] where no in-game evidence exists.
- Covers: Heechee_ExtraMusic up to 1.4.2 (as delivered; the 1.3.1 audio-device fix by another agent is described but its player code has not been seen).

## KB 1.0.0 - 2026-11-25

- First version: tutorial (chapters 0 to 10), Notes (parts A to H), Game Internals, AI Agent Knowledge, the `ai_prompts/` copies. Covers twelve mods: Bag Size X, Clothing Size X, Ammo Crate X, Magazine X, Slot Guard, Sort X, Workshop Loader, Instant Crafting X, Instant Harvesting X, Instant Packing, Instant Workbenches, Extra Music.
