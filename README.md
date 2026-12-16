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

**Realistic graphics update**
- Car bodies: sharper shoulders, a feature line along each flank and a rocker crease, fenders that swell over the wheels, panel gaps and shut lines on the paint, black window seals and frit bands round the screens, orange-peel clear coat.
- Car details: modelled tyres with tread and sidewall lettering, multi-spoke rims with lug nuts, drilled brake discs and calipers sized to the car, flush wheel fitment, squarer mirror housings, recessed door handles, projector headlights under clear covers, LED tail-light textures (light bars on modern cars), rear diffusers with fins (carbon fibre on sporty cars, with carbon wings), mesh grilles, a paw badge and a number plate on every car.
- Every texture is generated in code: asphalt with stones and wear, gravel verges, meadow grass, bark, leaves, pine needles, palm fronds, tyre tread, brake discs, grilles and building facades.
- Roads: detailed asphalt close up, slow light and dark patches so the surface never repeats, and gravel verges that slope down to the grass.
- Nature: pines built from layered needle branches, broadleaf trees and bushes made of leaf cards that let light through, ribbed cacti, weathered boulders with lichen, and far trees drawn as baked look-alikes of the near ones. Colours are natural, with less saturation.
- Buildings: four facade styles (glass offices, concrete flats, brick, ribbon windows) at real floor heights, with reflective glass, parapets, gravel roofs and windows that light up one by one at night in warm and cool tones.
- Roadside: steel guardrail posts with spacer blocks, street lamps with real heads and lenses.
- Sharper image: no constant lens fringing.
- Lighter versions of the trees on Low and Medium, so phones keep their frame rate.

**World**
- 7 maps: Night, Day, Coast sunset, Neon city, Mountain pass (with tunnels), Desert and Snowy forest.
- 7 weathers: Clear, Cloudy, Rain, Storm, Fog, Snow, and Changing, which blends from one weather to the next.
- Low-beam headlights with a cut-off line, so the car in front is not blown out to white. Lens flares come only from the sun.
- Wet roads with puddles, snow on the lines, trees and grass that sway in the wind, and rain on the windshield with working wipers.

**Driving**
- Free steering: the car turns where you point it and drives the way it faces. The car reacts right away: a tap is a quick small correction, and holding a key reaches full steering in under a quarter of a second. The wheel turns less the faster you go, and full lock always uses about the same share of the tyres' grip, so a tap is a small correction at any speed.
- Steering assist (Settings: Off, Normal, Strong): on Normal the car takes most of each bend by itself and lines up with the road when you let go (it never pulls against you while you steer), so a lane change is "hold, then release". Off is pure physics.
- Curvy roads: sweepers, tight corners on the mountain pass, S-bends and hills, with banking on the bigger corners and chevron signs on the outside of sharp ones. The road is endless and the same for each map every time. Where the road winds back past itself (hairpins on the pass and the snowy forest), the land between the two parts forms one hillside, so grass from another part of the road never hangs over you.
- The edge of the road has less grip, and the guardrails scrape speed off instead of letting you through.
- Exhaust flames on the rev limiter, lift-off crackles and nitrous (blue), and flames from a badly damaged engine.
- Each tyre has its own load, temperature and wear.
- Surfaces have different grip: asphalt, wet, snow, dirt and sand.
- Driver aids you can switch: ABS, traction control and stability control.
- Off-road suspension lets the car jump over crests.

**Modes**
- **Highway**: traffic, street races, and cops that chase you, set roadblocks and lay spike strips.
- **Off-road**: free roam over hills.
- **Time trial**: five races (Drag, Sprint, Classic, Rush hour, Long haul) with medal times worked out from your car's speed.
- **Career**: 12 events with cash payouts. Buy faster cars with your winnings (free play keeps every car).

**Camera**
- Third-person chase camera that sits behind the car, follows with a slight delay through corners, looks a little ahead, and pulls back with a wider view at speed. It never dips below the road or through tunnel walls.
- Three views: Chase (default), Far chase and Cockpit.
- Every camera and steering value is in one block, `CAMCFG` and `STEER`, near the top of the game script in `index.html`.

