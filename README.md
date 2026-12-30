<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Mad — portfolio</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;700&family=Space+Grotesk:wght@300;400;500;600;700&family=Space+Mono:wght@400;700&display=swap" rel="stylesheet">
<style>
  :root{
    --bg:#070b14;
    --fg:#e6eefc;
    --muted:#6b7a94;
    --line:#131c2e;
    --c1:#4fc3f7;
    --c2:#2979ff;
    --c3:#a855f7;
    --c4:#ff4fd8;
    --grad:linear-gradient(90deg, var(--c1), var(--c2), var(--c3), var(--c4), var(--c1));
    --grad-diag:linear-gradient(135deg, var(--c1), var(--c2), var(--c3), var(--c4), var(--c1));
  }
  *{margin:0;padding:0;box-sizing:border-box}
  html{scroll-behavior:smooth}
  body{
    background:var(--bg);
    color:var(--fg);
    font-family:'Space Grotesk',system-ui,sans-serif;
    font-weight:300;
    line-height:1.6;
    -webkit-font-smoothing:antialiased;
    overflow-x:hidden;
  }
  body::before{
    content:"";
    position:fixed;inset:0;
    pointer-events:none;
    background:
      radial-gradient(circle at 20% -10%, rgba(79,195,247,.12), transparent 55%),
      radial-gradient(circle at 90% 10%, rgba(41,121,255,.14), transparent 50%),
      radial-gradient(circle at 70% 90%, rgba(168,85,247,.14), transparent 55%),
      radial-gradient(circle at 10% 80%, rgba(255,79,216,.10), transparent 50%);
    z-index:0;
  }
  .wrap{position:relative;z-index:1;max-width:900px;margin:0 auto;padding:0 32px}

  @keyframes gradientShift{
    0%  { background-position: 0% 50%; }
    50% { background-position: 100% 50%; }
    100%{ background-position: 0% 50%; }
  }
  .logo,
  .tag,
  .tag::before,
  h1 span,
  .facts span:last-child,
  .project-mark,
  .skill .num,
  .process .step .num,
  .btn,
  .channel-line a,
  .modal-tag,
  .modal .tg .icon,
  .modal .tg .handle{
    background-size: 300% 300%;
    animation: gradientShift 10s ease infinite;
  }

  nav{
    position:fixed;top:0;left:0;right:0;
    background:rgba(7,11,20,.72);
    backdrop-filter:blur(12px);
    border-bottom:1px solid var(--line);
    z-index:10;
  }
  nav .wrap{display:flex;justify-content:space-between;align-items:center;height:60px}
  .logo{
    font-family:'Space Mono',monospace;font-weight:400;
    letter-spacing:.1em;font-size:14px;
    background-image:var(--grad);
    -webkit-background-clip:text;background-clip:text;color:transparent;
  }
  nav a{
    color:var(--muted);text-decoration:none;font-size:13px;
    font-family:'Space Mono',monospace;
    margin-left:24px;transition:color .2s;
  }
  nav a:hover{color:var(--c4)}

  header.hero{
    min-height:100vh;
    display:flex;flex-direction:column;justify-content:center;
    padding-top:60px;
  }
  .tag{
    font-family:'Space Mono',monospace;
    font-size:12px;
    letter-spacing:.2em;text-transform:uppercase;
    margin-bottom:24px;
    display:flex;align-items:center;gap:12px;
    background-image:var(--grad);
    -webkit-background-clip:text;background-clip:text;color:transparent;
  }
  .tag::before{
    content:"";width:24px;height:1px;
    background-image:var(--grad);
  }
  h1{
    font-family:'Inter',system-ui,sans-serif;
    font-size:clamp(48px,10vw,120px);
    font-weight:700;
    letter-spacing:-.04em;
    line-height:.95;
    margin-bottom:32px;
  }
  h1 span{
    font-weight:300;
    background-image:var(--grad);
    -webkit-background-clip:text;background-clip:text;color:transparent;
  }
  .lead{
    font-size:clamp(16px,2vw,20px);
    color:var(--muted);
    max-width:560px;
  }
  .lead strong{color:var(--fg);font-weight:500}

  section{padding:120px 0;border-top:1px solid var(--line)}
  .label{
    font-family:'Space Mono',monospace;
    font-size:12px;color:var(--muted);
    letter-spacing:.2em;text-transform:uppercase;
    margin-bottom:48px;
  }
  h2{
    font-size:clamp(28px,4vw,44px);
    font-weight:500;
    letter-spacing:-.02em;
    margin-bottom:32px;
  }

  .about-grid{display:grid;grid-template-columns:1fr 1fr;gap:64px}
  .about-text p{color:var(--muted);margin-bottom:20px;font-size:15px}
  .about-text p strong{color:var(--fg);font-weight:500}
  .facts{list-style:none;font-family:'Space Mono',monospace;font-size:13px}
  .facts li{
    display:flex;justify-content:space-between;
    padding:14px 0;border-bottom:1px solid var(--line);
  }
  .facts li:first-child{border-top:1px solid var(--line)}
  .facts span:first-child{color:var(--muted)}
  .facts span:last-child{
    background-image:var(--grad);
    -webkit-background-clip:text;background-clip:text;color:transparent;
  }

  .projects-grid{
    display:grid;grid-template-columns:auto 1fr;gap:64px;align-items:start;
  }
  .project-mark{
    font-family:'Space Mono',monospace;
    font-size:clamp(72px,12vw,160px);
    font-weight:700;
    line-height:1;
    letter-spacing:-.03em;
    background-image:var(--grad-diag);
    -webkit-background-clip:text;background-clip:text;color:transparent;
  }
  .project-text p{color:var(--muted);margin-bottom:20px;font-size:15px}
  .project-text p strong{color:var(--fg);font-weight:500}
  .project-text .mission{
    border-left:2px solid var(--c3);
    padding-left:20px;
    color:var(--fg);
    background:linear-gradient(90deg, rgba(168,85,247,.08), rgba(255,79,216,.04) 60%, transparent);
  }

  .skills{
    display:grid;grid-template-columns:repeat(auto-fit,minmax(240px,1fr));
    gap:1px;background:var(--line);border:1px solid var(--line);
  }
  .skill{
    background:var(--bg);padding:32px 28px;
    transition:background .3s;
    position:relative;overflow:hidden;
  }
  .skill::after{
    content:"";position:absolute;inset:0;
    background:radial-gradient(circle at 0% 0%, rgba(168,85,247,.12), transparent 60%);
    opacity:0;transition:opacity .3s;pointer-events:none;
  }
  .skill:hover{background:#0a1220}
  .skill:hover::after{opacity:1}
  .skill .num{
    font-family:'Space Mono',monospace;
    font-size:11px;letter-spacing:.1em;margin-bottom:16px;
    background-image:var(--grad);
    -webkit-background-clip:text;background-clip:text;color:transparent;
  }
  .skill h3{font-size:17px;font-weight:500;margin-bottom:10px}
  .skill p{font-size:14px;color:var(--muted);line-height:1.5}

  .process{
    display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));
    gap:1px;background:var(--line);border:1px solid var(--line);
  }
  .process .step{background:var(--bg);padding:32px 28px;position:relative;overflow:hidden}
  .process .step::after{
    content:"";position:absolute;inset:0;
    background:radial-gradient(circle at 100% 100%, rgba(255,79,216,.08), transparent 60%);
    opacity:0;transition:opacity .3s;pointer-events:none;
  }
  .process .step:hover::after{opacity:1}
  .process .step .num{
    font-family:'Space Mono',monospace;
    font-size:11px;letter-spacing:.1em;margin-bottom:16px;
    background-image:var(--grad);
    -webkit-background-clip:text;background-clip:text;color:transparent;
  }
  .process .step h3{font-size:17px;font-weight:500;margin-bottom:10px}
  .process .step p{font-size:14px;color:var(--muted);line-height:1.5}

  .contact-box{
    border:1px solid var(--line);
    padding:56px 40px;
    text-align:center;
    background:linear-gradient(180deg, rgba(168,85,247,.08), rgba(255,79,216,.03) 60%, transparent);
  }
  .contact-box p{color:var(--muted);margin-bottom:20px;font-size:15px}
  .contact-box .note{font-size:13px;font-family:'Space Mono',monospace}
  .btn{
    display:inline-block;
    font-family:'Space Mono',monospace;
    font-size:13px;
    color:#fff;
    background-image:var(--grad);
    padding:16px 32px;
    text-decoration:none;
    letter-spacing:.05em;
    border:none;
    cursor:pointer;
    transition:transform .2s,box-shadow .2s;
    margin-top:8px;
  }
  .btn:hover{
    transform:translateY(-2px);
    box-shadow:0 8px 34px rgba(168,85,247,.35), 0 8px 60px rgba(255,79,216,.20);
  }
  .channel-line{
    margin-top:24px;
    font-family:'Space Mono',monospace;
    font-size:12px;
    color:var(--muted);
    letter-spacing:.05em;
  }
  .channel-line a{
    background-image:var(--grad);
    -webkit-background-clip:text;background-clip:text;color:transparent;
    text-decoration:none;
    transition:opacity .2s;
  }
  .channel-line a:hover{opacity:.75}

  footer{
    padding:40px 0;
    text-align:center;
    font-family:'Space Mono',monospace;
    font-size:12px;
    color:var(--muted);
    border-top:1px solid var(--line);
  }
  footer a{
    color:var(--muted);
    text-decoration:none;
    transition:color .2s;
  }
  footer a:hover{color:var(--c4)}

  .reveal{opacity:0;transform:translateY(24px);transition:opacity .8s,transform .8s}
  .reveal.in{opacity:1;transform:none}

  /* ===== MODAL ===== */
  .modal-overlay{
    position:fixed;inset:0;
    background:rgba(4,6,12,.75);
    backdrop-filter:blur(6px);
    display:flex;align-items:center;justify-content:center;
    padding:24px;
    z-index:100;
    opacity:0;
    pointer-events:none;
    transition:opacity .25s ease;
  }
  .modal-overlay.open{opacity:1;pointer-events:auto}
  .modal{
    position:relative;
    width:100%;max-width:440px;
    background:#0a1220;
    border:1px solid var(--line);
    padding:44px 36px 32px;
    text-align:center;
    transform:translateY(16px) scale(.97);
    transition:transform .25s ease;
    overflow:hidden;
  }
  .modal::before{
    content:"";
    position:absolute;top:0;left:0;right:0;height:2px;
    background:var(--grad);
  }
  .modal::after{
    content:"";
    position:absolute;inset:0;
    background:
      radial-gradient(circle at 50% 0%, rgba(168,85,247,.14), transparent 55%),
      radial-gradient(circle at 50% 100%, rgba(255,79,216,.08), transparent 55%);
    pointer-events:none;
  }
  .modal-overlay.open .modal{transform:translateY(0) scale(1)}
  .modal > *{position:relative;z-index:1}
  .modal-close{
    position:absolute;top:14px;right:16px;
    width:32px;height:32px;
    background:none;border:none;cursor:pointer;
    color:var(--muted);
    font-family:'Space Mono',monospace;
    font-size:18px;line-height:1;
    transition:color .2s,transform .2s;
  }
  .modal-close:hover{color:var(--c4);transform:rotate(90deg)}
  .modal .modal-tag{
    font-family:'Space Mono',monospace;
    font-size:11px;letter-spacing:.2em;text-transform:uppercase;
    margin-bottom:18px;
    background-image:var(--grad);
    -webkit-background-clip:text;background-clip:text;color:transparent;
  }
  .modal h3{
    font-size:22px;font-weight:500;margin-bottom:8px;letter-spacing:-.01em;
  }
  .modal .modal-sub{
    color:var(--muted);font-size:14px;margin-bottom:28px;
  }
  .modal .tg-group{margin-bottom:20px}
  .modal .tg-group:last-child{margin-bottom:0}
  .modal .tg-label{
    font-family:'Space Mono',monospace;
    font-size:10px;letter-spacing:.18em;text-transform:uppercase;
    color:var(--muted);
    margin-bottom:10px;
    text-align:left;
    padding-left:2px;
  }
  .modal .tg{
    display:flex;align-items:center;justify-content:center;gap:10px;
    font-family:'Space Mono',monospace;
    font-size:20px;font-weight:400;
    padding:18px 20px;
    border:1px solid var(--line);
    background:rgba(255,255,255,.02);
    color:var(--fg);
    transition:border-color .2s,background .2s,transform .2s;
    cursor:pointer;
    width:100%;
    -webkit-appearance:none;
    appearance:none;
    text-decoration:none;
  }
  .modal .tg:hover{
    border-color:var(--c4);
    background:rgba(255,79,216,.05);
    transform:translateY(-1px);
  }
  .modal .tg .icon{
    width:20px;height:20px;
    background-image:var(--grad);
    -webkit-background-clip:text;background-clip:text;color:transparent;
    font-size:16px;
  }
  .modal .tg .handle{
    background-image:var(--grad);
    -webkit-background-clip:text;background-clip:text;color:transparent;
  }
  .modal .modal-hint{
    margin-top:10px;
    font-size:12px;
    color:var(--muted);
    font-family:'Space Mono',monospace;
    transition:color .2s;
    text-align:center;
  }
  .modal .modal-hint.copied{color:var(--c4)}

  @media (max-width:720px){
    .wrap{padding:0 20px}
    .about-grid{grid-template-columns:1fr;gap:40px}
    .projects-grid{grid-template-columns:1fr;gap:32px}
    section{padding:80px 0}
    nav a{margin-left:16px}
    .contact-box{padding:40px 24px}
    .modal{padding:40px 24px 24px}
    .modal .tg{font-size:17px}
  }
