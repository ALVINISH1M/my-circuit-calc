# my-circuit-cal<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>CircuitCalc — Quick EE Calculations</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=JetBrains+Mono:wght@400;500;700;800&family=Inter:wght@400;500;600&display=swap" rel="stylesheet">
<style>
  :root {
    --bg: #0F1720;
    --panel: #16212C;
    --panel-border: #24333F;
    --amber: #E8A33D;
    --teal: #3EC9A7;
    --text: #F2EFEA;
    --muted: #8B94A0;
  }
  * { box-sizing: border-box; }
  body {
    margin: 0;
    background: var(--bg);
    color: var(--text);
    font-family: 'Inter', sans-serif;
    min-height: 100vh;
    padding: 40px 20px 80px;
    background-image:
      linear-gradient(var(--panel-border) 1px, transparent 1px),
      linear-gradient(90deg, var(--panel-border) 1px, transparent 1px);
    background-size: 40px 40px;
    background-position: center top;
    background-attachment: fixed;
  }
  .wrap { max-width: 640px; margin: 0 auto; }

  header { margin-bottom: 32px; }
  .eyebrow {
    font-family: 'JetBrains Mono', monospace;
    font-size: 12px;
    letter-spacing: 0.15em;
    color: var(--teal);
    text-transform: uppercase;
    margin-bottom: 10px;
  }
  h1 {
    font-family: 'JetBrains Mono', monospace;
    font-weight: 800;
    font-size: 34px;
    margin: 0 0 8px;
    letter-spacing: -0.01em;
  }
  h1 span { color: var(--amber); }
  .sub { color: var(--muted); font-size: 14.5px; line-height: 1.5; max-width: 46ch; }

  /* Trace connecting header to tabs */
  .trace {
    height: 28px;
    margin: 20px 0 0;
    position: relative;
  }
  .trace svg { width: 100%; height: 100%; display: block; }
  .trace path {
    stroke: var(--panel-border);
    stroke-width: 2;
    fill: none;
  }
  .trace .live {
    stroke: var(--teal);
    stroke-dasharray: 6 10;
    animation: flow 1.2s linear infinite;
    opacity: 0;
    transition: opacity 0.3s;
  }
  .trace .live.on { opacity: 1; }
  @keyframes flow { to { stroke-dashoffset: -32; } }

  nav {
    display: flex;
    gap: 6px;
    margin-bottom: 20px;
    flex-wrap: wrap;
  }
  nav button {
    font-family: 'JetBrains Mono', monospace;
    font-size: 12px;
    letter-spacing: 0.03em;
    background: transparent;
    border: 1px solid var(--panel-border);
    color: var(--muted);
    padding: 9px 14px;
    border-radius: 6px;
    cursor: pointer;
    transition: all 0.15s;
  }
  nav button:hover { border-color: var(--teal); color: var(--text); }
  nav button.active {
    background: var(--panel);
    border-color: var(--amber);
    color: var(--amber);
  }
  nav button:focus-visible { outline: 2px solid var(--teal); outline-offset: 2px; }

  .panel {
    background: var(--panel);
    border: 1px solid var(--panel-border);
    border-radius: 12px;
    padding: 26px;
  }
  .panel h2 {
    font-family: 'JetBrains Mono', monospace;
    font-size: 16px;
    margin: 0 0 4px;
  }
  .panel .desc {
    color: var(--muted);
    font-size: 13px;
    margin-bottom: 22px;
  }

  .field { margin-bottom: 14px; }
  .field label {
    display: flex;
    justify-content: space-between;
    font-size: 12.5px;
    color: var(--muted);
    margin-bottom: 6px;
    font-family: 'JetBrains Mono', monospace;
  }
  .field label .unit { color: var(--teal); }
  .field input, .field select {
    width: 100%;
    background: #0F1720;
    border: 1px solid var(--panel-border);
    color: var(--text);
    padding: 11px 12px;
    border-radius: 7px;
    font-size: 15px;
    font-family: 'JetBrains Mono', monospace;
  }
  .field input:focus, .field select:focus {
    outline: none;
    border-color: var(--teal);
  }
  .field input::placeholder { color: #4A5560; }

  .row2 { display: grid; grid-template-columns: 1fr 1fr; gap: 14px; }

  .result {
    margin-top: 20px;
    padding: 18px;
    border-radius: 8px;
    background: #0F1720;
    border: 1px solid var(--panel-border);
    display: flex;
    align-items: baseline;
    justify-content: space-between;
    min-height: 28px;
  }
  .result .label { font-size: 12.5px; color: var(--muted); font-family: 'JetBrains Mono', monospace; }
  .result .value {
    font-family: 'JetBrains Mono', monospace;
    font-size: 22px;
    font-weight: 700;
    color: var(--amber);
  }
  .result .value.empty { color: #4A5560; font-size: 14px; font-weight: 400; }

  .hint { font-size: 11.5px; color: #4A5560; margin-top: 10px; line-height: 1.5; }

  footer {
    text-align: center;
    margin-top: 30px;
    font-size: 11.5px;
    color: #3A434D;
    font-family: 'JetBrains Mono', monospace;
  }

  @media (prefers-reduced-motion: reduce) {
    .trace .live { animation: none; }
  }
</style>
</head>
<body>
<div class="wrap">
  <header>
    <div class="eyebrow">// University of Benin · EEE quick reference</div>
    <h1>Circuit<span>Calc</span></h1>
    <p class="sub">Ohm's law, power, resistor networks, and RC time constants — punch in what you know, get what you need.</p>
  </header>

  <div class="trace">
    <svg viewBox="0 0 600 28" preserveAspectRatio="none">
      <path d="M0,14 L240,14 L260,4 L340,4 L360,14 L600,14" />
      <path class="live" id="livewire" d="M0,14 L240,14 L260,4 L340,4 L360,14 L600,14" />
    </svg>
  </div>

  <nav id="tabs"></nav>
  <div class="panel" id="panel"></div>

  <footer>i · R = V, P = VI, no diagrams, just the numbers</footer>
</div>

<script>
const tools = {
  ohm: {
    label: "Ohm's Law",
    title: "Ohm's Law",
    desc: "Give any two of V, I, R — get the third.",
    fields: [
      { id: 'v', label: 'Voltage', unit: 'V' },
      { id: 'i', label: 'Current', unit: 'A' },
      { id: 'r', label: 'Resistance', unit: 'Ω' },
    ],
    compute(vals) {
      const { v, i, r } = vals;
      const has = x => x !== null && x !== '' && !isNaN(x);
      if (has(v) && has(i)) return { label: 'Resistance (R = V / I)', value: (parseFloat(v)/parseFloat(i)).toFixed(4) + ' Ω' };
      if (has(v) && has(r)) return { label: 'Current (I = V / R)', value: (parseFloat(v)/parseFloat(r)).toFixed(4) + ' A' };
      if (has(i) && has(r)) return { label: 'Voltage (V = I × R)', value: (parseFloat(i)*parseFloat(r)).toFixed(4) + ' V' };
      return null;
    },
    hint: 'Fill exactly two fields. The third fills itself in.'
  },
  power: {
    label: 'Power',
    title: 'Power',
    desc: 'Compute power from any pair of V, I, R.',
    fields: [
      { id: 'v', label: 'Voltage', unit: 'V' },
      { id: 'i', label: 'Current', unit: 'A' },
      { id: 'r', label: 'Resistance', unit: 'Ω' },
    ],
    compute(vals) {
      const { v, i, r } = vals;
      const has = x => x !== null && x !== '' && !isNaN(x);
      if (has(v) && has(i)) return { label: 'Power (P = V × I)', value: (parseFloat(v)*parseFloat(i)).toFixed(4) + ' W' };
      if (has(i) && has(r)) return { label: 'Power (P = I² × R)', value: (Math.pow(parseFloat(i),2)*parseFloat(r)).toFixed(4) + ' W' };
      if (has(v) && has(r)) return { label: 'Power (P = V² / R)', value: (Math.pow(parseFloat(v),2)/parseFloat(r)).toFixed(4) + ' W' };
      return null;
    },
    hint: 'Fill any two fields to get power.'
  },
  resnet: {
    label: 'Resistor Network',
    title: 'Series & Parallel Resistance',
    desc: 'Comma-separated resistor values → equivalent resistance.',
    custom: 'resnet',
    hint: 'Enter values like 220, 470, 1000 (any unit, just be consistent).'
  },
  rc: {
    label: 'RC Time Constant',
    title: 'RC Time Constant',
    desc: 'Resistance and capacitance → time constant τ = RC.',
    fields: [
      { id: 'r', label: 'Resistance', unit: 'Ω' },
      { id: 'c', label: 'Capacitance', unit: 'F' },
    ],
    compute(vals) {
      const { r, c } = vals;
      if (r && c && !isNaN(r) && !isNaN(c)) {
        const tau = parseFloat(r) * parseFloat(c);
        return { label: 'Time constant (τ = R × C)', value: tau.toExponential(4) + ' s' };
      }
      return null;
    },
    hint: 'τ is the time to charge/discharge to ~63.2% of the difference.'
  }
};

let active = 'ohm';
const tabsEl = document.getElementById('tabs');
const panelEl = document.getElementById('panel');
const wire = document.getElementById('livewire');

function renderTabs() {
  tabsEl.innerHTML = '';
  Object.keys(tools).forEach(key => {
    const btn = document.createElement('button');
    btn.textContent = tools[key].label;
    if (key === active) btn.classList.add('active');
    btn.onclick = () => { active = key; renderTabs(); renderPanel(); };
    tabsEl.appendChild(btn);
  });
}

function renderPanel() {
  const tool = tools[active];
  wire.classList.remove('on');

  if (tool.custom === 'resnet') {
    panelEl.innerHTML = `
      <h2>${tool.title}</h2>
      <div class="desc">${tool.desc}</div>
      <div class="field">
        <label>Resistor values <span class="unit">Ω</span></label>
        <input type="text" id="resvals" placeholder="e.g. 220, 470, 1000">
      </div>
      <div class="field">
        <label>Configuration</label>
        <select id="resmode">
          <option value="series">Series</option>
          <option value="parallel">Parallel</option>
        </select>
      </div>
      <div class="result">
        <span class="label" id="reslabel">Equivalent resistance</span>
        <span class="value empty" id="resval">— fill in values —</span>
      </div>
      <div class="hint">${tool.hint}</div>
    `;
    const compute = () => {
      const raw = document.getElementById('resvals').value;
      const mode = document.getElementById('resmode').value;
      const valEl = document.getElementById('resval');
      const nums = raw.split(',').map(s => parseFloat(s.trim())).filter(n => !isNaN(n) && n > 0);
      if (nums.length === 0) {
        valEl.textContent = '— fill in values —';
        valEl.classList.add('empty');
        wire.classList.remove('on');
        return;
      }
      let result;
      if (mode === 'series') {
        result = nums.reduce((a,b) => a+b, 0);
      } else {
        result = 1 / nums.reduce((a,b) => a + 1/b, 0);
      }
      valEl.textContent = result.toFixed(4) + ' Ω';
      valEl.classList.remove('empty');
      wire.classList.add('on');
    };
    document.getElementById('resvals').addEventListener('input', compute);
    document.getElementById('resmode').addEventListener('change', compute);
    return;
  }

  let fieldsHtml = '';
  const isRow2 = tool.fields.length <= 3 && tool.fields.length > 1 && tool.id !== 'ohm';
  fieldsHtml = `<div class="${tool.fields.length === 3 ? '' : 'row2'}">` +
    tool.fields.map(f => `
      <div class="field">
        <label>${f.label} <span class="unit">${f.unit}</span></label>
        <input type="number" step="any" id="f_${f.id}" placeholder="0.00">
      </div>
    `).join('') + `</div>`;

  panelEl.innerHTML = `
    <h2>${tool.title}</h2>
    <div class="desc">${tool.desc}</div>
    ${fieldsHtml}
    <div class="result">
      <span class="label" id="reslabel">Result</span>
      <span class="value empty" id="resval">— fill in values —</span>
    </div>
    <div class="hint">${tool.hint}</div>
  `;

  const compute = () => {
    const vals = {};
    tool.fields.forEach(f => {
      vals[f.id] = document.getElementById(`f_${f.id}`).value;
    });
    const out = tool.compute(vals);
    const labelEl = document.getElementById('reslabel');
    const valEl = document.getElementById('resval');
    if (out) {
      labelEl.textContent = out.label;
      valEl.textContent = out.value;
      valEl.classList.remove('empty');
      wire.classList.add('on');
    } else {
      labelEl.textContent = 'Result';
      valEl.textContent = '— fill in values —';
      valEl.classList.add('empty');
      wire.classList.remove('on');
    }
  };

  tool.fields.forEach(f => {
    document.getElementById(`f_${f.id}`).addEventListener('input', compute);
  });
}

renderTabs();
renderPanel();
</script>
</body>
</html>
c
