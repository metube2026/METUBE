<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>MeTube</title>
<style>
*{box-sizing:border-box;margin:0;padding:0}
:root{--bg:#0a0a0a;--surface:#111;--border:rgba(255,255,255,0.08);--text:#f0f0f0;--muted:rgba(255,255,255,0.4);--red:#ff0000;--red2:#cc0000}
html{display:block}
html::before{content:"";display:none}
html::after{content:"";display:none}
body{font-family:'Arial',sans-serif;background:var(--bg);color:var(--text);min-height:100vh;overflow-x:hidden;margin:0;padding:0}
body::before{content:"";display:none}

/* HEADER */
.header{display:flex;align-items:center;justify-content:space-between;padding:0 2rem;height:68px;background:#0a0a0a;border-bottom:2px solid var(--red)}
.logo{display:flex;align-items:center;gap:2px}
.logo-me{font-family:'Arial Black','Arial',sans-serif;font-size:2rem;font-weight:900;color:#fff;letter-spacing:-1px}
.logo-tube{font-family:'Arial Black','Arial',sans-serif;font-size:2rem;font-weight:900;background:var(--red);color:#fff;padding:1px 8px 3px;border-radius:5px;letter-spacing:-1px}
.slogan{font-family:'Arial',sans-serif;font-size:0.8rem;color:var(--muted);letter-spacing:2px;text-transform:uppercase;font-style:italic}

/* REPRODUCTOR */
.player{background:#111;border-bottom:1px solid var(--border);padding:14px 2rem 16px}
.player-inner{max-width:860px;margin:0 auto}
.prog-row{display:flex;align-items:center;gap:10px;margin-bottom:12px}
.time{font-size:0.7rem;color:var(--muted);min-width:34px}
.time.r{text-align:right}
input[type=range].prog{flex:1;height:3px;-webkit-appearance:none;background:rgba(255,255,255,0.12);border-radius:2px;outline:none;cursor:pointer}
input[type=range].prog::-webkit-slider-thumb{-webkit-appearance:none;width:13px;height:13px;border-radius:50%;background:var(--red);cursor:pointer}
.player-main{display:flex;align-items:center;gap:1rem}
.p-art{width:44px;height:44px;border-radius:3px;display:flex;align-items:center;justify-content:center;font-size:1.4rem;flex-shrink:0;background:rgba(255,0,0,0.12)}
.p-info{flex:1;min-width:0}
.p-title{font-size:0.92rem;font-weight:700;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
.p-artist{font-size:0.75rem;color:var(--muted);margin-top:2px}
.p-fav{font-size:18px;cursor:pointer;transition:transform 0.15s;flex-shrink:0;line-height:1;background:none;border:none;color:rgba(255,255,255,0.2);padding:0}
.p-fav:hover{transform:scale(1.2)}
.p-fav.on{color:var(--red)}
.controls{display:flex;align-items:center;gap:8px}
.c-btn{background:transparent;border:none;color:rgba(255,255,255,0.5);cursor:pointer;width:34px;height:34px;border-radius:50%;display:flex;align-items:center;justify-content:center;transition:color 0.15s,background 0.15s}
.c-btn:hover{color:#fff;background:rgba(255,255,255,0.07)}
.play-btn{width:42px;height:42px;background:var(--red);border:none;border-radius:50%;color:#fff;cursor:pointer;display:flex;align-items:center;justify-content:center;transition:background 0.15s,transform 0.1s;font-size:0}
.play-btn:hover{background:var(--red2);transform:scale(1.06)}
.play-btn:active{transform:scale(0.96)}
.play-btn svg{width:18px;height:18px}
.vol-row{display:flex;align-items:center;gap:6px;flex-shrink:0}
.vol-row svg{opacity:0.4}
input[type=range].vol{width:72px;height:3px;-webkit-appearance:none;background:rgba(255,255,255,0.12);border-radius:2px;outline:none;cursor:pointer}
input[type=range].vol::-webkit-slider-thumb{-webkit-appearance:none;width:10px;height:10px;border-radius:50%;background:var(--red);cursor:pointer}

/* TABS */
.tabs-bar{display:grid;background:#0f0f0f;border-bottom:2px solid var(--red);position:sticky;top:0;z-index:40}
.tab{padding:11px 4px;font-size:0.75rem;font-weight:700;text-align:center;cursor:pointer;color:var(--muted);background:transparent;border:none;border-bottom:3px solid transparent;margin-bottom:-2px;transition:color 0.15s,border-color 0.15s;text-transform:uppercase;letter-spacing:0.4px;white-space:nowrap}
.tab:hover{color:var(--text)}
.tab.active{color:#fff;border-bottom-color:var(--red)}

/* BARRA TITULO + BÚSQUEDA */
.section-bar{display:flex;align-items:center;justify-content:space-between;padding:12px 2rem}
.section-bar h2{font-size:0.9rem;font-weight:700;text-transform:uppercase;letter-spacing:0.5px;color:var(--muted)}
.search-box{display:flex;align-items:center;background:#1a1a1a;border:1px solid var(--border);border-radius:3px;overflow:hidden}
.search-box input{background:transparent;border:none;outline:none;color:var(--text);font-size:0.82rem;padding:6px 12px;width:180px}
.search-box input::placeholder{color:var(--muted)}
.search-box button{background:#1f1f1f;border:none;border-left:1px solid var(--border);color:var(--muted);padding:6px 11px;cursor:pointer}
.search-box button:hover{color:#fff}

/* LISTA */
.track-list{padding:0 2rem 2rem}
.track-item{display:flex;align-items:center;gap:14px;padding:10px 12px;border-radius:3px;cursor:pointer;transition:background 0.15s;border-bottom:1px solid rgba(255,255,255,0.04)}
.track-item:hover{background:rgba(255,255,255,0.05)}
.track-item.playing{background:rgba(255,0,0,0.07);border-left:3px solid var(--red);padding-left:9px}
.track-num{font-size:0.75rem;color:var(--muted);min-width:20px;text-align:right;flex-shrink:0}
.track-item.playing .track-num{display:none}
.track-bars{display:none;align-items:flex-end;gap:2px;height:14px;min-width:20px;justify-content:center;flex-shrink:0}
.track-item.playing .track-bars{display:flex}
.tbar{width:3px;border-radius:1px;background:var(--red);animation:bounce 0.7s ease-in-out infinite alternate}
.tbar:nth-child(1){height:35%}
.tbar:nth-child(2){animation-delay:.15s;height:55%}
.tbar:nth-child(3){animation-delay:.3s;height:75%}
@keyframes bounce{to{transform:scaleY(2.2);transform-origin:bottom}}
.track-info{flex:1;min-width:0}
.track-title{font-size:0.88rem;font-weight:600;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
.track-artist{font-size:0.73rem;color:var(--muted);margin-top:2px}
.track-genre{font-size:0.67rem;padding:2px 8px;border-radius:2px;font-weight:700;text-transform:uppercase;flex-shrink:0;letter-spacing:0.3px}
.track-actions{display:flex;gap:8px;align-items:center;flex-shrink:0}
.track-fav{font-size:15px;cursor:pointer;transition:transform 0.15s;flex-shrink:0;color:rgba(255,255,255,0.18);background:none;border:none;padding:0}
.track-fav:hover{transform:scale(1.3)}
.track-fav.on{color:var(--red)}
.track-delete{font-size:14px;cursor:pointer;transition:transform 0.15s,color 0.15s;flex-shrink:0;color:rgba(255,255,255,0.2);background:none;border:none;padding:0}
.track-delete:hover{transform:scale(1.3);color:#ff4444}
.empty{text-align:center;padding:3rem 1rem;color:var(--muted);font-size:0.88rem}

/* FAB */
.fab{position:fixed;bottom:1.5rem;right:1.5rem;background:var(--red);color:#fff;border:none;border-radius:2px;padding:10px 18px;font-size:0.8rem;font-weight:700;cursor:pointer;display:flex;align-items:center;gap:7px;box-shadow:0 4px 20px rgba(255,0,0,0.3);transition:transform 0.15s,background 0.15s;z-index:99;text-transform:uppercase;letter-spacing:0.5px}
.fab:hover{background:var(--red2);transform:translateY(-2px)}

/* MODAL */
.overlay{position:fixed;inset:0;background:rgba(0,0,0,0.82);z-index:200;display:none;align-items:center;justify-content:center}
.overlay.open{display:flex}
.modal{background:#111;border:1px solid rgba(255,255,255,0.1);border-top:3px solid var(--red);border-radius:2px;padding:1.75rem;width:340px;animation:up 0.2s ease;max-height:90vh;overflow-y:auto}
@keyframes up{from{transform:translateY(16px);opacity:0}to{transform:translateY(0);opacity:1}}
.modal h3{font-size:0.95rem;font-weight:700;text-transform:uppercase;letter-spacing:0.5px;margin-bottom:1.25rem}
.field{margin-bottom:12px}
.field label{font-size:0.7rem;color:var(--muted);display:block;margin-bottom:4px;text-transform:uppercase;letter-spacing:0.5px}
.field input,.field select{width:100%;background:#1a1a1a;border:1px solid rgba(255,255,255,0.1);border-radius:2px;color:var(--text);padding:9px 12px;font-size:0.86rem;outline:none;transition:border-color 0.2s}
.field input:focus,.field select:focus{border-color:var(--red)}
.field select option{background:#111}
.modal-btns{display:flex;gap:10px;margin-top:1.25rem}
.btn-cancel{flex:1;background:transparent;border:1px solid rgba(255,255,255,0.12);color:var(--muted);padding:9px;border-radius:2px;cursor:pointer;font-size:0.8rem;text-transform:uppercase;font-weight:700;transition:all 0.15s}
.btn-cancel:hover{color:var(--text)}
.btn-save{flex:2;background:var(--red);border:none;color:#fff;padding:9px;border-radius:2px;cursor:pointer;font-size:0.8rem;font-weight:700;text-transform:uppercase;transition:background 0.15s}
.btn-save:hover{background:var(--red2)}

/* TOOLTIPS */
.tooltip{font-size:0.7rem;color:#ff6b6b;margin-top:4px;display:none}
.tooltip.show{display:block}
</style>
</head>
<body>

<!-- ENCABEZADO LIMPIO - SIN TEXTO EXTRA -->
<header class="header">
  <div class="logo">
    <span class="logo-me">Me</span><span class="logo-tube">Tube</span>
  </div>
  <span class="slogan">La música que me gusta</span>
</header>

<!-- REPRODUCTOR -->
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
        <button class="play-btn" id="playBtn" onclick="togglePlay()" title="Play/Pausa">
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

<!-- PESTAÑAS -->
<div class="tabs-bar" id="tabs"></div>

<!-- TÍTULO + BÚSQUEDA -->
<div class="section-bar">
  <h2 id="sec-title">Todas las canciones</h2>
  <div class="search-box">
    <input type="text" id="search" placeholder="Buscar...">
    <button>
      <svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><circle cx="11" cy="11" r="8"/><path d="m21 21-4.35-4.35"/></svg>
    </button>
  </div>
</div>

<!-- LISTA -->
<div class="track-list" id="track-list"></div>

<!-- FAB -->
<button class="fab" onclick="openModal()">
  <svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="3"><path d="M12 5v14M5 12h14"/></svg>
  Agregar
</button>

<!-- MODAL -->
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
      <label>URL de audio (.mp3 / .m4a / .ogg)</label>
      <input id="f-url" placeholder="https://archive.org/download/...">
      <div class="tooltip" id="url-tooltip"></div>
    </div>
    <div class="modal-btns">
      <button class="btn-cancel" onclick="closeModal()">Cancelar</button>
      <button class="btn-save" onclick="saveTrack()">Guardar</button>
    </div>
  </div>
</div>

<audio id="audio" crossorigin="anonymous"></audio>

<script>
const GENRES=["Todos","Pop","Rock","Hip-Hop","Electrónica","Jazz","Reggaeton","Latina","Clásica","Favoritos"];
const COLORS={Pop:"#6366f1",Rock:"#ff0000","Hip-Hop":"#f59e0b",Electrónica:"#06b6d4",Jazz:"#8b5cf6",Reggaeton:"#10b981",Latina:"#ec4899",Clásica:"#a78bfa"};
const EMOJI={Pop:"🎤",Rock:"🎸","Hip-Hop":"🎧",Electrónica:"🎛",Jazz:"🎷",Reggaeton:"🔥",Latina:"💃",Clásica:"🎻"};

const GENRE_KEYWORDS={
  Pop:["pop","say","blinding","shape","love","sweet","baby","girl","boy","night","day","heart"],
  Rock:["rock","bohemian","queen","guns","welcome","jungle","metal","hard","classic","nasty","zapata"],
  "Hip-Hop":["hip-hop","rap","sicko","mode","travis","eminem","kanye","dre","drill"],
  Electrónica:["electronic","levels","avicii","daft","skrillex","house","techno","synth"],
  Jazz:["jazz","take","five","brubeck","miles","coltrane","bebop","blues","swing"],
  Reggaeton:["reggaeton","calma","daddy","yankee","bad","bunny","perreo","tití"],
  Latina:["latina","bamba","ritchie","valens","salsa","merengue","cumbia","bachata","makossa","manu","dibango"],
  Clásica:["classical","beethoven","mozart","bach","furioso","eliseo","symphony","concerto"]
};

const STORAGE_KEY="metube_tracks";

let tracks=[],curGenre="Todos",curIdx=-1,curList=[],isPlaying=false,seeking=false,query="";
const audio=document.getElementById("audio");

function detectGenre(title,artist){
  const text=(title+" "+artist).toLowerCase();
  for(const [genre,keywords] of Object.entries(GENRE_KEYWORDS)){
    if(keywords.some(kw=>text.includes(kw))) return genre;
  }
  return "Pop";
}

function loadTracks(){
  const saved=localStorage.getItem(STORAGE_KEY);
  if(saved){
    try{
      tracks=JSON.parse(saved);
    }catch(e){
      const genre=detectGenre("Soul Makossa","Manu Dibango");
      tracks=[{id:Date.now(),title:"Soul Makossa",artist:"Manu Dibango",genre:genre,url:"https://archive.org/download/soul-makossa-manu-dibango-original/Soul%20Makossa%20-%20Manu%20Dibango%20%28Original%29.m4a",fav:false}];
      saveTracks();
    }
  }else{
    const genre=detectGenre("Soul Makossa","Manu Dibango");
    tracks=[{id:Date.now(),title:"Soul Makossa",artist:"Manu Dibango",genre:genre,url:"https://archive.org/download/soul-makossa-manu-dibango-original/Soul%20Makossa%20-%20Manu%20Dibango%20%28Original%29.m4a",fav:false}];
    saveTracks();
  }
}

function saveTracks(){
  localStorage.setItem(STORAGE_KEY,JSON.stringify(tracks));
}

const fmt=s=>{if(!s||isNaN(s))return"0:00";const m=Math.floor(s/60),sc=Math.floor(s%60);return m+":"+(sc<10?"0":"")+sc;};
const filteredList=()=>{
  let b=curGenre==="Todos"?[...tracks]:curGenre==="Favoritos"?tracks.filter(t=>t.fav):tracks.filter(t=>t.genre===curGenre);
  if(query.trim()) b=b.filter(t=>t.title.toLowerCase().includes(query)||t.artist.toLowerCase().includes(query));
  return b;
};

function renderTabs(){
  const el=document.getElementById("tabs");
  el.style.gridTemplateColumns=`repeat(${GENRES.length},1fr)`;
  el.innerHTML=GENRES.map(g=>`<button class="tab${g===curGenre?" active":""}" onclick="setGenre('${g}')">${g}</button>`).join("");
}

function renderList(){
  curList=filteredList();
  document.getElementById("sec-title").textContent=
    curGenre==="Todos"?"Todas las canciones":curGenre==="Favoritos"?"Favoritas":curGenre;
  const el=document.getElementById("track-list");
  if(!curList.length){el.innerHTML=`<div class="empty">No hay canciones en esta categoría.</div>`;return;}
  el.innerHTML=curList.map((t,i)=>{
    const col=COLORS[t.genre]||"#ff0000";
    const playing=tracks[curIdx]===t;
    const gi=tracks.indexOf(t);
    return`<div class="track-item${playing?" playing":""}" onclick="playAt(${i})">
      <span class="track-num">${i+1}</span>
      <div class="track-bars"><div class="tbar"></div><div class="tbar"></div><div class="tbar"></div></div>
      <div class="track-info">
        <div class="track-title">${t.title}</div>
        <div class="track-artist">${t.artist}</div>
      </div>
      <span class="track-genre" style="background:${col}18;color:${col}">${t.genre}</span>
      <div class="track-actions">
        <button class="track-fav${t.fav?" on":""}" onclick="favItem(event,${gi})" title="Favorito">${t.fav?"♥":"♡"}</button>
        <button class="track-delete" onclick="deleteTrack(event,${gi})" title="Eliminar">🗑️</button>
      </div>
    </div>`;
  }).join("");
}

function setGenre(g){curGenre=g;renderTabs();renderList();}

function playAt(i){
  const t=curList[i];
  curIdx=tracks.indexOf(t);
  if(!t.url){
    alert("Esta canción no tiene URL de audio asignada");
    return;
  }
  audio.src=t.url;
  audio.play().catch(err=>{
    console.error("Error al reproducir:",err);
    alert("No se puede reproducir esta canción. Verifica que la URL sea correcta.");
  });
  isPlaying=true;
  updatePlayerUI();
  renderList();
}

function updatePlayerUI(){
  const t=tracks[curIdx];
  if(!t)return;
  const col=COLORS[t.genre]||"#ff0000";
  document.getElementById("p-art").style.background=col+"22";
  document.getElementById("p-art").textContent=EMOJI[t.genre]||"🎵";
  document.getElementById("p-title").textContent=t.title;
  document.getElementById("p-artist").textContent=t.artist;
  const pf=document.getElementById("p-fav");
  pf.textContent=t.fav?"♥":"♡";
  pf.className="p-fav "+(t.fav?"on":"off");
  updatePlayButton();
}

function updatePlayButton(){
  const playIcon=document.querySelector(".play-icon");
  const pauseIcon=document.querySelector(".pause-icon");
  if(isPlaying){
    playIcon.style.display="none";
    pauseIcon.style.display="block";
  }else{
    playIcon.style.display="block";
    pauseIcon.style.display="none";
  }
}

function togglePlay(){
  if(curIdx<0){if(tracks.length)playAt(0);return;}
  if(audio.src){
    if(isPlaying){audio.pause();}else{audio.play().catch(err=>console.error("Error:",err));}
    isPlaying=!isPlaying;
  }else{isPlaying=!isPlaying;}
  updatePlayButton();
  renderList();
}

function nextTrack(){const li=filteredList();if(!li.length)return;const ci=li.indexOf(tracks[curIdx]);playAt((ci+1)%li.length);}
function prevTrack(){const li=filteredList();if(!li.length)return;const ci=li.indexOf(tracks[curIdx]);playAt((ci-1+li.length)%li.length);}
function toggleFav(){if(curIdx<0)return;tracks[curIdx].fav=!tracks[curIdx].fav;saveTracks();updatePlayerUI();renderList();}
function favItem(e,idx){e.stopPropagation();tracks[idx].fav=!tracks[idx].fav;saveTracks();if(curIdx===idx)updatePlayerUI();renderList();}

function deleteTrack(e,idx){
  e.stopPropagation();
  if(confirm(`¿Eliminar "${tracks[idx].title}"?`)){
    if(curIdx===idx){curIdx=-1;audio.pause();audio.src="";isPlaying=false;}
    tracks.splice(idx,1);
    saveTracks();
    updatePlayerUI();
    renderList();
  }
}

audio.addEventListener("timeupdate",()=>{
  if(seeking)return;
  const p=audio.duration?((audio.currentTime/audio.duration)*100):0;
  document.getElementById("prog").value=p;
  document.getElementById("cur").textContent=fmt(audio.currentTime);
  document.getElementById("dur").textContent=fmt(audio.duration);
});

audio.addEventListener("ended",()=>nextTrack());

audio.addEventListener("error",()=>{
  console.error("Error de audio: URL puede no ser accesible");
});

const prog=document.getElementById("prog");
prog.addEventListener("mousedown",()=>seeking=true);
prog.addEventListener("mouseup",function(){audio.currentTime=(this.value/100)*(audio.duration||0);seeking=false;});
document.getElementById("vol").addEventListener("input",function(){audio.volume=this.value;});
document.getElementById("search").addEventListener("input",function(){query=this.value.toLowerCase();renderList();});

function openModal(){document.getElementById("modal").classList.add("open");}
function closeModal(){document.getElementById("modal").classList.remove("open");}
document.getElementById("modal").addEventListener("click",function(e){if(e.target===this)closeModal();});

function saveTrack(){
  const ti=document.getElementById("f-title").value.trim(),ar=document.getElementById("f-artist").value.trim(),ur=document.getElementById("f-url").value.trim();
  if(!ti||!ar){alert("Ingresa título y artista");return;}
  if(ur&&!ur.startsWith("http")){alert("La URL debe comenzar con http:// o https://");return;}
  let gen=document.getElementById("f-genre").value;
  if(gen==="Auto-detectar") gen=detectGenre(ti,ar);
  tracks.push({id:Date.now(),title:ti,artist:ar,genre:gen,url:ur,fav:false});
  saveTracks();
  ["f-title","f-artist","f-url"].forEach(id=>document.getElementById(id).value="");
  document.getElementById("f-genre").value="Auto-detectar";
  closeModal();
  renderTabs();
  renderList();
}

loadTracks();
renderTabs();
renderList();

// LIMPIAR CUALQUIER TEXTO NO DESEADO QUE APAREZCA ANTES DEL HEADER
document.addEventListener('DOMContentLoaded',function(){
  const body=document.body;
  const firstChild=body.firstChild;
  if(firstChild && firstChild.nodeType===3 && firstChild.textContent.trim()){
    firstChild.remove();
  }
  const allNodes=Array.from(body.childNodes);
  allNodes.forEach(node=>{
    if(node.nodeType===3 && node.textContent.trim() && node!==document.querySelector('.header')){
      if(body.firstChild===node) node.remove();
    }
  });
});
</script>
</body>
</html>