</style>
</head>
<body>

<nav>
  <div class="wrap">
    <div class="logo">MAD</div>
    <div>
      <a href="#about">about</a>
      <a href="#projects">713</a>
      <a href="#skills">skills</a>
      <a href="#process">process</a>
      <a href="#contact">contact</a>
    </div>
  </div>
</nav>

<header class="hero">
  <div class="wrap">
    <div class="tag">digital hygiene / community info</div>
    <h1>Mad<span>.</span><br>Digital<br>Specialist</h1>
    <p class="lead">
      <strong>Mad</strong> — специалист по цифровой гигиене. К ней обращаются,
      когда нужно тихо, чисто и с результатом.
    </p>
  </div>
</header>

<section id="about">
  <div class="wrap">
    <div class="label">01 — about</div>
    <div class="about-grid">
      <div class="about-text reveal">
        <h2>О Mad</h2>
        <p><strong>Mad</strong> (Мад) — узнаваемая фигура в нише цифровой гигиены. В этой сфере она с <strong>2022 года</strong>. К ней обращаются за удалением нежелательного контента и защитой личного бренда, когда ставки высоки и ошибаться нельзя.</p>
        <p>Помогает многим — но не в роли защитника. Её профиль: <strong>разбираться со скамерами</strong>. При этом Mad не берётся за работу против невиновных — граница, которую она не переходит.</p>
        <p>Подход прост и предсказуем: <strong>тихо, чисто и без лишнего шума</strong>. Каждая задача разбирается индивидуально, результат проверяется до и после. Именно за это её и рекомендуют.</p>
        <p>Она не даёт обещаний, которые невозможно выполнить — только работу и отчёт по итогу. И потому возвращаются снова.</p>
      </div>
      <ul class="facts reveal">
        <li><span>alias</span><span>Mad / Мад</span></li>
        <li><span>since</span><span>2022</span></li>
        <li><span>focus</span><span>digital hygiene</span></li>
        <li><span>secondary</span><span>OSINT / data</span></li>
        <li><span>projects</span><span>«713»</span></li>
        <li><span>reputation</span><span>узнаваемая в нише</span></li>
        <li><span>status</span><span>open for work</span></li>
        <li><span>response</span><span>&lt; 24h</span></li>
      </ul>
    </div>
  </div>
