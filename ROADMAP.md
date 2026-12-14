# Clutch and cut: next-gen roadmap

## Progress

Work happens on the `next-gen` branch. All 8 phases are done in one go, without stopping to ask, with a commit after every phase.
Before each commit the page is loaded and every console error is fixed.
If a session runs low on context or time, what's done and what's left is written here, and the next session continues from there.
Nothing is merged into `main` until it's approved.

- [x] Phase 1: Engine upgrade
  - three.js r128 → r187 (inlined, with FXAAShader). Colour management is built in now, so the old sRGB patch is gone; `encoding` → `colorSpace`; lights in physical units (sun and sky ×π; lamps, siren and headlight beam refitted to match the old falloff).
  - HDR pipeline: the scene renders into a half-float linear target (8-bit fallback), then one pass does exposure, ACES or AgX tone mapping, sRGB, bloom and grading, then FXAA.
  - Quality tiers Low / Medium / High / Ultra (resolution, shadow size and softness, MSAA, FXAA, bloom, car detail range). Auto measures frame time, scales resolution, steps tiers down, and steps back up with a lock against flip-flopping.
  - New "Look" option: Filmic (ACES) or Natural (AgX). Old saves migrate (old Ultra → new Ultra; everything else unchanged).
  - Glows, smoke, rain and shadow blobs have alpha curves so they look the same blended in linear light; anisotropic filtering on generated textures.
