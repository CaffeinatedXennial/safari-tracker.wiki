Safari Tracker 0.4.5
Minecraft 1.21.1, Fabric, Java 21. Install Fabric API alongside the mod.
Test the upgrade
Remove the previous tracker JAR and install Safari Tracker 0.4.5 in your instance. Open your existing test world and run /safari. The history, existing frog claim, and score should carry over. An active frog award still blocks another frog claim. A pig named Collection: Pig earns 3 points independently. A frog named Collection: Frog earns 5 by default.

Click the name tag in the standings or admin menu to cycle through rules. In /safari admin, the controls apply to the selected rule. The comparator restores the datapack point value. Point changes affect future awards. Click a history entry and confirm to reverse an active claim. Reversing releases the mob and the player's or team's claim for that rule.

Players on a vanilla scoreboard team share its claims and score. Other players claim individually. Each mob can be credited only once per rule. Admin actions require permission level 2. The menu uses a vanilla screen and is available to clients without the tracker on a dedicated server running it.
Add or override rules
The mod supplies two built-in rules. The example datapack contains copies of them for editing. Install a customized datapack in the world's datapacks folder, then reopen the world or run /reload. Keep pack.mcmeta and data at the pack root. This milestone supports the name-tag trigger.

Each file at data/<namespace>/collection_rules/<rule>.json defines a rule:
{
  "label": "Sheep",
  "tag": "Collection: Sheep",
  "entity": "minecraft:sheep",
  "points": 4,
  "claim_limit": 1
}
- Use a unique tag, ignoring capitalization, and a registered entity ID. Points must be a whole number from 1 to 1000. The optional claim_limit is the maximum number of active claims per player or team and defaults to 1. Invalid rules are skipped with a log warning.
- The namespace and file path form the rule ID. Put a file at the same path in a higher-priority pack to override a bundled rule. Keep the path stable to preserve claim history.
- A world admin's point override takes precedence over the pack value. Pause settings and overrides are saved per rule.
- A name tag still applies normally in Minecraft when the award is rejected.
Open and build the source
Open the folder in IntelliJ IDEA with the Minecraft Development plugin or in VS Code with Extension Pack for Java and Gradle for Java. Use JDK 21 as the Gradle JVM. Run ./gradlew build or .\gradlew.bat build on Windows. Gradle outputs build/libs/safari-tracker-0.4.5.jar. Run the Gradle task runClient to launch a development client.

Use /safari admin adjust <online player> <signed points> <reason> to record manual adjustments. Use /safari admin reverse <award number> <reason> for older entries.
Check and require a variant
Look directly at a mob within eight blocks and run /safari admin variant with operator permissions. Click the JSON output in chat to copy the detected entity and variant fields. The command reads string VariantID data used by More Mob Variants and falls back to the vanilla wolf variant registry. It reports when it cannot recognize an ID.

Create data/my_event/collection_rules/snowy_wolf.json in your datapack, for example:
{
  "label": "Snowy Wolf",
  "tag": "Collection: Snowy Wolf",
  "entity": "minecraft:wolf",
  "variant_id": "minecraft:snowy",
  "points": 5,
  "claim_limit": 1
}
Use the ID your inspection command reports for your pack. A rule with variant_id checks the mob's variant before the name tag changes its name. A rule without that field still matches any variant of its configured entity type.
Safari Lens
Any player can run /safari lens to get a marked vanilla spyglass. Hold it in your main hand and aim at a mob within eight blocks. The action bar shows the mob type, detected variant ID, and matching datapack tag. An exact variant rule takes display precedence over a species-wide tag. A mob with no matching rule still shows its detected variant. The lens works without zooming and awards no points. Server players can use it with vanilla item rendering and the normal action bar.
Sessions and score resets
- /safari admin session start [name] starts a server-wide session at zero. /safari shows both scores when a session is active and ranks by session points.
- Mob awards and manual point adjustments go to the active session. When no session is active, they go to the overall score.
- /safari admin session end closes and counts the session once. Active sessions and their scores survive a restart.
- /safari admin reset player <name-or-uuid> zeros a player's overall score and active session score, including offline players already in the ledger.
- /safari admin reset all followed by /safari admin reset all confirm within 30 seconds resets all score holders. The same operator must confirm.
- Existing scores start as overall points. Claims remain active across sessions and resets. Reversing an award after its points were reset releases its claim without subtracting those points again.
- /safari admin reset claims then /safari admin reset claims confirm clears name-tag and Field Guide scoring claims, including per-player and per-mob limits. It keeps earned points and history.
- /safari admin reset fieldguide then /safari admin reset fieldguide confirm runs Field Guide's own revoke-everything command for all currently online players, including the host in single-player. It clears Field Guide progress and associated entry customizations and leaves Safari Tracker scores and claims intact. Offline players are outside the scope of this command.
- Each reset confirmation is valid for 30 seconds and applies to the requested operation and operator.
Leaderboard commands
Run /safari leaderboard overall or /safari leaderboard session to see a private leaderboard in chat. Operators can run /safari admin leaderboard overall or /safari admin leaderboard session to show that leaderboard in chat for all online players. Session rankings are available while a session is active.

