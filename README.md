<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Move It Man - Los Angeles Moving Company</title>
  
  <!-- Google Analytics -->
  <script async src="https://www.googletagmanager.com/gtag/js?id=G-X9C6N8Y9QS"></script>
  <script>
    window.dataLayer = window.dataLayer || [];
    function gtag(){dataLayer.push(arguments);}
    gtag('js', new Date());
    gtag('config', 'G-X9C6N8Y9QS');
  </script>

  <style>
    * { margin:0; padding:0; box-sizing:border-box; }
    body {
      font-family: 'Inter', system-ui, sans-serif;
      background: #0a0a0a;
      color: #eee;
      line-height: 1.6;
    }
    header {
      height: 100vh;
      min-height: 650px;
      background: linear-gradient(rgba(0,0,0,0.75), rgba(0,0,0,0.85)), 
                  url('https://images.unsplash.com/photo-1600585154340-be6161a56a9c?ixlib=rb-4.0.3&auto=format&fit=crop&q=80') center/cover no-repeat;
      display: flex;
      flex-direction: column;
      justify-content: center;
      align-items: center;
      text-align: center;
    }
    .logo { font-size: 4rem; font-weight: 800; color: #fff; margin-bottom: 12px; }
    .tagline { font-size: 2.9rem; font-weight: 700; margin-bottom: 16px; }
    .subtag { font-size: 1.4rem; opacity: 0.9; margin-bottom: 35px; max-width: 700px; }

    .phone-btn {
      background: #ff4d00;
      color: white;
      padding: 18px 45px;
      font-size: 1.55rem;
      font-weight: 700;
      border-radius: 50px;
      text-decoration: none;
      box-shadow: 0 10px 30px rgba(255,77,0,0.4);
    }

    section { padding: 100px 20px; max-width: 1100px; margin: 0 auto; }
    h2 { font-size: 2.8rem; text-align: center; margin-bottom: 50px; color: #fff; }

    .gallery {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
      gap: 18px;
      margin: 50px 0;
    }
    .gallery img {
      width: 100%;
      height: 240px;
      object-fit: cover;
      border-radius: 16px;
      box-shadow: 0 8px 25px rgba(0,0,0,0.5);
    }

    .services, .features {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
      gap: 30px;
    }
    .service-card, .feature {
      background: #111;
      padding: 35px 25px;
      border-radius: 16px;
    }
    .service-card h3, .feature h3 {
      color: #ff4d00;
      margin: 15px 0;
    }

    footer {
      background: #000;
      text-align: center;
      padding: 60px 20px;
    }
    .final-phone {
      font-size: 2.2rem;
      color: #ff4d00;
      text-decoration: none;
      font-weight: 700;
    }
  </style>
</head>
<body>

  <header>
    <div class="logo">Move It Man</div>
    <h1 class="tagline">Stress-Free Moving Across California</h1>
    <p class="subtag">Licensed • Insured • Professional Team<br>Fast. Careful. Reliable.</p>
    <a href="tel:+17472204351" class="phone-btn">Call (747) 220-4351</a>
  </header>

  <section>
    <h2>Our Recent Moves</h2>
    <div class="gallery">
      <img src="https://images.unsplash.com/photo-1586528116311-0d0a2f5d9c1d" alt="Moving Truck">
      <img src="https://images.unsplash.com/photo-1600585154340-be6161a56a9c" alt="Professional Movers">
      <img src="https://images.unsplash.com/photo-1616594039964-7b3a5c7b0e8f" alt="Packing">
    </div>
  </section>

  <section>
    <h2>Our Services</h2>
    <div class="services">
      <div class="service-card">
        <h3>Local Moving</h3>
        <p>Los Angeles, Orange County, Ventura County and surrounding areas.</p>
      </div>
      <div class="service-card">
        <h3>Long Distance Moving</h3>
        <p>Anywhere in California — from LA to San Francisco, San Diego, Sacramento and beyond.</p>
      </div>
      <div class="service-card">
        <h3>Packing &amp; Unpacking</h3>
        <p>Full packing service with high-quality materials. We pack — you relax.</p>
      </div>
    </div>
  </section>

  <section class="why-us" style="background:#111;">
    <h2>Why Choose Move It Man</h2>
    <div class="features">
      <div class="feature">
        <h3>✅ Fully Licensed & Insured</h3>
        <p>California PUC licensed. Over $1M liability insurance.</p>
      </div>
      <div class="feature">
        <h3>✅ On-Time Guarantee</h3>
        <p>We show up when we promise. Late arrival = discount.</p>
      </div>
      <div class="feature">
        <h3>✅ Professional Team</h3>
        <p>Experienced movers who treat your belongings with care.</p>
      </div>
      <div class="feature">
        <h3>✅ Transparent Pricing</h3>
        <p>No hidden fees. Honest rates from $119/hour for 2 movers.</p>
      </div>
    </div>
  </section>

  <section>
    <h2>Ready to Move?</h2>
    <p style="text-align:center; font-size:1.45rem; max-width:750px; margin:0 auto 40px;">
      Get a fast quote in under 60 seconds.<br>Call us now — we answer the same day.
    </p>
    <div style="text-align:center; margin:40px 0;">
      <a href="tel:+17472204351" class="final-phone">(747) 220-4351</a>
    </div>
    <p style="text-align:center; opacity:0.8;">
      Serving all of Los Angeles County • Orange County • Ventura County • Statewide California
    </p>
  </section>

  <footer>
    <p style="margin-bottom:10px;">Move It Man — Professional Moving Services in California</p>
    <p>© 2026 Move It Man. All rights reserved.</p>
  </footer>
</body>
</html>
