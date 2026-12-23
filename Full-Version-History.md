# Version History

What changed in each version, newest first. 中文版在下方。

To bring an old save or background forward, use `CHANGELOG_NEW_ENGINE.md`; this page is only the history.

## NEW ENGINE

### v7 — 2026-12-07

- Every save runs the same pipeline: TRACE → build → AUDIT → persist/emit → validate → close. The AUDIT step runs on every save, checked against the previous save and the GM-Δ blocks.
- The save's material_history takes events only. Merging refuses clock, money, location, rolls or notes entries — those live in the player block or the world state.
- `merge --background` builds the whole save. The helper's `migrate` command turns a v6.5 save into the new sectioned layout, once.
- Every change the player would expect the save to show has a GM-Δ line, the player block too.
- Item points refill only by supplies, never by rest.
- A night's rest heals half of max HP (rounded down, minimum 1).

**2026-12-08 update**

- Quest levels and location danger bands come from the world's own threats, causes and opposition.
- In the backgrounds, every zone's top band sits 5 to 15 levels above the PC's starting level: quiet places +5, the worst place up to +15.

**2026-12-21 update**

- All backgrounds were redone. The engine files did not change.

### v6.5 — 2026-12-02

- Under §7 CONTINUE, saying "go on", "continue" or "go" makes the GM's open suggestions the player's order, at the cost and risk as shown.
- A direct order gets physical detail only, and a GM option the player picks binds exactly as the GM wrote it.
- After a direct order, time runs only as far as the order covers.

**2026-12-02 update — skill growth**

- A qualifying roll for skill growth counts from Difficulty 13 (was 15): a successful, materially distinct roll with the skill bound as exercised before the dice.
- The helper's `accrue` gives +1 evidence at Difficulty 13 and +2 at 17 (was 15 and 19), capped at 3 evidence credits per skill per growth period; the `--credited N` option gives 0 gain once a skill already holds 3 credits.

### v6.4 — 2026-11-30

- A Battles module (§E) covers forces too large to fight one by one — about 30 or more a side.
- Battles run in four phases — SCOUT, RANGE, CLASH, PURSUIT — over three fronts when both sides can fill them. Units carry roles: heavy foot, spear, heavy horse, light horse, missile, skirmish and siege.
- A unit's condition runs steady → shaken → broken; morale rules settle a shaken unit.
- ForceMod replaces ToolMod: your force tier minus the enemy's, from −3 to +3; a gap of 4 or more is certain.
- A realm is a zone holding a polity, with population, civil tier and holder, and battle forces come from their realm's tiers.
- Armies, garrisons and war-bands are never sized to make a fight harder, fairer or more dramatic — a force comes from its realm's tiers.

### v6.3 — 2026-11-10

- JOIN AIM: when an actor joins the PC's undertaking — companion, partner, hire or ally — it is weighed from the record before its first act: its own want, any clash with the PC's goal, and its recorded ties, never by default. The helper lists the JOIN AIM checks still open.
- A character line (TRAIT) sets what an actor tries, how it tries it, and its voice — never whether it works.

### v6.2 — 2026-11-04

- A blocked quest fires when its trigger is met, and due items fire on their trigger lines.
- The helper's `dues` lists blocked quests' triggers and unopened canon beats.
- A death draws no pity and no worse opinion of the PC, from the PC's own side or from bystanders.
- The world owes the player no content and holds none back.

### v6.1 — 2026-10-30

- A save is built from the previous save plus the GM-Δ blocks copied from the turns at save time.
- The GM-Δ block closes every round in the turn, in plain text.
- An NPC speaking to or asking the PC is answered in character, within what the PC knows, and play goes on.

### v6.0 — 2026-10-23

- Encounters trigger for each daypart the PC spends in a zone's surface, or on contact with its undercurrent; an active quest, job or travel never cancels the surface encounter roll.
- Zones carry stability as a surface layer (−3..+3) and a hidden undercurrent (none..−3); persons carry nerve (−3..+3).
- Skill evidence accrues into a single counter (once per skill per period) and keeps counting at the ceiling.
- The STATES block carries a lasting condition record, with its source: body or mind.
- chapter.end is one of the ending conditions.
- Owed benefits and a deal's terms and status are stored only in `rights_obligations`; the separate payoffs record is merged into it.

**2026-10-26 update**

- Item points are set by social rank and income: working adult 60, outcast 20, commoner 40, well-off 90, elite 120. They refill at +20% of max per good rest, never above max.
- Zone pressure works as a track: a pressure tied to a zone moves that zone and adds one mark to it each time it advances, with no counter of its own.
- The engine file carries player item points as {current, max, rank}.
- The separate romance rule was removed from the engine; attitude, bond and drives carry romance now.
- The encoding section (§8.1), the "unless the player asked for encoding" clause in §2.2, and the decode step were removed.

**2026-10-27 update**

- A price the background's price list doesn't give follows the background's economy model, priced by its value to the buyer; quest level sets no price.
- NPC plans carry an in_disorder marker, set once from the NPC's role and drives.
- The helper's overdue check reads "Day 1"-style due dates and flags overdue plans.

**2026-10-29 update**

- Modules are on by default, with endings and equipment tiers as core.
- All systems sit at open states unless the background says otherwise.
- AI_RULES no longer repeats anything the engine already says.

**2026-10-30 update**

- Every round ends with the whole GM-Δ block; hidden entries show as an id marked [hidden].
- The chain file since the previous save is delivered beside each save.
- Play never stops for confirmation during routine continuation.

### v5.4 — 2026-10-21

- The DROP list's player-known records are put before WRITE, one line each; any record the player contests is carried instead, and hidden records are never shown.
- The helper gains a function that works out which readable records were lost between one save and the next.

### v5.3 — 2026-10-16

- Chapters: when a background's chapter end is reached, or the player asks to extend after an ending, the next chapter becomes a new background whose first round starts from the ended chapter's final state; saves never stack across chapters.
- The helper gains a flatten command for that handover: it turns the background plus the final save into the whole world as one tree, with a checklist of every record marked open or closed.

### v5.2 — 2026-10-12

- A bond now states what the relationship with an actor actually is, where it matters — what they have been through together and what the other means to them; extras' ties stay practical.
- The background template shapes the material into storylines and a spine before the player and the opening are set.

### v5.1

- Existing backgrounds can be reworked without dice: the background template adds a no-dice rework path alongside picking a new background.

### v5.0 — 2026-10-07

- One apply step now carries re-planning, quest closing, payoffs and clocks together, with one change per changed record, applied exactly once.
- A quest settles in that same step when its objective is met, failed or abandoned: status, quest XP, payment and cuts are recorded together and its rights record is closed; a payment not made yet goes to pending payoffs with a due date.
- The player picks the save profile, full or lite, at the first round, and may switch it later.
- At saves on rounds 20, 40 and onward, the audit also lists open quests, deals, payoffs and suspicions.
- The background template carries a design-logic record, kept in §14 only: the mystery's rolled count and the picks made for the background, and which lenses — romance, combat, factions — are in play.

### v4.4 — 2026-10-04–05

- Saves keep their round cadence: the next save target is the next multiple of ten above the last saved round, and a requested save never moves that schedule.
- A plan must carry a next move plus a due — a time, or a named trigger; a plan without a due does not count.
- Names and terms come only from the save's glossary for the language being played, and are never re-translated.

### v4.3 — 2026-10-04

- Actors re-plan at once when a plan is blocked, fails or becomes obsolete, or when there is no live plan, working from their wants, fears, means and knowledge, and commit to a next move with a time or a trigger.
- A committed move set for a time goes ahead when that time passes, wherever the player is, and news of it reaches the player only through real in-world channels.
- Actors whose role routes work to the player — a fixer, guild, employer, patron or regular client — offer work as a routine, at a pace set by their role and background, weekly by default.
- A new actor who is not from the background is rolled for once at creation: on 2d10 of 17 or more, they are a difficult character.
- The 20-round actor audit adds a "no live plan" re-plan trigger inside AI_RULES.

### v4.2 — 2026-10-01

- A new relationship starts neutral, never cold, unless the meeting established otherwise.
- What any local would know is decided first; dice are rolled only where the outcome could honestly go either way.
- The world is ordinary, not hostile: difficulty comes from real opposition, never from scenery or staff.
- Before an open-question roll, the obvious answer is written down, and used when one exists.

### v4.1 — 2026-10-01

- A case tied to a quest must be solvable: at least 3 independent routes the player can reach.
- When the player is stuck — no reachable route left on an active quest, or they ask what they can do — the game lists the leads they actually know as numbered options.

### v4.0 — 2026-10-01

- Every section is rewritten as an executable spec in a fixed format — TRIGGER, STATE, STEPS, LIMITS and reference tags — with no reasons and no prose paragraphs; examples and guards stay in AI_RULES.
- The round header carries the `saved R<S> · save R<T>` target.

### v3.1 — 2026-10-01

- The round header now shows both the last saved round and the next save target: `saved R<S> · save R<T>`, where T = S + 10.

### v3.0 — 2026-09-30

- Execution order for carrying out intent: the player's current order first, then the plan, then the saved fighting style or routine, then the GM's least-exposed detail.
- The player owns spending MP, potions, scrolls and once-a-day powers. A combat habit the player states is saved into their fighting style at once and holds across fights and chats until the player changes it.
- Morale is settled, never rolled: setting norms first, self-preservation by default, and "cannot surrender" means running, not fighting to the death.
- In canon mode, canon actors follow their canon plans; the game fills gaps, and no story beat moves the player.
- Each pressure clock has its own pace.

### v2.11 (draft) — 2026-09-30

- The architecture is split — the engine stays model-general, and model-specific safeguards move into separate MODEL_PROFILE files; player starting preferences are separate from both.
- Combat gains a persistent intent hierarchy: no discretionary spending of limited resources without the player's authorisation, and combat stops only when existing orders or style no longer settle a real decision.
- Morale becomes setting- and state-first and non-random; each pressure clock owns its own pace; the helper adds exact pre-roll odds.

### v2.10

- Outside combat, a player-chosen roll that risks loss or worse, or has under ~40% odds, shows its odds and cost before the dice are rolled.
- Execution penalties total at most ±3.
- Likelihood for open questions is clamped to −3..+3, with at most two facts per column.
- Ambient incident causes are chosen from the pool before looking at the player, and never target the player's cargo or secrets.

### v2.9 — 2026-09-28

- §13.1 defines attitude as the actor's current disposition toward that person in plain words.
- Attitude changes only on a material relationship event.
- There are no numeric relationship scores.

### v2.8 — 2026-09-28

- Triage before the turn loop: the player's own ordinary, safe, certain action is simply done — no roll, gate or round spent on it.
- Filing rules: a record goes to the actor who holds it, or to the place where it is; if neither, it goes to material history.

### v2.7 — 2026-09-28

- Open questions replace the reaction table: a question is settled by the record, with the opposite-outcome test, or decided by one roll of 2d10 plus likelihood.
- Morale uses the same open-question method; influence feeds the answer, never replaces it.
- §2.2 has a fourth fixed format, the answer line.
- Repairing GM errors moved to §16.7.

### v2.6 — 2026-09-28

- Save merging never overwrites a record: a whole-record update appends a dated note instead, and records are stamped by round.
- The round header carries the `saved R<S>` marker.
- Late causes in a save come from the world before the evidence.

### v2.5

- Each exchange has an attack budget. Companions are recorded when they join, and grow in the same pass.
- The GM-Δ log records every change to a capsule record by field path, and the helper's merge builds every later capsule from the previous one.
- Orders are carried out with the least-exposed competent detail; any added risk is a decision.
- GM errors are repaired by replaying from the earliest affected round.
- The helper's check/harm gains a brief mode.

### v2.4

- Capsule survival: a continuity capsule is the previous one with the chain applied, and untouched records are copied word for word.
- Lasting injuries are saved with their injury, home and effect, and are checked for healing at growth boundaries.
- Credit is the other person's acts, never what the actor did for them.
- The helper gains a validate command, which checks a save against the previous save: every capsule id must be carried over or retired.

### v2.3

- Item points buy the coincidence, not an item from nothing: each spend commits to a plausible in-world source consistent with established facts.

### v2.2

- Detail generated for Round 0 is provisional until play relies on it, and may be revised for a world reason; facts the person requested stay.

### v2.1

- Hidden entries and the continuity capsule are plain text by default; encoded forms are used only when the player asks.
- The helper gains an encode command with an encoding option; decode reads plain, encoded and older entries.

### v2.0

- Characters gain core HP and MP with derived maximums, fixed damage dice and armour soak; harm is paid in HP, and a character is down at 0.
- The helper gains vitals, harm, heal and cast commands; templates carry HP, MP, vitality and MP powers.

### v1.3

- An exchange is one roll for the player's side: the opponent is the Challenge, and its attacks are the cost of failure.

### v1.2

- Item points can be spent anywhere, any time, with no channel or time restriction; gaining them stays rare and small.

### v1.1

- When a save is due, it is produced at once, never offered; continuing unsaved is possible only after a real failure, and exported saves are delivered as one validated file.

### v1.0 — 2026-09-23

- New engine with its own numbering, written using GAME_RULES v8.0.2 as source, mechanics kept.

## GAME_RULES (earlier ChatGPT line)

v8.1 to v8.3 (2026-09-15 to 2026-09-16) were an abandoned branch, not part of the line to NEW ENGINE; v8.0.1 went back to v8.0.

### GAME_RULES v8.0.2

