# QuestWordHunter — Italian Dictionary

Learning Italian from quests is great until every second sentence sends you to a translator.

This is a ready-made Italian→English glossary built from real quest text, so the words you click already have a meaning waiting. **86,477 words.**

## Install

Unzip into the `Interface\AddOns\` folder of your game (`_retail_`, `_classic_era_` or `_forever_`) and restart the game.

You need:

- [QuestWordHunter](https://github.com/Ironship/WordHunterWoW) **1.22.6 or newer**
- Target language set to **Italian**

Words stay in the pack and are not copied into your saved data. Change any translation you like — your version wins, and **Reset to dictionary** brings this one back.

This dictionary is read only when its language is the one you are learning, so having several packs installed costs no memory for the others. QuestWordHunter loads it at login, or the moment you pick the language in its settings. A pack installed or updated while the game is running needs a restart to be noticed, and it needs QuestWordHunter 1.22.6 or newer: an older one never loads it.

## Good to know

These translations are machine-made. They will get you through a quest, but expect the odd word to be off — a name translated literally, or the wrong sense of a word that has several. Fix any of them as you go; your edit sticks.

**10,520 words were added on 2026-11-14** from Italian game text that quest dialogue does not contain: spell and aura descriptions, item descriptions, what NPCs say, quest objectives and achievement descriptions (the retail game's data tables). Names of items and spells were not taken. These glosses are machine translations too and have not been read through by hand.

**7,277 words were added on 2026-12-20** from a rebuilt corpus: the current MultiLanguage Italian Retail quest and entity text (Italian has no Classic-era client strings, so Retail is the only edition there is), tokenised the same way as the rest of the dictionary. Every word the corpus contains now has an entry, except source artifacts (run-together tokens from missing spaces in the scraped data) and English residue that leaked into the Italian files, which were left out on purpose. The 1,500 most frequent new words were read through and corrected in context; the rarer ones were glossed from dictionary lookups (Wiktionary, MUSE) and machine translation, in that order. In the same pass, 449 existing entries whose gloss was identical to the Italian word were audited: 14 were corrected and 350 were removed as English residue. 559 shipped cache-only entries that are not in the corpus at all were also removed, and 66 were kept and written into the curated source.

The [German pack](https://github.com/Ironship/WordHunterWoW-Dictionary-DE) is the one that has been checked by hand, word by word.

The pack also bundles a quest library (see QuestData/README.md): the MultiLanguage Retail Italian reference library (Italian has no Classic-era client strings), selectable in the quest browser. It never replaces the text your client actually shows.

## Other languages

There are packs for [French](https://github.com/Ironship/WordHunterWoW-Dictionary-FR), [Spanish](https://github.com/Ironship/WordHunterWoW-Dictionary-ES) and [Portuguese](https://github.com/Ironship/WordHunterWoW-Dictionary-PTBR) too.

Want English quest text beside the original as well? That is [English Quest Panel](https://github.com/Ironship/WordHunterWoW-ENPanel).

Retail 12.1, Classic Era and WoW Forever. GPL v3 — see `LICENSE`.

## Rebuild (maintainers)

Blizzard API keys in `Tools/keys.env`, then:

```
python Tools/fetch_quests.py
python Tools/build_wordlist.py
python Tools/translate_google.py
python Tools/build_dictionary_lua.py
```

Commit the generated `Data/DictionaryIT.lua`; do not commit `Data/cache/`.
