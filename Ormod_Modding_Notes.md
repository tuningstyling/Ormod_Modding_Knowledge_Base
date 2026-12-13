# Ormod Modding Notes

Hard-won findings from building twelve BepInEx 6 mods for **ORMOD: Directive Playtest** (Unity 2022.3.21, Mono, `netstandard2.1`). The structure follows the Windrose UE4SS notes that inspired this repository: numbered findings, grouped into parts; each says what happens, what the rule is, and what the failure *looks like* in a log, so you can recognise it. Dead ends are recorded on purpose.

**Status labels:** **[IN-GAME]** the author reported it working or failing in the game. **[TESTED]** verified against the game's source files and in a test harness; not yet reported from the game. **[FAILED]** tried and did not work. **[ASSUMED]** reasoned, not verified.

**Why this exists.** A mod author who is new to a game spends most of the time not on the code but on finding out *which* number, field or method matters, who reads it, and why the first attempt does not work. These notes keep that knowledge so it is paid for once.

**Generalization rule** (borrowed from the Windrose notes). A class or field name in an example is a worked example of a *technique*, not a project-specific detail. "Make the crafting time 0.001" teaches "find who divides by the time and give it a safe tiny number" and applies to any timer in any Unity game.

**How to search.** These files are plain markdown; search for a heading's exact wording (for example `A3.` or `D9.`) to jump to it. Findings keep their numbers when new ones are added, so references stay valid.

**Four milestones, kept separate.** A mod can (1) *load* (a log line from `Awake`), (2) *patch* (Harmony installs and the patched method runs), (3) *behave* (the game does the new thing), (4) *feel right* (no side effects, correct in multiplayer, nice UI). Progress through them is not a smooth slope; each has its own diagnostic and its own test. Many entries below say which milestone failed.

**Honesty note.** The environment these mods were written in has no game, no Unity editor and no .NET SDK. Almost everything marked [TESTED] was verified with source files, stand-in classes and a compile-and-run harness. Only the author's own testing in the game can promote an item to [IN-GAME]. Where the author reported a problem, the fix and its cause are written down here.

## Contents

- **Part A. Project setup and build** (A1 to A8)
- **Part B. Harmony and reflection patterns** (B1 to B9)
- **Part C. Game systems** (C1 to C12)
- **Part D. Audio and in-game UI (IMGUI)** (D1 to D12)
- **Part E. Testing without the game** (E1 to E6)
- **Part F. Dead ends and corrected beliefs**
- **Part G. Releasing and delivering changes** (G1 to G8)
- **Part H. Open questions**
- **Part I. Process rules** (flat rules from real mistakes)
- **Part J. Added equipment and project coverage** (Armor X and incomplete Storage Size X)

---

# Part A. Project setup and build

