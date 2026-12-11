# Studio Compendium and Encounter Cards

**Design proposal.** This is a planned Studio workflow, not an available book importer or licensed vendor integration.

## Cards are views of the same content

| Card | Player sees | GM / Studio sees |
| --- | --- | --- |
| Creature | First sighting: silhouette or visible traits, size, position and visible condition; after credible identification or observation: recognized name and witnessed abilities. | Full version-pinned profile: defenses, initiative, hit points, movement and abilities; encounter placement and private story clues remain separate from rules records. |
| NPC | Name if introduced or independently known, role, last conversation or promise, and claims clearly marked as claims. | Private motives, relationships, secrets, hidden knowledge, abilities and scripted triggers or authored dialogue guidance. |
| Action reference | Optional reminder, relevant prerequisites and effect preview. Voice or text can declare actions not represented by any card. | Underlying ruleset reference and authored alias suggestions. |

Multiple actors can see different cards. Filter by actor before rendering or sending context to a model; hiding a field with CSS is not sufficient. Do not reveal exact hidden stats or unidentified abilities automatically. A player can ask a question without an action, roll or state write. A trusted GM can deliberately reveal a fact through the journal; hidden truth does not become a fact because an NPC says it. Link learned information to source events so it survives reopen and can be corrected without silent retcons.

## Encounter-ready without artwork

A creature eligible for encounter selection must have a complete, validated rules profile for the active ruleset, including the mechanics it actually uses, plus guidance for the Director on how it behaves. The encounter generator selects a valid version-pinned creature ID; it does not invent missing stats. Portraits, tokens and illustrations are separately attributed optional assets. Missing art falls back to a neutral silhouette, token or text without disabling the creature or leaking its identity. Missing required rules fields block encounter use. This covers licensed and original creatures actually in Atlas, not every creature in an external book.

## Create art during authoring, reuse it during play

Create, select or generate original or separately licensed artwork when authoring the campaign in Studio. Preview it with the actual encounter and approve it there. Save the asset in the reusable Atlas library with a stable ID, explicit version, provenance and reuse rights. A campaign pins the approved asset version alongside its rules and content versions. Later campaigns can reference it without regenerating or duplicating the asset. At play time, load the saved local asset; routine play and reload never depend on live art generation. If it is unavailable or no art was authored, use the neutral fallback and keep playing. Shared/exported campaigns include only assets with suitable redistribution rights, and later edits create a new version rather than silently changing a previously published campaign.

## Import in Studio

1. Open **Studio → Compendium → Add Pack**. Install the bundled, attributed Atlas SRD pack, add a compatible Atlas pack from a source that grants permission, or create original content in Studio. Start with typed JSON records in a versioned Atlas package; add external format adapters one at a time. Ordinary data packs do not execute code.
2. **Preview:** Show source, license, credits, version and checksum; show counts by type (creatures, spells, equipment, rules, NPCs or modules), dependencies, duplicate stable IDs, collisions, incompatible versions and missing assets. Surface unknown rights and block publishing content without redistribution rights. Never use an AI guess as licensing evidence.
3. **Validate and install locally:** Validate schema and dependencies; install as a draft without touching active campaigns. Search the Compendium; drag a creature/NPC into an encounter, preview as a player, and use test mode before publishing an authored pack version.
4. **Pin the version at play:** Campaigns refer to stable content IDs and exact pack/rules versions; keep those versions available for reopen and replay. Upgrades are explicit, previewed and reversible for future selection without rewriting recorded history. Check conflicting imported IDs; never silently overwrite an existing campaign's rule or character.
5. **Export only what can travel:** Retain required source records and credits. Where content is local-only or redistribution rights are absent, omit the content and export only permitted references. Players never receive the GM's private encounter notes just because a module is exportable.

See the [rules source catalog](RULES-SOURCE-CATALOG.md) for candidate SRDs and their dispositions, and the [Atlas DM Guide](ATLAS-DM-GUIDE.md) for engine procedures and AI DM coaching.

## D&D source boundaries

- Seed the Compendium with eligible text and records from [Wizards' SRD 5.2.1](https://www.dndbeyond.com/srd) under CC BY 4.0: rules and included stat blocks, spells, gear, and items, with attribution and modification notes. Review actual inclusion; a product name, artwork or book title is not permission.
- The commercial Monster Manual and other books contain material outside the SRD. A purchase is not blanket permission to import/export their proprietary text or artwork. Do not bundle those books, scrape D&D Beyond, or promise a one-click account/book import. Support licensed publisher packs or separately authorized adapters if rights and a documented transfer route are established.
- Support original NPCs, creatures and modules built by creators, and local personal notes/attachments the user has permission to store. PDF is not a trusted structured stat-block format; no automated retail-book PDF importer in the first slice.

## First Studio proof

Import one versioned pack containing an attributable SRD creature and an original NPC, add both to a test scene, verify different player/GM and two-actor views, then reopen the scene unchanged after installing a second pack version. Show duplicate/missing dependency/license failures before install. Verify no hidden card fields travel through provider requests, exports or player UI.

See [visual reference](visual-reference/README.md), [the engine contracts](ENGINE-CONTRACTS.md) and [campaign reliability](CAMPAIGN-RELIABILITY.md).
