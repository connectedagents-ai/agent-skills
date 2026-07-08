---
name: interactive-web-dataviz
description: >-
  Build standalone interactive web visualizations from any dataset. Generates
  self-contained HTML files with D3.js, responsive design, and dark-mode
  glassmorphism aesthetics. Supports timelines, Sankey diagrams, network graphs,
  maps, bar chart races, treemaps, sunbursts, and multi-panel dashboards.
  Triggers on: 'interactive chart', 'D3 chart', 'Sankey diagram',
  'network graph', 'interactive timeline', 'web visualization',
  'interactive dashboard', 'data visualization HTML'.
---

# Interactive Web Data Visualization Skill

## 1. Overview & Scope

Generate production-quality, self-contained interactive data visualizations as single `.html` files. Every output embeds its own data, styles, and D3.js logic — no server, no build step, open in any browser.

**Design language:** Dark-mode glassmorphism — frosted glass panels over deep navy, neon accent gradients, smooth micro-animations. Think Linear.app meets Bloomberg Terminal.

### In Scope
- Interactive timelines with zoom/pan and event cards
- Sankey / alluvial flow diagrams with animated links
- Force-directed network graphs with clustering and search
- Choropleth maps with TopoJSON and color scales
- Animated bar chart races with smooth rank interpolation
- Treemaps with drill-down and breadcrumb navigation
- Sunburst / partition charts with arc transitions
- Ridge plots and distribution visualizations
- Multi-panel dashboard layouts with linked interactions
- Responsive design down to 375px mobile viewports

### Out of Scope
- Litigation-specific courtroom exhibits → use `interactive-litigation-viz`
- Static print / publication charts → use `dataviz`
- Full-stack dashboard apps with databases or auth → use `building-data-apps`
- Server-side rendering or SSR frameworks

---

## 2. Design System

Every generated visualization MUST use this design system verbatim. Paste the full `<style>` block into every output file.

```css
/* ── Design System: Dark Glassmorphism ── */
@import url('https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&display=swap');

:root {
  /* Surface */
  --bg-primary:    #0A1628;
  --bg-secondary:  #111D35;
  --bg-elevated:   #162040;
  --glass-bg:      rgba(255, 255, 255, 0.05);
  --glass-border:  rgba(255, 255, 255, 0.08);
  --glass-blur:    20px;

  /* Accent palette */
  --cyan:    #00D4FF;
  --orange:  #FF6B35;
  --red:     #FF4757;
  --green:   #2ED573;
  --gold:    #FFD93D;
  --purple:  #A855F7;

  /* Text */
  --text-primary:   #E2E8F0;
  --text-secondary: #8892B0;
  --text-muted:     #5A6A8A;

  /* Typography */
  --font-sans: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
  --font-mono: 'JetBrains Mono', 'Fira Code', monospace;

  /* Spacing */
  --space-xs: 4px;  --space-sm: 8px;  --space-md: 16px;
  --space-lg: 24px; --space-xl: 32px; --space-2xl: 48px;

  /* Radii */
  --radius-sm: 8px; --radius-md: 12px; --radius-lg: 16px;

  /* Shadows */
  --shadow-glow: 0 0 20px rgba(0, 212, 255, 0.15);
  --shadow-card: 0 4px 24px rgba(0, 0, 0, 0.4);
}

*, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

body {
  font-family: var(--font-sans);
  background: var(--bg-primary);
  color: var(--text-primary);
  line-height: 1.6;
  min-height: 100vh;
  -webkit-font-smoothing: antialiased;
}

.glass-panel {
  background: var(--glass-bg);
  backdrop-filter: blur(var(--glass-blur));
  -webkit-backdrop-filter: blur(var(--glass-blur));
  border: 1px solid var(--glass-border);
  border-radius: var(--radius-lg);
  box-shadow: var(--shadow-card);
  padding: var(--space-lg);
}

.tooltip {
  position: fixed;
  pointer-events: none;
  background: rgba(17, 29, 53, 0.95);
  backdrop-filter: blur(12px);
  border: 1px solid var(--glass-border);
  border-radius: var(--radius-sm);
  padding: var(--space-sm) var(--space-md);
  font-size: 13px;
  color: var(--text-primary);
  box-shadow: var(--shadow-card);
  opacity: 0;
  transition: opacity 0.15s ease;
  z-index: 1000;
  max-width: 280px;
}
.tooltip.visible { opacity: 1; }
.tooltip .label { color: var(--text-secondary); font-size: 11px; text-transform: uppercase; letter-spacing: 0.5px; }
.tooltip .value { font-weight: 600; font-size: 15px; color: var(--cyan); }

/* Animation keyframes */
@keyframes fadeIn { from { opacity: 0; } to { opacity: 1; } }
@keyframes slideUp { from { opacity: 0; transform: translateY(12px); } to { opacity: 1; transform: translateY(0); } }
@keyframes pulseGlow { 0%, 100% { box-shadow: 0 0 8px rgba(0,212,255,0.2); } 50% { box-shadow: 0 0 20px rgba(0,212,255,0.5); } }

.animate-in { animation: fadeIn 0.4s ease-out forwards; }
.slide-up   { animation: slideUp 0.5s ease-out forwards; }

/* Responsive */
@media (max-width: 768px) {
  .glass-panel { padding: var(--space-md); }
  h1 { font-size: 1.4rem; }
}
@media (max-width: 480px) {
  body { font-size: 14px; }
}
```

