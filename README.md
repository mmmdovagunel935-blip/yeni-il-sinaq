<!DOCTYPE html>
<html lang="az">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Yeni iliniz mübarək — 2027</title>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body {
      min-height: 100vh;
      display: grid;
      place-items: center;
      background: radial-gradient(circle at top, #1b3b6f, #090d16 75%);
      color: #fff;
      font-family: system-ui, -apple-system, sans-serif;
      padding: 20px;
      overflow: hidden;
    }
    .snow {
      position: fixed;
      inset: 0;
      pointer-events: none;
      z-index: 0;
    }
    .flake {
      position: absolute;
      top: -20px;
      color: rgba(255, 255, 255, 0.85);
      animation: fall linear infinite;
    }
    @keyframes fall {
      to { transform: translateY(110vh); }
    }
    .card {
      position: relative;
      z-index: 1;
      width: 100%;
      max-width: 440px;
      text-align: center;
      background: rgba(255, 255, 255, 0.08);
      backdrop-filter: blur(10px);
      border: 1px solid rgba(255, 255, 255, 0.16);
      border-radius: 22px;
      padding: 32px 24px;
    }
    h1 { font-size: 2rem; color: #ffd166; margin-bottom: 10px; }
    p { font-size: 1rem; color: #e2e8f0; line-height: 1.5; margin-bottom: 20px; }
    .countdown {
      font-size: 1.15rem;
      font-weight: 700;
      background: rgba(0, 0, 0, 0.25);
      border-radius: 12px;
      padding: 12px;
      margin-bottom: 18px;
    }
    button {
      padding: 12px 18px;
      border: none;
      border-radius: 12px;
      background: #ffd166;
      color: #090d16;
      font-weight: 700;
      font-size: 0.98rem;
      cursor: pointer;
    }
  </style>
</head>
<body>
  <div class="snow" id="snow"></div>
  <div class="card">
    <h1>2027 Yeni İliniz Mübarək!</h1>
    <p>Yeni il sizə sağlamlıq, sevinc, ruzi və uğur gətirsin.</p>
    <div class="countdown" id="countdown">2027-yə: hesablanır...</div>
    <button id="musicBtn" type="button">Musiqini başlat</button>
  </div>

  <script>
    const snowEl = document.getElementById("snow");
    for (let i = 0; i < 24; i++) {
      const f = document.createElement("div");
      f.className = "flake";
      f.textContent = "❄";
      f.style.left = Math.random() * 100 + "vw";
      f.style.fontSize = (12 + Math.random() * 14) + "px";
      f.style.animationDuration = (6 + Math.random() * 8) + "s";
      f.style.animationDelay = (-Math.random() * 10) + "s";
      snowEl.appendChild(f);
    }

    const target = new Date("2027-01-01T00:00:00").getTime();
    const cdEl = document.getElementById("countdown");
    function updateCountdown() {
      const diff = target - Date.now();
      if (diff <= 0) {
        cdEl.textContent = "2027 Mübarək!";
        return;
      }
      const d = Math.floor(diff / 86400000);
      const h = Math.floor((diff / 3600000) % 24);
      const m = Math.floor((diff / 60000) % 60);
      const s = Math.floor((diff / 1000) % 60);
      cdEl.textContent = `2027-yə: ${d}g ${h}s ${m}d ${s}san`;
    }
    updateCountdown();
    setInterval(updateCountdown, 1000);

    let audioCtx = null;
    let timer = null;
    const notes = [523.25, 659.25, 783.99, 659.25, 587.33, 783.99];
    let idx = 0;
    const btn = document.getElementById("musicBtn");

    function playTone(freq) {
      if (!audioCtx) return;
      const osc = audioCtx.createOscillator();
      const gain = audioCtx.createGain();
      osc.type = "triangle";
      osc.frequency.value = freq;
      gain.gain.setValueAtTime(0.06, audioCtx.currentTime);
      gain.gain.exponentialRampToValueAtTime(0.001, audioCtx.currentTime + 0.35);
      osc.connect(gain);
      gain.connect(audioCtx.destination);
      osc.start();
      osc.stop(audioCtx.currentTime + 0.36);
    }

    btn.addEventListener("click", () => {
      if (!timer) {
        audioCtx = audioCtx || new (window.AudioContext || window.webkitAudioContext)();
        if (audioCtx.state === "suspended") audioCtx.resume();
        playTone(notes[idx % notes.length]);
        idx++;
        timer = setInterval(() => {
          playTone(notes[idx % notes.length]);
          idx++;
        }, 450);
        btn.textContent = "Musiqini dayandır";
      } else {
        clearInterval(timer);
        timer = null;
        btn.textContent = "Musiqini başlat";
      }
    });
  </script>
</body>
</html>