- A quest or segment level now applies only when the current action directly resolves or materially advances that level's challenge. Routine travel, conversation, preparation, scouting or support on an active quest no longer inherits the quest's level.
- Without numeric progression, task challenge moves out of CapabilityModifier and into InherentDifficulty (D5 forgiving, D10 ordinary, D15 demanding, D20 extreme), and condition bands then shift the result within D5–D20, so the same difficulty is no longer charged twice.
- In non-numeric play, CapabilityModifier is derived from the acting character's own capability in the relevant domain (−4 to +4), not from comparing that capability against the current task; the same character keeps the same modifier whatever the task.
- ToolModifier is now fit plus physical condition, clamped to −2..+2: fit runs −2 to +2, condition adds 0 if serviceable, −1 if worn or damaged, −2 if critical. An unusable item fails the attempt outright instead of merely giving −2.
- ToolModifier arithmetic is aligned with the helper.
- A case's cause can no longer be written backwards from its clues. If exposed evidence required a cause that is missing from the record, the gap is kept and marked as degraded continuity until it is repaired from earlier evidence, instead of a new cause being invented.
- Save validation now checks that established material state has not silently disappeared: every removal, loss, expiration or transfer since the previous save needs a valid recorded transition.

### GAME_RULES v8.0.1 — 2026-09-16

- A gameplay-first refinement of v8.0: it restores concise narration/ambiguity guidance, clarifies the genuine-RNG fallback and bodily-condition allocation, and hardens optional numeric XP arithmetic.
- The engine runs the core rules plus only the sections the current action or event triggers; unrelated subsystems are not executed merely because they exist.
- A due save can no longer be bypassed by routine continuation, ordinary travel or waiting, or by advancing world time. The only escape is an explicit one-round deferral.
- If saving fails twice, the only choices are retry the save or continue unsaved. Continuing unsaved permits exactly one more round with the save still due, and the save is attempted again at that round's close before anything else advances.
- Bodily condition gets exactly one mechanical home per action — capability, feasibility/scope, or one execution circumstance — so the same injury, fatigue, toxin or illness is never counted twice against one roll.
- ToolModifier covers the tool only: the used item's fit and physical state on a −2 to +2 scale. A character's bodily condition is never ToolModifier.
- Numeric XP's source_ref must identify its one resolved canonical scope by a stable canonical ID, never a newly improvised prose label, with the paid marker stored in the scope's natural owner.
- XP rounding is pinned down: .5 ties round up to the next integer, and at level 35 persisted XP is 0.

### GAME_RULES v8.0 — 2026-09-14

- Skill advancement stops counting successes. A skill now carries a single growth_evidence counter instead of separate difficult-attempt and difficult-success counters, with class as the advancement ceiling and tier as current mastery.
- A credited skill gains evidence from the larger of two sources, never their sum: a numeric gain of 1 to 3 by how far the challenge level sits above the skill's personal level, or a condition gain from execution Difficulty (15 gives 1, 20 gives 2). Evidence still buys tiers at 10 / 20 / 40, with overflow carried.
- Quest challenge is derived from the committed cause, task and opposition. Player level, payment, pacing, protagonist status, roll Difficulty and outcome all contribute 0 — a quest is as hard as its world cause makes it, not as hard as the player is.
- External support is causal only: it exists only when an actor, institution or world source actually provides it — there is no universal support probability. Support stays its owner's state and can affect feasibility, another actor's action or ToolModifier, never the player's capability or the quest's level.
- An incident with no valid cause does not happen, and an incident becomes a quest only when a bounded actionable undertaking exists. Whether an incident occurs and how large it is never decides its lore or hostility.
- A second, refined copy of v8.0 tightens the same architecture: quest-time linkage, task-specific challenge-level selection, repair of legacy quests, lost-cause handling, save-disappearance validation, and propagation to directly affected state.

### GAME_RULES v7.16 — 2026-09-14

- Item Points (IP) move into the main rules as a spendable material-entitlement reserve — not money, XP or capability — priced on a value scale: ordinary item or kit 1 IP, T1 equipment 2, T2 4, T3 8, T4 16.
- The reserve is one number per character, set at a new game from the character's established material circumstances: no support beyond established truth means 0, and level contributes 0. Reasonable background possessions are granted directly and never charged against it.
- IP can be spent only when the reserve covers the cost and a setting-valid way to obtain the item exists. It cannot bypass ownership, authority, law, or crafting, travel and time requirements, and a valid spend deducts the cost exactly once.
- IP has no automatic income: ordinary mission completion grants none, an equipment reward does not also pay IP, and the reserve never refreshes on resupply, rest, checkpoint or level-up. Only a rare payoff source may add IP, on the same value scale.
- The runtime text is consolidated into single prose rules: each event routes straight to its owning rule and untriggered subsystems are not run, with the execution order unchanged.

### GAME_RULES v7.15 — 2026-09-14

- Random incidents happen less often: an incident check now produces an incident on 9–10 of the d10 instead of 7–10, while the incident weight roll that follows is unchanged.
- Normally generated quest structure shifts to 70% SHORT / 20% LONG / 10% CHAIN (rolls of 1–7 / 8–9 / 10, previously 1–6 / 7–8 / 9–10), so generated work is more often one short job and only one roll in ten starts a campaign chain. All other mechanics are unchanged.

### GAME_RULES v7.14 — 2026-09-14

- A consolidation of v7.13 with mechanics, formulas, triggers, checks and the 10-round save cadence preserved: the thirteen numbered sections are folded into eight — §9 Time, Resources & Maintenance and §13 Output & Validation no longer stand alone, time and resources sitting inside §7 Consequences, Time, Resources & Services and output inside §2 Event Runtime, Round Lifecycle & Output — overlapping rule owners are merged, and duplicated routing is removed, so the same rules run from fewer places.

### GAME_RULES v7.13 — 2026-09-14

- Quest structure generation is randomized, and CHAIN now means a questline of separate independent SHORT/LONG missions serving an overarching objective — not one large mission split into stages.
- Time is now a single canonical record — campaign day, clock minutes and daypart in one field — with visible round timing, and no competing second time field is kept.
- A committed quest or segment level can no longer be rewritten. A genuinely transformed challenge becomes a new segment, a separate child or new quest, or a direct task/opponent reference level.
- Quest offers must already be fully recorded before the player sees them: the record and level are not deferred until acceptance, and rechecking an offer does not reroll its structure, cause, level, terms, support or origin.
- Difficulty changes only when material state changes, and D15 must not be set merely to enable skill growth.
- Saves follow a 10-round checkpoint cadence: the checkpoint round is the last completed round rounded down to a multiple of ten. Multiple simultaneous triggers from one transition merge into one incident check.

### GAME_RULES v7.11 — 2026-09-14

- A cleanup that preserves v7.10's mechanics: dead derived-template sections are removed, loading and migration behaviour moves into the engine, and section ownership is consolidated so each rule has one home.
- The standalone event-handlers section is gone; the handlers now live inside the consolidated event-runtime sections.

### GAME_RULES v7.10 — 2026-09-14

- The canonical runtime release at the time: it preserves v7.9.1's mechanics while retaining the Level-35 breakthrough, incident-trigger, escape-XP, AI-wording, deduplication and semantic-lean corrections.
- Incidents are cause-first: an incident check exists only when materially true — the player changes location or exposure, meaningful time passes in circumstances capable of change, or an established actor, faction, pressure or process can produce an event. Round count, idleness or pacing need must not by themselves create a cause.
- Overall actor level stays capped at 35, but established skill mastery and applicable equipment can raise capability within a specific domain above 35 without changing overall level — a specialist can out-perform the cap inside their own domain.
- A new game no longer opens Round 001 during setup: no round opens until the first material player action or decision.

### GAME_RULES v7.5 — 2026-09-11

- A roll's CapabilityModifier must be traceable only to the acting actor's own capability sources; nobody else's skill or expertise can inflate it.
- Tier advancement is evaluated immediately after every applied skill-evidence gain and before the round closes, output or saving, so a tier-up lands in the same round the evidence was earned.
- A single qualifying roll now credits every skill bound to it before the roll, exactly once each; a bound eligible skill must not be omitted, and no skill may be added after the result is seen.
- A LONG segment falls back to the parent quest's level only when its challenge does not materially differ; a materially easier or harder segment must carry its own segment level.
- Payoffs are deduplicated: one underlying benefit may be referenced by several payoff channels but is applied once, and material already collected through recovery is the same asset and is not granted again.
- Joint conclusions are credited more strictly: actor plus supporter may be named only when the acting actor materially integrates the conclusion within their own established domain.

### GAME_RULES v7.4 — 2026-09-11

- Before any roll, the engine must bind one authoritative roll context for that roll — actor, capability sources, growth skills, support, difficulty — before the dice are cast.
- Skill growth is bound to that pre-roll list: a skill must not be added to progression after seeing the roll result, and incidental skills, support-actor skills and unbound skills are not credited.
- When the player lacks a required expert domain and an NPC has it, the NPC's expertise may support the action but stays the NPC's: the player receives neither the expertise as a personal modifier nor skill evidence from it, and the conclusion is credited to the NPC or to joint work.
- Quest creation has a single gate: a new quest enters the record only through the quest-creation step, and trigger dispatch routes anything becoming a quest or a segment through it before recording.
- Save validation requires every non-legacy SHORT quest created while numeric XP is active to have a committed quest level from 1 to 35, and the engine's consistency check confirms every resolved roll had its context bound before the roll.

### GAME_RULES v7.3 — 2026-09-11

- Progression is atomic: each event applies its own change exactly once, and counters, XP, inventory or reward state must never be reconstructed from the narration afterwards — one resolved action changes each number once, in one place.
- Recovery after a resolved event is now run by the engine, not left to the player: routine recoverable value at a resolved site is collected automatically instead of waiting for the player to ask for it, and this engine behaviour is not stored as a player routine.
- Skill-growth counters follow one rule: a successful difficult roll increments both attempt and success, a failed difficult roll increments attempt only, and neither counter may be set from a displayed total, an inferred ratio, or a later summary.
- Rewards are source-driven: player desire must not create a reward, a partial or delayed payoff stays valid only while its cause remains established, and affection, status, equipment, knowledge, access or bonus payment must not be fabricated to make a reward feel richer.
- Quest levels must be derived and committed before activation: a SHORT quest commits its level (1–35) before it becomes available or active, with separate commit rules for LONG and CHAIN quests.
- The engine consistency check now verifies that the round/auto-continuation path and the mandatory progression, recovery, payoff and save steps all completed.

### GAME_RULES v7.2 — 2026-09-11

- Skill growth stops being points. A skill grows only from successful difficult use — not from message count, routine repetition or arbitrary growth points.
- Each skill stores two counters, difficult attempts and difficult successes. A roll counts only when it was a genuine 2d10 roll at Difficulty 15 or more that materially exercised the skill, and the counters are the persistent record that qualifying rolls occurred.
- Tier-up takes counted difficult successes — 10 for T2, 20 for T3, 40 for T4 — and on tier-up both counters reset, so no success carries into the next tier. Overall character level and skill tier remain separate.
- Quests and LONG segments gain challenge levels: a quest carries a level (1 to 35) when numeric XP is active and a central challenge is established, and each LONG segment carries its own level, so XP and difficulty key off the quest instead of being judged action by action.
- A quest or segment level must not replace a more specific reference for the current action or apply to unrelated actions just because they happen during the quest, and using a level reference must not also raise Difficulty for the same capability gap — the gap is counted once.
- Quest XP keys off the quest's level, and where the applicable quest or segment level is none, the value is derived from the actual resolved challenge; a level must never be invented merely to create XP.

### GAME_RULES v7.0 — 2026-09-11

- The event-driven rebuild: where the previous version ran one fixed execution pipeline on every input, the core rules now always apply and each subsystem's rules execute only when their trigger becomes relevant.
- Rounds become events: round-open and round-close handlers bracket each round, and time-advance handling is grouped under its own handler that evaluates only what the advance actually affects — rest and fatigue, supplies, NPC and faction processes, world pressures and obligations falling due.
- Existing rules are moved under the event handlers unchanged, including the ban on narrating consequences before prerequisites exist, the rule that quests and trackers only evaluate existing state and never generate what they need, and the routine-continuation list.
- Decision gates gain two rules: the GM must not stop merely because a subsystem exists, and when a gate follows a material result, the current round closes before the new player decision is presented.

### GAME_RULES v6.2 — 2026-09-11

- When a save is due is now worked out from the round count and the newest valid save, and it cannot be cleared just because play moved past the checkpoint.
- A missed checkpoint stays due until a valid save exists. If play already went past it, the current state is saved at once; an old checkpoint is never invented.
- Play continues automatically as long as the established intent can be carried out without a new meaningful decision from the player.
- The rules on NPC records, NPC change, familiarity and the player's silence about an event type were only shortened or moved; their meaning already stood in v6.1.

### GAME_RULES v6.1 — 2026-09-11

- A declared combat objective may span several exchanges in one round; combat must not be split into strike-by-strike rounds.
- Skill growth becomes a mandatory step: after each distinct resolved learning, use or training event, growth and tier are updated before the round closes, whether numeric XP is on or off.
- What counts as a save is defined: saying "saved" is not a save, but when files are not available, a complete recoverable save written in a message is valid.
- Save validation gains two checks: missing details must be marked as degraded instead of made up, and the save must actually exist in a recoverable form.
- Eight separate style subsections are removed from the rendering section.

### GAME_RULES v6.0 — 2026-09-11

