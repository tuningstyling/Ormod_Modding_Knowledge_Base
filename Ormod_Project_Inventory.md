# Ormod project inventory

This is the coverage map for the projects currently present under
`D:\Heechee\Git\Ormod-Directive`. Shared generated directive files, build output, copied binaries, and
duplicate patch-bundle copies are not treated as separate technical projects.

## Active mod projects

| Project | Current evidence | Reusable lesson | Knowledge-base location |
|---|---|---|---|
| `Heechee_AmmoCrateX` | Source, game-source references, capacity audit, validator | Mutate the shared ammo-crate table and the crate item's magazine value; use vanilla baselines and reapply after scene initialization | Tutorial 3; Notes C3 |
| `Heechee_ArmorX` | Source, AssetRipper/UABEA handoff, selected prefabs, buff catalog, runtime reports | New equipment needs separate prefab/entity registration, clothing-visual aliases, scalar-vs-structural data decisions, and peer compatibility | Tutorial 12; Notes J1-J4; Internals sections 2 and 6 |
| `Heechee_BagSizeX` | Source, geometry audits, inventory references, planner tests | Expand segmented geometry through the game's container-volume API; preserve topology, cap width, validate intersections, and protect orphans | Tutorial 4; Notes C1-C2 |
| `Heechee_ClothingSizeX` | Source, clothing geometry audit, planner tests | Filter by the game's misspelled `Catagory`, return new geometry, preserve order, and leave carry capacity/hotbar data alone | Tutorial 4; Notes C1-C2 |
| `Heechee_ExtraMusic` | Source, audio/player tests, playtest reports and crash analysis | Runtime Ogg loading, mixer routing, menu/world rotation, resilient shuffle, input blocking, Unity destroyed-object checks, and memory evidence | Tutorial 7-9 and 11; Notes D; Internals 5-8 |
| `Heechee_InstantCraftingX` | Source, timer references and split history | Find every reader of a timer before shortening it; keep recipe crafting separate from harvesting and workbenches | Tutorial 5; Notes C5-C7 |
| `Heechee_InstantHarvestingX` | Source, timer references and tests | Shared timers must be classified by equipped item; use `0.001`, not zero, when progress divides by the duration | Tutorial 5; Notes C6-C7 |
| `Heechee_InstantPacking` | Source, interaction references and tests | Packing is one branch of the shared pickup timer; unpacking is a separate interaction path and remains intentionally unchanged | Tutorial 5; Notes C7-C9 |
| `Heechee_InstantWorkbenches` | Sixteen workbench source references and tests | Change the shared powered/unpowered production rates once instead of patching sixteen producers; fuel burn is a different rule | Tutorial 6; Notes C8 |
| `Heechee_MagazineX` | Source, weapon references, serialized magazine data and tests | Scale from remembered vanilla `MaxAmmo`; converge prefab and instance values; use stable initialization hooks plus a periodic safety scan | Tutorial 3; Notes C4 |
| `Heechee_SlotGuard` | Source, inventory references and tests | Temporarily remove invalid storage tags for one refresh so one orphan cannot abort the whole UI; optionally drop it | Tutorial 4; Notes C1 |
| `Heechee_SortX` | Source, inventory references and planner tests | Plan moves without mutation, try deterministic fallbacks, and leave a container untouched when no complete placement exists | Tutorial 4; Notes C1 |
| `Heechee_WorkshopLoader` | Source-only file logic and compiled PowerShell/C# harness | Isolate file synchronization from Unity; validate manifest GUIDs, choose the highest version, respect manual/Nexus precedence, and delete only marked folders | Tutorial 10; Notes G2 and I |

## Shared and support projects

| Project | What it contributes |
|---|---|
| `Heechee_Mod_Standards` | Source of truth for layout, release hygiene, validation, patch bundles, agent directives, templates, and knowledge-base upkeep. Its standards are represented in `ai_prompts/` and `Ormod_AI_Agent_Knowledge.md`. |
| `Heechee_Standards` | A parallel/current standards tree with the same role; compare it before changing shared rules because both copies exist in the workspace. |
| `Heechee_Agent_Directives` | The standalone directive pack and adapter/check script; it contributes the repository-wide operator prompt and tool-loading rules already captured in `ai_prompts/`. |
| `Heechee_StorageSizeX` | Incomplete placeholder: only directive/standards backup files and no source, README, tests, or implementation were present. There is no supported StorageSizeX behavior to import. |

## Historical and delivery material

`Old Files-WIP` is archived work, not a current implementation. The three
`Ormod_Patch_Bundle_*` folders are delivery snapshots; their knowledge-base changes are already
represented by the current files and should not be counted again. `temp` contains a large
AssetRipper path inventory, useful as provenance but not explanatory knowledge. The root prompt
text files are source material for the directive copies, not additional game-mod findings.

## Cross-project conclusions

1. **Find the authoritative state owner first.** Item capacities may be read from tables,
   prefabs, instances, or server settings. A patch at only one layer produces mismatched UI and
   gameplay.
2. **Separate continuous and structural data.** ArmorX scales protection and bag movement/carry
   values but preserves grid geometry, segmented volumes, and hotbar slots. Size mods deliberately
   handle structural geometry through planners instead.
3. **Initialization order is part of the API.** Scene-owned databases and serializer lookups are
   rebuilt; apply changes after the relevant `Initialize` method and make registration repeat-safe.
4. **Visuals and spawnability are separate contracts.** An entity prefab can be spawnable while
   a player clothing manager still lacks a visual ID. Test inventory, local visuals, remote visuals,
   save/reload, and multiplayer independently.
5. **Keep uncertain claims visible.** ArmorX has solo spawn/equip/save evidence, but exact stat
   values and host/client behavior remain unverified. StorageSizeX has no implementation evidence.
