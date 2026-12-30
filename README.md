<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Dodo Amp — مضخم صوت مباشر</title>
  <style>
    :root {
      --bg: #0e1116;
      --card: #171c24;
      --text: #eef2f7;
      --muted: #9aa7b8;
      --accent: #38bdf8;
      --accent-2: #22c55e;
      --danger: #ef4444;
    }
    * { box-sizing: border-box; font-family: system-ui, -apple-system, sans-serif; }
    body {
      margin: 0;
      min-height: 100vh;
      background: var(--bg);
      color: var(--text);
      display: grid;
      place-items: center;
      padding: 20px;
    }
    .card {
      width: 100%;
      max-width: 460px;
      background: var(--card);
      border: 1px solid #262f3d;
      border-radius: 18px;
      padding: 22px;
      display: grid;
      gap: 16px;
    }
    h1 { margin: 0; font-size: 1.3rem; }
    p { margin: 0; color: var(--muted); font-size: 0.92rem; line-height: 1.5; }
    .status {
      padding: 10px 12px;
      border-radius: 10px;
      background: #10151c;
      border: 1px solid #262f3d;
      font-size: 0.9rem;
    }
    .controls { display: grid; gap: 12px; }
    label { display: grid; gap: 6px; font-size: 0.9rem; }
    .row { display: flex; gap: 10px; flex-wrap: wrap; }
    button {
      flex: 1;
      min-width: 140px;
      padding: 12px 14px;
      border: 0;
      border-radius: 12px;
      font-size: 0.95rem;
      font-weight: 700;
      cursor: pointer;
    }
    #toggleBtn { background: var(--accent-2); color: #07130b; }
    #toggleBtn.active { background: var(--danger); color: #fff; }
    #monitorBtn { background: #263244; color: var(--text); }
    .meter-wrap {
      height: 12px;
      background: #0d1117;
      border-radius: 999px;
      overflow: hidden;
      border: 1px solid #262f3d;
    }
    .meter {
      height: 100%;
      width: 0%;
      background: linear-gradient(90deg, var(--accent-2), var(--accent));
      transition: width 80ms linear;
    }
  </style>
</head>
<body>
  <main class="card">
    <h1>Dodo Amp — مضخم الميكروفون</h1>
    <p>مراقبة صوتية مباشرة مع تضخيم، جهير (Bass)، وصدى خفيف. استخدم سماعة أذن أو رأس لتجنب الصفير.</p>

    <div id="status" class="status">الحالة: متوقف</div>
    <div class="meter-wrap"><div id="meter" class="meter"></div></div>

    <div class="row">
      <button id="toggleBtn" type="button">تشغيل الميكروفون</button>
      <button id="monitorBtn" type="button">سماع صوتي: مفعل</button>
    </div>

    <div class="controls">
      <label>
        تضخيم الصوت (Gain): <span id="gainVal">1.5x</span>
        <input id="gain" type="range" min="0.5" max="4" step="0.1" value="1.5" />
      </label>
      <label>
        الجهير (Bass): <span id="bassVal">4 dB</span>
        <input id="bass" type="range" min="-10" max="15" step="1" value="4" />
      </label>
      <label>
        الصدى (Echo Mix): <span id="echoVal">15%</span>
        <input id="echo" type="range" min="0" max="0.6" step="0.02" value="0.15" />
      </label>
    </div>
  </main>

  <script>
    let ctx, stream, source, gainNode, bassNode, delayNode, feedbackNode, wetGain, monitorGain, analyser, rafId;
    let running = false;
    let monitorEnabled = true;

    const toggleBtn = document.getElementById('toggleBtn');
    const monitorBtn = document.getElementById('monitorBtn');
    const statusEl = document.getElementById('status');
    const meterEl = document.getElementById('meter');

    const gainInput = document.getElementById('gain');
    const bassInput = document.getElementById('bass');
    const echoInput = document.getElementById('echo');

    function updateLabels() {
      document.getElementById('gainVal').textContent = `${Number(gainInput.value).toFixed(1)}x`;
      document.getElementById('bassVal').textContent = `${bassInput.value} dB`;
      document.getElementById('echoVal').textContent = `${Math.round(Number(echoInput.value) * 100)}%`;
      if (gainNode) gainNode.gain.value = Number(gainInput.value);
      if (bassNode) bassNode.gain.value = Number(bassInput.value);
      if (wetGain) wetGain.gain.value = Number(echoInput.value);
    }

    gainInput.addEventListener('input', updateLabels);
    bassInput.addEventListener('input', updateLabels);
    echoInput.addEventListener('input', updateLabels);
    updateLabels();

    monitorBtn.addEventListener('click', () => {
      monitorEnabled = !monitorEnabled;
      monitorBtn.textContent = monitorEnabled ? 'سماع صوتي: مفعل' : 'سماع صوتي: مكتوم';
      if (monitorGain) monitorGain.gain.value = monitorEnabled ? 1 : 0;
    });

    function drawMeter() {
      if (!analyser) return;
      const data = new Uint8Array(analyser.frequencyBinCount);
      analyser.getByteTimeDomainData(data);
      let peak = 0;
      for (let i = 0; i < data.length; i++) {
        const v = Math.abs(data[i] - 128) / 128;
        if (v > peak) peak = v;
      }
      meterEl.style.width = `${Math.min(100, Math.round(peak * 180))}%`;
      rafId = requestAnimationFrame(drawMeter);
    }

    async function startAmp() {
      try {
        const AudioCtx = window.AudioContext || window.webkitAudioContext;
        ctx = new AudioCtx();
        stream = await navigator.mediaDevices.getUserMedia({
          audio: { echoCancellation: true, noiseSuppression: true, autoGainControl: false }
        });

        source = ctx.createMediaStreamSource(stream);
        gainNode = ctx.createGain();
        bassNode = ctx.createBiquadFilter();
        bassNode.type = 'lowshelf';
        bassNode.frequency.value = 180;

        delayNode = ctx.createDelay(1.0);
        delayNode.delayTime.value = 0.22;
        feedbackNode = ctx.createGain();
        feedbackNode.gain.value = 0.3;
        wetGain = ctx.createGain();

        monitorGain = ctx.createGain();
        monitorGain.gain.value = monitorEnabled ? 1 : 0;

        analyser = ctx.createAnalyser();
        analyser.fftSize = 256;

        updateLabels();

        source.connect(gainNode);
        gainNode.connect(bassNode);
        bassNode.connect(analyser);

        // مسار مباشر
        bassNode.connect(monitorGain);
        monitorGain.connect(ctx.destination);

        // مسار الصدى
        bassNode.connect(delayNode);
        delayNode.connect(feedbackNode);
        feedbackNode.connect(delayNode);
        delayNode.connect(wetGain);
        wetGain.connect(monitorGain);

        running = true;
        toggleBtn.textContent = 'إيقاف الميكروفون';
        toggleBtn.classList.add('active');
        statusEl.textContent = 'الحالة: يعمل (مباشر)';
        drawMeter();
      } catch (err) {
        status