- Quests become their own system: an established undertaking with a bounded objective, MAIN or SIDE, and SHORT, LONG or CHAIN, tracked as state instead of being read off the player's intentions.
- The player counts as engaged in a quest only when the current action resolves or materially advances it. Unrelated random incidents stay rare during that time.
- Usage-based skill growth is added: each skill has a class that sets its ceiling and a tier from T1 to T4, separate from equipment tier.
- LONG quest progress is credited in one place only, on the quest's segment. The non-quest XP is renamed Event XP.
- Crafting NPCs who can make or upgrade T1–T4 equipment appear only in a major city or larger settlement, and the tier they can reach rises with its size.

### GAME_RULES v5.6 — 2026-09-10

- Team coordination affects whether and how a situation is resolved, but does not multiply or divide the XP award afterwards unless another explicit rule says so; the teamwork multiplier table and the SharedXP formula are gone.
- Every XP-tracked actor who materially takes part receives the full EnemyXP — it is not divided among participants — and no XP ledger is invented for actors whose numeric XP is not tracked.
- When numeric XP is on, XP eligibility, calculation and update must finish before the round closes.
- Allies can only be ordered within authority the player actually holds; naming a combat target does not give command over allies, and group decisions need the actors' or the group's assent.
- A save request opens a blocking save gate — retrieve, serialize, validate, repair, persist, validate the persisted result, then close the gate — and if persistence fails, normal play stops with the gate open.
- Material retrieval triggers are defined (authority questions, the save gate, continuing after a save or load, contradiction and repair audits), and retrieval never advances or changes state.

### GAME_RULES v5.5 — 2026-09-10

- Player routines: explicitly established recurring in-world actions or standing instructions can be recorded as `player.routines`, carried in the player record and the save, and used to continue routine play; diagnostics, output or display requests, one-off requests, goals, obligations and inferred habits must not be stored as routines.
- An instruction applies to the current input or action segment by default; a routine is created only when recurrence is established.
- The engine must not narrate branches that did not happen, or announce behaviours it prevented, just to show it followed the rules.

### GAME_RULES v5.4 — 2026-09-10

- A new §7.2 covers NPC state advancement, and Familiarity & social graph is renumbered to §7.3.
- Persistent NPC state can advance without the player present, when a material trigger occurs (NPC state advancement).
- Incidental NPCs store only the state the current interaction needs; a persistent NPC record must hold enough state to determine its current activity and plan, priorities, constraints, knowledge, relationships and capability on its own.
- NPC record wording changes: the creation line now reads "Keep relevant, not empty", "Required:" becomes "Required identity:", and the incidental records are labelled "Incidental NPC:".

### GAME_RULES v5.3 — 2026-09-10

- The whole file is restated in a strict execution syntax: keywords such as MUST, MUST NOT, COMMIT, UPDATE and PERSIST are defined and read literally, and the runtime order is given as a numbered execution list (LOAD, APPLY, COMMIT, UPDATE, CONTINUE, OUTPUT, PERSIST).
- The Random Incident Gate is stated with fixed raw 2d10 thresholds — 15 or more between goals, over 18 during a goal — with causal events exempt.
- Save discipline is stated the same way: a save must not be reported complete until validation succeeds, with load authority, projection ownership and serialization rules set out.
- The store-once rule is stated the same way: each material fact has one natural canonical owner, set out in a SOURCE/OWNS table, and subsystems read or reference the canonical state rather than creating competing copies.
- The case-cause rule is restated too: when an incident's cause is an existing NPC, faction, pressure or world fact, the case references that source and must not copy its drives or capability into the case.
- Ending a goal or a development thread must not automatically generate a new quest.

### GAME_RULES v5.2 — 2026-09-10

- A new set of AI rendering directives controls how the game is presented: they apply only after the simulation and state update, and govern presentation only — never causality, actor decisions, hidden truth, difficulty or outcomes.
- The directives are rewritten and extended: scene and pacing, point of view and information boundaries, dialogue, action focus, salience, tone and continuity presentation, plus a rule against over-explaining.
- Section 15C is retitled from STYLE DIRECTIVES to AI RENDERING DIRECTIVES.

### GAME_RULES v5.1 — 2026-09-10

- The whole file is reorganised into named parts: the state rules become the Canonical State Model, followed by Action Resolution, Actor Simulation and World Dynamics, with the optional modules moved out into appendices.

### GAME_RULES v5.0 — 2026-09-10

- New Random Incident Gate: an unrelated random incident needs a genuine unmodified 2d10 check at a meaningful change of time or activity — not once per round — and passing it allows one plausible incident drawn from the current state, with its cause settled before it is shown.
- XP awards are based on the actual difficulty, risk, duration, significance and result of what was resolved; they are not scaled to the player's level requirement, and farming them is not rewarded. Goal XP uses scope multipliers instead of percentages of the level requirement (routine ×0 up to exceptional ×2.0).
- The XP requirement for the next level uses a new formula that grows faster at higher levels.
- When an incident's cause is an existing NPC, faction, pressure or world fact, the case points to that source instead of copying its drives and capability into the case.
- Checks map their inputs in one place: personal capability feeds the Capability Modifier, equipment feeds the Tool Modifier only when not already counted elsewhere, and circumstances or assistance feed the Difficulty.
- The player record gains job, allegiance, gender, character, traits, expertise and item points, and background is removed from it.

### GAME_RULES v4.21 — 2026-09-10

- Generated incidents: the actor and cause are generated and settled before the encounter is chosen or shown, for every player-facing incident, including travel encounters and attacks.
- Actors react when the risk or opportunity they perceive materially changes; an actor's current action is not kept going just to keep an encounter alive.
- All engine checks and rule-compliance reasoning stay silent in normal play — only their player-visible results are shown, unless the player asks for a diagnostic.
- The file states the causality rule in its header: never reverse causality for convenience.

### GAME_RULES v4.20 — 2026-09-09

- A decision-ownership gate: before a choice is put to the player, the rules check who actually owns it — a recommendation is not authorisation.
- Ongoing contracts and obligations are tracked in the ledger as active commitments, and a game can start with established commitments imported with their terms, counterparties, authority boundaries and current stage.
- Progress XP credit for long-goal segments is recorded in the ledger, and save validation now covers active commitments and that credit.
- In a team resolution, the enemy XP figure is the player's solo XP before shared contribution and teamwork are counted.

### GAME_RULES v4.19 — 2026-09-09

- What the player has learned about an NPC — including their practical capability and social links — is recorded as discovered information and is the source of the readable NPC record; save validation covers it.
- Starting relationships and the social graph are imported into NPC state at Round 0, keeping known capability for established teammates.
- When someone new is brought in, an existing social, location or institutional channel is preferred over an unrelated new contact.

### GAME_RULES v4.18 — 2026-09-09

- Saves serialize and restore by the active save template, using its stable IDs and capsule format (Base64 when reliable), and all parts of a save must belong to the same save round.
- The two save projections together must keep every material fact from the ledger, and readable projections use the canonical field names.
- A save projects the ledger but may not invent mechanics outside the rules.
- NPC records: name becomes a required field, current status is added, and relationships become a map.
- The component definitions are rewritten: GAME_RULES is the simulation behaviour and runtime invariants, and the SAVE is the persistent projection of the authoritative state.

### GAME_RULES v4.17 — 2026-09-09

- New Development Threads: long-running unfinished development from the player's stated intent or established play — a project, a training or research direction, professional development, a long-term purchase or crafting goal — is tracked as its own state.
- A requirement is not a cause: goals, trackers, milestones, prerequisites, recipes and threads judge the state; they do not create what they need.
- Hidden facts that visible state depends on must be committed to the ledger and the most durable continuity record first; anything that cannot be committed is marked unverified or degraded.
- NPC records gain motive and knowledge as persistent fields.
- The runtime loop gains step 7: persist the authoritative state and any required durable continuity projection.

### GAME_RULES v4.16 — 2026-09-09

- The State Ledger is the single authoritative runtime state: everything updates it, no subsystem keeps a competing version of the same fact, the state is updated first, and what is shown must be a valid step from the previous state to the updated state.
- One canonical NPC record is used everywhere, in play and in the save; only six fields are required, and an NPC's base stance is derived once from job and character.
- Decision ownership is spelled out: NPCs decide what belongs to their own role, property, resources and obligations, and a decision that materially affects another actor needs that actor's response.

### GAME_RULES v4.15 — 2026-09-08

- Goal XP is reworked: it pays for meaningful achievement not already covered by combat XP, the same difficulty is never paid twice, the share bands are lowered (minor 5–10%, meaningful goal or contract 10–20%, major 20–35%, exceptional achievement 35–60%), and combat plus goal XP for an ordinary professional contract should normally total about 15–30% of the current level requirement.

### GAME_RULES v4.14 — 2026-09-08

- XP guidelines are set out in one place: goal XP as a share of the level requirement (routine 0–5%, minor 10–20%, meaningful goal or contract 20–40%, major 40–70%) and combat XP by relative level, from 20% at four levels below to a 200% cap at five or more above.
- The Capability Modifier may be derived only from a relevant established archetype, traits, skill or training and current progression; overall level never gives bonuses in unrelated fields.
- NPCs gain a list of optional fields: personal goal, fear, loyalty, secret, skill, reputation, financial state, relationships, bias, current need, ownership interest and active agenda.
- Possible payoffs are listed in one line: material gains, progression, social or relationship gains, access, and narrative or indirect advantages.
- Three items carried in v4.13 no longer appear: the Domain Gate specialist-reading line, the NPC runtime stance formula, and Reward Integration as its own subsection.

### GAME_RULES v4.13 — 2026-09-08

- A round is defined as one coherent player action or objective segment — not one message and not one decision prompt; the round number holds while that segment is unresolved and closes when it resolves, is abandoned or moves on.
- Save validation checks that the save round comes from the displayed round sequence — never recomputed from message, roll or decision counts — and that every persistent or material NPC record keeps the minimum NPC fields somewhere in the saved state.

### GAME_RULES v4.12 — 2026-09-08

- A save gate: a save may not be reported complete or valid until save validation passes; saves are mandatory in the same cycle at rounds divisible by 15, and the save is built from the updated state after the turn is resolved.
- New case truth gets a durable checkpoint, by case ID, before the player sees any of it.
- If hidden state cannot be verified, the affected scope is marked degraded from the earliest unverifiable point, the regenerated minimum state is locked in from there, and exact hidden continuity is never claimed for it.
- Equipment and resource entries in the readable save must keep every established material property; a known formula or type is not turned into an established item.

### GAME_RULES v4.11 — 2026-09-07

- The save split is made explicit: only discovered or visible information enters the readable save; hidden causes, the full cast of actors and the real trajectory stay in the GM Continuity Capsule, keyed by stable IDs, and the readable save must never contain undiscovered causes, secret agendas or hidden trajectories.
- Randomness rules: difficulty and modifiers are set before rolling, both d10 results come from a genuine random source, and randomness is used only for real uncertainty — 2d10 plus defined modifiers, no fudging.
- The player record gains an identity field, and optional modules are switched through a named-module map (numeric level XP, equipment power tiers, bounded scenario endings).

### GAME_RULES v4.10 — 2026-09-07

- Capability no longer assumes a numeric level: what a character can do comes from established traits, training and skills, archetype, equipment, allies, circumstances, and any active progression system.
- The level and XP rules became an optional module: they run only when the game configuration or the background enables them, and a save preserves their state but cannot switch the module on by itself.
- The possibility test judges effective capability from those same factors instead of from level.
- The save's player record stores progression in place of level, together with the list of enabled modules.
- When the level/XP module is active, progression is stored as {system: numeric_level_xp, state: {level, xp}}.

### GAME_RULES v4.9 — 2026-09-07

- Wording generalised from one setting to any strongly defined setting: normal world generation must grow from the active setting rather than introduce a disconnected game system.
- Domain Gate examples generalised: a trained specialist may identify patterns, hazards, tracks, technical signs, supernatural effects, combat openings, or practical mechanisms within their training; a high roll does not make a character an expert in medicine, law, engineering, magic, science, or history.
- Archetype calibration: starting level and effective capability must follow the established background, training, age and experience, equipment, supernatural traits, and specialisation.
- In the day/night effects list, "monsters" became creatures/threats.
- In the list of what a force may be, "monster" became creature/threat and supernatural force.
- The header causality chain names the actor: cause/actor → event → evidence → report → player contact.

### GAME_RULES v4.8 — 2026-09-07

- The Combat XP table compressed to a single line: a multiplier from 20% to a 200% cap, by the target's level relative to the character.
- XP examples compressed to a single line (level 5→6 = 240 XP; level 10→11 = 480 XP; level 34→35 = 3,024 XP).
- One-line list of targets that give no combat XP: harmless or non-hostile targets, allies, staged farming, duplicate exploitation, and enemies reduced to 0 XP by level difference.
- The list of what a force may be — individual, family, business, faction, criminal group, authority, institution, community, monster, or environment — given in one line.
- One-line rule: do not invent alternate XP systems.
- The non-combat XP guideline list was compressed and two of its sentences swapped in order; the guideline shares themselves already stood in v4.7.

### GAME_RULES v4.7 — 2026-09-07

- A Runtime Contract block added at the head of the file, stating the order the rules execute in.
- The §11A procedure runs whenever creating a contract, investigation, hunt, bounty, haunting, disappearance, monster incident, or similar player-facing problem.
- The §34 checklist gained the CASE ORDER item: ground truth locked before any player-facing hook; no target chosen after exposure.
- Source roles defined: the rules govern simulation behaviour, and the background supplies the starting established facts.
- The causality chain and the career rule were re-presented under new headings; both already stood in v4.6.

