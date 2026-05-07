[fresha-hkd-calculator.html](https://github.com/user-attachments/files/27463953/fresha-hkd-calculator.html)
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Fresha Terminal Calculator</title>
<style>
*{box-sizing:border-box;margin:0;padding:0;}
body{font-family:-apple-system,BlinkMacSystemFont,"Segoe UI",Helvetica,Arial,sans-serif;background:#ede9fe;color:#111827;min-height:100vh;padding:2rem 1rem;}
:root{
  --bg:#fff;--bg2:#f7f5ff;--bg3:#ede9fe;
  --text:#111827;--text2:#6b7280;--text3:#9ca3af;
  --border:rgba(0,0,0,0.08);--border2:rgba(0,0,0,0.15);
  --rad:8px;--radlg:12px;
  --purple:#7C3AED;--purple-lt:#EDE9FE;--purple-mid:#6D28D9;--purple-dk:#4C1D95;--purple-text:#5B21B6;
  --teal-mid:#1D9E75;--green:#0F6E56;--navy:#0D1B2A;
}
.page{max-width:980px;margin:0 auto;}
.topbar{display:flex;align-items:center;justify-content:space-between;margin-bottom:1.5rem;}
.topbar-title{font-size:17px;font-weight:600;color:#4C1D95;}
.topbar-sub{font-size:12px;color:#7C3AED;margin-top:3px;}
.dot{display:inline-block;width:8px;height:8px;background:#7C3AED;border-radius:50%;margin-right:6px;}
.tab-row{display:flex;gap:6px;margin-bottom:1.5rem;}
button{cursor:pointer;font-family:inherit;}
.tab{background:rgba(255,255,255,0.6);border:0.5px solid rgba(109,40,217,0.25);border-radius:var(--rad);padding:8px 18px;font-size:13px;color:#5B21B6;transition:all .15s;}
.tab:hover{background:rgba(255,255,255,0.85);}
.tab.active{background:#fff;border-color:#fff;color:#4C1D95;font-weight:600;}
.view{display:none;}.view.show{display:block;}

/* Cards */
.card{background:var(--bg);border:0.5px solid var(--border);border-radius:var(--radlg);padding:1.25rem 1.5rem;margin-bottom:1.1rem;}
.card-title{font-size:13px;font-weight:600;color:var(--text);margin-bottom:1rem;padding-bottom:10px;border-bottom:0.5px solid var(--border);}
.card-title span{font-size:11px;font-weight:400;color:var(--text3);margin-left:8px;}

/* Fields */
.fields-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(175px,1fr));gap:12px;}
.cfield{display:flex;flex-direction:column;gap:5px;}
.cfield label,.field label{font-size:11px;font-weight:500;color:var(--text2);}
.cfield input{border:0.5px solid var(--border2);border-radius:var(--rad);padding:8px 11px;font-size:13px;color:var(--text);background:var(--bg);width:100%;}
.cfield input:focus{outline:none;border-color:var(--purple);box-shadow:0 0 0 2px rgba(124,58,237,.1);}
.chint{font-size:10px;color:var(--text3);margin-top:2px;}

/* Admin tables */
.feat-admin{width:100%;border-collapse:collapse;font-size:12px;}
.feat-admin th{text-align:left;font-size:11px;font-weight:600;color:var(--text2);padding:7px 8px;border-bottom:0.5px solid var(--border);background:var(--bg2);}
.feat-admin td{padding:7px 8px;border-bottom:0.5px solid var(--border);vertical-align:middle;}
.feat-admin tr:last-child td{border-bottom:none;}
.feat-admin input[type=number],.feat-admin input[type=text]{width:88px;border:0.5px solid var(--border2);border-radius:var(--rad);padding:5px 8px;font-size:12px;color:var(--text);background:var(--bg);}
.feat-admin input[type=number]:focus,.feat-admin input[type=text]:focus{outline:none;border-color:var(--purple);}
.feat-admin input[type=checkbox]{width:16px;height:16px;cursor:pointer;accent-color:var(--purple);}

/* Toggle row */
.toggle-row{display:flex;align-items:center;gap:8px;margin-bottom:12px;}
.toggle-row label{font-size:13px;color:var(--text);cursor:pointer;}
.toggle-row input[type=checkbox]{width:16px;height:16px;accent-color:var(--purple);}

/* Save button */
.save-btn{background:var(--purple);color:#fff;border:none;border-radius:var(--rad);padding:10px 22px;font-size:13px;font-weight:600;transition:opacity .15s;}
.save-btn:hover{opacity:.88;}
.save-btn:active{transform:scale(.98);}
.toast{display:inline-block;margin-left:12px;font-size:12px;color:var(--purple);opacity:0;transition:opacity .3s;}
.toast.show{opacity:1;}

/* Admin logo */
.logo-admin-wrap{display:flex;align-items:center;gap:14px;padding:.75rem 0;}
.logo-preview-admin{width:64px;height:64px;border-radius:var(--rad);border:0.5px solid var(--border2);background:var(--bg2);display:flex;align-items:center;justify-content:center;overflow:hidden;flex-shrink:0;}
.logo-preview-admin img{width:100%;height:100%;object-fit:contain;}
.upload-btn{background:transparent;border:0.5px solid var(--border2);border-radius:var(--rad);padding:8px 14px;font-size:12px;color:var(--text2);transition:all .15s;}
.upload-btn:hover{background:var(--bg2);border-color:var(--purple);color:var(--purple);}
.remove-btn{background:transparent;border:none;font-size:12px;color:#dc2626;padding:4px 8px;}
.remove-btn:hover{text-decoration:underline;}
#logo-upload{display:none;}

/* Note rows */
.note-row{border:0.5px solid var(--border);border-radius:var(--rad);padding:10px 12px;margin-bottom:10px;background:var(--bg2);}
.note-row-grid{display:grid;grid-template-columns:1fr 2fr;gap:10px;}
.field{display:flex;flex-direction:column;gap:5px;}
.field input,.field textarea{border:0.5px solid var(--border2);border-radius:var(--rad);padding:8px 10px;font-size:13px;color:var(--text);background:var(--bg);width:100%;}
.field input:focus,.field textarea:focus{outline:none;border-color:var(--purple);}
.field textarea{resize:vertical;min-height:54px;font-family:inherit;line-height:1.5;}

/* Preview box */
.preview-box{margin-top:10px;padding:10px 12px;background:var(--bg2);border-radius:var(--rad);font-size:12px;color:var(--text2);}

/* Banner */
.banner{background:linear-gradient(135deg,#2d1165 0%,#4C1D95 50%,#6D28D9 100%);border-radius:var(--radlg);margin-bottom:1.25rem;overflow:hidden;}
.banner-inner{padding:1.5rem 2rem;display:flex;align-items:center;justify-content:space-between;gap:1rem;}
.banner-left{display:flex;align-items:center;gap:1.25rem;flex:1;}
.logo-area{width:72px;height:72px;border-radius:var(--radlg);background:rgba(255,255,255,0.12);border:1px solid rgba(255,255,255,0.2);display:flex;align-items:center;justify-content:center;overflow:hidden;flex-shrink:0;cursor:pointer;position:relative;}
.logo-area img{width:100%;height:100%;object-fit:contain;}
.logo-placeholder{display:flex;flex-direction:column;align-items:center;gap:4px;}
.logo-placeholder span{font-size:9px;color:rgba(255,255,255,0.5);text-align:center;}
.logo-hover{position:absolute;inset:0;background:rgba(0,0,0,0.45);display:none;align-items:center;justify-content:center;font-size:10px;color:#fff;text-align:center;}
.logo-area:hover .logo-hover{display:flex;}
.banner-partner{font-size:13px;color:#c4b5fd;margin-bottom:4px;font-weight:500;}
.banner-t{font-size:20px;font-weight:600;color:#fff;letter-spacing:-.3px;}
.banner-s{font-size:12px;color:#ddd6fe;margin-top:4px;}
.badge-conf{background:rgba(255,255,255,0.15);color:#fff;font-size:10px;font-weight:600;padding:5px 12px;border-radius:20px;white-space:nowrap;border:0.5px solid rgba(255,255,255,0.25);flex-shrink:0;}
.fresha-wordmark{font-size:11px;color:rgba(255,255,255,0.35);font-weight:600;letter-spacing:.05em;text-align:right;padding:0 2rem .75rem;margin-top:-.5rem;}

/* Section label */
.slabel{font-size:10px;font-weight:600;letter-spacing:.09em;text-transform:uppercase;color:var(--text2);margin-bottom:9px;padding-left:2px;}
.slabel-hint{font-size:10px;text-transform:none;letter-spacing:0;color:var(--text3);margin-left:6px;font-weight:400;}

/* Rate table */
.rate-table-wrap{background:var(--bg);border:0.5px solid var(--border);border-radius:var(--radlg);overflow:hidden;margin-bottom:1.25rem;}
.rate-table-wrap table{width:100%;border-collapse:collapse;font-size:12px;table-layout:fixed;}
.rate-table-wrap thead th{font-size:10px;font-weight:600;color:var(--text2);padding:10px 12px;border-bottom:0.5px solid var(--border);background:var(--bg2);text-align:right;white-space:nowrap;}
.rate-table-wrap thead th:first-child{text-align:left;}
.rate-table-wrap tbody td{padding:11px 12px;text-align:right;border-bottom:0.5px solid var(--border);vertical-align:middle;}
.rate-table-wrap tbody td:first-child{text-align:left;}
.rate-table-wrap tbody tr:last-child td{border-bottom:none;}
.rate-table-wrap tbody tr:hover{background:var(--bg2);}

/* Feature table */
.twrap{background:var(--bg);border:0.5px solid var(--border);border-radius:var(--radlg);overflow:hidden;margin-bottom:1.25rem;}
table.ct{width:100%;border-collapse:collapse;font-size:12px;table-layout:fixed;}
table.ct th{font-size:10px;font-weight:600;color:var(--text2);text-align:right;padding:10px 10px;border-bottom:0.5px solid var(--border);background:var(--bg2);white-space:nowrap;overflow:hidden;text-overflow:ellipsis;}
table.ct th:first-child{text-align:left;padding-left:1.25rem;}
table.ct td{padding:10px 10px;text-align:right;border-bottom:0.5px solid var(--border);vertical-align:middle;overflow:hidden;text-overflow:ellipsis;}
table.ct td:first-child{text-align:left;padding-left:1.25rem;}
table.ct tr:last-child td{border-bottom:none;}
table.ct tbody tr:hover{background:var(--bg2);}
.fname{font-weight:600;font-size:12px;}.fbasis{font-size:10px;color:var(--text3);margin-top:2px;}
.on-b{color:var(--teal-mid);font-size:11px;font-weight:600;}.off-b{color:var(--text3);font-size:11px;}
.ep{color:var(--purple-text);font-weight:600;}
table.ct tfoot td{padding:11px 10px;font-weight:600;font-size:12px;border-top:1px solid var(--border2);background:var(--bg2);text-align:right;}
table.ct tfoot td:first-child{text-align:left;padding-left:1.25rem;}

/* SMS / feature cards */
.feature-card{background:var(--bg);border:0.5px solid var(--border);border-radius:var(--radlg);padding:1.1rem 1.5rem;margin-bottom:1.25rem;display:flex;align-items:center;justify-content:space-between;flex-wrap:wrap;gap:1rem;}
.feature-card-label{font-size:13px;font-weight:600;color:var(--text);margin-bottom:4px;}
.feature-card-sub{font-size:12px;color:var(--text2);}
.feature-card-value{font-size:24px;font-weight:600;color:var(--purple-text);white-space:nowrap;text-align:right;}
.feature-card-value-label{font-size:11px;color:var(--text2);margin-bottom:3px;text-align:right;}

/* Savings box */
.sbox{background:var(--purple-lt);border:0.5px solid #c4b5fd;border-radius:var(--radlg);padding:1.25rem 1.75rem;display:flex;align-items:center;justify-content:space-between;margin-bottom:1.25rem;gap:1rem;}
.slbl{font-size:14px;font-weight:600;color:var(--purple-dk);}
.ssub{font-size:11px;color:var(--purple-text);margin-top:4px;}
.samt{font-size:28px;font-weight:700;color:var(--purple-dk);white-space:nowrap;}

/* Notes */
.ngrid{display:grid;grid-template-columns:repeat(auto-fit,minmax(260px,1fr));gap:9px;margin-bottom:1.25rem;}
.ncard{background:var(--bg);border:0.5px solid var(--border);border-left:2.5px solid var(--purple);border-radius:0 var(--rad) var(--rad) 0;padding:.8rem 1rem;}
.ntitle{font-size:12px;font-weight:600;color:var(--text);margin-bottom:4px;}
.nbody{font-size:12px;color:var(--text2);line-height:1.55;}

/* Footer */
.cfooter{text-align:center;font-size:11px;color:var(--text3);padding:1rem 0 .5rem;border-top:0.5px solid var(--border);}

/* Colours */
.green{color:#1D9E75;font-weight:600;}
.red{color:#dc2626;}

@media(max-width:620px){
  .banner-inner{flex-direction:column;align-items:flex-start;}
  .sbox{flex-direction:column;align-items:flex-start;}
}
/* Export button */
.export-btn{background:#fff;border:0.5px solid rgba(109,40,217,0.3);border-radius:var(--rad);padding:8px 16px;font-size:13px;color:var(--purple-text);font-weight:500;display:flex;align-items:center;gap:7px;transition:all .15s;cursor:pointer;}
.export-btn:hover{background:var(--purple-lt);border-color:var(--purple);}
.export-btn svg{flex-shrink:0;}
.no-print{display:flex;}

@media print{
  body{background:#fff;padding:0;}
  .topbar,.tab-row,#view-admin,.no-print{display:none!important;}
  #view-client{display:block!important;}
  .banner{-webkit-print-color-adjust:exact;print-color-adjust:exact;}
  .cfield input{border:none;padding:0;font-size:13px;}
  .card{border:0.5px solid #e5e7eb;box-shadow:none;}
}
</style>
</head>
<body>
<div class="page">

<div class="topbar">
  <div>
    <div class="topbar-title"><span class="dot"></span>Fresha Terminal Calculator</div>
    <div class="topbar-sub">Manage rates in Admin &bull; Present to clients in Client view</div>
  </div>
</div>

<div class="tab-row">
  <button class="tab active" onclick="switchTab('admin',this)">Admin settings</button>
  <button class="tab" onclick="switchTab('client',this)">Client calculator</button>
</div>

<!-- ═══════════════════════════════════ ADMIN VIEW ═══════════════════════════════════ -->
<div id="view-admin" class="view show">

  <!-- Logo -->
  <div class="card">
    <div class="card-title">Partner logo</div>
    <div class="logo-admin-wrap">
      <div class="logo-preview-admin" id="admin-logo-preview">
        <svg width="28" height="28" viewBox="0 0 24 24" fill="none" stroke="#9ca3af" stroke-width="1.5"><rect x="3" y="3" width="18" height="18" rx="2"/><circle cx="8.5" cy="8.5" r="1.5"/><path d="M21 15l-5-5L5 21"/></svg>
      </div>
      <div>
        <div style="font-size:13px;font-weight:500;color:var(--text);margin-bottom:4px;">Partner logo</div>
        <div style="font-size:12px;color:var(--text2);margin-bottom:10px;">Appears in the banner on the client view. PNG or JPG recommended.</div>
        <div style="display:flex;align-items:center;gap:8px;">
          <button class="upload-btn" onclick="document.getElementById('logo-upload').click()">Upload logo</button>
          <button class="remove-btn" id="remove-logo-btn" style="display:none;" onclick="removeLogo()">Remove</button>
        </div>
      </div>
    </div>
    <input type="file" id="logo-upload" accept="image/*" onchange="handleLogoUpload(event)">
  </div>

  <!-- Terminal rates -->
  <div class="card">
    <div class="card-title">Terminal rates</div>
    <table class="feat-admin">
      <thead>
        <tr>
          <th style="width:18%">Type</th>
          <th>RRP rate (%)</th>
          <th>RRP fixed fee (HKD)</th>
          <th>Exclusive rate (%)</th>
          <th>Exclusive fixed fee (HKD)</th>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td style="font-weight:600;">In-store</td>
          <td><input type="number" id="a-rrp" step="0.01" min="0" max="100"></td>
          <td><input type="number" id="a-rrp-fixed" step="0.01" min="0"></td>
          <td><input type="number" id="a-instore-excl" step="0.01" min="0" max="100"></td>
          <td><input type="number" id="a-instore-excl-fixed" step="0.01" min="0"></td>
        </tr>
        <tr>
          <td style="font-weight:600;">Online deposit</td>
          <td><input type="number" id="a-online-rrp" step="0.01" min="0" max="100"></td>
          <td><input type="number" id="a-online-rrp-fixed" step="0.01" min="0"></td>
          <td><input type="number" id="a-online-excl" step="0.01" min="0" max="100"></td>
          <td><input type="number" id="a-online-excl-fixed" step="0.01" min="0"></td>
        </tr>
      </tbody>
    </table>
    <div class="toggle-row" style="margin-top:12px;">
      <input type="checkbox" id="a-show-online-rate">
      <label for="a-show-online-rate">Show online deposit rate on client view</label>
    </div>
  </div>

  <!-- Feature pricing -->
  <div class="card">
    <div class="card-title">Feature pricing</div>
    <table class="feat-admin">
      <thead>
        <tr>
          <th style="width:20%">Feature</th>
          <th style="width:14%">Basis</th>
          <th style="width:8%">Active?</th>
          <th>Original (HKD)</th>
          <th>Current (HKD)</th>
          <th>Exclusive (HKD)</th>
        </tr>
      </thead>
      <tbody id="admin-feat-body"></tbody>
    </table>
  </div>

  <!-- SMS Marketing Credits -->
  <div class="card">
    <div class="card-title">SMS marketing credits <span>hidden from client when off</span></div>
    <div class="toggle-row">
      <input type="checkbox" id="a-sms-enabled">
      <label for="a-sms-enabled">Show SMS credits section on client view</label>
    </div>
    <div id="sms-admin-fields" style="display:none;">
      <table class="feat-admin">
        <thead><tr><th>Field</th><th>Value</th><th>Notes</th></tr></thead>
        <tbody>
          <tr>
            <td>Credit value (HKD)</td>
            <td><input type="number" id="a-sms-value" step="0.01" min="0" placeholder="50.00"></td>
            <td style="font-size:11px;color:var(--text3);">Monthly dollar value of SMS credits included</td>
          </tr>
        </tbody>
      </table>
      <div class="preview-box">Preview: <strong id="sms-admin-preview">—</strong></div>
    </div>
  </div>

  <!-- SMS Quota -->
  <div class="card">
    <div class="card-title">SMS quota <span>hidden from client when off</span></div>
    <div class="toggle-row">
      <input type="checkbox" id="a-smsq-enabled">
      <label for="a-smsq-enabled">Show SMS quota section on client view</label>
    </div>
    <div id="smsq-admin-fields" style="display:none;">
      <table class="feat-admin">
        <thead><tr><th>Field</th><th>Value</th><th>Notes</th></tr></thead>
        <tbody>
          <tr>
            <td>SMS quota per bookable staff</td>
            <td><input type="number" id="a-smsq-quota" step="1" min="1" value="20"></td>
            <td style="font-size:11px;color:var(--text3);">Total = quota &times; bookable staff</td>
          </tr>
        </tbody>
      </table>
      <div class="preview-box">Preview: <strong id="smsq-admin-preview">—</strong></div>
    </div>
  </div>

  <!-- Notes -->
  <div class="card">
    <div class="card-title">Key notes for account managers</div>
    <div id="admin-notes-body"></div>
  </div>

  <div style="display:flex;align-items:center;padding-bottom:.5rem;">
    <button class="save-btn" onclick="saveSettings()">Save all changes</button>
    <span class="toast" id="toast">&#10003;&nbsp;Saved</span>
  </div>

</div>

<!-- ═══════════════════════════════════ CLIENT VIEW ═══════════════════════════════════ -->
<div id="view-client" class="view">

  <!-- Export button row -->
  <div class="no-print" style="justify-content:flex-end;margin-bottom:12px;">
    <button class="export-btn" onclick="exportPDF()">
      <svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M21 15v4a2 2 0 01-2 2H5a2 2 0 01-2-2v-4"/><polyline points="7 10 12 15 17 10"/><line x1="12" y1="15" x2="12" y2="3"/></svg>
      Export to PDF
    </button>
  </div>

  <!-- Banner -->
  <div class="banner">
    <div class="banner-inner">
      <div class="banner-left">
        <div class="logo-area" onclick="document.getElementById('logo-upload').click()" title="Click to upload logo">
          <div class="logo-placeholder" id="logo-placeholder">
            <svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="rgba(255,255,255,0.5)" stroke-width="1.5"><rect x="3" y="3" width="18" height="18" rx="2"/><circle cx="8.5" cy="8.5" r="1.5"/><path d="M21 15l-5-5L5 21"/></svg>
            <span>Add logo</span>
          </div>
          <img id="client-logo-img" src="" style="display:none;">
          <div class="logo-hover">Change<br>logo</div>
        </div>
        <div>
          <div class="banner-partner" id="banner-partner-name">Partner</div>
          <div class="banner-t">Fresha &amp; <span id="banner-business-name">Partner</span></div>
          <div class="banner-s">Exclusive Commercial Proposal</div>
        </div>
      </div>
      <span class="badge-conf">Confidential</span>
    </div>
    <div class="fresha-wordmark">powered by Fresha</div>
  </div>

  <!-- Client details -->
  <div class="slabel">Client details</div>
  <div class="card">
    <div class="fields-grid">
      <div class="cfield"><label>Partner name</label><input id="c-partner" value="Partner" oninput="renderClient()"></div>
      <div class="cfield"><label>Business partner name (for title)</label><input id="c-business-name" value="Partner" oninput="renderClient()"></div>
      <div class="cfield"><label>Date</label><input id="c-date" value=""></div>
      <div class="cfield"><label>Prepared by</label><input id="c-preparer" placeholder="Your name"></div>
    </div>
  </div>

  <!-- Business inputs -->
  <div class="slabel">Business inputs <span class="slabel-hint">— use peak month as reference</span></div>
  <div class="card">
    <div class="fields-grid">
      <div class="cfield"><label># of bookable staff</label><input type="number" id="c-staff" value="8" min="1" oninput="renderClient()"></div>
      <div class="cfield"><label># of locations</label><input type="number" id="c-locs" value="2" min="1" oninput="renderClient()"></div>
      <div class="cfield"><label>Monthly appointments</label><input type="number" id="c-appts" value="1020" oninput="renderClient()"><span class="chint">Peak month recommended</span></div>
      <div class="cfield"><label>Monthly GMV (HKD)</label><input type="number" id="c-gmv" value="73284" oninput="renderClient()"></div>
      <div class="cfield"><label>Card transaction volume (HKD)</label><input type="number" id="c-cardvol" value="20942" oninput="renderClient()"><span class="chint">Avg last 3–6 months from Payments Summary</span></div>
    </div>
  </div>

  <!-- Terminal rate analysis -->
  <div class="slabel">Terminal rate analysis</div>
  <div id="c-rates" style="margin-bottom:1.25rem;"></div>

  <!-- Feature pricing -->
  <div class="slabel">Feature pricing comparison</div>
  <div class="twrap">
    <table class="ct">
      <colgroup>
        <col style="width:20%"><col style="width:7%">
        <col style="width:9%"><col style="width:10%">
        <col style="width:9%"><col style="width:10%">
        <col style="width:12%"><col style="width:12%"><col style="width:11%">
      </colgroup>
      <thead>
        <tr>
          <th>Feature</th><th>Active?</th>
          <th>Original</th><th>Cost @ orig</th>
          <th>Current</th><th>Cost @ curr</th>
          <th style="color:var(--purple-text);">Exclusive</th>
          <th style="color:var(--purple-text);">Cost @ excl</th>
          <th style="color:#1D9E75;">Monthly saving</th>
        </tr>
      </thead>
      <tbody id="c-feat-body"></tbody>
      <tfoot id="c-feat-foot"></tfoot>
    </table>
  </div>

  <!-- SMS Credits -->
  <div id="c-sms-section" style="display:none;">
    <div class="slabel">SMS marketing credits</div>
    <div class="feature-card">
      <div>
        <div class="feature-card-label">SMS marketing credits included</div>
        <div class="feature-card-sub" id="c-sms-desc">Monthly SMS marketing credits included in your plan</div>
      </div>
      <div>
        <div class="feature-card-value-label">Monthly credit value</div>
        <div class="feature-card-value" id="c-sms-value"></div>
      </div>
    </div>
  </div>

  <!-- SMS Quota -->
  <div id="c-smsq-section" style="display:none;">
    <div class="slabel">SMS quota</div>
    <div class="feature-card">
      <div>
        <div class="feature-card-label">SMS quota included</div>
        <div class="feature-card-sub" id="c-smsq-desc"></div>
      </div>
      <div>
        <div class="feature-card-value-label">Total monthly credits</div>
        <div class="feature-card-value" id="c-smsq-total"></div>
      </div>
    </div>
  </div>

  <!-- Savings -->
  <div id="c-savings"></div>

  <!-- Key notes -->
  <div class="slabel">Key notes</div>
  <div class="ngrid" id="c-notes"></div>

  <div class="cfooter">Confidential &mdash; Prepared for <span id="c-footer-partner">Partner</span> by Fresha Hong Kong</div>

</div>
</div>

<script>
const hkd = n => 'HKD\u00a0' + parseFloat(n).toLocaleString('en-HK',{minimumFractionDigits:2,maximumFractionDigits:2});
const d2  = n => 'HK$' + parseFloat(n).toLocaleString('en-HK',{minimumFractionDigits:2,maximumFractionDigits:2});
const fmtRate = (r, f) => f > 0 ? r.toFixed(2) + '% + HK$' + f.toFixed(2) : r.toFixed(2) + '%';

const DEFAULT = {
  rates: {
    rrp: 3.30,         rrpFixed: 2.30,
    instore: 2.40,     instoreFixed: 0.00,
    online: 3.30,      onlineFixed: 2.30,
    onlineExcl: 2.40,  onlineExclFixed: 0.00,
    showOnline: false
  },
  features: [
    {name:'Subscription',        basis:'per location / month',       on:true,  orig:99.95,  curr:99.95,  excl:99.95,  mult:'locs'},
    {name:'Loyalty',             basis:'per location / month',       on:true,  orig:450.00, curr:450.00, excl:450.00, mult:'locs'},
    {name:'Google Boost',        basis:'per location / month',       on:true,  orig:95.95,  curr:95.95,  excl:95.95,  mult:'locs'},
    {name:'Insights',            basis:'per location / month',       on:true,  orig:79.00,  curr:79.00,  excl:79.00,  mult:'locs'},
    {name:'Terminal Device',     basis:'one time fee',               on:false, orig:2599,   curr:2599,   excl:null,   mult:1, oneTime:true},
  ],
  notes: [
    {title:'Terminal rate impact',      body:'Use peak sales as reference. The rate difference is minimal — Fresha add-ons more than absorb it.'},
    {title:'Settlement period',         body:'T+1 — partners receive payout on the next working day.'},
    {title:'Refund policy',             body:'Refunds via Fresha incur a fee. To avoid this, refunds can be issued via Cash or FPS.'},
    {title:'Card acceptance',           body:'Accepts Visa, Mastercard, Amex, Discover, and Diners Club International.'},
    {title:'Card usage % reference',    body:"Check partner's Payments Summary report. Average last 3–6 months for accuracy."},
    {title:'When to show pricing',      body:'Hide Original / Current columns for sharp partners. Lead with Exclusive pricing and savings.'},
  ],
  sms:      {enabled: false, creditValue: 50.00},
  smsQuota: {enabled: false, quota: 20},
  logoData: null
};

const STORE_KEY = 'fresha-hk-calc-v1';
let S = JSON.parse(JSON.stringify(DEFAULT));

function loadSettings() {
  try {
    const raw = localStorage.getItem(STORE_KEY);
    if (raw) {
      const saved = JSON.parse(raw);
      S = Object.assign({}, DEFAULT, saved);
      S.rates    = Object.assign({}, DEFAULT.rates,    saved.rates    || {});
      S.sms      = Object.assign({}, DEFAULT.sms,      saved.sms      || {});
      S.smsQuota = Object.assign({}, DEFAULT.smsQuota, saved.smsQuota || {});
      if (saved.features) S.features = saved.features;
      if (saved.notes)    S.notes    = saved.notes;
    }
  } catch(e) {}
  const today = new Date().toLocaleDateString('en-HK',{day:'numeric',month:'long',year:'numeric'});
  document.getElementById('c-date').value = today;
  renderAdmin();
  renderClient();
  applyLogo(S.logoData);
}

function saveSettings() {
  collectAdmin();
  try { localStorage.setItem(STORE_KEY, JSON.stringify(S)); } catch(e) {}
  const t = document.getElementById('toast');
  t.classList.add('show');
  setTimeout(() => t.classList.remove('show'), 2200);
  renderClient();
}

// ── Logo ─────────────────────────────────────────────────────────────────────
function handleLogoUpload(e) {
  const file = e.target.files[0];
  if (!file) return;
  const reader = new FileReader();
  reader.onload = ev => {
    S.logoData = ev.target.result;
    applyLogo(S.logoData);
    try { localStorage.setItem(STORE_KEY, JSON.stringify(S)); } catch(err) {}
  };
  reader.readAsDataURL(file);
  e.target.value = '';
}

function applyLogo(data) {
  const img       = document.getElementById('client-logo-img');
  const ph        = document.getElementById('logo-placeholder');
  const adminPrev = document.getElementById('admin-logo-preview');
  const removeBtn = document.getElementById('remove-logo-btn');
  if (data) {
    img.src = data; img.style.display = 'block'; ph.style.display = 'none';
    adminPrev.innerHTML = '<img src="' + data + '" style="width:100%;height:100%;object-fit:contain;">';
    removeBtn.style.display = 'inline-block';
  } else {
    img.style.display = 'none'; ph.style.display = 'flex';
    adminPrev.innerHTML = '<svg width="28" height="28" viewBox="0 0 24 24" fill="none" stroke="#9ca3af" stroke-width="1.5"><rect x="3" y="3" width="18" height="18" rx="2"/><circle cx="8.5" cy="8.5" r="1.5"/><path d="M21 15l-5-5L5 21"/></svg>';
    removeBtn.style.display = 'none';
  }
}

function removeLogo() {
  S.logoData = null;
  applyLogo(null);
  try { localStorage.setItem(STORE_KEY, JSON.stringify(S)); } catch(e) {}
}

// ── Admin render ─────────────────────────────────────────────────────────────
function renderAdmin() {
  document.getElementById('a-rrp').value               = S.rates.rrp;
  document.getElementById('a-rrp-fixed').value          = S.rates.rrpFixed;
  document.getElementById('a-instore-excl').value       = S.rates.instore;
  document.getElementById('a-instore-excl-fixed').value = S.rates.instoreFixed;
  document.getElementById('a-online-rrp').value         = S.rates.online;
  document.getElementById('a-online-rrp-fixed').value   = S.rates.onlineFixed;
  document.getElementById('a-online-excl').value        = S.rates.onlineExcl;
  document.getElementById('a-online-excl-fixed').value  = S.rates.onlineExclFixed;
  document.getElementById('a-show-online-rate').checked = S.rates.showOnline;

  document.getElementById('admin-feat-body').innerHTML = S.features.map((f,i) => {
    if (f.oneTime) return '<tr><td>' + f.name + '</td><td style="font-size:11px;color:var(--text3);">one time</td><td><input type="checkbox" id="ach-' + i + '" ' + (f.on?'checked':'') + '></td><td><input type="number" id="ao-' + i + '" value="' + f.orig + '" step="0.01" min="0"></td><td><input type="number" id="ac-' + i + '" value="' + (f.curr != null ? f.curr : '') + '" step="0.01" min="0"></td><td style="font-size:11px;color:var(--text3);">n/a</td></tr>';
    return '<tr><td>' + f.name + '</td><td style="font-size:11px;color:var(--text3);">' + (f.basis.includes('staff') ? 'per staff' : 'per location') + '</td><td><input type="checkbox" id="ach-' + i + '" ' + (f.on?'checked':'') + '></td><td><input type="number" id="ao-' + i + '" value="' + f.orig + '" step="0.01" min="0"></td><td><input type="number" id="ac-' + i + '" value="' + (f.curr != null ? f.curr : '') + '" step="0.01" min="0" placeholder="\u2014"></td><td><input type="number" id="ae-' + i + '" value="' + (f.excl != null ? f.excl : '') + '" step="0.01" min="0" placeholder="\u2014"></td></tr>';
  }).join('');

  const smsChk    = document.getElementById('a-sms-enabled');
  const smsFields = document.getElementById('sms-admin-fields');
  smsChk.checked  = S.sms.enabled;
  smsFields.style.display = S.sms.enabled ? 'block' : 'none';
  document.getElementById('a-sms-value').value = S.sms.creditValue;
  smsChk.onchange = () => { smsFields.style.display = smsChk.checked ? 'block' : 'none'; updateSmsPreviews(); };
  document.getElementById('a-sms-value').oninput = updateSmsPreviews;

  const smsqChk    = document.getElementById('a-smsq-enabled');
  const smsqFields = document.getElementById('smsq-admin-fields');
  smsqChk.checked  = S.smsQuota.enabled;
  smsqFields.style.display = S.smsQuota.enabled ? 'block' : 'none';
  document.getElementById('a-smsq-quota').value = S.smsQuota.quota;
  smsqChk.onchange = () => { smsqFields.style.display = smsqChk.checked ? 'block' : 'none'; updateSmsPreviews(); };
  document.getElementById('a-smsq-quota').oninput = updateSmsPreviews;

  updateSmsPreviews();

  document.getElementById('admin-notes-body').innerHTML = S.notes.map((n,i) =>
    '<div class="note-row"><div class="note-row-grid"><div class="field"><label>Note title</label><input type="text" id="nt-' + i + '" value="' + n.title.replace(/"/g,'&quot;') + '"></div><div class="field"><label>Note body</label><textarea id="nb-' + i + '">' + n.body + '</textarea></div></div></div>'
  ).join('');
}

function updateSmsPreviews() {
  const staff = Math.max(1, parseInt(document.getElementById('c-staff').value) || 8);
  const val   = parseFloat(document.getElementById('a-sms-value').value) || 0;
  const quota = parseInt(document.getElementById('a-smsq-quota').value) || 20;
  const el1 = document.getElementById('sms-admin-preview');
  const el2 = document.getElementById('smsq-admin-preview');
  if (el1) el1.textContent = 'Monthly credit value: ' + hkd(val);
  if (el2) el2.textContent = quota + ' credits \u00d7 ' + staff + ' staff = ' + (quota * staff) + ' total credits';
}

// ── Collect admin ─────────────────────────────────────────────────────────────
function collectAdmin() {
  S.rates.rrp             = parseFloat(document.getElementById('a-rrp').value)               || 3.30;
  S.rates.rrpFixed        = parseFloat(document.getElementById('a-rrp-fixed').value)          || 2.30;
  S.rates.instore         = parseFloat(document.getElementById('a-instore-excl').value)       || 2.40;
  S.rates.instoreFixed    = parseFloat(document.getElementById('a-instore-excl-fixed').value) || 0;
  S.rates.online          = parseFloat(document.getElementById('a-online-rrp').value)         || 3.30;
  S.rates.onlineFixed     = parseFloat(document.getElementById('a-online-rrp-fixed').value)   || 2.30;
  S.rates.onlineExcl      = parseFloat(document.getElementById('a-online-excl').value)        || 2.40;
  S.rates.onlineExclFixed = parseFloat(document.getElementById('a-online-excl-fixed').value)  || 0;
  S.rates.showOnline      = document.getElementById('a-show-online-rate').checked;

  S.features.forEach((f,i) => {
    const chk = document.getElementById('ach-' + i);
    const ob  = document.getElementById('ao-' + i);
    const cb  = document.getElementById('ac-' + i);
    const eb  = document.getElementById('ae-' + i);
    if (chk) f.on   = chk.checked;
    if (ob)  f.orig = parseFloat(ob.value) || 0;
    if (cb)  f.curr = cb.value === '' ? null : parseFloat(cb.value);
    if (eb)  f.excl = eb.value === '' ? null : parseFloat(eb.value);
  });

  S.sms.enabled     = document.getElementById('a-sms-enabled').checked;
  S.sms.creditValue = parseFloat(document.getElementById('a-sms-value').value) || 0;
  S.smsQuota.enabled= document.getElementById('a-smsq-enabled').checked;
  S.smsQuota.quota  = parseInt(document.getElementById('a-smsq-quota').value) || 20;

  S.notes.forEach((n,i) => {
    const t = document.getElementById('nt-' + i);
    const b = document.getElementById('nb-' + i);
    if (t) n.title = t.value;
    if (b) n.body  = b.value;
  });
}

// ── Client render ─────────────────────────────────────────────────────────────
function renderClient() {
  const staff   = Math.max(1, parseInt(document.getElementById('c-staff').value)   || 8);
  const locs    = Math.max(1, parseInt(document.getElementById('c-locs').value)     || 2);
  const cardvol = parseFloat(document.getElementById('c-cardvol').value)            || 20942;
  const partner = document.getElementById('c-partner').value || 'Partner';

  document.getElementById('c-footer-partner').textContent  = partner;
  document.getElementById('banner-partner-name').textContent = partner;
  const bizName = document.getElementById('c-business-name').value || partner;
  document.getElementById('banner-business-name').textContent = bizName;

  const txns = Math.round(cardvol / 80);
  const rrpInstoreCost  = cardvol * S.rates.rrp / 100      + S.rates.rrpFixed * txns;
  const exclInstoreCost = cardvol * S.rates.instore / 100  + S.rates.instoreFixed * txns;
  const instoreSaving   = rrpInstoreCost - exclInstoreCost;
  const rrpOnlineCost   = cardvol * S.rates.online / 100   + S.rates.onlineFixed * txns;
  const exclOnlineCost  = cardvol * S.rates.onlineExcl / 100 + S.rates.onlineExclFixed * txns;
  const onlineSaving    = rrpOnlineCost - exclOnlineCost;

  const onlineRow = S.rates.showOnline
    ? '<tr><td style="padding:11px 12px;"><div class="fname">Online deposit</div><div class="fbasis">transaction fee</div></td>'
      + '<td style="padding:11px 12px;text-align:right;">' + fmtRate(S.rates.online, S.rates.onlineFixed) + '</td>'
      + '<td style="padding:11px 12px;text-align:right;">' + hkd(rrpOnlineCost) + '</td>'
      + '<td style="padding:11px 12px;text-align:right;color:var(--purple-text);font-weight:600;">' + fmtRate(S.rates.onlineExcl, S.rates.onlineExclFixed) + '</td>'
      + '<td style="padding:11px 12px;text-align:right;color:var(--purple-text);font-weight:600;">' + hkd(exclOnlineCost) + '</td>'
      + '<td style="padding:11px 12px;text-align:right;color:#1D9E75;font-weight:600;">' + hkd(onlineSaving) + '<div style="font-size:10px;font-weight:400;color:#1D9E75;">per month</div></td></tr>'
    : '';

  document.getElementById('c-rates').innerHTML =
    '<div class="rate-table-wrap">'
    + '<table><colgroup><col style="width:20%"><col style="width:17%"><col style="width:17%"><col style="width:17%"><col style="width:17%"><col style="width:12%"></colgroup>'
    + '<thead><tr>'
    + '<th style="text-align:left;">Type</th>'
    + '<th>RRP rate</th>'
    + '<th>Cost @ RRP</th>'
    + '<th style="color:var(--purple-text);">Exclusive rate</th>'
    + '<th style="color:var(--purple-text);">Cost @ exclusive</th>'
    + '<th style="color:#1D9E75;">Your saving</th>'
    + '</tr></thead>'
    + '<tbody>'
    + '<tr style="border-bottom:' + (S.rates.showOnline ? '0.5px solid var(--border)' : 'none') + ';">'
    + '<td style="padding:11px 12px;"><div class="fname">In-store terminal</div><div class="fbasis">transaction fee</div></td>'
    + '<td style="padding:11px 12px;text-align:right;">' + fmtRate(S.rates.rrp, S.rates.rrpFixed) + '</td>'
    + '<td style="padding:11px 12px;text-align:right;">' + hkd(rrpInstoreCost) + '</td>'
    + '<td style="padding:11px 12px;text-align:right;color:var(--purple-text);font-weight:600;">' + fmtRate(S.rates.instore, S.rates.instoreFixed) + '</td>'
    + '<td style="padding:11px 12px;text-align:right;color:var(--purple-text);font-weight:600;">' + hkd(exclInstoreCost) + '</td>'
    + '<td style="padding:11px 12px;text-align:right;color:#1D9E75;font-weight:600;">' + hkd(instoreSaving) + '<div style="font-size:10px;font-weight:400;color:#1D9E75;">per month</div></td>'
    + '</tr>'
    + onlineRow
    + '</tbody></table></div>';

  const mv = f => f.mult === 'staff' ? staff : f.mult === 'locs' ? locs : f.mult;
  let tO = 0, tC = 0, tE = 0;

  const rows = S.features.map(f => {
    const m  = mv(f);
    const bl = f.basis.includes('staff')
      ? staff + ' staff / month'
      : f.basis.includes('location')
        ? locs + ' location' + (locs > 1 ? 's' : '') + ' / month'
        : f.basis;
    let pO, pC, pE, cO = '\u2014', cC = '\u2014', cE = '\u2014';
    if (f.oneTime) {
      pO = d2(f.orig); pC = f.curr != null ? d2(f.curr) : '\u2014'; pE = '\u2014';
    } else {
      pO = d2(f.orig); cO = d2(f.orig * m); tO += f.orig * m;
      pC = f.curr != null ? d2(f.curr) : '<span style="font-size:10px;color:var(--text3);">check account</span>';
      if (f.curr != null) { cC = d2(f.curr * m); tC += f.curr * m; }
      pE = f.excl != null ? '<span class="ep">' + d2(f.excl) + '</span>' : '\u2014';
      if (f.excl != null) { cE = '<span class="ep">' + d2(f.excl * m) + '</span>'; tE += f.excl * m; }
    }
    const ob = f.on
      ? '<span class="on-b">&#10003;&nbsp;Yes</span>'
      : '<span class="off-b">No</span>';
    let saving = '—';
    if (f.excl != null && !f.oneTime) {
      const savingAmt = (f.orig - f.excl) * m;
      saving = '<span style="color:#1D9E75;font-weight:600;">' + d2(savingAmt) + '</span>';
    }
    return '<tr><td><div class="fname">' + f.name + '</div><div class="fbasis">' + bl + '</div></td><td>' + ob + '</td><td>' + pO + '</td><td>' + cO + '</td><td>' + pC + '</td><td>' + cC + '</td><td>' + pE + '</td><td>' + cE + '</td><td>' + saving + '</td></tr>';
  }).join('');

  document.getElementById('c-feat-body').innerHTML = rows;
  document.getElementById('c-feat-foot').innerHTML =
    '<tr><td colspan="3">Monthly total</td><td>' + d2(tO) + '</td><td></td><td>' + d2(tC) + '</td><td></td><td class="ep">' + d2(tE) + '</td><td style="color:#1D9E75;font-weight:600;">' + d2(tO - tE) + '</td></tr>';

  const saving = tO - tE;
  document.getElementById('c-savings').innerHTML =
    '<div class="sbox"><div><div class="slbl">Estimated monthly savings with exclusive pricing</div>'
    + '<div class="ssub">vs original price &bull; features only (terminal rate offset excluded)</div></div>'
    + '<div class="samt">' + hkd(saving) + '</div></div>';

  const smsSection = document.getElementById('c-sms-section');
  if (S.sms.enabled) {
    smsSection.style.display = 'block';
    document.getElementById('c-sms-value').textContent = hkd(S.sms.creditValue);
  } else {
    smsSection.style.display = 'none';
  }

  const smsqSection = document.getElementById('c-smsq-section');
  if (S.smsQuota.enabled) {
    smsqSection.style.display = 'block';
    const total = S.smsQuota.quota * staff;
    document.getElementById('c-smsq-desc').textContent =
      S.smsQuota.quota + ' credits per bookable staff \u00d7 ' + staff + ' staff = ' + total + ' total credits per month';
    document.getElementById('c-smsq-total').textContent = total + ' credits';
  } else {
    smsqSection.style.display = 'none';
  }

  document.getElementById('c-notes').innerHTML = S.notes.map(n =>
    '<div class="ncard"><div class="ntitle">' + n.title + '</div><div class="nbody">' + n.body + '</div></div>'
  ).join('');
}

function switchTab(t, btn) {
  document.querySelectorAll('.tab').forEach(b => b.classList.remove('active'));
  document.querySelectorAll('.view').forEach(v => v.classList.remove('show'));
  btn.classList.add('active');
  document.getElementById('view-' + t).classList.add('show');
  if (t === 'client') renderClient();
}

function exportPDF() {
  document.querySelectorAll('.tab').forEach(b => b.classList.remove('active'));
  document.querySelectorAll('.view').forEach(v => v.classList.remove('show'));
  document.getElementById('view-client').classList.add('show');
  setTimeout(() => {
    const partner = document.getElementById('c-partner').value || 'Partner';
    const biz     = document.getElementById('c-business-name').value || partner;
    document.title = 'Fresha & ' + biz + ' — Exclusive Commercial Proposal';
    window.print();
    document.title = 'Fresha Terminal Calculator';
  }, 150);
}

loadSettings();
</script>
</body>
</html>
