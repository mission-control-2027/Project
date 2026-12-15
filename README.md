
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
    padding: 25px 15px;
    overflow-x: hidden;
}

body::before {
    content: "";
    position: fixed;
    inset: 0;
    background: repeating-linear-gradient(
        transparent 0px,
        rgba(57, 255, 136, 0.025) 1px,
        transparent 2px,
        transparent 4px
    );
    pointer-events: none;
    z-index: 5;
}

.scanline {
    position: fixed;
    top: -100%;
    left: 0;
    width: 100%;
    height: 100px;
    background: linear-gradient(
        transparent,
        rgba(57, 255, 136, 0.06),
        transparent
    );
    animation: scan 7s linear infinite;
    pointer-events: none;
}

@keyframes scan {
    to {
        top: 100%;
    }
}

.container {
    width: 100%;
    max-width: 760px;
    border: 1px solid rgba(57, 255, 136, 0.45);
    padding: 35px 30px;
    box-shadow:
        0 0 25px rgba(57, 255, 136, 0.08),
        inset 0 0 25px rgba(57, 255, 136, 0.025);
    position: relative;
    z-index: 2;
}

.top-label {
    font-size: 11px;
    letter-spacing: 3px;
    color: rgba(57, 255, 136, 0.55);
    text-align: center;
    margin-bottom: 25px;
}

h1 {
    font-size: clamp(30px, 7vw, 55px);
    text-align: center;
    letter-spacing: 5px;
    margin: 0 0 10px;
    text-shadow: 0 0 15px rgba(57, 255, 136, 0.5);
    animation: glitch 4s infinite;
}

@keyframes glitch {
    0%, 94%, 100% {
        transform: translate(0);
    }
    95% {
        transform: translate(2px, -1px);
    }
    96% {
        transform: translate(-2px, 1px);
    }
    97% {
        transform: translate(1px, 0);
    }
}

.subtitle {
    text-align: center;
    color: rgba(57, 255, 136, 0.6);
    font-size: 12px;
    letter-spacing: 3px;
    margin-bottom: 40px;
}

.section-title {
    font-size: 12px;
    letter-spacing: 2px;
    color: rgba(57, 255, 136, 0.7);
    margin-bottom: 15px;
}

.countdown-box {
    border: 1px solid rgba(57, 255, 136, 0.25);
    padding: 25px 15px;
    margin-bottom: 35px;
    text-align: center;
    background: rgba(57, 255, 136, 0.025);
}

.countdown {
    display: flex;
    justify-content: center;
    gap: 18px;
    flex-wrap: wrap;
}

.time-unit {
    min-width: 75px;
}

.time-number {
    display: block;
    font-size: clamp(27px, 6vw, 40px);
    font-weight: bold;
    text-shadow: 0 0 12px rgba(57, 255, 136, 0.5);
}

.time-label {
    display: block;
    font-size: 10px;
    letter-spacing: 2px;
    color: rgba(57, 255, 136, 0.55);
    margin-top: 8px;
}

.timezone {
    margin-top: 20px;
    font-size: 10px;
    letter-spacing: 2px;
    color: rgba(57, 255, 136, 0.45);
}

.progress-area {
    margin-bottom: 35px;
}

.progress-label {
    display: flex;
    justify-content: space-between;
    font-size: 10px;
    color: rgba(57, 255, 136, 0.6);
    margin-bottom: 8px;
}

.progress-bar {
    width: 100%;
    height: 5px;
    border: 1px solid rgba(57, 255, 136, 0.3);
}

.progress-fill {
    height: 100%;
    width: 0%;
    background: #39ff88;
    box-shadow: 0 0 10px #39ff88;
    animation: loading 4s ease-in-out forwards;
}

@keyframes loading {
    to {
        width: 100%;
    }
}

.terminal {
    border: 1px solid rgba(57, 255, 136, 0.25);
    padding: 20px;
    background: rgba(0, 0, 0, 0.3);
    min-height: 190px;
}

.terminal-header {
    font-size: 10px;
    letter-spacing: 2px;
    color: rgba(57, 255, 136, 0.45);
    padding-bottom: 15px;
    border-bottom: 1px solid rgba(57, 255, 136, 0.15);
    margin-bottom: 15px;
}

