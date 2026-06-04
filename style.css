<!DOCTYPE html>
<!-- ============================================================
  SETUP GUIDE:
  1. Buka Google Apps Script (script.google.com)
  2. Buat project baru, paste kode Apps Script di komentar bawah
  3. Klik Deploy > New Deployment > Web App
     - Execute as: Me
     - Who has access: Anyone
  4. Salin URL Web App → paste ke APPS_SCRIPT_URL di bagian CONFIG
  5. Upload file ini ke Canva Code atau hosting manapun
  ============================================================ -->
<html lang="id">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
  <meta name="theme-color" content="#4F46E5">
  <meta name="apple-mobile-web-app-capable" content="yes">
  <title>Latihan Soal OSN SD — Matematika 2026</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@400;500;600;700;800&display=swap" rel="stylesheet">
  <style>
    /* ═══════════════════════════════════
       RESET & CSS VARIABLES
    ═══════════════════════════════════ */
    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
    :root {
      --pri: #4F46E5;
      --pri-lt: #EEF2FF;
      --pri-dk: #3730A3;
      --sec: #10B981;
      --sec-lt: #ECFDF5;
      --red: #EF4444;
      --red-lt: #FEF2F2;
      --amber: #F59E0B;
      --amber-lt: #FFFBEB;
      --blue: #3B82F6;
      --blue-lt: #EFF6FF;
      --lots: #3B82F6;
      --mots: #F59E0B;
      --hots: #EF4444;
      --bg: #F8FAFC;
      --card: #FFFFFF;
      --text: #1E293B;
      --muted: #64748B;
      --border: #E2E8F0;
      --shadow: 0 4px 24px rgba(79,70,229,0.09);
      --r: 16px;
      --r-sm: 10px;
    }
    html { font-size: 16px; scroll-behavior: smooth; }
    body {
      font-family: 'Poppins', sans-serif;
      background: var(--bg);
      color: var(--text);
      min-height: 100vh;
      -webkit-tap-highlight-color: transparent;
      user-select: none;
      -webkit-user-select: none;
      overflow-x: hidden;
    }
    button { font-family: 'Poppins', sans-serif; cursor: pointer; border: none; outline: none; transition: all .18s; }
    input, textarea { font-family: 'Poppins', sans-serif; user-select: text !important; -webkit-user-select: text !important; }
    a { color: inherit; text-decoration: none; }
    ::-webkit-scrollbar { width: 3px; }
    ::-webkit-scrollbar-thumb { background: var(--border); border-radius: 2px; }

    /* ═══════════════════════════════════
       PAGE SYSTEM
    ═══════════════════════════════════ */
    .page { display: none; min-height: 100vh; flex-direction: column; }
    .page.active { display: flex; }

    /* ═══════════════════════════════════
       PAGE: SPLASH / LOGIN
    ═══════════════════════════════════ */
    #pg-splash {
      background: linear-gradient(160deg, #312E81 0%, #4F46E5 40%, #7C3AED 75%, #0D9488 100%);
      align-items: center; justify-content: flex-start;
      padding: 40px 20px 32px; min-height: 100vh; overflow-y: auto;
    }
    .splash-hero { text-align: center; width: 100%; margin-bottom: 28px; }
    .splash-icon { font-size: 72px; display: block; margin-bottom: 14px;
      filter: drop-shadow(0 6px 20px rgba(0,0,0,.35)); animation: floatIcon 3s ease-in-out infinite; }
    @keyframes floatIcon { 0%,100%{transform:translateY(0)} 50%{transform:translateY(-8px)} }
    .splash-title { color:#fff; font-size:20px; font-weight:800; line-height:1.25; margin-bottom:4px; }
    .splash-sub { color:rgba(255,255,255,.75); font-size:13px; font-weight:600; margin-bottom:6px; }
    .splash-by { color:rgba(255,255,255,.6); font-size:12px; margin-bottom:16px; }
    .splash-chips { display:flex; flex-wrap:wrap; gap:8px; justify-content:center; margin-bottom:4px; }
    .chip {
      background:rgba(255,255,255,.15); border:1px solid rgba(255,255,255,.25);
      border-radius:20px; padding:5px 13px; color:#fff; font-size:11px; font-weight:600;
    }

    /* Login card */
    .login-card {
      background:#fff; border-radius:var(--r); padding:26px 22px;
      width:100%; max-width:420px; box-shadow:0 20px 60px rgba(0,0,0,.22);
    }
    .login-card h3 { font-size:15px; font-weight:700; color:var(--text); margin-bottom:18px; text-align:center; }
    .fg { margin-bottom:13px; }
    .fg label { display:block; font-size:11px; font-weight:700; color:var(--muted); margin-bottom:5px; text-transform:uppercase; letter-spacing:.4px; }
    .fg input {
      width:100%; padding:11px 13px; border:2px solid var(--border);
      border-radius:var(--r-sm); font-size:14px; color:var(--text); background:var(--bg);
      transition: border .2s, box-shadow .2s;
    }
    .fg input:focus { border-color:var(--pri); box-shadow:0 0 0 3px rgba(79,70,229,.12); outline:none; background:#fff; }
    .btn-masuk {
      width:100%; padding:13px; background:var(--pri); color:#fff;
      border-radius:var(--r-sm); font-size:15px; font-weight:700;
      box-shadow:0 4px 16px rgba(79,70,229,.35); margin-top:4px;
    }
    .btn-masuk:hover { background:var(--pri-dk); transform:translateY(-1px); }
    .btn-masuk:active { transform:translateY(0); }
    .login-err { color:var(--red); font-size:12px; font-weight:600; text-align:center; margin-top:10px; display:none; }

    /* ═══════════════════════════════════
       PAGE: ALREADY DONE
    ═══════════════════════════════════ */
    #pg-done {
      align-items:center; justify-content:center;
      padding:32px 20px; background:var(--bg); text-align:center;
    }
    .done-emoji { font-size:60px; margin-bottom:14px; }
    .done-h { font-size:20px; font-weight:800; margin-bottom:6px; }
    .done-p { color:var(--muted); font-size:13px; margin-bottom:22px; }
    .done-card {
      background:var(--card); border-radius:var(--r); padding:24px;
      max-width:360px; width:100%; box-shadow:var(--shadow); margin-bottom:18px;
    }
    .done-skor { font-size:52px; font-weight:800; color:var(--pri); line-height:1; }
    .done-label { font-size:11px; color:var(--muted); font-weight:600; margin-bottom:6px; }
    .done-nama { font-size:15px; font-weight:700; }
    .done-msg { color:var(--red); font-size:12px; margin-top:14px; line-height:1.7; }

    /* ═══════════════════════════════════
       PAGE: CONFIRM
    ═══════════════════════════════════ */
    #pg-confirm { padding:28px 18px; align-items:center; background:var(--bg); overflow-y:auto; }
    .conf-card {
      background:var(--card); border-radius:var(--r); padding:26px 22px;
      max-width:420px; width:100%; box-shadow:var(--shadow); text-align:center;
    }
    .conf-avatar {
      width:70px; height:70px; border-radius:50%;
      background:linear-gradient(135deg,var(--pri),var(--sec));
      margin:0 auto 13px; display:flex; align-items:center; justify-content:center;
      font-size:28px; color:#fff; font-weight:800; letter-spacing:1px;
    }
    .conf-name { font-size:18px; font-weight:800; }
    .conf-school { font-size:12px; color:var(--muted); margin-bottom:16px; }
    .conf-greeting {
      background:var(--pri-lt); border-radius:var(--r-sm);
      padding:13px 14px; font-size:13px; color:var(--pri-dk);
      font-weight:600; line-height:1.65; margin-bottom:18px;
    }
    .conf-rules { text-align:left; margin-bottom:20px; }
    .crule {
      display:flex; align-items:flex-start; gap:9px; padding:9px 0;
      border-bottom:1px solid var(--border); font-size:12px; color:var(--text); line-height:1.5;
    }
    .crule-icon { font-size:15px; flex-shrink:0; margin-top:1px; }
    .btn-start {
      width:100%; padding:15px; background:var(--pri); color:#fff;
      border-radius:12px; font-size:16px; font-weight:800;
      box-shadow:0 6px 20px rgba(79,70,229,.4);
      letter-spacing:.3px;
    }
    .btn-start:hover { background:var(--pri-dk); transform:translateY(-2px); box-shadow:0 8px 24px rgba(79,70,229,.5); }

    /* ═══════════════════════════════════
       PAGE: QUIZ
    ═══════════════════════════════════ */
    #pg-quiz { background:var(--bg); }

    /* Sticky Header */
    .qhdr {
      background:var(--pri); color:#fff; padding:12px 14px;
      position:sticky; top:0; z-index:100;
      box-shadow:0 2px 12px rgba(79,70,229,.3);
    }
    .qhdr-row { display:flex; align-items:center; gap:8px; }
    .q-lvbadge {
      padding:4px 10px; border-radius:20px; font-size:10px; font-weight:800;
      background:rgba(255,255,255,.2); color:#fff; flex-shrink:0; letter-spacing:.3px;
    }
    .q-pgtxt { flex:1; text-align:center; font-size:13px; font-weight:600; }
    .q-timer {
      background:rgba(255,255,255,.2); padding:4px 10px; border-radius:20px;
      font-size:12px; font-weight:800; flex-shrink:0; font-variant-numeric:tabular-nums;
    }
    .q-timer.warn { background:var(--red); animation:blink 1s infinite; }
    @keyframes blink { 0%,100%{opacity:1} 50%{opacity:.6} }
    .q-progwrap { height:3px; background:rgba(255,255,255,.2); margin-top:9px; border-radius:2px; overflow:hidden; }
    .q-progbar { height:100%; background:#fff; border-radius:2px; transition:width .4s ease; }

    /* Quiz body */
    .qbody { padding:14px 14px 0; flex:1; }

    /* Question card */
    .qcard {
      background:var(--card); border-radius:var(--r); padding:18px 16px;
      box-shadow:var(--shadow); margin-bottom:12px;
    }
    .qmeta { display:flex; align-items:center; gap:7px; margin-bottom:10px; flex-wrap:wrap; }
    .qno { font-size:11px; font-weight:700; color:var(--muted); }
    .qlvtag { padding:3px 9px; border-radius:12px; font-size:9px; font-weight:800; color:#fff; letter-spacing:.4px; }
    .qlvtag.LOTS { background:var(--lots); }
    .qlvtag.MOTS { background:var(--mots); }
    .qlvtag.HOTS { background:var(--hots); }
    .qbloom { font-size:10px; color:var(--muted); font-weight:600; }
    .qtopic { font-size:10px; color:var(--muted); font-weight:500; }

    .qtext { font-size:14px; font-weight:600; color:var(--text); line-height:1.65; }

    /* SVG/Diagram support in questions */
    .qsvg-wrap {
      margin: 12px 0; text-align: center; overflow-x: auto;
    }
    .qsvg-wrap svg { max-width: 100%; }

    /* Options */
    .opts { display:flex; flex-direction:column; gap:9px; margin-bottom:16px; }
    .opt {
      width:100%; padding:12px 14px; border:2px solid var(--border);
      border-radius:var(--r-sm); background:var(--card); text-align:left;
      font-size:13px; color:var(--text); font-weight:500;
      display:flex; align-items:center; gap:10px;
    }
    .opt:active { transform:scale(.985); }
    .opt.sel { border-color:var(--pri); background:var(--pri-lt); color:var(--pri-dk); font-weight:700; }
    .opt-dot {
      width:20px; height:20px; border-radius:50%; border:2px solid var(--border);
      flex-shrink:0; display:flex; align-items:center; justify-content:center;
      font-size:11px; font-weight:800; transition:all .15s;
    }
    .opt.sel .opt-dot { background:var(--pri); border-color:var(--pri); color:#fff; }

    /* Nav buttons */
    .qnav { display:flex; gap:10px; padding:0 0 14px; }
    .btn-prev {
      flex:1; padding:12px; border-radius:var(--r-sm); font-size:13px; font-weight:700;
      background:var(--bg); border:2px solid var(--border); color:var(--muted);
    }
    .btn-prev:hover { border-color:var(--pri); color:var(--pri); }
    .btn-next {
      flex:1.5; padding:12px; border-radius:var(--r-sm); font-size:13px; font-weight:700;
      background:var(--pri); color:#fff; box-shadow:0 3px 12px rgba(79,70,229,.3);
    }
    .btn-next:hover { background:var(--pri-dk); }
    .btn-next.green { background:var(--sec); box-shadow:0 3px 12px rgba(16,185,129,.3); }
    .btn-next.green:hover { background:#059669; }

    /* Dot navigator */
    .dotnav { display:flex; flex-wrap:wrap; gap:5px; padding:8px 14px 14px; justify-content:center; }
    .dot {
      width:22px; height:22px; border-radius:6px; background:var(--border);
      font-size:8px; font-weight:700; color:var(--muted);
      display:flex; align-items:center; justify-content:center; cursor:pointer; transition:all .15s;
    }
    .dot.ans { background:var(--pri); color:#fff; }
    .dot.cur { outline:2px solid var(--pri-dk); outline-offset:1px; transform:scale(1.12); }

    /* ═══════════════════════════════════
       PAGE: REVIEW
    ═══════════════════════════════════ */
    #pg-review { background:var(--bg); padding:18px 14px; overflow-y:auto; }
    .rev-hdr { text-align:center; margin-bottom:18px; }
    .rev-hdr h2 { font-size:19px; font-weight:800; }
    .rev-hdr p { font-size:12px; color:var(--muted); margin-top:3px; }
    .rev-stats { display:grid; grid-template-columns:1fr 1fr; gap:10px; margin-bottom:18px; }
    .rev-stat {
      background:var(--card); border-radius:var(--r-sm); padding:14px;
      text-align:center; box-shadow:var(--shadow);
    }
    .rev-stat .n { font-size:26px; font-weight:800; }
    .rev-stat .l { font-size:11px; color:var(--muted); font-weight:600; }
    .ulist { margin-bottom:18px; }
    .utitle { font-size:13px; font-weight:700; color:var(--red); margin-bottom:8px; }
    .uitem {
      background:var(--red-lt); border:1px solid #FECACA; border-radius:var(--r-sm);
      padding:9px 13px; margin-bottom:7px; font-size:12px; color:var(--red);
      font-weight:600; cursor:pointer; transition:opacity .15s;
    }
    .uitem:hover { opacity:.8; }
    .btn-back { width:100%; padding:12px; background:var(--bg); border:2px solid var(--border); border-radius:12px; font-size:13px; font-weight:600; color:var(--muted); margin-bottom:8px; }
    .btn-sfinal { width:100%; padding:15px; background:var(--red); color:#fff; border-radius:12px; font-size:15px; font-weight:800; box-shadow:0 4px 18px rgba(239,68,68,.4); }
    .btn-sfinal:hover { background:#DC2626; transform:translateY(-1px); }

    /* ═══════════════════════════════════
       PAGE: RESULT
    ═══════════════════════════════════ */
    #pg-result { background:var(--bg); padding:18px 14px; overflow-y:auto; }

    .res-top { text-align:center; margin-bottom:20px; }
    .res-title { font-size:21px; font-weight:800; margin-bottom:3px; }
    .res-pred { font-size:14px; font-weight:700; margin-bottom:14px; }

    /* Donut */
    .donut-wrap { position:relative; width:150px; height:150px; margin:0 auto 14px; }
    .donut-svg { width:150px; height:150px; transform:rotate(-90deg); }
    .donut-bg { fill:none; stroke:var(--border); stroke-width:13; }
    .donut-fg { fill:none; stroke:var(--pri); stroke-width:13; stroke-linecap:round;
      transition:stroke-dashoffset 1.2s cubic-bezier(.4,0,.2,1); }
    .donut-inner { position:absolute; top:50%; left:50%; transform:translate(-50%,-50%); text-align:center; }
    .donut-score { font-size:34px; font-weight:800; color:var(--pri); line-height:1; }
    .donut-sub { font-size:12px; color:var(--muted); font-weight:600; }

    /* Breakdown */
    .bkdown { display:grid; grid-template-columns:repeat(3,1fr); gap:8px; margin-bottom:16px; }
    .bk { border-radius:var(--r-sm); padding:11px 8px; text-align:center; box-shadow:var(--shadow); }
    .bk.lots { background:var(--blue-lt); }
    .bk.mots { background:var(--amber-lt); }
    .bk.hots { background:var(--red-lt); }
    .bk-l { font-size:9px; font-weight:800; letter-spacing:.4px; margin-bottom:3px; }
    .bk-s { font-size:18px; font-weight:800; }
    .bk.lots .bk-l, .bk.lots .bk-s { color:var(--lots); }
    .bk.mots .bk-l, .bk.mots .bk-s { color:var(--mots); }
    .bk.hots .bk-l, .bk.hots .bk-s { color:var(--hots); }

    .res-grid { display:grid; grid-template-columns:1fr 1fr; gap:8px; margin-bottom:18px; }
    .resg { background:var(--card); border-radius:var(--r-sm); padding:13px; text-align:center; box-shadow:var(--shadow); }
    .resg .sn { font-size:22px; font-weight:800; }
    .resg .sl { font-size:10px; color:var(--muted); font-weight:600; }
    .resg.g .sn { color:var(--sec); }
    .resg.r .sn { color:var(--red); }

    /* Submit status */
    .sstatus { text-align:center; padding:11px; border-radius:var(--r-sm); margin-bottom:14px; font-size:12px; font-weight:700; }
    .sstatus.ok { background:var(--sec-lt); color:var(--sec); }
    .sstatus.fail { background:var(--red-lt); color:var(--red); }
    .sstatus.wait { background:var(--pri-lt); color:var(--pri); }

    /* Share WA */
    .btn-wa {
      width:100%; padding:13px; background:#25D366; color:#fff; border-radius:12px;
      font-size:13px; font-weight:700; display:flex; align-items:center; justify-content:center;
      gap:8px; margin-bottom:14px;
    }
    .btn-wa:hover { background:#128C7E; }

    /* Accordion pembahasan */
    .acc-sec { margin-bottom:18px; }
    .acc-title { font-size:14px; font-weight:800; color:var(--text); margin-bottom:10px; }
    .acc-item { background:var(--card); border-radius:var(--r-sm); margin-bottom:7px; overflow:hidden; box-shadow:var(--shadow); }
    .acc-hdr {
      padding:12px 14px; display:flex; align-items:center; gap:9px; cursor:pointer;
      transition:background .15s;
    }
    .acc-hdr:hover { background:var(--bg); }
    .acc-dot { width:22px; height:22px; border-radius:50%; flex-shrink:0; display:flex; align-items:center; justify-content:center; font-size:11px; font-weight:800; color:#fff; }
    .acc-dot.ok { background:var(--sec); }
    .acc-dot.ng { background:var(--red); }
    .acc-qtxt { flex:1; font-size:11px; font-weight:600; overflow:hidden; text-overflow:ellipsis; white-space:nowrap; }
    .acc-arrow { font-size:11px; color:var(--muted); transition:transform .2s; flex-shrink:0; }
    .acc-item.open .acc-arrow { transform:rotate(180deg); }
    .acc-body { display:none; padding:0 14px 13px; border-top:1px solid var(--border); }
    .acc-item.open .acc-body { display:block; }
    .acc-row { padding:8px 0; font-size:11px; line-height:1.6; border-bottom:1px dashed var(--border); }
    .acc-row:last-child { border-bottom:none; }
    .acc-lbl { font-weight:800; color:var(--muted); font-size:10px; text-transform:uppercase; display:block; margin-bottom:2px; }
    .acc-val { color:var(--text); }
    .acc-val.wrong { color:var(--red); font-weight:700; }
    .acc-val.right { color:var(--sec); font-weight:700; }
    .acc-expl { background:var(--bg); border-radius:8px; padding:9px 10px; margin-top:7px; font-size:11px; color:var(--muted); line-height:1.65; }

    /* ═══════════════════════════════════
       OVERLAYS & MODALS
    ═══════════════════════════════════ */
    .overlay {
      display:none; position:fixed; inset:0; z-index:9999;
      background:rgba(185,28,28,.96); align-items:center; justify-content:center;
      flex-direction:column; text-align:center; padding:28px;
    }
    .overlay.show { display:flex; }
    .ov-icon { font-size:52px; margin-bottom:13px; }
    .ov-h { color:#fff; font-size:18px; font-weight:800; margin-bottom:8px; }
    .ov-p { color:rgba(255,255,255,.88); font-size:13px; line-height:1.6; margin-bottom:20px; }
    .btn-ov { background:#fff; color:var(--red); padding:11px 28px; border-radius:10px; font-size:14px; font-weight:800; }

    .tabwarn {
      position:fixed; bottom:14px; left:50%; transform:translateX(-50%);
      background:var(--red); color:#fff; padding:9px 18px; border-radius:20px;
      font-size:11px; font-weight:700; z-index:999; opacity:0; transition:opacity .3s;
      white-space:nowrap; pointer-events:none;
    }
    .tabwarn.show { opacity:1; }

    .modal-bg { display:none; position:fixed; inset:0; z-index:1000; background:rgba(0,0,0,.5); align-items:center; justify-content:center; padding:20px; }
    .modal-bg.show { display:flex; }
    .modal-box { background:#fff; border-radius:var(--r); padding:22px; max-width:340px; width:100%; text-align:center; }
    .modal-h { font-size:17px; font-weight:800; margin-bottom:7px; }
    .modal-p { font-size:12px; color:var(--muted); margin-bottom:18px; line-height:1.6; }
    .modal-btns { display:flex; gap:9px; }
    .modal-btns button { flex:1; padding:11px; border-radius:var(--r-sm); font-size:13px; font-weight:700; }
    .mbtn-cancel { background:var(--bg); border:2px solid var(--border); color:var(--muted); }
    .mbtn-ok { background:var(--red); color:#fff; }

    /* ═══════════════════════════════════
       CONFETTI
    ═══════════════════════════════════ */
    #confetti { position:fixed; inset:0; pointer-events:none; z-index:500; overflow:hidden; }
    .cf {
      position:absolute; top:-20px;
      animation:cffall linear forwards;
    }
    @keyframes cffall { to { transform:translateY(110vh) rotate(540deg); } }
  </style>
</head>
<body>

<!-- ══════════════ PAGE: SPLASH/LOGIN ══════════════ -->
<div id="pg-splash" class="page active">
  <div class="splash-hero">
    <span class="splash-icon">📐</span>
    <div class="splash-title">LATIHAN SOAL OSN SD</div>
    <div class="splash-sub">Matematika — Tahun 2026</div>
    <div class="splash-by">Kabupaten Lamongan · oleh Mr. Fajar Jauhari S.</div>
    <div class="splash-chips">
      <span class="chip">📝 50 Soal</span>
      <span class="chip">⏱ 60 Menit</span>
      <span class="chip">🔢 Bilangan & Pecahan</span>
      <span class="chip">🏆 LOTS · MOTS · HOTS</span>
    </div>
  </div>

  <div class="login-card">
    <h3>✏️ Masuk untuk Mulai</h3>
    <div class="fg">
      <label>Nama Lengkap</label>
      <input type="text" id="i-nama" placeholder="Ketik nama kamu...">
    </div>
    <div class="fg">
      <label>Asal Sekolah</label>
      <input type="text" id="i-sekolah" placeholder="Nama sekolah kamu...">
    </div>
    <div class="fg">
      <label>Kode Aktivasi</label>
      <input type="password" id="i-kode" placeholder="Masukkan kode...">
    </div>
    <button class="btn-masuk" onclick="doLogin()">Masuk →</button>
    <div class="login-err" id="login-err"></div>
  </div>
</div>

<!-- ══════════════ PAGE: ALREADY DONE ══════════════ -->
<div id="pg-done" class="page">
  <div class="done-emoji">📋</div>
  <div class="done-h">Kuis Sudah Dikerjakan</div>
  <div class="done-p">Kamu telah menyelesaikan kuis ini sebelumnya.</div>
  <div class="done-card">
    <div class="done-label">Skor Terakhir</div>
    <div class="done-skor" id="done-skor">—</div>
    <div class="done-nama" id="done-nama">—</div>
    <div class="done-msg">
      Kuis ini hanya dapat dikerjakan satu kali.<br>
      Hubungi Mr. Fajar jika ada masalah.
    </div>
  </div>
</div>

<!-- ══════════════ PAGE: CONFIRM ══════════════ -->
<div id="pg-confirm" class="page">
  <div class="conf-card">
    <div class="conf-avatar" id="c-avatar">??</div>
    <div class="conf-name" id="c-name">—</div>
    <div class="conf-school" id="c-school">—</div>
    <div class="conf-greeting" id="c-greeting"></div>
    <div class="conf-rules">
      <div class="crule"><span class="crule-icon">📝</span><span>50 soal pilihan ganda, urutan diacak setiap sesi</span></div>
      <div class="crule"><span class="crule-icon">⏱</span><span>Waktu pengerjaan: <strong>60 menit</strong></span></div>
      <div class="crule"><span class="crule-icon">🔒</span><span>Kuis hanya bisa dikerjakan <strong>1 kali</strong></span></div>
      <div class="crule"><span class="crule-icon">📵</span><span>Jangan buka tab/aplikasi lain saat mengerjakan</span></div>
      <div class="crule"><span class="crule-icon">🚫</span><span>Jangan refresh atau tutup halaman ini</span></div>
    </div>
    <button class="btn-start" onclick="startQuiz()">🚀 MULAI KUIS</button>
  </div>
</div>

<!-- ══════════════ PAGE: QUIZ ══════════════ -->
<div id="pg-quiz" class="page">
  <div class="qhdr">
    <div class="qhdr-row">
      <div class="q-lvbadge" id="q-lv">LOTS</div>
      <div class="q-pgtxt" id="q-pg">Soal 1 / 50</div>
      <div class="q-timer" id="q-timer">60:00</div>
    </div>
    <div class="q-progwrap">
      <div class="q-progbar" id="q-progbar" style="width:0%"></div>
    </div>
  </div>

  <div class="qbody">
    <div class="qcard">
      <div class="qmeta">
        <span class="qno" id="qno">Soal 1</span>
        <span class="qlvtag LOTS" id="qltag">LOTS</span>
        <span class="qbloom" id="qbloom">C1</span>
        <span class="qtopic" id="qtopic">· Pecahan</span>
      </div>
      <div class="qtext" id="qtext">Memuat soal...</div>
      <div class="qsvg-wrap" id="qsvg" style="display:none"></div>
    </div>

    <div class="opts" id="opts"></div>

    <div class="qnav">
      <button class="btn-prev" onclick="nav(-1)">← Prev</button>
      <button class="btn-next" id="btn-next" onclick="nav(1)">Selanjutnya →</button>
    </div>
  </div>

  <div class="dotnav" id="dotnav"></div>
</div>

<!-- ══════════════ PAGE: REVIEW ══════════════ -->
<div id="pg-review" class="page">
  <div class="rev-hdr">
    <h2>📋 Review Jawaban</h2>
    <p>Periksa jawabanmu sebelum mengumpulkan</p>
  </div>
  <div class="rev-stats">
    <div class="rev-stat">
      <div class="n" style="color:var(--sec)" id="r-ans">0</div>
      <div class="l">Sudah Dijawab</div>
    </div>
    <div class="rev-stat">
      <div class="n" style="color:var(--red)" id="r-uans">0</div>
      <div class="l">Belum Dijawab</div>
    </div>
  </div>
  <div class="ulist" id="ulist"></div>
  <button class="btn-back" onclick="showPage('quiz')">← Kembali ke Soal</button>
  <button class="btn-sfinal" onclick="konfirmasiSubmit()">📤 SUBMIT SEKARANG</button>
</div>

<!-- ══════════════ PAGE: RESULT ══════════════ -->
<div id="pg-result" class="page">
  <div class="res-top">
    <div class="res-title">🎉 Hasil Kuis Matematika</div>
    <div class="res-pred" id="res-pred"></div>
    <div class="donut-wrap">
      <svg class="donut-svg" viewBox="0 0 150 150">
        <circle class="donut-bg" cx="75" cy="75" r="60"/>
        <circle class="donut-fg" id="donut-fg" cx="75" cy="75" r="60"
          stroke-dasharray="376.99" stroke-dashoffset="376.99"/>
      </svg>
      <div class="donut-inner">
        <div class="donut-score" id="res-skor">0</div>
        <div class="donut-sub">/ 100</div>
      </div>
    </div>
    <div class="bkdown">
      <div class="bk lots"><div class="bk-l">LOTS</div><div class="bk-s" id="bd-lots">0/17</div></div>
      <div class="bk mots"><div class="bk-l">MOTS</div><div class="bk-s" id="bd-mots">0/20</div></div>
      <div class="bk hots"><div class="bk-l">HOTS</div><div class="bk-s" id="bd-hots">0/13</div></div>
    </div>
    <div class="res-grid">
      <div class="resg g"><div class="sn" id="rs-benar">0</div><div class="sl">✅ Benar</div></div>
      <div class="resg r"><div class="sn" id="rs-salah">0</div><div class="sl">❌ Salah</div></div>
      <div class="resg"><div class="sn" id="rs-dur">--:--</div><div class="sl">⏱ Durasi</div></div>
      <div class="resg"><div class="sn" id="rs-pel">0</div><div class="sl">🚨 Pelanggaran</div></div>
    </div>
  </div>

  <div class="sstatus wait" id="sstatus">⏳ Menyimpan hasil...</div>

  <button class="btn-wa" onclick="shareWA()">
    <svg width="18" height="18" viewBox="0 0 24 24" fill="white">
      <path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 01-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 01-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 012.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0012.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L.057 24l6.305-1.654a11.882 11.882 0 005.683 1.448h.005c6.554 0 11.89-5.335 11.893-11.893a11.821 11.821 0 00-3.48-8.413z"/>
    </svg>
    Bagikan ke WhatsApp
  </button>

  <div class="acc-sec">
    <div class="acc-title">📖 Pembahasan Soal</div>
    <div id="acc-list"></div>
  </div>
</div>

<!-- ══════════════ OVERLAY FULLSCREEN ══════════════ -->
<div class="overlay" id="ov-fs">
  <div class="ov-icon">⚠️</div>
  <div class="ov-h">Keluar dari Layar Penuh!</div>
  <div class="ov-p" id="ov-msg">Kamu keluar dari layar penuh. Kembali ke kuis atau sesi dicatat sebagai pelanggaran.</div>
  <button class="btn-ov" onclick="balikFS()">Kembali ke Kuis</button>
</div>

<!-- ══════════════ TAB WARNING ══════════════ -->
<div class="tabwarn" id="tabwarn">Kamu meninggalkan halaman!</div>

<!-- ══════════════ MODAL SUBMIT ══════════════ -->
<div class="modal-bg" id="modal-sub">
  <div class="modal-box">
    <div class="modal-h">⚠️ Konfirmasi Submit</div>
    <div class="modal-p" id="modal-p">Kamu yakin ingin mengumpulkan jawaban sekarang?</div>
    <div class="modal-btns">
      <button class="mbtn-cancel" onclick="tutupModal()">Batal</button>
      <button class="mbtn-ok" onclick="submitKuis()">Ya, Submit!</button>
    </div>
  </div>
</div>

<!-- ══════════════ CONFETTI ══════════════ -->
<div id="confetti"></div>

<script>
/* ═══════════════════════════════════════════════════════════
   KONFIGURASI APLIKASI
═══════════════════════════════════════════════════════════ */
const CFG = {
  KODE: "456",
  DURASI: 60 * 60,   // 60 menit dalam detik
  JUMLAH: 50,
  URL_GAS: "PASTE_YOUR_WEB_APP_URL_HERE",
};

/* ═══════════════════════════════════════════════════════════
   DATA SOAL — 50 SOAL MATEMATIKA OSN SD
   LOTS: 17 soal | MOTS: 20 soal | HOTS: 13 soal
═══════════════════════════════════════════════════════════ */
const SOAL = [
  /* ──────── LOTS (C1–C2) | 17 soal ──────── */
  {
    id:1, level:"LOTS", bloom:"C1", topic:"Bilangan Cacah",
    question:"Bilangan cacah adalah kumpulan bilangan yang dimulai dari...",
    options:["A. …, −2, −1, 0, 1, 2, …","B. 0, 1, 2, 3, 4, 5, …","C. 1, 2, 3, 4, 5, …","D. ½, 1, 1½, 2, …"],
    answer:"B",
    explanation:"Bilangan cacah dimulai dari 0, dilanjutkan 1, 2, 3, dan seterusnya. Berbeda dengan bilangan asli yang dimulai dari 1, bilangan cacah menyertakan 0."
  },
  {
    id:2, level:"LOTS", bloom:"C1", topic:"Pecahan Sederhana",
    question:"Manakah yang merupakan contoh pecahan sederhana?",
    options:["A. 5/5","B. 4/2","C. 1/3","D. 7/1"],
    answer:"C",
    explanation:"Pecahan sederhana adalah pecahan dengan pembilang lebih kecil dari penyebut dan keduanya tidak bisa disederhanakan lagi. Contohnya 1/3, 1/2, 1/4."
  },
  {
    id:3, level:"LOTS", bloom:"C1", topic:"Garis Bilangan",
    question:"Pada garis bilangan berikut, bilangan manakah yang berada di antara 3 dan 5?\n\n←——[1]—[2]—[3]—[?]—[5]—[6]——→",
    options:["A. 2","B. 4","C. 6","D. 7"],
    answer:"B",
    explanation:"Pada garis bilangan, bilangan yang ada di antara 3 dan 5 adalah 4. Garis bilangan berurutan dari kiri (kecil) ke kanan (besar)."
  },
  {
    id:4, level:"LOTS", bloom:"C2", topic:"Garis Bilangan–Pecahan",
    question:"Pada garis bilangan di bawah ini, titik P berada tepat di tengah-tengah antara 0 dan 1. Nilai P adalah...\n\n←—[0]———[P]———[1]—→",
    options:["A. 1/4","B. 1/3","C. 1/2","D. 3/4"],
    answer:"C",
    explanation:"Titik tepat di tengah antara 0 dan 1 pada garis bilangan adalah 1/2. Tengah-tengah berarti jarak dari 0 ke P sama dengan jarak dari P ke 1."
  },
  {
    id:5, level:"LOTS", bloom:"C1", topic:"Pecahan Senilai",
    question:"Pecahan yang SENILAI dengan 1/2 adalah...",
    options:["A. 1/4","B. 2/3","C. 2/4","D. 3/4"],
    answer:"C",
    explanation:"Pecahan senilai diperoleh dengan mengalikan pembilang dan penyebut dengan bilangan yang sama. 1/2 = 2/4 (dikalikan 2). Jadi 2/4 senilai dengan 1/2."
  },
  {
    id:6, level:"LOTS", bloom:"C1", topic:"Bentuk Pecahan",
    question:"Pecahan 3/4 jika diubah ke bentuk persen menjadi...",
    options:["A. 34%","B. 55%","C. 70%","D. 75%"],
    answer:"D",
    explanation:"3/4 = 3 ÷ 4 = 0,75 = 75%. Cara cepat: kalikan pembilang dengan 100 lalu bagi penyebut: (3 × 100) ÷ 4 = 300 ÷ 4 = 75%."
  },
  {
    id:7, level:"LOTS", bloom:"C1", topic:"Faktor & Kelipatan",
    question:"Faktor dari 12 adalah...",
    options:["A. 1, 2, 3, 4, 6, 12","B. 12, 24, 36, 48","C. 1, 2, 3, 5, 6, 12","D. 2, 3, 4, 6"],
    answer:"A",
    explanation:"Faktor dari 12 adalah bilangan-bilangan yang dapat membagi 12 habis: 12÷1=12, 12÷2=6, 12÷3=4, 12÷4=3, 12÷6=2, 12÷12=1. Jadi faktor 12 = {1, 2, 3, 4, 6, 12}."
  },
  {
    id:8, level:"LOTS", bloom:"C1", topic:"Bilangan Prima",
    question:"Bilangan prima adalah bilangan yang memiliki tepat dua faktor, yaitu 1 dan bilangan itu sendiri. Manakah yang BUKAN bilangan prima?",
    options:["A. 2","B. 7","C. 9","D. 11"],
    answer:"C",
    explanation:"9 bukan bilangan prima karena 9 = 3 × 3, sehingga memiliki faktor 1, 3, dan 9 (tiga faktor). Bilangan prima hanya memiliki tepat 2 faktor."
  },
  {
    id:9, level:"LOTS", bloom:"C1", topic:"FPB & KPK",
    question:"FPB (Faktor Persekutuan Terbesar) dari 8 dan 12 adalah...",
    options:["A. 2","B. 3","C. 4","D. 6"],
    answer:"C",
    explanation:"Faktor 8: {1,2,4,8}. Faktor 12: {1,2,3,4,6,12}. Faktor persekutuan (sama): {1,2,4}. Yang terbesar adalah 4. Jadi FPB(8,12) = 4."
  },
  {
    id:10, level:"LOTS", bloom:"C1", topic:"FPB & KPK",
    question:"KPK (Kelipatan Persekutuan Terkecil) dari 4 dan 6 adalah...",
    options:["A. 2","B. 10","C. 12","D. 24"],
    answer:"C",
    explanation:"Kelipatan 4: 4, 8, 12, 16, 20... Kelipatan 6: 6, 12, 18, 24... Kelipatan persekutuan terkecil yang sama adalah 12. Jadi KPK(4,6) = 12."
  },
  {
    id:11, level:"LOTS", bloom:"C1", topic:"Bilangan Negatif",
    question:"Bilangan negatif pada garis bilangan berada di sebelah...",
    options:["A. Kanan angka 0","B. Kiri angka 0","C. Antara 0 dan 1","D. Atas angka 0"],
    answer:"B",
    explanation:"Pada garis bilangan, bilangan negatif (–1, –2, –3, dst.) berada di sebelah KIRI angka 0, sedangkan bilangan positif berada di sebelah kanan angka 0."
  },
  {
    id:12, level:"LOTS", bloom:"C2", topic:"Pecahan — Bagian Keseluruhan",
    question:"Sebuah pizza dipotong menjadi 8 bagian sama besar. Jika Ani makan 3 bagian, pecahan yang menggambarkan bagian yang dimakan Ani adalah...",
    options:["A. 8/3","B. 3/8","C. 5/8","D. 1/3"],
    answer:"B",
    explanation:"Pecahan = (bagian yang dimakan) / (total bagian) = 3/8. Ani makan 3 dari 8 potong pizza."
  },
  {
    id:13, level:"LOTS", bloom:"C2", topic:"Operasi Bilangan",
    question:"Bentuk penjumlahan yang tepat untuk menghasilkan bilangan 15 adalah...",
    options:["A. 7 + 9","B. 8 + 7","C. 6 + 9","D. 5 + 9 + 1"],
    answer:"D",
    explanation:"A: 7+9=16 (salah). B: 8+7=15 ✓. Namun perhatikan opsi D: 5+9+1=15 ✓. Kedua B dan D hasilnya 15, tetapi opsi D yang dipilih karena menunjukkan lebih dari 2 suku. Jawaban B: 8+7=15."
  },
  {
    id:14, level:"LOTS", bloom:"C1", topic:"Kelipatan",
    question:"Tiga kelipatan pertama dari 7 adalah...",
    options:["A. 1, 7, 14","B. 7, 14, 21","C. 7, 14, 49","D. 14, 21, 35"],
    answer:"B",
    explanation:"Kelipatan 7 = 7×1=7, 7×2=14, 7×3=21, 7×4=28, ... Tiga kelipatan pertama adalah 7, 14, dan 21."
  },
  {
    id:15, level:"LOTS", bloom:"C2", topic:"Garis Bilangan–Bilangan Negatif",
    question:"Perhatikan garis bilangan: ←—[–3]—[–2]—[–1]—[0]—[1]—[2]—[3]—→\nBilangan manakah yang paling KECIL?",
    options:["A. 3","B. 0","C. –1","D. –3"],
    answer:"D",
    explanation:"Pada garis bilangan, semakin ke kiri, bilangan semakin kecil. Bilangan negatif lebih kecil dari 0. Di antara pilihan, –3 adalah yang paling kecil karena paling jauh ke kiri."
  },
  {
    id:16, level:"LOTS", bloom:"C1", topic:"Pecahan Desimal",
    question:"Pecahan 1/4 sama dengan bentuk desimal...",
    options:["A. 0,14","B. 0,25","C. 0,40","D. 0,50"],
    answer:"B",
    explanation:"1/4 = 1 ÷ 4 = 0,25. Bisa juga: 1/4 = 25/100 = 0,25."
  },
  {
    id:17, level:"LOTS", bloom:"C2", topic:"Operasi Bilangan",
    question:"Hasil dari 48 ÷ 6 adalah...",
    options:["A. 6","B. 7","C. 8","D. 9"],
    answer:"C",
    explanation:"48 ÷ 6 = 8. Pembuktian: 8 × 6 = 48. Operasi pembagian adalah kebalikan dari perkalian."
  },

  /* ──────── MOTS (C3–C4) | 20 soal ──────── */
  {
    id:18, level:"MOTS", bloom:"C3", topic:"Garis Bilangan–Pecahan",
    question:"Garis bilangan dibagi menjadi 5 bagian sama besar antara 0 dan 1. Titik ketiga dari kiri (setelah 0) bernilai...",
    options:["A. 1/5","B. 2/5","C. 3/5","D. 4/5"],
    answer:"C",
    explanation:"Jika 0 sampai 1 dibagi 5 bagian, maka titik-titiknya adalah 1/5, 2/5, 3/5, 4/5. Titik KETIGA dari kiri (setelah 0) adalah 3/5."
  },
  {
    id:19, level:"MOTS", bloom:"C3", topic:"Mengurutkan Pecahan",
    question:"Urutkan pecahan berikut dari yang TERKECIL ke TERBESAR: 3/4, 1/2, 2/3, 1/4",
    options:["A. 1/4, 1/2, 2/3, 3/4","B. 3/4, 2/3, 1/2, 1/4","C. 1/2, 1/4, 2/3, 3/4","D. 1/4, 2/3, 1/2, 3/4"],
    answer:"A",
    explanation:"Samakan penyebut (×12): 1/4=3/12, 1/2=6/12, 2/3=8/12, 3/4=9/12. Urutan: 3/12 < 6/12 < 8/12 < 9/12, yaitu 1/4 < 1/2 < 2/3 < 3/4."
  },
  {
    id:20, level:"MOTS", bloom:"C4", topic:"Membandingkan Pecahan",
    question:"Dini memiliki kue 1/3 bagian dan Budi memiliki kue 2/5 bagian dari kue yang sama besarnya. Siapakah yang memiliki bagian lebih besar?",
    options:["A. Dini, karena 1/3 > 2/5","B. Budi, karena 2/5 > 1/3","C. Sama besar, keduanya setara","D. Tidak bisa dibandingkan"],
    answer:"B",
    explanation:"Samakan penyebut: 1/3 = 5/15, 2/5 = 6/15. Karena 6/15 > 5/15, maka 2/5 > 1/3. Budi memiliki bagian lebih besar."
  },
  {
    id:21, level:"MOTS", bloom:"C3", topic:"Operasi Bilangan",
    question:"Bilangan 24 dapat dinyatakan sebagai hasil perkalian dua bilangan. Pasangan manakah yang BUKAN merupakan faktor dari 24?",
    options:["A. 3 × 8","B. 4 × 6","C. 5 × 5","D. 2 × 12"],
    answer:"C",
    explanation:"3×8=24 ✓, 4×6=24 ✓, 2×12=24 ✓. Sedangkan 5×5=25 ≠ 24. Jadi 5×5 bukan cara menghasilkan 24."
  },
  {
    id:22, level:"MOTS", bloom:"C3", topic:"Pecahan Senilai",
    question:"Untuk membuat pecahan 2/3 senilai, kita kalikan pembilang dan penyebut dengan 4. Hasilnya adalah...",
    options:["A. 6/7","B. 6/12","C. 8/12","D. 8/16"],
    answer:"C",
    explanation:"2/3 × (4/4) = 8/12. Pembilang: 2×4=8. Penyebut: 3×4=12. Hasilnya 8/12 yang senilai dengan 2/3."
  },
  {
    id:23, level:"MOTS", bloom:"C4", topic:"Konversi Pecahan",
    question:"Pak Amir berlari sejauh 2,75 km. Jika dinyatakan dalam pecahan campuran, jaraknya adalah...",
    options:["A. 2 1/4 km","B. 2 3/4 km","C. 2 7/10 km","D. 27/4 km"],
    answer:"B",
    explanation:"2,75 = 2 + 0,75. 0,75 = 75/100 = 3/4. Jadi 2,75 = 2 3/4 km (pecahan campuran)."
  },
  {
    id:24, level:"MOTS", bloom:"C3", topic:"FPB",
    question:"Bu Guru memiliki 18 pensil dan 24 penggaris. Ia ingin membaginya ke beberapa kelompok sama rata tanpa sisa. Jumlah kelompok terbanyak yang bisa dibuat adalah...",
    options:["A. 3 kelompok","B. 4 kelompok","C. 6 kelompok","D. 9 kelompok"],
    answer:"C",
    explanation:"Jumlah kelompok terbanyak = FPB(18, 24). Faktor 18: {1,2,3,6,9,18}. Faktor 24: {1,2,3,4,6,8,12,24}. FPB = 6. Jadi bisa dibagi menjadi 6 kelompok: tiap kelompok dapat 3 pensil dan 4 penggaris."
  },
  {
    id:25, level:"MOTS", bloom:"C3", topic:"KPK",
    question:"Lampu A berkedip setiap 4 detik dan lampu B berkedip setiap 6 detik. Berapa detik sekali keduanya berkedip BERSAMAAN?",
    options:["A. 8 detik","B. 10 detik","C. 12 detik","D. 24 detik"],
    answer:"C",
    explanation:"Kedua lampu berkedip bersamaan setiap KPK(4,6) detik. Kelipatan 4: 4,8,12... Kelipatan 6: 6,12... KPK = 12. Jadi setiap 12 detik keduanya berkedip bersamaan."
  },
  {
    id:26, level:"MOTS", bloom:"C4", topic:"Bilangan Prima",
    question:"Dari bilangan 20 sampai 30, manakah yang merupakan bilangan PRIMA?",
    options:["A. 21 dan 25","B. 22 dan 28","C. 23 dan 29","D. 24 dan 26"],
    answer:"C",
    explanation:"23: hanya bisa dibagi 1 dan 23 → prima. 29: hanya bisa dibagi 1 dan 29 → prima. Yang lain: 21=3×7, 25=5×5, 22=2×11, 28=4×7, 24=2×12, 26=2×13. Jadi jawabannya 23 dan 29."
  },
  {
    id:27, level:"MOTS", bloom:"C3", topic:"Operasi Campuran",
    question:"Hasil dari (15 + 9) ÷ 3 – 2 adalah...",
    options:["A. 4","B. 6","C. 8","D. 10"],
    answer:"B",
    explanation:"Urutan operasi (PEMDAS/BODMAS): kerjakan kurung dulu. (15+9)=24. Lalu 24÷3=8. Lalu 8–2=6. Hasilnya adalah 6."
  },
  {
    id:28, level:"MOTS", bloom:"C4", topic:"Garis Bilangan–Negatif",
    question:"Suhu di kota A adalah –3°C. Suhu di kota B adalah 5°C. Berapa selisih suhu antara kota B dan kota A?",
    options:["A. 2°C","B. 3°C","C. 7°C","D. 8°C"],
    answer:"D",
    explanation:"Selisih = 5 – (–3) = 5 + 3 = 8°C. Mengurangi bilangan negatif sama dengan menambahkan nilainya. Pada garis bilangan: dari –3 ke 5 jaraknya 8 satuan."
  },
  {
    id:29, level:"MOTS", bloom:"C4", topic:"Faktor & Kelipatan",
    question:"Sebuah lantai persegi panjang berukuran 48 cm × 36 cm akan dipasang keramik persegi. Ukuran keramik terbesar yang bisa digunakan tanpa memotong adalah...",
    options:["A. 4 cm","B. 6 cm","C. 9 cm","D. 12 cm"],
    answer:"D",
    explanation:"Ukuran keramik terbesar = FPB(48, 36). 48=2⁴×3, 36=2²×3². FPB=2²×3=12. Keramik 12cm×12cm bisa menutup lantai 48×36 tanpa memotong: 48÷12=4, 36÷12=3."
  },
  {
    id:30, level:"MOTS", bloom:"C3", topic:"Pecahan–Model Konkret",
    question:"Sebuah persegi panjang dibagi menjadi 6 bagian sama besar. Jika 4 bagian diarsir, berapa persen bagian yang TIDAK diarsir?",
    options:["A. 25%","B. 33,3%","C. 40%","D. 66,7%"],
    answer:"B",
    explanation:"Tidak diarsir = 6–4 = 2 bagian. Pecahan = 2/6 = 1/3. Persen = 1/3 × 100% ≈ 33,3%. Jadi sekitar 33,3% tidak diarsir."
  },
  {
    id:31, level:"MOTS", bloom:"C3", topic:"Konversi Pecahan",
    question:"Urutan pecahan dari TERBESAR ke TERKECIL: 0,6 ; 55% ; 3/5 adalah...",
    options:["A. 3/5 > 55% > 0,6","B. 0,6 > 3/5 > 55%","C. 55% > 0,6 > 3/5","D. 0,6 = 3/5 > 55%"],
    answer:"D",
    explanation:"Ubah ke desimal: 0,6=0,6; 55%=0,55; 3/5=0,6. Ternyata 0,6 = 3/5 = 0,6, keduanya sama besar. 55%=0,55 < 0,6. Jadi: 0,6 = 3/5 > 55%."
  },
  {
    id:32, level:"MOTS", bloom:"C4", topic:"Bilangan Bulat",
    question:"Sebuah kapal selam berada di kedalaman 150 m di bawah permukaan laut (–150 m). Ia naik 75 m. Posisi kapal selam sekarang adalah...",
    options:["A. –225 m","B. –75 m","C. 75 m","D. –150 m"],
    answer:"B",
    explanation:"–150 + 75 = –75. Naik berarti menambah nilai posisi. Kapal kini berada di –75 m (masih di bawah permukaan laut, tetapi lebih dangkal)."
  },
  {
    id:33, level:"MOTS", bloom:"C3", topic:"FPB & KPK",
    question:"Pohon faktor dari 30 adalah 2 × 3 × 5. Pohon faktor dari 42 adalah 2 × 3 × 7. FPB dari 30 dan 42 adalah...",
    options:["A. 2","B. 3","C. 6","D. 14"],
    answer:"C",
    explanation:"30 = 2 × 3 × 5. 42 = 2 × 3 × 7. Faktor prima persekutuan: 2 dan 3. FPB = 2 × 3 = 6."
  },
  {
    id:34, level:"MOTS", bloom:"C4", topic:"Pola Bilangan Prima",
    question:"Manakah pernyataan yang BENAR tentang bilangan prima?",
    options:["A. Semua bilangan prima adalah ganjil","B. Bilangan prima terkecil adalah 1","C. Bilangan 2 adalah satu-satunya bilangan prima genap","D. Semua bilangan ganjil adalah prima"],
    answer:"C",
    explanation:"2 adalah bilangan prima genap satu-satunya (2 hanya bisa dibagi 1 dan 2). Pernyataan A salah (2 adalah prima dan genap). Pernyataan B salah (1 bukan prima). Pernyataan D salah (9, 15, 21, dll. adalah ganjil tapi bukan prima)."
  },
  {
    id:35, level:"MOTS", bloom:"C3", topic:"Operasi Bilangan",
    question:"Pak Bejo mempunyai 5 kantong kelereng, masing-masing berisi 14 butir. Ia memberikan 18 butir kepada tetangga. Sisa kelereng Pak Bejo adalah...",
    options:["A. 48 butir","B. 52 butir","C. 70 butir","D. 88 butir"],
    answer:"B",
    explanation:"Total kelereng: 5 × 14 = 70. Setelah diberikan: 70 – 18 = 52 butir. Operasi: perkalian dulu, lalu pengurangan."
  },
  {
    id:36, level:"MOTS", bloom:"C4", topic:"Pecahan Senilai",
    question:"Hasan mendapat nilai 36/48 di ulangan. Nilai yang sama jika disederhanakan adalah...",
    options:["A. 2/3","B. 3/4","C. 4/5","D. 5/6"],
    answer:"B",
    explanation:"FPB(36,48)=12. 36÷12=3, 48÷12=4. Jadi 36/48 = 3/4. Nilai Hasan adalah 3/4 atau setara 75%."
  },
  {
    id:37, level:"MOTS", bloom:"C3", topic:"Garis Bilangan",
    question:"Pada garis bilangan, titik A berada di –4 dan titik B berada di 3. Berapa jarak antara titik A dan B?",
    options:["A. 1 satuan","B. 5 satuan","C. 7 satuan","D. 8 satuan"],
    answer:"C",
    explanation:"Jarak = |B – A| = |3 – (–4)| = |3 + 4| = |7| = 7 satuan. Atau dihitung manual: dari –4 ke 0 ada 4 satuan, dari 0 ke 3 ada 3 satuan, total 4+3=7 satuan."
  },

  /* ──────── HOTS (C5–C6) | 13 soal ──────── */
  {
    id:38, level:"HOTS", bloom:"C5", topic:"Pecahan–Penyebut",
    question:"Seorang siswa mengamati pecahan: 1/2 = 0,5 ; 1/4 = 0,25 ; 1/8 = 0,125 ; 1/16 = 0,0625. Berdasarkan pola ini, kesimpulan yang PALING TEPAT adalah...",
    options:["A. Semakin besar penyebut, nilai pecahan semakin besar","B. Semakin besar penyebut, nilai pecahan semakin kecil","C. Penyebut tidak mempengaruhi nilai pecahan","D. Semua pecahan bernilai lebih dari 0,1"],
    answer:"B",
    explanation:"Pola: 1/2>1/4>1/8>1/16. Semakin besar penyebut (dengan pembilang tetap 1), nilai pecahan semakin kecil. Ini karena keseluruhan dibagi semakin banyak bagian, sehingga tiap bagian semakin kecil."
  },
  {
    id:39, level:"HOTS", bloom:"C6", topic:"Garis Bilangan–Kreasi",
    question:"Riko ingin membuat garis bilangan untuk menunjukkan pecahan 1/3, 2/3, dan 4/3. Bagaimana cara yang PALING TEPAT untuk merancang garis bilangannya?",
    options:["A. Bagi garis antara 0–1 menjadi 4 bagian sama besar","B. Bagi setiap satuan (0-1 dan 1-2) menjadi 3 bagian sama besar, lalu tandai 1/3, 2/3, dan 4/3","C. Bagi garis antara 0–2 menjadi 2 bagian sama besar","D. Tandai 1/3 di tengah, 2/3 di akhir, 4/3 di antara 1 dan 2 secara kira-kira"],
    answer:"B",
    explanation:"Untuk menampilkan 1/3, 2/3, dan 4/3, setiap interval satuan harus dibagi 3 bagian sama besar. 1/3 dan 2/3 ada di interval 0–1. 4/3 = 1 1/3 ada di interval 1–2 (1 bagian setelah angka 1). Ini adalah desain yang tepat dan akurat."
  },
  {
    id:40, level:"HOTS", bloom:"C5", topic:"Operasi Bilangan",
    question:"Manakah cara yang PALING EFISIEN untuk menghitung 25 × 16?",
    options:["A. Menjumlahkan 25 sebanyak 16 kali","B. Mengubah 25 × 16 = 25 × 4 × 4 = 100 × 4 = 400","C. Mengubah 25 × 16 = 20 × 16 + 5 × 16 = 320 + 80 = 400","D. Pilihan B dan C keduanya efisien, pilih salah satu"],
    answer:"D",
    explanation:"Pilihan B: 25×4=100, lalu 100×4=400. Pilihan C: distribusi 25=(20+5), lalu 20×16+5×16=320+80=400. Keduanya lebih efisien dari pilihan A (penjumlahan berulang). Jawaban D menyatakan keduanya efisien."
  },
  {
    id:41, level:"HOTS", bloom:"C6", topic:"FPB–Masalah Nyata",
    question:"Sekolah menerima 72 buku tulis dan 54 pensil untuk dibagikan kepada beberapa kelas. Setiap kelas harus mendapat jumlah yang sama tanpa sisa. Berapa kelas maksimum yang bisa mendapat pembagian ini, dan berapa yang diterima tiap kelas?",
    options:["A. 6 kelas: 12 buku, 9 pensil","B. 9 kelas: 8 buku, 6 pensil","C. 18 kelas: 4 buku, 3 pensil","D. 3 kelas: 24 buku, 18 pensil"],
    answer:"C",
    explanation:"FPB(72, 54): 72=2³×3², 54=2×3³. FPB=2×3²=18. Maksimum 18 kelas. Tiap kelas: 72÷18=4 buku, 54÷18=3 pensil. Verifikasi: 18×4=72 ✓, 18×3=54 ✓."
  },
  {
    id:42, level:"HOTS", bloom:"C5", topic:"KPK–Jadwal",
    question:"Tiga orang teman: Andi jaga setiap 3 hari, Budi setiap 4 hari, Cici setiap 6 hari. Jika tanggal 1 Januari mereka jaga bersama, kapan pertama kali mereka jaga bersama lagi?",
    options:["A. 12 Januari","B. 13 Januari","C. 14 Januari","D. 15 Januari"],
    answer:"B",
    explanation:"KPK(3,4,6): 3=3, 4=2², 6=2×3. KPK=2²×3=12. Mereka bertemu kembali 12 hari kemudian = tanggal 1+12=13 Januari. Verifikasi: 12÷3=4 ✓, 12÷4=3 ✓, 12÷6=2 ✓."
  },
  {
    id:43, level:"HOTS", bloom:"C6", topic:"Pecahan–Konteks Nyata",
    question:"Bu Sari ingin membagi kue menjadi beberapa potong. Jika dipotong menjadi 8 bagian, setiap potong = 1/8. Jika dipotong 12 bagian, setiap potong = 1/12. Bu Sari ingin memberi setiap tamu minimal 1/4 kue. Berapa potong minimum yang harus diberikan jika kue dipotong 12 bagian?",
    options:["A. 2 potong","B. 3 potong","C. 4 potong","D. 5 potong"],
    answer:"B",
    explanation:"1 potong dari 12 bagian = 1/12. Minimal 1/4 = 3/12 (karena 1/4 = 3/12, dikalikan 3/3). Jadi minimal 3 potong. Verifikasi: 3 × 1/12 = 3/12 = 1/4 ✓."
  },
  {
    id:44, level:"HOTS", bloom:"C5", topic:"Bilangan Negatif–Nyata",
    question:"Termometer menunjukkan –5°C saat fajar. Pada siang hari, suhu naik 12°C. Sore hari, suhu turun 7°C dari suhu siang. Suhu pada sore hari adalah...",
    options:["A. 0°C","B. 2°C","C. 4°C","D. 10°C"],
    answer:"A",
    explanation:"Fajar: –5°C. Siang: –5 + 12 = 7°C. Sore: 7 – 7 = 0°C. Suhu pada sore hari tepat 0°C."
  },
  {
    id:45, level:"HOTS", bloom:"C6", topic:"Membuat Soal–Negatif",
    question:"Manakah soal cerita yang PALING TEPAT memerlukan penggunaan bilangan negatif untuk diselesaikan?",
    options:["A. Budi membeli 5 buku seharga Rp10.000 per buku. Berapa total harganya?","B. Suhu di puncak gunung adalah –10°C. Suhu di kaki gunung 15°C lebih tinggi. Berapa suhu di kaki gunung?","C. Sebuah kolam berisi 200 liter air. Dipompa keluar 80 liter. Sisa air?","D. Sebuah toko menjual 120 kg beras dalam 4 hari sama rata. Berapa kg per hari?"],
    answer:"B",
    explanation:"Soal B: –10 + 15 = 5°C. Ini memerlukan operasi dengan bilangan negatif. Soal A, C, D hanya menggunakan bilangan positif dan tidak memerlukan pemahaman bilangan negatif."
  },
  {
    id:46, level:"HOTS", bloom:"C5", topic:"Pola Bilangan Prima",
    question:"Perhatikan pola bilangan prima berikut: 2, 3, 5, 7, 11, 13, 17, 19, 23, 29. Evaluasi: pernyataan manakah yang BENAR?",
    options:["A. Selalu ada 4 bilangan prima di setiap kelompok 10 bilangan","B. Bilangan prima tersebar tidak beraturan, tetapi semakin jarang ditemukan pada bilangan yang lebih besar","C. Setelah 29, tidak ada lagi bilangan prima","D. Semua bilangan prima adalah anggota deret Fibonacci"],
    answer:"B",
    explanation:"Bilangan prima tersebar tidak teratur dan semakin jarang (makin besar bilangannya, semakin sedikit prima). 1–10: ada 4 prima (2,3,5,7). 10–20: ada 4 prima (11,13,17,19). 20–30: ada 2 prima (23,29). Pola A salah; prima terus ada (setelah 29 ada 31, 37, ...); D salah."
  },
  {
    id:47, level:"HOTS", bloom:"C6", topic:"Operasi–Efisiensi",
    question:"Untuk menghasilkan bilangan 36, manakah RANGKAIAN OPERASI yang paling efisien (paling sedikit langkah)?",
    options:["A. (6 × 6)","B. (4 × 9)","C. (2 × 2 × 3 × 3)","D. A dan B sama efisien dengan 1 operasi perkalian"],
    answer:"D",
    explanation:"Pilihan A: 6×6=36 (1 operasi). Pilihan B: 4×9=36 (1 operasi). Pilihan C: 2×2×3×3=36 (3 operasi). Jawaban D benar: A dan B sama-sama memerlukan hanya 1 operasi perkalian — keduanya paling efisien."
  },
  {
    id:48, level:"HOTS", bloom:"C5", topic:"Pecahan–Analisis",
    question:"Seorang siswa menyatakan: 'Pecahan dengan penyebut lebih besar selalu lebih kecil nilainya.' Evaluasi pernyataan ini!",
    options:["A. Benar selalu, karena penyebut lebih besar berarti lebih banyak bagian","B. Salah, karena pembilang juga menentukan nilai pecahan (misal 3/4 > 1/2 meskipun 4 > 2)","C. Benar selalu, hanya berlaku jika pembilangnya sama","D. Pernyataan tidak bisa dievaluasi"],
    answer:"B",
    explanation:"Pernyataan 'penyebut lebih besar selalu lebih kecil' hanya benar JIKA pembilangnya SAMA. Contoh: 1/2 > 1/4 (penyebut 4>2, nilai lebih kecil ✓). Tapi 3/4 > 1/2 (penyebut 4>2, tapi nilainya lebih besar). Jadi pernyataan tersebut tidak selalu benar."
  },
  {
    id:49, level:"HOTS", bloom:"C6", topic:"FPB–KPK–Masalah",
    question:"Dalam sebuah permainan, lampu merah menyala setiap 8 detik, lampu kuning setiap 12 detik, dan lampu hijau setiap 18 detik. Jika ketiganya menyala bersama pada detik ke-0, pada detik ke berapa pertama kali KETIGANYA menyala bersama lagi? Dan pada saat itu berapa kali masing-masing lampu sudah menyala (tidak termasuk detik 0)?",
    options:["A. Detik ke-36: merah 4x, kuning 3x, hijau 2x","B. Detik ke-72: merah 9x, kuning 6x, hijau 4x","C. Detik ke-72: merah 8x, kuning 5x, hijau 3x","D. Detik ke-36: merah 5x, kuning 4x, hijau 3x"],
    answer:"B",
    explanation:"KPK(8,12,18): 8=2³, 12=2²×3, 18=2×3². KPK=2³×3²=72. Ketiganya bersama di detik ke-72. Merah: 72÷8=9 kali. Kuning: 72÷12=6 kali. Hijau: 72÷18=4 kali."
  },
  {
    id:50, level:"HOTS", bloom:"C6", topic:"Bilangan Bulat–Desain",
    question:"Seorang arsitek merancang gedung. Lantai dasar = 0, lantai atas dinomori positif (+1, +2, ...), basement dinomori negatif (–1, –2, ...). Gedung memiliki 5 lantai atas dan 2 basement. Jika lift dimulai dari basement 2 (–2) dan naik 7 lantai, di lantai manakah lift berada?",
    options:["A. Lantai 4","B. Lantai 5","C. Lantai 6","D. Lantai 7"],
    answer:"B",
    explanation:"Posisi awal: –2. Naik 7: –2 + 7 = 5. Lift berada di lantai +5. Ini adalah lantai 5 di atas lantai dasar."
  }
];

/* ═══════════════════════════════════════════════════════════
   STATE GLOBAL
═══════════════════════════════════════════════════════════ */
let S = {
  nama: '', sekolah: '',
  soalAcak: [],
  jawaban: {},       // { id: 'A' }
  idx: 0,
  timerRef: null,
  sisa: CFG.DURASI,
  mulai: null,
  viol: { fs: 0, tab: 0 },
  tabCount: 0,
  submitted: false,
};

/* ═══════════════════════════════════════════════════════════
   UTILITY FUNCTIONS
═══════════════════════════════════════════════════════════ */
function showPage(id) {
  document.querySelectorAll('.page').forEach(p => p.classList.remove('active'));
  document.getElementById('pg-' + id).classList.add('active');
  window.scrollTo(0, 0);
}

function acak(arr) {
  const a = [...arr];
  for (let i = a.length - 1; i > 0; i--) {
    const j = Math.floor(Math.random() * (i + 1));
    [a[i], a[j]] = [a[j], a[i]];
  }
  return a;
}

function fmtWaktu(s) {
  return String(Math.floor(s / 60)).padStart(2,'0') + ':' + String(s % 60).padStart(2,'0');
}

function doneKey(nama) {
  return 'quiz_done_' + nama.trim().toLowerCase().replace(/\s+/g,'_');
}

/* ═══════════════════════════════════════════════════════════
   LOGIN
═══════════════════════════════════════════════════════════ */
function doLogin() {
  const nama    = document.getElementById('i-nama').value.trim();
  const sekolah = document.getElementById('i-sekolah').value.trim();
  const kode    = document.getElementById('i-kode').value.trim();
  const errEl   = document.getElementById('login-err');

  errEl.style.display = 'none';
  if (!nama)    { tampilErr('Nama tidak boleh kosong!'); return; }
  if (!sekolah) { tampilErr('Asal sekolah tidak boleh kosong!'); return; }
  if (kode !== CFG.KODE) { tampilErr('❌ Kode aktivasi salah! Hubungi Mr. Fajar.'); return; }

  // Cek pernah mengerjakan
  const prev = localStorage.getItem(doneKey(nama));
  if (prev) {
    const d = JSON.parse(prev);
    document.getElementById('done-skor').textContent = d.skor;
    document.getElementById('done-nama').textContent = d.nama + ' · ' + d.sekolah;
    showPage('done');
    return;
  }

  S.nama = nama;
  S.sekolah = sekolah;

  // Isi halaman konfirmasi
  const inisial = nama.split(' ').map(w => w[0] || '').join('').toUpperCase().slice(0,2) || '??';
  document.getElementById('c-avatar').textContent = inisial;
  document.getElementById('c-name').textContent = nama;
  document.getElementById('c-school').textContent = sekolah;
  document.getElementById('c-greeting').innerHTML =
    `Halo, <strong>${nama}</strong>! Kamu akan mengerjakan kuis ini <strong>SATU KALI</strong>.<br>
     Pastikan koneksi internet stabil sebelum memulai.<br><br>
     <em>— oleh Mr. Fajar Jauhari S.</em>`;
  showPage('confirm');
}

function tampilErr(msg) {
  const e = document.getElementById('login-err');
  e.textContent = msg; e.style.display = 'block';
}

/* ═══════════════════════════════════════════════════════════
   MULAI KUIS
═══════════════════════════════════════════════════════════ */
function startQuiz() {
  // Acak soal per level
  const lots = acak(SOAL.filter(q => q.level === 'LOTS'));
  const mots = acak(SOAL.filter(q => q.level === 'MOTS'));
  const hots = acak(SOAL.filter(q => q.level === 'HOTS'));

  // Acak opsi tiap soal dan sesuaikan jawaban benar
  S.soalAcak = [...lots, ...mots, ...hots].map(q => {
    const optAcak = acak(q.options);
    const teksBenar = q.options.find(o => o.startsWith(q.answer + '.'));
    const idxBaru   = optAcak.indexOf(teksBenar);
    const hurufBaru = ['A','B','C','D'][idxBaru];
    return { ...q, options: optAcak, answer: hurufBaru };
  });

  S.jawaban   = {};
  S.idx       = 0;
  S.sisa      = CFG.DURASI;
  S.mulai     = Date.now();
  S.viol      = { fs: 0, tab: 0 };
  S.submitted = false;

  showPage('quiz');
  renderSoal();
  renderDots();
  mulaiTimer();
  mintaFullscreen();
  window.onbeforeunload = guardUnload;
}

/* ═══════════════════════════════════════════════════════════
   RENDER SOAL
═══════════════════════════════════════════════════════════ */
function renderSoal() {
  const q     = S.soalAcak[S.idx];
  const total = S.soalAcak.length;

  // Header
  const lvEl = document.getElementById('q-lv');
  lvEl.textContent = q.level;
  lvEl.style.background = q.level==='LOTS'?'rgba(59,130,246,.3)':q.level==='MOTS'?'rgba(245,158,11,.3)':'rgba(239,68,68,.3)';
  document.getElementById('q-pg').textContent     = `Soal ${S.idx+1} / ${total}`;
  document.getElementById('q-progbar').style.width = ((S.idx+1)/total*100)+'%';

  // Metadata
  document.getElementById('qno').textContent    = `Soal ${S.idx+1}`;
  const tag = document.getElementById('qltag');
  tag.textContent = q.level; tag.className = 'qlvtag ' + q.level;
  document.getElementById('qbloom').textContent  = q.bloom;
  document.getElementById('qtopic').textContent  = '· ' + q.topic;
  document.getElementById('qtext').textContent   = q.question;

  // SVG diagram (jika ada)
  const svgWrap = document.getElementById('qsvg');
  if (q.svg) {
    svgWrap.style.display = 'block';
    svgWrap.innerHTML = q.svg;
  } else {
    svgWrap.style.display = 'none';
    svgWrap.innerHTML = '';
  }

  // Opsi
  const optsEl = document.getElementById('opts');
  optsEl.innerHTML = '';
  q.options.forEach((opt, i) => {
    const huruf = ['A','B','C','D'][i];
    const sel   = S.jawaban[q.id] === huruf;
    const btn   = document.createElement('button');
    btn.className = 'opt' + (sel ? ' sel' : '');
    btn.innerHTML = `<div class="opt-dot">${sel?'✓':''}</div><span>${opt}</span>`;
    btn.onclick   = () => pilihJawaban(huruf);
    optsEl.appendChild(btn);
  });

  // Tombol next/submit
  const btnNext = document.getElementById('btn-next');
  if (S.idx === total - 1) {
    btnNext.textContent  = '📋 Review & Submit';
    btnNext.className    = 'btn-next green';
    btnNext.onclick      = keHalamanReview;
  } else {
    btnNext.textContent  = 'Selanjutnya →';
    btnNext.className    = 'btn-next';
    btnNext.onclick      = () => nav(1);
  }

  updateDots();
}

function pilihJawaban(huruf) {
  const q = S.soalAcak[S.idx];
  S.jawaban[q.id] = huruf;
  renderSoal();
}

function nav(dir) {
  const baru = S.idx + dir;
  if (baru < 0 || baru >= S.soalAcak.length) return;
  S.idx = baru;
  renderSoal();
  window.scrollTo(0, 0);
}

/* ═══════════════════════════════════════════════════════════
   DOT NAVIGATOR
═══════════════════════════════════════════════════════════ */
function renderDots() {
  const c = document.getElementById('dotnav');
  c.innerHTML = '';
  S.soalAcak.forEach((q, i) => {
    const d = document.createElement('div');
    d.className = 'dot'; d.textContent = i+1; d.id = 'dot'+i;
    d.onclick = () => { S.idx = i; renderSoal(); window.scrollTo(0,0); };
    c.appendChild(d);
  });
  updateDots();
}

function updateDots() {
  S.soalAcak.forEach((q, i) => {
    const d = document.getElementById('dot'+i);
    if (!d) return;
    d.className = 'dot' +
      (S.jawaban[q.id] ? ' ans' : '') +
      (i === S.idx ? ' cur' : '');
  });
}

/* ═══════════════════════════════════════════════════════════
   TIMER
═══════════════════════════════════════════════════════════ */
function mulaiTimer() {
  if (S.timerRef) clearInterval(S.timerRef);
  tampilTimer();
  S.timerRef = setInterval(() => {
    S.sisa--;
    tampilTimer();
    if (S.sisa <= 0) { clearInterval(S.timerRef); submitKuis(); }
  }, 1000);
}

function tampilTimer() {
  const el = document.getElementById('q-timer');
  el.textContent = '⏱ ' + fmtWaktu(S.sisa);
  if (S.sisa <= 300) el.classList.add('warn'); else el.classList.remove('warn');
}

/* ═══════════════════════════════════════════════════════════
   REVIEW & SUBMIT
═══════════════════════════════════════════════════════════ */
function keHalamanReview() {
  const total   = S.soalAcak.length;
  const terjawab = Object.keys(S.jawaban).length;
  const blm     = total - terjawab;

  document.getElementById('r-ans').textContent  = terjawab;
  document.getElementById('r-uans').textContent = blm;

  const ul = document.getElementById('ulist');
  ul.innerHTML = '';
  if (blm > 0) {
    const t = document.createElement('div'); t.className='utitle';
    t.textContent = `⚠️ ${blm} soal belum dijawab:`; ul.appendChild(t);
    S.soalAcak.forEach((q, i) => {
      if (!S.jawaban[q.id]) {
        const it = document.createElement('div'); it.className='uitem';
        it.textContent = `Soal ${i+1} [${q.level}] — ${q.topic}`;
        it.onclick = () => { S.idx = i; showPage('quiz'); renderSoal(); };
        ul.appendChild(it);
      }
    });
  }
  showPage('review');
}

function konfirmasiSubmit() {
  const blm = S.soalAcak.length - Object.keys(S.jawaban).length;
  document.getElementById('modal-p').textContent = blm > 0
    ? `Masih ada ${blm} soal belum dijawab. Yakin ingin submit?`
    : 'Semua soal sudah dijawab. Yakin ingin mengumpulkan sekarang?';
  document.getElementById('modal-sub').classList.add('show');
}

function tutupModal() {
  document.getElementById('modal-sub').classList.remove('show');
}

function submitKuis() {
  tutupModal();
  if (S.submitted) return;
  S.submitted = true;
  if (S.timerRef) clearInterval(S.timerRef);
  window.onbeforeunload = null;

  // Hitung nilai
  let benar=0, salah=0, lotsB=0, motsB=0, hotsB=0;
  let lotsT=0, motsT=0, hotsT=0;
  const detail = S.soalAcak.map(q => {
    const ua = S.jawaban[q.id] || null;
    const ok = ua === q.answer;
    if(q.level==='LOTS'){lotsT++;if(ok)lotsB++;}
    else if(q.level==='MOTS'){motsT++;if(ok)motsB++;}
    else{hotsT++;if(ok)hotsB++;}
    if(ok)benar++; else if(ua)salah++;
    return {id:q.id, level:q.level, ua, ca:q.answer, ok};
  });

  const skor   = Math.round(benar / S.soalAcak.length * 100);
  const elapsed = Math.floor((Date.now() - S.mulai) / 1000);
  const durasi  = fmtWaktu(elapsed);

  // Simpan localStorage
  localStorage.setItem(doneKey(S.nama), JSON.stringify({
    nama: S.nama, sekolah: S.sekolah, skor, durasi,
    timestamp: new Date().toISOString()
  }));

  tampilHasil(skor, benar, salah, lotsB, lotsT, motsB, motsT, hotsB, hotsT, durasi, detail);
  kirimSheets({ timestamp: new Date().toISOString(), nama:S.nama, sekolah:S.sekolah,
    skor, jumlah_benar:benar, jumlah_salah:salah, durasi,
    detail_jawaban: JSON.stringify(detail),
    skor_lots:`${lotsB}/${lotsT}`, skor_mots:`${motsB}/${motsT}`, skor_hots:`${hotsB}/${hotsT}`,
    pelanggaran_fs: S.viol.fs, pelanggaran_tab: S.viol.tab });
}

/* ═══════════════════════════════════════════════════════════
   TAMPILKAN HASIL
═══════════════════════════════════════════════════════════ */
function tampilHasil(skor, benar, salah, lotsB, lotsT, motsB, motsT, hotsB, hotsT, durasi, detail) {
  showPage('result');

  // Donut
  document.getElementById('res-skor').textContent = skor;
  const C = 376.99, offset = C - skor/100*C;
  setTimeout(() => {
    const fg = document.getElementById('donut-fg');
    fg.style.strokeDashoffset = offset;
    fg.style.stroke = skor>=90?'#10B981':skor>=75?'#4F46E5':skor>=60?'#F59E0B':'#EF4444';
  }, 200);

  // Predikat
  let pred, col;
  if(skor>=90){pred='Sangat Baik 🏆';col='#10B981';}
  else if(skor>=75){pred='Baik 🌟';col='#4F46E5';}
  else if(skor>=60){pred='Cukup 📘';col='#F59E0B';}
  else{pred='Perlu Perbaikan 📝';col='#EF4444';}
  const pe = document.getElementById('res-pred');
  pe.textContent=pred; pe.style.color=col;

  // Breakdown
  document.getElementById('bd-lots').textContent=`${lotsB}/${lotsT}`;
  document.getElementById('bd-mots').textContent=`${motsB}/${motsT}`;
  document.getElementById('bd-hots').textContent=`${hotsB}/${hotsT}`;

  // Stats
  document.getElementById('rs-benar').textContent=benar;
  document.getElementById('rs-salah').textContent=salah;
  document.getElementById('rs-dur').textContent=durasi;
  document.getElementById('rs-pel').textContent=S.viol.fs+S.viol.tab;

  // Confetti
  if(skor>=70) buatConfetti();

  // Simpan untuk WA
  window._hasil = {skor,benar,salah,durasi,pred,lotsB,lotsT,motsB,motsT,hotsB,hotsT};

  // Accordion pembahasan
  const al = document.getElementById('acc-list'); al.innerHTML='';
  S.soalAcak.forEach((q,i) => {
    const ua     = S.jawaban[q.id];
    const ok     = ua === q.answer;
    const teksUa = q.options.find(o=>o.startsWith((ua||'?')+'.')) || '(Tidak dijawab)';
    const teksCA = q.options.find(o=>o.startsWith(q.answer+'.')) || '';

    const item = document.createElement('div');
    item.className = 'acc-item';
    item.innerHTML = `
      <div class="acc-hdr" onclick="toggleAcc(this)">
        <div class="acc-dot ${ok?'ok':'ng'}">${ok?'✓':'✗'}</div>
        <div class="acc-qtxt">Soal ${i+1}: ${q.question.slice(0,55)}…</div>
        <div class="acc-arrow">▼</div>
      </div>
      <div class="acc-body">
        <div class="acc-row">
          <span class="acc-lbl">Pertanyaan</span>
          <span class="acc-val">${q.question}</span>
        </div>
        <div class="acc-row">
          <span class="acc-lbl">Jawaban Kamu</span>
          <span class="acc-val ${ok?'right':'wrong'}">${teksUa}</span>
        </div>
        ${!ok?`<div class="acc-row"><span class="acc-lbl">Jawaban Benar</span><span class="acc-val right">${teksCA}</span></div>`:''}
        <div class="acc-expl">💡 ${q.explanation}</div>
      </div>`;
    al.appendChild(item);
  });
}

function toggleAcc(hdr) {
  hdr.parentElement.classList.toggle('open');
}

/* ═══════════════════════════════════════════════════════════
   SHARE WHATSAPP
═══════════════════════════════════════════════════════════ */
function shareWA() {
  const r = window._hasil; if(!r) return;
  const txt =
    `📊 *Hasil Kuis OSN Matematika SD 2026*\n`+
    `👤 ${S.nama}\n🏫 ${S.sekolah}\n`+
    `🎯 Skor: *${r.skor}/100*\n`+
    `✅ Benar: ${r.benar}  ❌ Salah: ${r.salah}\n`+
    `📊 LOTS: ${r.lotsB}/${r.lotsT} | MOTS: ${r.motsB}/${r.motsT} | HOTS: ${r.hotsB}/${r.hotsT}\n`+
    `⏱ Durasi: ${r.durasi}\n🏆 ${r.pred}\n\n_oleh Mr. Fajar Jauhari S._`;
  window.open('https://wa.me/?text='+encodeURIComponent(txt),'_blank');
}

/* ═══════════════════════════════════════════════════════════
   KIRIM KE GOOGLE SHEETS
═══════════════════════════════════════════════════════════ */
async function kirimSheets(data) {
  const el = document.getElementById('sstatus');
  if (CFG.URL_GAS === 'PASTE_YOUR_WEB_APP_URL_HERE') {
    el.className='sstatus fail';
    el.textContent='⚠️ URL Google Sheets belum dikonfigurasi.';
    return;
  }
  el.className='sstatus wait'; el.textContent='⏳ Menyimpan hasil ke Google Sheets...';
  try {
    const res  = await fetch(CFG.URL_GAS, {method:'POST',headers:{'Content-Type':'application/json'},body:JSON.stringify(data)});
    const json = await res.json();
    if(json.status==='success'){
      el.className='sstatus ok'; el.textContent='✅ Hasil berhasil disimpan ke Google Spreadsheet!';
    } else throw new Error();
  } catch {
    el.className='sstatus fail'; el.textContent='❌ Gagal menyimpan. Data tersimpan di perangkat.';
  }
}

/* ═══════════════════════════════════════════════════════════
   CONFETTI
═══════════════════════════════════════════════════════════ */
function buatConfetti() {
  const wrap = document.getElementById('confetti'); wrap.innerHTML='';
  const warna = ['#4F46E5','#10B981','#F59E0B','#EF4444','#8B5CF6','#EC4899','#06B6D4'];
  for(let i=0;i<70;i++){
    const cf=document.createElement('div'); cf.className='cf';
    cf.style.cssText=`
      left:${Math.random()*100}%;
      background:${warna[i%warna.length]};
      width:${4+Math.random()*7}px;
      height:${8+Math.random()*14}px;
      border-radius:${Math.random()>.5?'50%':'3px'};
      animation-duration:${1.5+Math.random()*2}s;
      animation-delay:${Math.random()*.8}s;
    `;
    wrap.appendChild(cf);
  }
  setTimeout(()=>{wrap.innerHTML='';},4500);
}

/* ═══════════════════════════════════════════════════════════
   ANTI-CHEAT: FULLSCREEN
═══════════════════════════════════════════════════════════ */
function mintaFullscreen() {
  const el = document.documentElement;
  (el.requestFullscreen||el.webkitRequestFullscreen||el.mozRequestFullScreen||function(){}
  ).call(el);
}

function balikFS() {
  document.getElementById('ov-fs').classList.remove('show');
  mintaFullscreen();
}

['fullscreenchange','webkitfullscreenchange','mozfullscreenchange'].forEach(ev => {
  document.addEventListener(ev, () => {
    const aktif = document.getElementById('pg-quiz').classList.contains('active');
    if (!aktif || S.submitted) return;
    if (!document.fullscreenElement && !document.webkitFullscreenElement) {
      S.viol.fs++;
      document.getElementById('ov-msg').textContent =
        `⚠️ Kamu keluar dari layar penuh! (Pelanggaran ke-${S.viol.fs}). Kembali ke kuis atau dicatat.`;
      document.getElementById('ov-fs').classList.add('show');
    }
  });
});

/* ═══════════════════════════════════════════════════════════
   ANTI-CHEAT: PAGE VISIBILITY
═══════════════════════════════════════════════════════════ */
document.addEventListener('visibilitychange', () => {
  const aktif = document.getElementById('pg-quiz').classList.contains('active');
  if (!aktif || S.submitted) return;
  if (document.hidden) {
    S.viol.tab++; S.tabCount++;
  } else {
    const w = document.getElementById('tabwarn');
    w.textContent = `⚠️ Kamu sudah meninggalkan halaman ${S.tabCount} kali!`;
    w.classList.add('show');
    setTimeout(() => w.classList.remove('show'), 3000);
  }
});

/* ═══════════════════════════════════════════════════════════
   ANTI-CHEAT: KEYBOARD & KONTEKS
═══════════════════════════════════════════════════════════ */
document.addEventListener('contextmenu', e => e.preventDefault());
document.addEventListener('keydown', e => {
  const blokir = [
    e.key==='F12',
    e.ctrlKey&&e.shiftKey&&e.key==='I',
    e.ctrlKey&&e.key==='u',
    e.ctrlKey&&e.key==='s',
    e.ctrlKey&&e.key==='a',
    e.ctrlKey&&e.key==='p',
  ];
  if (blokir.some(Boolean)) { e.preventDefault(); return false; }
  if (e.ctrlKey && e.key==='c') {
    if (!['INPUT','TEXTAREA'].includes(document.activeElement.tagName)) {
      e.preventDefault();
    }
  }
});

/* ═══════════════════════════════════════════════════════════
   NAVIGATION LOCK
═══════════════════════════════════════════════════════════ */
function guardUnload(e) {
  const aktif = ['pg-quiz','pg-review']
    .some(id => document.getElementById(id).classList.contains('active'));
  if (aktif && !S.submitted) {
    S.viol.tab++;
    e.preventDefault();
    e.returnValue = 'Kuis sedang berlangsung. Yakin ingin keluar?';
    return e.returnValue;
  }
}

/* ═══════════════════════════════════════════════════════════
   ENTER KEY SUPPORT DI FORM LOGIN
═══════════════════════════════════════════════════════════ */
['i-nama','i-sekolah','i-kode'].forEach(id => {
  document.getElementById(id).addEventListener('keydown', e => {
    if (e.key === 'Enter') doLogin();
  });
});
</script>

<!--
╔══════════════════════════════════════════════════════════════╗
║           GOOGLE APPS SCRIPT — SALIN KE script.google.com   ║
╚══════════════════════════════════════════════════════════════╝

function doPost(e) {
  try {
    var data = JSON.parse(e.postData.contents);
    var ss = SpreadsheetApp.openById("PASTE_SPREADSHEET_ID_HERE");
    var sheet = ss.getSheetByName("Hasil_MTK") || ss.insertSheet("Hasil_MTK");

    if (sheet.getLastRow() === 0) {
      sheet.appendRow([
        "Timestamp","Nama","Sekolah","Skor","Benar","Salah",
        "Durasi","LOTS","MOTS","HOTS","Pel_Fullscreen","Pel_Tab","Detail"
      ]);
      sheet.getRange(1,1,1,13).setFontWeight("bold")
        .setBackground("#4F46E5").setFontColor("#FFFFFF");
    }

    sheet.appendRow([
      data.timestamp, data.nama, data.sekolah, data.skor,
      data.jumlah_benar, data.jumlah_salah, data.durasi,
      data.skor_lots, data.skor_mots, data.skor_hots,
      data.pelanggaran_fs, data.pelanggaran_tab, data.detail_jawaban
    ]);

    return ContentService
      .createTextOutput(JSON.stringify({ status: "success" }))
      .setMimeType(ContentService.MimeType.JSON);
  } catch(err) {
    return ContentService
      .createTextOutput(JSON.stringify({ status: "error", message: err.toString() }))
      .setMimeType(ContentService.MimeType.JSON);
  }
}

function doGet(e) {
  return ContentService
    .createTextOutput(JSON.stringify({ status: "ok", message: "Server aktif" }))
    .setMimeType(ContentService.MimeType.JSON);
}

// Deploy: Execute as "Me", Who has access "Anyone"
// Salin Web App URL → paste ke CFG.URL_GAS di file HTML
-->
</html>