<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>MeTube</title>
<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

:root {
  --bg: #0a0a0a;
  --text: #f0f0f0;
  --muted: rgba(255,255,255,0.4);
  --red: #ff0000;
  --red2: #cc0000;
  --border: rgba(255,255,255,0.08);
}

html, body {
  margin: 0;
  padding: 0;
  width: 100%;
}

body {
  font-family: 'Arial', sans-serif;
  background: var(--bg);
  color: var(--text);
  overflow-x: hidden;
  min-height: 100vh;
}

.header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 0 2rem;
  height: 68px;
  background: #0a0a0a;
  border-bottom: 2px solid var(--red);
}

.logo {
  display: flex;
  align-items: center;
  gap: 2px;
}

.logo-me {
  font-family: 'Arial Black', sans-serif;
  font-size: 2rem;
  font-weight: 900;
  color: #fff;
  letter-spacing: -1px;
}

.logo-tube {
  font-family: 'Arial Black', sans-serif;
  font-size: 2rem;
  font-weight: 900;
  background: var(--red);
  color: #fff;
  padding: 1px 8px 3px;
  border-radius: 5px;
  letter-spacing: -1px;
}

.slogan {
  font-family: 'Arial', sans-serif;
  font-size: 0.8rem;
  color: var(--muted);
  letter-spacing: 2px;
  text-transform: uppercase;
  font-style: italic;
}

.player {
  background: #111;
  border-bottom: 1px solid var(--border);
  padding: 14px 2rem 16px;
}

.player-inner {
  max-width: 860px;
  margin: 0 auto;
}

.prog-row {
  display: flex;
  align-items: center;
  gap: 10px;
  margin-bottom: 12px;
}

.time {
  font-size: 0.7rem;
  color: var(--muted);
  min-width: 34px;
}

.time.r {
  text-align: right;
}

input[type=range].prog {
  flex: 1;
  height: 3px;
  -webkit-appearance: none;
  background: rgba(255,255,255,0.12);
  border-radius: 2px;
  outline: none;
  cursor: pointer;
}

input[type=range].prog::-webkit-slider-thumb {
  -webkit-appearance: none;
  width: 13px;
  height: 13px;
  border-radius: 50%;
  background: var(--red);
  cursor: pointer;
}

.player-main {
  display: flex;
  align-items: center;
  gap: 1rem;
}

.p-art {
  width: 44px;
  height: 44px;
  border-radius: 3px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 1.4rem;
  flex-shrink: 0;
  background: rgba(255,0,0,0.12);
}

.p-info {
  flex: 1;
  min-width: 0;
}

.p-title {
  font-size: 0.92rem;
  font-weight: 700;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.p-artist {
  font-size: 0.75rem;
  color: var(--muted);
  margin-top: 2px;
}

.p-fav {
  font-size: 18px;
  cursor: pointer;
  background: none;
  border: none;
  color: rgba(255,255,255,0.2);
  padding: 0;
  transition: transform 0.15s;
}

.p-fav:hover {
  transform: scale(1.2);
}

.p-fav.on {
  color: var(--red);
}

.controls {
  display: flex;
  align-items: center;
  gap: 8px;
}

.c-btn {
  background: transparent;
  border: none;
  color: rgba(255,255,255,0.5);
  cursor: pointer;
  width: 34px;
  height: 34px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.15s;
}

.c-btn:hover {
  color: #fff;
  background: rgba(255,255,255,0.07);
}

.play-btn {
  width: 42px;
  height: 42px;
  background: var(--red);
  border: none;
  border-radius: 50%;
  color: #fff;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.15s;
}

.play-btn:hover {
  background: var(--red2);
  transform: scale(1.06);
}

.play-btn:active {
  transform: scale(0.96);
}

.play-btn svg {
  width: 18px;
  height: 18px;
}

.vol-row {
  display: flex;
  align-items: center;
  gap: 6px;
  flex-shrink: 0;
}

.vol-row svg {
  opacity: 0.4;
}

input[type=range].vol {
  width: 72px;
  height: 3px;
  -webkit-appearance: none;
  background: rgba(255,255,255,0.12);
  border-radius: 2px;
  outline: none;
  cursor: pointer;
}

input[type=range].vol::-webkit-slider-thumb {
  -webkit-appearance: none;
  width: 10px;
  height: 10px;
  border-radius: 50%;
  background: var(--red);
  cursor: pointer;
}

.tabs-bar {
  display: grid;
  background: #0f0f0f;
  border-bottom: 2px solid var(--red);
  position: sticky;
  top: 0;
  z-index: 40;
}

.tab {
  padding: 11px 4px;
  font-size: 0.75rem;
  font-weight: 700;
  text-align: center;
  cursor: pointer;
  color: var(--muted);
  background: transparent;
  border: none;
  border-bottom: 3px solid transparent;
  margin-bottom: -2px;
  transition: all 0.15s;
  text-transform: uppercase;
  letter-spacing: 0.4px;
}

.tab:hover {
  color: var(--text);
}

.tab.active {
  color: #fff;
  border-bottom-color: var(--red);
}

.section-bar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 12px 2rem;
}

