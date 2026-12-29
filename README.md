<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>إلى وجه الخير — شاهد</title>
  <style>
    :root {
      --bg-1: #0d0911;
      --bg-2: #1c1124;
      --glass: rgba(255, 255, 255, 0.055);
      --glass-strong: rgba(255, 255, 255, 0.09);
      --border: rgba(255, 255, 255, 0.14);
      --text: #faf5fc;
      --muted: #d6c8de;
      --rose: #f28cb0;
      --gold: #f3d28b;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    html {
      scroll-behavior: smooth;
    }

    body {
      font-family: system-ui, -apple-system, "Segoe UI", Tahoma, sans-serif;
      color: var(--text);
      background:
        radial-gradient(circle at 15% 10%, rgba(242, 140, 176, 0.18), transparent 42%),
        radial-gradient(circle at 85% 25%, rgba(243, 210, 139, 0.12), transparent 45%),
        linear-gradient(160deg, var(--bg-1), var(--bg-2));
      min-height: 100vh;
      padding: 22px 15px 64px;
      line-height: 1.85;
      overflow-x: hidden;
    }

    .wrap {
      max-width: 560px;
      margin: 0 auto;
      display: flex;
      flex-direction: column;
      gap: 20px;
    }

    .card {
      background: var(--glass);
      border: 1px solid var(--border);
      border-radius: 24px;
      padding: 22px 20px;
      backdrop-filter: blur(12px);
      box-shadow: 0 18px 45px rgba(0, 0, 0, 0.35);
    }

    /* الواجهة الأولى مع الصورة */
    .hero-frame {
      position: relative;
      border-radius: 20px;
      overflow: hidden;
      border: 1px solid rgba(243, 210, 139, 0.28);
      margin-bottom: 18px;
      background: #140d19;
    }

    .hero-img {
      width: 100%;
      max-height: 430px;
      object-fit: cover;
      object-position: center top;
      display: block;
    }

    .hero-badge {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      padding: 6px 14px;
      border-radius: 999px;
      background: rgba(242, 140, 176, 0.16);
      border: 1px solid rgba(242, 140, 176, 0.32);
      color: var(--rose);
      font-size: 13px;
      margin-bottom: 10px;
    }

    h1 {
      font-size: 28px;
      line-height: 1.35;
      margin-bottom: 8px;
      color: #fff;
    }

    .hero-sub {
      color: var(--muted);
      font-size: 15px;
    }

    .section-head {
      display: flex;
      align-items: center;
      justify-content: space-between;
      margin-bottom: 14px;
    }

    h2 {
      font-size: 19px;
      color: var(--gold);
      font-weight: 700;
    }

    .section-num {
      font-size: 12px;
      color: var(--muted);
      border: 1px solid var(--border);
      padding: 3px 10px;
      border-radius: 999px;
    }

    /* العد التنازلي الثابت */
    .countdown-grid {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 10px;
    }

    .time-box {
      background: var(--glass-strong);
      border: 1px solid var(--border);
      border-radius: 16px;
      padding: 14px 6px;
      text-align: center;
    }

    .time-val {
      display: block;
      font-size: 24px;
      font-weight: 800;
      color: #fff;
      font-variant-numeric: tabular-nums;
    }

    .time-lbl {
      font-size: 12px;
      color: var(--muted);
    }

    /* خطوة بخطوة */
    .story-steps {
      display: flex;
      flex-direction: column;
      gap: 12px;
    }

    .story-step {
      padding: 16px;
      border-radius: 18px;
      background: rgba(255, 255, 255, 0.035);
      border: 1px solid var(--border);
    }

    .story-step strong {
      display: block;
      color: var(--rose);
      font-size: 14px;
      margin-bottom: 4px;
    }

    .story-step p {
      color: var(--text);
      font-size: 15px;
    }

    /* البطاقات القابلة للقلب بدون تكبير */
    .cards-stack {
      display: flex;
      flex-direction: column;
      gap: 12px;
    }

    .flip-card {
      width: 100%;
      text-align: right;
      background: var(--glass-strong);
      border: 1px solid var(--border);
      border-radius: 18px;
      padding: 18px;
      color: var(--text);
      cursor: pointer;
      transition: background-color 0.35s ease, border-color 0.35s ease;
    }

    .flip-card.is-open {
      background: rgba(242, 140, 176, 0.12);
      border-color: rgba(242, 140, 176, 0.45);
    }

    .flip-title {
      font-size: 15px;
      font-weight: 700;
      color: var(--gold);
      margin-bottom: 6px;
    }

    .flip-body {
      font-size: 15px;
      color: var(--text);
      transition: opacity 0.3s ease;
    }

    .flip-hint {
      display: block;
      margin-top: 10px;
      font-size: 12px;
      color: var(--rose);
    }

    /* رسالة ختامية */
    .letter {
      font-size: 15.5px;
      color: var(--text);
      white-space: pre-line;
    }

    .signature {
      margin-top: 14px;
      color: var(--gold);
      font-weight: 700;
      font-size: 15px;
    }

    /* زر الاحتفال */
    .celebrate-btn {
      width: 100%;
      border: 1px solid rgba(243, 210, 139, 0.45);
      border-radius: 18px;
      padding: 16px 18px;
      font-size: 17px;
      font-weight: 800;
      color: #190d1f;
      background: linear-gradient(135deg, var(--rose), var(--gold));
      cursor: pointer;
      transition: filter 0.25s ease;
    }

    .celebrate-btn:hover {
      filter: brightness(1.06);
    }

    .celebrate-panel {
      display: none;
      margin-top: 14px;
      padding: 18px;
      border-radius: 18px;
      background: rgba(242, 140, 176, 0.14);
      border: 1px solid rgba(242, 140, 176, 0.38);
      text-align: center;
    }

    .celebrate-panel.show {
      display: block;
    }

    .celebrate-panel h3 {
      color: var(--gold);
      font-size: 19px;
      margin-bottom: 6px;
    }

    .celebrate-panel p {
      color: var(--text);
      font-size: 15px;
    }

    /* طبقة الاحتفال الهادئة */
    #fx-layer {
      position: fixed;
      inset: 0;
      pointer-events: none;
      overflow: hidden;
      z-index: 9999;
    }

    .fx-item {
      position: absolute;
      top: -32px;
      font-size: 20px;
      opacity: 0.92;
      animation: gentleFall linear forwards;
    }

    @keyframes gentleFall {
      0% {
        transform: translateY(0) rotate(0deg);
        opacity: 0;
      }
      12% {
        opacity: 0.95;
      }
      100% {
        transform: translateY(108vh) rotate(140deg);
        opacity: 0;
      }
    }
  </style>
