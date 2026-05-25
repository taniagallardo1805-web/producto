<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Tu Marca Personal · Producto Digital</title>
<style>
  @import url('https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,400;0,700;0,900;1,400&family=DM+Mono:wght@300;400;500&family=Libre+Baskerville:ital@1&display=swap');

  *, *::before, *::after { margin: 0; padding: 0; box-sizing: border-box; }

  :root {
    --cream: #F5EFE3;
    --ink: #1A1410;
    --rust: #C4501A;
    --gold: #D4A843;
    --sage: #5A6B54;
    --paper: #EDE7D8;
    --shadow: rgba(26,20,16,0.12);
  }

  html { scroll-behavior: smooth; }

  body {
    background: var(--cream);
    color: var(--ink);
    font-family: 'DM Mono', monospace;
    overflow-x: hidden;
    cursor: none;
  }

  /* CURSOR PERSONALIZADO */
  .cursor {
    width: 12px; height: 12px;
    background: var(--rust);
    border-radius: 50%;
    position: fixed; top: 0; left: 0;
    pointer-events: none; z-index: 9999;
    transition: transform 0.15s ease;
    mix-blend-mode: multiply;
  }
  .cursor-ring {
    width: 36px; height: 36px;
    border: 1.5px solid var(--rust);
    border-radius: 50%;
    position: fixed; top: 0; left: 0;
    pointer-events: none; z-index: 9998;
    transition: all 0.35s cubic-bezier(0.25, 0.46, 0.45, 0.94);
    opacity: 0.6;
  }

  /* NOISE TEXTURE OVERLAY */
  body::before {
    content: '';
    position: fixed; inset: 0;
    background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 256 256' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)' opacity='0.04'/%3E%3C/svg%3E");
    pointer-events: none; z-index: 1000;
    opacity: 0.5;
  }

  /* HERO */
  .hero {
    min-height: 100vh;
    display: grid;
    grid-template-columns: 1fr 1fr;
    position: relative;
    overflow: hidden;
  }

  .hero-left {
    padding: 60px 50px 60px 70px;
    display: flex;
    flex-direction: column;
    justify-content: center;
    position: relative;
    z-index: 2;
  }

  .edition-tag {
    font-size: 10px;
    letter-spacing: 0.35em;
    text-transform: uppercase;
    color: var(--rust);
    margin-bottom: 48px;
    display: flex; align-items: center; gap: 12px;
    opacity: 0;
    animation: fadeUp 0.8s ease 0.2s forwards;
  }
  .edition-tag::before {
    content: '';
    width: 40px; height: 1px;
    background: var(--rust);
  }

  .hero-title {
    font-family: 'Playfair Display', serif;
    font-size: clamp(54px, 6vw, 88px);
    line-height: 1.0;
    font-weight: 900;
    letter-spacing: -0.02em;
    margin-bottom: 32px;
    opacity: 0;
    animation: fadeUp 0.8s ease 0.4s forwards;
  }

  .hero-title em {
    font-style: italic;
    color: var(--rust);
    position: relative;
    display: inline-block;
  }

  .hero-desc {
    font-size: 13px;
    line-height: 1.9;
    color: var(--ink);
    opacity: 0.65;
    max-width: 380px;
    margin-bottom: 52px;
    opacity: 0;
    animation: fadeUp 0.8s ease 0.6s forwards;
  }
  .hero-desc-vis { opacity: 0.65; }

  .cta-group {
    display: flex; align-items: center; gap: 28px;
    opacity: 0;
    animation: fadeUp 0.8s ease 0.8s forwards;
  }

  .btn-main {
    background: var(--ink);
    color: var(--cream);
    font-family: 'DM Mono', monospace;
    font-size: 11px;
    letter-spacing: 0.2em;
    text-transform: uppercase;
    padding: 18px 36px;
    border: none;
    cursor: none;
    position: relative;
    overflow: hidden;
    transition: all 0.3s ease;
    text-decoration: none;
    display: inline-block;
  }
  .btn-main::after {
    content: '';
    position: absolute; inset: 0;
    background: var(--rust);
    transform: translateX(-100%);
    transition: transform 0.4s cubic-bezier(0.25, 0.46, 0.45, 0.94);
    z-index: -1;
  }
  .btn-main:hover::after { transform: translateX(0); }

  .btn-ghost {
    font-family: 'DM Mono', monospace;
    font-size: 11px;
    letter-spacing: 0.15em;
    text-transform: uppercase;
    color: var(--ink);
    opacity: 0.5;
    text-decoration: none;
    border-bottom: 1px solid currentColor;
    padding-bottom: 2px;
    transition: opacity 0.3s;
    cursor: none;
  }
  .btn-ghost:hover { opacity: 1; }

  /* HERO RIGHT — PORTADA VISUAL */
  .hero-right {
    position: relative;
    background: var(--paper);
    overflow: hidden;
    opacity: 0;
    animation: fadeIn 1.2s ease 0.3s forwards;
  }

  .book-mockup {
    position: absolute;
    top: 50%; left: 50%;
    transform: translate(-50%, -50%) rotate(-4deg);
    width: 260px;
    animation: float 6s ease-in-out infinite;
  }

  @keyframes float {
    0%, 100% { transform: translate(-50%, -50%) rotate(-4deg) translateY(0); }
    50% { transform: translate(-50%, -50%) rotate(-4deg) translateY(-18px); }
  }

  .book-cover {
    width: 260px;
    height: 340px;
    background: var(--ink);
    position: relative;
    box-shadow: 18px 18px 60px rgba(0,0,0,0.35), 4px 4px 0 var(--rust);
    display: flex;
    flex-direction: column;
    justify-content: space-between;
    padding: 32px 28px;
    overflow: hidden;
  }

  .book-cover::before {
    content: '';
    position: absolute;
    top: 0; left: 0; right: 0;
    height: 3px;
    background: var(--gold);
  }

  .book-cover-top {
    font-family: 'DM Mono', monospace;
    font-size: 9px;
    letter-spacing: 0.4em;
    text-transform: uppercase;
    color: var(--gold);
  }

  .book-cover-title {
    font-family: 'Playfair Display', serif;
    font-size: 28px;
    font-weight: 900;
    color: var(--cream);
    line-height: 1.15;
  }

  .book-cover-author {
    font-family: 'Libre Baskerville', serif;
    font-style: italic;
    font-size: 13px;
    color: var(--cream);
    opacity: 0.5;
  }

  .book-cover-deco {
    position: absolute;
    bottom: -20px; right: -20px;
    width: 130px; height: 130px;
    border: 2px solid var(--rust);
    border-radius: 50%;
    opacity: 0.15;
  }

  /* DECORATIVE LINES */
  .deco-line {
    position: absolute;
    background: var(--ink);
    opacity: 0.08;
  }
  .deco-line-1 { width: 1px; height: 100%; top: 0; left: 30%; }
  .deco-line-2 { width: 100%; height: 1px; top: 30%; left: 0; }

  /* STATS BAR */
  .stats-bar {
    background: var(--ink);
    color: var(--cream);
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    padding: 0;
    opacity: 0;
    animation: fadeIn 0.8s ease 1.2s forwards;
  }

  .stat-item {
    padding: 36px 40px;
    border-right: 1px solid rgba(245,239,227,0.1);
    position: relative;
    overflow: hidden;
    transition: background 0.3s;
    cursor: none;
  }
  .stat-item:hover { background: rgba(196,80,26,0.15); }
  .stat-item:last-child { border-right: none; }

  .stat-num {
    font-family: 'Playfair Display', serif;
    font-size: 38px;
    font-weight: 900;
    color: var(--gold);
    line-height: 1;
    margin-bottom: 8px;
  }

  .stat-label {
    font-size: 10px;
    letter-spacing: 0.25em;
    text-transform: uppercase;
    opacity: 0.45;
  }

  /* PRODUCTO SECTION */
  .section-producto {
    padding: 110px 70px;
    position: relative;
  }

  .section-header {
    display: flex;
    align-items: flex-start;
    justify-content: space-between;
    margin-bottom: 70px;
    gap: 60px;
  }

  .section-tag {
    font-size: 10px;
    letter-spacing: 0.4em;
    text-transform: uppercase;
    color: var(--rust);
    margin-bottom: 20px;
    display: flex; align-items: center; gap: 12px;
  }
  .section-tag::before {
    content: '01';
    font-size: 9px;
    opacity: 0.4;
    font-family: 'DM Mono', monospace;
  }

  .section-title {
    font-family: 'Playfair Display', serif;
    font-size: clamp(36px, 4vw, 58px);
    font-weight: 900;
    line-height: 1.1;
    max-width: 520px;
  }

  .section-title em {
    font-style: italic;
    color: var(--rust);
  }

  .section-body {
    max-width: 400px;
    font-size: 13px;
    line-height: 2;
    opacity: 0.6;
    padding-top: 8px;
  }

  /* PRODUCTO CARDS */
  .cards-grid {
    display: grid;
    grid-template-columns: 2fr 1fr 1fr;
    grid-template-rows: auto auto;
    gap: 20px;
  }

  .card {
    background: var(--paper);
    padding: 44px 40px;
    position: relative;
    overflow: hidden;
    transition: transform 0.4s cubic-bezier(0.25, 0.46, 0.45, 0.94), box-shadow 0.4s ease;
    cursor: none;
  }

  .card:hover {
    transform: translateY(-6px);
    box-shadow: 0 24px 60px var(--shadow);
  }

  .card-featured {
    grid-row: span 2;
    background: var(--ink);
    color: var(--cream);
  }

  .card-number {
    font-size: 10px;
    letter-spacing: 0.3em;
    opacity: 0.35;
    margin-bottom: 28px;
  }

  .card-icon {
    font-size: 32px;
    margin-bottom: 24px;
    display: block;
  }

  .card-title {
    font-family: 'Playfair Display', serif;
    font-size: 22px;
    font-weight: 700;
    margin-bottom: 16px;
    line-height: 1.25;
  }

  .card-featured .card-title { color: var(--gold); }

  .card-text {
    font-size: 12px;
    line-height: 1.9;
    opacity: 0.55;
  }

  .card-tag {
    position: absolute;
    bottom: 36px; right: 36px;
    font-size: 9px;
    letter-spacing: 0.25em;
    text-transform: uppercase;
    color: var(--rust);
    border: 1px solid var(--rust);
    padding: 6px 14px;
    opacity: 0.7;
  }

  .card-deco-circle {
    position: absolute;
    bottom: -40px; left: -40px;
    width: 160px; height: 160px;
    border: 2px solid var(--gold);
    border-radius: 50%;
    opacity: 0.06;
    pointer-events: none;
  }

  /* PRECIO / OFERTA */
  .section-precio {
    padding: 110px 70px;
    background: var(--ink);
    color: var(--cream);
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 80px;
    align-items: center;
  }

  .precio-left .section-tag { color: var(--gold); }
  .precio-left .section-tag::before { color: var(--gold); content: '02'; }

  .precio-left .section-title { color: var(--cream); }
  .precio-left .section-title em { color: var(--gold); }
  .precio-left .section-body { color: var(--cream); }

  .precio-box {
    background: rgba(245,239,227,0.05);
    border: 1px solid rgba(245,239,227,0.12);
    padding: 52px 48px;
    position: relative;
  }

  .precio-box::before {
    content: '';
    position: absolute;
    top: 0; left: 0; right: 0;
    height: 3px;
    background: linear-gradient(90deg, var(--rust), var(--gold));
  }

  .precio-badge {
    font-size: 9px;
    letter-spacing: 0.35em;
    text-transform: uppercase;
    color: var(--gold);
    border: 1px solid rgba(212,168,67,0.3);
    padding: 7px 18px;
    display: inline-block;
    margin-bottom: 32px;
  }

  .precio-amount {
    font-family: 'Playfair Display', serif;
    font-size: 72px;
    font-weight: 900;
    color: var(--cream);
    line-height: 1;
    margin-bottom: 8px;
  }
  .precio-amount span {
    font-size: 28px;
    vertical-align: super;
    color: var(--gold);
  }

  .precio-sub {
    font-size: 11px;
    letter-spacing: 0.15em;
    opacity: 0.4;
    margin-bottom: 40px;
    text-transform: uppercase;
  }

  .precio-items {
    list-style: none;
    margin-bottom: 44px;
  }
  .precio-items li {
    font-size: 12px;
    padding: 12px 0;
    border-bottom: 1px solid rgba(245,239,227,0.08);
    display: flex; align-items: center; gap: 14px;
    opacity: 0.75;
    line-height: 1.5;
  }
  .precio-items li::before {
    content: '✦';
    color: var(--gold);
    font-size: 8px;
    flex-shrink: 0;
  }

  .btn-comprar {
    width: 100%;
    background: var(--rust);
    color: var(--cream);
    font-family: 'DM Mono', monospace;
    font-size: 11px;
    letter-spacing: 0.25em;
    text-transform: uppercase;
    padding: 20px;
    border: none;
    cursor: none;
    transition: all 0.3s;
  }
  .btn-comprar:hover { background: var(--gold); color: var(--ink); }

  /* SOBRE TI */
  .section-sobre {
    padding: 110px 70px;
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 100px;
    align-items: center;
  }

  .sobre-visual {
    position: relative;
    height: 480px;
  }

  .sobre-card {
    position: absolute;
    width: 300px;
    background: var(--paper);
    padding: 36px 32px;
    box-shadow: 16px 16px 0 var(--rust);
  }
  .sobre-card-main { top: 0; left: 0; z-index: 2; }
  .sobre-card-back {
    top: 60px; left: 60px;
    background: var(--ink);
    z-index: 1;
    box-shadow: none;
  }

  .sobre-avatar {
    width: 64px; height: 64px;
    background: var(--ink);
    border-radius: 50%;
    margin-bottom: 20px;
    display: flex; align-items: center; justify-content: center;
    font-size: 24px;
  }

  .sobre-name {
    font-family: 'Playfair Display', serif;
    font-size: 20px;
    font-weight: 700;
    margin-bottom: 8px;
  }

  .sobre-bio {
    font-size: 11px;
    line-height: 1.8;
    opacity: 0.55;
  }

  .sobre-stat {
    margin-top: 28px;
    display: flex; gap: 28px;
  }

  .sobre-stat-num {
    font-family: 'Playfair Display', serif;
    font-size: 24px;
    font-weight: 900;
    color: var(--rust);
  }
  .sobre-stat-label {
    font-size: 9px;
    letter-spacing: 0.2em;
    text-transform: uppercase;
    opacity: 0.4;
    margin-top: 4px;
  }

  .sobre-card-back .sobre-quote {
    font-family: 'Libre Baskerville', serif;
    font-style: italic;
    font-size: 16px;
    color: var(--cream);
    line-height: 1.6;
    opacity: 0.6;
    padding-top: 40px;
  }

  /* TESTIMONIALS */
  .section-testimonios {
    padding: 110px 70px;
    background: var(--paper);
  }

  .testimonios-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 28px;
    margin-top: 64px;
  }

  .testimonio {
    padding: 40px 36px;
    background: var(--cream);
    position: relative;
    transition: transform 0.3s ease;
    cursor: none;
  }
  .testimonio:hover { transform: translateY(-4px); }

  .testimonio-quote {
    font-family: 'Playfair Display', serif;
    font-style: italic;
    font-size: 64px;
    color: var(--rust);
    line-height: 0.8;
    margin-bottom: 20px;
    opacity: 0.3;
  }

  .testimonio-text {
    font-size: 13px;
    line-height: 1.9;
    opacity: 0.65;
    margin-bottom: 32px;
  }

  .testimonio-author {
    font-size: 11px;
    letter-spacing: 0.2em;
    text-transform: uppercase;
    font-weight: 500;
  }
  .testimonio-rol {
    font-size: 10px;
    opacity: 0.4;
    margin-top: 4px;
    letter-spacing: 0.1em;
  }

  /* FAQ */
  .section-faq {
    padding: 110px 70px;
    max-width: 860px;
    margin: 0 auto;
  }

  .faq-item {
    border-bottom: 1px solid rgba(26,20,16,0.12);
    padding: 32px 0;
    cursor: none;
  }

  .faq-question {
    font-family: 'Playfair Display', serif;
    font-size: 18px;
    font-weight: 700;
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 20px;
    user-select: none;
  }

  .faq-toggle {
    width: 32px; height: 32px;
    border: 1px solid var(--rust);
    border-radius: 50%;
    display: flex; align-items: center; justify-content: center;
    font-size: 20px;
    color: var(--rust);
    flex-shrink: 0;
    transition: all 0.3s;
    font-weight: 300;
    line-height: 1;
  }

  .faq-answer {
    font-size: 13px;
    line-height: 1.9;
    opacity: 0.6;
    max-height: 0;
    overflow: hidden;
    transition: max-height 0.4s cubic-bezier(0.25, 0.46, 0.45, 0.94), padding 0.3s ease;
  }

  .faq-item.open .faq-answer {
    max-height: 300px;
    padding-top: 20px;
  }

  .faq-item.open .faq-toggle {
    background: var(--rust);
    color: var(--cream);
    transform: rotate(45deg);
  }

  /* FOOTER CTA */
  .footer-cta {
    background: var(--rust);
    color: var(--cream);
    padding: 100px 70px;
    text-align: center;
    position: relative;
    overflow: hidden;
  }

  .footer-cta::before {
    content: 'TU\AMARCA';
    font-family: 'Playfair Display', serif;
    font-size: 200px;
    font-weight: 900;
    color: rgba(245,239,227,0.05);
    position: absolute;
    top: 50%; left: 50%;
    transform: translate(-50%, -50%);
    white-space: nowrap;
    pointer-events: none;
    letter-spacing: -0.05em;
  }

  .footer-cta-tag {
    font-size: 10px;
    letter-spacing: 0.4em;
    text-transform: uppercase;
    opacity: 0.6;
    margin-bottom: 32px;
  }

  .footer-cta-title {
    font-family: 'Playfair Display', serif;
    font-size: clamp(40px, 5vw, 72px);
    font-weight: 900;
    line-height: 1.1;
    margin-bottom: 44px;
    position: relative;
  }

  .footer-cta-title em { font-style: italic; opacity: 0.7; }

  .btn-footer {
    background: var(--cream);
    color: var(--rust);
    font-family: 'DM Mono', monospace;
    font-size: 12px;
    letter-spacing: 0.25em;
    text-transform: uppercase;
    padding: 20px 52px;
    border: none;
    cursor: none;
    font-weight: 500;
    transition: all 0.3s;
    position: relative;
  }
  .btn-footer:hover {
    background: var(--ink);
    color: var(--cream);
  }

  .footer-bottom {
    background: var(--ink);
    padding: 28px 70px;
    display: flex;
    justify-content: space-between;
    align-items: center;
  }

  .footer-logo {
    font-family: 'Playfair Display', serif;
    font-size: 18px;
    font-weight: 700;
    color: var(--cream);
  }

  .footer-copy {
    font-size: 10px;
    letter-spacing: 0.2em;
    color: var(--cream);
    opacity: 0.3;
    text-transform: uppercase;
  }

  /* ANIMACIONES */
  @keyframes fadeUp {
    from { opacity: 0; transform: translateY(28px); }
    to { opacity: 1; transform: translateY(0); }
  }
  @keyframes fadeIn {
    from { opacity: 0; }
    to { opacity: 1; }
  }

  .reveal {
    opacity: 0;
    transform: translateY(32px);
    transition: opacity 0.7s ease, transform 0.7s ease;
  }
  .reveal.visible {
    opacity: 1;
    transform: translateY(0);
  }
  .reveal-delay-1 { transition-delay: 0.1s; }
  .reveal-delay-2 { transition-delay: 0.2s; }
  .reveal-delay-3 { transition-delay: 0.3s; }

  /* RESPONSIVE */
  @media (max-width: 900px) {
    .hero { grid-template-columns: 1fr; }
    .hero-right { display: none; }
    .hero-left { padding: 80px 28px 60px; }
    .stats-bar { grid-template-columns: repeat(2, 1fr); }
    .section-producto, .section-precio, .section-sobre { padding: 70px 28px; }
    .cards-grid { grid-template-columns: 1fr; }
    .section-precio, .section-sobre { grid-template-columns: 1fr; }
    .testimonios-grid { grid-template-columns: 1fr; }
    .section-testimonios, .section-faq, .footer-cta { padding: 70px 28px; }
    .footer-bottom { padding: 24px 28px; flex-direction: column; gap: 12px; }
    .section-header { flex-direction: column; gap: 24px; }
    .sobre-visual { display: none; }
  }
