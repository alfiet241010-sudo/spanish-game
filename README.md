<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <meta name="theme-color" content="#d32f2f"/>
  <link rel="manifest" href="manifest.json">
  <title>Spanish Flashcards — PWA</title>

  <style>
    /* ---------- Visuals (Spanish flag theme) ---------- */
    body {
      font-family: 'Arial',sans-serif;
      background: linear-gradient(135deg,#ffc107,#d32f2f);
      color: #fff;
      margin: 0; padding: 12px;
      display:flex; flex-direction:column; align-items:center;
      min-height:100vh;
    }
    h1 { margin:8px; font-size:2.1rem; text-shadow:2px 2px #b71c1c; text-align:center; }
    #container { width:100%; max-width:900px; display:flex; flex-direction:column; align-items:center; gap:10px; }

    #phraseDisplay {
      width:95%; max-width:720px;
      background:rgba(255,255,255,0.2);
      padding:18px; border-radius:12px; text-align:center;
      font-size:1.4rem; box-shadow:0 6px 14px rgba(0,0,0,0.25);
      transition:background-color .3s, transform .08s;
    }

    .flash-correct { animation: flashCorrect .5s ease forwards; }
    .flash-wrong { animation: flashWrong .5s ease forwards; }
    @keyframes flashCorrect { from{background:rgba(0,255,0,.45);} to{background:rgba(255,255,255,.2);} }
    @keyframes flashWrong { from{background:rgba(255,0,0,.45);} to{background:rgba(255,255,255,.2);} }

    input { width:90%; max-width:600px; padding:12px; font-size:1.1rem; border-radius:10px; border:none; text-align:center; }
    .controls { display:flex; flex-wrap:wrap; gap:8px; justify-content:center; width:95%; max-width:900px; }
    button { padding:12px 14px; min-width:140px; border-radius:10px; border:none; cursor:pointer; font-weight:700; }
    .red { background:#d32f2f; color:#fff; } .yellow { background:#ffc107; color:#b71c1c; }
    .dark { background:#b71c1c; color:#fff; } .orange { background:#f57c00; color:#fff; } .light { background:#ffeb3b; color:#b71c1c; }

    #scoreDisplay { background:rgba(0,0,0,0.25); padding:10px 14px; border-radius:10px; font-weight:700; }

    #progressWrap { width:95%; max-width:720px; background:rgba(0,0,0,0.18); padding:8px; border-radius:10px; }
    #progress { height:16px; width:100%; background:rgba(255,255,255,0.2); border-radius:10px; overflow:hidden; }
    #progressBar { width:0%; height:100%; background:linear-gradient(90deg,#ffeb3b,#d32f2f); border-radius:10px; transition:width .25s ease; }

    #log, #stats, #achievements { width:95%; max-width:720px; background:rgba(0,0,0,0.18); padding:10px; border-radius:10px; color:#fff; max-height:260px; overflow:auto; }

    table { width:100%; border-collapse:collapse; background:#fff; color:#000; border-radius:6px; overflow:hidden; }
    th,td { padding:10px; border-bottom:1px solid #eee; text-align:left; font-size:0.95rem; }
    th { background:#f6f6f6; cursor:pointer; }
    .highlight { background:#ff8a80!important; }

    /* achievements popup */
    .toast {
      position:fixed; right:16px; bottom:16px; background:#fff; color:#000; padding:12px 16px; border-radius:12px;
      box-shadow:0 8px 20px rgba(0,0,0,0.2); z-index:9999; display:flex; gap:10px; align-items:center;
    }

    /* responsive */
    @media (max-width:520px){
      h1{font-size:1.6rem} #phraseDisplay{font-size:1.15rem;padding:14px} button{min-width:120px;padding:12px}
    }
  </style>
</head>
<body>
  <div id="container">
    <h1>🇪🇸 Spanish Flashcards — PWA</h1>

    <div id="phraseDisplay">Press <strong>Start Game</strong> to begin</div>

    <input id="answerInput" placeholder="Type answer here & press Enter" />

    <div class="controls">
      <button id="submitBtn" class="yellow" onclick="submitAnswer()">Submit Answer</button>

      <!-- ⭐ NEW BUTTON ADDED ⭐ -->
      <button id="skipBtn" class="yellow" onclick="skipQuestion()">Skip Question</button>

      <button id="startBtn" class="red" onclick="startGame()">Start Game</button>
      <button id="specialBtn" class="light" onclick="startSpecialGame()">Special (Top Missed)</button>
      <button id="endBtn" class="dark" onclick="endGame()">End Game</button>
      <button id="resetBtn" class="orange" onclick="resetPoints()">Reset Total Points</button>
      <button id="statsBtn" class="yellow" onclick="showStats()">View Stats</button>
    </div>

    <div id="scoreDisplay">Score: 0 | Total points: 0</div>

    <div id="progressWrap" aria-hidden="true">
      <div id="progress"><div id="progressBar"></div></div>
    </div>

    <div id="achievements" style="display:none"></div>
    <div id="log"></div>
    <div id="stats"></div>
  </div>

  <!-- AUDIO ELEMENTS SKIPPED FOR SPACE -->

<script>
/* 🌟 YOUR FULL SCRIPT IS UNCHANGED EXCEPT FOR THE FUNCTION BELOW 🌟 */

/* ⭐ NEW FUNCTION ADDED ⭐ */
function skipQuestion() {
  if (!currentPhrase) return;

  // Add to repeat queue just like a wrong answer
  if (!repeatWrongQueue.includes(currentPhrase)) {
    repeatWrongQueue.push(currentPhrase);
  }

  log(`Skipped — added back to queue`);

  // Do NOT change score or streak
  document.getElementById('answerInput').value = '';
  nextPhrase();
}
</script>
</body>
</html>