.terminal-lines {
    font-size: 13px;
    line-height: 2;
    min-height: 115px;
}

.terminal-line {
    min-height: 25px;
}

.cursor {
    display: inline-block;
    width: 8px;
    height: 14px;
    background: #39ff88;
    margin-left: 4px;
    vertical-align: middle;
    animation: blink 1s steps(2, start) infinite;
}

@keyframes blink {
    to {
        visibility: hidden;
    }
}

.access-area {
    display: flex;
    justify-content: flex-end;
    margin-top: 20px;
    min-height: 45px;
}

.request-button {
    background: transparent;
    border: 1px solid #39ff88;
    color: #39ff88;
    font-family: inherit;
    font-size: 12px;
    letter-spacing: 2px;
    padding: 13px 20px;
    cursor: pointer;
    opacity: 0;
    visibility: hidden;
    transition: background 0.3s, color 0.3s, opacity 0.5s;
}

.request-button.ready {
    opacity: 1;
    visibility: visible;
    animation: subtleBlink 3s ease-in-out infinite;
}

.request-button:hover {
    background: #39ff88;
    color: #030806;
}

@keyframes subtleBlink {
    0%, 100% {
        box-shadow: 0 0 8px rgba(57, 255, 136, 0.08);
    }
    50% {
        box-shadow: 0 0 13px rgba(57, 255, 136, 0.22);
    }
}

.response-panel {
    display: none;
    margin-top: 30px;
    padding: 25px 20px;
    text-align: center;
    animation: appear 0.6s ease;
}

@keyframes appear {
    from {
        opacity: 0;
        transform: translateY(8px);
    }
    to {
        opacity: 1;
        transform: translateY(0);
    }
}

.denied-panel {
    border: 1px solid #ff4545;
    color: #ff4545;
    background: rgba(255, 0, 0, 0.035);
}

.granted-panel {
    border: 1px solid #39ff88;
    color: #39ff88;
    background: rgba(57, 255, 136, 0.035);
}

.panel-title {
    font-size: 21px;
    letter-spacing: 3px;
    margin-bottom: 20px;
    text-shadow: 0 0 12px currentColor;
}

.panel-text {
    font-size: 12px;
    line-height: 2;
    letter-spacing: 1px;
}

.panel-date {
    margin-top: 20px;
    font-size: 13px;
    font-weight: bold;
    letter-spacing: 2px;
}

.message-button {
    margin-top: 25px;
    background: transparent;
    border: 1px solid #39ff88;
    color: #39ff88;
    font-family: inherit;
    font-size: 11px;
    letter-spacing: 2px;
    padding: 13px 18px;
    cursor: pointer;
    transition: 0.3s;
}

.message-button:hover {
    background: #39ff88;
    color: #030806;
}

.personal-message {
    display: none;
    margin-top: 25px;
    padding: 30px 25px;
    border: 1px dashed rgba(57, 255, 136, 0.5);
    color: #39ff88;
    font-size: 13px;
    line-height: 2;
    text-align: left;
    white-space: pre-line;
    overflow-wrap: break-word;
    animation: appear 0.6s ease;
}

.footer {
    margin-top: 35px;
    text-align: center;
    font-size: 9px;
    letter-spacing: 2px;
    color: rgba(57, 255, 136, 0.3);
}

@media (max-width: 500px) {
    .container {
        padding: 25px 17px;
    }

    .countdown {
        gap: 15px 8px;
    }

    .time-unit {
        min-width: 65px;
    }

    .terminal {
        padding: 15px;
    }

    .terminal-lines {
        font-size: 11px;
    }

    .access-area {
        justify-content: center;
    }

    .request-button {
        width: 100%;
    }
}
</style>
</head>

<body>

<div class="scanline"></div>

