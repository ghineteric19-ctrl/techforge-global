# techforge-global[index.html](https://github.com/user-attachments/files/36902210/index.html)
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="google-site-verification" content="Lk5VVSWtjUAJ6iT6XCDRRIz276vGFwpu99NUBYU2_N8" />
<meta name="description" content="TechForge Global — Interactive Tech Encyclopedia (1981 to 2026+), Complete 12-Part PC & Monitor Builder, Smart Tech AI Advisor, Prebuilt PC Red-Flag Checker & Best Value Phones.">
<meta name="keywords" content="TechForge Global, PC Builder, Budget PC, Ryzen 5 5600, RX 6600, 260Hz Monitor, Tech Encyclopedia, Best Value Phones">
<title>TechForge Global — Complete PC Builder, Tech Advisor & 1981–2026+ Encyclopedia</title>
<style>
  :root {
    --bg: #070913;
    --panel: rgba(15, 20, 36, 0.85);
    --border: rgba(0, 240, 255, 0.22);
    --cyan: #00f0ff;
    --violet: #8b5cf6;
    --green: #10b981;
    --amber: #f59e0b;
    --red: #ef4444;
    --text: #f1f5f9;
    --muted: #94a3b8;
  }
  * { box-sizing: border-box; margin: 0; padding: 0; font-family: 'Segoe UI', system-ui, -apple-system, sans-serif; }
  body {
    background: var(--bg);
    color: var(--text);
    min-height: 100vh;
    overflow-x: hidden;
    background-image:
      linear-gradient(rgba(0, 240, 255, 0.04) 1px, transparent 1px),
      linear-gradient(90deg, rgba(139, 92, 246, 0.04) 1px, transparent 1px);
    background-size: 36px 36px;
  }
  .orb {
    position: fixed; border-radius: 50%; filter: blur(90px); z-index: -1; pointer-events: none; opacity: 0.35;
    animation: floatOrb 12s ease-in-out infinite alternate;
  }
  .orb1 { width: 380px; height: 380px; background: var(--cyan); top: -80px; left: -80px; }
  .orb2 { width: 420px; height: 420px; background: var(--violet); bottom: -100px; right: -80px; animation-delay: 4s; }
  @keyframes floatOrb { from { transform: translate(0, 0); } to { transform: translate(35px, 25px); } }

  header {
    position: sticky; top: 0; z-index: 50;
    background: rgba(7, 9, 19, 0.88); backdrop-filter: blur(14px);
    border-bottom: 1px solid var(--border);
    padding: 12px 20px; display: flex; flex-wrap: wrap; align-items: center; justify-content: space-between; gap: 12px;
  }
  .brand { font-size: 1.3rem; font-weight: 800; letter-spacing: 0.5px; display: flex; align-items: center; gap: 8px; }
  .brand span { color: var(--cyan); }
  .badge { font-size: 0.72rem; background: rgba(0,240,255,0.12); color: var(--cyan); border: 1px solid var(--cyan); padding: 2px 8px; border-radius: 99px; }

  .controls { display: flex; gap: 8px; flex-wrap: wrap; }
  button, select, input {
    background: rgba(20, 27, 48, 0.9); color: var(--text); border: 1px solid var(--border);
    padding: 8px 13px; border-radius: 10px; font-size: 0.88rem; cursor: pointer; transition: 0.2s;
  }
  button:hover, select:hover { border-color: var(--cyan); box-shadow: 0 0 12px rgba(0,240,255,0.2); }
  button.primary { background: linear-gradient(135deg, var(--cyan), var(--violet)); color: #05070e; font-weight: 700; border: none; }
  button.active-tab { background: rgba(0,240,255,0.18); border-color: var(--cyan); color: var(--cyan); font-weight: 700; }

  .nav-tabs { display: flex; gap: 8px; flex-wrap: wrap; justify-content: center; padding: 14px 16px 6px; }
  .container { max-width: 1180px; margin: 0 auto; padding: 16px; }

  .hero {
    text-align: center; padding: 26px 18px; margin-bottom: 18px;
    background: var(--panel); border: 1px solid var(--border); border-radius: 18px; backdrop-filter: blur(12px);
  }
  .hero h1 { font-size: clamp(1.6rem, 3.5vw, 2.5rem); margin-bottom: 8px; background: linear-gradient(90deg, #fff, var(--cyan), #c4b5fd); -webkit-background-clip: text; -webkit-text-fill-color: transparent; }
  .hero p { color: var(--muted); max-width: 720px; margin: 0 auto 14px; font-size: 0.96rem; }

  .tab-section { display: none; animation: fadeIn 0.25s ease; }
  .tab-section.active { display: block; }
  @keyframes fadeIn { from { opacity: 0; transform: translateY(6px); } to { opacity: 1; transform: translateY(0); } }

  .grid-2 { display: grid; grid-template-columns: repeat(auto-fit, minmax(320px, 1fr)); gap: 16px; }
  .grid-3 { display: grid; grid-template-columns: repeat(auto-fit, minmax(270px, 1fr)); gap: 16px; }
  .card {
    background: var(--panel); border: 1px solid var(--border); border-radius: 16px; padding: 18px;
    backdrop-filter: blur(10px); transition: 0.2s;
  }
  .card:hover { border-color: rgba(0,240,255,0.45); }
  .card h3 { margin-bottom: 10px; font-size: 1.08rem; color: #fff; display: flex; align-items: center; justify-content: space-between; }

  .part-row { display: flex; flex-direction: column; gap: 5px; margin-bottom: 11px; }
  .part-row label { font-size: 0.82rem; color: var(--muted); font-weight: 600; }
  .part-row select { width: 100%; }

  .stat-box { background: rgba(9, 13, 24, 0.8); border: 1px solid rgba(255,255,255,0.08); border-radius: 12px; padding: 12px; margin-bottom: 10px; }
  .bar-bg { width: 100%; height: 10px; background: rgba(255,255,255,0.08); border-radius: 99px; overflow: hidden; margin-top: 6px; }
  .bar-fill { height: 100%; background: linear-gradient(90deg, var(--cyan), var(--green)); transition: width 0.35s ease; }

  .alert { padding: 10px 12px; border-radius: 10px; font-size: 0.85rem; margin-bottom: 8px; border-left: 4px solid; }
  .alert.ok { background: rgba(16, 185, 129, 0.12); border-color: var(--green); color: #a7f3d0; }
  .alert.warn { background: rgba(245, 158, 11, 0.14); border-color: var(--amber); color: #fde68a; }
  .alert.err { background: rgba(239, 68, 68, 0.15); border-color: var(--red); color: #fecaca; }

  .chat-box { height: 310px; overflow-y: auto; background: rgba(6, 9, 18, 0.85); border: 1px solid var(--border); border-radius: 12px; padding: 12px; display: flex; flex-direction: column; gap: 10px; margin-bottom: 10px; }
  .msg { padding: 10px 13px; border-radius: 12px; max-width: 88%; font-size: 0.9rem; line-height: 1.45; white-space: pre-line; }
  .msg.bot { background: rgba(0, 240, 255, 0.1); border: 1px solid rgba(0, 240, 255, 0.25); align-self: flex-start; }
  .msg.user { background: rgba(139, 92, 246, 0.22); border: 1px solid rgba(139, 92, 246, 0.4); align-self: flex-end; }
  .chips { display: flex; flex-wrap: wrap; gap: 7px; margin-bottom: 10px; }
  .chip { font-size: 0.78rem; padding: 5px 10px; border-radius: 99px; background: rgba(139, 92, 246, 0.16); border: 1px solid rgba(139, 92, 246, 0.4); }

  .era-btns { display: flex; gap: 8px; flex-wrap: wrap; margin-bottom: 14px; }
  .tag { display: inline-block; font-size: 0.74rem; padding: 2px 8px; border-radius: 6px; background: rgba(255,255,255,0.08); color: var(--cyan); margin-right: 5px; }

  .toast {
    position: fixed; bottom: 20px; right: 20px; background: var(--green); color: #04130d; font-weight: 700;
    padding: 10px 16px; border-radius: 10px; box-shadow: 0 8px 25px rgba(0,0,0,0.4); display: none; z-index: 99;
  }
  footer { text-align: center; color: var(--muted); font-size: 0.82rem; padding: 24px 12px; border-top: 1px solid rgba(255,255,255,0.07); margin-top: 24px; }
</style>
</head>
<body>
<div class="orb orb1"></div>
<div class="orb orb2"></div>

<header>
  <div class="brand">⚡ TECHFORGE <span>GLOBAL</span> <span class="badge">v2.1 VERIFIED</span></div>
  <div class="controls">
    <select id="currencySel" onchange="updateAllPrices()">
      <option value="RON">🇷🇴 RON (Lei)</option>
      <option value="EUR">🇪🇺 EUR (€)</option>
      <option value="USD">🌎 USD ($)</option>
    </select>
    <button id="langBtn" onclick="toggleLang()">🌐 EN / RO</button>
  </div>
</header>

<div class="container">
  <div class="hero">
    <h1 id="heroTitle">Build Smarter. Know Every Piece of Tech.</h1>
    <p id="heroSub">Complete 12-Part PC + Monitor Builder, Smart Tech AI Advisor, Prebuilt Red-Flag Analyzer, Best Value 120Hz+ Phones, and 1981–2026+ Hardware Evolution.</p>
    <div class="nav-tabs">
      <button class="active-tab" onclick="switchTab('builder', this)">🛠️ 12-Part PC Builder</button>
      <button onclick="switchTab('advisor', this)">🤖 Smart Tech AI</button>
      <button onclick="switchTab('devices', this)">📱 Prebuilts & Phones</button>
      <button onclick="switchTab('timeline', this)">📜 1981–2026+ Timeline</button>
      <button onclick="switchTab('stores', this)">🛡️ Stores & Savings</button>
    </div>
  </div>

  <!-- TAB 1: 12-PART PC BUILDER -->
  <section id="tab-builder" class="tab-section active">
    <div style="display:flex; gap:10px; flex-wrap:wrap; margin-bottom:14px;">
      <button class="primary" onclick="loadPreset('sweetspot')">⚡ Load Ryzen 5 5600 + RX 6600 Sweet-Spot</button>
      <button onclick="loadPreset('entry')">💸 Load Ultra-Budget Esports Starter</button>
      <button onclick="loadPreset('pro')">🚀 Load 1440p / 260Hz Pro Setup</button>
      <button onclick="copyShoppingList()">📋 Copy Full Shopping List</button>
    </div>
    <div class="grid-2">
      <div class="card">
        <h3><span>1. Core PC Hardware</span><span class="tag">Parts 1–6</span></h3>
        <div class="part-row"><label>1. CPU (Processor)</label><select id="p_cpu" onchange="calcBuild()"></select></div>
        <div class="part-row"><label>2. CPU Cooler</label><select id="p_cooler" onchange="calcBuild()"></select></div>
        <div class="part-row"><label>3. Motherboard</label><select id="p_mobo" onchange="calcBuild()"></select></div>
        <div class="part-row"><label>4. RAM (Memory)</label><select id="p_ram" onchange="calcBuild()"></select></div>
        <div class="part-row"><label>5. GPU (Graphics Card)</label><select id="p_gpu" onchange="calcBuild()"></select></div>
        <div class="part-row"><label>6. Storage (NVMe M.2 SSD)</label><select id="p_ssd" onchange="calcBuild()"></select></div>
      </div>

      <div class="card">
        <h3><span>2. Power, Case, Cooling & Monitor</span><span class="tag">Parts 7–12</span></h3>
        <div class="part-row"><label>7. Power Supply (PSU)</label><select id="p_psu" onchange="calcBuild()"></select></div>
        <div class="part-row"><label>8. PC Case</label><select id="p_case" onchange="calcBuild()"></select></div>
        <div class="part-row"><label>9. Case Fans & Airflow</label><select id="p_fans" onchange="calcBuild()"></select></div>
        <div class="part-row"><label>10. Thermal Paste & Wi-Fi Extras</label><select id="p_extra" onchange="calcBuild()"></select></div>
        <div class="part-row"><label>11. Gaming Monitor (Hz & Panel)</label><select id="p_mon" onchange="calcBuild()"></select></div>
        <div class="part-row"><label>12. Peripherals Bundle (Mouse/KB/Headset)</label><select id="p_peri" onchange="calcBuild()"></select></div>
      </div>
    </div>

    <div class="grid-2" style="margin-top:16px;">
      <div class="card">
        <h3><span>Live Compatibility & Wattage Check</span></h3>
        <div id="compatAlerts"></div>
        <div class="stat-box">
          <div style="display:flex; justify-content:space-between; font-size:0.86rem;">
            <span>Estimated System Load vs PSU Capacity</span>
            <strong id="wattText">0W / 550W</strong>
          </div>
          <div class="bar-bg"><div id="wattBar" class="bar-fill" style="width:40%"></div></div>
        </div>
        <div class="stat-box" style="display:flex; justify-content:space-between; align-items:center;">
          <div>
            <div style="font-size:0.8rem; color:var(--muted);">PC Only Total</div>
            <strong id="pcTotalText" style="font-size:1.25rem; color:var(--cyan);">0 lei</strong>
          </div>
          <div style="text-align:right;">
            <div style="font-size:0.8rem; color:var(--muted);">Full Setup (PC + Monitor + Gear)</div>
            <strong id="fullTotalText" style="font-size:1.35rem; color:var(--green);">0 lei</strong>
          </div>
        </div>
      </div>

      <div class="card">
        <h3><span>Estimated 1080p Gaming FPS</span><span class="tag">Benchmarks</span></h3>
        <div class="stat-box">
          <div style="display:flex; justify-content:space-between; font-size:0.85rem;"><span>Minecraft (Sodium) / Valorant / CS2</span><strong id="fps1Text">0 FPS</strong></div>
          <div class="bar-bg"><div id="fps1Bar" class="bar-fill" style="width:50%"></div></div>
        </div>
        <div class="stat-box">
          <div style="display:flex; justify-content:space-between; font-size:0.85rem;"><span>Fortnite (Performance / Comp) / Rocket League</span><strong id="fps2Text">0 FPS</strong></div>
          <div class="bar-bg"><div id="fps2Bar" class="bar-fill" style="width:50%"></div></div>
        </div>
        <div class="stat-box">
          <div style="display:flex; justify-content:space-between; font-size:0.85rem;"><span>AAA Games (Cyberpunk / Warzone High)</span><strong id="fps3Text">0 FPS</strong></div>
          <div class="bar-bg"><div id="fps3Bar" class="bar-fill" style="width:50%"></div></div>
        </div>
      </div>
    </div>
  </section>

  <!-- TAB 2: SMART TECH AI ADVISOR -->
  <section id="tab-advisor" class="tab-section">
    <div class="card">
      <h3><span>🤖 Smart Tech AI Advisor</span><span class="tag">Instant Recommendations</span></h3>
      <div class="chips">
        <button class="chip" onclick="askPreset('Best gaming PC for 2400 lei')">💻 Best PC for 2400 lei</button>
        <button class="chip" onclick="askPreset('Best 240Hz - 260Hz gaming monitor')">🖥️ Best 240Hz–260Hz Monitor</button>
        <button class="chip" onclick="askPreset('Best 120Hz budget phone under 800 lei')">📱 Best 120Hz Phone &lt; 800 lei</button>
        <button class="chip" onclick="askPreset('How to safely buy a used GPU on OLX')">🛡️ Safe Used GPU (OLX)</button>
        <button class="chip" onclick="askPreset('Prebuilt PC traps to avoid')">⚠️ Prebuilt PC Red Flags</button>
      </div>
      <div id="chatBox" class="chat-box">
        <div class="msg bot">👋 Hey! Ask me anything about PC builds, exact budgets (in Lei, EUR, or USD), 144Hz–260Hz monitors, prebuilt PCs, or 120Hz phones!</div>
      </div>
      <div style="display:flex; gap:8px;">
        <input id="chatInput" type="text" style="flex:1;" placeholder="Type e.g. 'best PC for 2500 lei' or 'best phone under 900 lei'..." onkeydown="if(event.key==='Enter') sendChat()">
        <button class="primary" onclick="sendChat()">Send</button>
      </div>
    </div>
  </section>

  <!-- TAB 3: PREBUILTS & PHONES -->
  <section id="tab-devices" class="tab-section">
    <div class="grid-2">
      <div class="card">
        <h3><span>🖥️ Prebuilt Gaming PCs (Gata Asamblate)</span></h3>
        <div class="alert warn"><strong>⚠️ Prebuilt Red Flags:</strong> Avoid single-stick RAM (1×8GB), mystery unbranded PSUs, and ancient GT 710 / GTX 1050 Ti cards sold as "Gaming PCs".</div>
        <div id="prebuiltList"></div>
      </div>
      <div class="card">
        <h3><span>📱 Best-Value 120Hz+ Smartphones</span></h3>
        <div class="alert ok"><strong>✅ What to Look For:</strong> At least 120Hz display, 5000mAh+ battery, 128GB+ storage, and Snapdragon 6/7-series or Dimensity chips.</div>
        <div id="phoneList"></div>
      </div>
    </div>
  </section>

  <!-- TAB 4: 1981-2026+ TIMELINE -->
  <section id="tab-timeline" class="tab-section">
    <div class="card">
      <h3><span>📜 Complete Tech Evolution (1981 → 2026+)</span><span class="tag">First to Latest</span></h3>
      <div class="era-btns">
        <button class="active-tab" onclick="renderEra('all', this)">All Eras</button>
        <button onclick="renderEra('1980s', this)">1980s (First PCs)</button>
        <button onclick="renderEra('1990s', this)">1990s (3D & Pentium)</button>
        <button onclick="renderEra('2000s', this)">2000s (Multi-Core & LCD)</button>
        <button onclick="renderEra('2010s', this)">2010s (SSDs & 144Hz)</button>
        <button onclick="renderEra('2020s', this)">2020s–2026+ (Modern)</button>
      </div>
      <div id="timelineGrid" class="grid-2"></div>
    </div>
  </section>

  <!-- TAB 5: STORES & SAVINGS -->
  <section id="tab-stores" class="tab-section">
    <div class="grid-2">
      <div class="card">
        <h3><span>🏪 Where to Secure Parts Safely</span></h3>
        <div id="storeList"></div>
        <div class="alert warn" style="margin-top:10px;">
          <strong>🛡️ Used GPU Safety Rules (OLX / Second-Hand):</strong><br>
          1. Always use <em>Livrare cu Verificare</em>.<br>
          2. Ask for a timestamped FurMark + GPU-Z video showing temps under 78°C.<br>
          3. Never buy used Power Supplies (PSUs) or used HDDs.
        </div>
      </div>

      <div class="card">
        <h3><span>💰 Personal PC Build Savings Tracker</span></h3>
        <div class="stat-box">
          <div style="display:flex; justify-content:space-between; margin-bottom:6px;">
            <span>Saved: <strong id="savedVal" style="color:var(--green);">118 lei</strong></span>
            <span>Target: <strong id="targetVal" style="color:var(--cyan);">2,400 lei</strong></span>
          </div>
          <div class="bar-bg"><div id="saveBar" class="bar-fill" style="width:5%"></div></div>
          <div id="remainText" style="font-size:0.84rem; color:var(--muted); margin-top:8px;">Remaining: 2,282 lei</div>
        </div>
        <div style="display:flex; gap:8px; flex-wrap:wrap; margin-top:10px;">
          <input id="addCashInput" type="number" placeholder="Amount in RON (e.g. 200)" style="flex:1;">
          <button class="primary" onclick="addSavings()">+ Add Cash</button>
          <button onclick="resetSavings()">Reset (118)</button>
        </div>
        <h3 style="margin-top:18px;"><span>✅ First-Boot Setup Checklist</span></h3>
        <div id="checklistBox" style="display:flex; flex-direction:column; gap:7px; font-size:0.88rem;"></div>
      </div>
    </div>
  </section>
</div>

<div id="toast" class="toast">Copied!</div>

<footer>
  TechForge Global · Verified Google Search Console Edition · Planning estimates only (1 EUR ≈ 4.97 RON · 1 USD ≈ 4.60 RON)
</footer>

<script>
const RATES = { RON: { sym: 'lei', mult: 1 }, EUR: { sym: '€', mult: 0.2012 }, USD: { sym: '$', mult: 0.2174 } };
let cur = 'RON';
let lang = 'EN';

const PARTS = {
  cpu: [
    { name: 'AMD Ryzen 5 3600 (6C/12T, AM4)', ron: 360, w: 65, sock: 'AM4', ddr: 'DDR4', score: 65 },
    { name: 'AMD Ryzen 5 5500 (6C/12T, AM4)', ron: 420, w: 65, sock: 'AM4', ddr: 'DDR4', score: 74 },
    { name: 'AMD Ryzen 5 5600 (6C/12T, PCIe 4.0, AM4)', ron: 540, w: 65, sock: 'AM4', ddr: 'DDR4', score: 88 },
    { name: 'Intel Core i5-12400F (6C/12T, LGA1700)', ron: 560, w: 65, sock: 'LGA1700', ddr: 'DDR4', score: 89 },
    { name: 'AMD Ryzen 5 7500F (6C/12T, AM5 DDR5)', ron: 820, w: 65, sock: 'AM5', ddr: 'DDR5', score: 112 }
  ],
  cooler: [
    { name: 'Included Box Stock Cooler (Wraith Stealth)', ron: 0, w: 5 },
    { name: 'ID-Cooling SE-214-XT ARGB Tower Cooler', ron: 105, w: 8 },
    { name: 'Thermalright Assassin X 120 Refined SE', ron: 125, w: 8 },
    { name: '240mm ARGB Liquid AIO Cooler', ron: 340, w: 18 }
  ],
  mobo: [
    { name: 'Gigabyte B450M K / DS3H (AM4, mATX, DDR4)', ron: 330, sock: 'AM4', ddr: 'DDR4' },
    { name: 'MSI B550M PRO-VDH WiFi (AM4, mATX, DDR4 + Wi-Fi)', ron: 490, sock: 'AM4', ddr: 'DDR4' },
    { name: 'ASRock B660M Pro RS (LGA1700, mATX, DDR4)', ron: 470, sock: 'LGA1700', ddr: 'DDR4' },
    { name: 'MSI PRO B650M-P (AM5, mATX, DDR5)', ron: 590, sock: 'AM5', ddr: 'DDR5' }
  ],
  ram: [
    { name: '16GB (2×8GB) DDR4 3200MHz CL16 Dual-Channel', ron: 185, w: 8, ddr: 'DDR4', bad: false },
    { name: '32GB (2×16GB) DDR4 3600MHz CL18 Dual-Channel', ron: 330, w: 10, ddr: 'DDR4', bad: false },
    { name: '32GB (2×16GB) DDR5 6000MHz CL30 Dual-Channel', ron: 540, w: 12, ddr: 'DDR5', bad: false },
    { name: '⚠️ 8GB (1×8GB) Single Stick DDR4 (Not Recommended)', ron: 105, w: 5, ddr: 'DDR4', bad: true }
  ],
  gpu: [
    { name: 'AMD Radeon RX 6600 8GB (1080p Sweet-Spot)', ron: 980, w: 132, score: 85 },
    { name: 'Used RX 5700 XT 8GB (OLX Verified ~650 lei)', ron: 650, w: 225, score: 88 },
    { name: 'AMD Radeon RX 6650 XT 8GB', ron: 1180, w: 175, score: 98 },
    { name: 'NVIDIA GeForce RTX 4060 8GB (DLSS 3)', ron: 1480, w: 115, score: 104 },
    { name: 'AMD Radeon RX 6700 XT 12GB (1080p/1440p Beast)', ron: 1550, w: 230, score: 118 }
  ],
  ssd: [
    { name: '500GB Kingston NV2 / WD Blue SN580 NVMe M.2', ron: 175, w: 5 },
    { name: '1TB WD Blue SN580 / Kingston KC3000 PCIe 4.0 NVMe', ron: 295, w: 6 },
    { name: '2TB PCIe 4.0 NVMe M.2 SSD', ron: 540, w: 7 }
  ],
  psu: [
    { name: 'MSI MAG A550BN 550W 80+ Bronze (Reliable Tier C)', ron: 245, cap: 550 },
    { name: 'Corsair CX650 / MSI MAG A650BN 650W 80+ Bronze', ron: 295, cap: 650 },
    { name: 'Seasonic G12 GC-750 750W 80+ Gold', ron: 440, cap: 750 }
  ],
  case: [
    { name: '1STPLAYER RT5-bk Black Dual-Chamber Tempered Glass', ron: 220 },
    { name: '1STPLAYER RT5-wh White Dual-Chamber Tempered Glass', ron: 235 },
    { name: 'Montech Air 100 ARGB Black/White Mesh (4 Fans Inc.)', ron: 290 },
    { name: 'DeepCool CC560 V2 Airflow Mid-Tower', ron: 260 }
  ],
  fans: [
    { name: 'Standard Case Airflow (Pre-installed / Basic)', ron: 0, w: 6 },
    { name: '3× 120mm PWM ARGB Reverse/Intake Fan Pack', ron: 115, w: 12 },
    { name: '5× 120mm PWM ARGB Full Yin-Yang Airflow Kit', ron: 175, w: 18 }
  ],
  extra: [
    { name: 'Pre-applied Thermal Paste (Included)', ron: 0 },
    { name: 'Arctic MX-4 / MX-6 Thermal Paste Tube', ron: 32 },
    { name: 'Arctic MX-6 + USB Wi-Fi 6 / Bluetooth Adapter', ron: 95 }
  ],
  mon: [
    { name: 'None (Use Existing Monitor)', ron: 0 },
    { name: '23.8" 1080p 180Hz Fast IPS 1ms Gaming Monitor', ron: 560 },
    { name: '23.8" 1080p 260Hz Fast IPS White (Philips Evnia Style)', ron: 680 },
    { name: '27" 1440p QHD 180Hz Fast IPS Gaming Monitor', ron: 950 }
  ],
  peri: [
    { name: 'None (Use Existing Mouse & Keyboard)', ron: 0 },
    { name: 'Budget Esports Pack (Lightweight Mouse + Mech KB + Pad)', ron: 240 },
    { name: 'Pro Yin-Yang Wireless Mouse + 65% Mechanical KB + Headset', ron: 460 }
  ]
};

const ERAS = [
  { era: '1980s', title: '1981–1989: Birth of Personal Computers', badge: '8-bit & 16-bit', desc: 'IBM PC 5150 (Intel 8088 @ 4.77 MHz), Commodore 64, Amiga 500. Storage used 5.25" & 3.5" floppy disks (360KB–1.44MB) and bulky 10–40MB hard drives. Monitors were monochrome green/amber CRT, CGA (4 colors), and early VGA (640×480). First brick phones: Motorola DynaTAC 8000X (1983).' },
  { era: '1990s', title: '1990–1999: 3D GPUs, Pentium & GSM Phones', badge: '3D Revolution', desc: 'Intel 486, Pentium (1993), Pentium II/III, and AMD Athlon breaking 1 GHz. Dedicated 3D graphics cards arrived with 3dfx Voodoo 1/2 and NVIDIA GeForce 256 (1999). CD-ROMs (650MB), Sound Blaster audio, 15"–17" CRT monitors (85Hz–100Hz), and Nokia 3210 pocket phones.' },
  { era: '2000s', title: '2000–2009: Multi-Core CPUs, LCDs & First Smartphones', badge: 'Dual/Quad Core', desc: 'AMD Athlon 64 (first 64-bit consumer CPUs), Intel Core 2 Duo/Quad, PCIe replacing AGP, NVIDIA GeForce 8800 GTX. DDR & DDR2 RAM (512MB–4GB), SATA HDDs, thin 60Hz LCD flatscreens replacing CRTs, and the first touchscreen smartphones (iPhone 2007, HTC Dream Android 2008).' },
  { era: '2010s', title: '2010–2019: NVMe SSDs, Ryzen Comeback & 144Hz Esports', badge: 'SSD + High-Hz', desc: 'Intel i5-2500K, AMD Ryzen 1000–3000 (2017) bringing 6–16 cores to mainstream budgets, GTX 1060 / 1080 Ti & first RTX 2000 ray-tracing cards. Ultra-fast M.2 NVMe SSDs replaced HDDs for OS boot, and 1080p 144Hz–240Hz monitors became the esports standard.' },
  { era: '2020s', title: '2020–2026+: AI Upscaling, 260Hz–540Hz & Budget Power', badge: 'Modern Era', desc: 'Ryzen 5 5600 / AM5 DDR5 & Intel 12th–14th Gen, RX 6600 / 6700 XT / RTX 4000–5000 with FSR/DLSS Frame Generation. PCIe 4.0/5.0 NVMe SSDs, panoramic dual-chamber glass cases, affordable 240Hz–260Hz Fast IPS monitors, and budget 120Hz 5G smartphones.' }
];

const PREBUILTS = [
  { name: 'Entry Esports Prebuilt (Ryzen 5 5500 + RX 6600 + 16GB Dual-Channel)', ron: 2590, note: 'Verify it uses 2×8GB RAM and a named 550W+ Bronze PSU.' },
  { name: 'Sweet-Spot 1080p/1440p Prebuilt (Ryzen 5 5600 + RTX 4060 + 1TB NVMe)', ron: 3390, note: 'Great plug-and-play option with full 2-year store warranty.' }
];

const PHONES = [
  { name: 'OPPO A6x / Redmi Note Entry (120Hz Display, 5000mAh+, 128GB)', ron: 650, note: 'Best ultra-budget 120Hz daily & Brawl Stars / Sideswipe value.' },
  { name: 'CMF Phone 1 / Moto G84 (120Hz AMOLED/OLED, Dimensity/Snapdragon)', ron: 1050, note: 'Clean software, bright 120Hz screen, strong midrange gaming.' },
  { name: 'POCO X6 Pro / X7 Pro (120Hz AMOLED, Flagship-Tier Dimensity Chip)', ron: 1590, note: 'Unbeatable raw gaming FPS under 1,600 lei.' }
];

const STORES = [
  { name: 'PC Garage', tag: 'Best PC Part Selection', desc: 'Huge component catalog, compatibility filters, trusted RMA warranty in Romania.' },
  { name: 'eMAG', tag: 'Fast Easybox & 30-Day Return', desc: 'Great for cases (1STPLAYER RT5-bk), SSDs, RAM, and easy Genius returns.' },
  { name: 'Altex / Media Galaxy', tag: 'Best for Monitors & Phones', desc: 'Top local deals and fast courier delivery on 240Hz–260Hz monitors and smartphones.' },
  { name: 'Vexio & ForIT', tag: 'Lowest Component Prices', desc: 'Often 30–80 lei cheaper on CPUs, motherboards, and power supplies.' },
  { name: 'Amazon.de / Newegg (Global)', tag: 'International Builders', desc: 'Best global pricing & availability for EUR / USD shoppers.' }
];

const CHECKLIST = [
  'Plug DisplayPort cable into the GPU (bottom horizontal ports), NOT the motherboard!',
  'Open Windows Display Settings -> Advanced display -> switch from 60Hz to 180Hz / 260Hz.',
  'Enter BIOS (Delete/F2 on boot) and enable XMP / DOCP so RAM runs at full 3200/3600MHz.',
  'Install official AMD Adrenalin or NVIDIA GeForce GPU drivers.',
  'Check fan orientation: bottom/side intake, top/rear exhaust for cool temps.',
  'On new Android phones: disable bloatware ads & lock 120Hz refresh rate in Display settings.'
];

function fmt(ron) {
  const r = RATES[cur];
  const val = Math.round(ron * r.mult);
  return cur === 'RON' ? `${val.toLocaleString()} lei` : `${r.sym}${val.toLocaleString()}`;
}

function populateSelects() {
  Object.keys(PARTS).forEach(key => {
    const sel = document.getElementById('p_' + key);
    sel.innerHTML = PARTS[key].map((item, idx) => `<option value="${idx}">${item.name} (${fmt(item.ron)})</option>`).join('');
  });
}

function updateAllPrices() {
  cur = document.getElementById('currencySel').value;
  const savedIdx = {};
  Object.keys(PARTS).forEach(k => savedIdx[k] = document.getElementById('p_' + k).value);
  populateSelects();
  Object.keys(PARTS).forEach(k => document.getElementById('p_' + k).value = savedIdx[k]);
  calcBuild();
  renderDevices();
  renderSavings();
}

function loadPreset(type) {
  const map = {
    sweetspot: { cpu:2, cooler:0, mobo:0, ram:0, gpu:0, ssd:0, psu:0, case:0, fans:1, extra:0, mon:2, peri:1 },
    entry:     { cpu:0, cooler:0, mobo:0, ram:0, gpu:1, ssd:0, psu:0, case:0, fans:0, extra:0, mon:1, peri:0 },
    pro:       { cpu:4, cooler:2, mobo:3, ram:2, gpu:4, ssd:1, psu:2, case:1, fans:2, extra:2, mon:3, peri:2 }
  }[type];
  Object.keys(map).forEach(k => document.getElementById('p_' + k).value = map[k]);
  calcBuild();
  showToast('Loaded preset build!');
}

function calcBuild() {
  const sel = {};
  Object.keys(PARTS).forEach(k => sel[k] = PARTS[k][document.getElementById('p_' + k).value]);

  const pcTotal = sel.cpu.ron + sel.cooler.ron + sel.mobo.ron + sel.ram.ron + sel.gpu.ron + sel.ssd.ron + sel.psu.ron + sel.case.ron + sel.fans.ron + sel.extra.ron;
  const fullTotal = pcTotal + sel.mon.ron + sel.peri.ron;

  document.getElementById('pcTotalText').textContent = fmt(pcTotal);
  document.getElementById('fullTotalText').textContent = fmt(fullTotal);

  const loadW = sel.cpu.w + sel.cooler.w + sel.ram.w + sel.gpu.w + sel.ssd.w + sel.fans.w + 35;
  const pctW = Math.min(100, Math.round((loadW / sel.psu.cap) * 100));
  document.getElementById('wattText').textContent = `${loadW}W / ${sel.psu.cap}W (${pctW}%)`;
  const wBar = document.getElementById('wattBar');
  wBar.style.width = pctW + '%';
  wBar.style.background = pctW > 85 ? 'var(--red)' : 'linear-gradient(90deg, var(--cyan), var(--green))';

  const alerts = [];
  if (sel.cpu.sock !== sel.mobo.sock) alerts.push(`<div class="alert err">❌ Socket Mismatch: ${sel.cpu.sock} CPU will NOT fit in ${sel.mobo.sock} Motherboard!</div>`);
  if (sel.mobo.ddr !== sel.ram.ddr) alerts.push(`<div class="alert err">❌ RAM Mismatch: ${sel.mobo.ddr} Motherboard requires ${sel.mobo.ddr} RAM!</div>`);
  if (sel.ram.bad) alerts.push(`<div class="alert warn">⚠️ Single-Channel RAM hurts gaming FPS by 15–30%. Switch to 2×8GB Dual-Channel!</div>`);
  if (pctW > 85) alerts.push(`<div class="alert warn">⚠️ High PSU Load (${pctW}%). Upgrade to a 650W+ PSU for safe headroom.</div>`);
  if (alerts.length === 0) alerts.push(`<div class="alert ok">✅ 100% Compatible! Socket (${sel.cpu.sock}), ${sel.ram.ddr} Dual-Channel RAM, and ${sel.psu.cap}W PSU headroom verified.</div>`);
  document.getElementById('compatAlerts').innerHTML = alerts.join('');

  const perf = (sel.cpu.score * 0.35) + (sel.gpu.score * 0.65);
  const fps1 = Math.round(perf * 3.8);
  const fps2 = Math.round(perf * 2.4);
  const fps3 = Math.round(perf * 0.95);
  document.getElementById('fps1Text').textContent = `~${fps1} FPS`;
  document.getElementById('fps2Text').textContent = `~${fps2} FPS`;
  document.getElementById('fps3Text').textContent = `~${fps3} FPS`;
  document.getElementById('fps1Bar').style.width = Math.min(100, Math.round(fps1 / 4.2)) + '%';
  document.getElementById('fps2Bar').style.width = Math.min(100, Math.round(fps2 / 2.8)) + '%';
  document.getElementById('fps3Bar').style.width = Math.min(100, Math.round(fps3 / 1.2)) + '%';
}

function copyShoppingList() {
  let lines = ['⚡ TECHFORGE GLOBAL — COMPLETE BUILD LIST ⚡'];
  let total = 0;
  Object.keys(PARTS).forEach(k => {
    const item = PARTS[k][document.getElementById('p_' + k).value];
    if (item.ron > 0 || k === 'cooler' || k === 'fans' || k === 'extra') {
      lines.push(`• ${k.toUpperCase()}: ${item.name} — ${fmt(item.ron)}`);
      total += item.ron;
    }
  });
  lines.push(`TOTAL: ${fmt(total)}`);
  navigator.clipboard.writeText(lines.join('\n'));
  showToast('Shopping list copied to clipboard!');
}

function switchTab(id, btn) {
  document.querySelectorAll('.tab-section').forEach(s => s.classList.remove('active'));
  document.getElementById('tab-' + id).classList.add('active');
  document.querySelectorAll('.nav-tabs button').forEach(b => b.classList.remove('active-tab'));
  btn.classList.add('active-tab');
}

function askPreset(q) {
  document.getElementById('chatInput').value = q;
  sendChat();
}

function sendChat() {
  const inp = document.getElementById('chatInput');
  const q = inp.value.trim();
  if (!q) return;
  const box = document.getElementById('chatBox');
  box.innerHTML += `<div class="msg user">${q}</div>`;
  inp.value = '';

  const low = q.toLowerCase();
  let reply = '';
  if (low.includes('phone') || low.includes('telefon') || low.includes('800')) {
    reply = `📱 Best Budget 120Hz+ Phones:\n• Under 750 lei: OPPO A6x / Redmi Note Entry (120Hz display, 5000mAh+, 128GB) — ~${fmt(650)}\n• ~1,050 lei: CMF Phone 1 / Moto G84 (120Hz OLED) — ~${fmt(1050)}\n• ~1,590 lei: POCO X6 Pro (flagship gaming chip) — ~${fmt(1590)}\nWhere to buy: Altex, eMAG, Flanco.`;
  } else if (low.includes('monitor') || low.includes('240') || low.includes('260')) {
    reply = `🖥️ High-Refresh Gaming Monitor Advice:\n• Sweet-Spot: 23.8" 1080p 240Hz–260Hz Fast IPS (1ms, e.g., Philips Evnia) — ~${fmt(680)}\n• Pro Tip: Always connect with the DisplayPort cable (not HDMI) and switch Windows Display Settings from 60Hz to 260Hz!`;
  } else if (low.includes('olx') || low.includes('used') || low.includes('second')) {
    reply = `🛡️ Safe Used GPU Checklist (OLX):\n1. Always order with "Livrare cu Verificare".\n2. Ask seller for a timestamped video running FurMark + GPU-Z (temps under 78°C, no artifacts).\n3. Best value used GPUs: RX 6600 (~600–700 lei) or RX 5700 XT (~600–650 lei).\n4. NEVER buy used PSUs!`;
  } else if (low.includes('prebuilt') || low.includes('trap') || low.includes('red flag')) {
    reply = `⚠️ Prebuilt PC Traps to Avoid:\n• Single-stick RAM (1×8GB) cuts CPU FPS by up to 25%.\n• Noname "700W" bomb PSUs with zero 80+ certification.\n• Ancient GT 710 / GTX 1050 Ti GPUs marketed as "Gaming PCs".`;
  } else {
    reply = `💻 Best Sweet-Spot Gaming PC (~${fmt(2450)} PC-only):\n• CPU: Ryzen 5 5600 (${fmt(540)})\n• Mobo: B450M / B550M mATX (${fmt(330)})\n• RAM: 16GB (2×8GB) DDR4 3200MHz (${fmt(185)})\n• GPU: Radeon RX 6600 8GB (${fmt(980)})\n• SSD: 500GB NVMe M.2 (${fmt(175)})\n• PSU: MSI MAG A550BN 550W Bronze (${fmt(245)})\n• Case: 1STPLAYER RT5-bk (${fmt(220)})\nDelivers 250–350+ FPS in Minecraft/Valorant/CS2!`;
  }
  setTimeout(() => {
    box.innerHTML += `<div class="msg bot">${reply}</div>`;
    box.scrollTop = box.scrollHeight;
  }, 180);
}

function renderDevices() {
  document.getElementById('prebuiltList').innerHTML = PREBUILTS.map(p =>
    `<div class="stat-box"><strong>${p.name}</strong> — <span style="color:var(--cyan);">${fmt(p.ron)}</span><div style="font-size:0.83rem; color:var(--muted); margin-top:4px;">${p.note}</div></div>`
  ).join('');
  document.getElementById('phoneList').innerHTML = PHONES.map(p =>
    `<div class="stat-box"><strong>${p.name}</strong> — <span style="color:var(--green);">${fmt(p.ron)}</span><div style="font-size:0.83rem; color:var(--muted); margin-top:4px;">${p.note}</div></div>`
  ).join('');
  document.getElementById('storeList').innerHTML = STORES.map(s =>
    `<div class="stat-box"><strong>${s.name}</strong> <span class="tag">${s.tag}</span><div style="font-size:0.83rem; color:var(--muted); margin-top:4px;">${s.desc}</div></div>`
  ).join('');
}

function renderEra(filter, btn) {
  if (btn) {
    document.querySelectorAll('.era-btns button').forEach(b => b.classList.remove('active-tab'));
    btn.classList.add('active-tab');
  }
  const list = filter === 'all' ? ERAS : ERAS.filter(e => e.era === filter);
  document.getElementById('timelineGrid').innerHTML = list.map(e =>
    `<div class="stat-box"><div style="display:flex; justify-content:space-between; margin-bottom:6px;"><strong>${e.title}</strong><span class="tag">${e.badge}</span></div><p style="font-size:0.86rem; color:var(--muted); line-height:1.45;">${e.desc}</p></div>`
  ).join('');
}

let savedRon = Number(localStorage.getItem('tf_saved') || 118);
const TARGET_RON = 2400;
function renderSavings() {
  const pct = Math.min(100, Math.round((savedRon / TARGET_RON) * 100));
  document.getElementById('savedVal').textContent = fmt(savedRon);
  document.getElementById('targetVal').textContent = fmt(TARGET_RON);
  document.getElementById('saveBar').style.width = pct + '%';
  const rem = Math.max(0, TARGET_RON - savedRon);
  document.getElementById('remainText').textContent = `Progress: ${pct}% · Remaining: ${fmt(rem)}`;
}
function addSavings() {
  const v = Number(document.getElementById('addCashInput').value);
  if (v > 0) {
    savedRon += v;
    localStorage.setItem('tf_saved', savedRon);
    document.getElementById('addCashInput').value = '';
    renderSavings();
    showToast('Savings updated!');
  }
}
function resetSavings() {
  savedRon = 118;
  localStorage.setItem('tf_saved', 118);
  renderSavings();
  showToast('Reset to 118 lei');
}

function renderChecklist() {
  document.getElementById('checklistBox').innerHTML = CHECKLIST.map((c, i) =>
    `<label style="display:flex; gap:8px; align-items:flex-start; cursor:pointer;"><input type="checkbox" onchange="showToast('Step checked!')"><span>${c}</span></label>`
  ).join('');
}

function toggleLang() {
  lang = lang === 'EN' ? 'RO' : 'EN';
  document.getElementById('heroTitle').textContent = lang === 'EN'
    ? 'Build Smarter. Know Every Piece of Tech.'
    : 'Construiește Inteligent. Cunoaște Fiecare Piesă Tech.';
  document.getElementById('heroSub').textContent = lang === 'EN'
    ? 'Complete 12-Part PC + Monitor Builder, Smart Tech AI Advisor, Prebuilt Red-Flag Analyzer, Best Value 120Hz+ Phones, and 1981–2026+ Hardware Evolution.'
    : 'Configurator PC + Monitor din 12 Piese, Asistent AI Tech, Analizor PC-uri Prebuilt, Telefoane 120Hz+ și Evoluția Hardware 1981–2026+.';
  showToast('Language: ' + lang);
}

function showToast(msg) {
  const t = document.getElementById('toast');
  t.textContent = msg;
  t.style.display = 'block';
  clearTimeout(window._t);
  window._t = setTimeout(() => t.style.display = 'none', 2200);
}

populateSelects();
loadPreset('sweetspot');
renderDevices();
renderEra('all');
renderSavings();
renderChecklist();
</script>
</body>
</html>