### GAME_RULES v4.6 — 2026-09-07

- The save's player record now tracks fatigue, last rest, and equipment condition.
- New Game setup rewritten: a game opens on the character's current practical activity, need, or transition point — an opening goal is not required and ordinary activity without a quest is valid; it sets 0–3 setting-anchored pressures, and brings in forces and factions only when the setting and state require them.
- New world elements must grow from the existing state and the setting, and new cases are generated cause-first, at a scale the causes justify, and must pass a setting and lore traceability test.
- Checklists rewritten around realistic world time, day and night conditions, fatigue and rest, equipment wear, and finite supplies.
- The runtime formula gained setting-anchored generation, career-scaled exposure, target-first cases, day/night time, fatigue/rest, equipment maintenance and finite supplies; its negative terms gained protagonist-scale case summoning, infinite stamina, silent repairs, frozen time of day, disconnected new systems and quest-first case design.
- The §3 new-fact formula gained setting-anchored normal world generation.

### GAME_RULES v4.4 — 2026-09-04

- Routine tasks with negligible risk or cost give about 0–5% XP, under the non-combat and goal XP guidelines.
- Every authority must have at least one defined boundary, limitation, cost, counter-condition, or weakness.
- Skill, ability, or knowledge rewards must be plausibly learnable from their source, and consistent with the character's archetype, background, and established skills.

### GAME_RULES v4.3 — 2026-09-04

- New section on level and experience progression: level cap 35, the XP-required table, combat XP, and goal XP.
- New section on equipment power tiers.
- New section on rewards and payoff: meaningful, believable payoff for meaningful player effort, evaluated when the effort resolves.
- The end-of-specification checklist gained items on meaningful payoff, XP and level progression, and equipment power.
- The runtime formula gained xp_progression and equipment_scaling.

### GAME_RULES v4.0 — 2026-09-04

- NPCs gained active agendas: NPC motives, faction interests, and ownership rights sit near the top of the execution priorities, and NPCs carry their own agendas in social play and in world consistency.
- A generated background is written into the save and read from the save on any later load; it is never regenerated.
- The world pressure model keeps 0–3 active pressures or unresolved situations in the save (the range was 1–3), and world pressures advance based on time.
- The save's narrative theme is preserved from the save, not regenerated.
- The player record in the load state gained background and skills.

### GAME_RULES v3.4 — 2026-09-04

- The file carries the Core Directive: the GM simulates the world, has structure rather than a predetermined story, and no outcome is protected.
- Difficulty Targets added, setting the difficulty of rolls.
- The Domain Gate added, bounding what a character can plausibly attempt by their domain.
- Section 5 was retitled LEVEL, ARCHETYPE, AND DOMAIN GATE, and §11 was retitled the World Pressure Model.
- Major Institutional Change added under NPC runtime.
- The save system gained an authority order, and the player record gained the archetype field.

No surviving file: v4.1, v4.2, v4.5, v7.1, v7.6 to v7.9, v7.9.1 and v7.12.

## First rule sets

### Runtime Spec

#### v3.3 — 2026-09-02

- States the Core Directive: I simulate the world. I have structure, not a predetermined story. No outcome is protected.

#### v3.2

- States the Core Directive: I simulate the world. I have structure, not a predetermined story. No outcome is protected.

#### v3.1 — 2026-09-02

- States the Core Directive: I simulate the world. I have structure, not a predetermined story. No outcome is protected.

#### v3.0 — 2026-09-02

- States the Core Directive: I simulate the world. I have structure, not a predetermined story. No outcome is protected.

### Operating Spec

#### v2.0 — 2026-09-02

- States the directive lines "I do not have a plot." and "I am the world."

#### Operating Spec (no version number)

- Execution-oriented replacement for prose-heavy GM instructions.

### DND

#### DND-MASTER v2.2 — 2026-07-15

- The final two chapters are reserved in every campaign length; when three chapters remain, only the next chapter is generated.
- Story-round counting defined: incomplete actions, linked sub-actions, combat responses, audits, corrections, saves, and reconstruction exchanges all count as story rounds.
- Chapter length records where it came from: a random roll, a user-fixed value, or a test fixture.
- Carried over from the earlier master-reference versions: player ownership, honest outcomes, NPC autonomy, non-scaling NPC power, knowledge limits, chapter anchors, source provenance, separate save and ledger files, and triggered module loading.
- The suite has no second player-facing rules subsystem: no sanity or horror layer is part of it.

#### DND-MASTER v2.1

- Save and ledger made mandatory before play, with a recent-event bridge and verified story rounds.
- The save module gained a stable name registry, a do-not-merge field, an audit procedure, and a reconstruction checklist.
- Runtime made story-first, with a pace guard, source provenance, and no repeated system exposition; a canonical-name rule and minimal continuity repair added.

#### DND Game Runtime Lite v1.0 RC3

- Save cadence set: on SAVE, after a major irreversible event, and approximately every 15 resolved player choices.
- Chapter-generation algorithms, economic models, regression logs, full source registries, and inactive NPC archives are not maintained during ordinary play.

### Master Reference

#### v1.14 — 2026-07-14

- NPC decision ownership corrected: NPC commanders, officials, employers, specialists, companions, and faction actors make role-appropriate decisions and act, instead of outsourcing their choices to the player.
- Romance expanded from background availability into recurring foreground scenes and NPC initiative.
- The file carries a horror layer with a Sanity rule: Sanity starts at 50 + Wisdom score, maximum 99.

#### v1.13 — 2026-07-14

- A rank, office, and contextual-control system added: narrative protagonist status is separated from command authority.
- Chains of command, jurisdiction, assignments, delegation scope, and accountability are required, and low-rank protagonists no longer automatically take control.
- Competent NPC leaders exercise their roles, while the player keeps the choice to advise, obey, resist, disobey, or earn authority.

#### v1.12 — 2026-07-14

- Mutable story and chapter goals added.
- A GM-only provisional forward-planning horizon of 3–5 steps added, with trigger-based refresh, expiry, and alternative branches, under strict non-railroading and non-canon limits.
- Explicit inactive-tag behaviour restored.

**Living-economy update (version number intentionally unchanged):**

- Exact currency and transaction tracking added, with lifestyle rates, daily human needs — food, water, lodging, hygiene, and clothing states — and daily-close deductions.
- Wages and in-kind benefits, debt and credit limits, travel consumption, and economically grounded job rewards added.

#### v1.10 — 2026-07-14

- Four NPC importance tiers added, with personality, knowledge, tags, saves, and danger proportional to the tier.
- The universal 25-check list replaced with 8 core checks plus conditional modules.
- Choices must be numbered, but non-exclusive.

#### v1.8 — 2026-07-14

- Bounded NPC knowledge added: provenance, communication time, knowledge states, misinformation, and anti-omniscience.

#### v1.7 — 2026-07-14

- An authority hierarchy added, and the NEW_GAME, CONTINUE, and RECONSTRUCT modes.
- Separate time and progression tracks, finite resolutions, and a durable GM ledger.
- NPC danger trajectories that can be interrupted.

#### v1.6 — 2026-07-14

- Grounded opening jobs, rank and access gates, and independent background fronts added.

#### v1.5 — 2026-07-14

- Irreconcilable conflict and betrayal added, and NPC death made non-arbitrary.
- A three-layer ledger and the runtime sheet added.

#### v1.4 — 2026-07-14

- Append-only hidden tags added for characters, events, ideas, factions, locations, and objects.

#### v1.3 — 2026-07-14

- An NPC personality engine added: motives, contradictions, relationships, stress, and off-screen life, with optional 16-type shorthand.

#### v1.2 — 2026-07-13

- Coherent mysteries, causal escalation, rules verification, protagonist spotlight, and NPC survival standards added.
- Appearance, romance, engagement recovery, hidden clocks, and expanded saves added.

#### v1.1 — 2026-07-13

- Autosave every 15 story rounds added, and save files named by title.

#### v1.0 — 2026-07-13

- The initial consolidation: authority, resources, settings, historical scaffolds, technology, reference visibility, and per-story continuity.

No surviving record: Master Reference v1.9 and v1.11, DND-MASTER v2.0, DND Game Runtime Lite v1.0 RC1 and RC2.

---

# 版本历史

每个版本的改动，最新的在前。

要把旧存档或旧背景升级到新版本，请用 `CHANGELOG_NEW_ENGINE.md`；本页只是历史记录。

## NEW ENGINE

### v7 — 2026-12-07

- 每次存档都按追踪 → 构建 → 审计 → 持久化/发出 → 校验 → 关闭运行；审计在每次存档时运行，对照上一个存档和主持人增量（GM-Δ）块核对。
- 重要事件历史（material_history）只收录事件；合并拒绝时钟、金钱、地点、掷骰或笔记条目。
- 辅助程序的 `merge --background` 构建整个存档；`migrate` 命令把 v6.5 的存档一次性转成 v7 的分节版式。
- 玩家会预期存档显示的每一处改动都有一行主持人增量（GM-Δ），玩家块也不例外。
- 物品点数只能靠补给回复，绝不靠休息。
- 一夜休息回复最大生命值（HP）的 ½（向下取整，最少 1）。

**2026-12-08 更新**

- 模板的挑战（CHALLENGE）行写明：地点的等级范围与任务等级来自世界自身的威胁、起因和对手；引擎按起因、对手与地点的危险等级范围设定任务等级。
- 每个区域的等级上限都比玩家角色（PC）的起始等级高 5 到 15 级（安静的地方 +5，最糟的地方最高 +15）。

**2026-12-21 更新**

- 背景设定重做，引擎文件未改动。

### v6.5 — 2026-12-02

- §7 继续（CONTINUE）：玩家说“继续”、“接着来”或“走”，主持人（GM）公开的建议就成为玩家的命令，按所示的成本与风险执行。
- 直接命令只补上动作细节；玩家选中的主持人选项按主持人写下的原样生效。
- 直接命令之后，时间只推进到该命令覆盖的范围为止。

**2026-12-02 更新（技能成长）**

- 合格掷骰从难度（Difficulty）13 起计（原为 15）：须为成功的、有实质区别的掷骰，在掷骰之前按所运用的技能绑定；辅助程序的累积（accrue）在难度 13 时得 +1、17 时得 +2（原为 15 和 19）。
- 辅助程序的上限为每个技能、每个成长期 3 个证据点数；记点选项（--credited N）让已有 3 个证据点数时收益为 0。

### v6.4 — 2026-11-30

- 新增大战模块（Battles）：太大而无法逐个战斗的部队（每方约 30 人以上）以敌对状态相遇时，按模块结算。
- 战斗分四个阶段——侦察（SCOUT）、远程（RANGE）、交锋（CLASH）、追击（PURSUIT）——在双方都能填满时于三条战线进行。
- 战斗单位各有定位：重步兵、长矛兵、重骑兵、轻骑兵、远程兵、散兵、攻城兵。
- 单位状态依次为稳定 → 动摇 → 崩溃；士气（MORALE）规则处理动摇的单位。
- 力量修正（ForceMod）取代工具修正（ToolMod）：自身武力层级减敌方层级，−3..+3；差距达到 4 以上，结果已定。
- 领地（realm）是容纳一个政体的区域，带有人口、文明层级与持有者。
- 军队、驻军或战团的规模来自其领地；不得为了让战斗更难、更公平或更有戏剧性而给它们定规模。

### v6.3 — 2026-11-10

- 新增加入动机（JOIN AIM）：行动者加入玩家角色（PC）的事业时，在它首次行动之前，先按记录衡量它自己的意愿、与玩家角色目标的冲突，以及已记录的关系，绝不默认。
- 特质（TRAIT）角色行决定行动者尝试什么、怎么做，以及它的说话方式，绝不决定是否成功。
- 辅助程序列出已加入目标开启（joined_aim_open）。

### v6.2 — 2026-11-04

- 到期事项（dues）触发（TRIGGER）行，或受阻任务的触发条件达成时，依 §13.2 与 §14.2 触发。
- 辅助程序的到期事项（dues）列出受阻任务的触发条件与未开启的正典（canon）节拍。
- 死亡引不起怜悯，也不会让玩家角色（PC）一方或旁观者对玩家角色的看法变差。
- 世界不欠玩家任何内容，也不扣留任何内容。

### v6.1 — 2026-10-30

- 存档由上一个存档，加上保存时从各轮复制来的主持人增量（GM-Δ）块构建而成。
- 主持人增量（GM-Δ）以纯文本收尾每个回合（ROUND）：有改动，或者记 `GM-Δ N none`。
- 非玩家角色（NPC）向玩家角色（PC）说话或提问时，以角色身份在玩家角色所知道的范围内回答，游戏继续进行。

### v6.0 — 2026-10-23

- 遭遇按玩家角色（PC）在一个区域表面度过的每个时段触发，或在接触其暗流时触发；进行中的任务、工作或旅行从不取消表面遭遇掷骰。
- 区域把稳定性作为表面层（−3..+3），并带一个隐藏的暗流（无..−3）；人物带胆量（−3..+3）。
- 技能证据（evidence）累积进单一计数器（每个技能每个时期一次），在上限处继续计数。
- 状态块带有持久状况记录，来源为身体或心智。
- 章节结束（chapter.end）是结局条件之一。
- 应得的利益（并入的回报合并）只存放在权利与义务（rights_obligations）中。

**2026-10-26 更新**

