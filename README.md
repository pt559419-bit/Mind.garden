<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Mind Garden</title>
<style>
  /* ===== CHANGE ME: colors. Try your own hex colors here ===== */
  :root {
    --sky-top: #cfe5ee;
    --sky-bottom: #eaf4e4;
    --pine: #1f4a47;
    --card-back: #7fb7a4;
    --card-front: #fffaf0;
    --petal: #f2a5b8;
    --soil: #8a6a4f;
  }
  * { box-sizing: border-box; }
  body {
    margin: 0; min-height: 100vh;
    font-family: "Trebuchet MS", "Segoe UI", sans-serif;
    color: var(--pine);
    background: linear-gradient(var(--sky-top), var(--sky-bottom));
    display: flex; flex-direction: column; align-items: center;
    padding: 16px;
  }
  h1 { font-size: 2.2rem; margin: 4px 0 0; letter-spacing: .5px; }
  .tag { margin: 4px 0 12px; opacity: .8; text-align: center; }
  .bar { display: flex; gap: 14px; align-items: center; margin-bottom: 12px; flex-wrap: wrap; justify-content: center; }
  .bar span { background: rgba(255,255,255,.6); padding: 6px 14px; border-radius: 20px; }
  button.ctl {
    font: inherit; color: var(--pine); background: #fff; border: 2px solid var(--pine);
    border-radius: 20px; padding: 6px 16px; cursor: pointer;
  }
  button.ctl:focus-visible, .card:focus-visible { outline: 3px solid var(--petal); outline-offset: 2px; }
  #board {
    display: grid; gap: 10px; width: min(92vw, 560px);
    grid-template-columns: repeat(var(--cols, 4), 1fr);
  }
  .card {
    aspect-ratio: 1; border: 0; border-radius: 16px; cursor: pointer;
    font-size: clamp(1.6rem, 7vw, 2.6rem);
    background: var(--card-back); color: transparent;
    transition: transform .3s, background .3s;
    box-shadow: 0 3px 0 rgba(31,74,71,.25);
  }
  .card.open, .card.done { background: var(--card-front); color: #000; transform: rotateY(360deg); }
  .card.done { opacity: .55; }
  #msg { min-height: 2.4em; margin: 14px 0 4px; font-size: 1.15rem; text-align: center; }
  #next { display: none; }
  /* The garden: every finished round plants a flower here */
  #garden {
    margin-top: 10px; width: min(92vw, 560px); min-height: 84px;
    background: var(--soil); border-radius: 18px 18px 0 0;
    display: flex; flex-wrap: wrap; align-items: flex-end; justify-content: center;
    padding: 6px; gap: 2px;
  }
  .plant { font-size: 2.2rem; animation: grow 1.6s ease-out; transform-origin: bottom; }
  @keyframes grow { from { transform: scale(0.1); } to { transform: scale(1); } }
  @media (prefers-reduced-motion: reduce) { .plant, .card { animation: none; transition: none; } }
</style>
</head>
<body>
  <h1>Mind Garden</h1>
  <p class="tag">Find the pairs. Take your time. Watch your garden grow.</p>

  <div class="bar">
    <span id="level">Round 1</span>
    <span id="moves">Moves: 0</span>
    <button class="ctl" id="sound">Sound: on</button>
  </div>

  <div id="board"></div>
  <div id="msg"></div>
  <button class="ctl" id="next">Plant a flower and play next round</button>
  <div id="garden" aria-label="Your garden"></div>

<script>
  // ===== CHANGE ME: the pictures on the cards (emoji) and the garden flowers =====
  const CARD_PICS = ["💐","🎄","🥀","🌹","🍀","🌼","🍄","🦋","🐝","🌿","🌳"];
  const GARDEN_PICS = ["🌸","🎑","🌷","🌼","🌹","🌺","🪾","🌳"]
; 
  let round = 1;          // which round we are on
  let first = null;       // first card flipped
  let locked = false;     // stops clicking while two cards are showing
  let moves = 0, matched = 0, totalPairs = 0;
  let soundOn = true;

  const board = document.getElementById("board");
  const msg = document.getElementById("msg");
  const nextBtn = document.getElementById("next");
  const garden = document.getElementById("garden");

  // --- soft sound made with the browser itself (no files needed) ---
  let audio;
  function chime(freq) {
    if (!soundOn) return;
    try {
      audio = audio || new (window.AudioContext || window.webkitAudioContext)();
      const o = audio.createOscillator(), g = audio.createGain();
      o.type = "sine"; o.frequency.value = freq;
      g.gain.setValueAtTime(0.15, audio.currentTime);
      g.gain.exponentialRampToValueAtTime(0.001, audio.currentTime + 0.9);
      o.connect(g); g.connect(audio.destination);
      o.start(); o.stop(audio.currentTime + 0.9);
    } catch (e) { /* sound not available, game still works */ }
  }

  function shuffle(a) {
    for (let i = a.length - 1; i > 0; i--) {
      const j = Math.floor(Math.random() * (i + 1));
      [a[i], a[j]] = [a[j], a[i]];
    }
    return a;
  }

  function startRound() {
    // Round 1 = 6 pairs, Round 2 = 8 pairs, Round 3+ = 10 pairs
    totalPairs = round === 1 ? 6 : round === 2 ? 8 : 10;
    matched = 0; moves = 0; first = null; locked = false;
    document.getElementById("level").textContent = "Round " + round;
    document.getElementById("moves").textContent = "Moves: 0";
    msg.textContent = "Tap a card to begin.";
    nextBtn.style.display = "none";

    const pics = shuffle(CARD_PICS.slice()).slice(0, totalPairs);
    const deck = shuffle(pics.concat(pics));
    board.style.setProperty("--cols", deck.length > 16 ? 5 : 4);
    board.innerHTML = "";
    deck.forEach(pic => {
      const b = document.createElement("button");
      b.className = "card";
      b.dataset.pic = pic;
      b.setAttribute("aria-label", "Hidden card");
      b.textContent = pic;
      b.addEventListener("click", () => flip(b));
      board.appendChild(b);
    });
  }

  function flip(card) {
    if (locked || card.classList.contains("open") || card.classList.contains("done")) return;
    card.classList.add("open");
    chime(440);
    if (!first) { first = card; return; }

    moves++;
    document.getElementById("moves").textContent = "Moves: " + moves;
    if (first.dataset.pic === card.dataset.pic) {
      // a match!
      first.classList.replace("open", "done");
      card.classList.replace("open", "done");
      first = null; matched++;
      chime(660);
      msg.textContent = "Nice match!";
      if (matched === totalPairs) finishRound();
    } else {
      locked = true;
      msg.textContent = "Not quite. Look again, no rush.";
      const a = first; first = null;
      setTimeout(() => { a.classList.remove("open"); card.classList.remove("open"); locked = false; }, 900);
    }
  }

  function finishRound() {
    msg.textContent = "Round complete in " + moves + " moves. Your garden grows!";
    chime(523); setTimeout(() => chime(659), 250); setTimeout(() => chime(784), 500);
    const p = document.createElement("span");
    p.className = "plant";
    p.textContent = GARDEN_PICS[(round - 1) % GARDEN_PICS.length];
    garden.appendChild(p);
    nextBtn.style.display = "inline-block";
  }

  nextBtn.addEventListener("click", () => { round++; startRound(); });
  document.getElementById("sound").addEventListener("click", e => {
    soundOn = !soundOn;
    e.target.textContent = "Sound: " + (soundOn ? "on" : "off");
  });

  startRound(1);
</script>
</body>
</html>

