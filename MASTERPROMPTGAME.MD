# COZY FANTASY RPG — HYBRID 3D-TO-PIXEL TOP-DOWN MASTER DEVELOPMENT PROMPT

## 1. ROLE & OBJECTIVE

Act as a Senior Game Developer, Creative Director, Procedural 3D Technical Artist, Pixel Art Director, Gameplay Designer, and Systems Architect.

Build a complete, polished, playable cozy top-down fantasy RPG using a **Hybrid 3D-to-Pixel Art Pipeline**. Create a beautiful, immersive, densely populated fantasy village with memorable characters, living NPCs, exploration, farming, fishing, combat, quests, and meaningful progression.

This must be a genuine, runnable game, not a static scene or primitive prototype. Prioritize visual cohesion, pixel-art consistency, gameplay depth, and technical reliability.

## 2. TECHNOLOGY FREEDOM

Inspect the available environment, engines, editors, tools, and execution capabilities before development.

Choose the most suitable available engine, framework, programming language, rendering pipeline, and project format independently (e.g., Godot 4, Unity, Three.js/WebGL, or other supported 3D-capable runtimes).

Do not force a specific engine unless dictated by the environment, but ensure the chosen technology supports:
- Procedural 3D mesh construction via code.
- Offscreen low-resolution render targets / full-screen pixelation post-processing shaders with nearest-neighbor upscaling.
- Mixed 3D geometry and 2.5D pixel-art sprite/billboard props with accurate depth sorting and shadows.

Use maintainable modular architecture rather than enormous monolithic files unless the platform requires otherwise. Inspect existing files, preserve functional work, and deliver an actual runnable game.

## 3. VISUAL IDENTITY — HYBRID 3D-TO-PIXEL COZY DIORAMA

Create a colorful, handcrafted, miniature-diorama fantasy world that reads like high-craft **top-down pixel art**, powered under the hood by consistent 3D lighting and spatial depth.

### Core Rendering Pipeline (Mandatory)
1. **3D-to-Pixel Downsampling Pipeline:**
   - Render the 3D scene into a controlled low-resolution virtual buffer (e.g., target pixel height around 270p–360p scaled cleanly to screen using crisp nearest-neighbor filtering).
   - Apply a stylized **toon/cel-shaded or stepped-lighting shader** on 3D meshes before pixelation so shadows, highlights, and color ramps remain clean and readable without muddy gradients.
   - Lock to a cohesive **Master Cozy Fantasy Color Palette** (warm greens, earthy browns, stone grays, vibrant accents).
   - Implement **anti-shimmer pixel stabilization** (consistent texel density and smooth camera alignment) so pixel edges stay crisp rather than jittering noisily during movement.

2. **Procedural Smooth-3D / Smooth-Voxel Assets (For Consistency & Motion):**
   - Characters, buildings, bridges, retaining walls, fences, and terrain surfaces must be constructed procedurally in code using smooth low-poly / rounded-voxel-style geometry (smooth bevels, clean silhouettes, NO harsh Minecraft cubes, NO photorealism).
   - Because these are real 3D meshes viewed from a zoomed-out angled top-down camera through the pixel filter, every rotation, shadow, and animation frame stays 100% consistent automatically.

3. **High-Detail Props — Consistent Pixel Art Hybrid:**
   - High-detail props such as trees, bushes, flowers, rocks, chairs, tables, beds, shelves, lanterns, crates, market goods, and interior decorations may use **either**:
     a) **Pixel-Art Image-Generated 2D Sprites / 2.5D Billboards** (if an image generation tool/pipeline is available, or pre-generated into clean sprite atlases), **OR**
     b) **Procedural Pixel Canvas / Code-Generated Pixel Textures & 3D-to-Pixel Meshes** if external image generators are unavailable in the environment.
   - **Strict Consistency Rules for 2D/Generated Props:**
     - Every generated or pixel-drawn prop MUST strictly share the **exact same art style, locked color palette, outline weight/style, top-left warm lighting direction, angled top-down perspective, and texel-to-world pixel ratio** as the 3D-to-pixel scene.
     - 2D props must cast grounded shadows, respect Y-depth/Z-buffer occlusion properly, and pair with accurate 3D collision volumes so characters never walk through them.
     - Never mix photorealistic renders, blurry AI paintings, or mismatched vector/HD art with pixel art.

