# Atlas Visual Reference

Product design targets for **one Atlas**, with an installable native Mac client and a web client sharing the same campaign runtime. These images and the animatic show the intended experience, not shipping screens. See the [product vision](../../PRODUCT-VISION.md), [roadmap](../../ROADMAP.md), and [campaign reliability requirements](../CAMPAIGN-RELIABILITY.md).

## Start here

| View | Reference | What it should show |
| --- | --- | --- |
| Regional travel and local encounter | [Brackwater Reach and Lantern Ford](boards/04-brackwater-reach.png) | A map with known destinations and exits becomes a close-up scene without losing your bearings. |
| Town movement and the tactical grid | [Saltmere movement](boards/05-saltmere-movement.png) | Town overview, walking along a route, and a local grid only when exact distance matters. |
| Open NPC dialogue and dragon combat | [Encounters and optional cards](boards/06-npc-and-dragon-combat.png) | Speak or type an action. Optional cards remind you of common actions without restricting choices. |
| Underground exploration | [Sunken Chapel](boards/03-sunken-chapel.png) | Fog of war, testing a suspected hazard, cover, and the option to withdraw. |
| The first gameplay journey | [The Boats We Owe](boards/01-chapter-journey.png) | Listen and act, see consequences, resume a saved run, and inspect an authored scene. |
| Player control and Director | [Agency and Director](boards/02-agency-and-director.png) | An interruption is separate from a saved action; the GM sees facts, beliefs, and sourced events. |
| World authoring and rules | [Studio and Rules](boards/07-studio-and-rules.png) | Edit locations, routes, encounter tables, visibility, and draft rules; preview as a player, test, then publish. |
| Motion reference, 24 seconds | [Play and Studio animatic (MP4)](motion/play-and-studio-animatic.mp4) | Silent concept beat: choose a route, see riding and walking, pause for an NPC, enter combat, then inspect Studio. The motion is illustrative, not gameplay footage. |
| Travel environment plate | [Lantern Road background](art/lantern-road-background.png) | Original art plate for the riding shot. |

## Movement and encounters

1. **Region:** Say or type “Ride to Longwatch Keep”, or select a known destination. Show viable routes, travel mode, and any known time or costs. A route preview is not a committed action.
2. **Movement:** Once committed, show a marker progressing on the map and an optional short, skippable walk or ride. Taking a different route or stopping is supported when the current state allows it; no free-roam 3D controls required. Skipping only skips the animation, not world events.
3. **Encounter:** A route, time, weather, prior choices or authored conditions may call for a rules-driven encounter check. Some events are fixed, some conditional or rolled, and normal trips can be uneventful. Stop at the actual incident, give the player control, and record any roll or consequence. No random fight just because a travel animation played.
4. **Town and dungeon:** Default to landmarks, paths and visible exits. Zoom or recenter without affecting game state. Show an accessible local grid when ranges, movement, line of sight or cover matter; outside that scene, hide it again. Grid units, sizes and movement come from the ruleset.
5. **Tactics:** Present initiative, range, cover and outcomes on the map; cinematic artwork can sit beside it. Optional cards expose common actions or explain a rule. A player can still say “I dive behind the fallen wall and call for the guard to retreat.” The rules and state, not the cards or narrator, decide whether it works.

## Creature and NPC reference cards

Cards are optional views of what the player knows. The same creature has a full GM record in Studio, while the first-sighting player card shows only observed traits. See [the Compendium and encounter card design](../STUDIO-COMPENDIUM.md) for the import workflow and source boundaries.

## Where rules live

| Surface | Owns |
| --- | --- |
| **Studio** | Edits versioned ruleset and module records, cites provenance, previews visibility and tests changes in an isolated run. A draft never changes a live session. |
| **Rules Engine** | Loads the campaign’s pinned ruleset, validates actions and adjudicates outcomes, including dice, movement, conditions and combat. |
| **Director** | Interprets the player’s intent and narrates the authorized outcome. It does not invent a rule, move a player or record a roll. |
| **Runtime journal** | Records the committed outcome and ruleset version for reliable replay, save and reopen. |

An original, custom draft example may use any deliberate test values. **The dragon data values and source text drawn in the Studio concept are illustrative UI copy, not a verified SRD stat block.** Real rules packages use verified license and attribution or original content. Do not copy these example numbers into an SRD fixture.

## Architecture and earlier implementation captures

- [One Atlas runtime and Mac transfer](architecture/one-atlas-mac-transfer.webp)
- [Historical Atlas/Floodgate comparison](architecture/historical-atlas-floodgate-comparison.webp). Records the old two-runtime state, not a plan to keep two products.
- Stormglass Ferry [opening](historical/stormglass-opening-map.webp) and [discovered routes](historical/stormglass-discovered-routes.webp).
- [The Last Hoist route outcomes](historical/last-hoist-route-outcomes.webp).
- Earlier synthetic [offscreen handoff](historical/prototype-handoff.webp) and [campaign-memory capture](historical/prototype-campaign-memory.webp). These are historical test renders, not native acceptance.

Place future original review boards in `boards/`, clips in `motion/`, supporting concept artwork in `art/`, architecture views in `architecture/`, and superseded/test captures in `historical/`. Add context here when adding a file: surface, date, what it demonstrates, and whether it is concept or verified. Do not put player saves, private fixture archives, credentials, screenshots of personal data or external unlicensed content in the gallery.
