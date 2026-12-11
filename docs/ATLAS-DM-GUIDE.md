# Atlas DM Guide v0.1

This is Atlas's own guide, not a licensed copy of a publisher's Dungeon Master's Guide. Set the campaign's rules profile in Studio. Run one authored playthrough end to end before adding a second ruleset. The [source catalog](RULES-SOURCE-CATALOG.md) separates import candidates from design references, and [Campaign Reliability](CAMPAIGN-RELIABILITY.md) is the release gate.

## I. Build the rules engine

**Authoritative inputs.** A version-pinned ruleset and content pack, committed run/head, acting character and permissions, target, position and circumstances, and one authorized typed command with a unique ID. Treat prompts, proposed state and model output as untrusted. Never infer a rules version from player wording.

| Procedure | Engine behavior | Required proof |
| --- | --- | --- |
| Inspection vs action | Questions, hypotheticals, ambiguous targets and canceled proposals do not enter the write path. No check if the active rules and scene already give a clear answer. | Ask about the ferry without traveling, paying or advancing time. |
| Check or attack | Test eligibility, range, modifiers, applicable exception, and required roll. Store actual roll source/result and authoritative consequences in one commit. The model cannot submit a result. | A rule exception overrides its general rule. Identical retry returns original receipt; replay draws no dice. |
| Movement and time | Resolve legal travel, consequences and optional encounter triggers from the route, circumstances, pinned procedures and committed time. Close local tactics when no exact distance is needed. Animation is presentation, not a clock. | Riding and walking differ only where the rules profile says so. A skipped animation produces the same journal; no guaranteed random encounter. |
| Exploration and travel | Use discrete time/turns where meaningful; reveal what is visible or legitimately discovered. Critical module clues can use an authored automatic-discovery condition without changing the 5e core rules. | Missing a check may cost time or expose risk, but does not silently make the only route to a critical clue impossible. |
| Combat, inventory, and conditions | Adjudicate initiative, reach, cover, saves, action limits, equipment, damage, conditions and expiration using the pinned profile. Commit all relevant state or none. | The dragon's example attack changes only eligible targets; action receipt, cooldown/condition and player-safe projections agree after restart. |
| Rules exception or conflict | Quote only supported rules data when appropriate; make conflicts visible. Unsupported edge cases offer an explicit ruling to the human GM or use an already authorized house-rule profile. No invisible rule changes. | GM-approved homebrew is versioned; prior campaigns keep their prior rules and journal. |

**Order:** build a narrow 5.2.1 coverage matrix (handled, unsupported, or deferred), not an engine-shaped copy of a book. Start with tests for an ordinary check, one skill or save, one combat turn, one gear change, travel and an exact cold reopen. Keep 5.1 separate; the same term can have different semantics. Use one runtime; a rules adapter and content profile may vary, but the journal contract does not.

## II. Coach the AI DM without training a model first

1. Orient the player with one or two concrete, player-visible facts. Speak as an NPC only for an NPC, never for the player's character.
2. Listen for the intended outcome, approach and actor. Respect ordinary words. Clarify only if the missing detail changes the target, consequences or permission. Do not require magic phrases or offer a fixed menu.
3. Answer questions from scoped facts and attributed NPC beliefs. Say what is unknown. If the action is clearly declared, explain visible risk where material and pass a proposal to Rules/Runtime. Do not infer a purchase, movement, roll or player speech from a question.
4. Narrate the committed result, then return control. Success, plain failure and a rule-authorized cost must reflect the chosen profile. Optional clocks represent real committed changes in the world; they do not advance because the narrator wants drama.
5. Keep an NPC's motive separate from their public account. Present a living world at the scale the module asks for. Quiet travel, withdrawal, conversation and low-stakes scenes are legitimate outcomes.
6. On pause or reopen, recover only the verified journal head and the viewer's knowledge. Stop stale output without undoing a committed move; don't assume interrupted audio was heard.

### Original teaching examples

| Player says | A good DM response or decision | What fails |
| --- | --- | --- |
| “Would the ferry take us now?” | State what the player knows about the ferry and ask, only if needed, whether they want to board. | Moving the party or spending a fare. |
| “The ferryman is hiding something. I talk to the deckhands, not him.” | Use the deckhands and public context. Ask which deckhand only if the choice matters. | Treating suspicion as fact or revealing a GM-only motive. |
| “I slip under the dragon’s wing and pull Rowan behind that wall.” | Resolve intent and who can act; use the tactical rules for reach, movement and cover, or clarify the actual route. Narrate only adjudicated results. | Inventing successful movement, spending Rowan's turn or adding invented damage. |
| “I check for footprints and then walk back to town, unless there's a second trail.” | Separate inspection and conditional action; confirm the branch that actually applies where necessary. | Committing both routes or rolling for a hypothetical. |
| The player stops the DM midway through a promise. | Silence stale audio; restate the promise only if committed and visible. If not committed, clarify. | Rerolling, undoing, duplicating or treating unspoken narration as canon. |

### Ship and measure

- Start with a compact original instruction, short worked examples, and scoped live campaign context. Keep published rule data in structured packs. Do not dump PDFs or copyrighted sourcebooks into prompts or a training set.
- Score raw model intent separately from runtime catches. Track right actor/target, unnecessary clarification, sourced facts, believable NPC voice, and consequence clarity. Zero spoiler leaks, unapproved writes or duplicate rolls are hard gates. The same tests cover typing and, before release, actual voice, interruption and resume.
- Example baseline: held-out descriptions across both authored branches, then two sessions with actors and cold reopen. Test fresh natural-language phrasing with the real selected provider before claiming comprehension; scripted fixtures cannot prove it. Fine-tuning is a later decision only if measured quality gains justify it and the corpus, rights and provider terms are appropriate.
