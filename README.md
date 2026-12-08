<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#101a32">
<title>Cricket Career Tracker | Your game. Your journey.</title>
<style>
:root{--navy:#101a32;--navy2:#1b2b4b;--gold:#efbd55;--paper:#f4f6fa;--ink:#18243b;--muted:#718096;--line:#e5e9f1;--white:#fff;--green:#16865b}
*{box-sizing:border-box}html{scroll-behavior:smooth}body{margin:0;background:var(--paper);color:var(--ink);font-family:Inter,Arial,sans-serif}
header{background:linear-gradient(125deg,#0e1830,#20365d);color:#fff;padding:24px max(18px,calc((100% - 1120px)/2))}
.top{display:flex;align-items:center;justify-content:space-between;gap:16px}.brand{display:flex;align-items:center;gap:12px}.mark{width:48px;height:48px;border-radius:15px;background:var(--gold);display:grid;place-items:center;color:var(--navy);font-size:26px}.brand h1{font-size:21px;margin:0;letter-spacing:.2px}.brand p{margin:5px 0 0;color:#d4deef;font-size:12px}
.top-tag{border:1px solid #ffffff38;border-radius:30px;padding:8px 12px;color:#f6dfb1;font-size:12px}
.hero{max-width:1120px;margin:0 auto;padding:52px 18px 42px;display:grid;grid-template-columns:1.2fr .8fr;gap:28px;align-items:center}
.hero h2{font-size:clamp(34px,5vw,56px);line-height:1.04;margin:0 0 16px;letter-spacing:-1.8px}.hero h2 span{color:var(--gold)}.hero p{color:#d6dfed;line-height:1.65;max-width:560px}
.hero-actions{display:flex;gap:10px;flex-wrap:wrap;margin-top:22px}.hero-card{background:#ffffff12;border:1px solid #ffffff2b;border-radius:22px;padding:22px;backdrop-filter:blur(5px)}.hero-card .big{font-size:54px}.hero-card h3{margin:8px 0;color:#fff}.hero-card p{font-size:13px;margin:0;color:#d4deef}
.btn{border:0;border-radius:11px;padding:12px 17px;background:var(--navy);color:#fff;font-weight:700;cursor:pointer;text-decoration:none;display:inline-flex;align-items:center;justify-content:center;gap:7px}.btn.gold{background:var(--gold);color:var(--navy)}.btn.ghost{background:#ffffff16;color:#fff;border:1px solid #ffffff45}.btn.soft{background:#edf1f8;color:var(--navy)}.btn.red{background:#a73535}
nav{position:sticky;top:0;z-index:10;background:#fff;border-bottom:1px solid var(--line);display:flex;gap:7px;overflow-x:auto;padding:10px max(12px,calc((100% - 1120px)/2))}
nav button{white-space:nowrap;border:0;border-radius:25px;padding:10px 14px;background:#f0f2f7;color:#3e4a60;font-weight:700;cursor:pointer}nav button.active{background:var(--navy);color:white}
main{max-width:1120px;margin:26px auto;padding:0 16px 42px}.page{display:none}.page.active{display:block}.section-head{display:flex;justify-content:space-between;align-items:end;gap:15px;margin-bottom:17px}.section-head h2{margin:0;font-size:25px}.section-head p{margin:6px 0 0;color:var(--muted);font-size:13px}
.grid{display:grid;grid-template-columns:repeat(4,minmax(0,1fr));gap:13px}.card{background:#fff;border:1px solid var(--line);border-radius:17px;padding:18px;box-shadow:0 5px 18px #15264a08;margin-bottom:14px}.stat small{color:var(--muted);font-weight:700}.stat strong{display:block;font-size:29px;color:var(--navy);margin-top:8px}.stat em{font-style:normal;color:var(--muted);font-size:11px}
label{display:block;margin:12px 0 6px;color:#4c5870;font-size:12px;font-weight:700}input,select,textarea{width:100%;border:1px solid #d8dfeb;border-radius:10px;padding:12px;font:inherit;font-size:14px;background:#fff;color:var(--ink)}input:focus,select:focus{outline:2px solid #efbd5570;border-color:#d5a43d}.fields{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:12px}
.note{padding:13px 15px;border-radius:11px;background:#fff7e6;border-left:4px solid var(--gold);font-size:12px;line-height:1.6;color:#65501f}.muted{color:var(--muted);font-size:13px}.record{padding:13px 0;border-top:1px solid var(--line);line-height:1.6}.record:first-child{border-top:0}.tag{display:inline-block;background:#edf1f8;border-radius:20px;padding:4px 8px;font-size:11px;color:#40506d;margin:2px}
.progress{height:9px;background:#e9edf4;border-radius:10px;overflow:hidden;margin:8px 0 16px}.progress span{display:block;height:100%;background:var(--green);width:0}
.video-card{display:flex;align-items:center;justify-content:space-between;gap:16px}.video-card h3{margin:0 0 6px;font-size:16px}.video-card p{margin:0;color:var(--muted);font-size:13px;line-height:1.5}
canvas{width:100%;height:230px;border:1px solid var(--line);border-radius:12px}
footer{background:var(--navy);color:#d2d9e6;padding:28px 18px;text-align:center;font-size:12px}footer strong{color:var(--gold)}
@media(max-width:760px){.hero{grid-template-columns:1fr;padding-top:35px}.hero-card{display:none}.grid{grid-template-columns:repeat(2,minmax(0,1fr))}.section-head{align-items:flex-start;flex-direction:column}}
@media(max-width:480px){.fields{grid-template-columns:1fr}.top-tag{display:none}.brand h1{font-size:18px}.grid{gap:9px}.card{padding:14px}.stat strong{font-size:24px}.video-card{align-items:flex-start;flex-direction:column}}
</style>
</head>
<body>
<header>
  <div class="top">
    <div class="brand"><div class="mark">🏏</div><div><h1>CRICKET CAREER TRACKER</h1><p>YOUR GAME. YOUR JOURNEY.</p></div></div>
    <div class="top-tag">PLAYER DEVELOPMENT PLATFORM</div>
  </div>
  <div class="hero">
    <div>
      <h2>Every match tells<br><span>your story.</span></h2>
      <p>Track your cricket performances, celebrate your milestones, learn new skills and discover places to look for junior cricket opportunities — all in one place.</p>
      <div class="hero-actions"><button class="btn gold" onclick="showPage('matches')">＋ Add your first match</button><button class="btn ghost" onclick="showPage('learn')">Explore learning centre</button></div>
    </div>
    <div class="hero-card"><div class="big">🏆</div><h3>Improve one match at a time</h3><p>Record your progress, understand your numbers and keep working on your game.</p></div>
  </div>
</header>
<nav id="nav">
<button class="active" data-page="dashboard">Dashboard</button><button data-page="profile">Player Profile</button><button data-page="matches">Matches</button><button data-page="analytics">Analytics</button><button data-page="trials">Trial Finder</button><button data-page="achievements">Achievements</button><button data-page="learn">Learning Centre</button>
</nav>
<main>
<section class="page active" id="dashboard">
<div class="section-head"><div><h2>Performance overview</h2><p>Your cricket journey at a glance.</p></div><button class="btn" onclick="showPage('matches')">＋ Add match</button></div>
<div class="grid">
<div class="card stat"><small>MATCHES</small><strong id="dMatches">0</strong><em>Recorded matches</em></div>
<div class="card stat"><small>TOTAL RUNS</small><strong id="dRuns">0</strong><em>Career runs entered</em></div>
<div class="card stat"><small>WICKETS</small><strong id="dWickets">0</strong><em>Career wickets entered</em></div>
<div class="card stat"><small>BATTING AVERAGE</small><strong id="dAverage">0.00</strong><em>Runs per dismissal*</em></div>
</div>
<div class="grid" style="margin-top:2px">
<div class="card stat"><small>STRIKE RATE</small><strong id="dStrike">0.00</strong><em>Runs per 100 balls</em></div>
<div class="card stat"><small>BOWLING ECONOMY</small><strong id="dEconomy">0.00</strong><em>Runs per over</em></div>
<div class="card stat"><small>HIGHEST SCORE</small><strong id="dHigh">0</strong><em>Personal best</em></div>
<div class="card stat"><small>50s + 100s</small><strong id="dMilestones">0</strong><em>Half-centuries and centuries</em></div>
</div>
<div class="card"><h3 style="margin:0 0 12px">Recent matches</h3><div id="recent" class="muted">No matches yet. Add your first match to start tracking.</div></div>
<div class="note">*For this simple tracker, not-out innings are excluded from dismissals. Your statistics are only as accurate as the match information you enter.</div>
</section>

<section class="page" id="profile">
<div class="section-head"><div><h2>Player profile</h2><p>Create your cricket identity.</p></div></div>
<div class="card">
<div class="fields"><div><label>PLAYER NAME</label><input id="pName" placeholder="Your name"></div><div><label>JERSEY NUMBER</label><input id="pJersey" type="number" min="0" placeholder="e.g. 17"></div><div><label>AGE GROUP</label><select id="pAge"><option>Under 14</option><option>Under 16</option><option>Under 19</option><option>Open age</option></select></div><div><label>PLAYING ROLE</label><select id="pRole"><option>All-rounder</option><option>Batter</option><option>Bowler</option><option>Wicketkeeper-batter</option></select></div><div><label>BATTING STYLE</label><select id="pBat"><option>Right-hand bat</option><option>Left-hand bat</option></select></div><div><label>BOWLING STYLE</label><input id="pBowl" placeholder="e.g. Right-arm medium"></div></div>
<button class="btn gold" onclick="saveProfile()">Save player profile</button><p id="profileMsg" class="muted"></p>
</div>
<div class="card"><h3 style="margin-top:0">Your player card</h3><div id="playerCard" class="muted">Save your profile to see your player card here.</div></div>
</section>

<section class="page" id="matches">
<div class="section-head"><div><h2>Match centre</h2><p>Record your batting and bowling performances.</p></div></div>
<div class="card">
<div class="fields"><div><label>OPPONENT / MATCH</label><input id="mOpponent" placeholder="e.g. School XI"></div><div><label>DATE</label><input id="mDate" type="date"></div><div><label>SEASON</label><input id="mSeason" placeholder="e.g. 2026 season"></div><div><label>RUNS SCORED</label><input id="mRuns" type="number" min="0" value="0"></div><div><label>BALLS FACED</label><input id="mBalls" type="number" min="0" value="0"></div><div><label>BATTING RESULT</label><select id="mDismissal"><option value="out">Out</option><option value="notout">Not out</option><option value="didnot">Did not bat</option></select></div><div><label>WICKETS TAKEN</label><input id="mWickets" type="number" min="0" max="10" value="0"></div><div><label>OVERS BOWLED (e.g. 3.2)</label><input id="mOvers" type="number" min="0" step="0.1" value="0"></div><div><label>RUNS CONCEDED</label><input id="mConceded" type="number" min="0" value="0"></div><div><label>NOTES (OPTIONAL)</label><input id="mNotes" placeholder="e.g. opening batter"></div></div>
<button class="btn gold" onclick="addMatch()">Save match performance</button><span id="matchMsg" class="muted" style="margin-left:10px"></span>
</div>
<div class="card"><h3 style="margin-top:0">Your match history</h3><div id="matchList" class="muted">No match records yet.</div></div>
</section>

<section class="page" id="analytics">
<div class="section-head"><div><h2>Performance analytics</h2><p>Look for patterns and track your improvement.</p></div></div>
<div class="grid">
<div class="card stat"><small>RUNS PER MATCH</small><strong id="aRPM">0.00</strong></div><div class="card stat"><small>FIFTIES</small><strong id="aFifties">0</strong></div><div class="card stat"><small>HUNDREDS</small><strong id="aHundreds">0</strong></div><div class="card stat"><small>5-WICKET HAULS</small><strong id="aFive">0</strong></div>
</div>
<div class="card"><h3 style="margin:0 0 12px">Runs by match</h3><canvas id="runsChart" width="900" height="250"></canvas></div>
<div class="card"><h3 style="margin:0 0 8px">Personal progress indicators</h3><p class="muted">Matches with 20 or more runs: <b id="consistency">0%</b></p><div class="progress"><span id="consistencyBar"></span></div><p class="muted">Matches with at least one wicket: <b id="wicketImpact">0%</b></p><div class="progress"><span id="wicketBar"></span></div><div class="note">These are personal tracking indicators, not official cricket ratings, selection scores or predictions.</div></div>
</section>

<section class="page" id="trials">
<div class="section-head"><div><h2>Junior cricket trial finder</h2><p>Find announcements and academies to investigate.</p></div></div>
<div class="card"><label>ENTER YOUR CITY OR AREA</label><input id="trialArea" value="Patancheru, Telangana"><button class="btn gold" onclick="searchTrials()">Search opportunities</button>
<div class="record"><a id="googleTrials" target="_blank" rel="noopener">Search junior cricket trials</a></div><div class="record"><a id="academySearch" target="_blank" rel="noopener">Find cricket academies on Maps</a></div><div class="record"><a href="https://www.bcci.tv/" target="_blank" rel="noopener">Visit BCCI official website</a></div>
<div class="note">These are search links, not verified or live trial listings. Confirm the organiser, age eligibility, date and venue with a parent/guardian and your coach. Do not pay unknown contacts or send identity documents based only on social-media messages.</div>
</div>
</section>

<section class="page" id="achievements">
<div class="section-head"><div><h2>Achievements</h2><p>Your milestones deserve to be recorded.</p></div></div>
<div class="grid"><div class="card stat"><small>PERSONAL BEST</small><strong id="bestScore">0</strong></div><div class="card stat"><small>FIFTIES</small><strong id="fiftyCount">0</strong></div><div class="card stat"><small>CENTURIES</small><strong id="hundredCount">0</strong></div><div class="card stat"><small>5-WICKET HAULS</small><strong id="fiveWickets">0</strong></div></div>
<div class="card"><h3 style="margin-top:0">Season summaries</h3><div id="seasonSummary" class="muted">Add matches to build your season summary.</div></div>
</section>

<section class="page" id="learn">
<div class="section-head"><div><h2>Learning centre</h2><p>Build your skills one practice session at a time.</p></div></div>
<div class="card video-card"><div><h3>🏏 Batting technique</h3><p>Grip, stance, balance, footwork and shot selection.</p></div><a target="_blank" rel="noopener" href="https://www.youtube.com/results?search_query=beginner+cricket+batting+technique+coaching">Find videos ↗</a></div>
<div class="card video-card"><div><h3>🎯 Bowling skills</h3><p>Run-up rhythm, balance, line, length and bowling basics.</p></div><a target="_blank" rel="noopener" href="https://www.youtube.com/results?search_query=beginner+cricket+bowling+technique+coaching">Find videos ↗</a></div>
<div class="card video-card"><div><h3>🧠 Handling match pressure</h3><p>Focus, confidence, match nerves and between-ball routines.</p></div><a target="_blank" rel="noopener" href="https://www.youtube.com/results?search_query=cricket+mental+skills+handling+pressure+junior+players">Find videos ↗</a></div>
<div class="card video-card"><div><h3>🧤 Fielding and catching</h3><p>Ready position, catching basics and ground-fielding drills.</p></div><a target="_blank" rel="noopener" href="https://www.youtube.com/results?search_query=cricket+fielding+catching+drills+beginners">Find videos ↗</a></div>
<div class="card"><h3 style="margin-top:0">A simple reset between balls</h3><ol class="muted" style="line-height:1.9"><li>Take one comfortable, steady breath.</li><li>Choose one simple plan for the next ball.</li><li>Focus on the ball in front of you.</li><li>After the ball, reset and prepare again.</li></ol><p class="muted">Learn technique with a qualified coach and practise age-appropriate drills.</p></div>
</section>

<div class="card" style="margin-top:24px"><h3 style="margin-top:0">Your data belongs to you</h3><p class="muted">This starter website saves your profile and match records in this browser on this device. Export a backup regularly. It does not yet have accounts, cloud sync, verified trial feeds or a server.</p><button class="btn soft" onclick="exportData()">Download data backup</button> <button class="btn red" onclick="clearMatches()">Clear match records</button></div>
</main>
<footer><strong>CRICKET CAREER TRACKER</strong><br>Track your game. Learn. Improve. Keep going.<br><br>Independent practice project • Not affiliated with BCCI or any cricket association.</footer>
<script>
const KEY='cctWebsiteV1';let data={profile:{},matches:[]};
function el(id){return document.getElementById(id)}
function showPage(id){document.querySelectorAll('.page').forEach(p=>p.classList.toggle('active',p.id===id));document.querySelectorAll('nav button').forEach(b=>b.classList.toggle('active',b.dataset.page===id));window.scrollTo({top:document.querySelector('nav').offsetTop,behavior:'smooth'});}
document.querySelectorAll('nav button').forEach(b=>b.addEventListener('click',()=>showPage(b.dataset.page)));
function save(){localStorage.setItem(KEY,JSON.stringify(data))}
function load(){try{let d=JSON.parse(localStorage.getItem(KEY));if(d)data=d}catch(e){}let p=data.profile||{};[['pName','name'],['pJersey','jersey'],['pAge','age'],['pRole','role'],['pBat','bat'],['pBowl','bowl']].forEach(([id,k])=>{if(p[k]!==undefined)el(id).value=p[k]});searchTrials();render()}
function saveProfile(){data.profile={name:el('pName').value.trim(),jersey:el('pJersey').value,age:el('pAge').value,role:el('pRole').value,bat:el('pBat').value,bowl:el('pBowl').value.trim()};save();el('profileMsg').textContent='Profile saved in this browser.';render()}
function oversBalls(v){let s=String(v||0),a=s.split('.'),o=Number(a[0]||0),b=Number(a[1]||0);if(b>5)throw Error('Overs notation must end in 0 to 5 balls, for example 3.2.');return o*6+b}
function addMatch(){try{let m={opponent:el('mOpponent').value.trim()||'Unnamed match',date:el('mDate').value||new Date().toISOString().slice(0,10),season:el('mSeason').value.trim()||'Unspecified season',runs:Math.max(0,+el('mRuns').value||0),balls:Math.max(0,+el('mBalls').value||0),dismissal:el('mDismissal').value,wickets:Math.max(0,+el('mWickets').value||0),overs:Math.max(0,+el('mOvers').value||0),conceded:Math.max(0,+el('mConceded').value||0),notes:el('mNotes').value.trim()};m.bowlingBalls=oversBalls(m.overs);if(m.bowlingBalls===0&&m.conceded>0)throw Error('Enter overs bowled if you have runs conceded.');if(m.dismissal==='didnot'){m.runs=0;m.balls=0}data.matches.push(m);save();render();el('matchMsg').textContent='Match saved successfully.';['mOpponent','mSeason','mNotes'].forEach(id=>el(id).value='')}catch(e){el('matchMsg').textContent=e.message}}
function getStats(){let ms=data.matches,runs=ms.reduce((a,m)=>a+m.runs,0),w=ms.reduce((a,m)=>a+m.wickets,0),outs=ms.filter(m=>m.dismissal==='out').length,balls=ms.reduce((a,m)=>a+m.balls,0),bb=ms.reduce((a,m)=>a+m.bowlingBalls,0),con=ms.reduce((a,m)=>a+m.conceded,0);return{ms,runs,w,avg:outs?runs/outs:runs,sr:balls?100*runs/balls:0,econ:bb?6*con/bb:0,high:Math.max(0,...ms.map(m=>m.runs)),fifty:ms.filter(m=>m.runs>=50&&m.runs<100).length,hundred:ms.filter(m=>m.runs>=100).length,five:ms.filter(m=>m.wickets>=5).length}}
function esc(s){return String(s).replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]))}
function render(){
  let s=getStats();
  [['dMatches',s.ms.length],['dRuns',s.runs],['dWickets',s.w],['dAverage',s.avg.toFixed(2)],['dStrike',s.sr.toFixed(2)],['dEconomy',s.econ.toFixed(2)],['dHigh',s.high],['dMilestones',s.fifty+s.hundred],['aRPM',s.ms.length?(s.runs/s.ms.length).toFixed(2):'0.00'],['aFifties',s.fifty],['aHundreds',s.hundred],['aFive',s.five],['bestScore',s.high],['fiftyCount',s.fifty],['hundredCount',s.hundred],['fiveWickets',s.five]].forEach(([id,v])=>{if(el(id))el(id).textContent=v});
  let recent=s.ms.slice(-4).reverse();
  el('recent').innerHTML=recent.length?recent.map(m=>`<div class="record"><b>${esc(m.opponent)}</b> — ${m.runs} runs, ${m.wickets} wickets <span class="tag">${esc(m.date)}</span></div>`).join(''):'No matches yet. Add your first match to start tracking.';
  el('matchList').innerHTML=s.ms.length?s.ms.map((m,i)=>({m,i})).reverse().map(({m,i})=>`<div class="record"><b>${esc(m.opponent)}</b> <span class="tag">${esc(m.date)}</span><br>${m.runs} runs from ${m.balls} balls • ${m.wickets} wickets • ${m.overs} overs<br><small>${esc(m.season)}${m.notes?' • '+esc(m.notes):''}</small><br><button class="btn red" style="padding:7px 10px;margin-top:8px" onclick="deleteMatch(${i})">Delete</button><