</section>

<section id="projects">
  <div class="wrap">
    <div class="label">02 — projects</div>
    <div class="projects-grid">
      <div class="project-mark reveal">713</div>
      <div class="project-text reveal">
        <h2>Проекты «713»</h2>
        <p>Помимо частной практики, у <strong>Mad</strong> есть собственные проекты, связанные с OSINT. Они объединены общим обозначением <strong>«713»</strong> — своеобразной маркировкой, под которой выходят её инициативы.</p>
        <p>Сейчас их <strong>два</strong>. Первый — <strong>сообщество</strong> для людей, которые хотят изучать OSINT и смежные направления: разборы, материалы, обмен опытом. Второй — собственная разработка Mad, которая используется в её практике.</p>
        <p>«713» — не громкий бренд, а скорее внутренний знак качества: всё, что прошло через её руки и получило её отметку. Проекты развиваются без публичного шума — по тому же принципу «тихо, чисто и с результатом», которого Mad придерживается в работе.</p>
        <p class="mission">Миссия «713» проста: <strong>помогать невинным</strong>. Тем, кто столкнулся с мошенниками и не знает, с чего начать.</p>
      </div>
    </div>
  </div>
</section>

<section id="skills">
  <div class="wrap">
    <div class="label">03 — skills</div>
    <div class="skills reveal">
      <div class="skill">
        <div class="num">/ 01</div>
        <h3>Снос контента</h3>
        <p>Mad работает с удалением публикаций, постов, страниц и упоминаний в поисковой выдаче — в том числе в сложных, «глухих» случаях.</p>
      </div>
      <div class="skill">
        <div class="num">/ 02</div>
        <h3>Репутация</h3>
        <p>Чистка негатива, работа с отзывами и восстановление имени в сети — от локальных историй до публичных кейсов.</p>
      </div>
      <div class="skill">
        <div class="num">/ 03</div>
        <h3>Поиск следа</h3>
        <p>Сбор и анализ данных из открытых источников, работа с цифровым следом. Там, где другие видят шум, Mad видит структуру.</p>
      </div>
      <div class="skill">
        <div class="num">/ 04</div>
        <h3>Защита</h3>
        <p>Аудит цифрового следа и рекомендации по безопасности аккаунтов — превентивно, до того как что-то случилось.</p>
      </div>
    </div>
  </div>