</style>
</head>
<body>

<div class="cursor" id="cursor"></div>
<div class="cursor-ring" id="cursorRing"></div>

<!-- HERO -->
<section class="hero">
  <div class="hero-left">
    <div class="edition-tag">Producto Digital · Edición Fundadores</div>
    <h1 class="hero-title">
      Tu conocimiento<br>
      como <em>activo</em><br>
      que trabaja<br>
      por ti
    </h1>
    <p class="hero-desc hero-desc-vis">
      Una guía profunda, un método probado y una comunidad detrás. 
      Este es el modelo que convierte lo que sabes en un producto 
      que escala sin límites.
    </p>
    <div class="cta-group">
      <a href="#precio" class="btn-main">Ver el producto →</a>
      <a href="#como-funciona" class="btn-ghost">Cómo funciona</a>
    </div>
  </div>

  <div class="hero-right">
    <div class="deco-line deco-line-1"></div>
    <div class="deco-line deco-line-2"></div>
    <div class="book-mockup">
      <div class="book-cover">
        <div class="book-cover-deco"></div>
        <div class="book-cover-top">Método · Primera edición</div>
        <div class="book-cover-title">El Arte de<br>Monetizar<br>lo que Sabes</div>
        <div class="book-cover-author">por Tu Nombre Aquí</div>
      </div>
    </div>
  </div>
