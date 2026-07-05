# Free6
<!DOCTYPE html>
<html lang="en" dir="ltr">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>FREE6 | GTA 6 PlayStation Accounts</title>
  <style>
    :root {
      --bg: #050509;
      --card: rgba(12, 9, 22, .74);
      --purple: #b000ff;
      --pink: #ff38f8;
      --violet: #7226ff;
      --white: #ffffff;
      --muted: #c9b9d8;
      --green: #25d366;
      --gold: #ffc233;
    }

    * { box-sizing: border-box; }

    html { scroll-behavior: smooth; }

    body {
      margin: 0;
      min-height: 100vh;
      font-family: Arial, Helvetica, sans-serif;
      color: var(--white);
      background: var(--bg);
      overflow-x: hidden;
    }

    .video-bg {
      position: fixed;
      inset: 0;
      z-index: -3;
      background:
        linear-gradient(90deg, rgba(0,0,0,.84), rgba(15,0,32,.48), rgba(0,0,0,.65)),
        url("https://images.unsplash.com/photo-1519608487953-e999c86e7455?auto=format&fit=crop&w=1800&q=80");
      background-size: cover;
      background-position: center;
      filter: saturate(1.45) contrast(1.18);
      transform: scale(1.04);
      animation: cityMove 18s ease-in-out infinite alternate;
    }

    .video-bg::after {
      content: "";
      position: absolute;
      inset: 0;
      background:
        radial-gradient(circle at 72% 30%, rgba(255,56,248,.24), transparent 32%),
        radial-gradient(circle at 18% 22%, rgba(114,38,255,.28), transparent 28%),
        linear-gradient(180deg, transparent, rgba(0,0,0,.9));
      animation: glowPulse 3.5s ease-in-out infinite alternate;
    }

    .scanlines {
      position: fixed;
      inset: 0;
      z-index: -2;
      pointer-events: none;
      background: repeating-linear-gradient(
        to bottom,
        rgba(255,255,255,.035),
        rgba(255,255,255,.035) 1px,
        transparent 1px,
        transparent 5px
      );
      opacity: .18;
    }

    @keyframes cityMove {
      from { transform: scale(1.04) translateY(0); }
      to { transform: scale(1.09) translateY(-18px); }
    }

    @keyframes glowPulse {
      from { opacity: .72; }
      to { opacity: 1; }
    }

    @keyframes neonFlicker {
      0%, 100% { text-shadow: 0 0 8px var(--pink), 0 0 20px var(--purple), 0 0 42px var(--purple); }
      40% { text-shadow: 0 0 4px var(--pink), 0 0 12px var(--purple), 0 0 28px var(--purple); }
      43% { text-shadow: none; }
      46% { text-shadow: 0 0 12px var(--pink), 0 0 28px var(--purple), 0 0 56px var(--purple); }
    }

    @keyframes float {
      from { transform: translateY(0); }
      to { transform: translateY(-12px); }
    }

    header {
      position: sticky;
      top: 0;
      z-index: 10;
      backdrop-filter: blur(16px);
      background: rgba(3, 2, 8, .72);
      border-bottom: 1px solid rgba(176,0,255,.35);
      box-shadow: 0 0 28px rgba(176,0,255,.25);
    }

    .nav {
      max-width: 1180px;
      margin: auto;
      padding: 18px 22px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 18px;
    }

    .logo {
      font-size: clamp(38px, 7vw, 72px);
      font-weight: 900;
      letter-spacing: -3px;
      font-style: italic;
      color: #fff;
      animation: neonFlicker 4s infinite;
      line-height: .85;
    }

    .lang-box {
      display: flex;
      gap: 10px;
      flex-wrap: wrap;
      justify-content: center;
    }

    .lang-box button,
    .wa-top,
    .btn {
      border: 1px solid rgba(255,255,255,.25);
      color: #fff;
      background: rgba(16, 12, 30, .7);
      border-radius: 12px;
      padding: 12px 18px;
      cursor: pointer;
      transition: .25s;
      font-weight: 700;
      text-decoration: none;
      box-shadow: inset 0 0 12px rgba(176,0,255,.14);
    }

    .lang-box button.active,
    .lang-box button:hover,
    .wa-top:hover,
    .btn:hover {
      border-color: var(--pink);
      background: linear-gradient(135deg, rgba(176,0,255,.7), rgba(255,56,248,.35));
      box-shadow: 0 0 18px rgba(255,56,248,.55), inset 0 0 18px rgba(255,255,255,.12);
      transform: translateY(-2px);
    }

    .wa-top {
      border-color: rgba(37,211,102,.65);
      display: flex;
      align-items: center;
      gap: 10px;
    }

    main {
      max-width: 1180px;
      margin: auto;
      padding: 72px 22px 40px;
    }

    .hero {
      min-height: 620px;
      display: grid;
      grid-template-columns: 1fr .9fr;
      gap: 34px;
      align-items: center;
    }

    .tag {
      color: #ff6cff;
      font-weight: 800;
      letter-spacing: 2px;
      text-transform: uppercase;
      margin-bottom: 16px;
    }

    h1 {
      font-size: clamp(44px, 8vw, 96px);
      line-height: .9;
      margin: 0 0 22px;
      text-transform: uppercase;
      text-shadow: 0 0 20px rgba(176,0,255,.75);
    }

    h1 span, .accent {
      color: #ff55ff;
      text-shadow: 0 0 14px rgba(255,56,248,.9);
    }

    .desc {
      max-width: 620px;
      font-size: 18px;
      line-height: 1.7;
      color: #f4eafb;
      white-space: pre-line;
    }

    .badges {
      display: flex;
      flex-wrap: wrap;
      gap: 14px;
      margin: 28px 0;
    }

    .badge {
      padding: 14px 16px;
      border: 1px solid rgba(255,56,248,.45);
      border-radius: 14px;
      background: rgba(7,5,13,.65);
      box-shadow: 0 0 18px rgba(176,0,255,.24);
      font-weight: 800;
    }

    .hero-art {
      min-height: 440px;
      border: 1px solid rgba(255,56,248,.45);
      border-radius: 28px;
      background:
        linear-gradient(180deg, rgba(0,0,0,.1), rgba(0,0,0,.8)),
        url("https://images.unsplash.com/photo-1607853202273-797f1c22a38e?auto=format&fit=crop&w=900&q=80");
      background-size: cover;
      background-position: center;
      box-shadow: 0 0 44px rgba(176,0,255,.55);
      animation: float 3.8s ease-in-out infinite alternate;
      position: relative;
      overflow: hidden;
    }

    .hero-art::before {
      content: "GTA 6";
      position: absolute;
      right: 30px;
      bottom: 34px;
      font-size: clamp(46px, 7vw, 96px);
      font-weight: 900;
      color: #fff;
      text-shadow: 0 0 16px var(--pink), 0 0 34px var(--purple);
    }

    .section-title {
      text-align: center;
      margin: 54px 0 25px;
      font-size: 28px;
      letter-spacing: 4px;
      text-transform: uppercase;
      text-shadow: 0 0 18px rgba(255,56,248,.7);
    }

    .products {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 24px;
    }

    .product {
      background: var(--card);
      border: 1px solid rgba(255,255,255,.16);
      border-radius: 22px;
      padding: 26px;
      box-shadow: 0 0 28px rgba(176,0,255,.25);
      position: relative;
      overflow: hidden;
    }

    .product::before {
      content: "";
      position: absolute;
      inset: -60px;
      background: radial-gradient(circle at top right, rgba(255,56,248,.22), transparent 36%);
      pointer-events: none;
    }

    .label {
      display: inline-flex;
      padding: 8px 14px;
      border-radius: 999px;
      background: rgba(176,0,255,.35);
      border: 1px solid rgba(255,56,248,.8);
      color: #fff;
      font-weight: 900;
      margin-bottom: 14px;
    }

    .product h3 {
      margin: 4px 0 10px;
      font-size: 25px;
    }

    .price {
      font-size: 54px;
      font-weight: 900;
      color: #ff55ff;
      text-shadow: 0 0 18px rgba(255,56,248,.8);
      margin: 18px 0;
    }

    .product ul {
      padding: 0;
      list-style: none;
      color: #e7d9ef;
      line-height: 2;
    }

    .product li::before {
      content: "✓ ";
      color: #ff55ff;
      font-weight: 900;
    }

    .btn {
      width: 100%;
      display: inline-flex;
      justify-content: center;
      font-size: 18px;
      margin-top: 14px;
      border-color: rgba(255,56,248,.75);
      background: linear-gradient(135deg, #5b008c, #b000ff);
    }

    .checkout {
      margin-top: 28px;
      display: grid;
      grid-template-columns: 1fr 330px;
      gap: 24px;
      align-items: stretch;
    }

    .pay-panel, .trust-panel {
      border: 1px solid rgba(255,56,248,.35);
      border-radius: 22px;
      background: rgba(8,6,14,.78);
      padding: 24px;
      box-shadow: 0 0 30px rgba(176,0,255,.22);
    }

    .selected {
      display: flex;
      justify-content: space-between;
      gap: 20px;
      border: 1px solid rgba(255,255,255,.16);
      border-radius: 14px;
      padding: 16px;
      background: rgba(255,255,255,.05);
      margin-bottom: 20px;
    }

    .methods {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 12px;
      margin: 16px 0;
    }

    .method {
      border: 1px solid rgba(255,255,255,.22);
      border-radius: 14px;
      padding: 15px;
      background: rgba(255,255,255,.04);
      cursor: pointer;
      transition: .2s;
      text-align: center;
      font-weight: 800;
    }

    .method.active, .method:hover {
      border-color: var(--pink);
      box-shadow: 0 0 16px rgba(255,56,248,.42);
    }

    .pay-btn {
      width: 100%;
      border: 0;
      border-radius: 14px;
      padding: 18px;
      font-size: 20px;
      font-weight: 900;
      color: #fff;
      cursor: pointer;
      background: linear-gradient(135deg, #7700c8, #ec33ff);
      box-shadow: 0 0 24px rgba(255,56,248,.5);
    }

    .mini {
      color: #cbbad8;
      font-size: 13px;
      text-align: center;
      margin-top: 12px;
    }

    .trust-item {
      border-bottom: 1px solid rgba(255,255,255,.12);
      padding: 18px 0;
    }

    .trust-item:last-child { border-bottom: 0; }

    .trust-item strong {
      display: block;
      color: #ff5cff;
      margin-bottom: 6px;
    }

    .bottom-wa {
      margin: 36px 0 20px;
      border-radius: 28px;
      border: 1px solid rgba(37,211,102,.55);
      padding: 25px;
      background: rgba(5, 18, 10, .72);
      box-shadow: 0 0 32px rgba(37,211,102,.24), 0 0 40px rgba(176,0,255,.22);
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 20px;
      flex-wrap: wrap;
    }

    .bottom-wa strong {
      font-size: 30px;
      color: #72ff9c;
    }

    footer {
      text-align: center;
      color: #aaa;
      padding: 24px;
    }

    @media (max-width: 850px) {
      .nav, .hero, .checkout, .bottom-wa {
        grid-template-columns: 1fr;
      }
      .nav { justify-content: center; }
      .products { grid-template-columns: 1fr; }
      .hero-art { min-height: 300px; }
      .methods { grid-template-columns: 1fr; }
      main { padding-top: 34px; }
    }
  </style>
</head>
<body>
  <div class="video-bg"></div>
  <div class="scanlines"></div>

  <header>
    <div class="nav">
      <div class="logo">FREE6</div>
      <div class="lang-box">
        <button id="btn-he" onclick="setLang('he')">עברית</button>
        <button id="btn-en" onclick="setLang('en')" class="active">English</button>
        <button id="btn-ru" onclick="setLang('ru')">Русский</button>
      </div>
      <a class="wa-top" href="https://wa.me/972585981018" target="_blank">🟢 WhatsApp<br>+972 58-598-1018</a>
    </div>
  </header>

  <main>
    <section class="hero">
      <div>
        <div class="tag" id="tagline">Premium PlayStation Accounts</div>
        <h1 id="heroTitle">Welcome to <span>FREE6!</span></h1>
        <div class="desc" id="desc"></div>
        <div class="badges">
          <div class="badge" id="b1">⚡ Instant Access</div>
          <div class="badge" id="b2">🛡️ Checked & Working</div>
          <div class="badge" id="b3">🎧 Support</div>
        </div>
        <a class="btn" href="#buy" id="mainBuy">Buy account</a>
      </div>
      <div class="hero-art"></div>
    </section>

    <h2 class="section-title" id="chooseTitle">Choose your edition</h2>

    <section class="products" id="buy">
      <div class="product">
        <span class="label">A</span>
        <h3 id="stdTitle">GTA 6 Standard Edition</h3>
        <div class="price" id="stdPrice">$50</div>
        <ul id="stdList">
          <li>PlayStation account with GTA 6</li>
          <li>Instant access after purchase</li>
          <li>Full game access</li>
          <li>Online play supported</li>
        </ul>
        <button class="btn" onclick="selectPlan('standard')" id="stdBuy">Buy now</button>
      </div>

      <div class="product">
        <span class="label">B</span>
        <h3 id="ultTitle">GTA 6 Ultimate Edition</h3>
        <div class="price" id="ultPrice">$60</div>
        <ul id="ultList">
          <li>Everything in Standard Edition</li>
          <li>Bonus in-game content</li>
          <li>Exclusive vehicles & items</li>
          <li>Priority support</li>
        </ul>
        <button class="btn" onclick="selectPlan('ultimate')" id="ultBuy">Buy now</button>
      </div>
    </section>

    <section class="checkout">
      <div class="pay-panel">
        <h2 id="checkoutTitle">Checkout</h2>
        <div class="selected">
          <strong id="selectedName">GTA 6 Standard Edition</strong>
          <strong id="selectedPrice">$50</strong>
        </div>

        <strong id="paymentTitle">Payment method</strong>
        <div class="methods">
          <div class="method active" onclick="setMethod(this)">💳 Card</div>
          <div class="method" onclick="setMethod(this)">PayPal</div>
          <div class="method" onclick="setMethod(this)">Apple Pay</div>
          <div class="method" onclick="setMethod(this)">Google Pay</div>
          <div class="method" onclick="setMethod(this)">Bit</div>
          <div class="method" onclick="setMethod(this)">PayBox</div>
        </div>

        <button class="pay-btn" onclick="openWhatsApp()" id="payBtn">Pay $50</button>
        <div class="mini" id="secureText">Secure checkout — contact us on WhatsApp to complete payment.</div>
      </div>

      <div class="trust-panel">
        <div class="trust-item"><strong id="safeTitle">100% Safe</strong><span id="safeText">Clear service and checked accounts.</span></div>
        <div class="trust-item"><strong id="supportTitle">Fast Support</strong><span id="supportText">We help you before and after purchase.</span></div>
        <div class="trust-item"><strong id="deliveryTitle">Instant Access</strong><span id="deliveryText">Receive account access quickly after purchase.</span></div>
      </div>
    </section>

    <section class="bottom-wa">
      <div>
        <div id="helpText">Need help? Contact us on WhatsApp:</div>
        <strong>+972 58-598-1018</strong>
      </div>
      <a class="btn" style="max-width:310px" href="https://wa.me/972585981018" target="_blank" id="chatBtn">Chat on WhatsApp</a>
    </section>
  </main>

  <footer>© 2026 FREE6. All rights reserved.</footer>

  <script>
    let lang = "en";
    let plan = "standard";
    const phone = "972585981018";

    const data = {
      en: {
        dir: "ltr",
        tagline: "Premium PlayStation Accounts",
        heroTitle: "Welcome to <span>FREE6!</span>",
        desc: `At FREE6, we provide PlayStation accounts with GTA 6, with <b>instant access</b> after your purchase. Every account is checked before you receive it to help ensure it is accessible and working at that time.

We aim to make the buying process simple, fast, and hassle-free, with responsive customer support whenever you need assistance.

We understand that trust matters when buying digital products online, which is why we focus on honest communication, transparency, and reliable service.

Our goal is to give every customer a smooth experience from purchase to account access, so you can start playing GTA 6 as quickly as possible.`,
        b1: "⚡ Instant Access",
        b2: "🛡️ Checked & Working",
        b3: "🎧 Support",
        mainBuy: "Buy account",
        chooseTitle: "Choose your edition",
        stdTitle: "GTA 6 Standard Edition",
        ultTitle: "GTA 6 Ultimate Edition",
        stdPrice: "$50",
        ultPrice: "$60",
        stdBuy: "Buy now",
        ultBuy: "Buy now",
        checkoutTitle: "Checkout",
        paymentTitle: "Payment method",
        secureText: "Secure checkout — contact us on WhatsApp to complete payment.",
        pay: "Pay",
        safeTitle: "100% Safe",
        safeText: "Clear service and checked accounts.",
        supportTitle: "Fast Support",
        supportText: "We help you before and after purchase.",
        deliveryTitle: "Instant Access",
        deliveryText: "Receive account access quickly after purchase.",
        helpText: "Need help? Contact us on WhatsApp:",
        chatBtn: "Chat on WhatsApp",
        message: "Hello FREE6, I want to buy"
      },
      he: {
        dir: "rtl",
        tagline: "חשבונות PlayStation עם GTA 6",
        heroTitle: "ברוכים הבאים ל־<span>FREE6!</span>",
        desc: `ב־FREE6 אנו מספקים חשבונות PlayStation עם GTA 6, עם <b>גישה מיידית</b> לאחר הרכישה. כל חשבון נבדק לפני שאתה מקבל אותו כדי לוודא שהוא נגיש ועובד באותו הזמן.

אנחנו שואפים להפוך את תהליך הקנייה לפשוט, מהיר וללא כאבי ראש, עם שירות לקוחות זמין לכל עזרה שתצטרך.

אנחנו מבינים שאמון חשוב מאוד בקניית מוצרים דיגיטליים באינטרנט, ולכן אנחנו מתמקדים בתקשורת הוגנת, שקיפות ושירות אמין.

המטרה שלנו היא לתת לכל לקוח חוויה חלקה מהרכישה ועד קבלת הגישה לחשבון, כדי שתוכל להתחיל לשחק GTA 6 כמה שיותר מהר.`,
        b1: "⚡ גישה מיידית",
        b2: "🛡️ נבדק ועובד",
        b3: "🎧 תמיכה",
        mainBuy: "קניית חשבון",
        chooseTitle: "בחר חבילה",
        stdTitle: "GTA 6 Standard Edition",
        ultTitle: "GTA 6 Ultimate Edition",
        stdPrice: "₪200",
        ultPrice: "₪269",
        stdBuy: "קנה עכשיו",
        ultBuy: "קנה עכשיו",
        checkoutTitle: "תשלום",
        paymentTitle: "שיטת תשלום",
        secureText: "תשלום מאובטח — צור קשר בוואטסאפ להשלמת הרכישה.",
        pay: "שלם",
        safeTitle: "100% בטוח",
        safeText: "שירות ברור וחשבונות שנבדקים לפני מסירה.",
        supportTitle: "תמיכה מהירה",
        supportText: "נעזור לך לפני ואחרי הרכישה.",
        deliveryTitle: "גישה מיידית",
        deliveryText: "קבלת גישה לחשבון במהירות לאחר הרכישה.",
        helpText: "צריך עזרה? צור קשר בוואטסאפ:",
        chatBtn: "צ׳אט בוואטסאפ",
        message: "שלום FREE6, אני רוצה לקנות"
      },
      ru: {
        dir: "ltr",
        tagline: "Аккаунты PlayStation с GTA 6",
        heroTitle: "Добро пожаловать в <span>FREE6!</span>",
        desc: `В FREE6 мы предоставляем аккаунты PlayStation с GTA 6 с <b>мгновенным доступом</b> после покупки. Каждый аккаунт проверяется перед передачей, чтобы убедиться, что он доступен и работает на данный момент.

Мы стремимся сделать процесс покупки простым, быстрым и удобным, с оперативной поддержкой клиентов, когда вам нужна помощь.

Мы понимаем, что доверие важно при покупке цифровых товаров онлайн, поэтому мы делаем акцент на честном общении, прозрачности и надежном сервисе.

Наша цель — дать каждому клиенту плавный опыт от покупки до доступа к аккаунту, чтобы вы могли начать играть в GTA 6 как можно быстрее.`,
        b1: "⚡ Мгновенный доступ",
        b2: "🛡️ Проверено и работает",
        b3: "🎧 Поддержка",
        mainBuy: "Купить аккаунт",
        chooseTitle: "Выберите издание",
        stdTitle: "GTA 6 Standard Edition",
        ultTitle: "GTA 6 Ultimate Edition",
        stdPrice: "₽5,160",
        ultPrice: "₽6,940",
        stdBuy: "Купить сейчас",
        ultBuy: "Купить сейчас",
        checkoutTitle: "Оплата",
        paymentTitle: "Способ оплаты",
        secureText: "Безопасная оплата — свяжитесь с нами в WhatsApp для завершения покупки.",
        pay: "Оплатить",
        safeTitle: "100% безопасно",
        safeText: "Понятный сервис и проверенные аккаунты.",
        supportTitle: "Быстрая поддержка",
        supportText: "Мы помогаем до и после покупки.",
        deliveryTitle: "Мгновенный доступ",
        deliveryText: "Получите доступ к аккаунту быстро после покупки.",
        helpText: "Нужна помощь? Напишите нам в WhatsApp:",
        chatBtn: "Чат в WhatsApp",
        message: "Здравствуйте FREE6, я хочу купить"
      }
    };

    function setLang(l) {
      lang = l;
      const d = data[l];
      document.documentElement.lang = l;
      document.documentElement.dir = d.dir;

      ["he","en","ru"].forEach(x => document.getElementById("btn-"+x).classList.remove("active"));
      document.getElementById("btn-"+l).classList.add("active");

      Object.keys(d).forEach(key => {
        const el = document.getElementById(key);
        if (el) el.innerHTML = d[key];
      });

      updateSelected();
    }

    function selectPlan(p) {
      plan = p;
      updateSelected();
      document.querySelector(".pay-panel").scrollIntoView({ behavior: "smooth", block: "center" });
    }

    function updateSelected() {
      const d = data[lang];
      const name = plan === "standard" ? d.stdTitle : d.ultTitle;
      const price = plan === "standard" ? d.stdPrice : d.ultPrice;
      document.getElementById("selectedName").innerHTML = name;
      document.getElementById("selectedPrice").innerHTML = price;
      document.getElementById("payBtn").innerHTML = d.pay + " " + price;
    }

    function setMethod(el) {
      document.querySelectorAll(".method").forEach(m => m.classList.remove("active"));
      el.classList.add("active");
    }

    function openWhatsApp() {
      const d = data[lang];
      const name = plan === "standard" ? d.stdTitle : d.ultTitle;
      const price = plan === "standard" ? d.stdPrice : d.ultPrice;
      const msg = encodeURIComponent(`${d.message} ${name} - ${price}`);
      window.open(`https://wa.me/${phone}?text=${msg}`, "_blank");
    }

    setLang("en");
  </script>
</body>
</html>