<main class="container">

    <div class="top-label">
        SECURE CONNECTION // ENCRYPTED CHANNEL
    </div>

    <h1>PROJECT 2027</h1>

    <div class="subtitle">
        A NEW MISSION IS APPROACHING
    </div>

    <div class="section-title">
        // TEMPORAL COUNTDOWN
    </div>

    <section class="countdown-box">

        <div class="countdown">
            <div class="time-unit">
                <span class="time-number" id="days">000</span>
                <span class="time-label">DAYS</span>
            </div>

            <div class="time-unit">
                <span class="time-number" id="hours">00</span>
                <span class="time-label">HOURS</span>
            </div>

            <div class="time-unit">
                <span class="time-number" id="minutes">00</span>
                <span class="time-label">MINUTES</span>
            </div>

            <div class="time-unit">
                <span class="time-number" id="seconds">00</span>
                <span class="time-label">SECONDS</span>
            </div>
        </div>

        <div class="timezone">
            TARGET TIMEZONE: GENEVA // SWITZERLAND
        </div>

    </section>

    <section class="progress-area">
        <div class="progress-label">
            <span>SYSTEM INITIALIZATION</span>
            <span>100%</span>
        </div>

        <div class="progress-bar">
            <div class="progress-fill"></div>
        </div>
    </section>

    <section class="terminal">

        <div class="terminal-header">
            &gt; SECURE TERMINAL // SYSTEM LOG
        </div>

        <div class="terminal-lines" id="terminalLines"></div>

    </section>

    <div class="access-area">
        <button
            class="request-button"
            id="requestButton"
            onclick="requestAccess()"
        >
            REQUEST ACCESS
        </button>
    </div>

    <section class="response-panel denied-panel" id="deniedPanel">

        <div class="panel-title">
            ACCESS DENIED
        </div>

        <div class="panel-text">
            SECURITY ALERT // REQUEST REJECTED<br>
            CLASSIFIED INFORMATION IS STILL ENCRYPTED<br>
            AUTHORIZATION NOT YET AVAILABLE
        </div>

        <div class="panel-date">
            25.12.2026 — 00:00
        </div>

        <div class="panel-text" style="margin-top:15px;">
            ACCESS AVAILABLE AT MIDNIGHT<br>
            // LISBON TIME
        </div>

    </section>

    <section class="response-panel granted-panel" id="grantedPanel">

        <div class="panel-title">
            ACCESS GRANTED
        </div>

        <div class="panel-text">
            SYSTEM AUTHORIZATION: CONFIRMED<br>
            CHRISTMAS PROTOCOL: ACTIVATED<br>
            CLASSIFIED INFORMATION: UNLOCKED
        </div>

        <div class="panel-date">
            THE MISSION CAN BEGIN.
        </div>

        <div class="panel-text" style="margin-top:12px;">
            WELCOME, OPERATIVE.
        </div>

        <button
            class="message-button"
            onclick="openMessage()"
        >
            OPEN CLASSIFIED MESSAGE
        </button>

    </section>



<section class="personal-message" id="personalMessage">
    <div id="typedMessage"></div>
    <span class="cursor" id="messageCursor"></span>
</section>

<div id="messageSource" style="display:none;">

<p><strong>Mon choupi d'amour,</strong></p>

<p>Je sais que je ne suis pas toujours la personne qui t'encourage le plus à multiplier les activités, les séances de sport et tous les projets qui rythment ton quotidien. Il faut dire que toutes ces choses te prennent du temps, et que, de mon côté, je cherche toujours à en avoir davantage pour pouvoir en passer le plus possible avec toi.</p>

<p>Mais tu le sais bien, la fan numéro un que tu pourras avoir dans ta vie, ce sera toujours moi. Je serai ta plus grande supportrice et je serai là pour t'encourager et te soutenir tout au long de ta vie.</p>

<p>Parce que tes projets sont aussi un peu les miens et que le sport fait pleinement partie de toi, j'ai envie que ce cadeau soit une manière de te montrer que je peux aussi t'encourager à poursuivre tes ambitions et à aller au bout de tes projets. Que je ne suis pas simplement celle qui préférerait toujours te garder auprès d'elle plutôt que de te voir partir faire du sport !</p>

