
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>LIFEALERT AI</title>
<style>
* { box-sizing:border-box; }
body {
  margin:0;
  font-family:Arial,sans-serif;
  background:#071526;
  color:white;
}
header {
  padding:22px;
  display:flex;
  justify-content:space-between;
  align-items:center;
  background:#10243a;
}
.logo {font-size:23px;font-weight:bold;color:#39dfa0;}
.status {color:#39dfa0;font-size:13px;}
main {
  max-width:700px;
  margin:35px auto;
  padding:20px;
  text-align:center;
}
h1 {font-size:32px;}
.subtitle {color:#aabaca;}
.sos {
  width:190px;
  height:190px;
  border-radius:50%;
  border:9px solid #ff8585;
  background:#ed343f;
  color:white;
  font-size:35px;
  font-weight:bold;
  margin:35px auto;
  cursor:pointer;
  box-shadow:0 0 35px #ed343f55;
}
.sos:active {transform:scale(.96);}
.card {
  background:#10243a;
  border:1px solid #263e55;
  border-radius:15px;
  padding:20px;
  margin:15px 0;
  text-align:left;
}
.card h3 {margin-top:0;color:#39dfa0;}
button.cancel {
  background:#39dfa0;
  border:0;
  border-radius:9px;
  padding:12px 22px;
  font-weight:bold;
  cursor:pointer;
}
#message {color:#ffd477;min-height:25px;}
footer {text-align:center;color:#8fa2b5;padding:25px;}
</style>
</head>
<body>
<header>
  <div class="logo">🛡 LIFEALERT AI</div>
  <div class="status">● DEMO MODE</div>
</header>

<main>
  <h1>Your Safety Matters</h1>
  <p class="subtitle">
    Your personal emergency-response companion
  </p>

  <button class="sos" onclick="startSOS()">SOS</button>

  <h3 id="message">Ready for safety demo</h3>
  <p id="timer"></p>
  <button class="cancel" onclick="cancelSOS()">CANCEL ALERT</button>

  <div class="card">
    <h3>📍 Location</h3>
    <p id="location">Location not shared</p>
  </div>

  <div class="card">
    <h3>👥 Emergency Contacts</h3>
    <p>Add your trusted contacts in the next version.</p>
  </div>

  <div class="card">
    <h3>❤️ Protection Status</h3>
    <p>Demo mode – automatic monitoring not active.</p>
  </div>
</main>

<footer>
  LIFEALERT AI © 2026 | Protecting Lives with Technology
  <p>Demo only. No real emergency service is contacted.</p>
</footer>

<script>
let countdown;
let seconds = 10;

function startSOS() {
  clearInterval(countdown);
  seconds = 10;

  document.getElementById("message").textContent =
    "Demo emergency countdown started";

  document.getElementById("timer").textContent =
    "Simulated alert in " + seconds + " seconds";

  countdown = setInterval(() => {
    seconds--;

    document.getElementById("timer").textContent =
      "Simulated alert in " + seconds + " seconds";

    if (seconds <= 0) {
      clearInterval(countdown);
      document.getElementById("message").textContent =
        "Demo alert completed – no real alert sent";
      document.getElementById("timer").textContent =
        "Connect Firebase to build real contact notifications.";
    }
  }, 1000);
}

function cancelSOS() {
  clearInterval(countdown);
  document.getElementById("message").textContent =
    "Demo alert cancelled";
  document.getElementById("timer").textContent = "";
}

if ("geolocation" in navigator) {
  navigator.geolocation.getCurrentPosition(
    position => {
      document.getElementById("location").textContent =
        "Demo location: " +
        position.coords.latitude.toFixed(4) + ", " +
        position.coords.longitude.toFixed(4);
    },
    () => {
      document.getElementById("location").textContent =
        "Location permission not granted";
    }
  );
}
</script>
</body>
</html>