</section>

<!-- STATS -->
<div class="stats-bar">
  <div class="stat-item">
    <div class="stat-num">+800</div>
    <div class="stat-label">Personas que ya lo aplican</div>
  </div>
  <div class="stat-item">
    <div class="stat-num">4.9</div>
    <div class="stat-label">Valoración media</div>
  </div>
  <div class="stat-item">
    <div class="stat-num">12 h</div>
    <div class="stat-label">Contenido aplicable</div>
  </div>
  <div class="stat-item">
    <div class="stat-num">∞</div>
    <div class="stat-label">Acceso de por vida</div>
  </div>
</div>

<!-- QUÉ INCLUYE -->
<section class="section-producto" id="como-funciona">
  <div class="section-header reveal">
    <div>
      <div class="section-tag">Qué incluye</div>
      <h2 class="section-title">Todo lo que necesitas,<br>nada que <em>sobre</em></h2>
    </div>
    <p class="section-body">
      Diseñado para que vayas de la idea a los primeros resultados 
      en el menor tiempo posible. Sin relleno, sin teoría vacía.
    </p>
  </div>

  <div class="cards-grid">
    <div class="card card-featured reveal reveal-delay-1">
      <div class="card-deco-circle"></div>
      <div class="card-number">001</div>
      <span class="card-icon">✦</span>
      <div class="card-title">El método completo en formato Guía Digital</div>
      <p class="card-text">
        Más de 180 páginas donde desglosas cada paso con ejercicios, 
        plantillas y ejemplos reales. Descargable en PDF, legible en 
        cualquier dispositivo, editable donde quieras.<br><br>
        Es el núcleo del sistema. Todo lo demás pivota aquí.
      </p>
      <div class="card-tag">Núcleo</div>
    </div>

    <div class="card reveal reveal-delay-2">
      <div class="card-number">002</div>
      <span class="card-icon">◈</span>
      <div class="card-title">Masterclasses en vídeo</div>
      <p class="card-text">
        6 sesiones grabadas donde refuerzo los conceptos más complejos con 
        pantallas, ejemplos y preguntas reales.
      </p>
    </div>

    <div class="card reveal reveal-delay-3">
      <div class="card-number">003</div>
      <span class="card-icon">⬡</span>
      <div class="card-title">Plantillas listas para usar</div>
      <p class="card-text">
        Notion, Canva y Google Docs. Copia, adapta y aplica el primer día.
      </p>
    </div>

    <div class="card reveal reveal-delay-2">
      <div class="card-number">004</div>
      <span class="card-icon">◎</span>
      <div class="card-title">Comunidad privada</div>
      <p class="card-text">
        Acceso permanente al grupo de compradores. Feedback, dudas, 
        colaboraciones y celebraciones.
      </p>
    </div>

    <div class="card reveal reveal-delay-3">
      <div class="card-number">005</div>
      <span class="card-icon">✧</span>
      <div class="card-title">Actualizaciones incluidas</div>
      <p class="card-text">
        El producto evoluciona. Cada nueva versión llega a tu correo 
        sin coste adicional. Siempre.
      </p>
    </div>
  </div>
