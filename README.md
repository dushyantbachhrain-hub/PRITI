# PRITI
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1" />
<title>Vintage Letter — For Priti</title>
<style>
  :root{
    --paper:#fbf3e6;
    --ink:#2e2218;
    --seal:#8b2e2e;
    --accent:#b08b4f;
    --shadow: rgba(0,0,0,0.18);
    --glass: rgba(255,255,255,0.06);
  }
  html,body{height:100%;margin:0;font-family: 'Cormorant Garamond', Georgia, serif;background: radial-gradient(circle at 10% 10%, #efe6d1 0%, #e7dbbf 25%, #d8c9a9 80%);color:var(--ink)}
  /* page container */
  .stage{height:100%;display:flex;align-items:center;justify-content:center;perspective:1400px;padding:30px}
  .paper-wrap{width:820px;max-width:96%;transform-style:preserve-3d;transition:transform 700ms cubic-bezier(.2,.8,.2,1);}

  /* parchment */
  .parchment{
    background: linear-gradient(180deg, rgba(255,252,243,1) 0%, rgba(251,243,230,1) 40%, rgba(245,233,210,1) 100%);
    border-radius:12px;
    padding:42px 56px;
    box-shadow: 0 18px 40px var(--shadow), inset 0 4px 10px rgba(0,0,0,0.04);
    transform-origin:center center;
    position:relative;
    overflow:hidden;
    border:1px solid rgba(160,130,90,0.18);
  }

  /* subtle paper noise */
  .parchment:before{content:'';position:absolute;inset:0;background-image:linear-gradient(transparent 20%, rgba(0,0,0,0.01) 21%), url('https://i.imgur.com/8fK4h1E.png');opacity:0.35;mix-blend-mode:multiply}

  /* torn edges (top-left/right) */
  .parchment:after{content:'';position:absolute;left:-40px;top:-30px;width:140px;height:140px;background:radial-gradient(circle at 30% 30%, rgba(255,255,255,0.6), transparent 30%), linear-gradient(135deg, rgba(0,0,0,0.02), transparent 40%);transform:rotate(-12deg);opacity:0.75;border-radius:50%}

  h1{font-family:'Cormorant Garamond', Georgia, serif;font-size:30px;margin:0 0 8px;color:var(--ink);text-align:center;letter-spacing:1px}
  .meta{font-size:14px;color:#77614b;text-align:center;margin-bottom:18px}

  .letter{font-size:18px;line-height:1.8;color:var(--ink);white-space:pre-wrap;max-height:520px;overflow:hidden}

  /* ink-appear animation (typewriter feel) */
  .line{opacity:0;transform:translateY(6px);animation:appear 900ms forwards;}
  .line.delay-1{animation-delay:0.15s}
  .line.delay-2{animation-delay:0.45s}
  .line.delay-3{animation-delay:0.75s}
  .line.delay-4{animation-delay:1.05s}
  .line.delay-5{animation-delay:1.35s}
  .line.delay-6{animation-delay:1.65s}
  .line.delay-7{animation-delay:1.95s}

  @keyframes appear{to{opacity:1;transform:none}}

  /* wax seal */
  .seal{
    position:absolute;right:34px;bottom:30px;width:86px;height:86px;border-radius:50%;background:linear-gradient(180deg,#9e3a3a,#7a2626);box-shadow:inset 0 6px 14px rgba(255,255,255,0.08), 0 8px 20px rgba(0,0,0,0.2);display:flex;align-items:center;justify-content:center;color:#fff;font-weight:700;font-family:Georgia}
  .seal:after{content:'';position:absolute;left:12px;top:8px;width:8px;height:8px;background:rgba(255,255,255,0.08);border-radius:50%}
  .seal .initials{font-size:20px;letter-spacing:1px}
  .seal-bounce{animation:sealPop 900ms cubic-bezier(.2,.9,.2,1)}
  @keyframes sealPop{0%{transform:scale(0.4) rotate(-18deg)}60%{transform:scale(1.06) rotate(6deg)}100%{transform:none}}

  /* buttons like old stamps */
  .actions{display:flex;gap:20px;justify-content:center;margin-top:28px}
  .btn-stamp{background:linear-gradient(180deg,#fff6ea,#f0e5cf);border:2px solid rgba(0,0,0,0.06);padding:12px 28px;border-radius:6px;box-shadow:0 6px 14px rgba(0,0,0,0.12);font-family:Georgia;color:var(--ink);cursor:pointer;transition:all .28s}
  .btn-stamp:hover{transform:translateY(-6px);box-shadow:0 22px 40px rgba(0,0,0,0.22)}

  /* 3D tilt on mouse move */
  .paper-wrap.hover{transform:rotateX(6deg) rotateY(-6deg) translateZ(6px)}

  /* subtle floating */
  @keyframes floaty{0%{transform:translateY(0)}50%{transform:translateY(-6px)}100%{transform:translateY(0)}}
  .paper-wrap{animation:floaty 6s ease-in-out infinite}

  /* response overlay */
  .overlay{position:fixed;inset:0;background:rgba(0,0,0,0.45);display:flex;align-items:center;justify-content:center;opacity:0;pointer-events:none;transition:.3s}
  .overlay.show{opacity:1;pointer-events:auto}
  .card{background:var(--paper);padding:28px;border-radius:10px;max-width:460px;box-shadow:0 20px 40px rgba(0,0,0,0.35);text-align:center}
  .card h3{margin:0 0 8px}
  .card p{color:#4a3a2c}

  /* small screen tweaks */
  @media(max-width:520px){.parchment{padding:24px}.letter{font-size:16px}}
</style>
</head>
<body>
  <div class="stage">
    <div class="paper-wrap" id="wrap">
      <div class="parchment" role="document" aria-label="vintage letter">
        <h1>My Dearest Priti,</h1>
        <div class="meta">A small, sincere request — read when your heart is quiet.</div>

        <div class="letter" id="letter">
          <div class="line delay-1">There are moments in life that arrive without a sound, yet leave their mark on the heart forever — you are one of those moments.</div>
          <div class="line delay-2">When I saw you for the first time, I couldn’t understand what this quiet pull was… but today I know — there is a gentle light in you that softens even the darkest corners of me.</div>
          <div class="line delay-3">Our stories have walked different roads, yet somehow… every path feels complete when it touches yours.</div>
          <div class="line delay-4">If I speak with complete honesty — for the first time, I’ve felt something for someone that is both a comfort when you’re near and an ache when you’re not.</div>
          <div class="line delay-5">You are not an “instant” feeling… You are the slow, deep, timeless kind of emotion that takes time to understand, and a lifetime to forget.</div>
          <div class="line delay-6">So today, I want to say just one thing — if my words reach your heart, let me walk a small journey with you. I can't promise the road will always be easy, but I can promise this — walking beside you will always feel like a blessing.</div>
          <div class="line delay-7"><strong>Priti… will you allow this shy, timeless feeling in my heart to find its home in you?</strong></div>

          <div class="actions" style="margin-top:20px;">
            <button class="btn-stamp" id="yes">☞ Yes</button>
            <button class="btn-stamp" id="no">☞ No</button>
          </div>

          <div class="seal seal-bounce" aria-hidden="true" style="right:34px;bottom:28px"><div class="initials">D</div></div>
        </div>
      </div>
    </div>
  </div>

  <div class="overlay" id="overlay">
    <div class="card" id="card">
      <h3 id="cardTitle">Thank you</h3>
      <p id="cardText">Your response has been received. I will respect it, always.</p>
      <div style="margin-top:16px"><button onclick="closeOverlay()" class="btn-stamp">Close</button></div>
    </div>
  </div>

<script>
// subtle parallax on mouse
const wrap = document.getElementById('wrap');
wrap.addEventListener('mousemove', (e)=>{
  const r = wrap.getBoundingClientRect();
  const cx = r.left + r.width/2;
  const cy = r.top + r.height/2;
  const dx = (e.clientX - cx)/40;
  const dy = (e.clientY - cy)/40;
  wrap.style.transform = `rotateX(${dy}deg) rotateY(${ -dx }deg) translateZ(6px)`;
});
wrap.addEventListener('mouseleave', ()=>{wrap.style.transform='';});

// buttons
const yes = document.getElementById('yes');
const no = document.getElementById('no');
const overlay = document.getElementById('overlay');
const cardTitle = document.getElementById('cardTitle');
const cardText = document.getElementById('cardText');

yes.addEventListener('click', ()=>{
  cardTitle.textContent = 'You said YES';
  cardText.textContent = 'My world just became brighter. Thank you, Priti.';
  overlay.classList.add('show');
});
no.addEventListener('click', ()=>{
  cardTitle.textContent = "I understand";
  cardText.textContent = 'I will respect your decision. Thank you for reading.';
  overlay.classList.add('show');
});

function closeOverlay(){overlay.classList.remove('show');}

// animate seal on load
window.addEventListener('load', ()=>{document.querySelector('.seal').classList.add('seal-bounce');});
</script>
</body>
</html>
