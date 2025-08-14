<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>拡張ワンナイト人狼</title>
  <style>
    * { margin: 0; padding: 0; box-sizing: border-box; }
    body { font-family: 'Hiragino Sans', 'ヒラギノ角ゴシック', 'Meiryo', sans-serif; background: linear-gradient(135deg, #667eea 0%, #764ba2 100%); min-height: 100vh; display: flex; align-items: center; justify-content: center; color: #333; }
    .game-container { background: white; border-radius: 20px; box-shadow: 0 20px 40px rgba(0,0,0,0.1); padding: 40px; max-width: 960px; width: 94%; text-align: center; position: relative; overflow: hidden; }
    .game-container::before { content: ''; position: absolute; top: -50%; left: -50%; width: 200%; height: 200%; background: radial-gradient(circle, rgba(255,255,255,0.08) 0%, transparent 70%); animation: shimmer 3s ease-in-out infinite; pointer-events: none; }
    @keyframes shimmer { 0%,100% { transform: rotate(0deg);} 50% { transform: rotate(180deg);} }
    h1 { font-size: 2.5em; margin-bottom: 30px; background: linear-gradient(45deg, #667eea, #764ba2); -webkit-background-clip: text; -webkit-text-fill-color: transparent; background-clip: text; }
    .setup-section { margin-bottom: 30px; }
    .player-input { display: flex; gap: 10px; margin-bottom: 20px; align-items: center; justify-content: center; flex-wrap: wrap; }
    input[type="text"], input[type="number"] { padding: 12px 16px; border: 2px solid #e0e0e0; border-radius: 10px; font-size: 16px; transition: all .3s ease; min-width: 80px; }
    input[type="text"] { min-width: 220px; }
    input[type="text"]:focus, input[type="number"]:focus { outline: none; border-color: #667eea; box-shadow: 0 0 0 3px rgba(102,126,234,.12); }
    button { padding: 12px 20px; background: linear-gradient(45deg, #667eea, #764ba2); color: white; border: none; border-radius: 10px; font-size: 16px; cursor: pointer; transition: all .2s ease; position: relative; overflow: hidden; }
    button:hover { transform: translateY(-2px); box-shadow: 0 5px 15px rgba(102,126,234,.3); }
    button:disabled { opacity: .55; cursor: not-allowed; transform: none; box-shadow: none; }
    .players-list { display: flex; flex-wrap: wrap; gap: 10px; justify-content: center; margin: 10px 0 0; }
    .player-card { background: linear-gradient(135deg,#f093fb 0%,#f5576c 100%); color: #fff; padding: 10px 14px; border-radius: 20px; font-weight: 700; display: flex; align-items: center; gap: 8px; }
    .remove-btn { background: rgba(255,255,255,.3); border: none; border-radius: 50%; width: 20px; height: 20px; cursor: pointer; font-size: 12px; color: #fff; display: grid; place-items: center; }
    .role-setup { background: rgba(0,0,0,0.05); border-radius: 15px; padding: 18px; margin-top: 18px; }
    .role-config { display: grid; grid-template-columns: repeat(auto-fit, minmax(220px, 1fr)); gap: 12px; margin: 14px 0; }
    .role-item { display: flex; align-items: center; justify-content: space-between; background: #fff; padding: 12px; border-radius: 10px; box-shadow: 0 2px 5px rgba(0,0,0,.06); }
    .role-item.werewolf-team { border-left: 4px solid #dc3545; }
    .role-item.villager-team { border-left: 4px solid #28a745; }
    .role-item.third-party { border-left: 4px solid #fd7e14; }
    .role-info { display: flex; align-items: center; gap: 10px; text-align: left; }
    .team-badge { font-size: 10px; padding: 2px 6px; border-radius: 8px; color: white; font-weight: bold; }
    .team-badge.werewolf-team { background: #dc3545; }
    .team-badge.villager-team { background: #28a745; }
    .team-badge.third-party { background: #fd7e14; }
    .role-count-display { margin: 12px 0 0; padding: 12px; background: rgba(102,126,234,.1); border-radius: 10px; font-size: 14px; }
    .warning { color: #dc3545; font-weight: bold; }
    .success { color: #28a745; font-weight: bold; }
    .role-card { background: #fff; border: 3px solid #e0e0e0; border-radius: 15px; padding: 20px; margin: 10px; min-height: 150px; display: flex; flex-direction: column; align-items: center; justify-content: center; transition: all .3s ease; position: relative; overflow: hidden; }
    .role-card.werewolf { border-color: #dc3545; background: linear-gradient(135deg,#ffafaf 0%,#ff6b6b 100%); }
    .role-card.villager { border-color: #28a745; background: linear-gradient(135deg,#b8f5c7 0%,#6bcf7f 100%); }
    .role-card.seer { border-color: #ffc107; background: linear-gradient(135deg,#fff3cd 0%,#ffd93d 100%); }
    .role-card.thief { border-color: #6f42c1; background: linear-gradient(135deg,#e2d5f1 0%,#b794f6 100%); }
    .role-card.teruteru { border-color: #fd7e14; background: linear-gradient(135deg,#fed7aa 0%,#fb923c 100%); }
    .role-card.madman { border-color: #dc3545; background: linear-gradient(135deg,#ffc9c9 0%,#ff8a95 100%); }
    .role-card.believer { border-color: #dc3545; background: linear-gradient(135deg,#ffb3b3 0%,#ff7a8a 100%); }
    .role-card.detective { border-color: #17a2b8; background: linear-gradient(135deg,#b8f0ff 0%,#74c0fc 100%); }
    .role-card.appraiser { border-color: #6610f2; background: linear-gradient(135deg,#e0cffc 0%,#c084fc 100%); }
    .role-card.lupin { border-color: #6c757d; background: linear-gradient(135deg,#f1f3f4 0%,#9ca3af 100%); }
    .role-card.possessed { border-color: #e83e8c; background: linear-gradient(135deg,#f8d7da 0%,#f5b7c1 100%); }
    .role-card.revealed { animation: flipCard .6s ease-in-out; }
    @keyframes flipCard { 0% { transform: rotateY(0);} 50% { transform: rotateY(90deg);} 100% { transform: rotateY(0);} }
    .role-icon { font-size: 2em; margin-bottom: 10px; }
    .game-phase { margin: 26px 0; padding: 18px; background: rgba(0,0,0,0.05); border-radius: 15px; }
    .hidden { display: none; }
    .timer { font-size: 1.4em; font-weight: bold; color: #dc3545; margin: 10px 0; }
    .voting-section { display: flex; flex-wrap: wrap; gap: 12px; justify-content: center; margin: 14px 0; }
    .vote-button { background: linear-gradient(135deg,#74b9ff 0%,#0984e3 100%); padding: 12px 16px; border-radius: 10px; font-size: 15px; font-weight: bold; }
    .grave-button { background: linear-gradient(135deg,#6c757d 0%,#495057 100%); padding: 12px 16px; border-radius: 10px; font-size: 15px; font-weight: bold; }
    .result-section { background: linear-gradient(135deg,#55efc4 0%,#00b894 100%); padding: 26px; border-radius: 15px; margin-top: 16px; color: #fff; }
    .result-section.werewolf-win { background: linear-gradient(135deg,#ff7675 0%,#d63031 100%); }
    .result-section.third-party-win { background: linear-gradient(135deg,#fdcb6e 0%,#e17055 100%); }
    .small { font-size: 12px; color: #666; }
  </style>
</head>
<body>
  <div class="game-container">
    <h1>🐺 拡張ワンナイト人狼 🌙</h1>
    <div id="setup-phase">
      <div class="setup-section">
        <h2>プレイヤー登録</h2>
        <div class="player-input">
          <input type="text" id="player-name" placeholder="プレイヤー名を入力" />
          <button id="add-player">追加</button>
        </div>
        <div class="players-list" id="players-list"></div>
      </div>
      <div class="setup-section">
        <div class="role-setup">
          <h3>役職設定</h3>
          <div class="role-config" id="role-config"></div>
          <div class="role-count-display" id="role-count-display"></div>
        </div>
        <button id="start-btn" disabled>ゲーム開始</button>
      </div>
    </div>
    <div id="player-confirm-phase" class="hidden">
      <h2 id="player-confirm-text">〇〇さんですか？</h2>
      <button id="confirm-yes">はい</button>
      <button id="confirm-no">いいえ</button>
    </div>
    <div id="role-phase" class="hidden">
      <h2>あなたの役職を確認してください</h2>
      <div id="role-display"></div>
    </div>
    <div id="night-phase" class="hidden">
      <div class="game-phase">
        <h2>🌙 夜フェーズ</h2>
        <div id="night-actions"></div>
        <button id="day-btn" class="hidden">朝になりました</button>
      </div>
    </div>
    <div id="seer-action" class="hidden">
      <h2>🔮 占い師のターン</h2>
      <p>占いたいプレイヤーまたは墓地のカードを選んでください</p>
      <div class="voting-section" id="seer-targets"></div>
    </div>
    <div id="thief-action" class="hidden">
      <h2>🕵️ 怪盗のターン</h2>
      <p>役職を交換したいプレイヤーを選んでください（交換しない場合は「交換しない」を選択）</p>
      <div class="voting-section" id="thief-targets"></div>
    </div>
    <div id="believer-action" class="hidden">
      <h2>🙏 狂信者のターン</h2>
      <div id="believer-info"></div>
    </div>
    <div id="detective-action" class="hidden">
      <h2>🕵️‍♂️ 探偵のターン</h2>
      <div id="detective-info"></div>
    </div>
    <div id="appraiser-action" class="hidden">
      <h2>⚖️ 鑑定士のターン</h2>
      <div id="appraiser-info"></div>
    </div>
    <div id="lupin-action" class="hidden">
      <h2>🎭 ルパンのターン</h2>
      <div id="lupin-info"></div>
    </div>
    <div id="possessed-action" class="hidden">
      <h2>👻 憑き人のターン</h2>
      <p>憑きたいプレイヤーを選んでください</p>
      <div class="voting-section" id="possessed-targets"></div>
    </div>
    <div id="day-phase" class="hidden">
      <div class="game-phase">
        <h2>☀️ 昼フェーズ - 議論タイム</h2>
        <div class="timer" id="timer">3:00</div>
        <p>人狼を見つけて投票してください！</p>
        <button id="vote-btn" class="hidden">投票開始</button>
      </div>
    </div>
    <div id="voting-phase" class="hidden">
      <h2 id="voter-title">投票</h2>
      <div class="voting-section" id="voting-section"></div>
      <p class="small" id="voting-progress"></p>
    </div>
    <div id="result-phase" class="hidden">
      <div class="result-section" id="result-section"></div>
      <button id="reset-btn">新しいゲーム</button>
    </div>
  </div>
  <script>
    let players = [];
    let roles = [];
    let graveyard = [];
    let currentPlayerIndex = 0;
    let gameData = {};
    let displayRoles = {};
    let votes = {};
    let currentVoterIndex = 0;
    let roleConfig = { werewolf: 1, villager: 2, seer: 1, thief: 1, teruteru: 0, madman: 0, believer: 0, detective: 0, appraiser: 0, lupin: 0, possessed: 0 };

    const roleTemplates = {
      werewolf: { name: '人狼', icon: '🐺', description: '村人を騙して生き残れ！', team: 'werewolf-team' },
      villager: { name: '村人', icon: '👨', description: '人狼を見つけ出そう！', team: 'villager-team' },
      seer: { name: '占い師', icon: '🔮', description: '誰か一人か墓地カードの正体がわかる', team: 'villager-team' },
      thief: { name: '怪盗', icon: '🕵️', description: '誰かと役職を交換できる（見た目は変わらない）', team: 'villager-team' },
      teruteru: { name: 'てるてる', icon: '☀️', description: '追放されると勝利する第三陣営', team: 'third-party' },
      madman: { name: '狂人', icon: '🤪', description: '人狼陣営。人狼が勝つと一緒に勝利', team: 'werewolf-team' },
      believer: { name: '狂信者', icon: '🙏', description: '人狼陣営。人狼が誰かわかる', team: 'werewolf-team' },
      detective: { name: '探偵', icon: '🕵️‍♂️', description: '人狼陣営の数がわかる', team: 'villager-team' },
      appraiser: { name: '鑑定士', icon: '⚖️', description: '墓地の2枚の役職がわかる', team: 'villager-team' },
      lupin: { name: 'ルパン', icon: '🎭', description: '占い師・探偵の存在がわかる', team: 'werewolf-team' },
      possessed: { name: '憑き人', icon: '👻', description: '誰かに憑き、その人の陣営で勝利', team: 'third-party' }
    };

    function h(s){return String(s).replace(/[&<>"']/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;","\"":"&quot;","'":"&#39;"}[c]));}
    function q(s){return JSON.stringify(String(s));}

    function initializeRoleConfig() {
      const configEl = document.getElementById('role-config');
      configEl.innerHTML = Object.entries(roleTemplates).map(([key, data]) => (
        `<div class="role-item ${data.team}">
          <div class="role-info">
            <span style="font-size:1.5em;">${data.icon}</span>
            <div>
              <div style="font-weight:700; display: flex; align-items: center; gap: 6px;">
                ${h(data.name)}
                <span class="team-badge ${data.team}">
                  ${data.team === 'werewolf-team' ? '人狼' : data.team === 'villager-team' ? '市民' : '第三'}
                </span>
              </div>
              <div style="font-size:.85em;color:#666;">${h(data.description)}</div>
            </div>
          </div>
          <input type="number" id="role-${h(key)}" value="${roleConfig[key] || 0}" min="0" max="10" />
        </div>`
      )).join('');
      Object.keys(roleTemplates).forEach(key=>{
        const el=document.getElementById(`role-${key}`);
        el.addEventListener('change',e=>{updateRoleConfig(key,e.target.value)});
      });
      updateRoleDisplay();
    }

    function updateRoleConfig(roleKey, value) {
      roleConfig[roleKey] = parseInt(value) || 0;
      updateRoleDisplay();
      updateStartButton();
    }

    function updateRoleDisplay() {
      const totalRoles = Object.values(roleConfig).reduce((s, c) => s + c, 0);
      const playerCount = players.length;
      const el = document.getElementById('role-count-display');
      let cls = '', text = '';
      if (playerCount === 0) text = 'プレイヤーを登録してください';
      else if (totalRoles < playerCount) { cls = 'warning'; text = `警告: 役職が不足しています（プレイヤー${playerCount}人 > 役職${totalRoles}枚）`; }
      else if (totalRoles === playerCount) { cls = 'success'; text = `OK: 役職数がプレイヤー数と一致（${playerCount}人）`; }
      else { cls = 'success'; text = `OK: 余った役職は墓地に配置（プレイヤー${playerCount}人、役職${totalRoles}枚、墓地${totalRoles - playerCount}枚）`; }
      el.innerHTML = `<div class="${cls}">合計役職数: ${totalRoles}枚 | プレイヤー数: ${playerCount}人<br>${text}</div>`;
    }

    function addPlayer() {
      const nameInput = document.getElementById('player-name');
      const name = (nameInput.value || '').trim();
      if (name && players.length < 8 && !players.includes(name)) {
        players.push(name);
        nameInput.value = '';
        updatePlayersList();
        updateRoleDisplay();
        updateStartButton();
      }
    }

    function removePlayer(name) {
      players = players.filter(p => p !== name);
      updatePlayersList();
      updateRoleDisplay();
      updateStartButton();
    }

    function updatePlayersList() {
      const listEl = document.getElementById('players-list');
      listEl.innerHTML = players.map(name => (
        `<div class="player-card">${h(name)}<button class="remove-btn" data-name=${q(name)}>×</button></div>`
      )).join('');
      listEl.querySelectorAll('.remove-btn').forEach(btn=>{
        btn.addEventListener('click',()=>removePlayer(btn.getAttribute('data-name')));
      });
    }

    function updateStartButton() {
      const btn = document.getElementById('start-btn');
      const totalRoles = Object.values(roleConfig).reduce((s,c) => s + c, 0);
      const hasWerewolf = roleConfig.werewolf > 0;
      const validPlayer = players.length >= 3 && players.length <= 8;
      const validRoleCount = totalRoles >= players.length;
      btn.disabled = !(validPlayer && validRoleCount && hasWerewolf);
      if (!validPlayer) btn.textContent = `プレイヤーが必要 (${players.length}/3-8人)`;
      else if (!hasWerewolf) btn.textContent = '人狼が必要です';
      else if (!validRoleCount) btn.textContent = '役職が不足しています';
      else btn.textContent = 'ゲーム開始';
    }

    function assignRoles() {
      const playerCount = players.length;
      roles = [];
      graveyard = [];
      Object.entries(roleConfig).forEach(([key, count]) => { for (let i = 0; i < count; i++) roles.push(key); });
      for (let i = roles.length - 1; i > 0; i--) { const j = Math.floor(Math.random() * (i + 1)); [roles[i], roles[j]] = [roles[j], roles[i]]; }
      const wolfIdx = roles.map((r,i) => r==='werewolf'?i:-1).filter(i=>i!==-1);
      if (wolfIdx.length>0) {
        let wolfInPlayers = false; for (let i=0;i<playerCount;i++) if (roles[i]==='werewolf') { wolfInPlayers = true; break; }
        if (!wolfInPlayers) { const firstWolf = wolfIdx[0]; const randPlayerIdx = Math.floor(Math.random()*playerCount); [roles[firstWolf], roles[randPlayerIdx]] = [roles[randPlayerIdx], roles[firstWolf]]; }
      }
      gameData.playerRoles = {}; displayRoles = {};
      gameData.possessedTarget = null;
      players.forEach((p, i) => { gameData.playerRoles[p] = roles[i]; displayRoles[p] = roles[i]; });
      graveyard = roles.slice(playerCount);
    }

    function startGame() {
      const totalRoles = Object.values(roleConfig).reduce((s,c)=>s+c,0);
      if (players.length < 3 || totalRoles < players.length || roleConfig.werewolf <= 0) return;
      assignRoles();
      currentPlayerIndex = 0;
      document.getElementById('setup-phase').classList.add('hidden');
      document.getElementById('player-confirm-phase').classList.remove('hidden');
      showPlayerConfirm();
    }

    function showPlayerConfirm() {
      const player = players[currentPlayerIndex];
      document.getElementById('player-confirm-text').textContent = `${player}さんですか？`;
    }

    function confirmPlayer(isCorrect) {
      if (isCorrect) {
        document.getElementById('player-confirm-phase').classList.add('hidden');
        document.getElementById('role-phase').classList.remove('hidden');
        showRoleToPlayer();
      } else {
        currentPlayerIndex = (currentPlayerIndex + 1) % players.length;
        showPlayerConfirm();
      }
    }

    function showRoleToPlayer() {
      const player = players[currentPlayerIndex];
      const displayRole = displayRoles[player];
      const info = roleTemplates[displayRole];
      const roleEl = document.getElementById('role-display');
      roleEl.innerHTML = `
        <h3>${h(player)}さんの番です</h3>
        <div class="role-card ${displayRole} revealed">
          <div class="role-icon">${info.icon}</div>
          <h3>${h(info.name)}</h3>
          <p>${h(info.description)}</p>
        </div>
      `;
      const actBtn = document.createElement('button');
      if (['seer', 'thief', 'believer', 'detective', 'appraiser', 'lupin', 'possessed'].includes(displayRole)) {
        actBtn.textContent = 'アクションを実行';
        actBtn.addEventListener('click',()=>startPlayerAction(player,displayRole));
        roleEl.appendChild(actBtn);
      } else {
        actBtn.textContent = '確認しました';
        actBtn.addEventListener('click',nextPlayer);
        roleEl.appendChild(actBtn);
      }
    }

    function startPlayerAction(player, role) {
      if (role === 'seer') showSeerAction(player);
      else if (role === 'thief') showThiefAction(player);
      else if (role === 'believer') showBelieverAction(player);
      else if (role === 'detective') showDetectiveAction(player);
      else if (role === 'appraiser') showAppraiserAction(player);
      else if (role === 'lupin') showLupinAction(player);
      else if (role === 'possessed') showPossessedAction(player);
    }

    function nextPlayer() {
      document.querySelectorAll('.game-container > div').forEach(el => {
        if (!el.id.includes('setup') && !el.id.includes('player-confirm') && !el.id.includes('night') && !el.id.includes('day') && !el.id.includes('voting') && !el.id.includes('result')) {
          el.classList.add('hidden');
        }
      });
      currentPlayerIndex++;
      if (currentPlayerIndex < players.length) {
        document.getElementById('player-confirm-phase').classList.remove('hidden');
        showPlayerConfirm();
      } else {
        startWerewolfPhase();
      }
    }

    function startWerewolfPhase() {
      document.querySelectorAll('.game-container > div').forEach(el => {
        if (!el.id.includes('night') && !el.id.includes('day') && !el.id.includes('voting') && !el.id.includes('result')) {
          el.classList.add('hidden');
        }
      });
      const wolves = players.filter(p => gameData.playerRoles[p] === 'werewolf');
      if (wolves.length > 0) {
        document.getElementById('night-phase').classList.remove('hidden');
        showWerewolfPhase(wolves);
      } else {
        showNightSummary();
      }
    }

    function showWerewolfPhase(werewolves) {
      const message = werewolves.length === 1 ? `🐺 ${werewolves[0]}さん、あなたは一人の人狼です。` : `🐺 人狼は ${werewolves.join(', ')} さんです。お互いを確認してください。`;
      document.getElementById('night-actions').innerHTML = `
        <h3>人狼フェーズ</h3>
        <p>${h(message)}</p>
      `;
      const b=document.createElement('button'); b.textContent='確認しました'; b.addEventListener('click',showNightSummary); document.getElementById('night-actions').appendChild(b);
    }

    function showNightSummary() {
      document.querySelectorAll('.game-container > div').forEach(el => {
        if (!el.id.includes('night') && !el.id.includes('day') && !el.id.includes('voting') && !el.id.includes('result')) {
          el.classList.add('hidden');
        }
      });
      document.getElementById('night-phase').classList.remove('hidden');
      document.getElementById('night-actions').innerHTML = `
        <h3>夜が終わりました</h3>
        <p>全ての夜行動が完了しました</p>
      `;
      setTimeout(() => { document.getElementById('day-btn').classList.remove('hidden'); }, 800);
    }

    function showSeerAction(seerPlayer) {
      document.getElementById('role-phase').classList.add('hidden');
      document.getElementById('seer-action').classList.remove('hidden');
      const targets = players.filter(p => p !== seerPlayer);
      const wrap = document.getElementById('seer-targets');
      wrap.innerHTML = '';
      targets.forEach(p=>{
        const btn=document.createElement('button'); btn.className='vote-button'; btn.textContent=p; btn.addEventListener('click',()=>seerDivine('player',p)); wrap.appendChild(btn);
      });
      if (graveyard.length>0){ const btn=document.createElement('button'); btn.className='grave-button'; btn.textContent='🪦 墓地のカード'; btn.addEventListener('click',()=>seerDivine('grave',null)); wrap.appendChild(btn); }
    }

    function seerDivine(targetType, target) {
      let resultHtml = '';
      if (targetType === 'player') {
        const r = gameData.playerRoles[target];
        const info = roleTemplates[r];
        resultHtml = `
          <h2>🔮 占い結果</h2>
          <div class="role-card ${r} revealed">
            <div class="role-icon">${info.icon}</div>
            <h3>${h(target)}さんは${h(info.name)}です</h3>
            <p>※実際の役職を占った結果です</p>
          </div>`;
      } else if (targetType === 'grave') {
        const idx = Math.floor(Math.random()*graveyard.length);
        const r = graveyard[idx];
        const info = roleTemplates[r];
        resultHtml = `
          <h2>🔮 占い結果（墓地）</h2>
          <div class="role-card ${r} revealed">
            <div class="role-icon">${info.icon}</div>
            <h3>墓地のカードは${h(info.name)}です</h3>
            <p>※墓地から1枚ランダムに選ばれました</p>
          </div>`;
      }
      const wrap=document.getElementById('seer-action');
      wrap.innerHTML = resultHtml; const b=document.createElement('button'); b.textContent='確認しました'; b.addEventListener('click',nextPlayer); wrap.appendChild(b);
    }

    function showThiefAction(thiefPlayer) {
      document.getElementById('role-phase').classList.add('hidden');
      document.getElementById('thief-action').classList.remove('hidden');
      const targets = players.filter(p => p !== thiefPlayer);
      const wrap = document.getElementById('thief-targets');
      wrap.innerHTML = '';
      targets.forEach(p=>{ const btn=document.createElement('button'); btn.className='vote-button'; btn.textContent=p; btn.addEventListener('click',()=>thiefSwap(thiefPlayer,p)); wrap.appendChild(btn); });
      const nbtn=document.createElement('button'); nbtn.className='vote-button'; nbtn.textContent='交換しない'; nbtn.addEventListener('click',()=>thiefSwap(thiefPlayer,null)); wrap.appendChild(nbtn);
    }

    function thiefSwap(thief, target) {
      if (target) {
        const thiefRole = gameData.playerRoles[thief];
        const targetRole = gameData.playerRoles[target];
        gameData.playerRoles[thief] = targetRole;
        gameData.playerRoles[target] = thiefRole;
        const info = roleTemplates[targetRole];
        document.getElementById('thief-action').innerHTML = `
          <h2>🕵️ 交換結果</h2>
          <div class="role-card ${targetRole} revealed">
            <div class="role-icon">${info.icon}</div>
            <h3>${h(target)}さんと役職を交換しました</h3>
            <h3>あなたは実際は${h(info.name)}になりました</h3>
            <p>※見た目（表示役職）は怪盗のままです</p>
          </div>
        `;
        const b=document.createElement('button'); b.textContent='確認しました'; b.addEventListener('click',nextPlayer); document.getElementById('thief-action').appendChild(b);
      } else {
        const wrap=document.getElementById('thief-action');
        wrap.innerHTML = `<h2>🕵️ 交換結果</h2><p>役職交換をしませんでした</p>`; const b=document.createElement('button'); b.textContent='確認しました'; b.addEventListener('click',nextPlayer); wrap.appendChild(b);
      }
    }

    function showBelieverAction(believerPlayer) {
      document.getElementById('role-phase').classList.add('hidden');
      document.getElementById('believer-action').classList.remove('hidden');
      const wolves = players.filter(p => gameData.playerRoles[p] === 'werewolf');
      const message = wolves.length === 0 ? '現在、プレイヤーの中に人狼はいません。' : 
                     wolves.length === 1 ? `人狼は ${wolves[0]} さんです。` : 
                     `人狼は ${wolves.join(', ')} さんです。`;
      document.getElementById('believer-info').innerHTML = `
        <h3>🙏 狂信者の能力</h3>
        <p style="font-size: 1.1em; font-weight: bold;">${h(message)}</p>
        <p style="margin-top: 10px; color: #666;">※あなたは人狼陣営です。人狼が勝利すれば一緒に勝利します。</p>
      `;
      const b=document.createElement('button'); b.textContent='確認しました'; b.addEventListener('click',nextPlayer); document.getElementById('believer-info').appendChild(b);
    }

    function showDetectiveAction(detectivePlayer) {
      document.getElementById('role-phase').classList.add('hidden');
      document.getElementById('detective-action').classList.remove('hidden');
      const werewolfTeamCount = players.filter(p => {
        const role = gameData.playerRoles[p];
        return ['werewolf', 'madman', 'believer', 'lupin'].includes(role);
      }).length;
      document.getElementById('detective-info').innerHTML = `
        <h3>🕵️‍♂️ 探偵の能力</h3>
        <p style="font-size: 1.1em; font-weight: bold;">プレイヤーの中に人狼陣営は ${werewolfTeamCount} 人います。</p>
        <p style="margin-top: 10px; color: #666;">※人狼、狂人、狂信者、ルパンが人狼陣営です。</p>
      `;
      const b=document.createElement('button'); b.textContent='確認しました'; b.addEventListener('click',nextPlayer); document.getElementById('detective-info').appendChild(b);
    }

    function showAppraiserAction(appraiserPlayer) {
      document.getElementById('role-phase').classList.add('hidden');
      document.getElementById('appraiser-action').classList.remove('hidden');
      let message = '';
      if (graveyard.length === 0) {
        message = '墓地にカードがありません。';
      } else if (graveyard.length === 1) {
        const info = roleTemplates[graveyard[0]];
        message = `墓地のカードは ${info.icon} ${info.name} です。`;
      } else {
        const shuffled = [...graveyard].sort(() => Math.random() - 0.5);
        const card1 = shuffled[0];
        const card2 = shuffled[1];
        const info1 = roleTemplates[card1];
        const info2 = roleTemplates[card2];
        message = `墓地のカードは ${info1.icon} ${info1.name} と ${info2.icon} ${info2.name} です。`;
      }
      document.getElementById('appraiser-info').innerHTML = `
        <h3>⚖️ 鑑定士の能力</h3>
        <p style="font-size: 1.1em; font-weight: bold;">${h(message)}</p>
        <p style="margin-top: 10px; color: #666;">※墓地から最大2枚の役職を確認できます。</p>
      `;
      const b=document.createElement('button'); b.textContent='確認しました'; b.addEventListener('click',nextPlayer); document.getElementById('appraiser-info').appendChild(b);
    }

    function showLupinAction(lupinPlayer) {
      document.getElementById('role-phase').classList.add('hidden');
      document.getElementById('lupin-action').classList.remove('hidden');
      const hasSeer = players.some(p => gameData.playerRoles[p] === 'seer');
      const hasDetective = players.some(p => gameData.playerRoles[p] === 'detective');
      let message = '';
      if (hasSeer && hasDetective) {
        message = 'プレイヤーの中に占い師と探偵の両方がいます。';
      } else if (hasSeer) {
        message = 'プレイヤーの中に占い師がいます（探偵はいません）。';
      } else if (hasDetective) {
        message = 'プレイヤーの中に探偵がいます（占い師はいません）。';
      } else {
        message = 'プレイヤーの中に占い師も探偵もいません。';
      }
      document.getElementById('lupin-info').innerHTML = `
        <h3>🎭 ルパンの能力</h3>
        <p style="font-size: 1.1em; font-weight: bold;">${h(message)}</p>
        <p style="margin-top: 10px; color: #666;">※あなたは人狼陣営です。誰が占い師や探偵かはわかりません。</p>
      `;
      const b=document.createElement('button'); b.textContent='確認しました'; b.addEventListener('click',nextPlayer); document.getElementById('lupin-info').appendChild(b);
    }

    function showPossessedAction(possessedPlayer) {
      document.getElementById('role-phase').classList.add('hidden');
      document.getElementById('possessed-action').classList.remove('hidden');
      const targets = players.filter(p => p !== possessedPlayer);
      const wrap = document.getElementById('possessed-targets');
      wrap.innerHTML = '';
      targets.forEach(p=>{
        const btn=document.createElement('button'); btn.className='vote-button'; btn.textContent=p; btn.addEventListener('click',()=>possessedAttach(possessedPlayer,p)); wrap.appendChild(btn);
      });
    }

    function possessedAttach(possessedPlayer, target) {
      gameData.possessedTarget = target;
      const targetRole = gameData.playerRoles[target];
      const info = roleTemplates[targetRole];
      document.getElementById('possessed-action').innerHTML = `
        <h2>👻 憑依結果</h2>
        <div class="role-card ${targetRole} revealed">
          <div class="role-icon">${info.icon}</div>
          <h3>${h(target)}さんに憑きました</h3>
          <h3>相手の役職は${h(info.name)}です</h3>
          <p>※${h(target)}さんの陣営が勝利し、あなたと${h(target)}さんが両方生存していれば追加勝利します</p>
        </div>
      `;
      const b=document.createElement('button'); b.textContent='確認しました'; b.addEventListener('click',nextPlayer); document.getElementById('possessed-action').appendChild(b);
    }

    function startDay() {
      document.querySelectorAll('.game-container > div').forEach(el => {
        if (!el.id.includes('day') && !el.id.includes('voting') && !el.id.includes('result')) {
          el.classList.add('hidden');
        }
      });
      document.getElementById('day-phase').classList.remove('hidden');
      startDiscussionTimer();
    }

    function startDiscussionTimer() {
      let timeLeft = 180;
      const timerEl = document.getElementById('timer');
      const voteBtn = document.getElementById('vote-btn');
      voteBtn.classList.add('hidden');
      const timer = setInterval(() => {
        const m = Math.floor(timeLeft / 60);
        const s = timeLeft % 60; timerEl.textContent = `${m}:${String(s).padStart(2,'0')}`;
        if (timeLeft <= 0) { clearInterval(timer); voteBtn.classList.remove('hidden'); }
        timeLeft--;
      }, 1000);
    }

    function startVoting() {
      document.getElementById('day-phase').classList.add('hidden');
      document.getElementById('voting-phase').classList.remove('hidden');
      votes = {}; currentVoterIndex = 0;
      promptNextVoter();
    }

    function promptNextVoter() {
      if (currentVoterIndex >= players.length) { tallyVotes(); return; }
      const voter = players[currentVoterIndex];
      document.getElementById('voter-title').textContent = `投票：${voter}さんの番`;
      document.getElementById('voting-progress').textContent = `${currentVoterIndex+1} / ${players.length} 人 進行中`;
      const section = document.getElementById('voting-section');
      section.innerHTML = '';
      players.forEach(p=>{ const btn=document.createElement('button'); btn.className='vote-button'; btn.textContent=p; btn.addEventListener('click',()=>castVote(voter,p)); section.appendChild(btn); });
    }

    function castVote(voter, target) { votes[voter] = target; currentVoterIndex++; promptNextVoter(); }

    function tallyVotes() {
      const counts = {}; let maxVotes = 0;
      Object.values(votes).forEach(t => { counts[t] = (counts[t] || 0) + 1; maxVotes = Math.max(maxVotes, counts[t]); });
      const eliminated = Object.entries(counts).filter(([p,c]) => c === maxVotes).map(([p]) => p);
      
      // 勝利判定
      const results = determineWinner(eliminated);
      
      const votesList = players.map(p => `${p} → ${votes[p] || '—'}`).join('<br>');
      const allRoles = Object.entries(displayRoles).map(([name, disp]) => {
        const actual = gameData.playerRoles[name];
        const dInfo = roleTemplates[disp];
        const aInfo = roleTemplates[actual];
        return disp === actual ? `${h(name)}: ${dInfo.icon} ${h(dInfo.name)}` : `${h(name)}: ${dInfo.icon} ${h(dInfo.name)} → ${aInfo.icon} ${h(aInfo.name)}`;
      }).join('<br>');
      const gy = graveyard.length ? `<h3>墓地のカード</h3><p style="font-size:.95em;">${graveyard.map(r=>`${roleTemplates[r].icon} ${h(roleTemplates[r].name)}`).join(' , ')}</p>` : '';
      
      document.getElementById('voting-phase').classList.add('hidden');
      document.getElementById('result-phase').classList.remove('hidden');
      const resultSection = document.getElementById('result-section');
      resultSection.className = `result-section ${results.winType}`;
      resultSection.innerHTML = `
        <h2>ゲーム結果</h2>
        <div style="margin: 20px 0;">
          ${results.messages.map(msg => `<p style="font-size: 1.1em; margin: 8px 0;">${msg}</p>`).join('')}
        </div>
        <h3>追放されたプレイヤー</h3>
        <p style="font-size:1.05em; font-weight:700;">${h(eliminated.join(' , '))}</p>
        <h3>投票一覧</h3>
        <p style="font-size:.95em; line-height:1.6;">${votesList}</p>
        <h3>全員の役職</h3>
        <p style="font-size:.95em; line-height:1.6;">${allRoles}</p>
        ${gy}
        <p class="small" style="margin-top:10px;">※「表示役職 → 実際の役職」形式で表示。矢印がない場合は交換なし。</p>
      `;
    }

    function determineWinner(eliminated) {
      const messages = [];
      let winType = 'villager-win';
      
      // てるてる勝利チェック
      const teruteruEliminated = eliminated.filter(p => gameData.playerRoles[p] === 'teruteru');
      if (teruteruEliminated.length > 0) {
        messages.push(`🌞 てるてる（${teruteruEliminated.join(', ')}）の勝利！ 追放されることで勝利しました！`);
        winType = 'third-party-win';
        
        // 憑き人の追加勝利チェック
        const possessedPlayer = players.find(p => gameData.playerRoles[p] === 'possessed');
        if (possessedPlayer && gameData.possessedTarget && 
            teruteruEliminated.includes(gameData.possessedTarget) && 
            !eliminated.includes(possessedPlayer)) {
          messages.push(`👻 憑き人（${possessedPlayer}）も追加勝利！ 憑いた相手と共に生存しています！`);
        }
        
        return { messages, winType };
      }
      
      // 人狼勝利チェック
      const wolfKilled = eliminated.some(p => gameData.playerRoles[p] === 'werewolf');
      if (!wolfKilled) {
        messages.push(`🐺 人狼陣営の勝利！ 人狼は追放されませんでした。`);
        winType = 'werewolf-win';
        
        // 人狼陣営メンバーの表示
        const werewolfTeam = players.filter(p => {
          const role = gameData.playerRoles[p];
          return ['werewolf', 'madman', 'believer', 'lupin'].includes(role);
        });
        if (werewolfTeam.length > 0) {
          messages.push(`勝利メンバー: ${werewolfTeam.join(', ')}`);
        }
        
        // 憑き人の追加勝利チェック
        const possessedPlayer = players.find(p => gameData.playerRoles[p] === 'possessed');
        if (possessedPlayer && gameData.possessedTarget && 
            werewolfTeam.includes(gameData.possessedTarget) && 
            !eliminated.includes(possessedPlayer) && !eliminated.includes(gameData.possessedTarget)) {
          messages.push(`👻 憑き人（${possessedPlayer}）も追加勝利！ 憑いた相手と共に生存しています！`);
        }
        
        return { messages, winType };
      }
      
      // 村人陣営勝利
      messages.push(`🎉 村人陣営の勝利！ 追放者の中に人狼がいました。`);
      winType = 'villager-win';
      
      // 村人陣営メンバーの表示
      const villagerTeam = players.filter(p => {
        const role = gameData.playerRoles[p];
        return ['villager', 'seer', 'thief', 'detective', 'appraiser'].includes(role);
      });
      if (villagerTeam.length > 0) {
        messages.push(`勝利メンバー: ${villagerTeam.join(', ')}`);
      }
      
      // 憑き人の追加勝利チェック
      const possessedPlayer = players.find(p => gameData.playerRoles[p] === 'possessed');
      if (possessedPlayer && gameData.possessedTarget && 
          villagerTeam.includes(gameData.possessedTarget) && 
          !eliminated.includes(possessedPlayer) && !eliminated.includes(gameData.possessedTarget)) {
        messages.push(`👻 憑き人（${possessedPlayer}）も追加勝利！ 憑いた相手と共に生存しています！`);
      }
      
      return { messages, winType };
    }

    function resetGame() {
      players = []; roles = []; graveyard = []; currentPlayerIndex = 0;
      gameData = {}; displayRoles = {}; votes = {}; currentVoterIndex = 0;
      document.querySelectorAll('.game-container > div').forEach(el => el.classList.add('hidden'));
      document.getElementById('setup-phase').classList.remove('hidden');
      document.getElementById('players-list').innerHTML = '';
      document.getElementById('player-name').value = '';
      updateRoleDisplay(); updateStartButton();
    }

    document.getElementById('player-name').addEventListener('keypress', e => { if (e.key === 'Enter') addPlayer(); });
    document.getElementById('add-player').addEventListener('click', addPlayer);
    document.getElementById('start-btn').addEventListener('click', startGame);
    document.getElementById('confirm-yes').addEventListener('click', ()=>confirmPlayer(true));
    document.getElementById('confirm-no').addEventListener('click', ()=>confirmPlayer(false));
    document.getElementById('day-btn').addEventListener('click', startDay);
    document.getElementById('vote-btn').addEventListener('click', startVoting);
    document.getElementById('reset-btn').addEventListener('click', resetGame);
    window.addEventListener('load', () => { initializeRoleConfig(); updateStartButton(); });
  </script>
</body>
</html>