</section>

<!-- PRECIO -->
<section class="section-precio" id="precio">
  <div class="precio-left reveal">
    <div class="section-tag">Inversión</div>
    <h2 class="section-title">Un precio justo por algo que <em>dura</em></h2>
    <p class="section-body" style="color:var(--cream)">
      Sin suscripciones, sin sorpresas. Pagas una vez y el acceso 
      es tuyo para siempre. Así de simple.
    </p>
  </div>

  <div class="precio-box reveal reveal-delay-2">
    <div class="precio-badge">✦ Acceso completo · Pago único</div>
    <div class="precio-amount"><span>€</span>97</div>
    <div class="precio-sub">Precio de lanzamiento · Fundadores</div>
    <ul class="precio-items">
      <li>Guía Digital completa (PDF, +180 páginas)</li>
      <li>6 Masterclasses en vídeo (12 horas)</li>
      <li>Kit de plantillas (Notion + Canva + Docs)</li>
      <li>Comunidad privada de por vida</li>
      <li>Todas las actualizaciones futuras incluidas</li>
      <li>Garantía de devolución 30 días sin preguntas</li>
    </ul>
    <button class="btn-comprar">Conseguir acceso ahora →</button>
  </div>
</section>

<!-- SOBRE TI -->
<section class="section-sobre">
  <div class="sobre-visual">
    <div class="sobre-card sobre-card-main">
      <div class="sobre-avatar">🧠</div>
      <div class="sobre-name">Tu Nombre Aquí</div>
      <p class="sobre-bio">
        Especialista en [tu área]. He ayudado a más de 800 personas a 
        transformar su conocimiento en ingresos reales. Este producto es 
        la destilación de años de trabajo y errores aprendidos.
      </p>
      <div class="sobre-stat">
        <div>
          <div class="sobre-stat-num">+5 años</div>
          <div class="sobre-stat-label">En el campo</div>
        </div>
        <div>
          <div class="sobre-stat-num">800+</div>
          <div class="sobre-stat-label">Estudiantes</div>
        </div>
      </div>
    </div>
    <div class="sobre-card sobre-card-back">
      <p class="sobre-quote">
        "El conocimiento que no se transmite<br>
        desaparece. El que se empaqueta bien,<br>
        trasciende."
      </p>
    </div>
  </div>

  <div class="reveal">
    <div class="section-tag">Quién hay detrás</div>
    <h2 class="section-title" style="margin-bottom:28px">No es un curso más. Hay una <em>persona real</em></h2>
    <p class="section-body" style="max-width:100%">
      [Aquí va tu historia en 3-4 líneas. Qué hacías antes, qué cambió, 
      por qué creaste este producto y qué lo hace diferente a todo lo que 
      encontrarás en otro lugar.]
      <br><br>
      Personaliza esta sección con tu voz, tu experiencia y los resultados 
      concretos que has conseguido. La autenticidad vende más que cualquier 
      promesa vacía.
    </p>
  </div>
