<!DOCTYPE html>  
<html lang="th">  
<head>  
<meta charset="UTF-8">  
<meta name="viewport" content="width=device-width, initial-scale=1.0">  
<title>โครงสร้างราคา — XAUUSD</title>  
<link href="https://fonts.googleapis.com/css2?family=Sarabun:wght@300;400;600;700&family=JetBrains+Mono:wght@400;600&display=swap" rel="stylesheet">  
<style>  
:root{  
  --bg:#090d12;--bg2:#0f1520;--bg3:#141d2a;--bg4:#1a2535;--border:#1e2d40;  
  --gold:#d4a84b;--gold2:#f0cc7a;--gold3:#7a5518;  
  --text:#cdd8e8;--dim:#5a6d80;  
  --green:#38c478;--red:#e04f60;--blue:#4390f0;--orange:#e89040;  
}  
*{margin:0;padding:0;box-sizing:border-box;}  
body{background:var(--bg);color:var(--text);font-family:'Sarabun',sans-serif;font-size:15px;line-height:1.7;overflow-x:hidden;}  
  
/* ── HEADER ── */  
.hdr{background:linear-gradient(180deg,#0f1520 0%,transparent 100%);padding:18px 24px 14px;border-bottom:1px solid var(--border);position:sticky;top:0;z-index:50;backdrop-filter:blur(8px);}  
.hdr-inner{max-width:780px;margin:auto;display:flex;align-items:center;gap:12px;}  
.badge{font-family:'JetBrains Mono',monospace;font-size:10px;background:var(--gold3);color:var(--gold2);padding:4px 9px;border-radius:4px;letter-spacing:.08em;}  
.hdr-title{font-size:17px;font-weight:700;color:var(--gold2);}  
.hdr-sub{font-size:11px;color:var(--dim);font-family:'JetBrains Mono',monospace;}  
.xp-wrap{margin-left:auto;display:flex;align-items:center;gap:8px;}  
.xp-txt{font-family:'JetBrains Mono',monospace;font-size:11px;color:var(--gold);}  
.xp-bar{width:90px;height:5px;background:var(--bg4);border-radius:3px;overflow:hidden;}  
.xp-fill{height:100%;background:linear-gradient(90deg,var(--gold3),var(--gold2));width:0%;transition:width .5s ease;border-radius:3px;}  
  
/* ── WRAP ── */  
.wrap{max-width:780px;margin:0 auto;padding:28px 18px 80px;}  
  
/* ── CHAPTER TABS ── */  
.tabs{display:flex;gap:4px;margin-bottom:24px;background:var(--bg2);border:1px solid var(--border);border-radius:10px;padding:5px;}  
.tab{flex:1;padding:9px 6px;text-align:center;font-size:12px;font-weight:600;border-radius:7px;cursor:pointer;color:var(--dim);transition:all .2s;line-height:1.3;}  
.tab.active{background:var(--bg4);color:var(--gold2);border:1px solid var(--border);}  
.tab span{display:block;font-family:'JetBrains Mono',monospace;font-size:10px;color:var(--gold3);margin-bottom:2px;}  
.tab.done span{color:var(--green);}  
  
/* ── CHAPTER PANELS ── */  
.chapter{display:none;}  
.chapter.active{display:block;animation:fadeup .3s ease;}  
@keyframes fadeup{from{opacity:0;transform:translateY(10px);}to{opacity:1;transform:translateY(0);}}  
  
/* ── SECTION TITLES ── */  
.sec-tag{font-family:'JetBrains Mono',monospace;font-size:10px;color:var(--gold3);letter-spacing:.12em;text-transform:uppercase;margin-bottom:5px;}  
.sec-title{font-size:24px;font-weight:700;color:var(--gold2);margin-bottom:4px;line-height:1.3;}  
.sec-sub{font-size:13px;color:var(--dim);margin-bottom:22px;}  
  
/* ── CARD ── */  
.card{background:var(--bg2);border:1px solid var(--border);border-radius:10px;padding:18px 20px;margin-bottom:14px;}  
.card-h{font-size:13px;font-weight:600;color:var(--gold);margin-bottom:12px;display:flex;align-items:center;gap:8px;}  
.card-h::before{content:'';width:3px;height:13px;background:var(--gold);border-radius:2px;flex-shrink:0;}  
  
/* ── HIGHLIGHT ── */  
.hl{background:rgba(212,168,75,.07);border-left:3px solid var(--gold);padding:11px 15px;border-radius:0 7px 7px 0;margin-bottom:14px;font-size:13px;}  
.hl strong{color:var(--gold2);}  
.hl-red{background:rgba(224,79,96,.07);border-left:3px solid var(--red);padding:11px 15px;border-radius:0 7px 7px 0;margin-bottom:14px;font-size:13px;}  
.hl-red strong{color:var(--red);}  
  
/* ── CONCEPT SPLIT ── */  
.split{display:grid;grid-template-columns:1fr 1fr;gap:10px;margin-bottom:14px;}  
.split-card{background:var(--bg3);border:1px solid var(--border);border-radius:8px;padding:14px;}  
.split-card.up{border-top:2px solid var(--green);}  
.split-card.dn{border-top:2px solid var(--red);}  
.split-h{font-size:14px;font-weight:700;margin-bottom:8px;}  
.split-h.up{color:var(--green);}  
.split-h.dn{color:var(--red);}  
.split-row{font-size:13px;padding:5px 0;border-bottom:1px solid var(--bg4);}  
.split-row:last-child{border:none;}  
.mono{font-family:'JetBrains Mono',monospace;font-size:12px;}  
  
/* ── SVG CHART CONTAINER ── */  
.chart-box{background:var(--bg3);border:1px solid var(--border);border-radius:8px;padding:14px;margin-bottom:12px;}  
.chart-lbl{font-family:'JetBrains Mono',monospace;font-size:10px;color:var(--dim);margin-bottom:8px;letter-spacing:.05em;text-transform:uppercase;}  
svg.ch{width:100%;display:block;}  
  
/* ── INTERACTIVE LABEL GAME ── */  
.game-wrap{background:var(--bg3);border:1px solid var(--border);border-radius:10px;padding:18px;margin-bottom:14px;}  
.game-title{font-size:14px;font-weight:700;color:var(--gold2);margin-bottom:6px;}  
.game-instr{font-size:13px;color:var(--dim);margin-bottom:12px;}  
.game-chart-wrap{position:relative;margin-bottom:12px;}  
.game-chart-wrap svg{display:block;width:100%;}  
.pin{cursor:pointer;}  
.pin circle{transition:transform .15s, fill .15s;}  
.pin:hover circle{transform:scale(1.15);}  
.pin-label{pointer-events:none;}  
.answer-btns{display:flex;gap:8px;flex-wrap:wrap;margin-bottom:10px;}  
.abtn{padding:7px 16px;border-radius:6px;border:1px solid var(--border);background:var(--bg4);color:var(--text);font-size:13px;cursor:pointer;font-family:'Sarabun',sans-serif;transition:all .2s;}  
.abtn:hover{border-color:var(--gold);color:var(--gold2);}  
.abtn.used{opacity:.4;pointer-events:none;}  
.game-score{font-family:'JetBrains Mono',monospace;font-size:12px;color:var(--gold);margin-bottom:8px;}  
.game-fb{font-size:13px;padding:10px 14px;border-radius:6px;display:none;margin-bottom:4px;}  
.game-fb.ok{display:block;background:rgba(56,196,120,.12);color:var(--green);border:1px solid rgba(56,196,120,.25);}  
.game-fb.bad{display:block;background:rgba(224,79,96,.08);color:var(--red);border:1px solid rgba(224,79,96,.2);}  
.game-reset{background:transparent;border:1px solid var(--border);color:var(--dim);padding:6px 14px;border-radius:6px;cursor:pointer;font-size:12px;font-family:'Sarabun',sans-serif;}  
.game-reset:hover{border-color:var(--gold3);color:var(--text);}  
  
/* ── STRUCTURE BREAK DEMO ── */  
.sbdemo-btns{display:flex;gap:8px;margin-bottom:10px;flex-wrap:wrap;}  
.sbbtn{padding:6px 14px;border-radius:6px;font-size:12px;cursor:pointer;border:1px solid var(--border);background:var(--bg4);color:var(--dim);font-family:'Sarabun',sans-serif;transition:all .2s;}  
.sbbtn.active{border-color:var(--gold);color:var(--gold2);background:rgba(212,168,75,.1);}  
  
/* ── QUIZ ── */  
.quiz-q{font-size:15px;font-weight:600;margin-bottom:12px;line-height:1.5;}  
.quiz-opts{display:grid;grid-template-columns:1fr 1fr;gap:8px;margin-bottom:10px;}  
.qopt{background:var(--bg3);border:1px solid var(--border);border-radius:7px;padding:10px 14px;font-size:13px;cursor:pointer;transition:all .2s;font-family:'Sarabun',sans-serif;color:var(--text);}  
.qopt:hover{border-color:var(--gold3);}  
.qopt.correct{background:rgba(56,196,120,.12);border-color:var(--green);color:var(--green);pointer-events:none;}  
.qopt.wrong{background:rgba(224,79,96,.09);border-color:var(--red);color:var(--red);pointer-events:none;}  
.qopt.reveal{background:rgba(56,196,120,.07);border-color:var(--green);color:var(--green);pointer-events:none;}  
.qfb{font-size:13px;padding:10px 14px;border-radius:7px;display:none;margin-bottom:4px;}  
.qfb.ok{display:block;background:rgba(56,196,120,.08);color:var(--green);border:1px solid rgba(56,196,120,.2);}  
.qfb.bad{display:block;background:rgba(224,79,96,.07);color:var(--red);border:1px solid rgba(224,79,96,.18);}  
  
/* ── NAV ── */  
.nav-row{display:flex;gap:10px;justify-content:flex-end;margin-top:20px;}  
.btn{padding:11px 22px;border-radius:7px;font-size:14px;font-weight:600;cursor:pointer;border:none;font-family:'Sarabun',sans-serif;transition:all .2s;}  
.btn-gold{background:linear-gradient(135deg,var(--gold3),var(--gold));color:#000;}  
.btn-gold:hover{filter:brightness(1.1);}  
.btn-dim{background:transparent;border:1px solid var(--border);color:var(--dim);}  
.btn-dim:hover{border-color:var(--gold3);color:var(--text);}  
  
/* ── COMPLETE ── */  
.complete-box{display:none;background:linear-gradient(135deg,rgba(56,196,120,.12),rgba(212,168,75,.08));border:1px solid var(--green);border-radius:10px;padding:22px;text-align:center;margin-top:16px;}  
.complete-box h3{color:var(--green);font-size:20px;margin-bottom:6px;}  
.complete-box p{color:var(--dim);font-size:13px;}  
.stars{font-size:28px;margin-bottom:8px;}  
  
@media(max-width:580px){  
  .split{grid-template-columns:1fr;}  
  .quiz-opts{grid-template-columns:1fr;}  
  .tabs .tab{font-size:11px;}  
}  
</style>  
</head>  
<body>  
  
<div class="hdr">  
  <div class="hdr-inner">  
    <div class="badge">STRUCTURE</div>  
    <div>  
      <div class="hdr-title">โครงสร้างราคา</div>  
      <div class="hdr-sub">HH · HL · LH · LL · Structure Break</div>  
    </div>  
    <div class="xp-wrap">  
      <div class="xp-txt" id="xplbl">XP 0</div>  
      <div class="xp-bar"><div class="xp-fill" id="xpbar"></div></div>  
    </div>  
  </div>  
</div>  
  
<div class="wrap">  
  
<!-- TABS -->  
<div class="tabs" aria-label="บทเรียน">  
  <div class="tab active" data-tab="0" id="tab0"><span id="t0s">01</span>เทรนด์คืออะไร</div>  
  <div class="tab" data-tab="1" id="tab1"><span id="t1s">02</span>อ่านจุดบน/ล่าง</div>  
  <div class="tab" data-tab="2" id="tab2"><span id="t2s">03</span>ฝึกระบุจุด</div>  
  <div class="tab" data-tab="3" id="tab3"><span id="t3s">04</span>Structure Break</div>  
  <div class="tab" data-tab="4" id="tab4"><span id="t4s">05</span>ทดสอบ</div>  
</div>  
  
<!-- ════════════════════════════════════  
     CHAPTER 0 — เทรนด์คืออะไร  
════════════════════════════════════ -->  
<div class="chapter active" id="ch0">  
  <div class="sec-tag">บทที่ 1</div>  
  <div class="sec-title">เทรนด์คืออะไร?</div>  
  <div class="sec-sub">ราคาไม่วิ่งเป็นเส้นตรง แต่วิ่งเป็นคลื่น — ทิศของคลื่นคือเทรนด์</div>  
  
  <div class="hl">  
    <strong>หลักการง่ายสุด:</strong> ดูว่าจุดสูงและจุดต่ำแต่ละครั้ง <em>สูงขึ้น หรือ ต่ำลง</em> — นั่นคือคำตอบทั้งหมด  
  </div>  
  
  <div class="split">  
    <div class="split-card up">  
      <div class="split-h up">📈 Uptrend</div>  
      <div class="split-row"><span class="mono" style="color:var(--green)">HH</span> &nbsp;Higher High — จุดสูงใหม่ <em>สูงกว่า</em> เดิม</div>  
      <div class="split-row"><span class="mono" style="color:var(--blue)">HL</span> &nbsp;Higher Low — จุดต่ำใหม่ <em>สูงกว่า</em> เดิม</div>  
      <div class="split-row" style="color:var(--green);font-weight:600">→ Bias = BUY</div>  
    </div>  
    <div class="split-card dn">  
      <div class="split-h dn">📉 Downtrend</div>  
      <div class="split-row"><span class="mono" style="color:var(--red)">LH</span> &nbsp;Lower High — จุดสูงใหม่ <em>ต่ำกว่า</em> เดิม</div>  
      <div class="split-row"><span class="mono" style="color:var(--orange)">LL</span> &nbsp;Lower Low — จุดต่ำใหม่ <em>ต่ำกว่า</em> เดิม</div>  
      <div class="split-row" style="color:var(--red);font-weight:600">→ Bias = SELL</div>  
    </div>  
  </div>  
  
  <!-- Uptrend SVG -->  
  <div class="chart-box">  
    <div class="chart-lbl">UPTREND — สังเกตทุกจุดสูงสูงขึ้น ทุกจุดต่ำก็สูงขึ้น</div>  
    <svg class="ch" viewBox="0 0 680 200">  
      <!-- grid lines -->  
      <line x1="0" y1="50" x2="680" y2="50" stroke="#1a2535" stroke-width="1"/>  
      <line x1="0" y1="100" x2="680" y2="100" stroke="#1a2535" stroke-width="1"/>  
      <line x1="0" y1="150" x2="680" y2="150" stroke="#1a2535" stroke-width="1"/>  
      <!-- gradient fill -->  
      <defs>  
        <linearGradient id="ug" x1="0" y1="0" x2="0" y2="1">  
          <stop offset="0%" stop-color="#38c478" stop-opacity=".25"/>  
          <stop offset="100%" stop-color="#38c478" stop-opacity="0"/>  
        </linearGradient>  
      </defs>  
      <path d="M40,165 C70,155 80,140 100,128 C120,116 135,130 155,122 C175,114 195,95 220,82 C245,69 258,88 278,80 C298,72 315,58 345,44 C375,30 385,52 410,46 C435,40 455,28 490,16 L490,195 L40,195 Z" fill="url(#ug)"/>  
      <polyline points="40,165 100,128 155,122 220,82 278,80 345,44 410,46 490,16" fill="none" stroke="#38c478" stroke-width="2.5" stroke-linejoin="round"/>  
      <!-- candle stubs -->  
      <g opacity=".5">  
        <rect x="36" y="155" width="8" height="10" rx="1" fill="#38c478"/>  
        <rect x="96" y="119" width="8" height="9" rx="1" fill="#38c478"/>  
        <rect x="151" y="113" width="8" height="9" rx="1" fill="#e04f60"/>  
        <rect x="216" y="73" width="8" height="9" rx="1" fill="#38c478"/>  
        <rect x="274" y="71" width="8" height="9" rx="1" fill="#e04f60"/>  
        <rect x="341" y="35" width="8" height="9" rx="1" fill="#38c478"/>  
        <rect x="406" y="37" width="8" height="9" rx="1" fill="#e04f60"/>  
        <rect x="486" y="7" width="8" height="9" rx="1" fill="#38c478"/>  
      </g>  
      <!-- HH dots + labels -->  
      <circle cx="220" cy="82" r="6" fill="#38c478" stroke="#0f1520" stroke-width="2"/>  
      <text x="208" y="72" fill="#38c478" font-size="12" font-family="JetBrains Mono" font-weight="600">HH1</text>  
      <circle cx="345" cy="44" r="6" fill="#38c478" stroke="#0f1520" stroke-width="2"/>  
      <text x="333" y="34" fill="#38c478" font-size="12" font-family="JetBrains Mono" font-weight="600">HH2</text>  
      <circle cx="490" cy="16" r="6" fill="#38c478" stroke="#0f1520" stroke-width="2"/>  
      <text x="478" y="10" fill="#38c478" font-size="12" font-family="JetBrains Mono" font-weight="600">HH3</text>  
      <!-- HL dots + labels -->  
      <circle cx="155" cy="122" r="6" fill="#4390f0" stroke="#0f1520" stroke-width="2"/>  
      <text x="115" y="140" fill="#4390f0" font-size="12" font-family="JetBrains Mono" font-weight="600">HL1</text>  
      <circle cx="278" cy="80" r="6" fill="#4390f0" stroke="#0f1520" stroke-width="2"/>  
      <text x="248" y="97" fill="#4390f0" font-size="12" font-family="JetBrains Mono" font-weight="600">HL2</text>  
      <circle cx="410" cy="46" r="6" fill="#4390f0" stroke="#0f1520" stroke-width="2"/>  
      <text x="380" y="63" fill="#4390f0" font-size="12" font-family="JetBrains Mono" font-weight="600">HL3</text>  
      <!-- arrows showing higher -->  
      <line x1="220" y1="82" x2="345" y2="44" stroke="#38c47850" stroke-width="1" stroke-dasharray="3,3"/>  
      <line x1="345" y1="44" x2="490" y2="16" stroke="#38c47850" stroke-width="1" stroke-dasharray="3,3"/>  
      <line x1="155" y1="122" x2="278" y2="80" stroke="#4390f050" stroke-width="1" stroke-dasharray="3,3"/>  
      <line x1="278" y1="80" x2="410" y2="46" stroke="#4390f050" stroke-width="1" stroke-dasharray="3,3"/>  
    </svg>  
  </div>  
  
  <!-- Downtrend SVG -->  
  <div class="chart-box">  
    <div class="chart-lbl">DOWNTREND — ทุกจุดสูงต่ำลง ทุกจุดต่ำก็ต่ำลง</div>  
    <svg class="ch" viewBox="0 0 680 200">  
      <defs>  
        <linearGradient id="dg" x1="0" y1="0" x2="0" y2="1">  
          <stop offset="0%" stop-color="#e04f60" stop-opacity="0"/>  
          <stop offset="100%" stop-color="#e04f60" stop-opacity=".2"/>  
        </linearGradient>  
      </defs>  
      <line x1="0" y1="50" x2="680" y2="50" stroke="#1a2535" stroke-width="1"/>  
      <line x1="0" y1="100" x2="680" y2="100" stroke="#1a2535" stroke-width="1"/>  
      <line x1="0" y1="150" x2="680" y2="150" stroke="#1a2535" stroke-width="1"/>  
      <path d="M40,30 C70,40 90,65 115,72 C140,79 150,60 175,55 C200,50 220,95 250,108 C280,121 295,100 320,96 C345,92 365,130 395,143 C425,156 440,136 465,132 C490,128 510,158 540,168 L540,195 L40,195 Z" fill="url(#dg)"/>  
      <polyline points="40,30 115,72 175,55 250,108 320,96 395,143 465,132 540,168" fill="none" stroke="#e04f60" stroke-width="2.5" stroke-linejoin="round"/>  
      <!-- LH -->  
      <circle cx="175" cy="55" r="6" fill="#e04f60" stroke="#0f1520" stroke-width="2"/>  
      <text x="163" y="46" fill="#e04f60" font-size="12" font-family="JetBrains Mono" font-weight="600">LH1</text>  
      <circle cx="320" cy="96" r="6" fill="#e04f60" stroke="#0f1520" stroke-width="2"/>  
      <text x="308" y="87" fill="#e04f60" font-size="12" font-family="JetBrains Mono" font-weight="600">LH2</text>  
      <circle cx="465" cy="132" r="6" fill="#e04f60" stroke="#0f1520" stroke-width="2"/>  
      <text x="453" y="123" fill="#e04f60" font-size="12" font-family="JetBrains Mono" font-weight="600">LH3</text>  
      <!-- LL -->  
      <circle cx="115" cy="72" r="6" fill="#e89040" stroke="#0f1520" stroke-width="2"/>  
      <text x="80" y="90" fill="#e89040" font-size="12" font-family="JetBrains Mono" font-weight="600">LL1</text>  
      <circle cx="250" cy="108" r="6" fill="#e89040" stroke="#0f1520" stroke-width="2"/>  
      <text x="215" y="126" fill="#e89040" font-size="12" font-family="JetBrains Mono" font-weight="600">LL2</text>  
      <circle cx="395" cy="143" r="6" fill="#e89040" stroke="#0f1520" stroke-width="2"/>  
      <text x="360" y="161" fill="#e89040" font-size="12" font-family="JetBrains Mono" font-weight="600">LL3</text>  
      <!-- dashed arrows -->  
      <line x1="175" y1="55" x2="320" y2="96" stroke="#e04f6050" stroke-width="1" stroke-dasharray="3,3"/>  
      <line x1="320" y1="96" x2="465" y2="132" stroke="#e04f6050" stroke-width="1" stroke-dasharray="3,3"/>  
      <line x1="115" y1="72" x2="250" y2="108" stroke="#e8904050" stroke-width="1" stroke-dasharray="3,3"/>  
      <line x1="250" y1="108" x2="395" y2="143" stroke="#e8904050" stroke-width="1" stroke-dasharray="3,3"/>  
    </svg>  
  </div>  
  
  <div class="nav-row">  
    <button class="btn btn-gold" id="btnTo1FromCh0">เข้าใจแล้ว → อ่านจุดบน/ล่าง</button>  
  </div>  
</div>  
  
<!-- ════════════════════════════════════  
     CHAPTER 1 — จุดบน/ล่าง  
════════════════════════════════════ -->  
<div class="chapter" id="ch1">  
  <div class="sec-tag">บทที่ 2</div>  
  <div class="sec-title">วิธีระบุจุดบน/จุดล่าง</div>  
  <div class="sec-sub">จุดที่ถูกต้องคือจุดที่ราคา "เปลี่ยนทิศ" จริงๆ ไม่ใช่แค่แกว่งเล็กน้อย</div>  
  
  <div class="hl">  
    <strong>วิธีง่ายที่สุด:</strong> Swing High = แท่งที่สูงกว่าแท่งซ้ายและขวาอย่างน้อย 2–3 แท่ง / Swing Low = ต่ำกว่าแท่งซ้ายและขวา  
  </div>  
  
  <div class="card">  
    <div class="card-h">กฎการระบุ Swing ที่ถูกต้อง</div>  
    <div style="display:grid;grid-template-columns:1fr 1fr;gap:10px;">  
      <div style="background:var(--bg3);border-radius:7px;padding:12px;border:1px solid var(--border);">  
        <div style="color:var(--green);font-weight:700;font-size:13px;margin-bottom:8px;">✅ Swing High ที่ใช้ได้</div>  
        <div style="font-size:13px;padding:4px 0;border-bottom:1px solid var(--bg4);">แท่งกลางสูงกว่า 2+ แท่งข้างๆ</div>  
        <div style="font-size:13px;padding:4px 0;border-bottom:1px solid var(--bg4);">ราคาดีดกลับลงชัดเจนหลังจุดนั้น</div>  
        <div style="font-size:13px;padding:4px 0;">เห็นได้ชัดบน Timeframe ที่ดูอยู่</div>  
      </div>  
      <div style="background:var(--bg3);border-radius:7px;padding:12px;border:1px solid var(--border);">  
        <div style="color:var(--red);font-weight:700;font-size:13px;margin-bottom:8px;">❌ อย่าใช้จุดเหล่านี้</div>  
        <div style="font-size:13px;padding:4px 0;border-bottom:1px solid var(--bg4);">ปลายแท่งที่แกว่งแค่ 1 แท่ง</div>  
        <div style="font-size:13px;padding:4px 0;border-bottom:1px solid var(--bg4);">จุดที่อยู่กลางๆ ไม่ใช่จุดหักเห</div>  
        <div style="font-size:13px;padding:4px 0;">จุดเล็กในเทรนด์ที่วิ่งรวดเดียว</div>  
      </div>  
    </div>  
  </div>  
  
  <!-- Swing demo chart -->  
  <div class="chart-box">  
    <div class="chart-lbl">ตัวอย่าง Swing High / Swing Low ที่ถูกต้อง</div>  
    <svg class="ch" viewBox="0 0 680 220">  
      <line x1="0" y1="55" x2="680" y2="55" stroke="#1a2535" stroke-width="1"/>  
      <line x1="0" y1="110" x2="680" y2="110" stroke="#1a2535" stroke-width="1"/>  
      <line x1="0" y1="165" x2="680" y2="165" stroke="#1a2535" stroke-width="1"/>  
      <!-- Price bars -->  
      <g id="swingbars">  
        <!-- bar helper: x, body_y, body_h, wick_top, wick_bot, color -->  
        <rect x="20" y="150" width="10" height="20" rx="1" fill="#38c478"/>  
        <line x1="25" y1="145" x2="25" y2="150" stroke="#38c478" stroke-width="1.5"/>  
        <line x1="25" y1="170" x2="25" y2="176" stroke="#38c478" stroke-width="1.5"/>  
  
        <rect x="38" y="135" width="10" height="22" rx="1" fill="#38c478"/>  
        <line x1="43" y1="128" x2="43" y2="135" stroke="#38c478" stroke-width="1.5"/>  
  
        <rect x="56" y="115" width="10" height="20" rx="1" fill="#38c478"/>  
        <line x1="61" y1="108" x2="61" y2="115" stroke="#38c478" stroke-width="1.5"/>  
        <line x1="61" y1="135" x2="61" y2="140" stroke="#38c478" stroke-width="1.5"/>  
  
        <!-- SWING HIGH 1 -->  
        <rect x="74" y="82" width="10" height="20" rx="1" fill="#38c478"/>  
        <line x1="79" y1="75" x2="79" y2="82" stroke="#38c478" stroke-width="1.5"/>  
        <line x1="79" y1="102" x2="79" y2="108" stroke="#38c478" stroke-width="1.5"/>  
        <circle cx="79" cy="75" r="5" fill="#38c478" stroke="#090d12" stroke-width="1.5"/>  
        <text x="67" y="65" fill="#38c478" font-size="11" font-family="JetBrains Mono">SH1</text>  
  
        <rect x="92" y="98" width="10" height="22" rx="1" fill="#e04f60"/>  
        <rect x="110" y="108" width="10" height="18" rx="1" fill="#e04f60"/>  
  
        <!-- SWING LOW 1 -->  
        <rect x="128" y="148" width="10" height="20" rx="1" fill="#e04f60"/>  
        <line x1="133" y1="145" x2="133" y2="148" stroke="#e04f60" stroke-width="1.5"/>  
        <line x1="133" y1="168" x2="133" y2="176" stroke="#e04f60" stroke-width="1.5"/>  
        <circle cx="133" cy="176" r="5" fill="#4390f0" stroke="#090d12" stroke-width="1.5"/>  
        <text x="118" y="192" fill="#4390f0" font-size="11" font-family="JetBrains Mono">SL1</text>  
  
        <rect x="146" y="128" width="10" height="22" rx="1" fill="#38c478"/>  
        <rect x="164" y="112" width="10" height="20" rx="1" fill="#38c478"/>  
        <rect x="182" y="95" width="10" height="22" rx="1" fill="#38c478"/>  
  
        <!-- SWING HIGH 2 -->  
        <rect x="200" y="68" width="10" height="22" rx="1" fill="#38c478"/>  
        <line x1="205" y1="60" x2="205" y2="68" stroke="#38c478" stroke-width="1.5"/>  
        <circle cx="205" cy="60" r="5" fill="#38c478" stroke="#090d12" stroke-width="1.5"/>  
        <text x="193" y="50" fill="#38c478" font-size="11" font-family="JetBrains Mono">SH2</text>  
        <text x="185" y="40" fill="#38c478" font-size="9" font-family="JetBrains Mono">(HH)</text>  
  
        <rect x="218" y="90" width="10" height="22" rx="1" fill="#e04f60"/>  
        <rect x="236" y="108" width="10" height="20" rx="1" fill="#e04f60"/>  
        <rect x="254" y="118" width="10" height="22" rx="1" fill="#e04f60"/>  
  
        <!-- SWING LOW 2 -->  
        <rect x="272" y="138" width="10" height="20" rx="1" fill="#e04f60"/>  
        <line x1="277" y1="135" x2="277" y2="138" stroke="#e04f60" stroke-width="1.5"/>  
        <line x1="277" y1="158" x2="277" y2="165" stroke="#e04f60" stroke-width="1.5"/>  
        <circle cx="277" cy="165" r="5" fill="#4390f0" stroke="#090d12" stroke-width="1.5"/>  
        <text x="262" y="180" fill="#4390f0" font-size="11" font-family="JetBrains Mono">SL2</text>  
        <text x="262" y="191" fill="#4390f0" font-size="9" font-family="JetBrains Mono">(HL)</text>  
  
        <rect x="290" y="115" width="10" height="22" rx="1" fill="#38c478"/>  
        <rect x="308" y="95" width="10" height="20" rx="1" fill="#38c478"/>  
        <rect x="326" y="80" width="10" height="22" rx="1" fill="#38c478"/>  
        <rect x="344" y="62" width="10" height="20" rx="1" fill="#38c478"/>  
  
        <!-- SWING HIGH 3 -->  
        <rect x="362" y="45" width="10" height="22" rx="1" fill="#38c478"/>  
        <line x1="367" y1="37" x2="367" y2="45" stroke="#38c478" stroke-width="1.5"/>  
        <circle cx="367" cy="37" r="5" fill="#38c478" stroke="#090d12" stroke-width="1.5"/>  
        <text x="355" y="27" fill="#38c478" font-size="11" font-family="JetBrains Mono">SH3</text>  
        <text x="349" y="17" fill="#38c478" font-size="9" font-family="JetBrains Mono">(HH)</text>  
  
        <!-- dashed connecting lines between swing points -->  
        <line x1="79" y1="75" x2="205" y2="60" stroke="#38c47840" stroke-width="1.5" stroke-dasharray="4,3"/>  
        <line x1="205" y1="60" x2="367" y2="37" stroke="#38c47840" stroke-width="1.5" stroke-dasharray="4,3"/>  
        <line x1="133" y1="176" x2="277" y2="165" stroke="#4390f040" stroke-width="1.5" stroke-dasharray="4,3"/>  
      </g>  
  
      <!-- Labels on right -->  
      <text x="590" y="45" fill="#38c478" font-size="11" font-family="JetBrains Mono">HH↑</text>  
      <text x="590" y="110" fill="#09324a" font-size="10" font-family="JetBrains Mono">mid</text>  
      <text x="590" y="172" fill="#4390f0" font-size="11" font-family="JetBrains Mono">HL↑</text>  
    </svg>  
  </div>  
  
  <div class="card">  
    <div class="card-h">แบบฝึกหัด</div>  
    <div class="quiz-q">กราฟแสดง Swing High ที่ 1850 → 1870 → 1890 และ Swing Low ที่ 1830 → 1845 → 1858 — นี่คือเทรนด์อะไร?</div>  
    <div class="quiz-opts" id="q1">  
      <div class="qopt" data-opt="c" aria-label="Uptrend (HH + HL)" >Uptrend (HH + HL)</div>  
      <div class="qopt" data-opt="w" aria-label="Downtrend (LH + LL)">Downtrend (LH + LL)</div>  
      <div class="qopt" data-opt="w" aria-label="Sideways">Sideways</div>  
      <div class="qopt" data-opt="w" aria-label="ยังบอกไม่ได้">ยังบอกไม่ได้</div>  
    </div>  
    <div class="qfb" id="qf1"></div>  
  </div>  
  
  <div class="nav-row">  
    <button class="btn btn-dim" id="btnBack0">← กลับ</button>  
    <button class="btn btn-gold" id="btnTo2From1" >ฝึกระบุจุด →</button>  
  </div>  
</div>  
  
<!-- ════════════════════════════════════  
     CHAPTER 2 — เกมระบุจุด  
════════════════════════════════════ -->  
<div class="chapter" id="ch2">  
  <div class="sec-tag">บทที่ 3 · Interactive</div>  
  <div class="sec-title">ฝึกระบุจุด HH / HL / LH / LL</div>  
  <div class="sec-sub">คลิกที่จุดบนกราฟ แล้วเลือกว่ามันคืออะไร</div>  
  
  <div class="game-wrap">  
    <div class="game-title">🎮 Label the Chart</div>  
    <div class="game-instr" id="game-instr">คลิกที่จุดบนกราฟที่มีวงกลม แล้วกดปุ่มด้านล่างเพื่อตอบ</div>  
    <div class="game-score" id="gscore">คะแนน: 0 / 6</div>  
  
    <div class="game-chart-wrap">  
      <svg id="gamesvg" viewBox="0 0 680 220" style="width:100%">  
        <!-- Background grid -->  
        <rect width="680" height="220" fill="#141d2a" rx="6"/>  
        <line x1="0" y1="55" x2="680" y2="55" stroke="#1a2535" stroke-width="1"/>  
        <line x1="0" y1="110" x2="680" y2="110" stroke="#1a2535" stroke-width="1"/>  
        <line x1="0" y1="165" x2="680" y2="165" stroke="#1a2535" stroke-width="1"/>  
  
        <!-- Price line (downtrend) -->  
        <polyline points="40,40 100,80 160,55 230,110 295,88 370,138 440,115 520,160" fill="none" stroke="#5a6d80" stroke-width="2" stroke-linejoin="round"/>  
  
        <!-- Candle bodies -->  
        <rect x="36" y="30" width="8" height="10" rx="1" fill="#e04f60" opacity=".7"/>  
        <rect x="96" y="71" width="8" height="9" rx="1" fill="#38c478" opacity=".7"/>  
        <rect x="156" y="46" width="8" height="9" rx="1" fill="#e04f60" opacity=".7"/>  
        <rect x="226" y="101" width="8" height="9" rx="1" fill="#e04f60" opacity=".7"/>  
        <rect x="291" y="79" width="8" height="9" rx="1" fill="#e04f60" opacity=".7"/>  
        <rect x="366" y="129" width="8" height="9" rx="1" fill="#e04f60" opacity=".7"/>  
        <rect x="436" y="106" width="8" height="9" rx="1" fill="#e04f60" opacity=".7"/>  
        <rect x="516" y="151" width="8" height="9" rx="1" fill="#e04f60" opacity=".7"/>  
  
        <!-- Clickable pins — 6 points -->  
        <!-- P0: y=40 first peak → LH (but it's the start, call it reference) -->  
        <!-- We do 3 lows + 3 highs in a downtrend -->  
        <!-- Highs: P1(160,55)=LH1, P3(295,88)=LH2, P5(440,115)=LH3 -->  
        <!-- Lows:  P0(100,80)=LL1, P2(230,110)=LL2, P4(370,138)=LL3 -->  
  
        <g class="pin" id="pin0" data-index="0" tabindex="0" aria-label="LL1" onclick="selectPin(0)">  
          <circle cx="100" cy="80" r="7" fill="#1a2535" stroke="#5a6d80" stroke-width="2"/>  
          <text x="96" y="84" fill="#5a6d80" font-size="10" font-family="JetBrains Mono" text-anchor="middle">?</text>  
        </g>  
        <g class="pin" id="pin1" data-index="1" tabindex="0" aria-label="LH1" onclick="selectPin(1)">  
          <circle cx="160" cy="55" r="7" fill="#1a2535" stroke="#5a6d80" stroke-width="2"/>  
          <text x="156" y="59" fill="#5a6d80" font-size="10" font-family="JetBrains Mono" text-anchor="middle">?</text>  
        </g>  
        <g class="pin" id="pin2" data-index="2" tabindex="0" aria-label="LL2" onclick="selectPin(2)">  
          <circle cx="230" cy="110" r="7" fill="#1a2535" stroke="#5a6d80" stroke-width="2"/>  
          <text x="226" y="114" fill="#5a6d80" font-size="10" font-family="JetBrains Mono" text-anchor="middle">?</text>  
        </g>  
        <g class="pin" id="pin3" data-index="3" tabindex="0" aria-label="LH2" onclick="selectPin(3)">  
          <circle cx="295" cy="88" r="7" fill="#1a2535" stroke="#5a6d80" stroke-width="2"/>  
          <text x="291" y="92" fill="#5a6d80" font-size="10" font-family="JetBrains Mono" text-anchor="middle">?</text>  
        </g>  
        <g class="pin" id="pin4" data-index="4" tabindex="0" aria-label="LL3" onclick="selectPin(4)">  
          <circle cx="370" cy="138" r="7" fill="#1a2535" stroke="#5a6d80" stroke-width="2"/>  
          <text x="366" y="142" fill="#5a6d80" font-size="10" font-family="JetBrains Mono" text-anchor="middle">?</text>  
        </g>  
        <g class="pin" id="pin5" data-index="5" tabindex="0" aria-label="LH3" onclick="selectPin(5)">  
          <circle cx="440" cy="115" r="7" fill="#1a2535" stroke="#5a6d80" stroke-width="2"/>  
          <text x="436" y="119" fill="#5a6d80" font-size="10" font-family="JetBrains Mono" text-anchor="middle">?</text>  
        </g>  
      </svg>  
    </div>  
  
    <div class="answer-btns" id="abtns">  
      <button class="abtn" onclick="answerPin('HH')">HH</button>  
      <button class="abtn" onclick="answerPin('HL')">HL</button>  
      <button class="abtn" onclick="answerPin('LH')">LH</button>  
      <button class="abtn" onclick="answerPin('LL')">LL</button>  
    </div>  
    <div class="game-fb" id="gamefb"></div>  
    <button class="game-reset" onclick="resetGame()">↺ เริ่มใหม่</button>  
  </div>  
  
  <div class="nav-row">  
    <button class="btn btn-dim" id="btnBack1">← กลับ</button>  
    <button class="btn btn-gold" id="btnTo4From2">Structure Break →</button>  
  </div>  
</div>  
  
<!-- ════════════════════════════════════  
     CHAPTER 3 — Structure Break  
════════════════════════════════════ -->  
<div class="chapter" id="ch3">  
  <div class="sec-tag">บทที่ 4 · Advanced</div>  
  <div class="sec-title">Structure Break (BOS / CHoCH)</div>  
  <div class="sec-sub">โครงสร้างจะ "แตก" เมื่อราคาทะลุ Swing ที่สำคัญ — นั่นคือสัญญาณเปลี่ยนทิศ</div>  
  
  <div class="split">  
    <div class="split-card" style="border-top:2px solid var(--blue);">  
      <div class="split-h" style="color:var(--blue)">⚡ BOS (Break of Structure)</div>  
      <div class="split-row">ราคาทะลุ Swing High/Low ล่าสุดในทิศเดียวกับเทรนด์</div>  
      <div class="split-row">= เทรนด์ยังดำเนินต่อ</div>  
      <div class="split-row" style="color:var(--blue)">ใช้: ยืนยันเทรนด์ก่อนเข้า</div>  
    </div>  
    <div class="split-card" style="border-top:2px solid var(--orange);">  
      <div class="split-h" style="color:var(--orange)">🔄 CHoCH (Change of Character)</div>  
      <div class="split-row">ราคาทะลุ Swing สำคัญในทิศ<em>ตรงข้าม</em>เทรนด์</div>  
      <div class="split-row">= สัญญาณเตือนเทรนด์กำลังเปลี่ยน</div>  
      <div class="split-row" style="color:var(--orange)">ใช้: ระวัง Bias เปลี่ยน</div>  
    </div>  
  </div>  
  
  <!-- BOS/CHoCH demo -->  
  <div class="sbdemo-btns">  
    <div class="sbbtn active" onclick="showSB(this,'sb-up')">Uptrend + BOS</div>  
    <div class="sbbtn" onclick="showSB(this,'sb-choch')">Uptrend → CHoCH</div>  
  </div>  
  
  <div id="sb-up" class="chart-box">  
    <div class="chart-lbl">BOS ในเทรนด์ขึ้น — ทะลุ Swing High เดิม = เทรนด์ต่อ</div>  
    <svg class="ch" viewBox="0 0 680 200">  
      <line x1="0" y1="50" x2="680" y2="50" stroke="#1a2535" stroke-width="1"/>  
      <line x1="0" y1="100" x2="680" y2="100" stroke="#1a2535" stroke-width="1"/>  
      <line x1="0" y1="150" x2="680" y2="150" stroke="#1a2535" stroke-width="1"/>  
      <polyline points="40,165 110,120 175,108 250,68 320,84 400,40 470,55 560,18" fill="none" stroke="#38c478" stroke-width="2" stroke-linejoin="round" opacity=".6"/>  
      <!-- SH1 level line -->  
      <line x1="0" y1="68" x2="680" y2="68" stroke="#4390f0" stroke-width="1" stroke-dasharray="5,4" opacity=".5"/>  
      <text x="570" y="64" fill="#4390f0" font-size="10" font-family="JetBrains Mono">SH1 level</text>  
      <!-- SH1 -->  
      <circle cx="250" cy="68" r="6" fill="#38c478" stroke="#090d12" stroke-width="1.5"/>  
      <text x="238" y="58" fill="#38c478" font-size="11" font-family="JetBrains Mono" font-weight="600">SH1</text>  
      <!-- BOS arrow -->  
      <circle cx="400" cy="40" r="6" fill="#4390f0" stroke="#090d12" stroke-width="1.5"/>  
      <text x="388" y="30" fill="#4390f0" font-size="11" font-family="JetBrains Mono">BOS</text>  
      <text x="374" y="20" fill="#4390f0" font-size="9" font-family="JetBrains Mono">ทะลุ SH1</text>  
      <!-- arrow up -->  
      <line x1="400" y1="40" x2="400" y2="68" stroke="#4390f0" stroke-width="1.5" stroke-dasharray="3,2"/>  
    </svg>  
  </div>  
  
  <div id="sb-choch" class="chart-box" style="display:none">  
    <div class="chart-lbl">CHoCH — ราคาทะลุ HL ล่าสุด = สัญญาณ Uptrend กำลังสั่นคลอน</div>  
    <svg class="ch" viewBox="0 0 680 200">  
      <line x1="0" y1="50" x2="680" y2="50" stroke="#1a2535" stroke-width="1"/>  
      <line x1="0" y1="100" x2="680" y2="100" stroke="#1a2535" stroke-width="1"/>  
      <line x1="0" y1="150" x2="680" y2="150" stroke="#1a2535" stroke-width="1"/>  
      <!-- uptrend part -->  
      <polyline points="40,165 110,120 190,100 270,60 340,78" fill="none" stroke="#38c478" stroke-width="2" stroke-linejoin="round" opacity=".6"/>  
      <!-- fail + drop -->  
      <polyline points="340,78 400,95 460,112 540,148" fill="none" stroke="#e04f60" stroke-width="2" stroke-linejoin="round" opacity=".7"/>  
      <!-- HL level -->  
      <line x1="0" y1="100" x2="680" y2="100" stroke="#e89040" stroke-width="1" stroke-dasharray="5,4" opacity=".6"/>  
      <text x="570" y="97" fill="#e89040" font-size="10" font-family="JetBrains Mono">HL level</text>  
      <!-- HL point -->  
      <circle cx="190" cy="100" r="6" fill="#4390f0" stroke="#090d12" stroke-width="1.5"/>  
      <text x="175" y="117" fill="#4390f0" font-size="12" font-family="JetBrains Mono" font-weight="600">HL</text>  
      <!-- CHoCH -->  
      <circle cx="460" cy="112" r="6" fill="#e89040" stroke="#090d12" stroke-width="1.5"/>  
      <text x="440" y="132" fill="#e89040" font-size="12" font-family="JetBrains Mono" font-weight="600">CHoCH</text>  
      <text x="440" y="144" fill="#e89040" font-size="9" font-family="JetBrains Mono">ทะลุ HL → ระวัง!</text>  
      <line x1="460" y1="112" x2="460" y2="100" stroke="#e89040" stroke-width="1.5" stroke-dasharray="3,2"/>  
    </svg>  
  </div>  
  
  <div class="hl-red">  
    <strong>สำคัญ:</strong> CHoCH ไม่ใช่สัญญาณ Sell ทันที — มันแค่บอกว่า Bias เริ่มไม่ชัด ต้องรอยืนยันจากไทม์เฟรมใหญ่ก่อน  
  </div>  
  
  <div class="card">  
    <div class="card-h">แบบฝึกหัด</div>  
    <div class="quiz-q">ใน Uptrend ราคาดึงกลับมาทะลุต่ำกว่า HL ล่าสุด — สิ่งแรกที่ควรทำคืออะไร?</div>  
    <div class="quiz-opts" id="q2">  
      <div class="qopt" data-opt="w" aria-label="Sell ทันทีเพราะเทรนด์เปลี่ยน">Sell ทันทีเพราะเทรนด์เปลี่ยน</div>  
      <div class="qopt" data-opt="c" aria-label="หยุดหา Buy ชั่วคราว รอดู 4H ว่า Bias เปลี่ยนจริงไหม">หยุดหา Buy ชั่วคราว รอดู 4H ว่า Bias เปลี่ยนจริงไหม</div>  
      <div class="qopt" data-opt="w" aria-label="เพิ่มขนาดไม้ Buy เพราะราคาถูกลง">เพิ่มขนาดไม้ Buy เพราะราคาถูกลง</div>  
      <div class="qopt" data-opt="w" aria-label="ไม่ต้องทำอะไร เพราะเทรนด์ยังดี">ไม่ต้องทำอะไร เพราะเทรนด์ยังดี</div>  
    </div>  
    <div class="qfb" id="qf2"></div>  
  </div>  
  
  <div class="nav-row">  
    <button class="btn btn-dim" id="btnBackFrom2">← กลับ</button>  
    <button class="btn btn-gold" id="btnTo4From3">ทดสอบสุดท้าย →</button>  
  </div>  
</div>  
  
<!-- ════════════════════════════════════  
     CHAPTER 4 — FINAL TEST  
════════════════════════════════════ -->  
<div class="chapter" id="ch4">  
  <div class="sec-tag">บทที่ 5 · Final Test</div>  
  <div class="sec-title">ทดสอบโครงสร้างราคา</div>  
  <div class="sec-sub">4 ข้อ — ผ่านเกณฑ์ 3/4</div>  
  
  <div class="card" style="margin-bottom:10px;">  
    <div class="card-h">ข้อ 1</div>  
    <div class="quiz-q">กราฟ 4H แสดง: High 1 = 1950, High 2 = 1940, High 3 = 1928 และ Low 1 = 1920, Low 2 = 1908, Low 3 = 1895 — Bias คืออะไร?</div>  
    <div class="quiz-opts" id="fq1">  
      <div class="qopt" data-opt="w" aria-label="Uptrend — หา Buy" >Uptrend — หา Buy</div>  
      <div class="qopt" data-opt="c" aria-label="Downtrend — หา Sell" >Downtrend — หา Sell</div>  
      <div class="qopt" data-opt="w" aria-label="Sideways — ไม่เข้า">Sideways — ไม่เข้า</div>  
      <div class="qopt" data-opt="w" aria-label="ยังบอกไม่ได้">ยังบอกไม่ได้</div>  
    </div>  
    <div class="qfb" id="ffb1"></div>  
  </div>  
  
  <div class="card" style="margin-bottom:10px;">  
    <div class="card-h">ข้อ 2</div>  
    <div class="quiz-q">ใน Downtrend ราคา Pullback ขึ้นมา แต่ไม่ทะลุ LH เดิม แล้วกลับลงต่อ — สิ่งนี้บ่งบอกว่าอะไร?</div>  
    <div class="quiz-opts" id="fq2">  
      <div class="qopt" data-opt="c" aria-label="Downtrend ยังสมบูรณ์ LH ใหม่ต่ำกว่าเดิม">Downtrend ยังสมบูรณ์ LH ใหม่ต่ำกว่าเดิม</div>  
      <div class="qopt" data-opt="w" aria-label="CHoCH เกิดขึ้น เทรนด์กำลังเปลี่ยน">CHoCH เกิดขึ้น เทรนด์กำลังเปลี่ยน</div>  
      <div class="qopt" data-opt="w" aria-label="BOS เกิดขึ้น ควร Buy">BOS เกิดขึ้น ควร Buy</div>  
      <div class="qopt" data-opt="w" aria-label="เทรนด์เปลี่ยนเป็น Sideways">เทรนด์เปลี่ยนเป็น Sideways</div>  
    </div>  
    <div class="qfb" id="ffb2"></div>  
  </div>  
  
  <div class="card" style="margin-bottom:10px;">  
    <div class="card-h">ข้อ 3</div>  
    <div class="quiz-q">คุณดูกราฟ 4H เห็น HH HL ชัดเจน แต่พอดูกราฟ 15m เห็น LH LL — ควรเทรดทิศไหน?</div>  
    <div class="quiz-opts" id="fq3">  
      <div class="qopt" data-opt="c" aria-label="Buy ตาม Bias 4H — รอ Pullback บน 15m จบก่อน">Buy ตาม Bias 4H — รอ Pullback บน 15m จบก่อน</div>  
      <div class="qopt" data-opt="w" aria-label="Sell ตาม 15m เพราะเทรดได้เร็วกว่า">Sell ตาม 15m เพราะเทรดได้เร็วกว่า</div>  
      <div class="qopt" data-opt="w" aria-label="ไม่เทรดเพราะ Timeframe ขัดกัน">ไม่เทรดเพราะ Timeframe ขัดกัน</div>  
      <div class="qopt" data-opt="w" aria-label="เทรดทั้ง Buy และ Sell พร้อมกัน">เทรดทั้ง Buy และ Sell พร้อมกัน</div>  
    </div>  
    <div class="qfb" id="ffb3"></div>  
  </div>  
  
  <div class="card" style="margin-bottom:14px;">  
    <div class="card-h">ข้อ 4</div>  
    <div class="quiz-q">Swing High คือจุดที่ดีที่สุดในการ "ระบุ" แนวต้านชั่วคราว เพราะ?</div>  
    <div class="quiz-opts" id="fq4">  
      <div class="qopt" data-opt="w" aria-label="เพราะเป็นจุดที่อินดิเคเตอร์สัญญาณ">เพราะเป็นจุดที่อินดิเคเตอร์สัญญาณ</div>  
      <div class="qopt" data-opt="w" aria-label="เพราะเป็นจุดที่ราคาสูงที่สุดตลอดกาล">เพราะเป็นจุดที่ราคาสูงที่สุดตลอดกาล</div>  
      <div class="qopt" data-opt="c" aria-label="เพราะเป็นจุดที่ราคาเคย "เปลี่ยนทิศ" แล้วครั้งหนึ่ง จึงมีแนวโน้มตอบสนองซ้ำ">เพราะเป็นจุดที่ราคาเคย "เปลี่ยนทิศ" แล้วครั้งหนึ่ง จึงมีแนวโน้มตอบสนองซ้ำ</div>  
      <div class="qopt" data-opt="w" aria-label="เพราะตรงกับเส้น Moving Average">เพราะตรงกับเส้น Moving Average</div>  
    </div>  
    <div class="qfb" id="ffb4"></div>  
  </div>  
  
  <!-- Result box -->  
  <div class="complete-box" id="resultbox">  
    <div class="stars" id="result-stars">⭐⭐⭐</div>  
    <h3 id="result-title">ยอดเยี่ยม!</h3>  
    <p id="result-msg"></p>  
  </div>  
  
  <div class="nav-row">  
    <button class="btn btn-dim" id="btnBack3">← กลับ</button>  
    <button class="btn btn-gold" id="finbtn" style="display:none" onclick="showResult()">ดูผลลัพธ์ →</button>  
  </div>  
</div>  
  
</div><!-- /wrap -->  
  
<script>  
(function(){  
  // State  
  let xp = 0;  
  let currentTab = 0;  
  const tabDone = [false,false,false,false,false];  
  
  // Quiz data  
  const qData = {  
    q1:{ ci:0, ok:'✅ ถูก! HH และ HL ทั้งหมดสูงขึ้น = Uptrend ชัดเจน', bad:'❌ ดูอีกครั้ง: High ทุกจุดสูงขึ้น Low ทุกจุดก็สูงขึ้น = Uptrend (HH+HL)' },  
    q2:{ ci:1, ok:'✅ ถูก! CHoCH ไม่ใช่ Sell signal — มันคือสัญญาณเตือนให้หยุด Buy ชั่วคราวแล้วดู Bias ใหญ่ก่อน', bad:'❌ CHoCH = สัญญาณเตือน ไม่ใช่ Sell ทันที ต้องรอดู 4H ก่อน' },  
  };  
  
  // Final test data  
  const fqData = {  
    fq1:{ ci:1, ok:'✅ ถูก! High 1950→1940→1928 (ลดลง) และ Low 1920→1908→1895 (ลดลง) → Downtrend', bad:'❌ High/Low ไม่ลงครบ' },  
    fq2:{ ci:0, ok:'✅ ถูก! Pullback ไม่ทะลุ LH เดิม = LH ใหม่ต่ำกว่าเดิม → Downtrend ยังสมบูรณ์', bad:'❌ Pullback ทะลุ LH เดิม → ควร rethink' },  
    fq3:{ ci:0, ok:'✅ ถูก! Bias มาจาก 4H เสมอ — 15m ที่เป็น LH LL แค่ Pullback ในเทรนด์ขึ้น', bad:'❌ Bias มาจากไทม์เฟรมใหญ่ (4H) — LH LL บน 15m คือแค่ Pullback ในเทรนด์ขึ้น' },  
    fq4:{ ci:2, ok:'✅ ถูก! Swing High ใช้เป็นแนวรับแนวต้านเพราะเคยเปลี่ยนทิศมาก่อน', bad:'❌ Swing High สำคัญเพราะมันคือจุดที่ราคา "เคยเปลี่ยนทิศ"' },  
  };  
  let finalAnswers = [null,null,null,null];  
  let finalDone = 0;  
  
  // XP helper  
  function addXP(n){  
    xp = Math.min(xp+n, 600);  
    document.getElementById('xplbl').textContent = 'XP '+xp;  
    document.getElementById('xpbar').style.width = (xp/600*100)+'%';  
  }  
  
  // Tab navigation  
  function goTab(n){  
    document.querySelectorAll('.chapter').forEach((c,i) => c.classList.toggle('active', i===n));  
    document.querySelectorAll('.tab').forEach((t,i) => t.classList.toggle('active', i===n));  
    currentTab = n;  
    window.scrollTo({top:0,behavior:'smooth'});  
  }  
  
  // Quiz (single question)  
  const qDataMap = {  
    q1:{ ci:0, ok:'✅ ถูก! HH และ HL ทั้งหมดสูงขึ้น = Uptrend ชัดเจน', bad:'❌ ดูอีกครั้ง: High ทุกจุดสูงขึ้น Low ทุกจุดก็สูงขึ้น = Uptrend (HH+HL)' },  
    q2:{ ci:1, ok:'✅ ถูก! CHoCH ไม่ใช่ Sell signal — มันคือสัญญาณเตือนให้หยุด Buy ชั่วคราวแล้วดู Bias ใหญ่ก่อน', bad:'❌ CHoCH = สัญญาณเตือน ไม่ใช่ Sell ทันที ต้องรอดู 4H ก่อน' },  
  };  
  
  function quiz(id, el, ans, fbid){  
    const opts = document.querySelectorAll('#'+id+' .qopt');  
    opts.forEach(o => o.style.pointerEvents='none');  
    if(ans==='c'){  
      el.classList.add('correct');  
      document.getElementById(fbid).textContent = qDataMap[id].ok;  
      document.getElementById(fbid).className = 'qfb ok';  
      addXP(70);  
    } else {  
      el.classList.add('wrong');  
      opts[qDataMap[id].ci].classList.add('reveal');  
      document.getElementById(fbid).textContent = qDataMap[id].bad;  
      document.getElementById(fbid).className = 'qfb bad';  
    }  
  }  
  
  // Game  
  const pinAnswers = ['LL','LH','LL','LH','LL','LH']; // downtrend pattern  
  const pinColors = { LL:'#e89040', LH:'#e04f60', HH:'#38c478', HL:'#4390f0' };  
  const pinLabels = ['LL1','LH1','LL2','LH2','LL3','LH3'];  
  let selectedPin = null;  
  let gameScore = 0;  
  let pinsDone = new Array(6).fill(false);  
  
  function selectPin(i){  
    if(pinsDone[i]) return;  
    selectedPin = i;  
    document.querySelectorAll('.pin circle').forEach((c,j) => {  
      c.setAttribute('stroke', j===i ? '#d4a84b' : '#5a6d80');  
      c.setAttribute('r', j===i ? 9 : 7);  
    });  
    document.getElementById('game-instr').textContent = 'จุดที่ '+i+' เลือกแล้ว — กดปุ่มด้านล่างเพื่อตอบ';  
    const fb = document.getElementById('gamefb');  
    fb.className = 'game-fb';  
  }  
  
  function answerPin(ans){  
    if(selectedPin === null){ return; }  
    const i = selectedPin;  
    const correct = pinAnswers[i];  
    const pinGroup = document.getElementById('pin'+i);  
    const circle = pinGroup.querySelector('circle');  
    const txt = pinGroup.querySelector('text');  
    const fb = document.getElementById('gamefb');  
  
    if(ans === correct){  
      circle.setAttribute('fill', pinColors[correct]);  
      circle.setAttribute('stroke', pinColors[correct]);  
      txt.textContent = pinLabels[i];  
      txt.setAttribute('fill', '#000');  
      circle.setAttribute('r', 14);  
      fb.textContent = '✅ ถูก! จุดนี้คือ '+pinLabels[i];  
      fb.className = 'game-fb ok';  
      pinsDone[i] = true;  
      gameScore++;  
      addXP(40);  
      document.getElementById('gscore').textContent = 'คะแนน: '+gameScore+' / 6';  
    } else {  
      fb.textContent = '❌ ไม่ใช่ — ลองใหม่ คิดดูว่าจุดนี้อยู่ตำแหน่งไหน (สูง/ต่ำ) และสูง/ต่ำกว่าจุดก่อนหน้าไหม';  
      fb.className = 'game-fb bad';  
    }  
    selectedPin = null;  
    document.querySelectorAll('.pin circle').forEach(c => { c.setAttribute('stroke','#5a6d80'); c.setAttribute('r',7); });  
    document.getElementById('game-instr').textContent = 'คลิกที่จุดบนกราฟที่มีวงกลม แล้วกดปุ่มด้านล่างเพื่อตอบ';  
  }  
  
  function resetGame(){  
    gameScore = 0; selectedPin = null;  
    pinsDone = new Array(6).fill(false);  
    document.getElementById('gscore').textContent = 'คะแนน: 0 / 6';  
    document.getElementById('gamefb').className = 'game-fb';  
    document.getElementById('game-instr').textContent = 'คลิกที่จุดบนกราฟที่มีวงกลม แล้วกดปุ่มด้านล่างเพื่อตอบ';  
    for(let i=0;i<6;i++){  
      const pin = document.getElementById('pin'+i);  
      const circle = pin.querySelector('circle');  
      const txt = pin.querySelector('text');  
      circle.setAttribute('fill','#1a2535');  
      circle.setAttribute('stroke','#5a6d80');  
      circle.setAttribute('r',7);  
      txt.textContent = '?';  
      txt.setAttribute('fill','#5a6d80');  
    }  
  }  
  
  // Structure Break toggle  
  function showSB(btn, id){  
    document.querySelectorAll('.sbbtn').forEach(b => b.classList.remove('active'));  
    btn.classList.add('active');  
    document.getElementById('sb-up').style.display = id==='sb-up' ? 'block' : 'none';  
    document.getElementById('sb-choch').style.display = id==='sb-choch' ? 'block' : 'none';  
  }  
  
  // Final quiz  
  const fqData = fqData;  
  
  let finalDoneSafe = 0;  
  
  function finalQ(qid, el, ans, fbid, idx){  
    const opts = document.querySelectorAll('#'+qid+' .qopt');  
    opts.forEach(o => o.style.pointerEvents='none');  
    const d = fqData[qid];  
    if(ans==='c'){  
      el.classList.add('correct');  
      document.getElementById(fbid).textContent = d.ok;  
      document.getElementById(fbid).className = 'qfb ok';  
      finalAnswers[idx] = true;  
      addXP(80);  
    } else {  
      el.classList.add('wrong');  
      opts[d.ci].classList.add('reveal');  
      document.getElementById(fbid).textContent = d.bad;  
      document.getElementById(fbid).className = 'qfb bad';  
      finalAnswers[idx] = false;  
    }  
    finalDone++;  
    if(finalDone >= 4){  
      document.getElementById('finbtn').style.display = 'inline-block';  
    }  
  }  
  
  function showResult(){  
    const score = finalAnswers.filter(Boolean).length;  
    const box = document.getElementById('resultbox');  
    box.style.display = 'block';  
    const stars = score >= 4 ? '⭐⭐⭐' : score >= 3 ? '⭐⭐' : '⭐';  
    document.getElementById('result-stars').textContent = stars;  
    if(score >= 4){  
      document.getElementById('result-title').textContent = 'เข้าใจโครงสร้างราคาแล้ว!';  
      document.getElementById('result-msg').textContent = 'ยอดเยี่ยม! ได้ '+score+'/4 — พร้อมเรียน ATR และ TCD ในขั้นต่อไป';  
      addXP(100);  
    } else if(score >= 3){  
      document.getElementById('result-title').textContent = 'ผ่านเกณฑ์!';  
      document.getElementById('result-msg').textContent = 'ได้ '+score+'/4 — ทบทวนข้อที่พลาดก่อนไปบทถัดไป';  
    } else {  
      document.getElementById('result-title').textContent = 'ยังไม่ผ่าน';  
      document.getElementById('result-msg').textContent = 'ได้ '+score+'/4 — แนะนำกลับไปอ่านบทที่ 1–2 ก่อนลองใหม่';  
    }  
    box.scrollIntoView({behavior:'smooth', block:'center'});  
    // mark all tabs done  
    for(let i=0;i<5;i++) document.querySelectorAll('.tab')[i].classList.add('done');  
  }  
  
  // Init events  
  document.addEventListener('DOMContentLoaded', () => {  
    // Tabs click  
    document.querySelectorAll('.tab').forEach((el, idx) => {  
      el.addEventListener('click', () => goTab(idx));  
    });  
  
    // Header UX: XP and start navigation  
    const btnTo1 = document.getElementById('btnTo1FromCh0') || document.getElementById('btnTo1FromCh0');  
    if(btnTo1){  
      btnTo1.addEventListener('click', () => { goTab(1); addXP(50); });  
    }  
    // Alternative wired button if IDs differ after rewrite  
    const btnTo1Alt = document.getElementById('btnTo1FromCh0');  
    if(btnTo1Alt){  
      btnTo1Alt.addEventListener('click', ()=>{ goTab(1); addXP(50); });  
    }  
  
    // From CH0 to CH2  
    const btnTo2FromCh0 = document.getElementById('btnTo2From3') || document.getElementById('btnTo2From3');  
    if(btnTo2FromCh0){  
      btnTo2FromCh0.addEventListener('click', ()=>{ goTab(2); addXP(50); });  
    }  
    // Back and other navigations  
    const btnBack0 = document.getElementById('btnBack0');  
    if(btnBack0) btnBack0.addEventListener('click', ()=> goTab(0));  
  
    const btnBack1 = document.getElementById('btnBack1');  
    if(btnBack1) btnBack1.addEventListener('click', ()=> goTab(1));  
  
    const btnBackFrom2 = document.getElementById('btnBackFrom2');  
    if(btnBackFrom2) btnBackFrom2.addEventListener('click', ()=> goTab(1));  
  
    const btnTo4From2 = document.getElementById('btnTo4From2');  
    if(btnTo4From2) btnTo4From2.addEventListener('click', ()=> { goTab(4); addXP(50); });  
  
    const btnBack3 = document.getElementById('btnBack3');  
    if(btnBack3) btnBack3.addEventListener('click', ()=> goTab(3));  
  
    const btnBackFrom3 = document.getElementById('btnBackFrom3');  
    if(btnBackFrom3) btnBackFrom3.addEventListener('click', ()=> goTab(2));  
  
    const btnBack2 = document.getElementById('btnBack2');  
    if(btnBack2) btnBack2.addEventListener('click', ()=> goTab(2));  
  
    const btnTo4From3 = document.getElementById('btnTo4From3');  
    if(btnTo4From3) btnTo4From3.addEventListener('click', ()=> { goTab(4); addXP(50); });  
  
    // Final btn  
    const finBtn = document.getElementById('finbtn');  
    if(finBtn) finBtn.addEventListener('click', ()=> showResult());  
  
    // Pins game  
    // Bind pin click via inline handlers already present; also ensure reset works  
    document.getElementById('btnBackFrom2')?.addEventListener('click', ()=> { resetGame(); });  
  
  });  
  
  // Reusable: assign inline quiz options with events (for q1, q2 on this page)  
  // Simple handler for q1  
  const q1opts = document.querySelectorAll('#q1 .qopt');  
  if(q1opts.length){  
    q1opts.forEach((el, idx) => {  
      el.addEventListener('click', () => {  
        // map index to 'c' for the first option as correct as per data  
        const isCorrect = (idx === qData.q1.ci);  
        quiz('q1', el, isCorrect ? 'c' : 'w', 'qf1');  
      });  
    });  
  }  
  
  // Final test option handlers  
  // Q1  
  document.querySelectorAll('#fq1 .qopt').forEach((el, idx) => {  
    el.addEventListener('click', () => finalQ('fq1', el, idx===fqData.fq1.ci ? 'c' : 'w', 'ffb1', 0));  
  });  
  // Q2  
  document.querySelectorAll('#fq2 .qopt').forEach((el, idx) => {  
    el.addEventListener('click', () => finalQ('fq2', el, idx===fqData.fq2.ci ? 'c' : 'w', 'ffb2', 1));  
  });  
  // Q3  
  document.querySelectorAll('#fq3 .qopt').forEach((el, idx) => {  
    el.addEventListener('click', () => finalQ('fq3', el, idx===fqData.fq3.ci ? 'c' : 'w', 'ffb3', 2));  
  });  
  // Q4  
  document.querySelectorAll('#fq4 .qopt').forEach((el, idx) => {  
    el.addEventListener('click', () => finalQ('fq4', el, idx===fqData.fq4.ci ? 'c' : 'w', 'ffb4', 3));  
  });  
  
  // Init XP text  
  document.getElementById('xplbl').textContent = 'XP '+xp;  
})();  
  
// End of script  
</script>  
  
</body>  
</html>  
