
<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>PROJECT 2027</title>

  <style>
    * {
      box-sizing: border-box;
    }

    body {
      margin: 0;
      min-height: 100vh;
      background: #030806;
      color: #39ff88;
      font-family: "Courier New", monospace;
      display: flex;
      justify-content: center;
      align-items: center;
      padding: 25px;
      overflow: hidden;
    }

    body::before {
      content: "";
      position: fixed;
      inset: 0;
      background: repeating-linear-gradient(
        transparent 0px,
        rgba(57, 255, 136, 0.035) 1px,
        transparent 2px,
        transparent 4px
      );
      pointer-events: none;
    }

    .container {
      width: 100%;
      max-width: 720px;
      border: 1px solid #176b3d;
      padding: 35px 25px;
      background: rgba(0, 12, 6, 0.94);
      box-shadow: 0 0 35px rgba(0, 255, 100, 0.12);
      text-align: center;
      position: relative;
      overflow: hidden;
    }

    /* EFFET SCANNER */

    .scanner {
      position: absolute;
      left: 0;
      right: 0;
      top: -3px;
      height: 2px;
      background: #39ff88;
      box-shadow:
        0 0 10px #39ff88,
        0 0 25px #39ff88;
      opacity: 0;
      pointer-events: none;
      z-index: 5;
    }

    .scanner.active {
      opacity: 1;
      animation: scan 3s linear 2;
    }

    @keyframes scan {
      0% {
        top: 0;
        opacity: 0;
      }
      10% {
        opacity: 1;
      }
      90% {
        opacity: 1;
      }
      100% {
        top: 100%;
        opacity: 0;
      }
    }

    .top {
      font-size: 12px;
      letter-spacing: 3px;
      color: #6abf8b;
      margin-bottom: 35px;
    }

    h1 {
      font-size: clamp(25px, 6vw, 42px);
      letter-spacing: 5px;
      margin: 0 0 12px;
      text-shadow: 0 0 15px #39ff88;
      position: relative;
    }

    /* EFFET GLITCH */

    h1.glitch {
      animation: glitch 0.8s steps(2, end) 2;
    }

    @keyframes glitch {
      0%, 100% {
        transform: translateX(0);
        text-shadow: 0 0 15px #39ff88;
      }
      20% {
        transform: translateX(-2px);
        text-shadow: 2px 0 #ffffff, -2px 0 #00ff88;
      }
      40% {
        transform: translateX(2px);
        text-shadow: -2px 0 #ffffff, 2px 0 #00ff88;
      }
      60% {
        transform: translateX(-1px);
      }
      80% {
        transform: translateX(1px);
      }
    }

    .identity {
      font-size: 14px;
      letter-spacing: 3px;
      margin: 25px 0;
    }

    .status {
      color: #ff3b3b;
      font-size: 12px;
      letter-spacing: 2px;
      margin: 30px 0;
      animation: blink 1.2s infinite;
      transition: color 0.6s ease;
    }

    .status.connected {
      color: #39ff88;
      animation: none;
      text-shadow: 0 0 12px #39ff88;
    }

    .countdown {
      display: flex;
      justify-content: center;
      gap: 12px;
      flex-wrap: wrap;
      margin: 35px 0;
    }

    .unit {
      border: 1px solid #176b3d;
      min-width: 105px;
      padding: 18px 12px;
      background: rgba(0, 255, 100, 0.035);
    }

    .number {
      font-size: clamp(30px, 7vw, 42px);
      text-shadow: 0 0 12px #39ff88;
    }

    .label {
      font-size: 10px;
      letter-spacing: 2px;
      margin-top: 10px;
      color: #80c99d;
    }

    /* BARRE DE CHARGEMENT */

    .loading-area {
      margin: 25px auto 30px;
      max-width: 420px;
      text-align: left;
    }

    .loading-text {
      display: flex;
      justify-content: space-between;
      font-size: 10px;
      letter-spacing: 1px;
      color: #75bd8e;
      margin-bottom: 9px;
    }

    .loading-track {
      height: 5px;
      border: 1px solid #176b3d;
      background: rgba(0, 255, 100, 0.05);
      overflow: hidden;
    }

    .loading-bar {
      width: 0%;
      height: 100%;
      background: #39ff88;
      box-shadow: 0 0 12px #39ff88;
      transition: width 0.08s linear;
    }

    .terminal {
      text-align: left;
      color: #75bd8e;
      font-size: 12px;
      line-height: 2;
      border-top: 1px solid #176b3d;
      padding-top: 20px;
      margin-top: 30px;
    }

    .terminal-line {
      min-height: 24px;
      white-space: pre-wrap;
    }

    .cursor {
      display: inline-block;
      width: 8px;
      height: 14px;
      background: #39ff88;
      vertical-align: middle;
      animation: blink 1s infinite;
      box-shadow: 0 0 8px #39ff88;
    }

    .footer {
      margin-top: 30px;
      font-size: 10px;
      color: #397c52;
      letter-spacing: 2px;
    }

    @keyframes blink {
      50% {
        opacity: 0;
      }
    }
  </style>
