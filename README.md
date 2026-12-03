
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>LIFEALERT AI 2.0</title>
<style>
:root {
  --bg:#071525;
  --panel:#10243a;
  --panel2:#152d45;
  --green:#39dfa0;
  --muted:#a8b8c9;
  --red:#f04450;
}
*{box-sizing:border-box}
body{
 margin:0;background:var(--bg);color:white;
 font-family:Arial,sans-serif;
}
button,input,select{font:inherit}
button{cursor:pointer}
.hidden{display:none!important}
.auth{
 min-height:100vh;display:flex;align-items:center;
 justify-content:center;padding:20px;
 background:radial-gradient(circle at top,#173c4a,#071525 65%);
}
.auth-card{
 width:100%;max-width:420px;background:var(--panel);
 border:1px solid #29465d;border-radius:20px;
 padding:30px;box-shadow:0 20px 60px #0005;
}
.logo{font-size:24px;font-weight:bold;color:var(--green)}
.tagline{color:var(--muted);font-size:14px}
.auth h2{margin-top:28px}
.field{margin:16px 0}
.field label{display:block;margin-bottom:8px;color:#c6d4e1;font-size:13px}
.field input,.field select{
 width:100%;padding:13px;border:1px solid #36516a;
 border-radius:9px;background:#091b2d;color:white;outline:none;
}
.primary{
 background:var(--green);color:#06251b;border:0;
 border-radius:9px;padding:13px 18px;font-weight:bold;
}
.full{width:100%}
.link{
 color:var(--green);background:none;border:0;
 padding:12px 0;
}
.note{font-size:12px;color:var(--muted);line-height:1.6}
#app{min-height:100vh}
.topbar{
 height:70px;padding:0 25px;display:flex;
 align-items:center;justify-content:space-between;
 background:#0d2034;border-bottom:1px solid #263d53;
 position:sticky;top:0;z-index:5;
}
.topbar .logo{font-size:20px}
.user-info{display:flex;align-items:center;gap:12px}
.avatar{
 width:36px;height:36px;border-radius:50%;
 background:#245b4a;display:grid;place-items:center;
 color:var(--green);font-weight:bold;
}
.layout{display:flex;min-height:calc(100vh - 70px)}
.sidebar{
 width:230px;padding:25px 15px;background:#0b1c2e;
 border-right:1px solid #263d53;flex-shrink:0;
}
.nav{
 display:block;width:100%;text-align:left;
 padding:14px;border:0;border-radius:9px;
 color:#bdcbd8;background:transparent;margin:5px 0;
}
.nav.active,.nav:hover{background:#19384a;color:var(--green)}
.content{padding:30px;width:100%;max-width:1200px;margin:auto}
.heading{
 display:flex;justify-content:space-between;
 align-items:center;gap:15px;flex-wrap:wrap;
}
h1{font-size:27px;margin:0 0 8px}
.muted{color:var(--muted);font-size:14px}
.grid{
 display:grid;grid-template-columns:repeat(3,minmax(0,1fr));
 gap:17px;margin-top:25px;
}
.card{
 background:var(--panel);border:1px solid #263e55;
 border-radius:15px;padding:20px;margin-bottom:17px;
}
.card h3{margin:0 0 12px;font-size:16px;color:var(--green)}
.stat{font-size:25px;font-weight:bold;margin:8px 0}
.sos-card{text-align:center;padding:28px}
.sos{
 width:150px;height:150px;border-radius:50%;
 background:var(--red);color:white;border:8px solid #ff888d;
 font-size:32px;font-weight:bold;
 box-shadow:0 0 35px #f0445044;
 margin:20px auto;display:block;
}
.sos:active{transform:scale(.96)}
.secondary{
 border:1px solid #426079;background:#1a354b;
 color:white;border-radius:8px;padding:11px 15px;
}
.danger{background:#e84a54;color:white;border:0;border-radius:8px;padding:11px 15px}
.green{color:var(--green)}
.contact-form{display:flex;gap:10px;flex-wrap:wrap}
.contact-form input{flex:1;min-width:130px}
.contact-form input{
 background:#091b2d;color:white;border:1px solid #36516a;
 padding:12px;border-radius:8px;
}
.contact-item{
 display:flex;justify-content:space-between;gap:10px;
 align-items:center;padding:13px 0;border-bottom:1px solid #294057;
}
.badge{
 background:#174c3c;color:var(--green);
 border-radius:20px;padding:6px 10px;font-size:12px;
}
.section{display:none}
.section.active{display:block}
#message{color:#ffd477;min-height:22px}
footer{text-align:center;color:#8195a8;font-size:12px;padding:25px}
@media(max-width:800px){
 .sidebar{width:65px;padding:12px 5px}
 .nav{font-size:0;text-align:center;padding:15px 4px}
 .nav span{font-size:19px}
 .content{padding:18px}
 .grid{grid-template-columns:1fr}
}
@media(max-width:450px){
 .sidebar{width:54px}
 .content{padding:13px}
 .topbar{padding:0 12px}
 h1{font-size:22px}
}
</style>
</head>
<body>

<!-- LOGIN / REGISTER -->
<div id="auth" class="auth">
 <div class="auth-card">
  <div class="logo">🛡 LIFEALERT AI</div>
  <p class="tagline">Your Safety. Your Life. Our Priority.</p>

  <div id="loginBox">
   <h2>Welcome Back 👋</h2>
   <p class="muted">Login to your safety dashboard</p>
   <div class="field">
    <label>Email address</label>
    <input id="loginEmail" type="email" placeholder="Enter email">
   </div>
   <div class="field">
    <label>Password</label>
    <input id="loginPassword" type="password" placeholder="Enter password">
   </div>
   <button class="primary full" onclick="login()">LOGIN</button>
   <p class="note">New user? <button class="link" onclick="showRegister()">Create account</button></p>
  </div>

  <div id="registerBox" class="hidden">
   <h2>Create Account</h2>
   <p class="muted">Start your safety journey</p>
   <div class="field">
    <label>Full name</label>
    <input id="regName" placeholder="Your name">
   </div>
   <div class="field">
    <label>Email address</label>
    <input id="regEmail" type="email" placeholder="Your email">
   </div>
   <div class="field">
    <label>Password (minimum 6 characters)</label>
    <input id="regPassword" type="password" placeholder="Create password">
   </div>
   <button class="primary full" onclick="register()">CREATE ACCOUNT</button>
   <p class="note">Already registered? <button class="link" onclick="showLogin()">Login</button></p>
  </div>
  <p class="note">Prototype only: accounts are stored locally in this browser. Do not use real passwords or sensitive personal information until Firebase Authentication is connected.</p>
 </div>
</div>

<!-- MAIN APP -->
<div id="app" class="hidden">
 <header class="topbar">
  <div class="logo">🛡 LIFEALERT AI</div>
  <div class="user-info">
   <select id="language" onchange="changeLanguage()" style="background:#10243a;color:white;border:1px solid #345;padding:8px;border-radius:8px">
    <option value="en">English</option>
    <option value="te">తెలుగు</option>
    <option value="hi">हिंदी</option>
   </select>
   <div class="avatar" id="avatar">U</div>
   <span id="userName">User</span>
   <button class="secondary" onclick="logout()">Logout</button>
  </div>
 </header>

 <div class="layout">
  <aside class="sidebar">
   <button class="nav active" onclick="showSection('dashboard',this)"><span>🏠</span> Dashboard</button>
   <button class="nav" onclick="showSection('emergency',this)"><span>🚨</span> Emergency SOS</button>
   <button class="nav" onclick="showSection('contacts',this)"><span>👥</span> Contacts</button>
   <button class="nav" onclick="showSection('location',this)"><span>📍</span> Location</button>
   <button class="nav" onclick="showSection('profile',this)"><span>👤</span> Profile</button>
  </aside>

  <main class="content">

   <!-- DASHBOARD -->
   <section id="dashboard" class="section active">
    <div class="heading">
     <div>
      <h1 id="welcome">Safety Dashboard</h1>
      <p class="muted">Your personal emergency-response center</p>
     </div>
     <span class="badge">● DEMO MODE</span>
    </div>

    <div class="grid">
     <div class="card">
      <h3>🛡 Protection</h3>
      <div class="stat green">Ready</div>
      <p class="muted">Manual demo mode</p>
     </div>
     <div class="card">
      <h3>👥 Trusted Contacts</h3>
      <div class="stat" id="contactCount">0</div>
      <p class="muted">Saved in this browser</p>
     </div>
     <div class="card">
      <h3>📍 Location</h3>
      <div class="stat" style="font-size:18px" id="locationStatus">Not shared</div>
      <p class="muted">Browser location permission</p>
     </div>
    </div>

    <div class="card sos-card">
     <h3>Emergency Assistance</h3>
     <p class="muted">Press SOS to start a simulated emergency countdown</p>
     <button class="sos" onclick="startSOS()">SOS</button>
     <h3 id="message">System ready</h3>
     <p id="timer" class="muted"></p>
     <button class="secondary" onclick="cancelSOS()">CANCEL ALERT</button>
    </div>

    <div class="card">
     <h3>⚠️ Safety Information</h3>
     <p class="muted">This prototype does not contact emergency services or send messages to contacts. For a real emergency in India, call 112 directly.</p>
    </div>
   </section>

   <!-- EMERGENCY -->
   <section id="emergency" class="section">
    <h1>Emergency SOS</h1>
    <p class="muted">Simulate an emergency alert</p>
    <div class="card sos-card">
     <button class="sos" onclick="startSOS()">SOS</button>
     <h3 id="message2">System ready</h3>
     <p id="timer2" class="muted"></p>
     <button class="secondary" onclick="cancelSOS()">CANCEL ALERT</button>
    </div>
   </section>

   <!-- CONTACTS -->
   <section id="contacts" class="section">
    <h1>Emergency Contacts</h1>
    <p class="muted">Manage your trusted people (local demo only)</p>
    <div class="card">
     <h3>➕ Add New Contact</h3>
     <div class="contact-form">
      <input id="contactName" placeholder="Contact name">
      <input id="contactPhone" type="tel" placeholder="Phone number">
      <button class="primary" onclick="addContact()">ADD CONTACT</button>
     </div>
    </div>
    <div class="card">
     <h3>My Trusted Contacts</h3>
     <div id="contactList"><p class="muted">No contacts added yet.</p></div>
    </div>
   </section>

   <!-- LOCATION -->
   <section id="location" class="section">
    <h1>My Location</h1>
    <p class="muted">Get your current browser location</p>
    <div class="card">
     <h3>📍 GPS Location</h3>
     <p id="gpsText" class="muted">Location not requested.</p>
     <button class="primary" onclick="getLocation()">GET MY LOCATION</button>
     <p class="note">Location requires browser permission and a secure HTTPS connection.</p>
    </div>
   </section>

   <!-- PROFILE -->
   <section id="profile" class="section">
    <h1>My Profile</h1>
    <div class="card">
     <h3>Account Information</h3>
     <p id="profileName"></p>
     <p id="profileEmail" class="muted"></p>
     <p class="note">This is a local prototype profile, not a verified account.</p>
    </div>
   </section>

   <footer>LIFEALERT AI © 2026 | Demo prototype – no real alerts sent</footer>
  </main>
 </div>
</div>

<script>
let currentUser=null;
let countdown=null;
let seconds=10;
let contacts=[];

function showRegister(){
 document.getElementById('loginBox').classList.add('hidden');
 document.getElementById('registerBox').classList.remove('hidden');
}
function showLogin(){
 document.getElementById('registerBox').classList.add('hidden');
 document.getElementById('loginBox').classList.remove('hidden');
}
function register(){
 const name=document.getElementById('regName').value.trim();
 const email=document.getElementById('regEmail').value.trim().toLowerCase();
 const password=document.getElementById('regPassword').value;
 if(!name||!email||password.length<6){
  alert('Please enter your name, valid email and a password of at least 6 characters.');
  return;
 }
 let users=JSON.parse(localStorage.getItem('lifealert_demo_users')||'[]');
 if(users.some(u=>u.email===email)){
  alert('This email is already registered in this browser.');
  return;
 }
 users.push({name,email,password});
 localStorage.setItem('lifealert_demo_users',JSON.stringify(users));
 alert('Demo account created! Please login.');
 document.getElementById('loginEmail').value=email;
 showLogin();
}
function login(){
 const email=document.getElementById('loginEmail').value.trim().toLowerCase();
 const password=document.getElementById('loginPassword').value;
 const users=JSON.parse(localStorage.getItem('lifealert_demo_users')||'[]');
 const user=users.find(u=>u.email===email&&u.password===password);
 if(!user){
  alert('Account not found or password incorrect. Register first.');
  return;
 }
 currentUser=user;
 openApp();
}
function openApp(){
 document.getElementById('auth').classList.add('hidden');
 document.getElementById('app').classList.remove('hidden');
 document.getElementById('userName').textContent=currentUser.name;
 document.getElementById('welcome').textContent='Welcome, '+currentUser.name+' 👋';
 document.getElementById('avatar').textContent=currentUser.name[0].toUpperCase();
 document.getElementById('profileName').textContent='Name: '+currentUser.name;
 document.getElementById('profileEmail').textContent='Email: '+currentUser.email;
 loadContacts();
}
function logout(){
 cancelSOS();
 currentUser=null;
 document.getElementById('app').classList.add('hidden');
 document.getElementById('auth').classList.remove('hidden');
 showLogin();
}
function showSection(id,button){
 document.querySelectorAll('.section').forEach(s=>s.classList.remove('active'));
 document.getElementById(id).classList.add('active');
 document.querySelectorAll('.nav').forEach(n=>n.classList.remove('active'));
 button.classList.add('active');
}
function startSOS(){
 clearInterval(countdown);
 seconds=10;
 updateSOS('Demo countdown started','Simulated alert in '+seconds+' seconds');
 countdown=setInterval(()=>{
  seconds--;
  if(seconds<=0){
   clearInterval(countdown);
   updateSOS('Demo alert completed – no real alert sent','This prototype did not contact anyone.');
  }else{
   updateSOS('Demo countdown started','Simulated alert in '+seconds+' seconds');
  }
 },1000);
}
function updateSOS(message,timer){
 document.getElementById('message').textContent=message;
 document.getElementById('timer').textContent=timer;
 document.getElementById('message2').textContent=message;
 document.getElementById('timer2').textContent=timer;
}
function cancelSOS(){
 clearInterval(countdown);
 updateSOS('Demo alert cancelled','No emergency message was sent.');
}
function loadContacts(){
 contacts=JSON.parse(localStorage.getItem('lifealert_contacts_'+currentUser.email)||'[]');
 renderContacts();
}
function addContact(){
 const name=document.getElementById('contactName').value.trim();
 const phone=document.getElementById('contactPhone').value.trim();
 if(!name||!phone){alert('Enter contact name and phone number.');return;}
 contacts.push({name,phone});
 saveContacts();
 document.getElementById('contactName').value='';
 document.getElementById('contactPhone').value='';
}
function saveContacts(){
 localStorage.setItem('lifealert_contacts_'+currentUser.email,JSON.stringify(contacts));
 renderContacts();
}
function renderContacts(){
 document.getElementById('contactCount').textContent=contacts.length;
 const list=document.getElementById('contactList');
 if(!contacts.length){
  list.innerHTML='<p class="muted">No contacts added yet.</p>';return;
 }
 list.innerHTML='';
 contacts.forEach((c,i)=>{
  const item=document.createElement('div');
  item.className='contact-item';
  const info=document.createElement('div');
  const name=document.createElement('strong');
  name.textContent=c.name;
  const phone=document.createElement('p');
  phone.className='muted';
  phone.textContent=c.phone;
  info.append(name,phone);
  const del=document.createElement('button');
  del.className='danger';
  del.textContent='Remove';
  del.onclick=()=>{contacts.splice(i,1);saveContacts();};
  item.append(info,del);
  list.appendChild(item);
 });
}
function getLocation(){
 const text=document.getElementById('gpsText');
 if(!navigator.geolocation){
  text.textContent='Geolocation is not supported by this browser.';return;
 }
 text.textContent='Requesting location permission...';
 navigator.geolocation.getCurrentPosition(position=>{
  const lat=position.coords.latitude;
  const lon=position.coords.longitude;
  text.textContent='Latitude: '+lat.toFixed(5)+' | Longitude: '+lon.toFixed(5);
  document.getElementById('locationStatus').textContent='Location obtained';
 },error=>{
  text.textContent='Could not get location. Please allow location access.';
 },{enableHighAccuracy:true,timeout:15000});
}
function changeLanguage(){
 const lang=document.getElementById('language').value;
 const labels={
  en:{dashboard:'Dashboard',emergency:'Emergency SOS',contacts:'Contacts',location:'Location',profile:'Profile'},
  te:{dashboard:'డాష్‌బోర్డ్',emergency:'అత్యవసర SOS',contacts:'కాంటాక్ట్స్',location:'లొకేషన్',profile:'ప్రొఫైల్'},
  hi:{dashboard:'डैशबोर्ड',emergency:'आपातकालीन SOS',contacts:'संपर्क',location:'स्थान',profile:'प्रोफ़ाइल'}
 };
 const buttons=document.querySelectorAll('.nav');
 const keys=['dashboard','emergency','contacts','location','profile'];
 buttons.forEach((b,i)=>{
  const icon=b.querySelector('span').outerHTML;
  b.innerHTML=icon+' '+labels[lang][keys[i]];
 });
}
</script>
</body>
</html>
