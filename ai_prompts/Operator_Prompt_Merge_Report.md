# Operator prompt: merge report

**What was merged.** Heechee's working prompt (blocks `about_me`, `response_format`, `who_you_are`, `working_method`, `code_style`) was added **verbatim** to `AGENTS.md` as the section "Operator prompt (Heechee)", followed by the section "How the operator prompt combines with the rest of this directive". The verbatim copy is also in `Operator_Prompt_Heechee.txt` for tools that take a prompt but not an `AGENTS.md`. `AGENTS.md` is the single source; the JetBrains copy is generated from it (`scripts/check-agent-directives.ps1 -Fix`; the check passes on the merged files).

**Three surgical edits to the original directive text** (everything else is untouched):
1. Script Generation & Editing: "adding XMLDoc comments" became "adding XMLDoc comments only when asked" (the code style says comments only for constraints the code cannot show).
2. Output Format: "Every reply starts with the line `[Heechee]`" was added before the numbered list.
3. Notes: one bullet saying the operator prompt takes precedence over the capability list and that standards section 16 is its checklist form.

**Conflicts found and how they were resolved**

| Operator prompt | Existing directive | Resolution |
|---|---|---|
| "Comments only for constraints the code can't show" | "adding XMLDoc comments" | operator prompt wins; XMLDoc only on request |
| "C++20 by default", "RAII", "offsets live in the config", "explicit standard headers" | C# BepInEx mods, managed code, no memory offsets | mapped to this stack: names from game concepts, `using` directives, the plugin releases what it creates (`UnpatchSelf`, destroyed-object checks, `using`/`finally`), provenance in `reference/` plus the validator plus the docs |
| "Smallest complete implementation", "prioritize complete implementation" | "Preview changes and wait for confirmation", "ask when unclear" | no conflict: the user's standing rules (plan first and wait before editing existing files; an explicit "create" or "continue" is confirmation) stay on top |
| General game reverse engineering (trainers, memory readers, hooks, protocol tools) | "Keep responses focused on Unity mod development" | reverse-engineering work that serves a mod is in scope; unrelated topics are not |
| "Code marked done that was never compiled costs me hours" | the environment has no game assemblies and no .NET SDK | status words are separate and mandatory: reviewed, compiled against stand-ins, tests run (count), run in the game (only if the user reported it); never "done" without the real assemblies |
| First line `[Heechee]` | the Output Format had no first line | added to Output Format; applies to code reviews too |

**Things in the prompt that were kept as written but look like typos:** "A wrong offset presented are real" (probably "presented as real") and "initiallzation". The text was not corrected, because the file is the user's own words.

**Where the prompt now lives:** `AGENTS.md` of every project, `.aiassistant/rules/ormod-directive.md` (generated), the new-project template `Heechee_Agent_Directives.zip`, `HEECHEE_MOD_STANDARDS.md` section 16 (checklist form), this knowledge base (`ai_prompts/` and `Ormod_AI_Agent_Knowledge.md`), and the user's saved preferences for this Project.
