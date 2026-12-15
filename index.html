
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
    }

    .footer {
      margin-top: 30px;
      font-size: 10px;
      color: #397c52;
      letter-spacing: 2px;
    }

    @keyframes blink {
      50% { opacity: 0; }
    }
  </style>
</head>

<body>
  <main class="container">
    <div class="top">SECURE CONNECTION // ENCRYPTED</div>

    <h1>PROJECT 2027</h1>

    <div class="identity">
      OPERATIVE-2027
    </div>

    <div class="status">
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
    // Date cible : 3 juillet 2027 à minuit, heure de Genève.
    // Le calcul tient compte automatiquement du fuseau Europe/Zurich.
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

    // ANIMATION DU TERMINAL
    const messages = [
      "> Initializing secure protocol...",
      "> Scanning operative identity...",
      "> Encryption status: ACTIVE",
      "> Mission details: CLASSIFIED",
      "> Awaiting authorization"
    ];

    const lines = document.querySelectorAll(".terminal-line");

    let currentMessage = 0;

    function typeMessage() {
      if (currentMessage >= messages.length) {
        const cursor = document.createElement("span");
        cursor.className = "cursor";
        lines[lines.length - 1].appendChild(cursor);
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

    // Petite pause avant le début de l'animation
    setTimeout(typeMessage, 1000);

  </script>
</body>
</html>
