<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>KIW//TABUNG</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link href="https://fonts.googleapis.com/css2?family=Orbitron:wght@600;800&family=JetBrains+Mono:wght@400;600;700&display=swap" rel="stylesheet">
  <style>
    :root {
      --bg: #040b18;
      --panel: rgba(9, 24, 49, 0.88);
      --panel-2: #0a1830;
      --cyan: #22d3ee;
      --cyan-soft: rgba(34, 211, 238, 0.28);
      --green: #34d399;
      --red: #f87171;
      --text: #e6f4ff;
      --muted: #8fb3d4;
      --border: rgba(56, 189, 248, 0.34);
    }

    * { box-sizing: border-box; }

    body {
      margin: 0;
      min-height: 100vh;
      background-color: var(--bg);
      background-image:
        linear-gradient(to right, rgba(34, 211, 238, 0.065) 1px, transparent 1px),
        linear-gradient(to bottom, rgba(34, 211, 238, 0.065) 1px, transparent 1px);
      background-size: 26px 26px;
      color: var(--text);
      font-family: 'JetBrains Mono', ui-monospace, SFMono-Regular, monospace;
      display: flex;
      justify-content: center;
      padding-bottom: 82px;
    }

    .hud-font { font-family: 'Orbitron', 'JetBrains Mono', monospace; }

    .app {
      width: 100%;
      max-width: 460px;
      padding: 16px 14px 24px;
    }

    .topbar {
      display: flex;
      align-items: center;
      justify-content: space-between;
      margin-bottom: 14px;
    }

    .brand {
      font-weight: 800;
      letter-spacing: 1.5px;
      font-size: 18px;
      color: var(--cyan);
      text-shadow: 0 0 12px var(--cyan-soft);
    }

    .sub { font-size: 12px; color: var(--muted); margin-top: 2px; }

    .topbar-right { display: flex; align-items: center; gap: 10px; }

    .icon-btn {
      position: relative;
      width: 38px; height: 38px;
      border-radius: 10px;
      border: 1px solid var(--border);
      background: var(--panel);
      color: var(--text);
      cursor: pointer;
      display: grid; place-items: center;
    }
    .icon-btn:hover { border-color: var(--cyan); box-shadow: 0 0 12px var(--cyan-soft); }
    .badge-dot {
      position: absolute; top: 6px; right: 7px;
      width: 7px; height: 7px; border-radius: 50%;
      background: var(--cyan); box-shadow: 0 0 8px var(--cyan);
      display: none;
    }
    .badge-dot.show { display: block; }

    .avatar {
      width: 38px; height: 38px;
      border-radius: 50%;
      border: 1.5px solid var(--cyan);
      background: linear-gradient(135deg, #0ea5e9, #1e3a8a);
      display: grid; place-items: center;
      font-weight: 800; font-size: 13px;
      box-shadow: 0 0 10px var(--cyan-soft);
    }

    .card {
      background: var(--panel);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 14px;
      margin-bottom: 12px;
      box-shadow: inset 0 0 24px rgba(14, 165, 233, 0.06);
    }

    .label-sm { font-size: 10px; letter-spacing: 1.2px; color: var(--muted); text-transform: uppercase; }

    .total-val {
      font-size: 30px;
      font-weight: 800;
      color: var(--cyan);
      margin: 6px 0 14px;
      text-shadow: 0 0 16px var(--cyan-soft);
      word-break: break-word;
    }

    .pockets {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 8px;
    }

    .pocket-val { font-weight: 700; font-size: 13px; margin-top: 3px; }

    .actions {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 10px;
      margin-bottom: 12px;
    }

    .action-btn {
      background: var(--panel);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 14px 8px;
      color: var(--text);
      cursor: pointer;
      display: flex; flex-direction: column; align-items: center; gap: 6px;
      font-size: 12px; font-weight: 600;
      font-family: inherit;
    }
    .action-btn:hover { border-color: var(--cyan); box-shadow: 0 0 14px var(--cyan-soft); }
    .action-btn svg { color: var(--cyan); }

    .two-col {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 10px;
      margin-bottom: 12px;
    }
    .two-col .card { margin-bottom: 0; }
    .stat-num { font-size: 15px; font-weight: 700; margin-top: 6px; }
    .stat-in { color: var(--green); }
    .stat-out { color: var(--red); }

    .chart-wrap { margin-top: 8px; }
    svg.chart { width: 100%; height: 155px; display: block; }

    .level-row {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 10px;
    }

    .progress {
      height: 8px;
      background: rgba(148, 163, 184, 0.18);
      border-radius: 999px;
      overflow: hidden;
      margin-top: 10px;
    }
    .progress > div {
      height: 100%;
      background: linear-gradient(90deg, #06b6d4, #67e8f9);
      box-shadow: 0 0 10px var(--cyan-soft);
      transition: width 0.25s ease;
    }

    .misi-btn {
      background: rgba(34, 211, 238, 0.14);
      border: 1px solid var(--cyan);
      color: var(--cyan);
      padding: 7px 12px;
      border-radius: 8px;
      font-weight: 700;
      font-size: 11px;
      font-family: inherit;
      cursor: pointer;
    }
    .misi-btn:disabled {
      opacity: 0.45; cursor: not-allowed;
      border-color: var(--muted); color: var(--muted);
    }

    .chips { display: flex; gap: 6px; flex-wrap: wrap; margin: 10px 0; }
    .chip {
      padding: 5px 10px; font-size: 11px; border-radius: 999px;
      border: 1px solid var(--border); background: transparent; color: var(--muted);
      cursor: pointer; font-family: inherit;
    }
    .chip.active { border-color: var(--cyan); color: var(--cyan); background: rgba(34, 211, 238, 0.12); }

    .tx-item {
      display: flex; justify-content: space-between; align-items: center; gap: 10px;
      padding: 9px 0; border-bottom: 1px solid rgba(148, 163, 184, 0.14);
      font-size: 12px;
    }
    .tx-item:last-child { border-bottom: none; }
    .tx-meta { font-size: 10px; color: var(--muted); margin-top: 2px; }

    .input-row { display: flex; gap: 8px; margin-top: 8px; }
    input, select {
      width: 100%;
      padding: 10px;
      border-radius: 8px;
      border: 1px solid var(--border);
      background: var(--bg);
      color: var(--text);
      font-family: inherit;
      font-size: 13px;
    }

    .btn {
      padding: 9px 13px; border-radius: 8px;
      border: 1px solid var(--border); background: transparent;
      color: var(--text); cursor: pointer; font-family: inherit; font-size: 12px;
    }
    .btn.primary { background: var(--cyan); color: #04101f; font-weight: 700; border-color: var(--cyan); }
    .btn.danger { border-color: rgba(248, 113, 113, 0.5); color: var(--red); }

    .menu-grid { display: grid; gap: 8px; margin-top: 10px; }

    .modal-backdrop {
      position: fixed; inset: 0;
      background: rgba(2, 6, 15, 0.8);
      display: none;
      align-items: center; justify-content: center;
      padding: 16px;
      z-index: 30;
    }
    .modal-backdrop.open { display: flex; }
    .modal {
      width: 100%; max-width: 380px;
      background: var(--panel-2);
      border: 1px solid var(--cyan);
      border-radius: 14px;
      padding: 16px;
      max-height: 85vh; overflow-y: auto;
    }
    .modal h3 { margin: 0 0 12px; color: var(--cyan); font-size: 15px; }
    .modal label { display: block; font-size: 11px; color: var(--muted); margin: 9px 0 4px; }
    .modal-actions { display: flex; gap: 8px; margin-top: 14px; justify-content: flex-end; }

    .nav {
      position: fixed; bottom: 0; left: 0; right: 0;
      background: rgba(5, 13, 28, 0.96);
      border-top: 1px solid var(--border);
      display: flex; justify-content: center;
      z-index: 20;
    }
    .nav-inner {
      width: 100%; max-width: 460px;
      display: grid; grid-template-columns: repeat(5, 1fr);
    }
    .nav button {
      background: none; border: none; color: var(--muted);
      padding: 9px 4px 11px; font-size: 10px; cursor: pointer;
      display: flex; flex-direction: column; align-items: center; gap: 4px;
      font-family: inherit;
    }
    .nav button.active { color: var(--cyan); font-weight: 700; }
    .hidden { display: none; }
  </style>
</head>
<body>
  <div class="app">
    <div class="topbar">
      <div>
        <div class="brand hud-font">KIW//TABUNG</div>
        <div class="sub" id="greetingText">halo, Kiw</div>
      </div>
      <div class="topbar-right">
        <button class="icon-btn" id="notifBtn" title="Notifikasi">
          <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M18 8a6 6 0 1 0-12 0c0 7-3 9-3 9h18s-3-2-3-9"/><path d="M13.73 21a2 2 0 0 1-3.46 0"/></svg>
          <span class="badge-dot" id="notifDot"></span>
        </button>
        <div class="avatar hud-font" id="avatarText">KW</div>
      </div>
    </div>

    <!-- TAB: BERANDA -->
    <section id="tab-beranda">
      <div class="card">
        <div class="label-sm">Total Tabungan (Simulasi)</div>
        <div class="total-val hud-font" id="totalSaldo">Rp 0</div>
        <div class="pockets">
          <div><div class="label-sm">Utama</div><div class="pocket-val" id="pUtama">Rp 0</div></div>
          <div><div class="label-sm">Darurat</div><div class="pocket-val" id="pDarurat">Rp 0</div></div>
          <div><div class="label-sm">Target</div><div class="pocket-val" id="pTarget">Rp 0</div></div>
        </div>
      </div>

      <div class="actions">
        <button class="action-btn" onclick="openModal('tambah')">
          <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"><path d="M12 5v14M5 12h14"/></svg>
          <span>Tambah</span>
        </button>
        <button class="action-btn" onclick="openModal('tarik')">
          <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"><path d="M5 12h14"/></svg>
          <span>Tarik</span>
        </button>
        <button class="action-btn" onclick="openModal('transfer')">
          <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"><path d="M7 10l-4 4 4 4M3 14h14M17 14l4-4-4-4M21 10H7"/></svg>
          <span>Transfer</span>
        </button>
      </div>

      <div class="two-col">
        <div class="card">
          <div class="label-sm">Pemasukan bulan ini</div>
          <div class="stat-num stat-in" id="inMonth">Rp 0</div>
        </div>
        <div class="card">
          <div class="label-sm">Pengeluaran bulan ini</div>
          <div class="stat-num stat-out" id="outMonth">Rp 0</div>
        </div>
      </div>

      <div class="card">
        <div class="label-sm hud-font" style="color:var(--cyan);font-size:11px;">&gt; SALDO 30 HARI</div>
        <div class="chart-wrap">
          <svg class="chart" id="chartSvg" viewBox="0 0 400 155"></svg>
        </div>
      </div>

      <div class="card">
        <div class="level-row">
          <div>
            <div style="font-weight:700;font-size:12px;" id="levelText">LEVEL 2 · Pemula</div>
            <div class="sub" id="streakText">🔥 streak 1 hari · 🪙 38 koin</div>
          </div>
          <button class="misi-btn hud-font" onclick="switchTab('misi')">MISI</button>
        </div>
        <div class="progress"><div id="xpBar" style="width:45%"></div></div>
      </div>
    </section>

    <!-- TAB: TABUNGAN -->
    <section id="tab-tabungan" class="hidden">
      <div class="card">
        <div class="label-sm">Rincian Kantong</div>
        <div class="tx-item"><span>Kantong Utama</span><strong id="dUtama">Rp 0</strong></div>
        <div class="tx-item"><span>Dana Darurat</span><strong id="dDarurat">Rp 0</strong></div>
        <div class="tx-item"><span>Target Impian</span><strong id="dTarget">Rp 0</strong></div>
      </div>

      <div class="card">
        <div class="label-sm">Target Tabungan Impian</div>
        <div class="sub" id="goalLabel" style="margin-top:6px;">Belum ada target</div>
        <div class="progress"><div id="goalBar" style="width:0%"></div></div>
        <div class="input-row">
          <input type="text" id="goalNameInput" placeholder="Nama target (mis. HP baru)" />
          <input type="number" id="goalAmountInput" min="1000" placeholder="Nominal" />
        </div>
        <button class="btn primary" style="width:100%;margin-top:8px;" onclick="saveGoal()">Simpan Target</button>
      </div>
    </section>

    <!-- TAB: LAPORAN -->
    <section id="tab-laporan" class="hidden">
      <div class="card">
        <div class="level-row">
          <div class="label-sm">Riwayat Transaksi</div>
          <button class="btn danger" style="padding:4px 9px;font-size:10px;" onclick="undoLastTx()">Hapus Terakhir</button>
        </div>
        <div class="chips" id="filterChips">
          <button class="chip active" onclick="setFilter('ALL')">Semua</button>
          <button class="chip" onclick="setFilter('TAMBAH')">Tambah</button>
          <button class="chip" onclick="setFilter('TARIK')">Tarik</button>
          <button class="chip" onclick="setFilter('TRANSFER')">Transfer</button>
        </div>
        <div id="txList"></div>
      </div>
    </section>

    <!-- TAB: MISI -->
    <section id="tab-misi" class="hidden">
      <div class="card">
        <div class="label-sm">Misi Harian (Reset tiap hari)</div>
        <div id="missionList" style="margin-top:6px;"></div>
      </div>
    </section>

    <!-- TAB: MENU -->
    <section id="tab-menu" class="hidden">
      <div class="card">
        <div class="label-sm">Profil</div>
        <div class="input-row">
          <input type="text" id="nameInput" placeholder="Nama sapaan" />
          <button class="btn primary" onclick="saveName()">Simpan</button>
        </div>
      </div>

      <div class="card">
        <div class="label-sm">Backup & Data</div>
        <p class="sub" style="margin-top:6px;">Data tersimpan otomatis di browser (<code>localStorage</code>) tanpa GitHub atau server.</p>
        <div class="menu-grid">
          <button class="btn primary" onclick="exportData()">Export Backup (.json)</button>
          <button class="btn" onclick="document.getElementById('importFile').click()">Import Backup (.json)</button>
          <input type="file" id="importFile" accept=".json" class="hidden" onchange="importData(event)" />
          <button class="btn danger" onclick="resetAll()">Reset Semua Data</button>
        </div>
      </div>
    </section>
  </div>

  <!-- MODAL TRANSAKSI -->
  <div class="modal-backdrop" id="modalBackdrop">
    <div class="modal">
      <h3 class="hud-font" id="modalTitle">Tambah Tabungan</h3>
      <label id="fromLabel">Kantong</label>
      <select id="fromPocket">
        <option value="utama">Utama</option>
        <option value="darurat">Darurat</option>
        <option value="target">Target</option>
      </select>
      <div id="toGroup" class="hidden">
        <label>Ke Kantong</label>
        <select id="toPocket">
          <option value="darurat">Darurat</option>
          <option value="target">Target</option>
          <option value="utama">Utama</option>
        </select>
      </div>
      <label>Nominal (Rp)</label>
      <input type="number" id="amountInput" min="1" placeholder="contoh: 50000" />
      <label>Catatan (opsional)</label>
      <input type="text" id="noteInput" placeholder="contoh: Uang jajan / Nabung harian" />
      <div class="modal-actions">
        <button class="btn" onclick="closeModal()">Batal</button>
        <button class="btn primary" onclick="submitTx()">Simpan</button>
      </div>
    </div>
  </div>

  <!-- MODAL NOTIFIKASI -->
  <div class="modal-backdrop" id="notifBackdrop">
    <div class="modal">
      <h3 class="hud-font">Notifikasi</h3>
      <div id="notifList"></div>
      <div class="modal-actions">
        <button class="btn" onclick="clearNotifs()">Bersihkan</button>
        <button class="btn primary" onclick="closeNotif()">Tutup</button>
      </div>
    </div>
  </div>

  <nav class="nav">
    <div class="nav-inner">
      <button class="active" data-tab="beranda" onclick="switchTab('beranda')">
        <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M3 10.5L12 3l9 7.5V20a1 1 0 0 1-1 1h-5v-7H9v7H4a1 1 0 0 1-1-1z"/></svg>
        <span>Beranda</span>
      </button>
      <button data-tab="tabungan" onclick="switchTab('tabungan')">
        <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="2" y="5" width="20" height="14" rx="2"/><path d="M16 12h4"/></svg>
        <span>Tabungan</span>
      </button>
      <button data-tab="laporan" onclick="switchTab('laporan')">
        <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M18 20V10M12 20V4M6 20v-6"/></svg>
        <span>Laporan</span>
      </button>
      <button data-tab="misi" onclick="switchTab('misi')">
        <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M6 9H4a2 2 0 0 1 0-4h2M18 9h2a2 2 0 0 0 0-4h-2M6 5h12v6a6 6 0 0 1-12 0zM9 21h6M12 17v4"/></svg>
        <span>Misi</span>
      </button>
      <button data-tab="menu" onclick="switchTab('menu')">
        <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="3" y="3" width="7" height="7"/><rect x="14" y="3" width="7" height="7"/><rect x="3" y="14" width="7" height="7"/><rect x="14" y="14" width="7" height="7"/></svg>
        <span>Menu</span>
      </button>
    </div>
  </nav>

  <script>
    const STORAGE_KEY = 'kiw_tabung_v2';
    const todayStr = () => new Date().toISOString().slice(0, 10);

    const MISSIONS = [
      { id: 'checkin', title: 'Check-in harian', bonus: 10 },
      { id: 'save1', title: 'Catat 1 setoran tabungan', bonus: 15 },
      { id: 'goal', title: 'Atur target impian', bonus: 12 }
    ];

    const defaultState = {
      name: 'Kiw',
      pockets: { utama: 188000, darurat: 0, target: 0 },
      inMonth: 188000,
      outMonth: 0,
      coins: 38,
      streak: 1,
      lastActiveDate: todayStr(),
      goal: { name: 'Target Impian', amount: 500000 },
      claimed: { date: todayStr(), ids: [] },
      history: [0, 188000],
      txs: [{ id: 1, type: 'TAMBAH', pocket: 'utama', note: 'Saldo awal (Utama)', amount: 188000, date: todayStr() }],
      notifs: [{ text: 'Selamat datang di KIW//TABUNG!', date: todayStr(), read: false }]
    };

    let state = loadState();
    let currentMode = 'tambah';
    let currentFilter = 'ALL';

    function loadState() {
      try {
        const raw = JSON.parse(localStorage.getItem(STORAGE_KEY));
        if (!raw) return structuredClone(defaultState);
        if (raw.claimed?.date !== todayStr()) raw.claimed = { date: todayStr(), ids: [] };
        return raw;
      } catch {
        return structuredClone(defaultState);
      }
    }

    function saveState() {
      localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
    }

    function addNotif(text) {
      state.notifs.unshift({ text, date: todayStr(), read: false });
      if (state.notifs.length > 20) state.notifs.pop();
    }

    function updateStreak() {
      const today = todayStr();
      if (state.lastActiveDate !== today) {
        const diff = (new Date(today) - new Date(state.lastActiveDate)) / 86400000;
        state.streak = diff === 1 ? state.streak + 1 : 1;
        state.lastActiveDate = today;
      }
    }

    const fmt = (n) => 'Rp ' + Number(n || 0).toLocaleString('id-ID');

    function render() {
      const { utama, darurat, target } = state.pockets;
      const total = utama + darurat + target;

      document.getElementById('greetingText').textContent = `halo, ${state.name}`;
      document.getElementById('avatarText').textConte<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>KIW//TABUNG</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link href="https://fonts.googleapis.com/css2?family=Orbitron:wght@600;800&family=JetBrains+Mono:wght@400;600;700&display=swap" rel="stylesheet">
  <style>
    :root {
      --bg: #040b18;
      --panel: rgba(9, 24, 49, 0.88);
      --panel-2: #0a1830;
      --cyan: #22d3ee;
      --cyan-soft: rgba(34, 211, 238, 0.28);
      --green: #34d399;
      --red: #f87171;
      --text: #e6f4ff;
      --muted: #8fb3d4;
      --border: rgba(56, 189, 248, 0.34);
    }

    * { box-sizing: border-box; }

    body {
      margin: 0;
      min-height: 100vh;
      background-color: var(--bg);
      background-image:
        linear-gradient(to right, rgba(34, 211, 238, 0.065) 1px, transparent 1px),
        linear-gradient(to bottom, rgba(34, 211, 238, 0.065) 1px, transparent 1px);
      background-size: 26px 26px;
      color: var(--text);
      font-family: 'JetBrains Mono', ui-monospace, SFMono-Regular, monospace;
      display: flex;
      justify-content: center;
      padding-bottom: 82px;
    }

    .hud-font { font-family: 'Orbitron', 'JetBrains Mono', monospace; }

    .app {
      width: 100%;
      max-width: 460px;
      padding: 16px 14px 24px;
    }

    .topbar {
      display: flex;
      align-items: center;
      justify-content: space-between;
      margin-bottom: 14px;
    }

    .brand {
      font-weight: 800;
      letter-spacing: 1.5px;
      font-size: 18px;
      color: var(--cyan);
      text-shadow: 0 0 12px var(--cyan-soft);
    }

    .sub { font-size: 12px; color: var(--muted); margin-top: 2px; }

    .topbar-right { display: flex; align-items: center; gap: 10px; }

    .icon-btn {
      position: relative;
      width: 38px; height: 38px;
      border-radius: 10px;
      border: 1px solid var(--border);
      background: var(--panel);
      color: var(--text);
      cursor: pointer;
      display: grid; place-items: center;
    }
    .icon-btn:hover { border-color: var(--cyan); box-shadow: 0 0 12px var(--cyan-soft); }
    .badge-dot {
      position: absolute; top: 6px; right: 7px;
      width: 7px; height: 7px; border-radius: 50%;
      background: var(--cyan); box-shadow: 0 0 8px var(--cyan);
      display: none;
    }
    .badge-dot.show { display: block; }

    .avatar {
      width: 38px; height: 38px;
      border-radius: 50%;
      border: 1.5px solid var(--cyan);
      background: linear-gradient(135deg, #0ea5e9, #1e3a8a);
      display: grid; place-items: center;
      font-weight: 800; font-size: 13px;
      box-shadow: 0 0 10px var(--cyan-soft);
    }

    .card {
      background: var(--panel);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 14px;
      margin-bottom: 12px;
      box-shadow: inset 0 0 24px rgba(14, 165, 233, 0.06);
    }

    .label-sm { font-size: 10px; letter-spacing: 1.2px; color: var(--muted); text-transform: uppercase; }

    .total-val {
      font-size: 30px;
      font-weight: 800;
      color: var(--cyan);
      margin: 6px 0 14px;
      text-shadow: 0 0 16px var(--cyan-soft);
      word-break: break-word;
    }

    .pockets {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 8px;
    }

    .pocket-val { font-weight: 700; font-size: 13px; margin-top: 3px; }

    .actions {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 10px;
      margin-bottom: 12px;
    }

    .action-btn {
      background: var(--panel);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 14px 8px;
      color: var(--text);
      cursor: pointer;
      display: flex; flex-direction: column; align-items: center; gap: 6px;
      font-size: 12px; font-weight: 600;
      font-family: inherit;
    }
    .action-btn:hover { border-color: var(--cyan); box-shadow: 0 0 14px var(--cyan-soft); }
    .action-btn svg { color: var(--cyan); }

    .two-col {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 10px;
      margin-bottom: 12px;
    }
    .two-col .card { margin-bottom: 0; }
    .stat-num { font-size: 15px; font-weight: 700; margin-top: 6px; }
    .stat-in { color: var(--green); }
    .stat-out { color: var(--red); }

    .chart-wrap { margin-top: 8px; }
    svg.chart { width: 100%; height: 155px; display: block; }

    .level-row {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 10px;
    }

    .progress {
      height: 8px;
      background: rgba(148, 163, 184, 0.18);
      border-radius: 999px;
      overflow: hidden;
      margin-top: 10px;
    }
    .progress > div {
      height: 100%;
      background: linear-gradient(90deg, #06b6d4, #67e8f9);
      box-shadow: 0 0 10px var(--cyan-soft);
      transition: width 0.25s ease;
    }

    .misi-btn {
      background: rgba(34, 211, 238, 0.14);
      border: 1px solid var(--cyan);
      color: var(--cyan);
      padding: 7px 12px;
      border-radius: 8px;
      font-weight: 700;
      font-size: 11px;
      font-family: inherit;
      cursor: pointer;
    }
    .misi-btn:disabled {
      opacity: 0.45; cursor: not-allowed;
      border-color: var(--muted); color: var(--muted);
    }

    .chips { display: flex; gap: 6px; flex-wrap: wrap; margin: 10px 0; }
    .chip {
      padding: 5px 10px; font-size: 11px; border-radius: 999px;
      border: 1px solid var(--border); background: transparent; color: var(--muted);
      cursor: pointer; font-family: inherit;
    }
    .chip.active { border-color: var(--cyan); color: var(--cyan); background: rgba(34, 211, 238, 0.12); }

    .tx-item {
      display: flex; justify-content: space-between; align-items: center; gap: 10px;
      padding: 9px 0; border-bottom: 1px solid rgba(148, 163, 184, 0.14);
      font-size: 12px;
    }
    .tx-item:last-child { border-bottom: none; }
    .tx-meta { font-size: 10px; color: var(--muted); margin-top: 2px; }

    .input-row { display: flex; gap: 8px; margin-top: 8px; }
    input, select {
      width: 100%;
      padding: 10px;
      border-radius: 8px;
      border: 1px solid var(--border);
      background: var(--bg);
      color: var(--text);
      font-family: inherit;
      font-size: 13px;
    }

    .btn {
      padding: 9px 13px; border-radius: 8px;
      border: 1px solid var(--border); background: transparent;
      color: var(--text); cursor: pointer; font-family: inherit; font-size: 12px;
    }
    .btn.primary { background: var(--cyan); color: #04101f; font-weight: 700; border-color: var(--cyan); }
    .btn.danger { border-color: rgba(248, 113, 113, 0.5); color: var(--red); }

    .menu-grid { display: grid; gap: 8px; margin-top: 10px; }

    .modal-backdrop {
      position: fixed; inset: 0;
      background: rgba(2, 6, 15, 0.8);
      display: none;
      align-items: center; justify-content: center;
      padding: 16px;
      z-index: 30;
    }
    .modal-backdrop.open { display: flex; }
    .modal {
      width: 100%; max-width: 380px;
      background: var(--panel-2);
      border: 1px solid var(--cyan);
      border-radius: 14px;
      padding: 16px;
      max-height: 85vh; overflow-y: auto;
    }
    .modal h3 { margin: 0 0 12px; color: var(--cyan); font-size: 15px; }
    .modal label { display: block; font-size: 11px; color: var(--muted); margin: 9px 0 4px; }
    .modal-actions { display: flex; gap: 8px; margin-top: 14px; justify-content: flex-end; }

    .nav {
      position: fixed; bottom: 0; left: 0; right: 0;
      background: rgba(5, 13, 28, 0.96);
      border-top: 1px solid var(--border);
      display: flex; justify-content: center;
      z-index: 20;
    }
    .nav-inner {
      width: 100%; max-width: 460px;
      display: grid; grid-template-columns: repeat(5, 1fr);
    }
    .nav button {
      background: none; border: none; color: var(--muted);
      padding: 9px 4px 11px; font-size: 10px; cursor: pointer;
      display: flex; flex-direction: column; align-items: center; gap: 4px;
      font-family: inherit;
    }
    .nav button.active { color: var(--cyan); font-weight: 700; }
    .hidden { display: none; }
  </style>
</head>
<body>
  <div class="app">
    <div class="topbar">
      <div>
        <div class="brand hud-font">KIW//TABUNG</div>
        <div class="sub" id="greetingText">halo, Kiw</div>
      </div>
      <div class="topbar-right">
        <button class="icon-btn" id="notifBtn" title="Notifikasi">
          <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M18 8a6 6 0 1 0-12 0c0 7-3 9-3 9h18s-3-2-3-9"/><path d="M13.73 21a2 2 0 0 1-3.46 0"/></svg>
          <span class="badge-dot" id="notifDot"></span>
        </button>
        <div class="avatar hud-font" id="avatarText">KW</div>
      </div>
    </div>

    <!-- TAB: BERANDA -->
    <section id="tab-beranda">
      <div class="card">
        <div class="label-sm">Total Tabungan (Simulasi)</div>
        <div class="total-val hud-font" id="totalSaldo">Rp 0</div>
        <div class="pockets">
          <div><div class="label-sm">Utama</div><div class="pocket-val" id="pUtama">Rp 0</div></div>
          <div><div class="label-sm">Darurat</div><div class="pocket-val" id="pDarurat">Rp 0</div></div>
          <div><div class="label-sm">Target</div><div class="pocket-val" id="pTarget">Rp 0</div></div>
        </div>
      </div>

      <div class="actions">
        <button class="action-btn" onclick="openModal('tambah')">
          <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"><path d="M12 5v14M5 12h14"/></svg>
          <span>Tambah</span>
        </button>
        <button class="action-btn" onclick="openModal('tarik')">
          <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"><path d="M5 12h14"/></svg>
          <span>Tarik</span>
        </button>
        <button class="action-btn" onclick="openModal('transfer')">
          <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"><path d="M7 10l-4 4 4 4M3 14h14M17 14l4-4-4-4M21 10H7"/></svg>
          <span>Transfer</span>
        </button>
      </div>

      <div class="two-col">
        <div class="card">
          <div class="label-sm">Pemasukan bulan ini</div>
          <div class="stat-num stat-in" id="inMonth">Rp 0</div>
        </div>
        <div class="card">
          <div class="label-sm">Pengeluaran bulan ini</div>
          <div class="stat-num stat-out" id="outMonth">Rp 0</div>
        </div>
      </div>

      <div class="card">
        <div class="label-sm hud-font" style="color:var(--cyan);font-size:11px;">&gt; SALDO 30 HARI</div>
        <div class="chart-wrap">
          <svg class="chart" id="chartSvg" viewBox="0 0 400 155"></svg>
        </div>
      </div>

      <div class="card">
        <div class="level-row">
          <div>
            <div style="font-weight:700;font-size:12px;" id="levelText">LEVEL 2 · Pemula</div>
            <div class="sub" id="streakText">🔥 streak 1 hari · 🪙 38 koin</div>
          </div>
          <button class="misi-btn hud-font" onclick="switchTab('misi')">MISI</button>
        </div>
        <div class="progress"><div id="xpBar" style="width:45%"></div></div>
      </div>
    </section>

    <!-- TAB: TABUNGAN -->
    <section id="tab-tabungan" class="hidden">
      <div class="card">
        <div class="label-sm">Rincian Kantong</div>
        <div class="tx-item"><span>Kantong Utama</span><strong id="dUtama">Rp 0</strong></div>
        <div class="tx-item"><span>Dana Darurat</span><strong id="dDarurat">Rp 0</strong></div>
        <div class="tx-item"><span>Target Impian</span><strong id="dTarget">Rp 0</strong></div>
      </div>

      <div class="card">
        <div class="label-sm">Target Tabungan Impian</div>
        <div class="sub" id="goalLabel" style="margin-top:6px;">Belum ada target</div>
        <div class="progress"><div id="goalBar" style="width:0%"></div></div>
        <div class="input-row">
          <input type="text" id="goalNameInput" placeholder="Nama target (mis. HP baru)" />
          <input type="number" id="goalAmountInput" min="1000" placeholder="Nominal" />
        </div>
        <button class="btn primary" style="width:100%;margin-top:8px;" onclick="saveGoal()">Simpan Target</button>
      </div>
    </section>

    <!-- TAB: LAPORAN -->
    <section id="tab-laporan" class="hidden">
      <div class="card">
        <div class="level-row">
          <div class="label-sm">Riwayat Transaksi</div>
          <button class="btn danger" style="padding:4px 9px;font-size:10px;" onclick="undoLastTx()">Hapus Terakhir</button>
        </div>
        <div class="chips" id="filterChips">
          <button class="chip active" onclick="setFilter('ALL')">Semua</button>
          <button class="chip" onclick="setFilter('TAMBAH')">Tambah</button>
          <button class="chip" onclick="setFilter('TARIK')">Tarik</button>
          <button class="chip" onclick="setFilter('TRANSFER')">Transfer</button>
        </div>
        <div id="txList"></div>
      </div>
    </section>

    <!-- TAB: MISI -->
    <section id="tab-misi" class="hidden">
      <div class="card">
        <div class="label-sm">Misi Harian (Reset tiap hari)</div>
        <div id="missionList" style="margin-top:6px;"></div>
      </div>
    </section>

    <!-- TAB: MENU -->
    <section id="tab-menu" class="hidden">
      <div class="card">
        <div class="label-sm">Profil</div>
        <div class="input-row">
          <input type="text" id="nameInput" placeholder="Nama sapaan" />
          <button class="btn primary" onclick="saveName()">Simpan</button>
        </div>
      </div>

      <div class="card">
        <div class="label-sm">Backup & Data</div>
        <p class="sub" style="margin-top:6px;">Data tersimpan otomatis di browser (<code>localStorage</code>) tanpa GitHub atau server.</p>
        <div class="menu-grid">
          <button class="btn primary" onclick="exportData()">Export Backup (.json)</button>
          <button class="btn" onclick="document.getElementById('importFile').click()">Import Backup (.json)</button>
          <input type="file" id="importFile" accept=".json" class="hidden" onchange="importData(event)" />
          <button class="btn danger" onclick="resetAll()">Reset Semua Data</button>
        </div>
      </div>
    </section>
  </div>

  <!-- MODAL TRANSAKSI -->
  <div class="modal-backdrop" id="modalBackdrop">
    <div class="modal">
      <h3 class="hud-font" id="modalTitle">Tambah Tabungan</h3>
      <label id="fromLabel">Kantong</label>
      <select id="fromPocket">
        <option value="utama">Utama</option>
        <option value="darurat">Darurat</option>
        <option value="target">Target</option>
      </select>
      <div id="toGroup" class="hidden">
        <label>Ke Kantong</label>
        <select id="toPocket">
          <option value="darurat">Darurat</option>
          <option value="target">Target</option>
          <option value="utama">Utama</option>
        </select>
      </div>
      <label>Nominal (Rp)</label>
      <input type="number" id="amountInput" min="1" placeholder="contoh: 50000" />
      <label>Catatan (opsional)</label>
      <input type="text" id="noteInput" placeholder="contoh: Uang jajan / Nabung harian" />
      <div class="modal-actions">
        <button class="btn" onclick="closeModal()">Batal</button>
        <button class="btn primary" onclick="submitTx()">Simpan</button>
      </div>
    </div>
  </div>

  <!-- MODAL NOTIFIKASI -->
  <div class="modal-backdrop" id="notifBackdrop">
    <div class="modal">
      <h3 class="hud-font">Notifikasi</h3>
      <div id="notifList"></div>
      <div class="modal-actions">
        <button class="btn" onclick="clearNotifs()">Bersihkan</button>
        <button class="btn primary" onclick="closeNotif()">Tutup</button>
      </div>
    </div>
  </div>

  <nav class="nav">
    <div class="nav-inner">
      <button class="active" data-tab="beranda" onclick="switchTab('beranda')">
        <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M3 10.5L12 3l9 7.5V20a1 1 0 0 1-1 1h-5v-7H9v7H4a1 1 0 0 1-1-1z"/></svg>
        <span>Beranda</span>
      </button>
      <button data-tab="tabungan" onclick="switchTab('tabungan')">
        <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="2" y="5" width="20" height="14" rx="2"/><path d="M16 12h4"/></svg>
        <span>Tabungan</span>
      </button>
      <button data-tab="laporan" onclick="switchTab('laporan')">
        <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M18 20V10M12 20V4M6 20v-6"/></svg>
        <span>Laporan</span>
      </button>
      <button data-tab="misi" onclick="switchTab('misi')">
        <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M6 9H4a2 2 0 0 1 0-4h2M18 9h2a2 2 0 0 0 0-4h-2M6 5h12v6a6 6 0 0 1-12 0zM9 21h6M12 17v4"/></svg>
        <span>Misi</span>
      </button>
      <button data-tab="menu" onclick="switchTab('menu')">
        <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="3" y="3" width="7" height="7"/><rect x="14" y="3" width="7" height="7"/><rect x="3" y="14" width="7" height="7"/><rect x="14" y="14" width="7" height="7"/></svg>
        <span>Menu</span>
      </button>
    </div>
  </nav>

  <script>
    const STORAGE_KEY = 'kiw_tabung_v2';
    const todayStr = () => new Date().toISOString().slice(0, 10);

    const MISSIONS = [
      { id: 'checkin', title: 'Check-in harian', bonus: 10 },
      { id: 'save1', title: 'Catat 1 setoran tabungan', bonus: 15 },
      { id: 'goal', title: 'Atur target impian', bonus: 12 }
    ];

    const defaultState = {
      name: 'Kiw',
      pockets: { utama: 188000, darurat: 0, target: 0 },
      inMonth: 188000,
      outMonth: 0,
      coins: 38,
      streak: 1,
      lastActiveDate: todayStr(),
      goal: { name: 'Target Impian', amount: 500000 },
      claimed: { date: todayStr(), ids: [] },
      history: [0, 188000],
      txs: [{ id: 1, type: 'TAMBAH', pocket: 'utama', note: 'Saldo awal (Utama)', amount: 188000, date: todayStr() }],
      notifs: [{ text: 'Selamat datang di KIW//TABUNG!', date: todayStr(), read: false }]
    };

    let state = loadState();
    let currentMode = 'tambah';
    let currentFilter = 'ALL';

    function loadState() {
      try {
        const raw = JSON.parse(localStorage.getItem(STORAGE_KEY));
        if (!raw) return structuredClone(defaultState);
        if (raw.claimed?.date !== todayStr()) raw.claimed = { date: todayStr(), ids: [] };
        return raw;
      } catch {
        return structuredClone(defaultState);
      }
    }

    function saveState() {
      localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
    }

    function addNotif(text) {
      state.notifs.unshift({ text, date: todayStr(), read: false });
      if (state.notifs.length > 20) state.notifs.pop();
    }

    function updateStreak() {
      const today = todayStr();
      if (state.lastActiveDate !== today) {
        const diff = (new Date(today) - new Date(state.lastActiveDate)) / 86400000;
        state.streak = diff === 1 ? state.streak + 1 : 1;
        state.lastActiveDate = today;
      }
    }

    const fmt = (n) => 'Rp ' + Number(n || 0).toLocaleString('id-ID');

    function render() {
      const { utama, darurat, target } = state.pockets;
      const total = utama + darurat + target;

      document.getElementById('greetingText').textContent = `halo, ${state.name}`;
      document.getElementById('avatarText').textConte
