<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>발판 퍼즐 옵티마이저</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@400;500;600;700&family=JetBrains+Mono:wght@400;500;700&display=swap" rel="stylesheet">
<style>
  :root{
    --ink:#0d0f15; --panel:#161a23; --panel2:#1d2230; --line:#2a3043;
    --cell:#222838; --cell-hi:#2c3346; --text:#e9ecf4; --muted:#828aa0;
    --accent:#39e3c4; --accent-dim:#16524a; --arrow:#6f78ff;
    --p5:#f43f3f; --p3:#ff9a2e; --p1:#ffd83d;
    --radius:10px;
  }
  *{box-sizing:border-box}
  html,body{margin:0}
  body{
    background:
      radial-gradient(1200px 600px at 80% -10%, #15243a 0%, transparent 60%),
      radial-gradient(900px 500px at -10% 110%, #1a2433 0%, transparent 55%),
      var(--ink);
    color:var(--text); font-family:"Space Grotesk",system-ui,sans-serif;
    min-height:100vh; padding:clamp(16px,3vw,40px);
    -webkit-font-smoothing:antialiased;
  }
  .wrap{max-width:1120px; margin:0 auto}
  header{margin-bottom:26px}
  .eyebrow{
    font-family:"JetBrains Mono",monospace; font-size:11px; letter-spacing:.32em;
    text-transform:uppercase; color:var(--accent); margin:0 0 8px;
  }
  h1{
    font-size:clamp(28px,4vw,46px); font-weight:700; margin:0; line-height:1.02;
    letter-spacing:-.02em;
  }
  h1 .dim{color:var(--muted); font-weight:500}
  .sub{color:var(--muted); margin:10px 0 0; max-width:60ch; font-size:15px}

  .layout{display:grid; grid-template-columns:minmax(0,1fr) minmax(0,1.05fr); gap:26px; margin-top:28px}
  @media(max-width:880px){.layout{grid-template-columns:1fr}}

  .card{background:linear-gradient(180deg,var(--panel),#13161f); border:1px solid var(--line);
    border-radius:16px; padding:20px}
  .card h2{font-size:13px; font-weight:600; letter-spacing:.14em; text-transform:uppercase;
    color:var(--muted); margin:0 0 16px; display:flex; align-items:center; gap:10px}
  .card h2 .num{font-family:"JetBrains Mono",monospace; color:var(--accent); font-size:12px}

  /* ---- board ---- */
  .boardbox{position:relative; aspect-ratio:1/1; width:100%}
  .grid{position:absolute; inset:0; display:grid; grid-template-columns:repeat(8,1fr);
    grid-template-rows:repeat(8,1fr); gap:4px}
  .cell{position:relative; background:var(--cell); border-radius:7px; display:flex;
    align-items:center; justify-content:center; cursor:pointer; transition:background .12s, transform .06s;
    font-family:"JetBrains Mono",monospace; user-select:none; overflow:hidden}
  .cell:hover{background:var(--cell-hi)}
  .cell:active{transform:scale(.96)}
  .cell .arrow{color:var(--arrow); font-size:clamp(15px,3.4vw,26px); font-weight:700; opacity:.9}
  .cell.wall{background:#0c0e14; cursor:not-allowed; color:#3a4258}
  .cell.wall:hover{background:#0c0e14}
  .cell.reset{color:#4d5570}
  .cell.reset .glyph{font-size:clamp(13px,3vw,22px)}
  .cell.start{background:#14302b; color:var(--accent); font-weight:700; font-size:clamp(14px,3vw,22px)}
  .cell .under{position:absolute; top:3px; left:5px; font-size:10px; color:rgba(255,255,255,.45); font-weight:700}
  .cell.score{color:#15171d}
  .cell.score .pts{font-size:clamp(16px,3.8vw,30px); font-weight:700; font-family:"Space Grotesk"}
  .cell.p5{background:var(--p5); color:#fff} .cell.p5 .pts{color:#fff}
  .cell.p3{background:var(--p3)} .cell.p1{background:var(--p1)}
  .cell.p3 .under,.cell.p1 .under{color:rgba(0,0,0,.5)}
  .coord{position:absolute; font-family:"JetBrains Mono",monospace; font-size:10px; color:var(--muted)}

  .route{position:absolute; inset:0; pointer-events:none; overflow:visible}

  /* ---- palette ---- */
  .palette{display:flex; gap:8px; flex-wrap:wrap; margin-bottom:14px}
  .tool{display:flex; align-items:center; gap:8px; padding:10px 14px; border-radius:10px;
    border:1.5px solid var(--line); background:var(--panel2); color:var(--text); cursor:pointer;
    font-family:"Space Grotesk"; font-size:14px; font-weight:600; transition:.14s}
  .tool .swatch{width:16px; height:16px; border-radius:4px}
  .tool.t5 .swatch{background:var(--p5)} .tool.t3 .swatch{background:var(--p3)} .tool.t1 .swatch{background:var(--p1)}
  .tool.erase .swatch{background:repeating-linear-gradient(45deg,#3a4258,#3a4258 3px,#222838 3px,#222838 6px)}
  .tool:hover{border-color:#3c4763}
  .tool.active{border-color:var(--accent); box-shadow:0 0 0 1px var(--accent), 0 0 22px -8px var(--accent)}
  .hint{font-size:13px; color:var(--muted); margin:0 0 18px; line-height:1.5}
  .hint b{color:var(--text); font-weight:600}

  .actions{display:flex; gap:10px; margin-bottom:8px}
  .btn{padding:9px 14px; border-radius:9px; border:1px solid var(--line); background:transparent;
    color:var(--muted); cursor:pointer; font-family:"Space Grotesk"; font-weight:600; font-size:13px; transition:.14s}
  .btn:hover{color:var(--text); border-color:#3c4763}

  /* ---- results ---- */
  .summary{display:flex; gap:18px; flex-wrap:wrap; margin-bottom:16px; padding:14px 16px;
    background:var(--panel2); border:1px solid var(--line); border-radius:12px}
  .stat .label{font-family:"JetBrains Mono",monospace; font-size:10px; letter-spacing:.18em;
    text-transform:uppercase; color:var(--muted)}
  .stat .val{font-size:24px; font-weight:700; margin-top:2px; font-variant-numeric:tabular-nums}
  .stat .val .u{font-size:13px; color:var(--muted); font-weight:500}
  .stat.peak .val{color:var(--accent)}

  table{width:100%; border-collapse:collapse; font-variant-numeric:tabular-nums}
  thead th{font-family:"JetBrains Mono",monospace; font-size:10px; letter-spacing:.12em;
    text-transform:uppercase; color:var(--muted); text-align:right; padding:0 10px 10px; font-weight:500}
  thead th:first-child,thead th.l{text-align:left}
  tbody td{padding:12px 10px; border-top:1px solid var(--line); text-align:right; font-size:15px}
  tbody td.l{text-align:left}
  tbody tr{cursor:pointer; transition:background .12s}
  tbody tr:hover{background:rgba(57,227,196,.06)}
  tbody tr.active{background:rgba(57,227,196,.10)}
  tbody tr.active td:first-child{box-shadow:inset 3px 0 0 var(--accent)}
  .kcell{font-family:"JetBrains Mono",monospace; font-weight:700; font-size:16px}
  .moves{display:flex; gap:7px; flex-wrap:wrap; justify-content:flex-start; align-items:center}
  .mg{display:flex; gap:3px; padding:4px 7px; background:var(--panel2); border:1px solid var(--line);
    border-radius:7px; font-family:"JetBrains Mono",monospace; font-size:14px; line-height:1}
  .mg .mv{color:var(--arrow); font-weight:700}
  .mg .mv.wait{color:var(--muted)}
  .gain{color:var(--accent); font-weight:600}
  .rate-best{color:var(--accent); font-weight:700}
  .empty{color:var(--muted); text-align:center; padding:40px 0; font-size:15px}
  .note{font-size:12.5px; color:var(--muted); margin:14px 2px 0; line-height:1.55}
  .legend{display:flex; gap:16px; flex-wrap:wrap; margin-top:14px; font-size:12px; color:var(--muted);
    font-family:"JetBrains Mono",monospace}
  .legend span{display:inline-flex; align-items:center; gap:6px}
  .legend i{font-style:normal; color:var(--arrow); font-weight:700}
</style>
</head>
<body>
<div class="wrap">
  <header>
    <p class="eyebrow">conveyor puzzle solver</p>
    <h1>발판 퍼즐 <span class="dim">옵티마이저</span></h1>
    <p class="sub">보드에 점수 타일(5·3·1)을 놓으면 행동 단위(7이동)당 최적 경로를 즉시 계산합니다. 어느 행동에서 멈추고 보드를 버릴지 판단하세요.</p>
  </header>

  <div class="layout">
    <!-- LEFT: board -->
    <section class="card">
      <h2><span class="num">A</span> 게임보드</h2>
      <div class="palette" id="palette">
        <button class="tool t5" data-tool="5"><span class="swatch"></span>5점</button>
        <button class="tool t3" data-tool="3"><span class="swatch"></span>3점</button>
        <button class="tool t1" data-tool="1"><span class="swatch"></span>1점</button>
        <button class="tool erase" data-tool="erase"><span class="swatch"></span>지우개</button>
      </div>
      <p class="hint">팔레트에서 점수를 고르고 칸을 클릭해 타일을 놓습니다. 같은 칸을 다시 누르면 제거돼요. <b>벽(X)</b>에는 놓을 수 없습니다.</p>
      <div class="boardbox">
        <div class="grid" id="grid"></div>
        <svg class="route" id="route" viewBox="0 0 800 800" preserveAspectRatio="none"></svg>
      </div>
      <div class="actions">
        <button class="btn" id="clearBtn">전체 지우기</button>
        <button class="btn" id="exampleBtn">예시 배치</button>
      </div>
      <div class="legend">
        <span><i>↑↓←→</i> 이동발판</span>
        <span><i>↺</i> 리셋타일</span>
        <span><i style="color:var(--accent)">S</i> 시작</span>
        <span><i style="color:#3a4258">✕</i> 이동불가</span>
      </div>
    </section>

    <!-- RIGHT: results -->
    <section class="card">
      <h2><span class="num">B</span> 최적 행동 계획</h2>
      <div id="results"></div>
    </section>
  </div>
</div>

<script>
// ============================ 고정 게임판 ============================
const BOARD = [
  "XO.....X",
  ".v<<<<<.",
  ".vOOOO^.",
  ".>>>>>^.",
  ".v<<<<<.",
  ".vOOOO^.",
  ".>>>>>^.",
  "S......X",
];
const H=8, W=8;
const DIRS={'^':[-1,0],'v':[1,0],'<':[0,-1],'>':[0,1]};
const CMDS={'상':[-1,0],'하':[1,0],'좌':[0,-1],'우':[0,1],'대기':[0,0]};
const CMD_LIST=['상','하','좌','우','대기'];
const GLYPH={'상':'↑','하':'↓','좌':'←','우':'→','대기':'·'};
let START=[7,0];
for(let r=0;r<H;r++)for(let c=0;c<W;c++)if(BOARD[r][c]==='S')START=[r,c];

// score tiles state: Map key(r*8+c) -> points
let scoreMap = new Map();
let tileIndex = new Map();   // key -> bit index
let tileList = [];           // [{r,c,pts}]
let initMask = 0;

function rebuildIndex(){
  tileList=[]; tileIndex=new Map();
  for(const [key,pts] of scoreMap){ tileIndex.set(key, tileList.length); tileList.push({key,pts}); }
  initMask = tileIndex.has(START[0]*8+START[1]) ? (1<<tileIndex.get(START[0]*8+START[1])) : 0;
}
const passable=(r,c)=> r>=0&&r<H&&c>=0&&c<W&&BOARD[r][c]!=='X';

// ============================ 시뮬레이션 ============================
function step(pos, cmd){
  const [r,c]=pos, [dr,dc]=CMDS[cmd];
  if(dr===0&&dc===0) return {pos, got:[], reset:false, resetFrom:null};
  let nr=r+dr, nc=c+dc;
  if(!passable(nr,nc)) return {pos, got:[], reset:false, resetFrom:null};
  const got=[];
  let k=nr*8+nc;
  if(tileIndex.has(k)) got.push(tileIndex.get(k));
  let tile=BOARD[nr][nc];
  if(DIRS[tile]){                       // 진입 칸이 발판 → 1회 발동
    const [ar,ac]=DIRS[tile], pr=nr+ar, pc=nc+ac;
    if(passable(pr,pc)){ nr=pr; nc=pc; k=nr*8+nc;
      if(tileIndex.has(k)) got.push(tileIndex.get(k)); tile=BOARD[nr][nc]; }
  }
  let reset=false, resetFrom=null;
  if(tile==='O'){ reset=true; resetFrom=[nr,nc]; nr=START[0]; nc=START[1]; }  // 점수 먹고 리셋
  return {pos:[nr,nc], got, reset, resetFrom};
}

// ============================ BFS + 효율 곡선 ============================
const sk=(pos,mask)=> pos[0]+','+pos[1]+','+mask;
function scoreOf(mask){ let s=0; for(const t of tileList){ if(mask & (1<<tileIndex.get(t.key))) s+=t.pts; } return s; }

function bfsAll(){
  const start=sk(START,initMask);
  const dist=new Map([[start,0]]);
  const parent=new Map([[start,null]]);
  const q=[[START,initMask]]; let head=0;
  while(head<q.length){
    const [pos,mask]=q[head++]; const d=dist.get(sk(pos,mask));
    for(const cmd of CMD_LIST){
      const {pos:np,got}=step(pos,cmd);
      let nm=mask; for(const i of got) nm|=(1<<i);
      const nk=sk(np,nm);
      if(!dist.has(nk)){ dist.set(nk,d+1); parent.set(nk,[sk(pos,mask),cmd]); q.push([np,nm]); }
    }
    if(q.length>4000000) break; // 안전장치
  }
  return {dist,parent};
}
function reconstruct(parent,key){ const out=[]; let s=key;
  while(parent.get(s)){ const [ps,cmd]=parent.get(s); out.push(cmd); s=ps; } return out.reverse(); }

function solve(){
  rebuildIndex();
  if(tileList.length===0) return {rows:[], full:0, init:0, reachAll:true};
  const {dist,parent}=bfsAll();
  const bestForMask=new Map(); let maxMoves=0;
  for(const [key,d] of dist){
    const mask=Number(key.slice(key.lastIndexOf(',')+1));
    if(d>maxMoves)maxMoves=d;
    const cur=bestForMask.get(mask);
    if(!cur||d<cur.d) bestForMask.set(mask,{d,key});
  }
  const full=tileList.reduce((a,t)=>a+t.pts,0);
  const maxActions=Math.max(1,Math.ceil(maxMoves/7));
  const rows=[]; let prev=-1, reachedScore=scoreOf(initMask);
  for(let k=1;k<=maxActions;k++){
    const budget=k*7; let best=null;
    for(const [mask,info] of bestForMask){
      if(info.d<=budget){ const s=scoreOf(mask);
        if(!best||s>best.s||(s===best.s&&info.d<best.d)) best={s,d:info.d,key:info.key}; }
    }
    if(!best||best.s===prev) continue;
    prev=best.s; reachedScore=best.s;
    rows.push({k, score:best.s, moves:best.d, path:reconstruct(parent,best.key)});
    if(best.s===full) break;
  }
  return {rows, full, init:scoreOf(initMask), reachAll:reachedScore===full};
}

// 경로 → 보드 위 선분들 (리셋 시 펜 업)
function routeSegments(path){
  let pos=START.slice(); const segs=[[pos.slice()]];
  for(const cmd of path){
    const {pos:np,reset,resetFrom}=step(pos,cmd);
    if(reset){ segs[segs.length-1].push(resetFrom); segs.push([np.slice()]); }
    else if(np[0]!==pos[0]||np[1]!==pos[1]){ segs[segs.length-1].push(np.slice()); }
    pos=np;
  }
  return segs.filter(s=>s.length>1);
}

// ============================ 렌더링 ============================
const grid=document.getElementById('grid');
const routeSvg=document.getElementById('route');
let tool='5', activeRow=-1, lastRows=[];

function renderBoard(){
  grid.innerHTML='';
  for(let r=0;r<H;r++)for(let c=0;c<W;c++){
    const key=r*8+c, t=BOARD[r][c];
    const el=document.createElement('div'); el.className='cell'; el.dataset.key=key;
    if(t==='X'){ el.classList.add('wall'); el.innerHTML='✕'; }
    else if(t==='S'){ el.classList.add('start'); el.textContent='S'; }
    else if(t==='O'){ el.classList.add('reset'); el.innerHTML='<span class="glyph">↺</span>'; }
    else if(DIRS[t]){ el.innerHTML='<span class="arrow">'+({'^':'↑','v':'↓','<':'←','>':'→'})[t]+'</span>'; }
    if(scoreMap.has(key)){
      const p=scoreMap.get(key);
      el.classList.add('score','p'+p);
      let under='';
      if(DIRS[t]) under=({'^':'↑','v':'↓','<':'←','>':'→'})[t];
      else if(t==='O') under='↺';
      el.innerHTML='<span class="pts">'+p+'</span>'+(under?'<span class="under">'+under+'</span>':'');
    }
    grid.appendChild(el);
  }
}

function cellCenter(r,c){ return [c*100+50, r*100+50]; }
function drawRoute(path){
  routeSvg.innerHTML='';
  if(!path||!path.length) return;
  const segs=routeSegments(path);
  const ns='http://www.w3.org/2000/svg';
  segs.forEach(seg=>{
    const pts=seg.map(([r,c])=>cellCenter(r,c).join(',')).join(' ');
    const glow=document.createElementNS(ns,'polyline');
    glow.setAttribute('points',pts); glow.setAttribute('fill','none');
    glow.setAttribute('stroke','var(--accent)'); glow.setAttribute('stroke-width','11');
    glow.setAttribute('stroke-linecap','round'); glow.setAttribute('stroke-linejoin','round');
    glow.setAttribute('opacity','.18'); routeSvg.appendChild(glow);
    const line=document.createElementNS(ns,'polyline');
    line.setAttribute('points',pts); line.setAttribute('fill','none');
    line.setAttribute('stroke','var(--accent)'); line.setAttribute('stroke-width','3.5');
    line.setAttribute('stroke-linecap','round'); line.setAttribute('stroke-linejoin','round');
    line.setAttribute('stroke-dasharray','1 14'); routeSvg.appendChild(line);
  });
  // 시작점 마커
  const [sx,sy]=cellCenter(START[0],START[1]);
  const dot=document.createElementNS(ns,'circle');
  dot.setAttribute('cx',sx);dot.setAttribute('cy',sy);dot.setAttribute('r','7');
  dot.setAttribute('fill','var(--accent)'); routeSvg.appendChild(dot);
}

function fmtRate(x){ const v=Math.round(x*10)/10; return Number.isInteger(v)?String(v):v.toFixed(1); }

function movesHTML(path){
  let html='<div class="moves">';
  for(let i=0;i<path.length;i+=7){
    html+='<span class="mg">';
    for(const cmd of path.slice(i,i+7)){
      html+='<span class="mv'+(cmd==='대기'?' wait':'')+'">'+GLYPH[cmd]+'</span>';
    }
    html+='</span>';
  }
  return html+'</div>';
}

function renderResults(){
  const res=document.getElementById('results');
  const {rows,full,init,reachAll}=solve();
  lastRows=rows;
  if(rows.length===0){
    res.innerHTML='<div class="empty">보드에 점수 타일을 놓으면<br>최적 계획이 여기 표시됩니다.</div>';
    drawRoute(null); return;
  }
  // 최고 효율(점수/행동) 행
  let bestIdx=0, bestRate=-1;
  rows.forEach((r,i)=>{ const rate=r.score/r.k; if(rate>bestRate){bestRate=rate;bestIdx=i;} });
  if(activeRow<0||activeRow>=rows.length) activeRow=bestIdx;

  let html='<div class="summary">';
  html+='<div class="stat"><div class="label">총 배치 점수</div><div class="val">'+full+'<span class="u"> 점</span></div></div>';
  html+='<div class="stat peak"><div class="label">최고 효율</div><div class="val">'+rows[bestIdx].k+'<span class="u"> 행동 · </span>'+fmtRate(bestRate)+'<span class="u">/행동</span></div></div>';
  html+='</div>';

  html+='<table><thead><tr>'
      +'<th class="l">행동</th><th class="l">이동</th><th>획득점수</th><th>누적점수</th><th>행동당점수</th>'
      +'</tr></thead><tbody>';
  let prev=init;
  rows.forEach((r,i)=>{
    const gain=r.score-prev; prev=r.score;
    const rate=fmtRate(r.score/r.k);
    const isBest=i===bestIdx;
    html+='<tr data-i="'+i+'"'+(i===activeRow?' class="active"':'')+'>'
        +'<td class="l kcell">'+r.k+'</td>'
        +'<td class="l">'+movesHTML(r.path)+'</td>'
        +'<td class="gain">+'+gain+'</td>'
        +'<td>'+r.score+'</td>'
        +'<td class="'+(isBest?'rate-best':'')+'">'+rate+'</td>'
        +'</tr>';
  });
  html+='</tbody></table>';

  if(!reachAll) html+='<p class="note">⚠ 일부 타일은 현재 발판 구조상 도달할 수 없어 표의 최대 누적점수가 총점보다 낮습니다.</p>';
  html+='<p class="note">각 행은 <b style="color:var(--text)">“그 행동 수에서 멈출 때”의 독립 최적 경로</b>입니다(다음 행이 윗 행을 잇는 게 아님). 행에 마우스를 올리면 보드에 경로가 표시됩니다. 부족한 칸은 <span style="color:var(--muted)">·</span>(대기)로 채웁니다.</p>';
  res.innerHTML=html;

  res.querySelectorAll('tbody tr').forEach(tr=>{
    tr.addEventListener('mouseenter',()=>drawRoute(rows[+tr.dataset.i].path));
    tr.addEventListener('mouseleave',()=>drawRoute(rows[activeRow].path));
    tr.addEventListener('click',()=>{ activeRow=+tr.dataset.i;
      res.querySelectorAll('tbody tr').forEach(x=>x.classList.toggle('active',+x.dataset.i===activeRow));
      drawRoute(rows[activeRow].path); });
  });
  drawRoute(rows[activeRow].path);
}

// ============================ 이벤트 ============================
document.getElementById('palette').addEventListener('click',e=>{
  const b=e.target.closest('.tool'); if(!b) return;
  tool=b.dataset.tool;
  document.querySelectorAll('.tool').forEach(t=>t.classList.toggle('active',t===b));
});
grid.addEventListener('click',e=>{
  const cell=e.target.closest('.cell'); if(!cell) return;
  const key=+cell.dataset.key, r=Math.floor(key/8), c=key%8;
  if(BOARD[r][c]==='X') return;
  if(tool==='erase'){ scoreMap.delete(key); }
  else { const p=+tool; if(scoreMap.get(key)===p) scoreMap.delete(key); else scoreMap.set(key,p); }
  activeRow=-1; renderBoard(); renderResults();
});
document.getElementById('clearBtn').addEventListener('click',()=>{
  scoreMap.clear(); activeRow=-1; renderBoard(); renderResults();
});
function loadExample(){
  scoreMap=new Map([[0*8+3,5],[1*8+2,3],[1*8+7,3],[4*8+1,1],[5*8+5,1]]);
  activeRow=-1; renderBoard(); renderResults();
}
document.getElementById('exampleBtn').addEventListener('click',loadExample);
document.querySelector('.tool.t5').classList.add('active');

// init
loadExample();
</script>
</body>
</html>
