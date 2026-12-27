# -2026-12-27-

<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>バーチャルピアノ - Shift不要で弾けるWebピアノ</title>
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Google Fonts (Inter & Noto Sans JP) -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=Noto+Sans+JP:wght@400;500;700&display=swap" rel="stylesheet" />

  <style>
    /* 全体のフォントとダークモードベース */
    body {
      font-family: 'Inter', 'Noto Sans JP', sans-serif;
      background-color: #0b0d13;
      color: #e2e8f0;
      user-select: none;
      -webkit-user-select: none;
      touch-action: manipulation;
    }

    /* ピアノの白鍵スタイル */
    .piano-key-white {
      position: relative;
      flex: 1;
      height: 100%;
      background: linear-gradient(180deg, #f8fafc 0%, #e2e8f0 92%, #cbd5e1 100%);
      border: 1px solid #1e293b;
      border-top: none;
      border-radius: 0 0 8px 8px;
      box-shadow: inset 0 -4px 6px rgba(15, 23, 42, 0.15), 0 4px 10px rgba(0, 0, 0, 0.4);
      transition: transform 0.05s ease, background 0.05s ease, box-shadow 0.05s ease;
      cursor: pointer;
      display: flex;
      flex-direction: column;
      justify-content: flex-end;
      align-items: center;
      padding-bottom: 12px;
      z-index: 1;
    }

    .piano-key-white:hover {
      background: linear-gradient(180deg, #ffffff 0%, #f1f5f9 92%, #cbd5e1 100%);
    }

    /* 白鍵が押された時のフィードバック */
    .piano-key-white.active {
      background: linear-gradient(180deg, #bae6fd 0%, #38bdf8 60%, #0284c7 100%);
      transform: translateY(3px);
      box-shadow: 0 0 18px rgba(56, 189, 248, 0.7), inset 0 -2px 4px rgba(15, 23, 42, 0.25);
      color: #082f49;
    }

    /* ピアノの黒鍵スタイル */
    .piano-key-black {
      position: absolute;
      top: 0;
      width: 6.2%; /* 白鍵10個のレイアウトに合わせた相対幅 */
      height: 60%;
      background: linear-gradient(180deg, #334155 0%, #0f172a 85%, #020617 100%);
      border: 1px solid #020617;
      border-top: none;
      border-radius: 0 0 6px 6px;
      box-shadow: inset 0 -4px 6px rgba(255, 255, 255, 0.08), 0 6px 12px rgba(0, 0, 0, 0.75);
      transform: translateX(-50%);
      transition: transform 0.05s ease, background 0.05s ease, box-shadow 0.05s ease;
      cursor: pointer;
      display: flex;
      flex-direction: column;
      justify-content: flex-end;
      align-items: center;
      padding-bottom: 10px;
      z-index: 10;
    }

    .piano-key-black:hover {
      background: linear-gradient(180deg, #475569 0%, #1e293b 85%, #0f172a 100%);
    }

    /* 黒鍵が押された時のフィードバック */
    .piano-key-black.active {
      background: linear-gradient(180deg, #c084fc 0%, #9333ea 65%, #581c87 100%);
      transform: translateX(-50%) translateY(3px);
      box-shadow: 0 0 18px rgba(168, 85, 247, 0.8), inset 0 -2px 4px rgba(0, 0, 0, 0.4);
    }

    /* スライダーのカスタムデザイン */
    input[type="range"] {
      accent-color: #38bdf8;
    }
  </style>
</head>
<body class="min-h-screen flex flex-col items-center justify-between p-3 sm:p-6">

  <!-- ヘッダー & 現在鳴っている音・履歴ディスプレイ -->
  <header class="w-full max-w-5xl flex flex-col gap-4">
    <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2">
      <div class="flex items-center gap-3">
        <div class="w-10 h-10 rounded-xl bg-gradient-to-br from-sky-500 to-indigo-600 flex items-center justify-center shadow-lg shadow-sky-500/20">
          <!-- ピアノアイコン SVG -->
          <svg class="w-6 h-6 text-white" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M9 19V6l12-3v13M9 19c0 1.105-1.343 2-3 2s-3-.895-3-2 1.343-2 3-2 3 .895 3 2zm12-3c0 1.105-1.343 2-3 2s-3-.895-3-2 1.343-2 3-2 3 .895 3 2zM9 10l12-3" />
          </svg>
        </div>
        <div>
          <h1 class="text-lg sm:text-xl font-bold tracking-tight text-white">バーチャルピアノ</h1>
          <p class="text-xs text-slate-400">Shift不要・日本語IME対応 / 同時押し(和音)フル対応</p>
        </div>
      </div>

      <!-- 現在の発音・履歴バー -->
      <div class="flex items-center gap-3 bg-slate-900/90 border border-slate-800 rounded-xl px-4 py-2 shadow-inner min-h-[48px]">
        <div class="flex flex-col">
          <span class="text-[10px] uppercase tracking-wider text-slate-400 font-semibold">現在の音</span>
          <span id="currentNotesDisplay" class="text-sm font-bold text-sky-400 min-w-[70px]">-</span>
        </div>
        <div class="w-px h-7 bg-slate-800"></div>
        <div class="flex flex-col flex-1 overflow-hidden">
          <span class="text-[10px] uppercase tracking-wider text-slate-400 font-semibold">弾いた履歴</span>
          <span id="historyDisplay" class="text-xs text-slate-300 truncate max-w-[180px] sm:max-w-[260px]">鍵盤を押すとここに表示されます</span>
        </div>
      </div>
    </div>

    <!-- コントロールパネル -->
    <section class="bg-slate-900/80 backdrop-blur border border-slate-800 rounded-2xl p-3 sm:p-4 shadow-xl flex flex-wrap items-center justify-between gap-3 sm:gap-4">
      
      <!-- サスティン（Spaceキー連動） -->
      <button id="sustainBtn" type="button"
        class="flex items-center gap-2 px-4 py-2.5 rounded-xl text-sm font-semibold transition-all duration-150 bg-slate-800 text-slate-300 border border-slate-700 hover:bg-slate-700 cursor-pointer">
        <span id="sustainDot" class="w-2.5 h-2.5 rounded-full bg-slate-500 transition-colors"></span>
        <span>サスティン</span>
        <span class="text-[10px] px-1.5 py-0.5 rounded bg-slate-900/70 text-slate-400 border border-slate-700">Space</span>
      </button>

      <!-- オクターブ調整 -->
      <div class="flex items-center gap-2 bg-slate-950/60 border border-slate-800 rounded-xl px-2.5 py-1.5">
        <span class="text-xs text-slate-400 font-medium mr-1">オクターブ</span>
        <button id="octDownBtn" type="button" class="w-8 h-8 rounded-lg bg-slate-800 hover:bg-slate-700 active:scale-95 text-white font-bold flex items-center justify-center transition">▼</button>
        <span id="octDisplay" class="w-8 text-center text-sm font-bold text-white">0</span>
        <button id="octUpBtn" type="button" class="w-8 h-8 rounded-lg bg-slate-800 hover:bg-slate-700 active:scale-95 text-white font-bold flex items-center justify-center transition">▲</button>
      </div>

      <!-- 転調（半音単位） -->
      <div class="flex items-center gap-2 bg-slate-950/60 border border-slate-800 rounded-xl px-2.5 py-1.5">
        <span class="text-xs text-slate-400 font-medium mr-1">転調</span>
        <button id="transDownBtn" type="button" class="w-8 h-8 rounded-lg bg-slate-800 hover:bg-slate-700 active:scale-95 text-white font-bold flex items-center justify-center transition">▼</button>
        <span id="transDisplay" class="w-8 text-center text-sm font-bold text-white">0</span>
        <button id="transUpBtn" type="button" class="w-8 h-8 rounded-lg bg-slate-800 hover:bg-slate-700 active:scale-95 text-white font-bold flex items-center justify-center transition">▲</button>
      </div>

      <!-- キーガイド表示切替 -->
      <button id="guideToggleBtn" type="button"
        class="flex items-center gap-2 px-3.5 py-2.5 rounded-xl text-sm font-medium bg-sky-500/15 text-sky-300 border border-sky-500/40 hover:bg-sky-500/25 transition cursor-pointer">
        <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M15 12a3 3 0 11-6 0 3 3 0 016 0z" />
          <path stroke-linecap="round" stroke-linejoin="round" d="M2.458 12C3.732 7.943 7.523 5 12 5c4.478 0 8.268 2.943 9.542 7-1.274 4.057-5.064 7-9.542 7-4.477 0-8.268-2.943-9.542-7z" />
        </svg>
        <span id="guideToggleText">ガイド: ON</span>
      </button>

      <!-- 音量スライダー -->
      <div class="flex items-center gap-2.5 bg-slate-950/60 border border-slate-800 rounded-xl px-3 py-2 flex-1 min-w-[160px] max-w-[220px]">
        <svg class="w-4 h-4 text-slate-400 shrink-0" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M15.536 8.464a5 5 0 010 7.072M18.364 5.636a9 9 0 010 12.728M11 5L6 9H2v6h4l5 4V5z" />
        </svg>
        <input id="volumeSlider" type="range" min="0" max="100" value="75" class="w-full h-1.5 bg-slate-700 rounded-lg cursor-pointer" />
        <span id="volumeDisplay" class="text-xs font-semibold text-slate-300 w-9 text-right">75%</span>
      </div>

    </section>
  </header>

  <!-- メインピアノ鍵盤エリア -->
  <main class="w-full max-w-5xl my-6 flex flex-col items-center">
    <div class="w-full bg-gradient-to-b from-slate-800 to-slate-950 p-2 sm:p-4 rounded-2xl border border-slate-700/80 shadow-2xl">
      <!-- 鍵盤上部の赤いフェルト装飾（本物のピアノ風） -->
      <div class="h-1.5 w-full bg-gradient-to-r from-rose-900 via-red-700 to-rose-900 rounded-t-sm mb-0.5 shadow-inner"></div>
      
      <!-- 鍵盤コンテナ -->
      <div id="pianoKeyboard" class="relative w-full h-56 sm:h-72 md:h-80 flex bg-slate-950 rounded-b-lg overflow-hidden">
        <!-- JavaScriptで動的に白鍵・黒鍵を生成 -->
      </div>
    </div>

    <!-- スマホ縦画面などの操作ヒント -->
    <p class="mt-4 text-xs text-slate-400 text-center leading-relaxed">
      💡 <strong class="text-slate-300">PCキーボード:</strong> 白鍵は <code class="px-1.5 py-0.5 bg-slate-800 rounded text-sky-300">A S D F G H J K L ;</code>、黒鍵は <code class="px-1.5 py-0.5 bg-slate-800 rounded text-purple-300">W E T Y U O P</code>（Shiftキー不要）<br />
      スマホ・タブレットでは横画面にして、鍵盤を直接タップ（マルチタッチ対応）で和音が弾けます。
    </p>
  </main>

  <!-- フッター -->
  <footer class="w-full max-w-5xl text-center text-[11px] text-slate-500 pb-2">
    Web Audio API によるリアルタイム音源合成 / 外部ファイル不要で動作します
  </footer>

  <script>
    /**
     * バーチャルピアノ アプリケーション
     * - Web Audio API を用いた温かみのあるピアノ風シンセ音源（ポリフォニック対応）
     * - e.code ベースで日本語IMEやShiftの状態に左右されないキー入力
     * - マウス & マルチタッチ対応
     */

    // ---------------------------------------------------------
    // 1. 鍵盤・音階の定義（C4 〜 E5 の10白鍵 + 7黒鍵）
    // ---------------------------------------------------------
    // midiOffset: C4 (60) を基準とした半音オフセット
    const WHITE_KEYS = [
      { code: 'KeyA', keyLabel: 'A', noteEn: 'C', noteJa: 'ド', semi: 0 },
      { code: 'KeyS', keyLabel: 'S', noteEn: 'D', noteJa: 'レ', semi: 2 },
      { code: 'KeyD', keyLabel: 'D', noteEn: 'E', noteJa: 'ミ', semi: 4 },
      { code: 'KeyF', keyLabel: 'F', noteEn: 'F', noteJa: 'ファ', semi: 5 },
      { code: 'KeyG', keyLabel: 'G', noteEn: 'G', noteJa: 'ソ', semi: 7 },
      { code: 'KeyH', keyLabel: 'H', noteEn: 'A', noteJa: 'ラ', semi: 9 },
      { code: 'KeyJ', keyLabel: 'J', noteEn: 'B', noteJa: 'シ', semi: 11 },
      { code: 'KeyK', keyLabel: 'K', noteEn: 'C', noteJa: 'ド', semi: 12 },
      { code: 'KeyL', keyLabel: 'L', noteEn: 'D', noteJa: 'レ', semi: 14 },
      { code: 'Semicolon', keyLabel: ';', noteEn: 'E', noteJa: 'ミ', semi: 16 },
    ];

    // positionPercent: 鍵盤コンテナ左端からの相対位置(%)
    // 白鍵10個なので1鍵=10%。境界は10%, 20%, 40%, 50%, 60%, 80%, 90%
    const BLACK_KEYS = [
      { code: 'KeyW', keyLabel: 'W', noteEn: 'C#', noteJa: 'ド#', semi: 1, pos: 10 },
      { code: 'KeyE', keyLabel: 'E', noteEn: 'D#', noteJa: 'レ#', semi: 3, pos: 20 },
      { code: 'KeyT', keyLabel: 'T', noteEn: 'F#', noteJa: 'ファ#', semi: 6, pos: 40 },
      { code: 'KeyY', keyLabel: 'Y', noteEn: 'G#', noteJa: 'ソ#', semi: 8, pos: 50 },
      { code: 'KeyU', keyLabel: 'U', noteEn: 'A#', noteJa: 'ラ#', semi: 10, pos: 60 },
      { code: 'KeyO', keyLabel: 'O', noteEn: 'C#', noteJa: 'ド#', semi: 13, pos: 80 },
      { code: 'KeyP', keyLabel: 'P', noteEn: 'D#', noteJa: 'レ#', semi: 15, pos: 90 },
    ];

    const ALL_KEYS = [...WHITE_KEYS, ...BLACK_KEYS];
    const KEY_MAP = new Map(ALL_KEYS.map(k => [k.code, k]));

    // ---------------------------------------------------------
    // 2. アプリの状態管理
    // ---------------------------------------------------------
    const state = {
      audioCtx: null,
      masterGain: null,
      volume: 0.75,
      sustain: false,
      octaveOffset: 0,    // -2 〜 +2
      transpose: 0,       // -12 〜 +12 半音
      showGuide: true,
      activeVoices: new Map(), // code -> { stopFn }
      pressedKeys: new Set(),  // 現在物理的に押されているキーコード
      noteHistory: [],         // 弾いた音の履歴
      activePointers: new Map() // pointerId -> code (マルチタッチ管理)
    };

    // DOM要素の取得
    const pianoEl = document.getElementById('pianoKeyboard');
    const sustainBtn = document.getElementById('sustainBtn');
    const sustainDot = document.getElementById('sustainDot');
    const octDownBtn = document.getElementById('octDownBtn');
    const octUpBtn = document.getElementById('octUpBtn');
    const octDisplay = document.getElementById('octDisplay');
    const transDownBtn = document.getElementById('transDownBtn');
    const transUpBtn = document.getElementById('transUpBtn');
    const transDisplay = document.getElementById('transDisplay');
    const guideToggleBtn = document.getElementById('guideToggleBtn');
    const guideToggleText = document.getElementById('guideToggleText');
    const volumeSlider = document.getElementById('volumeSlider');
    const volumeDisplay = document.getElementById('volumeDisplay');
    const currentNotesDisplay = document.getElementById('currentNotesDisplay');
    const historyDisplay = document.getElementById('historyDisplay');

    // ---------------------------------------------------------
    // 3. Web Audio API 音源エンジン（ピアノ風の倍音＋ADSR）
    // ---------------------------------------------------------
    function initAudio() {
      if (!state.audioCtx) {
        const AudioContext = window.AudioContext || window.webkitAudioContext;
        state.audioCtx = new AudioContext();
        state.masterGain = state.audioCtx.createGain();
        state.masterGain.gain.value = state.volume;

        // 複数音を重ねても割れないようにコンプレッサーを挟む
        const compressor = state.audioCtx.createDynamicsCompressor();
        compressor.threshold.setValueAtTime(-12, state.audioCtx.currentTime);
        compressor.knee.setValueAtTime(20, state.audioCtx.currentTime);
        compressor.ratio.setValueAtTime(4, state.audioCtx.currentTime);

        state.masterGain.connect(compressor);
        compressor.connect(state.audioCtx.destination);
      }
      if (state.audioCtx.state === 'suspended') {
        state.audioCtx.resume();
      }
    }

    /**
     * MIDIノート番号から周波数(Hz)を計算
     */
    function midiToFreq(midi) {
      return 440 * Math.pow(2, (midi - 69) / 12);
    }

    /**
     * 指定キーの音を発音する
     */
    function noteOn(code) {
      const keyData = KEY_MAP.get(code);
      if (!keyData) return;

      initAudio();

      // すでに同じキーが鳴っている場合は一度フェードアウトして再発音
      if (state.activeVoices.has(code)) {
        stopVoice(code, true);
      }

      const now = state.audioCtx.currentTime;
      const baseMidi = 60; // C4
      const midi = baseMidi + keyData.semi + (state.octaveOffset * 12) + state.transpose;
      const freq = midiToFreq(midi);

      // 音色用のマスターゲイン（1音分）
      const voiceGain = state.audioCtx.createGain();
      // ローパスフィルタで高音の角を丸くし、温かみのあるピアノの音に近づける
      const filter = state.audioCtx.createBiquadFilter();
      filter.type = 'lowpass';
      filter.frequency.setValueAtTime(freq * 6, now);
      filter.frequency.exponentialRampToValueAtTime(freq * 2.2, now + 0.6);

      // 倍音構成（基音: triangle, 2倍音: sine, 3倍音: sine）
      const osc1 = state.audioCtx.createOscillator();
      osc1.type = 'triangle';
      osc1.frequency.setValueAtTime(freq, now);

      const osc2 = state.audioCtx.createOscillator();
      osc2.type = 'sine';
      osc2.frequency.setValueAtTime(freq * 2, now);
      const osc2Gain = state.audioCtx.createGain();
      osc2Gain.gain.value = 0.28;

      const osc3 = state.audioCtx.createOscillator();
      osc3.type = 'sine';
      osc3.frequency.setValueAtTime(freq * 3, now);
      const osc3Gain = state.audioCtx.createGain();
      osc3Gain.gain.value = 0.08;

      // 接続
      osc1.connect(filter);
      osc2.connect(osc2Gain);
      osc2Gain.connect(filter);
      osc3.connect(osc3Gain);
      osc3Gain.connect(filter);

      filter.connect(voiceGain);
      voiceGain.connect(state.masterGain);

      // ADSRエンベロープ（アタック速め、ディケイで自然に減衰）
      voiceGain.gain.setValueAtTime(0.0001, now);
      voiceGain.gain.linearRampToValueAtTime(0.5, now + 0.012);
      voiceGain.gain.exponentialRampToValueAtTime(0.22, now + 0.28);
      voiceGain.gain.exponentialRampToValueAtTime(0.001, now + (state.sustain ? 3.5 : 1.6));

      osc1.start(now);
      osc2.start(now);
      osc3.start(now);

      let stopped = false;
      const stopFn = (fast = false) => {
        if (stopped) return;
        stopped = true;
        const releaseTime = fast ? 0.06 : (state.sustain ? 1.8 : 0.32);
        const stopAt = state.audioCtx.currentTime;
        try {
          voiceGain.gain.cancelScheduledValues(stopAt);
          voiceGain.gain.setValueAtTime(Math.max(voiceGain.gain.value, 0.0001), stopAt);
          voiceGain.gain.exponentialRampToValueAtTime(0.0001, stopAt + releaseTime);
          setTimeout(() => {
            try {
              osc1.stop();
              osc2.stop();
              osc3.stop();
              voiceGain.disconnect();
            } catch (_) {}
          }, releaseTime * 1000 + 60);
        } catch (_) {}
      };

      state.activeVoices.set(code, { stopFn });
      state.pressedKeys.add(code);

      // UIの点灯と履歴更新
      const keyEl = document.querySelector(`[data-code="${code}"]`);
      if (keyEl) keyEl.classList.add('active');

      addHistory(keyData.noteJa);
      updateCurrentNotesDisplay();
    }

    function stopVoice(code, fast = false) {
      const voice = state.activeVoices.get(code);
      if (voice) {
        voice.stopFn(fast);
        state.activeVoices.delete(code);
      }
    }

    /**
     * キーを離した時の処理
     */
    function noteOff(code) {
      state.pressedKeys.delete(code);

      const keyEl = document.querySelector(`[data-code="${code}"]`);
      if (keyEl) keyEl.classList.remove('active');

      // サスティンがオフなら通常減衰して停止
      if (!state.sustain) {
        stopVoice(code, false);
      }
      updateCurrentNotesDisplay();
    }

    // ---------------------------------------------------------
    // 4. 鍵盤DOM生成 & 表示更新
    // ---------------------------------------------------------
    function renderKeyboard() {
      pianoEl.innerHTML = '';

      // 白鍵を生成
      WHITE_KEYS.forEach(k => {
        const el = document.createElement('div');
        el.className = 'piano-key-white';
        el.dataset.code = k.code;
        el.innerHTML = `
          <div class="key-guide flex flex-col items-center pointer-events-none transition-opacity duration-200">
            <span class="text-xs sm:text-sm font-bold text-slate-800">${k.keyLabel}</span>
            <span class="text-[10px] sm:text-xs font-medium text-slate-500 mt-0.5">${k.noteJa}</span>
            <span class="text-[9px] text-slate-400">${k.noteEn}</span>
          </div>
        `;
        pianoEl.appendChild(el);
      });

      // 黒鍵を生成
      BLACK_KEYS.forEach(k => {
        const el = document.createElement('div');
        el.className = 'piano-key-black';
        el.dataset.code = k.code;
        el.style.left = `${k.pos}%`;
        el.innerHTML = `
          <div class="key-guide flex flex-col items-center pointer-events-none transition-opacity duration-200">
            <span class="text-[11px] sm:text-xs font-bold text-purple-200">${k.keyLabel}</span>
            <span class="text-[9px] text-slate-300 mt-0.5">${k.noteJa}</span>
          </div>
        `;
        pianoEl.appendChild(el);
      });

      updateGuideVisibility();
    }

    function updateGuideVisibility() {
      const guides = document.querySelectorAll('.key-guide');
      guides.forEach(g => {
        g.style.opacity = state.showGuide ? '1' : '0';
      });
      if (state.showGuide) {
        guideToggleText.textContent = 'ガイド: ON';
        guideToggleBtn.classList.add('bg-sky-500/15', 'text-sky-300', 'border-sky-500/40');
        guideToggleBtn.classList.remove('bg-slate-800', 'text-slate-400', 'border-slate-700');
      } else {
        guideToggleText.textContent = 'ガイド: OFF';
        guideToggleBtn.classList.remove('bg-sky-500/15', 'text-sky-300', 'border-sky-500/40');
        guideToggleBtn.classList.add('bg-slate-800', 'text-slate-400', 'border-slate-700');
      }
    }

    function updateCurrentNotesDisplay() {
      if (state.pressedKeys.size === 0) {
        currentNotesDisplay.textContent = '-';
        return;
      }
      const names = Array.from(state.pressedKeys)
        .map(code => KEY_MAP.get(code)?.noteJa)
        .filter(Boolean);
      currentNotesDisplay.textContent = names.join(' + ');
    }

    function addHistory(noteJa) {
      state.noteHistory.push(noteJa);
      if (state.noteHistory.length > 16) {
        state.noteHistory.shift();
      }
      historyDisplay.textContent = state.noteHistory.join('  ');
    }

    function toggleSustain() {
      state.sustain = !state.sustain;
      if (state.sustain) {
        sustainBtn.classList.remove('bg-slate-800', 'text-slate-300', 'border-slate-700');
        sustainBtn.classList.add('bg-emerald-500/20', 'text-emerald-300', 'border-emerald-500/50', 'shadow-lg', 'shadow-emerald-500/10');
        sustainDot.classList.remove('bg-slate-500');
        sustainDot.classList.add('bg-emerald-400', 'shadow-[0_0_8px_#34d399]');
      } else {
        sustainBtn.classList.add('bg-slate-800', 'text-slate-300', 'border-slate-700');
        sustainBtn.classList.remove('bg-emerald-500/20', 'text-emerald-300', 'border-emerald-500/50', 'shadow-lg', 'shadow-emerald-500/10');
        sustainDot.classList.add('bg-slate-500');
        sustainDot.classList.remove('bg-emerald-400', 'shadow-[0_0_8px_#34d399]');

        // サスティンを切った時に、離しているキーの音は止める
        for (const code of Array.from(state.activeVoices.keys())) {
          if (!state.pressedKeys.has(code)) {
            stopVoice(code, false);
          }
        }
      }
    }

    // ---------------------------------------------------------
    // 5. イベントリスナー（キーボード & マウス/マルチタッチ）
    // ---------------------------------------------------------
    // キーボード押下（e.code使用でIMEやShiftに依存しない）
    window.addEventListener('keydown', (e) => {
      if (e.repeat) return; // 長押しによる連打を防止

      // スペースキーでサスティン切替
      if (e.code === 'Space') {
        e.preventDefault();
        toggleSustain();
        return;
      }

      if (KEY_MAP.has(e.code)) {
        e.preventDefault();
        noteOn(e.code);
      }
    });

    window.addEventListener('keyup', (e) => {
      if (KEY_MAP.has(e.code)) {
        e.preventDefault();
        noteOff(e.code);
      }
    });

    // ウィンドウからフォーカスが外れた時は全音解除（押しっぱなし防止）
    window.addEventListener('blur', () => {
      Array.from(state.pressedKeys).forEach(code => noteOff(code));
    });

    // Pointer Events によるマウス＆スマホ・マルチタッチ対応
    pianoEl.addEventListener('pointerdown', (e) => {
      const target = e.target.closest('[data-code]');
      if (!target) return;
      e.preventDefault();
      const code = target.dataset.code;
      state.activePointers.set(e.pointerId, code);
      noteOn(code);
    });

    pianoEl.addEventListener('pointerup', (e) => {
      const code = state.activePointers.get(e.pointerId);
      if (code) {
        state.activePointers.delete(e.pointerId);
        noteOff(code);
      }
    });

    pianoEl.addEventListener('pointercancel', (e) => {
      const code = state.activePointers.get(e.pointerId);
      if (code) {
        state.activePointers.delete(e.pointerId);
        noteOff(code);
      }
    });

    pianoEl.addEventListener('pointerleave', (e) => {
      const code = state.activePointers.get(e.pointerId);
      if (code) {
        state.activePointers.delete(e.pointerId);
        noteOff(code);
      }
    });

    // コントロールパネルのイベント
    sustainBtn.addEventListener('click', toggleSustain);

    octDownBtn.addEventListener('click', () => {
      if (state.octaveOffset > -2) {
        state.octaveOffset -= 1;
        octDisplay.textContent = state.octaveOffset > 0 ? `+${state.octaveOffset}` : state.octaveOffset;
      }
    });

    octUpBtn.addEventListener('click', () => {
      if (state.octaveOffset < 2) {
        state.octaveOffset += 1;
        octDisplay.textContent = state.octaveOffset > 0 ? `+${state.octaveOffset}` : state.octaveOffset;
      }
    });

    transDownBtn.addEventListener('click', () => {
      if (state.transpose > -12) {
        state.transpose -= 1;
        transDisplay.textContent = state.transpose > 0 ? `+${state.transpose}` : state.transpose;
      }
    });

    transUpBtn.addEventListener('click', () => {
      if (state.transpose < 12) {
        state.transpose += 1;
        transDisplay.textContent = state.transpose > 0 ? `+${state.transpose}` : state.transpose;
      }
    });

    guideToggleBtn.addEventListener('click', () => {
      state.showGuide = !state.showGuide;
      updateGuideVisibility();
    });

    volumeSlider.addEventListener('input', (e) => {
      const val = Number(e.target.value);
      state.volume = val / 100;
      volumeDisplay.textContent = `${val}%`;
      if (state.masterGain && state.audioCtx) {
        state.masterGain.gain.setTargetAtTime(state.volume, state.audioCtx.currentTime, 0.02);
      }
    });

    // 初期化実行
    renderKeyboard();
  </script>
</body>
</html>