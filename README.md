<!doctype html>
<html lang="bn">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="theme-color" content="#081321">
<title>TR9 SNIPER SHOT | Forex Live Scanner</title>
<style>
:root{color-scheme:dark;--bg:#081321;--panel:#101f32;--panel2:#0b1929;--line:#263b55;--text:#edf5ff;--muted:#9db0c8;--green:#37d6a0;--red:#ff7187;--amber:#ffc96b;--blue:#77b7ff}
*{box-sizing:border-box}body{margin:0;background:radial-gradient(ellipse at 20% -10%,#183451 0,transparent 45%),var(--bg);color:var(--text);font:15px system-ui,-apple-system,Segoe UI,Arial,sans-serif}
main{width:min(1120px,100%);margin:auto;padding:20px}
header{display:flex;justify-content:space-between;align-items:center;gap:12px;flex-wrap:wrap;padding:10px 0 20px}
.brand{display:flex;align-items:center;gap:12px}.logo{width:45px;height:45px;border-radius:13px;display:grid;place-items:center;background:linear-gradient(145deg,#1c805f,#173d5e);font-size:23px}
h1{font-size:21px;letter-spacing:.5px;margin:0}.sub{color:var(--muted);font-size:12px;margin-top:3px}
.pill{border:1px solid #276a59;color:#7cf0c3;border-radius:30px;padding:7px 11px;font-size:11px;font-weight:750;letter-spacing:.5px}
.hero{background:linear-gradient(110deg,#102c40,#11233a 65%,#17253d);border:1px solid #29445f;border-radius:18px;padding:20px;margin-bottom:14px}
.hero h2{font-size:23px;margin:0 0 6px}.hero p{margin:0;color:#b5c8dd;font-size:13px;line-height:1.6}
.stats{display:grid;grid-template-columns:repeat(4,1fr);gap:10px;margin:14px 0}
.card,.panel{background:var(--panel);border:1px solid var(--line);border-radius:15px;padding:15px}
.statlabel{font-size:12px;color:var(--muted)}.statvalue{font-size:23px;font-weight:800;margin-top:5px}
.panel{margin:14px 0}.panelhead{display:flex;justify-content:space-between;align-items:center;gap:10px;flex-wrap:wrap;margin-bottom:13px}
h3{font-size:16px;margin:0}.muted{color:var(--muted)}.small{font-size:12px}
.controls{display:flex;gap:8px;flex-wrap:wrap;align-items:center}
button,input,select{font:inherit;border-radius:9px;border:1px solid #38516e;background:#0a1929;color:var(--text);padding:10px 12px}
button{cursor:pointer;background:#1a3856;font-weight:700}button.primary{background:#137b60;border-color:#239879}button:disabled{opacity:.5;cursor:wait}
input{min-width:180px;flex:1}select{min-width:100px}
button:hover{filter:brightness(1.15)}
.pairchips{display:flex;gap:7px;flex-wrap:wrap;margin-top:12px}.chip{font-size:12px;color:#c9d9eb;border:1px solid #354b65;border-radius:30px;padding:5px 9px;background:#0b1b2d}
.tablewrap{overflow:auto}table{width:100%;border-collapse:collapse;min-width:650px}th,td{text-align:left;padding:12px 9px;border-bottom:1px solid var(--line);font-size:13px}th{color:var(--muted);font-size:11px;letter-spacing:.5px}
.call{color:var(--green);font-weight:800}.put{color:var(--red);font-weight:800}.wait{color:var(--amber);font-weight:800}
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(175px,1fr));gap:9px}.signal{background:var(--panel2);border:1px solid var(--line);border-radius:12px;padding:12px}.signal .pair{font-size:12px;color:var(--muted)}.signal strong{display:block;font-size:16px;margin:6px 0}
.status{font-size:12px;color:var(--muted);margin-top:10px;line-height:1.5}
.notice{border:1px solid #594c2b;background:#2b2518;color:#e9d8ad;padding:13px;border-radius:12px;font-size:12px;line-height:1.6;margin:14px 0}
footer{padding:14px 2px;color:var(--muted);font-size:11px;line-height:1.6}
@media(max-width:700px){main{padding:13px}.stats{grid-template-columns:repeat(2,1fr)}h1{font-size:18px}.hero h2{font-size:20px}}
</style>
</head>
<body>
<main>
<header>
 <div class="brand"><div class="logo">🎯</div><div><h1>TR9 SNIPER SHOT</h1><div class="sub">REAL FOREX MARKET SCANNER · M1</div></div></div>
 <span class="pill">REAL MARKET ONLY · OTC OFF</span>
</header>

<section class="hero">
 <h2>Forex Live Dashboard</h2>
 <p>এক জায়গায় M1 candle data, technical bias এবং সম্ভাব্য পরবর্তী candle setup দেখুন। এটি একটি analysis dashboard—কোনো trade execution বা guaranteed signal নয়।</p>
 <div class="pairchips"><span class="chip">LIVE DATA</span><span class="chip">M1 TIMEFRAME</span><span class="chip">LIVE + FUTURE BIAS</span><span class="chip">CALL / PUT / WAIT</span></div>
</section>

<section class="stats">
 <div class="card"><div class="statlabel">Selected pairs</div><div class="statvalue" id="pairCount">2</div></div>
 <div class="card"><div class="statlabel">Data connected</div><div class="statvalue" id="connected">0</div></div>
 <div class="card"><div class="statlabel">Last refresh</div><div class="statvalue" style="font-size:16px" id="lastRefresh">—</div></div>
 <div class="card"><div class="statlabel">Refresh interval</div><div class="statvalue">20 sec</div></div>
</section>

<section class="panel">
 <div class="panelhead"><h3>⚙️ Scanner Settings</h3><span class="small muted" id="feedStatus">Not connected yet</span></div>
 <div class="controls">
  <input id="pairInput" value="EURUSD,USDJPY" aria-label="Currency pairs" placeholder="EURUSD,USDJPY,GBPUSD">
  <button class="primary" id="apply">Apply pairs</button>
  <button id="refresh">↻ Refresh</button>
  <button id="toggle">Auto: ON</button>
 </div>
 <div class="status">কমা দিয়ে Pair লিখুন। উদাহরণ: EURUSD, USDJPY, GBPUSD, AUDUSD। API-তে যে Pair পাওয়া যাবে শুধু সেটিই দেখাবে।</div>
</section>

<section class="panel">
 <div class="panelhead"><h3>📡 Live + Future Analysis</h3><span class="small muted">Based on closed M1 candles</span></div>
 <div class="grid" id="signals"><div class="muted small">Refresh চাপুন অথবা ডেটা আসা পর্যন্ত অপেক্ষা করুন।</div></div>
</section>

<section class="panel">
 <div class="panelhead"><h3>📊 Market Scanner</h3><span class="small muted">M1 OHLC</span></div>
 <div class="tablewrap"><table><thead><tr><th>PAIR</th><th>LAST PRICE</th><th>LAST CANDLE</th><th>LIVE BIAS</th><th>FUTURE BIAS</th></tr></thead><tbody id="rows"><tr><td colspan="5" class="muted">No data loaded</td></tr></tbody></table></div>
 <div class="status" id="errors"></div>
</section>

<section class="panel">
 <h3>🕯️ Latest EURUSD candles</h3>
 <div class="tablewrap"><table><thead><tr><th>TIME (UTC)</th><th>OPEN</th><th>HIGH</th><th>LOW</th><th>CLOSE</th><th>STATUS</th></tr></thead><tbody id="candles"><tr><td colspan="6" class="muted">Waiting for EURUSD data</td></tr></tbody></table></div>
</section>

<div class="notice"><b>ঝুঁকি সতর্কতা:</b> CALL/PUT/WAIT হলো সাধারণ EMA ও RSI-ভিত্তিক পরীক্ষামূলক market bias; এটি নিশ্চিত ভবিষ্যদ্বাণী নয়। “Future” মানে পরবর্তী candle-এর সম্ভাব্য দিক, নিশ্চিত entry নয়। Forex feed ও broker-এর quote/spread আলাদা হতে পারে। API বা browser CORS সীমাবদ্ধতায় data না এলে hosting-এর backend proxy প্রয়োজন হতে পারে।</div>
<footer>TR9 SNIPER SHOT · Data endpoint: Biquote public OHLC API · No broker login, no auto-trading, no Telegram integration in this standalone page.</footer>
</main>
<script>
const API='https://api.biquote.io/api';
let pairs=['EURUSD','USDJPY'], auto=true, timer=null, cache={};
const $=id=>document.getElementById(id);
function ema(a,n){const k=2/(n+1);let v=a[0];for(let i=1;i<a.length;i++)v=a[i]*k+v*(1-k);return v}
function rsi(a,n=14){if(a.length<n+1)return 50;let up=0,down=0;for(let i=a.length-n;i<a.length;i++){const d=a[i]-a[i-1];if(d>0)up+=d;else down-=d}if(!down)return 100;return 100-100/(1+up/down)}
function bias(bars){
 const closed=bars.filter(b=>!b.isOpen).slice().reverse();
 if(closed.length<25)return {live:'WAIT',future:'WAIT',detail:'Need 25+ closed candles'};
 const c=closed.map(b=>Number(b.close)), last=closed.at(-1), e9=ema(c.slice(-30),9),e21=ema(c.slice(-50),21),rv=rsi(c);
 const score=(e9>e21?1:e9<e21?-1:0)+(rv>=55?1:rv<=45?-1:0)+(last.close>last.open?1:last.close<last.open?-1:0);
 return {live:score>=2?'CALL':score<=-2?'PUT':'WAIT',future:e9>e21&&rv>50?'CALL':e9<e21&&rv<50?'PUT':'WAIT',detail:`EMA9/21 · RSI ${rv.toFixed(1)}`};
}
function cls(x){return x==='CALL'?'call':x==='PUT'?'put':'wait'}
async function getPair(pair){
 const res=await fetch(`${API}/${encodeURIComponent(pair)}/ohlc?interval=1m&limit=40`,{cache:'no-store'});
 if(!res.ok)throw new Error(`HTTP ${res.status}`);
 const json=await res.json();if(!Array.isArray(json.bars))throw new Error('Unexpected API response');
 return json;
}
function fmt(n,p){return Number(n).toFixed(p)}
async function refresh(){
 $('refresh').disabled=true;$('feedStatus').textContent='Fetching live candles…';
 const settled=await Promise.allSettled(pairs.map(getPair)), good=[],bad=[];
 settled.forEach((x,i)=>{if(x.status==='fulfilled'){cache[pairs[i]]=x.value;good.push([pairs[i],x.value])}else bad.push(`${pairs[i]}: ${x.reason.message}`)});
 $('connected').textContent=good.length;$('pairCount').textContent=pairs.length;$('lastRefresh').textContent=new Date().toLocaleTimeString();
 $('feedStatus').textContent=good.length?`Connected: ${good.length}/${pairs.length}`:'Feed unavailable';
 $('rows').innerHTML=good.length?good.map(([p,d])=>{const b=d.bars||[],last=b[0],a=bias(b),price=last?fmt(last.close,p.endsWith('JPY')?3:5):'—';return `<tr><td><b>${p}</b></td><td>${price}</td><td>${last?.isOpen?'OPEN':'CLOSED'}</td><td class="${cls(a.live)}">${a.live}</td><td class="${cls(a.future)}">${a.future}</td></tr>`}).join(''):'<tr><td colspan="5" class="muted">কোনো Pair-এর data পাওয়া যায়নি। API/CORS বা Pair support পরীক্ষা করুন।</td></tr>';
 $('signals').innerHTML=good.length?good.map(([p,d])=>{const a=bias(d.bars||[]);return `<div class="signal"><div class="pair">${p}</div><strong class="${cls(a.live)}">LIVE: ${a.live}</strong><div class="${cls(a.future)}">FUTURE: ${a.future}</div><div class="status">${a.detail}</div></div>`}).join(''):'<div class="muted small">No signals available</div>';
 $('errors').textContent=bad.length?'Could not load: '+bad.join(' · '):'All selected pairs loaded successfully.';
 const eur=cache.EURUSD?.bars||[];
 $('candles').innerHTML=eur.length?eur.slice(0,6).map(b=>`<tr><td>${new Date(b.openTime).toLocaleTimeString('en-GB',{timeZone:'UTC'})} UTC</td><td>${fmt(b.open,5)}</td><td>${fmt(b.high,5)}</td><td>${fmt(b.low,5)}</td><td>${fmt(b.close,5)}</td><td>${b.isOpen?'OPEN':'CLOSED'}</td></tr>`).join(''):'<tr><td colspan="6" class="muted">EURUSD not loaded</td></tr>';
 $('refresh').disabled=false;
}
function schedule(){if(timer)clearInterval(timer);timer=auto?setInterval(refresh,20000):null;$('toggle').textContent='Auto: '+(auto?'ON':'OFF')}
$('refresh').addEventListener('click',refresh);
$('toggle').addEventListener('click',()=>{auto=!auto;schedule()});
$('apply').addEventListener('click',()=>{const list=$('pairInput').value.toUpperCase().split(',').map(x=>x.trim()).filter(x=>/^[A-Z]{6}$/.test(x));if(!list.length){$('feedStatus').textContent='Valid pair লিখুন, যেমন EURUSD';return}pairs=[...new Set(list)].slice(0,30);refresh()});
schedule();refresh();
</script>
</body>
</html>
