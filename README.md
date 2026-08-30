<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Field Log — Personal Systems</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@500;600;700&family=IBM+Plex+Sans:wght@400;500;600&family=IBM+Plex+Mono:wght@400;500;600&display=swap" rel="stylesheet">
<style>
  :root{
    --ink:#1B2420;
    --ink-2:#25302A;
    --ink-line: rgba(237,230,214,0.10);
    --paper:#EDE6D6;
    --paper-2:#E4DCC8;
    --paper-line: rgba(27,36,32,0.14);
    --text-on-ink:#EDE6D6;
    --text-on-ink-dim:#A7B3AA;
    --text-on-paper:#1B2420;
    --text-on-paper-dim:#5B6660;
    --gold:#B3812F;
    --gold-dim:#8C6726;
    --sage:#5B7F5E;
    --sage-dim:#3F5A41;
    --rust:#9A4A3B;
    --rust-dim:#7A3B2F;
    --font-display:'Space Grotesk', sans-serif;
    --font-body:'IBM Plex Sans', sans-serif;
    --font-mono:'IBM Plex Mono', monospace;
    --radius: 3px;
  }
  *{box-sizing:border-box;}
  html,body{margin:0;padding:0;height:100%;}
  body{
    font-family:var(--font-body);
    background:var(--paper);
    color:var(--text-on-paper);
    -webkit-font-smoothing:antialiased;
  }
  button, input, textarea, select{font-family:inherit;font-size:inherit;color:inherit;}
  button{cursor:pointer;}

  .app{
    display:grid;
    grid-template-columns:220px 1fr;
    min-height:100vh;
  }

  /* ---------- Sidebar ---------- */
  .rail{
    background:var(--ink);
    color:var(--text-on-ink);
    padding:28px 0 20px;
    display:flex;
    flex-direction:column;
    position:sticky;
    top:0;
    height:100vh;
  }
  .rail-brand{
    padding:0 22px 24px;
    border-bottom:1px solid var(--ink-line);
    margin-bottom:18px;
  }
  .rail-brand .mark{
    font-family:var(--font-mono);
    font-size:11px;
    letter-spacing:0.08em;
    color:var(--gold);
    margin-bottom:6px;
  }
  .rail-brand h1{
    font-family:var(--font-display);
    font-size:19px;
    font-weight:600;
    margin:0;
    line-height:1.25;
  }
  .rail-nav{
    display:flex;
    flex-direction:column;
    gap:2px;
    padding:0 12px;
  }
  .rail-btn{
    display:flex;
    align-items:center;
    gap:10px;
    background:none;
    border:none;
    text-align:left;
    padding:10px 10px;
    border-radius:var(--radius);
    color:var(--text-on-ink-dim);
    font-size:14px;
    font-weight:500;
    transition:background .15s, color .15s;
  }
  .rail-btn .dot{
    width:6px;height:6px;border-radius:50%;
    background:currentColor;opacity:.5;flex-shrink:0;
  }
  .rail-btn:hover{background:var(--ink-2);color:var(--text-on-ink);}
  .rail-btn.active{background:var(--ink-2);color:var(--text-on-ink);}
  .rail-btn.active .dot{background:var(--gold);opacity:1;}
  .rail-btn:focus-visible, button:focus-visible, input:focus-visible, textarea:focus-visible, select:focus-visible{
    outline:2px solid var(--gold); outline-offset:2px;
  }
  .rail-custom-add{
    margin-top:14px;
    padding-top:14px;
    border-top:1px solid var(--ink-line);
  }
  .rail-add-btn{
    width:100%;
    background:none;border:1px dashed var(--ink-line);border-radius:var(--radius);
    color:var(--text-on-ink-dim);padding:8px 10px;font-size:13px;
  }
  .rail-add-btn:hover{color:var(--text-on-ink);border-color:var(--text-on-ink-dim);}
  .rail-footer{
    margin-top:auto;
    padding:0 22px;
    font-family:var(--font-mono);
    font-size:10.5px;
    color:var(--text-on-ink-dim);
    letter-spacing:0.03em;
  }

  /* ---------- Main ---------- */
  main{padding:36px 44px 80px;max-width:980px;}
  .view-header{
    display:flex;
    align-items:baseline;
    justify-content:space-between;
    margin-bottom:26px;
    flex-wrap:wrap;
    gap:10px;
  }
  .view-header h2{
    font-family:var(--font-display);
    font-size:26px;
    font-weight:700;
    margin:0;
  }
  .view-sub{
    font-family:var(--font-mono);
    font-size:12px;
    color:var(--text-on-paper-dim);
    letter-spacing:0.02em;
  }

  .section{margin-bottom:38px;}
  .section-head{
    display:flex;align-items:center;justify-content:space-between;
    margin-bottom:12px;
  }
  .section-head h3{
    font-family:var(--font-display);
    font-size:15px;font-weight:600;margin:0;
  }
  .section-count{
    font-family:var(--font-mono);
    font-size:11.5px;color:var(--text-on-paper-dim);
  }

  /* ---------- Dashboard cards ---------- */
  .dash-grid{
    display:grid;
    grid-template-columns:repeat(auto-fit, minmax(230px,1fr));
    gap:14px;
    margin-bottom:32px;
  }
  .dash-card{
    background:var(--paper-2);
    border:1px solid var(--paper-line);
    border-radius:var(--radius);
    padding:18px 18px 16px;
    cursor:pointer;
    transition:border-color .15s;
  }
  .dash-card:hover{border-color:var(--gold-dim);}
  .dash-card .label{
    font-family:var(--font-mono);font-size:11px;
    color:var(--text-on-paper-dim);letter-spacing:0.03em;
    margin-bottom:10px;
  }
  .dash-card .big{
    font-family:var(--font-display);font-size:30px;font-weight:700;
    line-height:1;margin-bottom:6px;
  }
  .dash-card .sub{font-size:12.5px;color:var(--text-on-paper-dim);}
  .dash-card .bar{
    height:4px;background:var(--paper-line);border-radius:2px;margin-top:12px;overflow:hidden;
  }
  .dash-card .bar-fill{height:100%;background:var(--gold);}

  .feed{
    display:flex;flex-direction:column;gap:0;
    border-top:1px solid var(--paper-line);
  }
  .feed-item{
    display:flex;gap:14px;padding:12px 0;
    border-bottom:1px solid var(--paper-line);
    font-size:13.5px;
  }
  .feed-date{
    font-family:var(--font-mono);font-size:11px;color:var(--text-on-paper-dim);
    width:64px;flex-shrink:0;padding-top:1px;
  }
  .feed-tag{
    font-family:var(--font-mono);font-size:10px;color:var(--gold-dim);
    text-transform:uppercase;letter-spacing:.04em;margin-right:8px;
  }
  .empty{
    padding:20px 0;color:var(--text-on-paper-dim);font-size:13px;font-style:italic;
  }

  /* ---------- Courses ---------- */
  .course-group{margin-bottom:22px;}
  .course-group-title{
    font-family:var(--font-mono);font-size:12px;color:var(--text-on-paper-dim);
    letter-spacing:.04em;margin-bottom:8px;display:flex;justify-content:space-between;
  }
  .course-row{
    display:grid;
    grid-template-columns:88px 1fr 110px 90px 28px;
    align-items:center;
    gap:12px;
    padding:10px 4px;
    border-bottom:1px solid var(--paper-line);
    font-size:13.5px;
  }
  .course-row .code{font-family:var(--font-mono);font-weight:600;font-size:12.5px;}
  .course-row .sem{font-family:var(--font-mono);font-size:11.5px;color:var(--text-on-paper-dim);}
  .status-pill{
    font-family:var(--font-mono);font-size:10.5px;letter-spacing:.03em;
    padding:3px 8px;border-radius:20px;text-align:center;
    border:1px solid transparent;
  }
  .status-planned{color:var(--text-on-paper-dim);border-color:var(--paper-line);}
  .status-progress{color:var(--gold-dim);border-color:var(--gold-dim);background:rgba(179,129,47,0.10);}
  .status-done{color:var(--sage-dim);border-color:var(--sage-dim);background:rgba(91,127,94,0.12);}
  .row-del{
    background:none;border:none;color:var(--text-on-paper-dim);font-size:15px;
    opacity:0;transition:opacity .12s;
  }
  .course-row:hover .row-del{opacity:1;}
  .row-del:hover{color:var(--rust);}

  .add-inline{
    display:flex;gap:8px;margin-top:10px;flex-wrap:wrap;
  }
  .add-inline input, .add-inline select{
    background:var(--paper);border:1px solid var(--paper-line);border-radius:var(--radius);
    padding:8px 10px;font-size:13px;
  }
  .add-inline input[type=text].code-input{width:90px;font-family:var(--font-mono);}
  .add-inline input.name-input{flex:1;min-width:160px;}
  .add-inline select{width:110px;}
  .btn{
    background:var(--ink);color:var(--text-on-ink);border:none;border-radius:var(--radius);
    padding:8px 14px;font-size:13px;font-weight:500;
  }
  .btn:hover{background:var(--ink-2);}
  .btn-ghost{
    background:none;border:1px solid var(--paper-line);color:var(--text-on-paper-dim);
  }
  .btn-ghost:hover{border-color:var(--text-on-paper-dim);color:var(--text-on-paper);}

  /* ---------- Goals / notes / achievements ---------- */
  .goal-row{
    display:flex;align-items:center;gap:10px;padding:9px 2px;border-bottom:1px solid var(--paper-line);
  }
  .goal-check{
    width:16px;height:16px;border:1.5px solid var(--text-on-paper-dim);border-radius:3px;
    flex-shrink:0;display:flex;align-items:center;justify-content:center;background:none;
  }
  .goal-check.done{background:var(--sage-dim);border-color:var(--sage-dim);color:var(--paper);font-size:11px;}
  .goal-text{flex:1;font-size:13.5px;}
  .goal-text.done{color:var(--text-on-paper-dim);text-decoration:line-through;}

  .note-item, .ach-item{
    padding:12px 0;border-bottom:1px solid var(--paper-line);
  }
  .note-item .date, .ach-item .date{
    font-family:var(--font-mono);font-size:10.5px;color:var(--gold-dim);letter-spacing:.03em;
    margin-bottom:3px;
  }
  .note-item .txt, .ach-item .txt{font-size:13.5px;line-height:1.5;}
  .ach-item{position:relative;padding-left:16px;}
  .ach-item::before{
    content:"";position:absolute;left:0;top:16px;width:6px;height:6px;border-radius:50%;background:var(--gold);
  }

  .text-add{
    display:flex;gap:8px;margin-top:10px;
  }
  .text-add input{
    flex:1;background:var(--paper);border:1px solid var(--paper-line);border-radius:var(--radius);
    padding:9px 12px;font-size:13.5px;
  }

  /* ---------- Gym calendar ---------- */
  .gym-top{display:grid;grid-template-columns:1fr 1fr;gap:14px;margin-bottom:28px;}
  .calendar-wrap{margin-bottom:32px;}
  .cal-head{display:flex;align-items:center;justify-content:space-between;margin-bottom:14px;}
  .cal-nav{display:flex;gap:6px;}
  .cal-nav button{background:none;border:1px solid var(--paper-line);border-radius:var(--radius);
    width:28px;height:28px;color:var(--text-on-paper-dim);}
  .cal-nav button:hover{border-color:var(--text-on-paper-dim);color:var(--text-on-paper);}
  .cal-month{font-family:var(--font-display);font-weight:600;font-size:16px;}
  .cal-grid{
    display:grid;grid-template-columns:repeat(7,1fr);gap:5px;
  }
  .cal-dow{
    font-family:var(--font-mono);font-size:10px;color:var(--text-on-paper-dim);
    text-align:center;padding-bottom:4px;letter-spacing:.03em;
  }
  .cal-day{
    aspect-ratio:1;border:1px solid var(--paper-line);border-radius:var(--radius);
    background:var(--paper-2);
    display:flex;flex-direction:column;align-items:center;justify-content:center;
    font-size:12.5px;position:relative;
  }
  .cal-day.empty-cell{background:none;border:none;}
  .cal-day.logged{background:rgba(91,127,94,0.18);border-color:var(--sage-dim);}
  .cal-day.today{box-shadow:inset 0 0 0 1.5px var(--gold);}
  .cal-day:hover:not(.empty-cell){border-color:var(--gold-dim);}
  .cal-day .dnum{font-weight:500;}
  .cal-day .dmark{
    width:4px;height:4px;border-radius:50%;background:var(--sage-dim);margin-top:2px;
  }

  .streak-note{
    font-family:var(--font-mono);font-size:11.5px;color:var(--text-on-paper-dim);margin-top:8px;
  }

  /* ---------- Modal ---------- */
  .modal-overlay{
    position:fixed;inset:0;background:rgba(27,36,32,0.55);
    display:none;align-items:center;justify-content:center;z-index:50;padding:20px;
  }
  .modal-overlay.open{display:flex;}
  .modal{
    background:var(--paper);border-radius:4px;padding:22px 24px;width:100%;max-width:340px;
    border:1px solid var(--paper-line);
  }
  .modal h4{font-family:var(--font-display);font-size:16px;margin:0 0 14px;}
  .modal label{font-size:12px;color:var(--text-on-paper-dim);display:block;margin:10px 0 4px;}
  .modal input, .modal textarea, .modal select{
    width:100%;background:var(--paper-2);border:1px solid var(--paper-line);border-radius:var(--radius);
    padding:9px 10px;font-size:13.5px;
  }
  .modal textarea{resize:vertical;min-height:60px;}
  .modal-actions{display:flex;justify-content:flex-end;gap:8px;margin-top:16px;}

  /* ---------- Mobile ---------- */
  @media (max-width: 760px){
    .app{grid-template-columns:1fr;}
    .rail{
      position:fixed;bottom:0;left:0;right:0;top:auto;height:auto;
      flex-direction:row;padding:8px 6px;z-index:40;
      border-top:1px solid var(--ink-line);
    }
    .rail-brand,.rail-custom-add,.rail-footer{display:none;}
    .rail-nav{flex-direction:row;flex:1;justify-content:space-around;padding:0;}
    .rail-btn{flex-direction:column;font-size:10.5px;gap:4px;padding:6px 4px;}
    main{padding:24px 18px 100px;}
    .course-row{grid-template-columns:70px 1fr 26px;grid-template-areas:"code name del" "sem status status";}
    .course-row .sem{grid-area:sem;}
    .course-row .status-pill{grid-area:status;justify-self:start;}
    .course-row .code{grid-area:code;}
    .course-row .name{grid-area:name;}
    .row-del{opacity:1;grid-area:del;}
    .gym-top{grid-template-columns:1fr;}
  }
