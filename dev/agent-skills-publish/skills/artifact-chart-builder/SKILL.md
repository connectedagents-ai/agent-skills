---
name: artifact-chart-builder
description: >-
  Produce beautiful charts, graphs, and KPI cards as lightweight HTML/SVG
  artifacts directly in conversation. Supports bar, line, area, scatter, donut,
  sparkline, small multiples, and KPI dashboard cards. Dark-mode glassmorphism
  aesthetic. No server required. Triggers on: 'quick chart', 'make a chart',
  'bar chart', 'line chart', 'KPI card', 'sparkline', 'inline chart',
  'visualize this data', 'chart this'.
---

# Artifact Chart Builder

## 1. Overview & Scope

This skill generates **single-file HTML charts** or **inline SVG snippets** that render beautifully as conversation artifacts. Every output is self-contained — no CDN links, no D3 dependency, no build step. Pure HTML + CSS + vanilla JS with SVG graphics.

### In Scope
- Bar charts (horizontal/vertical), line charts, area charts, scatter plots
- Pie / donut charts (≤ 5 slices — enforce this; decline or group beyond 5)
- Sparklines (tiny inline SVG for embedding in tables or text)
- Small multiples (grid of mini line charts sharing a y-axis)
- KPI cards with trend indicator, sparkline, and period comparison
- Comparison tables with conditional color formatting
- Single-file `.html` artifacts **or** raw `<svg>` blocks for markdown embedding

### Out of Scope — Upgrade Path
| Need | Redirect To |
|------|-------------|
| Interactive filtering, zoom, drill-down, brushing | `interactive-web-dataviz` |
| Multi-chart editorial narrative / story arc | `dataviz` |
| 1 000+ data points, virtual scrolling | `interactive-web-dataviz` |
| Network graphs, Sankey, choropleth maps | `interactive-web-dataviz` |

### Co-Activates With
- `dataviz` — for editorial framing conventions and title rules
- `data-exploration` — for upstream profiling before charting

---

## 2. Design System (Compact)

Every chart artifact MUST embed the following compact design tokens. Copy this `<style>` block verbatim into every generated HTML file and adapt only the data-driven parts.

```css
@import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700&display=swap');
:root {
  --bg-deep:    #0A1628;
  --bg-card:    rgba(255,255,255,0.04);
  --border:     rgba(255,255,255,0.08);
  --text-primary: #E2E8F0;
  --text-muted:   #64748B;
  --accent-cyan:  #00D4FF;
  --accent-orange:#FF6B35;
  --accent-green: #00E676;
  --accent-gold:  #FFD600;
  --accent-rose:  #FF4081;
  --font: 'Inter', system-ui, sans-serif;
  --radius: 16px;
  --glass-blur: 12px;
}
*, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
body { background: var(--bg-deep); color: var(--text-primary); font-family: var(--font); display: flex; justify-content: center; align-items: center; min-height: 100vh; padding: 24px; }
.chart-card {
  background: var(--bg-card);
  border: 1px solid var(--border);
  border-radius: var(--radius);
  backdrop-filter: blur(var(--glass-blur));
  -webkit-backdrop-filter: blur(var(--glass-blur));
  padding: 28px 32px;
  max-width: 640px;
  width: 100%;
  animation: fadeUp 0.5s ease-out;
}
@keyframes fadeUp { from { opacity: 0; transform: translateY(12px); } to { opacity: 1; transform: translateY(0); } }
.chart-title { font-size: 1.05rem; font-weight: 700; margin-bottom: 4px; }
.chart-source { font-size: 0.7rem; color: var(--text-muted); margin-top: 16px; }
.tooltip { position: absolute; background: rgba(10,22,40,0.92); border: 1px solid var(--border); border-radius: 8px; padding: 6px 12px; font-size: 0.75rem; color: var(--text-primary); pointer-events: none; opacity: 0; transition: opacity 0.15s; white-space: nowrap; }
```

---

## 3. Chart Templates

### 3a. Horizontal Bar Chart