### A1. A mod is a BepInEx 6 plugin DLL **[IN-GAME]**
The game folder (`...\Signal Decay Playtest\`) contains the game `.exe`, `ORMOD Directive Playtest_Data\` (with `Managed\` holding the game's DLLs) and `BepInEx\`. A mod is one DLL (plus optional content) in `BepInEx\plugins\<ModName>\`. Target `netstandard2.1`, language `latest`, nullable off. BepInEx is BE build 788 (Nexus mod page 6 for this game).

### A2. The references a plugin needs **[TESTED]**
`BepInEx.Core`, `BepInEx.Unity.Mono`, `0Harmony` (from `BepInEx\core`), `Assembly-CSharp`, `Mirror` (the multiplayer library; needed as soon as you name a class derived from `NetworkBehaviour`, such as `WeatherController`) and the Unity modules you use. Mark every reference `<Private>false</Private>`. For audio and UI the modules are `UnityEngine.CoreModule`, `AudioModule`, `IMGUIModule`, `InputLegacyModule`, `UnityWebRequestModule` and `UnityWebRequestAudioModule`; all of them exist in the game's `Managed` folder (check the folder listing before assuming). A mod that only needs two member names (Instant Workbenches) uses reflection and **references no game DLL at all**.

### A3. Never compile test files into the plugin **[IN-GAME]**
**What happened:** Instant Crafting X 1.0.0 did not load. `tests\stubs.cs` (fake `BepInPlugin`, `BaseUnityPlugin`) was swept into the DLL by the SDK's "compile every .cs under the folder" rule, so BepInEx did not recognise the plugin as its own. **Diagnostic signature:** no "loaded" line in the console, and build warnings `CS0436: type conflicts with imported type`.
**Rule:** every `.csproj` contains `<Compile Remove="reference\**\*.cs" />` and `<Compile Remove="tests\**\*.cs" />`, and the static validator asserts both lines. Build with `dotnet build .\X.csproj --no-restore` and treat CS0436 as an error.

### A4. One version, three places **[TESTED]**
The version lives in the `.csproj` `<Version>`, in the plugin's `PluginVersion` constant, and in the README header. A patch bumps all three. The Workshop manifest reads the csproj.

### A5. Folder layout per project **[TESTED]**
`src/`, `tests/`, `docs/` (README, PROJECT_STATUS, TEST_PLAN, Nexus text, the standards, agent directives), `reference/` (read-only copies of the game files the mod depends on), `scripts/` (build, directive check), `workshop/`, `CHECKSUMS.sha256`, and `AGENTS.md`/`CLAUDE.md` at the root.

### A6. Content next to the DLL **[IN-GAME]**
Find the plugin's own folder with `Path.GetDirectoryName(Info.Location)` (a property of `BaseUnityPlugin`). Extra Music keeps its files in `Ogg Music Files\` there. A post-build target in the csproj stages the DLL and the empty content folder into `dist\<Mod>\`.

### A7. Config entries are state, too **[TESTED]**
`Config.Bind(section, key, default, description)` creates an entry in `BepInEx\config\<guid>.cfg`. Use it for choices and for remembered state (the window size, volume). Keep the number of settings small; the standing rule is "no settings beyond what was asked", and anything extra is flagged in the README as an addition.

### A8. Identify a "did my mod load?" quickly **[IN-GAME]**
Print one `LogInfo` line from `Awake` with name, version and what it does. If that line is missing, nothing else matters yet.

---

# Part B. Harmony and reflection patterns

### B1. Prefix, Postfix, Finalizer **[IN-GAME]**
Prefix runs before and can skip the original by returning `false`; Postfix runs after; Finalizer runs even when the original threw, receives `Exception __exception` and may return `null` to swallow it (return it unchanged otherwise). `__instance` is the object; `__state` carries a value from Prefix to Finalizer; `ref` parameters let you change arguments or results.

### B2. Patch virtual or large methods, not tiny getters **[TESTED]**
The JIT may inline small methods, so a patch on them may never run for some callers. Magazine X patches `WeaponAttatchment.Initialize` (virtual) and adds a periodic scan as a backstop.

### B3. Private members through `AccessTools.Field` **[IN-GAME]**
Cache the `FieldInfo` in a `static readonly` field. Null-check it. If missing, log **once** ("X not found; the Y is unchanged") and do nothing. Silent failure is the enemy.

### B4. Scale from the remembered vanilla value **[TESTED]**
Instances are cloned from prefabs that may already be changed. "new = scale(current)" compounds; "new = scale(vanilla of this id)" is idempotent. Keep a dictionary (or `ConditionalWeakTable` for objects) of originals.

### B5. Prefab **and** instances **[TESTED]**
The server reads prefabs; the UI reads instances. Cover both: patch `Initialize`, scan periodically, and handle the data table (Ammo Crate X multiplies `ItemDatabase._ammoCrateTypes[].Max`).

### B6. The Sync pattern **[TESTED]**
For anything you add to a game list: compute a *signature*, return if unchanged, remove your own earlier entries *by reference*, add the wanted ones, remember them. Used by `RotationInjector` (game music list), `MenuInjector` (title music lists) and the Slot Guard bookkeeping. It makes reload, scene change and setting change safe.

### B7. Never write 0 where the game divides **[TESTED]**
Use `0.001` for "instant" (`BaseCraftingTime`, `_maxHarvestTime`, `_pickupTime`). Zero gives NaN progress bars or division by zero. For machine durations the safe floor is higher (A job end time is `DateTime.Now.AddSeconds(d)`; see C8).

### B8. Wrap every patch body in `try/catch` **[TESTED]**
A bug in a mod must never break the game's method. Catch, log one warning with the exception, and let the original run.

### B9. Idempotent and quiet **[TESTED]**
Log a line the first time something happens (`HashSet.Add` returns true once). A thousand identical lines hide the one that matters.

### B10. Block the game's input at the source **[TESTED; awaiting the game]**
To stop the game reacting to the mouse and keyboard while your own window is open, patch the readers of `UnityEngine.Input` (legacy API: `GetKey`/`GetKeyDown`/`GetKeyUp` for `KeyCode` and `string`, `GetMouseButton*`, `GetButton*`, `GetAxis`, `GetAxisRaw`, `anyKey`, `anyKeyDown`, `mouseScrollDelta`) with Prefixes that return `false` and set `__result` to "nothing". IMGUI uses `Event`, so your window keeps working. Keep a **bypass** so your own code (the key that closes the window) reads the real input. Log how many readers were patched, because the engine methods are `extern` and a patch failure must not be silent. **Precondition:** the game uses the legacy API (check the Managed listing for `UnityEngine.InputLegacyModule.dll` and the absence of `Unity.InputSystem`). Used by Extra Music 1.5.0.

---

# Part C. Game systems

### C1. Inventory grids and orphans **[IN-GAME]**
Items store `StoragePosition` (`x,y,z`) in data tags. A container's UI has `_slots[x,y]`; a cell in a gap is `null`. If a clothing layout changes between mod versions an item can be stranded in a cell that no longer exists (an *orphan*). `InventoryItem.Refresh` then throws `NullReferenceException` and aborts `RefreshAllContainers` for every later container. **Diagnostic signature:** the inventory UI breaks; the log shows the NRE from `InventoryItem.Refresh`. **Fix:** Slot Guard (hide or drop orphans for the duration of one call). **Rule:** never change a published clothing layout silently, and never rebuild a project from older sources than the ones players run (Clothing Size X 1.0.4 layout differs from the 1.0.0 in this repository, on purpose left as is).

### C2. Bag and clothing grids have a 5-cell width cap **[TESTED]**
Bag Size X widens grids 2x/3x/5x/7x/10x and carry capacity; it uses 11 pinned layouts plus a fallback planner and caps width at 5 cells; two vanilla 6-wide layouts are narrowed to 5 columns. The source of Bag Size X is held by the author, not in this repository's output folders.

### C3. Ammo crates: a table, not an item **[IN-GAME]**
`ItemDatabase._ammoCrateTypes[]` holds capacity per caliber (`Max`): .45 240, 9x19 240, 5.7x28 240, 5.45x39 180, 9x39 180, 7.62x51 120, 7.62x54 60, 12ga 40. The item `ammo_crate` has `Magazine.MaxAmmo` too; a loaded crate displays its caliber's `Max`. Vanilla bug: a crate with rounds but no `CurrentBullet` tag makes `InventoryInspectMenu.SetActiveButtons` throw `KeyNotFoundException: 'CurrentBullet'`.

### C4. Magazines **[TESTED]**
`_catagory` (sic) equals `"Magazine"` for magazines; `MagazineData.MaxAmmo` is a public int. Exclude ammo crates. Allowed boosts 15/30/50/75/100/200 percent.

### C5. Recipe times **[IN-GAME for inventory combine]**
`CraftingManager.Start` builds a per-player `Recipes` list; set `BaseCraftingTime = 0.001` and `CraftingTimeIncrease = 0`. The wait is a client timer in `InventoryUIController.WaitCraft`; `CraftServer`/`CraftItem` never read it. `CraftButton` is a spinning marker only; `CraftableItem.CraftItem` crafts at once.

### C6. Harvesting **[TESTED]**
`HarvestingManager.DoTick` owns `_maxHarvestTime` and `_currentHarvestTime` (shared with crafting). `HarvestableType` = Tree, Ore, Scrap, Bush. Swing-based harvests subtract about `3.6 * damage / 100` per swing. Public `IsHarvesting` and `IsCrafting` separate the two uses.

### C7. One shared timer for packing, filling and fire **[TESTED]**
`PlayerInventory.GetInput` sets `_isPackingWorkbench = true` at four start sites (packing twice, water fill, fire lighting) and counts `_pickupTime` down from `_currentMaxPickupTime`. The *completion* code decides which action ran by the equipped item: ID contains `empty`/`unpurified` = fill; `ItemName == "Crafting Kit"` = pack (`PackEntity`/`PackWorkbench`); else = fire. Two mods that share the timer must classify the same way.

### C8. Workbench production is a server rule **[TESTED]**
All 16 workbench production classes call `MachineController.Instance.StartProduction(id, callback, duration, type, ...)` with `duration = time * modifier / ServerSettings.Settings.<Powered|Unpowered>MachineProductionRate`. Jobs complete on the machine tick (`MachineTickRate`, 0.2 s default). `ProductionObject.completeTime = DateTime.Now.AddSeconds(time)` and `GetProductionProgress` divides by `completeTime - startTime`. Fuel burn is `_currentBurnTime`, not rate-divided. The water catcher passes duration 0 already. `ServerSettings.Settings` is a public static field replaced by `Load()`; the rates are only in `SerializedServerSettings`, so they are not saved and not sent to clients.

### C9. Unpacking is an interaction **[TESTED]**
`WorkbenchUnpack` (an `InteractableItem`) calls `ItemPlacer.Unpack*` immediately in `InteractClientSide()`; the hold time is the prefab's serialized `_interactTime` (`InteractTime`), counted down in the generic interactable branch of `GetInput` with `_isPackingWorkbench` false. Not changed by any mod yet.

### C10. Day, night, biomes **[TESTED]**
`WeatherController.Instance.IsNight` (derived from `_sunRotation`). `BiomeController.Instance.GetWeightedChanceSubBiome(position)` returns the sub-biome; its `Temperature` is the centre of its type on a 0-to-1 axis computed by `GetTemperaturePosition(type, total)` where `total = 0.12*TundraSize + 0.15*ColdSize + 0.26*TemperateSize + 0.15*WarmSize + 0.12*DesertSize` (server settings sizes).

### C11. Music systems **[IN-GAME for the in-world rotation]**
`SoundController._musicTracks` (`Music`: `Song`, `SongLength`, `IsNight`, `AvaliableInTemperatures` = (max, min)); `PlayMusic` every 600 to 1200 s; the source is `_music`; `_mixer` holds the `AudioMixer`. The main menu uses `OfflineSceneController._titleDayMusic/_titleNightMusic` (night when the current time state's `Rotatation < 0`), the AudioSource `_music`, mixer group `TitleMusic`. Mixer groups: Master, Voices, Machinery, TitleMusic, Effects, UI, Voicechat, IngameMusic, Ambient. There is no FMOD/Wwise plugin: Unity's own audio.

### C12. Player states **[TESTED]**
`PlayerStateMachine.Instance.CurrentState` (`State`: Locked, Standing, Crouching, Prone, Sitting, Placing, Inventory, Building, Trading, WeaponModifying, **Paused**, Chatting, Dead, Console) and `CurrentStateType` (`Movement`, `Override`, `Overlay`). `Paused` is an Overlay state with a free cursor and is the in-game pause menu. It is assumed (not verified) that the settings screen of a world keeps this state.

---

# Part D. Audio and in-game UI (IMGUI)

### D1. Destroyed Unity objects **[IN-GAME]**
`NullReferenceException` from `AudioSource.Stop()` means the C# variable still points at a destroyed object. Unity's `== null` returns true for it. Check before every use, recreate if needed, and put your components on an object that lives as long as your plugin (the plugin's own `gameObject`).

### D2. Loading `.ogg` at run time **[IN-GAME]**
`UnityWebRequestMultimedia.GetAudioClip(uri, AudioType.OGGVORBIS)` in a coroutine. Set `streamAudio = false` **before** `compressed = true`. Wait while `clip.loadState == Loading`. **Diagnostic signatures:** `Audio compression is not valid as streamAudio is set to true` (wrong order); `Cannot create FMOD::Sound instance for clip "" (FMOD error: Unsupported file or audio format.)` (the file is Ogg Opus/FLAC, not Vorbis).

### D3. A device change silences all audio **[IN-GAME report; mod-side fix reviewed]**
The game's `SoundController.OnAudioConfigChanged(bool deviceWasChanged)` calls `AudioSettings.Reset(...)` and restarts only wind, grass, rain and birds. After a real device change every other source (the game's music, the mod's player) stays silent. If the device keeps changing, Unity logs "OnAudioConfigurationChanged is being called recursively and therefore the calls have been aborted after two recursions". **That message is the game's.** A mod can subscribe to `AudioSettings.OnAudioConfigurationChanged` and resume its own player, but the game's handler runs after the mod's (it subscribes later), so a resume must be **deferred** a frame or two. The 1.3.1 fix was written by another AI agent and has now been read in the repository: the callback only sets a flag (and the last position), and the player resumes in the next `Update` if the source stopped, so the resume happens after the game's own handler, which is the correct order. The game's own music source is still not resumed.

### D4. IMGUI has no text input that is safe **[ASSUMED]**
Typed characters are expected to also reach the game's key bindings (reasoned from the engine, not observed); the window avoids the question by having no text boxes. Offer buttons only. Add files by pasting from the clipboard (`GUIUtility.systemCopyBuffer`), which accepts Explorer's "Copy as path".

### D5. Do not change the control count during a frame **[TESTED]**
Run list-changing actions from `Update` via a deferred action. Otherwise: "Getting control N's position in a group with only N-1 controls".

### D6. Resizing **[IN-GAME]**
Draw a grip; capture the mouse with `GUIUtility.hotControl`; compute size from screen-space mouse movement divided by the GUI scale; clamp; apply it after `GUILayout.Window` returns (it returns the old rect); save to the config on MouseUp.

### D7. Scale the GUI for high resolution **[TESTED]**
`GUI.matrix = Matrix4x4.Scale(new Vector3(s, s, 1))` with `s = max(1, Screen.height / 1080)`. Work in "virtual 1080p units".

### D8. Columns: one set of widths for header and rows **[IN-GAME]**
Explicit widths for every column in both. Letting one column expand separately in the header and in the rows misaligns them.

### D9. Filling the remaining height **[FAILED then TESTED]**
`ExpandHeight(true)` on a scroll view (and fixing the other labels) did **not** make the list grow in a `GUILayout.Window` of forced height. Compute it: measure `GUILayoutUtility.GetLastRect().yMax` in the Repaint event, subtract the list's own height to get the other controls' height, and set `Height = window - others - padding`.

### D10. Tooltips and legends **[IN-GAME for the legend; tooltips unverified]**
`new GUIContent(text, tooltip)` and `GUI.tooltip` (read after drawing the controls) give hover text; abbreviations need a visible legend (Tu = Tundra, Co = Cold, ...). Place the legend where it does not move when the window is resized (under the list).

### D11. Close button and dragging **[drawn in-game; the click itself not reported]**
Draw an `X` with `GUI.Button` at the top-right of the window **before** `GUI.DragWindow`; the button gets the click first.

### D12. Input leaks while the window is open **[TESTED; awaiting the game]**
**Report:** with the player window open the camera still turned and clicks in the window acted on the player. **Why:** IMGUI draws the window but does nothing to stop the game's own scripts, which read `UnityEngine.Input` every frame (`PlayerInventory` uses `Input.GetKeyDown(KeybindController.Instance.MoveObject) || Input.GetMouseButtonDown(0)`, and gates most of it with `CurrentStateType == StateType.Movement`). **Fix (Extra Music 1.5.0):** `InputBlocker` (B10). **Diagnostic signature of success:** the log line `Input blocker: 17 of 17 Input readers patched.`; of failure: a lower number naming the readers, or a camera that still turns (then the camera reads the mouse some other way: ask for its script). **Alternative not taken:** switch the player to an Overlay state such as `Paused`, `Chatting` or `Console` (the game uses these to stop movement input while a UI is open). Rejected for now because the subscribers of `StateChange` are unknown (the pause UI or the chat box might open) and the mod's own pause-menu music would start. **Config:** `BlockGameInputWhileOpen` (default on).

### D13. A playlist must not stall on one bad file **[TESTED; the stall reproduced in the harness]**
**What happens:** a player that picks "the next track" and then fails to start it (the file could not be decoded, for example an Ogg Opus file) stays on the track that just ended, and because the end-of-track check runs every frame it picks the same bad file again and again: the music stops for good at the first unsupported file. A second symptom is the same check running every frame while the next track is still loading (with shuffle it picks a different track each frame). **Diagnostic signature:** playback stops after a track; the status line says "Cannot play X: ..." or "Loading X..." and nothing follows. **Rule:** leave tracks that failed to load out of the list the player picks from; do nothing at all while a chosen track is still loading, and start it as soon as it is ready *without* resetting other state (shuffle round, menu mode); make shuffle play **rounds** (every track once in a random order, never starting with the track that just played), because random-with-replacement repeats tracks early and cannot "end after one round".

### D14. An out-of-memory crash at world entry, with the music mod loaded **[OPEN: cause not shown by the log]**
**What was seen (Extra Music 1.5.1, player log):** the plugin loaded (`Input blocker: 17 of 17 Input readers patched.`, 20 tracks); on entering a world as the server the game printed three `D3D11: Failed to create RenderTexture (2560 x 1440 ...) [0x8007000e]`, then `Could not allocate memory: System out of memory!` (16,777,200 B, label TempOverflow) with `ALLOC_DEFAULT` at 1.077 GB used of 1.144 GB reserved and `ALLOC_CACHEOBJECTS` at 592 MB, then `Crash!!!`. No exception from the plugin, no audio activity after startup. UnityExplorer was loaded in the same session (513,349 loaded objects).
**What it proves:** the process (or the machine) ran out of memory at world entry. **What it does not prove:** how much of it is the music mod; an operating-system level failure at about 1.9 GB of Unity-managed memory usually means the machine's committed memory ran out.
**Diagnostic signature:** `0x8007000e` render-texture failures followed by `System out of memory`; the "Memory overview" block lists the Unity allocators (it does not list audio, managed memory or other native libraries).
**Rule:** do not change behaviour on a guess; add a measurement (per-track and process memory lines, Extra Music 1.5.2) and run the two experiments in the test plan (music folder emptied; Windows committed memory before the world).

---

# Part E. Testing without the game

### E1. Four layers **[TESTED]**
Static validator (Python) against `reference/` sources; stand-in classes; compile check (Roslyn) of the real sources against the stand-ins; compile-and-run logic tests (PowerShell 7 `Add-Type`).

### E2. Put decisions in pure classes **[TESTED]**
`SortPlanner`, `MusicLibrary`, `PlaylistOrder`, `BiomeBands`, `WindowLayout` use no game types, so they are fully tested. The thin classes that touch the game are tested against stand-ins.

### E3. Make stand-ins behave like Unity **[TESTED]**
Destroyed objects compare equal to null and throw on native calls; a `Time` with a settable `unscaledDeltaTime`; a coroutine "pump" that runs nested enumerators as Unity does.

### E4. Prove a test with the old code **[TESTED]**
After every bug fix, run the new tests against the old sources. They must fail in exactly the reported way.

### E5. Culture-independent tests **[IN-GAME]**
Format numbers with `CultureInfo.InvariantCulture`. The author's machine uses a decimal comma and needed `en-US` for the old assertions.

### E6. Honest limits **[TESTED]**
These layers cannot test real IMGUI layout, real audio, real mouse capture or the game's timing. Every project's `TEST_PLAN.md` lists what only the game can answer.

---

# Part F. Dead ends and corrected beliefs

1. **`ExpandHeight(true)` makes the list fill the window** (1.4.1) **[FAILED]**: wrong; see D9.
2. **"Stretching labels" caused the gap under the status line** **[FAILED]**: a guess from one screenshot; non-stretching labels did not help. Do not trust a layout theory without a screenshot of the next version.
3. **Rate 1,000,000 for workbenches** (1.0.0) **[CORRECTED]**: a bigger rate gains nothing (the machine tick) and risks zero-length durations. 1000 is enough.
4. **Recreating the AudioSource only** **[PARTIAL]**: it recovers, but the root cause was putting the source on a separate GameObject. Attach to the plugin's own object.
5. **Building Clothing Size X from the 1.0.0 sources** **[REJECTED]**: strands stored items; keep the author's 1.0.4.
6. **A split of "Instant Crafting" into three mods** **[DONE]**: packing, water fill and fire lighting share one timer; the classifier by equipped item is what makes two mods coexist.
7. **"Menu" means the pause menu** **[CORRECTED]**: the game's only menu music is the title screen. In-game pause music had to be built, using `State.Paused`.
8. **Assuming a convention for a missing source** **[RULE]**: when a class is not in the supplied files, ask for it. Every wrong guess in this project came from a missing file.

---

# Part G. Releasing and delivering changes

### G1. Nexus description **[IN-GAME]**
Four sections in order: Description, Installation instructions, Main features, Requirements. Body in `[size=3][color=#D4D4D8]`. Game name "ORMOD: Directive Playtest". BepInEx link `[url=https://www.nexusmods.com/ormoddirective/mods/6]BepInEx 6 BE788[/url]`. A fixed footer follows (shout-out, Ko-fi, do-not-reupload). Close tags in reverse order (`[/color][/size][/b]`).

### G2. Steam Workshop **[ASSUMED]**
The game has no Workshop; the developer would have to enable it. Placeholders (`REPLACE_WITH_GAME_APP_ID`, `REPLACE_WITH_LOADER_LINK`) mark what is missing. The loader copies subscribed items into `BepInEx\plugins\HeecheeWorkshop\<guid>\` and **removes that folder on unsubscribe**; Extra Music's music folder would be deleted, so users must back it up.

### G3. Checksums and zips **[TESTED]**
`CHECKSUMS.sha256` per project, regenerated at the end. After zipping, extract and run `sha256sum -c` against the extracted copy. (A stale preview image was once found in a zip this way.)

### G4. Released projects are never re-packed **[RULE]**
Deliver only changed files and a patch. Keep a baseline copy before editing so the diff is exact.

### G5. Verify a patch three ways **[TESTED]**
`patch --dry-run`; apply to the previous tree and `diff -r` with the new tree; `git apply --check` in a scratch repo. Generate patches with `a/` and `b/` directory prefixes and no extra flags in the header line.

### G6. Patches fail where the user's files differ **[IN-GAME]**
The README was edited locally; the whole patch failed on it. Provide a patch without the README plus the README edits as text, or a patch made against the user's own uploaded file.

### G7. Tests in a separate patch **[RULE]**
When another agent has changed the test files, a combined patch fails. Ship `..._tests.patch` separately.

### G8. Sandbox habits **[RULE]**
The working directory of the build environment can be wiped between turns. Only the output folder persists: keep deliverables and baselines there, and reinstall tools (PowerShell 7 from GitHub) when a tool is gone. The shell is POSIX `sh`, so `<(...)` process substitution does not work.

### G9. A patch made from LF files meets CRLF working files **[IN-GAME]**
The author's Windows git keeps LF in the index and CRLF in many working files. A patch with LF lines fails `git apply` on a plain Linux git (context mismatch) but applies with `core.autocrlf=true`, which is what the author's machine uses. **Check a patch the way it will be used:** on a copy of the real repository, `git -c core.autocrlf=true apply --check patch`; and tell the user that with autocrlf off they add `--ignore-whitespace`.

### G10. Ask for the repository copy, `.git` included **[IN-GAME]**
A zip of the project folder with its `.git` shows the real state: the commit history, uncommitted changes, stray files, and which earlier patches were never applied. It showed that the tests patches of 1.4.0 to 1.4.2 had not been applied (the test suite no longer compiled against the newer window), and that another agent's commits existed. Patches built on a reconstructed baseline are guesses; patches built on the real files can be proven.

### G11. Deliver patches as one bundle, grouped by mod **[RULE]**
All patch files of an answer go into **one zip**, one subfolder per mod (also one for the knowledge base and one for the standards), each with its `patches/` and a `changed_files/` copy, plus a README and an apply script. Never spread one change set over several messages or days: the user applies them together, and a half-delivered set leaves the repository in a state nobody tested. Verify the bundle by extracting it and running the apply script in check mode against copies of the real repositories.

### G12. An apply script must never stop on a missing earlier version **[IN-GAME report]**
The bundle's single all-or-nothing script stopped when the standards copies were not at the version its patch expected, so nothing was applied. **Rules:** one `apply.ps1` per mod and one `apply-all.ps1` that runs them for the repositories that exist; patch sets by starting version (`A_from_<newest>`, `B_from_<older>`), first set that fits wins; a patch that is already applied (the `--reverse` check passes) counts as done; a missing repository, an unknown version or an edited file is reported and skipped and never stops the others; a summary table at the end. In Windows PowerShell 5.1, a native command that writes to stderr under `$ErrorActionPreference = 'Stop'` raises an error even for harmless messages, so run `git` with `Continue` and test `$LASTEXITCODE`. The 5.1 behaviour could not be tested on the build machine (PowerShell 7 only): state that.

### G13. Unsigned scripts from a downloaded zip are blocked by the execution policy **[IN-GAME report]**
**Diagnostic signature:** `File ...\apply.ps1 cannot be loaded. The file ... is not digitally signed. You cannot run this script on the current system.` (`PSSecurityException`, `UnauthorizedAccess`). **Cause:** Windows PowerShell's default policy (RemoteSigned) refuses unsigned scripts that carry the Internet-zone mark a downloaded zip leaves on its files. **Fix delivered:** a `.cmd` launcher next to every script that runs it with `powershell -NoProfile -ExecutionPolicy Bypass -File "%~dp0<script>.ps1" %*` (policy bypassed for that one process only; a group policy can still forbid it); alternatives in the README: `Get-ChildItem -Recurse . | Unblock-File`, or the same command by hand. The `.cmd` files could not be run on the build machine (Linux): state that.

---

# Part H. Open questions

1. **Does the input blocker work in the game?** Needs a run: the log line (`17 of 17 Input readers patched`), then mouse look, clicks and keys with the window open. If the camera still turns, the camera script is needed (it may read the mouse some other way than `Input`).
2. **Does the in-game settings screen keep `State.Paused`?** Needed for the pause-menu music; test plan item.
3. **After an audio device change, resume the game's own music, too?** A small addition to the same handler; not built.
4. **Does a dedicated server apply the production rates through the same settings object?** The code suggests so.
5. **Coal and branches as harvestables** are not named in the supplied code; they are covered only if the game implements them as ore or bush.
6. **Unpack hold time** is prefab data (`_interactTime`); making unpacking instant needs a `WorkbenchUnpack` check after the interact start.

---

# Part I. Process rules

Flat rules, each from a mistake that cost real time in this project (the style is borrowed from the Windrose SDK notes' "cook once, edit once").

### I1. Snapshot a baseline before every edit
Copy the project before changing it, then diff against the copy. A patch made against a baseline you only remember fails on the user's machine. The edited working copy becomes the next baseline.

### I2. Never rebuild a released project from older sources
Clothing Size X: rebuilding from the 1.0.0 sources would have changed stored layouts and stranded players' items. When the author's current source is not in the conversation, ask for it.

### I3. Verify by script, then verify again after the last edit
Every delivery ends with: validator, compile check, logic tests, checksum regeneration, zip, **extract the zip and check its checksums**, patch applied to the previous tree and compared with the new tree. The last two steps caught a stale image and would catch a stale file. Re-run the whole list after *any* late edit, even a documentation edit (checksums change).

### I4. Run new tests against the old code
A test that has never failed has proven nothing. After a bug fix, run the new test against the unfixed sources and see the exact reported failure.

### I5. One change, one explanation, one number
Bump the version once per change set; say in one sentence what changed; keep a status entry per version. A multi-purpose release is hard to bisect when a player reports a problem.

### I6. A theory is not a fix until the next screenshot or log says so
The window-height story: an explanation from one screenshot was shipped as a fix, failed, and was replaced by a measured solution. Label the delivery "untested in the game" and ask for the next screenshot.

### I7. Do not touch what was not asked
Extra toggles, saved settings and refactors are flagged in the README as additions or left out. Unrelated dead code is mentioned, not deleted.

### I8. Ask for the missing file
Every wrong guess in Part F had a missing source file behind it. The cheapest step in the whole process is asking for the file.

### I9. After a confirmed finding, write it down
New knowledge goes into this repository in the same change set as the code: a Notes entry (with a diagnostic signature), an Internals row, a Tutorial snippet if the code teaches something new, and a changelog line. See `UPDATING.md`.

### I10. Prove a patch on a copy of the user's real repository
Apply it there with the user's own settings (`-c core.autocrlf=true`), compare the result with the tree you tested, and run **their** validator and tests in that copy. Do not rely on a tree you rebuilt from memory.

### I11. Check that the user's tests match the user's code
If the test suite fails to compile after earlier patches, the tests patches were probably not applied. Include the catch-up in the next tests patch, merged with any tests another agent added.

### I12. When asked "is this already in the code?", answer with a test
Write the test for the wanted behaviour first and run it against the current code. For the playlist request, the code already advanced to the next track, but the test showed three gaps (D13) that a code reading had missed. Report both: what already works and what the test found.

### I13. Keep the status words apart
Say for each deliverable, separately, whether it was *reviewed* (read), *compiled against stand-ins*, *tests run* (with the count) and *run in the game* (reported by the user). A review is never reported as a test run, and "done" is never used without the real game assemblies: write "not built against real assemblies". This is part of the operator prompt (`AGENTS.md`, standards section 16).

### I14. A crash log proves where, not who
Read what the log shows and what it cannot show, write both down, and add the measurement that separates the candidates before changing code. Ship the measurement and the experiment together, so one run decides.

### I15. Run the delivery the way the user will run it
The first bundle was only tested with the script run directly under PowerShell 7 on Linux, so the execution policy, the Windows PowerShell 5.1 stderr behaviour and the zone mark were never exercised. List what the real route adds (the Windows entry point, the shell version, a downloaded file) and either test it or say plainly that it was not tested.

---

# Part J. Added equipment and project coverage

### J1. New equipment has separate registration paths **[TESTED; solo runtime reported]**
`Heechee_ArmorX` showed that adding a spawnable item is not one operation. The postfix after
`ServerEntitySerializer.Initialize` clones vanilla entity prefabs into the mutable prefab lookup.
`PlayerClothesManager.Initialize` is a separate path: it needs an ID-to-visual entry in each
manager that can render the item. Item database loot tables are another path and are deliberately
not changed by the current clone-based mod.

**Diagnostic signature:** an admin spawn succeeds but the item has no equipped visual, or a remote
peer cannot resolve the item ID. **Rule:** test entity lookup, inventory, local visuals, remote
visuals, save/reload and loot-table behavior as separate milestones. A local spawn/equip result
does not prove multiplayer compatibility.

### J2. Clone continuous modifiers; preserve structural equipment data **[TESTED]**
ArmorX scales clothing protection/temperature fields and the backpack's movement, ergonomics and
carry-capacity fields from a configured multiplier. It preserves storage dimensions, segmented
container volume and hotbar slots. The size mods are the contrasting case: they intentionally
replace container geometry through a planner. **Rule:** classify each field as continuous or
structural before scaling it; never multiply a `Vector2`, segment layout or slot count merely
because a balance multiplier exists.

### J3. Runtime clone registration must be repeat-safe **[TESTED]**
The registry carries stable base IDs, new IDs, display names and a legacy alias. Registration
checks for existing IDs and logs missing base prefabs or visual entries. The clone remains inactive
as a template until the game's entity-handling path instantiates it. **Rule:** patch after the
lookup is built, avoid duplicate dictionary keys, and make the operation safe if initialization
runs again during a scene change.

### J4. `Heechee_StorageSizeX` is not evidence of a mod **[IN-GAME workspace inspection]**
The project directory contains only `AGENTS.md`, `CLAUDE.md`, standards/directive backups and the
directive check script. There is no README, `.csproj`, `src`, `tests`, reference source or build
output. **Rule:** record the project as an incomplete placeholder and do not invent a storage-size
implementation or promote it into the supported-mod list until source and tests exist.