.section-bar h2 {
  font-size: 0.9rem;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.5px;
  color: var(--muted);
}

.search-box {
  display: flex;
  align-items: center;
  background: #1a1a1a;
  border: 1px solid var(--border);
  border-radius: 3px;
  overflow: hidden;
}

.search-box input {
  background: transparent;
  border: none;
  outline: none;
  color: var(--text);
  font-size: 0.82rem;
  padding: 6px 12px;
  width: 180px;
}

.search-box input::placeholder {
  color: var(--muted);
}

.search-box button {
  background: #1f1f1f;
  border: none;
  border-left: 1px solid var(--border);
  color: var(--muted);
  padding: 6px 11px;
  cursor: pointer;
}

.search-box button:hover {
  color: #fff;
}

.track-list {
  padding: 0 2rem 2rem;
}

.track-item {
  display: flex;
  align-items: center;
  gap: 14px;
  padding: 10px 12px;
  border-radius: 3px;
  cursor: pointer;
  transition: background 0.15s;
  border-bottom: 1px solid rgba(255,255,255,0.04);
}

.track-item:hover {
  background: rgba(255,255,255,0.05);
}

.track-item.playing {
  background: rgba(255,0,0,0.07);
  border-left: 3px solid var(--red);
  padding-left: 9px;
}

.track-num {
  font-size: 0.75rem;
  color: var(--muted);
  min-width: 20px;
  text-align: right;
  flex-shrink: 0;
}

.track-item.playing .track-num {
  display: none;
}

.track-bars {
  display: none;
  align-items: flex-end;
  gap: 2px;
  height: 14px;
  min-width: 20px;
  justify-content: center;
  flex-shrink: 0;
}

.track-item.playing .track-bars {
  display: flex;
}

.tbar {
  width: 3px;
  border-radius: 1px;
  background: var(--red);
  animation: bounce 0.7s ease-in-out infinite alternate;
}

.tbar:nth-child(1) { height: 35%; }
.tbar:nth-child(2) { animation-delay: 0.15s; height: 55%; }
.tbar:nth-child(3) { animation-delay: 0.3s; height: 75%; }

@keyframes bounce {
  to {
    transform: scaleY(2.2);
    transform-origin: bottom;
  }
}

.track-info {
  flex: 1;
  min-width: 0;
}