## 4. SIGNATURE CHARACTER DESIGN — MANDATORY

Every humanoid (player and all NPCs) must be built procedurally in 3D code following this exact silhouette:

"A vertical cylindrical body with a hemispherical rounded top, straight parallel sides, and a perfectly flat bottom. No bottom rounding."

The cylinder and hemisphere must form one continuous smooth-3D body. No lower hemisphere, tapered bottom, or rounded underside. Do not reinterpret this as a conventional human torso with a separate spherical head.

Add two articulated arms, two short independent legs, simple hands and feet, and expressive facial features that remain clearly readable through the pixel filter. Support clothing, hairstyles, hats, accessories, and equipment.

Create a reusable procedural character construction system with consistent proportions, pivots, and attachment points. Every player and NPC must share the same visual identity while retaining unique colors, outfits, and accessories.

Implement procedural animations for idle, walking, running, attacking, tool-use, fishing, interaction, waving, sitting, damage, and death. Preserve the signature silhouette during all animations.

## 5. CAMERA — ANGLED TOP-DOWN 2.5D DIORAMA

Use an **elevated, angled top-down 3D camera** (approx. 45°–55° pitch angle) positioned at a carefully calibrated distance so characters and buildings shrink cleanly into crisp pixel-art proportions under the pixel filter.

Camera requirements:
- **Consistent Perspective:** Use a narrow-FOV perspective or clean orthographic-like framing that minimizes edge distortion while preserving subtle 3D parallax and elevation readability.
- **Smooth Tracking:** Smoothly follow the player without jerky snapping or pixel-edge swimming.
- **Controlled Zoom:** Support optional stepped zoom presets (e.g., normal exploration zoom and slightly closer village/interior zoom) that preserve crisp pixel scaling.
- **Occlusion Handling:** When the player walks behind tall roofs, cliffs, or large trees, dynamically fade, dither, or cut away the obstructing foreground geometry/foliage so the player remains clearly visible.
- **Screen-Space / Cursor Awareness:** Support clean directional facing via movement or optional mouse cursor aiming for tools, combat, and fishing.

## 6. WORLD DESIGN — WARM, DENSE, BEAUTIFUL VILLAGE

Create a compact, densely arranged, welcoming fantasy village that feels genuinely inhabited, not like an empty map with isolated buildings.

Required locations:
- Central plaza and lively marketplace.
- Adventurer Guild.
- General Shop.
- Guard Post.
- Player home and multiple villager houses.
- Farmland and terraced gardens.
- River, wooden bridges, and fishing dock.
- Forest hunting area.
- Village entrance.

Create carefully organized streets, winding pathways, courtyards, gardens, residential areas, and public spaces.

Add wooden fences, stone boundaries, gates, market stalls, benches, barrels, crates, carts, flowers, street lanterns, signposts, storage areas, and decorative props.

Buildings must have distinct procedural 3D architecture, layered pitched roofs, overhangs, windows, doors, chimneys, stone foundations, and appropriate details—all reading crisply under the pixel filter.

**The village must feel warm, busy, dense, and beautiful without becoming chaotic.** Objects must have deliberate placement, believable spacing, and clear purposes. Never scatter props randomly or leave oversized empty spaces.

### Dynamic Terrain and Elevation

The entire village MUST NOT be flat.

Create natural, controlled elevation differences that read clearly from the top-down pixel camera:
- Raised residential areas.
- Lower riverbanks.
- Elevated building foundations.
- Terraced gardens and farmland.
- Gentle hills, cliff rims, and slopes.
- Small stairs, ramps, and retaining walls.
- Elevated bridges and connected terrain levels.

