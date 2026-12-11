# Tool and Research Review

**Disposition:** Keep the seven-engine architecture and one shared runtime. Change the release order and acceptance contracts rather than adopting another engine or memory service. An independent architecture review checked the proposed changes against earlier Atlas requirements and the external evidence. That is design validation, not proof that the design already works.

| Reference | Decision | Impact on Atlas |
| --- | --- | --- |
| [TableForge](https://tableforge.gg/) and [Old Greg's Tavern’s published TableForge test](https://www.oldgregstavern.com/ai-rpg/tested/tableforge) | Borrow visible mechanical receipts and test player agency separately | A run reported valid dice and anti-fabrication checks but missed a key secret and still spoke/spent for a player. It is a single, competitor-authored test, not a universal verdict. |
| [Dungeons Deep analysis](https://dungeonsdeep.ai/blog/playing-dd-and-ttrpgs-with-chatgpt-an-honest-look-at-what-works-and-what-breaks) and [product](https://dungeonsdeep.ai/) | Borrow bounded, authored scenario packaging; reject required menu-only interaction | Keep ordinary speech and any valid action, including low-stakes actions and withdrawal. Vendor claims are not independent validation. |
| [Friends & Fables working context](https://fables.gg/patch-notes/franz-20-working-context-lore-improved-planning-and-more) | Borrow context inspectability, not ownership or silent correction | Make sourced facts and corrections visible to appropriate roles. |
| [Foundry map notes](https://foundryvtt.com/article/map-notes/) and [Roll20 module guidance](https://roll20partners.zendesk.com/hc/en-us/articles/10269636794519-Creating-Game-Content-on-Roll20) | Borrow visibility and packaging patterns, not either product's runtime | Use audience-scoped maps and portable modules. |
| [Old Greg’s methodology](https://www.oldgregstavern.com/ai-rpg/method), 2d6 Dungeon | Borrow playtest method and tabletop pacing cues | Include difficult off-script turns and assess mechanical correctness separately. Do not copy proprietary text, content or code. |
| [Ink](https://github.com/inkle/ink), [Tiled](https://www.mapeditor.org/), [Azgaar](https://github.com/Azgaar/Fantasy-Map-Generator) | Optional prototype candidates | Ink only for authored opportunities, Tiled/Azgaar only as map inputs. Review license, format and maintenance before committing to any import. |
| Pillowfort, Genie and earlier renderer comparisons | Visual or presentation references only | Start with SwiftUI; use SpriteKit if richer 2D warrants it; only test Godot against a demonstrated spatial need. Defer added toolchain, Unity, and generated-world platforms. |
| [D&D SRD licensing and downloads](https://www.dndbeyond.com/srd) | Start with eligible, attributed SRD 5.2.1 and original content | Rules remain independent of the Director. No assumption that books, artwork or proprietary creatures can be redistributed. |

## Navigation references

Do not use Demeo as the Atlas gameplay or navigation reference. Avoid a forced linear path and camera manipulation as a prerequisite for acting. Keep the cinematic spatial art where useful; give players a simple top-down orientation view and let them act from voice or text without touching the map.

## Evidence behind the reliability work

- [FIREBALL](https://aclanthology.org/2023.acl-long.229/) found that supplying actual game state improved generated D&D turns. It does not validate Atlas or prove real-time voice play.
- [Lost in the Middle](https://aclanthology.org/2024.tacl-1.9/) and [LongMemEval](https://arxiv.org/abs/2410.10813) motivate small relevant context, cross-session retrieval, amended facts and abstention. They do not supply product acceptance scores.
- [CALYPSO](https://arxiv.org/abs/2308.07540) studies bounded support for human GMs, not an autonomous replacement. [StoryNexus storylets](https://www.failbettergames.com/news/storynexus-developer-diary-2-fewer-spreadsheets-less-swearing) offer a way to author opportunities without forcing a script.
- The [long-campaign video](https://www.youtube.com/watch?v=2zllmp_pOYA) and [community discussion](https://www.facebook.com/groups/dungeonsandai/posts/1073587608368931/) are firsthand anecdotes about maintaining canon, lost facts after a long session, perceived leniency, repetitive stakes and attached-sheet friction. They inform failure cases, not measured bias or prevalence.

The resulting tests are in [Campaign Reliability](CAMPAIGN-RELIABILITY.md). Revisit a tool only if it addresses a named gap, has a viable license, and can be compared with a working Atlas baseline. No adoption or vendor integration is implied by this review.