- 物品点数由社会等级和收入设定：有工作的成年人 60，弃民 20，平民 40，富裕者 90，精英 120。
- 物品点数在每次良好休息后回复最大值的 +20%，绝不超过最大值。
- 与区域绑定的压力成为一条轨道（TRACK）：它每次推进都会给该区域加上一个标记，自身没有计数器。
- 玩家的物品点数（item_points）记为 {当前值，最大值，等级}。
- 浪漫规则已从引擎删除，浪漫改由态度、纽带和驱动力承载。
- 删除了 §8.1 编码、§2.2 中的“除非玩家要求编码”条款和 §16.5 中的 `decode --file` 步骤。

**2026-10-27 更新**

- 背景设定价格表没有给出的价格，按背景设定的经济模型（economy_model）定价，取其对买家的价值；任务等级不决定任何价格。
- 非玩家角色（NPC）的计划带有混乱中（in_disorder），只按其角色与驱动力设定一次。
- 辅助程序的逾期检查会标出到期日写成 “Day 1” 这类形式的逾期计划。

**2026-10-29 更新**

- 引擎文件将模块默认设为开启，结局与装备层级属于核心。
- 除非背景设定另有说明，否则所有系统都处于开放状态。
- 删减版 AI_RULES 不重复引擎已经说过的内容。

**2026-10-30 更新**

- 每个回合都以完整的主持人增量（GM-Δ）块结尾；隐藏条目显示为 `<id> :: [hidden]`。
- 自上一个存档以来的链文件，随每个存档一同交付。
- AI_RULES 带有停止守卫：例行延续时绝不为确认而停下。

### v5.4 — 2026-10-21

- §16.8 新增“展示”步骤：写入之前，先逐条列出丢弃列表中玩家知道的记录；玩家提出异议的任何一条改为结转；隐藏记录绝不展示。
- 辅助程序新增可读损失（readable_losses）函数。

### v5.3 — 2026-10-16

- 新增 §16.8“章节”一节：达到背景设定的章节结束（chapter.end），或玩家在结局之后要求扩展时触发。
- 章节扩展即重新定基：下一章是一个新的背景设定，它的第 0 回合就是已结束章节的最终状态；存档绝不跨章叠加。
- 新增压平（flatten）：辅助程序把背景设定和最终存档变成整个世界的一棵树，并附一份标明每条记录开启/关闭的清单，用于章节重新定基。

### v5.2 — 2026-10-12

- §13.1 的纽带条目写明这段关系对这个行动者而言是什么（历史、意义等），只写重要之处，配角的联系保持务实。
- 背景模板把素材塑造成故事线与一条主线，然后是玩家与开场。

### v5.1

- 背景模板为已有背景设定新增一条不用骰子的重做路径。

### v5.0 — 2026-10-07

- §7 的应用步骤在一个动作里同时带上重新计划、任务结算、回报和时钟；每个发生变化的归属者恰好应用一个增量。
- 任务在同一次应用里结算：状态、任务经验值（XP）、付款（否则为带期限的待结回报（pending_payoffs））、删减、权利记录关闭。
- 存档配置分为完整或精简，由玩家在第 0 回合挑选，可以切换。
- 审计在 R20、R40 及之后的存档时运行，校验时列出未结的任务、交易、回报和嫌疑。
- 背景模板的 §0 记录设计逻辑（design_logic），只放在 §14：谜团的已掷次数（rolled_n）与所选、视角（浪漫|战斗|势力）。

### v4.4 — 2026-10-04–05

- 存档节奏修正：下次存档定在上次存档回合之后的下一个 10 的倍数；应要求而作的保存从不改变节奏。
- §13.1 的计划必须有下一步行动加一个期限（一个时间，或一个具名的触发条件）。
- 名称和术语只来自存档中该语言的术语表，绝不重新翻译任何一个。

### v4.3 — 2026-10-04

- §13.1 新增重新计划：计划被重大事件阻断、失败或过时时，立即按意愿、恐惧、手段、知识重新计划，并落实下一步行动与时间或触发条件。
- §13.1 新增注明日期：已落实的带时间行动在游戏时间越过它时结算，无论玩家在哪里，只能通过真实渠道到达玩家。
- §13.1 新增工作来源：其角色把工作引向玩家的行动者（中间人、公会、雇主、赞助人、老客户）会带来工作，节奏来自角色/背景设定，默认为每周。
- §13.1 新增脾气（TEMPER）：新的非背景行动者在创建时只判定一次，2d10 ≥ 17 → 难相处的角色。
- 新增 20 回合行动者审计；审计在 AI_RULES 内新增一个重新计划触发（“没有活计划”）。

### v4.2 — 2026-10-01

- AI_RULES 把默认态度设为中立，绝不冷淡，除非相遇时确立了别的状态。
- 先判断任何当地人都会知道什么，只在结果确实可能两种走向时才掷骰。
- 世界是寻常的，不是敌对的：难度来自真实的对抗，绝不来自布景或工作人员。
- 掷开放问题的骰子之前，先写下显而易见的答案；有这样的答案时就用它。

### v4.1 — 2026-10-01

- §13.6 可解（SOLVABLE）：与任务绑定的案件，至少有 3 条玩家能走的独立路线。
- §13.6 卡住（STUCK）：玩家在一个进行中的任务上没有可达路线，或者问自己能做什么时，把玩家实际知道的线索列为带编号的选项。

### v4.0 — 2026-10-01

- 每一节都重写成可执行的规格，格式统一为触发（TRIGGER）、状态（STATE）、步骤（STEPS）、限制（LIMITS）和引用标签。
- 格式不带理由，也不带“为什么”，也不带散文段落；例子和防护留在 AI_RULES 里。
- 回合抬头带有`saved R<S> · save R<T>`（已保存至 S 回合 · 下次存档 T 回合）目标。

### v3.1 — 2026-10-01

- 回合抬头写为`saved R<S> · save R<T>`（已保存至 S 回合 · 下次存档 T 回合），其中 T = S + 10。

### v3.0 — 2026-09-30

- §7 新增执行顺序：先是玩家当下的命令，然后是计划，然后是保存的惯用打法（fighting_style）或日常惯例，最后是主持人（GM）补上的、最少暴露（exposure）的细节。
- 花魔法值（MP）、药水、卷轴和每日一次能力，由玩家说了算。
- 玩家说出的战斗习惯，立即写入惯用打法（fighting_style）；惯用打法是已保存的玩家状态，跨越战斗保持，直到玩家更改它。
- 士气由情势定下，从不掷骰：默认自保，不能投降意味着逃跑，不是死战到底。
- 正典行动者按自己的正典计划行事，游戏填补空缺；任何剧情节点都不得替玩家行动。
- §13.5 给每个时钟一个节奏：只要条件成立，每隔一个间隔走一次。

### v2.11 (draft) — 2026-09-30

- 草案拆分了架构：引擎保持与模型无关，针对具体模型的防护移到模型配置文件（MODEL_PROFILE）文件，玩家的起始偏好与两者分开。
- 草案的核心新增了一套持久的战斗意图层级；没有玩家授权，就不得自行决定花费有限资源。
- 士气改为以设定和状态为准、不靠随机；每个压力时钟有它自己的节奏；辅助程序新增掷骰前的精确胜算（odds）。

### v2.10

- §10.4 在战斗之外先显示胜算：代价为损失/严重或胜算低于约 40% 的掷骰，在掷骰之前显示它的胜算和代价。
- §10.3 的执行惩罚总计最多 ±3。
- §13.1 的可能性限制在 −3..+3，每列最多两个事实。
- §13.3 的环境事件起因，先从池中选出，再看玩家；它绝不针对玩家的货物或秘密。

### v2.9 — 2026-09-28

- §13.1 把态度定义为行动者当下对那个人的倾向，用平白的话写明。
- 态度只在重大的关系事件时改变。
- v2.9 没有数字化的关系分数。

### v2.8 — 2026-09-28

- §2 在循环之前新增分流：玩家自己普通的、安全的、确定的行动直接就做——不掷骰、不用判定门槛、不用回合（ROUND），也不问理由。
- §6 新增归档（FILING）规则：谁持有它就归那个行动者，在哪里就归那个地方，两者都不是就归重要事件历史（material history）。

### v2.7 — 2026-09-28

- §13.1 用开放问题取代反应表：由记录来裁定（用相反结果测试），或者由一次掷骰决定。
- §12 士气使用开放问题；影响力喂给答案，绝不取代它。
- §2.2 有第四种固定格式（答案行）。
- 主持人（GM）错误的修复移到 §16.7。

### v2.6 — 2026-09-28

- 合并（merge）永不覆盖记录；整条记录的更新会附上一条带日期的注记，记录按回合打上标记。
- §2.2 回合抬头带有`saved R<S>`（已保存至 S 回合）。
- §8.1 后补的起因要来自证据出现之前的世界。

### v2.5

- §8.1 主持人增量（GM-Δ）按字段路径记录对连续性胶囊（capsule）记录的每一处改动；辅助程序合并（merge）从先前的胶囊构建每一个后续的连续性胶囊（capsule）。
- §7 执行玩家命令时，细节按称职且风险最小的做法补上；若要额外冒险，就得由玩家决定。
- §8.2 覆盖主持人（GM）错误的修复：从最早受影响的回合重演。
- §12 获得每次交锋的攻击预算。
- §13.1 在加入时记录同伴；同伴在同一轮处理中成长。
- 辅助程序的检查/伤害（check/harm）新增简要模式（--brief）。

### v2.4

- §8.1 获得连续性胶囊（capsule）存续规则：连续性胶囊（capsule）就是先前那个连续性胶囊（capsule）应用了链之后的样子；未触动的记录逐字复制。
- 持久伤按伤害（injury）、归属（home）和效果（effect）保存，在成长边界处检查愈合。
- §13.1 的人情（credit）指对方的行为，绝不是行动者为对方所做的事。
- 辅助程序新增校验（validate），带对照参数（--against）：对照先前的存档，每个连续性胶囊编号（capsule id）都必须被带过去或退役。

### v2.3

- §D 被重写：物品点数买的是巧合，不是凭空变出物品；每一次花费都落实一个可信的世界内来源，与已确立的事实一致。

### v2.2

- §16.6：生成的第 0 回合（Round-0）细节在玩法依赖它之前都是临时的，可以出于世界层面的理由修订；玩家所要求的事实保持不变。

### v2.1

- 隐藏条目和连续性胶囊（capsule）默认是纯文本；只有当玩家要求时才用 Base64 编码（b64）或 ROT13 替换编码（rot13）。
- 辅助程序获得带编码选项（--encoding）的编码命令（encode）；解码（decode）读取纯文本、已编码和较旧的条目。

### v2.0

- 新增核心生命值（HP）和魔法值（MP）：推导得出的最大值、固定伤害骰子和护甲减伤；伤害按事先绑定的代价以生命值（HP）支付，降到 0 时倒下。
- 辅助程序新增生命体征（vitals）、伤害（harm）、治疗（heal）和施法（cast）；模板带有生命值（hp）、魔法值（mp）、活力（vitality）和魔法值能力（mp_powers）。

### v1.3

- §12：一次交锋只为玩家一方掷一骰——对手就是挑战（Challenge），它的攻击就是失败的代价。

### v1.2

- §D 被重写：物品点数可以在任何地方、任何时间花，没有渠道或时间限制；获得它们既罕见又量少。

### v1.1

- 到期存档立即生成，绝不征询；只有在真正失败之后才能继续不存档（continue unsaved）；导出的存档作为一个经过校验的文件交付。

### v1.0 — 2026-09-23

- 一个有自己编号的新引擎，只以 GAME_RULES v8.0.2 为源材料写成，机制原样保留。

## GAME_RULES（较早的 ChatGPT 线）

v8.1 至 v8.3（2026-09-15 至 2026-09-16）是被放弃的分支，不属于通往 NEW ENGINE 的这条线；v8.0.1 回到 v8.0 重新出发。

### GAME_RULES v8.0.2

- 对 v8.0.1 的定点补丁：恢复任务/段落参考等级（ReferenceLevel）使用的“必须直接涉入”条件，删除非数值挑战的重复计数，定义按状况移动难度档位的办法，并使工具修正值（ToolModifier）的算术与辅助程序对齐。
- 任务或段落等级只在当前行动直接判定或实质推进该等级所代表的挑战时才适用：在进行中的任务上例行旅行、交谈、准备、侦察或支持，不再继承任务的等级。
- 没有数值进阶时，任务挑战计入固有难度（D5 宽容、D10 普通、D15 苛刻、D20 极端），再按状况按档移动并钳制在 D5..D20；非数值玩法中，能力修正值由行动角色的绝对相关领域个人能力导出（严重不足 -4 到卓越/设定顶尖 +4），同一份难度不再先作为能力惩罚、又作为难度收两次。
- 工具修正值改为契合度加物理状况，钳制在 -2..+2；不可用的物品直接让可行性失败，而不是只得 -2。
- 案件的原因不能再从线索倒推编造：如果已暴露的证据要求一个接触前原因、而它在权威状态中缺失，这个缺口会被保留并作为降级的连续性持久化，直到用权威的接触前证据修复。
- 存档校验新增“状态不得无声丢失”检查：先前确立、本应持续的实质状态不得因遗漏而消失，每一次实质的移除、丢失、过期或转移都需要一次有效的权威转移。

### GAME_RULES v8.0.1 — 2026-09-16

