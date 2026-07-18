:root {
  --bg: #080d0b;
  --surface: #111815;
  --surface-2: #18211d;
  --border: #27332e;
  --text: #f5f8f6;
  --muted: #98a59f;
  --green: #55d64b;
  --green-dark: #218d2b;
  --orange: #fc4c02;
  --purple: #8b5cf6;
  --blue: #2f80ed;
  --danger: #ef5350;
  --radius: 18px;
  --shadow: 0 18px 50px rgba(0,0,0,.28);
}
* { box-sizing: border-box; }
html, body { margin:0; min-height:100%; background:var(--bg); color:var(--text); font-family: Inter, ui-sans-serif, system-ui, -apple-system, Segoe UI, sans-serif; }
body { min-height:100vh; }
button, input { font: inherit; }
button { cursor:pointer; }
.app-shell { min-height:100vh; max-width:520px; margin:0 auto; background:radial-gradient(circle at top right, rgba(85,214,75,.13), transparent 32%), var(--bg); }
.screen { min-height:100vh; padding:24px 20px calc(28px + env(safe-area-inset-bottom)); }
.center { display:flex; flex-direction:column; justify-content:center; min-height:100vh; }
.logo { font-size:52px; font-weight:900; letter-spacing:-5px; font-style:italic; }
.logo span { color:var(--green); }
.eyebrow { color:var(--green); font-size:13px; font-weight:800; letter-spacing:.12em; text-transform:uppercase; }
h1 { font-size:30px; line-height:1.1; margin:8px 0 10px; }
h2 { margin:0; font-size:22px; }
p { color:var(--muted); line-height:1.5; }
.card { background:linear-gradient(145deg, var(--surface-2), var(--surface)); border:1px solid var(--border); border-radius:var(--radius); padding:17px; box-shadow:var(--shadow); }
.stack { display:grid; gap:14px; }
.field { display:grid; gap:7px; }
label { color:#cbd4cf; font-size:13px; }
input { width:100%; border:1px solid var(--border); background:#0d1311; color:var(--text); border-radius:13px; padding:15px; outline:none; }
input:focus { border-color:var(--green); box-shadow:0 0 0 3px rgba(85,214,75,.12); }
.btn { width:100%; border:0; border-radius:14px; padding:15px; font-weight:800; color:white; background:var(--green-dark); }
.btn:active { transform:scale(.99); }
.btn.secondary { background:var(--surface-2); border:1px solid var(--border); }
.btn.strava { background:var(--orange); }
.btn.google { background:white; color:#161616; }
.btn.purple { background:var(--purple); }
.btn.blue { background:var(--blue); }
.link { color:var(--green); text-decoration:none; font-weight:700; background:none; border:0; padding:5px; }
.row { display:flex; gap:12px; align-items:center; }
.between { justify-content:space-between; }
.grid-2 { display:grid; grid-template-columns:1fr 1fr; gap:12px; }
.metric { min-height:100px; }
.metric strong { display:block; font-size:27px; margin-top:7px; }
.metric small { color:var(--muted); }
.hero-points { background:linear-gradient(135deg, #1d7f2b, #45bf36); }
.hero-points p, .hero-points small { color:rgba(255,255,255,.8); }
.hero-points strong { font-size:40px; display:block; }
.topbar { display:flex; justify-content:space-between; align-items:center; margin-bottom:22px; }
.avatar { width:44px; height:44px; border-radius:50%; display:grid; place-items:center; background:var(--surface-2); border:1px solid var(--border); font-weight:900; }
.role-grid { display:grid; gap:12px; }
.role-card { text-align:left; border:1px solid var(--border); color:white; background:var(--surface); border-radius:16px; padding:17px; }
.role-card strong { display:block; font-size:17px; margin-bottom:5px; }
.role-card span { color:var(--muted); font-size:13px; }
.role-card.selected { border-color:var(--green); box-shadow:0 0 0 3px rgba(85,214,75,.1); }
.section-title { margin:24px 0 12px; display:flex; justify-content:space-between; align-items:center; }
.activity { display:flex; gap:12px; align-items:center; }
.icon { width:45px; height:45px; border-radius:13px; display:grid; place-items:center; background:rgba(85,214,75,.14); font-size:21px; }
.activity strong { display:block; }
.activity small { color:var(--muted); }
.points-positive { color:var(--green); font-weight:900; margin-left:auto; }
.product { display:grid; grid-template-columns:66px 1fr; gap:13px; align-items:center; }
.product-image { height:66px; border-radius:13px; display:grid; place-items:center; background:#eef4f0; font-size:31px; }
.product strong { display:block; }
.price { color:var(--green); font-weight:900; }
.badge { padding:6px 9px; border-radius:999px; background:rgba(85,214,75,.14); color:var(--green); font-size:12px; font-weight:800; }
.nav-space { padding-bottom:90px; }
.bottom-nav { position:fixed; bottom:0; left:50%; transform:translateX(-50%); width:min(520px,100%); padding:9px 12px calc(9px + env(safe-area-inset-bottom)); background:rgba(10,15,13,.96); backdrop-filter:blur(14px); border-top:1px solid var(--border); display:grid; grid-template-columns:repeat(4,1fr); z-index:10; }
.nav-btn { color:var(--muted); background:none; border:0; display:grid; gap:4px; justify-items:center; font-size:11px; }
.nav-btn span:first-child { font-size:20px; }
.nav-btn.active { color:var(--green); }
.toast { position:fixed; left:50%; bottom:90px; transform:translateX(-50%); width:calc(100% - 40px); max-width:480px; background:#edf8ee; color:#16381a; padding:13px 16px; border-radius:13px; font-weight:750; box-shadow:var(--shadow); z-index:30; animation:fade .25s ease; }
@keyframes fade { from { opacity:0; transform:translate(-50%,10px); } }
.splash { text-align:center; align-items:center; }
.splash-mark { width:110px; height:110px; border-radius:30px; display:grid; place-items:center; background:linear-gradient(145deg,#14361b,#0a100d); box-shadow:0 25px 80px rgba(85,214,75,.2); margin-bottom:22px; }
.progress { height:8px; background:#202a25; border-radius:99px; overflow:hidden; }
.progress > div { height:100%; border-radius:inherit; background:var(--green); }
.divider { display:flex; align-items:center; gap:10px; color:var(--muted); font-size:12px; }
.divider::before,.divider::after { content:""; flex:1; height:1px; background:var(--border); }
.alert { color:#ffbbb9; background:rgba(239,83,80,.1); border:1px solid rgba(239,83,80,.35); border-radius:12px; padding:11px; font-size:13px; }
.small { font-size:13px; }
.hidden { display:none !important; }
