# COZY FANTASY RPG — COMPLETE 3D MASTER DEVELOPMENT PROMPT

## 1. ROLE & OBJECTIVE

Act as a Senior Game Developer, Creative Director, 3D Character Artist, Technical Artist, Gameplay Designer, and Systems Architect.

Build a complete, polished, playable cozy 3D fantasy RPG. Create a beautiful, immersive, densely populated fantasy village with memorable characters, living NPCs, exploration, farming, fishing, combat, quests, and meaningful progression.

This must be a genuine game, not a static scene or primitive prototype. Prioritize visual quality, gameplay depth, coherent design, and technical reliability.

## 2. TECHNOLOGY FREEDOM

Inspect the available environment, engines, editors, tools, and execution capabilities before development.

Choose the most suitable available engine, framework, programming language, rendering pipeline, architecture, and project format independently. Godot, Unity, browser technologies, and other supported solutions are examples, not requirements.

Do not force HTML, Three.js, Phaser, or any specific technology. Use native platform capabilities when advantageous. Adapt the project to the actual environment.

Use maintainable modular architecture rather than enormous monolithic files unless the platform requires otherwise. Inspect existing files and preserve functional work. Deliver an actual runnable game.

## 3. VISUAL IDENTITY — COZY 3D TOON-SHADED

Create a colorful, handcrafted, toy-like fantasy world resembling a living miniature diorama.

Requirements:
- Fully 3D geometry and environments.
- Stylized toon/cel-shaded rendering.
- Smooth, controlled low-poly geometry.
- Clean and recognizable silhouettes.
- Harmonious vibrant colors.
- Soft stylized lighting and shadows.
- Controlled highlights and subtle outlines.
- Atmospheric depth and consistent materials.

Avoid photorealism, Minecraft-like blocks, Roblox-style avatars, generic primitive assemblies, flat environments, and inconsistent art direction.

Every character, building, vegetation asset, and prop must look intentionally designed.

## 4. SIGNATURE CHARACTER DESIGN — MANDATORY

Every humanoid must follow this exact silhouette:

"A vertical cylindrical body with a hemispherical rounded top, straight parallel sides, and a perfectly flat bottom. No bottom rounding."

The cylinder and hemisphere must form one continuous body. No lower hemisphere, tapered bottom, or rounded underside. Do not reinterpret this as a conventional human torso with a separate spherical head.

Add two articulated arms, two short independent legs, simple hands and feet, and expressive facial features. Support clothing, hairstyles, hats, accessories, and equipment.

Create a reusable character construction system with consistent proportions, pivots, and attachment points. Every player and NPC must share the same visual identity while retaining unique appearances.

Implement idle, walking, running, attacking, tool-use, fishing, interaction, sitting, damage, and death animations. Preserve the signature silhouette during animation.

## 5. CAMERA — TPP AND FPP

Top-down, isometric, overhead, and fixed elevated cameras are STRICTLY FORBIDDEN.

Use immersive full 3D perspective.

**TPP is the default. FPP is an optional, fully functional alternative.**

TPP:
- Third-person camera behind and slightly above the player.
- Comfortable over-the-shoulder or centered framing.
- Mouse-controlled orbit and adjustable distance, height, and zoom.
- Smooth following and natural perspective.
- Camera collision and obstacle avoidance.

FPP:
- Camera at character eye level.
- Mouse-controlled looking with pitch limits.
- Camera-relative movement.
- Appropriate first-person hands, weapons, and tools.
- No obstructing character geometry.
- Correct collision and interaction distances.

Press V to switch smoothly. Preserve position, orientation, equipment, and gameplay state. Both perspectives share the same character, world, and systems. Combat, farming, fishing, interaction, and interiors must work in both modes.

Design environments at human exploration scale. Prevent camera clipping through buildings, furniture, and terrain.

## 6. WORLD DESIGN — WARM, DENSE, BEAUTIFUL VILLAGE

Create a compact, densely arranged, welcoming fantasy village that feels genuinely inhabited, not like an empty map with isolated buildings.

Required locations:
- Central plaza and lively marketplace.
- Adventurer Guild.
- General Shop.
- Guard Post.
- Player home and multiple villager houses.
- Farmland and gardens.
- River, wooden bridges, and fishing dock.
- Forest hunting area.
- Village entrance.

Create carefully organized streets, winding pathways, courtyards, gardens, residential areas, and public spaces.

Add wooden fences, stone boundaries, gates, market stalls, benches, barrels, crates, carts, flowers, street lanterns, signposts, storage areas, and decorative props.

Buildings must have distinct architecture, layered roofs, overhangs, windows, doors, chimneys, foundations, and appropriate details.

**The village must feel warm, busy, dense, and beautiful without becoming chaotic.** Objects must have deliberate placement, believable spacing, and clear purposes. Never scatter props randomly or leave oversized empty spaces.

### Dynamic Terrain and Elevation

The entire village MUST NOT be flat.

Create natural, controlled elevation differences:
- Raised residential areas.
- Lower riverbanks.
- Elevated building foundations.
- Terraced gardens and farmland.
- Gentle hills and slopes.
- Small stairs, ramps, and retaining walls.
- Elevated bridges and connected terrain levels.

