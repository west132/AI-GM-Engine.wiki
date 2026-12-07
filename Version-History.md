<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Version History</h1>
<p>Every version, oldest first, with what changed and why. Dates are 2026. The full technical changelog from v5.3 on is in <a href="https://github.com/west132/AI-GM-Engine/blob/main/CHANGELOG_NEW_ENGINE.md"><code>CHANGELOG_NEW_ENGINE.md</code></a>.</p>
<p>Version numbers: <strong>vX</strong> = structural change, <strong>vX.Y</strong> = rule fix, <strong>vX.Y.Z</strong> = wording only. A version is only bumped after a test run, so a version can collect several fixes before its number changes.</p>
<hr>
<h2>v1: the first NEW ENGINE</h2>

Version | Date | What changed | Why
-- | -- | -- | --
v1.0 | Sept 23 | Rebuilt from GAME_RULES v8.0.2 | Move to Claude and a clean restart
v1.1 | Sept | A save that is due gets made at once | The GM asked before saving
v1.2 | Sept | Item points spendable anywhere, any time | They had been tied to shops and channels
v1.3 | Sept | One roll per exchange for the player's side; no invented combat systems; version in file names | Skyrim: Torvald died from double rolls and made-up combat rules

</body></html><!--EndFragment-->
</body>
</html># Version History