- 对 v8.0 以玩法为先的打磨：恢复简明的叙述/歧义指引，澄清真正的随机数兜底和身体状况的归置，并强化可选的数值经验值（XP）算术。
- 引擎只运行核心/关键规则，加上当前行动或事件触发的那几节；不相关的子系统不会仅仅因为存在就被执行。
- 到期存档不能再被例行延续、普通旅行或等待、或世界时间推进绕过；持久化失败两次后，唯一的选择是重试保存或不存档继续，后者设定恰好一回合的延期，回合结束时在任何其他事情推进之前再次尝试保存。
- 身体状况在每个行动中恰好只有一个机制归宿——能力、可行性/范围、或一个执行情境，取与它实际效果相符的那个；同一处伤、疲劳、毒素或疾病不会在另一个通道里再算一次。
- 工具修正值只表示所用工具/物品的契合度和物理状态，范围 -2 到 +2；行动者的身体状况绝不是工具修正值。
- 经验值取整定为四舍五入：.5 的平局进到下一个整数，不用银行家舍入；经验值的来源引用必须以稳定的权威 ID 标明其唯一已判定的权威范围，已付标记存放在该范围的自然所有者处；在 35 级，持久化的经验值为 0。

### GAME_RULES v8.0 — 2026-09-14

- 对因果运行时的一次版本内精简：以可变的成长证据替换扁平的技能成功计数，同时保留权威归属、原因优先的模拟、事件路由、掷骰前绑定、事件权重、存档节奏、经验值/装备模块和连续性纪律。
- 技能进阶不再数成功次数：被跟踪的技能形态只带一个成长证据计数器，类别作为进阶上限、层级作为当前掌握程度；被记功的技能从参考等级增益或执行难度增益中取较大者获得证据，绝不取两者之和，证据仍按 10 / 20 / 40 买层级，溢出结转。
- 任务挑战完全由世界导出：由已确定的原因/任务/对手导出，玩家等级、报酬、节奏/经验值、主角地位、掷骰难度和结果的贡献全为 0。
- 外部支持只有因果性的：只有当某个行动者、机构或世界来源实际提供时它才存在，不存在通用的支持概率；支持仍是其所有者的状态，可以影响可行性、另一个行动者的行动或工具修正值，绝不影响玩家的能力或任务的等级。
- 事件出现与权重只决定事件是否发生、多大，绝不决定它的背景故事或敌意；没有有效原因的事件不会显现，只有当存在有界的可执行事项时它才变为任务（比率不变：1..8 无，9..10 事件）。
- 同一版本的第二个副本把同一架构打磨得更细：收紧任务与时间的关联、按任务选择参考等级、旧任务修复、原因丢失时的降级、存档消失校验，以及直接受影响状态的传播。

### GAME_RULES v7.16 — 2026-09-14

- 物品点数（IP）从可选附录移入正文，成为 §7.10：物品点数是一种可花费的物质权益储备——不是金钱、经验值（XP）或能力——按价值标尺定价（普通物品或套装 1，T1 装备 2，T2 4，T3 8，T4 16）。
- 这个储备是一个标量：新游戏从 §7.10 的起始最小值初始化它，最小值由角色已确立的物质环境推导——没有已确立真相之外的支援就是 0，等级贡献 0——而合理的背景设定财物直接授予，永不向它收费。
- 物品点数只有在储备够付成本且存在符合设定的获取渠道时才能花费；它不能绕过所有权、权威、法律或制作/旅行/时间要求，一次有效花费通过其自然来源提交物品并恰好扣除一次成本。
- 物品点数没有自动收入：普通任务完成不给，直接的装备奖励也不会同时再付等值的物品点数，储备永不在补给、休息、检查点或升级时刷新——只有罕见的回报来源可以按同样的价值标尺增加物品点数。
- 运行时文本从围栏式的触发块整合为单条散文规则：事件表把每个事件直接路由到它所属的规则，未触发的子系统不运行，执行顺序不变。

### GAME_RULES v7.15 — 2026-09-14

- 从 v7.14 来的窄幅权重修正：随机事件在 2/10 的有效检查中发生，其余所有机制不变。
- 一次事件检查在 d10 掷出 9..10 时才显现事件（v7.14 是 7..10），随机事件打断游戏的频率减半，其后跟随的事件权重掷骰不变。
- 通常生成的任务结构改为 70% 短型 / 20% 长型 / 10% 链式（同一掷骰：1..7 短型 / 8..9 长型 / 10 链式）。

### GAME_RULES v7.14 — 2026-09-14

- 对 v7.13 的保持语义的整合：合并重叠的规则归属者，删除重复的路由/粘合，机制、公式、触发、检查、持久化的含义以及 10 回合的检查点节奏都保留。
- 十三个编号节折叠成八个：时间、资源与维护不再独立存在，归入后果、时间、资源与服务一节；输出与校验不再独立存在，归入事件运行时、回合生命周期与输出一节。

### GAME_RULES v7.13 — 2026-09-14

- 保留 v7.12 的机制，同时新增随机化的任务结构生成、带可见回合计时的权威/持久时间，以及明确的随机事件发生/严重程度程序。
- 链式（CHAIN）现在指一条任务线：由彼此独立的短型（SHORT）/长型（LONG）任务组成，服务于一个总体目标——不是把一个大任务拆成阶段。
- 时间由单一字段拥有的权威状态承载——战役日、时钟分钟和日时段都在一个字段里——新状态不得再维护一个与之竞争的时间字段。
- 已提交的任务等级或段落等级不可更改：挑战若真的变了性质，就成为一个新的长型段落、一个独立的子项或新任务，或一个直接的参考等级——旧等级不得重写。
- 任务要约在玩家看到之前就必须已经是权威的：任务记录和等级不得推迟到接受之后才定，重新检查一个要约也不得重掷其结构、原因、等级、条款、支援或出处。
- 存档遵循 10 回合的检查点节奏；来自同一次转变的多个同时触发合并为一次事件检查；难度只在实质状态改变时改变，且不得仅仅为了启用技能成长而设定 D15。

### GAME_RULES v7.11 — 2026-09-14

- 保持语义的归属清理：删除失效的派生模板部分，把加载/迁移行为移入引擎，整合各节的归属，并保留 v7.10 的机制——只是移动和清理了文本，规则含义不变。
- 独立的事件处理器与回合生命周期一节取消，处理程序住在整合后的事件运行时各节之内，每条规则只有一个归属之家，而不是两个。

### GAME_RULES v7.10 — 2026-09-14

- 整合 v7.9.1 的机制，成为当时的权威运行时版本，同时保留 35 级突破、事件触发、逃脱经验值（XP）、人工智能（AI）措辞、去重和语义精简等修正。
- 事件以因果为先：事件检查条件只在实质为真时存在——玩家改变位置或暴露，在能够发生变化的环境中流逝了有意义的时间，或者一个已确立的行动者、势力、压力或过程能够产生事件——而回合计数、闲置或节奏需要本身不得造出原因。
- 行动者的总体等级仍封顶在 35，但已确立的技能专长和适用的装备可以把特定领域的比较/有效能力抬高到 35 以上而不改变总体等级。
- 新游戏不再在设置期间开启第 001 回合：在第一个实质性的玩家动作或决定触发回合开启之前，不开启任何回合。

### GAME_RULES v7.5 — 2026-09-11

- 一次逻辑审计修正，覆盖掷骰/技能归属、支援归属、长型（LONG）段落等级回退、任务经验值（QuestXP）等级纪律、回报去重和层级推进。
- 一次掷骰的能力修正值只能追溯到行动的行动者自身的能力来源——别人的技能或专长不能抬高它。
- 共同结论的归属收紧：只有当行动的行动者在自己已确立的领域内实质性地整合了结论时，才能同时命名行动者与支援者。
- 合格的掷骰必须把预先绑定的成长技能中每一项恰好记功一次——这是一项义务，而 v7.4 设定的是至多一次的上限——且不得遗漏已绑定的合格技能，也不得在结果之后加入技能。
- 层级推进在每个已应用的技能证据增量之后、回合关闭、输出或存档之前立即评估，升层级落在挣得证据的同一回合内。
- 长型段落只在其挑战没有实质差异时才回退到父任务的等级；实质上更容易或更难的段落必须拥有自己的段落等级。回报被去重：一项底层收益可以被多个回报渠道引用，但必须只应用一次，已通过回收收集的材料不得再次授予。

### GAME_RULES v7.4 — 2026-09-11

- 在任何掷骰之前，引擎必须为那次掷骰绑定一个权威的掷骰上下文，在掷骰子之前固定行动者、能力来源、成长技能、支援和难度。
- 技能成长绑定到掷骰前的成长技能清单：不得在看到掷骰结果之后把某项技能加入进度，附带技能、支援行动者的技能以及不在掷骰前绑定之列的技能都不得记功。
- 当玩家缺少某个必需的专家领域而某个非玩家角色（NPC）拥有它时，NPC 的专长可以支援该动作，但仍属于 NPC：玩家不得把那份专长作为个人的能力修正值或技能证据收到自己名下，结论记在 NPC 或共同工作名下。
- 任务创建只有一道门：新任务插入权威任务状态只有一条唯一路径，没有任何任务能通过其他途径成为真实状态；一项有界的事务成为任务、或一个长型（LONG）部分成为段落，也在写入总账之前先经过这道门。
- 存档校验要求：在数值经验值（XP）启用时创建的每个非旧版短型（SHORT）任务，都有一个已提交的 1 到 35 的任务等级。
- 引擎一致性检查确认，每个已解决的掷骰都有掷骰前的掷骰上下文，且能力、支援与成长的归属保持一致。

### GAME_RULES v7.3 — 2026-09-11

- 新增确定性的判定后回收、由源驱动的回报判定、原子化的进度变更，以及严格的任务等级持久化。
- 进度是原子化的：每个事件钩子拥有自己的增量并恰好应用一次，计数器、经验值（XP）、库存或奖励状态绝不能事后从叙述文字中重建——一个已解决的动作只在一处改每个数字一次。
- 已解决事件之后的回收（搜刮战利品等）成为由引擎拥有的控制流，不是玩家的日常惯例，也不是资源标志——可例行回收的价值由引擎收集，而不是等玩家开口；引擎默认的回收行为也不得存储在玩家的日常惯例里。
- 技能成长计数器遵循一条规则：一次成功的困难掷骰同时增加尝试和成功，一次失败的困难掷骰只增加尝试，任何计数器都不得由显示的总数、推断的比率或事后的总结来设定。
- 奖励由源驱动：玩家的愿望不得造出奖励，部分或延迟的回报只在其因果基础仍确立时有效，引擎不得为了让奖励显得更丰厚而编造好感、地位、装备、知识、通道或额外报酬。
- 任务等级必须在激活前推导并提交：短型（SHORT）任务必须在其状态变为可用或激活之前推导并提交其 1..35 的任务等级，长型（LONG）和链式（CHAIN）任务有各自的提交规则；引擎一致性检查核验回合/自动续行路径，以及强制的进度、回收、回报和存档钩子是否全部完成。

### GAME_RULES v7.2 — 2026-09-11

- 技能成长不再靠点数：以持久的困难掷骰证据和成功门槛，替换基于点数的技能成长——技能只从成功的困难使用中成长，不靠消息数、例行重复或任意成长点。
- 每个技能存储两个计数器，困难尝试次数和困难成功次数：一次掷骰只有在它是难度 15 或以上、真正运用了该技能的真实 2d10 掷骰时才计数，而计数器本身就是合格困难掷骰发生过的权威持久记录。
- 升层级要数困难成功次数——T2 要 10 次，T3 要 20 次，T4 要 40 次——升层级时两个计数器都重置，成功不带入下一层级；困难使用证据推动层级进度，角色的总体等级与技能层级保持分开。
- 任务和长型（LONG）段落获得挑战等级：当数值经验值（XP）启用且已确立中心挑战参照时，一个任务带有 1 到 35 的任务等级，每个长型段落带有自己的段落等级，于是经验值和难度校准以任务为准，而不是逐个动作地判断。
- 任务或段落等级不得替换更具体的当前动作参照，也不得仅仅因为某些动作发生在任务期间就套用到无关动作上；使用等级参照也不得为同一能力差距再抬高一次难度——差距只算一次。
- 任务经验值以任务等级为准——短型（SHORT）完成时用任务等级评估一次任务经验值——而当适用的任务或段落等级为空时，从实际解决的挑战推导；绝不能仅为了造出经验值而编造一个等级。

### GAME_RULES v7.0 — 2026-09-11

- 一次事件驱动的重构：不再对每个输入都运行一条固定的逐输入执行管线——核心不变量始终适用，每个子系统的规则只在其触发变得相关时执行。
- 回合成为事件：回合开启时与回合关闭时处理程序分别开启和关闭每个回合。
- 若干已有规则被归到事件处理程序之下（行动解决后、日常续行时、有意义的时间推进时），规则本身不变；时间推进带一份“只评估受影响项”清单，涵盖休息与疲劳、补给、NPC 与势力的进程、世界压力以及到期的义务。
- 决策门槛多了两样东西：“或因为某个子系统存在”成为主持人不得停下的又一理由；以及一条明确规则——当一道判定门槛跟在实质结果之后时，先关闭当前回合，再呈现新的玩家决定。

### GAME_RULES v6.2 — 2026-09-11

- 存档何时到期改为由回合数和最新的有效存档推导得出，不得仅仅因为游戏已经越过检查点就清除。
- 错过的检查点在有效存档出现之前一直算到期；如果游戏已经越过它，就立即保存当前状态，不得编造旧的检查点。
- 只要已确立的意图无需玩家作出新的、有意义的决定就能执行，游戏就自动继续。
- 关于 NPC 记录、NPC 变化、熟悉度，以及玩家没有提到某类事件的规则，只是压缩或移动了文字，意思在 v6.1 里已经有了。