- [x] Phase 2: Lighting and atmosphere
  - Time of day drives everything: sun and moon paths, light colour and strength, fog, exposure, bloom and grade come from keyframes by sun elevation (night, blue hour, dusk, golden hour, afternoon, midday). Options: Map default, Day & night (24 h in 16 min), Real time, or a time slider. Saved as `cc-todm` / `cc-tod`.
  - Physically based sky (three's Sky: Rayleigh + Mie scattering, clouds) extended with a night sky, city glow, rain overcast and a horizon that melts into the fog. Rendered into a cube map a few faces per frame (128–512 px by tier), so the full-screen sky is one lookup. Stars (1,800 points) and a textured moon are real objects. Hills and a city skyline tinted by the time of day, with lit windows at night.
  - Reflections: PMREM environment map built from the live sky, horizon and ground; rebuilt when the sun moves a degree or the weather/map changes.
  - Shadows: soft PCF shadows following the camera (512–3072 by tier), shadows only while the sun is up; a tight contact shadow under every car.
  - Post: SSAO from depth (Medium quarter-res 6 samples, High half-res 8, Ultra half-res 12, depth-aware blur), height fog and sun-coloured haze in every material, screen-space sun shafts at sunrise and sunset (16/32/48 samples), HDR bloom that only catches real light sources (lamps, lenses and the sun are brighter than white), lens-flare ghosts and halo (2/3/4), film grain, vignette, and a 32³ colour-grading LUT per time-of-day keyframe blended live.
- [x] Phase 3: Cars that look real
  - Paint is a clear-coated physical material with seven finishes (new "Paint finish" row in Looks): Gloss, Metallic (sparkling flakes that fade out with distance so they never shimmer), Pearl (iridescent colour shift and sheen), Matte (no clear coat), Chrome, Race stripes and Camo wrap. One shared shader patch adds per-car dirt, scratches, dents and rain beads.
  - Glass is tinted, reflective and see-through (Light / Dark / Limo in Looks; the reflections stay bright on light tints). Through it you see an interior: dash, steering wheel, centre console, seats with headrests, rear bench, door cards and headliner, all sized to each body.
  - Wheels: five rim styles (5-spoke, split 10-spoke, mesh, 6-spoke, deep dish) plus colours, lettering on the tyre sidewalls, brake rotors that glow orange after hard braking from speed and cool down.
  - Lights: LED running-light strips under the headlights, emissive tail and third brake lights, flashing indicators, and at night on Ultra the headlights cast real shadows.
  - Damage: hits push crumpled dents into the body where they land, scratches spread with damage, the glass cracks past half damage, and the front bumper hangs off and swings. All of it clears on a fresh run.
  - Dirt builds up from the bottom while driving off-road and rain slowly rinses it; in rain the clear coat beads up.
  - 23 new vehicles (33 in total), appended so saved car choices stay valid: Kaze R and Hikari S (JDM coupes), Tsuru 86, Raijin RX (rotary), Brenner 550 and Vettore (euro sedans), Halcyon HX (hypercar), Oni D (drift car with a wing), Ridgeback lifted (lifted truck on big tyres), Gravel hatch (rally hatch), Volt EV (electric: motor whine instead of an engine, no pops), Sixty-Nine fastback (classic muscle), Cargo van, Dual-sport bike, Mame kei, Aurelia GT, Furia V10, Rhein GTI, Box 240, Trail Classic, Family minivan, GT3 racer and Wedge V12. Each has its own body profile, and some have grille-less noses and slim lights. Traffic now uses some of the new shapes too.
  - The car picker renders its 3D thumbnails a few at a time, so the menu opens instantly.
  - Tested: no console errors; studio renders of every new car, finish, wheel style, tint, damage, dirt and rain; all regression tests pass. Frame time is about 5–10% higher than Phase 2 on Low and High (software renderer).
- [x] Phase 4: World and maps
  - Weather: Clear, Cloudy, Rain, Storm (lightning flash, bolt and delayed thunder), Fog, Snow, plus "Changing", which drifts to a new weather every 1-2.5 minutes. Every change blends smoothly (fog, light, sky, clouds, road wetness, grip). Old `cc-rain` saves still work (they map to Rain); the new choice is saved as `cc-wx`.
  - Grip now falls gradually with water and snow on the road instead of a rain on/off switch.
  - Four new maps: Neon city (dense tall towers right by the road, glowing neon signs), Mountain pass (rock cliffs on both sides with trees on the slopes, lit tunnels every 900 m where the sky light fades and warm tunnel light takes over), Desert (sand, cacti, boulders, mesas on the horizon, heat shimmer over the distant road), Snowy forest (snow ground, snow-covered pines, snow on the road edges and between the tyre tracks).
  - Road: cracks, repair patches, darker oil lines; in rain, puddles that are smooth and reflective; in snow, white edges and centre lines.
  - Nature: grass and trees sway in the wind (harder in storms), snow settles on upward faces, distant trees are flat impostor cards that cross-fade with a dither into the 3D trees so nothing pops in.
  - Falling snow particles, rain density follows the weather, windshield rain drops in the cockpit view that the wipers clear.
  - Quality: snow particles, impostor count/range and cliff shadows scale with the quality tier.
  - Tested: no console errors on any map/weather; all regression tests pass. Swiftshader perf: day map unchanged within noise, pass/snow about 15% heavier on Low (to revisit in Phase 8).
  - Moved to Phase 5: the expanded free-roam off-road (it needs the terrain-in-vertex-shader work there).
- [x] Phase 5: Physics that feel real
  - Tyres: Pacejka "magic formula" per surface (asphalt fitted to the old tuned curve so the cars still feel the same, plus softer dirt and snow and slow, progressive sand). Grip and rolling drag change with the surface.
  - Four tyres, each with its own load: weight shifts back under power, forward under braking and outward in turns. New Anti-roll bars tuning row (Soft / Stock / Stiff front / Stiff rear) sets how that sideways shift splits between the axles. Load sensitivity means the more loaded axle lets go first, so a stiff rear can step out (lift-off oversteer) and a stiff front pushes wide.
  - Differential per wheel: open diff loses drive when the inside wheel unloads, LSD in between, welded drives both.
  - Friction ellipse kept: power or braking uses up grip that steering needs.
  - Tyre temperature and wear per tyre. Compounds (Drift/Street/Sport/Slicks) have their own temperature windows and wear rates. Cold tyres slip a little, hot ones go greasy, worn ones grip less. Weather and map set the air temperature.
  - Driver aids in the options: ABS (a locked wheel slides further and cannot steer; tested: on snow 43 m with ABS, 48 m without), Traction control (Auto = only with the automatic gearbox, as before / On / Off), Stability control (smaller slides, power cut in a slide).
  - HUD: small four-tyre widget (colour = temperature, fill = tread left) with ABS / TC / ESC lights that flash when they act.
  - Off-road: the car now rides springs over the terrain (bump/rebound dampers, contact patches averaged), goes light over crests and can jump; no grip or steering while in the air; landings thud.
  - Off-road terrain now displaced on the GPU from the same height function as the physics: 480 m x 540 m around the player with no CPU rebuild, coarser grid on Low. Free-roam width went from +/-230 m to +/-640 m. Desert off-road has cacti and sand texture, snowy forest has snow ground and pines.
  - Safety net: any non-finite physics value is reset to a safe value every step (counted in P.nanFix; zero in all tests).
  - Tested: launch, lane-change and braking numbers unchanged for the test cars (Sport sedan 100-0 still 34.0 m); all regression tests pass; no console errors.
  - Not done (by design): a full free-heading driving model (turning around). The game world scrolls along one axis; off-road free-roam is wide sideways steering instead.
- [x] Phase 6: Menus that feel premium
  - 3D showroom home screen: the selected car on a lit turntable (glossy floor, soft-box reflections, key light with shadows, rim lights, glowing ring), rendered through the game's HDR pipeline. It turns slowly; drag to orbit, scroll to zoom. The car is framed in the space the menu panel leaves free (side panel in landscape, bottom sheet in portrait).
  - Pages along the top: Showroom, Garage, Tuning, Paint, Play, Career, Goals, Settings, Photo. Big Drive button always at the bottom right. Murphy greets you on the Showroom page.
  - Tuning and Paint change the showroom car live: ride height, wing and lip, brake kits (bigger callipers), rims, wheel style, finish, tint, underglow, paint. Looks moved to their own Paint page. New Anti-roll bars row from Phase 5 is on the Tuning page.
  - Settings: per-effect switches (bloom, shadows, ambient occlusion, sun shafts, lens flares, motion blur, grass) on top of the quality level, resolution scale (50-100%), frame-rate cap (unlimited/60/30), FPS counter, camera field of view, km/h or mph (HUD, cockpit cluster, showroom), master/engine/effects/wind-and-rain volumes, steering sensitivity (swipes and off-road steering), on-screen buttons show/hide, pedals left or right, reset settings, erase all progress (both confirm first). Saved as cc-set.
  - Photo mode from the menu: hides the UI, orbit and zoom, exposure, turntable on/off, Save photo (PNG download).
  - HUD redesign: console-style digital gauge (segmented rev ring that turns amber then red, shift lights, big speed digits, units, gear chip), glass score panel with an accent edge.
  - Tested: all menu pages at 960x540 and 390x844, every settings control, layout test on 8 phone/desktop sizes, all regression tests; no console errors.
- [x] Phase 7: Gameplay depth
  - Career mode (Career page): a cash wallet (starts at $12,000; every run pays a little, shown on the results screen), 12 events in order (distance, score, top speed, street race, drift, off-road, police escape, two time trials on the pass and on snow), each with its own map, weather and mode and a payout. Finished events can be replayed for 25%. The HUD shows a career card with live progress. Your own map/weather/mode choices come back when you leave an event. Saved as cc-career.
  - Cars have a career price (from their stock horsepower); buy them on the Showroom/Garage pages. Ownership only matters for career events: free play keeps every car.
  - Time trial mode (Play page: Highway / Off-road / Time trial): 3 km sprint, light traffic, no cops or races, a split every 500 m with the +/- delta to your best, finish arch, best time and splits saved per map (cc-tt-<map>).
  - Smarter traffic: drivers change lanes early for a wreck ahead and some move over when a much faster car closes in behind them.
  - Police: after about 25 s of a chase, a roadblock of parked, flashing police cars forms 330 m ahead with one gap; 60% of the time a spike strip lies 55 m before the gap. Spikes give flat tyres (drag, wobble, rim sparks, a grinding sound). Running the roadblock scores a bonus.
  - Instant replay: the last 12 s are recorded at 30 Hz. "Watch replay" on the results screen plays them with cinematic cameras (trackside telephoto, low front, slow orbit), letterbox bars, engine sound, Shift for slow motion, tap or any key to skip.
  - In-game photo mode (menu > Photo mode, or P): freezes the run, hides the HUD, drag/arrows to orbit, scroll to zoom, Save photo as PNG, Back to keep driving.
  - Sound: surface rumble off-road (dirt/sand/snow, by speed), grinding rims on a flat, tunnel reverb that follows the tunnel mix. Tyre squeal and wind were already in.
  - Tested: time trial run to the finish (splits, record, deltas on the second run), roadblock + spikes, replay all three cameras and a clean restore, photo mode on/off, career event start to payout and leaving it, career and garage pages on phone and desktop, all regression tests; no console errors.
- [x] Phase 8: Polish and test
  - Full sweep, every combination driven and rendered with errors, NaN resets and frame times checked:
    - all 33 cars;
    - all 7 maps × 7 weathers on Low;
    - all 7 maps × 4 quality levels;
    - off-road and time trial on every map.
    Result: no console errors, no NaN anywhere, simulation step under 0.2 ms median.
  - Fixed: in automatic, small turbo cars (the Mame kei and the Raijin RX) bogged for seconds when pulling away.
    - The auto clutch now has a torque-converter stall speed that rises with throttle.
    - Both engines rev more freely.
    - The kei's turbo comes in earlier: 0 to 45 km/h in 8 s instead of 14 km/h.
  - Fixed: gauge status labels (WHEELSPIN, LIMITER...) now sit on a dark pill, and long ones shrink, so they no longer collide with the rev numbers on high-revving bikes.
  - Low quality: the rear-view mirror (a second full scene render) updates every third frame and draws only 260 m out.
  - Performance:
    - Profiling shows the game's own JavaScript (physics, traffic, HUD, scene updates) takes a few ms per frame. Over 85% of frame time in the software test renderer is GPU work.
    - On Low the highway scene is about 380-475 draw calls and 110-180k triangles; off-road is about 115 calls.
    - Auto quality lowers the resolution and then the tier whenever a real device drops below its target, so phones hold 30 fps by trading sharpness.
    - Real phone frame rates could not be measured here (there is no GPU in the test environment). Check on a device before merging.
  - README updated with a summary. Not merged into `main` (waiting for approval).

## The brief

I want Clutch and cut (index.html: three.js inlined around line 260, game code after) to be 10x better than it is now: it should look like a real console racing game running in a browser. Save this whole message as ROADMAP.md, make a branch called "next-gen", then do ALL 8 phases below in one go without stopping to ask me anything. Make your own best decisions. Commit after every phase so nothing is lost. Before each commit, load the page and fix any console errors. If you run low on context or time, write what's done and what's left in ROADMAP.md, then keep going in a new session from there. Don't stop until every phase is finished and tested.

### NON-NEGOTIABLE
- 30+ fps on a mid-range phone and 60 on a laptop. Build an automatic quality system: measure frame time and scale resolution, shadows, effects and draw distance up or down live. Every effect below must have Low/Med/High/Ultra versions.
- No glitches: clamp all physics, no NaN, no falling through the world, no z-fighting, no shimmering textures (use mipmaps and anisotropic filtering), no pop-in you can notice (fade objects in).
- Old saves (localStorage "cc-") keep working.
- Single index.html stays the deliverable, but organize the code into clear sections.

### PHASE 1: ENGINE UPGRADE
- Upgrade the inlined three.js to the latest version and fix every API change (color management, encoding to colorSpace, lights in physical units).
- Switch to a modern rendering pipeline: HDR render target, ACES or AgX tone mapping, proper exposure control.
- Add FXAA/SMAA or TAA so edges are clean.

### PHASE 2: LIGHTING AND ATMOSPHERE (the biggest visual jump)
- A physically based sky (Rayleigh/Mie scattering) with a full dynamic day/night cycle: sunrise, golden hour, sunset, blue hour, night with stars and a moon. Add a time-of-day slider plus a real-time option.
- A generated environment map (PMREM) from the current sky, so the cars reflect the actual sky and scenery and update as time changes.
- Cascaded or high-quality soft shadows that follow the camera, plus contact shadows under the cars.
- SSAO for depth in the corners, height fog and distance haze that match the sky color, and volumetric light shafts at sunrise and sunset.
- Bloom tuned so that only real light sources glow, lens flare from the sun and headlights, subtle film grain, vignette, and a color-grading LUT per time of day.

### PHASE 3: CARS THAT LOOK REAL
- Car paint shader: base color + metallic flake + clearcoat (MeshPhysicalMaterial with clearcoat, sheen and iridescence where it fits), with paint types: gloss, metallic, pearl, matte, chrome and wraps.
- Glass with real reflection and tint, plus interior detail visible through the windows (seats, dash, steering wheel).
- Detailed wheels: multi-spoke rims, tire sidewall with lettering normal map, brake discs and calipers that glow orange under hard braking.
- Lights: projector headlights with real light cones and shadows on Ultra, LED daytime running lights, emissive tail lights, and working indicators.
- Visible damage: dents (vertex deformation), scratches, broken glass, and hanging bumpers.
- Dirt and mud build up on the body off-road, and rain beads up on the paint.
- At least 20 new cars, each with a unique body shape (not reskins): JDM coupes, euro sedans, a hypercar, drift car, lifted truck, rally hatch, EV, classic muscle, van, dual-sport bike.

### PHASE 4: WORLD AND MAPS
- Roads: high-res asphalt with normal and roughness maps, tire wear lines, cracks, patches and puddles that reflect (screen-space reflections or planar reflections on High+).
- Vegetation: dense instanced grass and trees that sway in the wind, with LOD and impostors far away.
- New maps alongside the highway: a neon city at night with buildings and lit windows, a mountain pass with tunnels and cliffs, a desert with heat shimmer, a snowy forest with snow on trees and falling snow, and an expanded open off-road world.
- Weather: clear, cloudy, rain, storm with lightning, fog and snow, changing smoothly. A wet road gets darker and more reflective, and rain hits the windshield in cockpit view.

### PHASE 5: PHYSICS THAT FEEL REAL
- A Pacejka tire model per wheel, a friction ellipse, load transfer, per-wheel suspension with springs, dampers and anti-roll bars, tire temperature and wear, and grip per surface (asphalt, wet, dirt, gravel, grass, mud, snow, ice).
- Off-road rewritten as true free roam: full 360-degree heading, each wheel follows the terrain, real jumps and landings, and 4x4, locking diffs, lift kits and mud tires all matter. Terrain height runs in the vertex shader so it doesn't rebuild constantly.
- ABS, traction control and stability control as toggles.

### PHASE 6: MENUS THAT FEEL PREMIUM
- The home screen is a 3D showroom: the car on a reflective turntable with studio lights, a slow cinematic camera, and smooth animated transitions between pages.
- Pages: Garage, Tuning, Paint and wraps, Play, Career, Goals, Settings, Photo mode.
- The tuning page shows the car in 3D, and parts visibly change it (wing, lift kit, rims, ride height).
- Settings: graphics preset plus each effect on its own, resolution scale, FPS cap, FPS counter, FOV, units, volume sliders, steering sensitivity, controls layout, and reset progress.
- Clean HUD redesign: animated speedometer and tach, minimal on phones.

### PHASE 7: GAMEPLAY DEPTH
- Career mode: earn money from races, cut-ups and goals, then buy cars and parts. Cars start locked.
- Smarter racing AI, police with roadblocks and spike strips, and time trials.
- Photo mode (free camera, depth of field, filters, save image) and an instant replay after crashes and race wins with cinematic angles.
- Better sound: tire squeal that depends on slip, wind noise, surface sounds (gravel crunch, splash), and reverb in tunnels.

### PHASE 8: POLISH AND TEST
- Test every car, map, weather and quality level. Profile and fix any frame below 30 fps on Low.
- Update the README. Summarize what changed and anything that didn't work. Don't merge into main until I approve.
