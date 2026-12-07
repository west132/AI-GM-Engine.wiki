# History

The project in eras, oldest first. Exact changes per version are on [[Version History](https://claude.ai/chat/Version-History)](Version-History).

---

## Before NEW ENGINE: GAME_RULES (up to v8.0.2)

The engine began as **GAME_RULES**, written with ChatGPT. It went through many versions (v3.4 to v7.16, then v8.0.2) and had most of the early ideas: a GM-first rule set, save and background templates, and a maths helper (`engine_math` v8).

A lot of it was patches. Each time the AI misbehaved, a rule was added to stop it. Over time the set got heavy and mixed two kinds of rules: rules about the game, and rules about one particular AI's bad habits.

## v1: the move to Claude (Sept 23, 2026)

GAME_RULES v8.0.2 was rebuilt as **NEW ENGINE v1.0**, starting the version count again from 1.

Before release, a 10-round test found an inverted difficulty sign, a 4-band difficulty table where a 1–20 scale was meant, skill ceilings that stranded characters, and clocks with no pacing. All were fixed before v1.0.

The first real game was Skyrim. The character, Torvald, died in Bleak Falls Barrow at round 25. The death mostly came from GM errors, not bad luck: combat used two rolls where one was meant, decision stops were skipped, and the GM made up its own combat subsystems. v1.1 to v1.3 fixed those.

## v2: hit points and the long Skyrim test (Sept 23–28)

v2.0 made HP and MP part of every campaign: damage dice, armour soak, lasting injuries and healing, all worked out by the helper.

Then came the longest single test: **Skyrim Test 1, 156 rounds in one chat**. An audit at round 60 found that the save capsule was quietly losing records between saves: witnesses, beliefs and quest states just vanished. v2.4 and v2.5 added the capsule survival rule, carrying out short orders, GM-error repair and the attack budget.

Later v2 versions added the open-question dice (YES, AND / NO, BUT), let simple actions skip checks, and capped modifiers so rolls could not keep getting harder.

## v3: rules for the game, rules for the AI (Sept 30)

v3.0 made a key split. Every rule that only existed because a particular AI misbehaved moved out of the engine into its own file, **AI_RULES**. The engine kept only game rules.

The idea: the engine is how the game works; AI_RULES is how to keep an AI GM honest while running it.

## v4: an executable spec (Oct 1–5)

v4.0 rewrote every section as an **executable spec**: short rule lines for an AI to carry out, not prose for a human to read. The file went from 108 KB to 75 KB.

v4.1 to v4.4 came out of the Ashfall games:
- every mystery needs at least 3 routes to solve it
- the GM stopped leaning harsh
- off-screen NPCs got real plans with due times
- fixers and employers now offer jobs on their own
- Simplified Chinese play got a fixed glossary so names stay the same

The 197-round Ashfall Hunter run showed what happens without these: a key NPC went silent for about 50 rounds, and the story ran out of pressure after round 100.

## v5: flow, delta saves, chapters (Oct 7–21)

A fresh Ashfall Hunter run found flow bugs. Paid jobs never became quests, so XP stayed frozen for 60 rounds. Time was handled after the hook step, so things that came due were missed.

v5.0 reordered the game loop by moment: accepting work, something resolving, time passing, closing a round. It also added:
- **delta saves**: a save holds only what changed since Round 0
- **full / lite** output, to save tokens
- dates kept relative to the start, never invented calendar months

v5.1 and v5.2 improved how backgrounds are written: multi-thread mysteries, a story spine, and the bond field for relationships.

v5.3 added **chapters**. Long campaigns become a new background built from the last chapter's final state, so saves don't grow forever.

## v6: zone stability (Oct 23 – Dec 2)

By v5.4, some parts of the engine had never fired in play. Random encounters and skill tier limits had never come up, and the GM had started avoiding fights.

v6.0 brought in **zone stability**. Each place has a **surface** (how calm it looks, from −3 to +3) and an **undercurrent** (what is hidden underneath). Each person has **nerve**. World pressures move these values, and encounters follow how dangerous a place really is.

Item points were redesigned, prices started following a real-world economy model, and old features that didn't work were dropped: save encoding, the romance block, the round-80 reminder.

v6.0 went through several trims. One cut AI_RULES from 10.8 KB to 3.8 KB, which went too far. v6.1 restored the full AI_RULES and put the whole GM-Δ record back in every turn. v6.2 was a full audit of wording and wiring. v6.3 made NPCs who join the player keep their own goals instead of becoming the player's sidekick.

The CK3 Britain 867 games led to the last two versions. In the first run, the armies in Ireland grew huge when the player arrived, and every army type was the same. v6.4 added **battles**: units with roles, T1–T4 tiers and sources (levies, standing troops, hired, sworn), and realms whose population and civil tiers decide how big an army can be.

The London run on v6.4 showed a different problem: the GM kept adding to the player's words and pushing actions further than ordered. v6.5 made the player's input exact: "go on" accepts the GM's suggestions, and a direct order is carried out as said, nothing more. Skills were also made to grow faster. The Witcher: Griffin Graduate run, past 120 rounds on v6.5, shows v6.5 works.

## What stayed the same

Through every version, three ideas stayed on top of everything else:

- **The world doesn't revolve around the player.**
- **Cause comes first.**
- **Narration can't change the state.**

Any rule that goes against these loses.