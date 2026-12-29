<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>إلى وجه الخير | شهد</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Tajawal:wght@300;400;500;700;800&family=Amiri:ital,wght@0,400;0,700;1,400&display=swap" rel="stylesheet">
  <style>
    :root {
      --bg-dark: #14080a;
      --bg-card: rgba(42, 16, 20, 0.72);
      --accent-burgundy: #7a1c28;
      --accent-rose: #d96b78;
      --accent-gold: #e6c280;
      --text-main: #fdf6f0;
      --text-muted: #d8c3ba;
      --border-glow: rgba(230, 194, 128, 0.25);
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    html, body {
      width: 100%;
      max-width: 100vw;
      overflow-x: clip;
    }

    body {
      font-family: 'Tajawal', sans-serif;
      background: radial-gradient(circle at top right, #3a0f16, var(--bg-dark) 60%),
                  radial-gradient(circle at bottom left, #2a0c12, var(--bg-dark) 70%);
      color: var(--text-main);
      min-height: 100vh;
      line-height: 1.7;
      touch-action: pan-y;
    }

    /* خلفية نجوم خفيفة */
    #stars-canvas {
      position: fixed;
      inset: 0;
      width: 100%;
      height: 100%;
      pointer-events: none;
      z-index: 0;
    }

    .container {
      position: relative;
      z-index: 1;
      width: 100%;
      max-width: 900px;
      margin: 0 auto;
      padding: 24px 18px 80px;
    }

    /* شاشة الترحيب */
    #welcome-screen {
      min-height: 92vh;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      text-align: center;
      padding: 20px;
      animation: fadeIn 1.2s ease;
    }

    .badge {
      display: inline-block;
      padding: 6px 18px;
      border-radius: 50px;
      background: rgba(230, 194, 128, 0.12);
      border: 1px solid var(--border-glow);
      color: var(--accent-gold);
      font-size: 0.9rem;
      margin-bottom: 22px;
      letter-spacing: 0.5px;
    }

    .photo-frame {
      position: relative;
      width: 190px;
      height: 190px;
      border-radius: 50%;
      padding: 6px;
      background: linear-gradient(135deg, var(--accent-gold), var(--accent-burgundy), var(--accent-rose));
      box-shadow: 0 0 40px rgba(217, 107, 120, 0.35);
      margin-bottom: 26px;
      animation: float 4s ease-in-out infinite;
    }

    .photo-frame img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      object-position: center 20%;
      border-radius: 50%;
      border: 3px solid var(--bg-dark);
      display: block;
    }

    h1 {
      font-family: 'Amiri', serif;
      font-size: 2.6rem;
      color: var(--accent-gold);
      margin-bottom: 10px;
      text-shadow: 0 2px 15px rgba(230, 194, 128, 0.25);
    }

    .subtitle {
      font-size: 1.15rem;
      color: var(--text-muted);
      max-width: 520px;
      margin-bottom: 34px;
    }

    .btn-primary {
      background: linear-gradient(135deg, var(--accent-burgundy), #a32638);
      color: #fff;
      border: 1px solid rgba(230, 194, 128, 0.4);
      padding: 14px 36px;
      border-radius: 50px;
      font-family: 'Tajawal', sans-serif;
      font-size: 1.1rem;
      font-weight: 700;
      cursor: pointer;
      box-shadow: 0 10px 30px rgba(122, 28, 40, 0.5);
      transition: all 0.3s ease;
    }

    .btn-primary:hover {
      transform: translateY(-3px) scale(1.03);
      box-shadow: 0 14px 35px rgba(217, 107, 120, 0.45);
    }

    /* المحتوى الرئيسي */
    #main-content {
      display: none;
      animation: fadeInUp 1s ease forwards;
    }

    .section {
      margin-bottom: 60px;
    }

    .section-title {
      text-align: center;
      font-family: 'Amiri', serif;
      font-size: 2rem;
      color: var(--accent-gold);
      margin-bottom: 8px;
    }

    .section-desc {
      text-align: center;
      color: var(--text-muted);
      font-size: 0.98rem;
      margin-bottom: 28px;
    }

    /* بطاقات تقلّب */
    .cards-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
      gap: 20px;
    }

    .flip-card {
      background: transparent;
      height: 190px;
      perspective: 1000px;
      cursor: pointer;
    }

    .flip-card-inner {
      position: relative;
      width: 100%;
      height: 100%;
      text-align: center;
      transition: transform 0.7s cubic-bezier(0.4, 0.2, 0.2, 1);
      transform-style: preserve-3d;
    }

    .flip-card.flipped .flip-card-inner {
      transform: rotateY(180deg);
    }

    .flip-front, .flip-back {
      position: absolute;
      inset: 0;
      backface-visibility: hidden;
      border-radius: 20px;
      padding: 20px;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      border: 1px solid var(--border-glow);
      backdrop-filter: blur(10px);
    }

    .flip-front {
      background: linear-gradient(145deg, rgba(66, 20, 27, 0.8), rgba(28, 10, 14, 0.9));
      box-shadow: 0 8px 25px rgba(0,0,0,0.35);
    }

    .flip-front .icon {
      font-size: 2.2rem;
      margin-bottom: 10px;
    }

    .flip-front h3 {
      font-size: 1.25rem;
      color: var(--accent-gold);
      margin-bottom: 6px;
    }

    .flip-front span {
      font-size: 0.82rem;
      color: var(--text-muted);
    }

    .flip-back {
      background: linear-gradient(145deg, var(--accent-burgundy), #471119);
      color: #fff;
      transform: rotateY(180deg);
      box-shadow: 0 10px 30px rgba(217, 107, 120, 0.25);
    }

    .flip-back p {
      font-size: 1rem;
      line-height: 1.65;
    }

    /* عداد عيد الميلاد */
    .countdown-box {
      background: var(--bg-card);
      border: 1px solid var(--border-glow);
      border-radius: 24px;
      padding: 30px 20px;
      text-align: center;
      backdrop-filter: blur(12px);
      box-shadow: 0 15px 40px rgba(0,0,0,0.35);
    }

    .gemini-tag {
      color: var(--accent-rose);
      font-weight: 700;
      font-size: 1rem;
      margin-bottom: 16px;
      display: inline-block;
    }

    .timer-grid {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 12px;
      max-width: 520px;
      margin: 0 auto;
    }

    .time-item {
      background: rgba(20, 8, 10, 0.65);
      border: 1px solid rgba(230, 194, 128, 0.2);
      border-radius: 16px;
      padding: 14px 8px;
    }

    .time-item .num {
      display: block;
      font-size: 1.8rem;
      font-weight: 800;
      color: var(--accent-gold);
    }

    .time-item .label {
      font-size: 0.85rem;
      color: var(--text-muted);
    }

    /* زر السعادة */
    .happiness-box {
      background: var(--bg-card);
      border: 1px solid var(--border-glow);
      border-radius: 24px;
      padding: 34px 24px;
      text-align: center;
      backdrop-filter: blur(12px);
    }

    #compliment-display {
      min-height: 70px;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 1.2rem;
      color: var(--accent-gold);
      margin-bottom: 22px;
      font-family: 'Amiri', serif;
      transition: opacity 0.3s ease;
    }

    /* الرسالة الأخيرة */
    .letter-card {
      background: linear-gradient(160deg, rgba(64, 19, 26, 0.85), rgba(26, 9, 12, 0.95));
      border: 1px solid rgba(230, 194, 128, 0.35);
      border-radius: 28px;
      padding: 40px 28px;
      text-align: center;
      position: relative;
      box-shadow: 0 20px 50px rgba(0,0,0,0.45);
    }

    .letter-text {
      font-family: 'Amiri', serif;
      font-size: 1.38rem;
      line-height: 2;
      color: #fdf6f0;
      max-width: 700px;
      margin: 0 auto 24px;
    }

    .signature {
      color: var(--accent-gold);
      font-size: 1.1rem;
      font-weight: 700;
    }

    /* قلوب متطايرة */
    .heart {
      position: fixed;
      font-size: 1.4rem;
      pointer-events: none;
      animation: riseUp 3s ease-out forwards;
      z-index: 999;
    }

    @keyframes float {
      0%, 100% { transform: translateY(0px); }
      50% { transform: translateY(-10px); }
    }

    @keyframes fadeIn {
      from { opacity: 0; }
      to { opacity: 1; }
    }

    @keyframes fadeInUp {
      from { opacity: 0; transform: translateY(25px); }
      to { opacity: 1; transform: translateY(0); }
    }

    @keyframes riseUp {
      0% { transform: translateY(0) scale(1); opacity: 1; }
      100% { transform: translateY(-120vh) scale(1.6) rotate(25deg); opacity: 0; }
    }

    @media (max-width: 500px) {
      h1 { font-size: 2.1rem; }
      .letter-text { font-size: 1.2rem; }
      .time-item .num { font-size: 1.4rem; }
      .photo-frame { width: 160px; height: 160px; }
    }
  </style>
