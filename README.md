<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Arduino Player - Kesempatan Kedua</title>
  <style>
    body {
      font-family: system-ui, -apple-system, sans-serif;
      background: #0f172a;
      color: #f8fafc;
      display: flex;
      justify-content: center;
      align-items: center;
      min-height: 100vh;
      margin: 0;
    }
    .card {
      background: #1e293b;
      padding: 2rem;
      border-radius: 16px;
      box-shadow: 0 10px 25px rgba(0,0,0,0.4);
      max-width: 420px;
      width: 90%;
      text-align: center;
    }
    h1 { font-size: 1.4rem; margin-bottom: 0.25rem; }
    p.artist { color: #94a3b8; margin-top: 0; margin-bottom: 1.5rem; }
    .lyrics {
      background: #0f172a;
      padding: 1rem;
      border-radius: 10px;
      font-size: 0.9rem;
      line-height: 1.6;
      color: #cbd5e1;
      margin-bottom: 1.5rem;
    }
    .btn-group {
      display: flex;
      flex-direction: column;
      gap: 0.75rem;
    }
    button {
      padding: 0.85rem 1.2rem;
      font-size: 1rem;
      font-weight: 600;
      border: none;
      border-radius: 10px;
      cursor: pointer;
      transition: opacity 0.2s;
    }
    button:hover { opacity: 0.9; }
    .btn-connect { background: #3b82f6; color: white; }
    .btn-play { background: #10b981; color: white; }
    .btn-stop { background: #ef4444; color: white; }
    .status {
      margin-top: 1.2rem;
      font-size: 0.85rem;
      color: #38bdf8;
    }
  </style>
</head>
<body>

<div class="card">
  <h1>Kesempatan Kedua</h1>
  <p class="artist">Tangga — Arduino Uno Buzzer Player</p>

  <div class="lyrics">
    "Andai saja aku masih punya kesempatan kedua<br>
    Pasti akan kuhapuskan lukamu<br>
    Menjagamu, memberimu segenap cinta"
  </div>

  <div class="btn-group">
    <button class="btn-connect" onclick="connectArduino()">1. Hubungkan Arduino (USB)</button>
    <button class="btn-play" onclick="playSong()">2. Putar Lagu (Arduino + Browser)</button>
    <button class="btn-stop" onclick="stopSong()">3. Hentikan Lagu</button>
  </div>

  <div class="status" id="status">Status: Belum terhubung ke Arduino</div>
</div>

<script>
  let port, writer;
  let audioCtx = null;
  let isBrowserPlaying = false;
  let playTimeout = null;

  const melody = [
    330, 440, 494, 523, 494, 440, 392, 440, 330, 294,
    262, 294, 330, 349, 330, 294, 330, 0,
    330, 440, 494, 523, 494, 440, 392, 440, 330, 294,
    262, 294, 330, 392, 349, 330, 294, 262, 247, 220
  ];

  const durations = [
    8, 8, 8, 4, 8, 8, 8, 8, 4, 4,
    8, 8, 8, 4, 8, 8, 2, 8,
    8, 8, 8, 4, 8, 8, 8, 8, 4, 4,
    8, 8, 8, 4, 8, 8, 8, 8, 4, 2
  ];

  async function connectArduino() {
    if (!("serial" in navigator)) {
      document.getElementById("status").innerText = "Browser tidak mendukung Web Serial. Gunakan Chrome/Edge.";
      return;
    }
    try {
      port = await navigator.serial.requestPort();
      await port.open({ baudRate: 9600 });
      writer = port.writable.getWriter();
      document.getElementById("status").innerText = "Status: Terhubung ke Arduino Uno!";
    } catch (err) {
      document.getElementById("status").innerText = "Gagal terhubung: " + err.message;
    }
  }

  async function sendCommand(cmd) {
    if (writer) {
      const data = new TextEncoder().encode(cmd);
      await writer.write(data);
    }
  }

  function playNoteBrowser(index) {
    if (!isBrowserPlaying || index >= melody.length) {
      isBrowserPlaying = false;
      return;
    }

    const freq = melody[index];
    const durationMs = 1200 / durations[index];

    if (freq > 0) {
      const osc = audioCtx.createOscillator();
      const gain = audioCtx.createGain();
      osc.type = "square"; // Karakter suara mirip buzzer
      osc.frequency.value = freq;
      gain.gain.value = 0.08;
      osc.connect(gain);
      gain.connect(audioCtx.destination);
      osc.start();
      osc.stop(audioCtx.currentTime + (durationMs / 1000));
    }

    playTimeout = setTimeout(() => playNoteBrowser(index + 1), durationMs * 1.3);
  }

  async function playSong() {
    stopSong();
    await sendCommand("P");

    if (!audioCtx) {
      audioCtx = new (window.AudioContext || window.webkitAudioContext)();
    }
    isBrowserPlaying = true;
    playNoteBrowser(0);
    document.getElementById("status").innerText = "Status: Memutar lagu...";
  }

  async function stopSong() {
    isBrowserPlaying = false;
    clearTimeout(playTimeout);
    await sendCommand("S");
    document.getElementById("status").innerText = "Status: Lagu dihentikan.";
  }
</script>

</body>
</html>