</section>

<section id="process">
  <div class="wrap">
    <div class="label">04 — process</div>
    <div class="process reveal">
      <div class="step">
        <div class="num">/ 01</div>
        <h3>Поиск</h3>
        <p>Всё начинается с поиска. Mad собирает информацию, восстанавливает картину, находит след — и только потом говорит, что можно сделать.</p>
      </div>
      <div class="step">
        <div class="num">/ 02</div>
        <h3>Работа</h3>
        <p>Индивидуальный разбор без шаблонов и лишнего шума. Каждый шаг — под конкретную задачу, с проверкой на каждом этапе.</p>
      </div>
      <div class="step">
        <div class="num">/ 03</div>
        <h3>Результат</h3>
        <p>Заканчивается хорошим результатом. Клиент получает <strong>подтверждение</strong> и <strong>отчёт</strong> — что сделано, на каком этапе и с каким итогом.</p>
      </div>
    </div>
  </div>
</section>

<section id="contact">
  <div class="wrap">
    <div class="contact-box reveal">
      <p>Если задача уже созрела — опишите её в двух-трёх предложениях: что случилось, что уже пробовали и какой результат нужен. Этого достаточно, чтобы Mad поняла суть и ответила по делу.</p>
      <p>Отвечает в течение суток. Конфиденциальность — по умолчанию: ни детали обращения, ни сам факт разговора не уходят дальше. Очередь небольшая, но занимают её быстро.</p>
      <p class="note">на выходе — подтверждение и отчёт</p>
      <button class="btn" id="openContact">→ связаться</button>
      <p class="channel-line">канал: <a href="https://t.me/MadmMIX" target="_blank" rel="noopener">@MadmMIX</a></p>
    </div>
  </div>
</section>

<footer>
  <div class="wrap">mad · <a href="https://t.me/MadmMIX" target="_blank" rel="noopener">@MadmMIX</a> · all rights reserved</div>
</footer>

<!-- ===== MODAL ===== -->
<div class="modal-overlay" id="contactModal" role="dialog" aria-modal="true" aria-labelledby="modalTitle">
  <div class="modal">
    <button class="modal-close" id="closeContact" aria-label="Закрыть">×</button>
    <div class="modal-tag">связь с Mad</div>
    <h3 id="modalTitle">С Mad связываются через Telegram</h3>
    <p class="modal-sub">Отвечает в течение суток. Конфиденциально — по умолчанию.</p>

    <div class="tg-group">
      <div class="tg-label">личка для связи</div>
      <button type="button" class="tg" id="tgLink" aria-label="Скопировать ник">
        <span class="icon">⧉</span>
        <span class="handle">@Mad_L0L</span>
      </button>
      <p class="modal-hint" id="modalHint">Нажмите на ник, чтобы скопировать</p>
    </div>

    <div class="tg-group">
      <div class="tg-label">канал</div>
      <a class="tg" href="https://t.me/MadmMIX" target="_blank" rel="noopener" aria-label="Открыть канал">
        <span class="icon">↗</span>
        <span class="handle">@MadmMIX</span>
      </a>
    </div>
  </div>
</div>

<script>
  const io = new IntersectionObserver(entries => {
    entries.forEach(e => { if(e.isIntersecting) e.target.classList.add('in'); });
  }, {threshold:.15});
  document.querySelectorAll('.reveal').forEach(el => io.observe(el));

  const modal = document.getElementById('contactModal');
  const openBtn = document.getElementById('openContact');
  const closeBtn = document.getElementById('closeContact');

  function openModal(){
    modal.classList.add('open');
    document.body.style.overflow = 'hidden';
  }
  function closeModal(){
    modal.classList.remove('open');
    document.body.style.overflow = '';
  }

  openBtn.addEventListener('click', openModal);
  closeBtn.addEventListener('click', closeModal);
  modal.addEventListener('click', (e) => { if(e.target === modal) closeModal(); });
  document.addEventListener('keydown', (e) => {
    if(e.key === 'Escape' && modal.classList.contains('open')) closeModal();
  });

  const tgBtn = document.getElementById('tgLink');
  const hint = document.getElementById('modalHint');
  const HANDLE = '@Mad_L0L';
  const HINT_DEFAULT = 'Нажмите на ник, чтобы скопировать';
  let hintTimer;

  async function copyText(text){
    if(navigator.clipboard && window.isSecureContext){
      try{ await navigator.clipboard.writeText(text); return true; }catch(err){}
    }
    try{
      const ta = document.createElement('textarea');
      ta.value = text; ta.setAttribute('readonly','');
      ta.style.position = 'fixed'; ta.style.top = '-9999px'; ta.style.opacity = '0';
      document.body.appendChild(ta);
      ta.select(); ta.setSelectionRange(0, text.length);
      const ok = document.execCommand('copy');
      document.body.removeChild(ta);
      return ok;
    }catch(err){ return false; }
  }

  tgBtn.addEventListener('click', async () => {
    const ok = await copyText(HANDLE);
    clearTimeout(hintTimer);
    if(ok){
      hint.textContent = 'скопировано ✓';
      hint.classList.add('copied');
    }else{
      hint.textContent = 'не удалось — выделите ник вручную';
      hint.classList.add('copied');
    }
    hintTimer = setTimeout(() => {
      hint.textContent = HINT_DEFAULT;
      hint.classList.remove('copied');
    }, 1600);
  });
</script>