</style>
</head>
<body>

<div class="app">
  <aside class="rail">
    <div class="rail-brand">
      <div class="mark">FIELD LOG</div>
      <h1>Personal Systems</h1>
    </div>
    <nav class="rail-nav" id="railNav"></nav>
    <div class="rail-custom-add">
      <button class="rail-add-btn" id="addAreaBtn">+ New life area</button>
    </div>
    <div class="rail-footer">LOGGED LOCALLY · V1</div>
  </aside>

  <main id="main"></main>
</div>

<div class="modal-overlay" id="modalOverlay">
  <div class="modal" id="modalBody"></div>
</div>

<script>
(function(){
  "use strict";

  const STORAGE_KEY = "diego-life-system-v1";
  const DOW = ["S","M","T","W","T","F","S"];
  const MONTH_NAMES = ["January","February","March","April","May","June","July","August","September","October","November","December"];

  function uid(){ return Math.random().toString(36).slice(2,9); }
  function todayISO(){ return new Date().toISOString().slice(0,10); }
  function fmtDate(iso){
    const d = new Date(iso+"T00:00:00");
    return d.toLocaleDateString('en-US',{month:'short',day:'numeric'});
  }

  function defaultState(){
    return {
      areas: [
        {
          id:"college", name:"College", fixed:true,
          goals:[
            {id:uid(), text:"Finish associate's core + TCCNS-mapped courses at community college", done:false},
            {id:uid(), text:"Transfer into UNT BCIS with all 60 CC hours accepted", done:false}
          ],
          notes:[],
          achievements:[],
          courses:[
            {id:uid(), code:"ENGL 1301", name:"Composition I", inst:"CC", sem:"", status:"planned", grade:""},
            {id:uid(), code:"ENGL 1302", name:"Composition II", inst:"CC", sem:"", status:"planned", grade:""},
            {id:uid(), code:"GOVT 2305", name:"US Government", inst:"CC", sem:"", status:"planned", grade:""},
            {id:uid(), code:"GOVT 2306", name:"Texas Government", inst:"CC", sem:"", status:"planned", grade:""},
            {id:uid(), code:"SPCH 1311", name:"Speech Communication", inst:"CC", sem:"", status:"planned", grade:""},
            {id:uid(), code:"HIST 1301", name:"US History I", inst:"CC", sem:"", status:"planned", grade:""},
            {id:uid(), code:"HIST 1302", name:"US History II", inst:"CC", sem:"", status:"planned", grade:""},
            {id:uid(), code:"SCI 1", name:"Life & Physical Science I", inst:"CC", sem:"", status:"planned", grade:""},
            {id:uid(), code:"SCI 2", name:"Life & Physical Science II", inst:"CC", sem:"", status:"planned", grade:""},
            {id:uid(), code:"ARTS", name:"Creative Arts elective", inst:"CC", sem:"", status:"planned", grade:""},
            {id:uid(), code:"HUM", name:"Language, Philosophy & Culture elective", inst:"CC", sem:"", status:"planned", grade:""},
            {id:uid(), code:"ECON 2301", name:"Microeconomics", inst:"CC", sem:"", status:"planned", grade:""},
            {id:uid(), code:"ECON 2302", name:"Macroeconomics", inst:"CC", sem:"", status:"planned", grade:""},
            {id:uid(), code:"ACCT 2301", name:"Financial Accounting", inst:"CC", sem:"", status:"planned", grade:""},
            {id:uid(), code:"ACCT 2302", name:"Managerial Accounting", inst:"CC", sem:"", status:"planned", grade:""},
            {id:uid(), code:"MATH 1325", name:"Business Calculus", inst:"CC", sem:"", status:"planned", grade:""},
            {id:uid(), code:"BUSI 2305", name:"Business Statistics", inst:"CC", sem:"", status:"planned", grade:""},
            {id:uid(), code:"BCIS 1305", name:"Intro to Computer Information Systems", inst:"CC", sem:"", status:"planned", grade:""},
            {id:uid(), code:"BCIS 3610", name:"Basic Information Systems", inst:"UNT", sem:"", status:"planned", grade:""},
            {id:uid(), code:"BCIS 3630", name:"Object-Oriented Programming for Business", inst:"UNT", sem:"", status:"planned", grade:""},
            {id:uid(), code:"BCIS 3680", name:"Advanced Object-Oriented Programming", inst:"UNT", sem:"", status:"planned", grade:""},
            {id:uid(), code:"BLAW 3430", name:"Legal & Ethical Environment of Business", inst:"UNT", sem:"", status:"planned", grade:""},
            {id:uid(), code:"MKTG 3650", name:"Foundations of Marketing Practice", inst:"UNT", sem:"", status:"planned", grade:""},
            {id:uid(), code:"FINA 3770", name:"Finance", inst:"UNT", sem:"", status:"planned", grade:""},
            {id:uid(), code:"MGMT 3720", name:"Organizational Behavior", inst:"UNT", sem:"", status:"planned", grade:""},
            {id:uid(), code:"BCIS 4610", name:"Analysis of Business Information Systems", inst:"UNT", sem:"", status:"planned", grade:""},
            {id:uid(), code:"BCIS 4620", name:"Introduction to Database Applications", inst:"UNT", sem:"", status:"planned", grade:""},
            {id:uid(), code:"BCIS 4630", name:"Fundamentals of IT Security", inst:"UNT", sem:"", status:"planned", grade:""},
            {id:uid(), code:"BCIS 4680", name:"Business Data Communications & Networking", inst:"UNT", sem:"", status:"planned", grade:""},
            {id:uid(), code:"BCIS 4720", name:"Web-Based Information Technologies", inst:"UNT", sem:"", status:"planned", grade:""},
            {id:uid(), code:"BCIS 4690", name:"Information Technology Management (capstone)", inst:"UNT", sem:"", status:"planned", grade:""},
            {id:uid(), code:"MGMT 4940", name:"Strategic Management (capstone)", inst:"UNT", sem:"", status:"planned", grade:""}
          ]
        },
        {
          id:"gym", name:"Gym", fixed:true,
          goals:[],
          notes:[],
          achievements:[],
          checkins:{}
        },
        {
          id:"personal", name:"Personal Interests", fixed:true,
          goals:[],
          notes:[],
          achievements:[]
        }
      ],
      calMonth: new Date().getMonth(),
      calYear: new Date().getFullYear(),
      currentView:"dashboard"
    };
  }

  let state = null;
  let saveTimer = null;

  async function loadState(){
    try{
      const res = await window.storage.get(STORAGE_KEY, false);
      if(res && res.value){
        state = JSON.parse(res.value);
        // migrate: ensure structural fields exist
        if(state.calMonth === undefined) state.calMonth = new Date().getMonth();
        if(state.calYear === undefined) state.calYear = new Date().getFullYear();
        if(!state.currentView) state.currentView = "dashboard";
      } else {
        state = defaultState();
      }
    }catch(e){
      state = defaultState();
    }
    render();
  }

  function saveState(){
    clearTimeout(saveTimer);
    saveTimer = setTimeout(async ()=>{
      try{
        await window.storage.set(STORAGE_KEY, JSON.stringify(state), false);
      }catch(e){ /* silent */ }
    }, 250);
  }

  function getArea(id){ return state.areas.find(a=>a.id===id); }

  // ---------- Modal helper ----------
  function openModal(html, onMount){
    document.getElementById("modalBody").innerHTML = html;
    document.getElementById("modalOverlay").classList.add("open");
    if(onMount) onMount();
  }
  function closeModal(){
    document.getElementById("modalOverlay").classList.remove("open");
  }
  document.getElementById("modalOverlay").addEventListener("click", (e)=>{
    if(e.target.id === "modalOverlay") closeModal();
  });

  // ---------- Render: nav ----------
  function iconFor(id){
    const icons = {college:"⌂", gym:"↟", personal:"✦"};
    return icons[id] || "○";
  }

  function renderNav(){
    const nav = document.getElementById("railNav");
    let html = `<button class="rail-btn ${state.currentView==='dashboard'?'active':''}" data-view="dashboard"><span class="dot"></span>Dashboard</button>`;
    state.areas.forEach(a=>{
      html += `<button class="rail-btn ${state.currentView===a.id?'active':''}" data-view="${a.id}"><span class="dot"></span>${a.name}</button>`;
    });
    nav.innerHTML = html;
    nav.querySelectorAll(".rail-btn").forEach(btn=>{
      btn.addEventListener("click", ()=>{
        state.currentView = btn.dataset.view;
        saveState();
        render();
      });
    });
  }

  // ---------- Render: main router ----------
  function render(){
    renderNav();
    const main = document.getElementById("main");
    if(state.currentView === "dashboard") main.innerHTML = renderDashboard();
    else if(state.currentView === "college") main.innerHTML = renderCollege();
    else if(state.currentView === "gym") main.innerHTML = renderGym();
    else main.innerHTML = renderGenericArea(getArea(state.currentView));
    bindViewEvents();
  }

  // ---------- Dashboard ----------
  function allActivity(){
    let items = [];
    state.areas.forEach(a=>{
      (a.notes||[]).forEach(n=> items.push({date:n.date, tag:a.name, text:n.text, type:"note"}));
      (a.achievements||[]).forEach(n=> items.push({date:n.date, tag:a.name, text:n.text, type:"achievement"}));
    });
    items.sort((x,y)=> y.date.localeCompare(x.date));
    return items.slice(0,8);
  }

  function renderDashboard(){
    const college = getArea("college");
    const gym = getArea("gym");
    const doneCourses = college.courses.filter(c=>c.status==="done").length;
    const totalCourses = college.courses.length;
    const pct = totalCourses ? Math.round(doneCourses/totalCourses*100) : 0;

    const thisMonthKey = `${state.calYear}-${String(state.calMonth+1).padStart(2,'0')}`;
    const checkinsThisMonth = Object.keys(gym.checkins||{}).filter(k=>k.startsWith(thisMonthKey)).length;

    let cards = `
      <div class="dash-card" data-view="college">
        <div class="label">COLLEGE</div>
        <div class="big">${doneCourses}/${totalCourses}</div>
        <div class="sub">courses completed</div>
        <div class="bar"><div class="bar-fill" style="width:${pct}%"></div></div>
      </div>
      <div class="dash-card" data-view="gym">
        <div class="label">GYM</div>
        <div class="big">${checkinsThisMonth}</div>
        <div class="sub">sessions logged this month</div>
      </div>
    `;
    state.areas.filter(a=>!a.fixed || a.id==="personal").forEach(a=>{
      if(a.id==="personal" || !a.fixed){
        const activeGoals = (a.goals||[]).filter(g=>!g.done).length;
        cards += `
        <div class="dash-card" data-view="${a.id}">
          <div class="label">${a.name.toUpperCase()}</div>
          <div class="big">${activeGoals}</div>
          <div class="sub">active goal${activeGoals===1?'':'s'}</div>
        </div>`;
      }
    });

    const activity = allActivity();
    const feed = activity.length ? activity.map(i=>`
      <div class="feed-item">
        <div class="feed-date">${fmtDate(i.date)}</div>
        <div><span class="feed-tag">${i.tag}${i.type==='achievement'?' · win':''}</span>${escapeHtml(i.text)}</div>
      </div>
    `).join("") : `<div class="empty">Nothing logged yet — add a note or achievement in any area to see it here.</div>`;

    return `
      <div class="view-header">
        <h2>Dashboard</h2>
        <div class="view-sub">${new Date().toLocaleDateString('en-US',{weekday:'long', month:'long', day:'numeric'})}</div>
      </div>
      <div class="dash-grid">${cards}</div>
      <div class="section">
        <div class="section-head"><h3>Recent activity</h3></div>
        <div class="feed">${feed}</div>
      </div>
    `;
  }

  // ---------- College ----------
  function renderCollege(){
    const area = getArea("college");
    const ccCourses = area.courses.filter(c=>c.inst==="CC");
    const untCourses = area.courses.filter(c=>c.inst==="UNT");

    function courseGroupHtml(list, label){
      const done = list.filter(c=>c.status==="done").length;
      const rows = list.map(c=>`
        <div class="course-row" data-course="${c.id}">
          <div class="code">${escapeHtml(c.code)}</div>
          <div class="name">${escapeHtml(c.name)}</div>
          <div class="sem">${escapeHtml(c.sem||'—')}</div>
          <button class="status-pill status-${c.status==='in-progress'?'progress':c.status}" data-cycle-status="${c.id}">
            ${c.status==='in-progress'?'in progress':c.status}
          </button>
          <button class="row-del" data-del-course="${c.id}" title="remove">×</button>
        </div>
      `).join("");
      return `
        <div class="course-group">
          <div class="course-group-title"><span>${label}</span><span>${done}/${list.length} done</span></div>
          ${rows || '<div class="empty">No courses yet.</div>'}
        </div>
      `;
    }

    return `
      <div class="view-header">
        <h2>College</h2>
        <div class="view-sub">${area.courses.length} courses tracked</div>
      </div>

      <div class="section">
        <div class="section-head"><h3>Goals</h3><span class="section-count">${area.goals.length}</span></div>
        ${renderGoals(area)}
        <div class="text-add">
          <input type="text" id="newGoalInput-college" placeholder="Add a goal…">
          <button class="btn" data-add-goal="college">Add</button>
        </div>
      </div>

      <div class="section">
        <div class="section-head"><h3>Course plan</h3></div>
        ${courseGroupHtml(ccCourses, "Community College")}
        ${courseGroupHtml(untCourses, "UNT")}
        <div class="add-inline">
          <input type="text" class="code-input" id="newCourseCode" placeholder="Code">
          <input type="text" class="name-input" id="newCourseName" placeholder="Course name">
          <select id="newCourseInst"><option value="CC">CC</option><option value="UNT">UNT</option></select>
          <input type="text" id="newCourseSem" placeholder="Semester" style="width:110px;">
          <button class="btn" id="addCourseBtn">+ Add course</button>
        </div>
      </div>

      <div class="section">
        <div class="section-head"><h3>Notes</h3><span class="section-count">${area.notes.length}</span></div>
        ${renderNotes(area)}
        <div class="text-add">
          <input type="text" id="newNoteInput-college" placeholder="Write a note…">
          <button class="btn" data-add-note="college">Add</button>
        </div>
      </div>

      <div class="section">
        <div class="section-head"><h3>Achievements</h3><span class="section-count">${area.achievements.length}</span></div>
        ${renderAchievements(area)}
        <div class="text-add">
          <input type="text" id="newAchInput-college" placeholder="Log an achievement…">
          <button class="btn" data-add-ach="college">Add</button>
        </div>
      </div>
    `;
  }

  // ---------- Gym ----------
  function renderGym(){
    const area = getArea("gym");
    const checkins = area.checkins || {};
    const y = state.calYear, m = state.calMonth;
    const firstDay = new Date(y,m,1).getDay();
    const daysInMonth = new Date(y,m+1,0).getDate();
    const monthKey = `${y}-${String(m+1).padStart(2,'0')}`;
    const sessionsThisMonth = Object.keys(checkins).filter(k=>k.startsWith(monthKey)).length;

    // streak calc (consecutive days ending today with a checkin)
    let streak = 0;
    let cursor = new Date();
    while(true){
      const key = cursor.toISOString().slice(0,10);
      if(checkins[key]){ streak++; cursor.setDate(cursor.getDate()-1); }
      else break;
    }

    let cells = "";
    for(let i=0;i<firstDay;i++) cells += `<div class="cal-day empty-cell"></div>`;
    for(let d=1; d<=daysInMonth; d++){
      const iso = `${y}-${String(m+1).padStart(2,'0')}-${String(d).padStart(2,'0')}`;
      const isToday = iso === todayISO();
      const logged = !!checkins[iso];
      cells += `<div class="cal-day ${logged?'logged':''} ${isToday?'today':''}" data-day="${iso}">
        <div class="dnum">${d}</div>
        ${logged?'<div class="dmark"></div>':''}
      </div>`;
    }
    const dow = DOW.map(d=>`<div class="cal-dow">${d}</div>`).join("");

    return `
      <div class="view-header">
        <h2>Gym</h2>
        <div class="view-sub">${sessionsThisMonth} sessions this month</div>
      </div>

      <div class="gym-top">
        <div class="dash-card">
          <div class="label">CURRENT STREAK</div>
          <div class="big">${streak}</div>
          <div class="sub">consecutive day${streak===1?'':'s'}</div>
        </div>
        <div class="dash-card">
          <div class="label">TOTAL LOGGED</div>
          <div class="big">${Object.keys(checkins).length}</div>
          <div class="sub">sessions all time</div>
        </div>
      </div>

      <div class="calendar-wrap">
        <div class="cal-head">
          <div class="cal-month">${MONTH_NAMES[m]} ${y}</div>
          <div class="cal-nav">
            <button id="calPrev">‹</button>
            <button id="calNext">›</button>
          </div>
        </div>
        <div class="cal-grid">${dow}${cells}</div>
        <div class="streak-note">Tap a day to log or edit a session.</div>
      </div>

      <div class="section">
        <div class="section-head"><h3>Goals</h3><span class="section-count">${area.goals.length}</span></div>
        ${renderGoals(area)}
        <div class="text-add">
          <input type="text" id="newGoalInput-gym" placeholder="Add a goal…">
          <button class="btn" data-add-goal="gym">Add</button>
        </div>
      </div>

      <div class="section">
        <div class="section-head"><h3>PRs & achievements</h3><span class="section-count">${area.achievements.length}</span></div>
        ${renderAchievements(area)}
        <div class="text-add">
          <input type="text" id="newAchInput-gym" placeholder="Log a PR or win…">
          <button class="btn" data-add-ach="gym">Add</button>
        </div>
      </div>
    `;
  }

  function openDayModal(iso){
    const area = getArea("gym");
    const existing = area.checkins[iso];
    const dLabel = new Date(iso+"T00:00:00").toLocaleDateString('en-US',{weekday:'long', month:'long', day:'numeric'});
    openModal(`
      <h4>${dLabel}</h4>
      <label>Type of session</label>
      <input type="text" id="dayType" placeholder="e.g. Push day, run, legs" value="${existing?escapeAttr(existing.type||''):''}">
      <label>Notes</label>
      <textarea id="dayNotes" placeholder="Sets, weight, how it felt…">${existing?escapeHtml(existing.notes||''):''}</textarea>
      <div class="modal-actions">
        ${existing?'<button class="btn-ghost btn" id="dayDelete">Remove</button>':''}
        <button class="btn-ghost btn" id="dayCancel">Cancel</button>
        <button class="btn" id="daySave">Save</button>
      </div>
    `, ()=>{
      document.getElementById("dayCancel").onclick = closeModal;
      if(document.getElementById("dayDelete")){
        document.getElementById("dayDelete").onclick = ()=>{
          delete area.checkins[iso];
          saveState(); closeModal(); render();
        };
      }
      document.getElementById("daySave").onclick = ()=>{
        const type = document.getElementById("dayType").value.trim();
        const notes = document.getElementById("dayNotes").value.trim();
        area.checkins[iso] = {type, notes};
        saveState(); closeModal(); render();
      };
    });
  }

  // ---------- Generic area (Personal Interests + custom) ----------
  function renderGenericArea(area){
    if(!area) return `<div class="empty">Area not found.</div>`;
    return `
      <div class="view-header">
        <h2>${escapeHtml(area.name)}</h2>
        <div class="view-sub">${(area.goals||[]).length + (area.notes||[]).length + (area.achievements||[]).length} entries</div>
      </div>

      <div class="section">
        <div class="section-head"><h3>Goals</h3><span class="section-count">${(area.goals||[]).length}</span></div>
        ${renderGoals(area)}
        <div class="text-add">
          <input type="text" id="newGoalInput-${area.id}" placeholder="Add a goal…">
          <button class="btn" data-add-goal="${area.id}">Add</button>
        </div>
      </div>

      <div class="section">
        <div class="section-head"><h3>Notes</h3><span class="section-count">${(area.notes||[]).length}</span></div>
        ${renderNotes(area)}
        <div class="text-add">
          <input type="text" id="newNoteInput-${area.id}" placeholder="Write a note…">
          <button class="btn" data-add-note="${area.id}">Add</button>
        </div>
      </div>

      <div class="section">
        <div class="section-head"><h3>Achievements</h3><span class="section-count">${(area.achievements||[]).length}</span></div>
        ${renderAchievements(area)}
        <div class="text-add">
          <input type="text" id="newAchInput-${area.id}" placeholder="Log an achievement…">
          <button class="btn" data-add-ach="${area.id}">Add</button>
        </div>
      </div>

      ${!area.fixed ? `<button class="btn-ghost btn" id="deleteAreaBtn" style="margin-top:8px;">Delete this life area</button>` : ""}
    `;
  }

  // ---------- Shared renderers ----------
  function renderGoals(area){
    if(!area.goals || !area.goals.length) return `<div class="empty">No goals yet.</div>`;
    return area.goals.map(g=>`
      <div class="goal-row">
        <button class="goal-check ${g.done?'done':''}" data-toggle-goal="${g.id}" data-area="${area.id}">${g.done?'✓':''}</button>
        <div class="goal-text ${g.done?'done':''}">${escapeHtml(g.text)}</div>
        <button class="row-del" data-del-goal="${g.id}" data-area="${area.id}">×</button>
      </div>
    `).join("");
  }
  function renderNotes(area){
    if(!area.notes || !area.notes.length) return `<div class="empty">No notes yet.</div>`;
    return area.notes.slice().reverse().map(n=>`
      <div class="note-item">
        <div class="date">${fmtDate(n.date)}</div>
        <div class="txt">${escapeHtml(n.text)}</div>
      </div>
    `).join("");
  }
  function renderAchievements(area){
    if(!area.achievements || !area.achievements.length) return `<div class="empty">Nothing logged yet.</div>`;
    return area.achievements.slice().reverse().map(n=>`
      <div class="ach-item">
        <div class="date">${fmtDate(n.date)}</div>
        <div class="txt">${escapeHtml(n.text)}</div>
      </div>
    `).join("");
  }

  function escapeHtml(str){
    const d = document.createElement("div");
    d.textContent = str||"";
    return d.innerHTML;
  }
  function escapeAttr(str){
    return (str||"").replace(/"/g,"&quot;");
  }

  // ---------- Event binding per view ----------
  function bindViewEvents(){
    // dashboard card nav
    document.querySelectorAll(".dash-card[data-view]").forEach(c=>{
      c.addEventListener("click", ()=>{
        state.currentView = c.dataset.view;
        saveState(); render();
      });
    });

    // goals
    document.querySelectorAll("[data-toggle-goal]").forEach(b=>{
      b.addEventListener("click", ()=>{
        const area = getArea(b.dataset.area);
        const g = area.goals.find(x=>x.id===b.dataset.toggleGoal);
        if(g){ g.done = !g.done; saveState(); render(); }
      });
    });
    document.querySelectorAll("[data-del-goal]").forEach(b=>{
      b.addEventListener("click", ()=>{
        const area = getArea(b.dataset.area);
        area.goals = area.goals.filter(x=>x.id!==b.dataset.delGoal);
        saveState(); render();
      });
    });
    document.querySelectorAll("[data-add-goal]").forEach(b=>{
      b.addEventListener("click", ()=>{
        const areaId = b.dataset.addGoal;
        const input = document.getElementById("newGoalInput-"+areaId);
        const val = input.value.trim();
        if(!val) return;
        const area = getArea(areaId);
        area.goals = area.goals || [];
        area.goals.push({id:uid(), text:val, done:false});
        saveState(); render();
      });
    });

    // notes
    document.querySelectorAll("[data-add-note]").forEach(b=>{
      b.addEventListener("click", ()=>{
        const areaId = b.dataset.addNote;
        const input = document.getElementById("newNoteInput-"+areaId);
        const val = input.value.trim();
        if(!val) return;
        const area = getArea(areaId);
        area.notes = area.notes || [];
        area.notes.push({id:uid(), text:val, date:todayISO()});
        saveState(); render();
      });
    });

    // achievements
    document.querySelectorAll("[data-add-ach]").forEach(b=>{
      b.addEventListener("click", ()=>{
        const areaId = b.dataset.addAch;
        const input = document.getElementById("newAchInput-"+areaId);
        const val = input.value.trim();
        if(!val) return;
        const area = getArea(areaId);
        area.achievements = area.achievements || [];
        area.achievements.push({id:uid(), text:val, date:todayISO()});
        saveState(); render();
      });
    });

    // courses (college view)
    document.querySelectorAll("[data-cycle-status]").forEach(b=>{
      b.addEventListener("click", ()=>{
        const area = getArea("college");
        const c = area.courses.find(x=>x.id===b.dataset.cycleStatus);
        if(!c) return;
        const order = ["planned","in-progress","done"];
        const idx = order.indexOf(c.status);
        c.status = order[(idx+1)%order.length];
        saveState(); render();
      });
    });
    document.querySelectorAll("[data-del-course]").forEach(b=>{
      b.addEventListener("click", ()=>{
        const area = getArea("college");
        area.courses = area.courses.filter(x=>x.id!==b.dataset.delCourse);
        saveState(); render();
      });
    });
    const addCourseBtn = document.getElementById("addCourseBtn");
    if(addCourseBtn){
      addCourseBtn.addEventListener("click", ()=>{
        const code = document.getElementById("newCourseCode").value.trim();
        const name = document.getElementById("newCourseName").value.trim();
        const inst = document.getElementById("newCourseInst").value;
        const sem = document.getElementById("newCourseSem").value.trim();
        if(!code && !name) return;
        const area = getArea("college");
        area.courses.push({id:uid(), code, name, inst, sem, status:"planned", grade:""});
        saveState(); render();
      });
    }

    // gym calendar
    const calPrev = document.getElementById("calPrev");
    const calNext = document.getElementById("calNext");
    if(calPrev) calPrev.addEventListener("click", ()=>{
      state.calMonth--; if(state.calMonth<0){state.calMonth=11; state.calYear--;}
      saveState(); render();
    });
    if(calNext) calNext.addEventListener("click", ()=>{
      state.calMonth++; if(state.calMonth>11){state.calMonth=0; state.calYear++;}
      saveState(); render();
    });
    document.querySelectorAll("[data-day]").forEach(d=>{
      d.addEventListener("click", ()=> openDayModal(d.dataset.day));
    });

    // delete custom area
    const delAreaBtn = document.getElementById("deleteAreaBtn");
    if(delAreaBtn){
      delAreaBtn.addEventListener("click", ()=>{
        state.areas = state.areas.filter(a=>a.id!==state.currentView);
        state.currentView = "dashboard";
        saveState(); render();
      });
    }
  }

  // ---------- New area modal ----------
  document.getElementById("addAreaBtn").addEventListener("click", ()=>{
    openModal(`
      <h4>New life area</h4>
      <label>Name</label>
      <input type="text" id="newAreaName" placeholder="e.g. Cooking, Content Business, Reading">
      <div class="modal-actions">
        <button class="btn-ghost btn" id="areaCancel">Cancel</button>
        <button class="btn" id="areaSave">Create</button>
      </div>
    `, ()=>{
      document.getElementById("areaCancel").onclick = closeModal;
      document.getElementById("areaSave").onclick = ()=>{
        const name = document.getElementById("newAreaName").value.trim();
        if(!name) return;
        const id = "area-"+uid();
        state.areas.push({id, name, fixed:false, goals:[], notes:[], achievements:[]});
        state.currentView = id;
        saveState(); closeModal(); render();
      };
    });
  });

  loadState();
})();
</script>
</body>
</html>
