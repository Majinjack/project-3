<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Keyboard Synth Studio v4</title>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/tone/15.1.5/Tone.min.js"></script>
  <style>
    body {
      background: radial-gradient(circle at center, #1a1a2e, #000);
      color: #e0e0ff;
      font-family: "Segoe UI", sans-serif;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: flex-start;
      min-height: 100vh;
      margin: 0;
      padding: 20px;
      text-align: center;
    }
    h1 {
      font-size: 2.2em;
      color: #58a6ff;
      margin-bottom: 20px;
    }
    .controls, .record-controls {
      margin-bottom: 15px;
    }
    button {
      background-color: #222;
      border: 2px solid #58a6ff;
      color: #fff;
      padding: 10px 20px;
      font-size: 1em;
      margin: 0 5px;
      border-radius: 6px;
      cursor: pointer;
      transition: 0.2s;
    }
    button:hover {
      background-color: #58a6ff;
      color: #111;
    }
    button.active {
      background-color: #58a6ff;
      color: #111;
    }
    .keys {
      display: flex;
      gap: 10px;
      margin-top: 10px;
    }
    .key {
      width: 50px;
      height: 160px;
      background-color: #f9f9f9;
      border: 2px solid #333;
      border-radius: 4px;
      text-align: center;
      line-height: 160px;
      font-size: 1em;
      font-weight: bold;
      color: #222;
      cursor: pointer;
      transition: background-color 0.1s;
      user-select: none;
    }
    .key.active {
      background-color: #58a6ff;
      color: white;
    }
    .status {
      margin-top: 10px;
      color: #8df0ff;
      font-size: 1.1em;
    }

    /* Timeline Visualizer */
    .timeline-container {
      position: relative;
      margin-top: 25px;
      width: 90%;
      max-width: 800px;
      height: 160px;
      border: 2px solid #58a6ff;
      border-radius: 6px;
      overflow: hidden;
      background: #111;
    }
    .timeline-inner {
      position: absolute;
      bottom: 0;
      display: flex;
      flex-direction: row;
      height: 100%;
      width: 4000px;
      transition: transform 0.1s linear;
    }
    .note {
      position: absolute;
      bottom: 0;
      height: 20px;
      border-radius: 3px;
      background-color: #58a6ff;
      opacity: 0.8;
      transition: opacity 0.1s;
    }
    .note.active {
      opacity: 1;
      box-shadow: 0 0 10px #58a6ff;
    }
    .playhead {
      position: absolute;
      top: 0;
      width: 2px;
      height: 100%;
      background-color: #ff6b6b;
      z-index: 5;
    }
  </style>
</head>
<body>
  <h1>🎹 Keyboard Synth Studio v4</h1>
  
  <div class="controls">
    <button id="piano-mode" class="active">🎵 Piano</button>
    <button id="synth-mode">🎶 Synth</button>
  </div>

  <div class="record-controls">
    <button id="record-btn">⏺️ Record</button>
    <button id="playback-btn">▶️ Play</button>
    <button id="clear-btn">🧹 Clear</button>
  </div>

  <div class="keys">
    <div class="key" data-note="C4">A</div>
    <div class="key" data-note="D4">S</div>
    <div class="key" data-note="E4">D</div>
    <div class="key" data-note="F4">F</div>
    <div class="key" data-note="G4">G</div>
    <div class="key" data-note="A4">H</div>
    <div class="key" data-note="B4">J</div>
    <div class="key" data-note="C5">K</div>
  </div>

  <div class="status" id="status">Ready 🎧</div>

  <div class="timeline-container">
    <div class="playhead"></div>
    <div class="timeline-inner" id="timeline"></div>
  </div>

  <script>
    const piano = new Tone.Sampler({
      urls: {
        C4: "https://tonejs.github.io/audio/salamander/C4.mp3",
        D4: "https://tonejs.github.io/audio/salamander/D4.mp3",
        E4: "https://tonejs.github.io/audio/salamander/E4.mp3",
        F4: "https://tonejs.github.io/audio/salamander/F4.mp3",
        G4: "https://tonejs.github.io/audio/salamander/G4.mp3",
        A4: "https://tonejs.github.io/audio/salamander/A4.mp3",
        B4: "https://tonejs.github.io/audio/salamander/B4.mp3",
        C5: "https://tonejs.github.io/audio/salamander/C5.mp3",
      },
      release: 1,
    });

    const synth = new Tone.PolySynth(Tone.Synth).set({
      oscillator: { type: "triangle" },
      envelope: { attack: 0.1, decay: 0.2, sustain: 0.8, release: 0.8 }
    });

    const reverb = new Tone.Reverb({ decay: 2.5, wet: 0.4 });
    const delay = new Tone.FeedbackDelay("8n", 0.2);
    piano.chain(reverb, delay, Tone.Destination);
    synth.chain(reverb, delay, Tone.Destination);

    let currentInstrument = piano;
    const keyMap = { a: "C4", s: "D4", d: "E4", f: "F4", g: "G4", h: "A4", j: "B4", k: "C5" };
    const noteColors = ["#58a6ff", "#22d1ee", "#6a4c93", "#c23b22", "#00b894", "#e17055", "#fdcb6e", "#a29bfe"];

    const timeline = document.getElementById("timeline");
    const pianoBtn = document.getElementById("piano-mode");
    const synthBtn = document.getElementById("synth-mode");
    const recordBtn = document.getElementById("record-btn");
    const playbackBtn = document.getElementById("playback-btn");
    const clearBtn = document.getElementById("clear-btn");
    const statusDisplay = document.getElementById("status");
    const keyElems = document.querySelectorAll(".key");

    let isRecording = false;
    let startTime = 0;
    let recordedNotes = [];
    let scrollOffset = 0;
    let scrollTimer;

    pianoBtn.onclick = () => switchMode("piano");
    synthBtn.onclick = () => switchMode("synth");
    recordBtn.onclick = toggleRecording;
    playbackBtn.onclick = playRecording;
    clearBtn.onclick = clearRecording;

    function switchMode(mode) {
      pianoBtn.classList.remove("active");
      synthBtn.classList.remove("active");
      if (mode === "piano") {
        currentInstrument = piano;
        pianoBtn.classList.add("active");
      } else {
        currentInstrument = synth;
        synthBtn.classList.add("active");
      }
    }

    async function playNote(note) {
      await Tone.start();
      currentInstrument.triggerAttackRelease(note, "8n");
      const keyElem = document.querySelector(`.key[data-note="${note}"]`);
      if (keyElem) {
        keyElem.classList.add("active");
        setTimeout(() => keyElem.classList.remove("active"), 150);
      }

      if (isRecording) {
        const time = Tone.now() - startTime;
        recordedNotes.push({ note, time });
        addNoteToTimeline(note, time);
      }
    }

    keyElems.forEach(k => k.addEventListener("mousedown", () => playNote(k.dataset.note)));
    document.addEventListener("keydown", e => {
      const note = keyMap[e.key.toLowerCase()];
      if (note) playNote(note);
    });

    function toggleRecording() {
      if (!isRecording) {
        recordedNotes = [];
        startTime = Tone.now();
        timeline.innerHTML = "";
        isRecording = true;
        statusDisplay.textContent = "🎙️ Recording...";
        recordBtn.classList.add("active");

        // start scrolling
        scrollOffset = 0;
        scrollTimer = setInterval(() => {
          scrollOffset += 2;
          timeline.style.transform = `translateX(-${scrollOffset}px)`;
        }, 100);
      } else {
        isRecording = false;
        recordBtn.classList.remove("active");
        statusDisplay.textContent = `✅ Recorded ${recordedNotes.length} notes`;
        clearInterval(scrollTimer);
      }
    }

    async function playRecording() {
      if (recordedNotes.length === 0) {
        statusDisplay.textContent = "⚠️ Nothing recorded!";
        return;
      }
      await Tone.start();
      statusDisplay.textContent = "▶️ Playing...";
      Tone.Transport.cancel();
      Tone.Transport.stop();

      const totalTime = recordedNotes[recordedNotes.length - 1].time;
      recordedNotes.forEach((n, i) => {
        Tone.Transport.scheduleOnce(time => {
          currentInstrument.triggerAttackRelease(n.note, "8n", time);
        }, n.time);
      });

      Tone.Transport.start("+0.1");

      setTimeout(() => {
        statusDisplay.textContent = "✅ Playback finished";
      }, (totalTime + 1) * 1000);
    }

    function addNoteToTimeline(note, time) {
      const noteNames = Object.values(keyMap);
      const noteIndex = noteNames.indexOf(note);
      const color = noteColors[noteIndex % noteColors.length];
      const noteDiv = document.createElement("div");
      noteDiv.className = "note";
      noteDiv.style.left = `${scrollOffset + 800}px`;
      noteDiv.style.width = "15px";
      noteDiv.style.bottom = `${noteIndex * 20}px`;
      noteDiv.style.backgroundColor = color;
      timeline.appendChild(noteDiv);
    }

    function clearRecording() {
      recordedNotes = [];
      timeline.innerHTML = "";
      statusDisplay.textContent = "🧹 Recording cleared";
      clearInterval(scrollTimer);
    }
  </script>
</body>
</html>