Every version, oldest first, with what changed and why. Dates are 2026. The full technical changelog from v5.3 on is in [`[CHANGELOG_NEW_ENGINE.md](https://github.com/west132/AI-GM-Engine/blob/main/CHANGELOG_NEW_ENGINE.md)`](https://github.com/west132/AI-GM-Engine/blob/main/CHANGELOG_NEW_ENGINE.md).

Version numbers: **vX** = structural change, **vX.Y** = rule fix, **vX.Y.Z** = wording only. A version is only bumped after a test run, so a version can collect several fixes before its number changes.

---

## v1: the first NEW ENGINE

| Version | Date | What changed | Why |
|---|---|---|---|
| v1.0 | Sept 23 | Rebuilt from GAME_RULES v8.0.2 | Move to Claude and a clean restart |
| v1.1 | Sept | A save that is due gets made at once | The GM asked before saving |
| v1.2 | Sept | Item points spendable anywhere, any time | They had been tied to shops and channels |
| v1.3 | Sept | One roll per exchange for the player's side; no invented combat systems; version in file names | Skyrim: Torvald died from double rolls and made-up combat rules |

## v2: hit points and the long Skyrim test

| Version | Date | What changed | Why |
|---|---|---|---|
| v2.0 | Sept 23–24 | HP and MP core in every campaign: damage dice, soak, lasting injuries, helper `vitals` / `harm` / `heal` / `cast` | Combat had no clear harm model |
| v2.1 | Sept | Hidden notes in plain text | Encoding cost tokens |
| v2.2 | Sept | Provisional facts; `background_id` | Generated details were changing after use |
| v2.3 | Sept | An item-point purchase needs a believable in-world source, decided before narration | Items appeared from nowhere |
| v2.4 | Sept | Capsule survival rule, one home per injury, `validate --against` | Skyrim Test 1 round-60 audit: saves were losing records |
| v2.5 | Sept 25 | Short orders carried out in full, GM-error repair, attack budget, companion record, helper merges saves from GM-Δ | Skyrim Test 1: missed companion XP, a confession put in the PC's mouth, missed saves |
| v2.7 | Sept 28 | Open-question dice in four degrees; save capsules built by the helper | NPC answers were guessed |
| v2.8 | Sept 28 | Simple actions skip checks | Too many rolls for nothing |
| v2.10 | Sept 28 | Caps on ± modifiers and likelihood; NO, AND kept in proportion; odds shown before risky rolls; random events picked before looking at the PC | Skyrim: the GM was too harsh, and modifiers stacked without limit |

## v3: the AI_RULES split

| Version | Date | What changed | Why |
|---|---|---|---|
| v3.0 | Sept 30 | AI-specific patches moved to **AI_RULES**; `fighting_style` field; bandit morale; pacing fixes | Skyrim: fights ignored orders, open-question dice overused, dragons came too fast |
| v3.1 | Oct 1 | Remaining AI material moved out of the engine | Keep the engine to game rules only |

## v4: executable spec

| Version | Date | What changed | Why |
|---|---|---|---|
| v4.0 | Oct 1 | Every section rewritten as executable spec (108 → 75 KB); save mark in the round header | Saves stopped after round 10; prose rules were read loosely |
| v4.1 | Oct 1 | Every mystery needs ≥3 routes; numbered options when stuck | Ashfall: 3 in-game days without a real clue |
| v4.2 | Oct 1 | GM defaults to neutral, decides the obvious without rolling, world ordinary instead of hostile | Harsh-GM bias |
| v4.3 | Oct 4 | World check every 20 rounds; blocked actors re-plan; off-screen moves carry dates; fixers offer work on their own; new NPCs can roll a difficult temper | Ashfall Hunter: a key NPC went silent for ~50 rounds |
| v4.4 | Oct 4–5 | Save cadence fix; Simplified Chinese glossary; every plan carries a due; duplicate rules cut; compact capsule | Manual saves shifted the save schedule; Chinese names drifted |

## v5: flow, delta saves, chapters

| Version | Date | What changed | Why |
|---|---|---|---|
| v5.0 | Oct 7 | Game loop reordered by moment; delta saves; full / lite output; 20-round audit at save time; no invented calendar months | Ashfall Hunter fresh run: XP frozen 60 rounds, due items missed |
| v5.1 | Oct 9 | Multi-thread mystery design added to BACKGROUND_TEMPLATE; four backgrounds reworked | Mysteries were too thin |
| v5.2 | Oct 12–13 | Story spine and storylines in backgrounds; `bond` field; relationship rules rewritten | Backgrounds felt boneless; relationships felt like business |
| v5.3 | Oct 16 | **Chapter rebase**; helper `flatten` | SCP Chapter 1: long campaigns bloat saves |
| v5.4 | Oct 21 | GM-Δ worked examples; helper readable-loss check; migration moved to the CHANGELOG; the list of retired records shown before a chapter rebase | SCP Chapter 2 and TWWH: whole records overwritten, credit lists lost |

## v6: zone stability

| Version | Date | What changed | Why |
|---|---|---|---|
| v6.0 | Oct 23 | **Zone stability**: surface, undercurrent, nerve; encounters by location danger; pressures move zones | Random encounters and skill limits never fired; the GM avoided fights |
| v6.0 update | Oct 26 | Item points redesigned (pool by social rank, refill on good rest); pressure clocks merged into stability; encoding, romance block and round-80 reminder dropped | The set was too big; item points had drifted from their purpose |
| v6.0 update | Oct 27 | Prices follow an economy model; helper `dues`; how NPC plans read their zone | TWWH: illogical prices; NPCs not acting off-screen |
| v6.0 update | Oct 29 | Modules on by default; legacy sweep; AI_RULES cut from 10.8 to 3.8 KB | Clear out what never worked |
| v6.1 | Oct 30 | Full GM-Δ record back in every turn; full AI_RULES restored | AC Syndicate: the cut removed guards, and a hidden GM-Δ let the GM quietly do nothing |
| v6.2 | Nov 4 | Full rule audit: wording and wiring fixed, one rule in one place, helper lists event-triggered dues | AC restart: unclear first scene, dues that never fired, NPCs pitying enemies |
| v6.3 | Nov 10 | **JOIN AIM**: an NPC who joins the PC keeps, adopts or has no goal depending on their own want and ties; an NPC's own want or fear counts first in answers; a character trait sets what an NPC tries, never whether it works | The Sheet Anchor: an ally lost his own aim and became the PC's sidekick |
| v6.4 | Nov 30 | **Battles** module (mass_battle, on by default): units have a role, a T1–T4 tier, a source (levy, standing, hired, sworn) and a condition; four phases over up to three fronts; ForceMod (the force tier gap) in ToolMod's place, no headcount maths. Realms get population and civil tiers that set army sizes. AI_RULES: never size an army to make a fight harder, fairer or more dramatic | CK3 Britain 867: when the PC went to Ireland the armies there grew huge; all army types were the same |
| v6.5 | Dec 2 | **Player input**: "go on" / "continue" accepts the GM's open suggestions, cost and risk as shown; a direct order is carried out with physical detail only, and the PC says or does nothing the player didn't; after an order, time runs only as far as the order covers | CK3 London run: the GM added to the player's words and pushed actions further than ordered, without asking back |
| v6.5 | Dec 2 | Skill growth: the Difficulty route counts from 13 (was 15); up to 3 evidence credits per skill per growth period (was 1). Made before any v6.5 run, so the version stayed | Skills never reached their tier limits |