```html
<!DOCTYPE html><html lang="en"><head><meta charset="UTF-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<title>Bar Chart</title>
<!-- PASTE design-system <style> block from §2 above, then add: -->
<style>
/* §2 design tokens omitted for brevity — always include them */
@import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700&display=swap');
:root{--bg-deep:#0A1628;--bg-card:rgba(255,255,255,0.04);--border:rgba(255,255,255,0.08);--text-primary:#E2E8F0;--text-muted:#64748B;--accent-cyan:#00D4FF;--font:'Inter',system-ui,sans-serif;--radius:16px;--glass-blur:12px}*,*::before,*::after{box-sizing:border-box;margin:0;padding:0}body{background:var(--bg-deep);color:var(--text-primary);font-family:var(--font);display:flex;justify-content:center;align-items:center;min-height:100vh;padding:24px}.chart-card{background:var(--bg-card);border:1px solid var(--border);border-radius:var(--radius);backdrop-filter:blur(var(--glass-blur));padding:28px 32px;max-width:640px;width:100%;animation:fadeUp .5s ease-out}@keyframes fadeUp{from{opacity:0;transform:translateY(12px)}to{opacity:1;transform:translateY(0)}}.chart-title{font-size:1.05rem;font-weight:700;margin-bottom:4px}.chart-source{font-size:.7rem;color:var(--text-muted);margin-top:16px}
.bar-row{display:flex;align-items:center;margin:8px 0}.bar-label{width:100px;font-size:.8rem;text-align:right;padding-right:12px;color:var(--text-muted)}.bar-track{flex:1;height:28px;background:rgba(255,255,255,0.03);border-radius:6px;overflow:hidden;position:relative}.bar-fill{height:100%;border-radius:6px;background:linear-gradient(90deg,var(--accent-cyan),#7C3AED);width:0;transition:width 0.8s cubic-bezier(.22,1,.36,1)}.bar-value{position:absolute;right:8px;top:50%;transform:translateY(-50%);font-size:.75rem;font-weight:600}
</style></head><body>
<div class="chart-card">
  <div class="chart-title">Cloud spend rose 3× in teams adopting AI tooling</div>
  <div id="bars"></div>
  <div class="chart-source">Source: Internal FinOps Dashboard, Q2 2026</div>
</div>
<script>
const data=[{label:'AI Ops',value:84},{label:'Platform',value:62},{label:'Data Eng',value:45},{label:'Frontend',value:31},{label:'Security',value:18}];
data.sort((a,b)=>b.value-a.value);
const max=Math.max(...data.map(d=>d.value));
const container=document.getElementById('bars');
data.forEach(d=>{const row=document.createElement('div');row.className='bar-row';row.innerHTML=`<span class="bar-label">${d.label}</span><div class="bar-track"><div class="bar-fill" style="width:0%"></div><span class="bar-value">${d.value}%</span></div>`;container.appendChild(row)});
requestAnimationFrame(()=>document.querySelectorAll('.bar-fill').forEach((el,i)=>{el.style.width=`${(data[i].value/max)*100}%`}));
</script></body></html>
```

### 3b. Line Chart (SVG)

