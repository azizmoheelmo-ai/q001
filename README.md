<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Grammar Quiz — Badr Secondary School</title>
<style>
*{box-sizing:border-box;margin:0;padding:0}
body{font-family:system-ui,-apple-system,sans-serif;background:#F0F4F8;min-height:100vh}

.screen{display:none}
.screen.active{display:block}

/* welcome */
.welcome-wrap{min-height:100vh;display:flex;align-items:center;justify-content:center;padding:1.5rem}
.welcome-card{width:100%;max-width:480px;background:#fff;border-radius:16px;overflow:hidden;box-shadow:0 4px 24px rgba(0,0,0,.1)}
.wc-header{background:#0D4F6C;padding:2rem 1.75rem;color:#fff;text-align:center}
.wc-header h1{font-size:20px;font-weight:600;margin-bottom:6px}
.wc-header p{font-size:13px;opacity:.8}
.wc-body{padding:1.75rem}
.wc-body label{font-size:13px;color:#555;display:block;margin-bottom:5px;font-weight:500}
.wc-body input{width:100%;padding:.65rem .9rem;border:1.5px solid #ddd;border-radius:8px;font-size:14px;margin-bottom:1.1rem;outline:none;transition:border-color .2s}
.wc-body input:focus{border-color:#0D4F6C}
.rules{background:#F5F9FB;border-radius:10px;padding:1rem 1.1rem;margin-bottom:1.25rem;border:1px solid #D6EAF2}
.rules h3{font-size:13px;font-weight:600;color:#0D4F6C;margin-bottom:.6rem}
.rule-item{display:flex;align-items:flex-start;gap:8px;font-size:13px;color:#444;margin-bottom:6px;line-height:1.5}
.rule-dot{width:6px;height:6px;border-radius:50%;background:#0D4F6C;margin-top:5px;flex-shrink:0}
.btn-start{width:100%;padding:.8rem;background:#0D4F6C;color:#fff;border:none;border-radius:10px;font-size:15px;font-weight:600;cursor:pointer;transition:background .2s}
.btn-start:hover{background:#0a3d56}

/* quiz */
.quiz-topbar{display:flex;align-items:center;justify-content:space-between;padding:.75rem 1.25rem;background:#fff;border-bottom:1px solid #e8e8e8;position:sticky;top:0;z-index:10;box-shadow:0 2px 8px rgba(0,0,0,.06)}
.topbar-left{font-size:13px;font-weight:600;color:#0D4F6C}
.timer{font-size:15px;font-weight:700;color:#0D4F6C;background:#E8F4F8;padding:.3rem .9rem;border-radius:20px;border:1.5px solid #B8D9E8}
.timer.warn{color:#A32D2D;background:#FCEBEB;border-color:#F09595}
.topbar-right{font-size:12px;color:#888;font-weight:500}

.violation-bar{background:#FEF3CD;border-bottom:1px solid #FAC775;padding:.5rem 1.25rem;font-size:12.5px;color:#7a5200;display:none;align-items:center;gap:8px}
.violation-bar.show{display:flex}
.vcount{background:#C8860A;color:#fff;border-radius:10px;padding:2px 8px;font-size:11px;font-weight:700}

.quiz-content{max-width:660px;margin:0 auto;padding:1.25rem}
.prog-label{display:flex;justify-content:space-between;font-size:12px;color:#888;margin-bottom:5px}
.prog-track{height:6px;background:#E0E0E0;border-radius:3px;overflow:hidden;margin-bottom:1.25rem}
.prog-fill{height:100%;background:#0D4F6C;border-radius:3px;transition:width .3s}

.q-card{background:#fff;border-radius:14px;padding:1.5rem;box-shadow:0 2px 12px rgba(0,0,0,.07);margin-bottom:1rem}
.q-meta{display:flex;align-items:center;gap:.6rem;margin-bottom:1rem}
.q-badge{background:#0D4F6C;color:#fff;border-radius:50%;width:30px;height:30px;display:flex;align-items:center;justify-content:center;font-size:13px;font-weight:700;flex-shrink:0}
.q-topic{font-size:11px;background:#E8F4F8;color:#0D4F6C;padding:4px 10px;border-radius:20px;font-weight:600}
.q-text{font-size:15px;color:#1a1a1a;line-height:1.65;margin-bottom:1.25rem;font-weight:500}
.opts-grid{display:grid;gap:9px}
.opt-btn{display:flex;align-items:center;gap:10px;padding:.7rem 1rem;border:1.5px solid #E0E0E0;border-radius:10px;cursor:pointer;font-size:14px;color:#333;background:#FAFAFA;text-align:left;transition:all .15s;width:100%}
.opt-btn:hover{border-color:#0D4F6C;background:#F0F9FF}
.opt-btn.selected{border-color:#0D4F6C;background:#E8F4F8;color:#0D4F6C;font-weight:500}
.opt-circle{width:24px;height:24px;border-radius:50%;border:2px solid #CCC;display:flex;align-items:center;justify-content:center;font-size:11px;font-weight:700;flex-shrink:0;color:#999;transition:all .15s}
.opt-btn.selected .opt-circle{background:#0D4F6C;border-color:#0D4F6C;color:#fff}

.nav-row{display:flex;justify-content:space-between;align-items:flex-start;gap:.75rem}
.q-dots{display:flex;flex-wrap:wrap;gap:5px;max-width:320px}
.q-dot{width:24px;height:24px;border-radius:50%;border:1.5px solid #CCC;font-size:10px;display:flex;align-items:center;justify-content:center;cursor:pointer;color:#999;font-weight:600;transition:all .12s}
.q-dot.done{background:#0D4F6C;color:#fff;border-color:#0D4F6C}
.q-dot.current{border-color:#0D4F6C;color:#0D4F6C;font-weight:700}
.q-dot.current.done{background:#0D4F6C;color:#fff}
.nav-btns{display:flex;gap:8px;align-items:center;flex-shrink:0}
.btn-nav{padding:.55rem 1.1rem;border:1.5px solid #CCC;border-radius:8px;background:#fff;font-size:13px;cursor:pointer;color:#555;font-weight:500}
.btn-nav:hover{border-color:#0D4F6C;color:#0D4F6C}
.btn-nav:disabled{opacity:.3;cursor:not-allowed}
.btn-submit-q{padding:.55rem 1.1rem;background:#0D4F6C;color:#fff;border:none;border-radius:8px;font-size:13px;font-weight:600;cursor:pointer;display:none}
.btn-submit-q:hover{background:#0a3d56}

/* overlays */
.overlay{position:fixed;top:0;left:0;right:0;bottom:0;background:rgba(0,0,0,.55);display:none;align-items:center;justify-content:center;z-index:999;padding:1rem}
.overlay.show{display:flex}
.overlay-card{background:#fff;border-radius:16px;padding:2rem 1.75rem;max-width:380px;width:100%;text-align:center;box-shadow:0 8px 40px rgba(0,0,0,.18)}
.overlay-card h2{font-size:18px;font-weight:700;color:#1a1a1a;margin-bottom:.5rem}
.overlay-card p{font-size:13.5px;color:#555;margin-bottom:1.25rem;line-height:1.6}
.ov-icon{font-size:40px;margin-bottom:.75rem}
.ov-note{font-size:12px;color:#888;margin-bottom:1rem}
.btn-ov{padding:.7rem 1.5rem;border:none;border-radius:10px;font-size:14px;font-weight:600;cursor:pointer}
.btn-ov.primary{background:#0D4F6C;color:#fff}
.btn-ov.secondary{background:#F0F0F0;color:#444;border:1px solid #ddd}
.btn-ov:hover{opacity:.9}
.ov-row{display:flex;gap:8px;justify-content:center}

/* result */
.result-wrap{max-width:600px;margin:0 auto;padding:1.5rem}
.result-header{background:linear-gradient(135deg,#0D4F6C,#1a7a9e);border-radius:16px;padding:2rem;color:#fff;text-align:center;margin-bottom:1rem;box-shadow:0 4px 20px rgba(13,79,108,.3)}
.result-name{font-size:13px;opacity:.8;margin-bottom:.5rem}
.score-big{font-size:58px;font-weight:700;line-height:1}
.score-pct{font-size:16px;opacity:.85;margin-top:.25rem}
.grade-badge{display:inline-block;margin-top:.75rem;padding:.4rem 1.25rem;border-radius:20px;background:rgba(255,255,255,.2);font-size:14px;font-weight:700;letter-spacing:.5px}
.stats-row{display:grid;grid-template-columns:1fr 1fr 1fr;gap:10px;margin-bottom:1rem}
.stat-card{background:#fff;border-radius:12px;padding:.9rem;text-align:center;box-shadow:0 2px 10px rgba(0,0,0,.07)}
.stat-val{font-size:22px;font-weight:700;color:#1a1a1a}
.stat-lbl{font-size:11px;color:#888;margin-top:2px;font-weight:500}
.vreport{background:#FEF3CD;border:1px solid #FAC775;border-radius:10px;padding:.9rem 1rem;font-size:12.5px;color:#7a5200;margin-bottom:1rem;line-height:1.7}
.review-list{background:#fff;border-radius:14px;overflow:hidden;box-shadow:0 2px 10px rgba(0,0,0,.07);margin-bottom:2rem}
.review-hdr{padding:.75rem 1rem;background:#F5F5F5;font-size:13px;font-weight:600;color:#444;border-bottom:1px solid #EEE}
.review-item{padding:.85rem 1rem;border-bottom:1px solid #F0F0F0;display:flex;align-items:flex-start;gap:.75rem}
.review-item:last-child{border-bottom:none}
.ri-icon{width:22px;height:22px;border-radius:50%;display:flex;align-items:center;justify-content:center;font-size:12px;font-weight:700;flex-shrink:0;margin-top:2px}
.ri-icon.ok{background:#E1F5EE;color:#0F6E56}
.ri-icon.err{background:#FCEBEB;color:#A32D2D}
.ri-q{font-size:13.5px;color:#1a1a1a;line-height:1.5;margin-bottom:3px}
.ri-ans{font-size:12px;color:#888}
.ri-ans .ca{color:#0F6E56;font-weight:600}
.ri-ans .wa{color:#A32D2D;font-weight:600;text-decoration:line-through}
.ri-ans .na{color:#C8860A;font-weight:600}
</style>
</head>
<body>

<!-- WELCOME -->
<div id="screen-welcome" class="screen active">
  <div class="welcome-wrap">
    <div class="welcome-card">
      <div class="wc-header">
        <h1>Grammar Comprehensive Quiz</h1>
        <p>Badr Secondary School &nbsp;|&nbsp; English Department &nbsp;|&nbsp; Grade 12</p>
      </div>
      <div class="wc-body">
        <label>Student Name</label>
        <input type="text" id="inp-name" placeholder="Enter your full name...">
        <label>Class</label>
        <input type="text" id="inp-class" placeholder="e.g. 12/1">
        <div class="rules">
          <h3>Quiz Rules</h3>
          <div class="rule-item"><div class="rule-dot"></div><span>20 questions — one correct answer each</span></div>
          <div class="rule-item"><div class="rule-dot"></div><span>Time limit: <strong>15 minutes</strong></span></div>
          <div class="rule-item"><div class="rule-dot"></div><span>Questions and answers are randomized for each student</span></div>
          <div class="rule-item"><div class="rule-dot"></div><span>Do <strong>not</strong> switch tabs — violations are recorded</span></div>
          <div class="rule-item"><div class="rule-dot"></div><span>Quiz auto-submits when time runs out</span></div>
        </div>
        <button class="btn-start" onclick="startQuiz()">Start Quiz →</button>
      </div>
    </div>
  </div>
</div>

<!-- QUIZ -->
<div id="screen-quiz" class="screen">
  <div class="quiz-topbar">
    <div class="topbar-left" id="tb-name">Student</div>
    <div class="timer" id="timer-display">15:00</div>
    <div class="topbar-right" id="tb-qcount">Q 1 / 20</div>
  </div>
  <div class="violation-bar" id="vbar">
    ⚠️ <span id="vbar-msg">Warning recorded</span>
    <div class="vcount" id="vcount-badge">1</div>
  </div>
  <div class="quiz-content">
    <div class="prog-label"><span id="prog-text">0 of 20 answered</span><span id="prog-pct">0%</span></div>
    <div class="prog-track"><div class="prog-fill" id="prog-fill" style="width:0%"></div></div>
    <div class="q-card" id="q-card"></div>
    <div class="nav-row">
      <div class="q-dots" id="q-dots"></div>
      <div class="nav-btns">
        <button class="btn-nav" id="btn-prev" onclick="prevQ()" disabled>← Prev</button>
        <button class="btn-nav" id="btn-next" onclick="nextQ()">Next →</button>
        <button class="btn-submit-q" id="btn-finish" onclick="confirmSubmit()">Submit Quiz</button>
      </div>
    </div>
  </div>
</div>

<!-- RESULT -->
<div id="screen-result" class="screen">
  <div class="result-wrap">
    <div class="result-header">
      <div class="result-name" id="res-name"></div>
      <div class="score-big" id="res-score">—</div>
      <div class="score-pct" id="res-pct">out of 20</div>
      <div class="grade-badge" id="res-grade">—</div>
    </div>
    <div class="stats-row">
      <div class="stat-card"><div class="stat-val" id="rs-correct">—</div><div class="stat-lbl">Correct</div></div>
      <div class="stat-card"><div class="stat-val" id="rs-wrong">—</div><div class="stat-lbl">Wrong</div></div>
      <div class="stat-card"><div class="stat-val" id="rs-viol">—</div><div class="stat-lbl">Violations</div></div>
    </div>
    <div id="vreport-wrap"></div>
    <div class="review-list">
      <div class="review-hdr">Answer Review</div>
      <div id="review-list"></div>
    </div>
  </div>
</div>

<!-- OVERLAYS -->
<div class="overlay" id="ov-warn">
  <div class="overlay-card">
    <div class="ov-icon">⚠️</div>
    <h2>Violation Detected</h2>
    <p id="ov-warn-msg">You switched away from the quiz. This has been recorded.</p>
    <div class="ov-note" id="ov-warn-count">Violations: 1</div>
    <button class="btn-ov primary" onclick="dismissWarn()">Return to Quiz</button>
  </div>
</div>
<div class="overlay" id="ov-confirm">
  <div class="overlay-card">
    <div class="ov-icon">📋</div>
    <h2>Submit Quiz?</h2>
    <p id="ov-confirm-msg">Are you sure you want to submit?</p>
    <div class="ov-row">
      <button class="btn-ov secondary" onclick="closeConfirm()">Cancel</button>
      <button class="btn-ov primary" onclick="submitQuiz()">Submit</button>
    </div>
  </div>
</div>
<div class="overlay" id="ov-time">
  <div class="overlay-card">
    <div class="ov-icon">⏰</div>
    <h2>Time is Up!</h2>
    <p>Your quiz has been automatically submitted.</p>
    <button class="btn-ov primary" onclick="submitQuiz(true)">View Results</button>
  </div>
</div>

<script>
const MASTER=[
  {q:"She knows all the answers. She _____ have studied all night.",c:"must",w:["can't","should","would"],t:"Modals"},
  {q:"He just ate a full meal. He _____ be hungry already.",c:"can't",w:["must","could","might"],t:"Modals"},
  {q:"Without better funding, the project _____ never be completed.",c:"would",w:["should","must","can"],t:"Hypothesis"},
  {q:"She is very good _____ solving complex problems.",c:"at",w:["for","in","of"],t:"Gerund"},
  {q:"The suspect _____ have been questioned before the trial.",c:"must",w:["can","will","is"],t:"Passive Modals"},
  {q:"_____ furniture is heavy, so we need help moving it.",c:"The",w:["These","Many","Several"],t:"Nouns"},
  {q:"We have _____ time left — we must hurry.",c:"hardly any",w:["few","many","a few"],t:"Quantifiers"},
  {q:"It was _____ hot weather _____ we stayed indoors all day.",c:"such / that",w:["so / that","too / to","very / that"],t:"Such…that"},
  {q:"_____ in the library, she found it hard to concentrate.",c:"While studying",w:["While studied","She studying","Having been study"],t:"Adverb Clauses"},
  {q:"When I called, he _____ dinner with his family.",c:"was having",w:["had","has had","has"],t:"Past Progressive"},
  {q:"The train _____ leave at 6, but it was cancelled.",c:"was about to",w:["is about to","will","would have"],t:"Was about to"},
  {q:"It is essential _____ all candidates submit their forms by Friday.",c:"that",w:["what","which","if"],t:"Noun Clauses"},
  {q:"The broken window _____ before winter arrives.",c:"needs to be fixed",w:["needs fix","need fixing","need to fix"],t:"Passive"},
  {q:"The students _____ in the hall were waiting for their results.",c:"sitting",w:["sat","to sit","have sat"],t:"Participles"},
  {q:"She told me that she _____ finish the report by Monday.",c:"would",w:["will","can","may"],t:"Reported Speech"},
  {q:"You _____ to consult a doctor if the pain continues.",c:"ought",w:["might","could","may"],t:"Modal Auxiliaries"},
  {q:"The woman _____ helped us turned out to be the manager.",c:"who",w:["whom","whose","which"],t:"Adjective Clauses"},
  {q:"If he _____ harder, he will get promoted.",c:"works",w:["worked","had worked","would work"],t:"Conditionals"},
  {q:"I wish I _____ speak Arabic fluently.",c:"could",w:["can","will","would"],t:"Wish"},
  {q:"_____ she have told the truth, everything would have been different.",c:"Had",w:["If","Should","Were"],t:"Inversions"}
];

let studentName="",studentClass="",questions=[],answers={},currentQ=0;
let timerSec=900,timerInterval=null,violations=[],violationCount=0;
let quizStarted=false,quizDone=false;

function seededShuffle(arr,seed){
  const a=[...arr];let s=seed>>>0;
  const r=()=>{s=(s*1664525+1013904223)>>>0;return s/4294967296};
  for(let i=a.length-1;i>0;i--){const j=Math.floor(r()*(i+1));[a[i],a[j]]=[a[j],a[i]]}
  return a;
}

function buildQuiz(){
  const seed=(Date.now()*Math.random()*9999)>>>0;
  const shuffled=seededShuffle(MASTER,seed);
  questions=shuffled.map((m,qi)=>{
    const pool=seededShuffle([m.c,...m.w],seed+qi*37);
    const ans="ABCD"[pool.indexOf(m.c)];
    const opts={};
    "ABCD".split("").forEach((l,i)=>opts[l]=pool[i]);
    return{q:m.q,opts,ans,topic:m.t};
  });
}

function startQuiz(){
  studentName=document.getElementById("inp-name").value.trim()||"Student";
  studentClass=document.getElementById("inp-class").value.trim()||"—";
  buildQuiz();
  answers={};currentQ=0;violations=[];violationCount=0;
  timerSec=900;quizDone=false;quizStarted=true;
  showScreen("quiz");
  document.getElementById("tb-name").textContent=studentName+" | "+studentClass;
  renderQ();startTimer();setupAntiCheat();
}

function showScreen(id){
  document.querySelectorAll(".screen").forEach(s=>s.classList.remove("active"));
  document.getElementById("screen-"+id).classList.add("active");
  window.scrollTo(0,0);
}

function renderQ(){
  const q=questions[currentQ];
  const answered=Object.keys(answers).length;
  document.getElementById("tb-qcount").textContent="Q "+(currentQ+1)+" / 20";
  document.getElementById("prog-text").textContent=answered+" of 20 answered";
  document.getElementById("prog-pct").textContent=Math.round(answered/20*100)+"%";
  document.getElementById("prog-fill").style.width=(answered/20*100)+"%";
  let optsHTML="";
  "ABCD".split("").forEach(l=>{
    const sel=answers[currentQ]===l;
    optsHTML+=`<button class="opt-btn${sel?" selected":""}" onclick="selectOpt('${l}')">
      <div class="opt-circle">${l}</div><span>${q.opts[l]}</span></button>`;
  });
  document.getElementById("q-card").innerHTML=`
    <div class="q-meta">
      <div class="q-badge">${currentQ+1}</div>
      <div class="q-topic">${q.topic}</div>
    </div>
    <div class="q-text">${q.q}</div>
    <div class="opts-grid">${optsHTML}</div>`;
  document.getElementById("btn-prev").disabled=currentQ===0;
  document.getElementById("btn-next").style.display=currentQ<19?"inline-block":"none";
  document.getElementById("btn-finish").style.display=currentQ===19?"inline-block":"none";
  renderDots();
}

function renderDots(){
  const wrap=document.getElementById("q-dots");wrap.innerHTML="";
  for(let i=0;i<20;i++){
    const d=document.createElement("div");
    d.className="q-dot"+(answers[i]?" done":"")+(i===currentQ?" current":"");
    d.textContent=i+1;
    const idx=i;d.onclick=()=>goToQ(idx);
    wrap.appendChild(d);
  }
}

function selectOpt(l){answers[currentQ]=l;renderQ()}
function goToQ(i){currentQ=i;renderQ()}
function nextQ(){if(currentQ<19){currentQ++;renderQ()}}
function prevQ(){if(currentQ>0){currentQ--;renderQ()}}

function startTimer(){
  clearInterval(timerInterval);
  timerInterval=setInterval(()=>{
    timerSec--;
    const m=Math.floor(timerSec/60),s=timerSec%60;
    const el=document.getElementById("timer-display");
    el.textContent=String(m).padStart(2,"0")+":"+String(s).padStart(2,"0");
    el.className="timer"+(timerSec<=120?" warn":"");
    if(timerSec<=0){clearInterval(timerInterval);document.getElementById("ov-time").classList.add("show")}
  },1000);
}

function setupAntiCheat(){
  document.addEventListener("visibilitychange",onVisChange);
  window.addEventListener("blur",onWinBlur);
  document.addEventListener("contextmenu",e=>e.preventDefault());
  document.addEventListener("keydown",e=>{
    if((e.ctrlKey||e.metaKey)&&["c","v","a","p","s","u","i"].includes(e.key.toLowerCase()))e.preventDefault();
    if(e.key==="F12"||e.key==="PrintScreen")e.preventDefault();
  });
}

let blurTimer=null;
function onWinBlur(){
  if(!quizStarted||quizDone)return;
  blurTimer=setTimeout(()=>recordViolation("Window lost focus"),3000);
}
function onVisChange(){
  if(!quizStarted||quizDone)return;
  if(document.hidden){clearTimeout(blurTimer);recordViolation("Tab switched away from quiz")}
  else clearTimeout(blurTimer);
}
window.addEventListener("focus",()=>clearTimeout(blurTimer));

function recordViolation(msg){
  violationCount++;
  const now=new Date();
  const t=String(Math.floor((900-timerSec)/60)).padStart(2,"0")+":"+String((900-timerSec)%60).padStart(2,"0");
  violations.push({msg,elapsed:t,q:currentQ+1});
  document.getElementById("vbar-msg").textContent=msg;
  document.getElementById("vcount-badge").textContent=violationCount;
  document.getElementById("vbar").classList.add("show");
  document.getElementById("ov-warn-msg").textContent=msg+" This violation has been logged with timestamp.";
  document.getElementById("ov-warn-count").textContent="Total violations recorded: "+violationCount;
  document.getElementById("ov-warn").classList.add("show");
}
function dismissWarn(){document.getElementById("ov-warn").classList.remove("show")}
function confirmSubmit(){
  const un=20-Object.keys(answers).length;
  document.getElementById("ov-confirm-msg").textContent=un>0?`You have ${un} unanswered question(s). Submit anyway?`:"Submit your quiz? This cannot be undone.";
  document.getElementById("ov-confirm").classList.add("show");
}
function closeConfirm(){document.getElementById("ov-confirm").classList.remove("show")}

function submitQuiz(auto){
  quizDone=true;clearInterval(timerInterval);
  document.removeEventListener("visibilitychange",onVisChange);
  window.removeEventListener("blur",onWinBlur);
  document.querySelectorAll(".overlay").forEach(o=>o.classList.remove("show"));
  let correct=0;
  questions.forEach((q,i)=>{if(answers[i]===q.ans)correct++});
  const pct=Math.round(correct/20*100);
  const grade=pct>=90?"A+":pct>=80?"A":pct>=70?"B":pct>=60?"C":pct>=50?"D":"F";
  const msg=pct>=90?"Excellent work!":pct>=70?"Good job!":pct>=50?"Keep practicing!":"Needs more review.";
  document.getElementById("res-name").textContent=studentName+" — Class "+studentClass;
  document.getElementById("res-score").textContent=correct;
  document.getElementById("res-pct").textContent="out of 20 — "+pct+"% — "+msg;
  document.getElementById("res-grade").textContent="Grade: "+grade;
  document.getElementById("rs-correct").textContent=correct;
  document.getElementById("rs-wrong").textContent=20-correct;
  document.getElementById("rs-viol").textContent=violationCount;
  if(violations.length>0){
    let vh=`<div class="vreport"><strong>⚠️ Integrity Report for ${studentName}:</strong><br>`;
    violations.forEach(v=>{vh+=`• ${v.msg} — at Q${v.q}, elapsed ${v.elapsed}<br>`});
    vh+="</div>";
    document.getElementById("vreport-wrap").innerHTML=vh;
  }
  let rh="";
  questions.forEach((q,i)=>{
    const sel=answers[i],ok=sel===q.ans;
    rh+=`<div class="review-item">
      <div class="ri-icon ${ok?"ok":"err"}">${ok?"✓":"✗"}</div>
      <div><div class="ri-q"><strong>Q${i+1}:</strong> ${q.q}</div>
      <div class="ri-ans">${sel?`Your answer: <span class="${ok?"ca":"wa"}">${sel}) ${q.opts[sel]}</span>`:`<span class="na">Not answered</span>`}
      ${!ok?` &nbsp;Correct: <span class="ca">${q.ans}) ${q.opts[q.ans]}</span>`:""}</div></div>
    </div>`;
  });
  document.getElementById("review-list").innerHTML=rh;
  showScreen("result");
}
</script>
</body>
</html>
