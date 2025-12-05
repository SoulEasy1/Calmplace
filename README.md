# CalmHub
<html lang="en">
<head>
  <meta charset="utf-8" />
  <title>CalmHub — Inner Clarity, Soulful Path</title>
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <meta name="description" content="CalmHub — soulful listening, AI-assisted emotional support, breathing tools, booking & Zoom sessions." />
  <meta name="keywords" content="emotional support, listener, breathing, AI, CalmHub" />
  <link rel="icon" href="assets/logo.png" />

  <!-- Fonts -->
  <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600;700&display=swap" rel="stylesheet">

  <style>
    :root{
      --midnight:#021428;
      --indigo:#2f2b8f;
      --royal:#6b2fb6;
      --whitesmoke:#f5f6f7;
      --card:#ffffff;
      --muted:#2f3b3b;
      --accent-glow: 0 8px 30px rgba(107,47,182,0.12);
      --maxw:1100px;
    }
    /* Night mode overrides */
    body.night{
      --midnight:#071127;
      --indigo:#19103b;
      --royal:#8e44ff;
      --whitesmoke:#0a0a0a;
      color: #e8eef6;
      background:#05060a;
    }

    *{box-sizing:border-box}
    html,body{height:100%;margin:0;font-family:'Poppins',sans-serif;background:var(--whitesmoke);color:var(--muted);-webkit-font-smoothing:antialiased}
    a{color:inherit}
    img{max-width:100%;display:block}

    /* Topbar */
    .topbar{background:linear-gradient(90deg,var(--midnight),#072b4a);color:white;padding:12px 18px;position:sticky;top:0;z-index:999}
    .top-inner{max-width:var(--maxw);margin:auto;display:flex;align-items:center;justify-content:space-between;gap:12px}
    .brand{display:flex;align-items:center;gap:12px}
    .brand img{height:52px;border-radius:8px}
    .brand .title{font-weight:700;font-size:18px}
    .brand .sub{font-size:12px;color:rgba(255,255,255,0.85)}

    nav.main a{margin-left:12px;color:rgba(255,255,255,0.95);text-decoration:none;font-weight:600;padding:8px;border-radius:8px}
    nav.main a:hover{background:rgba(255,255,255,0.04)}

    .btn{padding:10px 14px;border-radius:10px;border:0;cursor:pointer;font-weight:700}
    .btn.primary{background:var(--royal);color:white;box-shadow:var(--accent-glow)}
    .btn.ghost{background:transparent;border:1px solid rgba(255,255,255,0.08);color:white}

    /* Hero */
    .hero{max-width:var(--maxw);margin:18px auto;padding:40px;border-radius:12px;background:linear-gradient(180deg,#00112a,#012b45);color:white;display:flex;gap:20px;align-items:center}
    .hero-left{flex:1}
    .hero h1{margin:0;font-size:30px;font-weight:700}
    .hero p{opacity:0.95;margin-top:8px}

    main{max-width:var(--maxw);margin:18px auto;padding:0 18px}
    section{margin-bottom:26px}
    h2{font-size:22px;color:var(--midnight);margin-bottom:12px;text-align:center}

    .card{background:var(--card);padding:16px;border-radius:12px;box-shadow:0 12px 40px rgba(0,0,0,0.04)}
    .grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(260px,1fr));gap:16px}

    /* Tabs */
    .tabs{display:flex;gap:8px;flex-wrap:wrap;justify-content:center;margin-bottom:12px}
    .tab{background:transparent;border:1px solid rgba(0,0,0,0.06);padding:10px 12px;border-radius:10px;cursor:pointer;font-weight:700}
    .tab.active{background:linear-gradient(90deg,var(--indigo),var(--midnight));color:white;box-shadow:var(--accent-glow)}

    /* Panels */
    .panel{display:none}
    .panel.active{display:block}

    textarea,input,select{width:100%;padding:10px;border-radius:8px;border:1px solid #e9eef0;margin-top:8px}
    .row{display:flex;gap:8px;margin-top:12px;flex-wrap:wrap}
    .small{flex:0 0 160px}

    /* Breathing */
    .breath-wrap{text-align:center;padding:18px}
    #breathCircle{width:150px;height:150px;border-radius:50%;margin:auto;background:linear-gradient(135deg,var(--royal),var(--indigo));display:flex;align-items:center;justify-content:center;color:white;font-weight:700;box-shadow:0 12px 40px rgba(107,47,182,0.12)}

    /* Chat UI */
    #chat-launch{position:fixed;right:20px;bottom:22px;background:linear-gradient(135deg,var(--royal),#a05ef0);color:white;border-radius:50%;width:56px;height:56px;display:flex;align-items:center;justify-content:center;font-size:22px;cursor:pointer;box-shadow:0 12px 40px rgba(107,47,182,0.15);z-index:999}
    #chat-modal{position:fixed;right:18px;bottom:92px;width:360px;height:520px;background:var(--card);border-radius:12px;box-shadow:0 20px 60px rgba(0,0,0,0.2);display:none;flex-direction:column;overflow:hidden;z-index:999}
    .chat-header{padding:12px;background:linear-gradient(90deg,var(--indigo),var(--midnight));color:white;display:flex;align-items:center;gap:10px}
    .chat-messages{padding:12px;flex:1;overflow:auto;background:#fbfff9}
    .chat-input{display:flex;padding:10px;border-top:1px solid #f1f3f1;gap:8px}
    .bubble.user{text-align:right;background:#e6f2ff;padding:8px;border-radius:10px;margin:8px 0}
    .bubble.bot{background:#fff;padding:8px;border-radius:10px;margin:8px 0;box-shadow:0 6px 20px rgba(0,0,0,0.04)}

    /* Admin panel */
    .admin-panel{display:none;background:#fff;padding:18px;border-radius:12px;box-shadow:0 12px 40px rgba(0,0,0,0.06)}
    .admin-panel.active{display:block}

    footer{padding:18px;text-align:center;background:linear-gradient(90deg,var(--midnight),#07324d);color:white;margin-top:26px;border-radius:10px}

    /* Responsive */
    @media (max-width:880px){
      .hero{flex-direction:column;align-items:flex-start}
      nav.main a{display:none}
    }
  </style>
</head>

<body>
  <!-- TOPBAR -->
  <header class="topbar" role="banner">
    <div class="top-inner">
      <div class="brand">
        <img src="assets/logo.png" alt="CalmHub logo" id="siteLogo" onerror="this.style.display='none'">
        <div>
          <div class="title">CalmHub</div>
          <div class="sub">Inner Clarity • Soulful Path</div>
        </div>
      </div>

      <div class="controls" style="display:flex;gap:10px;align-items:center">
        <nav class="main" role="navigation" aria-label="Main">
          <a href="#home">Home</a>
          <a href="#about">About</a>
          <a href="#services">Services</a>
          <a href="#blog">Blog</a>
          <a href="#testimonials">Testimonials</a>
          <a href="#freebie">Freebie</a>
        </nav>

        <button id="btnLogin" class="btn small">Login</button>
        <button id="btnRegister" class="btn small">Register</button>
        <button id="nightToggle" class="btn small">Night</button>
      </div>
    </div>
  </header>

  <!-- HERO -->
  <section class="hero" id="home" aria-label="Home">
    <div class="hero-left">
      <h1>Inner Clarity, Soulful Path</h1>
      <p>Welcome to CalmHub — compassionate listening, AI-assisted support, and guided breathing for real calm. Book Zoom sessions or try a free breathing practice.</p>
      <div class="cta" style="margin-top:16px">
        <a class="btn primary" href="#services">Explore Services</a>
        <a class="btn" href="#freebie">Get Free Pack</a>
        <button id="openChatBtn" class="btn ghost">Open CalmBot</button>
      </div>
    </div>
    <div class="hero-art" aria-hidden="true">
      <img src="assets/logo.png" alt="Calm symbol" style="width:160px;height:160px;border-radius:14px;box-shadow:0 10px 40px rgba(0,0,0,0.08)">
    </div>
  </section>

  <main>
    <!-- ABOUT -->
    <section id="about">
      <h2>About CalmHub</h2>
      <div class="card">
        <p><strong>CalmHub</strong> blends warm, soul-led listening with modern AI tools. We are a guidance & coaching platform — not a licensed therapy service. We do not promise miracles. We maintain confidentiality, boundaries, and ethical clarity.</p>
      </div>
    </section>

    <!-- SERVICES -->
    <section id="services">
      <h2>Services</h2>
      <div class="card">
        <div class="tabs" role="tablist" aria-label="Services tabs">
          <button class="tab active" data-target="svc-travel">AI Travel Planner</button>
          <button class="tab" data-target="svc-chat">AI Chat (Text + Voice)</button>
          <button class="tab" data-target="svc-listen">AI Listening → Human</button>
          <button class="tab" data-target="svc-companion">Companionship</button>
          <button class="tab" data-target="svc-breath">Advanced Breathing</button>
          <button class="tab" data-target="svc-self">AI Self-Healing</button>
        </div>

        <!-- Panels -->
        <div id="svc-travel" class="panel active">
          <h3>AI Travel Planner</h3>
          <p>Tell CalmBot your mood & place, get a soulful itinerary.</p>
          <textarea id="travelPrompt" placeholder="Quiet forest retreat, mornings for meditation..."></textarea>
          <div class="row">
            <button id="planTrip" class="btn primary">Plan Trip</button>
            <button id="clearTrip" class="btn ghost">Clear</button>
          </div>
          <pre id="travelResult" class="card" style="margin-top:12px;white-space:pre-wrap;background:#f8fff8"></pre>
        </div>

        <div id="svc-chat" class="panel">
          <h3>AI Chat (Text + Voice)</h3>
          <p>CalmBot is designed to be warm, wise and gentle. Register to enable human handoff.</p>
          <div class="card">
            <div id="chatStatus" style="font-size:13px;color:#666">Server: <em>not connected</em></div>
            <div class="chat-messages" id="serviceChatLog" style="height:220px;overflow:auto;background:#fbfff9;border-radius:8px;padding:8px"></div>
            <div class="row" style="margin-top:10px">
              <input id="serviceChatInput" placeholder="Write how you feel..." />
              <button id="serviceChatSend" class="btn primary">Send</button>
            </div>
            <div style="margin-top:8px;display:flex;gap:8px">
              <button id="voiceStart" class="btn ghost">Start Voice</button>
              <button id="voiceStop" class="btn ghost">Stop Voice</button>
            </div>
          </div>
        </div>

        <div id="svc-listen" class="panel">
          <h3>AI Listening → Human Handoff</h3>
          <p>Register and we’ll match you to a human listener by life experience.</p>
          <input id="regName" placeholder="Full name" />
          <input id="regEmail" placeholder="Email" />
          <select id="regExperience">
            <option value="">Life experience for matching</option>
            <option>New parent</option>
            <option>Caregiver</option>
            <option>Divorce recovery</option>
            <option>Chronic illness</option>
            <option>Loss & grief</option>
          </select>
          <div class="row">
            <button id="registerBtn" class="btn primary">Register</button>
            <button id="loginQuick" class="btn ghost">I already have an account</button>
          </div>

          <hr style="margin:16px 0"/>

          <h4>Book a Zoom Session</h4>
          <div class="row">
            <input type="date" id="bookDate" class="small" />
            <input type="time" id="bookTime" class="small" />
            <button id="bookZoom" class="btn primary">Book Zoom</button>
          </div>
          <div id="bookResult" style="margin-top:10px"></div>
        </div>

        <div id="svc-companion" class="panel">
          <h3>Companionship & Emotional Support</h3>
          <p>Non-therapeutic companionship by shared experience.</p>
          <select id="compSelect"><option value="">Choose experience</option><option>Loss & grief</option><option>Parenting</option><option>Isolation</option></select>
          <div class="row"><button id="findComp" class="btn primary">Find Matches</button></div>
          <div id="compResult" style="margin-top:8px"></div>
        </div>

        <div id="svc-breath" class="panel">
          <h3>Advanced Breathing</h3>
          <p>Free AI breathing practice below. Book longer guided breathing sessions with a human listener.</p>
          <div class="breath-wrap">
            <div id="breathCircle">Breathe</div>
            <div class="row" style="justify-content:center;margin-top:10px">
              <button id="startBreath" class="btn primary">Start</button>
              <button id="stopBreath" class="btn ghost">Stop</button>
            </div>
          </div>
        </div>

        <div id="svc-self" class="panel">
          <h3>AI Self-Healing Support</h3>
          <p>Adaptive journaling prompts and micro-modules. Start with the free starter pack.</p>
          <div class="row">
            <button id="freebieBtn" class="btn primary">Download Starter Pack</button>
          </div>
        </div>

      </div>
    </section>

    <!-- BLOG -->
    <section id="blog">
      <h2>Healing Journal & Articles</h2>
      <div class="grid">
        <div class="card"><h3>How to breathe when life is heavy</h3><p class="muted">Short practice + explanation</p></div>
        <div class="card"><h3>Setting boundaries with kindness</h3><p class="muted">Practical guide for helpers and seekers</p></div>
      </div>
    </section>

    <!-- TESTIMONIALS -->
    <section id="testimonials">
      <h2>Testimonials</h2>
      <div class="grid">
        <div class="card">"CalmHub helped me feel seen." — R</div>
        <div class="card">"The breathing module calmed my panic." — M</div>
      </div>
    </section>

    <!-- FREEBIE -->
    <section id="freebie">
      <h2>Free AI Starter Pack</h2>
      <div class="card">
        <p>Download journaling prompts, breathing scripts, and a 3-day plan.</p>
        <button id="downloadFree" class="btn primary">Download</button>
      </div>
    </section>

    <!-- CONTACT & PAYMENT -->
    <section id="contact">
      <h2>Contact & Payments</h2>
      <div class="card">
        <p>UPI: <strong>ritushasingh.5@okicici</strong> — after payment, send a screenshot via WhatsApp to confirm booking.</p>
        <label>Amount (₹)</label>
        <input id="payAmount" type="number" value="199" style="padding:8px;border-radius:8px;border:1px solid #e9eef0;width:120px"/>
        <div class="row" style="margin-top:8px">
          <button id="payRzp" class="btn primary">Pay with Razorpay</button>
          <button id="payUpi" class="btn ghost">I paid via UPI</button>
        </div>
        <div id="payResult" style="margin-top:10px"></div>
      </div>
    </section>

    <!-- ADMIN (hidden until admin logs in) -->
    <section id="adminPanel" class="admin-panel" aria-hidden="true">
      <h2>Admin Dashboard</h2>
      <div style="display:flex;gap:10px;flex-wrap:wrap">
        <button id="viewUsers" class="btn ghost">Users</button>
        <button id="viewBookings" class="btn ghost">Bookings</button>
        <button id="viewDials" class="btn ghost">Dials-to-Deals (hidden)</button>
      </div>
      <div id="adminContent" style="margin-top:12px"></div>
    </section>

  </main>

  <footer>
    <div style="max-width:var(--maxw);margin:auto;padding:8px;color:white">
      <strong>CalmHub</strong> — Soulful guidance. Not a licensed therapy service. If in crisis, contact local emergency services.
    </div>
  </footer>

  <!-- Chat launcher and modal -->
  <div id="chat-launch" title="Open CalmBot">💬</div>

  <div id="chat-modal" aria-hidden="true">
    <div class="chat-header">CalmBot <div style="margin-left:auto"><button id="closeChat" class="btn small">Close</button></div></div>
    <div class="chat-messages" id="chatLog"></div>
    <div class="chat-input">
      <input id="chatInput" placeholder="Say something..." />
      <button id="chatSend" class="btn primary">Send</button>
    </div>
  </div>

<script>
/* ==========================
  FRONTEND CONFIG - replace API_BASE with your Railway backend URL after deploy
  Example: const API_BASE = 'https://calmhub-api.up.railway.app';
========================== */
const API_BASE = ""; // <-- set your Railway backend URL here after backend deploy
const RAZORPAY_KEY = ""; // <-- set your Razorpay key to enable client checkout

/* ---------- UI: Night mode ---------- */
document.getElementById('nightToggle').onclick = () => {
  document.body.classList.toggle('night');
  document.getElementById('nightToggle').textContent = document.body.classList.contains('night') ? 'Day' : 'Night';
};

/* ---------- Tabs ---------- */
document.querySelectorAll('.tab').forEach(btn=>{
  btn.addEventListener('click', ()=>{
    document.querySelectorAll('.tab').forEach(b=>b.classList.remove('active'));
    document.querySelectorAll('.panel').forEach(p=>p.classList.remove('active'));
    btn.classList.add('active');
    document.getElementById(btn.dataset.target).classList.add('active');
  });
});

/* ---------- Chat modal ---------- */
const chatLaunch = document.getElementById('chat-launch');
const chatModal = document.getElementById('chat-modal');
const chatLog = document.getElementById('chatLog');
const chatInput = document.getElementById('chatInput');
const chatSend = document.getElementById('chatSend');
const openChatBtn = document.getElementById('openChatBtn');

chatLaunch.onclick = () => chatModal.style.display = (chatModal.style.display === 'flex') ? 'none' : 'flex';
openChatBtn?.addEventListener('click', ()=> chatModal.style.display = 'flex');
document.getElementById('closeChat').onclick = ()=> chatModal.style.display = 'none';

function appendChat(who, text){
  const el = document.createElement('div');
  el.className = 'bubble ' + (who==='You' ? 'user' : 'bot');
  el.innerHTML = `<strong>${who}:</strong> ${text}`;
  chatLog.appendChild(el);
  chatLog.scrollTop = chatLog.scrollHeight;
}

/* Chat send -> calls backend /api/chat */
chatSend.onclick = async ()=>{
  const txt = chatInput.value.trim(); if(!txt) return;
  appendChat('You', txt); chatInput.value='';
  appendChat('CalmBot', '...');
  if(!API_BASE){ // no backend yet - demo reply
    const botReply = demoBotReply(txt);
    const bots = chatLog.querySelectorAll('.bubble.bot'); bots[bots.length-1].textContent = botReply;
    return;
  }
  try{
    const res = await fetch(`${API_BASE}/api/chat`, {method:'POST',headers:{'Content-Type':'application/json'},body:JSON.stringify({message:txt})});
    const j = await res.json();
    const bots = chatLog.querySelectorAll('.bubble.bot'); bots[bots.length-1].textContent = j.reply || 'No reply';
  }catch(e){
    const bots = chatLog.querySelectorAll('.bubble.bot'); bots[bots.length-1].textContent = 'Server unreachable';
  }
};

function demoBotReply(s){
  s=s.toLowerCase();
  if(s.includes('sad')||s.includes('alone')) return "I hear you. Would you like a small breathing practice now?";
  if(s.includes('panic')||s.includes('anx')) return "Let's ground together — inhale 4s, hold 2s, exhale 6s.";
  if(s.includes('travel')) return "I can plan a calm retreat for you — tell me the mood.";
  return "Thank you for sharing. Would you like a short practice, or to book a session?";
}

/* ---------- Travel planner ---------- */
document.getElementById('planTrip').onclick = async ()=>{
  const prompt = document.getElementById('travelPrompt').value.trim();
  const out = document.getElementById('travelResult');
  if(!prompt){ out.textContent = 'Please describe your preference.'; return; }
  out.textContent = 'Planning...';
  if(!API_BASE){ // demo
    setTimeout(()=> out.textContent = `Demo Plan for: ${prompt}\nDay1: Arrival & gentle walk\nDay2: Morning practice\nDay3: Breath-work`, 700);
    return;
  }
  try{
    const r = await fetch(`${API_BASE}/api/travel`, {method:'POST',headers:{'Content-Type':'application/json'},body:JSON.stringify({prompt})});
    const j = await r.json();
    out.textContent = j.plan || j.error || 'No plan';
  }catch(e){ out.textContent = 'Server error'; }
};

/* ---------- Register (client-first) ---------- */
document.getElementById('registerBtn').onclick = async ()=>{
  const name = document.getElementById('regName').value.trim();
  const email = document.getElementById('regEmail').value.trim();
  const exp = document.getElementById('regExperience').value;
  const resDiv = document.getElementById('bookResult');
  if(!name||!email){ resDiv.textContent='Name & email required'; return; }
  if(!API_BASE){
    localStorage.setItem('ch_token', 'demo-'+email);
    alert('Registered (demo). Token saved locally.');
    checkAdmin();
    return;
  }
  try{
    const r = await fetch(`${API_BASE}/api/auth/register`, {method:'POST',headers:{'Content-Type':'application/json'},body:JSON.stringify({name,email,experience:exp})});
    const j = await r.json();
    if(j.ok){ localStorage.setItem('ch_token', j.token); alert('Registered'); checkAdmin(); } else alert(j.error || 'Register failed');
  }catch(e){ alert('Server unreachable'); }
};

/* ---------- Booking (Zoom API via backend) ---------- */
document.getElementById('bookZoom').onclick = async ()=>{
  const date = document.getElementById('bookDate').value;
  const time = document.getElementById('bookTime').value;
  const out = document.getElementById('bookResult');
  if(!date||!time){ out.textContent='Select date & time'; return; }
  out.textContent = 'Booking...';
  const token = localStorage.getItem('ch_token');
  if(!API_BASE){
    out.innerHTML = `Demo booked for ${date} ${time}. Please pay via UPI ${'ritushasingh.5@okicici'} and send screenshot.`;
    return;
  }
  try{
    const r = await fetch(`${API_BASE}/api/book`, {method:'POST',headers:{'Content-Type':'application/json','Authorization': token ? 'Bearer '+token : ''},body:JSON.stringify({date,time,service:'human-listener'})});
    const j = await r.json();
    if(j.ok){ out.innerHTML = `Booked. Zoom: <a href="${j.meeting.join_url}" target="_blank">${j.meeting.join_url}</a>`; }
    else out.textContent = j.error || 'Booking failed';
  }catch(e){ out.textContent = 'Server unreachable'; }
};

/* ---------- Find companions ---------- */
document.getElementById('findComp').onclick = ()=>{
  const exp = document.getElementById('compSelect').value;
  const out = document.getElementById('compResult');
  if(!exp){ out.textContent='Choose experience'; return; }
  out.textContent = 'Matching...';
  setTimeout(()=> out.textContent = `Found matches for: ${exp}. We will notify when available.`, 800);
};

/* ---------- Breathing (simple) ---------- */
let breathInterval;
document.getElementById('startBreath').onclick = ()=>{
  const el = document.getElementById('breathCircle');
  el.style.animation = 'none';
  el.style.transform = 'scale(1)';
  let step=0;
  breathInterval = setInterval(()=> {
    step=(step+1)%12;
    if(step<4) el.textContent='Inhale';
    else if(step<6) el.textContent='Hold';
    else el.textContent='Exhale';
  },500);
  el.style.transition='transform 1s ease';
  el.style.transform='scale(1.3)';
};
document.getElementById('stopBreath').onclick = ()=>{
  clearInterval(breathInterval);
  const el=document.getElementById('breathCircle'); el.style.animation=''; el.textContent='Breathe';
};

/* ---------- Payments (Razorpay client demo) ---------- */
document.getElementById('payRzp').onclick = async ()=>{
  const amt = Number(document.getElementById('payAmount').value) || 199;
  const out = document.getElementById('payResult');
  if(!RAZORPAY_KEY || RAZORPAY_KEY===''){ out.innerHTML='Razorpay key not configured in frontend. Replace RAZORPAY_KEY in the HTML with your key to enable checkout.'; return; }
  // In production create an order via backend and use rzp.open() with order_id.
  const options = { key: RAZORPAY_KEY, amount: amt*100, currency:'INR', name:'CalmHub', description:'Session payment', handler: function(resp){ out.innerHTML='Paid. Payment ID: '+resp.razorpay_payment_id; } };
  const rzp = new Razorpay(options); rzp.open();
};
document.getElementById('payUpi').onclick = ()=> { window.open('upi://pay?pa=ritushasingh.5@okicici&pn=CalmHub','_blank'); };

/* ---------- Admin demo ---------- */
function checkAdmin(){
  const token = localStorage.getItem('ch_token') || '';
  if(token.includes('admin') || token==='demo-admin') {
    document.getElementById('adminPanel').classList.add('active');
    document.getElementById('adminPanel').removeAttribute('aria-hidden');
  } else {
    document.getElementById('adminPanel').classList.remove('active');
    document.getElementById('adminPanel').setAttribute('aria-hidden','true');
  }
}
document.getElementById('viewUsers').onclick = async ()=>{
  const out = document.getElementById('adminContent'); out.textContent='Loading...';
  if(!API_BASE){ out.innerHTML = '<pre>Demo Users: admin@calmhub, user1@example.com</pre>'; return; }
  const token = localStorage.getItem('ch_token');
  try{
    const r = await fetch(`${API_BASE}/api/admin/users`, {headers:{'Authorization': token ? 'Bearer '+token : ''}});
    const j = await r.json();
    out.innerHTML = '<pre>'+JSON.stringify(j.users || j, null,2)+'</pre>';
  }catch(e){ out.textContent='Server error'; }
};
document.getElementById('viewBookings').onclick = async ()=>{
  const out = document.getElementById('adminContent'); out.textContent='Loading...';
  if(!API_BASE){ out.innerHTML = '<pre>Demo bookings: []</pre>'; return; }
  try{
    const r = await fetch(`${API_BASE}/api/admin/bookings`);
    const j = await r.json();
    out.innerHTML = '<pre>'+JSON.stringify(j.bookings || j, null,2)+'</pre>';
  }catch(e){ out.textContent='Server error'; }
};
document.getElementById('viewDials').onclick = ()=> { document.getElementById('adminContent').innerHTML = '<h4>Dials-to-Deals (admin only)</h4><p>Lead capture metrics and micro-offers.</p>'; };

/* Demo: allow pressing "Login" button to toggle admin demo */
document.getElementById('btnLogin').onclick = ()=> {
  const email = prompt('Enter email for demo login (use admin@calmhub to view admin):');
  if(!email) return;
  if(email==='admin@calmhub'){ localStorage.setItem('ch_token','demo-admin'); checkAdmin(); alert('Demo admin logged in'); }
  else { localStorage.setItem('ch_token','demo-'+email); checkAdmin(); alert('Demo user logged in'); }
};
document.getElementById('btnRegister').onclick = ()=> {
  const em = prompt('Enter your email to register (demo):');
  if(!em) return; localStorage.setItem('ch_token','demo-'+em); checkAdmin(); alert('Demo registered. Replace with backend register to persist.');
};

/* Load Razorpay script if key present */
(function loadRzp(){ const s=document.createElement('script'); s.src='https://checkout.razorpay.com/v1/checkout.js'; document.head.appendChild(s); })();

/* Smooth anchor scrolling */
document.querySelectorAll('a[href^="#"]').forEach(a=> a.addEventListener('click', e=> {
  const t = document.querySelector(a.getAttribute('href')); if(t){ e.preventDefault(); t.scrollIntoView({behavior:'smooth'}); }
}));

// initial
checkAdmin();
</script>
</body>
</html>