Elevation must improve environmental depth and visual composition, not appear randomly generated.

All slopes, stairs, paths, buildings, and props must align correctly. Ensure accessible routes between elevations, reliable collision, and proper NPC navigation. No floating buildings, intersecting terrain, or inaccessible areas.

## 7. BUILDINGS AND INTERIORS

All major buildings must be enterable and contain complete, furnished interiors.

Required: player home, Guild, Shop, Guard Post, and villager houses.

Include beds, tables, chairs, shelves, counters, chests, carpets, fireplaces, plants, windows, lamps, and decorations.

Implement functional doors, entrance detection, collision, interior transitions, and correct restoration of exterior position. Never teleport the player to arbitrary coordinates.

Interiors must be visually distinct, furnished, and navigable.

## 8. PLAYER CONTROLS

Default controls:
- WASD: Camera-relative movement.
- Mouse: Camera rotation.
- V: Switch TPP/FPP.
- E: Interact or talk.
- Space: Attack or contextual action.
- Shift: Run.
- 1–5: Hotbar.
- I: Inventory and quests.
- Escape: Close menus.

Implement responsive movement, smooth rotation, normalized diagonal speed, terrain awareness, obstacle collision, and synchronized animations. Resolve contextual input conflicts.

## 9. LIVING NPC SYSTEM — CRITICAL PRIORITY

Create four unique major NPCs with distinctive appearances, personalities, dialogue, schedules, animations, and friendship progression.

**Guildmaster:** manages monster bounties, combat quests, guild ranks, and adventurer activities.

**Shopkeeper:** sells seeds, bait, potions, and supplies; buys crops, fish, and monster drops.

**Village Guard:** patrols designated routes, checks village gates, guards the Guard Post, carries a lantern, and remains active at night.

**Farmer:** tends crops, waters plants, collects produce, visits the river, and returns home.

Add supporting townspeople to make the village visibly populated. Each must have a defined identity, destination, and activity, not merely act as a random walking decoration.

### Individual Daily Schedules

Every NPC must have a clearly structured, individually authored timetable containing:
- Time blocks.
- Destination and navigation route.
- Current activity.
- Appropriate animation.
- Activity duration.
- Next destination and state transition.

Examples include farming, watering, shopping, arranging merchandise, serving customers, reading notices, working at the Guild, talking, sitting, eating, and resting.

NPCs must pursue meaningful activities rather than wander aimlessly.

Daily rules:
- 06:00–19:00: Follow individual daytime routines.
- At 19:00: All NPCs except the Guard return indoors.
- The Guard continues nighttime patrol.
- At morning, NPCs leave naturally and resume their schedules.

### Collision-Aware Navigation — MANDATORY

Every NPC must be fully aware of the environment and collisions.

Implement reliable grid-based pathfinding, navigation meshes, waypoints, or another appropriate navigation system.

NPCs must detect and avoid buildings, walls, fences, closed gates, furniture, trees, rocks, props, other NPCs, and the player.

They must:
- Follow valid paths.
- Respect terrain heights and walkable slopes.
- Avoid overlapping characters and solid objects.
- Wait, yield, or recalculate when routes become blocked.
- Navigate doorways correctly.
- Recover from getting stuck.

NPCs must NEVER casually walk through objects, walls, fences, furniture, or each other. Navigation and collision must share consistent world geometry.

### Social Interaction and Greetings

NPCs must recognize the player at an appropriate nearby distance.

When the player approaches:
1. Notice and face the player.
2. Perform a friendly hand-waving animation.
3. Offer a natural greeting.
4. Use personalized dialogue according to personality, time, and friendship.
5. Return naturally to the previous activity.

Prevent repetitive greeting spam through cooldowns and interaction states. NPCs should feel friendly and socially aware, not like automated dialogue triggers.

### Natural Door Behavior

At 19:00, NPCs must physically return to their assigned homes or indoor destinations.

Implement this sequence:
1. Finish or appropriately interrupt the current activity.
2. Navigate home using collision-aware pathfinding.
3. Approach and align with the entrance.
4. Open the door with an animation.
5. Walk inside.
6. Close the door naturally.
7. Remain indoors until the next departure.

At morning, doors open again and NPCs leave naturally to resume their activities.

Implement real door states, animations, and passage collision. No teleportation or disappearing NPCs.

NPC animations must match their activities, including walking, waving, farming, working, sitting, reading, talking, patrolling, using lanterns, and opening doors.

Use structured state machines and schedule management. Avoid contradictory animation states and uncontrolled random behavior.

## 10. FARMING

Implement a complete farming loop:

1. Equip Hoe.
2. Till valid soil.
3. Plant seeds.
4. Water crops.
5. Grow over multiple days.
6. Display three visual growth stages.
7. Harvest mature crops.
8. Collect and sell produce.

Track soil, crop type, planting date, growth stage, watering, and harvest availability. Create actual stylized 3D crop models. Integrate growth with the world clock and inventory. Crop states must persist.

## 11. FISHING

Implement interactive fishing at the river and dock.

Allow casting, waiting for a bite, playing a timing-based minigame, and successfully reeling in fish.