</body>
</html><!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Mad — portfolio</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;700&family=Space+Grotesk:wght@300;400;500;600;700&family=Space+Mono:wght@400;700&display=swap" rel="stylesheet">
<style>
  :root{
    --bg:#070b14;
    --fg:#e6eefc;
    --muted:#6b7a94;
    --line:#131c2e;
    --c1:#4fc3f7;
    --c2:#2979ff;
    --c3:#a855f7;
    --c4:#ff4fd8;
    --grad:linear-gradient(90deg, var(--c1), var(--c2), var(--c3), var(--c4), var(--c1));
    --grad-diag:linear-gradient(135deg, var(--c1), var(--c2), var(--c3), var(--c4), var(--c1));
  }
  *{margin:0;padding:0;box-sizing:border-box}
  html{scroll-behavior:smooth}
  body{
    background:var(--bg);
    color:var(--fg);
    font-family:'Space Grotesk',system-ui,sans-serif;
    font-weight:300;
    line-height:1.6;
    -webkit-font-smoothing:antialiased;
    overflow-x:hidden;
  }
  body::before{
    content:"";
    position:fixed;inset:0;
    pointer-events:none;
    background:
      radial-gradient(circle at 20% -10%, rgba(79,195,247,.12), transparent 55%),
      radial-gradient(circle at 90% 10%, rgba(41,121,255,.14), transparent 50%),
      radial-gradient(circle at 70% 90%, rgba(168,85,247,.14), transparent 55%),
      radial-gradient(circle at 10% 80%, rgba(255,79,216,.10), transparent 50%);
    z-index:0;
  }
  .wrap{position:relative;z-index:1;max-width:900px;margin:0 auto;padding:0 32px}

  @keyframes gradientShift{
    0%  { background-position: 0% 50%; }
    50% { background-position: 100% 50%; }
    100%{ background-position: 0% 50%; }
  }
  .logo,
  .tag,
  .tag::before,
  h1 span,
  .facts span:last-child,
  .project-mark,
  .skill .num,
  .process .step .num,
  .btn,
  .channel-line a,
  .modal-tag,
  .modal .tg .icon,
  .modal .tg .handle{
    background-size: 300% 300%;
    animation: gradientShift 10s ease infinite;
  }

  nav{
    position:fixed;top:0;left:0;right:0;
    background:rgba(7,11,20,.72);
    backdrop-filter:blur(12px);
    border-bottom:1px solid var(--line);
    z-index:10;
  }
  nav .wrap{display:flex;justify-content:space-between;align-items:center;height:60px}
  .logo{
    font-family:'Space Mono',monospace;font-weight:400;
    letter-spacing:.1em;font-size:14px;
    background-image:var(--grad);
    -webkit-background-clip:text;background-clip:text;color:transparent;
  }
  nav a{
    color:var(--muted);text-decoration:none;font-size:13px;
    font-family:'Space Mono',monospace;
    margin-left:24px;transition:color .2s;
  }
  nav a:hover{color:var(--c4)}

  header.hero{
    min-height:100vh;
    display:flex;flex-direction:column;justify-content:center;
    padding-top:60px;
  }
  .tag{
    font-family:'Space Mono',monospace;
    font-size:12px;
    letter-spacing:.2em;text-transform:uppercase;
    margin-bottom:24px;
    display:flex;align-items:center;gap:12px;
    background-image:var(--grad);
    -webkit-background-clip:text;background-clip:text;color:transparent;
  }
  .tag::before{
    content:"";width:24px;height:1px;
    background-image:var(--grad);
  }
  h1{
    font-family:'Inter',system-ui,sans-serif;
    font-size:clamp(48px,10vw,120px);
    font-weight:700;
    letter-spacing:-.04em;
    line-height:.95;
    margin-bottom:32px;
  }
  h1 span{
    font-weight:300;
    background-image:var(--grad);
    -webkit-background-clip:text;background-clip:text;color:transparent;
  }
  .lead{
    font-size:clamp(16px,2vw,20px);
    color:var(--muted);
    max-width:560px;
  }
  .lead strong{color:var(--fg);font-weight:500}

  section{padding:120px 0;border-top:1px solid var(--line)}
  .label{
    font-family:'Space Mono',monospace;
    font-size:12px;color:var(--muted);
    letter-spacing:.2em;text-transform:uppercase;
    margin-bottom:48px;
  }
  h2{
    font-size:clamp(28px,4vw,44px);
    font-weight:500;
    letter-spacing:-.02em;
    margin-bottom:32px;
  }

  .about-grid{display:grid;grid-template-columns:1fr 1fr;gap:64px}
  .about-text p{color:var(--muted);margin-bottom:20px;font-size:15px}
  .about-text p strong{color:var(--fg);font-weight:500}
  .facts{list-style:none;font-family:'Space Mono',monospace;font-size:13px}
  .facts li{
    display:flex;justify-content:space-between;
    padding:14px 0;border-bottom:1px solid var(--line);
  }
  .facts li:first-child{border-top:1px solid var(--line)}
  .facts span:first-child{color:var(--muted)}
  .facts span:last-child{
    background-image:var(--grad);
    -webkit-background-clip:text;background-clip:text;color:transparent;
  }

  .projects-grid{
    display:grid;grid-template-columns:auto 1fr;gap:64px;align-items:start;
  }
  .project-mark{
    font-family:'Space Mono',monospace;
    font-size:clamp(72px,12vw,160px);
    font-weight:700;
    line-height:1;
    letter-spacing:-.03em;
    background-image:var(--grad-diag);
    -webkit-background-clip:text;background-clip:text;color:transparent;
  }
  .project-text p{color:var(--muted);margin-bottom:20px;font-size:15px}
  .project-text p strong{color:var(--fg);font-weight:500}
  .project-text .mission{
    border-left:2px solid var(--c3);
    padding-left:20px;
    color:var(--fg);
    background:linear-gradient(90deg, rgba(168,85,247,.08), rgba(255,79,216,.04) 60%, transparent);
  }

  .skills{
    display:grid;grid-template-columns:repeat(auto-fit,minmax(240px,1fr));
    gap:1px;background:var(--line);border:1px solid var(--line);
  }
  .skill{
    background:var(--bg);padding:32px 28px;
    transition:background .3s;
    position:relative;overflow:hidden;
  }
  .skill::after{
    content:"";position:absolute;inset:0;
    background:radial-gradient(circle at 0% 0%, rgba(168,85,247,.12), transparent 60%);
    opacity:0;transition:opacity .3s;pointer-events:none;
  }
  .skill:hover{background:#0a1220}
  .skill:hover::after{opacity:1}
  .skill .num{
    font-family:'Space Mono',monospace;
    font-size:11px;letter-spacing:.1em;margin-bottom:16px;
    background-image:var(--grad);
    -webkit-background-clip:text;background-clip:text;color:transparent;
  }
  .skill h3{font-size:17px;font-weight:500;margin-bottom:10px}
  .skill p{font-size:14px;color:var(--muted);line-height:1.5}

  .process{
    display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));
    gap:1px;background:var(--line);border:1px solid var(--line);
  }
  .process .step{background:var(--bg);padding:32px 28px;position:relative;overflow:hidden}
  .process .step::after{
    content:"";position:absolute;inset:0;
    background:radial-gradient(circle at 100% 100%, rgba(255,79,216,.08), transparent 60%);
    opacity:0;transition:opacity .3s;pointer-events:none;
  }
  .process .step:hover::after{opacity:1}
  .process .step .num{
    font-family:'Space Mono',monospace;
    font-size:11px;letter-spacing:.1em;margin-bottom:16px;
    background-image:var(--grad);
    -webkit-background-clip:text;background-clip:text;color:transparent;
  }
  .process .step h3{font-size:17px;font-weight:500;margin-bottom:10px}
  .process .step p{font-size:14px;color:var(--muted);line-height:1.5}

  .contact-box{
    border:1px solid var(--line);
    padding:56px 40px;
    text-align:center;
    background:linear-gradient(180deg, rgba(168,85,247,.08), rgba(255,79,216,.03) 60%, transparent);
  }
  .contact-box p{color:var(--muted);margin-bottom:20px;font-size:15px}
  .contact-box .note{font-size:13px;font-family:'Space Mono',monospace}
  .btn{
    display:inline-block;
    font-family:'Space Mono',monospace;
    font-size:13px;
    color:#fff;
    background-image:var(--grad);
    padding:16px 32px;
    text-decoration:none;
    letter-spacing:.05em;
    border:none;
    cursor:pointer;
    transition:transform .2s,box-shadow .2s;
    margin-top:8px;
  }
  .btn:hover{
    transform:translateY(-2px);
    box-shadow:0 8px 34px rgba(168,85,247,.35), 0 8px 60px rgba(255,79,216,.20);
  }
  .channel-line{
    margin-top:24px;
    font-family:'Space Mono',monospace;
    font-size:12px;
    color:var(--muted);
    letter-spacing:.05em;
  }
  .channel-line a{
    background-image:var(--grad);
    -webkit-background-clip:text;background-clip:text;color:transparent;
    text-decoration:none;
    transition:opacity .2s;
  }
  .channel-line a:hover{opacity:.75}

  footer{
    padding:40px 0;
    text-align:center;
    font-family:'Space Mono',monospace;
    font-size:12px;
    color:var(--muted);
    border-top:1px solid var(--line);
  }
  footer a{
    color:var(--muted);
    text-decoration:none;
    transition:color .2s;
  }
  footer a:hover{color:var(--c4)}

  .reveal{opacity:0;transform:translateY(24px);transition:opacity .8s,transform .8s}
  .reveal.in{opacity:1;transform:none}

  /* ===== MODAL ===== */
  .modal-overlay{
    position:fixed;inset:0;
    background:rgba(4,6,12,.75);
    backdrop-filter:blur(6px);
    display:flex;align-items:center;justify-content:center;
    padding:24px;
    z-index:100;
    opacity:0;
    pointer-events:none;
    transition:opacity .25s ease;
  }
  .modal-overlay.open{opacity:1;pointer-events:auto}
  .modal{
    position:relative;
    width:100%;max-width:440px;
    background:#0a1220;
    border:1px solid var(--line);
    padding:44px 36px 32px;
    text-align:center;
    transform:translateY(16px) scale(.97);
    transition:transform .25s ease;
    overflow:hidden;
  }
  .modal::before{
    content:"";
    position:absolute;top:0;left:0;right:0;height:2px;
    background:var(--grad);
  }
  .modal::after{
    content:"";
    position:absolute;inset:0;
    background:
      radial-gradient(circle at 50% 0%, rgba(168,85,247,.14), transparent 55%),
      radial-gradient(circle at 50% 100%, rgba(255,79,216,.08), transparent 55%);
    pointer-events:none;
  }
  .modal-overlay.open .modal{transform:translateY(0) scale(1)}
  .modal > *{position:relative;z-index:1}
  .modal-close{
    position:absolute;top:14px;right:16px;
    width:32px;height:32px;
    background:none;border:none;cursor:pointer;
    color:var(--muted);
    font-family:'Space Mono',monospace;
    font-size:18px;line-height:1;
    transition:color .2s,transform .2s;
  }
  .modal-close:hover{color:var(--c4);transform:rotate(90deg)}
  .modal .modal-tag{
    font-family:'Space Mono',monospace;
    font-size:11px;letter-spacing:.2em;text-transform:uppercase;
    margin-bottom:18px;
    background-image:var(--grad);
    -webkit-background-clip:text;background-clip:text;color:transparent;
  }
  .modal h3{
    font-size:22px;font-weight:500;margin-bottom:8px;letter-spacing:-.01em;
  }
  .modal .modal-sub{
    color:var(--muted);font-size:14px;margin-bottom:28px;
  }
  .modal .tg-group{margin-bottom:20px}
  .modal .tg-group:last-child{margin-bottom:0}
  .modal .tg-label{
    font-family:'Space Mono',monospace;
    font-size:10px;letter-spacing:.18em;text-transform:uppercase;
    color:var(--muted);
    margin-bottom:10px;
    text-align:left;
    padding-left:2px;
  }
  .modal .tg{
    display:flex;align-items:center;justify-content:center;gap:10px;
    font-family:'Space Mono',monospace;
    font-size:20px;font-weight:400;
    padding:18px 20px;
    border:1px solid var(--line);
    background:rgba(255,255,255,.02);
    color:var(--fg);
    transition:border-color .2s,background .2s,transform .2s;
    cursor:pointer;
    width:100%;
    -webkit-appearance:none;
    appearance:none;
    text-decoration:none;
  }
  .modal .tg:hover{
    border-color:var(--c4);
    background:rgba(255,79,216,.05);
    transform:translateY(-1px);
  }
  .modal .tg .icon{
    width:20px;height:20px;
    background-image:var(--grad);
    -webkit-background-clip:text;background-clip:text;color:transparent;
    font-size:16px;
  }
  .modal .tg .handle{
    background-image:var(--grad);
    -webkit-background-clip:text;background-clip:text;color:transparent;
  }
  .modal .modal-hint{
    margin-top:10px;
    font-size:12px;
    color:var(--muted);
    font-family:'Space Mono',monospace;
    transition:color .2s;
    text-align:center;
  }
  .modal .modal-hint.copied{color:var(--c4)}

  @media (max-width:720px){
    .wrap{padding:0 20px}
    .about-grid{grid-template-columns:1fr;gap:40px}
    .projects-grid{grid-template-columns:1fr;gap:32px}
    section{padding:80px 0}
    nav a{margin-left:16px}
    .contact-box{padding:40px 24px}
    .modal{padding:40px 24px 24px}
    .modal .tg{font-size:17px}
  }