</head>
<body>

  <canvas id="stars-canvas"></canvas>

  <div class="container">
    <!-- واجهة الترحيب -->
    <section id="welcome-screen">
      <div class="badge">✨ 31 / 5 • برج الجوزاء ✨</div>
      <div class="photo-frame">
        <img src="shahd.jpg" alt="شهد - وجه الخير">
      </div>
      <h1>أهلاً بـ وجه الخير، شهد</h1>
      <p class="subtitle">
        هالصفحة الصغيرة معمولة إلك وبس... فيها كم تفصيل حلو عنك، وكلام طالع من القلب. جاهزة؟
      </p>
      <button class="btn-primary" onclick="startJourney()">اضغطي هون لنبلش 🤍</button>
    </section>

    <!-- المحتوى الرئيسي -->
    <main id="main-content">

      <!-- بطاقات تقلب -->
      <section class="section">
        <h2 class="section-title">شغلات بتلفت فيكِ</h2>
        <p class="section-desc">اضغطي على كل بطاقة لتشوفي شو مخبيالك وراها</p>

        <div class="cards-grid">
          <div class="flip-card" onclick="flipCard(this)">
            <div class="flip-card-inner">
              <div class="flip-front">
                <div class="icon">🎙️</div>
                <h3>صوتك</h3>
                <span>اضغطي لتقلبيها</span>
              </div>
              <div class="flip-back">
                <p>في أصوات بتنسمع، وصوتك من النوع اللي بيريّح البال وبيهدّي الدنيا بأقل كلمة.</p>
              </div>
            </div>
          </div>

          <div class="flip-card" onclick="flipCard(this)">
            <div class="flip-card-inner">
              <div class="flip-front">
                <div class="icon">🧠</div>
                <h3>تفكيرك</h3>
                <span>اضغطي لتقلبيها</span>
              </div>
              <div class="flip-back">
                <p>عقلك وأسلوبك بالحكي بيخلّوا أي نقاش معك ممتع، وذكاء الجوزاء فيكِ بيبيّن بأحلى صورة.</p>
              </div>
            </div>
          </div>

          <div class="flip-card" onclick="flipCard(this)">
            <div class="flip-card-inner">
              <div class="flip-front">
                <div class="icon">🌸</div>
                <h3>تربايتك</h3>
                <span>اضغطي لتقلبيها</span>
              </div>
              <div class="flip-back">
                <p>أخلاقك ورُقي تعاملك بيسبقوا أي كلام، وهاد أكتر شي بيخلي الواحد يحترمك ويكبرك بقلبه.</p>
              </div>
            </div>
          </div>

          <div class="flip-card" onclick="flipCard(this)">
            <div class="flip-card-inner">
              <div class="flip-front">
                <div class="icon">✨</div>
                <h3>جمالك</h3>
                <span>اضغطي لتقلبيها</span>
              </div>
              <div class="flip-back">
                <p>جمالك مو بس بالملامح الحلوة، الأجمل إنك بتجمعي بين حضور هادي وروح بتنعسّق.</p>
              </div>
            </div>
          </div>

          <div class="flip-card" onclick="flipCard(this)">
            <div class="flip-card-inner">
              <div class="flip-front">
                <div class="icon">👁️</div>
                <h3>عيونك</h3>
                <span>اضغطي لتقلبيها</span>
              </div>
              <div class="flip-back">
                <p>عيونك فيها لغة لحالها... بتحكي صدق، وطيبة، ولمعة ما بتمر مرور الكرام.</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- عداد عيد الميلاد -->
      <section class="section">
        <div class="countdown-box">
          <span class="gemini-tag">♊ القاسم المشترك الأجمل: برج الجوزاء</span>
          <h2 class="section-title" style="margin-bottom: 18px;">قديه باقي لعيد ميلادك (31 أيار)؟</h2>
          <div class="timer-grid">
            <div class="time-item"><span class="num" id="days">0</span><span class="label">يوم</span></div>
            <div class="time-item"><span class="num" id="hours">0</span><span class="label">ساعة</span></div>
            <div class="time-item"><span class="num" id="minutes">0</span><span class="label">دقيقة</span></div>
            <div class="time-item"><span class="num" id="seconds">0</span><span class="label">ثانية</span></div>
          </div>
        </div>
      </section>

      <!-- زر السعادة -->
      <section class="section">
        <div class="happiness-box">
          <h2 class="section-title">زر اللطف</h2>
          <p class="section-desc" style="margin-bottom: 18px;">كل ما تحتاجي ابتسامة سريعة، اضغطي هون</p>
          <div id="compliment-display">"اضغطي الزر تحت لتطلعلِك جملة حلوة"</div>
          <button class="btn-primary" onclick="showCompliment()">عطيني جملة حلوة ✨</button>
        </div>
      </section>

      <!-- الرسالة الأخيرة -->
      <section class="section">
        <div class="letter-card">
          <h2 class="section-title" style="margin-bottom: 18px;">كلمة أخيرة لـ وجه الخير</h2>
          <p class="letter-text">
            "يا شهد، مو كل يوم بيطلع بحياتنا حدا بنحس فيه بالراحة من أول كلمة. وجودك لحاله فرق، ولقب وجه الخير ما إجا من فراغ. أحلى شي بإننا جوزاء إنو في لغة مشتركة بتنفهم بلا شرح، بس إنتِ أضفتي عليها شي أعمق: صوت بيهدّي، تفكير بيلفت، عيون بتحكي، وترباية بتبيّن بكل تصرف. شكراً لأنك كنتِ صدفة حلوة... ضلّي متل ما إنتِ، وبتمنالك أيام تشبه جمالك وروحك."
          </p>
          <div class="signature">— دايماً وجه الخير 🤍</div>
          <div style="margin-top: 26px;">
            <button class="btn-primary" onclick="celebrate()">اضغطي للاحتفال 🎉</button>
          </div>
        </div>
      </section>

    </main>
  </div>

  <script>
    // منع التكبير باللمس المزدوج أو القرص على الموبايل
    document.addEventListener('gesturestart', (e) => e.preventDefault(), { passive: false });
    let lastTouchEnd = 0;
    document.addEventListener('touchend', (e) => {
      const now = Date.now();
      if (now - lastTouchEnd <= 300) {
        e.preventDefault();
      }
      lastTouchEnd = now;
    }, { passive: false });

    // بدء الرحلة
    function startJourney() {
      document.getElementById('welcome-screen').style.display = 'none';
      const main = document.getElementById('main-content');
      main.style.display = 'block';
      window.scrollTo({ top: 0, behavior: 'smooth' });
      burstHearts(12);
    }

    // قلب البطاقات
    function flipCard(card) {
      card.classList.toggle('flipped');
    }

    // جمل زر اللطف
    const compliments = [
      "إنتِ من الناس اللي وجودهم بيحسّن مزاج اليوم لحاله.",
      "ضحكتك وعيونك فيهم طاقة حلوة بتنشر راحة.",
      "أحلى صدفة جوزاء ممكن تصير مع الواحد.",
      "لا تغيري بطيبتك ولا بأسلوبك الراقي أبداً.",
      "وجه الخير مو مجرد لقب... هو وصف حقيقي لإلك.",
      "صوتك لحاله بيستاهل ينسمع بأحلى أوقات اليوم.",
      "تفكيرك ووعيك بيخلّوكِ مميزة بأي مكان بتكوني فيه."
    ];

    function showCompliment() {
      const display = document.getElementById('compliment-display');
      const random = compliments[Math.floor(Math.random() * compliments.length)];
      display.style.opacity = 0;
      setTimeout(() => {
        display.textContent = `"${random}"`;
        display.style.opacity = 1;
      }, 200);
      burstHearts(5);
    }

    // عداد تنازلي لـ 31 أيار
    function updateCountdown() {
      const now = new Date();
      let year = now.getFullYear();
      let target = new Date(year, 4, 31, 0, 0, 0); // أيار = 4 (يبدأ من 0)

      if (now > target) {
        target = new Date(year + 1, 4, 31, 0, 0, 0);
      }

      const diff = target - now;
      const days = Math.floor(diff / (1000 * 60 * 60 * 24));
      const hours = Math.floor((diff / (1000 * 60 * 60)) % 24);
      const minutes = Math.floor((diff / (1000 * 60)) % 60);
      const seconds = Math.floor((diff / 1000) % 60);

      document.getElementById('days').textContent = days;
      document.getElementById('hours').textContent = hours;
      document.getElementById('minutes').textContent = minutes;
      document.getElementById('seconds').textContent = seconds;
    }

    setInterval(updateCountdown, 1000);
    updateCountdown();

    // تأثير القلوب المتطايرة
    function burstHearts(count = 15) {
      const icons = ['❤️', '✨', '🤍', '🌸', '💫'];
      for (let i = 0; i < count; i++) {
        setTimeout(() => {
          const heart = document.createElement('div');
          heart.className = 'heart';
          heart.textContent = icons[Math.floor(Math.random() * icons.length)];
          heart.style.left = Math.random() * 100 + 'vw';
          heart.style.bottom = '-20px';
          heart.style.fontSize = (Math.random() * 18 + 16) + 'px';
          heart.style.animationDuration = (Math.random() * 2 + 2.5) + 's';
          document.body.appendChild(heart);
          setTimeout(() => heart.remove(), 4500);
        }, i * 100);
      }
    }

    function celebrate() {
      burstHearts(28);
    }

    // خلفية نجوم هادئة
    const canvas = document.getElementById('stars-canvas');
    const ctx = canvas.getContext('2d');
    let stars = [];

    function resizeCanvas() {
      canvas.width = window.innerWidth;
      canvas.height = window.innerHeight;
      stars = Array.from({ length: 65 }, () => ({
        x: Math.random() * canvas.width,
        y: Math.random() * canvas.height,
        r: Math.random() * 1.6 + 0.4,
        alpha: Math.random(),
        speed: Math.random() * 0.015 + 0.005
      }));
    }

    function drawStars() {
      ctx.clearRect(0, 0, canvas.width, canvas.height);
      stars.forEach(s => {
        s.alpha += s.speed;
        const opacity = (Math.sin(s.alpha) + 1) / 2;
        ctx.beginPath();
        ctx.arc(s.x, s.y, s.r, 0, Math.PI * 2);
        ctx.fillStyle = `rgba(230, 194, 128, ${opacity * 0.65})`;
        ctx.fill();
      });
      requestAnimationFrame(drawStars);
    }

    window.addEventListener('resize', resizeCanvas);
    resizeCanvas();
    drawStars();
  </script>
</body>
</html>
