<!DOCTYPE html>
<html lang="uz">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Shaxriyor — Portfolio</title>
  <style>
    @keyframes glow {0%,100%{text-shadow:0 0 10px #e24b4a,0 0 20px #e24b4a,0 0 40px #a32d2d}50%{text-shadow:0 0 20px #ff4444,0 0 40px #ff4444,0 0 80px #e24b4a,0 0 100px #a32d2d}}
    @keyframes pulse {0%,100%{opacity:1;transform:scale(1)}50%{opacity:.8;transform:scale(1.03)}}
    @keyframes float {0%,100%{transform:translateY(0)}50%{transform:translateY(-10px)}}
    @keyframes borderSpin {0%{transform:rotate(0deg)}100%{transform:rotate(360deg)}}
    @keyframes shimmer {0%{background-position:200% center}100%{background-position:-200% center}}
    @keyframes slideUp {from{opacity:0;transform:translateY(30px)}to{opacity:1;transform:translateY(0)}}
    @keyframes flicker {0%,19%,21%,23%,25%,54%,56%,100%{opacity:1}20%,24%,55%{opacity:.4}}
    @keyframes fire {0%,100%{transform:scaleY(1) skewX(-2deg)}50%{transform:scaleY(1.08) skewX(2deg)}}
    @keyframes particleFly {0%{opacity:1;transform:translateY(0) scale(1)}100%{opacity:0;transform:translateY(-60px) scale(0)}}
    @keyframes blink {0%,100%{border-color:#e24b4a}50%{border-color:transparent}}
    @keyframes scanline {0%{top:-10%}100%{top:110%}}

    *{box-sizing:border-box;margin:0;padding:0}
    html,body{background:#000;min-height:100vh}

    .wrap{
      background:radial-gradient(ellipse at 50% 0%,#1a0000 0%,#000 70%);
      min-height:100vh;
      padding:2.5rem 1rem;
      font-family:'JetBrains Mono',monospace;
      color:#e24b4a;
      overflow:hidden;
      position:relative;
    }
    .wrap::after{
      content:'';position:absolute;left:0;right:0;height:3px;
      background:rgba(226,75,74,.08);
      animation:scanline 4s linear infinite;pointer-events:none;
    }

    /* FIRE NAME */
    .name-section{text-align:center;margin-bottom:2.5rem;animation:slideUp .8s ease both}
    .fire-name{
      font-size:clamp(3rem,12vw,5.5rem);font-weight:900;letter-spacing:.08em;
      display:flex;justify-content:center;gap:.02em;
      animation:float 3.5s ease-in-out infinite;margin-bottom:.5rem;
    }
    .fl{
      display:inline-block;
      background:linear-gradient(180deg,#ff6666 0%,#e24b4a 40%,#a32d2d 100%);
      -webkit-background-clip:text;-webkit-text-fill-color:transparent;background-clip:text;
      filter:drop-shadow(0 0 10px #e24b4a) drop-shadow(0 2px 8px #a32d2d);
      animation:fire .8s ease-in-out infinite, flicker 5s linear infinite;
      font-weight:900;
    }
    .fl:nth-child(1){animation-delay:0s}
    .fl:nth-child(2){animation-delay:.1s}
    .fl:nth-child(3){animation-delay:.2s}
    .fl:nth-child(4){animation-delay:.3s}
    .fl:nth-child(5){animation-delay:.4s}
    .fl:nth-child(6){animation-delay:.5s}
    .fl:nth-child(7){animation-delay:.6s}
    .fl:nth-child(8){animation-delay:.7s}
    .fl:nth-child(9){animation-delay:.8s}

    .subtitle{font-size:.9rem;color:#a32d2d;letter-spacing:.2em;text-transform:uppercase;animation:pulse 2s ease-in-out infinite;margin-bottom:1rem}

    .particles{position:relative;height:30px;display:flex;justify-content:center;gap:8px;margin-bottom:1.5rem}
    .particle{width:5px;height:5px;border-radius:50%;background:#e24b4a;animation:particleFly 1.5s ease-out infinite}
    .particle:nth-child(2){animation-delay:.2s;background:#ff6666;width:4px;height:4px}
    .particle:nth-child(3){animation-delay:.4s;background:#a32d2d;width:6px;height:6px}
    .particle:nth-child(4){animation-delay:.6s;background:#ff4444}
    .particle:nth-child(5){animation-delay:.8s;background:#791f1f;width:4px;height:4px}
    .particle:nth-child(6){animation-delay:1s;background:#e24b4a;width:5px;height:5px}
    .particle:nth-child(7){animation-delay:1.2s;background:#ff8888;width:3px;height:3px}

    .typing-wrap{
      display:inline-block;overflow:hidden;white-space:nowrap;
      border-right:2px solid #e24b4a;font-size:.85rem;color:#ff8888;
      animation:blink 1s step-end infinite;min-height:1.4em;
    }

    /* AVATAR */
    .avatar-section{display:flex;justify-content:center;margin-bottom:2rem;animation:slideUp .9s ease .1s both}
    .avatar-outer{position:relative;width:130px;height:130px}
    .ring-spin{
      position:absolute;inset:-10px;border-radius:50%;border:3px solid transparent;
      background:linear-gradient(#000,#000) padding-box,
                 conic-gradient(#e24b4a 0%,#501313 50%,#e24b4a 100%) border-box;
      animation:borderSpin 2s linear infinite;
    }
    .ring-spin2{
      position:absolute;inset:-18px;border-radius:50%;border:1.5px solid transparent;
      background:linear-gradient(#000,#000) padding-box,
                 conic-gradient(transparent 0%,#e24b4a 50%,transparent 100%) border-box;
      animation:borderSpin 3s linear infinite reverse;
    }
    .avatar-circle{
      width:130px;height:130px;border-radius:50%;
      background:radial-gradient(circle at 40% 35%,#3a0000,#1a0000,#000);
      border:2px solid #a32d2d;
      display:flex;align-items:center;justify-content:center;
      font-size:2.8rem;font-weight:900;color:#e24b4a;
      animation:glow 2s ease-in-out infinite;
      position:relative;z-index:1;overflow:hidden;
    }
    .avatar-circle::after{
      content:'';position:absolute;inset:0;
      background:linear-gradient(135deg,rgba(226,75,74,.15) 0%,transparent 60%);
      border-radius:50%;
    }

    hr.div{border:none;border-top:1px solid #2a0000;margin:1.5rem 0}

    /* SOCIAL */
    .social-row{display:flex;justify-content:center;gap:10px;flex-wrap:wrap;margin:1rem 0;animation:slideUp 1s ease .2s both}
    .sbadge{
      padding:6px 14px;border-radius:6px;font-size:12px;font-weight:500;
      text-decoration:none;border:1px solid #a32d2d;background:#100000;
      color:#ff8888;transition:all .2s;animation:pulse 2.5s ease-in-out infinite;
    }
    .sbadge:hover{background:#e24b4a;color:#fff;transform:translateY(-2px);box-shadow:0 4px 20px #e24b4a55}

    /* SECTION */
    .sec{max-width:640px;margin:0 auto 2rem;animation:slideUp .8s ease .3s both}
    .sec-title{
      font-size:.85rem;font-weight:700;color:#e24b4a;
      border-left:3px solid #e24b4a;padding-left:10px;margin-bottom:1rem;
      text-shadow:0 0 10px #e24b4a44;letter-spacing:.1em;text-transform:uppercase;
    }

    /* ABOUT */
    .about-list{list-style:none;display:flex;flex-direction:column;gap:8px}
    .about-list li{font-size:13px;color:#ff8888;display:flex;align-items:center;gap:10px}
    .dot-anim{width:6px;height:6px;border-radius:50%;background:#e24b4a;flex-shrink:0;animation:pulse 1.5s ease-in-out infinite}

    /* TECH */
    .tech-grid{display:flex;flex-wrap:wrap;gap:8px}
    .tbadge{
      padding:5px 12px;border-radius:5px;font-size:12px;font-weight:500;
      background:#100000;color:#ff7777;border:1px solid #791f1f;
      transition:all .2s;cursor:default;position:relative;overflow:hidden;
    }
    .tbadge::before{
      content:'';position:absolute;top:0;left:-100%;width:100%;height:100%;
      background:linear-gradient(90deg,transparent,rgba(226,75,74,.25),transparent);
      animation:shimmer 2.5s linear infinite;
    }
    .tbadge:hover{background:#a32d2d;color:#fff;transform:scale(1.06)}

    /* STATS */
    .stats-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:12px}
    .scard{
      background:#100000;border:1px solid #791f1f;border-radius:8px;
      padding:1rem;text-align:center;transition:transform .2s;
      animation:pulse 3s ease-in-out infinite;
    }
    .scard:hover{transform:scale(1.05);border-color:#e24b4a}
    .snum{font-size:1.8rem;font-weight:700;color:#e24b4a;display:block;text-shadow:0 0 12px #e24b4a}
    .slabel{font-size:11px;color:#501313;margin-top:4px;text-transform:uppercase;letter-spacing:.1em}

    /* BARS */
    .bar-wrap{display:flex;flex-direction:column;gap:10px}
    .bar-row{display:flex;align-items:center;gap:10px}
    .bar-lang{font-size:12px;color:#ff8888;width:90px;flex-shrink:0}
    .bar-track{flex:1;height:8px;background:#100000;border-radius:4px;overflow:hidden;border:1px solid #2a0000}
    .bar-fill{height:100%;background:linear-gradient(90deg,#791f1f,#e24b4a,#ff6666);border-radius:4px}
    .bar-pct{font-size:12px;color:#791f1f;width:36px;text-align:right;flex-shrink:0}

    /* SNAKE */
    .snake-row{display:flex;gap:4px;flex-wrap:wrap;justify-content:center;padding:.75rem 0}
    .sdot{width:10px;height:10px;border-radius:50%;animation:pulse 1.5s ease-in-out infinite}

    /* QUOTE */
    .qbox{
      background:#100000;border-left:4px solid #e24b4a;
      padding:1rem 1.25rem;border-radius:0 8px 8px 0;
      font-style:italic;color:#ff8888;font-size:14px;
      animation:glow 3s ease-in-out infinite;text-align:center;
    }
  </style>
</head>
<body>
<div class="wrap">

  <!-- FIRE NAME -->
  <div class="name-section">
    <div class="fire-name">
      <span class="fl">S</span><span class="fl">h</span><span class="fl">a</span><span class="fl">x</span><span class="fl">r</span><span class="fl">i</span><span class="fl">y</span><span class="fl">o</span><span class="fl">r</span>
    </div>
    <div class="particles">
      <div class="particle"></div><div class="particle"></div><div class="particle"></div>
      <div class="particle"></div><div class="particle"></div><div class="particle"></div><div class="particle"></div>
    </div>
    <div class="subtitle">Full-Stack &amp; Mobile Developer 🚀</div>
    <div class="typing-wrap" id="typer"></div>
  </div>

  <!-- AVATAR -->
  <div class="avatar-section">
    <div class="avatar-outer">
      <div class="ring-spin2"></div>
      <div class="ring-spin"></div>
      <div class="avatar-circle">SH</div>
    </div>
  </div>

  <!-- SOCIAL -->
  <div class="social-row">
    <a class="sbadge" href="https://t.me/m24_shaxa">✈ Telegram</a>
    <a class="sbadge" href="https://github.com/Shaxriyor16">⬡ GitHub</a>
    <a class="sbadge" href="mailto:sattarovshaxriyor19@gmail.com">✉ Email</a>
  </div>

  <hr class="div">

  <!-- ABOUT -->
  <div class="sec">
    <div class="sec-title">🚀 About Me</div>
    <ul class="about-list">
      <li><span class="dot-anim"></span>Working on real-world full-stack projects</li>
      <li><span class="dot-anim" style="animation-delay:.2s"></span>Building Flutter mobile applications</li>
      <li><span class="dot-anim" style="animation-delay:.4s"></span>Creating React + API based web apps</li>
      <li><span class="dot-anim" style="animation-delay:.6s"></span>Learning Firebase &amp; backend systems</li>
      <li><span class="dot-anim" style="animation-delay:.8s"></span>Improving System Design &amp; Architecture</li>
      <li><span class="dot-anim" style="animation-delay:1s"></span>I love turning coffee ☕ into code 💻</li>
    </ul>
  </div>

  <hr class="div">

  <!-- TECH STACK -->
  <div class="sec">
    <div class="sec-title">🛠 Tech Stack</div>
    <div style="font-size:11px;color:#501313;margin-bottom:.5rem;letter-spacing:.1em;text-transform:uppercase">Languages</div>
    <div class="tech-grid" style="margin-bottom:1rem">
      <span class="tbadge">Python</span><span class="tbadge">JavaScript</span><span class="tbadge">Dart</span><span class="tbadge">C++</span>
    </div>
    <div style="font-size:11px;color:#501313;margin-bottom:.5rem;letter-spacing:.1em;text-transform:uppercase">Frontend</div>
    <div class="tech-grid" style="margin-bottom:1rem">
      <span class="tbadge">HTML5</span><span class="tbadge">CSS3</span><span class="tbadge">React</span>
    </div>
    <div style="font-size:11px;color:#501313;margin-bottom:.5rem;letter-spacing:.1em;text-transform:uppercase">Mobile</div>
    <div class="tech-grid" style="margin-bottom:1rem">
      <span class="tbadge">Flutter</span>
    </div>
    <div style="font-size:11px;color:#501313;margin-bottom:.5rem;letter-spacing:.1em;text-transform:uppercase">Backend &amp; Database</div>
    <div class="tech-grid">
      <span class="tbadge">Django</span><span class="tbadge">Firebase</span><span class="tbadge">PostgreSQL</span>
    </div>
  </div>

  <hr class="div">

  <!-- STATS -->
  <div class="sec">
    <div class="sec-title">📊 GitHub Stats</div>
    <div class="stats-grid">
      <div class="scard"><span class="snum" id="s1">0</span><div class="slabel">Commits</div></div>
      <div class="scard"><span class="snum" id="s2">0</span><div class="slabel">Repos</div></div>
      <div class="scard"><span class="snum" id="s3">0</span><div class="slabel">Stars</div></div>
    </div>
  </div>

  <hr class="div">

  <!-- LANGUAGES -->
  <div class="sec">
    <div class="sec-title">🌐 Top Languages</div>
    <div class="bar-wrap">
      <div class="bar-row"><span class="bar-lang">Python</span><div class="bar-track"><div class="bar-fill" style="width:0" id="b1"></div></div><span class="bar-pct">40%</span></div>
      <div class="bar-row"><span class="bar-lang">Dart</span><div class="bar-track"><div class="bar-fill" style="width:0" id="b2"></div></div><span class="bar-pct">30%</span></div>
      <div class="bar-row"><span class="bar-lang">JavaScript</span><div class="bar-track"><div class="bar-fill" style="width:0" id="b3"></div></div><span class="bar-pct">20%</span></div>
      <div class="bar-row"><span class="bar-lang">C++</span><div class="bar-track"><div class="bar-fill" style="width:0" id="b4"></div></div><span class="bar-pct">10%</span></div>
    </div>
  </div>

  <hr class="div">

  <!-- SNAKE -->
  <div class="sec">
    <div class="sec-title">🐍 Contribution Snake</div>
    <div class="snake-row" id="snake"></div>
  </div>

  <hr class="div">

  <!-- QUOTE -->
  <div class="sec">
    <div class="sec-title">💭 Quote</div>
    <div class="qbox">"Code is not just written, it is engineered."</div>
  </div>

</div>

<script>
  // Typing animation
  const lines = ['Full-Stack Developer','Flutter | React | Python','Building Scalable Apps','Always Learning New Things'];
  let li = 0, ci = 0, del = false;
  const tel = document.getElementById('typer');
  function tick() {
    const cur = lines[li];
    if (!del) {
      tel.textContent = cur.slice(0, ++ci);
      if (ci === cur.length) { del = true; setTimeout(tick, 1800); return; }
    } else {
      tel.textContent = cur.slice(0, --ci);
      if (ci === 0) { del = false; li = (li + 1) % lines.length; setTimeout(tick, 300); return; }
    }
    setTimeout(tick, del ? 40 : 80);
  }
  tick();

  // Count-up stats
  function countUp(id, target, dur) {
    const el = document.getElementById(id);
    const step = target / (dur / 16);
    let val = 0;
    const t = setInterval(() => {
      val = Math.min(val + step, target);
      el.textContent = Math.round(val);
      if (val >= target) clearInterval(t);
    }, 16);
  }
  setTimeout(() => {
    countUp('s1', 142, 1200);
    countUp('s2', 18, 900);
    countUp('s3', 7, 700);
  }, 400);

  // Animate bars
  const bars = [['b1', 40], ['b2', 30], ['b3', 20], ['b4', 10]];
  bars.forEach(([id, pct], i) => {
    setTimeout(() => {
      const el = document.getElementById(id);
      el.style.transition = 'width 1s ease';
      el.style.width = pct + '%';
    }, 600 + i * 150);
  });

  // Snake dots
  const sn = document.getElementById('snake');
  const cols = ['#501313','#791f1f','#a32d2d','#e24b4a','#ff6666'];
  const pattern = [0,0,1,2,3,4,3,2,1,0,1,3,4,2,0,1,2,3,4,3,2,1,0,0,1,2,3,4,3,1];
  for (let i = 0; i < 72; i++) {
    const d = document.createElement('div');
    d.className = 'sdot';
    d.style.background = cols[pattern[i % pattern.length]];
    d.style.animationDelay = (i * .06) + 's';
    sn.appendChild(d);
  }
</script>
</body>
</html>