```html
<!DOCTYPE html><html lang="en"><head><meta charset="UTF-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<title>Line Chart</title><style>
@import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700&display=swap');
:root{--bg-deep:#0A1628;--bg-card:rgba(255,255,255,0.04);--border:rgba(255,255,255,0.08);--text-primary:#E2E8F0;--text-muted:#64748B;--accent-cyan:#00D4FF;--font:'Inter',system-ui,sans-serif;--radius:16px;--glass-blur:12px}*,*::before,*::after{box-sizing:border-box;margin:0;padding:0}body{background:var(--bg-deep);color:var(--text-primary);font-family:var(--font);display:flex;justify-content:center;align-items:center;min-height:100vh;padding:24px}.chart-card{background:var(--bg-card);border:1px solid var(--border);border-radius:var(--radius);backdrop-filter:blur(var(--glass-blur));padding:28px 32px;max-width:640px;width:100%;animation:fadeUp .5s ease-out}@keyframes fadeUp{from{opacity:0;transform:translateY(12px)}to{opacity:1;transform:translateY(0)}}.chart-title{font-size:1.05rem;font-weight:700;margin-bottom:4px}.chart-source{font-size:.7rem;color:var(--text-muted);margin-top:16px}.tooltip{position:absolute;background:rgba(10,22,40,.92);border:1px solid var(--border);border-radius:8px;padding:6px 12px;font-size:.75rem;pointer-events:none;opacity:0;transition:opacity .15s;color:var(--text-primary)}
svg text{fill:var(--text-muted);font-family:var(--font);font-size:11px}
</style></head><body>
<div class="chart-card" style="position:relative">
  <div class="chart-title">MRR doubled in 6 months after launch</div>
  <svg id="lc" viewBox="0 0 560 260" style="width:100%;margin-top:12px"></svg>
  <div class="tooltip" id="tip"></div>
  <div class="chart-source">Source: Stripe Dashboard, Jan–Jun 2026</div>
</div>
<script>
const data=[{label:'Jan',v:12},{label:'Feb',v:15},{label:'Mar',v:14},{label:'Apr',v:21},{label:'May',v:26},{label:'Jun',v:24}];
const W=560,H=220,PAD={t:10,r:20,b:30,l:40},pw=W-PAD.l-PAD.r,ph=H-PAD.t-PAD.b;
const max=Math.max(...data.map(d=>d.v))*1.15;
const x=i=>PAD.l+i*(pw/(data.length-1)),y=v=>PAD.t+ph-(v/max)*ph;
const svg=document.getElementById('lc');
// grid
for(let i=0;i<=4;i++){const yy=PAD.t+ph*i/4;svg.innerHTML+=`<line x1="${PAD.l}" y1="${yy}" x2="${W-PAD.r}" y2="${yy}" stroke="rgba(255,255,255,0.06)"/><text x="${PAD.l-8}" y="${yy+4}" text-anchor="end">${Math.round(max*(1-i/4))}</text>`}
data.forEach((d,i)=>svg.innerHTML+=`<text x="${x(i)}" y="${H-4}" text-anchor="middle">${d.label}</text>`);
// gradient
const gradId='lg';svg.innerHTML+=`<defs><linearGradient id="${gradId}" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stop-color="#00D4FF" stop-opacity="0.35"/><stop offset="100%" stop-color="#00D4FF" stop-opacity="0"/></linearGradient></defs>`;
// area
let area=`M${x(0)},${y(0)}`;data.forEach((d,i)=>{if(i)area+=`L${x(i)},${y(d.v)}`});area+=`L${x(data.length-1)},${PAD.t+ph}L${x(0)},${PAD.t+ph}Z`;
svg.innerHTML+=`<path d="${area}" fill="url(#${gradId})"/>`;
// line
let pts=data.map((d,i)=>`${x(i)},${y(d.v)}`).join(' ');
svg.innerHTML+=`<polyline points="${pts}" fill="none" stroke="var(--accent-cyan)" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"/>`;
// dots
const tip=document.getElementById('tip');
data.forEach((d,i)=>{const cx=x(i),cy=y(d.v);svg.innerHTML+=`<circle cx="${cx}" cy="${cy}" r="5" fill="var(--bg-deep)" stroke="var(--accent-cyan)" stroke-width="2" data-v="${d.v}" data-l="${d.label}" style="cursor:pointer"/>`});
svg.addEventListener('mouseover',e=>{if(e.target.tagName==='circle'){tip.textContent=`${e.target.dataset.l}: ${e.target.dataset.v}`;tip.style.opacity=1;const r=e.target.getBoundingClientRect(),p=e.target.closest('.chart-card').getBoundingClientRect();tip.style.left=r.left-p.left+'px';tip.style.top=r.top-p.top-32+'px'}});
svg.addEventListener('mouseout',()=>tip.style.opacity=0);
</script></body></html>
```

### 3c. Donut Chart

```html
<!DOCTYPE html><html lang="en"><head><meta charset="UTF-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<title>Donut</title><style>
@import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700&display=swap');
:root{--bg-deep:#0A1628;--bg-card:rgba(255,255,255,0.04);--border:rgba(255,255,255,0.08);--text-primary:#E2E8F0;--text-muted:#64748B;--font:'Inter',system-ui,sans-serif;--radius:16px;--glass-blur:12px}*{box-sizing:border-box;margin:0;padding:0}body{background:var(--bg-deep);color:var(--text-primary);font-family:var(--font);display:flex;justify-content:center;align-items:center;min-height:100vh;padding:24px}.chart-card{background:var(--bg-card);border:1px solid var(--border);border-radius:var(--radius);backdrop-filter:blur(var(--glass-blur));padding:28px 32px;max-width:420px;width:100%;text-align:center;animation:fadeUp .5s ease-out}@keyframes fadeUp{from{opacity:0;transform:translateY(12px)}to{opacity:1;transform:translateY(0)}}.chart-title{font-size:1.05rem;font-weight:700;margin-bottom:12px}.chart-source{font-size:.7rem;color:var(--text-muted);margin-top:16px}.legend{display:flex;flex-wrap:wrap;justify-content:center;gap:12px;margin-top:14px;font-size:.78rem}.leg-item{display:flex;align-items:center;gap:5px}.leg-dot{width:10px;height:10px;border-radius:50%}
</style></head><body>
<div class="chart-card">
  <div class="chart-title">Solar accounts for 47% of new capacity</div>
  <svg id="donut" viewBox="0 0 200 200" style="width:180px;margin:0 auto"></svg>
  <div class="legend" id="leg"></div>
  <div class="chart-source">Source: EIA Monthly Energy Review, May 2026</div>
</div>
<script>
const data=[{label:'Solar',v:47,color:'#00D4FF'},{label:'Wind',v:23,color:'#00E676'},{label:'Gas',v:16,color:'#FF6B35'},{label:'Battery',v:9,color:'#FFD600'},{label:'Other',v:5,color:'#7C3AED'}];
const total=data.reduce((s,d)=>s+d.v,0),R=80,CX=100,CY=100,SW=22,C=2*Math.PI*R;
let offset=0;const svg=document.getElementById('donut');
svg.innerHTML+=`<text x="${CX}" y="${CY-4}" text-anchor="middle" fill="var(--text-primary)" font-family="var(--font)" font-size="28" font-weight="700">${total}%</text><text x="${CX}" y="${CY+16}" text-anchor="middle" fill="var(--text-muted)" font-family="var(--font)" font-size="11">Total</text>`;
data.forEach(d=>{const pct=d.v/total,dash=pct*C,gap=C-dash;svg.innerHTML+=`<circle cx="${CX}" cy="${CY}" r="${R}" fill="none" stroke="${d.color}" stroke-width="${SW}" stroke-dasharray="${dash} ${gap}" stroke-dashoffset="${-offset}" transform="rotate(-90 ${CX} ${CY})" stroke-linecap="round" style="transition:stroke-dasharray .6s ease"/>`;offset+=dash});
const leg=document.getElementById('leg');data.forEach(d=>leg.innerHTML+=`<span class="leg-item"><span class="leg-dot" style="background:${d.color}"></span>${d.label} ${d.v}%</span>`);
</script></body></html>
```

### 3d. KPI Card

```html
<!DOCTYPE html><html lang="en"><head><meta charset="UTF-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<title>KPI</title><style>
@import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700&display=swap');
:root{--bg-deep:#0A1628;--bg-card:rgba(255,255,255,0.04);--border:rgba(255,255,255,0.08);--text-primary:#E2E8F0;--text-muted:#64748B;--accent-cyan:#00D4FF;--accent-green:#00E676;--font:'Inter',system-ui,sans-serif;--radius:16px;--glass-blur:12px}*{box-sizing:border-box;margin:0;padding:0}body{background:var(--bg-deep);color:var(--text-primary);font-family:var(--font);display:flex;justify-content:center;align-items:center;min-height:100vh;padding:24px}.kpi{background:var(--bg-card);border:1px solid var(--border);border-radius:var(--radius);backdrop-filter:blur(var(--glass-blur));padding:24px 28px;width:260px;animation:fadeUp .5s ease-out}@keyframes fadeUp{from{opacity:0;transform:translateY(12px)}to{opacity:1;transform:translateY(0)}}.kpi-label{font-size:.75rem;color:var(--text-muted);text-transform:uppercase;letter-spacing:.06em}.kpi-value{font-size:2.4rem;font-weight:700;margin:4px 0}.kpi-trend{font-size:.8rem;display:flex;align-items:center;gap:4px}.kpi-trend.up{color:var(--accent-green)}.kpi-trend.down{color:#FF4081}.kpi-compare{font-size:.7rem;color:var(--text-muted);margin-top:2px}
</style></head><body>
<div class="kpi">
  <div class="kpi-label">Monthly Recurring Revenue</div>
  <div class="kpi-value">$48.2K</div>
  <div class="kpi-trend up">▲ 12.4% <span style="color:var(--text-muted);font-size:.7rem">vs prev month</span></div>
  <div class="kpi-compare">$42.9K last month</div>
  <svg viewBox="0 0 200 40" style="width:100%;margin-top:10px"><polyline points="0,32 28,28 56,30 84,22 112,18 140,15 168,12 200,8" fill="none" stroke="var(--accent-green)" stroke-width="2" stroke-linecap="round"/></svg>
</div>
</body></html>
```

### 3e. Sparkline (Inline SVG)

When a user needs a sparkline inside a table or paragraph, generate a raw SVG element (no full HTML wrapper). Color-code the stroke: green if last value > first value, red otherwise.

```html
<svg viewBox="0 0 80 24" width="80" height="24" style="vertical-align:middle">
  <polyline points="0,20 12,16 24,18 36,10 48,12 60,6 72,4 80,2"
    fill="none" stroke="#00E676" stroke-width="1.8" stroke-linecap="round"/>
</svg>
```

Generate the `points` attribute by mapping data values into the `0–80` x-range and `2–22` y-range (inverted: lower y = higher value). Use `stroke="#FF4081"` for downward trends.

### 3f. Small Multiples

```html
<!DOCTYPE html><html lang="en"><head><meta charset="UTF-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<title>Small Multiples</title><style>
@import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700&display=swap');
:root{--bg-deep:#0A1628;--bg-card:rgba(255,255,255,0.04);--border:rgba(255,255,255,0.08);--text-primary:#E2E8F0;--text-muted:#64748B;--accent-cyan:#00D4FF;--font:'Inter',system-ui,sans-serif;--radius:16px;--glass-blur:12px}*{box-sizing:border-box;margin:0;padding:0}body{background:var(--bg-deep);color:var(--text-primary);font-family:var(--font);padding:32px}.grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(240px,1fr));gap:16px}.panel{background:var(--bg-card);border:1px solid var(--border);border-radius:12px;backdrop-filter:blur(var(--glass-blur));padding:16px;animation:fadeUp .5s ease-out}@keyframes fadeUp{from{opacity:0;transform:translateY(12px)}to{opacity:1;transform:translateY(0)}}.panel-title{font-size:.78rem;font-weight:600;margin-bottom:6px}.chart-title{font-size:1.05rem;font-weight:700;margin-bottom:12px;text-align:center}.chart-source{font-size:.7rem;color:var(--text-muted);margin-top:16px;text-align:center}
</style></head><body>
<div class="chart-title">All regions grew, but APAC outpaced the pack</div>
<div class="grid" id="grid"></div>
<div class="chart-source">Source: Regional Sales Reports, H1 2026</div>
<script>
const series=[{name:'North America',d:[30,34,32,40,45,48]},{name:'EMEA',d:[22,24,21,28,30,33]},{name:'APAC',d:[10,14,18,25,35,42]},{name:'LATAM',d:[8,9,11,12,14,16]}];
const globalMax=Math.max(...series.flatMap(s=>s.d))*1.1;
function pts(d,w,h){const n=d.length;return d.map((v,i)=>`${(i/(n-1))*w},${h-(v/globalMax)*h}`).join(' ')}
const grid=document.getElementById('grid');
series.forEach(s=>{const div=document.createElement('div');div.className='panel';div.innerHTML=`<div class="panel-title">${s.name}</div><svg viewBox="0 0 200 80" style="width:100%"><polyline points="${pts(s.d,200,72)}" fill="none" stroke="var(--accent-cyan)" stroke-width="2" stroke-linecap="round"/></svg>`;grid.appendChild(div)});
</script></body></html>
```

---

## 4. Declarative Title Convention

**Titles are claims, not descriptions.** Every chart title must state the insight the reader should take away.

| ❌ Bad | ✅ Good |
|--------|---------|
| Revenue by Quarter | Revenue grew 42% after the Q3 campaign launch |
| User Signups | Signups tripled within two weeks of the Product Hunt feature |
| Costs Breakdown | Cloud compute now consumes 61% of total OpEx |

Always include a `<div class="chart-source">` line at the bottom crediting the data source and date range.

---

## 5. Color Palette Presets

When generating charts, select a palette by name or default to **Dark Neon**.

| # | Name | Hex Codes | Use Case |
|---|------|-----------|----------|
| 1 | **Dark Neon** (default) | `#00D4FF` `#FF6B35` `#00E676` `#FFD600` `#7C3AED` | Standard dark-mode artifacts |
| 2 | **Editorial Light** | bg `#FFFFFF`, text `#1E293B`, series `#2563EB` `#E11D48` `#F59E0B` `#10B981` `#8B5CF6` | Light-background reports |
| 3 | **Courtroom B&W** | bg `#FFFFFF`, series `#111111` `#555555` `#888888` `#AAAAAA` `#DDDDDD` | Print-safe, litigation exhibits |
| 4 | **Brand (PowerConnection.AI)** | Reference `brand-token-builder` tokens if available; fallback `#0066FF` `#00D4FF` `#FF6B35` | Branded decks |
| 5 | **Accessible (Okabe-Ito)** | `#E69F00` `#56B4E9` `#009E73` `#F0E442` `#CC79A7` `#D55E00` `#0072B2` | Colorblind-safe, WCAG compliant |

---

## 6. Data Input Patterns

### Inline JSON (preferred)
Embed a `const data = [...]` at the top of the `<script>` block. Example:
```js
const data = [
  { label: "Q1", value: 120 },
  { label: "Q2", value: 185 }
];
```

### From User Context
When the user pastes CSV or a markdown table, transform it into the JSON array above. Parse rules:
1. Split on newlines, then on commas or `|`.
2. First row = headers. Map first text column → `label`, first numeric column → `value`.
3. For multi-series, create `{ label, series1, series2, ... }` objects.

### Aggregation Tips
- **Pivoting:** If data has one row per transaction, group by category and sum before charting.
- **Top-N:** For > 5 categories in a donut, keep the top 4 and group the rest as "Other".
- **Normalization:** For comparison across different scales, convert to percentages or index to 100.

---

## 7. When to Upgrade

```
User request
  │
  ├─ Needs interactivity (filter/zoom/brush)?
  │    └─ YES → use `interactive-web-dataviz`
  │
  ├─ Multi-chart editorial story with annotations?
  │    └─ YES → use `dataviz`
  │
  ├─ > 500 data points?
  │    └─ YES → use `interactive-web-dataviz` (Canvas renderer)
  │
  ├─ Network graph, Sankey, geo-map?
  │    └─ YES → use `interactive-web-dataviz`
  │
  └─ Simple chart, quick insight, artifact output?
       └─ YES → **this skill** ✅
```

---

## 8. Common Mistakes

1. **Using D3 for simple charts.** This skill intentionally avoids D3. Use raw SVG `<polyline>`, `<rect>`, `<circle>`, and `stroke-dasharray` for donuts. D3 adds weight with zero benefit for ≤ 20 data points.
2. **Forgetting `viewBox` on SVGs.** Always set `viewBox` and use `width: 100%` on the SVG element so charts are responsive. Never use fixed pixel `width`/`height` attributes.
3. **Descriptive titles.** "Sales by Region" is a label, not a title. State the insight (see §4).
4. **Too many donut slices.** More than 5 slices become unreadable. Group small categories into "Other".
5. **Missing source attribution.** Every chart needs a `chart-source` div. Unsourced charts erode credibility.
6. **Hard-coded pixel widths.** Use `max-width` + `width: 100%` on `.chart-card` and percentage-based sizing inside SVGs for responsive rendering.
7. **Skipping the entrance animation.** The `fadeUp` keyframe is part of the design system. It takes 2 lines of CSS and makes the artifact feel polished — never omit it.