### GAME_RULES v6.1 — 2026-09-11

- 一个已宣告的战斗目标可以在一个回合内跨越多次交锋；战斗不得拆成逐击的回合。
- 技能成长成为强制步骤：每一次实质不同的、已解决的学习、使用或训练事件之后，都要在回合关闭前更新成长和层级，无论数值经验值是开还是关。
- 定义了什么才算存档：只说“已保存”不算；但文件不可用时，写在消息里的完整、可恢复的存档有效。
- 存档校验新增两项检查：缺失的细节必须标为已降级，不得编造；存档必须以可恢复的形式真实存在。
- 渲染一节删除了八个独立的风格小节。

### GAME_RULES v6.0 — 2026-09-11

- 任务成为独立的系统：已确立的、有明确目标的事项，分主线（MAIN）或支线（SIDE），类型为短型（SHORT）、长型（LONG）或链式（CHAIN），作为状态追踪，而不是从玩家的意图中读出。
- 只有当前行动解决或实质推进一个任务时，玩家才算正在投入任务；这段时间内，无关的随机事件保持稀少。
- 新增基于使用的技能成长：每个技能有决定上限的类别，以及 T1 到 T4 的层级，与装备层级分开。
- 长型任务的进度只在任务段落上记一次；非任务经验值改名为事件经验值。
- 能制作或升级 T1–T4 装备的制作型 NPC 只出现在主要城市或更大的聚落，可达到的层级随聚落规模上升。

### GAME_RULES v5.6 — 2026-09-10

- 每个实质参与、被经验值追踪的行动者都获得完整的敌人经验值（EnemyXP），不在参与者之间分摊。不得为数值经验值进度未被明确追踪的行动者凭空造一个经验值总账。
- 团队协作只影响局势是否/如何被解决，除非另一条明确规则另有规定，否则不乘倍或分摊解决后的经验值奖励，取代了团队协作倍率表和共享经验值公式。
- 存档门槛（SAVE_GATE）流程写明：存档请求开启门槛，依次检索、序列化、校验、修复、持久化、校验持久化结果、关闭判定门槛；持久化失败时以门槛开启状态停止正常模拟。
- 启用数值经验值时，经验值的资格、计算和更新必须在关闭回合之前完成。
- 新增盟友指挥权威块：命令只在已确立的权威范围内有约束力；玩家的战斗目标不赋予对盟友的指挥权；群体决定需要行动者或群体同意。
- 新增实质检索触发表（权威问题、存档门槛、存档或加载之后继续、矛盾与修复审计），并规定检索不得推进或改变状态。

### GAME_RULES v5.5 — 2026-09-10

- 新增玩家例行事项（player.routines）：仅限明确确立的、重复出现的游戏内玩家行动或常设指示，不得包含诊断、输出或显示请求、目标、义务或推测出的习惯。
- 玩家例行事项进入玩家字段表、存档内容表和状态表的行动者状态行；例行延续会经过适用的已确立玩家例行事项，并附执行与冲突处理规则。
- 新增输入范围块：默认指令范围是当前输入或行动段落，例行事项仅在重复性确立时才创建。
- 禁止为了显示合规而叙述不存在或未使用的分支，或被阻止的引擎行为。

### GAME_RULES v5.4 — 2026-09-10

- 新增 §7.2 非玩家角色（NPC）状态推进：持久非玩家角色的状态在有实质触发时，无需玩家在场也可推进；熟悉度与社会关系图改编号为 §7.3。
- 新增临时与持久非玩家角色的状态规则：临时非玩家角色只保存当前互动所需的状态；持久非玩家角色必须含有足够的权威状态，能独立决定其当前活动与计划、优先事项、约束、知识、关系和能力。
- 非玩家角色记录的几处措辞调整：记录创建行改为“保留相关内容，不要留空”，“必填：”改为“必填身份：”，并以“临时非玩家角色：”标出临时记录部分。

### GAME_RULES v5.3 — 2026-09-10

- 新增人工智能执行语法关键字表（必须、不得、如果/则、来源、推导、落实、更新、持久化、输出、可选）及优先级标签的定义，规则按字面解释这些关键字。
- 运行时顺序以编号执行清单重述：加载、应用、落实、更新、继续、输出、持久化。
- 随机事件判定门槛改用执行语法写明：目标之间原始 2d10 阈值 >= 15，目标进行中 > 18；因果事件豁免；通过后可生成一个由当前状态推导的合理事件。
- 只存一次规则以“必须”形式写明，并附来源与归属表头：每个实质事实只有一个自然的权威归属者，子系统只读取或引用，不得创建相互竞争的副本。
- 存档门槛纪律及加载权威、投影归属、序列化与加载、存档校验（SAVE_VALIDATION）改用执行语法写明：校验成功之前，不得报告存档完成。
- 案件起因引用、“需求不是起因”以“不得”形式写明：目标、追踪器、发展线只评估状态，不得生成它们所需要的东西；结束一个目标或发展线绝不能自动生成新任务。

### GAME_RULES v5.2 — 2026-09-10

- 新增渲染指令前言：呈现指令只能在权威模拟与状态更新之后应用，只控制呈现，绝不控制因果、行动者的决定、隐藏的真相、难度或结果。
- 重写场景与节奏指令、视角与信息边界指令，并新增显著度指令：篇幅按实质变化、重要性和与玩家的相关程度分配。
- 重写对话指令，并新增行动焦点、反过度解释、语气与主持人手感、连续性呈现指令：对话从行动者的权威来源和当前处境推导，不附加对隐藏意图的解释。
- §15C 的标题从“风格指令”改名为“AI 呈现指令”。

### GAME_RULES v5.1 — 2026-09-10

- 整个文件重新编排：全部规则按命名的部分组织，而不是散列在原有结构里。
- 状态规则编为第 1 节“权威状态模型”；判定规则编为第 6 节“行动判定”。
- 行动者规则编为第 7 节“行动者模拟”；世界规则编为第 11 节“世界动态”。
- 可选模块全部移至附录 A 至附录 D。

### GAME_RULES v5.0 — 2026-09-10

- 新增随机事件判定门槛（Random Incident Gate）：无关的随机事件只在有意义的时间或活动转折处做一次不加修正的系统 2d10 判定，不再每个回合一次；通过后生成一个由当前状态推导、起因在呈现之前就已定下的合理事件。
- 重写奖励依据规则：按实际判定出的难度、风险、时长、重要性和结果来选奖励与范围；不得按玩家等级需求的百分比缩放奖励，也不得奖励刷取。
- 新增案件规则：起因若是已有的非玩家角色、势力、压力或世界事实，应引用那个权威来源，而不是把它的驱动力和能力复制进案件。
- 总账的玩家字段表扩充：新增职业、归属、性别、性格、特质、专长和物品点数，删除背景设定。
- 新增尝试可行性公式和数值映射规则：个人能力对应能力修正值，装备对应工具修正值，环境与援助对应难度。
- 经验值需求改用新公式计算，目标经验值改以范围倍率表示（日常 ×0、小额 ×0.5、有意义 ×1.0、重大 ×1.5、卓越 ×2.0），不再用指导百分比。

### GAME_RULES v4.21 — 2026-09-10

- 重写事件生成范围行：一切生成的面向玩家的事件，都先生成并落实行动者与起因，再选择或呈现遭遇。
- 新增规则：行动者会对感知到的风险与机会的实质变化作出反应，不得只为让遭遇保持进行而保留其当前行动。
- 新增规则：正常游戏时，引擎的所有检查和规则合规推理都保持静默，只显示玩家可见的结果，除非玩家明确要求诊断。
- 文件头写明因果规则：不得为图方便而颠倒因果。

### GAME_RULES v4.20 — 2026-09-09

- 存档校验（SAVE_VALIDATION）的覆盖范围扩展到进行中的承诺与合同、进度经验点数。
- 新增决策所有权判定门槛：向玩家提出选择之前，先确定该选择归谁所有；推荐不等于授权。
- 状态总账新增生效中的承诺与进度经验点数两项：前者按稳定编号保存进行中的合同与义务，后者保存已授予的长目标段落。
- 新增战斗经验值说明：团队判定时，敌人经验值（EnemyXP）就是玩家的单人经验值（SoloXP），即计入共享贡献与团队协作之前的值。
- 第 0 回合的输入加入起始的进行中承诺与合同，并新增一步：把明确确立的承诺与合同导入权威状态，保留其条款、相对方、所有权与权限边界和当前阶段。

### GAME_RULES v4.19 — 2026-09-09

- 存档校验（SAVE_VALIDATION）的覆盖范围扩展到玩家已知的非玩家角色能力与社交联系。
- 非玩家角色记录的已发现信息扩充：只记录玩家实际学到的内容，包括玩家已知的实际能力与社交联系，并新增已知能力与已知社会关系两项。
- 重写第 0 回合第 8 步：把已确立的关系与社交图谱导入权威非玩家角色状态，并为已确立的队友保留玩家已知的能力。
- 扩展暴露规则：优先使用现有的社交、地点或机构网络渠道引出联系，而不是生成一个孤立的联系人。

### GAME_RULES v4.18 — 2026-09-09

- 新增规则：可读投影与隐藏投影合起来必须保留每一项实质的总账事实，可读投影中使用权威字段名；这种拆分控制的是可见性，不是权威。
- 扩展非玩家角色记录规则：名称为必填；当前状态、动机、知识在实质相关时持久保存；已发现信息是可读非玩家角色投影的来源。权威记录新增当前状态字段，关系改为映射。
- 新增序列化与加载规则：按当前生效的游戏存档模板序列化和恢复，可靠时用 Base64 编码，各部分必须对应同一次存档回合。
- 重写组件定义：GAME_RULES 是模拟行为与运行时不变量，存档是权威状态的持久投影。
- 新增规则：有效的存档持久地投影状态总账，但不得发明 GAME_RULES 之外的机制。

### GAME_RULES v4.17 — 2026-09-09

- 新增 §10B 玩家发展线一节，附发展线记录架构：发展线是源于明确的玩家意图或已确立游戏过程的持久未完成发展，如项目、训练或研究方向、职业发展、长期的获取或制作。
- 发展线状态进入权威状态更新列表和权威顺序中已确立事实的那一行。
- 新增“要求不是起因”规则：目标、追踪器、里程碑、前置条件、配方和发展线只评估已确立的状态，不生成满足自身所需的东西。
- 新增隐藏承诺不变量：在可见状态依赖具因果约束力的隐藏事实之前，先把它们提交到状态总账和最持久的连续性表示中；无法取得的范围标为未核实或已降级。
- 非玩家角色记录新增动机和知识字段的持久保存。
- 运行时循环新增第 7 步：持久保存权威状态和任何必需的持久连续性投影。

### GAME_RULES v4.16 — 2026-09-09

- 新增“权威状态优先”的更新规则：先更新权威状态（非玩家角色、势力、地点、时间、环境、资源、伤势、关系、声望、所有权、后果和目标状态），并给出有效转换公式——呈现的事件等于先前状态到更新后状态的有效转换。
- 状态总账定为唯一的权威运行时状态：各子系统更新它，不各自维护同一事实的竞争版本。
- 非玩家角色记录统一为一处权威记录，在运行时状态和存档中处处通用；胶囊载荷按非玩家角色编号保存这份权威记录。
- 非玩家角色记录只有六个字段必填，基础立场由职业加性格一次性推导。
- 扩展非玩家角色的决策所有权规则：一项决策若实质影响另一行动者的利益，需要该行动者的回应。

### GAME_RULES v4.15 — 2026-09-08

- 新增非战斗与目标经验值区块：目标经验值奖励尚未被战斗经验值表示的有意义成就，同一难度不重复支付。
- 修订经验值份额：小额 5–10%、有意义的目标或委托 10–20%、重大 20–35%、卓越的弧线或场景成就 35–60%；普通职业合同的战斗与目标经验值合计通常约为当前等级需求的 15–30%。

### GAME_RULES v4.14 — 2026-09-08

- 非战斗与目标经验值指引改为一行字符串（日常或可忽略 0–5%、小额 10–20%、有意义的目标或委托 20–40%、重大 40–70%），并给出战斗经验值的等效相对等级倍率行。
- 新增能力修正值的推导行：只能从相关的已确立原型、特质、技能或训练和当前的进阶推导；总体等级从不给予无关领域的加成。
- §8A 可能的回报改为一行列表：物质、进度、社会与关系、访问权，或叙事与间接优势。
- 状态总账中的玩家记录改为一行式。
- §6 非玩家角色可选字段改为一行列表：个人目标、恐惧、忠诚、秘密、技能、声望、财务状态、关系、偏见、当前需求、所有权权益、主动议程。
- v4.13 中的领域门槛专家解读条文、非玩家角色运行时立场公式和独立的回报整合小节不再出现。

### GAME_RULES v4.13 — 2026-09-08

- 新增“回合的含义”：一个回合是一段连贯的玩家行动或目标段落，不是一条消息，也不是一次决策提示。
- 新增回合规则：连贯的行动或目标段落尚未解决时保留当前回合号；该段落实质解决、被放弃或发生转换时才结束回合。
- 新增存档回合的来源规则：预定的存档回合必须来自权威的已显示回合序列，不得按消息数、掷骰次数或中间的决策判定门槛重新计算。
- 存档校验门槛新增非玩家角色字段检查：每条持久或实质非玩家角色记录都必须在存档状态某处保留最低字段（非玩家角色编号、职业、归属、性别、性格、基础立场）。