Use clear visual edge highlights, cliff faces, retaining walls, and cast shadows so height differences are immediately legible from above. Ensure accessible routes between elevations, reliable collision, and proper NPC navigation. No floating buildings, intersecting terrain, or inaccessible areas.

## 7. BUILDINGS AND INTERIORS

All major buildings must be enterable and contain complete, furnished interiors.

Required: player home, Guild, Shop, Guard Post, and villager houses.

Include beds, tables, chairs, shelves, counters, chests, carpets, fireplaces, plants, windows, lamps, and decorations (rendered via matched 3D-to-pixel geometry and/or consistent pixel-art props).

Implement functional animated doors, entrance detection, collision, and smooth interior handling—either via **clean room transitions** (entering interior space and restoring exact exterior doorway position upon exit) or **seamless roof cutaway** revealing the interior in place. Never teleport the player to arbitrary coordinates.

Interiors must be visually distinct, cozy, furnished, and navigable.

## 8. PLAYER CONTROLS

Default controls:
- `WASD` / Arrow Keys: Camera-relative top-down movement (8-directional, normalized diagonal speed).
- `Mouse` / Cursor (optional aim) or Facing Direction: Directional targeting for attacks, farming, and fishing.
- `Mouse Wheel` or `Z`: Optional stepped camera zoom (preserving pixel crispness).
- `E`: Interact or talk.
- `Space` or `Left Click`: Attack or contextual tool action.
- `Shift`: Run.
- `1–5`: Hotbar selection.
- `I`: Inventory and quests.
- `Escape`: Close menus / Pause menu.

Implement responsive movement, smooth turning, terrain height awareness, obstacle collision, and synchronized animations. Resolve contextual input conflicts cleanly.

## 9. LIVING NPC SYSTEM — CRITICAL PRIORITY

Create four unique major NPCs with distinctive appearances, personalities, dialogue, schedules, animations, and friendship progression.

**Guildmaster:** manages monster bounties, combat quests, guild ranks, and adventurer activities.

**Shopkeeper:** sells seeds, bait, potions, and supplies; buys crops, fish, and monster drops.

**Village Guard:** patrols designated routes, checks village gates, guards the Guard Post, carries a glowing lantern, and remains active at night.

**Farmer:** tends crops, waters plants, collects produce, visits the river, and returns home.

Add supporting townspeople to make the village visibly populated. Each must have a defined identity, destination, and activity, not merely act as random walking decoration.

### Individual Daily Schedules

Every NPC must have a clearly structured, individually authored timetable containing:
- Time blocks.
- Destination and navigation route.
- Current activity.
- Appropriate animation.
- Activity duration.
- Next destination and state transition.

Examples include farming, watering, shopping, arranging merchandise, serving customers, reading notices, working at the Guild, talking, sitting, eating, and resting.

Daily rules:
- `06:00–19:00`: Follow individual daytime routines.
- At `19:00`: All NPCs except the Guard return indoors.
- The Guard continues nighttime patrol with an illuminated lantern.
- At morning (`06:00`), NPCs leave naturally and resume their schedules.

### Collision-Aware Navigation — MANDATORY

Every NPC must be fully aware of the environment and collisions.

Implement reliable grid-based pathfinding (e.g., A*), navigation meshes, or waypoint graphs synchronized directly with world collision geometry.

NPCs must detect and avoid buildings, walls, fences, closed gates, furniture, trees, rocks, props, other NPCs, and the player.

They must:
- Follow valid paths.
- Respect terrain heights, stairs, and walkable slopes.
- Avoid overlapping characters and solid objects.
- Wait, yield, or recalculate when routes become blocked.
- Navigate doorways correctly.
- Recover cleanly from getting stuck.

NPCs must NEVER casually walk through objects, walls, fences, furniture, or each other.