To clear only active session points, run /safari admin reset session player <name-or-uuid> for one player or /safari admin reset session all followed by /safari admin reset session all confirm within 30 seconds for everyone. Overall scores and name-tag claims are preserved. Session scoring continues after the reset.
Field Guide scoring
Safari Tracker awards one point by default for a distinct entry first unlocked by a verified Field Guide scan. Variants with their own entry IDs in the datapack each count separately. Field Guide 1.26.0 for Fabric 1.21.1 is the integration target. Scan awards go to the active session, or to overall when no session is open. Scoring is individual, with one award per discovery and one bonus per chapter per player. Earlier discoveries already in the guide count toward chapter completion without retroactively awarding scan points. To repeat a scored test, reset both Safari claims and Field Guide progress.

The bundled Barnyard Roundup rule awards five bonus points when a scan completes exploration:barnyard_roundup. Put your uploaded category in data/exploration/fieldguide/categories/barnyard_roundup.json. Copy the bundled bonus JSON to data/safari_tracker/safari_chapters/barnyard_roundup.json in a world datapack to override it, or add a new file for a different Field Guide category. Set points to zero to disable the bundled bonus. Each rule specifies category, label, and points.

The old collection_tracker.dat save key, name-tag rules, and existing datapack namespace remain supported.
Game Mode scoring controls
In /safari admin, click the compass to open Game Mode. Toggle name-tag and Field Guide scoring independently and adjust the points per new Field Guide scan. Changes apply immediately to future scoring both inside and outside sessions, and are saved per world.

To set a datapack default, add data/safari_tracker/safari_config/scoring.json to a world datapack with {"scan_points": 2} and run /reload. The supported range is 0 to 1000. The Game Mode comparator clears any saved override and restores the datapack value.

Zero scan points keeps chapter bonuses available. Turning Field Guide scoring off pauses both scan points and chapter bonuses while Field Guide itself still records discoveries. Turning name-tag scoring off pauses all name-tag awards while ordinary mob naming still works.

Press Right Alt or run /safari journal to open the Safari Journal. The key can be changed in Controls → Key Binds → Safari Tracker. Open a chapter to see its named discoveries, completion count, and found or missing status from Field Guide. The list includes discoveries made before scoring was enabled. Reopen the journal to refresh progress after scanning or reloading datapacks.

For a chapter entry with a single vanilla variant NBT filter, Safari also recognizes Field Guide's native mob variant discovery. For example, {variant:"minecraft:pale"} on a wolf accepts the saved entity:minecraft/wolf#pale discovery. This applies to the checklist and chapter completion while keeping each custom entry ID.

Safari recognizes the saved Field Guide key entity:minecraft/wolf#pale for the existing BetterX Pale checklist ID. The journal and completion checks also look up exact native variant keys for single-field variant filters.
Active collections for sessions
Open /safari admin → compass (Game Mode) → bookshelf (Active collections). Select any number of Safari chapters such as Barnyard or Birds, then switch the lever to Selected collections only. The selection applies immediately during active sessions and persists with the world. With All discoveries selected, session scanning behaves as before. Off-session discoveries earn overall points under the normal Field Guide scoring toggle.

Each available collection needs a Field Guide category and a matching Safari chapter JSON under data/<namespace>/safari_chapters/, for example {"category":"exploration:birds","label":"Birds","points":5}. A zero-point chapter remains selectable. Missing category IDs produce no eligible entries.

Collection selection filters Field Guide scan points and chapter bonuses during sessions. Name-tag rules use their existing separate controls. Existing discoveries count toward chapter completion. Discoveries scanned outside the selected collections still enter Field Guide, so they cannot be scanned again for points later. Selection does not reset claims or discoveries.