</style>
</head>
<body>

<nav>
  <div class="wrap">
    <div class="logo">MAD</div>
    <div>
      <a href="#about">about</a>
      <a href="#projects">713</a>
      <a href="#skills">skills</a>
      <a href="#process">process</a>
      <a href="#contact">contact</a>
    </div>
  </div>
</nav>

<header class="hero">
  <div class="wrap">
    <div class="tag">digital hygiene / community info</div>
    <h1>Mad<span>.</span><br>Digital<br>Specialist</h1>
    <p class="lead">
      <strong>Mad</strong> — специалист по цифровой гигиене. К ней обращаются,
      когда нужно тихо, чисто и с результатом.
    </p>
  </div>
</header>

<section id="about">
  <div class="wrap">
    <div class="label">01 — about</div>
    <div class="about-grid">
      <div class="about-text reveal">
        <h2>О Mad</h2>
        <p><strong>Mad</strong> (Мад) — узнаваемая фигура в нише цифровой гигиены. В этой сфере она с <strong>2022 года</strong>. К ней обращаются за удалением нежелательного контента и защитой личного бренда, когда ставки высоки и ошибаться нельзя.</p>
        <p>Помогает многим — но не в роли защитника. Её профиль: <strong>разбираться со скамерами</strong>. При этом Mad не берётся за работу против невиновных — граница, которую она не переходит.</p>
        <p>Подход прост и предсказуем: <strong>тихо, чисто и без лишнего шума</strong>. Каждая задача разбирается индивидуально, результат проверяется до и после. Именно за это её и рекомендуют.</p>
        <p>Она не даёт обещаний, которые невозможно выполнить — только работу и отчёт по итогу. И потому возвращаются снова.</p>
      </div>
      <ul class="facts reveal">
        <li><span>alias</span><span>Mad / Мад</span></li>
        <li><span>since</span><span>2022</span></li>
        <li><span>focus</span><span>digital hygiene</span></li>
        <li><span>secondary</span><span>OSINT / data</span></li>
        <li><span>projects</span><span>«713»</span></li>
        <li><span>reputation</span><span>узнаваемая в нише</span></li>
        <li><span>status</span><span>open for work</span></li>
        <li><span>response</span><span>&lt; 24h</span></li>
      </ul>
    </div>
  </div>