**Extras**
- **Instant replay**: the last 12 seconds, shown with cinematic cameras.
- **Photo mode**: available from the in-game menu and from the showroom.

**Visual upgrade**
- Menus redesigned: a top bar with the paw logo and pill tabs, frosted-glass panels, new fonts (Chakra Petch for headings, Inter for text), glowing selection chips, car cards that lift on hover, a shining Drive button, and smooth entrance animations for every page, panel and results card.
- Showroom turned into a photo studio: a dark cyclorama, softbox lighting, a polished concrete floor that reflects the car, a glossy turntable with an LED ring, standing light bars and drifting dust. The camera swoops in when the menu opens and eases between cars.
- Driving screen: glass panels with a soft edge highlight, an accented score card, a bezel around the rear-view mirror, and score pop-ups that glow and bounce.
- Fades between the menu and a run.
- Streetscape: shopfronts on the ground floor of buildings (lit at night), cornices and rooftop air-con units, stair housings and water tanks, raised sidewalks with granite curbs in the city, street trees, and parking lots full of parked cars.
- Car paint: crisper metallic reflections and a cleaner reflection of the horizon on the body.

**Realism update**
- Real 3D mountain ranges all round the horizon instead of a flat painted backdrop: forest, meadow, bare rock and snow by height and slope, great massifs with lower ridges between, layered sandstone mesas in the desert, snowfields on the snow map, alpine peaks on the pass. Lit by the sun, with distance haze and mist in the valleys.
- Mountain-pass walls rebuilt: ledges and gullies in the rock face, a new rock texture (strata, fractures, lichen) projected so it never stretches, per-pixel bumps, grass on the ledges.
- Snow settles in soft clumps on the tops of branches (no more striped trees).
- Car paint reflects the real surroundings (the mountains, a tree line, the dark road under the car) in a sharper reflection map; the lower body darkens toward the sills like a real car; smoother wheel arches and body on the detailed models.
- Wild grass clumps with thin blades, seed heads and wildflowers; lusher and drier patches in the meadows; softer leaf edges on trees.

**Every car based on a real one**
- Each car keeps its name but is now proportioned from a real production car: real length and width, axle positions, overhangs, roof height, windscreen and rear-window positions. No logos, badges or brand names. Sport sedan: Acura TLX · Hot hatch: Civic Type R · Muscle V8: Mustang GT · Rally turbo: WRX STI · Super wagon: RS6 Avant · Trail SUV: 4Runner · Kaze R: Skyline R34 · Hikari S: S2000 · Tsuru 86: AE86 Trueno · Raijin RX: RX-7 FD · Brenner 550: M5 · Vettore: Giulia QV · Halcyon HX: LaFerrari · Oni D: Silvia S15 · Gravel hatch: GR Yaris · Volt EV: Model 3 · Sixty-Nine fastback: '69 Mach 1 · Cargo van: Sprinter · Mame kei: N-Box · Aurelia GT: DB11 · Furia V10: Huracan · Rhein GTI: Golf GTI · Box 240: 240 sedan · Trail Classic: Cherokee XJ · Family minivan: Odyssey · GT3 racer: 911 GT3 · Wedge V12: Countach · Sierra and Ridgeback: full-size pickups.
- Signature details: tri-bar tail lamps and slanted lamps with three LED bars on the Mustang, the '69 keeps its quad lamps with tri-bar tails, twin kidney grille on the M5, round lamps on the 911, pop-up lamps on the AE86 and the RX-7, the red pinstripe through the GTI's grille, a bonnet scoop on the STI and vents on the GR Yaris, rectangular sealed beams and a slotted grille on the XJ, a big single-frame grille on the RS6, a factory wing on the R34.
- Bikes: braided brake lines from the master cylinder to each caliper, throttle and clutch cables, coolant hoses, fairing fasteners, inner fairing panels; riders get carbon knuckle armour, wrist cuffs, helmet vents and a visor seal.

