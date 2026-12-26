# tem-mosk.github.io
<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Чай · искусство вкуса</title>
  <!-- Плавные шрифты и минималистичная иконка (необязательно) -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:opsz,wght@14..32,300..700&display=swap" rel="stylesheet">
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    body {
      font-family: 'Inter', system-ui, -apple-system, sans-serif;
      background: #fefcf5;  /* тёплый кремовый фон */
      color: #2d2a24;
      line-height: 1.5;
      scroll-behavior: smooth;
    }

    .container {
      max-width: 1200px;
      margin: 0 auto;
      padding: 0 24px;
    }

    /* ——— шапка ——— */
    header {
      padding: 28px 0 12px;
      border-bottom: 1px solid rgba(163, 142, 108, 0.15);
    }

    .header-flex {
      display: flex;
      align-items: center;
      justify-content: space-between;
      flex-wrap: wrap;
      gap: 16px;
    }

    .logo {
      display: flex;
      align-items: center;
      gap: 8px;
      font-size: 1.8rem;
      font-weight: 600;
      letter-spacing: -0.02em;
      color: #3b5e3b; /* глубокий зелёный */
    }

    .logo-icon {
      font-size: 2rem;
      line-height: 1;
    }

    nav {
      display: flex;
      gap: 28px;
      font-weight: 400;
    }

    nav a {
      text-decoration: none;
      color: #4d463c;
      font-size: 1.05rem;
      padding-bottom: 4px;
      border-bottom: 2px solid transparent;
      transition: border-color 0.2s, color 0.2s;
    }

    nav a:hover {
      color: #2f5e2f;
      border-bottom-color: #b7a17c;
    }

    /* ——— герой ——— */
    .hero {
      padding: 72px 0 80px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      flex-wrap: wrap;
      gap: 40px;
    }

    .hero-content {
      flex: 1 1 380px;
    }

    .hero-content h1 {
      font-size: clamp(2.8rem, 7vw, 4.8rem);
      font-weight: 700;
      line-height: 1.1;
      letter-spacing: -0.02em;
      color: #2f3e2c;
      margin-bottom: 20px;
    }

    .hero-highlight {
      color: #9b7e5c;
      border-bottom: 4px solid #dccfbd;
      display: inline-block;
    }

    .hero-content p {
      font-size: 1.25rem;
      color: #5c5346;
      max-width: 500px;
      margin-bottom: 32px;
      font-weight: 300;
    }

    .hero-btn {
      display: inline-block;
      background: #3b5e3b;
      color: white;
      text-decoration: none;
      padding: 14px 36px;
      border-radius: 60px;
      font-weight: 500;
      font-size: 1.1rem;
      letter-spacing: 0.01em;
      transition: background 0.2s, transform 0.1s;
      box-shadow: 0 6px 14px rgba(59, 94, 59, 0.15);
      border: none;
      cursor: pointer;
    }

    .hero-btn:hover {
      background: #2b472b;
      transform: scale(1.02);
    }

    .hero-visual {
      flex: 1 1 300px;
      background: #e6dfd1;
      border-radius: 64% 36% 56% 44% / 44% 48% 52% 56%;
      padding: 24px;
      min-height: 320px;
      display: flex;
      align-items: center;
      justify-content: center;
      box-shadow: 20px 25px 30px -12px rgba(89, 71, 47, 0.2);
      background-image: radial-gradient(circle at 30% 40%, #f3efe7, #d9cfbd);
    }

    .tea-emoji-big {
      font-size: 11rem;
      line-height: 1;
      filter: drop-shadow(2px 10px 12px rgba(0,0,0,0.1));
      transform: rotate(4deg);
    }

    /* ——— секция с коллекцией ——— */
    .section-title {
      font-size: 2.4rem;
      font-weight: 600;
      letter-spacing: -0.01em;
      color: #2f3e2c;
      margin-bottom: 48px;
      position: relative;
      display: inline-block;
    }

    .section-title::after {
      content: '';
      position: absolute;
      bottom: -10px;
      left: 0;
      width: 70px;
      height: 4px;
      background: #b7a17c;
      border-radius: 4px;
    }

    .tea-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
      gap: 30px;
      margin-bottom: 80px;
    }

    .tea-card {
      background: white;
      border-radius: 32px;
      padding: 32px 24px 28px;
      box-shadow: 0 15px 30px -12px rgba(0, 0, 0, 0.05);
      transition: all 0.25s ease;
      border: 1px solid #f0e9de;
      text-align: center;
    }

    .tea-card:hover {
      transform: translateY(-8px);
      box-shadow: 0 25px 35px -14px rgba(79, 63, 42, 0.15);
      border-color: #dacfbd;
    }

    .tea-icon {
      font-size: 3.8rem;
      margin-bottom: 16px;
      line-height: 1;
    }

    .tea-card h3 {
      font-size: 1.6rem;
      font-weight: 600;
      color: #3b5e3b;
      margin-bottom: 12px;
    }

    .tea-card p {
      color: #6a5f51;
      font-weight: 300;
      font-size: 1rem;
      margin-bottom: 20px;
    }

    .tea-tag {
      display: inline-block;
      background: #f2ede4;
      color: #6a5f51;
      padding: 6px 18px;
      border-radius: 40px;
      font-size: 0.85rem;
      font-weight: 500;
      letter-spacing: 0.3px;
      border: 1px solid #e2d8c8;
    }

    /* ——— блок "почему чай" ——— */
    .features {
      display: flex;
      flex-wrap: wrap;
      gap: 24px;
      justify-content: center;
      margin-bottom: 100px;
    }

    .feature-item {
      background: #faf7f0;
      padding: 28px 30px;
      border-radius: 40px;
      flex: 1 1 200px;
      max-width: 260px;
      text-align: center;
      border: 1px solid #e7dfd1;
      transition: background 0.2s;
    }

    .feature-item:hover {
      background: #f6f1e7;
    }

    .feature-number {
      font-size: 2.8rem;
      font-weight: 700;
      color: #b7a17c;
      margin-bottom: 8px;
    }

    .feature-item p {
      font-weight: 400;
      color: #3d352b;
    }

    /* ——— цитата / вдохновение ——— */
    .quote-section {
      background: #eae3d7;
      border-radius: 80px 20px 80px 20px;
      padding: 64px 40px;
      margin-bottom: 100px;
      text-align: center;
      position: relative;
      overflow: hidden;
    }

    .quote-section::before {
      content: '❝';
      font-size: 12rem;
      position: absolute;
      left: 20px;
      top: -20px;
      color: rgba(255, 255, 255, 0.5);
      font-family: serif;
      line-height: 1;
      pointer-events: none;
    }

    .quote-text {
      font-size: clamp(1.4rem, 3vw, 2rem);
      font-weight: 400;
      font-style: italic;
      color: #2f3e2c;
      max-width: 750px;
      margin: 0 auto 24px;
      position: relative;
      z-index: 1;
      line-height: 1.4;
    }

    .quote-author {
      font-size: 1.1rem;
      color: #6d5f4f;
      letter-spacing: 1px;
      font-weight: 300;
      position: relative;
      z-index: 1;
    }

    /* ——— подвал ——— */
    footer {
      padding: 40px 0 36px;
      border-top: 1px solid #e2d9cc;
      display: flex;
      justify-content: space-between;
      flex-wrap: wrap;
      gap: 24px;
      align-items: center;
      color: #7a6e5e;
      font-weight: 300;
    }

    .footer-links {
      display: flex;
      gap: 28px;
    }

    .footer-links a {
      text-decoration: none;
      color: #7a6e5e;
      transition: color 0.2s;
      font-size: 0.95rem;
    }

    .footer-links a:hover {
      color: #3b5e3b;
    }

    /* ——— адаптив ——— */
    @media (max-width: 700px) {
      header {
        padding: 20px 0 8px;
      }

      .header-flex {
        flex-direction: column;
        align-items: flex-start;
      }

      nav {
        gap: 20px;
        flex-wrap: wrap;
      }

      .hero {
        padding: 48px 0 56px;
      }

      .hero-visual {
        min-height: 240px;
      }

      .tea-emoji-big {
        font-size: 7rem;
      }

      .section-title {
        font-size: 2rem;
        margin-bottom: 36px;
      }

      .quote-section {
        padding: 44px 24px;
        border-radius: 40px 12px 40px 12px;
      }

      footer {
        flex-direction: column;
        align-items: flex-start;
      }
    }
  </style>