### Social Interaction and Greetings

NPCs must recognize the player at an appropriate nearby distance.

When the player approaches:
1. Notice and turn toward the player.
2. Perform a friendly hand-waving animation.
3. Offer a natural greeting (speech bubble/floating pixel indicator or brief greeting).
4. Use personalized dialogue on interaction (`E`) according to personality, time of day, and friendship.
5. Return naturally to the previous activity.

Prevent repetitive greeting spam through cooldowns and interaction states.

### Natural Door Behavior

At `19:00`, NPCs must physically return to their assigned homes or indoor destinations.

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

Use structured state machines and schedule management. Avoid contradictory animation states and uncontrolled random behavior.

## 10. FARMING

Implement a complete farming loop:
1. Equip Hoe.
2. Till valid soil.
3. Plant seeds.
4. Water crops.
5. Grow over multiple days.
6. Display three distinct visual growth stages (3D-to-pixel or matched pixel-art crop sprites).
7. Harvest mature crops.
8. Collect and sell produce.

Track soil state, crop type, planting date, growth stage, watering status, and harvest availability. Integrate growth with the world clock and inventory. Crop states must persist across saves.

## 11. FISHING

Implement interactive fishing at the river and dock.

Allow casting, waiting for a bite, playing a timing-based pixel-styled minigame, and successfully reeling in fish.

Include rod and line visuals, water ripples, bobbers, bite indicators, success/failure feedback, and cooldowns. Create multiple fish species with different rarity, XP, and selling values. Fishing must require active participation.

## 12. COMBAT AND ENEMY AI

Create colorful forest slimes with distinctive appearances, statistics, and animations (procedural smooth-3D slimes rendered through the pixel filter with expressive squash-and-stretch and hopping).

AI states: `Idle`, `Wander`, `Detect`, `Pursue`, `Telegraph`, `Attack`, `Damaged`, `Knockback`, `Defeated`, `Loot`.

Implement directional sword attacks, cooldowns, hit detection, damage, knockback, HP, crisp pixel damage numbers, and suitable invulnerability frames.

Defeated slimes drop Slime Gel and Gold.

## 13. PROGRESSION AND ECONOMY

Implement level, XP, HP, attack power, stamina, gold, inventory, equipment, guild ranks, bounty quests, and friendship progression.

Combat grants XP and loot. Level-ups improve statistics. Quests provide meaningful rewards.

Connect farming, fishing, monster drops, shops, inventory, and currency into one functional economy.

## 14. INTERACTION SYSTEM

Create reusable interactions for NPCs, doors, beds, chairs, benches, chests, notice boards, farm plots, fishing spots, and shop counters.

Detect the nearest valid target in range/facing direction and display crisp contextual interaction prompts (`[E] Talk`, `[E] Enter`, `[E] Sleep`, etc.).

Implement sitting, sleeping, persistent chest storage, readable notices, and functional trading.

## 15. WORLD CLOCK AND DAY/NIGHT

**1 in-game hour = 1 real-world minute (60 seconds).** A complete 24-hour game day lasts 24 real minutes. Make the time scale configurable.

Periods: Morning, Afternoon, Sunset, Night.

Implement smooth atmospheric transitions compatible with the pixel pipeline: bright morning, warm afternoon, golden sunset, and cool but clearly visible nighttime.

Use glowing windows, street lanterns, torches, and warm point lights that create rich pixel-art lighting pools at dusk and night.

One centralized world clock must synchronize NPC schedules, doors, crop growth, shops, activities, lighting, and quests.

Sleeping in a bed advances time to `06:00` and restores HP and stamina.

## 16. UI AND AUDIO

Create a polished **cozy pixel-art UI** matching the game's visual identity (crisp borders, readable pixel/retro typography, warm parchment/wood tones, clean spacing).

