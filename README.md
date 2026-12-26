# Meine-Webseite
Werwolf Spiel
const socket = io();

let state = null;
let priv = null;
let myName = null;
let myVote = null;
let seerResult = null;
let mediumResult = null;

/* ===================== HILFSFUNKTIONEN ===================== */
function toast(msg){
  const t = document.getElementById('toast');
  t.textContent = msg; t.classList.add('show');
  clearTimeout(window._toastT);
  window._toastT = setTimeout(()=>t.classList.remove('show'), 1800);
}
function el(id){ return document.getElementById(id); }
function show(view){
  el('loginView').classList.toggle('hidden', view!=='login');
  el('gameView').classList.toggle('hidden', view!=='game');
}

/* ===================== ROLLEN-KONSTANTEN ===================== */
const ROLES = {
  werwolf:  { name:'Werwolf',          icon:'🐺', team:'wolf' },
  dorf:     { name:'Dorfbewohner',     icon:'🏠', team:'good' },
  hexe:     { name:'Hexe',             icon:'🧪', team:'good' },
  jaeger:   { name:'Jäger',            icon:'🔫', team:'good' },
  seher:    { name:'Seher',            icon:'🔮', team:'good' },
  medium:   { name:'Medium',           icon:'👻', team:'good' },
  doktor:   { name:'Doktor',           icon:'💉', team:'good' },
  maedchen: { name:'Kleines Mädchen',  icon:'👧', team:'good' }
};

/* ===================== LOGIN ===================== */
function createRoom(){
  const name = el('nameInput').value.trim();
  if(!name) return el('loginError').textContent = 'Bitte Namen eingeben';
  socket.emit('createRoom', { name }, res=>{
    if(res.error) return el('loginError').textContent = res.error;
    myName = name;
    show('game');
  });
}
function joinRoom(){
  const name = el('nameInput').value.trim();
  const code = el('codeInput').value.trim().toUpperCase();
  if(!name) return el('loginError').textContent = 'Bitte Namen eingeben';
  if(!code) return el('loginError').textContent = 'Bitte Raumcode eingeben';
  socket.emit('joinRoom', { code, name }, res=>{
    if(res.error) return el('loginError').textContent = res.error;
    myName = name;
    show('game');
  });
}

/* ===================== STATE-EMPFANG ===================== */
socket.on('state', s=>{
  if(s.phase === 'night' && state?.phase !== 'night'){
    seerResult = null;
    mediumResult = null;
  }
  state = s;
  if(myName) render();
});
socket.on('private', p=>{ priv = p; render(); });
socket.on('errorMsg', msg=> toast(msg));
socket.on('seerResult', r=>{ seerResult = r; render(); });
socket.on('mediumResult', r=>{ mediumResult = r; render(); });

/* ===================== RENDER ===================== */
function render(){
  if(!state || !priv) return;

  el('roomCode').textContent = state.code;
  el('myNameTag').textContent = myName;

  const tag = el('phaseTag');
  if(state.winner){
    tag.textContent = '🏁 Beendet';
    tag.className = 'phase-tag';
  } else {
    tag.textContent = {lobby:'Lobby', night:'🌙 Nacht', day:'☀️ Tag'}[state.phase] || state.phase;
    tag.className = 'phase-tag ' + state.phase;
  }

  const wb = el('winnerBanner');
  if(state.winner){
    wb.classList.remove('hidden');
    wb.className = 'winner ' + state.winner;
    wb.textContent = state.winner === 'dorf'
      ? '🏆 Das Dorf hat gewonnen!'
      : '🐺 Die Werwölfe haben gewonnen!';
  } else {
    wb.classList.add('hidden');
  }

  renderPlayerList();
  renderMyRole();
  renderActions();
  renderJaeger();
  renderLeaderPanel();
}

function renderPlayerList(){
  const ul = el('playerList');
  const counts = state.votes || {};
  ul.innerHTML = state.players.map(p=>{
    const voteCount = counts[p.name] || 0;
    const badges = [];
    if(p.isLeader) badges.push('🎩');
    if(voteCount>0 && state.phase==='day') badges.push(`🗳️ ${voteCount}`);
    return `<li class="${p.alive?'':'dead'}">
      <span>${p.alive?'':'💀 '}${p.name}</span>
      <span>${badges.join(' ')}</span>
    </li>`;
  }).join('');
}

