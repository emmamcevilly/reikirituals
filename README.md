<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Lumina Reiki — Healing Through Energy</title>
  <link rel="stylesheet" href="style.css" />
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,300;0,400;0,500;1,300;1,400&family=Jost:wght@300;400;500&display=swap" rel="stylesheet">
</head>
<body>

  <!-- NAV -->
  <nav class="nav">
    <a href="index.html" class="nav-logo">Lumina<span>Reiki</span></a>
    <ul class="nav-links">
      <li><a href="index.html" class="active">Reiki</a></li>
      <li><a href="services.html">Services</a></li>
      <li><a href="contact.html">Contact</a></li>
    </ul>
    <button class="nav-toggle" onclick="toggleMenu()">☰</button>
  </nav>

  <!-- HERO -->
  <section class="hero">
    <div class="hero-orb orb-1"></div>
    <div class="hero-orb orb-2"></div>
    <div class="hero-orb orb-3"></div>
    <div class="hero-content">
      <p class="hero-eyebrow">Ancient healing, modern peace</p>
      <h1 class="hero-title">Energy flows<br/><em>where intention goes</em></h1>
      <p class="hero-sub">Reiki is a gentle Japanese healing art that restores balance to body, mind, and spirit through the conscious direction of life-force energy.</p>
      <a href="services.html" class="btn-primary">Explore sessions</a>
    </div>
    <div class="hero-scroll">scroll <span class="scroll-line"></span></div>
  </section>

  <!-- WHAT IS REIKI -->
  <section class="section section-light" id="what">
    <div class="container two-col">
      <div class="col-visual">
        <div class="lotus-wrap">
          <svg viewBox="0 0 300 300" class="lotus-svg" xmlns="http://www.w3.org/2000/svg">
            <defs>
              <radialGradient id="petal-grad" cx="50%" cy="60%" r="55%">
                <stop offset="0%" stop-color="#e8d5c4" stop-opacity="0.9"/>
                <stop offset="100%" stop-color="#c4a882" stop-opacity="0.4"/>
              </radialGradient>
              <radialGradient id="center-grad" cx="50%" cy="50%" r="50%">
                <stop offset="0%" stop-color="#f5ede4"/>
                <stop offset="100%" stop-color="#d4a97a"/>
              </radialGradient>
            </defs>
            <!-- outer petals -->
            <ellipse cx="150" cy="90"  rx="22" ry="55" fill="url(#petal-grad)" opacity="0.7" transform="rotate(0 150 150)"/>
            <ellipse cx="150" cy="90"  rx="22" ry="55" fill="url(#petal-grad)" opacity="0.7" transform="rotate(45 150 150)"/>
            <ellipse cx="150" cy="90"  rx="22" ry="55" fill="url(#petal-grad)" opacity="0.7" transform="rotate(90 150 150)"/>
            <ellipse cx="150" cy="90"  rx="22" ry="55" fill="url(#petal-grad)" opacity="0.7" transform="rotate(135 150 150)"/>
            <ellipse cx="150" cy="90"  rx="22" ry="55" fill="url(#petal-grad)" opacity="0.7" transform="rotate(180 150 150)"/>
            <ellipse cx="150" cy="90"  rx="22" ry="55" fill="url(#petal-grad)" opacity="0.7" transform="rotate(225 150 150)"/>
            <ellipse cx="150" cy="90"  rx="22" ry="55" fill="url(#petal-grad)" opacity="0.7" transform="rotate(270 150 150)"/>
            <ellipse cx="150" cy="90"  rx="22" ry="55" fill="url(#petal-grad)" opacity="0.7" transform="rotate(315 150 150)"/>
            <!-- inner petals -->
            <ellipse cx="150" cy="110" rx="15" ry="38" fill="url(#petal-grad)" opacity="0.85" transform="rotate(22.5 150 150)"/>
            <ellipse cx="150" cy="110" rx="15" ry="38" fill="url(#petal-grad)" opacity="0.85" transform="rotate(67.5 150 150)"/>
            <ellipse cx="150" cy="110" rx="15" ry="38" fill="url(#petal-grad)" opacity="0.85" transform="rotate(112.5 150 150)"/>
            <ellipse cx="150" cy="110" rx="15" ry="38" fill="url(#petal-grad)" opacity="0.85" transform="rotate(157.5 150 150)"/>
            <ellipse cx="150" cy="110" rx="15" ry="38" fill="url(#petal-grad)" opacity="0.85" transform="rotate(202.5 150 150)"/>
            <ellipse cx="150" cy="110" rx="15" ry="38" fill="url(#petal-grad)" opacity="0.85" transform="rotate(247.5 150 150)"/>
            <ellipse cx="150" cy="110" rx="15" ry="38" fill="url(#petal-grad)" opacity="0.85" transform="rotate(292.5 150 150)"/>
            <ellipse cx="150" cy="110" rx="15" ry="38" fill="url(#petal-grad)" opacity="0.85" transform="rotate(337.5 150 150)"/>
            <!-- center -->
            <circle cx="150" cy="150" r="28" fill="url(#center-grad)"/>
            <circle cx="150" cy="150" r="16" fill="#e8cfa8" opacity="0.8"/>
            <circle cx="150" cy="150" r="6" fill="#c4905a" opacity="0.9"/>
          </svg>
          <div class="pulse-ring"></div>
          <div class="pulse-ring delay1"></div>
        </div>
      </div>
      <div class="col-text">
        <span class="label">What is Reiki?</span>
        <h2>The art of<br/><em>conscious healing</em></h2>
        <p>Reiki (pronounced ray-key) is a Japanese technique developed by Mikao Usui in the early 20th century. The word itself comes from two Japanese concepts: <em>Rei</em> — universal life — and <em>Ki</em> — energy or life force.</p>
        <p>Practitioners channel this universal energy through their hands, directing it toward the recipient to promote relaxation, reduce stress, and support the body's natural healing processes.</p>
        <div class="divider-ornament">✦</div>
        <p>Reiki is not a religion, nor a medical treatment — it is a complementary practice that works in harmony with all conventional care.</p>
      </div>
    </div>
  </section>

  <!-- PRINCIPLES -->
  <section class="section section-warm" id="principles">
    <div class="container center-text">
      <span class="label">The five principles</span>
      <h2>Mikao Usui's<br/><em>guiding precepts</em></h2>
    </div>
    <div class="container principles-grid">
      <div class="principle-card" style="--delay:0s">
        <span class="principle-num">一</span>
        <p>Just for today,<br/>I will not be angry</p>
      </div>
      <div class="principle-card" style="--delay:.1s">
        <span class="principle-num">二</span>
        <p>Just for today,<br/>I will not worry</p>
      </div>
      <div class="principle-card" style="--delay:.2s">
        <span class="principle-num">三</span>
        <p>Just for today,<br/>I will be grateful</p>
      </div>
      <div class="principle-card" style="--delay:.3s">
        <span class="principle-num">四</span>
        <p>Just for today,<br/>I will do my work honestly</p>
      </div>
      <div class="principle-card" style="--delay:.4s">
        <span class="principle-num">五</span>
        <p>Just for today,<br/>I will be kind to every living thing</p>
      </div>
    </div>
  </section>

  <!-- HOW IT WORKS -->
  <section class="section section-light" id="how">
    <div class="container center-text">
      <span class="label">A session with me</span>
      <h2>What to <em>expect</em></h2>
    </div>
    <div class="container steps-grid">
      <div class="step">
        <div class="step-icon">◯</div>
        <h3>Arrival &amp; intention</h3>
        <p>We begin with a gentle conversation. You share what you need, I set an intention. There is no right or wrong — only openness.</p>
      </div>
      <div class="step-connector">—</div>
      <div class="step">
        <div class="step-icon">◎</div>
        <h3>The session</h3>
        <p>You lie fully clothed on a comfortable table. My hands rest lightly on or just above your body, guiding energy to where it is needed most.</p>
      </div>
      <div class="step-connector">—</div>
      <div class="step">
        <div class="step-icon">●</div>
        <h3>Integration</h3>
        <p>We close with stillness. I offer reflections and guidance so the healing continues long after you leave the space.</p>
      </div>
    </div>
  </section>

  <!-- BENEFITS -->
  <section class="section section-soft" id="benefits">
    <div class="container two-col reverse">
      <div class="col-text">
        <span class="label">Benefits</span>
        <h2>How Reiki<br/><em>supports you</em></h2>
        <ul class="benefit-list">
          <li><span>✦</span> Deep relaxation &amp; stress relief</li>
          <li><span>✦</span> Reduced anxiety and emotional tension</li>
          <li><span>✦</span> Improved sleep quality</li>
          <li><span>✦</span> Clarity of mind and renewed focus</li>
          <li><span>✦</span> Support during grief or major life transitions</li>
          <li><span>✦</span> Greater sense of inner peace</li>
          <li><span>✦</span> Complementary support for medical treatment</li>
        </ul>
        <a href="services.html" class="btn-secondary">View my services →</a>
      </div>
      <div class="col-visual">
        <div class="chakra-stack">
          <div class="chakra" style="--c:#b5c8e2;--s:70px;--delay:0s"></div>
          <div class="chakra" style="--c:#b2d4c8;--s:58px;--delay:.2s"></div>
          <div class="chakra" style="--c:#c8d4a8;--s:52px;--delay:.4s"></div>
          <div class="chakra" style="--c:#e2d08a;--s:48px;--delay:.6s"></div>
          <div class="chakra" style="--c:#e2b882;--s:44px;--delay:.8s"></div>
          <div class="chakra" style="--c:#e09090;--s:40px;--delay:1s"></div>
          <div class="chakra" style="--c:#c496c0;--s:36px;--delay:1.2s"></div>
        </div>
      </div>
    </div>
  </section>

  <!-- CTA -->
  <section class="section section-cta">
    <div class="container center-text">
      <div class="hero-orb orb-cta1"></div>
      <div class="hero-orb orb-cta2"></div>
      <span class="label">Ready to begin?</span>
      <h2>Your journey<br/><em>starts here</em></h2>
      <p>Choose the session that resonates with you and book your first appointment today.</p>
      <div class="cta-buttons">
        <a href="services.html" class="btn-primary">See services &amp; pricing</a>
        <a href="contact.html" class="btn-ghost">Get in touch</a>
      </div>
    </div>
  </section>

  <!-- FOOTER -->
  <footer class="footer">
    <div class="container footer-inner">
      <div class="footer-logo">Lumina<span>Reiki</span></div>
      <nav class="footer-nav">
        <a href="index.html">Reiki</a>
        <a href="services.html">Services</a>
        <a href="contact.html">Contact</a>
      </nav>
      <p class="footer-note">Reiki is a complementary practice and does not replace medical care.<br/>© 2025 Lumina Reiki. Made with intention.</p>
    </div>
  </footer>

  <script src="main.js"></script>
</body>
</html>
