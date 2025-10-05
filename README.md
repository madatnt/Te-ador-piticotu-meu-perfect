# Te-ador-piticotu-meu-perfect
Multumesc ca faci parte din viata meaaa
<html lang="ro">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Surpriză</title>
  <style>
    :root{
      --pink:#ffe7f0; /* roz pal */
      --card:#fff;
      --accent:#e63946; /* inimioare rosii */
      --text:#2b2b2b;
    }
    html,body{height:100%;}
    body{
      margin:0;
      font-family: Inter, system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial;
      background:var(--pink);
      color:var(--text);
      -webkit-font-smoothing:antialiased;
      -moz-osx-font-smoothing:grayscale;
      display:flex;
      align-items:center;
      justify-content:center;
      padding:24px;
      box-sizing:border-box;
    }

    /* MAIN CARD */
    .main{
      width:100%;
      max-width:820px;
      min-height:60vh;
      background:linear-gradient(180deg, rgba(255,255,255,0.9), rgba(255,255,255,0.95));
      border-radius:18px;
      box-shadow:0 10px 30px rgba(0,0,0,0.08);
      padding:36px;
      position:relative;
      overflow:hidden;
      display:flex;
      align-items:center;
      justify-content:center;
      transition:opacity .6s ease, transform .6s ease;
      opacity:0;
      transform:translateY(10px);
    }
    .main.show{opacity:1; transform:none}

    .message{
      text-align:center;
      font-size:clamp(18px,2.2vw,22px);
      line-height:1.6;
      padding:20px 32px;
      z-index:2;
    }

    /* HEARTS */
    .hearts{
      position:absolute;
      inset:0;
      pointer-events:none;
      z-index:1;
    }
    .heart{
      width:42px; height:42px;
      position:absolute;
      transform-origin:center;
      filter:drop-shadow(0 6px 12px rgba(0,0,0,0.08));
      animation:float 4s ease-in-out infinite;
    }
    /* Slight variation per-heart */
    .heart:nth-child(1){left:6%; top:12%; animation-duration:4.6s}
    .heart:nth-child(2){right:8%; top:6%; animation-duration:3.9s}
    .heart:nth-child(3){left:50%; top:4%; transform:translateX(-50%); animation-duration:4.3s}
    .heart:nth-child(4){left:12%; bottom:12%; animation-duration:4.7s}
    .heart:nth-child(5){right:16%; bottom:20%; animation-duration:3.8s}
    .heart:nth-child(6){left:74%; top:36%; animation-duration:4.1s}
    .heart:nth-child(7){right:44%; top:36%; animation-duration:4.4s}

    @keyframes float{
      0%{transform:translateY(0) translateX(0) scale(1)}
      50%{transform:translateY(-10px) translateX(0) scale(1.03)}
      100%{transform:translateY(0) translateX(0) scale(1)}
    }

    /* MODAL (custom pop-up) */
    .overlay{
      position:fixed;
      inset:0;
      display:flex;
      align-items:center;
      justify-content:center;
      background:rgba(15,15,15,0.35);
      z-index:999;
      padding:16px;
      transition:opacity .3s ease;
    }
    .modal{
      width:100%;
      max-width:420px;
      background:var(--card);
      border-radius:12px;
      padding:20px;
      box-shadow:0 14px 40px rgba(0,0,0,0.12);
      text-align:center;
    }
    .modal h3{margin:0 0 8px; font-size:18px}
    .modal p{margin:0 0 18px; color:#444}
    .buttons{display:flex; gap:12px; justify-content:center}
    button{
      padding:10px 16px;
      border-radius:10px;
      border: none;
      font-weight:600;
      cursor:pointer;
      min-width:88px;
      box-shadow:0 6px 18px rgba(0,0,0,0.06);
    }
    .btn-yes{background:var(--accent); color:white}
    .btn-no{background:#f2f2f2; color:var(--text)}

    /* small shake when choosing Nu */
    .shake{animation:shake .45s}
    @keyframes shake{0%{transform:translateX(0)}25%{transform:translateX(-6px)}50%{transform:translateX(6px)}75%{transform:translateX(-4px)}100%{transform:translateX(0)}}

    /* responsive */
    @media (max-width:520px){
      .main{padding:20px}
      .modal{padding:16px}
      .heart{width:36px;height:36px}
    }
  </style>
</head>
<body>
  <!-- Overlay modals are injected by JS -->

  <main class="main" id="mainContent" aria-hidden="true">
    <div class="hearts" aria-hidden="true">
      <!-- 7 hearts (SVG) -->
      <div class="heart"> <svg viewBox="0 0 24 24" width="100%" height="100%" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M12 21s-7.5-4.86-9.09-7.05C.97 11.8 3 8 6 8c1.66 0 2.88 1 3.5 2 .62-1 1.84-2 3.5-2 3 0 5.03 3.8 3.09 5.95C19.5 16.14 12 21 12 21z" fill="var(--accent)"/></svg></div>
      <div class="heart"> <svg viewBox="0 0 24 24" width="100%" height="100%" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M12 21s-7.5-4.86-9.09-7.05C.97 11.8 3 8 6 8c1.66 0 2.88 1 3.5 2 .62-1 1.84-2 3.5-2 3 0 5.03 3.8 3.09 5.95C19.5 16.14 12 21 12 21z" fill="var(--accent)"/></svg></div>
      <div class="heart"> <svg viewBox="0 0 24 24" width="100%" height="100%" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M12 21s-7.5-4.86-9.09-7.05C.97 11.8 3 8 6 8c1.66 0 2.88 1 3.5 2 .62-1 1.84-2 3.5-2 3 0 5.03 3.8 3.09 5.95C19.5 16.14 12 21 12 21z" fill="var(--accent)"/></svg></div>
      <div class="heart"> <svg viewBox="0 0 24 24" width="100%" height="100%" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M12 21s-7.5-4.86-9.09-7.05C.97 11.8 3 8 6 8c1.66 0 2.88 1 3.5 2 .62-1 1.84-2 3.5-2 3 0 5.03 3.8 3.09 5.95C19.5 16.14 12 21 12 21z" fill="var(--accent)"/></svg></div>
      <div class="heart"> <svg viewBox="0 0 24 24" width="100%" height="100%" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M12 21s-7.5-4.86-9.09-7.05C.97 11.8 3 8 6 8c1.66 0 2.88 1 3.5 2 .62-1 1.84-2 3.5-2 3 0 5.03 3.8 3.09 5.95C19.5 16.14 12 21 12 21z" fill="var(--accent)"/></svg></div>
      <div class="heart"> <svg viewBox="0 0 24 24" width="100%" height="100%" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M12 21s-7.5-4.86-9.09-7.05C.97 11.8 3 8 6 8c1.66 0 2.88 1 3.5 2 .62-1 1.84-2 3.5-2 3 0 5.03 3.8 3.09 5.95C19.5 16.14 12 21 12 21z" fill="var(--accent)"/></svg></div>
      <div class="heart"> <svg viewBox="0 0 24 24" width="100%" height="100%" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M12 21s-7.5-4.86-9.09-7.05C.97 11.8 3 8 6 8c1.66 0 2.88 1 3.5 2 .62-1 1.84-2 3.5-2 3 0 5.03 3.8 3.09 5.95C19.5 16.14 12 21 12 21z" fill="var(--accent)"/></svg></div>
    </div>

    <div class="message">
      Vezi? Am stiut ca poti, trebuie doar sa ai incredere in tine si cum ai depasit obstacolele astea poti sa depasesti orice problema in viata, iar unde ai dificultati eu voi fi mereu aici sa te ajut, te iubesc piticotu meu
    </div>
  </main>

  <script>
    // Modal flow: show 5 sequential custom modals. Only 'Da' advances.
    const QUESTIONS = 5;
    let index = 0;

    function createModal(n){
      const overlay = document.createElement('div');
      overlay.className = 'overlay';
      overlay.setAttribute('role','dialog');
      overlay.setAttribute('aria-modal','true');
      overlay.innerHTML = `
        <div class="modal" aria-labelledby="modalTitle" aria-describedby="modalDesc">
          <h3 id="modalTitle">Ești sigură că vrei să continui?</h3>
          <p id="modalDesc">(Apasă „Da” pentru a continua)</p>
          <div class="buttons">
            <button class="btn-yes">Da</button>
            <button class="btn-no">Nu</button>
          </div>
        </div>
      `;

      // events
      const yes = overlay.querySelector('.btn-yes');
      const no = overlay.querySelector('.btn-no');

      yes.addEventListener('click', ()=>{
        document.body.removeChild(overlay);
        index++;
        if(index >= QUESTIONS){
          showMain();
        } else {
          // small delay before next modal for nicer rhythm
          setTimeout(()=>{document.body.appendChild(createModal(index+1))}, 220);
        }
      });

      no.addEventListener('click', ()=>{
        // shake to indicate it's not allowed and show tiny hint
        const modalEl = overlay.querySelector('.modal');
        modalEl.classList.remove('shake');
        // force reflow to restart animation
        void modalEl.offsetWidth;
        modalEl.classList.add('shake');

        // update description briefly
        const p = overlay.querySelector('p');
        const original = p.textContent;
        p.textContent = 'Trebuie să apeși "Da" ca să continui.';
        setTimeout(()=> p.textContent = original, 1400);
      });

      // keyboard accessibility
      overlay.addEventListener('keydown', (e)=>{
        if(e.key === 'Enter') yes.click();
        if(e.key === 'Escape') no.click();
      });

      // focus
      setTimeout(()=> yes.focus(), 40);

      return overlay;
    }

    function showMain(){
      const main = document.getElementById('mainContent');
      // fade overlay out if any present
      const overlays = document.querySelectorAll('.overlay');
      overlays.forEach(o=> o.style.opacity = '0');

      // reveal with nice transition
      main.classList.add('show');
      main.setAttribute('aria-hidden','false');
    }

    // Start flow on first paint
    window.addEventListener('load', ()=>{
      // small delay so user sees background then modals
      document.body.appendChild(createModal(1));
    });
  </script>
</body>
</html>