function renderMyRole(){
  const box = el('roleBox');
  const desc = el('roleDesc');
  const hexeInfo = el('hexeInfo');
  const deadNotice = el('deadNotice');

  if(priv.myRoleInfo){
    box.textContent = `${priv.myRoleInfo.icon} ${priv.myRoleInfo.name}`;
    box.className = 'big-role ' + priv.myRoleInfo.team;
    desc.textContent = priv.myRoleInfo.desc;
  } else {
    box.textContent = '–';
    box.className = 'big-role';
    desc.textContent = 'Warte auf Spielstart…';
  }

  if(priv.myRole === 'hexe' && priv.hexeStatus){
    hexeInfo.textContent = `🧪 Heiltrank: ${priv.hexeStatus.heal} · ☠️ Gifttrank: ${priv.hexeStatus.poison}`;
  } else {
    hexeInfo.textContent = '';
  }

  const me = state.players.find(p=>p.name===myName);
  deadNotice.classList.toggle('hidden', !me || me.alive);
}

/* ===================== AKTIONEN ===================== */
function renderActions(){
  const title = el('actionTitle');
  const area = el('actionArea');
  const me = state.players.find(p=>p.name===myName);

  if(state.winner){
    title.textContent = '🏁 Spiel beendet';
    area.innerHTML = `<p class="hint">Der Spielleiter hat das Spiel beendet.</p>`;
    return;
  }
  if(state.phase === 'lobby'){
    title.textContent = '⏳ Warten';
    area.innerHTML = `<p class="hint">Warte, bis der Spielleiter das Spiel startet.</p>`;
    return;
  }
  if(!me || !me.alive){
    title.textContent = '💀 Zuschauer';
    area.innerHTML = `<p class="hint">Du bist tot und kannst nicht mehr handeln.</p>`;
    return;
  }

  if(state.phase === 'night'){
    title.textContent = '🌙 Nachtaktion';
    renderNightAction(area);
  } else if(state.phase === 'day'){
    title.textContent = '☀️ Abstimmung';
    renderDayVote(area);
  }
}

