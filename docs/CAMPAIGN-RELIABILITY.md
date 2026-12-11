# Campaign Reliability Requirements

These requirements are acceptance criteria, not statements of what ships today. [ADR-0007](ARCHITECTURE-DECISION-RECORDS/ADR-0007-one-atlas-runtime-and-campaign-reliability.md) defines authority; [Roadmap](../ROADMAP.md) defines order.

| ID | Failure mode | Required behavior | Observable evidence |
| --- | --- | --- | --- |
| REL-01 | Context overload, forgotten clues, invented facts | Lore builds a bounded packet from the current run/head, relevant facts with stable entity IDs and source events, pending promises, reports as attributed beliefs, explicit unknowns and superseding facts. A summary is disposable, not canon. | Force compaction and a decoy; reopen and answer correctly or say unknown. No file re-upload. |
| REL-02 | Spoilers or actor confusion | Filter by viewer/actor before model requests, text, voice, maps, exports and logs. An NPC can lie without mutation of world truth. | Second actor cannot see or hear the first actor's secret; same-named entities remain distinct. |
| REL-03 | AI takes a turn, invents rules, spends gold or rerolls | Separate question, hypothetical, negation, clarification and declared move. Only the latter can become a typed command with run, actor, target, expected head and command ID. Rules resolves known actions; invite a ruling for unsupported moves rather than inventing one. | “What if I pay?” spends nothing; a valid “I pay” debits once; stale, replayed and wrong-actor requests never write. Rolls are recorded, never supplied by the model. |
| REL-04 | Bad recap or silent retcon | Refresh an incorrect recap from evidence without state writes. An authorized change to actual canon requires explicit approval and an auditable correction event or branch; retain the prior history. | Correct a mistaken recap with zero writes. Apply a deliberate correction and show both references on reopen. |
| REL-05 | Narrator takes over or stakes drift | NPC motives, bounds on tone/stakes and authored opportunities guide improv. Plot clocks advance from committed events, not prose. Support leaving, bargaining, exploring and low-stakes play. | Off-script move changes the right world state; a shop scene can end without a forced fight or cosmic reveal. Score coherence separately from hard integrity. |
| REL-06 | Interrupted speech changes the outcome | Track proposed, committed, generated and playback/heard-as-best-known separately. Stop discards stale audio and does not rewind or commit a move; do not assume the player heard a cut-off sentence. | Interrupt before a promise is finished. Re-ask: restate an already committed promise once, but never confirm an uncommitted one. Continue by text through the same command path. |
| REL-07 | Native/client drift, unreliable saves | Mac/web projections restore the same head and results without invoking AI or fresh rolls. No access to original player saves needed for acceptance. | Isolated fixture produces both branches and their onward moves; compare journal, map and state after cold reopen. |

| REL-08 | A fixed path or camera controls block play | Keep the current location and known exits legible in a top-down map with one-step recenter and keyboard access. Game actions remain available from speech or text without rotating or dragging a camera. | Starting at the weir, locate yourself, ask about an available exit and take a different valid action without camera manipulation. Verify backtracking or declining where the authored state permits it. |

## Context and turn flow

1. Identify actor, run, venue and expected head. Scope facts to the audience before exposing them beyond the engine, including provider logs and debug views. Keep the packet focused on the current scene, facts that constrain the action and explicit unknowns.
2. Ask the Director to interpret ordinary speech or text. Confirm ambiguity without forcing keywords. Validate the structured result, run/head, actor permission and target before a command.
3. Resolve via rules, commit a single durable outcome and return a receipt; retries reuse the result rather than rerolling. Give the narration result only the evidence it may reveal.
4. Project visible outcomes for play, map, audio and journal. A GM-authorized context inspector shows sources, unknowns and corrections without leaking them to players.
5. Use the same path for module execution and save/reopen. Keep lore/index regeneration separate from source migrations.

## Acceptance sequence

- **P0 focused:** Both Silt Weir outcomes of *The Boats We Owe* and both eligible onward moves; one non-travel world effect; questions write zero. Run at least 20 targeted checks for retries, actor isolation, rules, spoilers, and narration interruption. Pass with zero leaked secrets, unintended writes, duplicate events and rerolls.
- **P0 extended:** Seeded 30-turn, two-session regression from independent branches, with context reduction, wrong assumptions, a decoy, corrections, a second actor and cold reopen. Include held-out real-model paraphrases to distinguish natural-language understanding from fixture matching. Synthetic model tests cannot prove this.
- **P0 human Mac:** A firsthand 15–20 minute native voice playthrough on isolated data with an interrupted reply, open action and cold reopen followed by a new action. Verify actual sound, input, visual cues and text fallback. Report exact commit, app build, fixture, platform and remaining gaps.
- **P1:** Three sessions and at least 100 turns across two modules, with no required command phrases, and graded narrative recall/scale. Keep numeric integrity gates absolute and distinguish subjective pacing from correctness.

Optional physical dice must be reported by the player against a real pending roll; validate bounds and record the source. This is not P0 and does not prove randomness.