**Motorcycles, modelled part by part**
- Both bikes are built at real scale from real parts. Tyres are lathed with a round crown and a moulded tread (sport) or blocks of knobs (dual sport). The sports bike has split-spoke cast rims with a pinstripe, twin floating drilled discs on gold carriers and radial monobloc calipers; the dual sport has 36 laced spokes per wheel and a single disc.
- A raked steering head carries the upside-down forks (gold outer tubes, dark inner tubes, axle clamps, preload caps), both yokes, clip-ons or a tapered bar with hand guards, levers and the brake reservoir. The whole front end turns with the steering.
- Twin-spar aluminium frame with pivot plates (sports) or a black chromoly perimeter frame (dual sport), braced swingarm, monoshock with a gold spring and a reservoir, rearsets, sprockets and a textured chain that wraps both sprockets.
- Engines show their cases, clutch and alternator covers and radiator. Headers are heat-tinted titanium (blue at the port, bronze, then grey). The sports bike runs into an angular side silencer with a carbon cap; the dual sport loops round the cylinder into a high pipe under the tail.
- Bodywork is a pointed nose cone with slim slanted LED headlamps and a ram-air intake, upper and lower side fairings built as real panels with rolled edges, a tank with knee cut-outs, a slim upswept tail with LED strips, an undertray, a plate hanger with indicators, a belly pan, a smoked screen, a TFT dash and mirrors with indicators. The paint carries a two-tone livery with white sweeps, drawn in side projection so it lines up across every panel. Repainting a bike repaints the livery.
- Riders are swept along a jointed skeleton: leathers with coloured panels and a sheen, an aero hump, shoulder armour, knee sliders, gauntlet gloves wrapped round the grips, boots on the pegs, and a clear-coated helmet with a mirrored iridium visor (a peak on the dual sport).
- First-person on a bike now looks out of the rider's helmet over the real machine: screen, dash, mirrors and bars, instead of a placeholder cockpit.

**Visual overhaul: bodywork, paint, streets**
- Every car body has a crisp character line down each flank. Above it the side leans in to the shoulder and catches the sky; below it the side tucks under into shade, so each car reads as pressed steel instead of soft clay. The line runs level along the car (it is not bent up over the wheels) and fades out round the nose and the tail.
- Tighter shoulders and a wider glasshouse: the edge between the bonnet and the wings is a small radius instead of a 20 cm roll, and the cabin sits out near the edge of the body instead of perched on a wide shelf.
- Less balloon: the wings no longer swell far past the doors. The doors are nearly as wide as the wheel arches, which keep a tight edge and a small flared lip round each opening.
- Panel gaps (doors, bonnet, boot, bumper joints) are drawn at their true coverage when they are thinner than a pixel, so they stay visible and steady from the chase camera instead of fading out beyond a metre.
- Deeper clearcoat: the lacquer reflects the sky and the horizon more strongly, so dark paint shows its shape instead of going flat black.
- Both motorcycles are rebuilt. The sports bike has a nose fairing with a screen and twin lamps, side panels round the engine, a sculpted tank, seat and tail, a fork, a swingarm, a subframe, clip-on bars and mirrors, and a side exhaust. The dual sport has a headlight cowl, radiator shrouds, a high front fender, an exposed engine with a skid plate, wide bars and an upswept exhaust. The riders are built from tapered limbs on real joints: tucked in on the sports bike, upright on the dual sport.
- Asphalt is shaded in world space, so the road no longer repeats every 40 m. Older and newer surface blotches, polished wheel tracks, oil down the middle of each lane, cut-in repair patches with sealed edges, black tar snakes where cracks were sealed, the paving joint beside each lane line, and a coarser grain that still reads from the chase camera.
- City sidewalks are rebuilt: a granite curb with a chamfered edge, a band of dark granite setts, then concrete pavers in running bond with sunken joints, bevelled edges (normal map), gum spots and water stains.
- Lit office windows at night have mullions, floor slabs, ceiling glow and blinds in some rooms, instead of plain glowing squares.