function renderNightAction(area){
  if(!priv.myRole) return;
  const role = priv.myRole;
  const alive = state.players.filter(p=>p.alive && p.name!==myName);

  /* ---------- WERWOLF ---------- */
  if(role==='werwolf'){
    if(state.wolfLocked){
      // Alle Wölfe haben gewählt → Ziel gelocked
      area.innerHTML = `
        <div class="wolf-locked">
          Opfer steht fest:
          <span class="target">🐺 ${priv.hexeVictim || '–'}</span>
        </div>
        <p class="hint center" style="margin-top:.6rem">Warte auf die anderen Rollen…</p>`;
      // Hinweis: hexeVictim ist nur bei Hexe gesetzt – hier nutzen wir wolfVotesPublic
    } else {
      let html = `<p class="hint">Wählt gemeinsam euer Opfer. Sobald alle Wölfe gestimmt haben, steht das Ziel fest.</p>
        <div class="action-list">${alive.map(p=>`<button data-target="${p.name}" onclick="pickWolf('${p.name}',this)">${p.name}</button>`).join('')}</div>`;
      if(priv.wolfVotesPublic && priv.wolfVotesPublic.length > 0){
        html += `<div class="wolf-vote-box">
          <h4>🐺 Eure Stimmen</h4>
          ${priv.wolfVotesPublic.map(v=>`
            <div class="vote-line">
              <span class="voter">${v.voter}</span>
              <span class="target">→ ${v.target}</span>
            </div>`).join('')}
        </div>`;
      }
      html += `<div class="wolf-waiting">⏳ Warte auf die anderen Werwölfe…</div>`;
      area.innerHTML = html;
    }
    return;
  }

  /* ---------- HEXE ---------- */
  if(role==='hexe'){
    const hs = state.hexeStatus || {heal:0,poison:0};
    const victim = priv.hexeVictim; // nur gesetzt, wenn gelocked
    let html = '';

    if(victim){
      html += `<div class="hexe-victim">
        <div class="label">Die Werwölfe haben gewählt:</div>
        <div class="victim">🐺 ${victim}</div>
      </div>`;
    } else {
      html += `<div class="hexe-victim">
        <div class="label">Warte auf die Werwölfe…</div>
        <div class="none">⏳ Noch kein Opfer</div>
      </div>`;
    }

    html += `<p class="hint">🧪 Heiltrank: ${hs.heal} · ☠️ Gifttrank: ${hs.poison}</p>`;

    if(hs.heal > 0){
      if(victim){
        html += `<div class="row">
          <button onclick="pickHexe('${victim}','heal')">🧪 ${victim} heilen</button>
        </div>`;
      } else {
        html += `<div class="row">
          <button disabled>🧪 Heilen (Opfer noch nicht bekannt)</button>
        </div>`;
      }
    }

    if(hs.poison > 0){
      html += `<div class="action-list" style="margin-top:.5rem">
        <p class="hint" style="margin-bottom:.3rem">Oder vergiften:</p>
        ${alive.map(p=>`<button data-target="${p.name}" onclick="pickHexe('${p.name}','poison',this)">☠️ Vergiften: ${p.name}</button>`).join('')}
      </div>`;
    }

    html += `<div class="row" style="margin-top:.5rem">
      <button class="secondary" onclick="hexeNothing()">Nichts tun</button>
    </div>`;
    area.innerHTML = html;
    return;
  }

  /* ---------- DOKTOR ---------- */
  if(role==='doktor'){
    area.innerHTML = `<p class="hint">Wen möchtest du diese Nacht schützen? (Auch dich selbst.)</p>
      <div class="action-list">
        ${state.players.filter(p=>p.alive).map(p=>`
          <button data-target="${p.name}" onclick="pickDoctor('${p.name}',this)">
            ${p.name}${p.name===myName?' (du)':''}
          </button>`).join('')}
      </div>`;
    return;
  }

  /* ---------- SEHER ---------- */
  if(role==='seher'){
    const locked = priv.seerLocked;
    let html = `<p class="hint">Wessen Gesinnung möchtest du prüfen? (1× pro Nacht)</p>`;
    if(locked){
      html += `<p class="seer-locked">🔮 Du hast diese Nacht bereits geprüft.</p>`;
    } else {
      html += `<div class="action-list">${alive.map(p=>`<button data-target="${p.name}" onclick="pickSeer('${p.name}',this)">${p.name}</button>`).join('')}</div>`;
    }
    if(seerResult){
      html += `<div class="seer-result ${seerResult.isWolf?'wolf':'good'}">
        ${seerResult.target} ist ${seerResult.isWolf?'BÖSE 🐺':'GUT 🏡'}
      </div>`;
    }
    area.innerHTML = html;
    return;
  }

  /* ---------- MEDIUM ---------- */
  if(role==='medium'){
    let html = `<p class="hint">Stelle dem Totenreich eine Ja/Nein-Frage:</p>
      <textarea id="mediumQ" placeholder="z. B. Ist Anna ein Werwolf?"></textarea>
      <div class="row"><button onclick="askMedium()">Frage senden</button></div>`;
    if(mediumResult !== null){
      html += `<div class="seer-result ${mediumResult.answer?'good':'wolf'}">
        Antwort: ${mediumResult.answer ? 'JA ✅' : 'NEIN ❌'}
      </div>`;
    }
    area.innerHTML = html;
    return;
  }

  if(role==='jaeger'){
    area.innerHTML = `<p class="hint">Du bist der Jäger. Wenn du stirbst, darfst du jemanden mitnehmen.</p>`;
    return;
  }
  if(role==='maedchen'){
    area.innerHTML = `<p class="hint">Du schläfst – keine Aktion nötig. Sei einfach aufmerksam.</p>`;
    return;
  }

  area.innerHTML = `<p class="hint">Du schläfst. Gute Nacht!</p>`;
}

