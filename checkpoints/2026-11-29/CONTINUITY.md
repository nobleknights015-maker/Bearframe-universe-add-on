# Bearframe add-on recovery checkpoint — 2026-11-29

This branch records the exact latest local installers, not a source sync or a public binary release. The complete installers and prototype archives are retained in the owner's ChatGPT Library. Third-party assets are not redistributed here because their redistribution permissions have not been established. Do not rebuild from main or older Last Dispatch branches in place of these archives.

## Exact release artifacts

| Product | Filename | Bytes | ZIP members | SHA-256 |
|---|---|---:|---:|---|
| Lost World | Bearframe-Lost-World-0.1.13-Boss-Refinement.mcaddon | 18541104 | 2563 | 324211cfd4959f5bc3fa3252be343033a22da82af1bb636bb77e0a5651d3206b |
| Armory | Bearframe-Armory-2.4.4-Recipe-Hotfix.mcaddon | 1387956 | 633 | 62bd710039b600e14bc24a332558d84f38374f3b3ee6bea64348ce05bcabbc36 |

Both archives passed ZIP CRC validation at checkpoint. Keep original installers unchanged; extract into independent working directories and verify SHA-256 before edits.

## Lost World 0.1.13
- Base: 0.1.12 Field Repair; Ancient Industry BP/RP 1.0.8 remains separate internal modules.
- Five Ghost Grid bosses refined on their original geometry: Gantry Marrow, Palinode, Oracle Delta, Vestige Arc, Cinder Spindle.
- User approved rounded central lenses for Gantry, Palinode and Oracle Delta; remove baked diagonal black lines. Keep original silhouettes, halos, bone names, pivots, animations and identities. Actual Bedrock UV-mapped models, not concept posters or transplanted industry chassis.
- Five 512x1024 texture atlases match geometry declarations; 12 targeted JSON files parsed; bone sets and geometry identifiers preserved. Full JSON5 scan timed out, and no live Bedrock session was run.
- Previous Field Repair corrected 18 invalid boss damage filters, seven slab references, missing Fire Sword icon, Hunter deployment handling and added compatibility variants for 27 mob reskins. Reskin selection and live gameplay still require verification.
- Ancient Industry visual baseline: aged gunmetal, oxidation, localized moss, functional cyan accents only. Animated sheets must keep weathering stable between frames; render one frame at a time. Hunter is a powered Forcefield defense module, not a normal spawn egg.
- **New checkpoint audit finding:** Bearframe_Base_BP is 0.1.13 but its dependency on Bearframe_Base_RP still requests 0.1.12 (UUID bcf55baf-345a-5dc9-8a29-ec28fc912fe6). Correct in the next version and verify all dependency versions. Exact checkpoint archives have not been altered.

## Armory 2.4.4
- One behavior pack and one resource pack, independently installable.
- 15 weapons, 17 glider appearances, Cyberwares five implants and station, Scout Minimap locked to Apocalypse.
- Independent additive HUD registration; do not duplicate Lost World boss panel or require a cross-pack dependency.
- Unified command namespace ztp; /ztp:minimap; first-person item rotation variable initialization in 2.4.3.
- 2.4.4 adds Cyberware Station recipe unlock. Preserve existing weapons and glider behavior.
- User previously reported Armory gameplay working, with command registration and Molang warnings subsequently addressed; newest combined runtime verification outstanding.

## Recovery and next steps
Retrieve exact installers from private Library, verify hashes, extract preserving UUIDs. Related artifacts: Ghost_Grid_Rounded_Eye_Models.zip, Ghost_Grid_Rounded_Eyes.png, Bearframe_Lost_World_0.1.13_Boss_Refinement_QA.txt, Bearframe_Field_Repair_QA.txt. Keep these private until redistribution rights are established.

Fix stale Lost World dependency, run full JSON/JSONC and script import checks, validate referenced geometry/texture chains, verify animation bones/pivots and bounds, test both add-ons alone and together, both RP priority orders, and actual Bedrock content log on Android. Check all bosses, NPC reskins, natural worldgen, machinery, crafting, minimap and multiplayer. No claim of zero live errors until observed.

Design rule: retain two cohesive independent add-ons, not mandatory interdependent products. Lost World industrial modules still need consolidation if required; don't confuse one installer with one BP/RP pair. Use approved real models as visual benchmarks; no arbitrary palette swaps, concept posters as deliverables or identity-changing kitbashing.
