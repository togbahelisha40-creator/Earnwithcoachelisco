# Earnwithcoachelisco
I want a website for my Facebook page, my WhatsApp channel and my digitstem account. This is to educate and promise my digitstem product ultimate money machine. And also to motivate people about online money making 
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1" />
<title>Earn With Coach Elisco — Ultimate Money Machine</title>
<meta name="description" content="Join EarnWithCoachElisco on WhatsApp and learn to earn with Digitstem's Ultimate Money Machine. Coach Elisha E Togbah." />
<style>
  :root{
    --accent:#0a7cff;
    --muted:#9aa2b2;
    --glass:rgba(255,255,255,0.06);
    --bg-overlay: rgba(2,6,23,0.66);
  }
  *{box-sizing:border-box;margin:0;padding:0}
  html,body{height:100%}
  body{
    font-family:Inter, system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial;
    color: #e6eef8;
    line-height:1.5;
    -webkit-font-smoothing:antialiased;
    -moz-osx-font-smoothing:grayscale;
    background: linear-gradient(180deg,#031018 0%, #071423 100%);
    padding-bottom:120px;
  }

  /* Background image layer (will use inline data URI if provided, otherwise local files) */
  .bg{
    position:fixed; inset:0; z-index:-2;
    background-size:cover;
    background-position:center;
    filter: blur(6px) brightness(.45) contrast(.95);
  }
  .overlay{position:fixed; inset:0; background:var(--bg-overlay); z-index:-1;opacity:0.9}

  .wrap{max-width:1100px;margin:40px auto;padding:28px;}
  header{display:flex;align-items:center;gap:18px;padding:8px 0 20px 0}
  .logo img{width:116px;height:auto;border-radius:12px;box-shadow:0 10px 30px rgba(0,0,0,0.6)}
  .brand h1{font-size:1.6rem;color:#fff;margin-bottom:4px}
  .brand p{color:var(--muted);font-size:0.95rem}

  .hero{display:grid;grid-template-columns:1fr 360px;gap:28px;align-items:start;margin-top:12px}
  .hero-left{padding:18px;background:linear-gradient(180deg, rgba(255,255,255,0.02), rgba(255,255,255,0.01));border-radius:14px;box-shadow:0 10px 40px rgba(2,6,23,0.6)}
  .hero-left h2{font-size:2rem;color:#fff;margin-bottom:12px}
  .hero-left p{color:var(--muted);margin-bottom:18px}
  .cta-row{display:flex;gap:12px;flex-wrap:wrap}
  .btn{background:var(--accent);color:#fff;padding:12px 18px;border-radius:10px;text-decoration:none;font-weight:700;display:inline-block;box-shadow:0 8px 30px rgba(10,124,255,0.14)}
  .btn.ghost{background:transparent;border:1px solid rgba(255,255,255,0.06);color:#fff}

  .card{margin-top:18px;padding:16px;border-radius:12px;background:linear-gradient(180deg, rgba(255,255,255,0.015), rgba(255,255,255,0.01));color:#fff}
  .product-title{font-weight:700;font-size:1.1rem;margin-bottom:8px}
  .features{display:flex;flex-direction:column;gap:8px;color:var(--muted);margin-top:12px;font-size:0.98rem}

  aside.card{padding:22px;text-align:center;border-radius:14px}

  .socials{margin-top:14px;display:flex;flex-direction:column;gap:8px}
  .socials a{color:#fff;text-decoration:none;font-weight:600}

  .footer{margin:28px auto 80px; color:var(--muted); text-align:center; font-size:0.95rem}

  /* WhatsApp floating button */
  .whatsapp{
    position:fixed; right:20px; bottom:20px; z-index:9999;
  }
  .whatsapp a{
    display:flex;align-items:center;justify-content:center;
    width:64px;height:64px;border-radius:999px;background:#25D366;
    color:#fff;text-decoration:none;font-size:28px;box-shadow:0 10px 30px rgba(37,211,102,0.18)
  }

  @media (max-width:980px){
    .hero{grid-template-columns:1fr}
    .logo img{width:90px}
    .hero-left h2{font-size:1.5rem}
  }

  /* small helper */
  .muted{color:var(--muted);font-size:0.95rem}
  .center{display:flex;align-items:center;gap:10px}
</style>
</head>
<body>

<!-- BACKGROUND IMAGE OPTIONS:
  Option 1 (self-contained): replace BACKGROUND_DATA_URI below with your background image Base64 data URI (data:image/jpeg;base64,...)
  Option 2 (file in same folder): remove style attribute from .bg div and ensure background.jpg exists in same folder.
-->
<div class="bg" id="bgLayer"></div>
<div class="overlay"></div>

<div class="wrap">
  <header>
    <div class="logo">
      <!-- LOGO OPTIONS:
           Option 1 (self-contained): replace LOGO_DATA_URI below with your logo Base64 data URI (data:image/png;base64,...)
           Option 2 (file in same folder): use <img src="logo.png" ...> and ensure logo.png exists next to index.html
      -->
      <img id="logoImg" src="" alt="Ultimate Money Machine — Coach Elisco" />
    </div>

    <div class="brand">
      <h1>Earn With Coach Elisco</h1>
      <p>Elisha E Togbah — Digitstem Affiliate • Ultimate Money Machine</p>
    </div>
  </header>

  <main class="hero" role="main">
    <section class="hero-left" id="about">
      <h2>Build real digital income with the Ultimate Money Machine</h2>
      <p>Join my WhatsApp channel for daily training, ads templates, and step-by-step guidance to start earning with Digitstem.</p>

      <div class="cta-row" style="margin-top:14px">
        <a class="btn" href="https://digitstem.com/t/MEhRZG1VL2FnRjBDS2hFbGJaYk52QT09-Mzc4NTg1" target="_blank" rel="noopener">Get Ultimate Money Machine</a>
        <a class="btn ghost" href="#about">Learn More</a>
      </div>

      <div class="card" aria-labelledby="features-title">
        <div id="features-title" class="product-title">What's inside</div>
        <div class="features">
          <div>• Step-by-step marketing funnels for beginners</div>
          <div>• Ads swipe files and high-converting templates</div>
          <div>• WhatsApp & Facebook ads mastery</div>
          <div>• Community support & mentorship</div>
        </div>

        <div class="socials" style="margin-top:14px">
          <div><strong>WhatsApp Channel:</strong> <a href="https://whatsapp.com/channel/0029VbBuw2g1SWt9wkhvup0W" target="_blank" rel="noopener">EarnWithCoachElisco</a></div>
          <div><strong>Facebook Page:</strong> <a href="https://www.facebook.com/share/17gGkKbUnv/" target="_blank" rel="noopener">Elisco Ads Site</a></div>
          <div><strong>Instagram:</strong> Elisco Elisha Togbah</div>
          <div><strong>TikTok:</strong> @earnwithcoachelisco</div>
        </div>
      </div>
    </section>

    <aside class="card" aria-labelledby="product-title">
      <img src="" id="cardLogo" alt="Ultimate Money Machine" style="max-width:100%;border-radius:12px;margin-bottom:12px" />
      <div id="product-title" style="font-weight:700;margin-bottom:8px">Ultimate Money Machine</div>
      <div class="muted" style="margin-bottom:12px">Digitstem’s proven system to turn beginners into affiliates and paid ads sellers.</div>
      <a class="btn" href="https://digitstem.com/t/MEhRZG1VL2FnRjBDS2hFbGJaYk52QT09-Mzc4NTg1" target="_blank" rel="noopener">Buy / Enroll</a>
    </aside>
  </main>

  <footer class="footer">
    © 2025 Elisha E Togbah • EarnWithCoachElisco — All rights reserved
  </footer>
</div>

<!-- WhatsApp floating button (you can change the wa.me number to your preferred WhatsApp number) -->
<div class="whatsapp" aria-hidden="false">
  <!-- Use wa.me link format: https://wa.me/<countrycode+number> e.g. 2351551518157 -->
  <a href="https://wa.me/2351551518157" target="_blank" rel="noopener" title="Chat on WhatsApp">💬</a>
</div>

<script>
  /***********************
   * Image options & auto-fallbacks
   *
   * Replace the placeholder values below with your own:
   * - If you have the Base64 data URI for the image, paste it into the variable (e.g. 'data:image/png;base64,AAA...')
   * - OR save your images as logo.png and background.jpg next to this index.html file and they will be used automatically.
   ***********************/

  // OPTION A: Paste base64 data URIs here (recommended if you want one single file)
  var LOGO_DATA_URI = ""; // e.g. "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAA..."
  var BG_DATA_URI   = ""; // e.g. "data:image/jpeg;base64,/9j/4AAQSkZJRgABAQAAAQABAAD..."

  // DOM nodes
  var logoImg = document.getElementById('logoImg');
  var cardLogo = document.getElementById('cardLogo');
  var bgLayer = document.getElementById('bgLayer');

  function applyImages() {
    // Try data URI first
    if (LOGO_DATA_URI && LOGO_DATA_URI.length > 50) {
      logoImg.src = LOGO_DATA_URI;
      cardLogo.src = LOGO_DATA_URI;
    } else {
      // fallback to local file 'logo.png' (must be in same folder)
      logoImg.src = 'logo.png';
      cardLogo.src = 'logo.png';
    }

    if (BG_DATA_URI && BG_DATA_URI.length > 50) {
      bgLayer.style.backgroundImage = "url('" + BG_DATA_URI + "')";
    } else {
      // fallback to local file 'background.jpg' (must be in same folder)
      // if background.jpg is missing, we also show a subtle gradient so page still looks premium
      bgLayer.style.backgroundImage = "url('background.jpg')";
      bgLayer.style.backgroundColor = "#071423";
    }
  }

  // Initialize
  applyImages();

  // Optional: simple analytics friendly snippet (no external calls)
  (function(){
    // track views in console for now
    console.log("EarnWithCoachElisco page loaded - Digitstem Ultimate Money Machine");
  })();
</script>

<!--
INSTRUCTIONS:
1) To create a fully self-contained single file (no separate image files), open your logo image and background image
   in a base64 encoder and paste the resulting strings into LOGO_DATA_URI and BG_DATA_URI (include the data:<mime>;base64, prefix).
   Example: LOGO_DATA_URI = "data:image/png;base64,iVBORw0KGgoAAAANS..."
2) If you prefer not to use base64, place files named logo.png and background.jpg in the same folder as this index.html.
3) Upload the single file or folder to Netlify / Vercel / GitHub Pages to get a live link.
4) To share on WhatsApp, copy the site URL and paste it in your WhatsApp message or channel.
-->

</body>
</html>
