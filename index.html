<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<meta name="theme-color" content="#0d1117">
<title>GymLog — Registro de entrenamiento</title>
<link rel="manifest" href="./manifest.json">
<style>
*{box-sizing:border-box;-webkit-tap-highlight-color:transparent}
:root{
  --bg:#0d1117; --card:#161c26; --card2:#1d2531; --line:#28323f;
  --txt:#e8eef7; --muted:#8b98ab; --acc:#8bf14a; --acc2:#4dd6f0;
  --warn:#ffb020; --danger:#ff5d5d; --r:14px;
}
html,body{margin:0;padding:0}
body{
  background:radial-gradient(1100px 600px at 50% -25%, #17222f 0%, var(--bg) 62%) fixed;
  color:var(--txt); font-size:15px; line-height:1.45;
  font-family:ui-sans-serif,system-ui,-apple-system,"Segoe UI",Roboto,sans-serif;
  min-height:100vh; padding-bottom:170px;
}
.mono{font-variant-numeric:tabular-nums;font-feature-settings:"tnum"}
.lbl{color:var(--muted);font-size:11.5px;letter-spacing:.04em;text-transform:uppercase}
.row{display:flex;align-items:center}
.between{justify-content:space-between}
.gap6{gap:6px}.gap8{gap:8px}.mt8{margin-top:8px}.mt12{margin-top:12px}
.hidden{display:none!important}

.topbar{
  position:sticky;top:0;z-index:40;
  display:flex;align-items:center;justify-content:space-between;
  padding:14px 16px 12px;
  background:linear-gradient(180deg,rgba(13,17,23,.96),rgba(13,17,23,.78));
  backdrop-filter:blur(12px); border-bottom:1px solid var(--line);
}
.brand{font-weight:800;letter-spacing:.14em;font-size:15px;display:flex;align-items:baseline;gap:4px}
.brand b{color:var(--acc)}
.brand span{font-size:10px;color:var(--muted);font-weight:400;letter-spacing:0}
.topbar nav{display:flex;gap:6px}
.topbar nav button{
  background:transparent;border:1px solid var(--line);color:var(--muted);
  padding:7px 11px;border-radius:10px;font-size:12.5px;font-weight:600;cursor:pointer;
}
.topbar nav button.on{color:#0b1206;background:var(--acc);border-color:var(--acc)}

main{padding:16px;max-width:720px;margin:0 auto}
.section-title{font-size:12px;letter-spacing:.1em;text-transform:uppercase;color:var(--muted);
  margin:22px 0 10px;font-weight:700}
.card{background:var(--card);border:1px solid var(--line);border-radius:var(--r);padding:14px;margin-bottom:10px}
.empty{color:var(--muted);text-align:center;padding:34px 16px;font-size:14px}

.hero{
  background:linear-gradient(150deg,#1a2432,#141a23 60%);
  border:1px solid var(--line);border-radius:20px;padding:22px 18px;margin-bottom:8px;
  position:relative;overflow:hidden;
}
.hero::after{content:"";position:absolute;width:220px;height:220px;right:-90px;top:-90px;
  background:radial-gradient(circle,rgba(139,241,74,.18),transparent 70%);border-radius:50%}
.hero h1{margin:0 0 4px;font-size:21px;letter-spacing:-.02em}
.hero p{margin:0 0 16px;color:var(--muted);font-size:13.5px}
.hero.compact{padding:18px}
.hero.compact h1{font-size:19px}
.hero.compact p{margin-bottom:0}

.backup-banner{
  background:rgba(255, 176, 32, 0.1); border:1px solid var(--warn);
  border-radius:12px; padding:12px; margin-bottom:12px;
  display:flex; align-items:center; justify-content:space-between; gap:10px;
}
.backup-banner .txt{font-size:13px; color:var(--warn); font-weight:600; line-height:1.3;}

.btn{
  border:1px solid var(--line);background:var(--card2);color:var(--txt);
  padding:11px 16px;border-radius:12px;font-size:14px;font-weight:650;cursor:pointer;
  transition:transform .06s, filter .15s;
}
.btn:active{transform:scale(.975)}
.btn.acc{background:var(--acc);color:#0b1206;border-color:var(--acc)}
.btn.danger{background:transparent;color:var(--danger);border-color:rgba(255,93,93,.4)}
.btn.ghost{background:transparent}
.btn.big{width:100%;padding:15px;font-size:15.5px;border-radius:14px}
.btn.sm{padding:7px 11px;font-size:12.5px;border-radius:10px}
.btn.xs{padding:6px 10px;font-size:12px;border-radius:9px}
.btn.rest{background:rgba(77,214,240,.1);border-color:rgba(77,214,240,.35);color:var(--acc2);
  padding:8px 12px;font-size:12.5px;border-radius:10px;font-weight:700;white-space:nowrap}
.btn.focus-btn{background:rgba(139,241,74,.1);border:1px solid rgba(139,241,74,.3);color:var(--acc);padding:6px 10px;border-radius:8px;font-weight:700;font-size:16px;cursor:pointer;}

.sticky-head{
  position:sticky;top:57px;z-index:30;
  background:rgba(13,17,23,.96);backdrop-filter:blur(14px);
  border:1px solid var(--line);border-radius:var(--r);padding:16px;margin-bottom:14px;
  box-shadow: 0 10px 30px rgba(0,0,0,0.5);
}
.head-top{display:flex;justify-content:space-between;align-items:flex-start;margin-bottom:8px}
.title-sm{font-size:16px;font-weight:750;letter-spacing:-.01em}
.timer{font-size:44px;font-weight:800;letter-spacing:-.02em;
  font-variant-numeric:tabular-nums;color:var(--acc);line-height:1;
  text-shadow: 0 0 20px rgba(139,241,74,0.3); text-align: center; margin: 10px 0;}
.timer.paused{color:var(--warn); text-shadow: 0 0 20px rgba(255,176,32,0.3);}
.progress{height:6px;background:#0a0e14;border-radius:99px;overflow:hidden;margin-top:8px}
.progress i{display:block;height:100%;background:linear-gradient(90deg,var(--acc),var(--acc2));
  width:0;transition:width .3s ease}

.exname{font-size:15.5px;font-weight:750;letter-spacing:-.01em;display:flex;align-items:center;gap:6px;}
.sets{margin-top:11px;display:flex;flex-direction:column;gap:6px}
.set{display:grid;grid-template-columns:26px 1fr 1fr 35px 42px;gap:6px;align-items:center;
  background:#11161e;border:1px solid #1f2833;border-radius:10px;padding:6px 7px;transition:.15s}
.set.done{background:rgba(139,241,74,.07);border-color:rgba(139,241,74,.32)}
.setn{color:var(--muted);font-size:12px;font-weight:700;text-align:center}
.inp{width:100%;background:#0c1117;border:1px solid #222c38;color:var(--txt);
  border-radius:8px;padding:8px 9px;font-size:13.5px;font-variant-numeric:tabular-nums;outline:none}
.inp:focus{border-color:var(--acc2)}
.inp::placeholder{color:#4c5a6b}
textarea.inp{font-family:inherit;resize:vertical;min-height:40px}
.check{height:34px;border-radius:9px;border:1px solid #2c3846;background:#0c1117;
  color:#4c5a6b;font-size:16px;font-weight:800;cursor:pointer}
.check.on{background:var(--acc);border-color:var(--acc);color:#0b1206}

.restdock{
  position:fixed;left:0;right:0;bottom:0;z-index:50;
  padding:12px 14px calc(12px + env(safe-area-inset-bottom));
  background:rgba(15,20,27,.98);backdrop-filter:blur(14px);
  border-top:2px solid var(--acc2);
  box-shadow: 0 -10px 30px rgba(0,0,0,0.6);
}
.restpresets{display:flex;align-items:center;gap:7px;flex-wrap:wrap;justify-content:center}
.chip{background:var(--card2);border:1px solid var(--line);color:var(--txt);
  padding:9px 14px;border-radius:11px;font-size:13.5px;font-weight:700;cursor:pointer;
  font-variant-numeric:tabular-nums}
.chip:active{background:var(--acc);color:#0b1206}
.restcount{display:flex;flex-direction:column;align-items:center;gap:8px;justify-content:center}
.restnum{font-size:64px;font-weight:800;color:var(--acc2);font-variant-numeric:tabular-nums;
  text-align:center;line-height:1; text-shadow: 0 0 20px rgba(77,214,240,0.4);}
.restbar{width:100%;max-width:300px;height:8px;background:#0a0e14;border-radius:99px;overflow:hidden}
.restbar i{display:block;height:100%;background:linear-gradient(90deg,var(--acc2),var(--acc));
  width:100%;transition:width .2s linear}
.restactions{display:flex;gap:10px;margin-top:4px}

.modal{position:fixed;inset:0;z-index:100;background:rgba(5,8,12,.72);
  display:none;align-items:flex-end;justify-content:center;backdrop-filter:blur(3px)}
.modal.open{display:flex}
.sheet{
  width:100%;max-width:560px;max-height:88vh;overflow-y:auto;
  background:var(--card);border:1px solid var(--line);
  border-radius:20px 20px 0 0;padding:20px 18px calc(20px + env(safe-area-inset-bottom));
  animation:up .22s ease;
}
@keyframes up{from{transform:translateY(28px);opacity:.4}to{transform:none;opacity:1}}
.sheet h2{margin:0 0 16px;font-size:18px;letter-spacing:-.02em}
.field{margin-bottom:13px}
.field label{display:block;font-size:11.5px;letter-spacing:.05em;text-transform:uppercase;
  color:var(--muted);margin-bottom:6px;font-weight:700}
.field input,.field select, .field textarea{
  width:100%;background:#0c1117;border:1px solid var(--line);color:var(--txt);
  border-radius:11px;padding:12px 13px;font-size:15px;outline:none;
}
.field input:focus,.field select:focus, .field textarea:focus{border-color:var(--acc2)}
.tpl-row{background:#11161e;border:1px solid var(--line);border-radius:10px;padding:10px;margin-bottom:8px;display:flex;flex-direction:column;gap:8px}
.tpl-row-top{display:grid;grid-template-columns:1fr 70px 32px;gap:6px}
.tpl-row-bot{display:grid;grid-template-columns:1fr 1fr 1fr 1fr;gap:6px}
.tpl-row .inp{padding:9px}
.tpl-row .del{background:transparent;border:1px solid #3a2630;color:var(--danger);
  border-radius:8px;cursor:pointer;font-size:15px}

details.hist {background:var(--card); border:1px solid var(--line); border-radius:var(--r); margin-bottom:10px; overflow:hidden;}
details.hist summary {padding:14px; cursor:pointer; list-style:none; display:flex; justify-content:space-between; align-items:center;}
details.hist summary::-webkit-details-marker { display:none; }
details.hist .details-content { padding:0 14px 14px; border-top:1px solid var(--line); background:#11161e; }
details.hist .ex-item { margin-top:10px; border-bottom:1px dashed var(--line); padding-bottom:10px; }
details.hist .ex-item:last-child { border:none; padding-bottom:0; }
details.hist .ex-title { font-weight:700; font-size:14px; margin-bottom:4px; color:var(--acc2); }
details.hist .ex-sets { font-size:13px; color:var(--muted); font-variant-numeric:tabular-nums; }
details.hist .ex-note { font-size:12.5px; color:var(--warn); font-style:italic; margin-top:4px; }
details.hist .right{text-align:right}
details.hist .right .mono{font-size:15px;font-weight:750;color:var(--acc)}

.imc-box{display:flex;align-items:center;gap:16px;background:#0f141c;border:1px solid var(--line);border-radius:12px;padding:14px 16px;}
.imc-num{font-size:34px;font-weight:800;line-height:1;letter-spacing:-.02em}
.imc-tag{font-size:12px;font-weight:700;letter-spacing:.06em;text-transform:uppercase;padding:5px 10px;border-radius:99px;background:#1a2330;color:var(--muted);transition:.2s;}
.imc-tag.pos{background:rgba(139,241,74,.12);color:var(--acc)}
.imc-tag.warn{background:rgba(255,176,32,.12);color:var(--warn)}
.imc-tag.danger{background:rgba(255,93,93,.12);color:var(--danger)}

.focus-modal{position:fixed; inset:0; z-index:200; background:rgba(13,17,23,.6); display:none; align-items:center; justify-content:center; backdrop-filter:blur(10px);}
.focus-modal.open{ display:flex; }
.focus-sheet{width:90%; max-width:400px; background:rgba(22,28,38,.9); border:1px solid rgba(255,255,255,.1); border-radius:24px; padding:24px 20px; animation:zoomIn .25s cubic-bezier(0.175, 0.885, 0.32, 1.1); box-shadow: 0 20px 50px rgba(0,0,0,0.9); backdrop-filter:blur(20px); transition: height 0.3s ease;}
@keyframes zoomIn { from{ transform:scale(.9); opacity:0; } to{ transform:scale(1); opacity:1; } }
.focus-header{ text-align:center; margin-bottom:16px; }
.focus-title{ font-size:22px; font-weight:800; letter-spacing:-.02em; margin-bottom:4px; line-height:1.1;}
.focus-sub{ color:var(--muted); font-size:13px; font-weight:600;}
.focus-meta{ font-size:12px; color:var(--acc2); font-weight:700; margin-top:6px; display:flex; justify-content:center; gap:8px;}
.focus-meta span{ background:rgba(77,214,240,.1); padding:3px 8px; border-radius:6px; border:1px solid rgba(77,214,240,.2);}
.focus-timer-container{position:relative; width:220px; height:220px; margin:20px auto 32px; display:flex; flex-direction:column; align-items:center; justify-content:center; transition: all 0.3s ease;}
.focus-timer-text{font-size:56px; font-weight:800; font-variant-numeric:tabular-nums; color:var(--acc2); text-shadow:0 0 20px rgba(77,214,240,.4); z-index:10; transition: color 0.3s, font-size 0.3s;}
.focus-timer-label{font-size:14px; text-transform:uppercase; font-weight:800; letter-spacing:.1em; color:var(--acc2); z-index:10; margin-top:6px;}
.focus-circle{ position:absolute; top:0; left:0; width:100%; height:100%; transform:rotate(-90deg);}
.focus-circle circle{ fill:none; stroke-width:8; stroke-linecap:round; }
.focus-circle .bg{ stroke:rgba(77,214,240,.1); }
.focus-circle .fg{ stroke:var(--acc2); transition:stroke-dashoffset .2s linear;}
.focus-icon{ font-size:72px; margin-bottom:16px; text-align:center; }
.focus-controls{ display:grid; grid-template-columns:1fr 1fr; gap:12px; margin-bottom:24px;}
.focus-control-box{background:rgba(17,22,30,.8); border:1px solid var(--line); border-radius:16px; padding:16px 10px; display:flex; align-items:center; justify-content:space-between;}
.focus-btn-step{width:44px; height:44px; border-radius:50%; background:rgba(29,37,49,.9); border:none; color:var(--txt); font-size:24px; font-weight:800; cursor:pointer; display:flex; align-items:center; justify-content:center;}
.focus-btn-step:active{ background:var(--acc); color:#000; }
.focus-val{ font-size:36px; font-weight:800; text-align:center; flex:1; font-variant-numeric:tabular-nums; margin-bottom:-4px;}
.focus-val-lbl{ font-size:12px; color:var(--muted); text-align:center; text-transform:uppercase; font-weight:700;}
.focus-btn-check{width:100%; padding:20px; border-radius:16px; background:var(--acc); color:#000; font-size:17px; font-weight:800; border:none; cursor:pointer; display:flex; align-items:center; justify-content:center; gap:8px; transition: background 0.3s;}
.focus-btn-check:active{ transform:scale(.98); }
.focus-btn-check.close-btn{ background:rgba(29,37,49,.9); color:var(--txt); border:1px solid var(--line); }
</style>
</head>
<body>

<header class="topbar">
 <button id="installBtn" style="display:none; background:var(--acc2); color:#000; border:none; padding:6px 10px; border-radius:8px; font-weight:bold; font-size:12px; margin-right:10px;">Instalar App</button>
  <div class="brand">GYM<b>LOG</b> <span>v3.1</span></div>
  <nav>
    <button data-nav="home">Inicio</button>
    <button data-nav="profile">Perfil</button>
    <button data-nav="history">Historial</button>
  </nav>
</header>

<main id="view"></main>
<div id="restDock" class="restdock hidden"></div>
<div id="modal" class="modal"></div>
<div id="focusModal" class="focus-modal"></div>

<script>
"use strict";

const $ = s => document.querySelector(s);
const esc = s => String(s ?? "").replace(/[&<>"']/g, c =>
  ({ "&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;" }[c]));
const pad = n => String(n).padStart(2, "0");
const DB = {
  get(k, d){ try { const v = localStorage.getItem(k); return v === null ? d : JSON.parse(v); } catch(e){ return d; } },
  set(k, v){ try { localStorage.setItem(k, JSON.stringify(v)); } catch(e){} }
};
const fmtClock = ms => {
  const t = Math.max(0, Math.floor(ms / 1000));
  const h = Math.floor(t / 3600), m = Math.floor(t % 3600 / 60), s = t % 60;
  return h ? `${h}:${pad(m)}:${pad(s)}` : `${pad(m)}:${pad(s)}`;
};
const fmtSecs = s => `${Math.floor(s / 60)}:${pad(s % 60)}`;
const fmtShort = s => { const m = Math.floor(s/60), r = s%60; return m ? `${m}'${r ? r+'"' : ""}` : `${r}"`; };
const fmtDate = ts => new Date(ts).toLocaleDateString("es-AR", { weekday:"short", day:"2-digit", month:"short" });
const fmtTime = ts => new Date(ts).toLocaleTimeString("es-AR", { hour:"2-digit", minute:"2-digit" });
const uid = () => Date.now().toString(36) + Math.random().toString(36).slice(2, 7);

const DAYS = ["Domingo","Lunes","Martes","Miércoles","Jueves","Viernes","Sábado"];

function calcIMC(weightKg, heightCm){
  const w = parseFloat(weightKg), h = parseFloat(heightCm);
  if (!w || !h || w < 20 || w > 400 || h < 100 || h > 250) return null;
  const m = h / 100;
  return w / (m * m);
}
function imcInfo(v){
  if (v == null) return { label:"Sin datos", cls:"" };
  if (v < 18.5)  return { label:"Bajo peso",   cls:"warn"   };
  if (v < 25)    return { label:"Normal",      cls:"pos"    };
  if (v < 30)    return { label:"Sobrepeso",   cls:"warn"   };
  if (v < 35)    return { label:"Obesidad I",  cls:"danger" };
  if (v < 40)    return { label:"Obesidad II", cls:"danger" };
  return { label:"Obesidad III", cls:"danger" };
}

function getLastExerciseData(exName) {
  for (let i = state.history.length - 1; i >= 0; i--) {
    const h = state.history[i];
    const ex = h.exercises.find(e => e.name.toLowerCase().trim() === exName.toLowerCase().trim());
    if (ex) {
      const doneSets = ex.sets.filter(s => s.done);
      if (doneSets.length > 0) {
        return { weight: doneSets[0].weight || "", notes: ex.notes || "" };
      }
    }
  }
  return { weight: "", notes: "" };
}

const DEFAULT_TEMPLATES = [
  { id:"fullbody", name:"Full Body", day:"1", warmup:"5 min bici fija o elíptica. Movilidad articular general (hombros, caderas, rodillas). 2x15 sentadillas al aire.", cooldown:"Estiramientos suaves de isquios, cuádriceps y pectorales. 5 minutos de respiración diafragmática.", exercises:[
    { name:"Sentadilla",            sets:"4", reps:"8-10",  rest:120, tempo:"3-1-2", rir:"2", type:"reps" },
    { name:"Press banca",           sets:"4", reps:"8-10",  rest:120, tempo:"2-0-2", rir:"2", type:"reps" },
    { name:"Remo con barra",        sets:"3", reps:"10-12", rest:90,  tempo:"2-0-1", rir:"1-2", type:"reps" },
    { name:"Press militar",         sets:"3", reps:"10-12", rest:90,  tempo:"2-0-2", rir:"2", type:"reps" },
    { name:"Curl bíceps",           sets:"3", reps:"12",    rest:60,  tempo:"2-0-1", rir:"1", type:"reps" },
    { name:"Plancha",               sets:"3", reps:"40",    rest:60,  tempo:"-",     rir:"-", type:"time" }
  ]},
  { id:"push", name:"Push · Empuje", day:"3", warmup:"Band pull-aparts 2x15. Rotaciones de hombro. Series de aproximación con poco peso.", cooldown:"Estiramiento de pecho en pared y tríceps.", exercises:[
    { name:"Press banca",           sets:"4", reps:"6-8",   rest:150, tempo:"3-1-1", rir:"1-2", type:"reps" },
    { name:"Press inclinado manc.", sets:"3", reps:"10-12", rest:90,  tempo:"2-0-2", rir:"2", type:"reps" },
    { name:"Aperturas",             sets:"3", reps:"12-15", rest:60,  tempo:"2-0-2", rir:"1", type:"reps" },
    { name:"Press militar",         sets:"3", reps:"8-10",  rest:120, tempo:"2-0-2", rir:"2", type:"reps" },
    { name:"Elevaciones laterales", sets:"3", reps:"15",    rest:60,  tempo:"2-0-1", rir:"1", type:"reps" },
    { name:"Fondos en paralelas",   sets:"3", reps:"10-12", rest:90,  tempo:"2-0-2", rir:"1-2", type:"reps" }
  ]},
  { id:"pull", name:"Pull · Tirón", day:"5", warmup:"Colgado pasivo 2x20s. Remo con banda 2x15.", cooldown:"Estiramiento de dorsales y bíceps.", exercises:[
    { name:"Dominadas",             sets:"4", reps:"6-10",  rest:150, tempo:"2-0-1", rir:"1", type:"reps" },
    { name:"Remo con barra",        sets:"4", reps:"8-10",  rest:120, tempo:"2-0-1", rir:"2", type:"reps" },
    { name:"Jalón al pecho",        sets:"3", reps:"10-12", rest:90,  tempo:"2-0-2", rir:"2", type:"reps" },
    { name:"Face pull",             sets:"3", reps:"15",    rest:60,  tempo:"2-0-2", rir:"1", type:"reps" },
    { name:"Curl bíceps barra",     sets:"3", reps:"10-12", rest:60,  tempo:"2-0-2", rir:"1", type:"reps" },
    { name:"Elevación de rodillas colgado", sets:"3", reps:"10", rest:60, tempo:"2-0-1", rir:"1", type:"reps" }
  ]},
  { id:"legs", name:"Pierna", day:null, warmup:"10 min bici. Movilidad de cadera y tobillo. 2x15 puentes de glúteo.", cooldown:"Estiramiento de cuádriceps, isquios y gemelos.", exercises:[
    { name:"Sentadilla",            sets:"4", reps:"6-8",   rest:150, tempo:"3-1-2", rir:"1-2", type:"reps" },
    { name:"Peso muerto rumano",    sets:"3", reps:"8-10",  rest:120, tempo:"3-1-2", rir:"2", type:"reps" },
    { name:"Prensa",                sets:"3", reps:"10-12", rest:90,  tempo:"2-0-2", rir:"1", type:"reps" },
    { name:"Zancadas",              sets:"3", reps:"12 x pierna", rest:90, tempo:"2-0-2", rir:"2", type:"reps" },
    { name:"Curl femoral",          sets:"3", reps:"12-15", rest:60,  tempo:"2-1-1", rir:"1", type:"reps" },
    { name:"Gemelos",               sets:"4", reps:"15-20", rest:45,  tempo:"2-1-2", rir:"0-1", type:"reps" }
  ]}
];

const state = {
  screen: "home",
  profile:   DB.get("ft_profile", { weight:"", height:"", age:"" }),
  templates: DB.get("ft_templates", DEFAULT_TEMPLATES),
  history:   DB.get("ft_history", []),
  session:   DB.get("ft_session", null),
  timer:     DB.get("ft_timer", { running:false, elapsed:0, startedAt:null }),
  rest:      { endsAt: null, total: 0 },
  focus:     { exIdx: null, setIdx: null, resting: false },
  holdTimer: { endsAt: null, total: 0 }
};

const persist = {
  profile:   () => DB.set("ft_profile", state.profile),
  templates: () => DB.set("ft_templates", state.templates),
  history:   () => DB.set("ft_history", state.history),
  session:   () => DB.set("ft_session", state.session),
  timer:     () => DB.set("ft_timer", state.timer)
};

let actx = null;
function beep(){
  try {
    actx = actx || new (window.AudioContext || window.webkitAudioContext)();
    if (actx.state === "suspended") actx.resume();
    const now = actx.currentTime;
    [0, 0.28, 0.56].forEach((off, i) => {
      const o = actx.createOscillator(), g = actx.createGain();
      o.type = "sine";
      o.frequency.value = i === 2 ? 1100 : 880;
      g.gain.setValueAtTime(0.0001, now + off);
      g.gain.exponentialRampToValueAtTime(0.3, now + off + 0.02);
      g.gain.exponentialRampToValueAtTime(0.0001, now + off + 0.22);
      o.connect(g).connect(actx.destination);
      o.start(now + off); o.stop(now + off + 0.24);
    });
    if (navigator.vibrate) navigator.vibrate([120, 80, 120, 80, 200]);
  } catch(e){}
}

function timerElapsed(){
  const t = state.timer;
  return t.elapsed + (t.running ? Date.now() - t.startedAt : 0);
}
function timerToggle(){
  const t = state.timer;
  if (t.running){ t.elapsed = timerElapsed(); t.running = false; t.startedAt = null; }
  else { t.startedAt = Date.now(); t.running = true; }
  persist.timer(); render();
}
function timerReset(){
  state.timer = { running:false, elapsed:0, startedAt:null };
  persist.timer(); render();
}

function restStart(secs){
  state.rest.endsAt = Date.now() + secs * 1000;
  state.rest.total  = secs * 1000;
  renderRestDock();
}
function restAdd(ms){
  if (!state.rest.endsAt) return;
  state.rest.endsAt += ms;
  state.rest.total  += ms;
  renderRestDock();
}
function restStop(){ state.rest.endsAt = null; state.rest.total = 0; renderRestDock(); }

function go(screen){ state.screen = screen; render(); window.scrollTo({ top:0, behavior:"smooth" }); }

function render(){
  document.querySelectorAll("[data-nav]").forEach(b =>
    b.classList.toggle("on", b.dataset.nav === state.screen));

  const view = $("#view");
  if (state.screen === "workout" && state.session) view.innerHTML = renderWorkout();
  else if (state.screen === "history")            view.innerHTML = renderHistory();
  else if (state.screen === "profile")            view.innerHTML = renderProfile();
  else                                            view.innerHTML = renderHome();

  renderRestDock();
  updateClockUI();
}

function renderHome(){
  const enCurso = state.session;
  const today = new Date().getDay().toString();
  const needsBackup = state.history.length > 0 && state.history.length % 10 === 0;

  return `
    ${needsBackup ? `
    <div class="backup-banner">
      <div class="txt">⚠️ Llevás ${state.history.length} sesiones. ¡Es buen momento para exportar tu respaldo!</div>
      <button class="btn sm acc" data-act="exportData" style="white-space:nowrap;">Exportar</button>
    </div>
    ` : ""}

    <div class="hero">
      <h1>${enCurso ? "Tenés una sesión en curso" : "Registrá tu entrenamiento"}</h1>
      <p>${enCurso
        ? "Ya arrancaste una rutina. Podés continuarla o descartarla."
        : "Elegí día, horario y plantilla. El cronómetro lo manejás vos."}</p>
      ${enCurso
        ? `<button class="btn acc big" data-act="resumeSession">Continuar sesión</button>`
        : `<button class="btn acc big" data-act="newSession">Nueva sesión</button>`}
    </div>

    <div class="section-title">Plantillas</div>
    ${state.templates.map(t => {
      const isToday = t.day === today;
      return `
      <div class="card" style="${isToday ? 'border-color:var(--acc); box-shadow:0 0 15px rgba(139,241,74,0.1);' : ''}">
        <div class="row between">
          <div>
            <div class="exname">
              ${esc(t.name)} 
              ${isToday ? `<span style="font-size:10px; background:var(--acc); color:#000; padding:2px 6px; border-radius:4px; vertical-align:middle; margin-left:4px;">HOY</span>` : ""}
            </div>
            <div class="lbl">${t.day !== null ? DAYS[t.day] : "Cualquier día"} · ${t.exercises.length} ejercicios</div>
          </div>
          <div class="row gap6">
            <button class="btn ghost sm" data-act="editTemplate" data-id="${t.id}">Editar</button>
            <button class="btn ${isToday ? 'acc' : 'ghost'}" data-act="quickStart" data-id="${t.id}">Empezar</button>
          </div>
        </div>
      </div>`
    }).join("")}
    <button class="btn ghost big mt8" data-act="newTemplate">+ Crear plantilla</button>

    <div class="section-title">Respaldo</div>
    <div class="card">
      <div class="row between" style="gap:8px">
        <div style="flex:1;min-width:0">
          <div class="exname">Tus datos</div>
          <div class="lbl">Perfil · plantillas · historial</div>
        </div>
        <div class="row gap6">
          <button class="btn ghost sm" data-act="importData">Importar</button>
          <button class="btn acc sm" data-act="exportData">Exportar</button>
        </div>
      </div>
    </div>
  `;
}

function renderProfile(){
  const p = state.profile;
  const imcVal = calcIMC(p.weight, p.height);
  const info = imcInfo(imcVal);
  return `
    <div class="hero compact">
      <h1>Perfil</h1>
      <p>Datos para contextualizar tus entrenamientos y el análisis con IA.</p>
    </div>

    <div class="card">
      <div class="field">
        <label>Peso (kg)</label>
        <input type="number" step="0.1" min="20" max="400" id="pWeight"
               value="${esc(p.weight ?? "")}" placeholder="Ej: 75.5">
      </div>
      <div class="field">
        <label>Altura (cm)</label>
        <input type="number" step="1" min="100" max="250" id="pHeight"
               value="${esc(p.height ?? "")}" placeholder="Ej: 178">
      </div>
      <div class="field" style="margin-bottom:0">
        <label>Edad</label>
        <input type="number" step="1" min="10" max="120" id="pAge"
               value="${esc(p.age ?? "")}" placeholder="Ej: 32">
      </div>
    </div>

    <div class="section-title">Índice de Masa Corporal</div>
    <div class="card">
      <div class="imc-box">
        <div class="imc-num mono" id="imcNum" style="color:${imcVal ? "var(--txt)" : "var(--muted)"}">
          ${imcVal ? imcVal.toFixed(1) : "—"}
        </div>
        <div style="flex:1">
          <div class="lbl" style="margin-bottom:6px">Clasificación</div>
          <span class="imc-tag ${info.cls}" id="imcTag">${info.label}</span>
        </div>
      </div>
      <div class="lbl mt12" style="line-height:1.5">
        IMC = peso ÷ altura² · Referencia OMS.
        No distingue masa muscular de grasa; úsalo como orientación general.
      </div>
    </div>

    <button class="btn acc big" data-act="saveProfile" id="saveProfileBtn">Guardar perfil</button>
  `;
}

function renderWorkout(){
  const s = state.session;
  const totalSets = s.exercises.reduce((a,e) => a + e.sets.length, 0);
  const doneSets  = s.exercises.reduce((a,e) => a + e.sets.filter(x => x.done).length, 0);
  const pct = totalSets ? Math.round(doneSets / totalSets * 100) : 0;
  const running = state.timer.running;

  return `
  <div class="sticky-head">
    <div class="head-top">
      <div>
        <div class="lbl">Sesión</div>
        <div class="title-sm">${esc(s.templateName)}</div>
        <div class="lbl">${fmtDate(s.startedAt)} · ${fmtTime(s.startedAt)}</div>
      </div>
      <div class="row gap6">
        <button class="btn ghost sm" data-act="timerToggle">${running ? "Pausar" : "Iniciar"}</button>
        <button class="btn ghost sm" data-act="timerReset">Reset</button>
      </div>
    </div>
    <div class="timer ${running ? "" : "paused"}" id="clock">${fmtClock(timerElapsed())}</div>
    <div class="progress"><i style="width:${pct}%"></i></div>
    <div class="lbl mt8" style="text-align:right">${doneSets}/${totalSets} series · ${pct}%</div>
  </div>

  ${s.warmup ? `
  <div class="card" style="border-left: 4px solid var(--warn); background: rgba(255, 176, 32, 0.05);">
    <div class="row gap6" style="margin-bottom: 4px;">
      <span style="font-size: 18px;">🔥</span>
      <span class="exname" style="color: var(--warn);">Calentamiento</span>
    </div>
    <div style="white-space: pre-wrap; font-size: 13.5px; color: var(--txt);">${esc(s.warmup)}</div>
  </div>
  ` : ""}

  ${s.exercises.map((ex, i) => renderExercise(ex, i)).join("")}

  ${s.cooldown ? `
  <div class="card" style="border-left: 4px solid var(--acc2); background: rgba(77, 214, 240, 0.05);">
    <div class="row gap6" style="margin-bottom: 4px;">
      <span style="font-size: 18px;">🧘</span>
      <span class="exname" style="color: var(--acc2);">Vuelta a la calma</span>
    </div>
    <div style="white-space: pre-wrap; font-size: 13.5px; color: var(--txt);">${esc(s.cooldown)}</div>
  </div>
  ` : ""}

  <button class="btn ghost big mt8" data-act="addExercise">+ Agregar ejercicio</button>

  <div class="row gap8 mt12">
    <button class="btn acc" style="flex:1" data-act="finish">Terminar y guardar</button>
    <button class="btn danger" data-act="discard">Descartar</button>
  </div>
  <div style="height:20px"></div>`;
}

function renderExercise(ex, i){
  let extras = [];
  if (ex.tempo && ex.tempo !== "-") extras.push(`Tempo: ${esc(ex.tempo)}`);
  if (ex.rir && ex.rir !== "-") extras.push(`RIR: ${esc(ex.rir)}`);
  const extrasTxt = extras.length ? ` · ${extras.join(" · ")}` : "";
  
  const isTime = ex.type === "time";

  return `
  <div class="card">
    <div class="row between">
      <div>
        <div class="exname">
          ${esc(ex.name)}
          <button class="btn ghost xs" data-act="editSessionEx" data-ex="${i}" style="padding:2px 6px; font-size:12px; opacity:0.7;">✏️</button>
        </div>
        <div class="lbl">${ex.sets.length} × ${isTime ? "tiempo" : esc(ex.reps)}${extrasTxt} · desc. ${fmtShort(ex.rest)}</div>
      </div>
      <button class="btn rest" data-act="restGo" data-secs="${ex.rest}">⏱ ${fmtShort(ex.rest)}</button>
    </div>
    <div class="sets">
      ${ex.sets.map((st, j) => `
        <div class="set ${st.done ? "done" : ""}">
          <span class="setn">${j+1}</span>
          ${isTime ? `
            <input class="inp" type="number" inputmode="numeric" min="0"
                   placeholder="seg" value="${st.reps ?? ""}"
                   data-ex="${i}" data-set="${j}" data-f="reps" style="grid-column: span 2;">
          ` : `
            <input class="inp" type="number" inputmode="decimal" step="0.5" min="0"
                   placeholder="kg" value="${st.weight ?? ""}"
                   data-ex="${i}" data-set="${j}" data-f="weight">
            <input class="inp" type="text" inputmode="text"
                   placeholder="${esc(ex.reps)}" value="${st.reps ?? ""}"
                   data-ex="${i}" data-set="${j}" data-f="reps">
          `}
          <button class="focus-btn" data-act="openFocus" data-ex="${i}" data-set="${j}" title="Modo Enfoque">▶</button>
          <button class="check ${st.done ? "on" : ""}" data-act="toggleSet" data-ex="${i}" data-set="${j}">✓</button>
        </div>`).join("")}
    </div>
    <div class="row gap6 mt8">
      <button class="btn ghost xs" data-act="addSet" data-ex="${i}">+ Serie</button>
      <button class="btn ghost xs" data-act="delSet" data-ex="${i}">− Serie</button>
    </div>
    <div class="mt8">
      <textarea class="inp notes" rows="1" placeholder="Notas (sensaciones, molestias, etc.)"
                data-ex="${i}" data-f="notes">${esc(ex.notes || "")}</textarea>
    </div>
  </div>`;
}

function renderHistory(){
  if (!state.history.length)
    return `<div class="empty">Todavía no guardaste ninguna sesión.<br>Cuando termines una, aparece acá.</div>`;

  return `<div class="section-title">Historial</div>` +
    state.history.slice().reverse().map(h => `
      <details class="hist">
        <summary>
          <div>
            <div class="exname">${esc(h.templateName)}</div>
            <div class="lbl">${fmtDate(h.date)} · ${fmtTime(h.date)}</div>
          </div>
          <div class="right">
            <div class="mono">${fmtClock(h.durationMs)}</div>
            <div class="lbl">${h.doneSets}/${h.totalSets} series</div>
          </div>
        </summary>
        <div class="details-content">
          <div class="lbl mt8">Volumen total: ${h.volume.toLocaleString("es-AR")} kg</div>
          ${h.warmup ? `<div class="ex-note mt8" style="color:var(--warn)">🔥 Calentamiento: ${esc(h.warmup)}</div>` : ""}
          
          <div class="mt12">
            ${h.exercises.map(ex => {
              const done = ex.sets.filter(s => s.done);
              if (done.length === 0) return "";
              const isTime = ex.type === "time";
              return `
                <div class="ex-item">
                  <div class="ex-title">${esc(ex.name)}</div>
                  <div class="ex-sets">
                    ${done.map((s, idx) => {
                      if (isTime) return `S${idx+1}: ${s.reps || "?"}s`;
                      return `S${idx+1}: ${s.weight || "0"}kg x ${s.reps || "?"}`;
                    }).join(" | ")}
                  </div>
                  ${ex.notes ? `<div class="ex-note">📝 ${esc(ex.notes)}</div>` : ""}
                </div>
              `;
            }).join("")}
          </div>
          ${h.cooldown ? `<div class="ex-note mt8" style="color:var(--acc2)">🧘 Vuelta a la calma: ${esc(h.cooldown)}</div>` : ""}
        </div>
      </details>`).join("") +
    `<div class="card" style="border-color:var(--acc); margin-top:20px;">
      <div class="exname" style="color:var(--acc)">Exportar para Asistente IA</div>
      <div class="lbl mt8" style="line-height:1.4">
        Genera un resumen de tu progreso en texto. Ideal para pegar en DeepSeek o ChatGPT y pedir ajustes de rutina.
      </div>
      <div class="row gap6 mt12">
        <select id="aiRange" class="inp" style="flex:1; padding:10px">
          <option value="3">Últimas 3 sesiones</option>
          <option value="5" selected>Últimas 5 sesiones</option>
          <option value="10">Últimas 10 sesiones</option>
          <option value="all">Todo el historial</option>
        </select>
        <button class="btn acc" data-act="copyForAI">Copiar reporte</button>
      </div>
    </div>
    <button class="btn danger big mt12" data-act="clearHistory">Borrar historial</button>`;
}

function renderRestDock(){
  const dock = $("#restDock");
  if (state.screen !== "workout" || !state.session || $("#focusModal").classList.contains("open")){ 
    dock.classList.add("hidden"); 
    return; 
  }
  dock.classList.remove("hidden");

  if (state.rest.endsAt){
    const left = Math.max(0, state.rest.endsAt - Date.now());
    dock.innerHTML = `
      <div class="restcount">
        <div class="lbl" style="color:var(--acc2)">Tiempo de Descanso</div>
        <div class="restnum" id="restNum">${fmtSecs(Math.ceil(left / 1000))}</div>
        <div class="restbar"><i id="restBar" style="width:${state.rest.total ? (left / state.rest.total * 100) : 0}%"></i></div>
        <div class="restactions">
          <button class="btn ghost sm" data-act="restAdd">+15s</button>
          <button class="btn danger sm" data-act="restStop">Detener</button>
        </div>
      </div>`;
  } else {
    dock.innerHTML = `
      <div class="restpresets">
        <span class="lbl" style="margin-right:4px">Descanso manual</span>
        ${[45, 60, 90, 120, 180].map(s =>
          `<button class="chip" data-act="restGo" data-secs="${s}">${fmtShort(s)}</button>`).join("")}
      </div>`;
  }
}

function updateClockUI(){
  const el = $("#clock");
  if (el){
    el.textContent = fmtClock(timerElapsed());
    el.classList.toggle("paused", !state.timer.running);
  }
}

function tick(){
  updateClockUI();
  
  if (state.rest.endsAt){
    const left = state.rest.endsAt - Date.now();
    const num = $("#restNum"), bar = $("#restBar");
    
    if (left <= 0){
      state.rest.endsAt = null; state.rest.total = 0;
      beep(); 
      renderRestDock();
      if (state.focus.resting) {
        state.focus.resting = false;
        renderFocusContent();
      }
    } else {
      if (num) num.textContent = fmtSecs(Math.ceil(left / 1000));
      if (bar) bar.style.width = (state.rest.total ? left / state.rest.total * 100 : 0) + "%";
      
      if (state.focus.resting) {
        const clock = $("#focusClock");
        if (clock) clock.textContent = fmtSecs(Math.ceil(left / 1000));
        const circle = $("#focusRing");
        if (circle) {
          const pct = left / state.rest.total;
          circle.setAttribute("stroke-dashoffset", 283 - (283 * pct));
        }
      }
    }
  }

  // Timer de ejecución (Planchas)
  if (state.holdTimer.endsAt) {
    const left = state.holdTimer.endsAt - Date.now();
    if (left <= 0) {
      beep();
      state.holdTimer.endsAt = null;
      // Auto-completar serie
      const exIdx = state.focus.exIdx;
      const setIdx = state.focus.setIdx;
      if (exIdx !== null) {
        const ex = state.session.exercises[exIdx];
        ex.sets[setIdx].done = true;
        persist.session();
        restStart(ex.rest);
        if (setIdx + 1 < ex.sets.length) {
          state.focus = { exIdx, setIdx: setIdx + 1, resting: true };
          renderFocusContent();
        } else {
          closeFocus();
        }
      }
    } else {
      const clock = $("#holdClock");
      if (clock) clock.textContent = fmtSecs(Math.ceil(left / 1000));
      const circle = $("#holdRing");
      if (circle) {
        const pct = left / state.holdTimer.total;
        circle.setAttribute("stroke-dashoffset", 283 - (283 * pct));
      }
    }
  }
}
setInterval(tick, 200);

function openFocus(exIdx, setIdx) {
  if (!state.focus.resting) { restStop(); }
  state.holdTimer = { endsAt: null, total: 0 }; // Reset hold
  state.focus = { exIdx, setIdx, resting: false };
  renderFocusContent();
  $("#focusModal").classList.add("open");
}

function renderFocusContent() {
  const exIdx = state.focus.exIdx;
  const setIdx = state.focus.setIdx;
  if (exIdx === null) return;

  const ex = state.session.exercises[exIdx];
  const st = ex.sets[setIdx];
  const isLastSet = setIdx >= ex.sets.length - 1;
  const isResting = state.focus.resting;
  const isTime = ex.type === "time";
  const isHolding = state.holdTimer.endsAt !== null && !isResting;

  let bodyHtml = "";

  if (isResting) {
    bodyHtml = `
      <div class="focus-timer-container">
        <svg class="focus-circle" viewBox="0 0 100 100">
          <circle class="bg" cx="50" cy="50" r="45"></circle>
          <circle class="fg" id="focusRing" cx="50" cy="50" r="45" stroke-dasharray="283" stroke-dashoffset="0"></circle>
        </svg>
        <div class="focus-timer-text" id="focusClock">00:00</div>
        <div class="focus-timer-label">Pausa</div>
      </div>
    `;
  } else if (isHolding) {
    bodyHtml = `
      <div class="focus-timer-container">
        <svg class="focus-circle" viewBox="0 0 100 100">
          <circle class="bg" cx="50" cy="50" r="45"></circle>
          <circle class="fg" id="holdRing" cx="50" cy="50" r="45" stroke-dasharray="283" stroke-dashoffset="0"></circle>
        </svg>
        <div class="focus-timer-text" id="holdClock">00:00</div>
        <div class="focus-timer-label">Aguantando...</div>
      </div>
    `;
  } else {
    if (isTime) {
      bodyHtml = `
        <div class="focus-icon">⏱️</div>
        <div class="focus-controls" style="grid-template-columns: 1fr; margin-bottom:12px;">
          <div class="focus-control-box">
            <button class="focus-btn-step" data-act="focusStep" data-f="reps" data-dir="-5">−</button>
            <div style="flex:1">
              <div class="focus-val" id="focusReps">${st.reps || "0"}</div>
              <div class="focus-val-lbl">Segundos</div>
            </div>
            <button class="focus-btn-step" data-act="focusStep" data-f="reps" data-dir="5">+</button>
          </div>
        </div>
        <button class="btn acc big" style="padding:16px; font-size:16px; margin-bottom:20px;" data-act="startHold" data-ex="${exIdx}" data-set="${setIdx}">▶ Iniciar (${st.reps || "0"}s)</button>
      `;
    } else {
      bodyHtml = `
        <div class="focus-icon">💪</div>
        <div class="focus-controls">
          <div class="focus-control-box">
            <button class="focus-btn-step" data-act="focusStep" data-f="weight" data-dir="-2.5">−</button>
            <div style="flex:1">
              <div class="focus-val" id="focusWeight">${st.weight || "0"}</div>
              <div class="focus-val-lbl">Peso (kg)</div>
            </div>
            <button class="focus-btn-step" data-act="focusStep" data-f="weight" data-dir="2.5">+</button>
          </div>

          <div class="focus-control-box">
            <button class="focus-btn-step" data-act="focusStep" data-f="reps" data-dir="-1">−</button>
            <div style="flex:1">
              <div class="focus-val" id="focusReps">${st.reps || "0"}</div>
              <div class="focus-val-lbl">Reps</div>
            </div>
            <button class="focus-btn-step" data-act="focusStep" data-f="reps" data-dir="1">+</button>
          </div>
        </div>
      `;
    }
  }

  let btnText = "✓ Completar Serie";
  let btnClass = "";
  let btnAct = "focusComplete";

  if (isResting) {
    btnText = "Terminar Pausa";
    btnAct = "finishPause";
  } else if (isHolding) {
    btnText = "Detener";
    btnClass = "close-btn";
    btnAct = "stopHold";
  } else if (isLastSet) {
    btnText = "✓ Cerrar y Finalizar";
    btnClass = "close-btn";
    btnAct = "focusCloseDone";
  }

  $("#focusModal").innerHTML = `
    <div class="focus-sheet">
      <div class="focus-header">
        <div class="focus-title">${esc(ex.name)}</div>
        <div class="focus-sub">Serie ${setIdx + 1} de ${ex.sets.length} · Objetivo: ${isTime ? "Tiempo" : esc(ex.reps) + " reps"}</div>
        <div class="focus-meta">
          ${ex.tempo ? `<span>Tempo: ${ex.tempo}</span>` : ""}
          ${ex.rir ? `<span>RIR: ${ex.rir}</span>` : ""}
        </div>
      </div>

      ${bodyHtml}

      <button class="focus-btn-check ${btnClass}" data-act="${btnAct}" data-ex="${exIdx}" data-set="${setIdx}">
        ${btnText}
      </button>
    </div>
  `;

  if (isResting) {
    const left = Math.max(0, state.rest.endsAt - Date.now());
    const clock = $("#focusClock");
    if (clock) clock.textContent = fmtSecs(Math.ceil(left / 1000));
  } else if (isHolding) {
    const left = Math.max(0, state.holdTimer.endsAt - Date.now());
    const clock = $("#holdClock");
    if (clock) clock.textContent = fmtSecs(Math.ceil(left / 1000));
  }
}

function closeFocus() {
  $("#focusModal").classList.remove("open");
  $("#focusModal").innerHTML = "";
  state.focus = { exIdx: null, setIdx: null, resting: false };
  state.holdTimer = { endsAt: null, total: 0 };
  render(); 
}

function focusStep(field, amount) {
  const ex = state.session.exercises[state.focus.exIdx];
  const st = ex.sets[state.focus.setIdx];
  let val = parseFloat(st[field]) || 0;
  
  val += amount;
  if (val < 0) val = 0;
  
  st[field] = val % 1 === 0 ? val.toString() : val.toFixed(1);
  persist.session();
  
  if (field === "weight") $("#focusWeight").textContent = st[field];
  if (field === "reps") $("#focusReps").textContent = st[field];
}

function openModal(html){
  const m = $("#modal");
  m.innerHTML = `<div class="sheet">${html}</div>`;
  m.classList.add("open");
}
function closeModal(){ const m = $("#modal"); m.classList.remove("open"); m.innerHTML = ""; }

function modalNewSession(preId){
  const now = new Date();
  const iso = `${now.getFullYear()}-${pad(now.getMonth()+1)}-${pad(now.getDate())}`;
  const hm  = `${pad(now.getHours())}:${pad(now.getMinutes())}`;
  openModal(`
    <h2>Nueva sesión</h2>
    <div class="field">
      <label>Plantilla</label>
      <select id="mTemplate">
        <option value="">— Sesión vacía —</option>
        ${state.templates.map(t => `<option value="${t.id}" ${t.id === preId ? "selected" : ""}>${esc(t.name)}</option>`).join("")}
      </select>
    </div>
    <div class="field"><label>Fecha</label><input type="date" id="mDate" value="${iso}"></div>
    <div class="field"><label>Hora de inicio</label><input type="time" id="mTime" value="${hm}"></div>
    <button class="btn acc big" data-act="startSession">Comenzar entrenamiento</button>
    <button class="btn ghost big mt8" data-act="closeModal">Cancelar</button>
  `);
}

function modalExercise(exIdx){
  const isEdit = exIdx !== undefined && exIdx !== null;
  const ex = isEdit ? state.session.exercises[exIdx] : { name:"", reps:"8-12", rest:90, tempo:"", rir:"", notes:"", type:"reps" };
  openModal(`
    <h2>${isEdit ? "Editar ejercicio" : "Agregar ejercicio"}</h2>
    <div class="field"><label>Nombre</label><input id="eName" value="${esc(ex.name)}" placeholder="Ej: Press banca"></div>
    
    <div class="field">
      <label>Tipo de Ejercicio</label>
      <select id="eType">
        <option value="reps" ${(!ex.type || ex.type==="reps") ? "selected" : ""}>Peso / Reps</option>
        <option value="time" ${ex.type==="time" ? "selected" : ""}>Por tiempo (isométrico)</option>
      </select>
    </div>

    <div class="row gap8">
      <div class="field" style="flex:1"><label>Series</label><input id="eSets" type="text" value="${ex.sets && ex.sets.length ? ex.sets.length : 3}" placeholder="Ej: 3 o 2-3"></div>
      <div class="field" style="flex:1"><label>Reps objetivo</label><input id="eReps" value="${esc(ex.reps)}" placeholder="Ej: 8-12 o 40s"></div>
      <div class="field" style="flex:1"><label>Desc. (seg)</label><input id="eRest" type="number" min="10" max="600" step="5" value="${ex.rest}"></div>
    </div>
    
    <div class="row gap8">
      <div class="field" style="flex:1"><label>Tempo</label><input id="eTempo" value="${esc(ex.tempo || "")}" placeholder="Ej: 3-1-2"></div>
      <div class="field" style="flex:1"><label>RIR</label><input id="eRIR" value="${esc(ex.rir || "")}" placeholder="Ej: 1-2"></div>
    </div>

    <button class="btn acc big mt8" data-act="saveExercise" data-idx="${isEdit ? exIdx : ""}">${isEdit ? "Guardar" : "Agregar"}</button>
    <button class="btn ghost big mt8" data-act="closeModal">Cancelar</button>
  `);
}

function modalTemplate(tplId){
  const isNew = !tplId;
  const tpl = isNew
    ? { id: uid(), name:"", day:"", warmup:"", cooldown:"", exercises:[] }
    : JSON.parse(JSON.stringify(state.templates.find(t => t.id === tplId)));

  openModal(`
    <h2>${isNew ? "Nueva plantilla" : "Editar plantilla"}</h2>
    
    <div class="row gap8">
      <div class="field" style="flex:2"><label>Nombre</label><input id="tName" value="${esc(tpl.name)}" placeholder="Ej: Torso A"></div>
      <div class="field" style="flex:1">
        <label>Día</label>
        <select id="tDay">
          <option value="">Cualquiera</option>
          ${DAYS.map((d,i) => `<option value="${i}" ${tpl.day == i ? "selected" : ""}>${d}</option>`).join("")}
        </select>
      </div>
    </div>

    <div class="field">
      <label>🔥 Calentamiento (Notas)</label>
      <textarea id="tWarmup" class="inp" rows="2" placeholder="Ej: 5 min bici, movilidad...">${esc(tpl.warmup || "")}</textarea>
    </div>

    <label class="lbl" style="display:block;margin:16px 0 8px">Ejercicios</label>
    <div id="tplList">
      ${tpl.exercises.map((e, i) => `
        <div class="tpl-row" data-row="${i}">
          <div class="tpl-row-top">
            <input class="inp" data-f="name" placeholder="Ejercicio" value="${esc(e.name)}">
            <select class="inp" data-f="type" style="padding:8px;">
              <option value="reps" ${(!e.type || e.type==="reps") ? "selected" : ""}>Reps</option>
              <option value="time" ${e.type==="time" ? "selected" : ""}>Tiempo</option>
            </select>
            <button class="del" data-act="tplDelRow" data-i="${i}">×</button>
          </div>
          <div class="tpl-row-bot">
            <input class="inp" data-f="sets" type="text" placeholder="Series (ej 3)" value="${esc(e.sets)}">
            <input class="inp" data-f="reps" placeholder="Reps/Seg" value="${esc(e.reps)}">
            <input class="inp" data-f="tempo" placeholder="Tempo" value="${esc(e.tempo || "")}">
            <input class="inp" data-f="rir" placeholder="RIR" value="${esc(e.rir || "")}">
          </div>
          <div class="tpl-row-bot">
            <input class="inp" data-f="rest" type="number" min="10" step="5" placeholder="Descanso (seg)" value="${e.rest}" style="grid-column: span 4;">
          </div>
        </div>`).join("")}
    </div>
    <button class="btn ghost sm mt8" data-act="tplAddRow">+ Agregar fila</button>
    
    <div class="field mt12">
      <label>🧘 Vuelta a la calma (Notas)</label>
      <textarea id="tCooldown" class="inp" rows="2" placeholder="Ej: Estiramiento de isquios...">${esc(tpl.cooldown || "")}</textarea>
    </div>

    <div style="height:14px"></div>
    <button class="btn acc big" data-act="saveTemplate" data-id="${tpl.id}" data-new="${isNew ? 1 : 0}">Guardar plantilla</button>
    ${isNew ? "" : `<button class="btn danger big mt8" data-act="deleteTemplate" data-id="${tpl.id}">Eliminar plantilla</button>`}
    <button class="btn ghost big mt8" data-act="closeModal">Cancelar</button>
  `);
}

function exportData(){
  const data = { version: 1, app: "GymLog", exportedAt: new Date().toISOString(), profile: state.profile, templates: state.templates, history: state.history };
  const blob = new Blob([JSON.stringify(data, null, 2)], { type:"application/json" });
  const url  = URL.createObjectURL(blob);
  const a    = document.createElement("a");
  const stamp = new Date().toISOString().slice(0, 10);
  a.href = url; a.download = `gymlog-backup-${stamp}.json`;
  document.body.appendChild(a); a.click(); document.body.removeChild(a); URL.revokeObjectURL(url);
}

function triggerImport(){
  if (state.session){ alert("Terminá o descartá la sesión actual antes de importar."); return; }
  const input = document.createElement("input");
  input.type = "file"; input.accept = ".json,application/json";
  input.onchange = e => { const file = e.target.files && e.target.files[0]; if (file) importData(file); };
  input.click();
}

function importData(file){
  const reader = new FileReader();
  reader.onload = e => {
    try {
      const data = JSON.parse(e.target.result);
      if (!data || typeof data !== "object") throw new Error("Archivo inválido");
      if (!data.templates && !data.history && !data.profile) throw new Error("No parece un respaldo de GymLog");
      if (!confirm("Esto REEMPLAZARÁ tu perfil, plantillas e historial actuales. ¿Continuar?")) return;
      state.profile   = data.profile   || { weight:"", height:"", age:"" };
      state.templates = Array.isArray(data.templates) ? data.templates : DEFAULT_TEMPLATES;
      state.history   = Array.isArray(data.history)   ? data.history   : [];
      persist.profile(); persist.templates(); persist.history();
      render(); alert("Datos importados correctamente.");
    } catch(err) { alert("Error al importar: " + err.message); }
  };
  reader.readAsText(file);
}

function generateAIText(limit) {
  const p = state.profile;
  let hist = state.history.slice().reverse();
  if (limit !== "all") hist = hist.slice(0, parseInt(limit));
  const imcVal = calcIMC(p.weight, p.height);
  const imcStr = imcVal ? imcVal.toFixed(1) : "No calculado";

  let txt = `Actúa como un entrenador personal experto. Analiza mi historial de entrenamiento y ayúdame a ajustar mi rutina.\n\n`;
  txt += `=== PERFIL DEL ATLETA ===\n- Peso: ${p.weight || "?"} kg\n- Altura: ${p.height || "?"} cm\n- Edad: ${p.age || "?"} años\n- IMC: ${imcStr}\n\n`;
  txt += `=== HISTORIAL DE SESIONES (últimas ${hist.length}) ===\n\n`;

  hist.forEach(h => {
    txt += `📅 ${fmtDate(h.date)} (${fmtTime(h.date)}) | Plantilla: ${h.templateName}\n`;
    txt += `⏱ Duración: ${fmtClock(h.durationMs)} | Volumen: ${h.volume} kg | Series: ${h.doneSets}/${h.totalSets}\n`;
    
    if (h.warmup) txt += `🔥 Calentamiento: ${h.warmup}\n`;
    
    h.exercises.forEach(ex => {
      const done = ex.sets.filter(s => s.done);
      if (done.length === 0) return;
      
      let exTitle = `- ${ex.name} (Objetivo: ${ex.reps}`;
      if (ex.tempo) exTitle += ` | Tempo: ${ex.tempo}`;
      if (ex.rir) exTitle += ` | RIR: ${ex.rir}`;
      exTitle += `):\n`;
      txt += exTitle;
      
      done.forEach((s, i) => { 
        if (ex.type === "time") {
          txt += `   Serie ${i+1}: ${s.reps || "?"} seg\n`; 
        } else {
          txt += `   Serie ${i+1}: ${s.weight || "0"}kg x ${s.reps || "?"} reps\n`; 
        }
      });
      
      if (ex.notes && ex.notes.trim() !== "") txt += `   [Nota: ${ex.notes.trim()}]\n`;
    });
    
    if (h.cooldown) txt += `🧘 Vuelta a la calma: ${h.cooldown}\n`;
    txt += `\n----------------------------------------\n\n`;
  });
  
  txt += `Analiza mi progresión, detecta estancamientos y sugiere qué pesos/reps usar la próxima sesión. Ten en cuenta mis notas. Prioriza la claridad.`;
  return txt;
}

function startSession(templateId, startTs){
  const tpl = templateId ? state.templates.find(t => t.id === templateId) : null;
  
  const exercises = tpl ? tpl.exercises.map(e => {
    let numSets = parseInt(e.sets);
    if (isNaN(numSets)) numSets = 3; 
    
    // Autocompletar
    const prev = getLastExerciseData(e.name);
    
    return {
      name: e.name, reps: e.reps, rest: e.rest, tempo: e.tempo, rir: e.rir, 
      notes: prev.notes, type: e.type || "reps",
      sets: Array.from({ length: numSets }, () => ({ done:false, weight: prev.weight, reps:"" }))
    };
  }) : [];

  state.session = { 
    id: uid(), 
    templateName: tpl ? tpl.name : "Sesión libre", 
    warmup: tpl ? tpl.warmup : "", 
    cooldown: tpl ? tpl.cooldown : "", 
    startedAt: startTs, 
    exercises 
  };
  state.timer = { running:true, elapsed:0, startedAt: Date.now() };
  persist.session(); persist.timer();
  closeModal(); go("workout");
}

function finishSession(){
  const s = state.session;
  const totalSets = s.exercises.reduce((a,e) => a + e.sets.length, 0);
  const doneSets  = s.exercises.reduce((a,e) => a + e.sets.filter(x => x.done).length, 0);
  let volume = 0;
  s.exercises.forEach(e => e.sets.forEach(st => {
    if (st.done){ volume += (parseFloat(st.weight) || 0) * (parseFloat(st.reps) || 0); }
  }));

  state.history.push({ 
    id: s.id, date: s.startedAt, templateName: s.templateName, durationMs: timerElapsed(), 
    totalSets, doneSets, volume: Math.round(volume), exercises: s.exercises,
    warmup: s.warmup, cooldown: s.cooldown
  });
  persist.history();

  state.session = null; persist.session();
  state.timer = { running:false, elapsed:0, startedAt:null }; persist.timer();
  restStop(); go("home");
}

document.addEventListener("click", e => {
  if (e.target.id === "modal") { closeModal(); return; }
  if (e.target.id === "focusModal") { closeFocus(); return; }

  const nav = e.target.closest("[data-nav]");
  if (nav){ go(nav.dataset.nav); return; }

  const btn = e.target.closest("[data-act]");
  if (!btn) return;
  const act = btn.dataset.act;

  /* FOCUS MODE */
  if (act === "openFocus") return openFocus(+btn.dataset.ex, +btn.dataset.set);
  if (act === "closeFocus") return closeFocus();
  if (act === "focusStep") return focusStep(btn.dataset.f, parseFloat(btn.dataset.dir));
  if (act === "editSessionEx") return modalExercise(+btn.dataset.ex);
  
  if (act === "startHold") {
    const exIdx = +btn.dataset.ex;
    const setIdx = +btn.dataset.set;
    const ex = state.session.exercises[exIdx];
    const secs = parseFloat(ex.sets[setIdx].reps) || 40;
    state.holdTimer.endsAt = Date.now() + secs * 1000;
    state.holdTimer.total = secs * 1000;
    renderFocusContent();
    return;
  }

  if (act === "stopHold") {
    state.holdTimer.endsAt = null;
    renderFocusContent();
    return;
  }

  if (act === "finishPause") {
    state.focus.resting = false;
    renderFocusContent();
    return;
  }

  if (act === "focusComplete") {
    const exIdx = +btn.dataset.ex;
    const setIdx = +btn.dataset.set;
    const ex = state.session.exercises[exIdx];
    
    ex.sets[setIdx].done = true;
    persist.session();
    
    restStart(ex.rest);
    
    if (setIdx + 1 < ex.sets.length) {
      const prevWeight = ex.sets[setIdx].weight;
      if (!ex.sets[setIdx + 1].weight) {
        ex.sets[setIdx + 1].weight = prevWeight;
        persist.session();
      }
      state.focus = { exIdx, setIdx: setIdx + 1, resting: true };
      renderFocusContent();
    } else {
      closeFocus();
    }
    return;
  }

  if (act === "focusCloseDone") {
    const exIdx = +btn.dataset.ex;
    const setIdx = +btn.dataset.set;
    state.session.exercises[exIdx].sets[setIdx].done = true;
    persist.session();
    restStart(state.session.exercises[exIdx].rest);
    closeFocus();
    return;
  }

  /* sesión */
  if (act === "newSession")   return modalNewSession();
  if (act === "quickStart")   return startSession(btn.dataset.id, Date.now());
  if (act === "resumeSession") return go("workout");
  if (act === "closeModal")   return closeModal();

  if (act === "startSession"){
    const tplId = $("#mTemplate").value;
    const d = $("#mDate").value, h = $("#mTime").value;
    const ts = (d && h) ? new Date(`${d}T${h}`).getTime() : Date.now();
    return startSession(tplId, ts);
  }

  if (act === "finish"){ if (confirm("¿Terminar la sesión y guardarla en el historial?")) finishSession(); return; }
  if (act === "discard"){
    if (confirm("¿Descartar la sesión? Se pierde todo lo registrado.")){
      state.session = null; persist.session();
      state.timer = { running:false, elapsed:0, startedAt:null }; persist.timer();
      restStop(); go("home");
    }
    return;
  }

  /* cronómetro */
  if (act === "timerToggle") return timerToggle();
  if (act === "timerReset"){ if (confirm("¿Reiniciar el cronómetro general a 00:00?")) timerReset(); return; }

  /* descanso */
  if (act === "restGo")   return restStart(parseInt(btn.dataset.secs, 10));
  if (act === "restAdd")  return restAdd(15000);
  if (act === "restStop") return restStop();

  /* ejercicios lista */
  if (act === "toggleSet"){
    const ex = state.session.exercises[+btn.dataset.ex];
    const st = ex.sets[+btn.dataset.set];
    st.done = !st.done;
    persist.session();
    if (st.done) restStart(ex.rest);
    render();
    return;
  }
  if (act === "addSet"){
    const ex = state.session.exercises[+btn.dataset.ex];
    const last = ex.sets[ex.sets.length - 1] || { weight:"", reps:"" };
    ex.sets.push({ done:false, weight:last.weight || "", reps:last.reps || "" });
    persist.session(); render(); return;
  }
  if (act === "delSet"){
    const ex = state.session.exercises[+btn.dataset.ex];
    if (ex.sets.length > 1){ ex.sets.pop(); persist.session(); render(); }
    return;
  }
  if (act === "addExercise") return modalExercise(null);
  if (act === "saveExercise"){
    const idx = btn.dataset.idx;
    const data = { 
      name: $("#eName").value.trim() || "Ejercicio", 
      type: $("#eType").value,
      sets: $("#eSets").value.trim() || "3", 
      reps: $("#eReps").value.trim() || ( $("#eType").value === "time" ? "40" : "8-12"), 
      rest: Math.max(10, parseInt($("#eRest").value, 10) || 90), 
      tempo: $("#eTempo").value.trim(), 
      rir: $("#eRIR").value.trim() 
    };
    
    let numSets = parseInt(data.sets); if (isNaN(numSets)) numSets = 3;
    
    if (idx === ""){
      state.session.exercises.push({ 
        name: data.name, type: data.type, reps: data.reps, rest: data.rest, tempo: data.tempo, rir: data.rir, notes: "", 
        sets: Array.from({ length: numSets }, () => ({ done:false, weight:"", reps:"" })) 
      });
    } else {
      const ex = state.session.exercises[+idx];
      ex.name = data.name; ex.type = data.type; ex.reps = data.reps; ex.rest = data.rest; ex.tempo = data.tempo; ex.rir = data.rir;
      while (ex.sets.length < numSets) ex.sets.push({ done:false, weight:"", reps:"" });
      while (ex.sets.length > numSets) ex.sets.pop();
    }
    persist.session(); closeModal(); render(); return;
  }

  /* plantillas */
  if (act === "newTemplate")   return modalTemplate(null);
  if (act === "editTemplate")  return modalTemplate(btn.dataset.id);
  if (act === "tplAddRow"){
    const list = $("#tplList");
    const i = list.children.length;
    const div = document.createElement("div");
    div.className = "tpl-row"; div.dataset.row = i;
    div.innerHTML = `
      <div class="tpl-row-top">
        <input class="inp" data-f="name" placeholder="Ejercicio" value="">
        <select class="inp" data-f="type" style="padding:8px;">
          <option value="reps">Reps</option>
          <option value="time">Tiempo</option>
        </select>
        <button class="del" data-act="tplDelRow" data-i="${i}">×</button>
      </div>
      <div class="tpl-row-bot">
        <input class="inp" data-f="sets" type="text" placeholder="Series" value="3">
        <input class="inp" data-f="reps" placeholder="Reps/Seg" value="8-12">
        <input class="inp" data-f="tempo" placeholder="Tempo" value="">
        <input class="inp" data-f="rir" placeholder="RIR" value="">
      </div>
      <div class="tpl-row-bot">
        <input class="inp" data-f="rest" type="number" min="10" step="5" placeholder="Descanso (seg)" value="90" style="grid-column: span 4;">
      </div>`;
    list.appendChild(div); return;
  }
  if (act === "tplDelRow"){ const row = btn.closest(".tpl-row"); if (row) row.remove(); return; }
  if (act === "saveTemplate"){
    const name = $("#tName").value.trim();
    const day = $("#tDay").value;
    if (!name){ alert("Poné un nombre a la plantilla."); return; }
    
    const warmup = $("#tWarmup").value.trim();
    const cooldown = $("#tCooldown").value.trim();

    const exercises = [...document.querySelectorAll("#tplList .tpl-row")].map(r => ({
      name: r.querySelector('[data-f="name"]').value.trim() || "Ejercicio",
      type: r.querySelector('[data-f="type"]').value,
      sets: r.querySelector('[data-f="sets"]').value.trim() || "3",
      reps: r.querySelector('[data-f="reps"]').value.trim() || "8-12",
      tempo: r.querySelector('[data-f="tempo"]').value.trim(),
      rir: r.querySelector('[data-f="rir"]').value.trim(),
      rest: Math.max(10, parseInt(r.querySelector('[data-f="rest"]').value, 10) || 90)
    })).filter(e => e.name);
    
    const id = btn.dataset.id;
    if (btn.dataset.new === "1"){ 
      state.templates.push({ id, name, day, warmup, cooldown, exercises }); 
    } else { 
      const t = state.templates.find(x => x.id === id); 
      t.name = name; t.day = day; t.warmup = warmup; t.cooldown = cooldown; t.exercises = exercises; 
    }
    persist.templates(); closeModal(); render(); return;
  }
  if (act === "deleteTemplate"){ if (!confirm("¿Eliminar esta plantilla?")) return; state.templates = state.templates.filter(t => t.id !== btn.dataset.id); persist.templates(); closeModal(); render(); return; }

  /* historial & IA */
  if (act === "copyForAI"){
    const limit = $("#aiRange").value;
    const text = generateAIText(limit);
    navigator.clipboard.writeText(text).then(() => {
      btn.textContent = "✓ ¡Copiado!"; btn.classList.remove("acc");
      setTimeout(() => { btn.textContent = "Copiar reporte"; btn.classList.add("acc"); }, 2000);
    }).catch(err => { alert("Error al copiar. Tu navegador puede requerir HTTPS o permisos."); });
    return;
  }
  if (act === "clearHistory"){ if (confirm("¿Borrar todo el historial?")){ state.history = []; persist.history(); render(); } return; }

  /* perfil */
  if (act === "saveProfile"){
    state.profile = { weight: $("#pWeight").value, height: $("#pHeight").value, age: $("#pAge").value };
    persist.profile(); btn.textContent = "✓ Perfil guardado";
    setTimeout(() => { btn.textContent = "Guardar perfil"; }, 1600); return;
  }

  /* respaldo */
  if (act === "exportData") return exportData();
  if (act === "importData") return triggerImport();
});

$("#view").addEventListener("input", e => {
  const inp = e.target.closest("[data-ex]");
  if (inp && state.session){
    const ex = state.session.exercises[+inp.dataset.ex];
    if (inp.dataset.f === "notes") { if (ex) { ex.notes = inp.value; persist.session(); } return; }
    const st = ex.sets[+inp.dataset.set];
    if (ex && st){ st[inp.dataset.f] = inp.value; persist.session(); }
    return;
  }
  if (e.target.id === "pWeight" || e.target.id === "pHeight"){
    const w = $("#pWeight") ? $("#pWeight").value : "";
    const h = $("#pHeight") ? $("#pHeight").value : "";
    const v = calcIMC(w, h); const num = $("#imcNum"), tag = $("#imcTag"); const info = imcInfo(v);
    if (num){ num.textContent = v ? v.toFixed(1) : "—"; num.style.color = v ? "var(--txt)" : "var(--muted)"; }
    if (tag){ tag.textContent = info.label; tag.className = "imc-tag " + info.cls; }
  }
});

if (state.session) state.screen = "workout";
persist.templates();
render();

let deferredPrompt; const installBtn = document.getElementById("installBtn");
window.addEventListener("beforeinstallprompt", (e) => { e.preventDefault(); deferredPrompt = e; if (installBtn) installBtn.style.display = "block"; });
if (installBtn) { installBtn.addEventListener("click", async () => { if (!deferredPrompt) return; deferredPrompt.prompt(); const { outcome } = await deferredPrompt.userChoice; if (outcome === "accepted") installBtn.style.display = "none"; deferredPrompt = null; }); }
if ("serviceWorker" in navigator) { window.addEventListener("load", () => { navigator.serviceWorker.register("./sw.js").catch(() => {}); }); }
</script>
</body>
</html>