---

## 3. HTML Boilerplate Template

Start every generated visualization from this template. Replace placeholders in `« »`.

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>«Chart Title» — Interactive Visualization</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&display=swap" rel="stylesheet">
  <script src="https://d3js.org/d3.v7.min.js"></script>
  <!-- Add plugin CDNs as needed: d3-sankey, topojson, etc. -->
  <style>
    /* ── PASTE FULL DESIGN SYSTEM HERE ── */
    #app { max-width: 1200px; margin: 0 auto; padding: var(--space-xl); }
    header { margin-bottom: var(--space-xl); }
    header h1 { font-size: 1.8rem; font-weight: 700; background: linear-gradient(135deg, var(--cyan), var(--purple)); -webkit-background-clip: text; -webkit-text-fill-color: transparent; }
    header p { color: var(--text-secondary); margin-top: var(--space-xs); }
    #chart-container { width: 100%; min-height: 500px; }
    svg { width: 100%; height: auto; }
    svg text { fill: var(--text-secondary); font-family: var(--font-sans); font-size: 12px; }
  </style>
</head>
<body>
  <div id="app">
    <header class="slide-up">
      <h1>«Chart Title»</h1>
      <p>«Subtitle or description»</p>
    </header>
    <div id="chart-container" class="glass-panel animate-in" role="img" aria-label="«Accessible chart description»">
    </div>
  </div>
  <div class="tooltip" id="tooltip"></div>
  <script>
    // ── Data ──
    const data = «JSON_DATA»;

    // ── Dimensions ──
    const container = document.getElementById('chart-container');
    const margin = { top: 40, right: 30, bottom: 50, left: 60 };
    const width = container.clientWidth - margin.left - margin.right;
    const height = 500 - margin.top - margin.bottom;

    // ── SVG ──
    const svg = d3.select('#chart-container')
      .append('svg')
      .attr('viewBox', `0 0 ${width + margin.left + margin.right} ${height + margin.top + margin.bottom}`)
      .append('g')
      .attr('transform', `translate(${margin.left},${margin.top})`);

    // ── Tooltip helper ──
    const tooltip = d3.select('#tooltip');
    function showTooltip(event, html) {
      tooltip.html(html).classed('visible', true)
        .style('left', (event.clientX + 12) + 'px')
        .style('top', (event.clientY - 10) + 'px');
    }
    function hideTooltip() { tooltip.classed('visible', false); }

    // ── Responsive resize ──
    let resizeTimer;
    window.addEventListener('resize', () => {
      clearTimeout(resizeTimer);
      resizeTimer = setTimeout(() => { /* rebuild chart */ }, 200);
    });

    // ── Build chart here ──
  </script>
