# Italian Dictionary: quest data

Italian quest text bundled in this dictionary pack, in the same shape as
Dictionary-DE's QuestData: explicitly selected source-reference libraries
(`WordHunterWoW_QuestSources`), never merged into native quest buckets, plus
No native Classic bucket for this locale (no pfQuest dataset exists for it); quest text comes from the reference libraries below.

Reference libraries in this pack:

- `multilanguage-retail`: 42896 records from https://github.com/rubenzantingh/MultiLanguage-it@f6560bc64ed8c71254e043a7163e4628a3633a46 `Database/Quests/quests.lua` (172 Lua chunks)

Wrath and Cataclysm reference libraries are not included yet (no verified
snapshots were bundled in this pass); the Retail library covers those quest IDs
with their current text. Objective text is `sourceObjective` (unverified source
field) unless the bundled Classic corpus corroborates the exact text.

Chunks are flavor/version guarded (Retail library only on Retail clients, TBC
only on 2.x, MoP Classic only on 5.x, Classic master on any non-Retail client),
hold at most 250 records, and load in the order listed in the `.toc` files.
Exact source revisions, SHA-256 hashes, record counts and exclusion lists are in
`source-manifest.json`. See `NOTICE` for licensing and provenance.