</section>

<section id="projects">
  <div class="wrap">
    <div class="label">02 — projects</div>
    <div class="projects-grid">
      <div class="project-mark reveal">713</div>
      <div class="project-text reveal">
        <h2>Проекты «713»</h2>
        <p>Помимо частной практики, у <strong>Mad</strong> есть собственные проекты, связанные с OSINT. Они объединены общим обозначением <strong>«713»</strong> — своеобразной маркировкой, под которой выходят её инициативы.</p>
        <p>Сейчас их <strong>два</strong>. Первый — <strong>сообщество</strong> для людей, которые хотят изучать OSINT и смежные направления: разборы, материалы, обмен опытом. Второй — собственная разработка Mad, которая используется в её практике.</p>
        <p>«713» — не громкий бренд, а скорее внутренний знак качества: всё, что прошло через её руки и получило её отметку. Проекты развиваются без публичного шума — по тому же принципу «тихо, чисто и с результатом», которого Mad придерживается в работе.</p>
        <p class="mission">Миссия «713» проста: <strong>помогать невинным</strong>. Тем, кто столкнулся с мошенниками и не знает, с чего начать.</p>
      </div>
    </div>
  </div>
</section>

<section id="skills">
  <div class="wrap">
    <div class="label">03 — skills</div>
    <div class="skills reveal">
      <div class="skill">
        <div class="num">/ 01</div>
        <h3>Снос контента</h3>
        <p>Mad работает с удалением публикаций, постов, страниц и упоминаний в поисковой выдаче — в том числе в сложных, «глухих» случаях.</p>
      </div>
      <div class="skill">
        <div class="num">/ 02</div>
        <h3>Репутация</h3>
        <p>Чистка негатива, работа с отзывами и восстановление имени в сети — от локальных историй до публичных кейсов.</p>
      </div>
      <div class="skill">
        <div class="num">/ 03</div>
        <h3>Поиск следа</h3>
        <p>Сбор и анализ данных из открытых источников, работа с цифровым следом. Там, где другие видят шум, Mad видит структуру.</p>
      </div>
      <div class="skill">
        <div class="num">/ 04</div>
        <h3>Защита</h3>
        <p>Аудит цифрового следа и рекомендации по безопасности аккаунтов — превентивно, до того как что-то случилось.</p>
      </div>
    </div>
  </div>
