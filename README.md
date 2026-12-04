<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>SecureScan — Prototipe Web Cam Scanner &amp; Auto-Rename</title>
  <script src="https://cdn.tailwindcss.com/3.4.17"></script>
  <script src="https://unpkg.com/peerjs@1.5.4/dist/peerjs.min.js"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/qrcodejs/1.0.0/qrcode.min.js"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=JetBrains+Mono:wght@400;500;600&display=swap" rel="stylesheet" />
  <style>
    body {
      font-family: 'Inter', system-ui, -apple-system, sans-serif;
      background-color: #0f172a;
      color: #e2e8f0;
    }
    .font-mono-code {
      font-family: 'JetBrains Mono', ui-monospace, SFMono-Regular, monospace;
    }
    canvas {
      touch-action: none;
    }
    ::-webkit-scrollbar { width: 6px; height: 6px; }
    ::-webkit-scrollbar-track { background: #1e293b; }
    ::-webkit-scrollbar-thumb { background: #475569; border-radius: 3px; }
  </style>
</head>
<body class="min-h-screen flex flex-col">

  <!-- Toast Container -->
  <div id="toast-container" class="fixed top-4 right-4 z-50 flex flex-col gap-2 max-w-sm pointer-events-none"></div>

  <!-- Modal Link & QR Akses HP -->
  <div id="qr-modal" class="hidden fixed inset-0 z-50 bg-slate-950/80 backdrop-blur-sm flex items-center justify-center p-4">
    <div class="bg-slate-900 border border-slate-700 rounded-2xl max-w-sm w-full p-5 flex flex-col gap-4 shadow-2xl">
      <div class="flex items-center justify-between">
        <div>
          <h3 class="text-sm font-semibold text-white">Link &amp; QR Akses Kamera HP</h3>
          <p class="text-[11px] text-slate-400">Scan QR atau salin link untuk membuka Mode HP</p>
        </div>
        <button id="btn-close-qr" type="button" class="px-2 py-1 rounded-lg bg-slate-800 hover:bg-slate-700 text-xs text-slate-300">Tutup</button>
      </div>

      <div class="bg-white p-3 rounded-xl flex items-center justify-center mx-auto">
        <div id="qr-code-box"></div>
      </div>

      <div class="flex flex-col gap-1.5">
        <label class="text-[11px] text-slate-400">Link Langsung untuk HP:</label>
        <div class="flex gap-1.5">
          <input id="hp-share-url" type="text" readonly class="flex-1 bg-slate-950 border border-slate-700 rounded-lg px-2.5 py-1.5 text-[11px] font-mono-code text-sky-300 focus:outline-none" />
          <button id="btn-copy-hp-url" type="button" class="px-3 py-1.5 rounded-lg bg-sky-600 hover:bg-sky-500 text-white text-xs font-medium transition">
            Salin
          </button>
        </div>
        <p class="text-[10px] text-amber-300/90 leading-relaxed">
          Tips: Agar kamera live HP diizinkan browser, jalankan lewat HTTPS (mis. VS Code Ports / Dev Tunnels). Jika lewat HTTP biasa, HP tetap bisa memotret lewat tombol Kamera Bawaan HP.
        </p>
      </div>
    </div>
  </div>

  <!-- Header (Hidden automatically when HP is connected to Laptop) -->
  <header id="main-header" class="bg-slate-900/90 border-b border-slate-800 sticky top-0 z-30 backdrop-blur">
    <div class="max-w-7xl mx-auto px-4 py-3 flex flex-wrap items-center justify-between gap-3">
      <div class="flex items-center gap-3">
        <div class="w-9 h-9 rounded-xl bg-sky-500/15 border border-sky-500/40 flex items-center justify-center text-sky-400">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M7 3H5a2 2 0 00-2 2v2m14-4h2a2 2 0 012 2v2M7 21H5a2 2 0 01-2-2v-2m14 4h2a2 2 0 002-2v-2M7 12h10" />
          </svg>
        </div>
        <div>
          <h1 class="text-base font-semibold text-white leading-tight">SecureScan Studio</h1>
          <p class="text-xs text-slate-400">Pemrosesan 100% Lokal • Integrasi WebRTC HP ↔ Laptop</p>
        </div>
      </div>

      <!-- Device Role Switcher & Laptop Access Key Bar -->
      <div class="flex flex-wrap items-center gap-2">
        <div class="inline-flex rounded-xl bg-slate-800 p-1 border border-slate-700">
          <button id="btn-role-laptop" type="button" class="px-3 py-1 rounded-lg text-xs font-medium bg-sky-600 text-white transition">
            Mode Laptop
          </button>
          <button id="btn-role-hp" type="button" class="px-3 py-1 rounded-lg text-xs font-medium text-slate-300 hover:text-white transition">
            Mode HP (Kamera)
          </button>
        </div>

        <!-- Laptop Pairing Status & 1-Minute Rotating Code -->
        <div id="laptop-pairing-bar" class="flex flex-wrap items-center gap-2 bg-slate-800/80 border border-slate-700 rounded-xl px-3 py-1.5">
          <span id="pairing-badge" class="inline-flex items-center gap-1.5 text-xs font-medium px-2 py-0.5 rounded-full bg-amber-500/15 text-amber-300 border border-amber-500/30">
            <span class="w-1.5 h-1.5 rounded-full bg-amber-400"></span>
            Menunggu HP
          </span>
          <div id="laptop-code-box" class="flex items-center gap-1.5 text-xs text-slate-300">
            <span class="text-slate-400">Kode Laptop:</span>
            <span id="laptop-code-display" class="font-mono-code font-bold text-sm tracking-widest text-sky-300 bg-slate-900 px-2 py-0.5 rounded border border-slate-700">------</span>
            <span id="laptop-code-timer" class="font-mono-code text-[11px] text-amber-300">(60d)</span>
          </div>
          <button id="btn-open-qr" type="button" class="px-2.5 py-1 rounded-lg bg-sky-600 hover:bg-sky-500 text-white text-xs font-medium transition">
            Link &amp; QR HP
          </button>
          <button id="btn-refresh-code" type="button" title="Buat kode baru" class="px-2 py-1 rounded-lg bg-slate-700 hover:bg-slate-600 text-slate-200 text-xs transition">
            Ganti Kode
          </button>
          <button id="btn-disconnect-hp" type="button" class="hidden px-2.5 py-1 rounded-lg bg-rose-600/80 hover:bg-rose-500 text-white text-xs font-medium transition">
            Putuskan
          </button>
        </div>
      </div>
    </div>
  </header>

  <!-- HP CAMERA MODE VIEW -->
  <section id="hp-mode-view" class="hidden flex-1 w-full mx-auto flex-col">

    <!-- Step 1: Enter Laptop Access Key -->
    <div id="hp-connect-box" class="flex-1 max-w-md w-full mx-auto p-4 flex flex-col justify-center">
      <div class="bg-slate-900 border border-slate-800 rounded-2xl p-5 flex flex-col gap-4 shadow-xl">
        <div class="flex items-center justify-between">
          <div>
            <h2 class="text-base font-semibold text-white">Hubungkan Kamera HP</h2>
            <p class="text-xs text-slate-400">Hanya fitur kamera yang aktif di HP</p>
          </div>
          <span id="hp-status-badge" class="text-[11px] font-medium px-2.5 py-1 rounded-full bg-slate-800 text-slate-300 border border-slate-700">
            Belum Terhubung
          </span>
        </div>

        <div class="flex flex-col gap-2.5 bg-slate-950/70 border border-slate-800 rounded-xl p-3.5">
          <label class="text-xs text-slate-300 font-medium">Masukkan Kode 6-Digit dari Layar Laptop:</label>
          <div class="flex gap-2">
            <input id="hp-code-input" type="text" inputmode="numeric" maxlength="6" placeholder="000000" class="flex-1 bg-slate-900 border border-slate-700 rounded-xl px-3 py-2.5 text-center text-lg font-mono-code tracking-widest text-white placeholder-slate-600 focus:outline-none focus:border-sky-500" />
            <button id="btn-hp-connect" type="button" class="px-4 py-2.5 rounded-xl bg-sky-600 hover:bg-sky-500 text-white text-xs font-semibold transition">
              Hubungkan
            </button>
          </div>
          <p class="text-[11px] text-slate-500">Kode di laptop berganti otomatis setiap 1 menit jika belum terhubung. Setelah terhubung, HP langsung masuk ke mode kamera.</p>
        </div>
      </div>
    </div>

    <!-- Step 2: Connected Fullscreen Camera-Only UI -->
    <div id="hp-camera-panel" class="hidden flex-1 flex-col bg-black min-h-screen">
      <div class="px-4 py-3 bg-slate-950/90 border-b border-slate-800 flex items-center justify-between gap-2">
        <div class="flex items-center gap-2">
          <span class="w-2 h-2 rounded-full bg-emerald-400 animate-pulse"></span>
          <span class="text-xs font-medium text-emerald-300">Terhubung ke Laptop</span>
          <span id="hp-sent-counter" class="text-[11px] font-mono-code px-2 py-0.5 rounded bg-slate-800 text-slate-300">Terkirim: 0</span>
        </div>
        <div class="flex items-center gap-2">
          <button id="btn-hp-flip-cam" type="button" class="px-2.5 py-1 rounded-lg bg-slate-800 hover:bg-slate-700 text-xs text-slate-200 border border-slate-700 transition">
            Ganti Lensa
          </button>
          <button id="btn-hp-disconnect" type="button" class="px-2.5 py-1 rounded-lg bg-rose-600/80 hover:bg-rose-500 text-xs text-white font-medium transition">
            Putuskan
          </button>
        </div>
      </div>

      <div class="relative flex-1 flex items-center justify-center overflow-hidden bg-black">
        <video id="hp-video" autoplay muted playsinline class="w-full h-full object-cover"></video>

        <div id="hp-cam-fallback-box" class="hidden absolute inset-0 flex flex-col items-center justify-center p-6 text-center bg-slate-950/95 gap-3">
          <div class="w-14 h-14 rounded-2xl bg-sky-500/15 border border-sky-500/30 flex items-center justify-center text-sky-400">
            <svg class="w-7 h-7" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M3 7h4l2-2h6l2 2h4v12H3V7z"/><circle cx="12" cy="13" r="3"/></svg>
          </div>
          <p class="text-sm font-medium text-white">Gunakan Tombol Kamera di Bawah</p>
          <p class="text-xs text-slate-400 max-w-xs">Browser memblokir kamera live pada koneksi non-HTTPS, tetapi tombol hijau di bawah tetap bisa membuka kamera HP secara langsung.</p>
          <button id="btn-hp-retry-cam" type="button" class="px-3.5 py-1.5 rounded-lg bg-slate-800 hover:bg-slate-700 border border-slate-700 text-xs text-sky-300 transition">
            Coba Kamera Live Lagi
          </button>
        </div>
      </div>

      <div class="p-4 bg-slate-950/95 border-t border-slate-800 flex flex-col gap-2.5">
        <button id="btn-hp-snap" type="button" class="w-full py-3.5 rounded-2xl bg-emerald-600 hover:bg-emerald-500 active:scale-[0.99] text-white text-sm font-semibold shadow-lg transition flex items-center justify-center gap-2">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M3 7h4l2-2h6l2 2h4v12H3V7z"/><circle cx="12" cy="13" r="3"/></svg>
          Buka Kamera &amp; Kirim ke Laptop
        </button>

        <label class="w-full cursor-pointer py-2.5 rounded-xl bg-slate-800 hover:bg-slate-700 border border-slate-700 text-slate-200 text-xs font-medium transition flex items-center justify-center gap-2">
          <svg class="w-4 h-4 text-sky-400" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M4 16l4-4a3 3 0 014 0l4 4m-2-2l1-1a3 3 0 014 0l2 2"/></svg>
          Kamera Bawaan HP (Berjalan di HTTP &amp; HTTPS)
          <input id="hp-native-capture" type="file" accept="image/*" capture="environment" class="hidden" />
        </label>
      </div>
    </div>
  </section>

  <!-- LAPTOP WORKSPACE VIEW -->
  <main id="laptop-mode-view" class="flex-1 max-w-7xl w-full mx-auto p-4 grid grid-cols-1 lg:grid-cols-12 gap-4">

    <!-- Left Column: Spreadsheet Database -->
    <section class="lg:col-span-4 bg-slate-900 border border-slate-800 rounded-2xl p-4 flex flex-col gap-3">
      <div class="flex items-center justify-between">
        <div>
          <h2 class="text-sm font-semibold text-white">1. Basis Data Spreadsheet</h2>
          <p class="text-xs text-slate-400">Pilih baris aktif untuk auto-rename</p>
        </div>
        <span id="queue-counter" class="text-xs font-mono-code px-2 py-0.5 rounded-md bg-slate-800 text-sky-300 border border-slate-700">0/10 Selesai</span>
      </div>

      <div class="flex flex-col gap-2 bg-slate-950/60 border border-slate-800 rounded-xl p-3">
        <div class="flex flex-wrap gap-2">
          <label class="flex-1 cursor-pointer inline-flex items-center justify-center gap-1.5 px-3 py-1.5 rounded-lg bg-slate-800 hover:bg-slate-700 text-xs font-medium text-slate-200 border border-slate-700 transition">
            <svg class="w-3.5 h-3.5 text-sky-400" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M4 16v2a2 2 0 002 2h12a2 2 0 002-2v-2M7 10l5-5m0 0l5 5m-5-5v12"/></svg>
            Impor CSV
            <input id="csv-file-input" type="file" accept=".csv,.txt" class="hidden" />
          </label>
          <button id="btn-export-csv" type="button" class="flex-1 inline-flex items-center justify-center gap-1.5 px-3 py-1.5 rounded-lg bg-slate-800 hover:bg-slate-700 text-xs font-medium text-slate-200 border border-slate-700 transition">
            <svg class="w-3.5 h-3.5 text-emerald-400" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M4 16v2a2 2 0 002 2h12a2 2 0 002-2v-2M7 10l5 5m0 0l5-5m-5 5V3"/></svg>
            Ekspor CSV
          </button>
        </div>

        <div class="flex gap-1.5">
          <input id="sheet-url-input" type="url" placeholder="Tempel link Google Sheets (CSV publik)..." class="flex-1 bg-slate-900 border border-slate-700 rounded-lg px-2.5 py-1.5 text-xs text-white placeholder-slate-500 focus:outline-none focus:border-sky-500" />
          <button id="btn-load-sheet-url" type="button" class="px-2.5 py-1.5 rounded-lg bg-slate-800 hover:bg-slate-700 border border-slate-700 text-xs font-medium text-sky-300 transition">
            Muat
          </button>
        </div>
      </div>

      <form id="add-row-form" class="flex gap-1.5">
        <input id="new-doc-name" type="text" placeholder="Tambah nama dokumen baru..." class="flex-1 bg-slate-950 border border-slate-800 rounded-lg px-2.5 py-1.5 text-xs text-white placeholder-slate-500 focus:outline-none focus:border-sky-500" />
        <button type="submit" class="px-3 py-1.5 rounded-lg bg-sky-600 hover:bg-sky-500 text-xs font-medium text-white transition">Tambah</button>
      </form>

      <div class="flex-1 overflow-y-auto max-h-[380px] border border-slate-800 rounded-xl divide-y divide-slate-800/80 bg-slate-950/40" id="sheet-list"></div>
    </section>

    <!-- Middle Column: Capture & 4-Corner Crop -->
    <section class="lg:col-span-4 bg-slate-900 border border-slate-800 rounded-2xl p-4 flex flex-col gap-3">
      <div class="flex items-center justify-between">
        <div>
          <h2 class="text-sm font-semibold text-white">2. Ambil &amp; Crop 4 Sudut</h2>
          <p class="text-xs text-slate-400">Terima dari HP, kamera lokal, atau upload</p>
        </div>
        <button id="btn-demo-doc" type="button" class="px-2.5 py-1 rounded-lg bg-indigo-500/20 hover:bg-indigo-500/30 text-indigo-300 border border-indigo-500/30 text-xs font-medium transition">
          Contoh Dokumen
        </button>
      </div>

      <div class="grid grid-cols-2 gap-2">
        <button id="btn-toggle-camera" type="button" class="inline-flex items-center justify-center gap-1.5 px-3 py-2 rounded-xl bg-sky-600 hover:bg-sky-500 text-white text-xs font-medium transition">
          <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M3 7h4l2-2h6l2 2h4v12H3V7z"/><circle cx="12" cy="13" r="3"/></svg>
          <span id="camera-btn-label">Buka Kamera</span>
        </button>

        <label class="cursor-pointer inline-flex items-center justify-center gap-1.5 px-3 py-2 rounded-xl bg-slate-800 hover:bg-slate-700 text-slate-200 border border-slate-700 text-xs font-medium transition">
          <svg class="w-4 h-4 text-sky-400" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M4 16l4-4a3 3 0 014 0l4 4m-2-2l1-1a3 3 0 014 0l2 2M4 5h16a1 1 0 011 1v12a1 1 0 01-1 1H4a1 1 0 01-1-1V6a1 1 0 011-1z"/></svg>
          Upload Foto
          <input id="photo-upload-input" type="file" accept="image/*" class="hidden" />
        </label>
      </div>

      <div id="camera-container" class="hidden relative rounded-xl overflow-hidden bg-black border border-slate-700">
        <video id="camera-video" autoplay muted playsinline class="w-full h-64 object-cover"></video>
        <div class="absolute bottom-3 inset-x-0 flex justify-center gap-2">
          <button id="btn-capture-photo" type="button" class="px-4 py-2 rounded-full bg-white text-slate-900 font-semibold text-xs shadow-lg hover:bg-sky-100 transition">
            Jepret Dokumen
          </button>
        </div>
      </div>

      <div id="crop-wrapper" class="relative bg-slate-950 border border-slate-800 rounded-xl overflow-hidden flex items-center justify-center min-h-[300px]">
        <canvas id="crop-canvas" class="max-w-full h-auto block cursor-crosshair"></canvas>
      </div>

      <div class="flex flex-wrap items-center justify-between gap-2">
        <div class="flex gap-1.5">
          <button id="btn-auto-crop" type="button" class="px-2.5 py-1.5 rounded-lg bg-slate-800 hover:bg-slate-700 border border-slate-700 text-xs font-medium text-slate-200 transition">
            Auto-Crop
          </button>
          <button id="btn-reset-crop" type="button" class="px-2.5 py-1.5 rounded-lg bg-slate-800 hover:bg-slate-700 border border-slate-700 text-xs font-medium text-slate-400 transition">
            Reset Sudut
          </button>
        </div>
        <button id="btn-apply-scan" type="button" class="px-3.5 py-1.5 rounded-lg bg-emerald-600 hover:bg-emerald-500 text-white text-xs font-semibold transition">
          Proses &amp; Tajamkan →
        </button>
      </div>
    </section>

    <!-- Right Column: Filter, White Page + Timestamp & Auto-Rename -->
    <section class="lg:col-span-4 bg-slate-900 border border-slate-800 rounded-2xl p-4 flex flex-col gap-3">
      <div class="flex items-center justify-between">
        <div>
          <h2 class="text-sm font-semibold text-white">3. Filter, Timestamp &amp; Simpan</h2>
          <p class="text-xs text-slate-400">Halaman putih A4 + margin waktu bawah</p>
        </div>
        <span id="live-clock" class="text-[11px] font-mono-code text-emerald-400"></span>
      </div>

      <div class="bg-slate-950/60 border border-slate-800 rounded-xl p-3 flex flex-col gap-2.5">
        <div class="grid grid-cols-3 gap-1.5">
          <button type="button" data-filter="magic" class="filter-btn px-2 py-1.5 rounded-lg text-xs font-medium bg-sky-600 text-white border border-sky-500 transition">Magic Tajam</button>
          <button type="button" data-filter="bw" class="filter-btn px-2 py-1.5 rounded-lg text-xs font-medium bg-slate-800 text-slate-300 border border-slate-700 hover:bg-slate-700 transition">Hitam Putih</button>
          <button type="button" data-filter="original" class="filter-btn px-2 py-1.5 rounded-lg text-xs font-medium bg-slate-800 text-slate-300 border border-slate-700 hover:bg-slate-700 transition">Asli</button>
        </div>

        <div class="grid grid-cols-2 gap-3">
          <label class="flex flex-col gap-1 text-[11px] text-slate-400">
            <span class="flex justify-between"><span>Ketajaman</span><span id="sharp-val" class="text-sky-300 font-mono-code">75%</span></span>
            <input id="slider-sharp" type="range" min="0" max="100" value="75" class="accent-sky-500" />
          </label>
          <label class="flex flex-col gap-1 text-[11px] text-slate-400">
            <span class="flex justify-between"><span>Kontras</span><span id="contrast-val" class="text-sky-300 font-mono-code">25%</span></span>
            <input id="slider-contrast" type="range" min="0" max="80" value="25" class="accent-sky-500" />
          </label>
        </div>
      </div>

      <div class="bg-slate-950 border border-slate-800 rounded-xl p-3 flex items-center justify-center">
        <canvas id="output-canvas" class="max-h-[340px] w-auto rounded shadow-2xl border border-slate-700 bg-white"></canvas>
      </div>

      <div class="bg-slate-950/70 border border-slate-800 rounded-xl p-3 flex flex-col gap-2">
        <div class="flex items-center justify-between text-xs">
          <span class="text-slate-400">Nama File Otomatis:</span>
          <span id="active-filename" class="font-mono-code font-semibold text-emerald-300 truncate max-w-[200px]">dokumen sangat rahasia 0001.png</span>
        </div>
        <button id="btn-save-final" type="button" class="w-full py-2.5 rounded-xl bg-emerald-600 hover:bg-emerald-500 text-white text-xs font-semibold shadow-lg shadow-emerald-950/40 transition flex items-center justify-center gap-2">
          <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M5 13l4 4L19 7"/></svg>
          Simpan, Auto-Rename &amp; Lanjut Baris Berikutnya
        </button>
      </div>
    </section>

  </main>

  <script>
    const PEER_PREFIX = 'securescan-id-';
    const state = {
      role: 'laptop',
      rows: Array.from({ length: 10 }, (_, i) => ({
        id: i + 1,
        name: `dokumen sangat rahasia ${String(i + 1).padStart(4, '0')}`,
        status: 'Belum Di-scan',
        timestamp: '-'
      })),
      activeRowIndex: 0,
      laptopCode: '',
      codeSecondsLeft: 60,
      isConnected: false,
      peer: null,
      conn: null,
      hpStream: null,
      hpFacingMode: 'environment',
      hpSentCount: 0,
      cameraStream: null,
      sourceImage: null,
      corners: [
        { x: 0.14, y: 0.12 },
        { x: 0.86, y: 0.10 },
        { x: 0.90, y: 0.88 },
        { x: 0.10, y: 0.90 }
      ],
      draggingCorner: -1,
      filterMode: 'magic',
      sharpness: 75,
      contrast: 25,
      lastScanTimestamp: null
    };

    function showToast(message, type = 'info') {
      const container = document.getElementById('toast-container');
      const colors = {
        info: 'bg-slate-800 border-sky-500/50 text-sky-100',
        success: 'bg-emerald-950/90 border-emerald-500/60 text-emerald-100',
        warn: 'bg-amber-950/90 border-amber-500/60 text-amber-100'
      };
      const el = document.createElement('div');
      el.className = `pointer-events-auto px-3.5 py-2.5 rounded-xl border text-xs shadow-xl backdrop-blur transition-all ${colors[type] || colors.info}`;
      el.textContent = message;
      container.appendChild(el);
      setTimeout(() => {
        el.style.opacity = '0';
        setTimeout(() => el.remove(), 250);
      }, 3400);
    }

    function formatWIB(date = new Date()) {
      const pad = (n) => String(n).padStart(2, '0');
      const months = ['Jan', 'Feb', 'Mar', 'Apr', 'Mei', 'Jun', 'Jul', 'Agu', 'Sep', 'Okt', 'Nov', 'Des'];
      return `${pad(date.getDate())} ${months[date.getMonth()]} ${date.getFullYear()}, ${pad(date.getHours())}:${pad(date.getMinutes())}:${pad(date.getSeconds())} WIB`;
    }

    function buildHpAccessUrl() {
      const base = window.location.origin !== 'null'
        ? `${window.location.origin}${window.location.pathname}`
        : window.location.href.split('?')[0];
      return `${base}?mode=hp&code=${state.laptopCode}`;
    }

    function renderQrModalContent() {
      const url = buildHpAccessUrl();
      document.getElementById('hp-share-url').value = url;
      const qrBox = document.getElementById('qr-code-box');
      qrBox.innerHTML = '';
      if (typeof QRCode !== 'undefined') {
        new QRCode(qrBox, {
          text: url,
          width: 180,
          height: 180,
          colorDark: '#0f172a',
          colorLight: '#ffffff'
        });
      } else {
        qrBox.innerHTML = '<p class="text-xs text-slate-700 p-4">Salin link di bawah untuk membuka di HP.</p>';
      }
    }

    document.getElementById('btn-open-qr').addEventListener('click', () => {
      renderQrModalContent();
      document.getElementById('qr-modal').classList.remove('hidden');
    });

    document.getElementById('btn-close-qr').addEventListener('click', () => {
      document.getElementById('qr-modal').classList.add('hidden');
    });

    document.getElementById('btn-copy-hp-url').addEventListener('click', () => {
      const input = document.getElementById('hp-share-url');
      input.select();
      if (navigator.clipboard && navigator.clipboard.writeText) {
        navigator.clipboard.writeText(input.value).then(() => {
          showToast('Link akses HP berhasil disalin!', 'success');
        }).catch(() => {
          document.execCommand('copy');
          showToast('Link akses HP berhasil disalin!', 'success');
        });
      } else {
        document.execCommand('copy');
        showToast('Link akses HP berhasil disalin!', 'success');
      }
    });

    function generateSixDigitCode() {
      return String(Math.floor(100000 + Math.random() * 900000));
    }

    function destroyPeer() {
      if (state.conn) {
        try { state.conn.close(); } catch (_) {}
        state.conn = null;
      }
      if (state.peer) {
        try { state.peer.destroy(); } catch (_) {}
        state.peer = null;
      }
      state.isConnected = false;
    }

    function updateLaptopPairingUI() {
      const badge = document.getElementById('pairing-badge');
      const codeBox = document.getElementById('laptop-code-box');
      const btnRefresh = document.getElementById('btn-refresh-code');
      const btnOpenQr = document.getElementById('btn-open-qr');
      const btnDisconnect = document.getElementById('btn-disconnect-hp');

      if (state.isConnected) {
        badge.className = 'inline-flex items-center gap-1.5 text-xs font-medium px-2 py-0.5 rounded-full bg-emerald-500/15 text-emerald-300 border border-emerald-500/30';
        badge.innerHTML = '<span class="w-1.5 h-1.5 rounded-full bg-emerald-400"></span>HP Terhubung • Sesi Aktif';
        codeBox.classList.add('hidden');
        btnRefresh.classList.add('hidden');
        btnOpenQr.classList.add('hidden');
        btnDisconnect.classList.remove('hidden');
        document.getElementById('qr-modal').classList.add('hidden');
      } else {
        badge.className = 'inline-flex items-center gap-1.5 text-xs font-medium px-2 py-0.5 rounded-full bg-amber-500/15 text-amber-300 border border-amber-500/30';
        badge.innerHTML = '<span class="w-1.5 h-1.5 rounded-full bg-amber-400"></span>Menunggu HP';
        codeBox.classList.remove('hidden');
        btnRefresh.classList.remove('hidden');
        btnOpenQr.classList.remove('hidden');
        btnDisconnect.classList.add('hidden');
        document.getElementById('laptop-code-display').textContent = state.laptopCode || '------';
        document.getElementById('laptop-code-timer').textContent = `(${state.codeSecondsLeft}d)`;
        if (!document.getElementById('qr-modal').classList.contains('hidden')) {
          renderQrModalContent();
        }
      }
    }

    function startLaptopPeerSession() {
      if (state.role !== 'laptop' || state.isConnected) return;
      destroyPeer();

      state.laptopCode = generateSixDigitCode();
      state.codeSecondsLeft = 60;
      updateLaptopPairingUI();

      if (typeof Peer === 'undefined') return;

      try {
        const peer = new Peer(PEER_PREFIX + state.laptopCode);
        state.peer = peer;

        peer.on('connection', (conn) => {
          state.conn = conn;
          state.isConnected = true;
          updateLaptopPairingUI();
          showToast('HP berhasil terhubung! Koneksi terkunci selama sesi aktif.', 'success');

          conn.on('data', (payload) => {
            if (payload && payload.type === 'scan-image' && payload.dataUrl) {
              loadReceivedImageToLaptop(payload.dataUrl);
            }
          });

          conn.on('close', () => {
            state.isConnected = false;
            state.conn = null;
            showToast('Koneksi HP terputus. Membuat kode baru...', 'warn');
            startLaptopPeerSession();
          });
        });

        peer.on('error', () => {});
      } catch (_) {}
    }

    function loadReceivedImageToLaptop(dataUrl) {
      const img = new Image();
      img.onload = () => {
        const c = document.createElement('canvas');
        const maxDim = 1200;
        const scale = Math.min(1, maxDim / Math.max(img.width, img.height));
        c.width = Math.round(img.width * scale);
        c.height = Math.round(img.height * scale);
        c.getContext('2d').drawImage(img, 0, 0, c.width, c.height);
        state.sourceImage = c;
        autoDetectCorners();
        drawCropCanvas();
        applyWarpAndRenderOutput();
        showToast('Foto baru diterima dari HP! Otomatis di-crop & dipertajam.', 'success');
      };
      img.src = dataUrl;
    }

    setInterval(() => {
      document.getElementById('live-clock').textContent = formatWIB(new Date());
      if (state.role === 'laptop' && !state.isConnected) {
        state.codeSecondsLeft -= 1;
        if (state.codeSecondsLeft <= 0) {
          startLaptopPeerSession();
        } else {
          document.getElementById('laptop-code-timer').textContent = `(${state.codeSecondsLeft}d)`;
        }
      }
    }, 1000);

    document.getElementById('btn-refresh-code').addEventListener('click', () => {
      startLaptopPeerSession();
      showToast('Kode akses laptop diperbarui (berlaku 60 detik).', 'info');
    });

    document.getElementById('btn-disconnect-hp').addEventListener('click', () => {
      startLaptopPeerSession();
      showToast('Koneksi HP diputuskan.', 'info');
    });

    function setRole(newRole) {
      state.role = newRole;
      const btnLaptop = document.getElementById('btn-role-laptop');
      const btnHp = document.getElementById('btn-role-hp');
      const laptopView = document.getElementById('laptop-mode-view');
      const hpView = document.getElementById('hp-mode-view');
      const pairingBar = document.getElementById('laptop-pairing-bar');
      const header = document.getElementById('main-header');

      if (newRole === 'laptop') {
        header.classList.remove('hidden');
        btnLaptop.className = 'px-3 py-1 rounded-lg text-xs font-medium bg-sky-600 text-white transition';
        btnHp.className = 'px-3 py-1 rounded-lg text-xs font-medium text-slate-300 hover:text-white transition';
        laptopView.classList.remove('hidden');
        hpView.classList.add('hidden');
        hpView.classList.remove('flex');
        pairingBar.classList.remove('hidden');
        stopHpCamera();
        startLaptopPeerSession();
      } else {
        btnHp.className = 'px-3 py-1 rounded-lg text-xs font-medium bg-sky-600 text-white transition';
        btnLaptop.className = 'px-3 py-1 rounded-lg text-xs font-medium text-slate-300 hover:text-white transition';
        laptopView.classList.add('hidden');
        hpView.classList.remove('hidden');
        hpView.classList.add('flex');
        pairingBar.classList.add('hidden');
        destroyPeer();
        updateHpConnectedUI(false);
      }
    }

    document.getElementById('btn-role-laptop').addEventListener('click', () => setRole('laptop'));
    document.getElementById('btn-role-hp').addEventListener('click', () => setRole('hp'));

    function updateHpConnectedUI(connected) {
      const header = document.getElementById('main-header');
      const badge = document.getElementById('hp-status-badge');
      const connectBox = document.getElementById('hp-connect-box');
      const camPanel = document.getElementById('hp-camera-panel');

      if (connected) {
        header.classList.add('hidden');
        connectBox.classList.add('hidden');
        camPanel.classList.remove('hidden');
        camPanel.classList.add('flex');
        state.hpSentCount = 0;
        document.getElementById('hp-sent-counter').textContent = 'Terkirim: 0';
        startHpCamera();
      } else {
        header.classList.remove('hidden');
        badge.className = 'text-[11px] font-medium px-2.5 py-1 rounded-full bg-slate-800 text-slate-300 border border-slate-700';
        badge.textContent = 'Belum Terhubung';
        connectBox.classList.remove('hidden');
        camPanel.classList.add('hidden');
        camPanel.classList.remove('flex');
        stopHpCamera();
      }
    }

    async function startHpCamera() {
      stopHpCamera();
      const video = document.getElementById('hp-video');
      const fallbackBox = document.getElementById('hp-cam-fallback-box');

      if (!navigator.mediaDevices || !navigator.mediaDevices.getUserMedia) {
        video.classList.add('hidden');
        fallbackBox.classList.remove('hidden');
        return;
      }

      try {
        let stream;
        try {
          stream = await navigator.mediaDevices.getUserMedia({
            video: {
              facingMode: { ideal: state.hpFacingMode },
              width: { ideal: 1920 },
              height: { ideal: 1080 }
            },
            audio: false
          });
        } catch (_) {
          stream = await navigator.mediaDevices.getUserMedia({ video: true, audio: false });
        }

        state.hpStream = stream;
        video.srcObject = stream;
        video.muted = true;
        await video.play();
        video.classList.remove('hidden');
        fallbackBox.classList.add('hidden');
      } catch (_) {
        video.classList.add('hidden');
        fallbackBox.classList.remove('hidden');
      }
    }

    function stopHpCamera() {
      if (state.hpStream) {
        state.hpStream.getTracks().forEach(t => t.stop());
        state.hpStream = null;
      }
    }

    document.getElementById('btn-hp-retry-cam').addEventListener('click', startHpCamera);

    document.getElementById('btn-hp-flip-cam').addEventListener('click', () => {
      state.hpFacingMode = state.hpFacingMode === 'environment' ? 'user' : 'environment';
      startHpCamera();
    });

    function connectHpWithCode(code) {
      if (!/^\d{6}$/.test(code)) {
        showToast('Masukkan 6 digit angka kode yang tampil di layar laptop.', 'warn');
        return;
      }
      if (typeof Peer === 'undefined') {
        showToast('Modul koneksi WebRTC tidak tersedia.', 'warn');
        return;
      }

      destroyPeer();
      showToast('Menghubungkan ke laptop...', 'info');

      try {
        const peer = new Peer();
        state.peer = peer;

        peer.on('open', () => {
          const conn = peer.connect(PEER_PREFIX + code, { reliable: true });
          state.conn = conn;

          conn.on('open', () => {
            state.isConnected = true;
            updateHpConnectedUI(true);
            showToast('Terhubung! Kamera HP siap memfoto dokumen.', 'success');
          });

          conn.on('close', () => {
            state.isConnected = false;
            updateHpConnectedUI(false);
            showToast('Sambungan dengan laptop terputus.', 'warn');
          });

          conn.on('error', () => {
            showToast('Gagal terhubung. Pastikan kode laptop benar dan belum kedaluwarsa.', 'warn');
          });
        });

        peer.on('error', () => {
          showToast('Kode laptop tidak ditemukan atau sudah berganti.', 'warn');
        });
      } catch (_) {
        showToast('Terjadi kesalahan saat memulai koneksi.', 'warn');
      }
    }

    document.getElementById('btn-hp-connect').addEventListener('click', () => {
      const code = document.getElementById('hp-code-input').value.trim();
      connectHpWithCode(code);
    });

    function sendImageDataUrlToLaptop(dataUrl) {
      if (!state.conn || !state.isConnected) {
        showToast('Belum terhubung ke laptop.', 'warn');
        return;
      }
      state.conn.send({ type: 'scan-image', dataUrl });
      state.hpSentCount += 1;
      document.getElementById('hp-sent-counter').textContent = `Terkirim: ${state.hpSentCount}`;
      showToast('Foto terkirim ke laptop & memori HP dikosongkan!', 'success');
    }

    document.getElementById('btn-hp-snap').addEventListener('click', () => {
      const video = document.getElementById('hp-video');
      if (!video.videoWidth) {
        document.getElementById('hp-native-capture').click();
        return;
      }
      let tempCanvas = document.createElement('canvas');
      tempCanvas.width = video.videoWidth;
      tempCanvas.height = video.videoHeight;
      tempCanvas.getContext('2d').drawImage(video, 0, 0);
      const dataUrl = tempCanvas.toDataURL('image/jpeg', 0.9);
      tempCanvas.width = 0;
      tempCanvas.height = 0;
      tempCanvas = null;
      sendImageDataUrlToLaptop(dataUrl);
    });

    document.getElementById('hp-native-capture').addEventListener('change', (e) => {
      const file = e.target.files[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = (ev) => {
        sendImageDataUrlToLaptop(ev.target.result);
        e.target.value = '';
      };
      reader.readAsDataURL(file);
    });

    document.getElementById('btn-hp-disconnect').addEventListener('click', () => {
      destroyPeer();
      updateHpConnectedUI(false);
      showToast('Koneksi diputuskan.', 'info');
    });

    function renderSpreadsheet() {
      const list = document.getElementById('sheet-list');
      list.innerHTML = '';

      let doneCount = 0;
      state.rows.forEach((row, idx) => {
        if (row.status === 'Selesai') doneCount++;
        const isActive = idx === state.activeRowIndex;
        const item = document.createElement('button');
        item.type = 'button';
        item.className = `w-full text-left px-3 py-2 flex items-center justify-between gap-2 transition ${
          isActive ? 'bg-sky-500/15 border-l-2 border-l-sky-400' : 'hover:bg-slate-900/80'
        }`;
        item.innerHTML = `
          <div class="min-w-0 flex-1">
            <div class="flex items-center gap-1.5">
              <span class="text-[11px] font-mono-code text-slate-500">#${idx + 1}</span>
              <span class="text-xs font-medium ${isActive ? 'text-sky-300' : 'text-slate-200'} truncate">${row.name}</span>
            </div>
            <div class="text-[10px] text-slate-500 mt-0.5 truncate">${row.timestamp !== '-' ? 'Di-scan: ' + row.timestamp : 'Menunggu pemindaian'}</div>
          </div>
          <span class="shrink-0 text-[10px] font-medium px-2 py-0.5 rounded-full ${
            row.status === 'Selesai'
              ? 'bg-emerald-500/15 text-emerald-300 border border-emerald-500/30'
              : 'bg-slate-800 text-slate-400 border border-slate-700'
          }">${row.status}</span>
        `;
        item.addEventListener('click', () => {
          state.activeRowIndex = idx;
          renderSpreadsheet();
          renderOutputPreview();
        });
        list.appendChild(item);
      });

      document.getElementById('queue-counter').textContent = `${doneCount}/${state.rows.length} Selesai`;
      const activeRow = state.rows[state.activeRowIndex];
      document.getElementById('active-filename').textContent = activeRow ? `${activeRow.name}.png` : 'dokumen.png';
    }

    function parseCSVText(text) {
      const lines = text.split(/\r?\n/).map(l => l.trim()).filter(Boolean);
      if (!lines.length) return [];
      const parsed = [];
      lines.forEach((line, idx) => {
        const cols = line.split(',').map(c => c.replace(/^"|"$/g, '').trim());
        if (idx === 0 && /^(nama|dokumen|name|judul)/i.test(cols[0])) return;
        if (cols[0]) {
          parsed.push({
            id: parsed.length + 1,
            name: cols[0],
            status: cols[1] && /selesai|done/i.test(cols[1]) ? 'Selesai' : 'Belum Di-scan',
            timestamp: cols[2] || '-'
          });
        }
      });
      return parsed;
    }

    document.getElementById('csv-file-input').addEventListener('change', (e) => {
      const file = e.target.files[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = (ev) => {
        const rows = parseCSVText(ev.target.result);
        if (rows.length > 0) {
          state.rows = rows;
          const nextPending = rows.findIndex(r => r.status !== 'Selesai');
          state.activeRowIndex = nextPending >= 0 ? nextPending : 0;
          renderSpreadsheet();
          renderOutputPreview();
          showToast(`Berhasil memuat ${rows.length} baris dari ${file.name}`, 'success');
        } else {
          showToast('File CSV kosong atau format tidak terbaca.', 'warn');
        }
      };
      reader.readAsText(file);
    });

    document.getElementById('btn-load-sheet-url').addEventListener('click', async () => {
      let url = document.getElementById('sheet-url-input').value.trim();
      if (!url) {
        showToast('Masukkan link Google Sheets CSV terlebih dahulu.', 'warn');
        return;
      }
      if (url.includes('docs.google.com/spreadsheets/d/') && !url.includes('output=csv') && !url.includes('export?format=csv')) {
        const match = url.match(/\/d\/([a-zA-Z0-9-_]+)/);
        if (match) {
          url = `https://docs.google.com/spreadsheets/d/${match[1]}/export?format=csv`;
        }
      }
      try {
        const res = await fetch(url);
        if (!res.ok) throw new Error('HTTP ' + res.status);
        const text = await res.text();
        const rows = parseCSVText(text);
        if (!rows.length) throw new Error('Data kosong');
        state.rows = rows;
        state.activeRowIndex = 0;
        renderSpreadsheet();
        renderOutputPreview();
        showToast(`Berhasil sinkron ${rows.length} baris dari link spreadsheet.`, 'success');
      } catch (err) {
        showToast('Gagal mengambil link langsung (pastikan sheet dipublikasikan sebagai CSV atau gunakan Impor CSV).', 'warn');
      }
    });

    document.getElementById('btn-export-csv').addEventListener('click', () => {
      const header = 'Nama Dokumen,Status,Waktu Scan\n';
      const body = state.rows.map(r => `"${r.name.replace(/"/g, '""')}","${r.status}","${r.timestamp}"`).join('\n');
      const blob = new Blob([header + body], { type: 'text/csv;charset=utf-8;' });
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url;
      a.download = 'database_dokumen_terupdate.csv';
      a.click();
      URL.revokeObjectURL(url);
      showToast('CSV terupdate berhasil diunduh.', 'success');
    });

    document.getElementById('add-row-form').addEventListener('submit', (e) => {
      e.preventDefault();
      const input = document.getElementById('new-doc-name');
      const val = input.value.trim();
      if (!val) return;
      state.rows.push({
        id: state.rows.length + 1,
        name: val,
        status: 'Belum Di-scan',
        timestamp: '-'
      });
      input.value = '';
      renderSpreadsheet();
      showToast(`"${val}" ditambahkan ke antrean.`, 'success');
    });

    function loadDemoDocument() {
      const c = document.createElement('canvas');
      c.width = 760;
      c.height = 960;
      const ctx = c.getContext('2d');

      ctx.fillStyle = '#2d241e';
      ctx.fillRect(0, 0, c.width, c.height);

      ctx.save();
      const pts = [
        { x: 110, y: 110 },
        { x: 650, y: 85 },
        { x: 685, y: 855 },
        { x: 85, y: 875 }
      ];
      ctx.beginPath();
      ctx.moveTo(pts[0].x, pts[0].y);
      pts.slice(1).forEach(p => ctx.lineTo(p.x, p.y));
      ctx.closePath();

      const grad = ctx.createLinearGradient(100, 100, 680, 860);
      grad.addColorStop(0, '#f3efe6');
      grad.addColorStop(0.55, '#e8e2d5');
      grad.addColorStop(1, '#cfc8b8');
      ctx.fillStyle = grad;
      ctx.fill();
      ctx.clip();

      ctx.rotate(-0.025);
      ctx.fillStyle = '#1e293b';
      ctx.font = 'bold 26px Inter, sans-serif';
      ctx.fillText('MEMORANDUM RAHASIA', 140, 190);
      ctx.fillStyle = '#dc2626';
      ctx.font = 'bold 14px Inter, sans-serif';
      ctx.fillText('KLASIFIKASI: SANGAT TERBATAS • ARSIP 0001', 140, 222);

      ctx.strokeStyle = '#64748b';
      ctx.lineWidth = 2;
      ctx.beginPath();
      ctx.moveTo(140, 240);
      ctx.lineTo(595, 240);
      ctx.stroke();

      ctx.fillStyle = '#334155';
      ctx.font = '16px Inter, sans-serif';
      const lines = [
        'Nomor Surat : 0001/SEC-DOC/XII/2026',
        'Tanggal     : 04 Desember 2026',
        'Perihal     : Pengamanan Arsip Digital Terintegrasi',
        '',
        '1. Seluruh berkas fisik wajib dipindai menggunakan',
        '   perangkat kamera tanpa penyimpanan lokal di HP.',
        '2. Penamaan file otomatis mengikuti basis data',
        '   spreadsheet yang telah terverifikasi sistem.',
        '3. Setiap halaman hasil pindaian wajib memuat',
        '   stempel waktu (timestamp) pada margin bawah.',
        '',
        'Catatan Verifikasi:',
        'Dokumen ini siap dipotong (crop) dan dipertajam.'
      ];
      lines.forEach((line, idx) => {
        ctx.fillText(line, 140, 290 + idx * 34);
      });
      ctx.restore();

      state.sourceImage = c;
      state.corners = [
        { x: pts[0].x / c.width, y: pts[0].y / c.height },
        { x: pts[1].x / c.width, y: pts[1].y / c.height },
        { x: pts[2].x / c.width, y: pts[2].y / c.height },
        { x: pts[3].x / c.width, y: pts[3].y / c.height }
      ];
      drawCropCanvas();
      applyWarpAndRenderOutput();
    }

    document.getElementById('btn-demo-doc').addEventListener('click', () => {
      loadDemoDocument();
      showToast('Contoh dokumen miring dimuat. Coba geser 4 sudutnya!', 'info');
    });

    document.getElementById('photo-upload-input').addEventListener('change', (e) => {
      const file = e.target.files[0];
      if (!file) return;
      const img = new Image();
      img.onload = () => {
        const c = document.createElement('canvas');
        const maxDim = 1200;
        const scale = Math.min(1, maxDim / Math.max(img.width, img.height));
        c.width = Math.round(img.width * scale);
        c.height = Math.round(img.height * scale);
        c.getContext('2d').drawImage(img, 0, 0, c.width, c.height);
        state.sourceImage = c;
        autoDetectCorners();
        drawCropCanvas();
        applyWarpAndRenderOutput();
        showToast('Foto berhasil dimuat ke area crop.', 'success');
      };
      img.src = URL.createObjectURL(file);
    });

    document.getElementById('btn-toggle-camera').addEventListener('click', async () => {
      const camBox = document.getElementById('camera-container');
      const video = document.getElementById('camera-video');
      const label = document.getElementById('camera-btn-label');

      if (state.cameraStream) {
        state.cameraStream.getTracks().forEach(t => t.stop());
        state.cameraStream = null;
        camBox.classList.add('hidden');
        label.textContent = 'Buka Kamera';
        return;
      }

      try {
        const stream = await navigator.mediaDevices.getUserMedia({
          video: { facingMode: 'environment', width: { ideal: 1280 }, height: { ideal: 720 } },
          audio: false
        });
        state.cameraStream = stream;
        video.srcObject = stream;
        video.muted = true;
        await video.play();
        camBox.classList.remove('hidden');
        label.textContent = 'Tutup Kamera';
      } catch (err) {
        showToast('Kamera tidak tersedia atau izin ditolak. Gunakan Upload Foto atau Contoh Dokumen.', 'warn');
      }
    });

    document.getElementById('btn-capture-photo').addEventListener('click', () => {
      const video = document.getElementById('camera-video');
      if (!video.videoWidth) return;
      const c = document.createElement('canvas');
      c.width = video.videoWidth;
      c.height = video.videoHeight;
      c.getContext('2d').drawImage(video, 0, 0);
      state.sourceImage = c;
      autoDetectCorners();
      drawCropCanvas();
      applyWarpAndRenderOutput();

      state.cameraStream.getTracks().forEach(t => t.stop());
      state.cameraStream = null;
      document.getElementById('camera-container').classList.add('hidden');
      document.getElementById('camera-btn-label').textContent = 'Buka Kamera';
      showToast('Foto dijepret! Silakan sesuaikan 4 sudut jika perlu.', 'success');
    });

    function autoDetectCorners() {
      if (!state.sourceImage) return;
      const c = state.sourceImage;
      const w = c.width;
      const h = c.height;
      const ctx = c.getContext('2d');
      const data = ctx.getImageData(0, 0, w, h).data;

      let minX = w, minY = h, maxX = 0, maxY = 0, count = 0;
      const step = 4;
      for (let y = 0; y < h; y += step) {
        for (let x = 0; x < w; x += step) {
          const idx = (y * w + x) * 4;
          const lum = 0.299 * data[idx] + 0.587 * data[idx + 1] + 0.114 * data[idx + 2];
          if (lum > 165) {
            if (x < minX) minX = x;
            if (x > maxX) maxX = x;
            if (y < minY) minY = y;
            if (y > maxY) maxY = y;
            count++;
          }
        }
      }

      if (count > 200 && (maxX - minX) > w * 0.2 && (maxY - minY) > h * 0.2) {
        state.corners = [
          { x: Math.max(0.02, minX / w), y: Math.max(0.02, minY / h) },
          { x: Math.min(0.98, maxX / w), y: Math.max(0.02, minY / h) },
          { x: Math.min(0.98, maxX / w), y: Math.min(0.98, maxY / h) },
          { x: Math.max(0.02, minX / w), y: Math.min(0.98, maxY / h) }
        ];
      } else {
        state.corners = [
          { x: 0.08, y: 0.08 },
          { x: 0.92, y: 0.08 },
          { x: 0.92, y: 0.92 },
          { x: 0.08, y: 0.92 }
        ];
      }
    }

    function drawCropCanvas() {
      const canvas = document.getElementById('crop-canvas');
      if (!state.sourceImage) return;
      const src = state.sourceImage;
      const displayW = 460;
      const displayH = Math.round((src.height / src.width) * displayW);
      canvas.width = displayW;
      canvas.height = displayH;

      const ctx = canvas.getContext('2d');
      ctx.drawImage(src, 0, 0, displayW, displayH);

      const pts = state.corners.map(p => ({ x: p.x * displayW, y: p.y * displayH }));
      ctx.save();
      ctx.fillStyle = 'rgba(2, 6, 23, 0.55)';
      ctx.beginPath();
      ctx.rect(0, 0, displayW, displayH);
      ctx.moveTo(pts[0].x, pts[0].y);
      ctx.lineTo(pts[3].x, pts[3].y);
      ctx.lineTo(pts[2].x, pts[2].y);
      ctx.lineTo(pts[1].x, pts[1].y);
      ctx.closePath();
      ctx.fill('evenodd');
      ctx.restore();

      ctx.strokeStyle = '#38bdf8';
      ctx.lineWidth = 2.5;
      ctx.beginPath();
      ctx.moveTo(pts[0].x, pts[0].y);
      pts.slice(1).forEach(p => ctx.lineTo(p.x, p.y));
      ctx.closePath();
      ctx.stroke();

      pts.forEach((p, idx) => {
        ctx.fillStyle = state.draggingCorner === idx ? '#34d399' : '#0ea5e9';
        ctx.strokeStyle = '#ffffff';
        ctx.lineWidth = 2.5;
        ctx.beginPath();
        ctx.arc(p.x, p.y, 9, 0, Math.PI * 2);
        ctx.fill();
        ctx.stroke();
      });
    }

    function getCanvasNormPos(e, canvas) {
      const rect = canvas.getBoundingClientRect();
      const clientX = e.touches ? e.touches[0].clientX : e.clientX;
      const clientY = e.touches ? e.touches[0].clientY : e.clientY;
      return {
        x: Math.min(1, Math.max(0, (clientX - rect.left) / rect.width)),
        y: Math.min(1, Math.max(0, (clientY - rect.top) / rect.height))
      };
    }

    const cropCanvas = document.getElementById('crop-canvas');
    function handlePointerDown(e) {
      const pos = getCanvasNormPos(e, cropCanvas);
      let bestIdx = -1;
      let bestDist = 0.08;
      state.corners.forEach((c, idx) => {
        const d = Math.hypot(c.x - pos.x, c.y - pos.y);
        if (d < bestDist) {
          bestDist = d;
          bestIdx = idx;
        }
      });
      state.draggingCorner = bestIdx;
      drawCropCanvas();
    }

    function handlePointerMove(e) {
      if (state.draggingCorner === -1) return;
      e.preventDefault();
      const pos = getCanvasNormPos(e, cropCanvas);
      state.corners[state.draggingCorner] = pos;
      drawCropCanvas();
    }

    function handlePointerUp() {
      if (state.draggingCorner !== -1) {
        state.draggingCorner = -1;
        drawCropCanvas();
        applyWarpAndRenderOutput();
      }
    }

    cropCanvas.addEventListener('mousedown', handlePointerDown);
    window.addEventListener('mousemove', handlePointerMove);
    window.addEventListener('mouseup', handlePointerUp);
    cropCanvas.addEventListener('touchstart', handlePointerDown, { passive: false });
    window.addEventListener('touchmove', handlePointerMove, { passive: false });
    window.addEventListener('touchend', handlePointerUp);

    document.getElementById('btn-auto-crop').addEventListener('click', () => {
      autoDetectCorners();
      drawCropCanvas();
      applyWarpAndRenderOutput();
      showToast('Auto-crop diterapkan.', 'info');
    });

    document.getElementById('btn-reset-crop').addEventListener('click', () => {
      state.corners = [
        { x: 0.03, y: 0.03 },
        { x: 0.97, y: 0.03 },
        { x: 0.97, y: 0.97 },
        { x: 0.03, y: 0.97 }
      ];
      drawCropCanvas();
      applyWarpAndRenderOutput();
    });

    document.getElementById('btn-apply-scan').addEventListener('click', () => {
      applyWarpAndRenderOutput();
      showToast('Crop & filter penajam berhasil diterapkan.', 'success');
    });

    let warpedBufferCanvas = null;

    function warpQuadToRect(srcCanvas, cornersNorm, outW, outH) {
      const srcCtx = srcCanvas.getContext('2d');
      const sw = srcCanvas.width;
      const sh = srcCanvas.height;
      const srcData = srcCtx.getImageData(0, 0, sw, sh).data;

      const dstCanvas = document.createElement('canvas');
      dstCanvas.width = outW;
      dstCanvas.height = outH;
      const dstCtx = dstCanvas.getContext('2d');
      const dstImg = dstCtx.createImageData(outW, outH);
      const dst = dstImg.data;

      const p0 = { x: cornersNorm[0].x * sw, y: cornersNorm[0].y * sh };
      const p1 = { x: cornersNorm[1].x * sw, y: cornersNorm[1].y * sh };
      const p2 = { x: cornersNorm[2].x * sw, y: cornersNorm[2].y * sh };
      const p3 = { x: cornersNorm[3].x * sw, y: cornersNorm[3].y * sh };

      for (let y = 0; y < outH; y++) {
        const v = y / (outH - 1);
        for (let x = 0; x < outW; x++) {
          const u = x / (outW - 1);
          const sx = (1 - u) * (1 - v) * p0.x + u * (1 - v) * p1.x + u * v * p2.x + (1 - u) * v * p3.x;
          const sy = (1 - u) * (1 - v) * p0.y + u * (1 - v) * p1.y + u * v * p2.y + (1 - u) * v * p3.y;

          const ix = Math.min(sw - 1, Math.max(0, Math.round(sx)));
          const iy = Math.min(sh - 1, Math.max(0, Math.round(sy)));
          const sIdx = (iy * sw + ix) * 4;
          const dIdx = (y * outW + x) * 4;

          dst[dIdx] = srcData[sIdx];
          dst[dIdx + 1] = srcData[sIdx + 1];
          dst[dIdx + 2] = srcData[sIdx + 2];
          dst[dIdx + 3] = 255;
        }
      }
      dstCtx.putImageData(dstImg, 0, 0);
      return dstCanvas;
    }

    function applyDocumentFilters(canvas) {
      const w = canvas.width;
      const h = canvas.height;
      const ctx = canvas.getContext('2d');
      const imgData = ctx.getImageData(0, 0, w, h);
      const d = imgData.data;

      const contrastFactor = 1 + (state.contrast / 35);

      if (state.filterMode !== 'original') {
        for (let i = 0; i < d.length; i += 4) {
          let r = d[i], g = d[i + 1], b = d[i + 2];

          if (state.filterMode === 'bw') {
            let lum = 0.299 * r + 0.587 * g + 0.114 * b;
            lum = (lum - 128) * (contrastFactor * 1.35) + 145;
            lum = lum > 155 ? 255 : Math.max(0, Math.min(255, lum));
            r = g = b = lum;
          } else if (state.filterMode === 'magic') {
            r = (r - 128) * contrastFactor + 142;
            g = (g - 128) * contrastFactor + 142;
            b = (b - 128) * contrastFactor + 142;
            const lum = 0.299 * r + 0.587 * g + 0.114 * b;
            if (lum > 188) {
              r = Math.min(255, r + 35);
              g = Math.min(255, g + 35);
              b = Math.min(255, b + 35);
            }
          }
          d[i] = Math.max(0, Math.min(255, r));
          d[i + 1] = Math.max(0, Math.min(255, g));
          d[i + 2] = Math.max(0, Math.min(255, b));
        }
      }

      const amount = state.sharpness / 100;
      if (amount > 0.05 && state.filterMode !== 'original') {
        const copy = new Uint8ClampedArray(d);
        const k = amount * 0.9;
        for (let y = 1; y < h - 1; y++) {
          for (let x = 1; x < w - 1; x++) {
            const idx = (y * w + x) * 4;
            for (let c = 0; c < 3; c++) {
              const center = copy[idx + c] * (1 + 4 * k);
              const neighbors = (
                copy[idx - 4 + c] +
                copy[idx + 4 + c] +
                copy[idx - w * 4 + c] +
                copy[idx + w * 4 + c]
              ) * k;
              d[idx + c] = Math.max(0, Math.min(255, center - neighbors));
            }
          }
        }
      }

      ctx.putImageData(imgData, 0, 0);
      return canvas;
    }

    function applyWarpAndRenderOutput() {
      if (!state.sourceImage) return;
      warpedBufferCanvas = warpQuadToRect(state.sourceImage, state.corners, 720, 960);
      state.lastScanTimestamp = formatWIB(new Date());
      renderOutputPreview();
    }

    function renderOutputPreview() {
      const outCanvas = document.getElementById('output-canvas');
      const pageW = 840;
      const pageH = 1188;
      outCanvas.width = pageW;
      outCanvas.height = pageH;

      const ctx = outCanvas.getContext('2d');
      ctx.fillStyle = '#ffffff';
      ctx.fillRect(0, 0, pageW, pageH);

      if (warpedBufferCanvas) {
        const filtered = document.createElement('canvas');
        filtered.width = warpedBufferCanvas.width;
        filtered.height = warpedBufferCanvas.height;
        filtered.getContext('2d').drawImage(warpedBufferCanvas, 0, 0);
        applyDocumentFilters(filtered);

        const marginSide = 36;
        const marginTop = 36;
        const marginBottom = 76;
        const drawW = pageW - marginSide * 2;
        const drawH = pageH - marginTop - marginBottom;

        ctx.drawImage(filtered, marginSide, marginTop, drawW, drawH);

        ctx.strokeStyle = '#cbd5e1';
        ctx.lineWidth = 1.5;
        ctx.beginPath();
        ctx.moveTo(marginSide, pageH - marginBottom + 14);
        ctx.lineTo(pageW - marginSide, pageH - marginBottom + 14);
        ctx.stroke();
      }

      const activeRow = state.rows[state.activeRowIndex];
      const docName = activeRow ? activeRow.name : 'dokumen_scan';
      const ts = state.lastScanTimestamp || formatWIB(new Date());

      ctx.fillStyle = '#475569';
      ctx.font = '500 18px "JetBrains Mono", monospace';
      ctx.textAlign = 'left';
      ctx.fillText(`Di-scan: ${ts}`, 36, pageH - 30);

      ctx.fillStyle = '#0f172a';
      ctx.font = '600 18px "Inter", sans-serif';
      ctx.textAlign = 'right';
      ctx.fillText(docName, pageW - 36, pageH - 30);
    }

    document.querySelectorAll('.filter-btn').forEach(btn => {
      btn.addEventListener('click', () => {
        state.filterMode = btn.dataset.filter;
        document.querySelectorAll('.filter-btn').forEach(b => {
          b.className = b === btn
            ? 'filter-btn px-2 py-1.5 rounded-lg text-xs font-medium bg-sky-600 text-white border border-sky-500 transition'
            : 'filter-btn px-2 py-1.5 rounded-lg text-xs font-medium bg-slate-800 text-slate-300 border border-slate-700 hover:bg-slate-700 transition';
        });
        renderOutputPreview();
      });
    });

    document.getElementById('slider-sharp').addEventListener('input', (e) => {
      state.sharpness = Number(e.target.value);
      document.getElementById('sharp-val').textContent = `${state.sharpness}%`;
      renderOutputPreview();
    });

    document.getElementById('slider-contrast').addEventListener('input', (e) => {
      state.contrast = Number(e.target.value);
      document.getElementById('contrast-val').textContent = `${state.contrast}%`;
      renderOutputPreview();
    });

    document.getElementById('btn-save-final').addEventListener('click', () => {
      const activeRow = state.rows[state.activeRowIndex];
      if (!activeRow) return;

      const ts = formatWIB(new Date());
      state.lastScanTimestamp = ts;
      renderOutputPreview();

      const outCanvas = document.getElementById('output-canvas');
      const dataUrl = outCanvas.toDataURL('image/png');
      const a = document.createElement('a');
      a.href = dataUrl;
      a.download = `${activeRow.name}.png`;
      a.click();

      activeRow.status = 'Selesai';
      activeRow.timestamp = ts;

      const nextPending = state.rows.findIndex((r, i) => i > state.activeRowIndex && r.status !== 'Selesai');
      if (nextPending !== -1) {
        state.activeRowIndex = nextPending;
      } else {
        const anyPending = state.rows.findIndex(r => r.status !== 'Selesai');
        if (anyPending !== -1) state.activeRowIndex = anyPending;
      }

      renderSpreadsheet();
      renderOutputPreview();
      showToast(`Tersimpan sebagai "${activeRow.name}.png"`, 'success');
    });

    (function initApp() {
      renderSpreadsheet();
      loadDemoDocument();
      const params = new URLSearchParams(window.location.search);
      if (params.get('mode') === 'hp') {
        setRole('hp');
        const code = params.get('code');
        if (code && /^\d{6}$/.test(code)) {
          document.getElementById('hp-code-input').value = code;
          setTimeout(() => connectHpWithCode(code), 300);
        }
      } else {
        startLaptopPeerSession();
      }
    })();
  </script>
</body>
</html>
