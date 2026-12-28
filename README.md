
<!DOCTYPE html>
<html lang="bg">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="theme-color" content="#100b25">
<title>PLEVENHIT | Твоето радио. Твоята музика.</title>
<meta name="description" content="PlevenHit – български и световни музикални хитове.">
<style>
*{box-sizing:border-box}
body{margin:0;background:#100b25;color:#fff;font-family:Arial,sans-serif}
header{text-align:center;padding:30px 15px;background:#1a1038}
.logo{font-size:38px;font-weight:900;letter-spacing:3px;
color:#65e8ff;text-shadow:0 0 12px #00d9ff,0 0 25px #a000ff}
.tagline{color:#ff75ec;font-weight:bold}
main{max-width:680px;margin:auto;padding:20px}
.hero{text-align:center;padding:35px 10px}
.hero h1{font-size:32px;text-shadow:0 0 15px #a000ff}
.panel{background:#21143f;border:1px solid #7836a8;
border-radius:20px;padding:24px;margin:20px 0;
box-shadow:0 0 18px #681b9c55}
button{border:0;border-radius:30px;padding:14px 28px;
background:linear-gradient(90deg,#00cfff,#b52cff);
color:white;font-size:17px;font-weight:bold}
audio{width:100%;margin-top:15px}
.hosts{display:flex;gap:12px}
.host{flex:1;background:#2c1b50;padding:15px;
border-radius:15px;text-align:center}
.host .emoji{font-size:42px}
h2{color:#6beaff}
p{line-height:1.6;color:#d4c9e8}
footer{text-align:center;padding:25px;color:#a99ac5}
@media(max-width:400px){.logo{font-size:30px}.hosts{gap:7px}}
</style>
</head>
<body>
<header>
 <div class="logo">PLEVENHIT</div>
 <p class="tagline">Твоето радио. Твоята музика.</p>
</header>
<main>
 <section class="hero">
  <h1>🎧 Музиката никога не спира!</h1>
  <p>Български и световни хитове. Навсякъде с теб!</p>
 </section>
 <section class="panel" style="text-align:center">
  <h2>📻 PLEVENHIT LIVE</h2>
  <p id="status">Очаквайте скоро първото излъчване!</p>
  <audio controls preload="none">
   <source src="STREAM_URL" type="audio/mpeg">
  </audio>
  <p style="font-size:12px">Радиопотокът ще бъде активиран допълнително.</p>
 </section>
 <h2>🎙️ Нашите водещи</h2>
 <section class="hosts">
  <div class="host">
   <div class="emoji">🎤</div>
   <h3>Мартин</h3>
   <p>Твоят музикален приятел</p>
  </div>
  <div class="host">
   <div class="emoji">🎧</div>
   <h3>Виктория</h3>
   <p>Твоето добро настроение</p>
  </div>
 </section>
 <section class="panel">
  <h2>🕒 Радиопрограма</h2>
  <p>06:00 – Добро утро</p>
  <p>09:00 – Morning Hits</p>
  <p>14:00 – Следобедни хитове</p>
  <p>20:00 – Вечерно настроение</p>
  <p>23:00 – Night Music</p>
 </section>
 <section class="panel">
  <h2>💜 За PlevenHit</h2>
  <p>Твоето радио. Твоята музика. Най-доброто настроение с Мартин и Виктория!</p>
 </section>
</main>
<footer>PLEVENHIT © 2026<br>Всички права запазени.</footer>
</body>
</html>
