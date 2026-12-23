<!DOCTYPE html>
<html lang="hi">
<head>
<meta charset="utf-8"/>
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1"/>
<title>TARGET MOD — Premium Prediction Panel</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@400;600;700;800;900&family=Orbitron:wght@700;900&display=swap" rel="stylesheet">
<style>
:root{
  --bg1:#070b14; --bg2:#0d1424; --card:rgba(255,255,255,.06);
  --gold1:#ffd76a; --gold2:#f0a500; --violet:#8b5cf6; --cyan:#22d3ee;
  --green:#22c55e; --red:#ef4444; --text:#e8ecf4; --muted:#8b93a7;
  --border:rgba(255,255,255,.10);
}
*{box-sizing:border-box;margin:0;padding:0;-webkit-tap-highlight-color:transparent}
html{scroll-behavior:smooth}
body{font-family:'Poppins',sans-serif;background:radial-gradient(1200px 800px at 80% -10%,#1b2340 0%,transparent 60%),radial-gradient(900px 700px at -10% 110%,#251b45 0%,transparent 55%),linear-gradient(160deg,var(--bg1),var(--bg2));color:var(--text);min-height:100vh;overflow-x:hidden}
body::before{content:"";position:fixed;inset:0;pointer-events:none;opacity:.05;background-image:linear-gradient(rgba(255,255,255,.4) 1px,transparent 1px),linear-gradient(90deg,rgba(255,255,255,.4) 1px,transparent 1px);background-size:44px 44px;mask-image:radial-gradient(circle at 50% 30%,#000 0%,transparent 75%)}
::-webkit-scrollbar{width:8px;height:8px}
::-webkit-scrollbar-thumb{background:linear-gradient(var(--gold2),var(--violet));border-radius:8px}
::-webkit-scrollbar-track{background:transparent}

/* ===== HEADER ===== */
header{position:sticky;top:0;z-index:500;display:flex;align-items:center;gap:14px;padding:12px 18px;background:rgba(7,11,20,.75);backdrop-filter:blur(18px);border-bottom:1px solid var(--border)}
.logo{display:flex;align-items:center;gap:10px}
.logo-icon{width:42px;height:42px;border-radius:12px;background:conic-gradient(from 200deg,#ffd76a,#f0a500,#8b5cf6,#22d3ee,#ffd76a);display:flex;align-items:center;justify-content:center;box-shadow:0 0 22px rgba(240,165,0,.45);animation:logoGlow 3s ease-in-out infinite}
@keyframes logoGlow{0%,100%{box-shadow:0 0 16px rgba(240,165,0,.35)}50%{box-shadow:0 0 34px rgba(139,92,246,.6)}}
.logo-icon svg{width:24px;height:24px}
.brand{font-family:'Orbitron',sans-serif;font-weight:900;font-size:19px;letter-spacing:2px;background:linear-gradient(90deg,#ffd76a,#fff,#8b5cf6);-webkit-background-clip:text;background-clip:text;color:transparent}
.brand small{display:block;font-family:'Poppins';font-size:9px;letter-spacing:3px;color:var(--muted);font-weight:600}
.live-chip{margin-left:auto;display:flex;align-items:center;gap:8px;background:rgba(34,197,94,.12);border:1px solid rgba(34,197,94,.35);color:#4ade80;padding:6px 12px;border-radius:999px;font-size:12px;font-weight:700}
.live-dot{width:8px;height:8px;border-radius:50%;background:#4ade80;animation:pulse 1.4s infinite}
@keyframes pulse{0%{box-shadow:0 0 0 0 rgba(74,222,128,.6)}70%{box-shadow:0 0 0 9px rgba(74,222,128,0)}100%{box-shadow:0 0 0 0 rgba(74,222,128,0)}}
.clock{font-family:'Orbitron';font-size:13px;color:var(--muted);letter-spacing:1px}

/* ===== NAV ===== */
nav{position:sticky;top:66px;z-index:490;display:flex;gap:8px;padding:10px 14px;overflow-x:auto;background:rgba(7,11,20,.6);backdrop-filter:blur(14px);border-bottom:1px solid var(--border);scrollbar-width:none}
nav::-webkit-scrollbar{display:none}