/* ===================== AKTIONEN SENDEN ===================== */
function pickWolf(target, btn){
  btn.parentElement.querySelectorAll('button').forEach(b=>b.classList.remove('selected'));
  btn.classList.add('selected');
  socket.emit('nightAction', { action:'wolf', target });
  toast(`🐺 Stimme für ${target}`);
}
function pickDoctor(target, btn){
  btn.parentElement.querySelectorAll('button').forEach(b=>b.classList.remove('selected'));
  btn.classList.add('selected');
  socket.emit('nightAction', { action:'doctor', target });
  toast(`💉 Schützt ${target}`);
}
function pickSeer(target, btn){
  btn.parentElement.querySelectorAll('button').forEach(b=>b.classList.remove('selected'));
  btn.classList.add('selected');
  socket.emit('nightAction', { action:'seer', target });
  toast(`🔮 Prüft ${target}`);
}
function pickHexe(target, action, btn){
  if(btn){
    btn.parentElement.querySelectorAll('button').forEach(b=>b.classList.remove('selected'));
    btn.classList.add('selected');
  }
  socket.emit('nightAction', { action, target });
  toast(action==='heal' ? `🧪 Heilt ${target}` : `☠️ Vergiftet ${target}`);
}
function hexeNothing(){ toast('Nichts getan'); }
function askMedium(){
  const q = el('mediumQ')?.value.trim();
  if(!q) return toast('Bitte Frage eingeben');
  socket.emit('nightAction', { action:'medium', question:q });
  mediumResult = null;
  toast('Frage gesendet');
}

/* ===================== TAG-ABSTIMMUNG ===================== */
function renderDayVote(area){
  const alive = state.players.filter(p=>p.alive && p.name!==myName);
  area.innerHTML = `
    <p class="hint">Wen möchtest du hinrichten?</p>
    <div class="action-list">
      ${alive.map(p=>`<button data-target="${p.name}" onclick="vote('${p.name}',this)">${p.name}</button>`).join('')}
    </div>
  `;
  if(myVote){
    area.querySelector(`button[data-target="${myVote}"]`)?.classList.add('selected');
  }
}
function vote(target, btn){
  btn.parentElement.querySelectorAll('button').forEach(b=>b.classList.remove('selected'));
  btn.classList.add('selected');
  myVote = target;
  socket.emit('vote', { target });
  toast(`Stimme für ${target}`);
}

/* ===================== JÄGER-MENÜ ===================== */
function renderJaeger(){
  const card = el('jaegerCard');
  const area = el('jaegerArea');
  if(!state.jaegerShotPending){
    card.classList.add('hidden');
    return;
  }
  const pending = state.jaegerShotPending;
  const me = state.players.find(p=>p.name===myName);
  const amJaeger = pending.jaegerName === myName && me;
  if(!amJaeger){
    card.classList.add('hidden');
    return;
  }
  card.classList.remove('hidden');
  const targets = state.players.filter(p=>p.alive && p.name!==myName);
  area.innerHTML = `
    <p class="hint">Du bist gestorben – wähle dein letztes Ziel!</p>
    <div class="action-list jaeger-area">
      ${targets.map(p=>`<button onclick="jaegerShoot('${p.name}')">🔫 ${p.name}</button>`).join('')}
    </div>
  `;
}
function jaegerShoot(target){
  socket.emit('jaegerShoot', { target });
  toast(`Jäger schießt auf ${target}`);
}

