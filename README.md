# RallyForge · Sahyadri R2

An interactive rally car engineering project. Build an original Rally2-inspired car stage by stage, swap parts in a Garage, tune it on four surfaces, drive a stage, and explore the electronics that make a modern rally car measurable. The Electronics Lab (sensor bench, CAN bus, PID control, power budget, fault finding) is the centrepiece, built as an ECE student's motorsport portfolio.

Plain HTML, CSS and JavaScript. No build step needed to run, no dependencies, no framework.

## Quick start

```bash
cd rallyforge
python3 -m http.server 8080      # or: npm start
# open http://localhost:8080
```

Any static server works. The page loads **three.js r128** from cdnjs and fonts from Google Fonts, so the first load needs internet. If three.js cannot load, every page except the 3D viewport still works. Add `?noboot` to the URL to skip the intro.

```bash
npm test          # physics, hull loft and garage checks (node, no dependencies)
node build.js     # writes dist/rallyforge.html, one file with everything inlined
```

## Features

| Page | What it does |
|---|---|
| Home | Concept sheet, live 3D car, clickable hotspots (drivetrain, suspension, ECU, wheel-speed sensors) |
| Assembly | 14 build stages with theory, trade-offs, failure modes, equations, a quiz, running mass and CG |
| Garage and 3D | Swap wheels, sizes, tyres, brakes, calipers, dampers, engine tune, gearing, diffs, aero, lamps and weight. The 3D car and lap-time table update. Also: camera views (front, side, rear, top, cockpit, chassis, underbody, engine bay), exploded view, cross-section, isolate part, fullscreen, part inspector, paint studio |
| Mechanical | Interactive plots: load transfer, engine, gearing, suspension, brakes, tyres, aero, surfaces |
| Electronics | Block diagram with live data flow, sensor bench with oscilloscope, CAN bus, PID boost loop, power budget, 6 fault scenarios |
| Telemetry | Simulated 10 Hz run: gauges, synchronised charts, stage map, G-G diagram, fault injection |
| Simulator | Drive a 5.3 km stage with throttle and brake against co-driver notes |
| Setup | 25 parameters, presets, save and compare, JSON import and export, design challenges |
| Calcs | 12 editable calculators with formulas, units and worked examples |
| Library | Searchable parts list, glossary, architecture diagram, references |
| Report | Summary of your build and setup, copied as Markdown |

**Command palette:** press `Ctrl/Cmd+K` (or `/`) to search pages, components, sensors, calculations, saved setups and camera views. Arrow keys, Enter and Esc work.

## Deploy

Any static host serves the folder as is: GitHub Pages (branch, root), Netlify, Cloudflare Pages or Vercel (no build command, publish directory `.`). Or upload the single file from `node build.js`.

## Project layout

```
index.html              loads the scripts below in order
index.template.html     source for dist/rallyforge.html
build.js                bundles src/ into one file
src/
  01_style.css, 02_fx.css   design tokens, layout, effects, palette, garage styles
  10_physics.js             vehicle model (pure functions, SI units)
  11_calcs.js               calculator definitions
  12_data_stages.js         concept and 14 stages with quizzes
  13_data_comps.js          components, glossary, references
  14_data_elec.js           sensors, CAN messages, loads, faults, challenges
  15_data_garage.js         Garage catalogue, fitment rules, cost and performance
  19_loft.js                car body hull from smooth cross-sections
  20_car3d.js               procedural Three.js car, camera rig, picking
  30_ui.js                  DOM helpers, state, charts, gauges, router, nav
  31_fx.js                  page transitions and intro
  32_cmdk.js                command palette, breadcrumbs, page titles
  40_pages_a.js             Home, inspection tools, Assembly, Mechanical
  41_electronics.js         Electronics lab
  42_telemetry.js           Telemetry
  43_pages_c.js             Setup, Simulator, Calcs, Library, Report
  44_garage.js              Garage page
  50_main.js                boot
tests/                      physics, loft and garage tests
```

Design choices:

- One global namespace, `window.RF`, with files loaded in order. Data and physics files touch no DOM, so the node tests load them directly.
- Physics is separate from the UI. Setup, Simulator, Telemetry, Garage and Report all call `RF.metrics()`, so they agree.
- State lives in `RF.S`, saved to `localStorage`.
- Charts and gauges are hand-written canvas code. No charting library.

## The vehicle model

Quasi-steady point mass along the stage: engine torque curve with turbo spool, best-gear traction limited by tyre grip and load transfer, per-corner lateral limits with a friction circle, braking limited by the first axle to lock, setup quality scaling grip per surface, and a forward/backward speed-profile pass for stage time.

## Limitations

- No transient dynamics (yaw, roll, tyre relaxation), tyre temperature or wear, bumps or jumps.
- Surface grip, engine curve, component masses and costs are illustrative teaching values, not measurements. Trust direction and relative size of changes over absolute times.
- Class figures (32 mm restrictor, 1,230 kg minimum) follow the Rally2 concept as commonly published. Check current FIA regulations before relying on them.
- All telemetry, scope traces and CAN frames are simulated.
- The 3D car is procedural geometry. It conveys layout and motion, not exact shapes, and is not a CAD model.
- Brand names appear only as examples of who makes each kind of part.
- Not done: library sort and grid/list view, a viewer for browsers without WebGL, shader backgrounds.

## Credits

No third-party 3D assets, images or data. three.js (MIT) is loaded from cdnjs. See the Library page's References tab for textbooks and standards.

## License

MIT
