<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>إلى وجه الخير — شاهد</title>
  <style>
    :root {
      --bg: #120d14;
      --card: #1d1520;
      --text: #f7f2f8;
      --muted: #c9bfd0;
      --accent: #e57a9c;
      --accent-soft: rgba(229, 122, 156, 0.16);
      --border: rgba(255, 255, 255, 0.1);
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: system-ui, -apple-system, "Segoe UI", Tahoma, sans-serif;
      background: var(--bg);
      color: var(--text);
      line-height: 1.75;
      padding: 18px 14px 48px;
      overflow-x: hidden;
    }

    .container {
      max-width: 520px;
      margin: 0 auto;
      display: flex;
      flex-direction: column;
      gap: 16px;
    }

    .box {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 18px;
      padding: 18px;
    }

    .hero-photo {
      width: 100%;
      max-height: 360px;
      object-fit: cover;
      border-radius: 14px;
      display: block;
      margin-bottom: 14px;
      border: 1px solid var(--border);
    }

    .tag {
      display: inline-block;
      font-size: 12px;
      color: var(--accent);
      background: var(--accent-soft);
      padding: 4px 10px;
      border-radius: 999px;
      margin-bottom: 8px;
    }

    h1 {
      font-size: 24px;
      line-height: 1.35;
      margin-bottom: 6px;
    }

    .subtitle {
      color: var(--muted);
      font-size: 14px;
    }

    h2 {
      font-size: 17px;
      margin-bottom: 10px;
      color: var(--accent);
    }

    .step-list {
      display: flex;
      flex-direction: column;
      gap: 10px;
    }

    .step-item {
      background: rgba(255, 255, 255, 0.03);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 12px 14px;
      font-size: 14px;
    }

    .countdown {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 8px;
      text-align: center;
      margin-top: 8px;
    }

    .time-cell {
      background: rgba(255, 255, 255, 0.04);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 10px 6px;
    }

    .time-num {
      font-size: 20px;
      font-weight: 700;
      display: block;
    }

    .time-lbl {
      font-size: 11px;
      color: var(--muted);
    }

    .cards {
      display: flex;
      flex-direction: column;
      gap: 10px;
    }

    .flip-btn {
      width: 100%;
      text-align: right;
      background: rgba(255, 255, 255, 0.03);
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 14px;
      color: var(--text);
      font-size: 14px;
      cursor: pointer;
    }

    .flip-btn .hint {
      display: block;
      font-size: 12px;
      color: var(--accent);
      margin-top: 4px;
    }

    .celebrate-btn {
      width: 100%;
      border: none;
      border-radius: 14px;
      padding: 14px 16px;
      font-size: 16px;
      font-weight: 700;
      color: #fff;
      background: var(--accent);
      cursor: pointer;
    }

    .celebrate-msg {
      margin-top: 12px;
      padding: 12px;
      border-radius: 12px;
      background: var(--accent-soft);
      color: var(--text);
      font-size: 14px;
      display: none;
    }

    #confetti-layer {
      position: fixed;
      inset: 0;
      pointer-events: none;
      overflow: hidden;
      z-index: 9999;
    }

    .piece {
      position: absolute;
      top: -24px;
      font-size: 18px;
      animation: fall linear forwards;
    }

    @keyframes fall {
      to {
        transform: translateY(108vh) rotate(360deg);
        opacity: 0;
      }
    }
  </style>