<p>Au-delà de ce cadeau, j'aimerais aussi te dire à quel point j'admire la personne que tu es. Ta manière de prendre soin de toi, de ton corps, de faire attention à ton alimentation, de rester actif et de toujours chercher à te dépasser sont autant de qualités que j'apprécie énormément chez toi. J'aime aussi cette ambition qui t'anime, ton esprit compétiteur, toujours dans la bonne humeur, et cette joie de vivre qui te caractérise tant. Ce sont des choses qui font de toi une personne exceptionnelle et que j'espère te voir conserver tout au long de ta vie. Je te souhaite de continuer à avoir mille projets, de nourrir tes envies, de relever de nouveaux défis et de toujours garder cette belle énergie qui te rend si particulier. Et j'espère avoir la chance de partager encore de très nombreuses années à tes côtés, en te voyant t'épanouir dans tout ce que tu entreprendras.</p>

<p>Je voudrais aussi profiter de cette occasion pour te remercier pour tout ce que tu m'apportes au quotidien. Pour ta douceur, ton amour, toutes tes attentions et tous ces petits moments que tu m'accordes. Je mesure la chance que j'ai de t'avoir à mes côtés et j'espère pouvoir continuer à t'apporter autant de bonheur que tu m'en apportes. Je t'aime profondément et je suis tellement heureuse de pouvoir construire tous ces beaux projets de vie avec toi.</p>

<p>J'espère sincèrement que ce cadeau te plaira et qu'il te permettra de te donner les moyens de réaliser tes ambitions. Je serai bien évidemment là pour t'accompagner tout au long de cette aventure, t'encourager dans les moments plus difficiles et partager avec toi une partie de cette belle préparation. Je me réjouis déjà à l'idée de partager certains entraînements avec toi !</p>

<p>Je te souhaite beaucoup de courage, de motivation et surtout beaucoup de plaisir dans ce nouveau projet.</p>

<p><strong>Je te donne rendez-vous le 3 juillet 2027 pour le triathlon de Genève !</strong></p>

<p><strong>Je t'aime fort ❤️</strong></p>

</div>


    <div class="footer">
        END OF TRANSMISSION // PROJECT 2027
    </div>

</main>

<script>

// ==================================================
// DATE DU COMPTE À REBOURS — NE PAS MODIFIER
// 3 JUILLET 2027 À MINUIT, HEURE DE GENÈVE
// ==================================================

const target = Date.UTC(2027, 6, 2, 22, 0, 0);


// ==================================================
// DATE DE DÉBLOCAGE DE L'ACCÈS
// 25 DÉCEMBRE 2026 À MINUIT, HEURE DE LISBONNE
// ==================================================

const authorizationDate =
    new Date("2026-12-11T00:00:00+00:00").getTime();


// ==================================================
// COMPTE À REBOURS
// ==================================================