</body>
</html>
```

---

## 4. Chart Type Decision Tree

| Relationship | Chart Type | D3 Module | Plugin CDN |
|---|---|---|---|
| Trend over time | Interactive Timeline | `d3.scaleTime`, `d3.axisBottom`, `d3.zoom` | — |
| Flow between categories | Sankey Diagram | — | `d3-sankey@0.12` |
| Connections / relationships | Force-Directed Network | `d3.forceSimulation` | — |
| Geography | Choropleth Map | `d3.geoMercator` | `topojson@3` |
| Ranking over time | Bar Chart Race | `d3.scaleBand`, `d3.transition` | — |
| Part-to-whole (hierarchical) | Treemap | `d3.treemap`, `d3.hierarchy` | — |
| Part-to-whole (radial) | Sunburst | `d3.partition`, `d3.arc` | — |
| Distribution | Ridge Plot | `d3.curveBasis`, `d3.area` | — |
| Multi-metric overview | Dashboard Layout | CSS Grid + multiple charts | — |

---

## 5. D3.js Implementation Patterns

### 5.1 Interactive Timeline
- **Scales:** `d3.scaleTime` (x), `d3.scaleLinear` or `d3.scaleBand` (y). Parse dates with `d3.timeParse("%Y-%m-%d")`.
- **Axes:** `d3.axisBottom(x).ticks(d3.timeMonth.every(3))` with gridlines via `.tickSize(-height)`.
- **Zoom:** Apply `d3.zoom().scaleExtent([1, 20]).on("zoom", zoomed)` to the SVG. In `zoomed(event)`, rescale x: `const newX = event.transform.rescaleX(x)`, then update axis and reposition elements.
- **Event cards:** On circle click, append a `foreignObject` with an HTML `div.glass-panel` containing the event detail. Dismiss on outside click.
- **Data schema:** `[{ date: "2024-01-15", label: "Event", value: 42, category: "A" }]`

### 5.2 Sankey Diagram
- **CDN:** `<script src="https://cdn.jsdelivr.net/npm/d3-sankey@0.12/dist/d3-sankey.min.js"></script>`
- **Layout:** `d3.sankey().nodeWidth(20).nodePadding(12).size([width, height])` applied to `{ nodes: [...], links: [...] }`.
- **Rendering:** Links via `d3.sankeyLinkHorizontal()` as `<path>` with `stroke-opacity: 0.4`. Nodes as `<rect>` with labels.
- **Interactivity:** On link hover, raise opacity to `0.8` and dim non-connected links. Enable node dragging with `d3.drag()` and call `sankey.update(graph)`.
- **Data schema:** `{ nodes: [{ name: "Source A" }], links: [{ source: 0, target: 1, value: 100 }] }`

### 5.3 Force-Directed Network
- **Simulation:** `d3.forceSimulation(nodes).force("link", d3.forceLink(links).id(d => d.id).distance(80)).force("charge", d3.forceManyBody().strength(-200)).force("center", d3.forceCenter(width/2, height/2)).force("collide", d3.forceCollide(20))`.
- **Rendering:** Links as `<line>`, nodes as `<circle>` with radius mapped to degree. Use `d3.drag()` for node repositioning.
- **Clustering:** Color nodes by `d.group` using `d3.scaleOrdinal(d3.schemeTableau10)`. Add convex hulls via `d3.polygonHull`.
- **Search:** Bind an `<input>` to filter — on keystroke, reduce opacity of non-matching nodes to `0.1` and highlight matches with `var(--cyan)` stroke.
- **Data schema:** `{ nodes: [{ id: "A", group: 1 }], links: [{ source: "A", target: "B", weight: 5 }] }`

### 5.4 Choropleth Map
- **CDN:** `<script src="https://cdn.jsdelivr.net/npm/topojson-client@3"></script>`
- **Projection:** `d3.geoAlbersUsa()` (US) or `d3.geoMercator().fitSize([width, height], geojson)` (world).
- **Drawing:** `topojson.feature(us, us.objects.states)` → `svg.selectAll("path").data(features).join("path").attr("d", d3.geoPath(projection))`.
- **Color scale:** `d3.scaleSequential(d3.interpolateViridis).domain([min, max])`. Apply fill from data lookup map.
- **Interactivity:** Hover → tooltip with region name and value. Click → zoom to feature with `d3.transition().duration(750)`.
- **Data schema:** Separate GeoJSON/TopoJSON + values object `{ "CA": 1234, "TX": 5678 }`.

### 5.5 Bar Chart Race
- **Approach:** Precompute frames — each frame is a sorted array of `{ name, value }` for a given time step. Use `d3.scaleBand` for y and `d3.scaleLinear` for x.
- **Animation loop:** `d3.interval(async () => { ... }, 300)`. For each frame, rebind data with a key function, use `.transition().duration(250).ease(d3.easeLinear)` for smooth bar movement and width interpolation.
- **Labels:** Bars carry `<text>` labels showing name and value. Counter/date display in top-right updates each frame.
- **Controls:** Play/pause button, speed slider, restart button below the chart.
- **Data schema:** `[{ name: "Item", value: 100, date: "2020" }]` — agent must pivot to per-frame arrays.

### 5.6 Treemap
- **Hierarchy:** `d3.hierarchy(root).sum(d => d.value).sort((a, b) => b.value - a.value)`. Apply `d3.treemap().size([width, height]).padding(2)`.
- **Rendering:** `<rect>` fills with color mapped to depth or category. `<text>` labels clipped to cell bounds.
- **Drill-down:** On click, transition the treemap to show children of clicked node. Maintain a breadcrumb trail as clickable `<span>` elements above the chart. Click breadcrumb to zoom back up.
- **Data schema:** `{ name: "root", children: [{ name: "A", value: 10 }, { name: "B", children: [...] }] }`

### 5.7 Sunburst
- **Layout:** `d3.partition().size([2 * Math.PI, radius])` on `d3.hierarchy(root).sum(d => d.value)`.
- **Arcs:** `d3.arc().startAngle(d => d.x0).endAngle(d => d.x1).innerRadius(d => d.y0).outerRadius(d => d.y1)`.
- **Transitions:** On click, interpolate arcs to zoom into subtree. Use `d3.interpolate(currentView, targetView)` and `attrTween("d", arcTween)`.
- **Center label:** Update a centered `<text>` element with the selected node name and aggregated value.

### 5.8 Multi-Panel Dashboard
- **Layout:** Use CSS Grid `grid-template-columns: repeat(auto-fit, minmax(400px, 1fr))` with each chart inside its own `.glass-panel`.
- **Linked state:** Maintain a shared `state = { selectedCategory: null, dateRange: [start, end] }`. Each chart reads from and writes to this state. On state change, call each chart's `update()` function.
- **Header metrics:** Top row of KPI cards showing headline numbers with sparklines (tiny inline SVG).
- **Filters:** Dropdown and date-range inputs styled with the design system, positioned in a toolbar above the grid.

---

## 6. Interactivity Standards

All generated visualizations MUST implement at minimum: tooltip, hover highlight, and responsive resize. Add the following based on chart type:

- **Tooltips:** Use the HTML `#tooltip` div pattern from the boilerplate. Position with `event.clientX/clientY`. Include a `.label` line (dimension name) and `.value` line (formatted number). Use `d3.format(",.0f")` for integers, `d3.format("$,.2f")` for currency.
- **Cross-chart filtering:** Dispatch `CustomEvent("filter", { detail: { key, value } })` on the `document`. Sibling charts listen and apply `.classed("dimmed", true)` to non-matching elements.
- **Zoom/Pan:** `d3.zoom().scaleExtent([0.5, 10]).on("zoom", e => g.attr("transform", e.transform))`. Add reset button.
- **Brush selection:** `d3.brushX().extent([[0,0],[width,height]]).on("end", brushed)` for time range selection. Display selected range in a label.
- **Search highlight:** `<input type="search">` with cyan focus ring. On input, match against `d.name` or `d.label`, set non-matches to `opacity: 0.12`.
- **Keyboard navigation:** `tabindex="0"` on chart container. Arrow keys cycle focus ring through data points. Enter triggers the click handler. Escape resets selection.
- **ARIA:** `role="img"` on chart container with `aria-label`. `role="listitem"` on individual data marks where appropriate. Announce tooltip content with `aria-live="polite"` region.

