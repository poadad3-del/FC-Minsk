<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>ФК «Минск» — Официальный клубный портал · Красно-синие</title>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:wght@600;700&family=Montserrat:wght@400;500;600;700;800&display=swap" rel="stylesheet" />
  <style>
    :root {
      --bg: #ffffff;
      --surface: #f6f8fb;
      --blue: #0a2463;
      --blue-soft: #13327a;
      --red: #c8102e;
      --red-dark: #a60d26;
      --gold: #d4af37;
      --text: #0f172a;
      --muted: #64748b;
      --border: #e5e7eb;
    }
    * { box-sizing: border-box; margin: 0; padding: 0; }
    html { scroll-behavior: smooth; }
    body {
      font-family: "Montserrat", sans-serif;
      background: var(--bg);
      color: var(--text);
      line-height: 1.6;
    }
    h1, h2, h3, .serif {
      font-family: "Cormorant Garamond", serif;
      letter-spacing: -0.01em;
    }
    header {
      position: sticky;
      top: 0;
      z-index: 50;
      background: rgba(255, 255, 255, 0.95);
      backdrop-filter: blur(12px);
      border-bottom: 1px solid var(--border);
    }
    .nav-wrap {
      max-width: 1240px;
      margin: 0 auto;
      padding: 12px 24px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 16px;
      flex-wrap: wrap;
    }
    .brand {
      display: flex;
      align-items: center;
      gap: 12px;
      text-decoration: none;
      color: var(--blue);
    }
    .crest-img {
      width: 48px;
      height: 48px;
      object-fit: contain;
      filter: drop-shadow(0 2px 6px rgba(10, 36, 99, 0.22));
    }
    .brand-title { font-size: 18px; font-weight: 800; letter-spacing: 0.08em; text-transform: uppercase; }
    .brand-sub { font-size: 11px; color: var(--red); letter-spacing: 0.14em; text-transform: uppercase; font-weight: 700; }
    nav { display: flex; gap: 22px; flex-wrap: wrap; align-items: center; }
    nav a {
      text-decoration: none;
      color: var(--blue);
      font-size: 12px;
      font-weight: 700;
      text-transform: uppercase;
      letter-spacing: 0.12em;
      transition: color 0.2s;
    }
    nav a:hover { color: var(--red); }
    .btn-key {
      border: 1.5px solid var(--red);
      background: var(--blue);
      color: #fff;
      padding: 9px 16px;
      border-radius: 999px;
      font-size: 12px;
      font-weight: 700;
      cursor: pointer;
      letter-spacing: 0.06em;
      transition: all 0.2s;
    }
    .btn-key:hover { background: var(--red); border-color: var(--red); }
    .btn-key.active { background: #14532d; border-color: #22c55e; color: #fff; }
    .hero {
      position: relative;
      background:
        linear-gradient(95deg, rgba(6, 24, 68, 0.94) 0%, rgba(10, 36, 99, 0.72) 55%, rgba(200, 16, 46, 0.28) 100%),
        url("https://upload.wikimedia.org/wikipedia/commons/9/98/%D0%A1%D1%82%D0%B0%D0%B4%D0%B8%D0%BE%D0%BD_%D0%A4%D0%9A_%D0%9C%D0%B8%D0%BD%D1%81%D0%BA.jpg") center/cover no-repeat;
      color: #fff;
      padding: 96px 24px 86px;
      overflow: hidden;
    }
    .hero-inner {
      max-width: 1240px;
      margin: 0 auto;
      display: grid;
      grid-template-columns: 1.2fr 0.8fr;
      gap: 48px;
      align-items: center;
    }
    .eyebrow {
      display: inline-block;
      color: #fde68a;
      font-size: 12px;
      font-weight: 700;
      letter-spacing: 0.22em;
      text-transform: uppercase;
      margin-bottom: 16px;
    }
    section .eyebrow { color: var(--red); }
    .hero h1 { font-size: clamp(42px, 6vw, 72px); line-height: 1.02; margin-bottom: 20px; text-shadow: 0 4px 24px rgba(0,0,0,0.4); }
    .hero p { color: #eff6ff; max-width: 580px; font-size: 16px; margin-bottom: 32px; }
    .hero-stats {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 16px;
    }
    .stat-box {
      background: rgba(6, 24, 68, 0.68);
      backdrop-filter: blur(8px);
      border: 1px solid rgba(255, 255, 255, 0.22);
      border-top: 3px solid var(--red);
      border-radius: 16px;
      padding: 22px;
    }
    .stat-num { font-size: 36px; font-weight: 800; color: #fde68a; line-height: 1; }
    .stat-label { font-size: 12px; text-transform: uppercase; letter-spacing: 0.1em; color: #eff6ff; margin-top: 8px; }
    section { padding: 84px 24px; }
    section.alt { background: var(--surface); }
    .container { max-width: 1240px; margin: 0 auto; }
    .sec-head { margin-bottom: 42px; display: flex; justify-content: space-between; align-items: flex-end; gap: 20px; flex-wrap: wrap; }
    .sec-head h2 { font-size: clamp(34px, 4vw, 48px); color: var(--blue); line-height: 1.05; }
    .sec-head p { color: var(--muted); max-width: 560px; font-size: 14px; }
    .filters { display: flex; gap: 10px; flex-wrap: wrap; margin-bottom: 28px; }
    .pill {
      padding: 8px 18px;
      border-radius: 999px;
      border: 1px solid var(--border);
      background: #fff;
      color: var(--blue);
      font-size: 12px;
      font-weight: 700;
      cursor: pointer;
    }
    .pill.active { background: var(--blue); color: #fff; border-color: var(--blue); }
    .grid-4 { display: grid; grid-template-columns: repeat(auto-fill, minmax(260px, 1fr)); gap: 22px; }
    .grid-3 { display: grid; grid-template-columns: repeat(auto-fill, minmax(300px, 1fr)); gap: 24px; }
    .card {
      background: #fff;
      border: 1px solid var(--border);
      border-radius: 18px;
      overflow: hidden;
      transition: transform 0.25s, box-shadow 0.25s, border-color 0.25s;
    }
    .card:hover {
      transform: translateY(-4px);
      box-shadow: 0 18px 36px rgba(10, 36, 99, 0.1);
      border-color: var(--red);
    }
    .portrait-wrap {
      position: relative;
      height: 290px;
      background: linear-gradient(180deg, #f4f6fa 0%, #e6ecf6 100%);
      overflow: hidden;
    }
    .portrait-wrap img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      object-position: top;
      display: block;
    }
    .jersey-badge {
      position: absolute;
      top: 12px;
      right: 12px;
      background: var(--blue);
      color: #fff;
      border: 2px solid #fff;
      border-radius: 10px;
      padding: 4px 10px;
      font-family: "Cormorant Garamond", serif;
      font-size: 24px;
      font-weight: 700;
      line-height: 1;
      box-shadow: 0 4px 12px rgba(0,0,0,0.2);
    }
    .card-body { padding: 20px; }
    .badge {
      display: inline-block;
      font-size: 11px;
      font-weight: 700;
      text-transform: uppercase;
      letter-spacing: 0.1em;
      color: var(--red);
      margin-bottom: 6px;
    }
    .card-body h3 { font-size: 26px; color: var(--blue); margin-bottom: 6px; line-height: 1.1; }
    .meta { font-size: 12px; color: var(--muted); margin-bottom: 10px; }
    .timeline { display: grid; gap: 22px; }
    .era {
      display: grid;
      grid-template-columns: 320px 1fr;
      background: #fff;
      border-radius: 16px;
      overflow: hidden;
      border: 1px solid var(--border);
    }
    .era img { width: 100%; height: 100%; min-height: 210px; object-fit: cover; display: block; background: #f4f6fa; }
    .era-body { padding: 24px 28px; display: flex; flex-direction: column; justify-content: center; }
    .era-year { font-size: 13px; font-weight: 800; color: var(--red); letter-spacing: 0.14em; text-transform: uppercase; }
    .era h3 { font-size: 28px; color: var(--blue); margin: 6px 0; }
    .gallery-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(310px, 1fr)); gap: 22px; }
    .photo-card {
      background: #fff;
      border: 1px solid var(--border);
      border-radius: 16px;
      overflow: hidden;
      position: relative;
    }
    .photo-card img { width: 100%; height: 220px; object-fit: cover; display: block; background: var(--blue); }
    .photo-info { padding: 16px 18px; }
    .photo-info h4 { font-size: 17px; color: var(--blue); margin-bottom: 4px; }
    .photo-info p { font-size: 13px; color: var(--muted); }
    .creator-panel {
      display: none;
      background: var(--blue);
      color: #fff;
      border: 2px solid var(--red);
      border-radius: 20px;
      padding: 28px;
      margin-bottom: 32px;
    }
    .creator-panel.open { display: block; }
    .form-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(220px, 1fr)); gap: 14px; margin-top: 16px; }
    input, select {
      width: 100%;
      padding: 11px 14px;
      border-radius: 10px;
      border: 1px solid rgba(255,255,255,0.22);
      background: rgba(255,255,255,0.09);
      color: #fff;
      font-family: inherit;
      font-size: 13px;
    }
    select option { color: #0f172a; }
    .btn-red {
      background: var(--red);
      color: #fff;
      border: none;
      padding: 12px 22px;
      border-radius: 10px;
      font-weight: 800;
      font-size: 13px;
      cursor: pointer;
      margin-top: 14px;
    }
    .btn-red:hover { background: var(--red-dark); }
    .btn-del {
      position: absolute;
      top: 10px;
      right: 10px;
      background: rgba(200, 16, 46, 0.94);
      color: #fff;
      border: none;
      padding: 6px 10px;
      border-radius: 8px;
      font-size: 11px;
      font-weight: 700;
      cursor: pointer;
    }
    .modal-backdrop {
      display: none;
      position: fixed;
      inset: 0;
      background: rgba(10, 36, 99, 0.72);
      backdrop-filter: blur(6px);
      z-index: 100;
      place-items: center;
      padding: 20px;
    }
    .modal-backdrop.open { display: grid; }
    .modal {
      background: #fff;
      border-radius: 20px;
      max-width: 440px;
      width: 100%;
      padding: 30px;
      border: 1.5px solid var(--red);
    }
    .modal h3 { font-size: 28px; color: var(--blue); margin-bottom: 8px; }
    .modal p { font-size: 13px; color: var(--muted); margin-bottom: 18px; }
    .modal input {
      background: var(--surface);
      color: var(--blue);
      border: 1px solid var(--border);
      margin-bottom: 14px;
    }
    .err { color: #dc2626; font-size: 12px; font-weight: 600; min-height: 18px; margin-bottom: 8px; }
    footer {
      background: var(--blue);
      color: #dbeafe;
      padding: 56px 24px 36px;
      border-top: 4px solid var(--red);
    }
    .footer-grid {
      max-width: 1240px;
      margin: 0 auto;
      display: grid;
      grid-template-columns: 1fr 1.3fr;
      gap: 36px;
      align-items: center;
    }
    .socials-box {
      background: rgba(255, 255, 255, 0.06);
      border: 1px solid rgba(255, 255, 255, 0.16);
      border-radius: 18px;
      padding: 24px;
    }
    .socials-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(170px, 1fr));
      gap: 10px;
      margin-top: 16px;
    }
    .social-link {
      display: flex;
      align-items: center;
      gap: 10px;
      text-decoration: none;
      color: #fff;
      background: rgba(255, 255, 255, 0.06);
      border: 1px solid rgba(255, 255, 255, 0.14);
      padding: 10px 12px;
      border-radius: 12px;
      font-size: 12px;
      font-weight: 700;
      transition: all 0.2s;
    }
    .social-link:hover {
      background: rgba(200, 16, 46, 0.28);
      border-color: #fde68a;
    }
    .social-badge {
      background: var(--red);
      color: #fff;
      width: 30px;
      height: 30px;
      border-radius: 8px;
      display: grid;
      place-items: center;
      font-size: 11px;
      font-weight: 800;
      flex-shrink: 0;
    }
    @media (max-width: 860px) {
      .hero-inner, .era, .footer-grid { grid-template-columns: 1fr; }
    }
  </style>
</head>
<body>
  <header>
    <div class="nav-wrap">
      <a class="brand" href="#top">
        <img class="crest-img" src="https://fcminsk.by/wp-content/uploads/2020/04/fc-minsk.png" alt="Официальная эмблема ФК Минск" />
        <div>
          <div class="brand-title">ФК «Минск»</div>
          <div class="brand-sub">Красно-синие · Основан в 2006</div>
        </div>
      </a>
      <nav>
        <a href="#news">Новости</a>
        <a href="#table">Таблица</a>
        <a href="#squad">Игроки</a>
        <a href="#coaches">Тренеры</a>
        <a href="#board">Руководство</a>
        <a href="#academy">Академия</a>
        <a href="#history">История</a>
        <a href="#partnership">Партнерство</a>
        <a href="#gallery">Галерея</a>
        <a href="#appeals">Обращения фанатов</a>
        <button id="creatorToggleBtn" class="btn-key" onclick="openKeyModal()">Ключ создателя</button>
      </nav>
    </div>
  </header>

  <section id="top" class="hero">
    <div class="hero-inner">
      <div>
        <span class="eyebrow">Высшая лига Беларуси · Минск · «Горожане»</span>
        <h1>Футбольный клуб «Минск»</h1>
        <p>Столичный футбольный клуб с богатыми традициями минской школы «Смена», обладатель Кубка Беларуси и призер Высшей лиги. Состав первой команды, тренерский штаб, руководство, история побед и фотогалерея «красно-синих».</p>
      </div>
      <div class="hero-stats">
        <div class="stat-box"><div class="stat-num">2013</div><div class="stat-label">Обладатель Кубка Беларуси</div></div>
        <div class="stat-box"><div class="stat-num">2010</div><div class="stat-label">Бронза Высшей лиги</div></div>
        <div class="stat-box"><div class="stat-num">2006</div><div class="stat-label">Год основания (Смена — 1954)</div></div>
        <div class="stat-box"><div class="stat-num">3 000</div><div class="stat-label">Стадион на Маяковского</div></div>
      </div>
    </div>
  </section>

  <section id="news" class="alt">
    <div class="container">
      <div class="sec-head">
        <div>
          <span class="eyebrow">Вся структура ФК «Минск» · 96 игроков с реальными фото</span>
          <h2>Все игроки в структуре клуба</h2>
        </div>
        <p>Основной состав (27), Дубль «Минск-2» (26), Женская команда (23) и Мини-футбол МФК «Минск» (20).</p>
      </div>
      <div class="filters" id="teamFilters">
        <button class="pill active" onclick="filterTeam('all', this)">Все команды (96)</button>
        <button class="pill" onclick="filterTeam('main', this)">Основной состав (27)</button>
        <button class="pill" onclick="filterTeam('minsk2', this)">Дубль · Минск-2 (26)</button>
        <button class="pill" onclick="filterTeam('women', this)">Женская команда (23)</button>
        <button class="pill" onclick="filterTeam('futsal', this)">Мини-футбол (20)</button>
      </div>
      <div class="filters" id="squadFilters">
        <button class="pill active" onclick="filterSquad('Все', this)">Все позиции</button>
        <button class="pill" onclick="filterSquad('Вратарь', this)">Вратари</button>
        <button class="pill" onclick="filterSquad('Защитник', this)">Защитники</button>
        <button class="pill" onclick="filterSquad('Полузащитник', this)">Полузащитники</button>
        <button class="pill" onclick="filterSquad('Нападающий', this)">Нападающие</button>
        <button class="pill" onclick="filterSquad('Универсал', this)">Универсалы</button>
      </div>
      <div class="grid-4" id="squadGrid"></div>
    </div>
  </section>

  <section id="coaches" class="alt">
    <div class="container">
      <div class="sec-head">
        <div>
          <span class="eyebrow">Технический департамент</span>
          <h2>Тренерский штаб</h2>
        </div>
        <p>Специалисты первой команды, развивающие атакующий стиль игры и воспитанников академии ФК «Минск».</p>
      </div>
      <div class="grid-3" id="coachesGrid"></div>
    </div>
  </section>

  <section id="board">
    <div class="container">
      <div class="sec-head">
        <div>
          <span class="eyebrow">Управление клубом</span>
          <h2>Руководство и совет директоров</h2>
        </div>
        <p>Руководители, отвечающие за стратегию клуба, инфраструктуру арены на Маяковского и академию СДЮШОР.</p>
      </div>
      <div class="grid-3" id="boardGrid"></div>
    </div>
  </section>

  <section id="academy" class="alt">
    <div class="container">
      <div class="sec-head">
        <div>
          <span class="eyebrow">СДЮШОР по футболу и бейсболу ФК «Минск»</span>
          <h2>Академия ФК «Минск»</h2>
        </div>
        <p>Официальный конкурсный набор, контакты тренеров, тренеры СДЮШОР и спортивно-оздоровительный лагерь · Отдел СДЮШОР: +375 17 252 02 32</p>
      </div>
      <div class="filters" id="academyTabs">
        <button class="pill active" onclick="showAcademyTab('selection', this)">Отбор в академию</button>
        <button class="pill" onclick="showAcademyTab('coaches', this)">Тренеры</button>
        <button class="pill" onclick="showAcademyTab('sdyushor', this)">Тренеры СДЮШОР</button>
        <button class="pill" onclick="showAcademyTab('camp', this)">Лагерь</button>
      </div>
      <div id="academyContent"></div>
    </div>
  </section>

  <section id="history">
    <div class="container">
      <div class="sec-head">
        <div>
          <span class="eyebrow">Хронология клуба</span>
          <h2>История ФК «Минск» (1954–2026)</h2>
        </div>
        <p>От легендарной футбольной школы «Смена» до победы в Кубке Беларуси, медалей Высшей лиги и Лиги Европы УЕФА.</p>
      </div>
      <div class="timeline" id="historyTimeline"></div>
    </div>
  </section>

  <section id="partnership" class="alt">
    <div class="container">
      <div class="sec-head">
        <div>
          <span class="eyebrow">Спонсорство и рекламные носители</span>
          <h2>Партнерство и реклама</h2>
        </div>
        <p>Официальные форматы размещения рекламы на стадионе ФК «Минск», форме, клубных автобусах и юношеских командах. Тел.: +375 (17) 252-06-20 · info@fcminsk.by</p>
      </div>
      <div class="grid-3">
        <article class="photo-card">
          <img src="https://fcminsk.by/wp-content/uploads/2019/09/img_0778.jpg" alt="Баннеры на поле" />
          <div class="photo-info">
            <div class="badge">Периметр поля</div>
            <h4>Баннеры на поле</h4>
            <p>Размещение рекламных баннеров по периметру футбольного поля стадиона ФК «Минск» в зоне телетрансляций.</p>
          </div>
        </article>
        <article class="photo-card">
          <img src="https://fcminsk.by/wp-content/uploads/2020/05/skamejka-zapasnih.jpg" alt="Скамейки запасных" />
          <div class="photo-info">
            <div class="badge">1010 × 300 мм · 14 шт.</div>
            <h4>Скамейки запасных</h4>
            <p>Рекламные наклейки на скамейках запасных игроков и тренерского штаба в технической зоне.</p>
          </div>
        </article>
        <article class="photo-card">
          <img src="https://fcminsk.by/wp-content/uploads/2022/11/psx_20221104_025327.jpg" alt="Клубная форма" style="object-position:top;" />
          <div class="photo-info">
            <div class="badge">Игровая экипировка</div>
            <h4>Клубная форма</h4>
            <p>Размещение логотипа партнера на игровой и тренировочной форме команд ФК «Минск».</p>
          </div>
        </article>
        <article class="photo-card">
          <img src="https://fcminsk.by/wp-content/uploads/2020/05/sidenya.jpg" alt="Сиденья стадионов" />
          <div class="photo-info">
            <div class="badge">340 × 165 мм · 3 000 шт.</div>
            <h4>Сиденья стадионов</h4>
            <p>Размещение рекламных наклеек на сиденьях трибун стадиона ФК «Минск» на Маяковского.</p>
          </div>
        </article>
        <article class="photo-card">
          <img src="https://fcminsk.by/wp-content/uploads/2020/05/img0766.jpg" alt="Растяжки за воротами" />
          <div class="photo-info">
            <div class="badge">3 000 × 87 600 мм · 2 шт.</div>
            <h4>Растяжки за воротами</h4>
            <p>Крупноформатная баннерная сетка с люверсами за воротами в прямой видимости камер.</p>
          </div>
        </article>
        <article class="photo-card">
          <img src="https://fcminsk.by/wp-content/uploads/2020/05/avtobus.jpg" alt="Клубные автобусы" />
          <div class="photo-info">
            <div class="badge">Реклама в движении</div>
            <h4>Клубные автобусы</h4>
            <p>Брендирование клубных автобусов ФК «Минск» на дорогах Минска, Беларуси и Европы.</p>
          </div>
        </article>
        <article class="photo-card">
          <img src="https://fcminsk.by/wp-content/uploads/2022/01/1m5a5328.jpg" alt="Юношеские команды" />
          <div class="photo-info">
            <div class="badge">Академия СДЮШОР</div>
            <h4>Юношеские команды</h4>
            <p>Поддержка юношеских команд ФК «Минск» — участников городских, республиканских и международных соревнований.</p>
          </div>
        </article>
      </div>
    </div>
  </section>

  <section id="gallery">
    <div class="container">
      <div class="sec-head">
        <div>
          <span class="eyebrow">Медиаархив клуба</span>
          <h2>Фотогалерея ФК «Минск»</h2>
        </div>
        <p>Репортажи матчей, стадион на улице Маяковского, кубковые победы и архивные снимки «красно-синих».</p>
      </div>

      <div id="creatorPanel" class="creator-panel">
        <div style="display:flex;justify-content:space-between;align-items:center;flex-wrap:wrap;gap:10px;">
          <div>
            <span class="eyebrow" style="color:#fde68a;margin-bottom:4px;">Режим создателя активен</span>
            <h3 style="font-size:28px;color:#fff;">Добавить фотографию в галерею</h3>
          </div>
          <button class="pill" onclick="logoutCreator()">Выйти из режима создателя</button>
        </div>
        <div class="form-grid">
          <input id="photoTitle" type="text" placeholder="Название фото (например: Матч на Маяковского)" />
          <input id="photoCaption" type="text" placeholder="Описание события" />
          <select id="photoCategory">
            <option value="Матчи">Матчи</option>
            <option value="Стадион">Стадион</option>
            <option value="Трофеи">Трофеи</option>
            <option value="Команда">Команда</option>
            <option value="История">История</option>
          </select>
          <input id="photoFile" type="file" accept="image/*" />
          <input id="photoUrl" type="url" placeholder="Или вставьте ссылку на фото (https://...)" />
        </div>
        <button class="btn-red" onclick="addPhoto()">Опубликовать фото в галерее</button>
      </div>

      <div class="gallery-grid" id="galleryGrid"></div>
    </div>
  </section>

  <section id="appeals" class="alt">
    <div class="container">
      <div class="sec-head">
        <div>
          <span class="eyebrow">Голос трибун · Обратная связь</span>
          <h2>Обращения фанатов</h2>
        </div>
        <p>Оставьте пожелание командам ФК «Минск» или отзыв о матче — укажите Фамилию, Имя, Отчество и контактный номер телефона.</p>
      </div>

      <div style="display:grid;grid-template-columns:repeat(auto-fit,minmax(320px,1fr));gap:28px;align-items:start;">
        <div class="card" style="padding:26px;">
          <h3 style="font-size:28px;color:var(--blue);margin-bottom:14px;">Оставить пожелание или отзыв</h3>
          <div style="display:grid;gap:12px;">
            <input id="fanLastName" type="text" placeholder="Фамилия *" style="background:var(--surface);color:var(--blue);border:1px solid var(--border);" />
            <input id="fanFirstName" type="text" placeholder="Имя *" style="background:var(--surface);color:var(--blue);border:1px solid var(--border);" />
            <input id="fanPatronymic" type="text" placeholder="Отчество *" style="background:var(--surface);color:var(--blue);border:1px solid var(--border);" />
            <input id="fanPhone" type="tel" placeholder="Номер телефона * (+375 29 123-45-67)" style="background:var(--surface);color:var(--blue);border:1px solid var(--border);" />
            <textarea id="fanMessage" rows="4" placeholder="Ваше пожелание или отзыв *" style="width:100%;padding:11px 14px;border-radius:10px;border:1px solid var(--border);background:var(--surface);color:var(--blue);font-family:inherit;font-size:13px;"></textarea>
            <button class="btn-red" style="margin-top:4px;" onclick="submitFanAppeal()">Отправить обращение</button>
          </div>
        </div>
        <div id="fanAppealsList" style="display:grid;gap:14px;"></div>
      </div>
    </div>
  </section>

  <footer>
    <div class="footer-grid">
      <div>
        <div style="display:flex;align-items:center;gap:14px;margin-bottom:14px;">
          <img class="crest-img" src="https://fcminsk.by/wp-content/uploads/2020/04/fc-minsk.png" alt="ФК Минск" />
          <div>
            <strong style="color:#fff;font-size:18px;letter-spacing:0.12em;">ФК «МИНСК»</strong>
            <div style="font-size:11px;color:#fecaca;letter-spacing:0.16em;text-transform:uppercase;font-weight:700;">Красно-синие · Минск, Беларусь</div>
          </div>
        </div>
        <p style="font-size:13px;color:#bfdbfe;max-width:440px;">
          220020, г. Минск, пр-т Победителей, 22 · Стадион ФК «Минск» (ул. Маяковского, 127/3). Тел.: +375 (17) 252-06-20 · info@fcminsk.by
        </p>
      </div>

      <div class="socials-box">
        <div style="font-size:11px;font-weight:800;letter-spacing:0.18em;text-transform:uppercase;color:#fde68a;">Подписывайтесь на «горожан»</div>
        <h3 style="font-size:30px;color:#fff;margin-top:4px;">Социальные сети ФК «Минск»</h3>
        <div class="socials-grid">
          <a class="social-link" href="https://t.me/minsk1954" target="_blank" rel="noopener"><span class="social-badge">TG</span><span>Telegram</span></a>
          <a class="social-link" href="https://www.instagram.com/minsk1954/" target="_blank" rel="noopener"><span class="social-badge">IG</span><span>Instagram</span></a>
          <a class="social-link" href="https://vk.com/minsk1954" target="_blank" rel="noopener"><span class="social-badge">VK</span><span>ВКонтакте</span></a>
          <a class="social-link" href="https://www.youtube.com/channel/UCICqFBnUdc_MoQeVOyhYPJA" target="_blank" rel="noopener"><span class="social-badge">YT</span><span>YouTube</span></a>
          <a class="social-link" href="https://www.facebook.com/fcminsk1954" target="_blank" rel="noopener"><span class="social-badge">FB</span><span>Facebook</span></a>
          <a class="social-link" href="https://twitter.com/minsk1954" target="_blank" rel="noopener"><span class="social-badge">X</span><span>X (Twitter)</span></a>
        </div>
      </div>
    </div>
  </footer>

  <div id="keyModal" class="modal-backdrop">
    <div class="modal">
      <h3>Доступ создателя ФК «Минск»</h3>
      <p>Введите секретный ключ доступа, чтобы разблокировать добавление и удаление фотографий в галерее клуба.</p>
      <input id="accessKeyInput" type="password" placeholder="Введите секретный ключ..." />
      <div id="keyError" class="err"></div>
      <div style="display:flex;gap:10px;justify-content:flex-end;">
        <button class="pill" onclick="closeKeyModal()">Отмена</button>
        <button class="btn-key" onclick="verifyKey()">Подтвердить ключ</button>
      </div>
    </div>
  </div>

  <script>
    const CREATOR_ACCESS_KEY = "FCMINSK-2006-CREATOR";
    const STORAGE_KEY = "fcminsk_gallery_real_v2";
    let isCreator = sessionStorage.getItem("fcminsk_creator_ok") === "true";

    const PLAYERS = [
  {
    "teamKey": "main",
    "teamLabel": "Основной состав",
    "num": 30,
    "name": "Александр Гутор",
    "pos": "Вратарь",
    "role": "Вратарь",
    "photo": "https://fcminsk.by/wp-content/uploads/2001/03/gutor.png",
    "bio": "Игрок команды «Основной состав» (Высшая лига Беларуси)."
  },
  {
    "teamKey": "main",
    "teamLabel": "Основной состав",
    "num": 37,
    "name": "Матвей Сухаренко",
    "pos": "Вратарь",
    "role": "Вратарь",
    "photo": "https://fcminsk.by/wp-content/uploads/2001/03/suharenko.png",
    "bio": "Игрок команды «Основной состав» (Высшая лига Беларуси)."
  },
  {
    "teamKey": "main",
    "teamLabel": "Основной состав",
    "num": 2,
    "name": "Валентин Дихтиевский",
    "pos": "Защитник",
    "role": "Защитник",
    "photo": "https://fcminsk.by/wp-content/uploads/2026/03/20260316_152559_0021.jpg",
    "bio": "Игрок команды «Основной состав» (Высшая лига Беларуси)."
  },
  {
    "teamKey": "main",
    "teamLabel": "Основной состав",
    "num": 3,
    "name": "Артём Сокол",
    "pos": "Защитник",
    "role": "Защитник",
    "photo": "https://fcminsk.by/wp-content/uploads/2026/03/20260316_152559_0008.jpg",
    "bio": "Игрок команды «Основной состав» (Высшая лига Беларуси)."
  },
  {
    "teamKey": "main",
    "teamLabel": "Основной состав",
    "num": 4,
    "name": "Руслан Хадаркевич",
    "pos": "Защитник",
    "role": "Защитник",
    "photo": "https://fcminsk.by/wp-content/uploads/2026/07/20260721_133511_0000.png",
    "bio": "Игрок команды «Основной состав» (Высшая лига Беларуси)."
  },
  {
    "teamKey": "main",
    "teamLabel": "Основной состав",
    "num": 15,
    "name": "Владислав Яцкевич",
    "pos": "Защитник",
    "role": "Защитник",
    "photo": "https://fcminsk.by/wp-content/uploads/2026/03/20260316_152558_0000.jpg",
    "bio": "Игрок команды «Основной состав» (Высшая лига Беларуси)."
  },
  {
    "teamKey": "main",
    "teamLabel": "Основной состав",
    "num": 19,
    "name": "Константин Кучинский",
    "pos": "Защитник",
    "role": "Защитник",
    "photo": "https://fcminsk.by/wp-content/uploads/2001/03/kuchinskij.png",
    "bio": "Игрок команды «Основной состав» (Высшая лига Беларуси)."
  },
  {
    "teamKey": "main",
    "teamLabel": "Основной состав",
    "num": 33,
    "name": "Константин Малицкий",
    "pos": "Защитник",
    "role": "Защитник",
    "photo": "https://fcminsk.by/wp-content/uploads/2026/03/20260316_152559_0013.jpg",
    "bio": "Игрок команды «Основной состав» (Высшая лига Беларуси)."
  },
  {
    "teamKey": "main",
    "teamLabel": "Основной состав",
    "num": 66,
    "name": "Франциско Мина Кампо",
    "pos": "Защитник",
    "role": "Защитник",
    "photo": "https://fcminsk.by/wp-content/uploads/2026/03/20260316_152559_0004.jpg",
    "bio": "Игрок команды «Основной состав» (Высшая лига Беларуси)."
  },
  {
    "teamKey": "main",
    "teamLabel": "Основной состав",
    "num": 79,
    "name": "Илья Свириденко",
    "pos": "Защитник",
    "role": "Защитник",
    "photo": "https://fcminsk.by/wp-content/uploads/2026/03/20260316_152559_0009.jpg",
    "bio": "Игрок команды «Основной состав» (Высшая лига Беларуси)."
  },
  {
    "teamKey": "main",
    "teamLabel": "Основной состав",
    "num": 88,
    "name": "Абдул Кабиа",
    "pos": "Защитник",
    "role": "Защитник",
    "photo": "https://fcminsk.by/wp-content/uploads/2026/07/20260721_133511_0002.png",
    "bio": "Игрок команды «Основной состав» (Высшая лига Беларуси)."
  },
  {
    "teamKey": "main",
    "teamLabel": "Основной состав",
    "num": null,
    "name": "Евгений Киндрук",
    "pos": "Защитник",
    "role": "Полузащитник",
    "photo": "https://fcminsk.by/wp-content/uploads/2001/03/kindruk.png",
    "bio": "Игрок команды «Основной состав» (Высшая лига Беларуси)."
  },
  {
    "teamKey": "main",
    "teamLabel": "Основной состав",
    "num": null,
    "name": "Дмитрий Морозов",
    "pos": "Защитник",
    "role": "Полузащитник",
    "photo": "https://fcminsk.by/wp-content/uploads/2001/03/morozov.png",
    "bio": "Игрок команды «Основной состав» (Высшая лига Беларуси)."
  },
  {
    "teamKey": "main",
    "teamLabel": "Основной состав",
    "num": 6,
    "name": "Феликс Абена",
    "pos": "Защитник",
    "role": "Полузащитник",
    "photo": "https://fcminsk.by/wp-content/uploads/2026/03/20260316_152559_0026.jpg",
    "bio": "Игрок команды «Основной состав» (Высшая лига Беларуси)."
  },
  {
    "teamKey": "main",
    "teamLabel": "Основной состав",
    "num": 7,
    "name": "Оноре Гомис",
    "pos": "Защитник",
    "role": "Полузащитник",
    "photo": "https://fcminsk.by/wp-content/uploads/2026/09/2_20260828_122542_0001.png",
    "bio": "Игрок команды «Основной состав» (Высшая лига Беларуси)."
  },
  {
    "teamKey": "main",
    "teamLabel": "Основной состав",
    "num": 8,
    "name": "Арсений Мигдалёнок",
    "pos": "Защитник",
    "role": "Полузащитник",
    "photo": "https://fcminsk.by/wp-content/uploads/2026/03/20260316_152559_0011.jpg",
    "bio": "Игрок команды «Основной состав» (Высшая лига Беларуси)."
  },
  {
    "teamKey": "main",
    "teamLabel": "Основной состав",
    "num": 10,
    "name": "Глеб Жердев",
    "pos": "Защитник",
    "role": "Полузащитник",
    "photo": "https://fcminsk.by/wp-content/uploads/2026/08/zherdev.jpg",
    "bio": "Игрок команды «Основной состав» (Высшая лига Беларуси)."
  },
  {
    "teamKey": "main",
    "teamLabel": "Основной состав",
    "num": 13,
    "name": "Илья Алексиевич",
    "pos": "Защитник",
    "role": "Полузащитник",
    "photo": "https://fcminsk.by/wp-content/uploads/2026/03/20260316_152559_0025.jpg",
    "bio": "Игрок команды «Основной состав» (Высшая лига Беларуси)."
  },
  {
    "teamKey": "main",
    "teamLabel": "Основной состав",
    "num": 23,
    "name": "Артём Турич",
    "pos": "Защитник",
    "role": "Полузащитник",
    "photo": "https://fcminsk.by/wp-content/uploads/2026/03/20260316_152559_0005.jpg",
    "bio": "Игрок команды «Основной состав» (Высшая лига Беларуси)."
  },
  {
    "teamKey": "main",
    "teamLabel": "Основной состав",
    "num": 29,
    "name": "Илья Дубинец",
    "pos": "Защитник",
    "role": "Полузащитник",
    "photo": "https://fcminsk.by/wp-content/uploads/2026/03/20260316_152559_0018.jpg",
    "bio": "Игрок команды «Основной состав» (Высшая лига Беларуси)."
  },
  {
    "teamKey": "main",
    "teamLabel": "Основной состав",
    "num": 60,
    "name": "Иван Волчок",
    "pos": "Защитник",
    "role": "Полузащитник",
    "photo": "https://fcminsk.by/wp-content/uploads/2026/03/20260316_152559_0023.jpg",
    "bio": "Игрок команды «Основной состав» (Высшая лига Беларуси)."
  },
  {
    "teamKey": "main",
    "teamLabel": "Основной состав",
    "num": 80,
    "name": "Александр Ксенофонтов",
    "pos": "Защитник",
    "role": "Полузащитник",
    "photo": "https://fcminsk.by/wp-content/uploads/2026/03/20260316_152559_0015.jpg",
    "bio": "Игрок команды «Основной состав» (Высшая лига Беларуси)."
  },
  {
    "teamKey": "main",
    "teamLabel": "Основной состав",
    "num": 9,
    "name": "Матар Дьейе",
    "pos": "Нападающий",
    "role": "Нападающий",
    "photo": "https://fcminsk.by/wp-content/uploads/1998/01/matar.png",
    "bio": "Игрок команды «Основной состав» (Высшая лига Беларуси)."
  },
  {
    "teamKey": "main",
    "teamLabel": "Основной состав",
    "num": 11,
    "name": "Даоуда Набил Натама",
    "pos": "Нападающий",
    "role": "Нападающий",
    "photo": "https://fcminsk.by/wp-content/uploads/2026/03/20260316_152559_0019.jpg",
    "bio": "Игрок команды «Основной состав» (Высшая лига Беларуси)."
  },
  {
    "teamKey": "main",
    "teamLabel": "Основной состав",
    "num": 17,
    "name": "Егор Зубович",
    "pos": "Нападающий",
    "role": "Нападающий",
    "photo": "https://fcminsk.by/wp-content/uploads/2026/03/20260316_152559_0016.jpg",
    "bio": "Игрок команды «Основной состав» (Высшая лига Беларуси)."
  },
  {
    "teamKey": "main",
    "teamLabel": "Основной состав",
    "num": 22,
    "name": "Александр Макась",
    "pos": "Нападающий",
    "role": "Нападающий",
    "photo": "https://fcminsk.by/wp-content/uploads/2026/03/20260316_152559_0014.jpg",
    "bio": "Игрок команды «Основной состав» (Высшая лига Беларуси)."
  },
  {
    "teamKey": "main",
    "teamLabel": "Основной состав",
    "num": 32,
    "name": "Владислав Малютин",
    "pos": "Нападающий",
    "role": "Нападающий",
    "photo": "https://fcminsk.by/wp-content/uploads/2026/03/20260316_152559_0012.jpg",
    "bio": "Игрок команды «Основной состав» (Высшая лига Беларуси)."
  },
  {
    "teamKey": "minsk2",
    "teamLabel": "Дубль · Минск-2",
    "num": null,
    "name": "Максим Геращенко",
    "pos": "Вратарь",
    "role": "Вратарь",
    "photo": "https://fcminsk.by/wp-content/uploads/2001/03/gerashhenko.png",
    "bio": "Игрок команды «Дубль · Минск-2» (Первая лига / Дублирующий состав)."
  },
  {
    "teamKey": "minsk2",
    "teamLabel": "Дубль · Минск-2",
    "num": null,
    "name": "Владислав Шабуня",
    "pos": "Вратарь",
    "role": "Вратарь",
    "photo": "https://fcminsk.by/wp-content/uploads/2001/03/shabunja.png",
    "bio": "Игрок команды «Дубль · Минск-2» (Первая лига / Дублирующий состав)."
  },
  {
    "teamKey": "minsk2",
    "teamLabel": "Дубль · Минск-2",
    "num": null,
    "name": "Прохор Шеремет",
    "pos": "Защитник",
    "role": "Защитник",
    "photo": "https://fcminsk.by/wp-content/uploads/2026/03/20260316_152559_0002.jpg",
    "bio": "Игрок команды «Дубль · Минск-2» (Первая лига / Дублирующий состав)."
  },
  {
    "teamKey": "minsk2",
    "teamLabel": "Дубль · Минск-2",
    "num": null,
    "name": "Никас Булыга",
    "pos": "Защитник",
    "role": "Защитник",
    "photo": "https://fcminsk.by/wp-content/uploads/2001/03/bulyga.png",
    "bio": "Игрок команды «Дубль · Минск-2» (Первая лига / Дублирующий состав)."
  },
  {
    "teamKey": "minsk2",
    "teamLabel": "Дубль · Минск-2",
    "num": null,
    "name": "Никита Василевский",
    "pos": "Защитник",
    "role": "Защитник",
    "photo": "https://fcminsk.by/wp-content/uploads/2001/03/vasilevskij.png",
    "bio": "Игрок команды «Дубль · Минск-2» (Первая лига / Дублирующий состав)."
  },
  {
    "teamKey": "minsk2",
    "teamLabel": "Дубль · Минск-2",
    "num": null,
    "name": "Артём Сапего",
    "pos": "Защитник",
    "role": "Защитник",
    "photo": "https://fcminsk.by/wp-content/uploads/2001/03/sapego.png",
    "bio": "Игрок команды «Дубль · Минск-2» (Первая лига / Дублирующий состав)."
  },
  {
    "teamKey": "minsk2",
    "teamLabel": "Дубль · Минск-2",
    "num": null,
    "name": "Даниил Горковский",
    "pos": "Защитник",
    "role": "Защитник",
    "photo": "https://fcminsk.by/wp-content/uploads/2026/08/gorkovskij-daniil.jpg",
    "bio": "Игрок команды «Дубль · Минск-2» (Первая лига / Дублирующий состав)."
  },
  {
    "teamKey": "minsk2",
    "teamLabel": "Дубль · Минск-2",
    "num": null,
    "name": "Артём Казаков",
    "pos": "Защитник",
    "role": "Защитник",
    "photo": "https://fcminsk.by/wp-content/uploads/2026/08/kazakov-artem.jpg",
    "bio": "Игрок команды «Дубль · Минск-2» (Первая лига / Дублирующий состав)."
  },
  {
    "teamKey": "minsk2",
    "teamLabel": "Дубль · Минск-2",
    "num": null,
    "name": "Дмитрий Денисенко",
    "pos": "Защитник",
    "role": "Полузащитник",
    "photo": "https://fcminsk.by/wp-content/uploads/2001/03/denisenko.png",
    "bio": "Игрок команды «Дубль · Минск-2» (Первая лига / Дублирующий состав)."
  },
  {
    "teamKey": "minsk2",
    "teamLabel": "Дубль · Минск-2",
    "num": null,
    "name": "Евгений Киндрук",
    "pos": "Защитник",
    "role": "Полузащитник",
    "photo": "https://fcminsk.by/wp-content/uploads/2001/03/kindruk.png",
    "bio": "Игрок команды «Дубль · Минск-2» (Первая лига / Дублирующий состав)."
  },
  {
    "teamKey": "minsk2",
    "teamLabel": "Дубль · Минск-2",
    "num": null,
    "name": "Владислав Ганчук",
    "pos": "Защитник",
    "role": "Полузащитник",
    "photo": "https://fcminsk.by/wp-content/uploads/2001/03/ganchuk.png",
    "bio": "Игрок команды «Дубль · Минск-2» (Первая лига / Дублирующий состав)."
  },
  {
    "teamKey": "minsk2",
    "teamLabel": "Дубль · Минск-2",
    "num": null,
    "name": "Дмитрий Морозов",
    "pos": "Защитник",
    "role": "Полузащитник",
    "photo": "https://fcminsk.by/wp-content/uploads/2001/03/morozov.png",
    "bio": "Игрок команды «Дубль · Минск-2» (Первая лига / Дублирующий состав)."
  },
  {
    "teamKey": "minsk2",
    "teamLabel": "Дубль · Минск-2",
    "num": null,
    "name": "Яков Яцыно",
    "pos": "Защитник",
    "role": "Полузащитник",
    "photo": "https://fcminsk.by/wp-content/uploads/2001/03/jacyno.png",
    "bio": "Игрок команды «Дубль · Минск-2» (Первая лига / Дублирующий состав)."
  },
  {
    "teamKey": "minsk2",
    "teamLabel": "Дубль · Минск-2",
    "num": null,
    "name": "Станислав Матусевич",
    "pos": "Защитник",
    "role": "Полузащитник",
    "photo": "https://fcminsk.by/wp-content/uploads/2007/04/matusevich.png",
    "bio": "Игрок команды «Дубль · Минск-2» (Первая лига / Дублирующий состав)."
  },
  {
    "teamKey": "minsk2",
    "teamLabel": "Дубль · Минск-2",
    "num": null,
    "name": "Владимир Жолудов",
    "pos": "Защитник",
    "role": "Полузащитник",
    "photo": "https://fcminsk.by/wp-content/uploads/2001/03/zholudov.png",
    "bio": "Игрок команды «Дубль · Минск-2» (Первая лига / Дублирующий состав)."
  },
  {
    "teamKey": "minsk2",
    "teamLabel": "Дубль · Минск-2",
    "num": null,
    "name": "Артем Ганчаренко",
    "pos": "Защитник",
    "role": "Полузащитник",
    "photo": "https://fcminsk.by/wp-content/uploads/2026/07/20260730_153541_0000.png",
    "bio": "Игрок команды «Дубль · Минск-2» (Первая лига / Дублирующий состав)."
  },
  {
    "teamKey": "minsk2",
    "teamLabel": "Дубль · Минск-2",
    "num": null,
    "name": "Владислав Коротоножкин",
    "pos": "Нападающий",
    "role": "Нападающий",
    "photo": "https://fcminsk.by/wp-content/uploads/2026/07/20260730_153553_0000.png",
    "bio": "Игрок команды «Дубль · Минск-2» (Первая лига / Дублирующий состав)."
  },
  {
    "teamKey": "minsk2",
    "teamLabel": "Дубль · Минск-2",
    "num": null,
    "name": "Ренат Галиахмедов",
    "pos": "Защитник",
    "role": "Полузащитник",
    "photo": "https://fcminsk.by/wp-content/uploads/2026/08/galiahmedov-renat.jpg",
    "bio": "Игрок команды «Дубль · Минск-2» (Первая лига / Дублирующий состав)."
  },
  {
    "teamKey": "minsk2",
    "teamLabel": "Дубль · Минск-2",
    "num": null,
    "name": "Вениамин Кадочников",
    "pos": "Защитник",
    "role": "Полузащитник",
    "photo": "https://fcminsk.by/wp-content/uploads/2026/08/kadochnikov-viniamin.jpg",
    "bio": "Игрок команды «Дубль · Минск-2» (Первая лига / Дублирующий состав)."
  },
  {
    "teamKey": "minsk2",
    "teamLabel": "Дубль · Минск-2",
    "num": null,
    "name": "Владислав Хачатурян",
    "pos": "Защитник",
    "role": "Полузащитник",
    "photo": "https://fcminsk.by/wp-content/uploads/2026/08/hachaturjan-vladislav.jpg",
    "bio": "Игрок команды «Дубль · Минск-2» (Первая лига / Дублирующий состав)."
  },
  {
    "teamKey": "minsk2",
    "teamLabel": "Дубль · Минск-2",
    "num": null,
    "name": "Александр Хоменок",
    "pos": "Защитник",
    "role": "Полузащитник",
    "photo": "https://fcminsk.by/wp-content/uploads/2026/08/homenok-aleksandr.jpg",
    "bio": "Игрок команды «Дубль · Минск-2» (Первая лига / Дублирующий состав)."
  },
  {
    "teamKey": "minsk2",
    "teamLabel": "Дубль · Минск-2",
    "num": null,
    "name": "Илья Бондаренко",
    "pos": "Нападающий",
    "role": "Нападающий",
    "photo": "https://fcminsk.by/wp-content/uploads/2001/03/bondarenko-ilja.png",
    "bio": "Игрок команды «Дубль · Минск-2» (Первая лига / Дублирующий состав)."
  },
  {
    "teamKey": "minsk2",
    "teamLabel": "Дубль · Минск-2",
    "num": null,
    "name": "Григорий Булацкий",
    "pos": "Нападающий",
    "role": "Нападающий",
    "photo": "https://fcminsk.by/wp-content/uploads/2001/03/bulackij.png",
    "bio": "Игрок команды «Дубль · Минск-2» (Первая лига / Дублирующий состав)."
  },
  {
    "teamKey": "minsk2",
    "teamLabel": "Дубль · Минск-2",
    "num": null,
    "name": "Егор Егоров",
    "pos": "Нападающий",
    "role": "Нападающий",
    "photo": "https://fcminsk.by/wp-content/uploads/2026/03/20260316_152559_0017.jpg",
    "bio": "Игрок команды «Дубль · Минск-2» (Первая лига / Дублирующий состав)."
  },
  {
    "teamKey": "minsk2",
    "teamLabel": "Дубль · Минск-2",
    "num": null,
    "name": "Илья Поршнев",
    "pos": "Нападающий",
    "role": "Нападающий",
    "photo": "https://fcminsk.by/wp-content/uploads/2001/03/porshnev.png",
    "bio": "Игрок команды «Дубль · Минск-2» (Первая лига / Дублирующий состав)."
  },
  {
    "teamKey": "minsk2",
    "teamLabel": "Дубль · Минск-2",
    "num": 32,
    "name": "Владислав Малютин",
    "pos": "Нападающий",
    "role": "Нападающий",
    "photo": "https://fcminsk.by/wp-content/uploads/2026/03/20260316_152559_0012.jpg",
    "bio": "Игрок команды «Дубль · Минск-2» (Первая лига / Дублирующий состав)."
  },
  {
    "teamKey": "women",
    "teamLabel": "Женская команда",
    "num": 91,
    "name": "Екатерина Уласевич",
    "pos": "Вратарь",
    "role": "Вратарь",
    "photo": "https://fcminsk.by/wp-content/uploads/1991/03/ulasevich-scaled.jpg",
    "bio": "Игрок команды «Женская команда» (Женская Высшая лига)."
  },
  {
    "teamKey": "women",
    "teamLabel": "Женская команда",
    "num": 65,
    "name": "Валерия Вержбицкая",
    "pos": "Вратарь",
    "role": "Вратарь",
    "photo": "https://fcminsk.by/wp-content/uploads/2008/06/verzhbickaja-scaled.jpg",
    "bio": "Игрок команды «Женская команда» (Женская Высшая лига)."
  },
  {
    "teamKey": "women",
    "teamLabel": "Женская команда",
    "num": 33,
    "name": "Полина Айдучик",
    "pos": "Вратарь",
    "role": "Вратарь",
    "photo": "https://fcminsk.by/wp-content/uploads/2008/06/ajduchik-scaled.jpg",
    "bio": "Игрок команды «Женская команда» (Женская Высшая лига)."
  },
  {
    "teamKey": "women",
    "teamLabel": "Женская команда",
    "num": 4,
    "name": "Илона Власенко",
    "pos": "Защитник",
    "role": "Защитник",
    "photo": "https://fcminsk.by/wp-content/uploads/2008/06/vlasenko-scaled.jpg",
    "bio": "Игрок команды «Женская команда» (Женская Высшая лига)."
  },
  {
    "teamKey": "women",
    "teamLabel": "Женская команда",
    "num": 14,
    "name": "Мария Демидова",
    "pos": "Защитник",
    "role": "Защитник",
    "photo": "https://fcminsk.by/wp-content/uploads/2008/06/demidova-scaled.jpg",
    "bio": "Игрок команды «Женская команда» (Женская Высшая лига)."
  },
  {
    "teamKey": "women",
    "teamLabel": "Женская команда",
    "num": 20,
    "name": "Виктория Казакевич",
    "pos": "Защитник",
    "role": "Полузащитник",
    "photo": "https://fcminsk.by/wp-content/uploads/1998/05/kazakevich-1-scaled.jpg",
    "bio": "Игрок команды «Женская команда» (Женская Высшая лига)."
  },
  {
    "teamKey": "women",
    "teamLabel": "Женская команда",
    "num": 25,
    "name": "Виктория Натеткова",
    "pos": "Защитник",
    "role": "Полузащитник",
    "photo": "https://fcminsk.by/wp-content/uploads/2006/10/natetkova-scaled.jpg",
    "bio": "Игрок команды «Женская команда» (Женская Высшая лига)."
  },
  {
    "teamKey": "women",
    "teamLabel": "Женская команда",
    "num": 2,
    "name": "Ульяна Асаула",
    "pos": "Защитник",
    "role": "Полузащитник",
    "photo": "https://fcminsk.by/wp-content/uploads/2008/06/asaula-scaled.jpg",
    "bio": "Игрок команды «Женская команда» (Женская Высшая лига)."
  },
  {
    "teamKey": "women",
    "teamLabel": "Женская команда",
    "num": 6,
    "name": "Лиана Мирошниченко",
    "pos": "Защитник",
    "role": "Полузащитник",
    "photo": "https://fcminsk.by/wp-content/uploads/1988/12/miroshnichenko-scaled.jpg",
    "bio": "Игрок команды «Женская команда» (Женская Высшая лига)."
  },
  {
    "teamKey": "women",
    "teamLabel": "Женская команда",
    "num": 7,
    "name": "Яна Хотырева",
    "pos": "Защитник",
    "role": "Полузащитник",
    "photo": "https://fcminsk.by/wp-content/uploads/2008/06/hotyreva-scaled.jpg",
    "bio": "Игрок команды «Женская команда» (Женская Высшая лига)."
  },
  {
    "teamKey": "women",
    "teamLabel": "Женская команда",
    "num": 10,
    "name": "Елизавета Пинчук",
    "pos": "Защитник",
    "role": "Полузащитник",
    "photo": "https://fcminsk.by/wp-content/uploads/2008/06/pinchuk-scaled.jpg",
    "bio": "Игрок команды «Женская команда» (Женская Высшая лига)."
  },
  {
    "teamKey": "women",
    "teamLabel": "Женская команда",
    "num": 11,
    "name": "Марина Кисконен",
    "pos": "Защитник",
    "role": "Полузащитник",
    "photo": "https://fcminsk.by/wp-content/uploads/1998/05/kiskonen-scaled.jpg",
    "bio": "Игрок команды «Женская команда» (Женская Высшая лига)."
  },
  {
    "teamKey": "women",
    "teamLabel": "Женская команда",
    "num": 16,
    "name": "Елизавета Искарева",
    "pos": "Защитник",
    "role": "Полузащитник",
    "photo": "https://fcminsk.by/wp-content/uploads/2008/06/iskareva-scaled.jpg",
    "bio": "Игрок команды «Женская команда» (Женская Высшая лига)."
  },
  {
    "teamKey": "women",
    "teamLabel": "Женская команда",
    "num": 21,
    "name": "Валерия Богдан",
    "pos": "Защитник",
    "role": "Полузащитник",
    "photo": "https://fcminsk.by/wp-content/uploads/2008/06/bogdan-scaled.jpg",
    "bio": "Игрок команды «Женская команда» (Женская Высшая лига)."
  },
  {
    "teamKey": "women",
    "teamLabel": "Женская команда",
    "num": 41,
    "name": "Дарья Маркова",
    "pos": "Защитник",
    "role": "Полузащитник",
    "photo": "https://fcminsk.by/wp-content/uploads/2008/06/markova-scaled.jpg",
    "bio": "Игрок команды «Женская команда» (Женская Высшая лига)."
  },
  {
    "teamKey": "women",
    "teamLabel": "Женская команда",
    "num": 44,
    "name": "Лада Пашковская",
    "pos": "Защитник",
    "role": "Полузащитник",
    "photo": "https://fcminsk.by/wp-content/uploads/2005/12/pashkovskaja-scaled.jpg",
    "bio": "Игрок команды «Женская команда» (Женская Высшая лига)."
  },
  {
    "teamKey": "women",
    "teamLabel": "Женская команда",
    "num": 75,
    "name": "Валерия Белая",
    "pos": "Защитник",
    "role": "Полузащитник",
    "photo": "https://fcminsk.by/wp-content/uploads/1998/07/belaja-2-scaled.jpg",
    "bio": "Игрок команды «Женская команда» (Женская Высшая лига)."
  },
  {
    "teamKey": "women",
    "teamLabel": "Женская команда",
    "num": 8,
    "name": "Диана Кацынель",
    "pos": "Нападающий",
    "role": "Нападающий",
    "photo": "https://fcminsk.by/wp-content/uploads/2008/04/kacynel-scaled.jpg",
    "bio": "Игрок команды «Женская команда» (Женская Высшая лига)."
  },
  {
    "teamKey": "women",
    "teamLabel": "Женская команда",
    "num": 9,
    "name": "Дарья Протасюк",
    "pos": "Нападающий",
    "role": "Нападающий",
    "photo": "https://fcminsk.by/wp-content/uploads/2008/06/protasjuk-scaled.jpg",
    "bio": "Игрок команды «Женская команда» (Женская Высшая лига)."
  },
  {
    "teamKey": "women",
    "teamLabel": "Женская команда",
    "num": 17,
    "name": "Екатерина Дудко",
    "pos": "Нападающий",
    "role": "Нападающий",
    "photo": "https://fcminsk.by/wp-content/uploads/1991/10/dudko-2-scaled.jpg",
    "bio": "Игрок команды «Женская команда» (Женская Высшая лига)."
  },
  {
    "teamKey": "women",
    "teamLabel": "Женская команда",
    "num": 19,
    "name": "Александра Самойлова",
    "pos": "Нападающий",
    "role": "Нападающий",
    "photo": "https://fcminsk.by/wp-content/uploads/2008/06/samojlova-scaled.jpg",
    "bio": "Игрок команды «Женская команда» (Женская Высшая лига)."
  },
  {
    "teamKey": "women",
    "teamLabel": "Женская команда",
    "num": 76,
    "name": "Виктория Валюк",
    "pos": "Нападающий",
    "role": "Нападающий",
    "photo": "https://fcminsk.by/wp-content/uploads/2002/06/image-10-07-26-07-22.jpeg",
    "bio": "Игрок команды «Женская команда» (Женская Высшая лига)."
  },
  {
    "teamKey": "women",
    "teamLabel": "Женская команда",
    "num": 88,
    "name": "Мирослава Зубко",
    "pos": "Нападающий",
    "role": "Нападающий",
    "photo": "https://fcminsk.by/wp-content/uploads/2006/10/zubko-scaled.jpg",
    "bio": "Игрок команды «Женская команда» (Женская Высшая лига)."
  },
  {
    "teamKey": "futsal",
    "teamLabel": "Мини-футбол · МФК «Минск»",
    "num": null,
    "name": "Андрей Чурилин",
    "pos": "Вратарь",
    "role": "Тренер вратарей, Вратарь",
    "photo": "https://fcminsk.by/wp-content/uploads/2025/11/churilin-andrej.png",
    "bio": "Игрок команды «Мини-футбол · МФК «Минск»» (Чемпионат Беларуси по мини-футболу)."
  },
  {
    "teamKey": "futsal",
    "teamLabel": "Мини-футбол · МФК «Минск»",
    "num": null,
    "name": "Максим Подобед",
    "pos": "Вратарь",
    "role": "Вратарь",
    "photo": "https://fcminsk.by/wp-content/uploads/2025/11/podobed-maksim.png",
    "bio": "Игрок команды «Мини-футбол · МФК «Минск»» (Чемпионат Беларуси по мини-футболу)."
  },
  {
    "teamKey": "futsal",
    "teamLabel": "Мини-футбол · МФК «Минск»",
    "num": null,
    "name": "Вячеслав Быковский",
    "pos": "Вратарь",
    "role": "Вратарь",
    "photo": "https://fcminsk.by/wp-content/uploads/2025/11/bykovskij-vjacheslva.png",
    "bio": "Игрок команды «Мини-футбол · МФК «Минск»» (Чемпионат Беларуси по мини-футболу)."
  },
  {
    "teamKey": "futsal",
    "teamLabel": "Мини-футбол · МФК «Минск»",
    "num": null,
    "name": "Александр Базылевич",
    "pos": "Вратарь",
    "role": "Вратарь",
    "photo": "https://fcminsk.by/wp-content/uploads/2026/09/bazylevich-aleksandr.png",
    "bio": "Игрок команды «Мини-футбол · МФК «Минск»» (Чемпионат Беларуси по мини-футболу)."
  },
  {
    "teamKey": "futsal",
    "teamLabel": "Мини-футбол · МФК «Минск»",
    "num": null,
    "name": "Олег Лукин",
    "pos": "Вратарь",
    "role": "Вратарь",
    "photo": "https://fcminsk.by/wp-content/uploads/2026/09/avatarki-mfk-minsk-2627_20260911_194402_0000.png",
    "bio": "Игрок команды «Мини-футбол · МФК «Минск»» (Чемпионат Беларуси по мини-футболу)."
  },
  {
    "teamKey": "futsal",
    "teamLabel": "Мини-футбол · МФК «Минск»",
    "num": null,
    "name": "Александр Ольшевский",
    "pos": "Универсал",
    "role": "Старший тренер, Универсал",
    "photo": "https://fcminsk.by/wp-content/uploads/2026/09/olshevskij-aleksandr.png",
    "bio": "Игрок команды «Мини-футбол · МФК «Минск»» (Чемпионат Беларуси по мини-футболу)."
  },
  {
    "teamKey": "futsal",
    "teamLabel": "Мини-футбол · МФК «Минск»",
    "num": null,
    "name": "Павел Рубникович",
    "pos": "Универсал",
    "role": "Универсал",
    "photo": "https://fcminsk.by/wp-content/uploads/2026/09/rubnikovich-pavel.png",
    "bio": "Игрок команды «Мини-футбол · МФК «Минск»» (Чемпионат Беларуси по мини-футболу)."
  },
  {
    "teamKey": "futsal",
    "teamLabel": "Мини-футбол · МФК «Минск»",
    "num": null,
    "name": "Алексей Кашевский",
    "pos": "Универсал",
    "role": "Универсал",
    "photo": "https://fcminsk.by/wp-content/uploads/2026/09/kashevskij-aleksej.png",
    "bio": "Игрок команды «Мини-футбол · МФК «Минск»» (Чемпионат Беларуси по мини-футболу)."
  },
  {
    "teamKey": "futsal",
    "teamLabel": "Мини-футбол · МФК «Минск»",
    "num": null,
    "name": "Игорь Ковалевич",
    "pos": "Универсал",
    "role": "Универсал",
    "photo": "https://fcminsk.by/wp-content/uploads/2026/09/kovalevich-igor.png",
    "bio": "Игрок команды «Мини-футбол · МФК «Минск»» (Чемпионат Беларуси по мини-футболу)."
  },
  {
    "teamKey": "futsal",
    "teamLabel": "Мини-футбол · МФК «Минск»",
    "num": null,
    "name": "Егор Солтан",
    "pos": "Универсал",
    "role": "Универсал",
    "photo": "https://fcminsk.by/wp-content/uploads/2026/09/soltan-egor.png",
    "bio": "Игрок команды «Мини-футбол · МФК «Минск»» (Чемпионат Беларуси по мини-футболу)."
  },
  {
    "teamKey": "futsal",
    "teamLabel": "Мини-футбол · МФК «Минск»",
    "num": null,
    "name": "Макар Бобровский",
    "pos": "Универсал",
    "role": "Универсал",
    "photo": "https://fcminsk.by/wp-content/uploads/2026/09/bobrovsikj-makar.png",
    "bio": "Игрок команды «Мини-футбол · МФК «Минск»» (Чемпионат Беларуси по мини-футболу)."
  },
  {
    "teamKey": "futsal",
    "teamLabel": "Мини-футбол · МФК «Минск»",
    "num": null,
    "name": "Александр Баскаков",
    "pos": "Универсал",
    "role": "Универсал",
    "photo": "https://fcminsk.by/wp-content/uploads/2026/09/baskakov-aleksandr.png",
    "bio": "Игрок команды «Мини-футбол · МФК «Минск»» (Чемпионат Беларуси по мини-футболу)."
  },
  {
    "teamKey": "futsal",
    "teamLabel": "Мини-футбол · МФК «Минск»",
    "num": null,
    "name": "Руслан Лазюк",
    "pos": "Универсал",
    "role": "Универсал",
    "photo": "https://fcminsk.by/wp-content/uploads/2026/09/lazjuk-ruslan.png",
    "bio": "Игрок команды «Мини-футбол · МФК «Минск»» (Чемпионат Беларуси по мини-футболу)."
  },
  {
    "teamKey": "futsal",
    "teamLabel": "Мини-футбол · МФК «Минск»",
    "num": null,
    "name": "Олег Горбенко",
    "pos": "Универсал",
    "role": "Универсал",
    "photo": "https://fcminsk.by/wp-content/uploads/2026/09/gorbenko-oleg.png",
    "bio": "Игрок команды «Мини-футбол · МФК «Минск»» (Чемпионат Беларуси по мини-футболу)."
  },
  {
    "teamKey": "futsal",
    "teamLabel": "Мини-футбол · МФК «Минск»",
    "num": null,
    "name": "Никита Виршуло",
    "pos": "Универсал",
    "role": "Универсал",
    "photo": "https://fcminsk.by/wp-content/uploads/2026/09/virshulo-nikita.png",
    "bio": "Игрок команды «Мини-футбол · МФК «Минск»» (Чемпионат Беларуси по мини-футболу)."
  },
  {
    "teamKey": "futsal",
    "teamLabel": "Мини-футбол · МФК «Минск»",
    "num": null,
    "name": "Павел Раговик",
    "pos": "Универсал",
    "role": "Универсал",
    "photo": "https://fcminsk.by/wp-content/uploads/2026/09/ragovik-pavel.png",
    "bio": "Игрок команды «Мини-футбол · МФК «Минск»» (Чемпионат Беларуси по мини-футболу)."
  },
  {
    "teamKey": "futsal",
    "teamLabel": "Мини-футбол · МФК «Минск»",
    "num": null,
    "name": "Алексей Узновенко",
    "pos": "Универсал",
    "role": "Универсал",
    "photo": "https://fcminsk.by/wp-content/uploads/2026/09/uznovenko-aleksej.png",
    "bio": "Игрок команды «Мини-футбол · МФК «Минск»» (Чемпионат Беларуси по мини-футболу)."
  },
  {
    "teamKey": "futsal",
    "teamLabel": "Мини-футбол · МФК «Минск»",
    "num": null,
    "name": "Анатолий Кузнецов",
    "pos": "Универсал",
    "role": "Универсал",
    "photo": "https://fcminsk.by/wp-content/uploads/2026/09/kuznecov-anatolij.png",
    "bio": "Игрок команды «Мини-футбол · МФК «Минск»» (Чемпионат Беларуси по мини-футболу)."
  },
  {
    "teamKey": "futsal",
    "teamLabel": "Мини-футбол · МФК «Минск»",
    "num": null,
    "name": "Иван Рабцевич",
    "pos": "Универсал",
    "role": "Универсал",
    "photo": "https://fcminsk.by/wp-content/uploads/2026/09/rabcevich-ivan.png",
    "bio": "Игрок команды «Мини-футбол · МФК «Минск»» (Чемпионат Беларуси по мини-футболу)."
  },
  {
    "teamKey": "futsal",
    "teamLabel": "Мини-футбол · МФК «Минск»",
    "num": null,
    "name": "Егор Антонович",
    "pos": "Универсал",
    "role": "Универсал",
    "photo": "https://fcminsk.by/wp-content/uploads/2026/09/avatarki-minsk-2_20260925_182213_0000.png",
    "bio": "Игрок команды «Мини-футбол · МФК «Минск»» (Чемпионат Беларуси по мини-футболу)."
  }
];
    let activeTeamFilter = "all";
    let activePosFilter = "Все";

    const COACHES = [
      { name: "Артём Челядинский", role: "Главный тренер", country: "Беларусь", photo: "https://fcminsk.by/wp-content/uploads/1982/12/1-1.png", bio: "Возглавляет первую команду с 2024 года, делает ставку на смелый атакующий футбол и молодежь академии." },
      { name: "Виктор Сокол", role: "Тренер", country: "Беларусь", photo: "https://fcminsk.by/wp-content/uploads/1982/12/2-1.png", bio: "Курирует тактический разбор соперников и интеграцию игроков из дубля." },
      { name: "Юрий Лукашов", role: "Тренер", country: "Беларусь", photo: "https://fcminsk.by/wp-content/uploads/1991/02/lukashov-sajt.jpg", bio: "Опытный наставник, отвечающий за оборонительную структуру и стандартные положения." },
      { name: "Дмитрий Корзун", role: "Тренер по физподготовке", country: "Беларусь", photo: "https://fcminsk.by/wp-content/uploads/1981/06/3_20250326_190843_0002.png", bio: "Отвечает за функциональную готовность, скорость и восстановление игроков." },
      { name: "Дмитрий Осипенко", role: "Тренер", country: "Беларусь", photo: "https://fcminsk.by/wp-content/uploads/1982/12/dmitrij-osipenko.png", bio: "Работает с группой атаки и индивидуальной подготовкой форвардов." },
      { name: "Сергей Федорович", role: "Начальник команды", country: "Беларусь", photo: "https://fcminsk.by/wp-content/uploads/1982/12/3.png", bio: "Организационное и регламентное сопровождение первой команды." }
    ];

    const DIRECTORS = [
      { name: "Сергей Васильевич Лущик", role: "Председатель клуба", country: "Беларусь", photo: "https://fcminsk.by/wp-content/uploads/2024/04/1000531435.png", bio: "Руководит стратегическим развитием ФК «Минск» и клубной инфраструктурой." },
      { name: "Андрей Александрович Разин", role: "Заместитель председателя по основной деятельности", country: "Беларусь", photo: "https://fcminsk.by/wp-content/uploads/2025/01/20250120_140111_0000.png", bio: "Курирует спортивную вертикаль мужской, женской и юношеских команд." },
      { name: "Александр Антонович Якимов", role: "Заместитель председателя по идеологической работе и безопасности", country: "Беларусь", photo: "https://fcminsk.by/wp-content/uploads/2024/04/3_20240422_130502_0002.png", bio: "Отвечает за безопасность на матчах и работу с болельщиками." },
      { name: "Александр Валентинович Краковский", role: "Заместитель председателя по АХД", country: "Беларусь", photo: "https://fcminsk.by/wp-content/uploads/2026/04/rukovodstvo-fk-minsk-_20260414_164116_0000.png", bio: "Курирует спортивные сооружения и тренировочные поля клуба." },
      { name: "Ольга Владимировна Купченя", role: "Директор СДЮШОР", country: "Беларусь", photo: "https://fcminsk.by/wp-content/uploads/2025/06/20250617_153227_0000.jpg", bio: "Руководит крупнейшей детско-юношеской футбольной школой Беларуси." },
      { name: "Александр Александрович Томин", role: "Пресс-секретарь", country: "Беларусь", photo: "https://fcminsk.by/wp-content/uploads/2024/04/tomin.png", bio: "Информационная политика, медиаслужба и архив ФК «Минск»." }
    ];

    const HISTORY = [
      { year: "1954", title: "Истоки: футбольная школа «Смена»", photo: "https://fcminsk.by/wp-content/uploads/2020/06/malofeev.jpg", text: "Основание в Минске легендарной детско-юношеской школы «Смена», ставшей фундаментом будущего ФК «Минск»." },
      { year: "2006", title: "Официальное основание ФК «Минск»", photo: "https://fcminsk.by/wp-content/uploads/2020/06/smena.png", text: "На базе «Смены» образован городской клуб. Победа в Первой лиге в 2006 и 2008 годах и выход в Высшую лигу." },
      { year: "2010", title: "Бронзовые медали Высшей лиги", photo: "https://fcminsk.by/wp-content/uploads/2020/06/2010.jpg", text: "Исторический успех — третье место в чемпионате Беларуси и первый выход в Лигу Европы УЕФА." },
      { year: "2013", title: "Победа в Кубке Беларуси и плей-офф Лиги Европы", photo: "https://fcminsk.by/wp-content/uploads/2020/06/kubok-belarusi-1.jpg", text: "Триумф в финале Кубка Беларуси против минского «Динамо» и яркое выступление в еврокубках." },
      { year: "2015–2026", title: "Стадион на Маяковского и новая глава", photo: "https://fcminsk.by/wp-content/uploads/2020/06/fk-minsk.jpg", text: "Открытие собственной арены на 3 000 зрителей, золотые медали женской команды и развитие воспитанников академии." }
    ];

    function getDefaultPhotos() {
      return [
        {
          id: 1,
          title: "Стадион ФК «Минск» на Маяковского",
          caption: "Фирменные красно-синие трибуны «МІНСК» и домашнее поле «горожан».",
          category: "Стадион",
          url: "https://upload.wikimedia.org/wikipedia/commons/9/98/%D0%A1%D1%82%D0%B0%D0%B4%D0%B8%D0%BE%D0%BD_%D0%A4%D0%9A_%D0%9C%D0%B8%D0%BD%D1%81%D0%BA.jpg"
        },
        {
          id: 2,
          title: "Панорама спортивного комплекса ФК «Минск»",
          caption: "Вид с высоты на главный стадион, тренировочные поля и здание клуба.",
          category: "Стадион",
          url: "https://fcminsk.by/wp-content/uploads/2020/06/fk-minsk.jpg"
        },
        {
          id: 3,
          title: "Столичное дерби в Высшей лиге",
          caption: "Боевой матч «горожан» в чемпионате Беларуси.",
          category: "Матчи",
          url: "https://fcminsk.by/wp-content/uploads/2026/11/dmn-mn.jpg"
        },
        {
          id: 4,
          title: "Победа в Кубке Беларуси 2013",
          caption: "Исторический триумф ФК «Минск» в финале Кубка страны.",
          category: "Трофеи",
          url: "https://fcminsk.by/wp-content/uploads/2020/06/kubok-belarusi-1.jpg"
        }
      ];
    }

    function loadPhotos() {
      try {
        const saved = localStorage.getItem(STORAGE_KEY);
        return saved ? JSON.parse(saved) : getDefaultPhotos();
      } catch {
        return getDefaultPhotos();
      }
    }

    function savePhotos(list) {
      localStorage.setItem(STORAGE_KEY, JSON.stringify(list));
    }

    function renderSquad() {
      const grid = document.getElementById("squadGrid");
      const list = PLAYERS.filter(p => (activeTeamFilter === "all" || p.teamKey === activeTeamFilter) && (activePosFilter === "Все" || p.pos === activePosFilter));
      grid.innerHTML = list.map(p => `
        <article class="card">
          <div class="portrait-wrap">
            <img src="${p.photo}" alt="${p.name}" loading="lazy" />
            ${p.num ? `<div class="jersey-badge">${p.num}</div>` : ""}
          </div>
          <div class="card-body">
            <div class="badge">${p.teamLabel} · ${p.role}</div>
            <h3>${p.name}</h3>
            <p style="font-size:13px;color:var(--muted);">${p.bio}</p>
          </div>
        </article>
      `).join("");
    }

    function filterTeam(team, btn) {
      activeTeamFilter = team;
      document.querySelectorAll("#teamFilters .pill").forEach(b => b.classList.remove("active"));
      btn.classList.add("active");
      renderSquad();
    }

    function filterSquad(pos, btn) {
      activePosFilter = pos;
      document.querySelectorAll("#squadFilters .pill").forEach(b => b.classList.remove("active"));
      btn.classList.add("active");
      renderSquad();
    }

    function renderStaff() {
      document.getElementById("coachesGrid").innerHTML = COACHES.map(c => `
        <article class="card">
          <div class="portrait-wrap">
            <img src="${c.photo}" alt="${c.name}" />
          </div>
          <div class="card-body">
            <div class="badge">${c.role}</div>
            <h3>${c.name}</h3>
            <div class="meta">Гражданство: ${c.country}</div>
            <p style="font-size:13px;color:var(--muted);">${c.bio}</p>
          </div>
        </article>
      `).join("");

      document.getElementById("boardGrid").innerHTML = DIRECTORS.map(d => `
        <article class="card">
          <div class="portrait-wrap">
            <img src="${d.photo}" alt="${d.name}" />
          </div>
          <div class="card-body">
            <div class="badge">${d.role}</div>
            <h3>${d.name}</h3>
            <div class="meta">Гражданство: ${d.country}</div>
            <p style="font-size:13px;color:var(--muted);">${d.bio}</p>
          </div>
        </article>
      `).join("");

      document.getElementById("historyTimeline").innerHTML = HISTORY.map(h => `
        <article class="era">
          <img src="${h.photo}" alt="${h.title}" />
          <div class="era-body">
            <div class="era-year">${h.year}</div>
            <h3>${h.title}</h3>
            <p style="color:var(--muted);font-size:14px;">${h.text}</p>
          </div>
        </article>
      `).join("");
    }

    function renderGallery() {
      const photos = loadPhotos();
      const grid = document.getElementById("galleryGrid");
      grid.innerHTML = photos.map(ph => `
        <article class="photo-card">
          ${isCreator ? `<button class="btn-del" onclick="deletePhoto(${ph.id})">Удалить</button>` : ""}
          <img src="${ph.url}" alt="${ph.title}" />
          <div class="photo-info">
            <div class="badge">${ph.category}</div>
            <h4>${ph.title}</h4>
            <p>${ph.caption || ""}</p>
          </div>
        </article>
      `).join("");
    }

    function updateCreatorUI() {
      const panel = document.getElementById("creatorPanel");
      const btn = document.getElementById("creatorToggleBtn");
      if (isCreator) {
        panel.classList.add("open");
        btn.classList.add("active");
        btn.textContent = "Создатель: Вход выполнен";
      } else {
        panel.classList.remove("open");
        btn.classList.remove("active");
        btn.textContent = "Ключ создателя";
      }
      renderGallery();
    }

    function openKeyModal() {
      if (isCreator) {
        document.getElementById("gallery").scrollIntoView({ behavior: "smooth" });
        return;
      }
      document.getElementById("keyError").textContent = "";
      document.getElementById("accessKeyInput").value = "";
      document.getElementById("keyModal").classList.add("open");
    }

    function closeKeyModal() {
      document.getElementById("keyModal").classList.remove("open");
    }

    function verifyKey() {
      const val = document.getElementById("accessKeyInput").value.trim();
      if (val === CREATOR_ACCESS_KEY) {
        isCreator = true;
        sessionStorage.setItem("fcminsk_creator_ok", "true");
        closeKeyModal();
        updateCreatorUI();
        document.getElementById("gallery").scrollIntoView({ behavior: "smooth" });
      } else {
        document.getElementById("keyError").textContent = "Неверный ключ доступа создателя.";
      }
    }

    function logoutCreator() {
      isCreator = false;
      sessionStorage.removeItem("fcminsk_creator_ok");
      updateCreatorUI();
    }

    function addPhoto() {
      if (!isCreator) return;
      const title = document.getElementById("photoTitle").value.trim();
      const caption = document.getElementById("photoCaption").value.trim();
      const category = document.getElementById("photoCategory").value;
      const fileInput = document.getElementById("photoFile");
      const urlInput = document.getElementById("photoUrl").value.trim();

      if (!title) {
        alert("Введите название фотографии.");
        return;
      }

      const saveItem = (imageDataUrl) => {
        const photos = loadPhotos();
        photos.unshift({ id: Date.now(), title, caption, category, url: imageDataUrl });
        savePhotos(photos);
        document.getElementById("photoTitle").value = "";
        document.getElementById("photoCaption").value = "";
        document.getElementById("photoFile").value = "";
        document.getElementById("photoUrl").value = "";
        renderGallery();
      };

      if (fileInput.files && fileInput.files[0]) {
        const reader = new FileReader();
        reader.onload = (e) => saveItem(e.target.result);
        reader.readAsDataURL(fileInput.files[0]);
      } else if (urlInput) {
        saveItem(urlInput);
      } else {
        alert("Выберите файл фотографии с компьютера или вставьте ссылку на изображение.");
      }
    }

    function deletePhoto(id) {
      if (!isCreator) return;
      const photos = loadPhotos().filter(p => p.id !== id);
      savePhotos(photos);
      renderGallery();
    }

    let newsPage = 1;
    let newsItems = [];

    async function fetchWpNews(page = 1) {
      try {
        const res = await fetch(`https://fcminsk.by/wp-json/wp/v2/posts?per_page=12&page=${page}&_embed`);
        if (!res.ok) return;
        const posts = await res.json();
        const mapped = posts.map(p => ({
          title: (p.title?.rendered || "").replace(/<[^>]+>/g, ""),
          excerpt: (p.excerpt?.rendered || "").replace(/<[^>]+>/g, "").slice(0, 140),
          date: new Date(p.date).toLocaleDateString("ru-RU"),
          link: p.link,
          img: p._embedded?.["wp:featuredmedia"]?.[0]?.source_url || "https://fcminsk.by/wp-content/uploads/2026/11/dmn-mn.jpg"
        }));
        newsItems = page === 1 ? mapped : [...newsItems, ...mapped];
        document.getElementById("liveNewsGrid").innerHTML = newsItems.map(n => `
          <article class="photo-card">
            <a href="${n.link}" target="_blank" rel="noopener"><img src="${n.img}" alt="${n.title}" /></a>
            <div class="photo-info">
              <div class="badge">${n.date}</div>
              <h4><a href="${n.link}" target="_blank" rel="noopener" style="color:inherit;text-decoration:none;">${n.title}</a></h4>
              <p>${n.excerpt}...</p>
            </div>
          </article>
        `).join("");
      } catch {
        document.getElementById("liveNewsGrid").innerHTML = `<p style="color:var(--muted);">Смотрите все свежие новости на <a href="https://fcminsk.by/news/" target="_blank">fcminsk.by/news</a>.</p>`;
      }
    }

    function loadMoreNews() {
      newsPage += 1;
      fetchWpNews(newsPage);
    }

    function showAcademyTab(tab, btn) {
      document.querySelectorAll("#academyTabs .pill").forEach(b => b.classList.remove("active"));
      if (btn) btn.classList.add("active");
      const box = document.getElementById("academyContent");
      if (tab === "selection") {
        box.innerHTML = `<div class="grid-3">
          <article class="card"><div class="card-body"><div class="badge">Футбол (мальчики) · 2020–2021 гг.р.</div><h3>пр-т Победителей, 22</h3><p class="meta">Зернятко М.В.: +375 29 858 58 94<br>Селедевский А.В.: +375 29 188 78 35<br>Струк А.И.: +375 29 632 82 89</p></div></article>
          <article class="card"><div class="card-body"><div class="badge">Футбол (мальчики) · 2020–2021 гг.р.</div><h3>ул. Маяковского, 127/3</h3><p class="meta">Бурш Е.Е.: +375 29 761 88 81<br>Зиборов С.А.: +375 44 702 60 34<br>Комоско А.Н.: +375 44 741 15 57</p></div></article>
          <article class="card"><div class="card-body"><div class="badge">Футбол (девочки) · 2016–2020 гг.р.</div><h3>Маяковского / Космонавтов</h3><p class="meta">Лученок М.А. (2016–2019): +375 29 159 92 12<br>Вышедко Я.А. (2018–2020): +375 29 763 11 95<br>Бейсбол: Шарпило Н.Н. +375 29 290 93 10</p></div></article>
        </div>`;
      } else if (tab === "coaches") {
        box.innerHTML = `<div class="card"><div class="card-body"><div class="badge">Официальный справочник</div><h3>Тренеры по возрастам (2007–2020 гг.р.)</h3><p style="font-size:14px;color:var(--muted);">Асадовский М.В. (вратари 2011–2012, +375 29 678-32-09), Булыко Е.Е. (2013–2014, +375 29 333-44-38), Вергеенко А.М. (2008, +375 29 733-18-01), Гамолко И.А. (2014, +375 44 767-98-75), Данейко Л.И. (2013/2019, +375 44 754-31-25), Давидович А.И. (2010/2014, +375 29 665-46-25) и другие.</p><a class="btn-key" style="display:inline-block;margin-top:14px;text-decoration:none;" href="https://fcminsk.by/trenery/" target="_blank">Полный список на fcminsk.by</a></div></div>`;
      } else if (tab === "sdyushor") {
        box.innerHTML = `<div class="grid-4">
          <article class="card"><div class="portrait-wrap"><img src="https://fcminsk.by/wp-content/uploads/2025/10/1m5a9627.jpg" alt="Яна Вышедко"/></div><div class="card-body"><div class="badge">Тренер СДЮШОР</div><h3>Яна Вышедко</h3></div></article>
          <article class="card"><div class="portrait-wrap"><img src="https://fcminsk.by/wp-content/uploads/2025/10/1m5a9687.jpg" alt="Татьяна Карпова"/></div><div class="card-body"><div class="badge">Тренер СДЮШОР</div><h3>Татьяна Карпова</h3></div></article>
          <article class="card"><div class="portrait-wrap"><img src="https://fcminsk.by/wp-content/uploads/2025/10/1m5a9748.jpg" alt="Алексей Вергеенко"/></div><div class="card-body"><div class="badge">Тренер СДЮШОР</div><h3>Алексей Вергеенко</h3></div></article>
          <article class="card"><div class="portrait-wrap"><img src="https://fcminsk.by/wp-content/uploads/2025/10/1m5a9754.jpg" alt="Дмитрий Башкевич"/></div><div class="card-body"><div class="badge">Тренер вратарей</div><h3>Дмитрий Башкевич</h3></div></article>
        </div>`;
      } else {
        box.innerHTML = `<div class="grid-3">
          <article class="card"><div class="card-body"><div class="badge">PDF</div><h3>Распорядок дня и режим</h3><a href="https://fcminsk.by/wp-content/uploads/2025/06/rasporjadok-dnja.pdf" target="_blank" style="color:var(--red);font-weight:700;font-size:13px;">Открыть документ →</a></div></article>
          <article class="card"><div class="card-body"><div class="badge">PDF</div><h3>Положение и план работы</h3><a href="https://fcminsk.by/wp-content/uploads/2025/06/polozhenie-o-lagere.pdf" target="_blank" style="color:var(--red);font-weight:700;font-size:13px;">Открыть документ →</a></div></article>
          <article class="card"><div class="card-body"><div class="badge">PDF / DOCX</div><h3>График тренировок и контакты</h3><a href="https://fcminsk.by/wp-content/uploads/2025/06/grafik-trenirovok.pdf" target="_blank" style="color:var(--red);font-weight:700;font-size:13px;">Открыть документ →</a></div></article>
        </div>`;
      }
    }

    const APPEALS_KEY = "fcminsk_fan_appeals_v1";
    function loadAppeals() {
      try {
        const s = localStorage.getItem(APPEALS_KEY);
        return s ? JSON.parse(s) : [
          { id: 1, lastName: "Ковалёв", firstName: "Алексей", patronymic: "Сергеевич", phone: "+375 (**) ***-**-90", message: "Желаем «красно-синим» ярких побед и борьбы за медали Высшей лиги!", date: "Сегодня" }
        ];
      } catch { return []; }
    }
    function renderAppeals() {
      const list = loadAppeals();
      document.getElementById("fanAppealsList").innerHTML = list.map(a => `
        <article class="card" style="padding:20px;">
          <div class="badge">${a.date}</div>
          <h4 style="color:var(--blue);font-size:16px;margin-bottom:6px;">${a.lastName} ${a.firstName} ${a.patronymic}</h4>
          <p style="font-size:14px;color:var(--muted);">${a.message}</p>
        </article>
      `).join("");
    }
    function submitFanAppeal() {
      const lastName = document.getElementById("fanLastName").value.trim();
      const firstName = document.getElementById("fanFirstName").value.trim();
      const patronymic = document.getElementById("fanPatronymic").value.trim();
      const phone = document.getElementById("fanPhone").value.trim();
      const message = document.getElementById("fanMessage").value.trim();
      if (!lastName || !firstName || !patronymic || !phone || !message) {
        alert("Заполните Фамилию, Имя, Отчество, номер телефона и текст обращения.");
        return;
      }
      const list = loadAppeals();
      list.unshift({ id: Date.now(), lastName, firstName, patronymic, phone, message, date: new Date().toLocaleDateString("ru-RU") });
      localStorage.setItem(APPEALS_KEY, JSON.stringify(list));
      document.getElementById("fanLastName").value = "";
      document.getElementById("fanFirstName").value = "";
      document.getElementById("fanPatronymic").value = "";
      document.getElementById("fanPhone").value = "";
      document.getElementById("fanMessage").value = "";
      renderAppeals();
    }

    renderSquad();
    renderStaff();
    updateCreatorUI();
    fetchWpNews(1);
    showAcademyTab("selection");
    renderAppeals();
  </script>
</body>
</html>