</section>

<!-- TESTIMONIOS -->
<section class="section-testimonios">
  <div class="section-header reveal">
    <div>
      <div class="section-tag" style="--rust:#5A6B54; color: var(--sage)">Lo que dicen</div>
      <h2 class="section-title">Resultados reales de<br>personas <em>reales</em></h2>
    </div>
  </div>

  <div class="testimonios-grid">
    <div class="testimonio reveal reveal-delay-1">
      <div class="testimonio-quote">"</div>
      <p class="testimonio-text">
        En 3 semanas recuperé la inversión y ya genero ingresos pasivos 
        de manera consistente. La guía es directa, sin paja, y las plantillas 
        ahorran horas de trabajo.
      </p>
      <div class="testimonio-author">María G.</div>
      <div class="testimonio-rol">Consultora independiente</div>
    </div>
    <div class="testimonio reveal reveal-delay-2">
      <div class="testimonio-quote">"</div>
      <p class="testimonio-text">
        Tenía el conocimiento pero no sabía cómo empaquetarlo. Este método 
        me dio la estructura que necesitaba. Lancé mi primer producto en 
        menos de un mes.
      </p>
      <div class="testimonio-author">Carlos R.</div>
      <div class="testimonio-rol">Diseñador UX</div>
    </div>
    <div class="testimonio reveal reveal-delay-3">
      <div class="testimonio-quote">"</div>
      <p class="testimonio-text">
        La comunidad vale por sí sola el precio. El acceso de por vida y 
        las actualizaciones hacen que sea una compra que no caduca. Muy 
        recomendado.
      </p>
      <div class="testimonio-author">Sofía M.</div>
      <div class="testimonio-rol">Coach de carrera</div>
    </div>
  </div>