function updateCountdown() {

    const now = Date.now();
    const difference = target - now;

    if (difference <= 0) {
        document.getElementById("days").textContent = "000";
        document.getElementById("hours").textContent = "00";
        document.getElementById("minutes").textContent = "00";
        document.getElementById("seconds").textContent = "00";
        return;
    }

    const days = Math.floor(
        difference / (1000 * 60 * 60 * 24)
    );

    const hours = Math.floor(
        (difference / (1000 * 60 * 60)) % 24
    );

    const minutes = Math.floor(
        (difference / (1000 * 60)) % 60
    );

    const seconds = Math.floor(
        (difference / 1000) % 60
    );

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


// ==================================================
// ANIMATION DES CINQ PHRASES DU TERMINAL
// ==================================================

const messages = [
    "> Initializing secure protocol...",
    "> Scanning operative identity...",
    "> Encryption status: ACTIVE",
    "> Mission details: CLASSIFIED",
    "> Awaiting authorization"
];

const terminalLines = document.getElementById("terminalLines");
const requestButton = document.getElementById("requestButton");

let currentMessage = 0;

function typeMessage() {

    if (currentMessage >= messages.length) {

        const cursor = document.createElement("span");
        cursor.className = "cursor";

        terminalLines.lastElementChild.appendChild(cursor);

        // Le bouton apparaît après la cinquième phrase
        setTimeout(() => {
            requestButton.classList.add("ready");
        }, 500);

        return;
    }

    const line = document.createElement("div");
    line.className = "terminal-line";
    terminalLines.appendChild(line);

    const message = messages[currentMessage];
    let character = 0;

    function typeCharacter() {

        if (character < message.length) {

            line.textContent += message.charAt(character);
            character++;

            setTimeout(typeCharacter, 35);

        } else {

            currentMessage++;
            setTimeout(typeMessage, 350);

        }
    }

    typeCharacter();
}


// ==================================================
// DEMARRAGE DE L'ANIMATION DU TERMINAL
// ==================================================

setTimeout(typeMessage, 800);


// ==================================================
// DEMANDE D'ACCÈS
// ==================================================

function requestAccess() {

    const deniedPanel = document.getElementById("deniedPanel");
    const grantedPanel = document.getElementById("grantedPanel");
    const personalMessage = document.getElementById("personalMessage");

    // On masque les anciens panneaux
    deniedPanel.style.display = "none";
    grantedPanel.style.display = "none";
    personalMessage.style.display = "none";

    // Vérification de la date de déblocage
    if (Date.now() >= authorizationDate) {

        grantedPanel.style.display = "block";

    } else {

        deniedPanel.style.display = "block";

    }
}


// ==================================================
// OUVERTURE DU MESSAGE PERSONNEL
// ==================================================


function openMessage() {

    const personalMessage =
        document.getElementById("personalMessage");

    const typedMessage =
        document.getElementById("typedMessage");

    const messageCursor =
        document.getElementById("messageCursor");

    const messageSource =
        document.getElementById("messageSource");

    // Évite de relancer l'écriture si on reclique
    if (personalMessage.dataset.started === "true") {
        return;
    }

    personalMessage.dataset.started = "true";
    personalMessage.style.display = "block";

    // Récupère le texte et les paragraphes
    const paragraphs = Array.from(messageSource.children);

    let paragraphIndex = 0;
    let characterIndex = 0;
    let currentParagraph = null;

    personalMessage.scrollIntoView({
        behavior: "smooth",
        block: "start"
    });

    function typeNextCharacter() {

        if (paragraphIndex >= paragraphs.length) {
            messageCursor.style.display = "none";
            return;
        }

        const sourceParagraph = paragraphs[paragraphIndex];

        if (!currentParagraph) {
            currentParagraph = document.createElement("p");
            typedMessage.appendChild(currentParagraph);
        }

        const sourceHTML = sourceParagraph.innerHTML;
        const plainText = sourceParagraph.textContent;

        if (characterIndex < plainText.length) {

            // Conserve le gras et les autres éléments HTML
            const temporary = document.createElement("div");
            temporary.innerHTML = sourceHTML;

            let remaining = characterIndex + 1;
            const output = document.createDocumentFragment();

            function copyPartial(node, destination) {

                if (node.nodeType === Node.TEXT_NODE) {

                    const amount = Math.min(remaining, node.textContent.length);

                    if (amount > 0) {
                        destination.appendChild(
                            document.createTextNode(
                                node.textContent.slice(0, amount)
                            )
                        );
                        remaining -= amount;
                    }

                } else if (node.nodeType === Node.ELEMENT_NODE) {

                    if (remaining > 0) {
                        const clone = node.cloneNode(false);

                        Array.from(node.childNodes).forEach(child => {
                            if (remaining > 0) {
                                copyPartial(child, clone);
                            }
                        });

                        destination.appendChild(clone);
                    }
                }
            }

            Array.from(temporary.childNodes).forEach(node => {
                if (remaining > 0) {
                    copyPartial(node, output);
                }
            });

            currentParagraph.innerHTML = "";
            currentParagraph.appendChild(output);

            characterIndex++;

            // Défilement progressif pendant l'écriture
            if (characterIndex % 12 === 0) {
                window.scrollTo({
                    top: document.body.scrollHeight,
                    behavior: "smooth"
                });
            }

            setTimeout(typeNextCharacter, 18);

        } else {

            paragraphIndex++;
            characterIndex = 0;
            currentParagraph = null;

            setTimeout(typeNextCharacter, 350);
        }
    }

    typeNextCharacter();
}


</script>

</body>
</html>
