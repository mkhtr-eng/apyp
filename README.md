# apyp
omo
<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>GROK - Komunitas Crypto Merah Putih No.1</title>
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.0/css/all.min.css"/>
  <style>
    :root { --red: #ff0048; --white: #fff; --dark: #0d0d0d; }
    * { margin:0; padding:0; box-sizing:border-box; }
    body { font-family:'Segoe UI',sans-serif; background:#000; color:white; overflow-x:hidden; }
    #particles-js { position:fixed; top:0; left:0; width:100%; height:100%; z-index:-1; }

    header {
      min-height:100vh;
      display:flex;
      align-items:center;
      justify-content:center;
      text-align:center;
      background:linear-gradient(135deg,rgba(255,0,72,0.95),rgba(180,0,40,0.98)),
                 url('https://images.unsplash.com/photo-1639762681485-074b7f938ba0?w=1800') center/cover;
    }
    .logo {
      font-size:7.5rem;
      font-weight:900;
      background:linear-gradient(45deg,#fff,#ff3366,#fff);
      -webkit-background-clip:text;
      -webkit-text-fill-color:transparent;
      animation:pulse 2s infinite;
    }
    @keyframes pulse {
      0%,100%{ text-shadow:0 0 30px #ff0048; }
      50%{ text-shadow:0 0 80px #ff0048, 0 0 120px #ff0048; }
    }
    .tagline { font-size:2.2rem; margin:2rem 0; animation:fadeIn 2s; }
    .wa-float {
      position:fixed;
      bottom:20px;
      left:50%;
      transform:translateX(-50%);
      background:#25d366;
      color:white;
      padding:18px 40px;
      border-radius:50px;
      font-size:1.5rem;
      font-weight:bold;
      box-shadow:0 10px 30px rgba(37,211,102,0.6);
      z-index:9999;
      animation:bounce 2s infinite;
      text-decoration:none;
      display:flex;
      align-items:center;
      gap:15px;
    }
    @keyframes bounce {
      0%,100%{ transform:translateX(-50%) translateY(0); }
      50%{ transform:translateX(-50%) translateY(-15px); }
    }
    .btn-wa {
      background:#25d366;
      color:white;
      padding:20px 50px;
      border-radius:50px;
      font-size:1.8rem;
      font-weight:900;
      text-decoration:none;
      display:inline-flex;
      align-items:center;
      gap:15px;
      margin:0 15px 40px rgba(37,211,102,0.5);
      animation:glowWA 1.5s infinite alternate;
    }
    @keyframes glowWA {
      from { box-shadow:0 0 20px #25d366; }
      to { box-shadow:0 0 50px #25d366, 0 0 80px #25d366; }
    }
    .countdown {
      font-size:3.5rem;
      background:white;
      color:var(--red);
      padding:25px 70px;
      border-radius:5px solid var(--red);
      border-radius:60px;
      display:inline-block;
      margin:3rem 0;
    }
    .card-grid {
      display:grid;
      grid-template-columns:repeat(auto-fit,minmax(300px,1fr));
      gap:2rem;
      padding:6rem 20px;
      max-width:1300px;
      margin:0 auto;
    }
    .card {
      background:rgba(255,255,255,0.08);
      border:2px solid var(--red);
      padding:3rem 2rem;
      border-radius:25px;
      text-align:center;
      transition:0.4s;
    }
    .card:hover {
      transform:scale(1.1);
      background:rgba(255,0,72,0.2);
      box-shadow:0 0 60px rgba(255,0,72,0.6);
    }
    .join-big {
      background:linear-gradient(135deg,var(--red),#900);
      padding:6rem 2rem;
      text-align:center;
      border-radius:40px;
      margin:5rem auto;
      max-width:900px;
    }
  </style>
</head>
<body>

  <div id="particles-js"></div>

  <header>
    <div>
      <h1 class="logo">GROK</h1>
      <p class="tagline">Komunitas Crypto Merah Putih Paling Hidup 2025</p>
      <div class="countdown">PROMO SPESIAL<br><span id="timer" style="font-size:4rem;">88:88:88</span></div>
      <a href="https://wa.me/62895618060308?text=Halo%20GROK%20saya%20mau%20join%20komunitas%20VIP%20gratis!" class="btn-wa">
        <i class="fab fa-whatsapp fa-2x"></i> CHAT ADMIN SEKARANG
      </a>
    </div>
  </header>

  <div class="card-grid">
    <div class="card"><i class="fas fa-fire fa-4x" style="color:var(--red);"></i><h2>Signal VIP 95%</h2><p>Win rate tertinggi se-Indonesia</p></div>
    <div class="card"><i class="fas fa-users fa-4x" style="color:var(--red);"></i><h2>35.000+ Member</h2><p>Grup paling rame 24/7</p></div>
    <div class="card"><i class="fas fa-trophy fa-4x" style="color:var(--red);"></i><h2>Airdrop Hunter</h2><p>Setiap minggu bagi-bagi airdrop legit</p></div>
  </div>

  <div class="join-big">
    <h2 style="font-size:4rem;margin-bottom:2rem;">JOIN SEKARANG GRATIS 14 HARI</h2>
    <p style="font-size:2rem;margin-bottom:3rem;">Klik tombol hijau di bawah → langsung chat admin</p>
    <a href="https://wa.me/62895618060308?text=Bang%20saya%20mau%20join%20GROK%20VIP%20gratis%2014%20hari!" class="btn-wa">
      <i class="fab fa-whatsapp fa-3x"></i> KLIK DISINI JOIN VIA WHATSAPP
    </a>
  </div>

  <!-- Floating WA Button (selalu nempel di bawah) -->
  <a href="https://wa.me/62895618060308?text=Halo%20admin%20GROK%2C%20saya%20dari%20website%2C%20mau%20join!" class="wa-float">
    <i class="fab fa-whatsapp fa-2x"></i> CHAT ADMIN 0895-6180-60308
  </a>

  <!-- PARTICLES + JS HIDUP -->
  <script src="https://cdn.jsdelivr.net/npm/particles.js@2.0.0/particles.min.js"></script>
  <script>
    particlesJS("particles-js", {
      particles: { number:{value:150}, color:{value:["#ffffff","#ff0048"]}, size:{value:6}, move:{speed:8}, line_linked:{enable:true,color:"#ff0048",opacity:0.4} },
      interactivity: { events:{onhover:{enable:true,mode:"repulse"}} }
    });

    // Countdown dramatis
    let detik = 88*3600 + 88*60 + 88;
    setInterval(()=>{
      let h = String(Math.floor(detik/3600)).padStart(2,'0');
      let m = String(Math.floor((detik%3600)/60)).padStart(2,'0');
      let s = String(detik%60).padStart(2,'0');
      document.getElementById("timer").textContent = `${h}:${m}:${s}`;
      if(detik-- <= 0) detik = 88*3600 + 88*60 + 88;
    },1000);
  </script>
</body>
</html>
