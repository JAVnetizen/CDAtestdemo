<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover">
<meta name="mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
<meta name="apple-mobile-web-app-title" content="FacilitiesIQ">
<meta name="theme-color" content="#0d1b3e">
<title>FacilitiesIQ v3 — CDA System Analyzer</title>
<style>
*{box-sizing:border-box;margin:0;padding:0}
body{font-family:'Segoe UI',Arial,sans-serif;background:#0f1117;color:#e0e0e0;height:100vh;display:flex;flex-direction:column;overflow:hidden}

/* ── Top bar ── */
.topbar{background:#131720;border-bottom:1px solid #2d3147;display:flex;align-items:center;height:48px;padding:0 16px;flex-shrink:0;gap:12px}
.topbar-logo{font-size:14px;font-weight:700;color:#7c8cf8;letter-spacing:0.04em;white-space:nowrap}
.topbar-version{font-size:10px;color:#4b5563;background:#1e2240;padding:2px 7px;border-radius:10px}
.site-tabs-wrap{display:flex;align-items:center;gap:0;flex:1;overflow-x:auto;min-width:0}
.site-tabs-wrap::-webkit-scrollbar{height:3px}.site-tabs-wrap::-webkit-scrollbar-thumb{background:#2d3147}
.site-tab{display:flex;align-items:center;gap:6px;padding:0 14px;height:48px;font-size:12.5px;cursor:pointer;color:#6b7280;border-bottom:2px solid transparent;white-space:nowrap;flex-shrink:0;transition:all 0.15s}
.site-tab:hover{color:#e0e0e0;background:#1a1d27}
.site-tab.active{color:#7c8cf8;border-bottom-color:#7c8cf8;background:#1a1d27}
.site-tab-name{outline:none;background:transparent;border:none;color:inherit;font:inherit;width:120px;cursor:pointer}
.site-tab.active .site-tab-name{cursor:text}
.site-tab-del{color:#4b5563;background:none;border:none;cursor:pointer;font-size:13px;padding:1px 3px;border-radius:3px;line-height:1}
.site-tab-del:hover{color:#ef4444;background:#2d1a1a}
.add-site-btn{padding:5px 12px;background:#20243a;border:1px dashed #3d4163;border-radius:5px;color:#7c8cf8;font-size:12px;cursor:pointer;white-space:nowrap;flex-shrink:0}
.add-site-btn:hover{background:#262b45}
.run-all-btn{padding:6px 16px;background:#4f46e5;border:none;border-radius:6px;color:white;font-size:12px;font-weight:600;cursor:pointer;white-space:nowrap;flex-shrink:0}
.run-all-btn:hover{background:#4338ca}

/* ── App layout ── */
.app{display:flex;flex:1;overflow:hidden}
.sidebar{width:200px;background:#1a1d27;border-right:1px solid #2d3147;display:flex;flex-direction:column;flex-shrink:0;overflow-y:auto}
.nav-section{padding:12px 14px 4px;font-size:9.5px;font-weight:700;color:#4b5563;letter-spacing:0.08em;text-transform:uppercase}
.nav-item{display:flex;align-items:center;gap:8px;padding:9px 14px;cursor:pointer;font-size:13px;color:#9ca3af;transition:all 0.15s;border-left:3px solid transparent}
.nav-item:hover{background:#20243a;color:#e0e0e0}
.nav-item.active{background:#1e2240;color:#7c8cf8;border-left-color:#7c8cf8}
.sidebar-footer{margin-top:auto;padding:12px 14px;border-top:1px solid #2d3147}
.run-btn{width:100%;padding:9px;background:#4f46e5;color:white;border:none;border-radius:6px;font-size:13px;font-weight:600;cursor:pointer}
.run-btn:hover{background:#4338ca}

/* ── Main ── */
.main{flex:1;overflow-y:auto;padding:22px 28px}
.page{display:none}.page.active{display:block}
.page-title{font-size:20px;font-weight:700;color:#f0f0f0;margin-bottom:3px}
.page-sub{font-size:12.5px;color:#6b7280;margin-bottom:20px}

/* ── Cards ── */
.card{background:#1a1d27;border:1px solid #2d3147;border-radius:10px;padding:16px 18px;margin-bottom:14px}
.card-title{font-size:11.5px;font-weight:700;color:#7c8cf8;text-transform:uppercase;letter-spacing:0.06em;margin-bottom:12px}
.grid-2{display:grid;grid-template-columns:1fr 1fr;gap:11px}
.grid-3{display:grid;grid-template-columns:1fr 1fr 1fr;gap:11px}

/* ── Fields ── */
.field{display:flex;flex-direction:column;gap:3px}
.field label{font-size:10.5px;color:#9ca3af;font-weight:600;letter-spacing:0.03em}
.field input,.field select{background:#0f1117;border:1px solid #2d3147;border-radius:5px;padding:6px 9px;color:#e0e0e0;font-size:12.5px}
.field input:focus,.field select:focus{outline:none;border-color:#4f46e5}
.field .hint{font-size:10px;color:#6b7280;margin-top:1px}

/* ── Tables ── */
.load-table{width:100%;border-collapse:collapse;font-size:12px}
.load-table th{text-align:left;padding:6px 8px;font-size:10px;color:#6b7280;font-weight:700;text-transform:uppercase;letter-spacing:0.05em;border-bottom:1px solid #2d3147}
.load-table td{padding:5px 8px;border-bottom:1px solid #1e2130;vertical-align:middle}
.load-table tr:last-child td{border-bottom:none}
.load-table input,.load-table select{background:#0f1117;border:1px solid #2d3147;border-radius:4px;padding:4px 7px;color:#e0e0e0;font-size:12px;width:100%}
.add-row-btn{margin-top:8px;padding:5px 12px;background:#20243a;border:1px dashed #3d4163;border-radius:5px;color:#7c8cf8;font-size:12px;cursor:pointer}
.add-row-btn:hover{background:#262b45}
.del-btn{background:none;border:none;color:#4b5563;cursor:pointer;font-size:13px;padding:2px 5px;border-radius:3px}
.del-btn:hover{color:#ef4444;background:#2d1a1a}

/* ── Results ── */
.results-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:11px;margin-bottom:14px}
.result-card{background:#0f1117;border:1px solid #2d3147;border-radius:7px;padding:11px 13px}
.result-label{font-size:10px;color:#6b7280;font-weight:700;text-transform:uppercase;letter-spacing:0.05em;margin-bottom:4px}
.result-value{font-size:20px;font-weight:700;color:#f0f0f0}
.result-unit{font-size:11px;color:#6b7280;margin-left:2px;font-weight:400}
.result-note{font-size:10.5px;color:#9ca3af;margin-top:3px}

/* ── Badges & alerts ── */
.badge{display:inline-flex;align-items:center;gap:4px;padding:2px 8px;border-radius:20px;font-size:11px;font-weight:700}
.badge.ok{background:#052e16;color:#4ade80;border:1px solid #166534}
.badge.warn{background:#2d1f00;color:#fbbf24;border:1px solid #854d0e}
.badge.crit{background:#2d0a0a;color:#f87171;border:1px solid #991b1b}
.badge.info{background:#0c1a3a;color:#60a5fa;border:1px solid #1e3a6e}
.alert{display:flex;gap:10px;padding:10px 12px;border-radius:7px;margin-bottom:8px;font-size:12px;line-height:1.5}
.alert.ok{background:#052e16;border:1px solid #166534;color:#86efac}
.alert.warn{background:#1c1200;border:1px solid #854d0e;color:#fde68a}
.alert.crit{background:#1a0505;border:1px solid #991b1b;color:#fca5a5}
.alert.info{background:#0c1a3a;border:1px solid #1e3a6e;color:#93c5fd}
.alert-icon{font-size:14px;flex-shrink:0;margin-top:1px}

/* ── Gauge ── */
.gauge-wrap{margin-top:6px}
.gauge-label{display:flex;justify-content:space-between;font-size:10px;color:#6b7280;margin-bottom:3px}
.gauge-bar{height:5px;background:#2d3147;border-radius:3px;overflow:hidden}
.gauge-fill{height:100%;border-radius:3px;transition:width 0.4s}
.gauge-fill.ok{background:#4ade80}.gauge-fill.warn{background:#fbbf24}.gauge-fill.crit{background:#f87171}

/* ── Summary specific ── */
.summary-toggle{display:flex;gap:2px;background:#1a1d27;border:1px solid #2d3147;border-radius:7px;padding:3px;margin-bottom:18px;width:fit-content}
.summary-tab{padding:6px 18px;border-radius:5px;font-size:13px;cursor:pointer;color:#6b7280;transition:all 0.15s}
.summary-tab.active{background:#2d3560;color:#a5b4fc;font-weight:600}
.summary-tab:hover:not(.active){color:#e0e0e0}
.all-sites-grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(300px,1fr));gap:14px;margin-bottom:18px}
.site-summary-card{background:#1a1d27;border:1px solid #2d3147;border-radius:10px;padding:15px 17px}
.site-summary-header{display:flex;justify-content:space-between;align-items:center;margin-bottom:11px}
.site-summary-name{font-size:14px;font-weight:700;color:#f0f0f0}
.site-summary-loc{font-size:10.5px;color:#6b7280;margin-top:1px}
.sys-row{display:flex;justify-content:space-between;align-items:center;font-size:12px;padding:5px 8px;border-radius:4px;background:#0f1117;margin-bottom:4px}
.sys-row-label{color:#9ca3af}
.sys-row-val{font-weight:600}

/* Site focus */
.focus-selector{display:flex;align-items:center;gap:10px;margin-bottom:18px;padding:10px 14px;background:#1a1d27;border:1px solid #2d3147;border-radius:8px}
.focus-selector label{font-size:11px;color:#6b7280;font-weight:700;text-transform:uppercase}
.focus-selector select{background:#0f1117;border:1px solid #2d3147;border-radius:5px;padding:5px 9px;color:#e0e0e0;font-size:13px;font-weight:600}
.focus-sys-grid{display:grid;grid-template-columns:1fr 1fr;gap:14px;margin-bottom:14px}
.focus-sys-card{background:#1a1d27;border:1px solid #2d3147;border-radius:10px;padding:15px 17px}
.focus-sys-title{font-size:12px;font-weight:700;color:#7c8cf8;text-transform:uppercase;letter-spacing:0.05em;margin-bottom:10px}

/* Pipe table */
.pipe-result-table{width:100%;border-collapse:collapse;font-size:12px}
.pipe-result-table th{text-align:center;padding:7px 9px;font-size:10px;color:#6b7280;font-weight:700;text-transform:uppercase;border-bottom:1px solid #2d3147;background:#0f1117}
.pipe-result-table td{padding:7px 9px;border-bottom:1px solid #1e2130;text-align:center}
.pipe-result-table tr.rec td{background:#0d2010}
.pipe-result-table tr.over td{color:#6b7280}
.pipe-result-table tr.fail td{color:#7b3535}
.tag-rec{background:#166534;color:#4ade80;font-size:10px;font-weight:700;padding:1px 6px;border-radius:3px}
.tag-over{color:#4b5563;font-size:11px}
.tag-fail{background:#991b1b;color:#fca5a5;font-size:10px;font-weight:700;padding:1px 6px;border-radius:3px}
.pipe-name-bold{font-weight:700;color:#f0f0f0}

/* No-data placeholder */
.no-data{text-align:center;padding:40px 20px;color:#4b5563;font-size:13px}

/* ── Bottom nav (mobile only) ── */
.bottom-nav{display:none;background:#131720;border-top:1px solid #2d3147;height:58px;padding-bottom:env(safe-area-inset-bottom);flex-shrink:0}
.bottom-nav-inner{display:flex;height:58px}
.bnav-item{flex:1;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:2px;cursor:pointer;color:#6b7280;font-size:9.5px;font-weight:600;letter-spacing:0.02em;padding:6px 2px;border:none;background:none;transition:color 0.15s;-webkit-tap-highlight-color:transparent}
.bnav-item.active{color:#7c8cf8}
.bnav-item .bnav-icon{font-size:17px;line-height:1}
.bnav-item .bnav-label{line-height:1;text-align:center}
.bnav-more-panel{display:none;position:fixed;bottom:58px;left:0;right:0;background:#1a1d27;border-top:1px solid #2d3147;padding:12px;z-index:100;grid-template-columns:repeat(3,1fr);gap:8px}
.bnav-more-panel.open{display:grid}
.bnav-more-item{padding:12px 8px;background:#0f1117;border:1px solid #2d3147;border-radius:8px;color:#9ca3af;font-size:12px;text-align:center;cursor:pointer}
.bnav-more-item.active{color:#7c8cf8;border-color:#4f46e5}

/* ── Mobile top bar condensed ── */
@media (max-width:768px){
  body{overflow:auto}
  .topbar{padding:0 10px;height:48px;gap:6px}
  .topbar-logo{font-size:13px}
  .topbar-version{display:none}
  .run-all-btn{padding:5px 11px;font-size:12px}
  .add-site-btn{padding:4px 9px;font-size:11px}
  .site-tabs-wrap{max-width:calc(100vw - 180px)}
  .site-tab{padding:0 10px;font-size:12px}
  .site-tab-name{width:90px}

  /* Hide desktop sidebar, show bottom nav */
  .sidebar{display:none}
  .bottom-nav{display:flex;flex-direction:column}
  .app{flex-direction:column;overflow:visible;height:auto}
  .main{padding:14px 14px;overflow:visible}

  /* Make grids single-column on small screens */
  .grid-2,.grid-3,.results-grid,.focus-sys-grid,.all-sites-grid{grid-template-columns:1fr !important}

  /* Touch-friendly rows */
  .load-table td,.load-table th{padding:8px 6px}
  .load-table input,.load-table select{padding:7px 6px;font-size:13px}
  .input-row{padding:10px 0}
  .add-row-btn,.run-btn,.run-all-btn{min-height:42px}
  .del-btn{padding:6px 10px;font-size:16px}

  /* Card spacing */
  .card{padding:14px 14px}
  .result-card{padding:12px 13px}
  .result-value{font-size:18px}

  /* Site summary cards full width */
  .site-summary-card{padding:14px}

  /* Page title */
  .page-title{font-size:17px}
  .page-sub{font-size:12px}
}
@media (max-width:480px){
  .topbar-logo{font-size:12px}
  .main{padding:12px 10px}
}
</style>
</head>
<body>

<!-- ── Top bar with site tabs ── -->
<div class="topbar">
  <div class="topbar-logo">⚙ FacilitiesIQ</div>
  <div class="topbar-version">v3</div>
  <div class="site-tabs-wrap" id="siteTabs"></div>
  <button class="add-site-btn" onclick="addSite()">+ Add Site</button>
  <button class="run-all-btn" onclick="runCurrentSite()">▶ Run Analysis</button>
</div>

<!-- ── App body ── -->
<div class="app">
  <div class="sidebar">
    <div class="nav-section">Analysis</div>
    <div class="nav-item active" data-page="summary" onclick="showPage(this)">📊 Summary</div>
    <div class="nav-section">CDA Systems</div>
    <div class="nav-item" data-page="cda" onclick="showPage(this)">💨 CDA Demand</div>
    <div class="nav-item" data-page="dryer" onclick="showPage(this)">💧 Dryer Sizing</div>
    <div class="nav-item" data-page="compressor" onclick="showPage(this)">🔩 Compressor</div>
    <div class="nav-item" data-page="receiver" onclick="showPage(this)">🛢 Air Receiver</div>
    <div class="nav-section">Tools</div>
    <div class="nav-item" data-page="pipe" onclick="showPage(this)">📐 Pipe Sizing</div>
    <div class="nav-item" data-page="report" onclick="showPage(this)">📄 Report</div>
    <div class="sidebar-footer">
      <button class="run-btn" onclick="runCurrentSite()">▶ Analyze This Site</button>
    </div>
  </div>

  <div class="main">

    <!-- SUMMARY -->
    <div id="page-summary" class="page active">
      <div class="page-title">System Summary</div>
      <div class="page-sub">All-sites overview and single-site deep dive</div>
      <div class="summary-toggle">
        <div class="summary-tab active" id="tab-allsites" onclick="switchSummary('all')">All Sites</div>
        <div class="summary-tab" id="tab-focus" onclick="switchSummary('focus')">Site Focus</div>
      </div>
      <div id="summary-all"></div>
      <div id="summary-focus" style="display:none"></div>
    </div>

    <!-- CDA -->
    <div id="page-cda" class="page">
      <div class="page-title">CDA Demand Analysis</div>
      <div class="page-sub" id="cda-site-label">Aggregate equipment loads for active site</div>
      <div class="card">
        <div class="card-title">Equipment Demand Loads</div>
        <table class="load-table">
          <thead><tr><th style="width:36%">Equipment / Tool</th><th style="width:17%">Flow (SCFM)</th><th style="width:17%">Pressure (PSI)</th><th style="width:13%">Qty</th><th></th></tr></thead>
          <tbody id="cda-load-rows"></tbody>
        </table>
        <button class="add-row-btn" onclick="addCdaRow()">+ Add Equipment</button>
      </div>
      <div class="card">
        <div class="card-title">System Parameters</div>
        <div class="grid-3">
          <div class="field"><label>Demand Diversity Factor</label><input type="number" id="cda-diversity" step="0.05" min="0.5" max="1"><div class="hint">Cleanroom: 0.80–0.90</div></div>
          <div class="field"><label>Safety Margin (%)</label><input type="number" id="cda-margin" min="10" max="60"><div class="hint">Recommend ≥25%</div></div>
          <div class="field"><label>Supply Pressure (PSIG)</label><input type="number" id="cda-supply-psi"></div>
          <div class="field"><label>Max Allowable Pressure Drop (PSI)</label><input type="number" id="cda-pdrop"></div>
          <div class="field"><label>Required Dew Point (°F PDP)</label><input type="number" id="cda-dewpoint"><div class="hint">Semiconductor: −40°F</div></div>
          <div class="field"><label>Application</label>
            <select id="cda-app">
              <option value="semiconductor">Semiconductor / Cleanroom</option>
              <option value="general">General Manufacturing</option>
              <option value="medical">Medical</option>
            </select>
          </div>
        </div>
      </div>
      <div class="card" id="cda-results-card" style="display:none">
        <div class="card-title">CDA Results</div>
        <div class="results-grid" id="cda-results-grid"></div>
        <div id="cda-alerts"></div>
      </div>
    </div>

    <!-- DRYER -->
    <div id="page-dryer" class="page">
      <div class="page-title">Dryer Sizing</div>
      <div class="page-sub" id="dryer-site-label">Desiccant dryer validation — water ingress risk check</div>
      <div class="alert warn"><span class="alert-icon">⚠</span><div>Dryer rated capacity must be ≥ compressor output at all times. Undersized = moisture in CDA = production stoppage.</div></div>
      <div class="card">
        <div class="card-title">Installed Dryer Units</div>
        <table class="load-table">
          <thead><tr><th style="width:18%">Asset ID</th><th style="width:28%">Description</th><th style="width:16%">Rated SCFM</th><th style="width:18%">Type</th><th style="width:10%">Status</th><th></th></tr></thead>
          <tbody id="dryer-rows"></tbody>
        </table>
        <button class="add-row-btn" onclick="addDryerRow()">+ Add Dryer</button>
      </div>
      <div class="card">
        <div class="card-title">Operating Conditions</div>
        <div class="grid-3">
          <div class="field"><label>Inlet Air Temp (°F)</label><input type="number" id="dryer-inlet-temp"><div class="hint">After aftercooler — target ≤100°F</div></div>
          <div class="field"><label>Inlet Pressure (PSIG)</label><input type="number" id="dryer-inlet-psi"></div>
          <div class="field"><label>Purge Loss (%) — Heatless</label><input type="number" id="dryer-purge" min="0" max="40"></div>
          <div class="field"><label>Compressor Output (SCFM)</label><input type="number" id="dryer-comp-cfm"><div class="hint">Auto-filled after compressor analysis</div></div>
          <div class="field"><label>Required Dew Point (°F)</label><input type="number" id="dryer-required-dp"></div>
          <div class="field"><label>Redundancy Strategy</label>
            <select id="dryer-strategy">
              <option value="all_active">All active simultaneously</option>
              <option value="primary_only">Primary carries full load</option>
              <option value="shared">Load shared across active</option>
            </select>
          </div>
        </div>
      </div>
      <div class="card" id="dryer-results-card" style="display:none">
        <div class="card-title">Dryer Results</div>
        <div class="results-grid" id="dryer-results-grid"></div>
        <div id="dryer-alerts"></div>
      </div>
    </div>

    <!-- COMPRESSOR -->
    <div id="page-compressor" class="page">
      <div class="page-title">Compressor Sizing</div>
      <div class="page-sub" id="comp-site-label">Active compressor inventory and capacity check</div>
      <div class="card">
        <div class="card-title">Installed Compressors</div>
        <table class="load-table">
          <thead><tr><th style="width:13%">Asset ID</th><th style="width:24%">Description</th><th style="width:13%">Output (SCFM)</th><th style="width:13%">Pressure (PSIG)</th><th style="width:18%">Type</th><th style="width:10%">Status</th><th></th></tr></thead>
          <tbody id="comp-rows"></tbody>
        </table>
        <button class="add-row-btn" onclick="addCompRow()">+ Add Compressor</button>
      </div>
      <div class="card">
        <div class="card-title">Operating Parameters</div>
        <div class="grid-3">
          <div class="field"><label>Peak CDA Demand (SCFM)</label><input type="number" id="comp-demand"><div class="hint">Auto-filled from CDA analysis</div></div>
          <div class="field"><label>Altitude (ft ASL)</label><input type="number" id="comp-altitude"><div class="hint">Derate ~3% per 1,000 ft</div></div>
          <div class="field"><label>Ambient Temp (°F)</label><input type="number" id="comp-ambient"></div>
          <div class="field"><label>Redundancy Required</label>
            <select id="comp-redundancy">
              <option value="none">None (N)</option>
              <option value="n1">N+1 (one standby)</option>
              <option value="n2">N+2 (two standby)</option>
            </select>
          </div>
          <div class="field"><label>Oil-Free Required</label>
            <select id="comp-oilfree"><option value="yes">Yes (semiconductor)</option><option value="no">No</option></select>
          </div>
          <div class="field"><label>Min Supply Pressure (PSIG)</label><input type="number" id="comp-min-psi"></div>
        </div>
      </div>
      <div class="card" id="comp-results-card" style="display:none">
        <div class="card-title">Compressor Results</div>
        <div class="results-grid" id="comp-results-grid"></div>
        <div id="comp-alerts"></div>
      </div>
    </div>

    <!-- RECEIVER -->
    <div id="page-receiver" class="page">
      <div class="page-title">Air Receiver Sizing</div>
      <div class="page-sub" id="recv-site-label">Buffer storage against demand spikes</div>
      <div class="card">
        <div class="card-title">Receiver Parameters</div>
        <div class="grid-3">
          <div class="field"><label>Peak Demand (SCFM)</label><input type="number" id="recv-demand"></div>
          <div class="field"><label>Compressor Output (SCFM)</label><input type="number" id="recv-comp-cfm"></div>
          <div class="field"><label>Max System Pressure (PSIG)</label><input type="number" id="recv-pmax"></div>
          <div class="field"><label>Min Acceptable Pressure (PSIG)</label><input type="number" id="recv-pmin"></div>
          <div class="field"><label>Min Cycle Time (min)</label><input type="number" id="recv-cycle" step="0.5"></div>
          <div class="field"><label>Existing Receiver Volume (gal)</label><input type="number" id="recv-existing"><div class="hint">0 if none installed</div></div>
        </div>
      </div>
      <div class="card" id="recv-results-card" style="display:none">
        <div class="card-title">Receiver Results</div>
        <div class="results-grid" id="recv-results-grid"></div>
        <div id="recv-alerts"></div>
      </div>
    </div>

    <!-- PIPE -->
    <div id="page-pipe" class="page">
      <div class="page-title">Pipe Sizing Calculator</div>
      <div class="page-sub">Pressure drop and velocity — 1/2" through 4" Schedule 40</div>
      <div class="card">
        <div class="card-title">Pipe Run Parameters</div>
        <div class="grid-3">
          <div class="field"><label>Flow Rate (SCFM)</label><input type="number" id="pipe-flow" value="200" oninput="calcPipe()"></div>
          <div class="field"><label>Inlet Pressure (PSIG)</label><input type="number" id="pipe-psi" value="100" oninput="calcPipe()"></div>
          <div class="field"><label>Pipe Run Length (ft)</label><input type="number" id="pipe-length" value="200" oninput="calcPipe()"><div class="hint">Include equivalent length for fittings (+20–40%)</div></div>
          <div class="field"><label>Max Allowable Pressure Drop (PSI)</label><input type="number" id="pipe-dp-max" value="5" step="0.1" oninput="calcPipe()"></div>
          <div class="field"><label>Pipe Material</label>
            <select id="pipe-material" onchange="calcPipe()">
              <option value="1.0">Stainless Steel / Aluminum (electropolished)</option>
              <option value="0.95">Copper</option>
              <option value="0.85">Carbon Steel (Schedule 40)</option>
              <option value="0.80">Galvanized Steel</option>
            </select>
          </div>
          <div class="field"><label>Max Velocity (ft/min)</label><input type="number" id="pipe-vel-max" value="1500" oninput="calcPipe()"><div class="hint">CDA headers: ≤1,500 recommended</div></div>
        </div>
      </div>
      <div class="card">
        <div class="card-title">Size Comparison — All Sizes</div>
        <table class="pipe-result-table">
          <thead><tr><th>Nominal</th><th>ID (in)</th><th>Velocity (ft/min)</th><th>Press. Drop (PSI)</th><th>ΔP per 100 ft</th><th>Result</th></tr></thead>
          <tbody id="pipe-tbody"></tbody>
        </table>
      </div>
      <div class="card"><div class="card-title">Recommendation</div><div id="pipe-rec"></div></div>
    </div>

    <!-- REPORT -->
    <div id="page-report" class="page">
      <div class="page-title">Engineering Report</div>
      <div class="page-sub">Printable sizing summary across all analyzed sites</div>
      <div id="report-content"><div class="alert info"><span class="alert-icon">ℹ</span><div>Run analysis on one or more sites to generate the report.</div></div></div>
      <button onclick="window.print()" style="margin-top:12px;padding:8px 18px;background:#4f46e5;border:none;border-radius:6px;color:white;font-size:13px;font-weight:600;cursor:pointer">Print / Save PDF</button>
    </div>

  </div>
</div>

<!-- Bottom nav (mobile) -->
<div class="bottom-nav" id="bottomNav">
  <!-- More panel (slides up) -->
  <div class="bnav-more-panel" id="bnavMorePanel">
    <div class="bnav-more-item" data-page="receiver" onclick="bnavGo(this)"><div style="font-size:18px">🛢</div>Receiver</div>
    <div class="bnav-more-item" data-page="pipe"     onclick="bnavGo(this)"><div style="font-size:18px">📐</div>Pipe</div>
    <div class="bnav-more-item" data-page="report"   onclick="bnavGo(this)"><div style="font-size:18px">📄</div>Report</div>
  </div>
  <div class="bottom-nav-inner">
    <button class="bnav-item active" data-page="summary"    onclick="bnavGo(this)"><span class="bnav-icon">📊</span><span class="bnav-label">Summary</span></button>
    <button class="bnav-item"        data-page="cda"        onclick="bnavGo(this)"><span class="bnav-icon">💨</span><span class="bnav-label">CDA</span></button>
    <button class="bnav-item"        data-page="dryer"      onclick="bnavGo(this)"><span class="bnav-icon">💧</span><span class="bnav-label">Dryer</span></button>
    <button class="bnav-item"        data-page="compressor" onclick="bnavGo(this)"><span class="bnav-icon">🔩</span><span class="bnav-label">Compress.</span></button>
    <button class="bnav-item"        data-page="__more"     onclick="toggleMore(this)"><span class="bnav-icon">⋯</span><span class="bnav-label">More</span></button>
  </div>
</div>

<script>
// ════════════════════════════════════════════════════════════════════
// STATE
// ════════════════════════════════════════════════════════════════════
let activeSite = null;

const SITES = {}; // keyed by siteId

function newSiteData(name, loc) {
  return {
    name, loc,
    // CDA
    cdaLoads: [
      { name:'Process tools', cfm:30, psi:90, qty:6 },
      { name:'Pneumatic actuators', cfm:12, psi:80, qty:8 },
    ],
    cdaDiversity:0.85, cdaMargin:25, cdaSupplyPsi:100, cdaPdrop:5, cdaDewpoint:-40, cdaApp:'semiconductor',
    // Dryer
    dryerUnits: [],
    dryerInletTemp:100, dryerInletPsi:100, dryerPurge:15, dryerCompCfm:0, dryerRequiredDp:-40, dryerStrategy:'primary_only',
    // Compressor
    compressors: [],
    compDemand:0, compAltitude:0, compAmbient:95, compRedundancy:'n1', compOilFree:'yes', compMinPsi:90,
    // Receiver
    recvDemand:0, recvCompCfm:0, recvPmax:125, recvPmin:90, recvCycle:5, recvExisting:0,
    // Results
    results: null
  };
}

// ── Site data builders — all NBP buildings ────────────────────────
// Note: SCFM figures are based on Atlas Copco published specifications.
// Powerex IVS-015 = 15HP oil-free reciprocating. Mark fields as estimates
// where no nameplate data was available from the asset list.

function B887BasementData() {
  // NBP-00334 ZT200, NBP-00340 ZT110, NBP-00342 ZR3C
  // NBP-00373 ZT110 Dryer (CD350), NBP-00374 ZR3 Dryer (CD350)
  // + legacy AD-1200CDA / OPC200 / OPC125
  const d = newSiteData('B887 Basement', 'Newbury Park — 887 Main Floor');
  d.cdaLoads = [
    { name:'Semiconductor process tools', cfm:30, psi:90, qty:8 },
    { name:'Pneumatic actuators / robots', cfm:12, psi:80, qty:10 },
    { name:'Air knives / blow-off nozzles', cfm:20, psi:60, qty:4 },
    { name:'Cleanroom HVAC pressurization', cfm:45, psi:70, qty:3 },
  ];
  d.cdaDiversity=0.85; d.cdaMargin=25; d.cdaSupplyPsi=100; d.cdaDewpoint=-40; d.cdaPdrop=5;
  d.dryerUnits = [
    { id:'AD-1200CDA',       desc:'CDA Dryer - Primary (Pneumatic Products)',    rated:1200, type:'desiccant_heatless', status:'active'  },
    { id:'NBP-00373 CD350',  desc:'ZT110 Dryer - Atlas Copco CD350',             rated:350,  type:'refrigerated',       status:'standby' },
    { id:'NBP-00374 CD350',  desc:'ZR3 Dryer - Atlas Copco CD350',               rated:350,  type:'refrigerated',       status:'standby' },
    { id:'AD-OPC200',        desc:'CDA Dryer - Secondary (Pneumatic Products)',  rated:200,  type:'desiccant_heatless', status:'standby' },
    { id:'AD-OPC125',        desc:'CDA Dryer - Secondary (Pneumatic Products)',  rated:125,  type:'desiccant_heatless', status:'standby' },
  ];
  d.dryerInletTemp=100; d.dryerInletPsi=100; d.dryerPurge=15; d.dryerRequiredDp=-40;
  d.compressors = [
    { id:'NBP-00334 ZT200', desc:'ZT200 - Primary (Atlas Copco)',   cfm:800, psi:125, type:'Oil-free rotary screw', status:'active'  },
    { id:'NBP-00340 ZT110', desc:'ZT110 - Secondary (Atlas Copco)', cfm:440, psi:125, type:'Oil-free rotary screw', status:'active'  },
    { id:'NBP-00342 ZR3C',  desc:'ZR3C - Standby (Atlas Copco)',    cfm:160, psi:125, type:'Oil-free rotary screw', status:'standby' },
    { id:'NBP-00287 LE7N',  desc:'LE7N - Small (Atlas Copco)',      cfm:28,  psi:100, type:'Oil-free rotary screw', status:'standby' },
  ];
  d.compAltitude=820; d.compAmbient=95; d.compRedundancy='n1'; d.compMinPsi=90;
  // Receivers: NBP-00283, 00316, 00337, 00341, 00372 (multiple — aggregate unknown, enter 0)
  d.recvPmax=125; d.recvPmin=90; d.recvCycle=5; d.recvExisting=0;
  return d;
}

function B887CentralPlantData() {
  // NBP-00228 ZT250 VSD, NBP-00229 BD+700 dryer
  // NBP-00225/226/230 receivers
  const d = newSiteData('B887 Central Plant', 'Newbury Park — 887 External / Roof');
  d.cdaLoads = [
    { name:'Central distribution header load', cfm:600, psi:100, qty:1 },
    { name:'Process tool feed (estimate)', cfm:50, psi:90, qty:5 },
  ];
  d.cdaDiversity=0.90; d.cdaMargin=25; d.cdaSupplyPsi=110; d.cdaDewpoint=-40; d.cdaPdrop=5;
  d.dryerUnits = [
    { id:'NBP-00229 BD+700', desc:'ZT250 Dryer - Atlas Copco BD+700 ZP (100F)', rated:700, type:'desiccant_heatless', status:'active' },
  ];
  d.dryerInletTemp=100; d.dryerInletPsi=110; d.dryerPurge=15; d.dryerRequiredDp=-40;
  d.compressors = [
    { id:'NBP-00228 ZT250VSD', desc:'ZT 250 VSD - Primary (Atlas Copco)', cfm:960, psi:125, type:'Oil-free rotary screw', status:'active' },
  ];
  d.compAltitude=820; d.compAmbient=100; d.compRedundancy='none'; d.compMinPsi=90;
  // Receivers: A, B, ZT250 units — Samuel Pressure Vessel (volumes unknown)
  d.recvPmax=125; d.recvPmin=90; d.recvCycle=5; d.recvExisting=0;
  return d;
}

function B885Cage1Data() {
  // NBP-00011 Powerex IVS015141, NBP-00012 ZT15 FF
  // NBP-00009 Atlas Copco CD R5-40 dryer
  // NBP-00010, NBP-00014 receivers
  const d = newSiteData('B885 Cage 1', 'Newbury Park — 885 External Compressor Cage 1');
  d.cdaLoads = [
    { name:'Building 885 process tools (estimate)', cfm:15, psi:90, qty:4 },
    { name:'Pneumatic tools / actuators (estimate)', cfm:8, psi:80, qty:3 },
  ];
  d.cdaDiversity=0.85; d.cdaMargin=25; d.cdaSupplyPsi=100; d.cdaDewpoint=38; d.cdaPdrop=5;
  d.cdaApp='general';
  d.dryerUnits = [
    { id:'NBP-00009 CD R5-40', desc:'Air Dryer 1 - Atlas Copco CD R5-40 (115V)', rated:40, type:'refrigerated', status:'active' },
  ];
  d.dryerInletTemp=95; d.dryerInletPsi=100; d.dryerPurge=0; d.dryerRequiredDp=38;
  d.compressors = [
    { id:'NBP-00011 IVS015', desc:'Air Compressor 1 - Powerex IVS015141 (Lead)', cfm:58,  psi:100, type:'Oil-free rotary screw', status:'active'  },
    { id:'NBP-00012 ZT15',   desc:'Z Compressor - Atlas Copco ZT15 FF (Lag)',    cfm:55,  psi:100, type:'Oil-free rotary screw', status:'standby' },
  ];
  d.compAltitude=820; d.compAmbient=110; d.compRedundancy='n1'; d.compMinPsi=85;
  d.recvPmax=115; d.recvPmin=85; d.recvCycle=5; d.recvExisting=0;
  return d;
}

function B885Cage2Data() {
  // NBP-00019 ZT56VSD, NBP-00017 unknown dryer
  // NBP-00018, NBP-00022 receivers
  const d = newSiteData('B885 Cage 2', 'Newbury Park — 885 External Compressor Cage 2');
  d.cdaLoads = [
    { name:'Building 885 distribution load (estimate)', cfm:120, psi:90, qty:1 },
    { name:'Process / pneumatic tools (estimate)',      cfm:15,  psi:80, qty:4 },
  ];
  d.cdaDiversity=0.85; d.cdaMargin=25; d.cdaSupplyPsi=100; d.cdaDewpoint=38; d.cdaPdrop=5;
  d.cdaApp='general';
  d.dryerUnits = [
    { id:'NBP-00017', desc:'Air Dryer 1 - Atlas Copco (model unlabeled)', rated:200, type:'refrigerated', status:'active' },
  ];
  d.dryerInletTemp=100; d.dryerInletPsi=100; d.dryerPurge=0; d.dryerRequiredDp=38;
  d.compressors = [
    { id:'NBP-00019 ZT56VSD', desc:'ZT 55 VSD - Atlas Copco ZT56VSD', cfm:220, psi:125, type:'Oil-free rotary screw', status:'active' },
  ];
  d.compAltitude=820; d.compAmbient=105; d.compRedundancy='none'; d.compMinPsi=85;
  d.recvPmax=125; d.recvPmin=85; d.recvCycle=5; d.recvExisting=0;
  return d;
}

function B890Data() {
  // NBP-00433 ZT90VSD (Lag), NBP-00434 ZT90VSD (Lead)
  // NBP-00429 BD300+, NBP-00430 BD300+
  // NBP-00416, NBP-00464 receivers
  const d = newSiteData('B890', 'Newbury Park — 890 Mechanical Room');
  d.cdaLoads = [
    { name:'B890 process tools (estimate)', cfm:40, psi:90, qty:5 },
    { name:'Pneumatic actuators (estimate)', cfm:10, psi:80, qty:6 },
    { name:'Lab / cleanroom equipment (estimate)', cfm:25, psi:85, qty:3 },
  ];
  d.cdaDiversity=0.85; d.cdaMargin=25; d.cdaSupplyPsi=100; d.cdaDewpoint=-40; d.cdaPdrop=5;
  d.dryerUnits = [
    { id:'NBP-00430 BD300+', desc:'Air Dryer 1 - Atlas Copco BD300+ (Lead)',  rated:300, type:'desiccant_heatless', status:'active'  },
    { id:'NBP-00429 BD300+', desc:'Air Dryer 2 - Atlas Copco BD300+ (Lag)',   rated:300, type:'desiccant_heatless', status:'standby' },
  ];
  d.dryerInletTemp=100; d.dryerInletPsi=100; d.dryerPurge=15; d.dryerRequiredDp=-40;
  d.compressors = [
    { id:'NBP-00434 ZT90VSD', desc:'Compressor 1 LEAD - Atlas Copco ZT90VSD', cfm:360, psi:125, type:'Oil-free rotary screw', status:'active'  },
    { id:'NBP-00433 ZT90VSD', desc:'Compressor 2 LAG  - Atlas Copco ZT90VSD', cfm:360, psi:125, type:'Oil-free rotary screw', status:'standby' },
  ];
  d.compAltitude=820; d.compAmbient=95; d.compRedundancy='n1'; d.compMinPsi=90;
  d.recvPmax=125; d.recvPmin=90; d.recvCycle=5; d.recvExisting=0;
  return d;
}

function B889Data() {
  // NBP-00533 Atlas Copco CD150+ dryer, NBP-00534 receiver
  // No compressor listed in asset data — flagged as incomplete
  const d = newSiteData('B889', 'Newbury Park — 889 Air Compressor Room');
  d.cdaLoads = [
    { name:'B889 equipment load (estimate)', cfm:50, psi:90, qty:2 },
    { name:'Pneumatic tools (estimate)',     cfm:8,  psi:80, qty:3 },
  ];
  d.cdaDiversity=0.85; d.cdaMargin=25; d.cdaSupplyPsi=100; d.cdaDewpoint=38; d.cdaPdrop=5;
  d.cdaApp='general';
  d.dryerUnits = [
    { id:'NBP-00533 CD150+', desc:'Air Dryer SF8 - Atlas Copco CD150+ (Refrigerated)', rated:150, type:'refrigerated', status:'active' },
  ];
  d.dryerInletTemp=100; d.dryerInletPsi=100; d.dryerPurge=0; d.dryerRequiredDp=38;
  d.compressors = [
    // No compressor asset listed for B889 in provided data.
    // Add compressor data when identified during site survey.
  ];
  d.compAltitude=820; d.compAmbient=95; d.compRedundancy='none'; d.compMinPsi=85;
  d.recvPmax=115; d.recvPmin=85; d.recvCycle=5; d.recvExisting=0;
  return d;
}

// Keep old name as alias for backward compat
function newburyParkData() { return B887BasementData(); }

// ════════════════════════════════════════════════════════════════════
// SITE MANAGEMENT
// ════════════════════════════════════════════════════════════════════
function addSite(data) {
  const id = 'site-' + Date.now();
  SITES[id] = data || newSiteData('New Site', 'Enter location');
  renderSiteTabs();
  switchSite(id);
}

function deleteSite(id) {
  if (Object.keys(SITES).length <= 1) { alert('At least one site must remain.'); return; }
  delete SITES[id];
  renderSiteTabs();
  const first = Object.keys(SITES)[0];
  switchSite(first);
}

function switchSite(id) {
  if (!SITES[id]) return;
  saveCurrentSiteFromForms();
  activeSite = id;
  renderSiteTabs();
  loadSiteIntoForms(id);
  updateSiteLabels();
}

function renderSiteTabs() {
  const wrap = document.getElementById('siteTabs');
  wrap.innerHTML = '';
  Object.keys(SITES).forEach(id => {
    const s = SITES[id];
    const div = document.createElement('div');
    div.className = 'site-tab' + (id===activeSite?' active':'');
    div.dataset.id = id;
    div.innerHTML = `<input class="site-tab-name" value="${escHtml(s.name)}" ${id!==activeSite?'readonly':''} onblur="renameSite('${id}',this.value)" onkeydown="if(event.key==='Enter')this.blur()" onclick="if('${id}'!==activeSite)switchSite('${id}')">
      <button class="site-tab-del" onclick="deleteSite('${id}')" title="Delete site">×</button>`;
    wrap.appendChild(div);
  });
}

function renameSite(id, val) {
  if (SITES[id]) { SITES[id].name = val.trim()||'Unnamed'; renderSiteTabs(); }
}

function updateSiteLabels() {
  const s = SITES[activeSite];
  const label = s ? `${s.name} — ${s.loc}` : '';
  ['cda-site-label','dryer-site-label','comp-site-label','recv-site-label'].forEach(id => {
    const el = document.getElementById(id);
    if (el) el.textContent = label;
  });
}

// ════════════════════════════════════════════════════════════════════
// LOAD / SAVE SITE DATA  <-> FORMS
// ════════════════════════════════════════════════════════════════════
function loadSiteIntoForms(id) {
  const d = SITES[id];
  if (!d) return;

  // CDA loads
  const tbody = document.getElementById('cda-load-rows');
  tbody.innerHTML = '';
  (d.cdaLoads||[]).forEach(l => addCdaRow(l));
  setVal('cda-diversity', d.cdaDiversity);
  setVal('cda-margin', d.cdaMargin);
  setVal('cda-supply-psi', d.cdaSupplyPsi);
  setVal('cda-pdrop', d.cdaPdrop||5);
  setVal('cda-dewpoint', d.cdaDewpoint);
  setSelVal('cda-app', d.cdaApp||'semiconductor');

  // Dryer
  document.getElementById('dryer-rows').innerHTML = '';
  (d.dryerUnits||[]).forEach(u => addDryerRow(u));
  setVal('dryer-inlet-temp', d.dryerInletTemp||100);
  setVal('dryer-inlet-psi', d.dryerInletPsi||100);
  setVal('dryer-purge', d.dryerPurge||15);
  setVal('dryer-comp-cfm', d.dryerCompCfm||0);
  setVal('dryer-required-dp', d.dryerRequiredDp||-40);
  setSelVal('dryer-strategy', d.dryerStrategy||'primary_only');

  // Compressor
  document.getElementById('comp-rows').innerHTML = '';
  (d.compressors||[]).forEach(c => addCompRow(c));
  setVal('comp-demand', d.compDemand||0);
  setVal('comp-altitude', d.compAltitude||0);
  setVal('comp-ambient', d.compAmbient||95);
  setSelVal('comp-redundancy', d.compRedundancy||'n1');
  setSelVal('comp-oilfree', d.compOilFree||'yes');
  setVal('comp-min-psi', d.compMinPsi||90);

  // Receiver
  setVal('recv-demand', d.recvDemand||0);
  setVal('recv-comp-cfm', d.recvCompCfm||0);
  setVal('recv-pmax', d.recvPmax||125);
  setVal('recv-pmin', d.recvPmin||90);
  setVal('recv-cycle', d.recvCycle||5);
  setVal('recv-existing', d.recvExisting||0);

  // Hide results cards
  ['cda-results-card','dryer-results-card','comp-results-card','recv-results-card'].forEach(c => {
    const el=document.getElementById(c); if(el) el.style.display='none';
  });
  // Show existing results if available
  if (d.results) renderSiteResults(d.results);
}

function saveCurrentSiteFromForms() {
  if (!activeSite || !SITES[activeSite]) return;
  const d = SITES[activeSite];

  // CDA loads
  d.cdaLoads = [];
  document.querySelectorAll('#cda-load-rows tr').forEach(row => {
    const ins = row.querySelectorAll('input');
    if (ins.length>=3) d.cdaLoads.push({name:ins[0].value, cfm:+ins[1].value, psi:+ins[2].value, qty:+(ins[3]?.value||1)});
  });
  d.cdaDiversity = +getVal('cda-diversity');
  d.cdaMargin = +getVal('cda-margin');
  d.cdaSupplyPsi = +getVal('cda-supply-psi');
  d.cdaPdrop = +getVal('cda-pdrop');
  d.cdaDewpoint = +getVal('cda-dewpoint');
  d.cdaApp = getSelVal('cda-app');

  // Dryer units
  d.dryerUnits = [];
  document.querySelectorAll('#dryer-rows tr').forEach(row => {
    const ins = row.querySelectorAll('input'); const sels = row.querySelectorAll('select');
    if (ins.length>=3) d.dryerUnits.push({id:ins[0].value, desc:ins[1].value, rated:+ins[2].value, type:sels[0]?.value||'desiccant_heatless', status:sels[1]?.value||'active'});
  });
  d.dryerInletTemp = +getVal('dryer-inlet-temp');
  d.dryerInletPsi = +getVal('dryer-inlet-psi');
  d.dryerPurge = +getVal('dryer-purge');
  d.dryerCompCfm = +getVal('dryer-comp-cfm');
  d.dryerRequiredDp = +getVal('dryer-required-dp');
  d.dryerStrategy = getSelVal('dryer-strategy');

  // Compressors
  d.compressors = [];
  document.querySelectorAll('#comp-rows tr').forEach(row => {
    const ins = row.querySelectorAll('input'); const sels = row.querySelectorAll('select');
    if (ins.length>=3) d.compressors.push({id:ins[0].value, desc:ins[1].value, cfm:+ins[2].value, psi:+ins[3]?.value||125, type:sels[0]?.value||'Oil-free rotary screw', status:sels[1]?.value||'active'});
  });
  d.compDemand = +getVal('comp-demand');
  d.compAltitude = +getVal('comp-altitude');
  d.compAmbient = +getVal('comp-ambient');
  d.compRedundancy = getSelVal('comp-redundancy');
  d.compOilFree = getSelVal('comp-oilfree');
  d.compMinPsi = +getVal('comp-min-psi');

  d.recvDemand = +getVal('recv-demand');
  d.recvCompCfm = +getVal('recv-comp-cfm');
  d.recvPmax = +getVal('recv-pmax');
  d.recvPmin = +getVal('recv-pmin');
  d.recvCycle = +getVal('recv-cycle');
  d.recvExisting = +getVal('recv-existing');
}

// ════════════════════════════════════════════════════════════════════
// NAVIGATION
// ════════════════════════════════════════════════════════════════════
function showPage(el) {
  document.querySelectorAll('.page').forEach(p=>p.classList.remove('active'));
  document.querySelectorAll('.nav-item').forEach(n=>n.classList.remove('active'));
  document.getElementById('page-'+el.dataset.page).classList.add('active');
  el.classList.add('active');
}

function switchSummary(mode) {
  document.getElementById('tab-allsites').classList.toggle('active', mode==='all');
  document.getElementById('tab-focus').classList.toggle('active', mode==='focus');
  document.getElementById('summary-all').style.display = mode==='all'?'block':'none';
  document.getElementById('summary-focus').style.display = mode==='focus'?'block':'none';
  if (mode==='all') buildAllSitesSummary();
  else buildSiteFocusSummary();
}

// ════════════════════════════════════════════════════════════════════
// ROW ADDERS
// ════════════════════════════════════════════════════════════════════
function addCdaRow(data) {
  const tbody = document.getElementById('cda-load-rows');
  const tr = document.createElement('tr');
  const n = data||{name:'',cfm:10,psi:80,qty:1};
  tr.innerHTML = `<td><input type="text" value="${escHtml(n.name)}" placeholder="Equipment name"></td><td><input type="number" value="${n.cfm}" min="0" step="0.1"></td><td><input type="number" value="${n.psi}" min="0"></td><td><input type="number" value="${n.qty}" min="1"></td><td><button class="del-btn" onclick="delRow(this)">×</button></td>`;
  tbody.appendChild(tr);
}

function addDryerRow(data) {
  const tbody = document.getElementById('dryer-rows');
  const tr = document.createElement('tr');
  const d = data||{id:'',desc:'',rated:200,type:'desiccant_heatless',status:'active'};
  tr.innerHTML = `<td><input type="text" value="${escHtml(d.id)}" placeholder="Asset ID"></td><td><input type="text" value="${escHtml(d.desc)}" placeholder="Description"></td><td><input type="number" value="${d.rated}" min="1"></td>
    <td><select><option value="desiccant_heatless" ${d.type==='desiccant_heatless'?'selected':''}>Desiccant Heatless</option><option value="desiccant_heated" ${d.type==='desiccant_heated'?'selected':''}>Desiccant Heated</option><option value="refrigerated" ${d.type==='refrigerated'?'selected':''}>Refrigerated</option></select></td>
    <td><select><option value="active" ${d.status==='active'?'selected':''}>Active</option><option value="standby" ${d.status==='standby'?'selected':''}>Standby</option><option value="offline" ${d.status==='offline'?'selected':''}>Offline</option></select></td>
    <td><button class="del-btn" onclick="delRow(this)">×</button></td>`;
  tbody.appendChild(tr);
}

function addCompRow(data) {
  const tbody = document.getElementById('comp-rows');
  const tr = document.createElement('tr');
  const c = data||{id:'',desc:'',cfm:200,psi:125,type:'Oil-free rotary screw',status:'active'};
  tr.innerHTML = `<td><input type="text" value="${escHtml(c.id)}" placeholder="Asset ID"></td><td><input type="text" value="${escHtml(c.desc)}" placeholder="Description"></td><td><input type="number" value="${c.cfm}" min="1"></td><td><input type="number" value="${c.psi}" min="1"></td>
    <td><select><option ${c.type==='Oil-free rotary screw'?'selected':''}>Oil-free rotary screw</option><option ${c.type==='Oil-injected rotary screw'?'selected':''}>Oil-injected rotary screw</option><option ${c.type==='Reciprocating'?'selected':''}>Reciprocating</option><option ${c.type==='Centrifugal'?'selected':''}>Centrifugal</option></select></td>
    <td><select><option value="active" ${c.status==='active'?'selected':''}>Active</option><option value="standby" ${c.status==='standby'?'selected':''}>Standby</option><option value="offline" ${c.status==='offline'?'selected':''}>Offline</option></select></td>
    <td><button class="del-btn" onclick="delRow(this)">×</button></td>`;
  tbody.appendChild(tr);
}

function delRow(btn) { btn.closest('tr').remove(); }

// ════════════════════════════════════════════════════════════════════
// ANALYSIS ENGINE
// ════════════════════════════════════════════════════════════════════
function runCurrentSite() {
  saveCurrentSiteFromForms();
  if (!activeSite || !SITES[activeSite]) return;
  const d = SITES[activeSite];
  const R = {};
  R.cda = analyzeCDA(d);
  R.compressor = analyzeCompressor(d);
  R.dryer = analyzeDryer(d);
  R.receiver = analyzeReceiver(d);
  d.results = R;
  // Cross-link
  if (R.cda?.peakWithMargin) { d.compDemand=Math.round(R.cda.peakWithMargin); d.recvDemand=Math.round(R.cda.peak); setVal('comp-demand',d.compDemand); setVal('recv-demand',d.recvDemand); }
  if (R.compressor?.totalActive) { d.dryerCompCfm=Math.round(R.compressor.totalActive); d.recvCompCfm=Math.round(R.compressor.totalActive); setVal('dryer-comp-cfm',d.dryerCompCfm); setVal('recv-comp-cfm',d.recvCompCfm); }
  renderSiteResults(R);
  buildAllSitesSummary();
  buildSiteFocusSummary();
  buildReport();
}

function analyzeCDA(d) {
  let total=0, maxPsi=0;
  (d.cdaLoads||[]).forEach(l=>{ total+=l.cfm*l.qty; maxPsi=Math.max(maxPsi,l.psi); });
  const div=d.cdaDiversity||0.85, margin=d.cdaMargin||25, supplyPsi=d.cdaSupplyPsi||100;
  const peak=total*div, peakWithMargin=peak*(1+margin/100);
  const pressOk=supplyPsi>=maxPsi+5;
  return {total,peak,peakWithMargin,maxPsi,supplyPsi,pressOk,dewpoint:d.cdaDewpoint,margin};
}

function analyzeCompressor(d) {
  let totalActive=0,totalStandby=0,activeCfms=[];
  (d.compressors||[]).forEach(c=>{
    if(c.status==='active'){totalActive+=c.cfm;activeCfms.push(c.cfm);}
    else if(c.status==='standby') totalStandby+=c.cfm;
  });
  const altitude=d.compAltitude||0;
  const altDerate=Math.max(0.7,1-(altitude/1000)*0.03);
  const effActive=totalActive*altDerate;
  const demand=d.compDemand||0;
  const ratio=demand>0?effActive/demand:0;
  const largestActive=activeCfms.length?Math.max(...activeCfms):0;
  const n1Cap=effActive-largestActive*altDerate;
  const n1Ok=demand>0?n1Cap>=demand:false;
  const hasStandby=totalStandby>0;
  return {totalActive,totalStandby,effActive,demand,ratio,altDerate,hasStandby,n1Ok,activeCfms};
}

function analyzeDryer(d) {
  const purge=d.dryerPurge||15, temp=d.dryerInletTemp||100, psi=d.dryerInletPsi||100;
  let activeCfm=0, standbyCfm=0;
  (d.dryerUnits||[]).forEach(u=>{
    const tf=u.type==='refrigerated'?Math.max(0.5,1-(temp-100)*0.02):Math.max(0.5,1-(temp-100)*0.025);
    const pf=Math.min(1.15,0.85+(psi/100)*0.15);
    const eff=u.rated*tf*pf;
    const avail=u.type.includes('desiccant')?eff*(1-purge/100):eff;
    if(u.status==='active') activeCfm+=avail;
    else if(u.status==='standby') standbyCfm+=avail;
  });
  const compCfm=d.dryerCompCfm||0;
  const ratio=compCfm>0?activeCfm/compCfm:0;
  const waterRisk=compCfm>0&&ratio<1.0;
  return {activeCfm,standbyCfm,compCfm,ratio,waterRisk};
}

function analyzeReceiver(d) {
  const demand=d.recvDemand||0, compCfm=d.recvCompCfm||0;
  const pmax=d.recvPmax||125, pmin=d.recvPmin||90;
  const cycle=d.recvCycle||5, existing=d.recvExisting||0;
  const net=Math.abs(demand-compCfm);
  const reqGal=net>0?(cycle*net*7.48*14.7)/(pmax-pmin):0;
  const deficit=Math.max(0,reqGal-existing);
  const ok=existing>=reqGal;
  return {reqGal,existing,deficit,ok,demand,compCfm,pmax,pmin,cycle};
}

// ════════════════════════════════════════════════════════════════════
// RENDER RESULTS INTO FORM PAGES
// ════════════════════════════════════════════════════════════════════
function renderSiteResults(R) {
  if(R.cda) renderCdaResults(R.cda);
  if(R.compressor) renderCompResults(R.compressor);
  if(R.dryer) renderDryerResults(R.dryer);
  if(R.receiver) renderRecvResults(R.receiver);
}

function renderCdaResults(r) {
  document.getElementById('cda-results-card').style.display='block';
  const g=document.getElementById('cda-results-grid');
  g.innerHTML=rc('Total Connected Load',r.total.toFixed(0),'SCFM','')+rc('Peak (diversified)',r.peak.toFixed(0),'SCFM',`Factor ${r.cdaDiversity||0.85}`)+rc('Required Supply',r.peakWithMargin.toFixed(0),'SCFM',`+${r.margin}% margin`)+rc('Max Equip. Pressure',r.maxPsi,'PSIG','')+rc('Supply Pressure',r.supplyPsi,'PSIG',r.pressOk?'Adequate':'Check margin')+rc('Dew Point Target',r.dewpoint,'°F PDP',r.dewpoint<=-40?'Cleanroom grade':'Verify');
  const a=document.getElementById('cda-alerts'); a.innerHTML='';
  if(!r.pressOk) addAlert(a,'warn',`Supply pressure (${r.supplyPsi} PSIG) within 5 PSI of max equipment demand (${r.maxPsi} PSIG).`);
  addAlert(a,'ok',`Required compressor output: >= ${r.peakWithMargin.toFixed(0)} SCFM.`);
}

function renderCompResults(r) {
  document.getElementById('comp-results-card').style.display='block';
  const cls=r.ratio>=1.15?'ok':r.ratio>=1.0?'warn':'crit';
  const g=document.getElementById('comp-results-grid');
  g.innerHTML=rc('Active Output',r.totalActive.toFixed(0),'SCFM','Before derate')+rc('Altitude Derate',(r.altDerate*100).toFixed(1),'%','')+rc('Effective Capacity',r.effActive.toFixed(0),'SCFM','After derate')+rc('Demand Required',r.demand.toFixed(0),'SCFM','')+rcGauge('Capacity Ratio',r.ratio,1.15,'>=115% target')+rc('Standby',r.totalStandby.toFixed(0),'SCFM',r.hasStandby?'N+1 available':'No standby');
  const a=document.getElementById('comp-alerts'); a.innerHTML='';
  if(r.ratio<1.0) addAlert(a,'crit',`UNDERSIZED: ${r.effActive.toFixed(0)} SCFM effective vs ${r.demand.toFixed(0)} SCFM required.`);
  else if(r.ratio<1.15) addAlert(a,'warn',`Tight margin (${(r.ratio*100).toFixed(0)}%). Any compressor trip leaves system exposed.`);
  else addAlert(a,'ok',`Adequate: ${r.effActive.toFixed(0)} SCFM vs ${r.demand.toFixed(0)} SCFM (${(r.ratio*100).toFixed(0)}%).`);
  if(!r.hasStandby) addAlert(a,'warn','No standby compressor — single point of failure.');
  else if(!r.n1Ok) addAlert(a,'warn',`N-1 check fails: losing largest unit leaves insufficient capacity.`);
  else addAlert(a,'ok','N+1 verified: demand met with largest unit offline.');
}

function renderDryerResults(r) {
  document.getElementById('dryer-results-card').style.display='block';
  const cls=r.waterRisk?'crit':r.ratio<1.1?'warn':'ok';
  const g=document.getElementById('dryer-results-grid');
  g.innerHTML=rc('Active Dryer Capacity',r.activeCfm.toFixed(0),'SCFM','After corrections + purge')+rc('Standby Capacity',r.standbyCfm.toFixed(0),'SCFM',r.standbyCfm>0?'Available if activated':'None')+rc('Compressor to Dry',r.compCfm.toFixed(0),'SCFM','Must not exceed dryer')+rcDryer('Dryer Adequacy',r.ratio)+rc('Inlet Temp OK',r.activeCfm>0?'Yes':'N/A','','Correction applied')+rc('Water in CDA',r.waterRisk?'RISK':'None','',r.waterRisk?'DO NOT OPERATE':'Protected');
  const a=document.getElementById('dryer-alerts'); a.innerHTML='';
  if(r.waterRisk) addAlert(a,'crit',`SHOW-STOPPER: Dryer (${r.activeCfm.toFixed(0)} SCFM) < Compressor (${r.compCfm.toFixed(0)} SCFM). Wet air WILL enter CDA line.`);
  else if(r.ratio<1.1) addAlert(a,'warn',`Thin headroom (${(r.ratio*100).toFixed(0)}%). Activate standby dryers or plan upgrade.`);
  else addAlert(a,'ok',`Protected: ${r.activeCfm.toFixed(0)} SCFM available vs ${r.compCfm.toFixed(0)} SCFM compressor (${(r.ratio*100).toFixed(0)}%).`);
}

function renderRecvResults(r) {
  document.getElementById('recv-results-card').style.display='block';
  const g=document.getElementById('recv-results-grid');
  g.innerHTML=rc('Required Volume',r.reqGal.toFixed(0),'gal',`${(r.reqGal/7.48).toFixed(1)} ft3`)+rc('Installed',r.existing.toFixed(0),'gal',r.existing===0?'None':'Installed')+rc('Deficit',r.deficit.toFixed(0),'gal',r.ok?'None — sufficient':'Add storage')+rc('Pressure Band',`${r.pmin}–${r.pmax}`,'PSIG',`${r.pmax-r.pmin} PSI band`)+rc('Cycle Protection',r.cycle.toFixed(1),'min','')+rc('Net Demand Rate',Math.abs(r.demand-r.compCfm).toFixed(0),'SCFM','');
  const a=document.getElementById('recv-alerts'); a.innerHTML='';
  if(r.existing===0) addAlert(a,'warn',`No receiver installed. Recommend >= ${r.reqGal.toFixed(0)} gal.`);
  else if(!r.ok) addAlert(a,'warn',`Undersized by ${r.deficit.toFixed(0)} gal.`);
  else addAlert(a,'ok','Receiver storage adequate.');
}

// ════════════════════════════════════════════════════════════════════
// SUMMARY — ALL SITES
// ════════════════════════════════════════════════════════════════════
function buildAllSitesSummary() {
  const container = document.getElementById('summary-all');
  const ids = Object.keys(SITES);

  if (ids.length === 0) { container.innerHTML = '<div class="no-data">No sites configured.</div>'; return; }

  // Cross-site alerts
  let globalHtml = '';
  const waterRiskSites = ids.filter(id => SITES[id].results?.dryer?.waterRisk);
  const undersizedComps = ids.filter(id => { const r=SITES[id].results?.compressor; return r && r.ratio<1.0; });
  if (waterRiskSites.length) globalHtml += makeAlert('crit', `CRITICAL WATER RISK at: ${waterRiskSites.map(id=>SITES[id].name).join(', ')}. Dryer undersized vs compressor output.`);
  if (undersizedComps.length) globalHtml += makeAlert('crit', `COMPRESSOR UNDERSIZED at: ${undersizedComps.map(id=>SITES[id].name).join(', ')}.`);
  const analyzed = ids.filter(id => SITES[id].results);
  if (analyzed.length < ids.length) globalHtml += makeAlert('info', `${ids.length - analyzed.length} site(s) not yet analyzed. Click a site tab and run analysis.`);
  if (globalHtml) container.innerHTML = '<div style="margin-bottom:16px">' + globalHtml + '</div>';
  else container.innerHTML = '';

  // Site cards grid
  const grid = document.createElement('div');
  grid.className = 'all-sites-grid';
  ids.forEach(id => {
    const s = SITES[id];
    const R = s.results;
    const card = document.createElement('div');
    card.className = 'site-summary-card';
    const overallStatus = !R ? 'info' : (R.dryer?.waterRisk||R.compressor?.ratio<1.0) ? 'crit' : (R.dryer?.ratio<1.1||R.compressor?.ratio<1.15||!R.receiver?.ok) ? 'warn' : 'ok';
    const badge = `<span class="badge ${overallStatus}">${overallStatus==='ok'?'OK':overallStatus==='warn'?'WARNING':overallStatus==='crit'?'CRITICAL':'Not Run'}</span>`;

    const rows = R ? [
      { label:'Compressor', val: R.compressor ? `${R.compressor.effActive.toFixed(0)} SCFM / ${(R.compressor.ratio*100).toFixed(0)}%` : '—', cls: R.compressor?.ratio>=1.15?'#4ade80':R.compressor?.ratio>=1.0?'#fbbf24':'#f87171' },
      { label:'Dryer coverage', val: R.dryer ? `${(R.dryer.ratio*100).toFixed(0)}% ${R.dryer.waterRisk?'(WATER RISK!)':''}` : '—', cls: R.dryer?.waterRisk?'#f87171':R.dryer?.ratio<1.1?'#fbbf24':'#4ade80' },
      { label:'N+1 Redundancy', val: R.compressor ? (R.compressor.hasStandby&&R.compressor.n1Ok?'Verified':'At Risk') : '—', cls: R.compressor?.hasStandby&&R.compressor?.n1Ok?'#4ade80':'#fbbf24' },
      { label:'Air Receiver', val: R.receiver ? (R.receiver.ok?`${R.receiver.existing.toFixed(0)} gal OK`:`Deficit ${R.receiver.deficit.toFixed(0)} gal`) : '—', cls: R.receiver?.ok?'#4ade80':'#fbbf24' },
      { label:'CDA Demand', val: R.cda ? `${R.cda.peakWithMargin.toFixed(0)} SCFM req.` : '—', cls: '#e0e0e0' },
    ] : [{ label:'Status', val:'Run analysis to populate', cls:'#6b7280' }];

    const rowsHtml = rows.map(r => `<div class="sys-row"><span class="sys-row-label">${r.label}</span><span class="sys-row-val" style="color:${r.cls}">${r.val}</span></div>`).join('');

    card.innerHTML = `<div class="site-summary-header"><div><div class="site-summary-name">${escHtml(s.name)}</div><div class="site-summary-loc">${escHtml(s.loc||'')}</div></div>${badge}</div>${rowsHtml}
      <button onclick="switchSite('${id}');document.querySelector('[data-page=summary]').click()" style="margin-top:10px;padding:4px 11px;background:#20243a;border:1px solid #3d4163;border-radius:5px;color:#7c8cf8;font-size:11px;cursor:pointer">Focus this site</button>`;
    grid.appendChild(card);
  });
  container.appendChild(grid);
}

// ════════════════════════════════════════════════════════════════════
// SUMMARY — SITE FOCUS
// ════════════════════════════════════════════════════════════════════
function buildSiteFocusSummary() {
  const container = document.getElementById('summary-focus');
  container.innerHTML = '';

  // Site selector
  const sel = document.createElement('div');
  sel.className = 'focus-selector';
  sel.innerHTML = `<label>Site Focus:</label><select onchange="buildSiteFocusSummary(this.value)" id="focus-site-sel">${Object.keys(SITES).map(id=>`<option value="${id}" ${id===activeSite?'selected':''}>${escHtml(SITES[id].name)}</option>`).join('')}</select>`;
  container.appendChild(sel);

  const selVal = document.getElementById('focus-site-sel')?.value || activeSite;
  const s = SITES[selVal];
  if (!s) return;
  const R = s.results;

  if (!R) {
    const d = document.createElement('div');
    d.innerHTML = makeAlert('info', `${s.name} has not been analyzed yet. Select this site tab and click Run Analysis.`);
    container.appendChild(d);
    return;
  }

  // 4 system cards
  const grid = document.createElement('div');
  grid.className = 'focus-sys-grid';

  const systems = [
    { title:'Compressor System', r:R.compressor, items: R.compressor ? [
      { l:'Active capacity', v:`${R.compressor.effActive.toFixed(0)} SCFM`, s:R.compressor.ratio>=1.15?'ok':R.compressor.ratio>=1.0?'warn':'crit' },
      { l:'Peak demand', v:`${R.compressor.demand.toFixed(0)} SCFM`, s:'info' },
      { l:'Capacity ratio', v:`${(R.compressor.ratio*100).toFixed(0)}%`, s:R.compressor.ratio>=1.15?'ok':R.compressor.ratio>=1.0?'warn':'crit' },
      { l:'N+1 standby', v:R.compressor.hasStandby?(R.compressor.n1Ok?'Verified':'Marginal'):'None', s:R.compressor.n1Ok?'ok':'warn' },
      { l:'Standby capacity', v:`${R.compressor.totalStandby.toFixed(0)} SCFM`, s:'info' },
    ] : null },
    { title:'Dryer System', r:R.dryer, items: R.dryer ? [
      { l:'Active dryer capacity', v:`${R.dryer.activeCfm.toFixed(0)} SCFM`, s:R.dryer.waterRisk?'crit':R.dryer.ratio<1.1?'warn':'ok' },
      { l:'Compressor output to dry', v:`${R.dryer.compCfm.toFixed(0)} SCFM`, s:'info' },
      { l:'Coverage ratio', v:`${(R.dryer.ratio*100).toFixed(0)}%`, s:R.dryer.waterRisk?'crit':R.dryer.ratio<1.1?'warn':'ok' },
      { l:'Water ingress risk', v:R.dryer.waterRisk?'YES — CRITICAL':'None', s:R.dryer.waterRisk?'crit':'ok' },
      { l:'Standby dryer capacity', v:`${R.dryer.standbyCfm.toFixed(0)} SCFM`, s:'info' },
    ] : null },
    { title:'CDA Demand', r:R.cda, items: R.cda ? [
      { l:'Total connected load', v:`${R.cda.total.toFixed(0)} SCFM`, s:'info' },
      { l:'Peak demand (diversified)', v:`${R.cda.peak.toFixed(0)} SCFM`, s:'info' },
      { l:'Required supply capacity', v:`${R.cda.peakWithMargin.toFixed(0)} SCFM`, s:'ok' },
      { l:'Supply pressure', v:`${R.cda.supplyPsi} PSIG`, s:R.cda.pressOk?'ok':'warn' },
      { l:'Dew point target', v:`${R.cda.dewpoint}°F PDP`, s:R.cda.dewpoint<=-40?'ok':'warn' },
    ] : null },
    { title:'Air Receiver', r:R.receiver, items: R.receiver ? [
      { l:'Required volume', v:`${R.receiver.reqGal.toFixed(0)} gal`, s:'info' },
      { l:'Installed volume', v:`${R.receiver.existing.toFixed(0)} gal`, s:R.receiver.ok?'ok':'warn' },
      { l:'Deficit', v:R.receiver.ok?'None':`${R.receiver.deficit.toFixed(0)} gal`, s:R.receiver.ok?'ok':'warn' },
      { l:'Pressure band', v:`${R.receiver.pmin}–${R.receiver.pmax} PSIG`, s:'info' },
      { l:'Status', v:R.receiver.ok?'Adequate':'Undersized', s:R.receiver.ok?'ok':'warn' },
    ] : null },
  ];

  systems.forEach(sys => {
    const card = document.createElement('div');
    card.className = 'focus-sys-card';
    const status = sys.r ? (sys.items?.some(i=>i.s==='crit')?'crit':sys.items?.some(i=>i.s==='warn')?'warn':'ok') : 'info';
    const rows = sys.items ? sys.items.map(i => {
      const c = i.s==='crit'?'#f87171':i.s==='warn'?'#fbbf24':i.s==='ok'?'#4ade80':'#9ca3af';
      return `<div class="sys-row"><span class="sys-row-label">${i.l}</span><span class="sys-row-val" style="color:${c}">${i.v}</span></div>`;
    }).join('') : '<div class="sys-row"><span style="color:#6b7280">No data — run analysis</span></div>';
    card.innerHTML = `<div class="focus-sys-title">${sys.title} <span class="badge ${status}" style="font-size:10px;padding:1px 7px;margin-left:6px">${status.toUpperCase()}</span></div>${rows}`;
    grid.appendChild(card);
  });
  container.appendChild(grid);

  // Site-specific alerts
  const alertDiv = document.createElement('div');
  if (R.dryer?.waterRisk) alertDiv.innerHTML += makeAlert('crit', 'CRITICAL: Dryer undersized vs compressor output. Do NOT operate at full compressor load without activating standby dryers.');
  if (R.compressor?.ratio>=1.15 && !R.dryer?.waterRisk && R.receiver?.ok) alertDiv.innerHTML += makeAlert('ok', 'All primary systems within acceptable limits for '+s.name+'.');
  container.appendChild(alertDiv);
}

// ════════════════════════════════════════════════════════════════════
// PIPE SIZING
// ════════════════════════════════════════════════════════════════════
const PIPE_SIZES = [
  {nom:'1/2"',id:0.622},{nom:'3/4"',id:0.824},{nom:'1"',id:1.049},{nom:'1-1/4"',id:1.380},
  {nom:'1-1/2"',id:1.610},{nom:'2"',id:2.067},{nom:'2-1/2"',id:2.469},{nom:'3"',id:3.068},{nom:'4"',id:4.026}
];

function calcPipe() {
  const Q=+getVal('pipe-flow')||200, P=+getVal('pipe-psi')||100, L=+getVal('pipe-length')||200;
  const dpMax=+getVal('pipe-dp-max')||5, velMax=+getVal('pipe-vel-max')||1500;
  const matF=+getSelVal('pipe-material')||1.0;
  const Pabs=P+14.7, C=120*matF;
  let rec=null;
  const rows=PIPE_SIZES.map(p=>{
    const dp=(7.57*Math.pow(Q,1.85)*L)/(Math.pow(C,1.85)*Math.pow(p.id,4.84)*Pabs);
    const vel=(Q*(14.7/Pabs))/(Math.PI*Math.pow(p.id/24,2));
    const pass=dp<=dpMax&&vel<=velMax;
    if(!rec&&pass) rec=p.nom;
    return{...p,dp,vel,pass};
  });
  const tbody=document.getElementById('pipe-tbody');
  tbody.innerHTML=rows.map(r=>{
    const isRec=r.nom===rec;
    const dpOk=r.dp<=dpMax,velOk=r.vel<=velMax;
    const cls=isRec?'rec':r.pass?'over':'fail';
    const tag=isRec?'<span class="tag-rec">Recommended</span>':r.pass?'<span class="tag-over">Oversized — OK</span>':'<span class="tag-fail">Exceeds limit</span>';
    return`<tr class="${cls}"><td><span class="${isRec?'pipe-name-bold':''}">${r.nom}</span></td><td>${r.id}"</td><td style="color:${velOk?'#4ade80':'#f87171'}">${Math.round(r.vel)}</td><td style="color:${dpOk?'#4ade80':'#f87171'}">${r.dp.toFixed(3)}</td><td style="color:${dpOk?'#4ade80':'#f87171'}">${(r.dp*100/L).toFixed(3)}</td><td>${tag}</td></tr>`;
  }).join('');
  const recDiv=document.getElementById('pipe-rec');
  if(rec){
    const r=rows.find(x=>x.nom===rec);
    recDiv.innerHTML=makeAlert('ok',`Use <strong>${rec} Schedule 40</strong> (ID=${r.id}"). Pressure drop: ${r.dp.toFixed(3)} PSI over ${L} ft. Velocity: ${Math.round(r.vel)} ft/min.`)+makeAlert('info','Add 20–40% to pipe length for fittings and elbows. For long runs, consider looping the header to halve effective flow per leg.');
  } else {
    recDiv.innerHTML=makeAlert('crit','No pipe size from 1/2" to 4" meets both limits at this flow. Increase allowable pressure drop, reduce flow to this run, or use pipe larger than 4".');
  }
}

// ════════════════════════════════════════════════════════════════════
// REPORT
// ════════════════════════════════════════════════════════════════════
function buildReport() {
  const ids=Object.keys(SITES).filter(id=>SITES[id].results);
  if(!ids.length) return;
  let h=`<div style="font-family:Arial,sans-serif;color:#e0e0e0"><h2 style="font-size:16px;margin-bottom:3px">FacilitiesIQ — CDA Infrastructure Report</h2><p style="font-size:11px;color:#6b7280;margin-bottom:14px">Generated ${new Date().toLocaleDateString()} | ${ids.length} site(s) analyzed</p><hr style="border-color:#2d3147;margin-bottom:12px">`;
  ids.forEach(id=>{
    const s=SITES[id], R=s.results;
    h+=`<h3 style="font-size:14px;color:#7c8cf8;margin:12px 0 6px">${escHtml(s.name)} — ${escHtml(s.loc||'')}</h3>`;
    if(R.cda) h+=`<p style="font-size:12px;line-height:1.7">CDA: Peak demand <b>${R.cda.peak.toFixed(0)} SCFM</b> | Required <b>${R.cda.peakWithMargin.toFixed(0)} SCFM</b> | Dew point <b>${R.cda.dewpoint}°F PDP</b></p>`;
    if(R.compressor) h+=`<p style="font-size:12px;line-height:1.7">Compressor: Effective <b>${R.compressor.effActive.toFixed(0)} SCFM</b> | Ratio <b>${(R.compressor.ratio*100).toFixed(0)}%</b> | N+1 <b>${R.compressor.n1Ok?'OK':'At Risk'}</b></p>`;
    if(R.dryer) h+=`<p style="font-size:12px;line-height:1.7">Dryer: Available <b>${R.dryer.activeCfm.toFixed(0)} SCFM</b> | Ratio <b>${(R.dryer.ratio*100).toFixed(0)}%</b> | Water risk <b style="color:${R.dryer.waterRisk?'#f87171':'#4ade80'}">${R.dryer.waterRisk?'YES — CRITICAL':'None'}</b></p>`;
    if(R.receiver) h+=`<p style="font-size:12px;line-height:1.7">Receiver: Required <b>${R.receiver.reqGal.toFixed(0)} gal</b> | Installed <b>${R.receiver.existing.toFixed(0)} gal</b> | ${R.receiver.ok?'<b style="color:#4ade80">Adequate</b>':`<b style="color:#fbbf24">Add ${R.receiver.deficit.toFixed(0)} gal</b>`}</p>`;
  });
  h+='</div>';
  document.getElementById('report-content').innerHTML=h;
}

// ════════════════════════════════════════════════════════════════════
// HELPERS
// ════════════════════════════════════════════════════════════════════
const getVal=id=>(document.getElementById(id)||{}).value||'';
const setVal=(id,v)=>{const el=document.getElementById(id);if(el)el.value=v;};
const getSelVal=id=>(document.getElementById(id)||{}).value||'';
const setSelVal=(id,v)=>{const el=document.getElementById(id);if(el)el.value=v;};
const escHtml=s=>String(s).replace(/&/g,'&amp;').replace(/</g,'&lt;').replace(/>/g,'&gt;').replace(/"/g,'&quot;');

function rc(l,v,u,n){return`<div class="result-card"><div class="result-label">${l}</div><div class="result-value">${v}<span class="result-unit">${u}</span></div>${n?`<div class="result-note">${n}</div>`:''}</div>`;}
function rcGauge(l,ratio,tgt,note){const pct=(ratio*100).toFixed(0),cls=ratio>=tgt?'ok':ratio>=1?'warn':'crit',msg=ratio<1?'UNDERSIZED':ratio<tgt?'Marginal':'Adequate';const w=Math.min(100,ratio*70);return`<div class="result-card"><div class="result-label">${l}</div><div style="margin:4px 0"><span class="badge ${cls}">${msg}</span></div><div class="gauge-wrap"><div class="gauge-label"><span>${pct}%</span><span>${note}</span></div><div class="gauge-bar"><div class="gauge-fill ${cls}" style="width:${w}%"></div></div></div></div>`;}
function rcDryer(l,ratio){const pct=(ratio*100).toFixed(0),cls=ratio<1?'crit':ratio<1.1?'warn':'ok',msg=ratio<1?'WATER RISK':ratio<1.1?'Marginal':'Protected';const w=Math.min(100,ratio*80);return`<div class="result-card"><div class="result-label">${l}</div><div style="margin:4px 0"><span class="badge ${cls}">${msg}</span></div><div class="gauge-wrap"><div class="gauge-label"><span>${pct}%</span><span>>=110% target</span></div><div class="gauge-bar"><div class="gauge-fill ${cls}" style="width:${w}%"></div></div></div></div>`;}
function addAlert(el,type,msg){const icon={ok:'OK',warn:'!',crit:'!!',info:'i'}[type]||'i';const d=document.createElement('div');d.className=`alert ${type}`;d.innerHTML=`<span class="alert-icon">${icon}</span><div>${msg}</div>`;el.appendChild(d);}
function makeAlert(type,msg){const icon={ok:'OK',warn:'!',crit:'!!',info:'i'}[type]||'i';return`<div class="alert ${type}"><span class="alert-icon">${icon}</span><div>${msg}</div></div>`;}

// ════════════════════════════════════════════════════════════════════
// MOBILE BOTTOM NAV
// ════════════════════════════════════════════════════════════════════
function bnavGo(el) {
  closeMore();
  const page = el.dataset.page;
  // Update sidebar nav (desktop) + bottom nav (mobile) active states
  document.querySelectorAll('.nav-item').forEach(n => n.classList.toggle('active', n.dataset.page===page));
  document.querySelectorAll('.bnav-item,.bnav-more-item').forEach(n => n.classList.toggle('active', n.dataset.page===page));
  document.querySelectorAll('.page').forEach(p => p.classList.remove('active'));
  document.getElementById('page-'+page).classList.add('active');
  // Scroll to top on mobile page switch
  window.scrollTo(0,0);
}
function toggleMore(btn) {
  const panel = document.getElementById('bnavMorePanel');
  panel.classList.toggle('open');
  btn.classList.toggle('active', panel.classList.contains('open'));
}
function closeMore() {
  document.getElementById('bnavMorePanel').classList.remove('open');
}
document.addEventListener('click', e => {
  const panel = document.getElementById('bnavMorePanel');
  if (panel.classList.contains('open') && !panel.contains(e.target) && !e.target.closest('[onclick="toggleMore(this)"]')) closeMore();
});

// ════════════════════════════════════════════════════════════════════
// PWA MANIFEST (injected so file is self-contained)
// ════════════════════════════════════════════════════════════════════
(function(){
  const manifest = {
    name: 'FacilitiesIQ',
    short_name: 'FacilitiesIQ',
    description: 'CDA Infrastructure Sizing Analyzer',
    start_url: '.',
    display: 'standalone',
    background_color: '#0f1117',
    theme_color: '#0d1b3e',
    orientation: 'any',
    icons: [
      { src: 'data:image/svg+xml,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 192 192"><rect width="192" height="192" rx="24" fill="%230d1b3e"/><text x="50%" y="58%" font-size="110" text-anchor="middle" dominant-baseline="middle" font-family="system-ui,sans-serif" font-weight="900" fill="%231a56db">F</text></svg>', sizes: '192x192', type: 'image/svg+xml' },
      { src: 'data:image/svg+xml,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 512 512"><rect width="512" height="512" rx="60" fill="%230d1b3e"/><text x="50%" y="58%" font-size="300" text-anchor="middle" dominant-baseline="middle" font-family="system-ui,sans-serif" font-weight="900" fill="%231a56db">F</text></svg>', sizes: '512x512', type: 'image/svg+xml' }
    ]
  };
  const blob = new Blob([JSON.stringify(manifest)], {type:'application/manifest+json'});
  const url = URL.createObjectURL(blob);
  const link = document.createElement('link');
  link.rel = 'manifest'; link.href = url;
  document.head.appendChild(link);
})();

// ════════════════════════════════════════════════════════════════════
// INIT
// ════════════════════════════════════════════════════════════════════
window.addEventListener('load', () => {
  // Load all NBP buildings as separate site tabs
  // Order: B887 Basement (primary, active first), B887 Central Plant,
  //        B885 Cage 1, B885 Cage 2, B890, B889
  const siteBuilders = [
    B887BasementData,
    B887CentralPlantData,
    B885Cage1Data,
    B885Cage2Data,
    B890Data,
    B889Data,
  ];

  let firstId = null;
  siteBuilders.forEach((fn, i) => {
    const id = 'site-' + (Date.now() + i); // unique IDs
    SITES[id] = fn();
    if (!firstId) firstId = id;
  });

  activeSite = firstId;
  renderSiteTabs();
  loadSiteIntoForms(firstId);
  updateSiteLabels();
  calcPipe();
  buildAllSitesSummary();
  buildSiteFocusSummary();
});
</script>
</body>
</html>