.track-title {
  font-size: 0.88rem;
  font-weight: 600;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.track-artist {
  font-size: 0.73rem;
  color: var(--muted);
  margin-top: 2px;
}

.track-genre {
  font-size: 0.67rem;
  padding: 2px 8px;
  border-radius: 2px;
  font-weight: 700;
  text-transform: uppercase;
  flex-shrink: 0;
  letter-spacing: 0.3px;
}

.track-actions {
  display: flex;
  gap: 8px;
  align-items: center;
  flex-shrink: 0;
}

.track-fav {
  font-size: 15px;
  cursor: pointer;
  background: none;
  border: none;
  color: rgba(255,255,255,0.18);
  padding: 0;
  transition: transform 0.15s;
}

.track-fav:hover {
  transform: scale(1.3);
}

.track-fav.on {
  color: var(--red);
}

.track-delete {
  font-size: 14px;
  cursor: pointer;
  background: none;
  border: none;
  color: rgba(255,255,255,0.2);
  padding: 0;
  transition: all 0.15s;
}

.track-delete:hover {
  transform: scale(1.3);
  color: #ff4444;
}

.empty {
  text-align: center;
  padding: 3rem 1rem;
  color: var(--muted);
  font-size: 0.88rem;
}

.fab {
  position: fixed;
  bottom: 1.5rem;
  right: 1.5rem;
  background: var(--red);
  color: #fff;
  border: none;
  border-radius: 2px;
  padding: 10px 18px;
  font-size: 0.8rem;
  font-weight: 700;
  cursor: pointer;
  display: flex;
  align-items: center;
  gap: 7px;
  box-shadow: 0 4px 20px rgba(255,0,0,0.3);
  transition: all 0.15s;
  z-index: 99;
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

.fab:hover {
  background: var(--red2);
  transform: translateY(-2px);
}

.overlay {
  position: fixed;
  inset: 0;
  background: rgba(0,0,0,0.82);
  z-index: 200;
  display: none;
  align-items: center;
  justify-content: center;
}

.overlay.open {
  display: flex;
}

.modal {
  background: #111;
  border: 1px solid rgba(255,255,255,0.1);
  border-top: 3px solid var(--red);
  border-radius: 2px;
  padding: 1.75rem;
  width: 380px;
  animation: up 0.2s ease;
  max-height: 90vh;
  overflow-y: auto;
}

@keyframes up {
  from {
    transform: translateY(16px);
    opacity: 0;
  }
  to {
    transform: translateY(0);
    opacity: 1;
  }
}

.modal h3 {
  font-size: 0.95rem;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.5px;
  margin-bottom: 1.25rem;
}

.field {
  margin-bottom: 12px;
}

.field label {
  font-size: 0.7rem;
  color: var(--muted);
  display: block;
  margin-bottom: 4px;
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

.field input,
.field select {
  width: 100%;
  background: #1a1a1a;
  border: 1px solid rgba(255,255,255,0.1);
  border-radius: 2px;
  color: var(--text);
  padding: 9px 12px;
  font-size: 0.86rem;
  outline: none;
  transition: border-color 0.2s;
}

.field input:focus,
.field select:focus {
  border-color: var(--red);
}

.field select option {
  background: #111;
}

.file-input-wrapper {
  position: relative;
  overflow: hidden;
}

.file-input-wrapper input[type="file"] {
  position: absolute;
  left: -9999px;
}

.file-input-label {
  display: block;
  background: #1a1a1a;
  border: 1px solid rgba(255,255,255,0.1);
  border-radius: 2px;
  padding: 9px 12px;
  cursor: pointer;
  text-align: center;
  font-size: 0.86rem;
  color: var(--muted);
  transition: all 0.2s;
}

.file-input-label:hover {
  border-color: var(--red);
  color: var(--text);
}

.file-input-label.loaded {
  background: rgba(0,255,0,0.1);
  border-color: #00ff00;
  color: #00ff00;
}

.info-text {
  font-size: 0.75rem;
  color: #ff9800;
  margin-top: 6px;
  padding: 8px;
  background: rgba(255,152,0,0.1);
  border-radius: 2px;
  line-height: 1.4;
}

.modal-btns {
  display: flex;
  gap: 10px;
  margin-top: 1.25rem;
}

.btn-cancel {
  flex: 1;
  background: transparent;
  border: 1px solid rgba(255,255,255,0.12);
  color: var(--muted);
  padding: 9px;
  border-radius: 2px;
  cursor: pointer;
  font-size: 0.8rem;
  text-transform: uppercase;
  font-weight: 700;
  transition: all 0.15s;
}

.btn-cancel:hover {
  color: var(--text);
}

.btn-save {
  flex: 2;
  background: var(--red);
  border: none;
  color: #fff;
  padding: 9px;
  border-radius: 2px;
  cursor: pointer;
  font-size: 0.8rem;
  font-weight: 700;
  text-transform: uppercase;
  transition: background 0.15s;
}

.btn-save:hover {
  background: var(--red2);
}
</style>
</head>
<body>

<header class="header">
  <div class="logo">
    <span class="logo-me">Me</span><span class="logo-tube">Tube</span>
  </div>
  <span class="slogan">La música que me gusta</span>
</header>

<div class="player">
  <div class="player-inner">
    <div class="prog-row">
      <span class="time" id="cur">0:00</span>
      <input type="range" class="prog" id="prog" min="0" max="100" value="0">
      <span class="time r" id="dur">0:00</span>
    </div>
    <div class="player-main">
      <div class="p-art" id="p-art">🎵</div>
      <div class="p-info">
        <div class="p-title" id="p-title">Ninguna canción seleccionada</div>
        <div class="p-artist" id="p-artist">Elige una canción para comenzar</div>
      </div>
      <button class="p-fav off" id="p-fav" onclick="toggleFav()">♥</button>
      <div class="controls">
        <button class="c-btn" onclick="prevTrack()" title="Anterior">
          <svg width="16" height="16" viewBox="0 0 24 24" fill="currentColor"><path d="M6 6h2v12H6zm3.5 6 8.5 6V6z"/></svg>
        </button>
        <button class="play-btn" id="playBtn" onclick="togglePlay()">
          <svg class="play-icon" viewBox="0 0 24 24" fill="white"><polygon points="5,3 19,12 5,21"/></svg>
          <svg class="pause-icon" style="display:none" viewBox="0 0 24 24" fill="white"><rect x="6" y="4" width="4" height="16"/><rect x="14" y="4" width="4" height="16"/></svg>
        </button>
        <button class="c-btn" onclick="nextTrack()" title="Siguiente">
          <svg width="16" height="16" viewBox="0 0 24 24" fill="currentColor"><path d="M6 18l8.5-6L6 6v12zm2.5-6 5.5 3.93V8.07L8.5 12zM16 6h2v12h-2z"/></svg>
        </button>
      </div>
      <div class="vol-row">
        <svg width="14" height="14" viewBox="0 0 24 24" fill="currentColor"><path d="M3 9v6h4l5 5V4L7 9H3zm13.5 3A4.5 4.5 0 0 0 14 7.97v8.05c1.48-.73 2.5-2.25 2.5-4.02z"/></svg>
        <input type="range" class="vol" id="vol" min="0" max="1" step="0.02" value="0.8">
      </div>
    </div>
  </div>
</div>

<div class="tabs-bar" id="tabs"></div>

<div class="section-bar">
  <h2 id="sec-title">Todas las canciones</h2>
  <div class="search-box">
    <input type="text" id="search" placeholder="Buscar...">
    <button><svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><circle cx="11" cy="11" r="8"/><path d="m21 21-4.35-4.35"/></svg></button>
  </div>
</div>

<div class="track-list" id="track-list"></div>

<button class="fab" onclick="openModal()">
  <svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="3"><path d="M12 5v14M5 12h14"/></svg>
  Agregar
</button>

<div class="overlay" id="modal">
  <div class="modal">
    <h3>Agregar canción</h3>
    <div class="field"><label>Título</label><input id="f-title" placeholder="Nombre de la canción"></div>
    <div class="field"><label>Artista</label><input id="f-artist" placeholder="Nombre del artista"></div>
    <div class="field"><label>Género</label>
      <select id="f-genre">
        <option>Auto-detectar</option>
        <option>Pop</option><option>Rock</option><option>Hip-Hop</option>
        <option>Electrónica</option><option>Jazz</option><option>Reggaeton</option>
        <option>Latina</option><option>Clásica</option>
      </select>
    </div>
    <div class="field">
      <label>Archivo de audio (MP3, M4A, OGG, WAV)</label>
      <div class="file-input-wrapper">
        <input type="file" id="f-audio" accept="audio/*">
        <label for="f-audio" class="file-input-label">📁 Selecciona un archivo de audio</label>
      </div>
      <div class="info-text">💡 Carga el archivo de audio directamente desde tu computadora. Sin problemas de bloqueos web.</div>
    </div>
    <div class="modal-btns">
      <button class="btn-cancel" onclick="closeModal()">Cancelar</button>
      <button class="btn-save" onclick="saveTrack()">Guardar</button>
    </div>
  </div>
</div>

<audio id="audio"></audio>

<script>
const GENRES = ["Todos","Pop","Rock","Hip-Hop","Electrónica","Jazz","Reggaeton","Latina","Clásica","Favoritos"];
const COLORS = {Pop:"#6366f1",Rock:"#ff0000","Hip-Hop":"#f59e0b",Electrónica:"#06b6d4",Jazz:"#8b5cf6",Reggaeton:"#10b981",Latina:"#ec4899",Clásica:"#a78bfa"};
const EMOJI = {Pop:"🎤",Rock:"🎸","Hip-Hop":"🎧",Electrónica:"🎛",Jazz:"🎷",Reggaeton:"🔥",Latina:"💃",Clásica:"🎻"};
const GENRE_KEYWORDS = {Pop:["pop","say","blinding"],Rock:["rock","bohemian","queen","nasty"],Hip_Hop:["hip-hop","rap"],Electrónica:["electronic","levels"],Jazz:["jazz","take"],Reggaeton:["reggaeton","calma"],Latina:["latina","bamba","makossa"],Clásica:["classical","beethoven"]};
const STORAGE_KEY = "metube_tracks";

let tracks = [];
let curGenre = "Todos";
let curIdx = -1;
let curList = [];
let isPlaying = false;
let seeking = false;
let query = "";
let audioData = {};
const audio = document.getElementById("audio");

function detectGenre(title, artist) {
  const text = (title + " " + artist).toLowerCase();
  for (const genre in GENRE_KEYWORDS) {
    const keywords = GENRE_KEYWORDS[genre];
    for (let i = 0; i < keywords.length; i++) {
      if (text.includes(keywords[i])) return genre.replace("_", "-");
    }
  }
  return "Pop";
}

function loadTracks() {
  const saved = localStorage.getItem(STORAGE_KEY);
  if (saved) {
    try {
      const parsed = JSON.parse(saved);
      tracks = parsed.tracks || [];
      audioData = parsed.audio || {};
    } catch (e) {
      tracks = [];
      audioData = {};
    }
  }
}

function saveTracks() {
  localStorage.setItem(STORAGE_KEY, JSON.stringify({tracks: tracks, audio: audioData}));
}

function fmt(s) {
  if (!s || isNaN(s)) return "0:00";
  const m = Math.floor(s / 60);
  const sc = Math.floor(s % 60);
  return m + ":" + (sc < 10 ? "0" : "") + sc;
}

function filteredList() {
  let b = curGenre === "Todos" ? tracks.slice() : curGenre === "Favoritos" ? tracks.filter(function(t) { return t.fav; }) : tracks.filter(function(t) { return t.genre === curGenre; });
  if (query.trim()) b = b.filter(function(t) { return t.title.toLowerCase().includes(query) || t.artist.toLowerCase().includes(query); });
  return b;
}

function renderTabs() {
  const el = document.getElementById("tabs");
  el.style.gridTemplateColumns = "repeat(" + GENRES.length + ", 1fr)";
  let html = "";
  for (let i = 0; i < GENRES.length; i++) {
    const g = GENRES[i];
    html += "<button class=\"tab" + (g === curGenre ? " active" : "") + "\" onclick=\"setGenre('" + g + "')\">" + g + "</button>";
  }
  el.innerHTML = html;
}

function renderList() {
  curList = filteredList();
  document.getElementById("sec-title").textContent = curGenre === "Todos" ? "Todas las canciones" : curGenre === "Favoritos" ? "Favoritas" : curGenre;
  const el = document.getElementById("track-list");
  if (!curList.length) {
    el.innerHTML = "<div class=\"empty\">No hay canciones en esta categoría.</div>";
    return;
  }
  let html = "";
  for (let i = 0; i < curList.length; i++) {
    const t = curList[i];
    const col = COLORS[t.genre] || "#ff0000";
    const playing = tracks[curIdx] === t;
    const gi = tracks.indexOf(t);
    html += "<div class=\"track-item" + (playing ? " playing" : "") + "\" onclick=\"playAt(" + i + ")\">";
    html += "<span class=\"track-num\">" + (i + 1) + "</span>";
    html += "<div class=\"track-bars\"><div class=\"tbar\"></div><div class=\"tbar\"></div><div class=\"tbar\"></div></div>";
    html += "<div class=\"track-info\"><div class=\"track-title\">" + t.title + "</div><div class=\"track-artist\">" + t.artist + "</div></div>";
    html += "<span class=\"track-genre\" style=\"background:" + col + "18;color:" + col + "\">" + t.genre + "</span>";
    html += "<div class=\"track-actions\">";
    html += "<button class=\"track-fav" + (t.fav ? " on" : "") + "\" onclick=\"favItem(event," + gi + ")\">" + (t.fav ? "♥" : "♡") + "</button>";
    html += "<button class=\"track-delete\" onclick=\"deleteTrack(event," + gi + ")\">🗑️</button>";
    html += "</div></div>";
  }
  el.innerHTML = html;
}

function setGenre(g) {
  curGenre = g;
  renderTabs();
  renderList();
}

function playAt(i) {
  const t = curList[i];
  curIdx = tracks.indexOf(t);
  const audioUrl = audioData[t.id];
  if (!audioUrl) {
    alert("Sin archivo de audio");
    return;
  }
  audio.src = audioUrl;
  audio.play().catch(function(e) { 
    console.log("Error al reproducir:", e);
  });
  isPlaying = true;
  updatePlayerUI();
  renderList();
}

function updatePlayerUI() {
  const t = tracks[curIdx];
  if (!t) return;
  const col = COLORS[t.genre] || "#ff0000";
  document.getElementById("p-art").style.background = col + "22";
  document.getElementById("p-art").textContent = EMOJI[t.genre] || "🎵";
  document.getElementById("p-title").textContent = t.title;
  document.getElementById("p-artist").textContent = t.artist;
  const pf = document.getElementById("p-fav");
  pf.textContent = t.fav ? "♥" : "♡";
  pf.className = "p-fav " + (t.fav ? "on" : "off");
  updatePlayButton();
}

function updatePlayButton() {
  const pi = document.querySelector(".play-icon");
  const pa = document.querySelector(".pause-icon");
  if (isPlaying) {
    pi.style.display = "none";
    pa.style.display = "block";
  } else {
    pi.style.display = "block";
    pa.style.display = "none";
  }
}

function togglePlay() {
  if (curIdx < 0) {
    if (tracks.length) playAt(0);
    return;
  }
  if (audio.src) {
    if (isPlaying) {
      audio.pause();
    } else {
      audio.play().catch(function(e) { console.log("Error:", e); });
    }
    isPlaying = !isPlaying;
  }
  updatePlayButton();
  renderList();
}

function nextTrack() {
  const li = filteredList();
  if (!li.length) return;
  const ci = li.indexOf(tracks[curIdx]);
  playAt((ci + 1) % li.length);
}

function prevTrack() {
  const li = filteredList();
  if (!li.length) return;
  const ci = li.indexOf(tracks[curIdx]);
  playAt((ci - 1 + li.length) % li.length);
}

function toggleFav() {
  if (curIdx < 0) return;
  tracks[curIdx].fav = !tracks[curIdx].fav;
  saveTracks();
  updatePlayerUI();
  renderList();
}

function favItem(e, idx) {
  e.stopPropagation();
  tracks[idx].fav = !tracks[idx].fav;
  saveTracks();
  if (curIdx === idx) updatePlayerUI();
  renderList();
}

function deleteTrack(e, idx) {
  e.stopPropagation();
  if (confirm("¿Eliminar \"" + tracks[idx].title + "\"?")) {
    const trackId = tracks[idx].id;
    if (curIdx === idx) {
      curIdx = -1;
      audio.pause();
      audio.src = "";
      isPlaying = false;
    }
    tracks.splice(idx, 1);
    delete audioData[trackId];
    saveTracks();
    updatePlayerUI();
    renderList();
  }
}

audio.addEventListener("timeupdate", function() {
  if (seeking) return;
  const p = audio.duration ? ((audio.currentTime / audio.duration) * 100) : 0;
  document.getElementById("prog").value = p;
  document.getElementById("cur").textContent = fmt(audio.currentTime);
  document.getElementById("dur").textContent = fmt(audio.duration);
});

audio.addEventListener("ended", function() {
  nextTrack();
});

const prog = document.getElementById("prog");
prog.addEventListener("mousedown", function() {
  seeking = true;
});
prog.addEventListener("mouseup", function() {
  audio.currentTime = (this.value / 100) * (audio.duration || 0);
  seeking = false;
});

document.getElementById("vol").addEventListener("input", function() {
  audio.volume = this.value;
});

document.getElementById("search").addEventListener("input", function() {
  query = this.value.toLowerCase();
  renderList();
});

document.getElementById("f-audio").addEventListener("change", function(e) {
  const file = e.target.files[0];
  if (file) {
    const reader = new FileReader();
    reader.onload = function(event) {
      document.querySelector(".file-input-label").textContent = "✓ " + file.name;
      document.querySelector(".file-input-label").classList.add("loaded");
    };
    reader.readAsArrayBuffer(file);
  }
});

function openModal() {
  document.getElementById("modal").classList.add("open");
}

function closeModal() {
  document.getElementById("modal").classList.remove("open");
}

document.getElementById("modal").addEventListener("click", function(e) {
  if (e.target === this) closeModal();
});

function saveTrack() {
  const ti = document.getElementById("f-title").value.trim();
  const ar = document.getElementById("f-artist").value.trim();
  const fileInput = document.getElementById("f-audio");
  const file = fileInput.files[0];
  
  if (!ti || !ar) {
    alert("Título y artista requeridos");
    return;
  }
  
  if (!file) {
    alert("Selecciona un archivo de audio");
    return;
  }
  
  const reader = new FileReader();
  reader.onload = function(event) {
    const trackId = Date.now();
    let gen = document.getElementById("f-genre").value;
    if (gen === "Auto-detectar") gen = detectGenre(ti, ar);
    
    tracks.push({id: trackId, title: ti, artist: ar, genre: gen, fav: false});
    audioData[trackId] = event.target.result;
    
    saveTracks();
    
    document.getElementById("f-title").value = "";
    document.getElementById("f-artist").value = "";
    document.getElementById("f-url").value = "";
    document.getElementById("f-genre").value = "Auto-detectar";
    fileInput.value = "";
    document.querySelector(".file-input-label").textContent = "📁 Selecciona un archivo de audio";
    document.querySelector(".file-input-label").classList.remove("loaded");
    
    closeModal();
    renderTabs();
    renderList();
  };
  reader.readAsDataURL(file);
}

loadTracks();
renderTabs();
renderList();
</script>

</body>
</html>
