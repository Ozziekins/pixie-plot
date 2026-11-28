# Pixie Plot

A small 3D world for showing math on a wall. Drag fairies, mushrooms, Möbius strips and other charms into a coordinate system, and watch their coordinates, distances and orbits drawn out as you move them. It's built to look good through a projector: a black background, soft earthy colors and a gentle glow.

**Live:** [ozziekins.github.io/pixie-plot](https://ozziekins.github.io/pixie-plot/)

## What you can do

**Place things in space.** Drag a charm from the left-hand shelf into the scene, or click it to drop it near the origin. There are 28 built-in 3D charms (fairy, butterfly, heart, bow, crystal, gem, moon, planet, mushroom, seashell, strawberry, acorn, ladybug, cloud, an hourglass that really runs, the Utah teapot, a string-art hyperboloid, a cube, a tetrahedron, a torus knot, a Möbius strip, an icosahedron, and more) and 68 emoji stickers (critters, garden, treats, a little lab bench, sky and magic). You can also drop your own PNG or JPG straight onto the stage.

**Combine charms.** Drag one charm onto another and they swirl together into something new. Two Möbius strips make a Klein bottle, a star and a planet make a galaxy, a mushroom by moonlight summons a fairy. Some creations combine again: a Klein bottle and a dodecahedron fold into a spinning 4D tesseract, and a galaxy swallowed by a comet becomes a black hole. There are 40 hidden creations to find, including a pocket watch that keeps real time, a buckyball, a Menger sponge, a Hopf fibration, a star tetrahedron, a catenoid wormhole, a storm cloud, a Sierpiński pyramid, a Kepler-paced solar system, a golden-angle sunflower and a double helix. Found ones join the Discoveries shelf, and clicking an undiscovered slot gives you a hint.

**See where everything lives.** Click a charm and its position is shown in Cartesian (x, y, z), cylindrical (r, θ, z) and spherical (ρ, θ, φ) coordinates together. Dashed drop lines, a radius and θ/φ arcs are drawn in the scene for whichever system is active.

**Switch the space.** Pick Cartesian axes, cylindrical rings with π-labelled spokes, nested spherical shells, a 3D plot box, or nothing at all.

**Set things moving.** Each charm can float, orbit the z-axis, climb a helix, ride a great circle around a sphere, trace a rose curve or dance a Lissajous figure. Its path is drawn as it goes.

**Measure.** Turn on Measure, click two charms, and a live distance line stays between them.

**Plot.** Surfaces, some of them animated (ripple, saddle, egg crate, Gaussian hill, sombrero, monkey saddle, two-source interference, a vibrating drumhead, MATLAB's peaks, paraboloid) and self-drawing curves (butterfly curve, heart curve, rose, Lorenz and Rössler attractors, Viviani's curve, helix, trefoil knot, spirograph, Lissajous knot, seashell spiral, loxodrome). You can also type your own `z = f(x, y, t)`.

**Compare sizes in the Scale Lab.** Put two real things side by side at true relative scale, each drawn as a line-art specimen plate, then zoom down until the small one fills the screen. Try a hydrogen atom vs an elephant, a blue whale vs a manicured nail, a hair bow vs a strand of spaghetti, or a tardigrade vs a blue whale. The Size Ladder lays 43 objects, from a proton to the Milky Way, on a log scale where each step is ten times bigger. You can add your own objects too.

**Spotlight.** Press `S` and everything except the selected charm fades, with a soft beam of light on the one you're talking about. Click another charm to move the light.

**Save scenes.** Save the whole arrangement (charms, motions, space, sky, palette, plot, camera angle, spotlight) and load it later. Four starter scenes are included.

**Hear it.** Soft chimes, all synthesized in the browser with no audio files. Each charm has its own note when it appears, and new discoveries get a little fanfare. Combining makes a whoosh, a pair that won't mix gives a bonk, and the Scale Lab ticks once for every power of ten as you zoom. Every note comes from one pentatonic scale, so sounds never clash. There's music too, made up as it plays from a few simple rules, so it never loops exactly: **Music box** (little arpeggios), **Drift** (slow pads), **Synthwave** (bass, arpeggio and a soft kick), **Starlight** (sparse bells over a drone) and **Lullaby** (a small waltz). Pick one from the **Music** menu, or leave it on **Match the sky**. Press `M` or use the **Sound** switch to mute. The sound starts after your first click, because browsers block audio until then.

**Change the mood.** Thirteen skies (void, stardust, nebula, constellations, synthwave floor, glitter snowfall, bubbles, aurora, fireflies, the Milky Way, a celestial sphere with right ascension, declination and the ecliptic, falling equations, and drifting petals) and ten palettes (Clay, Moss, Dune, Petal, Tide, Ember, Dusk, Orchard, Moonstone, and Chalk, a brighter pastel set for washed-out projectors).

## Controls

| Action | How |
| --- | --- |
| Orbit the camera | Drag empty space |
| Zoom | Scroll or pinch |
| Move a charm across the floor | Drag it |
| Raise or lower a charm | Hold `Shift` while dragging, or turn on **Lift** |
| Snap to half-units | Turn on **Snap** |
| Combine two charms | Drag one onto the other and let go when the ring lights up |
| Turn a knob | Drag up or down (hold `Shift` for fine control), scroll, or use the arrow keys; double-click to reset |
| Remove the selected charm | `Delete` |
| Deselect | `Esc` or click empty space |
| Spotlight | `S` |
| Slow automatic orbit | `Space` |
| Switch coordinate system | `1` to `5` |
| Hide all controls | `H` |
| Fullscreen | `F` |
| Mute or unmute sound | `M` |

## Projector tips

- Press `F` for fullscreen, then `H` to hide the controls. A faint button in the bottom-right corner brings them back.
- Rear projection or a mirror setup? **Mirror** flips the whole picture, and dragging still works.
- Washed out, or too much glow? Adjust the **Glow** slider.
- **Dreamy orbit** slowly turns the camera, so the screen stays alive while you talk.
- The page asks the screen to stay awake while it's open, where the browser allows it.

## Running it yourself

It's a single HTML file with no build step. Clone the repo and open `index.html` in a modern browser. It loads [Three.js](https://threejs.org/) 0.160 and its add-ons from jsDelivr, so it needs an internet connection. To host your own copy, any static host works, including GitHub Pages pointed at the repo root.

## Where your data goes

Nowhere. Your current scene, saved scenes, discoveries and any objects you add to the Scale Lab are kept in your browser's local storage. Nothing is sent to a server, and clearing your browser data removes them. Images you drop in stay on your machine; very large ones aren't saved between visits.

## How it's built

- [Three.js](https://threejs.org/) for rendering, with `UnrealBloomPass` for the glow and `CSS2DRenderer` for crisp labels
- Charms are built from code (extruded shapes, lathes and parametric surfaces), so there are no model files
- Stars, glitter, bubbles and sparkle trails come from one small point-sprite shader
- The nebula is fractal noise; the synthwave floor is a shader grid

Size figures in the Scale Lab are typical values (a blue whale is about 25 m long, a hydrogen atom about 0.1 nm across, and Betelgeuse changes size as it pulses). They're meant for building a feel for scale, not as reference data.

## License

[MIT](LICENSE). Use it, remix it, project it anywhere.
