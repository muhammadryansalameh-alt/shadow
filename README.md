<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>سحر المحترفين - لاعبين 🧙‍♂️🧙‍♀️</title>
<style>
  :root {
    --p1-color: #ff3b30;
    --p2-color: #007aff;
    --gold: #ffd700;
    --dark: #1a0033;
  }
  * { margin:0; padding:0; box-sizing:border-box; }
  body {
    font-family: 'Cairo', 'Segoe UI', sans-serif;
    background: linear-gradient(135deg, #1a0033, #4a148c);
    color: white;
    min-height: 100vh;
    overflow: hidden;
  }

  .stars { position: fixed; top: 0; left: 0; width: 100%; height: 100%; pointer-events: none; z-index: 1; }
  .star {
    position: absolute;
    background: white;
    border-radius: 50%;
    animation: twinkle 4s infinite;
  }
  @keyframes twinkle { 0%,100% { opacity: 0.3; } 50% { opacity: 1; transform: scale(1.5); } }

  .container { max-width: 900px; margin: 0 auto; padding: 20px; position: relative; z-index: 10; }

  h1 {
    font-size: 3.5rem;
    text-align: center;
    background: linear-gradient(45deg, #ffd700, #ff6b6b, #9c27b0);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    text-shadow: 0 0 30px rgba(255,215,0,0.5);
  }

  .controls {
    display: flex;
    justify-content: center;
    gap: 15px;
    flex-wrap: wrap;
    margin: 25px 0;
  }
  select, button {
    padding: 12px 24px;
    border: none;
    border-radius: 50px;
    background: rgba(255,255,255,0.1);
    color: white;
    backdrop-filter: blur(10px);
    border: 2px solid rgba(255,255,255,0.2);
    font-size: 1rem;
    cursor: pointer;
    transition: all 0.3s;
  }
  button:hover { background: var(--gold); color: #000; transform: scale(1.05); }

  .player-info {
    display: flex;
    justify-content: center;
    gap: 30px;
    margin: 20px 0;
    flex-wrap: wrap;
  }
  .player {
    background: rgba(0,0,0,0.4);
    padding: 15px 30px;
    border-radius: 20px;
    text-align: center;
    min-width: 180px;
    border: 3px solid transparent;
    transition: all 0.4s;
  }
  .player.active {
    border-color: var(--gold);
    transform: scale(1.1);
    box-shadow: 0 0 30px rgba(255,215,0,0.6);
  }
  .player-score { font-size: 2.5rem; font-weight: bold; }
  .player1 { border-color: var(--p1-color); }
  .player2 { border-color: var(--p2-color); }

  .stats { display: flex; justify-content: center; gap: 20px; flex-wrap: wrap; margin: 20px 0; }
  .stat { background: rgba(255,255,255,0.1); padding: 12px 20px; border-radius: 15px; text-align: center; min-width: 100px; }

  .game-board {
    display: grid;
    gap: 15px;
    max-width: 650px;
    margin: 0 auto;
    padding: 20px;
  }
  .card {
    aspect-ratio: 1;
    perspective: 1000px;
    cursor: pointer;
    position: relative;
    transform-style: preserve-3d;
    transition: transform 0.8s cubic-bezier(0.68, -0.55, 0.27, 1.55);
  }
  .card.flip { transform: rotateY(180deg); }
  .card.match { animation: matchAnim 1s forwards; }

  @keyframes matchAnim {
    0% { transform: scale(1); }
    50% { transform: scale(1.2); box-shadow: 0 0 50px gold; }
    100% { transform: scale(0); opacity: 0; }
  }

  .front, .back {
    position: absolute;
    width: 100%; height: 100%;
    backface-visibility: hidden;
    border-radius: 16px;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 3.5rem;
    box-shadow: 0 8px 25px rgba(0,0,0,0.5);
  }
  .back {
    background: linear-gradient(135deg, #6a1b9a, #ab47bc);
    border: 3px solid var(--gold);
  }
  .front { background: #111; color: white; transform: rotateY(180deg); }

  .win-screen {
    position: fixed;
    top: 0; left: 0; width: 100%; height: 100%;
    background: rgba(0,0,0,0.95);
    display: none;
    align-items: center;
    justify-content: center;
    flex-direction: column;
    z-index: 100;
    backdrop-filter: blur(15px);
  }
  .win-screen.show { display: flex; animation: fadeIn 1s; }
  @keyframes fadeIn { from {opacity:0;} to {opacity:1;} }

  .winner-name {
    font-size: 5rem;
    background: linear-gradient(45deg, gold, #ff6b6b, #9c27b0);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    margin: 20px 0;
  }
</style>
<link href="https://fonts.googleapis.com/css2?family=Cairo:wght@700;900&display=swap" rel="stylesheet">
</head>
<body>

<div class="stars" id="stars"></div>

<div class="container">
  <h1>سحر المحترفين 🪄</h1>
  <p style="text-align:center; font-size:1.3rem;">اعثرا على الأزواج معاً... من الأسرع والأذكى؟</p>

  <div class="controls">
    <select id="mode">
      <option value="single">لاعب واحد</option>
      <option value="duo" selected>لاعبين (دويتو)</option>
    </select>
    <select id="difficulty">
      <option value="easy">سهل 4×4</option>
      <option value="medium" selected>متوسط 4×4</option>
      <option value="hard">صعب 6×6</option>
      <option value="expert">محترف 6×6</option>
    </select>
    <button id="newGame">لعبة جديدة</button>
  </div>

  <!-- معلومات اللاعبين -->
  <div class="player-info">
    <div class="player player1" id="player1">
      <div>اللاعب الأول</div>
      <div class="player-score" id="score1">0</div>
    </div>
    <div class="player player2" id="player2">
      <div>اللاعب الثاني</div>
      <div class="player-score" id="score2">0</div>
    </div>
  </div>

  <div class="stats">
    <div class="stat">
      <span id="moves">0</span> الحركات الكلية
    </div>
    <div class="stat">
      <span id="timer">00:00</span> الوقت
    </div>
  </div>

  <div class="game-board" id="gameBoard"></div>
</div>

<!-- شاشة الفوز -->
<div class="win-screen" id="winScreen">
  <h2 class="winner-name" id="winnerName">مبروك!</h2>
  <p style="font-size:2.5rem; margin:20px 0;">
    الفائز: <span id="finalWinner"></span><br>
    النتيجة: <span id="finalScore1">0</span> - <span id="finalScore2">0</span>
  </p>
  <p style="font-size:1.8rem;">استغرق <span id="finalTime"></span> و <span id="finalMoves"></span> حركة</p>
  <button onclick="document.getElementById('newGame').click()" style="margin-top:30px; padding:15px 40px; font-size:1.3rem;">لعب مرة أخرى</button>
</div>

<audio id="flipSound" src="https://assets.mixkit.co/sfx/preview/mixkit-arcade-game-jump-coin-216.mp3"></audio>
<audio id="matchSound" src="https://assets.mixkit.co/sfx/preview/mixkit-unlock-game-notification-253.mp3"></audio>
<audio id="winSound" src="https://assets.mixkit.co/sfx/preview/mixkit-winning-chimes-2015.mp3"></audio>
<audio id="switchSound" src="https://assets.mixkit.co/sfx/preview/mixkit-fast-small-sweep-transition-166.mp3"></audio>

<script>
const emojis = ['🧙‍♂️','🪄','✨','🔮','🧪','🕯️','🌟','🪐','🌙','⭐','💜','🪬','📜','🗝️','🕸️','🦇','👁️','🏮','🃏','🕊️','⚡','🩸','🕷️','🌕'];

let cards = [];
let flippedCards = [];
let moves = 0;
let seconds = 0;
let timer;
let isProcessing = false;
let currentPlayer = 1;  // 1 أو 2
let scores = {1: 0, 2: 0};

const difficultySettings = {
  easy: { rows: 4, cols: 4, pairs: 8 },
  medium: { rows: 4, cols: 4, pairs: 8 },
  hard: { rows: 6, cols: 6, pairs: 18 },
  expert: { rows: 6, cols: 6, pairs: 18 }
};

function createStars() {
  const stars = document.getElementById('stars');
  for(let i = 0; i < 150; i++) {
    const star = document.createElement('div');
    star.classList.add('star');
    star.style.width = star.style.height = Math.random() * 4 + 1 + 'px';
    star.style.left = Math.random() * 100 + '%';
    star.style.top = Math.random() * 100 + '%';
    star.style.animationDelay = Math.random() * 4 + 's';
    stars.appendChild(star);
  }
}

function updateCurrentPlayerDisplay() {
  document.getElementById('player1').classList.toggle('active', currentPlayer === 1);
  document.getElementById('player2').classList.toggle('active', currentPlayer === 2);
}

function switchPlayer() {
  currentPlayer = currentPlayer === 1 ? 2 : 1;
  updateCurrentPlayerDisplay();
  document.getElementById('switchSound').play();
}

function startTimer() {
  clearInterval(timer);
  timer = setInterval(() => {
    seconds++;
    const m = String(Math.floor(seconds / 60)).padStart(2, '0');
    const s = String(seconds % 60).padStart(2, '0');
    document.getElementById('timer').textContent = `${m}:${s}`;
  }, 1000);
}

function createCards() {
  const difficulty = document.getElementById('difficulty').value;
  const { cols, pairs: neededPairs } = difficultySettings[difficulty];
  const mode = document.getElementById('mode').value;

  document.getElementById('gameBoard').style.gridTemplateColumns = `repeat(${cols}, 1fr)`;

  const selectedEmojis = emojis.slice(0, neededPairs);
  const cardValues = [...selectedEmojis, ...selectedEmojis];
  // خلط
  for (let i = cardValues.length - 1; i > 0; i--) {
    const j = Math.floor(Math.random() * (i + 1));
    [cardValues[i], cardValues[j]] = [cardValues[j], cardValues[i]];
  }

  const board = document.getElementById('gameBoard');
  board.innerHTML = '';

  cardValues.forEach((emoji, index) => {
    const card = document.createElement('div');
    card.classList.add('card');
    card.dataset.value = emoji;

    card.innerHTML = `
      <div class="back">✦</div>
      <div class="front">${emoji}</div>
    `;

    card.addEventListener('click', flipCard);
    board.appendChild(card);
    cards.push(card);
  });

  // إظهار/إخفاء لوحة اللاعبين
  document.querySelector('.player-info').style.display = mode === 'duo' ? 'flex' : 'none';
  if (mode === 'single') {
    document.getElementById('player1').classList.add('active');
  }
}

function flipCard() {
  if (isProcessing || this.classList.contains('flip') || this.classList.contains('match')) return;

  this.classList.add('flip');
  document.getElementById('flipSound').play();

  flippedCards.push(this);
  moves++;
  document.getElementById('moves').textContent = moves;

  if (flippedCards.length === 2) {
    isProcessing = true;
    setTimeout(checkMatch, 1100);
  }
}

function checkMatch() {
  const [card1, card2] = flippedCards;

  if (card1.dataset.value === card2.dataset.value) {
    card1.classList.add('match');
    card2.classList.add('match');
    document.getElementById('matchSound').play();

    // زيادة نقاط اللاعب الحالي
    const mode = document.getElementById('mode').value;
    if (mode === 'duo') {
      scores[currentPlayer]++;
      document.getElementById(`score${currentPlayer}`).textContent = scores[currentPlayer];
    }

    // تحقق من الفوز
    const matchedCards = document.querySelectorAll('.card.match').length;
    if (matchedCards === cards.length) {
      setTimeout(showWinScreen, 1200);
    }
  } else {
    card1.classList.remove('flip');
    card2.classList.remove('flip');
    // تبديل الدور إذا لم يطابق (فقط في وضع الدويتو)
    if (document.getElementById('mode').value === 'duo') {
      setTimeout(switchPlayer, 800);
    }
  }

  flippedCards = [];
  isProcessing = false;
}

function showWinScreen() {
  clearInterval(timer);
  document.getElementById('winSound').play();

  const mode = document.getElementById('mode').value;
  let winnerText = "";

  if (mode === 'single') {
    winnerText = "مبروك يا ساحر! ✨";
    document.getElementById('finalWinner').textContent = "أنت الفائز";
  } else {
    const winner = scores[1] > scores[2] ? "اللاعب الأول" : scores[2] > scores[1] ? "اللاعب الثاني" : "تعادل!";
    const color = winner.includes("الأول") ? "#ff3b30" : winner.includes("الثاني") ? "#007aff" : "gold";
    document.getElementById('winnerName').style.background = `linear-gradient(45deg, ${color}, gold)`;
    document.getElementById('winnerName').style.webkitBackgroundClip = 'text';
    winnerText = winner === "تعادل!" ? "تعادل رائع!" : `${winner} هو الفائز!`;
    document.getElementById('finalWinner').textContent = winner;
  }

  document.getElementById('finalScore1').textContent = scores[1];
  document.getElementById('finalScore2').textContent = scores[2];
  document.getElementById('finalTime').textContent = document.getElementById('timer').textContent;
  document.getElementById('finalMoves').textContent = moves;
  document.getElementById('winScreen').classList.add('show');

  // كونفيتي
  for(let i = 0; i < 250; i++) {
    const c = document.createElement('div');
    c.style.position = 'fixed';
    c.style.width = c.style.height = '10px';
    c.style.background = ['#ffd700','#ff3b30','#007aff','#9c27b0','#00c853'][Math.floor(Math.random()*5)];
    c.style.left = Math.random()*100 + 'vw';
    c.style.top = '-10px';
    c.style.transform = `rotate(${Math.random()*360}deg)`;
    c.style.animation = 'confetti 4s linear forwards';
    document.body.appendChild(c);
    setTimeout(() => c.remove(), 4500);
  }
}

function newGame() {
  cards = [];
  flippedCards = [];
  moves = 0;
  seconds = 0;
  scores = {1: 0, 2: 0};
  currentPlayer = 1;
  isProcessing = false;

  document.getElementById('moves').textContent = '0';
  document.getElementById('timer').textContent = '00:00';
  document.getElementById('score1').textContent = '0';
  document.getElementById('score2').textContent = '0';
  document.getElementById('winScreen').classList.remove('show');
  clearInterval(timer);
  startTimer();
  updateCurrentPlayerDisplay();
  createCards();
}

// تشغيل اللعبة
window.onload = () => {
  createStars();
  newGame();

  document.getElementById('newGame').addEventListener('click', newGame);
  document.getElementById('mode').addEventListener('change', newGame);
  document.getElementById('difficulty').addEventListener('change', newGame);
};
</script>

<style>
@keyframes confetti {
  0% { transform: translateY(-100vh) rotate(0deg); }
  100% { transform: translateY(100vh) rotate(720deg); }
}
</style>
</body>
</html>
