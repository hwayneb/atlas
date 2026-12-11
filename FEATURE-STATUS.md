# Atlas Feature Status

Source status below is for the repository baseline before this documentation update. Reviews, fixtures and separate prototypes do not turn a feature into a shipped capability.

| Area | Evidence status | Next gap |
| --- | --- | --- |
| Browser/PWA shell, embedded campaign and base data types | In main | Prove a complete event-sourced chapter in the actual client. |
| Command Processor, Event Store, Replay Engine and Projection Manager | First slices in main | Integrate them end to end with Director, durable save and view projections. |
| Snapshot Manager and durable browser-save experiments | Drafts, not merged | No automatic migration or claim of shared-runtime acceptance. |
| Save Manager | Legacy local persistence exists | Reconcile with the journal; restore exact committed head without reroll. |
| Campaign Director and engine rules | Foundations, first full integration pending | Route natural language into typed intent; adjudicate via rules and preserve player control. |
| Campaign continuity | Offline fixture evidence | Two chapter outcomes and repeated reopen checks are encouraging, not an integrated native/voice pass. |
| Native Mac | Separate prototype and proposed reuse | Native client running the Atlas core, real mic/voice, interruption and cold reopen remain unverified. |
| Lore, NPC memory, world, maps, Studio and Director | Architecture and slice experiments | Scoping, inspectable context, author controls, and shared map/journal visibility require integrated tests. |
| Content and reuse | Open reference review complete | Choose and attribute eligible SRD material, original content and assets; vendor demos are not licensed dependencies. |
| Second player / multi-user | Design target | First check actor isolation with two actors. Networked or cross-device multiplayer is not shipped. |

Keep historical runtime and ADR receipts intact. Update this page when a repository change lands or an exact acceptance check passes, with the evidence boundary named. The next gates live in the [roadmap](ROADMAP.md).
