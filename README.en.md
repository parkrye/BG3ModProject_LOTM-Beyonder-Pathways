# LotM - Beyonder Pathways

<!-- langbar -->
[한국어](README.md) · **English** · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Español (Latinoamérica)](README.es-419.md) · [Português (Brasil)](README.pt-BR.md) · [Deutsch](README.de.md) · [Français](README.fr.md)
<!-- /langbar -->

**Nexus Mods**: https://www.nexusmods.com/baldursgate3/mods/27466 · **Issues**: [BG3ModProject_LOTM-Beyonder-Pathways/issues](https://github.com/parkrye/BG3ModProject_LOTM-Beyonder-Pathways/issues/new/choose) · **Discussions**: [BG3ModProject_LOTM-Beyonder-Pathways/discussions](https://github.com/parkrye/BG3ModProject_LOTM-Beyonder-Pathways/discussions)

> **Unofficial fan mod.** Not affiliated with the rights holders of 诡秘之主 (*Lord of the Mysteries*, author 爱潜水的乌贼, China Literature). Distributed free and non-commercially (a description of how it is shared, not a license condition).

Adds the 22 Beyonder Pathways of *Lord of the Mysteries* to Baldur's Gate 3. Any class can brew and drink a potion to become a Beyonder and climb from Sequence 9 to 3.

- Potions: formula + main ingredient (or Beyonder Characteristic) + supplementary ingredient → brew in the alchemy screen → drink
- Advancing: digest your current potion (long rests, using pathway abilities), then drink the next sequence's potion
- Spirituality (ability resource), sanity and madness, pathway body changes, books across the world (rules explained in-world)
- Vanilla Beyonder enemies: 15 bosses are fixed Beyonders. In faction groups the leader (highest level) is always a Beyonder and 10% of the other members are (fixed per enemy). Leaders level 17+ go up to Sequence 4
- Six ingredient shops: Emerald Grove entrance trader and Myconid Colony alchemist (Sequences 9–8), Last Light Inn Harper quartermaster and Araj at Moonrise Towers (7–6), Danthelon's Dancing Axe and Sorcerous Sundries (5–3) sell main and supplementary ingredients (formulas are not sold)
- Defeated Beyonders leave a Beyonder Characteristic; cast Speak with Dead on the corpse to learn that sequence's formula
- Ability growth: every pathway ability grows a little each level (damage +1 per 2 levels) and a lot each new sequence (extra damage, +1 turn duration, +1 save DC). A '↑' in a tooltip means the value rises from its starting value
- Mystic Workshop: Savant-pathway Artisans (Sequence 6) receive a Mystic Workshop Box (the Act 2 Harper quartermaster also sells it). Put ingredients and a base item inside and use Run Workshop to craft one matching recipe (charm, ritual material, pathway gear or Sealed Artifact); leftover materials stay
- **Wiki**: [English](wiki/en/Home.md) and 9 other languages — pathways, sequences, ingredients and shops, abilities, Beyonder enemies, Sealed Artifact and document locations (**spoilers**)

## Spoiler warning
Pathway and sequence names, potion ingredients, Sealed Artifacts and book texts come straight from the novel. If you are still reading it, the names of high sequences (5–3) and the `wiki/` pages contain late-story content. Some vanilla bosses carry Beyonder Characteristics, so parts of Baldur's Gate 3's story are revealed too.

## Requirements
- **Single-player.** Multiplayer is untested.