</head>
<body>
  <header>
    <div class="container header-flex">
      <div class="logo">
        <span class="logo-icon">🍃</span>
        <span>Чай·Дом</span>
      </div>
      <nav>
        <a href="#">Главная</a>
        <a href="#">Сорта</a>
        <a href="#">История</a>
        <a href="#">Контакты</a>
      </nav>
    </div>
  </header>

  <main>
    <div class="container">
      <!-- Герой -->
      <section class="hero">
        <div class="hero-content">
          <h1>
            <span class="hero-highlight">Чай</span> —<br>
            искусство<br>
            замедления
          </h1>
          <p>Откройте для себя мир чая: от классического чёрного до изысканных улунов. Каждая чашка — это история, традиция и гармония.</p>
          <a href="#" class="hero-btn">Выбрать чай →</a>
        </div>
        <div class="hero-visual">
          <div class="tea-emoji-big">🫖</div>
        </div>
      </section>

      <!-- Коллекция чая -->
      <h2 class="section-title">Наши коллекции</h2>
      <div class="tea-grid">
        <div class="tea-card">
          <div class="tea-icon">🍂</div>
          <h3>Чёрный</h3>
          <p>Насыщенный, терпкий, с нотами солода и мёда. Идеален с молоком.</p>
          <span class="tea-tag">Ассам · Цейлон</span>
        </div>
        <div class="tea-card">
          <div class="tea-icon">🌿</div>
          <h3>Зелёный</h3>
          <p>Свежий, травянистый, богат антиоксидантами. Лёгкость в каждой чашке.</p>
          <span class="tea-tag">Сенча · Лунцзин</span>
        </div>
        <div class="tea-card">
          <div class="tea-icon">🌸</div>
          <h3>Улун</h3>
          <p>Цветочный, сливочный, с долгим послевкусием. Между зелёным и красным.</p>
          <span class="tea-tag">Те Гуань Инь · Да Хун Пао</span>
        </div>
        <div class="tea-card">
          <div class="tea-icon">🍃</div>
          <h3>Белый</h3>
          <p>Деликатный, нежный, с тонким ароматом. Самый «тихий» из всех чаёв.</p>
          <span class="tea-tag">Бай Му Дань · Шоу Мэй</span>
        </div>
      </div>

      <!-- Преимущества -->
      <div class="features">
        <div class="feature-item">
          <div class="feature-number">5</div>
          <p>минут — и идеальный настой готов</p>
        </div>
        <div class="feature-item">
          <div class="feature-number">100%</div>
          <p>натуральные листья без добавок</p>
        </div>
        <div class="feature-item">
          <div class="feature-number">∞</div>
          <p>моментов уюта с каждой чашкой</p>
        </div>
      </div>

      <!-- Цитата -->
      <section class="quote-section">
        <div class="quote-text">«Чай — это не просто напиток. Это способ сказать миру: “Я никуда не спешу”»</div>
        <div class="quote-author">— восточная мудрость</div>
      </section>
    </div>
  </main>

  <footer>
    <div class="container">
      <div style="display: flex; flex-wrap: wrap; justify-content: space-between; align-items: center; width: 100%; gap: 20px;">
        <div>© 2025 Чай·Дом — вкус, проверенный временем</div>
        <div class="footer-links">
          <a href="#">О нас</a>
          <a href="#">Доставка</a>
          <a href="#">Вопросы</a>
        </div>
      </div>
    </div>
  </footer>
</body>
</html>
