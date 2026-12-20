# French Dictionary: quest data

French quest text bundled in this dictionary pack, in the same shape as
Dictionary-DE's QuestData: explicitly selected source-reference libraries
(`WordHunterWoW_QuestSources`), never merged into native quest buckets, plus
Native Classic bucket: 4425 records from pfQuest 104f35678ca39ab1fb78b655f815cc7016f5e0c8 `db/frFR/quests.lua` (18 Lua chunks; 176 excluded fields/records); Classic texts are seeded into the Forever bucket as an explicit compatibility fallback (no native Forever captures for this locale yet).

Reference libraries in this pack:

- `multilanguage-classic-master`: 5248 records from https://github.com/rubenzantingh/MultiLanguage@949eae38ce2764df383a40f272308fb5e2e6ffa8 `Database/Quests/frFR.lua` (21 Lua chunks)
- `multilanguage-tbc`: 6632 records from https://github.com/rubenzantingh/MultiLanguage@fe999319f2c9c4c3cdd1bc60c8ae711c079b175f `Database/Quests/frFR.lua` (27 Lua chunks)
- `multilanguage-retail`: 45090 records from https://github.com/rubenzantingh/MultiLanguage-fr@61e277b58e275faa10b14d836d7bfd4f41dbd466 `Database/Quests/quests.lua` (181 Lua chunks)
- `multilanguage-mop-classic`: 15961 records from https://github.com/rubenzantingh/MultiLanguage-fr@ec68bc41a009a7ce86f6904d5ea55bedcddff12d `Database/Quests/quests.lua` (64 Lua chunks)
- `multilanguage-wrath`: 9046 records from https://github.com/rubenzantingh/MultiLanguage-fr@4a57ee0ccbbc10f6f502ca0c3bac1fda32888545 `Database/quests.lua` (37 Lua chunks)
- `multilanguage-cata`: 13822 records from https://github.com/rubenzantingh/MultiLanguage-fr@c6b0f4db5ad1a42d7846a3a29b9d3f6ba986d22a `Database/Quests/quests.lua` (56 Lua chunks)

Objective text is `sourceObjective` (unverified source
field) unless the bundled Classic corpus corroborates the exact text.

Chunks are flavor/version guarded (Retail library only on Retail clients, TBC
only on 2.x, MoP Classic only on 5.x, Classic master on any non-Retail client),
hold at most 250 records, and load in the order listed in the `.toc` files.
Exact source revisions, SHA-256 hashes, record counts and exclusion lists are in
`source-manifest.json`. See `NOTICE` for licensing and provenance.