---

## 7. Data Input Formats

### Inline JSON (preferred for small datasets)
```js
const data = [
  { date: "2024-01-15", category: "Sales", value: 1200 },
  { date: "2024-02-10", category: "Marketing", value: 850 }
];
```

### Inline CSV (use `d3.csvParse`)
```js
const raw = `date,category,value
2024-01-15,Sales,1200
2024-02-10,Marketing,850`;
const data = d3.csvParse(raw, d => ({ ...d, value: +d.value }));
```

### Fetch from URL
```js
const data = await d3.json("https://api.example.com/data.json");
// or: const data = await d3.csv("data.csv", d => ({ ...d, value: +d.value }));
```

### Schema Validation Pattern
```js
function validate(data, requiredFields) {
  const missing = requiredFields.filter(f => !(f in data[0]));
  if (missing.length) throw new Error(`Missing fields: ${missing.join(", ")}`);
  console.log(`✓ ${data.length} rows validated`);
  return data;
}
```

---

## 8. Export Options

Embed these helpers in any chart that needs download capabilities.

```js
// SVG Download
function downloadSVG(svgEl, filename = 'chart.svg') {
  const serializer = new XMLSerializer();
  const source = serializer.serializeToString(svgEl);
  const blob = new Blob([source], { type: 'image/svg+xml;charset=utf-8' });
  const url = URL.createObjectURL(blob);
  const a = Object.assign(document.createElement('a'), { href: url, download: filename });
  a.click();
  URL.revokeObjectURL(url);
}

// PNG Download (requires SVG-to-canvas)
function downloadPNG(svgEl, filename = 'chart.png', scale = 2) {
  const svgData = new XMLSerializer().serializeToString(svgEl);
  const canvas = document.createElement('canvas');
  const ctx = canvas.getContext('2d');
  const img = new Image();
  img.onload = () => {
    canvas.width = img.width * scale;
    canvas.height = img.height * scale;
    ctx.scale(scale, scale);
    ctx.drawImage(img, 0, 0);
    canvas.toBlob(blob => {
      const a = Object.assign(document.createElement('a'), { href: URL.createObjectURL(blob), download: filename });
      a.click();
    });
  };
  img.src = 'data:image/svg+xml;base64,' + btoa(unescape(encodeURIComponent(svgData)));
}

// CSV Export from current data
function downloadCSV(data, filename = 'data.csv') {
  const cols = Object.keys(data[0]);
  const rows = [cols.join(','), ...data.map(d => cols.map(c => JSON.stringify(d[c] ?? '')).join(','))];
  const blob = new Blob([rows.join('\n')], { type: 'text/csv' });
  const a = Object.assign(document.createElement('a'), { href: URL.createObjectURL(blob), download: filename });
  a.click();
}
```