**Quicker steering, sculpted supercars**
- Steering answers far faster: the wheel winds on about two and a half times quicker from the keys and buttons, swipe steering follows your finger twice as fast, the front wheels turn in almost three times quicker, there is a little more lock at speed, and the chase camera follows the car's heading more tightly.
- Tail lamps follow the body round the tail and wrap a set distance round the corner, so they no longer stick out of the sides or past the back of the car (most visible on the showroom turntable).
- Supercars are no longer flat slabs: a scoop carved into each flank leading back to the intake, wide hips that flare out over the rear wheels, tall wing ridges with a valley between them over the bonnet, sides that curve in toward the top and bottom, and rounder tails that taper in plan. The mid-engine cars, the GT3 racer, the V12 GT, the wedge, the rotary coupe and the four-door coupe all get their own version.
- Fixed the door panels, dashboard and wheel-well liners poking through the bodywork where a car's sides tuck in.

**Car rebuild**
- New body shells built the way cars are drawn. In side view the nose and tail are rounded: the bumper's leading edge sits low, the face rakes back into the bonnet and tucks under to the chin. In plan the ends taper and the wings swell over each wheel, with the doors pulled in between. In section the sides curve, widest just above the wheels and tucking in to the shoulder and under to the sill. The shoulder is a soft radius, and the bonnet and boot lid are domed.
- Low cars get wings that rise above the bonnet over each wheel, so the bonnet runs down into a valley between them.
- Each style has its own sculpting: round, low noses on the supercars; square, upright fronts on the muscle cars, pickups and 80s classics; boxy vans; high, short tails on the hatches. Mid-engined cars get air intakes carved into their flanks.
- Rounded, padded seats and headrests behind the glass.

**Car and world redesign**
- Car bodies re-sculpted: real wheel gaps, swollen fenders with the doors tucked in, a sharp shoulder crease, a scooped door section and rocker, a raked nose.
- Every car has its own face: lamp shape and size, projector lenses, LED running-light signatures (L, J, bar, ring), grille type and slats, intakes, bumpers, splitters, and its own tail lamps (wrap-round, full-width bar, round, vertical, ribbed), with glowing light guides.
- Taller modern headlamp units, round and sealed-beam lamps on the classics, pop-up lamp shut lines on the wedge.
- New wheels: Y-spoke, six-spoke, twin-spoke and turbine designs, each car with its own stock wheel.
- Tree species instead of one repeated tree: two kinds of fir, Scots pine with a bare kinked trunk, lobed oaks with real limbs, limes, slim poplars and white-barked birches.
- Woods and copses stand far back across the fields, so the land never looks empty.
- Mountain-pass cliffs rebuilt again: buttresses and hollows in the rock face, broken rock blocks with fractures and bedding lines, rain streaks.
- Volumetric clouds: real cumulus with flat grey bases, sunlit tops and silver edges toward the sun (flat clouds on Low).
- Grass clumps lit like the ground they grow from; snow on far trees sits on the boughs.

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

| Action | Keys | Touch | Gamepad |
|---|---|---|---|
| Gas / brake | ↑ / ↓ | Gas / Brake buttons | Right / left trigger |
| Steer | ← → or A D | Drag left or right anywhere on the road | Left stick |
| Quick lane change | | | D-pad left / right |
| Shift | E / Q | ▲ / ▼ | Right / left bumper |
| Clutch (manual) | Space | Clutch button | X |
| Nitrous | X | NOS button | A |
| Camera | V (chase, far, cockpit) | View button | Y |
| FPS counter | F | Settings > FPS counter | |
| Photo mode | P | Menu > Photo mode | |
| Menu | Esc | ☰ | Start |

## Sound credits

The engine, motorcycle and tire-skid sounds are built from recordings in Kenney's
[Starter Kit Racing](https://github.com/KenneyNL/Starter-Kit-Racing), used under the MIT License:

> MIT License — Copyright (c) 2023 Kenney. Permission is hereby granted, free of charge, to any person obtaining a copy
> of this software and associated documentation files (the "Software"), to deal in the Software without restriction,
> including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
> copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following
> conditions: The above copyright notice and this permission notice shall be included in all copies or substantial
> portions of the Software. THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED.