</head>

<body>
  <main class="container">

    <div class="scanner" id="scanner"></div>

    <div class="top">SECURE CONNECTION // ENCRYPTED</div>

    <h1 id="title">PROJECT 2027</h1>

    <div class="identity">
      OPERATIVE-2027
    </div>

    <div class="status" id="status">
      ● CLASSIFIED MISSION — ACCESS RESTRICTED
    </div>

    <div class="countdown">
      <div class="unit">
        <div class="number" id="days">---</div>
        <div class="label">DAYS</div>
      </div>

      <div class="unit">
        <div class="number" id="hours">--</div>
        <div class="label">HOURS</div>
      </div>

      <div class="unit">
        <div class="number" id="minutes">--</div>
        <div class="label">MINUTES</div>
      </div>

      <div class="unit">
        <div class="number" id="seconds">--</div>
        <div class="label">SECONDS</div>
      </div>
    </div>

    <!-- BARRE DE CHARGEMENT -->

    <div class="loading-area">
      <div class="loading-text">
        <span>ESTABLISHING SECURE CONNECTION...</span>
        <span id="percentage">0%</span>
      </div>

      <div class="loading-track">
        <div class="loading-bar" id="loadingBar"></div>
      </div>
    </div>

    <!-- TERMINAL -->

    <div class="terminal" id="terminal">
      <div class="terminal-line"></div>
      <div class="terminal-line"></div>
      <div class="terminal-line"></div>
      <div class="terminal-line"></div>
      <div class="terminal-line"></div>
    </div>

    <div class="footer">
      UNAUTHORIZED ACCESS IS PROHIBITED
    </div>

  </main>

  <script>

    // COMPTE À REBOURS
    // 3 juillet 2027 à minuit, heure de Genève.

    const target = Date.UTC(2027, 6, 2, 22, 0, 0);

    function updateCountdown() {
      const now = Date.now();
      const distance = target - now;

      if (distance <= 0) {
        document.getElementById("days").textContent = "000";
        document.getElementById("hours").textContent = "00";
        document.getElementById("minutes").textContent = "00";
        document.getElementById("seconds").textContent = "00";
        return;
      }

      const days = Math.floor(distance / (1000 * 60 * 60 * 24));
      const hours = Math.floor((distance / (1000 * 60 * 60)) % 24);
      const minutes = Math.floor((distance / (1000 * 60)) % 60);
      const seconds = Math.floor((distance / 1000) % 60);

      document.getElementById("days").textContent =
        String(days).padStart(3, "0");

      document.getElementById("hours").textContent =
        String(hours).padStart(2, "0");

      document.getElementById("minutes").textContent =
        String(minutes).padStart(2, "0");

      document.getElementById("seconds").textContent =
        String(seconds).padStart(2, "0");
    }

    updateCountdown();
    setInterval(updateCountdown, 1000);


    // ANIMATION DU DÉMARRAGE

    const title = document.getElementById("title");
    const scanner = document.getElementById("scanner");
    const loadingBar = document.getElementById("loadingBar");
    const percentage = document.getElementById("percentage");
    const status = document.getElementById("status");

    // Petit effet glitch sur le titre

    setTimeout(() => {
      title.classList.add("glitch");
    }, 300);


    // Activation du scanner

    setTimeout(() => {
      scanner.classList.add("active");
    }, 500);


    // Barre de chargement de 0 à 100 %

    let progress = 0;

    setTimeout(() => {

      const loading = setInterval(() => {

        progress++;

        loadingBar.style.width = progress + "%";
        percentage.textContent = progress + "%";

        if (progress >= 100) {
          clearInterval(loading);

          setTimeout(() => {
            startTerminal();
          }, 400);
        }

      }, 25);

    }, 1000);


    // ANIMATION DES CINQ PHRASES

    const messages = [
      "> Initializing secure protocol...",
      "> Scanning operative identity...",
      "> Encryption status: ACTIVE",
      "> Mission details: CLASSIFIED",
      "> Awaiting authorization"
    ];

    const lines = document.querySelectorAll(".terminal-line");

    let currentMessage = 0;

    function startTerminal() {
      typeMessage();
    }

    function typeMessage() {

      if (currentMessage >= messages.length) {

        // Curseur final clignotant

        const cursor = document.createElement("span");
        cursor.className = "cursor";

        lines[lines.length - 1].appendChild(cursor);

        // Changement du statut en vert

        status.textContent = "● CONNECTION ESTABLISHED";
        status.classList.add("connected");

        return;
      }

      const message = messages[currentMessage];
      const line = lines[currentMessage];

      let character = 0;

      const typing = setInterval(() => {

        line.textContent += message.charAt(character);
        character++;

        if (character >= message.length) {

          clearInterval(typing);

          currentMessage++;

          setTimeout(typeMessage, 600);
        }

      }, 35);
    }

  </script>
</body>
</html>