---

## 9. Performance Guidelines

| Data Size | Strategy |
|---|---|
| < 5K points | Standard SVG rendering — no optimization needed |
| 5K–50K points | Use `<canvas>` for marks; keep axes/labels in SVG. Use `d3.quadtree` for hit detection on hover |
| 50K+ points | Canvas-only rendering. Offload data processing to a Web Worker via `new Worker(URL.createObjectURL(...))` |
| Any size | Debounce `resize` to 200ms. Use `requestAnimationFrame` for animation loops. Avoid `.selectAll().data().join()` inside tight loops — batch DOM updates |

For virtual scrolling (long tables or lists beside charts):
```js
function virtualScroll(container, items, rowHeight, renderRow) {
  const totalHeight = items.length * rowHeight;
  const viewport = container.clientHeight;
  container.style.overflowY = 'auto';
  const spacer = document.createElement('div');
  spacer.style.height = totalHeight + 'px';
  container.appendChild(spacer);
  container.addEventListener('scroll', () => {
    const start = Math.floor(container.scrollTop / rowHeight);
    const end = Math.min(start + Math.ceil(viewport / rowHeight) + 1, items.length);
    // Clear and render only visible rows at correct offset
    renderRow(items.slice(start, end), start * rowHeight);
  });
}
```

---

## 10. Alternative Stack Guidance

| Criterion | Use D3.js (default) | Use React + Vite | Use Observable Plot | Use Svelte |
|---|---|---|---|---|
| Single self-contained file | ✅ Primary | ❌ Needs build | ❌ Needs runtime | ❌ Needs build |
| Multi-page dashboard with routing | Possible but manual | ✅ Best choice | ❌ | ✅ |
| Rapid exploratory analysis | Verbose | Verbose | ✅ Best choice | Moderate |
| Smallest bundle size | Medium (~90KB) | Large (~150KB+) | Small (~50KB) | ✅ Smallest |
| Complex state management | Manual | ✅ React context/Zustand | ❌ | ✅ Stores |
| Custom animations | ✅ Full control | Limited | ❌ | Good |

**Decision rule:** Default to D3.js single-file unless the user explicitly requests a framework or describes a multi-route application.

---

## 11. Common Mistakes

1. **Forgetting `+` coercion on CSV values.** `d3.csv` parses everything as strings. Always coerce: `d => ({ ...d, value: +d.value })`. Without this, scales produce NaN domains.
2. **Using `attr("width", ...)` instead of `viewBox`.** Fixed pixel widths break responsive design. Always use `viewBox` and let CSS control the SVG's rendered size.
3. **Appending to `svg` instead of inner `g`.** If you skip the margin-translated `<g>` group, axes render outside the visible area or clip your data marks.
4. **Not keying `.data()` joins.** Without a key function (`.data(data, d => d.id)`), enter/update/exit behaves unpredictably during transitions. Always provide a unique key.
5. **Tooltip positioned with `pageX/pageY` in scrolled layouts.** Use `event.clientX/clientY` with `position: fixed` on the tooltip div, not `position: absolute` with page coordinates, to avoid offset drift.
6. **Loading D3 plugins before core.** Ensure the main `d3.v7.min.js` script tag appears before any plugin scripts (`d3-sankey`, `topojson-client`), or they fail silently.
7. **Blocking the main thread with large datasets.** For datasets over 50K rows, parse and transform in a Web Worker, then post the processed result back to the main thread for rendering.