</section>

<!-- FAQ -->
<section class="section-faq">
  <div style="text-align:center; margin-bottom:64px;" class="reveal">
    <div class="section-tag" style="justify-content:center">Preguntas frecuentes</div>
    <h2 class="section-title" style="text-align:center; margin:0 auto">Todo lo que quieras <em>saber</em></h2>
  </div>

  <div class="faq-item reveal">
    <div class="faq-question">
      ¿Para quién es este producto?
      <div class="faq-toggle">+</div>
    </div>
    <div class="faq-answer">
      Para cualquier persona que tenga un conocimiento específico —ya sea de años de experiencia profesional, 
      un hobby profundo o una habilidad técnica— y quiera convertirlo en un producto digital que genere 
      ingresos de forma independiente y escalable.
    </div>
  </div>

  <div class="faq-item reveal reveal-delay-1">
    <div class="faq-question">
      ¿Cuánto tiempo necesito para ver resultados?
      <div class="faq-toggle">+</div>
    </div>
    <div class="faq-answer">
      Depende de tu nivel de partida y del tiempo que puedas dedicarle. La mayoría de quienes aplican 
      el método de forma consistente tienen su producto listo para lanzar en 3-6 semanas. Los primeros 
      ingresos llegan cuando empiezas a vender, no cuando terminas de aprender.
    </div>
  </div>

  <div class="faq-item reveal reveal-delay-2">
    <div class="faq-question">
      ¿Qué pasa si no me sirve?
      <div class="faq-toggle">+</div>
    </div>
    <div class="faq-answer">
      Tienes 30 días de garantía de devolución completa, sin preguntas. Si sientes que no es para ti, 
      escríbeme y te devuelvo el dinero en 48 horas. Así de sencillo. El riesgo es cero de tu lado.
    </div>
  </div>

  <div class="faq-item reveal reveal-delay-3">
    <div class="faq-question">
      ¿Las actualizaciones tienen coste adicional?
      <div class="faq-toggle">+</div>
    </div>
    <div class="faq-answer">
      No. Pagas una vez y cada vez que actualice el contenido, añada nuevas plantillas o suba nuevas 
      masterclasses, recibirás acceso automáticamente. Tu compra de hoy es para siempre.
    </div>
  </div>