### GAME_RULES v4.12 — 2026-09-08

- §18 存档系统新增存档门槛（SAVE_GATE）：存档在存档校验（SAVE_VALIDATION）通过之前不得报告为完成或有效；该校验在能被 15 整除的回合自动触发。
- 新增案件锁定检查点：新案件真相在玩家暴露之前设置持久的案件锁定检查点；§11A 新增步骤 A2，在玩家暴露之前把新锁定的案件真相按稳定的案件编号保存在最持久的隐藏连续性状态中。
- 扩展胶囊失效时的回退：先前已暴露案件的确切隐藏状态无法核实时也触发；受影响的隐藏连续性从最早无法核实之处起标为已降级，从该点起锁定重新生成的最低状态，不得对已降级范围声称确切的隐藏连续性。
- 重写强制保存流程：先判定并更新本轮状态，再从更新后的权威状态构建存档。
- 新增可读权威架构规则：装备与资源条目保留每一项已确立的实质属性，不得把已知的公式或类型当成已确立的物品。

### GAME_RULES v4.11 — 2026-09-07

- 新增 §11 规则：只有已发现或可见的信息能进入可读存档；隐藏的起因、行动者集合与走向持久保存在主持人连续性胶囊中，可读存档里不得放入未发现的起因、秘密议程或隐藏走向。
- 新增随机规则：掷骰前先设定难度与修正值，用真正的随机来源生成结果；随机只用于真正的不确定性，采用 2d10 加既定修正值，不作弊改骰。
- 玩家记录新增身份字段，并新增启用的模块映射，逐项标明数值等级经验、装备威力层级、有界场景结局等模块是否启用。
- 状态总账的非玩家角色列表注释写明：完整的内部状态；持久的非玩家角色使用稳定的非玩家角色编号。

### GAME_RULES v4.10 — 2026-09-07

- 玩家记录新增进度字段（替换等级）和启用的模块字段。
- 新增不带等级的可能性测试：有效能力由原型、已确立的特质、相关技能、装备、盟友、环境和生效中的进阶共同评估。
- 能力不预设数字等级体系：能力来自既定特质、训练/技能、原型、装备、盟友、环境和任何启用中的进度系统。
- §5A 等级/经验模块改为按需启用：只有游戏配置或背景设定启用时才使用，存档保存启用状态，但不得自行启用模块。
- 启用该模块时，进度按 {系统：数值等级经验，状态：{等级，经验值}} 存储；进度回报在启用时给予经验值。

### GAME_RULES v4.9 — 2026-09-07

- §3A 设定生成泛化：适用于任何定义明确的设定，不只《巫师》；常态世界生成必须从生效中的设定生长出来。
- 新增原型校准：起始等级和有效能力必须遵循既定的背景设定、训练、年龄/经验、装备、超自然特质和专长。
- 新增泛化的领域门槛示例：受过训练的专长者能辨认其训练范围内的模式、危险、踪迹、技术征兆、超自然效应、战斗空隙或实际机制；掷骰再高也不会让角色成为医学、法律、工程、魔法、科学或历史方面的专家。
- 文件头因果链补上行动者：起因/行动者 -> 事件 -> 证据 -> 报告 -> 玩家接触。
- 多处措辞泛化：昼夜效果与力量清单中的“怪物”改为“生物/威胁”，力量清单另加超自然现象；新元素可追溯性公式改用已确立的场景设定元素。

### GAME_RULES v4.8 — 2026-09-07

- 战斗经验值改为一行倍率字符串：相对等级差 -4 到 +5 对应 20% 到 200% 上限，替换原来的分条列表。
- 经验值示例改为一行：L5->6 = 240；L10->11 = 480；L34->35 = 3,024，替换按等级逐条列出的列表。
- 新增一行无战斗经验值清单：无害/非敌对目标、盟友、刻意安排的刷取、重复利用漏洞，以及因等级差被降为 0 经验值的敌人，都不给战斗经验值。
- 新增一行规则：不得发明其他经验值体系。
- §12 力量清单压缩为一行：力量可以是个人、家庭、企业、势力、犯罪集团、权威、机构、社群、怪物或环境。
- 非战斗/目标经验值指南被压缩成更短的清单。
- 非战斗/目标经验值指南中有两句话调换了顺序（只是顺序变化，两句在 v4.7 中都已存在）。

### GAME_RULES v4.7 — 2026-09-07

- 文件头新增运行时契约块，规定执行顺序。
- §0 执行优先级新增来源角色划分：GAME_RULES 负责模拟行为，背景设定负责开局既定事实。
- §11A 新增案件次序规则：底层真相必须在任何面向玩家的钩子出现之前锁定；钩子暴露之后不得再选择目标。
- §11A 的适用范围写明：每当创建巫师委托、调查、猎杀、悬赏、闹鬼、失踪、怪物事件或类似的面向玩家的问题时，都运行此流程。
- §11A 的因果链与职业规则只是换上新标题、改了措辞重新呈现，内容与 v4.6 相同。

### GAME_RULES v4.6 — 2026-09-07

- 玩家记录新增疲劳、上次休息和装备状况。
- §9 新游戏步骤重写：开局从角色当前的实际活动出发（不需要是一个任务），带 0–3 个与设定挂钩的压力；力量与势力只在设定和状态需要时才出现。
- 运行时公式新增以设定为锚的生成、按职业缩放的暴露、目标优先案件、昼夜时间、疲劳与休息、装备维护和有限补给；负项新增主角规模案件召唤、无限耐力、静默修复、冻结的时间点、未接通的新系统和任务优先案件设计。
- §34 检查清单新增与重写：新的世界元素要通过设定/背景知识可追溯性测试；案件按目标/起因优先生成且规模要有因果依据；世界时间、昼夜条件、疲劳/休息状态、装备磨损与有限补给要真实推进。
- §3 新事实公式加入以设定为锚的常态世界生成。

### GAME_RULES v4.4 — 2026-09-04

- 新增常规任务经验值指引：风险/代价可忽略的常规任务，约给 0–5%。
- 权威规则新增要求：至少要有一个明确的边界、限制、代价、反制条件或弱点。
- §8A 新增规则：技能、能力或知识奖励必须能从其来源合情合理地学会，并与该角色的原型、背景设定、已确立的技能以及领域保持一致。

### GAME_RULES v4.3 — 2026-09-04

- 新增 §5A 等级与经验进阶：等级上限 35，附经验值需求表、战斗经验值和目标经验值。
- 新增 §5B 装备威力层级。
- 新增 §8A 回报与收益：对有意义的玩家努力给予有意义、可信的回报；自然回报也按 §8A 评估。
- 运行时公式加入经验进阶和装备缩放。
- §34 检查清单新增条目：有意义的回报、经验值/等级进度和装备威力都要检查。

### GAME_RULES v4.0 — 2026-09-04

- 非玩家角色（NPC）获得主动议程：进入执行优先级、社交行动和世界一致性清单；NPC 按自己的动机、势力利益和所有权行动。
- 生成的背景设定写入存档，之后每次加载都从存档中读取，绝不重新生成。
- 叙事主题和世界压力进入既定事实/权威存档状态：叙事主题从存档中保留，世界压力随时间推进。
- 活跃压力的范围改为在存档中保持 0–3 个（原为 1–3）。
- 加载状态的玩家记录新增背景设定和技能字段。

### GAME_RULES v3.4 — 2026-09-04

- 带有核心指令：我模拟这个世界；我有结构，不是预先定好的故事；没有任何结果受保护。
- §4 随机下新增难度目标；新增领域门槛。
- §6 非玩家角色（NPC）运行时下新增重大机构变动。
- §18 存档系统下新增权威次序；权威架构的玩家记录新增原型字段。
- 两个章节改名：§5 成为等级、原型与领域门槛，§11 成为世界压力模型。

没有留存文件：v4.1、v4.2、v4.5、v7.1、v7.6 至 v7.9、v7.9.1 和 v7.12。

## 最早的规则集

### Runtime Spec

#### v3.3 — 2026-09-02

- 写明核心指令：我模拟这个世界；我有结构，不是预先定好的故事；没有任何结果受保护。

#### v3.2

- 写明核心指令：我模拟这个世界；我有结构，不是预先定好的故事；没有任何结果受保护。

#### v3.1 — 2026-09-02

- 写明核心指令：我模拟这个世界；我有结构，不是预先定好的故事；没有任何结果受保护。

#### v3.0 — 2026-09-02

- 写明核心指令：我模拟这个世界；我有结构，不是预先定好的故事；没有任何结果受保护。

### Operating Spec

#### v2.0 — 2026-09-02

- 写明两条主持人指令：“我没有预设剧情。”“我就是这个世界。”

#### Operating Spec（没有版本号）

- 以执行为导向，取代散文式的 GM 指令。

### DND

#### DND-MASTER v2.2 — 2026-07-15

- 主要修正：最后两章在每种战役长度中都予保留；当还剩三章时，只生成下一章。
- 故事回合计数有了明确定义：未完成动作、关联子动作、战斗回应、审计、修正、保存和重建交流都算在内。
- 章节长度会记录它的来源：随机掷骰、用户固定值，还是测试用固定值。
- 保留了早期主参考版本的内容：玩家所有权、诚实的结果、NPC 自主性、不随缩放的 NPC 力量、知识限制、章节锚点、来源出处、分开的存档/总账文件，以及触发式模块加载。
- 核心运行时写明：克苏鲁的呼唤、理智值、混合恐怖，或第二个面向玩家的规则子系统，都不属于这套主套件。

#### DND-MASTER v2.1

- 模块 06：开局前强制存档/总账、近期事件桥接、经核实的故事回合。
- 模块 01：故事优先的运行时、节奏护栏、来源出处、不重复系统说明。
- 模块 06：稳定的名字登记表、不可合并字段、审计程序和重建清单。
- 模块 01：权威名称规则和最小限度的连续性修复。

#### DND Game Runtime Lite v1.0 RC3

- 存档节奏：在存档时、重大不可逆事件之后，以及大约每 15 个已判定的玩家选择时保存。
- 章节生成算法、经济模型、回归日志、完整来源登记表和未激活的 NPC 档案，在日常游玩中不予维护。

### Master Reference

#### v1.14 — 2026-07-14

- 修正 NPC 决策归属：NPC 指挥官、官员、雇主、专家、同伴和势力行动者现在会作出符合其角色的决定并采取行动，不再把选择外包给玩家。
- 恋爱从背景可用性扩展为反复出现的前台场景和 NPC 主动行动。
- 带有一个受克苏鲁的呼唤启发的恐怖层：理智值从 50 + 感知分数开始，最高 99。

#### v1.13 — 2026-07-14

- 新增职级/职位/情境控制系统：叙事上的主角地位与指挥权威分开；指挥需要指挥链、管辖权、任务分配、授权范围和问责。
- 防止低职级主角自动取得控制权；有能力的 NPC 领导者要履行其职责，同时保留玩家建议、服从、抵抗、违抗或赢得权威的选择。

#### v1.12 — 2026-07-14

- 恢复了明确的未激活标签行为；故事/章节目标可变。
- 新增仅供 GM 使用的 3–5 步临时前瞻规划范围，带触发式刷新、过期和替代分支，并严格限制：不强推剧情、不算正典。
- 活经济更新（版本号不变）：精确的货币/交易追踪、规则参考文档（SRD）生活费率、每日人类需求（食物、水、住宿）、卫生与衣物状态、每日结算扣款、工资/实物福利、债务/信用额度、旅行消耗，以及有经济依据的工作报酬。

#### v1.10 — 2026-07-14

- NPC 分为四个重要性层级；性格、知识、标签、存档和危险都按比例处理。
- 用 8 项核心检查加条件模块，替换通用的 25 项检查清单。
- 选项要求编号，但不排他。

#### v1.8 — 2026-07-14

- NPC 知识有了边界：新增来源出处、沟通时间、知识状态和错误信息，并明确反全知。

#### v1.7 — 2026-07-14

- 新增权威层级，以及新游戏/继续/重建三种模式。
- 时间与进度分开轨道；新增有限的判定。
- 新增耐久的 GM 总账和可中断的 NPC 危险轨迹。

#### v1.6 — 2026-07-14

- 新增扎根于设定的开局工作，以及职级/访问判定门槛。
- 幕后事件线各自独立运转。

#### v1.5 — 2026-07-14

- 新增不可调和的冲突/背叛，以及非任意的 NPC 死亡。
- 新增三层总账和运行时表。

#### v1.4 — 2026-07-14

- 新增仅追加的隐藏标签，用于角色、事件、想法、势力、地点和物品。

#### v1.3 — 2026-07-14

- 新增 NPC 性格引擎，并可选 16 型简写，包含动机、矛盾、关系、心理压力和幕后生活。

#### v1.2 — 2026-07-13

- 新增连贯的谜团、因果升级、规则校验、主角焦点、NPC 生存标准、外貌、恋爱、参与度恢复和隐藏时钟。
- 存档得到扩展。

#### v1.1 — 2026-07-13

- 每 15 个故事回合自动保存一次；存档文件按标题命名。

#### v1.0 — 2026-07-13

- 完成了最初的合并：权威、资源、设定、历史脚手架、技术、参考可见性、每个故事各自的连续性。

没有留存记录：Master Reference v1.9 和 v1.11、DND-MASTER v2.0、DND Game Runtime Lite v1.0 RC1 和 RC2。