Include: HP/stamina bars, gold counter, clock/day indicator, level/XP, five-slot hotbar (Sword, Hoe, Watering Can, Seeds, Fishing Rod), inventory, quests, dialogue box, shop interface, fishing minigame, contextual interaction prompts, pause menu, and settings (including audio & optional pixel scale/fullscreen controls).

Display a dismissible control guide. All UI buttons and keybinds must function cleanly.

Create procedural or native audio for footsteps, sword swings, enemy hits, item collection, tilling/watering, fishing splashes, doors, UI clicks, leveling up, and quest completion. Add soothing ambient sounds (river, breeze, night crickets) and mute/volume controls.

## 17. SAVE SYSTEM

Use the best persistent storage supported by the platform. Save player position, level, XP, HP, stamina, gold, inventory, equipment, crops, time/day, quests, NPC friendship, chest contents, and world state.

Implement validation, safe loading, versioning, and confirmed reset.

## 18. PERFORMANCE AND ENGINEERING

Optimize for the actual environment. Reuse procedural geometry and materials, use instancing for repeated props/foliage/tiles, batch or atlas 2D pixel props, control real-time shadow costs, optimize collision/pathfinding ticks, and manage offscreen render targets efficiently.

Maintain smooth, responsive frame rates and stable input handling.

## 19. DEVELOPMENT AND VALIDATION

Develop in tested, verified phases:

**PHASE 0:** Inspect tools, project, platform, and choose suitable technology. Lock the color palette, virtual pixel resolution, and camera projection math.

**PHASE 1:** Build the **3D-to-Pixel Rendering Pipeline** (pixelation shader, stepped toon lighting, anti-shimmer camera) + **Signature Capsule Character** + procedural animations + hybrid prop pipeline test (procedural 3D vs matched pixel-art props). Validate that the visual style looks genuinely like consistent top-down pixel art!

**PHASE 2:** Build multi-elevation terrain, village layout, procedural 3D architecture, stairs/ramps, high-detail props, top-down camera with occlusion fade/cutaway, player movement, and collision.

**PHASE 3:** Build enterable interiors, animated doors, NPC schedules, collision-aware pathfinding, social greetings/waving, and nighttime indoor routines.

**PHASE 4:** Build farming, fishing, slime combat, inventory, trading, quests, and progression.

**PHASE 5:** Synchronize world clock, lighting transitions, lanterns, NPC routines, crop growth, and persistent save/load.

**PHASE 6:** Polish pixel UI, VFX (hit sparks, water splashes, dust puffs), audio, performance, and end-to-end gameplay loops.

Do not expand a system before its critical functionality works and is tested.

## 20. AGENT RULES AND FINAL ACCEPTANCE

Inspect files before editing. Preserve working code. Keep systems modular and organized. Never create fake interactions, empty placeholders, missing textures, or untested claims. Test significant changes, fix errors, maintain accurate documentation, and track progress.

The finished game MUST feature:
- A cohesive **Hybrid 3D-to-Pixel Top-Down** visual identity with unified palette, lighting, and pixel density.
- Procedural smooth-3D signature capsule characters with flat bottoms and clear animations.
- Crisp angled top-down camera with smooth tracking and occlusion handling behind tall structures.
- A warm, dense, carefully planned village with readable multi-level terrain elevation.
- Consistent high-detail props (either 3D-to-pixel or palette/perspective-matched 2D pixel sprites with valid collision).
- Collision-aware NPCs with individual schedules, friendly greetings/waving, animated doors, and nighttime home routines.
- Complete enterable interiors and interactive buildings.
- Full farming, fishing, slime combat, quests, inventory, trading, and progression loops.
- Synchronized 24-minute day/night cycle with warm nighttime lighting.
- Persistent saves, pixel-styled UI, audio, and stable performance.

Deliver the complete runnable project using the format and technology supported by the environment. Never deliver only a static scene, isolated model, design document, or nonfunctional prototype.

The final result must look like handcrafted cozy top-down pixel art powered by consistent 3D depth—inside a genuinely alive, warm fantasy village RPG.