</head>
<body>
  <div id="fx-layer" aria-hidden="true"></div>

  <main class="wrap">
    <!-- 1. الواجهة الأولى: صورة شاهد -->
    <section class="card">
      <div class="hero-frame">
        <img
          src="shahd.jpg"
          alt="شاهد — وجه الخير"
          class="hero-img"
          onerror="this.parentElement.style.display='none';"
        />
      </div>
      <div class="hero-badge">✦ 31 أيار · وجه الخير</div>
      <h1>كل عام وأنتِ بخير يا شاهد</h1>
      <p class="hero-sub">
        خذي وقتك واقرأي الصفحة سطر بسطر على مهلك؛ كل تفصيل هون مكتوب إلك.
      </p>
    </section>

    <!-- 2. العد التنازلي -->
    <section class="card">
      <div class="section-head">
        <h2>العد التنازلي لـ 31/5</h2>
        <span class="section-num">01</span>
      </div>
      <div class="countdown-grid">
        <div class="time-box"><span class="time-val" id="cd-days">00</span><span class="time-lbl">يوم</span></div>
        <div class="time-box"><span class="time-val" id="cd-hours">00</span><span class="time-lbl">ساعة</span></div>
        <div class="time-box"><span class="time-val" id="cd-mins">00</span><span class="time-lbl">دقيقة</span></div>
        <div class="time-box"><span class="time-val" id="cd-secs">00</span><span class="time-lbl">ثانية</span></div>
      </div>
    </section>

    <!-- 3. خطوة بخطوة -->
    <section class="card">
      <div class="section-head">
        <h2>رحلة صغيرة خطوة بخطوة</h2>
        <span class="section-num">02</span>
      </div>
      <div class="story-steps">
        <div class="story-step">
          <strong>الخطوة الأولى — الأثر</strong>
          <p>في ناس بتمرّ عادي، وفي ناس وجودها بيهدّي القلب وبيخلي الأيام أدفى وأجمل.</p>
        </div>
        <div class="story-step">
          <strong>الخطوة الثانية — الدعاء</strong>
          <p>يا رب سنة مليانة طمأنينة، وخطوات ثابتة، وفرحة ما بتعرف الانقطاع.</p>
        </div>
        <div class="story-step">
          <strong>الخطوة الثالثة — الثبات</strong>
          <p>مهما تغيّرت الظروف أو بعدت المسافات، مكانتك محفوظة وقلبي معك.</p>
        </div>
      </div>
    </section>

    <!-- 4. بطاقات قابلة للقلب -->
    <section class="card">
      <div class="section-head">
        <h2>بطاقات افتحيها على مهلك</h2>
        <span class="section-num">03</span>
      </div>
      <div class="cards-stack">
        <button
          type="button"
          class="flip-card"
          data-open="false"
          data-front="شو أكتر شي بيميزك بنظري؟"
          data-back="صدقك، وطيبة قلبك، وهاد الهدوء اللي بيخلي أي حدا يحس بالأمان."
        >
          <div class="flip-title">البطاقة الأولى</div>
          <div class="flip-body">شو أكتر شي بيميزك بنظري؟</div>
          <span class="flip-hint">اضغطي لقراءة الجواب</span>
        </button>

        <button
          type="button"
          class="flip-card"
          data-open="false"
          data-front="جملة ما بملّ من قولها"
          data-back="وجودك نعمة، وضحكتك لحالها بتكفي لتعدل مزاج يوم كامل."
        >
          <div class="flip-title">البطاقة الثانية</div>
          <div class="flip-body">جملة ما بملّ من قولها</div>
          <span class="flip-hint">اضغطي لقراءة الجواب</span>
        </button>

        <button
          type="button"
          class="flip-card"
          data-open="false"
          data-front="أمنيتي إلك هالسنة"
          data-back="توصلي لكل حلم تعبتي عشانه، وتكون أيامك الجاية أسهل وأحلى من كل اللي راح."
        >
          <div class="flip-title">البطاقة الثالثة</div>
          <div class="flip-body">أمنيتي إلك هالسنة</div>
          <span class="flip-hint">اضغطي لقراءة الجواب</span>
        </button>
      </div>
    </section>

    <!-- 5. رسالة -->
    <section class="card">
      <div class="section-head">
        <h2>كلمة أخيرة</h2>
        <span class="section-num">04</span>
      </div>
      <div class="letter">يا شاهد، هالصفحة مجرد ذكرى صغيرة بتقولك إنك دايماً بالبال، وإنو كل سنة وأنتِ أجمل وأقوى وأقرب للخير.</div>
      <div class="signature">— من قلب بيتمنالك كل الخير</div>
    </section>

    <!-- 6. زر الاحتفال -->
    <section class="card">
      <button type="button" class="celebrate-btn" id="celebrateBtn">
        اضغطي للاحتفال 🎉
      </button>
      <div class="celebrate-panel" id="celebratePanel">
        <h3>ينعاد عليكي بالخير يا وجه الخير ✨</h3>
        <p>عقبال المية بصحة وسلامة وراحة بال، والله يديم ضحكتك.</p>
      </div>
    </section>
  </main>

  <script>
    // العد التنازلي لـ 31 أيار القادم
    function tickCountdown() {
      const now = new Date();
      let year = now.getFullYear();
      let target = new Date(year, 4, 31, 0, 0, 0);
      if (now > target) {
        target = new Date(year + 1, 4, 31, 0, 0, 0);
      }
      const diff = Math.max(0, target - now);

      const d = Math.floor(diff / 86400000);
      const h = Math.floor((diff / 3600000) % 24);
      const m = Math.floor((diff / 60000) % 60);
      const s = Math.floor((diff / 1000) % 60);

      document.getElementById('cd-days').textContent = String(d).padStart(2, '0');
      document.getElementById('cd-hours').textContent = String(h).padStart(2, '0');
      document.getElementById('cd-mins').textContent = String(m).padStart(2, '0');
      document.getElementById('cd-secs').textContent = String(s).padStart(2, '0');
    }
    tickCountdown();
    setInterval(tickCountdown, 1000);

    // قلب البطاقات بسلاسة وبدون تكبير
    document.querySelectorAll('.flip-card').forEach((card) => {
      card.addEventListener('click', () => {
        const isOpen = card.dataset.open === 'true';
        const body = card.querySelector('.flip-body');
        const hint = card.querySelector('.flip-hint');

        body.style.opacity = '0';
        setTimeout(() => {
          if (isOpen) {
            body.textContent = card.dataset.front;
            hint.textContent = 'اضغطي لقراءة الجواب';
            card.dataset.open = 'false';
            card.classList.remove('is-open');
          } else {
            body.textContent = card.dataset.back;
            hint.textContent = 'اضغطي للرجوع';
            card.dataset.open = 'true';
            card.classList.add('is-open');
          }
          body.style.opacity = '1';
        }, 160);
      });
    });

    // زر الاحتفال
    const celebrateBtn = document.getElementById('celebrateBtn');
    const celebratePanel = document.getElementById('celebratePanel');
    const fxLayer = document.getElementById('fx-layer');
    const items = ['🎉', '✨', '🤍', '🌸', '💖', '🎈'];

    celebrateBtn.addEventListener('click', () => {
      celebratePanel.classList.add('show');

      for (let i = 0; i < 42; i++) {
        const el = document.createElement('span');
        el.className = 'fx-item';
        el.textContent = items[i % items.length];
        el.style.left = (Math.random() * 96) + 'vw';
        el.style.animationDuration = (3.2 + Math.random() * 2.2) + 's';
        el.style.animationDelay = (Math.random() * 0.8) + 's';
        fxLayer.appendChild(el);

        setTimeout(() => el.remove(), 6500);
      }
    });
  </script>
</body>
</html>