/* ===================== SPIELLEITER-PANEL ===================== */
function renderLeaderPanel(){
  const card = el('leaderCard');
  if(!priv.isLeader){
    card.classList.add('hidden');
    return;
  }
  card.classList.remove('hidden');
  const area = el('leaderArea');
  let html = '';

  if(state.phase === 'lobby'){
    html += `<p class="hint" style="margin-bottom:.8rem">Mindestens 5 Spieler.</p>`;
    html += `<button onclick="socket.emit('startGame')" ${state.players.length<5?'disabled':''}>
      🎲 Spiel starten & Rollen verteilen
    </button>`;
  } else if(state.winner){
    html += `<p class="hint">Spiel beendet. Gewinner: <b>${state.winner==='dorf'?'Dorf':'Werwölfe'}</b></p>`;
    html += `<button class="secondary" style="margin-top:1rem" onclick="socket.emit('resetGame')">
      🔄 Neues Spiel starten
    </button>`;
  } else {
    if(state.phase === 'night'){
      html += `<button onclick="socket.emit('resolveNight')" ${!state.wolfLocked?'disabled':''}>
        🌅 Nacht auflösen
      </button>`;
      html += `<p class="hint" style="margin-top:.5rem">
        ${state.wolfLocked
          ? `🐺 Werwolf-Opfer: <b>${priv.leaderView?.night?.wolfTarget || '–'}</b>`
          : '⏳ Warte, bis alle Wölfe gewählt haben.'}
      </p>`;
    } else if(state.phase === 'day'){
      html += `<button class="secondary" onclick="socket.emit('startNight')">
        🌙 Nacht starten
      </button>`;

      html += `<h3 style="margin:1rem 0 .5rem;color:var(--muted);font-size:.85rem">Abstimmung</h3>`;
      const counts = state.votes || {};
      if(Object.keys(counts).length === 0){
        html += `<p class="hint">Noch keine Stimmen.</p>`;
      } else {
        html += `<ul class="player-list">`;
        Object.entries(counts).sort((a,b)=>b[1]-a[1]).forEach(([name,count])=>{
          html += `<li><span>${name}</span>
            <span style="display:flex;gap:.4rem;align-items:center">
              <b>${count} 🗳️</b>
              <button class="small" onclick="socket.emit('executePlayer',{name:'${name}'})">☠️ Hinrichten</button>
            </span>
          </li>`;
        });
        html += `</ul>`;
      }
    }

    // Sieger-Buttons (immer sichtbar im laufenden Spiel)
    html += `<div class="winner-buttons" style="margin-top:1rem">
      <h3 style="color:var(--muted);font-size:.85rem;margin-bottom:.5rem">Spiel beenden</h3>
      <div class="row">
        <button class="dorf" onclick="socket.emit('setWinner',{winner:'dorf'})">🏆 Dorf gewinnt</button>
        <button class="wolf" onclick="socket.emit('setWinner',{winner:'wolf'})">🐺 Wölfe gewinnen</button>
      </div>
    </div>`;

    // Alle Rollen
    html += `<h3 style="margin:1rem 0 .5rem;color:var(--muted);font-size:.85rem">Alle Rollen</h3>`;
    html += `<ul class="player-list">`;
    priv.leaderView.playersWithRoles.forEach(p=>{
      const info = ROLES[p.role];
      html += `<li class="${p.alive?'':'dead'}">
        <span>${p.alive?'':'💀 '}${p.name}</span>
        <span class="role-badge ${info?.team||''}">${info?.icon||''} ${info?.name||'–'}</span>
        <button class="small secondary" onclick="socket.emit('toggleAlive',{name:'${p.name}'})">
          ${p.alive?'☠️':'♻️'}
        </button>
      </li>`;
    });
    html += `</ul>`;

    // Nacht-Aktionen
    if(state.phase === 'night' && priv.leaderView?.night){
      const n = priv.leaderView.night;
      html += `<h3 style="margin:1rem 0 .5rem;color:var(--muted);font-size:.85rem">Nacht-Aktionen (live)</h3>`;
      html += `<ul class="player-list">`;
      html += n.wolfLocked
        ? `<li><span>🐺 Werwolf-Ziel</span><b>${n.wolfTarget}</b></li>`
        : `<li><span>🐺 Werwolf-Ziel</span><i style="color:var(--muted)">offen</i></li>`;
      html += n.doctor ? `<li><span>💉 Doktor schützt</span><b>${n.doctor}</b></li>` : '';
      html += n.healUsed ? `<li><span>🧪 Hexe heilt</span><b>${n.healUsed}</b></li>` : '';
      html += n.poisonUsed ? `<li><span>☠️ Hexe vergiftet</span><b>${n.poisonUsed}</b></li>` : '';
      html += n.seerTarget ? `<li><span>🔮 Seher prüft</span><b>${n.seerTarget}</b></li>` : '';
      html += `</ul>`;

      if(n.mediumQuestion){
        html += `<div style="margin-top:1rem;padding:.8rem;background:#141721;border-radius:8px">
          <p class="hint">👻 Medium fragt:</p>
          <p style="font-weight:700;margin:.4rem 0">"${n.mediumQuestion}"</p>
          <div class="row">
            <button class="small" onclick="socket.emit('mediumAnswer',{answer:true})">✅ Ja</button>
            <button class="small secondary" onclick="socket.emit('mediumAnswer',{answer:false})">❌ Nein</button>
          </div>
        </div>`;
      }
    }
  }

  html += `<button class="secondary" style="margin-top:1rem" onclick="socket.emit('resetGame')">
    🔄 Spiel zurücksetzen
  </button>`;
  area.innerHTML = html;
}

/* ===================== START ===================== */
show('login');
el('codeInput').addEventListener('keypress', e=>{ if(e.key==='Enter') joinRoom(); });
el('nameInput').addEventListener('keypress', e=>{ if(e.key==='Enter') el('codeInput').focus(); });
