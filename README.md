# BG-Dynasty-LG-History
(<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width, initial-scale=1" />
<title>Dynasty History — League Record Book</title>
<link rel="preconnect" href="https://fonts.googleapis.com" />
<link href="https://fonts.googleapis.com/css2?family=Oswald:wght@400;500;600;700&family=Inter:wght@400;500;600&display=swap" rel="stylesheet" />
<style>
  :root{
    --bg:#0E131C; --panel:#161D29; --panel2:#1C2533; --border:#2A3444; --borderLt:#3A475C;
    --text:#E7ECF3; --muted:#8A98AC; --faint:#5C6B80; --gold:#E6BE63; --win:#46B07E; --loss:#D06A60; --blue:#5E8BC9;
    --gold-grad:linear-gradient(177deg,#F6E4A8 0%,#E6BE63 48%,#C49B40 100%);
    --display:'Oswald',system-ui,sans-serif; --body:'Inter',system-ui,sans-serif;
  }
  *{box-sizing:border-box}
  body{margin:0;background:var(--bg);color:var(--text);font-family:var(--body);font-variant-numeric:tabular-nums;
       -webkit-font-smoothing:antialiased}
  .wrap{max-width:1080px;margin:0 auto;padding:28px 18px 80px}
  a{color:var(--gold)}
  h1{font-family:var(--display);font-weight:700;font-size:40px;line-height:1;margin:6px 0 0;letter-spacing:-.01em}
  .eyebrow{font-family:var(--display);text-transform:uppercase;letter-spacing:.18em;font-size:11px;font-weight:600;color:var(--faint)}
  .panel{background:var(--panel);border:1px solid var(--border);border-radius:12px}
  .row{display:flex}.col{display:flex;flex-direction:column}.wrap-fl{flex-wrap:wrap}
  .between{justify-content:space-between}.center{align-items:center}.end{align-items:flex-end}
  .gap6{gap:6px}.gap8{gap:8px}.gap10{gap:10px}.gap12{gap:12px}.gap20{gap:20px}
  input,select,textarea{background:var(--bg);border:1px solid var(--borderLt);border-radius:8px;padding:9px 11px;
       color:var(--text);font-size:14px;outline:none;font-family:var(--body)}
  textarea{width:100%;resize:vertical;font-family:ui-monospace,monospace;font-size:12.5px}
  .btn{font-family:var(--display);text-transform:uppercase;letter-spacing:.06em;font-weight:600;font-size:13px;
       padding:9px 16px;border-radius:8px;border:none;cursor:pointer}
  .btn-gold{background:var(--gold);color:var(--bg)}
  .btn-ghost{background:transparent;color:var(--text);border:1px dashed var(--borderLt)}
  .btn-line{background:transparent;color:var(--muted);border:1px solid var(--border)}
  .chip{display:inline-flex;align-items:center;gap:7px;background:var(--panel2);border:1px solid var(--border);
        border-radius:20px;padding:4px 6px 4px 12px;font-size:12.5px;color:var(--muted)}
  .x{background:none;border:none;color:var(--faint);cursor:pointer;font-size:15px;line-height:1}
  .tab{font-family:var(--display);text-transform:uppercase;letter-spacing:.08em;font-size:13px;font-weight:600;
       padding:8px 15px;border-radius:8px;cursor:pointer;color:var(--muted);background:transparent;border:1px solid var(--border)}
  .tab.active{color:var(--bg);background:var(--gold);border-color:var(--gold)}
  table{width:100%;border-collapse:collapse;font-size:13.5px}
  th{font-family:var(--display);font-weight:600;font-size:11.5px;text-transform:uppercase;letter-spacing:.07em;
     color:var(--faint);border-bottom:1px solid var(--border);padding:9px 10px;text-align:left}
  td{padding:10px}
  .hidden{display:none}
  .muted{color:var(--muted)}.faint{color:var(--faint)}.gold{color:var(--gold)}
  .scroll{overflow-x:auto}
  .grid{display:grid;gap:12px}
  .grid-champ{grid-template-columns:repeat(auto-fill,minmax(240px,1fr))}
  .grid-rec{grid-template-columns:repeat(auto-fill,minmax(220px,1fr))}
  .sep{width:1px;align-self:stretch;background:var(--border)}
  @media (max-width:640px){ h1{font-size:32px} .sep{display:none} }
  ol{margin:14px 0 0;padding-left:18px;color:var(--muted);font-size:13px;line-height:1.7}
  .nameEdit{flex:1;min-width:0;background:transparent;border:1px solid transparent;border-radius:6px;padding:6px 8px;color:var(--text);font-size:14px;font-weight:600;font-family:var(--body)}
  .nameEdit:hover{border-color:var(--border)}
  .nameEdit:focus{border-color:var(--borderLt);background:var(--bg)}
  .resetLink{background:none;border:none;color:var(--blue);cursor:pointer;font-size:11.5px;white-space:nowrap}
</style>
</head>
<body>
<div class="wrap">
  <div class="row between end wrap-fl gap12" style="margin-bottom:22px">
    <div>
      <div class="eyebrow">League Record Book</div>
      <h1>Dynasty <span class="gold">History</span></h1>
    </div>
    <div id="stats" style="text-align:right;color:var(--muted);font-size:13px"><div>Add a league to begin</div></div>
  </div>

  <!-- Setup -->
  <div class="panel" style="padding:16px">
    <div class="row wrap-fl gap20" style="align-items:flex-start">
      <!-- Sleeper -->
      <div style="flex:1 1 320px;min-width:280px">
        <div class="eyebrow">Sleeper — auto</div>
        <div class="row gap8" style="margin-top:8px">
          <input id="sleeperId" placeholder="Most recent season's league ID" style="flex:1" />
          <button class="btn btn-gold" id="addSleeper" style="padding:0 16px">Add</button>
        </div>
        <div class="faint" style="font-size:12px;margin-top:7px;line-height:1.5">
          In the Sleeper app: League → Settings → the long number in the URL. Past seasons link automatically.
        </div>
        <div id="chips" class="row wrap-fl gap6" style="margin-top:12px"></div>
      </div>

      <div class="sep"></div>

      <!-- ESPN + manual -->
      <div style="flex:1 1 260px;min-width:230px">
        <div class="eyebrow">ESPN — paste import</div>
        <button class="btn btn-ghost" id="toggleEspn" style="width:100%;margin-top:8px">+ Import ESPN season</button>
        <div id="espnList" class="col gap6" style="margin-top:10px"></div>

        <div style="margin-top:16px">
          <div class="eyebrow">Yahoo / Other — manual</div>
          <button class="btn btn-ghost" id="toggleManual" style="width:100%;margin-top:8px">+ Add a season</button>
          <div id="manualList" class="col gap6" style="margin-top:10px"></div>
        </div>
      </div>
    </div>
    <div id="status" class="hidden" style="margin-top:14px;padding-top:12px;border-top:1px solid var(--border);font-size:13px"></div>
  </div>

  <!-- ESPN form -->
  <div id="espnForm" class="panel hidden" style="padding:16px;margin-top:12px">
    <div class="eyebrow">Import an ESPN season</div>
    <div class="row wrap-fl gap10" style="margin-top:10px">
      <input id="espnLeague" placeholder="ESPN league ID" style="flex:1 1 160px" />
      <input id="espnYear" placeholder="Season year" style="flex:1 1 120px" />
    </div>
    <ol>
      <li>Make sure you're logged into ESPN in this browser, then <a id="espnLink" href="#" target="_blank" rel="noreferrer" style="text-decoration:underline">open your league's data</a> <span id="espnLinkHint" class="faint">(enter ID + year first)</span>.</li>
      <li>Select all the text on that page and copy it.</li>
      <li>Paste it below and save — the weekly schedule comes with it, so head-to-head and records work too.</li>
    </ol>
    <textarea id="espnRaw" placeholder='Paste the ESPN JSON here (starts with { "gameId" ... or [ ... )' style="margin-top:12px;min-height:120px"></textarea>
    <div id="espnMsg" class="hidden" style="color:var(--loss);font-size:12.5px;margin-top:8px"></div>
    <div class="row between center wrap-fl gap8" style="margin-top:12px">
      <span class="faint" style="font-size:11.5px">Private leagues need you logged in; the data stays in your browser.</span>
      <span class="row gap8">
        <button class="btn btn-line" id="espnCancel">Cancel</button>
        <button class="btn btn-gold" id="espnSave">Save season</button>
      </span>
    </div>
  </div>

  <!-- Manual form -->
  <div id="manualForm" class="panel hidden" style="padding:16px;margin-top:12px">
    <div class="eyebrow">New manual season</div>
    <div class="row wrap-fl gap10" style="margin-top:10px">
      <input id="manYear" placeholder="Year (e.g. 2021)" style="flex:1 1 120px" />
      <select id="manPlatform" style="flex:1 1 120px"><option>Yahoo</option><option>ESPN</option><option>NFL.com</option><option>MFL</option><option>Other</option></select>
      <input id="manChamp" placeholder="Champion (manager name)" style="flex:1 1 160px" />
      <input id="manRunner" placeholder="Runner-up (optional)" style="flex:1 1 160px" />
    </div>
    <div class="faint" style="font-size:12px;margin:12px 0 6px">Final standings — one manager per line, in order: <span class="muted">Name, wins, losses, ties, pointsFor</span></div>
    <textarea id="manRows" placeholder="Dan, 11, 3, 0, 1684.5&#10;Marcus, 10, 4, 0, 1620.1&#10;…" style="min-height:110px"></textarea>
    <div class="row between center" style="margin-top:12px;justify-content:flex-end;gap:8px">
      <button class="btn btn-line" id="manCancel">Cancel</button>
      <button class="btn btn-gold" id="manSave">Save season</button>
    </div>
  </div>

  <!-- Tabs + content -->
  <div id="tabs" class="row wrap-fl gap6 hidden" style="margin:26px 0 18px"></div>
  <div id="tabContent"></div>
  <div id="empty"></div>

  <div class="faint" style="margin-top:40px;font-size:12px;text-align:center">
    Sleeper history loads automatically. ESPN seasons import by paste (full schedule included);
    Yahoo and others are entered by hand. Managers merge across platforms by name.
  </div>
</div>

<script>
/* ====================== DATA LAYER ====================== */
const SLEEPER = "https://api.sleeper.app/v1";
const STORE_KEY = "ff-history-tracker-v1";

const norm = (s) => (s || "").trim().toLowerCase();
const fmt = (n, d = 1) => (n ?? 0).toLocaleString(undefined, { minimumFractionDigits: d, maximumFractionDigits: d });
const pct = (w, l, t) => { const g = w + l + t; return g ? (w + t * 0.5) / g : 0; };
const esc = (s) => String(s == null ? "" : s).replace(/[&<>"]/g, c => ({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;"}[c]));
const ordinal = (n) => { const s=["th","st","nd","rd"], v=n%100; return n+(s[(v-20)%10]||s[v]||s[0]); };

async function getJSON(url){ const r=await fetch(url); if(!r.ok) throw new Error(r.status); return r.json(); }

async function fetchChain(startId){
  const chain=[]; let id=startId; const seen=new Set();
  while(id && !seen.has(id)){ seen.add(id); const lg=await getJSON(`${SLEEPER}/league/${id}`); chain.push(lg); id=lg.previous_league_id; }
  return chain;
}
async function fetchSeason(league){
  const id=league.league_id;
  const playoffStart=league.settings?.playoff_week_start || 15;
  const maxWeek=Math.min(18, playoffStart+2);
  const [users,rosters,bracket]=await Promise.all([
    getJSON(`${SLEEPER}/league/${id}/users`).catch(()=>[]),
    getJSON(`${SLEEPER}/league/${id}/rosters`).catch(()=>[]),
    getJSON(`${SLEEPER}/league/${id}/winners_bracket`).catch(()=>[]),
  ]);
  const weeks=Array.from({length:maxWeek},(_,i)=>i+1);
  const weekData=await Promise.all(weeks.map(w=>getJSON(`${SLEEPER}/league/${id}/matchups/${w}`).catch(()=>[])));
  return processSeason(league,users,rosters,bracket,weekData,playoffStart);
}
function processSeason(league,users,rosters,bracket,weekData,playoffStart){
  const userById={}; users.forEach(u=>userById[u.user_id]=u);
  const teams={};
  rosters.forEach(r=>{
    const u=userById[r.owner_id]||{}; const s=r.settings||{};
    const pf=(s.fpts||0)+(s.fpts_decimal||0)/100;
    const pa=(s.fpts_against||0)+(s.fpts_against_decimal||0)/100;
    const display=u.display_name||`Team ${r.roster_id}`;
    teams[r.roster_id]={rosterId:r.roster_id,userId:r.owner_id,name:display,canon:norm(display),
      teamName:u.metadata?.team_name||display,wins:s.wins||0,losses:s.losses||0,ties:s.ties||0,pf,pa,weeks:[]};
  });
  const games=[];
  weekData.forEach((wd,i)=>{
    const week=i+1; const byMatch={};
    (wd||[]).forEach(m=>{ if(m.points==null) return; (byMatch[m.matchup_id]=byMatch[m.matchup_id]||[]).push(m); });
    Object.values(byMatch).forEach(pair=>{
      if(pair.length!==2) return; const [a,b]=pair; const ta=teams[a.roster_id], tb=teams[b.roster_id];
      if(!ta||!tb) return; const reg=week<playoffStart;
      games.push({week,reg,a:ta.canon,b:tb.canon,aName:ta.name,bName:tb.name,aPts:a.points,bPts:b.points});
      ta.weeks.push({week,reg,pts:a.points,opp:b.points}); tb.weeks.push({week,reg,pts:b.points,opp:a.points});
    });
  });
  const playoffSet=new Set(); let champ=null,runner=null,third=null,fourth=null;
  (bracket||[]).forEach(mt=>{
    [mt.t1,mt.t2,mt.w,mt.l].forEach(x=>{ if(typeof x==="number") playoffSet.add(x); });
    if(mt.p===1){champ=mt.w;runner=mt.l;} if(mt.p===3){third=mt.w;fourth=mt.l;}
  });
  const placement={}; let nextPlace=1;
  [champ,runner,third,fourth].forEach(rid=>{ if(rid!=null && placement[rid]==null) placement[rid]=nextPlace++; });
  const sortKey=(rid)=>{ const t=teams[rid]; return [-(t.wins+t.ties*0.5),-t.pf]; };
  const remaining=Object.keys(teams).map(Number).filter(rid=>placement[rid]==null);
  remaining.sort((x,y)=>{ const ix=playoffSet.has(x),iy=playoffSet.has(y); if(ix!==iy) return ix?-1:1;
    const kx=sortKey(x),ky=sortKey(y); return kx[0]-ky[0]||kx[1]-ky[1]; });
  remaining.forEach(rid=>placement[rid]=nextPlace++);
  const teamList=Object.values(teams).map(t=>{
    const regW=t.weeks.filter(w=>w.reg);
    const high=t.weeks.reduce((m,w)=>w.pts>m.pts?{pts:w.pts,week:w.week}:m,{pts:0,week:0});
    let streak=0,best=0;
    regW.sort((a,b)=>a.week-b.week).forEach(w=>{ if(w.pts>w.opp){streak++;best=Math.max(best,streak);} else streak=0; });
    return {...t,place:placement[t.rosterId],madePlayoffs:playoffSet.has(t.rosterId),
      isChamp:t.rosterId===champ,isRunner:t.rosterId===runner,weeklyHigh:high,bestStreak:best};
  });
  teamList.sort((a,b)=>a.place-b.place);
  const championTeam=teamList.find(t=>t.isChamp), runnerTeam=teamList.find(t=>t.isRunner);
  return {platform:"Sleeper",season:league.season,name:league.name,leagueId:league.league_id,teams:teamList,
    champion:championTeam?championTeam.name:null,championTeamName:championTeam?championTeam.teamName:null,
    runnerUp:runnerTeam?runnerTeam.name:null,games};
}

function processManual(m){
  const teams=(m.standings||[]).map((row,i)=>({rosterId:`m${i}`,name:row.name,canon:norm(row.name),teamName:row.name,
    wins:row.wins||0,losses:row.losses||0,ties:row.ties||0,pf:row.pf||0,pa:0,place:i+1,madePlayoffs:false,
    isChamp:norm(row.name)===norm(m.champion),isRunner:norm(row.name)===norm(m.runnerUp),weeklyHigh:{pts:0,week:0},bestStreak:0}));
  return {platform:m.platform,season:m.season,name:m.leagueName||`${m.platform} ${m.season}`,leagueId:null,manualId:m.id,
    teams,champion:m.champion||null,championTeamName:m.champion||null,runnerUp:m.runnerUp||null,games:[]};
}

function espnTeamName(t){ const n=(t.name||"").trim(); if(n) return n;
  const combo=`${t.location||""} ${t.nickname||""}`.trim(); return combo||`Team ${t.id}`; }
function processEspnLeague(lg,leagueId){
  const season=String(lg.seasonId||lg.season||"");
  const membersById={}; (lg.members||[]).forEach(m=>membersById[m.id]=m);
  const teams={};
  (lg.teams||[]).forEach(t=>{
    const ownerId=t.primaryOwner||(t.owners&&t.owners[0]); const member=membersById[ownerId];
    const tname=espnTeamName(t);
    const display=(member&&(member.displayName||`${member.firstName||""} ${member.lastName||""}`.trim()))||tname;
    const ov=(t.record&&t.record.overall)||{};
    teams[t.id]={rosterId:t.id,name:display,canon:norm(display),teamName:tname,
      wins:ov.wins||0,losses:ov.losses||0,ties:ov.ties||0,pf:ov.pointsFor||0,pa:ov.pointsAgainst||0,
      seed:t.playoffSeed||99,finalRank:t.rankCalculatedFinal||0,weeks:[]};
  });
  const games=[]; let champ=null,runner=null,finalWk=-1;
  (lg.schedule||[]).forEach(m=>{
    const home=m.home,away=m.away; if(!home||!away) return; if(m.winner==="UNDECIDED") return;
    const th=teams[home.teamId],ta=teams[away.teamId]; if(!th||!ta) return;
    const hp=home.totalPoints||0,ap=away.totalPoints||0;
    const isPlayoff=m.playoffTierType&&m.playoffTierType!=="NONE"; const week=m.matchupPeriodId;
    games.push({week,reg:!isPlayoff,a:th.canon,b:ta.canon,aName:th.name,bName:ta.name,aPts:hp,bPts:ap});
    th.weeks.push({week,reg:!isPlayoff,pts:hp,opp:ap}); ta.weeks.push({week,reg:!isPlayoff,pts:ap,opp:hp});
    if(m.playoffTierType==="WINNERS_BRACKET"&&week>finalWk){ finalWk=week; const hw=m.winner==="HOME";
      champ=hw?home.teamId:away.teamId; runner=hw?away.teamId:home.teamId; }
  });
  const haveFinal=Object.values(teams).some(t=>t.finalRank>0); const place={};
  if(haveFinal){ Object.values(teams).forEach(t=>place[t.rosterId]=t.finalRank||99); }
  else { let n=1; if(champ!=null) place[champ]=n++; if(runner!=null) place[runner]=n++;
    Object.values(teams).filter(t=>place[t.rosterId]==null)
      .sort((a,b)=>(b.wins+b.ties*0.5)-(a.wins+a.ties*0.5)||b.pf-a.pf).forEach(t=>place[t.rosterId]=n++); }
  const playoffCount=(lg.settings&&lg.settings.scheduleSettings&&lg.settings.scheduleSettings.playoffTeamCount)||0;
  const teamList=Object.values(teams).map(t=>{
    const high=t.weeks.reduce((m,w)=>w.pts>m.pts?{pts:w.pts,week:w.week}:m,{pts:0,week:0});
    let streak=0,best=0;
    t.weeks.filter(w=>w.reg).sort((a,b)=>a.week-b.week).forEach(w=>{ if(w.pts>w.opp){streak++;best=Math.max(best,streak);} else streak=0; });
    const pl=place[t.rosterId];
    const madePlayoffs=(playoffCount?t.seed>0&&t.seed<=playoffCount:pl<=4)||champ===t.rosterId||runner===t.rosterId;
    return {...t,place:pl,madePlayoffs,isChamp:pl===1,isRunner:pl===2,weeklyHigh:high,bestStreak:best};
  }).sort((a,b)=>a.place-b.place);
  const championTeam=teamList.find(t=>t.isChamp),runnerTeam=teamList.find(t=>t.isRunner);
  return {platform:"ESPN",season,name:(lg.settings&&lg.settings.name)||`ESPN ${season}`,leagueId:`espn-${leagueId}-${season}`,
    teams:teamList,champion:championTeam?championTeam.name:null,championTeamName:championTeam?championTeam.teamName:null,
    runnerUp:runnerTeam?runnerTeam.name:null,games};
}
function processEspn(raw,leagueId){ const data=JSON.parse(raw); const arr=Array.isArray(data)?data:[data];
  return arr.map(lg=>processEspnLeague(lg,leagueId)).filter(s=>s.teams.length); }

function aggregate(seasons){
  const mgr={};
  const get=(canon,name)=>{ if(!mgr[canon]) mgr[canon]={canon,name,seasons:0,w:0,l:0,t:0,pf:0,pa:0,champs:0,runners:0,
    playoffs:0,firsts:[],platforms:new Set(),bestFinish:99}; return mgr[canon]; };
  seasons.forEach(s=>s.teams.forEach(tm=>{
    const m=get(tm.canon,tm.name); m.name=tm.name; m.seasons++; m.w+=tm.wins; m.l+=tm.losses; m.t+=tm.ties;
    m.pf+=tm.pf; m.pa+=tm.pa; if(tm.isChamp){m.champs++;m.firsts.push(s.season);} if(tm.isRunner) m.runners++;
    if(tm.madePlayoffs) m.playoffs++; m.bestFinish=Math.min(m.bestFinish,tm.place||99); m.platforms.add(s.platform);
  }));
  return Object.values(mgr).map(m=>({...m,winPct:pct(m.w,m.l,m.t),platforms:[...m.platforms]}))
    .sort((a,b)=>b.champs-a.champs||b.winPct-a.winPct||b.pf-a.pf);
}
function headToHead(seasons){
  const rec={},names={};
  seasons.forEach(s=>s.games.forEach(g=>{
    if(g.a===g.b) return;
    names[g.a]=g.aName; names[g.b]=g.bName; const aWin=g.aPts>g.bPts, tie=g.aPts===g.bPts;
    const add=(x,y,win,t)=>{ rec[x]=rec[x]||{}; rec[x][y]=rec[x][y]||{w:0,l:0,t:0};
      if(t)rec[x][y].t++; else if(win)rec[x][y].w++; else rec[x][y].l++; };
    add(g.a,g.b,aWin,tie); add(g.b,g.a,!aWin,tie);
  }));
  return {rec,names};
}
function records(seasons,allTime){
  let topWeek=null,blowout=null,nail=null,topSeasonPF=null,topStreak=null;
  seasons.forEach(s=>{
    s.teams.forEach(t=>{
      if(t.weeklyHigh.pts&&(!topWeek||t.weeklyHigh.pts>topWeek.pts)) topWeek={pts:t.weeklyHigh.pts,name:t.name,season:s.season,week:t.weeklyHigh.week};
      if(t.pf&&(!topSeasonPF||t.pf>topSeasonPF.pf)) topSeasonPF={pf:t.pf,name:t.name,season:s.season};
      if(t.bestStreak&&(!topStreak||t.bestStreak>topStreak.len)) topStreak={len:t.bestStreak,name:t.name,season:s.season};
    });
    s.games.forEach(g=>{
      const margin=Math.abs(g.aPts-g.bPts), total=g.aPts+g.bPts;
      if(total>0){
        if(!blowout||margin>blowout.margin) blowout={margin,winner:g.aPts>g.bPts?g.aName:g.bName,loser:g.aPts>g.bPts?g.bName:g.aName,hi:Math.max(g.aPts,g.bPts),lo:Math.min(g.aPts,g.bPts),season:s.season,week:g.week};
        if(!nail||margin<nail.margin) nail={margin,winner:g.aPts>g.bPts?g.aName:g.bName,loser:g.aPts>g.bPts?g.bName:g.aName,season:s.season,week:g.week};
      }
    });
  });
  const mostChamps=allTime[0]&&allTime[0].champs?allTime[0]:null;
  const mostPlayoffs=[...allTime].sort((a,b)=>b.playoffs-a.playoffs)[0];
  const bestPct=[...allTime].filter(m=>m.w+m.l>8).sort((a,b)=>b.winPct-a.winPct)[0];
  return {topWeek,blowout,nail,topSeasonPF,topStreak,mostChamps,mostPlayoffs,bestPct};
}

/* ---- manager merging (aliases) ---- */
function buildAlias(groups){ const map={}; groups.forEach(g=>g.members.forEach(c=>map[c]={canon:"grp:"+g.id,name:g.name})); return map; }
function resolveId(map,canon,name){ return map[canon]||{canon,name}; }
function applyAliases(seasons,groups,renames){
  renames=renames||{};
  if(!groups.length && !Object.keys(renames).length) return seasons;
  const map=buildAlias(groups);
  const res=(canon,name)=>{ if(map[canon]) return map[canon]; if(renames[canon]) return {canon,name:renames[canon]}; return {canon,name}; };
  return seasons.map(s=>{
    const teams=s.teams.map(t=>{ const r=res(t.canon,t.name); return {...t,canon:r.canon,name:r.name}; });
    const games=s.games.map(g=>{ const ra=res(g.a,g.aName), rb=res(g.b,g.bName);
      return {...g,a:ra.canon,b:rb.canon,aName:ra.name,bName:rb.name}; });
    const champT=teams.find(t=>t.isChamp), runT=teams.find(t=>t.isRunner);
    return {...s,teams,games,champion:champT?champT.name:s.champion,runnerUp:runT?runT.name:s.runnerUp};
  });
}
function rawIdentities(rawAll){
  const map={};
  rawAll.forEach(s=>s.teams.forEach(t=>{
    const e=map[t.canon]||(map[t.canon]={canon:t.canon,name:t.name,platforms:new Set(),seasons:0,teamNames:new Set()});
    e.name=t.name; e.platforms.add(s.platform); e.seasons++; if(t.teamName) e.teamNames.add(t.teamName);
  }));
  return Object.values(map).map(e=>({...e,platforms:[...e.platforms],teamNames:[...e.teamNames]}));
}
function defaultGroupName(members,byCanon){
  let best=null;
  members.forEach(c=>{ const e=byCanon[c]; if(!e) return;
    const score=e.seasons+(e.platforms.includes("Sleeper")?100:0);
    if(!best||score>best.score) best={name:e.name,score}; });
  return best?best.name:members[0];
}
function likelySame(a,b){
  if(!(a.platforms.some(p=>!b.platforms.includes(p))||b.platforms.some(p=>!a.platforms.includes(p)))) return false;
  const ta=a.name.toLowerCase().split(/\s+/)[0], tb=b.name.toLowerCase().split(/\s+/)[0];
  if(ta&&ta.length>=3&&ta===tb) return true;
  const x=a.canon.replace(/\s+/g,""), y=b.canon.replace(/\s+/g,"");
  if(x.length>=4&&y.length>=4&&(x.includes(y)||y.includes(x))) return true;
  // cross-check team names (an ESPN team name may match a Sleeper handle)
  const an=[a.name,...a.teamNames].map(s=>norm(s)), bn=[b.name,...b.teamNames].map(s=>norm(s));
  return an.some(x2=>x2.length>=4&&bn.includes(x2));
}
function suggestPairs(singles){
  const out=[];
  for(let i=0;i<singles.length;i++) for(let j=i+1;j<singles.length;j++){
    if(likelySame(singles[i],singles[j])) out.push([singles[i],singles[j]]);
  }
  return out.slice(0,8);
}

/* ====================== STATE + PERSISTENCE ====================== */
const state = { leagueIds:[], manual:[], espnImports:[], groups:[], renames:{}, seasons:[], tab:"alltime", openSeason:null, loading:false };
let mergeSel = new Set();

function load(){ try{ const raw=localStorage.getItem(STORE_KEY); if(raw){ const c=JSON.parse(raw);
  state.leagueIds=c.leagueIds||[]; state.manual=c.manual||[]; state.espnImports=c.espnImports||[]; state.groups=c.groups||[]; state.renames=c.renames||{}; } }catch(e){} }
function save(){ try{ localStorage.setItem(STORE_KEY, JSON.stringify({leagueIds:state.leagueIds,manual:state.manual,espnImports:state.espnImports,groups:state.groups,renames:state.renames})); }catch(e){} }

function derived(){
  const espnSeasons=state.espnImports.flatMap(im=>{ try{ return processEspn(im.raw,im.leagueId);}catch(e){ return []; } });
  const merged=[...state.seasons,...espnSeasons,...state.manual.map(processManual)];
  const seen=new Set(); const rawAll=[];
  for(const s of merged){ const k=s.leagueId||s.manualId||`${s.platform}-${s.season}`; if(seen.has(k)) continue; seen.add(k); rawAll.push(s); }
  rawAll.sort((a,b)=>b.season-a.season);
  const all=applyAliases(rawAll,state.groups,state.renames);
  const gameSeasons=all.filter(s=>s.games&&s.games.length);
  return { rawAll, all, gameSeasons, allTime:aggregate(all), h2h:headToHead(gameSeasons), champs:all.filter(s=>s.champion) };
}

/* ====================== SLEEPER LOAD ====================== */
async function loadSleeper(){
  const ids=state.leagueIds;
  if(!ids.length){ state.seasons=[]; renderAll(); return; }
  state.loading=true; setStatus("Finding seasons…",false);
  try{
    const all={};
    for(const startId of ids){
      const chain=await fetchChain(startId);
      for(let i=0;i<chain.length;i++){ setStatus(`Loading ${chain[i].season} (${i+1}/${chain.length})…`,false);
        const s=await fetchSeason(chain[i]); all[s.leagueId]=s; }
    }
    state.seasons=Object.values(all).sort((a,b)=>b.season-a.season);
    clearStatus();
  }catch(e){
    setStatus("Couldn't reach Sleeper. If you're viewing this inside Claude's preview, download this file and open it in your own browser — the preview blocks external requests. Otherwise, double-check the league ID.",true);
  }finally{ state.loading=false; renderAll(); }
}

/* ====================== RENDER ====================== */
const $ = (id)=>document.getElementById(id);
function setStatus(msg,err){ const el=$("status"); el.classList.remove("hidden"); el.style.color=err?"var(--loss)":"var(--blue)"; el.textContent=msg; }
function clearStatus(){ const el=$("status"); el.classList.add("hidden"); el.textContent=""; }

function renderChips(){
  const c=$("chips"); c.innerHTML="";
  state.leagueIds.forEach(id=>{
    const span=document.createElement("span"); span.className="chip";
    span.innerHTML=`${esc(id)} <button class="x" data-id="${esc(id)}">×</button>`;
    span.querySelector("button").onclick=()=>{ state.leagueIds=state.leagueIds.filter(x=>x!==id); save(); loadSleeper(); };
    c.appendChild(span);
  });
  if(state.leagueIds.length){
    const r=document.createElement("button"); r.className="chip"; r.style.color="var(--blue)"; r.style.cursor="pointer";
    r.textContent="↻ Refresh"; r.onclick=()=>loadSleeper(); c.appendChild(r);
  }
}
function renderEspnList(){
  const c=$("espnList"); c.innerHTML="";
  state.espnImports.forEach(e=>{
    const d=document.createElement("div"); d.className="row between center";
    d.style.cssText="background:var(--panel2);border:1px solid var(--border);border-radius:8px;padding:6px 8px 6px 11px;font-size:12.5px";
    d.innerHTML=`<span class="muted"><b style="color:var(--text)">${esc(e.year)}</b> · ESPN · <span class="faint">#${esc(e.leagueId)}</span></span><button class="x">×</button>`;
    d.querySelector("button").onclick=()=>{ state.espnImports=state.espnImports.filter(x=>x.id!==e.id); save(); renderAll(); };
    c.appendChild(d);
  });
}
function renderManualList(){
  const c=$("manualList"); c.innerHTML="";
  state.manual.forEach(m=>{
    const d=document.createElement("div"); d.className="row between center";
    d.style.cssText="background:var(--panel2);border:1px solid var(--border);border-radius:8px;padding:6px 8px 6px 11px;font-size:12.5px";
    d.innerHTML=`<span class="muted"><b style="color:var(--text)">${esc(m.season)}</b> · ${esc(m.platform)} · <span class="gold">${esc(m.champion)}</span></span><button class="x">×</button>`;
    d.querySelector("button").onclick=()=>{ state.manual=state.manual.filter(x=>x.id!==m.id); save(); renderAll(); };
    c.appendChild(d);
  });
}
function renderStats(d){
  const el=$("stats");
  if(d.all.length){
    el.innerHTML=`<div style="font-family:var(--display);font-size:22px;color:var(--text)">${d.all.length} seasons</div>
      <div>${d.allTime.length} managers · ${d.champs.length} titles awarded</div>`;
  } else { el.innerHTML="<div>Add a league to begin</div>"; }
}

const TABS=[["alltime","All-Time"],["champions","Champions"],["h2h","Head-to-Head"],["seasons","Seasons"],["records","Records"],["managers","Managers"]];
function renderTabs(d){
  const t=$("tabs");
  if(!d.all.length){ t.classList.add("hidden"); t.innerHTML=""; return; }
  t.classList.remove("hidden"); t.innerHTML="";
  TABS.forEach(([k,label])=>{ const b=document.createElement("button"); b.className="tab"+(state.tab===k?" active":"");
    b.textContent=label; b.onclick=()=>{ state.tab=k; renderContent(d); renderTabs(d); }; t.appendChild(b); });
}

function renderContent(d){
  const c=$("tabContent"), e=$("empty");
  if(!d.all.length){ c.innerHTML=""; e.innerHTML = state.loading ? "" : emptyState(); return; }
  e.innerHTML="";
  if(state.tab==="alltime") c.innerHTML=allTimeHTML(d.allTime);
  else if(state.tab==="champions") c.innerHTML=championsHTML(d.champs);
  else if(state.tab==="h2h") c.innerHTML=h2hHTML(d.h2h,d.gameSeasons.length>0);
  else if(state.tab==="seasons"){ c.innerHTML=seasonsHTML(d.all); bindSeasons(d); }
  else if(state.tab==="records") c.innerHTML=recordsHTML(records(d.all,d.allTime));
  else if(state.tab==="managers"){ c.innerHTML=managersHTML(d.rawAll); bindManagers(d); }
}

function allTimeHTML(rows){
  const head=(l,r)=>`<th style="text-align:${r?'right':'left'}">${l}</th>`;
  let body="";
  rows.forEach((m,i)=>{
    body+=`<tr style="background:${i%2?'transparent':'var(--panel2)'}">
      <td style="white-space:nowrap"><span class="faint" style="font-family:var(--display);margin-right:8px">${i+1}</span><b>${esc(m.name)}</b>${m.platforms.length>1?' <span style="color:var(--blue);font-size:10.5px;margin-left:4px">multi</span>':''}</td>
      <td style="text-align:right" class="muted">${m.seasons}</td>
      <td style="text-align:right">${m.w}-${m.l}${m.t?'-'+m.t:''}</td>
      <td style="text-align:right" class="muted">${(m.winPct*100).toFixed(1)}</td>
      <td style="text-align:right" class="muted">${fmt(m.pf)}</td>
      <td style="text-align:right">${m.champs?`<span class="gold" style="font-family:var(--display);font-weight:700;font-size:15px">${'★'.repeat(Math.min(m.champs,5))}${m.champs>5?' '+m.champs:''}</span>`:'<span class="faint">—</span>'}</td>
      <td style="text-align:right" class="muted">${m.playoffs}</td>
      <td style="text-align:right" class="muted">${m.bestFinish<99?ordinal(m.bestFinish):'—'}</td></tr>`;
  });
  return `<div class="panel" style="overflow:hidden"><div class="scroll"><table><thead><tr>
    ${head("Manager")}${head("Sea",1)}${head("W-L-T",1)}${head("Win %",1)}${head("Points For",1)}${head("Titles",1)}${head("Playoffs",1)}${head("Best",1)}
    </tr></thead><tbody>${body}</tbody></table></div></div>`;
}

function championsHTML(seasons){
  if(!seasons.length) return emptyMsg("No champions recorded yet. Sleeper playoff brackets and manual entries populate this.");
  let cards="";
  seasons.forEach(s=>{
    const showTeam=s.championTeamName&&norm(s.championTeamName)!==norm(s.champion);
    cards+=`<div style="position:relative;background:var(--panel);border:1px solid var(--border);border-radius:12px;padding:18px 16px;overflow:hidden">
      <div style="position:absolute;inset:0;background:var(--gold-grad);opacity:.06"></div>
      <div style="position:relative">
        <div class="row between center"><span style="font-family:var(--display);font-weight:700;font-size:26px;color:var(--gold);letter-spacing:.02em">${esc(s.season)}</span>
          <span class="faint" style="font-size:10.5px;text-transform:uppercase;letter-spacing:.1em">${esc(s.platform)}</span></div>
        <div style="height:1px;background:var(--gold-grad);opacity:.5;margin:10px 0 12px"></div>
        <div class="faint" style="font-size:11px;text-transform:uppercase;letter-spacing:.12em;font-family:var(--display)">Champion</div>
        <div style="font-family:var(--display);font-weight:600;font-size:21px;margin-top:2px;background:var(--gold-grad);-webkit-background-clip:text;background-clip:text;color:transparent">${esc(s.champion)}</div>
        ${showTeam?`<div class="muted" style="font-size:12px;margin-top:1px">${esc(s.championTeamName)}</div>`:''}
        ${s.runnerUp?`<div class="muted" style="font-size:12px;margin-top:10px"><span class="faint">runner-up </span>${esc(s.runnerUp)}</div>`:''}
      </div></div>`;
  });
  return `<div class="grid grid-champ">${cards}</div>`;
}

function h2hHTML(h2h,hasGames){
  if(!hasGames) return emptyMsg("Head-to-head needs weekly matchup data. Add a Sleeper league or import an ESPN season to build the rivalry grid.");
  const keys=Object.keys(h2h.names).sort((a,b)=>h2h.names[a].localeCompare(h2h.names[b]));
  if(!keys.length) return emptyMsg("No matchup data found yet.");
  const cell=(a,b)=>{
    if(a===b) return '<span style="color:var(--border)">—</span>';
    const r=h2h.rec[a]&&h2h.rec[a][b]; if(!r) return '<span class="faint">·</span>';
    const col=r.w===r.l?'var(--muted)':(r.w>r.l?'var(--win)':'var(--loss)');
    return `<span style="color:${col};font-weight:600;font-size:12.5px">${r.w}-${r.l}${r.t?'-'+r.t:''}</span>`;
  };
  let header=`<th style="position:sticky;left:0;background:var(--panel)">vs →</th>`;
  keys.forEach(k=>header+=`<th style="text-align:center;white-space:nowrap;color:var(--muted);font-family:var(--body);text-transform:none;letter-spacing:0;border:0;font-size:11.5px">${esc(h2h.names[k].split(" ")[0])}</th>`);
  let rows="";
  keys.forEach(a=>{
    let tds=`<td style="position:sticky;left:0;background:var(--panel);font-weight:600;white-space:nowrap;border-right:1px solid var(--border)">${esc(h2h.names[a])}</td>`;
    keys.forEach(b=>tds+=`<td style="text-align:center">${cell(a,b)}</td>`);
    rows+=`<tr>${tds}</tr>`;
  });
  return `<div class="panel" style="padding:12px;overflow:hidden"><div class="scroll"><table style="font-size:12.5px"><thead><tr>${header}</tr></thead><tbody>${rows}</tbody></table></div>
    <div class="faint" style="font-size:11.5px;margin-top:8px">Read across: each row is that manager's record <i>against</i> the column manager.</div></div>`;
}

function seasonsHTML(seasons){
  let out="";
  seasons.forEach(s=>{
    const key=s.season+(s.platform||"");
    const open=state.openSeason===key;
    let rows="";
    if(open){ s.teams.forEach(t=>{
      rows+=`<tr style="border-bottom:1px solid var(--border)">
        <td style="width:36px;color:${t.place===1?'var(--gold)':'var(--faint)'};font-family:var(--display);font-weight:600;padding:8px 16px">${t.place}</td>
        <td style="padding:8px 6px;font-weight:600">${esc(t.name)}${t.isChamp?' <span class="gold">★</span>':''}</td>
        <td style="text-align:right" class="muted">${t.wins}-${t.losses}${t.ties?'-'+t.ties:''}</td>
        <td style="text-align:right;padding-right:16px" class="muted">${t.pf?fmt(t.pf):'—'}</td></tr>`; }); }
    out+=`<div class="panel" style="overflow:hidden;margin-bottom:8px">
      <button data-key="${esc(key)}" class="seasonToggle row between center" style="width:100%;padding:13px 16px;background:none;border:none;cursor:pointer;color:var(--text)">
        <span class="row center gap12">
          <span style="font-family:var(--display);font-weight:700;font-size:22px">${esc(s.season)}</span>
          <span class="faint" style="font-size:11px;text-transform:uppercase;letter-spacing:.08em">${esc(s.platform)}</span>
          ${s.champion?`<span class="gold" style="font-size:13px">★ ${esc(s.champion)}</span>`:''}
        </span><span class="faint">${open?'▲':'▼'}</span>
      </button>
      ${open?`<div style="border-top:1px solid var(--border)" class="scroll"><table>${rows}</table></div>`:''}</div>`;
  });
  return out;
}
function bindSeasons(d){
  document.querySelectorAll(".seasonToggle").forEach(btn=>{
    btn.onclick=()=>{ const k=btn.getAttribute("data-key"); state.openSeason=state.openSeason===k?null:k; renderContent(d); };
  });
}

function recordsHTML(r){
  const cards=[];
  if(r.mostChamps) cards.push({label:"Most Titles",big:r.mostChamps.champs,unit:r.mostChamps.champs===1?"title":"titles",who:r.mostChamps.name,sub:r.mostChamps.firsts.join(", "),gold:true});
  if(r.topWeek) cards.push({label:"Best Single Week",big:fmt(r.topWeek.pts),unit:"pts",who:r.topWeek.name,sub:`${r.topWeek.season} · Week ${r.topWeek.week}`});
  if(r.topSeasonPF) cards.push({label:"Most Points, Season",big:fmt(r.topSeasonPF.pf,0),unit:"pts",who:r.topSeasonPF.name,sub:r.topSeasonPF.season});
  if(r.blowout) cards.push({label:"Biggest Blowout",big:fmt(r.blowout.margin),unit:"margin",who:r.blowout.winner,sub:`def. ${r.blowout.loser} · ${r.blowout.season} Wk ${r.blowout.week}`});
  if(r.nail) cards.push({label:"Closest Game",big:fmt(r.nail.margin),unit:"margin",who:r.nail.winner,sub:`over ${r.nail.loser} · ${r.nail.season} Wk ${r.nail.week}`});
  if(r.topStreak) cards.push({label:"Longest Win Streak",big:r.topStreak.len,unit:"wins",who:r.topStreak.name,sub:`${r.topStreak.season} regular season`});
  if(r.mostPlayoffs&&r.mostPlayoffs.playoffs>0) cards.push({label:"Most Playoff Trips",big:r.mostPlayoffs.playoffs,unit:"times",who:r.mostPlayoffs.name,sub:""});
  if(r.bestPct) cards.push({label:"Best Win %",big:(r.bestPct.winPct*100).toFixed(1),unit:"%",who:r.bestPct.name,sub:`${r.bestPct.w}-${r.bestPct.l}${r.bestPct.t?'-'+r.bestPct.t:''}`});
  let html="";
  cards.forEach(c=>{ html+=`<div class="panel" style="padding:16px 16px 14px">
    <div class="eyebrow">${c.label}</div>
    <div class="row" style="align-items:baseline;gap:6px;margin-top:8px">
      <span style="font-family:var(--display);font-weight:700;font-size:38px;line-height:1;color:${c.gold?'var(--gold)':'var(--text)'}">${c.big}</span>
      <span class="faint" style="font-size:13px">${c.unit}</span></div>
    <div style="margin-top:9px;font-weight:600;font-size:14.5px">${esc(c.who)}</div>
    ${c.sub?`<div class="muted" style="font-size:12px;margin-top:1px">${esc(c.sub)}</div>`:''}</div>`; });
  return `<div class="grid grid-rec">${html}</div>`;
}

function platTag(platforms){
  return platforms.map(p=>{ const col=p==="Sleeper"?"var(--blue)":p==="ESPN"?"var(--win)":"var(--faint)";
    return `<span style="color:${col};font-size:10px;text-transform:uppercase;letter-spacing:.06em">${esc(p)}</span>`; }).join(' ');
}
function managersHTML(rawAll){
  const ids=rawIdentities(rawAll);
  const byCanon={}; ids.forEach(i=>byCanon[i.canon]=i);
  const groupedSet=new Set(); state.groups.forEach(g=>g.members.forEach(c=>groupedSet.add(c)));
  const singles=ids.filter(i=>!groupedSet.has(i.canon)).sort((a,b)=>b.seasons-a.seasons||a.name.localeCompare(b.name));
  mergeSel=new Set([...mergeSel].filter(c=>singles.some(s=>s.canon===c)));
  const suggestions=suggestPairs(singles);

  // merged groups
  let groupsHTML="";
  if(state.groups.length){
    groupsHTML=state.groups.map(g=>{
      const chips=g.members.map(c=>{ const e=byCanon[c];
        return `<span class="chip" style="padding:4px 6px 4px 11px">${esc(e?e.name:c)} <span class="faint" style="font-size:10px">${e?platTag(e.platforms):'not in data'}</span>
          <button class="x grpRm" data-id="${esc(g.id)}" data-canon="${esc(c)}" title="remove">×</button></span>`; }).join('');
      const addOpts=singles.map(s=>`<option value="${esc(s.canon)}">${esc(s.name)} (${s.platforms.join('/')})</option>`).join('');
      return `<div class="panel" style="padding:13px 14px">
        <div class="row between center gap8 wrap-fl">
          <input class="grpName" data-id="${esc(g.id)}" value="${esc(g.name)}" style="flex:1 1 160px;font-family:var(--display);font-size:16px" />
          <button class="btn btn-line grpDel" data-id="${esc(g.id)}" style="padding:6px 12px">Unmerge</button>
        </div>
        <div class="row wrap-fl gap6" style="margin-top:10px">${chips}</div>
        ${singles.length?`<div style="margin-top:10px"><select class="grpAdd" data-id="${esc(g.id)}" style="font-size:13px"><option value="">+ add a name…</option>${addOpts}</select></div>`:''}
      </div>`;
    }).join('');
  }

  // unlinked singles with checkboxes
  let singlesHTML="";
  if(singles.length){
    singlesHTML=singles.map(s=>{
      const renamed=Object.prototype.hasOwnProperty.call(state.renames,s.canon);
      const eff=renamed?state.renames[s.canon]:s.name;
      return `<div class="row center gap10" style="background:var(--panel);border:1px solid var(--border);border-radius:8px;padding:7px 12px">
        <input type="checkbox" class="mSel" data-canon="${esc(s.canon)}" title="select to merge" style="width:16px;height:16px;accent-color:var(--gold);flex:none" />
        <input class="nameEdit" data-canon="${esc(s.canon)}" data-orig="${esc(s.name)}" value="${esc(eff)}" title="Click to rename (original: ${esc(s.name)})" />
        <span class="faint" style="font-size:11.5px;white-space:nowrap;flex:none">${platTag(s.platforms)} · ${s.seasons} season${s.seasons===1?'':'s'}</span>
        ${renamed?`<button class="resetLink" data-canon="${esc(s.canon)}" title="restore original name">reset</button>`:''}
      </div>`;
    }).join('');
  } else {
    singlesHTML=`<div class="muted" style="font-size:13.5px;padding:4px 2px">No unlinked names.</div>`;
  }

  // suggestions
  let sugHTML="";
  if(suggestions.length){
    sugHTML=`<div style="margin-top:24px"><div class="eyebrow">Suggested links</div>
      <div class="muted" style="font-size:12px;margin:4px 0 10px">Cross-platform names that look like the same person. Merge only if you're sure.</div>
      <div class="col gap6">`+
      suggestions.map(([a,b])=>`<div class="row between center" style="background:var(--panel);border:1px solid var(--border);border-radius:8px;padding:8px 12px">
        <span style="font-size:13.5px"><b>${esc(a.name)}</b> <span class="faint">${a.platforms.join('/')}</span> <span class="faint">↔</span> <b>${esc(b.name)}</b> <span class="faint">${b.platforms.join('/')}</span></span>
        <button class="btn btn-gold sugMerge" data-a="${esc(a.canon)}" data-b="${esc(b.canon)}" style="padding:6px 12px">Merge</button></div>`).join('')+
      `</div></div>`;
  }

  return `
    ${state.groups.length?`<div class="eyebrow">Merged managers</div><div class="col gap8" style="margin:8px 0 22px">${groupsHTML}</div>`:''}
    <div class="row between center wrap-fl gap8">
      <div class="eyebrow">Unlinked names</div>
      <button class="btn btn-gold" id="mergeBtn" disabled style="opacity:.5">Merge selected (0)</button>
    </div>
    <div class="muted" style="font-size:12px;margin:4px 0 10px">Click any name to rename it. Tick two or more that are the same person, then Merge to count them as one manager everywhere.</div>
    <div class="col gap6">${singlesHTML}</div>
    ${sugHTML}`;
}

function bindManagers(d){
  const ids=rawIdentities(d.rawAll); const byCanon={}; ids.forEach(i=>byCanon[i.canon]=i);
  const pull=(canon)=>{ state.groups.forEach(g=>g.members=g.members.filter(c=>c!==canon)); };
  const clean=()=>{ state.groups=state.groups.filter(g=>g.members.length>=2); };
  const createGroup=(members)=>{ members.forEach(pull); 
    state.groups.push({id:String(Date.now())+Math.floor(Math.random()*1000),name:defaultGroupName(members,byCanon),members:[...new Set(members)]});
    clean(); save(); renderAll(); };

  const btn=document.getElementById("mergeBtn");
  const updateBtn=()=>{ if(!btn) return; btn.disabled=mergeSel.size<2; btn.style.opacity=mergeSel.size<2?.5:1; btn.textContent=`Merge selected (${mergeSel.size})`; };
  document.querySelectorAll(".mSel").forEach(cb=>{
    cb.checked=mergeSel.has(cb.getAttribute("data-canon"));
    cb.onchange=()=>{ const c=cb.getAttribute("data-canon"); if(cb.checked) mergeSel.add(c); else mergeSel.delete(c); updateBtn(); };
  });
  if(btn) btn.onclick=()=>{ if(mergeSel.size>=2) createGroup([...mergeSel]); };

  document.querySelectorAll(".grpName").forEach(inp=>{ inp.onchange=()=>{ const g=state.groups.find(x=>x.id===inp.getAttribute("data-id")); if(g){ g.name=inp.value.trim()||g.name; save(); renderAll(); } }; });
  document.querySelectorAll(".grpRm").forEach(b=>{ b.onclick=()=>{ const g=state.groups.find(x=>x.id===b.getAttribute("data-id")); if(g){ g.members=g.members.filter(c=>c!==b.getAttribute("data-canon")); clean(); save(); renderAll(); } }; });
  document.querySelectorAll(".grpAdd").forEach(sel=>{ sel.onchange=()=>{ const g=state.groups.find(x=>x.id===sel.getAttribute("data-id")); const c=sel.value; if(g&&c){ pull(c); if(!g.members.includes(c)) g.members.push(c); save(); renderAll(); } }; });
  document.querySelectorAll(".grpDel").forEach(b=>{ b.onclick=()=>{ state.groups=state.groups.filter(x=>x.id!==b.getAttribute("data-id")); save(); renderAll(); }; });
  document.querySelectorAll(".sugMerge").forEach(b=>{ b.onclick=()=>createGroup([b.getAttribute("data-a"),b.getAttribute("data-b")]); });

  document.querySelectorAll(".nameEdit").forEach(inp=>{
    inp.onchange=()=>{ const c=inp.getAttribute("data-canon"), orig=inp.getAttribute("data-orig"), v=inp.value.trim();
      if(!v||v===orig) delete state.renames[c]; else state.renames[c]=v;
      save(); renderAll(); };
    inp.onkeydown=(e)=>{ if(e.key==="Enter") inp.blur(); };
  });
  document.querySelectorAll(".resetLink").forEach(b=>{ b.onclick=()=>{ delete state.renames[b.getAttribute("data-canon")]; save(); renderAll(); }; });
}

function emptyMsg(msg){ return `<div class="panel" style="padding:28px;text-align:center;color:var(--muted);font-size:14px">${esc(msg)}</div>`; }
function emptyState(){
  return `<div class="panel" style="padding:36px;text-align:center;margin-top:18px">
    <div style="font-family:var(--display);font-size:22px">Your record book is empty</div>
    <div class="muted" style="font-size:14px;margin:8px auto 0;max-width:440px;line-height:1.6">
      Paste your Sleeper league ID above to pull every season automatically, then add any ESPN or Yahoo years. Everything saves between visits.</div></div>`;
}

function renderAll(){
  const d=derived();
  renderChips(); renderEspnList(); renderManualList(); renderStats(d); renderTabs(d); renderContent(d);
}

/* ====================== EVENTS ====================== */
function addSleeper(){
  const v=$("sleeperId").value.trim().replace(/\D/g,""); $("sleeperId").value="";
  if(!v||state.leagueIds.includes(v)) return;
  state.leagueIds.push(v); save(); loadSleeper();
}
$("addSleeper").onclick=addSleeper;
$("sleeperId").addEventListener("keydown",e=>{ if(e.key==="Enter") addSleeper(); });

$("toggleEspn").onclick=()=>$("espnForm").classList.toggle("hidden");
$("espnCancel").onclick=()=>$("espnForm").classList.add("hidden");
function espnUrl(){
  const id=$("espnLeague").value.trim(), y=$("espnYear").value.trim();
  if(!id||!y) return "";
  return Number(y)<=2017
    ? `https://lm-api-reads.fantasy.espn.com/apis/v3/games/ffl/leagueHistory/${id}?seasonId=${y}&view=mTeam&view=mMatchupScore&view=mSettings&view=mStandings`
    : `https://lm-api-reads.fantasy.espn.com/apis/v3/games/ffl/seasons/${y}/segments/0/leagues/${id}?view=mTeam&view=mMatchupScore&view=mSettings&view=mStandings`;
}
function updateEspnLink(){
  const url=espnUrl(); const a=$("espnLink"), hint=$("espnLinkHint");
  if(url){ a.href=url; hint.classList.add("hidden"); } else { a.href="#"; hint.classList.remove("hidden"); }
}
$("espnLeague").addEventListener("input",updateEspnLink);
$("espnYear").addEventListener("input",updateEspnLink);
$("espnSave").onclick=()=>{
  const id=$("espnLeague").value.trim().replace(/\D/g,""), y=$("espnYear").value.trim().replace(/\D/g,""), raw=$("espnRaw").value.trim();
  const msg=$("espnMsg");
  if(!id||!y){ msg.textContent="Enter your ESPN league ID and the season year first."; msg.classList.remove("hidden"); return; }
  try{
    const seasons=processEspn(raw,id);
    if(!seasons.length){ msg.textContent="That parsed, but no teams were found. Make sure you copied the whole response."; msg.classList.remove("hidden"); return; }
    state.espnImports=state.espnImports.filter(e=>!(e.leagueId===id&&e.year===y));
    state.espnImports.push({id:`espn-${Date.now()}`,leagueId:id,year:y,raw});
    save(); $("espnForm").classList.add("hidden"); $("espnRaw").value=""; msg.classList.add("hidden"); renderAll();
  }catch(e){ msg.textContent="That doesn't look like valid ESPN JSON. Copy everything from the opened tab and try again."; msg.classList.remove("hidden"); }
};

$("toggleManual").onclick=()=>$("manualForm").classList.toggle("hidden");
$("manCancel").onclick=()=>$("manualForm").classList.add("hidden");
$("manSave").onclick=()=>{
  const season=$("manYear").value.trim(), platform=$("manPlatform").value, champion=$("manChamp").value.trim(), runnerUp=$("manRunner").value.trim();
  if(!season||!champion){ return; }
  const standings=$("manRows").value.split("\n").map(l=>l.trim()).filter(Boolean).map(l=>{
    const p=l.split(",").map(x=>x.trim());
    return {name:p[0],wins:+p[1]||0,losses:+p[2]||0,ties:+p[3]||0,pf:+p[4]||0};
  });
  state.manual.push({id:`man-${Date.now()}`,season,platform,champion,runnerUp,standings,leagueName:`${platform} ${season}`});
  save(); $("manualForm").classList.add("hidden");
  ["manYear","manChamp","manRunner","manRows"].forEach(i=>$(i).value="");
  renderAll();
};

/* ====================== BOOT ====================== */
load();
renderAll();
if(state.leagueIds.length) loadSleeper();
</script>
</body>
</html>
)
