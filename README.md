# Clutch and cut

A 3D driving game in one file (`index.html`). Play it here:
https://collin1616.github.io/Clutch-and-cut/

Murphy the corgi rides along and gives tips. Everything is saved on your device.

## Next-gen update (branch `next-gen`)

The whole game was rebuilt to look and play like a console racing game, running in the browser. The details of each phase are in [ROADMAP.md](ROADMAP.md).

**Graphics**
- three.js r187 with an HDR pipeline: tone mapping (Filmic or Natural), bloom, colour grading, ambient occlusion, sun shafts, lens flares and motion blur.
- Time of day drives the sun, moon, sky, fog and exposure, with a physically based sky and live reflections.
- Clear-coat car paint in seven finishes, see-through glass with interiors, five rim styles and glowing brakes. Damage dents the body where you hit, and dirt builds up off-road.
- 33 vehicles, from a kei car to a hypercar, including two motorbikes.

**World**
- 7 maps: Night, Day, Coast sunset, Neon city, Mountain pass (with tunnels), Desert and Snowy forest.
- 7 weathers: Clear, Cloudy, Rain, Storm, Fog, Snow, and Changing, which blends from one weather to the next.
- Wet roads with puddles, snow on the lines, trees and grass that sway in the wind, and rain on the windshield with working wipers.

**Driving**
- Each tyre has its own load, temperature and wear.
- Surfaces have different grip: asphalt, wet, snow, dirt and sand.
- Driver aids you can switch: ABS, traction control and stability control.
- Off-road suspension lets the car jump over crests.

**Modes**
- **Highway**: traffic, street races, and cops that chase you, set roadblocks and lay spike strips.
- **Off-road**: free roam over hills.
- **Time trial**: a 3 km sprint with a split every 500 m and your best time saved for each map.
- **Career**: 12 events with cash payouts. Buy faster cars with your winnings (free play keeps every car).

**Extras**
- **Instant replay**: the last 12 seconds, shown with cinematic cameras.
- **Photo mode**: available from the in-game menu and from the showroom.

**Menus and settings**
- 3D showroom, plus Garage, Tuning, Paint, Goals and Settings pages.
- Settings cover per-effect switches, resolution, frame-rate cap, FPS counter, field of view, km/h or mph, separate volumes, steering sensitivity and button layout.

**Performance**
- Quality levels Low, Medium, High and Ultra, plus Auto. Auto measures the frame time, then lowers resolution and quality until the game runs smoothly, and raises them again when it can.
- On Low, the rear-view mirror updates every third frame.
- The game's own code takes only a few milliseconds per frame, so the frame rate depends mostly on the graphics chip.

**Saves**
- Saves from older versions (`cc-` keys) still work.

## Controls

| Action | Keys | Touch |
|---|---|---|
| Gas / brake | ↑ / ↓ | Gas / Brake buttons |
| Lanes / steer | ← → or A D | Swipe or arrow buttons |
| Shift | E / Q | ▲ / ▼ |
| Clutch (manual) | Space | Clutch button |
| Camera | V | Chase / cockpit |
| Photo mode | P | Menu > Photo mode |
| Menu | Esc | ☰ |