</head>
<body>
  <div id="confetti-layer"></div>

  <main class="container">
    <!-- 1. الواجهة الأولى مع الصورة -->
    <section class="box">
      <img src="shahd.jpg" alt="شاهد" class="hero-photo" onerror="this.style.display='none';" />
      <span class="tag">وجه الخير · 31 أيار</span>
      <h1>كل عام وأنتِ بخير يا شاهد</h1>
      <p class="subtitle">صفحة بسيطة ومرتبة معمولة إلك خطوة بخطوة، اقرأيها على مهلك.</p>
    </section>

    <!-- 2. تسلسل خطوة بخطوة -->
    <section class="box">
      <h2>خطوة بخطوة</h2>
      <div class="step-list">
        <div class="step-item"><strong>1. البداية:</strong> وجودك لحاله بيعطي للأيام معنى أهدى وأجمل.</div>
        <div class="step-item"><strong>2. الدعاء:</strong> يا رب سنة مليانة راحة بال، ونجاح، وأخبار بتفرح قلبك.</div>
        <div class="step-item"><strong>3. الوعد:</strong> رح ضل جنبك دايماً سند ورفيق.</div>
      </div>
    </section>

    <!-- 3. العد التنازلي لـ 31/5 -->
    <section class="box">
      <h2>العد التنازلي لعيد ميلادك (31/5)</h2>
      <div class="countdown">
        <div class="time-cell"><span class="time-num" id="days">0</span><span class="time-lbl">يوم</span></div>
        <div class="time-cell"><span class="time-num" id="hours">0</span><span class="time-lbl">ساعة</span></div>
        <div class="time-cell"><span class="time-num" id="minutes">0</span><span class="time-lbl">دقيقة</span></div>
        <div class="time-cell"><span class="time-num" id="seconds">0</span><span class="time-lbl">ثانية</span></div>
      </div>
    </section>

    <!-- 4. بطاقات قابلة للقلب -->
    <section class="box">
      <h2>بطاقات صغيرة إلك</h2>
      <div class="cards">
        <button class="flip-btn" type="button" data-front="البطاقة الأولى: شو أكتر شي بحبو فيكي؟" data-back="ضحكتك وطيبة قلبك اللي بتطمن أي حدا حواليكي.">
          البطاقة الأولى: شو أكتر شي بحبو فيكي؟
          <span class="hint">اضغطي لقلب البطاقة</span>
        </button>
        <button class="flip-btn" type="button" data-front="البطاقة الثانية: كلمة من القلب" data-back="أنتِ مش بس مناسبة حلوة، أنتِ أجمل صدفة صارت.">
          البطاقة الثانية: كلمة من القلب
          <span class="hint">اضغطي لقلب البطاقة</span>
        </button>
        <button class="flip-btn" type="button" data-front="البطاقة الثالثة: أمنية هالسنة" data-back="نشوفك واصلة لكل حلمك وراسك مرفوع.">
          البطاقة الثالثة: أمنية هالسنة
          <span class="hint">اضغطي لقلب البطاقة</span>
        </button>
      </div>
    </section>

    <!-- 5. زر الاحتفال -->
    <section class="box">
      <button class="celebrate-btn" id="celebrateBtn" type="button">اضغطي للاحتفال 🎉</button>
      <div class="celebrate-msg" id="celebrateMsg">
        ينعاد عليكي بالخير والبركة يا وجه الخير 🤍✨
      </div>
    </section>
  </main>

  <script>
    // قلب البطاقات
    document.querySelectorAll('.flip-btn').forEach((btn) => {
      btn.addEventListener('click', () => {
        const showingBack = btn.dataset.state === 'back';
        const text = showingBack ? btn.dataset.front : btn.dataset.back;
        const hint = showingBack ? 'اضغطي لقلب البطاقة' : 'اضغطي للرجوع';
        btn.dataset.state = showingBack ? 'front' : 'back';
        btn.innerHTML = `${text}<span class="hint">${hint}</span>`;
      });
    });

    // العد التنازلي لـ 31 أيار القادم
    function updateCountdown() {
      const now = new Date();
      let targetYear = now.getFullYear();
      let target = new Date(targetYear, 4, 31, 0, 0, 0); // الشهر 4 = أيار (May)
      if (now > target) {
        target = new Date(targetYear + 1, 4, 31, 0, 0, 0);
      }
      const diff = Math.max(0, target - now);
      document.getElementById('days').textContent = Math.floor(diff / (1000 * 60 * 60 * 24));
      document.getElementById('hours').textContent = Math.floor((diff / (1000 * 60 * 60)) % 24);
      document.getElementById('minutes').textContent = Math.floor((diff / (1000 * 60)) % 60);
      document.getElementById('seconds').textContent = Math.floor((diff / 1000) % 60);
    }
    updateCountdown();
    setInterval(updateCountdown, 1000);

    // زر الاحتفال
    const celebrateBtn = document.getElementById('celebrateBtn');
    const celebrateMsg = document.getElementById('celebrateMsg');
    const confettiLayer = document.getElementById('confetti-layer');
    const emojis = ['🎉', '✨', '💖', '🎈', '🌸', '🤍'];

    celebrateBtn.addEventListener('click', () => {
      celebrateMsg.style.display = 'block';
      for (let i = 0; i < 36; i++) {
        const piece = document.createElement('span');
        piece.className = 'piece';
        piece.textContent = emojis[Math.floor(Math.random() * emojis.length)];
        piece.style.left = Math.random() * 100 + 'vw';
        piece.style.animationDuration = (2.2 + Math.random() * 1.8) + 's';
        piece.style.animationDelay = (Math.random() * 0.4) + 's';
        confettiLayer.appendChild(piece);
        setTimeout(() => piece.remove(), 4500);
      }
    });
  </script>
</body>
</html>
