# wisp — Creative Brief

## Concept
A living spring-mass network. Glowing nodes (wisps) drift through a dark forest, connected by elastic tethers. The system settles into organic equilibrium — like bioluminescent fungi networked underground. Tap anywhere to spawn a new cluster of nodes that joins the web.

## Data Source
- Primary: Open Trivia DB — `https://opentdb.com/api.php?amount=1&type=multiple`
- Response format: `{ results: [{ category, difficulty, question }] }`
- Mapping: category → hue of spawned nodes, difficulty (easy/medium/hard) → mass of spawned node
- Fallback: if API fails, spawn random nodes with default mass/hue

## Visual Style
- **Preset:** Dark — Midnight (forest bioluminescence)
- **Locked Palette (JS const):**
```js
const P = {
  bg: '#0d1117',        // near-black with green tint
  secondary: '#13201a', // deep forest for secondary areas
  accent1: '#4ade80',   // emerald — primary stroke
  accent2: '#06b6d4',   // teal — secondary glow
  glow: '#22c55e',      // green glow
  text: 'rgba(255,255,255,0.5)',
  trail: 'rgba(13,17,23,0.15)',
};
```

## Interaction
- Tap (or click) anywhere to spawn a cluster of 3-5 new nodes at that point
- New nodes attach to the nearest existing node with a spring
- The whole system is a force-directed spring-mass network: nodes have mass, springs have rest length and stiffness
- Gentle damping so the system eventually settles

## Canvas Code Requirements (MANDATORY)
1. **Single HTML file** — no external dependencies, no CDN, no p5.js, no build tools
2. **Config object** `C` or `CONFIG` at top with all tunable values (gravity, spring stiffness, damping, node count per cluster, etc.)
3. **DPR-aware canvas** — `const dpr = Math.min(window.devicePixelRatio || 1, 2); ctx.setTransform(dpr, 0, 0, dpr, 0, 0);`
4. **Canvas CSS** — `position:fixed; top:0; left:0; width:100%; height:100%; display:block;`
5. **Touch guard** — `let tapping = false;` pattern to prevent double-fire on mobile
6. **First frame never blank** — pre-spawn 8-12 initial nodes with random positions so the canvas is never empty
7. **Fallback data** — if Open Trivia API fails (network error, rate limit), use random category/difficulty defaults
8. **Description text** — a `#desc` div at bottom center, 1-2 sentences explaining the project. Example: "Tap to add wisps — each one brings a trivia question's weight and hue. The network finds its balance."
9. **Full viewport, mobile-responsive** — works on phone and desktop
10. **Works offline** after first load (no CDN deps)
11. `.nojekyll` file at project root

## Physics Model
- Each node: { x, y, vx, vy, mass }
- Each spring: { nodeA, nodeB, restLength, stiffness }
- Forces: spring force (Hooke's law F = -k * (dist - rest)), gravity (weak downward), damping (velocity * -dampingFactor)
- Verlet or Euler integration (Verlet preferred for stability)
- Max nodes: 200 (performance cap)
- Spring rendering: lines with width 1-2px, color = P.accent1 at low alpha

## File Structure (created by you, Cursor)
```
~/projects/wisp/
├── index.html    (complete working page)
└── .nojekyll     (empty file)
```

Build index.html and .nojekyll. Do NOT create package.json or any other files.