</section>

<!-- FOOTER CTA -->
<section class="footer-cta">
  <div class="footer-cta-tag">El momento es ahora</div>
  <h2 class="footer-cta-title">
    Lo que sabes vale.<br>
    <em>Haz que otros lo vean.</em>
  </h2>
  <button class="btn-footer">Quiero acceso ahora →</button>
</section>

<footer class="footer-bottom">
  <div class="footer-logo">Tu Marca</div>
  <div class="footer-copy">© 2026 · Todos los derechos reservados</div>
</footer>

<script>
  // Cursor personalizado
  const cursor = document.getElementById('cursor');
  const ring = document.getElementById('cursorRing');
  let mouseX = 0, mouseY = 0, ringX = 0, ringY = 0;

  document.addEventListener('mousemove', (e) => {
    mouseX = e.clientX;
    mouseY = e.clientY;
    cursor.style.left = mouseX - 6 + 'px';
    cursor.style.top = mouseY - 6 + 'px';
  });

  function animateRing() {
    ringX += (mouseX - ringX - 18) * 0.12;
    ringY += (mouseY - ringY - 18) * 0.12;
    ring.style.left = ringX + 'px';
    ring.style.top = ringY + 'px';
    requestAnimationFrame(animateRing);
  }
  animateRing();

  document.querySelectorAll('button, a, .faq-item, .card, .stat-item, .testimonio').forEach(el => {
    el.addEventListener('mouseenter', () => {
      cursor.style.transform = 'scale(2)';
      ring.style.transform = 'scale(1.5)';
    });
    el.addEventListener('mouseleave', () => {
      cursor.style.transform = 'scale(1)';
      ring.style.transform = 'scale(1)';
    });
  });

  // Reveal on scroll
  const reveals = document.querySelectorAll('.reveal');
  const observer = new IntersectionObserver((entries) => {
    entries.forEach(e => {
      if (e.isIntersecting) {
        e.target.classList.add('visible');
      }
    });
  }, { threshold: 0.15 });
  reveals.forEach(el => observer.observe(el));

  // FAQ toggle
  document.querySelectorAll('.faq-item').forEach(item => {
    item.querySelector('.faq-question').addEventListener('click', () => {
      const wasOpen = item.classList.contains('open');
      document.querySelectorAll('.faq-item').forEach(i => i.classList.remove('open'));
      if (!wasOpen) item.classList.add('open');
    });
  });
</script>
</body>
</html>
