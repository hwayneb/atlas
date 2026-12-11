# ADR-0007: One Atlas Runtime and Campaign Reliability

**Decision date:** 2026-12-11  
**Status:** Accepted product direction; implementation and release validation pending.

## Context

Atlas already separates orchestration, rules, storage, presentation, lore and creation. A separate Mac prototype proved useful for interaction design but maintaining an independent rules, save or campaign layer would duplicate Atlas. Long AI campaigns also reveal failures that more context or visible dice alone do not fix: invented continuity, unsolicited player actions, secret leaks and drift in tone or stakes.

## Decision

Atlas is the single product; **Atlas for Mac** is the working name for its native client. Web, Mac and Studio consume the same contracts. Reuse selected interaction, audio and cleared art from the native prototype only after review; do not merge its rules/save/runtime wholesale or mandate conversion of player saves. SwiftUI is first; SpriteKit is optional; evaluate Godot only against a demonstrated richer presentation need. The embedded-core vs bundled-helper choice remains open until tested.

Retain ADR-0001 through ADR-0006. Runtime alone persists events; Rules adjudicates mechanics; Director interprets and narrates; Lore builds a scoped read model; World and Studio define authored opportunities and constraints. The model does not speak or act for a player, issue irreversible mutations, leak hidden information or mint evidence. Voice and text share the same game boundary. Offline core and deterministic replay remain release requirements.

## Alternatives and consequences

- **Two runtimes:** rejected; doubles the canon, rules and verification burden.
- **Copy one competitor:** rejected; borrow proven interaction and testing patterns without inheriting their limitations.
- **New general memory platform or provider switch first:** deferred; scoped facts, provenance and tests address the current gap directly.
- **Expand authoring first:** deferred until the one-chapter acceptance gate.

See [reliability requirements](../CAMPAIGN-RELIABILITY.md), [tool review](../TOOL-AND-RESEARCH-REVIEW.md) and [roadmap](../../ROADMAP.md).