</section>

<section id="process">
  <div class="wrap">
    <div class="label">04 — process</div>
    <div class="process reveal">
      <div class="step">
        <div class="num">/ 01</div>
        <h3>Поиск</h3>
        <p>Всё начинается с поиска. Mad собирает информацию, восстанавливает картину, находит след — и только потом говорит, что можно сделать.</p>
      </div>
      <div class="step">
        <div class="num">/ 02</div>
        <h3>Работа</h3>
        <p>Индивидуальный разбор без шаблонов и лишнего шума. Каждый шаг — под конкретную задачу, с проверкой на каждом этапе.</p>
      </div>
      <div class="step">
        <div class="num">/ 03</div>
        <h3>Результат</h3>
        <p>Заканчивается хорошим результатом. Клиент получает <strong>подтверждение</strong> и <strong>отчёт</strong> — что сделано, на каком этапе и с каким итогом.</p>
      </div>
    </div>
  </div>
</section>

<section id="contact">
  <div class="wrap">
    <div class="contact-box reveal">
      <p>Если задача уже созрела — опишите её в двух-трёх предложениях: что случилось, что уже пробовали и какой результат нужен. Этого достаточно, чтобы Mad поняла суть и ответила по делу.</p>
      <p>Отвечает в течение суток. Конфиденциальность — по умолчанию: ни детали обращения, ни сам факт разговора не уходят дальше. Очередь небольшая, но занимают её быстро.</p>
      <p class="note">на выходе — подтверждение и отчёт</p>
      <button class="btn" id="openContact">→ связаться</button>
      <p class="channel-line">канал: <a href="https://t.me/MadmMIX" target="_blank" rel="noopener">@MadmMIX</a></p>
    </div>
  </div>
</section>

<footer>
  <div class="wrap">mad · <a href="https://t.me/MadmMIX" target="_blank" rel="noopener">@MadmMIX</a> · all rights reserved</div>
</footer>

<!-- ===== MODAL ===== -->
<div class="modal-overlay" id="contactModal" role="dialog" aria-modal="true" aria-labelledby="modalTitle">
  <div class="modal">
    <button class="modal-close" id="closeContact" aria-label="Закрыть">×</button>
    <div class="modal-tag">связь с Mad</div>
    <h3 id="modalTitle">С Mad связываются через Telegram</h3>
    <p class="modal-sub">Отвечает в течение суток. Конфиденциально — по умолчанию.</p>

    <div class="tg-group">
      <div class="tg-label">личка для связи</div>
      <button type="button" class="tg" id="tgLink" aria-label="Скопировать ник">
        <span class="icon">⧉</span>
        <span class="handle">@Mad_L0L</span>
      </button>
      <p class="modal-hint" id="modalHint">Нажмите на ник, чтобы скопировать</p>
    </div>

    <div class="tg-group">
      <div class="tg-label">канал</div>
      <a class="tg" href="https://t.me/MadmMIX" target="_blank" rel="noopener" aria-label="Открыть канал">
        <span class="icon">↗</span>
        <span class="handle">@MadmMIX</span>
      </a>
    </div>
  </div>
</div>

<script>
  const io = new IntersectionObserver(entries => {
    entries.forEach(e => { if(e.isIntersecting) e.target.classList.add('in'); });
  }, {threshold:.15});
  document.querySelectorAll('.reveal').forEach(el => io.observe(el));

  const modal = document.getElementById('contactModal');
  const openBtn = document.getElementById('openContact');
  const closeBtn = document.getElementById('closeContact');

  function openModal(){
    modal.classList.add('open');
    document.body.style.overflow = 'hidden';
  }
  function closeModal(){
    modal.classList.remove('open');
    document.body.style.overflow = '';
  }

  openBtn.addEventListener('click', openModal);
  closeBtn.addEventListener('click', closeModal);
  modal.addEventListener('click', (e) => { if(e.target === modal) closeModal(); });
  document.addEventListener('keydown', (e) => {
    if(e.key === 'Escape' && modal.classList.contains('open')) closeModal();
  });

  const tgBtn = document.getElementById('tgLink');
  const hint = document.getElementById('modalHint');
  const HANDLE = '@Mad_L0L';
  const HINT_DEFAULT = 'Нажмите на ник, чтобы скопировать';
  let hintTimer;

  async function copyText(text){
    if(navigator.clipboard && window.isSecureContext){
      try{ await navigator.clipboard.writeText(text); return true; }catch(err){}
    }
    try{
      const ta = document.createElement('textarea');
      ta.value = text; ta.setAttribute('readonly','');
      ta.style.position = 'fixed'; ta.style.top = '-9999px'; ta.style.opacity = '0';
      document.body.appendChild(ta);
      ta.select(); ta.setSelectionRange(0, text.length);
      const ok = document.execCommand('copy');
      document.body.removeChild(ta);
      return ok;
    }catch(err){ return false; }
  }

  tgBtn.addEventListener('click', async () => {
    const ok = await copyText(HANDLE);
    clearTimeout(hintTimer);
    if(ok){
      hint.textContent = 'скопировано ✓';
      hint.classList.add('copied');
    }else{
      hint.textContent = 'не удалось — выделите ник вручную';
      hint.classList.add('copied');
    }
    hintTimer = setTimeout(() => {
      hint.textContent = HINT_DEFAULT;
      hint.classList.remove('copied');
    }, 1600);
  });
</script>

</body>
</html>