| Type | Name | Why |
|---|---|---|
| Required | [BG3 Script Extender](https://github.com/Norbyte/bg3se) v20+ | Core rules: potion effects (granting abilities), madness, paying ability costs with HP or sanity |
| Required | [ImprovedUI](https://www.nexusmods.com/baldursgate3/mods/366) (for Patch 8, a supporting version or fork) | Mod icons such as background icons in character creation. Without it they show as blank |
| Compatible (optional) | UnlockLevelCurve - Level 13-20 | Reach the recommended levels (14/17/20) for high Sequences (5/4/3) |

- UnlockLevelCurve is not a dependency. Every sequence can be drunk without it, but drinking below the recommended level raises the risk of losing control. Load order when used together: UnlockLevelCurve → this mod.

### Without Script Extender
The game starts, but most of the mod does not work.
- Drinking a potion grants no abilities (you do not become a Beyonder)
- Background sub-choice menus (Profession of Faith, Awakening, Joining a Gathering, etc.) do not appear
- No paying costs with HP or sanity when Spirituality runs out — the Spirituality cost is only shown and deducted, and you cannot cast without enough
- Summons do not reserve Spirituality
- The Mystic Workshop Box cannot run (no workshop crafting)
- Long-term madness only adds one fixed stage; no stage increases or permanent madness
- Books are not placed in the world (traders only)
- Vanilla enemies do not become Beyonders, and Speak with Dead does not reveal formulas

## Installation
- **Mod manager (recommended)**: get it from the in-game mod manager (mod.io) or BG3 Mod Manager and enable it.
- **Manual**: put `LotM_BeyonderPathways.pak` in `%LOCALAPPDATA%\Larian Studios\Baldur's Gate 3\Mods` and enable it in a mod manager.
- Starting a new game is recommended.

## Uninstalling · save compatibility
- Removing the mod mid-playthrough can break saves that still hold this mod's abilities, statuses or items, or make them hang while loading. Only remove it for new games.
- If the mod folder name (`MOD_FOLDER`) changes, the mod UUID changes and **older saves stop working.** It changed from `SeerPathway` to `LotM_BeyonderPathways` in this version, so saves from old test builds cannot be used.
- Quit the game through the menu's Quit Game. Force-closing it can make the main menu hang or disable mods on the next launch.

## Languages
- In-game text: Korean (original), English, Simplified Chinese, Traditional Chinese, Russian, Spanish, Latin American Spanish, Brazilian Portuguese, German, French. Translations from the original were made with AI and checked against BG3's official terms, but not reviewed by native speakers.
- Other BG3 languages (Italian, Polish, Japanese, Turkish, Ukrainian) show English. A missing line falls back to: that language → a close language (Latin American Spanish → Spanish, Traditional → Simplified) → English → Korean.
- Script Extender notifications use the same string files, so they follow added translations.

## UI overrides · conflicts with other mods
To add the "Beyonder Potions" category to the alchemy screen, this mod overrides 2 vanilla UI files entirely:
- `Public/Game/GUI/Library/CharacterSheetTemplates_k.xaml`
- `Mods/MainUI/GUI/Pages/AlchemyPanel_c.xaml`

With UI mods that change the same files (character sheet or alchemy screen overhauls), only the file of the mod later in the load order applies. If this mod is later, the other mod's changes to those screens disappear; if earlier, the "Beyonder Potions" category is hidden (potions can still be brewed from the "Potions" list). The UI files are built from the game version extracted at build time, so a game update that changes these screens may require extracting and building again.

## Known issues
- Several notifications at the same moment appear one by one, 4.5 seconds apart (avoids the game's notification box freezing).
- Without Script Extender you cannot get Sealed Artifact materials (Sequence 5 Characteristics). More sources for curios and Sealed Artifacts are planned.
- There is no in-game introduction (starting items or tutorial). This README and the books in the world serve as the guide.
- If the game crashes, please attach `%LOCALAPPDATA%\Larian Studios\Baldur's Gate 3\Script Extender\LotM_trace_prev.txt` (the mod's log right before the crash, written on the next launch) to your bug report. It only exists with Script Extender.

## Feedback · bug reports
- Bug reports, suggestions, translation fixes: [GitHub Issues](https://github.com/parkrye/BG3ModProject_LOTM-Beyonder-Pathways/issues/new/choose) — pick a form and it asks for what's needed
- Questions and open feedback: [GitHub Discussions](https://github.com/parkrye/BG3ModProject_LOTM-Beyonder-Pathways/discussions)
- If the game crashed, please attach `LotM_trace_prev.txt` (see Known issues).
- Comments on the Nexus page are welcome too.

Any language is fine. Everything is read when preparing the next version, and the decision and outcome are noted on the issue.