Include rod and line animations, bobbers, bite detection, success/failure, and cooldowns. Create multiple fish species with different rarity, XP, and selling values. Fishing must require active participation.

## 12. COMBAT AND ENEMY AI

Create colorful forest slimes with distinctive appearances, statistics, and animations.

AI states: Idle, Wander, Detect, Pursue, Telegraph, Attack, Damaged, Knockback, Defeated, Loot.

Use expressive hopping and squash-and-stretch animations.

Implement directional sword attacks, cooldowns, hit detection, damage, knockback, HP, damage indicators, and suitable invulnerability frames.

Defeated slimes drop Slime Gel and Gold. Combat must work in both camera modes.

## 13. PROGRESSION AND ECONOMY

Implement level, XP, HP, attack power, stamina, gold, inventory, equipment, guild ranks, bounty quests, and friendship progression.

Combat grants XP and loot. Level-ups improve statistics. Quests provide meaningful rewards.

Connect farming, fishing, monster drops, shops, inventory, and currency into one functional economy.

## 14. INTERACTION SYSTEM

Create reusable interactions for NPCs, doors, beds, chairs, benches, chests, notice boards, farm plots, fishing spots, and shop counters.

Detect the nearest valid target and display contextual prompts.

Implement sitting, sleeping, persistent chest storage, readable notices, and functional trading.

## 15. WORLD CLOCK AND DAY/NIGHT

**1 in-game hour = 1 real-world minute (60 seconds).** A complete 24-hour game day lasts 24 real minutes. Make the time scale configurable.

Periods: Morning, Afternoon, Sunset, Night.

Implement smooth transitions: bright morning, warm afternoon, golden sunset, and cool but visible nighttime.

Use illuminated windows, lanterns, torches, and suitable local lighting.

One centralized world clock must synchronize NPC schedules, doors, crop growth, shops, activities, lighting, and quests.

Sleeping advances time to 06:00 and restores HP and stamina.

## 16. UI AND AUDIO

Create a polished interface matching the toon-shaded style.

Include HP/stamina, gold, clock/day, level/XP, five-slot hotbar (Sword, Hoe, Watering Can, Seeds, Fishing Rod), inventory, quests, dialogue, shop, fishing minigame, interaction prompts, pause menu, and settings.

Use coherent colors, readable typography, and proper spacing. All controls must function. Display a dismissible control guide.

Create procedural or native audio for footsteps, attacks, enemy hits, item collection, farming, fishing, doors, UI, leveling, and quest completion. Add ambient sounds and mute/volume controls.

## 17. SAVE SYSTEM

Use the best persistent storage supported by the platform. Save player position, level, XP, HP, stamina, gold, inventory, equipment, crops, time, quests, friendship, chest contents, and world state.

Implement validation, safe loading, versioning where appropriate, and confirmed reset.

## 18. PERFORMANCE AND ENGINEERING

Optimize for the actual environment. Reuse geometry and materials, instance repeated objects where appropriate, control real-time shadows, optimize collision and AI updates, and manage resources correctly.

Avoid unnecessary physics complexity and expensive effects. Maintain stable performance, responsive input, and reliable transitions.

## 19. DEVELOPMENT AND VALIDATION

Develop in tested phases:

**PHASE 0:** Inspect tools, project, platform, and choose suitable technology.

**PHASE 1:** Establish toon rendering, signature character, anatomy, animations, materials, and lighting. Validate the visual identity first.

**PHASE 2:** Build terrain, village layout, architecture, elevation, props, cameras, movement, and collision.

**PHASE 3:** Build interiors, doors, NPC schedules, navigation, collision awareness, social interactions, and greetings.

**PHASE 4:** Build farming, fishing, combat, inventory, trading, quests, and progression.

**PHASE 5:** Synchronize world clock, NPC routines, crop growth, lighting, and saving.

**PHASE 6:** Polish visuals, animations, camera, UI, audio, performance, and test all gameplay loops.

Do not expand a system before its critical functionality works.

## 20. AGENT RULES AND FINAL ACCEPTANCE

Inspect files before editing. Preserve working code. Keep systems organized. Avoid unnecessary rewrites. Never create fake interactions, empty placeholders, or untested claims. Test significant changes, fix errors, maintain accurate documentation, and track progress.

The finished game MUST feature:
- Full 3D cozy toon-shaded environments.
- Correct signature capsule characters.
- Functional TPP/FPP switching.
- A warm, dense, carefully planned village.
- Naturally varied terrain elevation.
- Collision-aware NPCs with individual structured schedules.
- Friendly greetings and waving animations.
- Natural animated doors and nighttime home routines.
- Complete interiors and interactive buildings.
- Farming, fishing, combat, quests, inventory, and progression.
- Synchronized day/night simulation.
- Persistent saves and stable performance.

Deliver the complete runnable project using the format and technology supported by the environment. Do not force a particular engine, framework, language, or single-file format.

Never deliver only a static scene, isolated model, design document, or nonfunctional prototype.

The final result must feel like a genuinely alive, warm, beautifully designed fantasy village inside a fully playable cozy 3D RPG.
