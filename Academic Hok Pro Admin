```html
<!DOCTYPE html>
<html lang="pt-BR" class="dark">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>HoK Academy Pro — 2026 Meta Edition</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Cinzel:wght@600;700;900&family=Inter:wght@300;400;500;600;700;800&display=swap" rel="stylesheet" />
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css" />
  <script>
    try {
      tailwind.config = {
        darkMode: 'class',
        theme: {
          extend: {
            fontFamily: {
              sans: ['Inter', 'sans-serif'],
              display: ['Cinzel', 'serif'],
            },
            colors: {
              obsidian: '#07090f',
              gold: {
                300: '#fde68a',
                400: '#f5d061',
                500: '#d4af37',
                600: '#aa8520',
              },
              cyan: {
                300: '#67e8f9',
                400: '#22d3ee',
                500: '#06b6d4',
              }
            }
          }
        }
      };
    } catch (e) {
      console.warn('Tailwind config fallback:', e);
    }
  </script>
  <style>
    :root {
      --bg-overlay: rgba(7, 9, 15, 0.72);
      --panel-opacity: 0.72;
      --card-opacity: 0.78;
      --bg-blur: 4px;
    }

    * {
      box-sizing: border-box;
    }

    body {
      margin: 0;
      background-color: #07090f;
      color: #e2e8f0;
      font-family: 'Inter', sans-serif;
      overflow-x: hidden;
      min-height: 100vh;
    }

    #wallpaper-layer {
      position: fixed;
      inset: 0;
      z-index: -2;
      background-size: cover;
      background-position: center top;
      background-repeat: no-repeat;
      transition: background-image 0.3s ease, background-position 0.3s ease;
    }

    #wallpaper-scrim {
      position: fixed;
      inset: 0;
      z-index: -1;
      background:
        radial-gradient(circle at 12% 10%, rgba(34, 211, 238, 0.08), transparent 45%),
        radial-gradient(circle at 88% 15%, rgba(212, 175, 55, 0.08), transparent 45%),
        var(--bg-overlay);
      transition: background 0.25s ease;
    }

    .hok-panel {
      background: rgba(13, 19, 32, var(--panel-opacity));
      backdrop-filter: blur(var(--bg-blur));
      -webkit-backdrop-filter: blur(var(--bg-blur));
      border: 1px solid rgba(212, 175, 55, 0.28);
      box-shadow: 0 10px 30px rgba(0, 0, 0, 0.42);
      transition: background 0.2s ease, border-color 0.2s ease;
    }

    .hok-card {
      background: linear-gradient(
        155deg,
        rgba(20, 28, 46, var(--card-opacity)),
        rgba(10, 14, 24, calc(var(--card-opacity) + 0.04))
      );
      backdrop-filter: blur(var(--bg-blur));
      -webkit-backdrop-filter: blur(var(--bg-blur));
      border: 1px solid rgba(212, 175, 55, 0.22);
      transition: transform 0.2s ease, border-color 0.2s ease, box-shadow 0.2s ease;
    }

    .hok-card:hover {
      transform: translateY(-2px);
      border-color: rgba(245, 208, 97, 0.65);
      box-shadow: 0 12px 24px -6px rgba(212, 175, 55, 0.18);
    }

    .gold-title {
      background: linear-gradient(135deg, #fff3b0 0%, #f5d061 50%, #b4891c 100%);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
    }

    .nav-tab-active {
      background: linear-gradient(135deg, rgba(212, 175, 55, 0.28), rgba(6, 182, 212, 0.22));
      border-color: #f5d061 !important;
      color: #fff3b0 !important;
      box-shadow: 0 0 16px rgba(212, 175, 55, 0.22);
    }

    body.inspect-wallpaper #main-app-shell,
    body.inspect-wallpaper #study-claim-bar {
      opacity: 0;
      pointer-events: none;
      transform: scale(0.985);
      transition: opacity 0.25s ease, transform 0.25s ease;
    }

    body.inspect-wallpaper #wallpaper-scrim {
      background: transparent !important;
    }

    #main-app-shell {
      transition: opacity 0.25s ease, transform 0.25s ease;
    }

    @keyframes floatBob {
      0%, 100% { transform: translateY(0px); }
      50% { transform: translateY(-6px); }
    }

    @keyframes bubbleFloat {
      0% { transform: translateY(16px) scale(0.6); opacity: 0; }
      50% { opacity: 0.95; }
      100% { transform: translateY(-50px) scale(1.2); opacity: 0; }
    }

    @keyframes waterFall {
      0% { transform: translateY(-22px); opacity: 0; }
      50% { opacity: 1; }
      100% { transform: translateY(38px); opacity: 0; }
    }

    .koala-float { animation: floatBob 3s ease-in-out infinite; }
    .soap-anim { animation: bubbleFloat 1.5s ease-out infinite; }
    .water-anim { animation: waterFall 0.85s linear infinite; }

    .no-scrollbar::-webkit-scrollbar { display: none; }
    .no-scrollbar { -ms-overflow-style: none; scrollbar-width: none; }

    ::-webkit-scrollbar { width: 6px; height: 6px; }
    ::-webkit-scrollbar-track { background: #07090f; }
    ::-webkit-scrollbar-thumb { background: #263248; border-radius: 9999px; }
    ::-webkit-scrollbar-thumb:hover { background: #d4af37; }
  </style>
</head>
<body class="flex flex-col selection:bg-gold-500 selection:text-obsidian">
  <!-- Background Wallpaper & Scrim -->
  <div id="wallpaper-layer"></div>
  <div id="wallpaper-scrim"></div>

  <!-- Non-blocking Runtime Recovery Banner -->
  <div id="runtime-error-banner" class="hidden fixed bottom-20 left-1/2 -translate-x-1/2 z-50 w-[94%] max-w-2xl hok-panel border border-rose-500/60 rounded-2xl px-4 py-2.5 text-xs text-rose-100 shadow-2xl flex items-center justify-between gap-3">
    <div class="flex items-center gap-2 truncate">
      <i class="fa-solid fa-triangle-exclamation text-rose-400 shrink-0"></i>
      <span id="runtime-error-text" class="truncate">Aviso de recuperação ativa.</span>
    </div>
    <button type="button" onclick="dismissRuntimeError()" class="px-2.5 py-1 rounded-lg bg-rose-500/20 hover:bg-rose-500/30 text-rose-200 font-bold shrink-0">
      OK
    </button>
  </div>

  <!-- Quick Clean Wallpaper Inspection Toggle -->
  <button
    id="quick-wallpaper-btn"
    type="button"
    onclick="toggleWallpaperInspection()"
    class="fixed bottom-4 right-4 z-50 px-3.5 py-2.5 rounded-2xl bg-slate-900/90 hover:bg-gold-500/20 border border-gold-400/60 text-gold-300 text-xs font-bold shadow-2xl backdrop-blur-md flex items-center gap-2 transition active:scale-95"
    title="Alternar visualização limpa do papel de parede"
  >
    <i id="quick-wallpaper-icon" class="fa-solid fa-eye"></i>
    <span id="quick-wallpaper-label">Ver Papel de Parede</span>
  </button>

  <!-- Main Shell -->
  <div id="main-app-shell" class="flex-1 flex flex-col">
    <!-- Sticky Top Header -->
    <header class="sticky top-0 z-40 hok-panel border-b border-gold-500/30 px-3 sm:px-6 py-2.5">
      <div class="max-w-7xl mx-auto flex flex-wrap items-center justify-between gap-2.5">
        <!-- Left: Persistent Back Button + Brand -->
        <div class="flex items-center gap-2 sm:gap-3">
          <button
            id="top-back-btn"
            type="button"
            onclick="navigateBackSafely()"
            class="flex items-center gap-1.5 px-3 py-2 rounded-xl bg-slate-800/95 hover:bg-gold-500/20 border border-slate-600 hover:border-gold-400 text-slate-100 hover:text-gold-300 text-xs sm:text-sm font-bold transition active:scale-95"
            title="Voltar sem sair do site"
          >
            <i class="fa-solid fa-arrow-left"></i>
            <span>Voltar</span>
          </button>

          <div onclick="selectTab('inicio')" class="cursor-pointer flex items-center gap-2.5">
            <div class="w-9 h-9 rounded-xl bg-gradient-to-br from-gold-400 to-amber-700 flex items-center justify-center font-display font-black text-obsidian text-base shadow-lg">
              HK
            </div>
            <div>
              <h1 class="font-display font-bold text-sm sm:text-base tracking-wide gold-title leading-tight">
                HoK ACADEMY PRO
              </h1>
              <p class="text-[10px] sm:text-xs text-cyan-300 font-medium">
                2026 Meta Edition • BR &amp; KPL
              </p>
            </div>
          </div>
        </div>

        <!-- Center: Level & Daily Resettable XP Progress -->
        <div class="order-3 lg:order-2 w-full lg:w-auto flex-1 max-w-md mx-auto">
          <div class="bg-slate-950/85 border border-gold-500/25 rounded-xl px-3 py-1.5">
            <div class="flex items-center justify-between text-xs mb-1">
              <span class="font-bold text-gold-400 flex items-center gap-1.5">
                <i class="fa-solid fa-crown text-amber-400"></i>
                Nível <span id="hud-level">1</span>
                <span id="hud-tier-badge" class="text-[10px] px-1.5 py-0.5 rounded bg-cyan-500/20 text-cyan-300 border border-cyan-500/30">
                  Bronze Tático
                </span>
              </span>
              <span class="font-mono text-[11px] text-slate-200">
                <span id="hud-xp">0</span> / <span id="hud-xp-cap">100</span> XP
              </span>
            </div>
            <div class="w-full h-2 bg-slate-800 rounded-full overflow-hidden">
              <div id="hud-xp-fill" class="h-full bg-gradient-to-r from-cyan-400 via-gold-400 to-amber-500 transition-all duration-300" style="width: 0%;"></div>
            </div>
            <div class="flex items-center justify-between text-[10px] text-slate-400 mt-1">
              <span>XP Acumulado: <strong id="hud-total-xp" class="text-slate-200">0</strong></span>
              <span>Reset Diário: <strong id="hud-daily-countdown" class="text-cyan-300">--:--:--</strong></span>
            </div>
          </div>
        </div>

        <!-- Right: Audio Quick Button, Locked/Unlocked Pet Button, Salvos -->
        <div class="order-2 lg:order-3 flex items-center gap-1.5 sm:gap-2">
          <button
            type="button"
            onclick="selectTab('musica')"
            class="p-2 sm:px-3 sm:py-2 rounded-xl bg-cyan-500/15 hover:bg-cyan-500/25 border border-cyan-400/40 text-cyan-200 text-xs font-bold flex items-center gap-1.5 transition"
            title="Abrir player de música"
          >
            <i class="fa-solid fa-music"></i>
            <span class="hidden sm:inline">Música</span>
          </button>

          <button
            id="hud-pet-button"
            type="button"
            onclick="onPetButtonClick()"
            class="p-2 sm:px-3 sm:py-2 rounded-xl bg-amber-500/15 hover:bg-amber-500/25 border border-gold-400/50 text-gold-300 text-xs font-bold flex items-center gap-1.5 transition"
            title="Companheiro — Desbloqueia no Nível 20"
          >
            <span id="hud-pet-emoji" class="text-sm">🔒</span>
            <span id="hud-pet-text" class="hidden sm:inline">Pet Nv.20</span>
          </button>

          <button
            type="button"
            onclick="openSavedNotesModal()"
            class="p-2 sm:px-3 sm:py-2 rounded-xl bg-purple-500/15 hover:bg-purple-500/25 border border-purple-400/40 text-purple-200 text-xs font-bold flex items-center gap-1.5 transition"
            title="Ver anotações salvas"
          >
            <i class="fa-solid fa-bookmark text-purple-300"></i>
            <span>Salvos</span>
            <span id="hud-saved-badge" class="px-1.5 py-0.2 rounded-full bg-purple-500/30 text-[10px]">0</span>
          </button>
        </div>
      </div>

      <!-- 10 Tabs Navigation Strip -->
      <nav aria-label="10 Abas do Site" class="max-w-7xl mx-auto mt-2.5 pt-2 border-t border-slate-800/80 overflow-x-auto no-scrollbar">
        <div id="tabs-bar" class="flex items-center gap-1.5 min-w-max pb-1"></div>
      </nav>
    </header>

    <!-- Background Audio Status Bar -->
    <div id="background-audio-bar" class="hidden bg-slate-950/95 border-b border-cyan-500/30 px-4 py-1.5 text-xs">
      <div class="max-w-7xl mx-auto flex flex-wrap items-center justify-between gap-2">
        <div class="flex items-center gap-2 truncate max-w-md">
          <i class="fa-solid fa-music text-cyan-400"></i>
          <span class="text-slate-400">Tocando:</span>
          <span id="mini-audio-track" class="font-bold text-white truncate">Nenhuma faixa</span>
          <span id="mini-audio-bg-timer" class="px-2 py-0.5 rounded bg-emerald-500/20 text-emerald-300 border border-emerald-500/30 text-[10px] font-mono">
            2º Plano: 10:00
          </span>
        </div>
        <div class="flex items-center gap-2.5">
          <button type="button" onclick="prevAudioTrack()" class="p-1 text-slate-300 hover:text-gold-400"><i class="fa-solid fa-backward-step"></i></button>
          <button type="button" onclick="toggleAudioPlayback()" id="mini-audio-play-btn" class="w-7 h-7 rounded-full bg-gold-500 text-obsidian flex items-center justify-center font-bold">
            <i class="fa-solid fa-play"></i>
          </button>
          <button type="button" onclick="nextAudioTrack()" class="p-1 text-slate-300 hover:text-gold-400"><i class="fa-solid fa-forward-step"></i></button>
          <button type="button" onclick="selectTab('musica')" class="text-cyan-300 hover:underline font-semibold ml-1">Player</button>
        </div>
      </div>
    </div>

    <!-- Main Tab View Container -->
    <main id="active-tab-container" class="flex-1 max-w-7xl w-full mx-auto px-3 sm:px-6 py-5 pb-24"></main>
  </div>

  <!-- Daily +50 XP Study Claim Bar (Appears at 5+ reads/interactions in a tab) -->
  <div id="study-claim-bar" class="hidden fixed bottom-4 left-1/2 -translate-x-1/2 z-40 w-[94%] max-w-xl hok-panel border-2 border-gold-400 rounded-2xl p-3.5 shadow-2xl">
    <div class="flex items-center justify-between gap-3">
      <div class="flex items-center gap-3">
        <div class="w-10 h-10 rounded-xl bg-gold-500/20 border border-gold-400 flex items-center justify-center text-gold-300 text-lg shrink-0">
          <i class="fa-solid fa-graduation-cap"></i>
        </div>
        <div>
          <p class="text-xs sm:text-sm font-bold text-white">5+ Itens Estudados Nesta Aba!</p>
          <p class="text-[11px] text-slate-300">
            Interações hoje: <span id="study-interactions-count" class="text-cyan-300 font-bold">5</span>. Confirme para resgatar seu XP diário.
          </p>
        </div>
      </div>
      <button
        type="button"
        onclick="claimDailyStudyXP()"
        class="px-4 py-2.5 rounded-xl bg-gradient-to-r from-gold-400 to-amber-500 hover:from-gold-300 hover:to-amber-400 text-obsidian font-extrabold text-xs sm:text-sm whitespace-nowrap shadow-lg transition active:scale-95"
      >
        Confirmar Estudo (+50 XP)
      </button>
    </div>
  </div>

  <!-- Center Modal -->
  <div id="center-modal" class="hidden fixed inset-0 z-50 bg-black/80 backdrop-blur-md flex items-center justify-center p-3 sm:p-6 overflow-y-auto">
    <div class="hok-panel border border-gold-500/40 rounded-2xl w-full max-w-3xl max-h-[90vh] flex flex-col overflow-hidden shadow-2xl my-auto">
      <div class="flex items-center justify-between px-4 sm:px-6 py-3.5 border-b border-slate-700/80 bg-slate-900/90">
        <button
          type="button"
          onclick="closeCenterModal()"
          class="flex items-center gap-1.5 px-3 py-1.5 rounded-lg bg-slate-800 hover:bg-gold-500/20 border border-slate-600 hover:border-gold-400 text-xs font-bold text-slate-100 hover:text-gold-300 transition"
        >
          <i class="fa-solid fa-arrow-left"></i> Voltar
        </button>
        <h3 id="center-modal-title" class="font-display font-bold text-sm sm:text-lg gold-title truncate px-2">Detalhes</h3>
        <button
          type="button"
          onclick="closeCenterModal()"
          class="w-8 h-8 rounded-lg bg-slate-800 hover:bg-rose-500/20 text-slate-300 hover:text-rose-300 flex items-center justify-center transition"
          aria-label="Fechar janela"
        >
          <i class="fa-solid fa-xmark"></i>
        </button>
      </div>
      <div id="center-modal-body" class="p-4 sm:p-6 overflow-y-auto space-y-4 text-xs sm:text-sm text-slate-200"></div>
    </div>
  </div>

  <!-- Coala Gamer Guide Modal -->
  <div id="koala-modal" class="hidden fixed inset-0 z-50 bg-black/70 backdrop-blur-xs flex items-center justify-center p-4">
    <div class="hok-panel border-2 border-cyan-400/70 rounded-3xl p-5 sm:p-6 max-w-lg w-full shadow-2xl space-y-4">
      <div class="flex items-center justify-between bg-cyan-950/60 border border-cyan-400/40 rounded-2xl px-3.5 py-2 text-xs text-cyan-200">
        <span class="font-semibold flex items-center gap-2">
          <i class="fa-solid fa-hand-point-up text-gold-400 text-base animate-bounce"></i>
          <span>Apontando para <strong>3. Rotas</strong>: rotação, farm, callouts e foco em TF!</span>
        </span>
        <button type="button" onclick="jumpToRotasFromKoala()" class="px-2.5 py-1 rounded-lg bg-cyan-500/25 hover:bg-cyan-500/40 border border-cyan-300/40 text-cyan-100 font-bold whitespace-nowrap">
          Ir p/ Rotas
        </button>
      </div>

      <div class="flex flex-col sm:flex-row items-center sm:items-start gap-4">
        <div class="w-28 h-28 shrink-0 koala-float">
          <svg viewBox="0 0 150 150" class="w-full h-full drop-shadow-xl">
            <circle cx="34" cy="52" r="23" fill="#64748b" stroke="#1e293b" stroke-width="3" />
            <circle cx="34" cy="52" r="13" fill="#cbd5e1" />
            <circle cx="116" cy="52" r="23" fill="#64748b" stroke="#1e293b" stroke-width="3" />
            <circle cx="116" cy="52" r="13" fill="#cbd5e1" />
            <ellipse cx="75" cy="70" rx="42" ry="36" fill="#94a3b8" stroke="#1e293b" stroke-width="3" />
            <path d="M 30 62 C 30 20, 120 20, 120 62" fill="none" stroke="#22d3ee" stroke-width="7" stroke-linecap="round" />
            <rect x="21" y="50" width="13" height="25" rx="5" fill="#0f172a" stroke="#22d3ee" stroke-width="2.5" />
            <rect x="116" y="50" width="13" height="25" rx="5" fill="#0f172a" stroke="#22d3ee" stroke-width="2.5" />
            <path d="M 28 73 Q 40 89 57 86" fill="none" stroke="#22d3ee" stroke-width="2.5" stroke-linecap="round" />
            <circle cx="59" cy="86" r="3.5" fill="#f5d061" />
            <circle cx="58" cy="64" r="6" fill="#0f172a" />
            <circle cx="60" cy="62" r="2" fill="#ffffff" />
            <circle cx="92" cy="64" r="6" fill="#0f172a" />
            <circle cx="94" cy="62" r="2" fill="#ffffff" />
            <ellipse cx="75" cy="75" rx="8.5" ry="11" fill="#1e293b" />
            <path d="M 67 89 Q 75 96 83 89" fill="none" stroke="#1e293b" stroke-width="2.5" stroke-linecap="round" />
            <path d="M 48 104 Q 75 98 102 104 L 110 140 L 40 140 Z" fill="#64748b" stroke="#1e293b" stroke-width="2.5" />
            <rect x="57" y="109" width="36" height="24" rx="6" fill="#0f172a" />
            <text x="75" y="125" text-anchor="middle" fill="#f5d061" font-size="11" font-weight="bold" font-family="Inter, sans-serif">PRO</text>
          </svg>
        </div>

        <div class="flex-1 text-center sm:text-left">
          <div class="flex flex-wrap items-center justify-center sm:justify-between gap-2 mb-1">
            <span class="text-xs font-extrabold uppercase tracking-wider text-cyan-300">
              Coala Gamer • Guia <span id="koala-step-counter">1</span>/6
            </span>
            <div class="flex items-center gap-1.5">
              <button type="button" onclick="speakKoalaCurrent()" class="px-2.5 py-1 rounded-lg bg-gold-500/20 hover:bg-gold-500/30 border border-gold-400/50 text-gold-200 text-xs font-bold flex items-center gap-1">
                <i class="fa-solid fa-volume-high"></i> Ouvir
              </button>
              <button type="button" onclick="toggleKoalaVoiceMode()" id="koala-voice-toggle" class="px-2.5 py-1 rounded-lg bg-slate-800 hover:bg-slate-700 border border-slate-600 text-slate-200 text-xs font-semibold">
                Voz: Ligada
              </button>
            </div>
          </div>
          <h4 id="koala-step-heading" class="font-display font-bold text-base sm:text-lg text-gold-300 mb-1"></h4>
          <p id="koala-step-body" class="text-xs sm:text-sm text-slate-200 leading-relaxed"></p>
        </div>
      </div>

      <div class="pt-3 border-t border-slate-700/80 flex items-center justify-between gap-2">
        <button type="button" onclick="skipKoalaTutorial()" class="px-3.5 py-2 rounded-xl bg-slate-800 hover:bg-slate-700 text-slate-300 text-xs font-bold transition">
          Pular Tutorial
        </button>
        <div class="flex items-center gap-2">
          <button type="button" onclick="prevKoalaGuideStep()" class="px-3 py-2 rounded-xl bg-slate-800 hover:bg-slate-700 text-slate-200 text-xs font-bold transition">
            Anterior
          </button>
          <button type="button" onclick="nextKoalaGuideStep()" id="koala-next-step-btn" class="px-4 py-2 rounded-xl bg-gradient-to-r from-cyan-500 to-blue-600 hover:from-cyan-400 hover:to-blue-500 text-white text-xs font-extrabold shadow-lg transition">
            Próximo
          </button>
        </div>
      </div>
    </div>
  </div>

  <!-- Toast Banner -->
  <div id="toast-banner" class="hidden fixed top-20 right-4 z-50 hok-panel border border-cyan-400 rounded-xl px-4 py-3 text-xs sm:text-sm font-bold text-white shadow-2xl max-w-sm"></div>

  <!-- Audio Engine -->
  <audio id="audio-engine" preload="metadata"></audio>

  <script>
    // =========================================================================
    // 1. GLOBAL ERROR RESILIENCE & SAFE STORAGE
    // =========================================================================
    const STORAGE_KEY = 'hok_academy_pro_2026_resilient_v1';
    const ADMIN_HERO_PHOTOS_KEY = 'hok_admin_hero_photos_v1';
    const ADMIN_ITEM_PHOTOS_KEY = 'hok_admin_item_photos_v1';
    const PHOTO_ADMIN_PASS = 'gemini@2026';

    function surfaceRuntimeError(msg) {
      try {
        console.warn('HoK Academy Pro recovery:', msg);
        const banner = document.getElementById('runtime-error-banner');
        const textEl = document.getElementById('runtime-error-text');
        if (textEl) textEl.textContent = `Recuperação segura ativa: ${String(msg || 'erro tratado')}`;
        if (banner) banner.classList.remove('hidden');
      } catch (e) {}
    }

    function dismissRuntimeError() {
      try {
        const banner = document.getElementById('runtime-error-banner');
        if (banner) banner.classList.add('hidden');
      } catch (e) {}
    }

    window.addEventListener('error', (event) => {
      surfaceRuntimeError(event && event.message ? event.message : 'erro de script');
    });

    window.addEventListener('unhandledrejection', (event) => {
      const reason = event && event.reason ? (event.reason.message || String(event.reason)) : 'promessa rejeitada';
      surfaceRuntimeError(reason);
    });

    const DEFAULT_STATE = {
      activeTab: 'inicio',
      history: ['inicio'],
      xp: 0,
      totalXp: 0,
      level: 1,
      dayStamp: new Date().toDateString(),
      readByTab: {},
      claimedByTab: {},
      savedNotes: [],
      wallpaper: {
        desktop: '',
        mobile: '',
        overlay: 0.72,
        panel: 0.72,
        blur: 4
      },
      pet: {
        unlocked: false,
        name: '',
        level: 1,
        hp: 0,
        meat: 0,
        cleanliness: 100,
        ownedAccessories: [],
        equippedAccessory: null
      },
      koalaDismissed: false
    };

    function structuredCloneSafe(obj) {
      try {
        return JSON.parse(JSON.stringify(obj));
      } catch (err) {
        return obj;
      }
    }

    function loadState() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        if (!raw) return structuredCloneSafe(DEFAULT_STATE);
        const parsed = JSON.parse(raw);
        return {
          ...structuredCloneSafe(DEFAULT_STATE),
          ...parsed,
          wallpaper: { ...DEFAULT_STATE.wallpaper, ...(parsed.wallpaper || {}) },
          pet: { ...DEFAULT_STATE.pet, ...(parsed.pet || {}) },
          readByTab: parsed.readByTab || {},
          claimedByTab: parsed.claimedByTab || {},
          savedNotes: Array.isArray(parsed.savedNotes) ? parsed.savedNotes : [],
          history: Array.isArray(parsed.history) && parsed.history.length ? parsed.history : ['inicio']
        };
      } catch (err) {
        surfaceRuntimeError('leitura de estado local');
        return structuredCloneSafe(DEFAULT_STATE);
      }
    }

    function loadCustomPortraits() {
      try {
        const raw = localStorage.getItem(ADMIN_HERO_PHOTOS_KEY);
        return raw ? JSON.parse(raw) : {};
      } catch (err) {
        return {};
      }
    }

    function loadCustomItemPhotos() {
      try {
        const raw = localStorage.getItem(ADMIN_ITEM_PHOTOS_KEY);
        return raw ? JSON.parse(raw) : {};
      } catch (err) {
        return {};
      }
    }

    let state = loadState();
    let customPortraits = loadCustomPortraits();
    let customItemPhotos = loadCustomItemPhotos();
    let photoAdminUnlocked = false;

    let heroLaneFilter = 'Aleatórios';
    let heroSearchQuery = '';
    let tierLaneFilter = 'Rota Superior';
    let tierServerMode = 'BR'; // 'BR' | 'CN'
    let tierCompareSideBySide = false;
    let tierSearchQuery = '';
    let itemCategoryFilter = 'Aleatórios';
    let exactBuildResult = null;
    let exactBuildError = '';
    let quizMode = null; // 'aquecer' | 'prova' | null
    let aquecerQuestions = [];
    let aquecerAnswers = {};
    let aquecerResult = null;
    let provaAnswers = {};
    let provaResult = null;
    let noteSelectedLane = 'Rota Superior';
    let audioTracks = [];
    let currentTrackIndex = 0;
    let audioVolume = 0.75;
    let bgSessionRemainingSec = 600;
    let bgSessionInterval = null;
    let koalaStepIndex = 0;
    let koalaVoiceEnabled = true;
    let catalogCategoryFilter = 'Todos';
    let catalogSearchQuery = '';
    let petBathAnimActive = false;

    function saveState() {
      try {
        localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
      } catch (err) {
        surfaceRuntimeError('salvamento de progresso');
      }
      refreshHUD();
    }

    function persistHeroPhotosMap() {
      try {
        localStorage.setItem(ADMIN_HERO_PHOTOS_KEY, JSON.stringify(customPortraits));
      } catch (err) {
        surfaceRuntimeError('salvamento de foto de herói');
      }
    }

    function persistItemPhotosMap() {
      try {
        localStorage.setItem(ADMIN_ITEM_PHOTOS_KEY, JSON.stringify(customItemPhotos));
      } catch (err) {
        surfaceRuntimeError('salvamento de foto de item');
      }
    }

    // =========================================================================
    // 2. PASSWORD-PROTECTED HERO & ITEM PHOTO SYSTEM (PASSWORD: gemini@2026)
    // =========================================================================
    function checkPhotoAdminPassword(passwordInput) {
      try {
        const entered = String(passwordInput || '');
        if (entered === PHOTO_ADMIN_PASS) {
          photoAdminUnlocked = true;
          return true;
        }
        return Boolean(photoAdminUnlocked && !entered);
      } catch (err) {
        return false;
      }
    }

    function lockPhotoAdminSession() {
      try {
        photoAdminUnlocked = false;
        showToast('Sessão de edição de fotos bloqueada.');
      } catch (err) {}
    }

    function saveCustomPortrait(heroId, url, passwordInput) {
      try {
        if (!checkPhotoAdminPassword(passwordInput)) {
          showToast('Senha incorreta! Apenas quem possui a senha gemini@2026 pode alterar ou restaurar a foto do herói.', 4800);
          return false;
        }
        const cleaned = String(url || '').trim();
        if (cleaned) {
          customPortraits[heroId] = cleaned;
        } else {
          delete customPortraits[heroId];
        }
        persistHeroPhotosMap();
        showToast(cleaned ? 'Foto do herói atualizada!' : 'Foto padrão do herói restaurada.');
        renderCurrentTab();
        openHeroDetail(heroId);
        return true;
      } catch (err) {
        surfaceRuntimeError('atualização de retrato');
        return false;
      }
    }

    function handleHeroPhotoFileChange(event, heroId) {
      try {
        const passEl = document.getElementById('hero-admin-pass-input');
        const passVal = passEl ? passEl.value : '';
        if (!checkPhotoAdminPassword(passVal)) {
          showToast('Senha incorreta! Digite gemini@2026 para enviar uma nova foto do herói.', 4800);
          if (event && event.target) event.target.value = '';
          return;
        }
        const file = event && event.target && event.target.files && event.target.files[0];
        if (!file) return;
        const reader = new FileReader();
        reader.onload = () => {
          try {
            customPortraits[heroId] = String(reader.result || '');
            persistHeroPhotosMap();
            showToast('Foto enviada e salva para o herói!');
            renderCurrentTab();
            openHeroDetail(heroId);
          } catch (innerErr) {
            surfaceRuntimeError('leitura de imagem do herói');
          }
        };
        reader.onerror = () => surfaceRuntimeError('falha ao ler arquivo de imagem');
        reader.readAsDataURL(file);
      } catch (err) {
        surfaceRuntimeError('envio de foto do herói');
      }
    }

    function saveCustomItemPhoto(itemId, url, passwordInput) {
      try {
        if (!checkPhotoAdminPassword(passwordInput)) {
          showToast('Senha incorreta! Apenas quem possui a senha gemini@2026 pode alterar ou restaurar a foto do item.', 4800);
          return false;
        }
        const cleaned = String(url || '').trim();
        if (cleaned) {
          customItemPhotos[itemId] = cleaned;
        } else {
          delete customItemPhotos[itemId];
        }
        persistItemPhotosMap();
        showToast(cleaned ? 'Foto do item atualizada!' : 'Foto padrão do item restaurada.');
        renderCurrentTab();
        openItemDetail(itemId);
        return true;
      } catch (err) {
        surfaceRuntimeError('atualização de foto de item');
        return false;
      }
    }

    function handleItemPhotoFileChange(event, itemId) {
      try {
        const passEl = document.getElementById('item-admin-pass-input');
        const passVal = passEl ? passEl.value : '';
        if (!checkPhotoAdminPassword(passVal)) {
          showToast('Senha incorreta! Digite gemini@2026 para enviar uma nova foto do item.', 4800);
          if (event && event.target) event.target.value = '';
          return;
        }
        const file = event && event.target && event.target.files && event.target.files[0];
        if (!file) return;
        const reader = new FileReader();
        reader.onload = () => {
          try {
            customItemPhotos[itemId] = String(reader.result || '');
            persistItemPhotosMap();
            showToast('Foto enviada e salva para o item!');
            renderCurrentTab();
            openItemDetail(itemId);
          } catch (innerErr) {
            surfaceRuntimeError('leitura de imagem do item');
          }
        };
        reader.onerror = () => surfaceRuntimeError('falha ao ler arquivo de item');
        reader.readAsDataURL(file);
      } catch (err) {
        surfaceRuntimeError('envio de foto do item');
      }
    }

    // =========================================================================
    // 3. DATA SETS (HEROES, TIER LIST, LANES, ITEMS, BUILDS, QUIZ, CATALOG)
    // =========================================================================
    const TABS_LIST = [
      { id: 'inicio', label: '10. Início', icon: 'fa-compass' },
      { id: 'herois', label: '1. Heróis', icon: 'fa-shield-halved' },
      { id: 'tierlist', label: '2. Tier List', icon: 'fa-ranking-star' },
      { id: 'rotas', label: '3. Rotas', icon: 'fa-route' },
      { id: 'builds', label: '4. Builds', icon: 'fa-hammer' },
      { id: 'busca_build', label: '5. Pesquisa de Builds por Nome', icon: 'fa-magnifying-glass' },
      { id: 'treino', label: '6. Treino', icon: 'fa-dumbbell' },
      { id: 'anotacoes', label: '7. Anotações', icon: 'fa-pen-to-square' },
      { id: 'musica', label: '8. Música', icon: 'fa-music' },
      { id: 'papel_parede', label: '9. Papel de Parede', icon: 'fa-image' }
    ];

    const HEROES_DATA = [
      // Rota Superior (Clash Lane)
      {
        id: 'biron', name: 'Biron', cnName: '狂铁 (Kuang Tie)', route: 'Rota Superior',
        role: 'Guerreiro / Tanque de Linha de Frente',
        style: 'Lutador de alto impacto em lutas fechadas, com escudos, cura e pressão constante de rota.',
        lore: 'Engenheiro-combatente de energia intensa que avança contra linhas de frente inimigas sem recuar facilmente.',
        passive: 'Sobrecarga Elétrica: Acertar habilidades e ataques básicos acumula energia; com carga alta, habilidades ganham efeitos extras.',
        skills: [
          'Habilidade 1 — Golpe de Choque: Desfere golpe amplo causando dano físico e restaurando vida conforme alvos atingidos.',
          'Habilidade 2 — Avanço de Pulso: Avança à frente e reforça o próximo ataque básico com atordoamento.',
          'Ultimate — Campo de Força: Gera escudo pesado e causa dano contínuo em área ao redor.'
        ],
        priority: 'Maximize a Habilidade 1 primeiro para pressão e cura na rota, seguida da Habilidade 2.',
        whenPick: 'Excelente quando o time precisa de iniciador/lutador resistente para lutas de objetivo e dragões.'
      },
      {
        id: 'dharma', name: 'Dharma', cnName: '达摩 (Damo)', route: 'Rota Superior',
        role: 'Guerreiro / Iniciação Contra Parede',
        style: 'Lutador explosivo em corredores e selva, capaz de lançar ao ar e atordoar alvos contra paredes.',
        lore: 'Monge marcial disciplinado que transforma paredes e obstáculos do terreno em punições decisivas.',
        passive: 'Punhos Disciplinados: Usar habilidades reforça ataques básicos com dano extra e recuperação de vida.',
        skills: [
          'Habilidade 1 — Investida do Monge: Avança lançando inimigos ao ar ao longo do trajeto.',
          'Habilidade 2 — Rajada de Golpes: Sequência rápida de golpes que reduz defesa física do alvo.',
          'Ultimate — Chute da Verdade: Chuta o alvo para trás; colidir com parede atordoa e libera reativação.'
        ],
        priority: 'Maximize a Habilidade 2 para redução de defesa e duelo, depois a Habilidade 1.',
        whenPick: 'Muito forte em lutas na selva, rio e áreas cheias de paredes para encaixar atordoamentos múltiplos.'
      },
      {
        id: 'mayene', name: 'Mayene', cnName: '姬小满 (Ji Xiaoman)', route: 'Rota Superior',
        role: 'Guerreira / Combos & Versatilidade',
        style: 'Lutadora ágil que combina habilidades para puxar, atordoar, curar-se ou executar alvos.',
        lore: 'Praticante criativa de artes marciais que adapta sequências de golpes a cada situação.',
        passive: 'Maestria Combinada: Alternar as habilidades 1 e 2 produz efeitos táticos distintos.',
        skills: [
          'Habilidade 1 — Avanço de Garra: Investe e puxa inimigos próximos para o centro do golpe.',
          'Habilidade 2 — Passo de Nuvem: Salta sobre inimigos ou recua com mobilidade ágil.',
          'Ultimate — Fúria Desperta: Amplifica capacidades de combate, mobilidade e sequências.'
        ],
        priority: 'Maximize a habilidade principal do confronto e treine precisão na ordem dos combos.',
        whenPick: 'Ótima em duelos e lutas médias onde controle de grupo e mobilidade fazem a diferença.'
      },
      {
        id: 'guan_yu', name: 'Guan Yu', cnName: '关羽 (Guan Yu)', route: 'Rota Superior',
        role: 'Guerreiro / Engajamento em Velocidade',
        style: 'Guerreiro montado que acumula carga ao correr para empurrar, atordoar e quebrar formações.',
        lore: 'General lendário de postura imponente que domina o mapa com velocidade e impacto.',
        passive: 'Postura de Carga: Mover-se gera carga; com carga completa, ataques ganham avanço e controle.',
        skills: [
          'Habilidade 1 — Corte do Dragão: Golpe amplo de alto dano físico, reforçado quando em carga.',
          'Habilidade 2 — Cavalgar Livre: Avança removendo controles negativos e empurrando inimigos.',
          'Ultimate — Chamado da Cavalaria: Intensifica cargas e pressão em lutas coordenadas.'
        ],
        priority: 'Maximize a Habilidade 1 para dano e limpeza de onda, seguida da Habilidade 2.',
        whenPick: 'Forte quando você mantém movimento constante, controla visão e flanca lutas.'
      },
      {
        id: 'fuzi', name: 'Fuzi', cnName: '老夫子 (Lao Fuzi)', route: 'Rota Superior',
        role: 'Guerreiro / Split-Push & Duelo 1v1',
        style: 'Duelista persistente com redução de dano e prisão em área que isola alvos prioritários.',
        lore: 'Mestre excêntrico de combate que testa adversários em duelos implacáveis e pressão lateral.',
        passive: 'Disciplina Marcial: Ataques básicos acumulam foco, aumentando velocidade de ataque, movimento e dano verdadeiro.',
        skills: [
          'Habilidade 1 — Puxão da Lâmina: Puxa inimigos à frente para o alcance do seu golpe.',
          'Habilidade 2 — Postura Defensiva: Ganha forte redução de dano e reflete parte do dano de ataques básicos.',
          'Ultimate — Prisão do Mestre: Prende um alvo em área circular, impedindo fuga da zona.'
        ],
        priority: 'Maximize a Habilidade 2 para resistir a trocas e torres, depois a Habilidade 1.',
        whenPick: 'Excelente para pressionar rotas laterais e prender um carry ou lutador sem mobilidade.'
      },
      {
        id: 'umbrosa', name: 'Umbrosa', cnName: '芈月 (Mi Yue)', route: 'Rota Superior',
        role: 'Maga / Guerreira de Pressão Lateral',
        style: 'Controladora de sombras com invulnerabilidade temporária, drenagem de vida e forte pressão 1v1.',
        lore: 'Figura enigmática ligada às sombras que drena energia vital e domina duelos prolongados.',
        passive: 'Corvos das Sombras: Invoca corvos que atacam inimigos próximos e restauram vida.',
        skills: [
          'Habilidade 1 — Corvo Sombrio: Lança projétil sombrio e pode teletransportar-se até ele.',
          'Habilidade 2 — Corrente de Alma: Liga-se a um inimigo, drenando força e vida continuamente.',
          'Ultimate — Forma Etérea: Torna-se intargetável/invulnerável por breve duração causando dano ao redor.'
        ],
        priority: 'Maximize a Habilidade 1 ou 2 conforme a troca e use a Ultimate para desviar de bursts.',
        whenPick: 'Forte contra lutadores sem cura/escudo excessivo e para manter pressão constante nas rotas.'
      },

      // Selva (Jungle - Augran accurately placed here)
      {
        id: 'augran', name: 'Augran', cnName: '大司命 (Da Siming)', route: 'Selva',
        role: 'Guerreiro / Assassino da Selva',
        style: 'Caçador de ritmo acelerado com criação de pontes sobre paredes, dano verdadeiro e sustentação em lutas.',
        lore: 'Guardião de almas que atravessa barreiras e colhe energia em combates intensos.',
        passive: 'Colheita Espiritual: Vínculos e golpes com armas espirituais ampliam dano e recuperação.',
        skills: [
          'Habilidade 1 — Ponte das Almas: Cria passagem sobre terreno/paredes e concede velocidade.',
          'Habilidade 2 — Foice Ceifadora: Marca e golpeia inimigos em linha com dano contínuo/verdadeiro.',
          'Ultimate — Domínio Ancestral: Avança, causa dano em área e fortalece sua presença na luta.'
        ],
        priority: 'Maximize a Habilidade 2 para limpeza e dano de duelo, seguida da Habilidade 1.',
        whenPick: 'Escolha de alto impacto na Selva para controlar objetivos, atravessar paredes e pressionar lutas.'
      },
      {
        id: 'pei', name: 'Pei', cnName: '裴擒虎 (Pei Qinhu)', route: 'Selva',
        role: 'Assassino / Lutador de Early Game',
        style: 'Caçador agressivo de início de jogo que alterna entre forma humana à distância e forma de tigre corpo a corpo.',
        lore: 'Guerreiro ágil de instinto predador que dita o ritmo das invasões e objetivos iniciais.',
        passive: 'Forma Dupla: Alterna entre ataques à distância e investidas de tigre com bônus de energia/ataque.',
        skills: [
          'Habilidade 1 — Palma / Garra: Dispara onda de energia (humano) ou golpeia com garra (tigre).',
          'Habilidade 2 — Escudo / Salto: Ganha escudo (humano) ou salta com avanço rápido (tigre).',
          'Ultimate — Alternância Bestial: Troca de forma instantaneamente reforçando o próximo golpe.'
        ],
        priority: 'Maximize a Habilidade 1 para pressão e objetivos iniciais, seguida da Habilidade 2.',
        whenPick: 'Ideal quando você quer agressividade cedo, controle de selva inimiga e tomadas rápidas de dragão/torres.'
      },
      {
        id: 'lam', name: 'Lam', cnName: '澜 (Lan)', route: 'Selva',
        role: 'Assassino / Caçador de Alvos Marcados',
        style: 'Predador de alta mobilidade que pune alvos com pouca vida e reposiciona inimigos em lutas.',
        lore: 'Caçador silencioso que persegue alvos feridos com precisão letal.',
        passive: 'Caçada Implacável: Causa dano bônus a alvos com vida baixa e ganha velocidade perto deles.',
        skills: [
          'Habilidade 1 — Mergulho Predatório: Avança submerso ganhando velocidade e lançando golpe ao emergir.',
          'Habilidade 2 — Corte Circular: Golpeia inimigos ao redor acumulando cargas para ataques reforçados.',
          'Ultimate — Emboscada Abissal: Lança-se à frente arrastando inimigos no trajeto.'
        ],
        priority: 'Maximize a Habilidade 2 para dano e limpeza, seguida da Habilidade 1.',
        whenPick: 'Forte para punir erros de posicionamento, limpar lutas e controlar objetivos.'
      },

      // Meio (Mid Lane)
      {
        id: 'angela', name: 'Angela', cnName: '安琪拉 (Anqila)', route: 'Meio',
        role: 'Maga / Burst & Controle de Corredor',
        style: 'Maga de explosão mágica com atordoamento em área e raio contínuo de altíssimo dano.',
        lore: 'Maga de energia arcana intensa que transforma arbustos e corredores estreitos em armadilhas.',
        passive: 'Chama Arcana: Habilidades aplicam marcas que ampliam dano mágico subsequente.',
        skills: [
          'Habilidade 1 — Chuva de Meteoros: Dispara múltiplas esferas mágicas em linha/cone.',
          'Habilidade 2 — Esfera de Fogo: Lança núcleo que puxa e atordoa inimigos ao atingir o alvo ou o fim do trajeto.',
          'Ultimate — Raio do Caos: Canaliza feixe mágico contínuo com escudo protetor.'
        ],
        priority: 'Maximize a Habilidade 1 para limpeza de onda e poke, seguida da Habilidade 2.',
        whenPick: 'Excelente em composições de emboscada, controle de arbustos e defesa/ataque de objetivos.'
      },
      {
        id: 'mai_shiranui', name: 'Mai Shiranui', cnName: '不知火舞 (Buzhihuowu)', route: 'Meio',
        role: 'Maga Assassina / Mobilidade & Iniciação',
        style: 'Assassina mágica de alta mobilidade com rolamentos, empurrões e forte iniciação de luta.',
        lore: 'Lutadora veloz de leques flamejantes que entra e sai de combates com fluidez.',
        passive: 'Rolamento Flamejante: Ganha rolamento curto após usar habilidade e reforça o próximo ataque básico.',
        skills: [
          'Habilidade 1 — Chute Ascendente: Salta lançando inimigos ao ar.',
          'Habilidade 2 — Leque Flamejante: Arremessa leque que reduz resistência mágica e velocidade.',
          'Ultimate — Dança do Dragão: Avança empurrando inimigos e reduzindo ataque.'
        ],
        priority: 'Maximize a Habilidade 2 para pressão à distância e redução de resistência, depois a Habilidade 1.',
        whenPick: 'Ótima para rotações rápidas, flancos e pick-offs em alvos frágeis.'
      },

      // Atirador (Farm Lane)
      {
        id: 'loong', name: 'Loong', cnName: '敖隐 (Ao Yin)', route: 'Atirador',
        role: 'Atirador / Versatilidade Elemental & Céu',
        style: 'Atirador adaptável com múltiplos efeitos elementais e ultimate aérea que reposiciona e cura.',
        lore: 'Dragão soberano em forma mortal que domina os céus e adapta ataques a cada situação.',
        passive: 'Domínio Dracônico: Alterna efeitos elementais nos ataques conforme a sequência de habilidades.',
        skills: [
          'Habilidade 1 — Golpe Elemental: Dispara projétil reforçado com dano e efeito da postura atual.',
          'Habilidade 2 — Pulso Vital: Atinge inimigos e restaura vida conforme o efeito ativo.',
          'Ultimate — Ascensão do Dragão: Alça voo tornando-se inalvejável, reposiciona-se e desce com impacto.'
        ],
        priority: 'Maximize a Habilidade 1 para dano e limpeza de onda, seguida da Habilidade 2.',
        whenPick: 'Versátil em quase qualquer composição, oferecendo dano constante, cura e fuga/reposicionamento aéreo.'
      },
      {
        id: 'marco_polo', name: 'Marco Polo', cnName: '马可波罗 (Ma Ke Boluo)', route: 'Atirador',
        role: 'Atirador / Mobilidade & Dano Verdadeiro',
        style: 'Atirador ágil de tiros rápidos que aplica dano verdadeiro após múltiplos acertos e entra com ultimate em área.',
        lore: 'Viajante destemido de pistolas gêmeas que combina mobilidade evasiva com rajadas precisas.',
        passive: 'Cadeia de Tiros: Acertos sucessivos revelam marca que causa dano verdadeiro adicional.',
        skills: [
          'Habilidade 1 — Rajada Veloz: Dispara sequência de tiros em linha reta.',
          'Habilidade 2 — Passo Evasivo: Avança rapidamente e alerta sobre inimigos próximos.',
          'Ultimate — Tempestade de Balas: Teleporta-se e dispara tiros em área ao redor.'
        ],
        priority: 'Maximize a Habilidade 1 para pressão e acúmulo de marcas, seguida da Habilidade 2.',
        whenPick: 'Forte contra linhas de frente resistentes quando você consegue manter precisão e tempo de entrada.'
      },

      // Suporte (Roam)
      {
        id: 'liu_shan', name: 'Liu Shan', cnName: '刘禅 (Liu Shan)', route: 'Suporte',
        role: 'Tanque / Controle & Pressão em Torres',
        style: 'Guardião mecânico de duplo controle com levantamento/atordoamento e interferência em torres.',
        lore: 'Piloto audacioso que combina controle de grupo com pressão agressiva sobre objetivos.',
        passive: 'Engrenagem de Cerco: Habilidades podem causar dano e desabilitar temporariamente torres.',
        skills: [
          'Habilidade 1 — Avanço Blindado: Ganha escudo e velocidade; próximo ataque básico lança ao ar.',
          'Habilidade 2 — Garra de Choque: Atordoa inimigos em cone à frente.',
          'Ultimate — Giro Mecânico: Gira causando dano em área ao redor.'
        ],
        priority: 'Maximize a Habilidade 1 para mobilidade e controle, seguida da Habilidade 2.',
        whenPick: 'Ótimo para composições de pressão de torre, mergulhos coordenados e proteção com controle.'
      },
      {
        id: 'dol_ia', name: 'Dolia', cnName: '朵莉亚 (Duoliya)', route: 'Suporte',
        role: 'Suporte / Reset de Ultimate & Ritmo',
        style: 'Suporte de ondas e ritmo que redefine o tempo de cooldown da ultimate de um aliado chave.',
        lore: 'Sereia de marés harmoniosas que amplifica combos decisivos da equipe.',
        passive: 'Canção das Marés: Na água/rio ganha mobilidade e regeneração; sincronia amplia efeitos.',
        skills: [
          'Habilidade 1 — Pulso de Maré: Libera ondas que causam dano, lentidão e revelam área.',
          'Habilidade 2 — Santuário Aquático: Cria área que cura aliados sobre o tempo.',
          'Ultimate — Ressonância: Reduz o tempo de recarga restante da ultimate de um aliado vinculado.'
        ],
        priority: 'Maximize a Habilidade 1 para controle e visão, seguida da Habilidade 2.',
        whenPick: 'Excelente quando sua equipe depende de ultimates de alto impacto repetidas vezes em lutas.'
      }
    ];

    const TIER_LIST_DATA = {
      'Rota Superior': {
        laneCode: 'CLASH',
        br: {
          'S+': ['Biron', 'Dharma', 'Umbrosa'],
          'S': ['Mayene', 'Guan Yu', 'Fuzi'],
          'A': ['Bai Qi', 'Chicha', 'Yango'],
          'B': ['Arthur', 'Allain', 'Xiang Yu'],
          'C': ['Mulan', 'Lian Po']
        },
        cn: {
          'S+': ['Umbrosa (Mi Yue)', 'Dharma (Damo)', 'Fuzi (Lao Fuzi)'],
          'S': ['Biron (Kuang Tie)', 'Mayene (Ji Xiaoman)', 'Guan Yu'],
          'A': ['Chicha (Sima Yi)', 'Bai Qi', 'Yango (Yang Jian)'],
          'B': ['Allain', 'Arthur', 'Lian Po'],
          'C': ['Mulan', 'Xiang Yu']
        },
        metaStats: 'Win ~52.8% • Foco: Pressão de Rota, Flanco & Objetivos',
        summary: 'Na Rota Superior, Biron, Dharma e Umbrosa lideram o meta pela pressão de rota, controle e impacto em lutas, com Mayene, Guan Yu e Fuzi logo atrás.'
      },
      'Selva': {
        laneCode: 'JUNGLE',
        br: {
          'S+': ['Augran', 'Lam', 'Pei'],
          'S': ['Luna', 'Musashi', 'Jing'],
          'A': ['Ying', 'Han Xin', 'Li Bai'],
          'B': ['Wukong', 'Dian Wei'],
          'C': ['Zilong', 'Athena']
        },
        cn: {
          'S+': ['Augran (Da Siming)', 'Pei (Pei Qinhu)', 'Jing'],
          'S': ['Lam (Lan)', 'Luna', 'Musashi'],
          'A': ['Ying', 'Han Xin', 'Li Bai'],
          'B': ['Wukong', 'Dian Wei'],
          'C': ['Zilong', 'Athena']
        },
        metaStats: 'Win ~53.4% • Foco: Limpeza, Tempo de Mapa & Objetivos',
        summary: 'Augran figura no topo da Selva pela mobilidade sobre terreno, dano e sustentação em lutas de objetivo, ao lado de Lam e Pei.'
      },
      'Meio': {
        laneCode: 'MID',
        br: {
          'S+': ['Mai Shiranui', 'Angela'],
          'S': ['Princesa Gélida', 'Heino', 'Shangguan'],
          'A': ['Xiao Qiao', 'Nuwa', 'Gan & Mo'],
          'B': ['Daji', 'Zhou Yu'],
          'C': ['Milady', 'Lady Zhen']
        },
        cn: {
          'S+': ['Mai Shiranui', 'Princesa Gélida (Wang Zhaojun)'],
          'S': ['Heino (Hai Nuo)', 'Shangguan', 'Nuwa'],
          'A': ['Gan & Mo', 'Angela', 'Xiao Qiao'],
          'B': ['Daji', 'Lady Zhen'],
          'C': ['Milady', 'Zhou Yu']
        },
        metaStats: 'Win ~52.1% • Foco: Limpeza de Wave, Rotação & Burst',
        summary: 'Mai Shiranui e Angela se destacam pela pressão de rotação e explosão de dano em corredores e objetivos.'
      },
      'Atirador': {
        laneCode: 'FARM',
        br: {
          'S+': ['Loong', 'Marco Polo'],
          'S': ['Arli', 'Lady Sun', 'Consort Yu'],
          'A': ['Di Renjie', 'Luban No.7', 'Hou Yi'],
          'B': ['Alessio', 'Garo'],
          'C': ['Huang Zhong', 'Erin']
        },
        cn: {
          'S+': ['Loong (Ao Yin)', 'Arli (Gongsun Li)'],
          'S': ['Marco Polo', 'Lady Sun', 'Di Renjie'],
          'A': ['Consort Yu', 'Alessio', 'Ge Ya'],
          'B': ['Hou Yi', 'Luban No.7'],
          'C': ['Garo', 'Huang Zhong']
        },
        metaStats: 'Win ~51.9% • Foco: Economia, Kiting & Estruturas',
        summary: 'Loong e Marco Polo lideram a rota pela combinação de dano consistente, reposicionamento e impacto em lutas.'
      },
      'Suporte': {
        laneCode: 'ROAM',
        br: {
          'S+': ['Liu Shan', 'Dolia'],
          'S': ['Zhang Fei', 'Dyadia', 'Lian Po'],
          'A': ['Yaria', 'Cai Yan', 'Da Qiao'],
          'B': ['Gui Guzi', 'Sun Bin'],
          'C': ['Zhuang Zhou', 'Mozi']
        },
        cn: {
          'S+': ['Dyadia (Shao Siyuan)', 'Dolia (Duoliya)'],
          'S': ['Zhang Fei', 'Liu Shan', 'Da Qiao'],
          'A': ['Lian Po', 'Yaria', 'Sun Bin'],
          'B': ['Gui Guzi', 'Cai Yan'],
          'C': ['Zhuang Zhou', 'Mozi']
        },
        metaStats: 'Win ~52.6% • Foco: Visão, Ritmo & Proteção/Engage',
        summary: 'Liu Shan e Dolia entregam controle de mapa, pressão de objetivos e sincronia de ultimates.'
      }
    };

    const LANES_GUIDE_DATA = [
      {
        name: 'Rota Superior',
        code: 'CLASH LANE',
        objective: 'Controlar a rota lateral, ganhar duelos ou manter estabilidade sob pressão, rotacionar em janelas limpas e garantir pressão de split ou flanco nas lutas.',
        whyFail: 'Muitos jogadores forçam lutas sem visão do caçador inimigo, perdem ondas inteiras de tropas por trocas ruins ou ficam isolados sem avisar o time.',
        coreRole: 'Servir de linha de frente, flanco ou duelista lateral conforme o herói escolhido, absorvendo pressão e criando espaço para os carregadores.',
        tfBehavior: 'Flanqueie pelas laterais ou proteja os carregadores quando o time precisar de peel; entre quando o inimigo já gastou controles principais.',
        comms: 'Avise "Sem TP / Sem Ult do Top", "Inimigo sumiu da rota", "Posso flancar" ou "Preciso de ajuda para limpar wave".',
        targetPriority: 'Pressione o carregador inimigo (Atirador ou Mago) quando houver abertura limpa, ou neutraliza o lutador que tenta mergulhar no seu Atirador.',
        dos: [
          'Gerencie a onda de tropas antes de rotacionar ou voltar base.',
          'Guarde habilidades de mobilidade/defesa quando não souber onde está o Caçador inimigo.',
          'Sincronize pressão de rota com o nascimento de dragões e lordes.'
        ],
        donts: [
          'Não lute dentro da onda grande inimiga no nível 1–3 sem vantagem clara.',
          'Não ignore o minimapa e morra em ganks previsíveis.',
          'Não use a ultimate sem janela de acompanhamento do time.'
        ],
        howToImprove: 'Treine contagem de tropas por onda, observe o posicionamento do Caçador rival no mapa e revise cada morte verificando se foi falta de visão ou ganância.'
      },
      {
        name: 'Selva',
        code: 'JUNGLE',
        objective: 'Maximizar a eficiência da rota de monstros, controlar Dragão/Overlord, punir rotas avançadas e ditar o ritmo das lutas no mapa.',
        whyFail: 'Caçadores iniciantes perdem tempo andando sem objetivo claro, forçam ganks em rotas sem onda preparada ou disputam objetivos sem vantagem numérica.',
        coreRole: 'Ser o motor de tempo e pressão do mapa, conectando rotas, garantindo objetivos neutros e eliminando alvos fora de posição.',
        tfBehavior: 'Espere a janela certa para entrar (após o engaje inicial ou quando alvos prioritários estiverem isolados), evitando ser o primeiro alvo de todos os controles.',
        comms: 'Chame timers ("Dragão em 20s", "Vou gankar Superior", "Caçador inimigo está na Selva inferior").',
        targetPriority: 'Elimine Atirador e Mago inimigos fora de posição ou finalize alvos de vida baixa com segurança.',
        dos: [
          'Planeje sua rota de limpeza mirando o próximo objetivo ou gank.',
          'Ajude a empurrar a onda após um gank bem-sucedido para derrubar placas/torres.',
          'Proteja seus campos quando estiver atrás no placar.'
        ],
        donts: [
          'Não inicie objetivo grande sem prioridade de rota ou visão da área.',
          'Não force mergulho em torre sem certeza de saída segura.',
          'Não abandone a limpeza de campos a ponto de ficar atrás em nível.'
        ],
        howToImprove: 'Pratique rotas de limpeza eficientes, acompanhe o padrão inicial do Caçador inimigo e jogue sempre com base em janelas de tempo.'
      },
      {
        name: 'Meio',
        code: 'MID LANE',
        objective: 'Limpar as ondas de tropas rapidamente, ter prioridade para rotacionar às laterais e rios, e entregar dano mágico/controle decisivo nas lutas.',
        whyFail: 'Jogadores ficam estáticos no meio após limpar a onda, erram habilidades por falta de ritmo ou usam habilidades de fuga ofensivamente sem visão.',
        coreRole: 'Conectar o centro do mapa às rotas Superior, Atirador e Selva, controlando o ritmo de lutas pequenas e médias.',
        tfBehavior: 'Mantenha distância segura da linha de frente inimiga, acerte dano em área/controle e guarde sua mobilidade/defesa para ameaças de flanco.',
        comms: 'Avise "Mid sem flash/defesa", "Estou rotacionando Top/Bot", "Mago inimigo saiu do Mid".',
        targetPriority: 'Atingir alvos prioritários (Atirador, Mago ou lutadores avançados) com dano em área e controle sem se expor na linha de frente.',
        dos: [
          'Limpe a onda antes de sair para ajudar em lutas no rio.',
          'Use arbustos com cautela e sempre com noção da posição inimiga.',
          'Ajude a defender torres centrais quando o time estiver espalhado.'
        ],
        donts: [
          'Não perca duas ondas completas por uma rotação sem chance real de ganho.',
          'Não avance sozinho sem visão na rota do meio.',
          'Não desperdice habilidades essenciais antes da luta começar.'
        ],
        howToImprove: 'Treine limpeza rápida de ondas, melhore a precisão com habilidades de disparo e olhe o minimapa a cada limpeza de onda.'
      },
      {
        name: 'Atirador',
        code: 'FARM LANE',
        objective: 'Acumular ouro com consistência, sobreviver às fases iniciais, derrubar torres e entregar o maior dano sustentado nas lutas médias e tardias.',
        whyFail: 'Atiradores avançam sozinhos sem visão, entram na frente do Tanque na luta ou trocam dano sem considerar o poder do adversário.',
        coreRole: 'Ser a fonte principal de dano contínuo contra torres, objetivos e alvos na luta, mantendo sobrevivência até o fim do combate.',
        tfBehavior: 'Ataque o alvo mais seguro e próximo que você puder atingir sem se expor a assassinos/iniciadores; reposicione-se continuamente.',
        comms: 'Avise "Preciso de peel", "Estou sem dash/defesa", "Wave empurrada, podemos fazer objetivo".',
        targetPriority: 'Acerte o alvo mais seguro ao seu alcance e mude para alvos frágeis assim que o caminho estiver livre.',
        dos: [
          'Priorize last-hit e sobrevivência acima de trocas arriscadas.',
          'Acompanhe o ritmo do Suporte e evite ficar isolado em rotas avançadas.',
          'Mantenha-se vivo para derrubar torres e objetivos após a luta.'
        ],
        donts: [
          'Não ande na frente do seu Tanque/Suporte em áreas sem visão.',
          'Não gaste seu dash para frente sem garantia de eliminação.',
          'Não ignore o farm durante os primeiros minutos.'
        ],
        howToImprove: 'Trabalhe o kiting (mover entre ataques básicos), o posicionamento atrás da linha de frente e a disciplina de não morrer de graça.'
      },
      {
        name: 'Suporte',
        code: 'ROAM',
        objective: 'Gerar visão, acompanhar o ritmo do time ou proteger o Atirador, iniciar/contra-iniciar lutas e coordenar objetivos.',
        whyFail: 'Suportes ficam parados atrás do Atirador sem gerar visão, iniciam lutas sem o time acompanhar ou gastam controles em alvos errados.',
        coreRole: 'Ser os olhos, o escudo ou o gatilho de iniciação da equipe, facilitando rotações, lutas e segurança dos carregadores.',
        tfBehavior: 'Leia se a luta pede iniciação (engajar) ou proteção (peel para Atirador/Mago) e use seu corpo/controle no momento exato.',
        comms: 'Chame "Vou dar visão", "Pronto para engajar", "Recuem, inimigo está escondido no arbusto", "Protejam o ADC".',
        targetPriority: 'Bloqueie/atrase quem tenta matar seu Atirador/Mago, ou prenda o alvo prioritário quando o time estiver pronto para o abate.',
        dos: [
          'Verifique arbustos antes de seus carregadores passarem.',
          'Rotacione em momentos oportunos para apoiar lutas e objetivos.',
          'Acompanhe a barra de vida e recursos dos seus aliados.'
        ],
        donts: [
          'Não inicie sozinho longe do alcance do seu time.',
          'Não abandone o carregador em situação de perigo sem motivo tático.',
          'Não fique sem direção no mapa após os primeiros minutos.'
        ],
        howToImprove: 'Desenvolva leitura de minimapa, comunique intenções antes de engajar e adapte seu estilo ao que o seu carregador precisa.'
      }
    ];

    const ITEMS_DATA = [
      {
        id: 'machado_tormento', name: 'Machado do Tormento', category: 'Ataque',
        lanes: ['Rota Superior', 'Selva'],
        summary: 'Item versátil de dano físico, redução de recarga e penetração física para lutadores e assassinos.',
        purpose: 'Aumentar o dano de habilidades físicas no início/meio de jogo e reduzir tempos de recarga.',
        howToUse: 'Combine com heróis que dependem de habilidades físicas frequentes para causar dano em duelos e lutas.',
        whenUse: 'Quando você busca pressão de habilidades, penetração contra armadura base e cadência de combos.',
        whenNotUse: 'Quando sua build for puramente de ataque básico crítico/velocidade sem foco em habilidades.',
        howToCounter: 'Acumule armadura física e evite trocas longas de habilidades dentro do alcance do inimigo.',
        accent: '#f97316', icon: 'fa-axe-battle'
      },
      {
        id: 'ceu_limpo', name: 'Céu Limpo', category: 'Ataque',
        lanes: ['Atirador', 'Selva'],
        summary: 'Item ofensivo voltado para dano crítico, velocidade de ataque e mobilidade/alcance em lutas.',
        purpose: 'Potencializar o dano por segundo (DPS) de ataques básicos e facilitar reposicionamento.',
        howToUse: 'Integre ao núcleo de itens de atiradores e caçadores focados em ataques básicos.',
        whenUse: 'Quando a partida avança para lutas em equipe e você precisa de alto DPS contínuo.',
        whenNotUse: 'Quando o herói escala apenas com conjuração de habilidades ou build de tanque.',
        howToCounter: 'Use itens de redução de velocidade de ataque, armadura e iniciação rápida sobre o atirador.',
        accent: '#facc15', icon: 'fa-bow-arrow'
      },
      {
        id: 'resplendor', name: 'Resplendor', category: 'Mágico',
        lanes: ['Meio', 'Rota Superior'],
        summary: 'Item mágico que oferece poder mágico, redução de recarga e proteção/efeito ativo ou passivo em lutas.',
        purpose: 'Aumentar o dano mágico e dar sobrevida ou impacto em combates próximos.',
        howToUse: 'Ative/aplique no momento de maior pressão ou quando sofrer investida inimiga.',
        whenUse: 'Contra composições com assassinos/lutadores que avançam em cima de você.',
        whenNotUse: 'Quando você precisar exclusivamente de penetração mágica máxima contra tanques.',
        howToCounter: 'Force o inimigo a gastar a proteção antes do engaje principal e use resistência mágica.',
        accent: '#c084fc', icon: 'fa-wand-sparkles'
      },
      {
        id: 'cajado_peconhento', name: 'Cajado Peçonhento', category: 'Mágico',
        lanes: ['Meio', 'Suporte'],
        summary: 'Item mágico com redução de cura/regeneração inimiga.',
        purpose: 'Enfraquecer composições com muita cura, drenagem de vida ou regeneração constante.',
        howToUse: 'Aplique dano mágico em área ou em alvos prioritários que dependem de cura durante a luta.',
        whenUse: 'Quando o time inimigo tiver curandeiros, lutadores de sustentação ou itens de vampirismo.',
        whenNotUse: 'Quando a equipe adversária não tiver fontes relevantes de cura ou sustentação.',
        howToCounter: 'Evite lutas prolongadas de troca e priorize explosão rápida ou limpeza de ameaças.',
        accent: '#a855f7', icon: 'fa-staff-snake'
      },
      {
        id: 'premonicao', name: 'Premonição', category: 'Defesa',
        lanes: ['Rota Superior', 'Suporte', 'Selva'],
        summary: 'Item defensivo clássico de armadura física que reduz a velocidade de ataque de quem ataca o portador.',
        purpose: 'Neutralizar atiradores e lutadores baseados em ataques básicos.',
        howToUse: 'Posicione-se na linha de frente absorvendo ataques enquanto aplica o efeito de redução.',
        whenUse: 'Contra atiradores e guerreiros de ataque básico bem alimentados.',
        whenNotUse: 'Quando o dano principal do time inimigo for quase todo mágico ou de habilidades puras.',
        howToCounter: 'Mantenha distância com ataques de longo alcance, use habilidades ou penetração.',
        accent: '#38bdf8', icon: 'fa-shield'
      },
      {
        id: 'capa_abrasante', name: 'Capa Abrasante', category: 'Defesa',
        lanes: ['Rota Superior', 'Selva', 'Suporte'],
        summary: 'Item defensivo com aura de dano contínuo ao redor do portador e resistência.',
        purpose: 'Ajudar na limpeza de ondas/monstros e causar dano constante em lutas corpo a corpo.',
        howToUse: 'Fique próximo às tropas ou alvos inimigos durante lutas prolongadas e empurrões.',
        whenUse: 'Em tanques e guerreiros que ficam colados nos inimigos em rotas e lutas.',
        whenNotUse: 'Em personagens de longo alcance que não ficam perto dos inimigos.',
        howToCounter: 'Mantenha distância (poke/kiting) e evite ficar colado na linha de frente inimiga.',
        accent: '#fb7185', icon: 'fa-fire'
      },
      {
        id: 'olho_fenix', name: 'Olho da Fênix', category: 'Defesa',
        lanes: ['Rota Superior', 'Selva', 'Suporte'],
        summary: 'Item de defesa mágica e vida que amplia cura/regeneração recebida.',
        purpose: 'Resistir a dano mágico e potencializar curas e regeneração de vida.',
        howToUse: 'Combine com heróis que possuem cura própria, escudos ou suporte com cura.',
        whenUse: 'Contra magos de dano contínuo/explosão e composições com foco mágico.',
        whenNotUse: 'Quando o time inimigo for majoritariamente de dano físico.',
        howToCounter: 'Use penetração mágica e controle de grupo para impedir que o alvo sustente na luta.',
        accent: '#2dd4bf', icon: 'fa-feather-pointed'
      },
      {
        id: 'botas_resistencia', name: 'Botas da Resistência', category: 'Mobilidade',
        lanes: ['Rota Superior', 'Selva', 'Meio', 'Suporte', 'Atirador'],
        summary: 'Calçado de mobilidade que concede resistência mágica e redução de tempo de controle.',
        purpose: 'Reduzir a duração de atordoamentos, lentidões e efeitos de controle.',
        howToUse: 'Compre cedo quando enfrentar composições com muito controle de grupo ou dano mágico.',
        whenUse: 'Contra times com magos, suportes e caçadores cheios de CC.',
        whenNotUse: 'Quando precisar de velocidade de ataque extra ou defesa física específica contra ataques básicos.',
        howToCounter: 'Encadeie controles em sequência e use dano alto para compensar a menor duração do CC.',
        accent: '#34d399', icon: 'fa-shoe-prints'
      },
      {
        id: 'lamina_cacador', name: 'Lâmina do Caçador', category: 'Selva',
        lanes: ['Selva'],
        summary: 'Equipamento de selva voltado a ampliar dano contra monstros, ritmo de limpeza e pressão de objetivos.',
        purpose: 'Acelerar a rota da selva e fortalecer o controle de Dragão e Overlord.',
        howToUse: 'Priorize na rota de monstros e sincronize rotações com os tempos de nascimento de objetivos.',
        whenUse: 'Em caçadores da Selva que buscam vantagem de nível, ouro e controle de mapa.',
        whenNotUse: 'Em rotas fixas sem função de caçador.',
        howToCounter: 'Acompanhe os timers de objetivos, coloque visão nas entradas da selva e conteste com vantagem numérica.',
        accent: '#10b981', icon: 'fa-dragon'
      },
      {
        id: 'egide_guardiao', name: 'Égide do Guardião', category: 'Suporte',
        lanes: ['Suporte'],
        summary: 'Item de suporte focado em visão, utilidade, ritmo de equipe e proteção de aliados.',
        purpose: 'Amplificar a eficiência de visão, movimento e suporte em rotações e lutas.',
        howToUse: 'Acompanhe o ritmo da equipe, proteja os carregadores e mantenha presença nos objetivos.',
        whenUse: 'Em suportes que atuam com visão, controle ou sustentação de grupo.',
        whenNotUse: 'Em carregadores solo de dano puro.',
        howToCounter: 'Evite lutar em áreas dominadas por visão inimiga e puna suportes adiantados sem cobertura.',
        accent: '#60a5fa', icon: 'fa-hands-holding-child'
      }
    ];

    const HERO_BUILDS_DATA = {
      'biron': {
        summary: 'Biron é um guerreiro/tanque de alta resistência e excelente dano em lutas próximas, sendo peça central em disputas de objetivos e Team Fights.',
        tank: ['Botas da Resistência', 'Premonição', 'Olho da Fênix', 'Capa Abrasante', 'Machado do Tormento'],
        damage: ['Machado do Tormento', 'Botas da Resistência', 'Capa Abrasante', 'Olho da Fênix', 'Premonição'],
        hybrid: ['Machado do Tormento', 'Botas da Resistência', 'Capa Abrasante', 'Olho da Fênix', 'Premonição']
      },
      'dharma': {
        summary: 'Dharma é um guerreiro de iniciação explosiva em áreas fechadas, forte em duelos e decisivo quando encaixa sua ultimate contra paredes.',
        tank: ['Botas da Resistência', 'Capa Abrasante', 'Olho da Fênix', 'Premonição', 'Machado do Tormento'],
        damage: ['Machado do Tormento', 'Botas da Resistência', 'Capa Abrasante', 'Premonição', 'Olho da Fênix'],
        hybrid: ['Machado do Tormento', 'Botas da Resistência', 'Capa Abrasante', 'Olho da Fênix', 'Premonição']
      },
      'mayene': {
        summary: 'Mayene é uma guerreira versátil de combos ágeis, boa capacidade de duelo e forte adaptação em lutas médias.',
        tank: ['Botas da Resistência', 'Capa Abrasante', 'Olho da Fênix', 'Premonição', 'Machado do Tormento'],
        damage: ['Machado do Tormento', 'Botas da Resistência', 'Capa Abrasante', 'Olho da Fênix', 'Premonição'],
        hybrid: ['Machado do Tormento', 'Botas da Resistência', 'Olho da Fênix', 'Capa Abrasante', 'Premonição']
      },
      'guan yu': {
        summary: 'Guan Yu é um guerreiro montado de alta mobilidade que quebra formações inimigas com cargas e pressão constante.',
        tank: ['Botas da Resistência', 'Premonição', 'Olho da Fênix', 'Capa Abrasante', 'Machado do Tormento'],
        damage: ['Machado do Tormento', 'Botas da Resistência', 'Capa Abrasante', 'Olho da Fênix', 'Premonição'],
        hybrid: ['Machado do Tormento', 'Botas da Resistência', 'Olho da Fênix', 'Premonição', 'Capa Abrasante']
      },
      'fuzi': {
        summary: 'Fuzi é um duelista de pressão lateral e prisão de alvo único, forte para dividir o mapa e neutralizar ameaças isoladas.',
        tank: ['Botas da Resistência', 'Premonição', 'Olho da Fênix', 'Capa Abrasante', 'Céu Limpo'],
        damage: ['Céu Limpo', 'Machado do Tormento', 'Botas da Resistência', 'Premonição', 'Olho da Fênix'],
        hybrid: ['Machado do Tormento', 'Céu Limpo', 'Botas da Resistência', 'Premonição', 'Olho da Fênix']
      },
      'umbrosa': {
        summary: 'Umbrosa domina pressão lateral e duelos sustentados com drenagem de vida e janela de invulnerabilidade.',
        tank: ['Botas da Resistência', 'Olho da Fênix', 'Resplendor', 'Cajado Peçonhento', 'Capa Abrasante'],
        damage: ['Resplendor', 'Cajado Peçonhento', 'Botas da Resistência', 'Olho da Fênix', 'Capa Abrasante'],
        hybrid: ['Resplendor', 'Botas da Resistência', 'Olho da Fênix', 'Cajado Peçonhento', 'Capa Abrasante']
      },
      'augran': {
        summary: 'Augran é um caçador/guerreiro da Selva de alto ritmo, forte em controle de terreno com pontes e lutas de objetivo.',
        tank: ['Botas da Resistência', 'Capa Abrasante', 'Olho da Fênix', 'Machado do Tormento', 'Premonição'],
        damage: ['Machado do Tormento', 'Céu Limpo', 'Botas da Resistência', 'Olho da Fênix', 'Capa Abrasante'],
        hybrid: ['Machado do Tormento', 'Botas da Resistência', 'Capa Abrasante', 'Olho da Fênix', 'Céu Limpo']
      },
      'pei': {
        summary: 'Pei é um caçador agressivo de início de jogo com forma dupla, excelente para controlar selva, objetivos e ritmo.',
        tank: ['Botas da Resistência', 'Machado do Tormento', 'Premonição', 'Olho da Fênix', 'Capa Abrasante'],
        damage: ['Machado do Tormento', 'Céu Limpo', 'Botas da Resistência', 'Premonição', 'Olho da Fênix'],
        hybrid: ['Machado do Tormento', 'Botas da Resistência', 'Premonição', 'Olho da Fênix', 'Céu Limpo']
      },
      'lam': {
        summary: 'Lam é um assassino da Selva focado em punir alvos feridos, reposicionar inimigos e capitalizar lutas.',
        tank: ['Botas da Resistência', 'Machado do Tormento', 'Premonição', 'Olho da Fênix', 'Capa Abrasante'],
        damage: ['Machado do Tormento', 'Céu Limpo', 'Botas da Resistência', 'Premonição', 'Olho da Fênix'],
        hybrid: ['Machado do Tormento', 'Botas da Resistência', 'Premonição', 'Olho da Fênix', 'Céu Limpo']
      },
      'angela': {
        summary: 'Angela é uma maga de explosão e controle em corredores, forte em emboscadas e defesa/ataque de objetivos.',
        tank: ['Botas da Resistência', 'Resplendor', 'Olho da Fênix', 'Cajado Peçonhento', 'Premonição'],
        damage: ['Resplendor', 'Cajado Peçonhento', 'Botas da Resistência', 'Olho da Fênix', 'Premonição'],
        hybrid: ['Resplendor', 'Botas da Resistência', 'Cajado Peçonhento', 'Olho da Fênix', 'Premonição']
      },
      'mai shiranui': {
        summary: 'Mai Shiranui é uma maga assassina de alta mobilidade, excelente para rotações, flancos e iniciação.',
        tank: ['Botas da Resistência', 'Resplendor', 'Olho da Fênix', 'Cajado Peçonhento', 'Premonição'],
        damage: ['Resplendor', 'Cajado Peçonhento', 'Botas da Resistência', 'Olho da Fênix', 'Premonição'],
        hybrid: ['Resplendor', 'Botas da Resistência', 'Cajado Peçonhento', 'Olho da Fênix', 'Premonição']
      },
      'loong': {
        summary: 'Loong é um atirador versátil com efeitos elementais e ultimate aérea que oferece dano, cura e reposicionamento.',
        tank: ['Botas da Resistência', 'Céu Limpo', 'Premonição', 'Olho da Fênix', 'Machado do Tormento'],
        damage: ['Céu Limpo', 'Machado do Tormento', 'Botas da Resistência', 'Premonição', 'Olho da Fênix'],
        hybrid: ['Céu Limpo', 'Botas da Resistência', 'Premonição', 'Olho da Fênix', 'Machado do Tormento']
      },
      'marco polo': {
        summary: 'Marco Polo é um atirador móvel de tiros rápidos que aplica dano verdadeiro e entra com força em lutas agrupadas.',
        tank: ['Botas da Resistência', 'Céu Limpo', 'Premonição', 'Olho da Fênix', 'Machado do Tormento'],
        damage: ['Céu Limpo', 'Machado do Tormento', 'Botas da Resistência', 'Premonição', 'Olho da Fênix'],
        hybrid: ['Céu Limpo', 'Botas da Resistência', 'Premonição', 'Olho da Fênix', 'Machado do Tormento']
      },
      'liu shan': {
        summary: 'Liu Shan é um suporte tanque com duplo controle e pressão sobre torres, ideal para ritmo e proteção.',
        tank: ['Botas da Resistência', 'Premonição', 'Capa Abrasante', 'Olho da Fênix', 'Machado do Tormento'],
        damage: ['Capa Abrasante', 'Machado do Tormento', 'Botas da Resistência', 'Premonição', 'Olho da Fênix'],
        hybrid: ['Botas da Resistência', 'Capa Abrasante', 'Premonição', 'Olho da Fênix', 'Machado do Tormento']
      },
      'dol ia': {
        summary: 'Dolia é um suporte de ritmo e utilidade que reduz a recarga da ultimate de um aliado para repetir combos decisivos.',
        tank: ['Botas da Resistência', 'Olho da Fênix', 'Premonição', 'Resplendor', 'Capa Abrasante'],
        damage: ['Resplendor', 'Botas da Resistência', 'Olho da Fênix', 'Premonição', 'Cajado Peçonhento'],
        hybrid: ['Botas da Resistência', 'Olho da Fênix', 'Resplendor', 'Premonição', 'Capa Abrasante']
      }
    };

    const AQUECER_BANK = [
      {
        q: 'Antes de rotacionar da rota para ajudar em uma luta no rio, o que é mais seguro fazer com a onda de tropas?',
        opts: ['Limpar ou organizar a onda para não perder farm e torre', 'Sair no meio da onda inimiga sem olhar', 'Ignorar a rota por dois minutos inteiros', 'Usar a ultimate apenas nas tropas', 'Ficar parado atrás da torre'],
        ans: 'A'
      },
      {
        q: 'Qual é o papel central do Suporte em uma luta em equipe?',
        opts: ['Dar last-hit em todas as tropas da rota', 'Gerar visão, proteger carregadores ou iniciar com timing', 'Fazer split-push sozinho sem avisar', 'Esconder-se na base até a luta acabar', 'Ignorar o minimapa'],
        ans: 'B'
      },
      {
        q: 'Quando um Atirador está em desvantagem ou sem mobilidade defensiva, qual postura evita mortes desnecessárias?',
        opts: ['Avançar na frente do Tanque sem visão', 'Manter distância segura atrás da linha de frente e observar o minimapa', 'Invadir a selva inimiga sozinho', 'Lutar 1v3 na rota', 'Gastar o dash para frente sem visão'],
        ans: 'B'
      },
      {
        q: 'O que significa "freeze wave" (congelar a onda)?',
        opts: ['Manter as tropas próximas à sua torre para negar farm e forçar exposição do inimigo', 'Empurrar a onda até a base inimiga e ir embora', 'Destruir todas as torres aos 2 minutos', 'Trocar de rota a cada 10 segundos', 'Não acertar o último golpe'],
        ans: 'A'
      },
      {
        q: 'Qual item ajuda a reduzir a cura e sustentação de inimigos que usam dano mágico?',
        opts: ['Cajado Peçonhento', 'Botas da Resistência', 'Capa Abrasante', 'Premonição', 'Céu Limpo'],
        ans: 'A'
      },
      {
        q: 'Por que a comunicação ("call") no time melhora o desempenho em partidas ranqueadas e competitivas?',
        opts: ['Sincroniza decisões, avisa rotas faltantes e evita lutas sem coordenação', 'Substitui a necessidade de olhar o minimapa', 'Garante vitória mesmo sem objetivos', 'Serve apenas para discutir após erros', 'Elimina a necessidade de farmar'],
        ans: 'A'
      },
      {
        q: 'Na Rota Superior, o que você deve verificar antes de forçar uma troca agressiva?',
        opts: ['Posição do Caçador/Meio inimigo e tamanho da onda de tropas', 'Apenas a cor da skin do adversário', 'Se o dragão já nasceu no minuto 0', 'Quantos pontos de rank você tem', 'Nada, basta avançar'],
        ans: 'A'
      },
      {
        q: 'Qual é o objetivo principal de um Caçador (Selva) ao longo da partida?',
        opts: ['Controlar rota de limpeza, objetivos neutros e janelas de gank/luta', 'Ficar apenas na rota do meio', 'Nunca ajudar em objetivos', 'Esperar 15 minutos na base', 'Pegar todas as ondas dos aliados sem propósito'],
        ans: 'A'
      },
      {
        q: 'Quando você está atrás no placar (desvantagem), qual decisão é mais inteligente?',
        opts: ['Forçar lutas desiguais sem visão', 'Coletar recursos seguros, defender estruturas e esperar erros ou janelas claras', 'Entrar sozinho no território inimigo', 'Gastar recursos sem objetivo', 'Desistir de controlar o mapa'],
        ans: 'B'
      },
      {
        q: 'Para que servem as Botas da Resistência?',
        opts: ['Aumentar velocidade de movimento com resistência mágica e redução de tempo de controle', 'Aumentar apenas dano crítico à distância', 'Dar visão global do mapa inteiro', 'Curar toda a equipe instantaneamente', 'Impedir dano de torres para sempre'],
        ans: 'A'
      },
      {
        q: 'Em uma Team Fight, o que um Mago de dano/controle deve priorizar?',
        opts: ['Entrar na frente de todos como tanque', 'Posicionar-se com segurança, acertar alvos prioritários/área e guardar defesa', 'Ignorar a luta para farmar longe sem motivo', 'Usar todas as habilidades no vazio', 'Ficar colado nos assassinos inimigos'],
        ans: 'B'
      },
      {
        q: 'O que caracteriza um bom "dive" (mergulho na torre inimiga)?',
        opts: ['Ter vantagem numérica/de vida, onda entrando na torre e plano claro de saída ou troca de alvo', 'Entrar sozinho com pouca vida sem tropas', 'Mergulhar sem saber onde estão os reforços inimigos', 'Atacar a torre sem ninguém segurar o foco', 'Ficar parado dentro do alcance da torre'],
        ans: 'A'
      },
      {
        q: 'Por que muitos jogadores não se destacam mesmo jogando bastante?',
        opts: ['Repetir hábitos automáticos sem revisar erros, ler o mapa ou adaptar ao contexto da partida', 'Jogar com o som desligado', 'Escolher heróis bonitos', 'Fazer anotações de treino', 'Acompanhar o ritmo dos objetivos'],
        ans: 'A'
      },
      {
        q: 'Qual é a vantagem de confirmar o estudo diário após explorar as abas?',
        opts: ['Ganhar XP diário para evoluir de nível e desbloquear recursos da academia', 'Pular todas as mecânicas do jogo', 'Aumentar o dano do herói dentro da partida', 'Bloquear outras abas do site', 'Resetar o horário do relógio'],
        ans: 'A'
      },
      {
        q: 'Quando o time inimigo desaparece do mapa e não há visão nos rios, qual é a leitura correta?',
        opts: ['Há risco alto de emboscada/pick-off; recue para área segura ou aguarde visão', 'Avance sozinho para a próxima torre', 'Assuma que todos voltaram para a base', 'Ignore o aviso e farme no escuro', 'Inicie objetivo sem o time'],
        ans: 'A'
      },
      {
        q: 'O que define uma composição equilibrada em nível competitivo?',
        opts: ['Sinergia entre iniciação/linha de frente, dano sustentado/explosão, controle e resposta a objetivos', 'Cinco heróis iguais sem função definida', 'Apenas heróis sem controle ou resistência', 'Escolher sem olhar a necessidade do time', 'Ignorar rotações'],
        ans: 'A'
      },
      {
        q: 'Ao perder uma luta importante no meio/fim de jogo, qual é a prioridade imediata?',
        opts: ['Defender nexos/torres restantes, não lutar em desvantagem numérica e ganhar tempo para o time renascer', 'Ir sozinho enfrentar cinco inimigos', 'Ficar parado na base sem comunicação', 'Forçar objetivo sem defesa', 'Ignorar ondas avançadas'],
        ans: 'A'
      }
    ];

    const PROVA_QUESTIONS = [
      '1. Você está em desvantagem de ouro e o time inimigo prepara um engage (iniciação). Como você se posiciona e age para evitar ser cobrado?',
      '2. Sua rota está empurrada e você não vê o Caçador inimigo há 20 segundos. Explique sua leitura de risco e decisão imediata.',
      '3. Como estruturar um dive na torre inimiga no competitivo envolvendo coordenação de tropas, foco e saída?',
      '4. Explique como executar um freeze wave e em que situação ele é mais vantajoso do que empurrar rápido.',
      '5. Em uma Team Fight 5v5, como você decide entre focar a linha de trás inimiga ou proteger seu próprio carregador?',
      '6. Seu time perdeu uma luta no objetivo. Qual é o roteiro de macrojogo para não perder o jogo em seguida?',
      '7. Como adaptar sua build (defesa, redução de cura ou resistência) quando o adversário está forte na partida?',
      '8. Qual a diferença de tomada de decisão entre jogar solo na ranqueada e jogar em equipe no competitivo?',
      '9. Como usar a rotação do Meio ou da Rota Superior para criar vantagem numérica antes de um objetivo?',
      '10. O que fazer quando sua rota está perdendo o 1v1 de forma consistente para não afundar o resto do mapa?',
      '11. Como controlar visão e arbustos antes do nascimento de um objetivo neutro importante?',
      '12. Em uma composição com forte iniciação, qual é o erro mais comum na execução do engaje e como evitá-lo?',
      '13. Como gerenciar o tempo entre limpar ondas de tropas, pegar recursos da selva e responder a pressões?',
      '14. Quando você deve ceder um objetivo neutro em vez de contestar uma luta em desvantagem?',
      '15. Como comunicar informações objetivas durante uma luta sem poluir a chamada de voz/texto?',
      '16. De que maneira a gestão de recursos (vida, mana/energia, ultimates e feitiços) define quem vence trocas curtas?',
      '17. Como punir um inimigo que rotacionou sem limpar a onda ou sem visão do mapa?',
      '18. Qual é a sua rotina de revisão após uma partida perdida para transformar o erro em evolução real?',
      '19. Como o posicionamento em corredores estreitos versus áreas abertas muda conforme a sua função?',
      '20. Monte um plano completo de macro e micro para virar uma partida em que seu time está atrás em torres e ouro.'
    ];

    const CATALOG_TOPICS = [
      {
        title: 'Comps Competitivas', category: 'Competitivo', level: 'Avançado / Competitivo',
        summary: 'Como montar composições com iniciação, dano, controle, peel e capacidade de derrubar estruturas.',
        detail: 'Uma boa composição competitiva define quem inicia, quem causa dano contínuo/explosivo, quem protege os carregadores e como o time responde a split-push e objetivos. Evite drafts sem linha de frente ou sem resposta a engajes pesados.'
      },
      {
        title: 'Comunicação (Callouts) de Alto Nível', category: 'Competitivo', level: 'Competitivo',
        summary: 'Comunicação curta, objetiva e acionável sobre posições, recargas importantes e alvos.',
        detail: 'Calls eficazes dizem o quê, onde e quando: "Sem ult no Mid", "Caçador no Top", "Recua da luta", "Foca o atirador". Evite frases longas durante o pico da luta.'
      },
      {
        title: 'Rotação & Tempo de Mapa', category: 'Rotação', level: 'Intermediário / Competitivo',
        summary: 'Sincronize limpeza de ondas com movimentação para objetivos, emboscadas e defesa.',
        detail: 'Rotacionar no tempo certo significa mover-se quando a onda está resolvida ou quando a janela de objetivo exige presença, evitando perder recursos gratuitos na sua rota.'
      },
      {
        title: 'Como Dar Dive com Segurança', category: 'Luta em Equipe', level: 'Avançado',
        summary: 'Coordenação de tropas, troca de foco da torre e execução limpa sem morrer de graça.',
        detail: 'Só execute dives quando a onda de tropas entrar na torre, o alvo estiver com vida/recursos baixos ou em vantagem numérica clara, e o time souber quem entra e quem sai.'
      },
      {
        title: 'Como Não Sofrer na Rota', category: 'Luta Solo', level: 'Iniciante / Intermediário',
        summary: 'Controle de onda, leitura de trocas e respeito ao poder do oponente.',
        detail: 'Evite lutar dentro de ondas grandes inimigas, respeite picos de nível do adversário, use arbustos com cautela e priorize farm seguro quando estiver em desvantagem.'
      },
      {
        title: 'Como Não Sofrer Engage', category: 'Luta em Equipe', level: 'Intermediário / Competitivo',
        summary: 'Espaçamento, controle de visão e antecipação de janelas de iniciação.',
        detail: 'Mantenha distância segura de áreas sem visão, evite andar agrupado em linha reta em corredores estreitos quando o inimigo tem iniciação em área e guarde ferramentas defensivas.'
      },
      {
        title: 'Como Não Morrer em Vão', category: 'Ranqueada', level: 'Todos os Níveis',
        summary: 'Disciplina de sobrevivência para manter pressão e economia ativas.',
        detail: 'A maioria das derrotas em ranqueada nasce de mortes evitáveis sem objetivo: avançar sozinho sem visão, lutar sem o time ou ficar fora de posição antes de objetivos nascerem.'
      },
      {
        title: 'O Que Fazer na Desvantagem', category: 'Ranqueada', level: 'Intermediário / Avançado',
        summary: 'Defesa de estruturas, coleta inteligente de recursos e espera por erros inimigos.',
        detail: 'Quando estiver atrás, evite lutas justas ou desfavoráveis. Defenda torres com ondas limpas, pegue recursos seguros e puna erros de posicionamento ou excesso de confiança do adversário.'
      },
      {
        title: 'Ouro de Minions & Economia', category: 'Luta Solo', level: 'Iniciante / Avançado',
        summary: 'Consistência de farm e conversão de ouro em vantagem real de itens.',
        detail: 'Cada onda de tropas representa ouro e experiência garantidos. Não perder tropas para a torre ou para rotações mal calculadas mantém seu ritmo de itens em dia.'
      },
      {
        title: 'Como Dar Freeze Wave', category: 'Luta Solo', level: 'Intermediário / Avançado',
        summary: 'Segurar a onda perto da sua torre para controlar o espaço da rota.',
        detail: 'Deixe apenas o dano necessário para manter as tropas inimigas vivas perto da sua zona segura, forçando o oponente a avançar e ficar vulnerável a ganks ou perdas de farm.'
      },
      {
        title: 'Gírias do Competitivo & Ranqueada', category: 'Competitivo', level: 'Todos os Níveis',
        summary: 'Glossário prático: Split, Peel, Engage, Pick-off, Freeze, Dive, Kiting, Visão e Macro.',
        detail: 'Peel = proteger carregador; Engage = iniciar luta; Pick-off = eliminar alvo isolado; Kiting = bater e reposicionar; Macro = decisões de mapa e objetivos; Micro = mecânica e execução.'
      },
      {
        title: 'Função do Herói: Tanque, Guerreiro & Assassino', category: 'Luta em Equipe', level: 'Todos os Níveis',
        summary: 'Entenda o papel exato do seu arquétipo antes, durante e depois da luta.',
        detail: 'Tanques absorvem dano, controlam e criam espaço; Guerreiros misturam resistência e dano em lutas médias/laterais; Assassinos punem alvos isolados e frágeis com precisão e timing.'
      }
    ];

    const KOALA_GUIDE_STEPS = [
      {
        heading: 'Bem-vindo à HoK Academy Pro!',
        body: 'Eu sou o Coala Gamer! Este site foi feito para treinar seu macro, micro, builds e leitura de jogo até o topo. Use o botão Voltar no topo sempre que quiser navegar sem sair da página.'
      },
      {
        heading: 'Olha a aba 3. Rotas!',
        body: 'Estou apontando para a aba 3. Rotas: lá você encontra o guia completo de Rota Superior, Selva, Meio, Atirador e Suporte — rotação, farm, callouts, foco em TF e o que fazer ou evitar.'
      },
      {
        heading: 'Heróis, Tier List e Builds',
        body: 'Na aba 1. Heróis você vê heróis aleatórios ou filtra por rota; na 2. Tier List compara o meta BR e Chinês (KPL); na 4 e 5 você estuda itens e busca builds pelo nome completo do herói.'
      },
      {
        heading: 'Treino: Aquecer & Prova',
        body: 'Na aba 6. Treino você faz o Aquecimento (15 questões A–E com nota e XP) ou a Prova (20 questões dissertativas de nível competitivo valendo 20 XP por acerto).'
      },
      {
        heading: 'XP Diário, Nível 20 e Companheiro',
        body: 'Explorar 5+ itens em uma aba libera +50 XP diário. A cada nível o XP exigido sobe +50, e ao alcançar o Nível 20 você libera o Companheiro (Pet) para cuidar, dar banho e equipar acessórios!'
      },
      {
        heading: 'Anotações, Música e Papel de Parede',
        body: 'Use Anotações para salvar ou baixar estudos, Música para ouvir pastas de áudio (com 10 min em segundo plano) e Papel de Parede para personalizar o fundo no celular ou computador.'
      }
    ];

    const PET_ACCESSORIES = [
      { id: 'fita_ouro', name: 'Fita de Campeão', cost: 15, badge: '🎗️' },
      { id: 'oculos_pro', name: 'Óculos Tático', cost: 20, badge: '🕶️' },
      { id: 'manto_sombra', name: 'Manto Sombrio', cost: 25, badge: '🧥' },
      { id: 'colar_cristal', name: 'Amuleto de Cristal', cost: 35, badge: '💎' },
      { id: 'coroa_soberano', name: 'Coroa do Soberano', cost: 50, badge: '👑' }
    ];

    // =========================================================================
    // 4. PORTRAIT & ITEM VISUAL RENDERERS (SAFE SVG + CUSTOM URL FALLBACK)
    // =========================================================================
    function getRoutePalette(route) {
      if (route === 'Rota Superior') return { a: '#451a03', b: '#92400e', accent: '#fbbf24', tag: 'CLASH' };
      if (route === 'Selva') return { a: '#022c22', b: '#047857', accent: '#34d399', tag: 'JUNGLE' };
      if (route === 'Meio') return { a: '#2e1065', b: '#6d28d9', accent: '#c084fc', tag: 'MID' };
      if (route === 'Atirador') return { a: '#422006', b: '#b45309', accent: '#fde047', tag: 'FARM' };
      return { a: '#082f49', b: '#0369a1', accent: '#38bdf8', tag: 'ROAM' };
    }

    function buildHeroSvgFallback(hero) {
      const pal = getRoutePalette(hero.route);
      const initials = String(hero.name || 'HK')
        .split(/\s+/)
        .map(w => w[0] || '')
        .join('')
        .slice(0, 2)
        .toUpperCase();
      const safeName = String(hero.name || 'Herói').replace(/[<>&"]/g, '');
      const svg = `
        <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 240 150" width="240" height="150">
          <defs>
            <linearGradient id="g" x1="0" y1="0" x2="1" y2="1">
              <stop offset="0%" stop-color="${pal.a}" />
              <stop offset="100%" stop-color="${pal.b}" />
            </linearGradient>
          </defs>
          <rect width="240" height="150" rx="14" fill="url(#g)" />
          <circle cx="120" cy="60" r="34" fill="rgba(7,9,15,0.48)" stroke="${pal.accent}" stroke-width="2.5" />
          <text x="120" y="69" text-anchor="middle" fill="#ffffff" font-family="Cinzel, Georgia, serif" font-size="25" font-weight="900">${initials}</text>
          <text x="120" y="118" text-anchor="middle" fill="${pal.accent}" font-family="Inter, sans-serif" font-size="14" font-weight="800">${safeName}</text>
          <text x="120" y="137" text-anchor="middle" fill="#e2e8f0" font-family="Inter, sans-serif" font-size="10" font-weight="700">${pal.tag} • HOK BR</text>
        </svg>
      `.trim();
      return `data:image/svg+xml;utf8,${encodeURIComponent(svg)}`;
    }

    function renderHeroPortrait(hero, sizeClass = 'h-36 w-full', roundedClass = 'rounded-xl') {
      try {
        const customUrl = customPortraits[hero.id];
        const fallbackSrc = buildHeroSvgFallback(hero);
        const imgSrc = customUrl || fallbackSrc;
        return `
          <div class="relative ${sizeClass} ${roundedClass} overflow-hidden border border-gold-500/35 bg-slate-950 select-none shrink-0">
            <img
              src="${imgSrc}"
              alt="${hero.name}"
              loading="lazy"
              onerror="this.onerror=null; this.src='${fallbackSrc}';"
              class="w-full h-full object-cover object-top"
            />
          </div>
        `;
      } catch (err) {
        return `<div class="${sizeClass} ${roundedClass} bg-slate-900 flex items-center justify-center text-xs font-bold text-gold-300">${hero.name}</div>`;
      }
    }

    function renderItemPortrait(item, sizeClass = 'w-11 h-11', roundedClass = 'rounded-xl', iconSizeClass = 'text-lg') {
      try {
        const customUrl = customItemPhotos[item.id];
        if (customUrl) {
          return `
            <div class="relative ${sizeClass} ${roundedClass} overflow-hidden border border-gold-400/45 bg-slate-950 shrink-0">
              <img
                src="${customUrl}"
                alt="${item.name}"
                loading="lazy"
                onerror="this.onerror=null; this.style.display='none'; if (this.nextElementSibling) this.nextElementSibling.style.display='flex';"
                class="w-full h-full object-cover"
              />
              <div style="display:none; color:${item.accent}" class="w-full h-full items-center justify-center">
                <i class="fa-solid ${item.icon} ${iconSizeClass}"></i>
              </div>
            </div>
          `;
        }
        return `
          <div class="${sizeClass} ${roundedClass} flex items-center justify-center border border-gold-400/30 bg-slate-950 shrink-0" style="color:${item.accent}">
            <i class="fa-solid ${item.icon} ${iconSizeClass}"></i>
          </div>
        `;
      } catch (err) {
        return `<div class="${sizeClass} ${roundedClass} bg-slate-900 flex items-center justify-center text-xs font-bold text-gold-300">${item.name}</div>`;
      }
    }

    // =========================================================================
    // 5. XP, LEVELING, DAILY RESET & NAVIGATION
    // =========================================================================
    function getXpNeededForLevel(level) {
      return 100 + Math.max(0, level - 1) * 50;
    }

    function getRankBadgeLabel(level) {
      if (level >= 20) return 'Soberano Nv.20+';
      if (level >= 12) return 'Grão-Mestre';
      if (level >= 6) return 'Mestre Tático';
      if (level >= 3) return 'Ouro Estratégico';
      return 'Bronze Tático';
    }

    function checkDailyResetIfNeeded() {
      try {
        const today = new Date().toDateString();
        if (state.dayStamp !== today) {
          state.dayStamp = today;
          state.readByTab = {};
          state.claimedByTab = {};
          saveState();
          showToast('Novo dia! Suas missões diárias de estudo (+50 XP por aba) foram resetadas.');
        }
      } catch (err) {
        surfaceRuntimeError('verificação de reset diário');
      }
    }

    function grantXP(amount, reason = '') {
      try {
        const gained = Math.max(0, Math.floor(Number(amount) || 0));
        if (gained <= 0) return;

        const wasBelow20 = state.level < 20;
        state.xp += gained;
        state.totalXp += gained;

        let leveledUpCount = 0;
        while (state.xp >= getXpNeededForLevel(state.level)) {
          state.xp -= getXpNeededForLevel(state.level);
          state.level += 1;
          leveledUpCount += 1;
          if (state.pet.unlocked) {
            state.pet.meat += 1;
          }
        }

        if (wasBelow20 && state.level >= 20) {
          state.pet.unlocked = true;
          showToast('Parabéns! Você atingiu o Nível 20 e desbloqueou o Companheiro (Pet)!', 5500);
        } else if (leveledUpCount > 0) {
          showToast(`Subiu para o Nível ${state.level}! ${reason ? '• ' + reason : ''}`);
        } else if (reason) {
          showToast(`+${gained} XP • ${reason}`);
        }

        saveState();
      } catch (err) {
        surfaceRuntimeError('atualização de XP');
      }
    }

    function trackTabStudy(tabId, itemKey) {
      try {
        checkDailyResetIfNeeded();
        if (!state.readByTab[tabId]) state.readByTab[tabId] = [];
        if (!state.readByTab[tabId].includes(itemKey)) {
          state.readByTab[tabId].push(itemKey);
          saveState();
        }
        refreshStudyClaimBar();
      } catch (err) {}
    }

    function refreshStudyClaimBar() {
      try {
        const bar = document.getElementById('study-claim-bar');
        if (!bar) return;
        const tab = state.activeTab;
        const count = (state.readByTab[tab] || []).length;
        const alreadyClaimed = Boolean(state.claimedByTab[tab]);

        if (count >= 5 && !alreadyClaimed) {
          const countEl = document.getElementById('study-interactions-count');
          if (countEl) countEl.textContent = String(count);
          bar.classList.remove('hidden');
        } else {
          bar.classList.add('hidden');
        }
      } catch (err) {}
    }

    function claimDailyStudyXP() {
      try {
        const tab = state.activeTab;
        const count = (state.readByTab[tab] || []).length;
        if (count < 5 || state.claimedByTab[tab]) return;
        state.claimedByTab[tab] = true;
        grantXP(50, 'Confirmação de estudo diário');
        refreshStudyClaimBar();
      } catch (err) {}
    }

    function selectTab(tabId, pushHistory = true) {
      try {
        if (!TABS_LIST.some(t => t.id === tabId)) return;
        if (pushHistory && state.history[state.history.length - 1] !== tabId) {
          state.history.push(tabId);
          if (state.history.length > 40) state.history.shift();
        }
        state.activeTab = tabId;
        saveState();
        renderTabsBar();
        renderCurrentTab();
        refreshStudyClaimBar();
        try {
          window.scrollTo({ top: 0, behavior: 'smooth' });
        } catch (e) {
          window.scrollTo(0, 0);
        }
      } catch (err) {
        surfaceRuntimeError('troca de aba');
      }
    }

    function navigateBackSafely() {
      try {
        if (document.body.classList.contains('inspect-wallpaper')) {
          toggleWallpaperInspection(false);
          return;
        }
        const modal = document.getElementById('center-modal');
        if (modal && !modal.classList.contains('hidden')) {
          closeCenterModal();
          return;
        }
        const koala = document.getElementById('koala-modal');
        if (koala && !koala.classList.contains('hidden')) {
          closeKoalaModal(false);
          return;
        }
        if (state.history.length > 1) {
          state.history.pop();
          const prev = state.history[state.history.length - 1] || 'inicio';
          selectTab(prev, false);
        } else if (state.activeTab !== 'inicio') {
          selectTab('inicio', false);
        } else {
          showToast('Você já está na aba Início (sem sair do site).');
        }
      } catch (err) {
        selectTab('inicio', false);
      }
    }

    function renderTabsBar() {
      try {
        const bar = document.getElementById('tabs-bar');
        if (!bar) return;
        bar.innerHTML = TABS_LIST.map(t => {
          const active = state.activeTab === t.id;
          return `
            <button
              type="button"
              onclick="selectTab('${t.id}')"
              class="px-3 py-1.5 rounded-xl text-xs font-bold border flex items-center gap-1.5 whitespace-nowrap transition ${
                active
                  ? 'nav-tab-active'
                  : 'bg-slate-900/80 text-slate-300 border-slate-700/80 hover:border-gold-400/50 hover:text-gold-200'
              }"
            >
              <i class="fa-solid ${t.icon} text-[11px]"></i>
              <span>${t.label}</span>
            </button>
          `;
        }).join('');
      } catch (err) {}
    }

    function refreshHUD() {
      try {
        const cap = getXpNeededForLevel(state.level);
        const pct = Math.min(100, Math.max(0, (state.xp / cap) * 100));

        setText('hud-level', String(state.level));
        setText('hud-tier-badge', getRankBadgeLabel(state.level));
        setText('hud-xp', String(state.xp));
        setText('hud-xp-cap', String(cap));
        setText('hud-total-xp', String(state.totalXp));
        setText('hud-saved-badge', String(state.savedNotes.length));

        const fill = document.getElementById('hud-xp-fill');
        if (fill) fill.style.width = `${pct}%`;

        const petEmoji = document.getElementById('hud-pet-emoji');
        const petText = document.getElementById('hud-pet-text');
        const petBtn = document.getElementById('hud-pet-button');

        if (state.level >= 20) {
          state.pet.unlocked = true;
          if (petEmoji) petEmoji.textContent = state.pet.name ? '🦁' : '🥚';
          if (petText) petText.textContent = state.pet.name ? state.pet.name : 'Escolher Pet';
          if (petBtn) petBtn.title = 'Abrir Companheiro (Desbloqueado no Nível 20)';
        } else {
          if (petEmoji) petEmoji.textContent = '🔒';
          if (petText) petText.textContent = `Pet Nv.20 (${state.level}/20)`;
          if (petBtn) petBtn.title = `Bloqueado até o Nível 20 (Atual: Nível ${state.level})`;
        }
      } catch (err) {}
    }

    function updateDailyCountdown() {
      try {
        const now = new Date();
        const midnight = new Date(now.getFullYear(), now.getMonth(), now.getDate() + 1, 0, 0, 0);
        const diff = Math.max(0, Math.floor((midnight - now) / 1000));
        const h = String(Math.floor(diff / 3600)).padStart(2, '0');
        const m = String(Math.floor((diff % 3600) / 60)).padStart(2, '0');
        const s = String(diff % 60).padStart(2, '0');
        setText('hud-daily-countdown', `${h}:${m}:${s}`);
      } catch (err) {}
    }

    // =========================================================================
    // 6. TAB RENDERERS (ALL 10 TABS)
    // =========================================================================
    function renderCurrentTab() {
      const container = document.getElementById('active-tab-container');
      if (!container) return;

      try {
        switch (state.activeTab) {
          case 'herois':
            container.innerHTML = buildHeroesTabHTML();
            break;
          case 'tierlist':
            container.innerHTML = buildTierListTabHTML();
            break;
          case 'rotas':
            container.innerHTML = buildRotasTabHTML();
            break;
          case 'builds':
            container.innerHTML = buildItemsTabHTML();
            break;
          case 'busca_build':
            container.innerHTML = buildExactSearchTabHTML();
            break;
          case 'treino':
            container.innerHTML = buildTreinoTabHTML();
            break;
          case 'anotacoes':
            container.innerHTML = buildAnotacoesTabHTML();
            break;
          case 'musica':
            container.innerHTML = buildMusicaTabHTML();
            break;
          case 'papel_parede':
            container.innerHTML = buildWallpaperTabHTML();
            break;
          case 'inicio':
          default:
            container.innerHTML = buildInicioTabHTML();
            break;
        }
      } catch (err) {
        surfaceRuntimeError('renderização de aba');
        container.innerHTML = `
          <div class="hok-panel rounded-2xl p-6 border border-rose-500/40 text-center space-y-3">
            <h3 class="font-bold text-rose-300 text-base">Falha ao exibir esta aba</h3>
            <p class="text-xs sm:text-sm text-slate-300">Ocorreu um erro inesperado ao montar a visualização. Você pode voltar ao Início com segurança.</p>
            <button type="button" onclick="selectTab('inicio')" class="px-4 py-2 rounded-xl bg-gold-500 text-obsidian font-extrabold text-xs sm:text-sm">
              Voltar ao Início
            </button>
          </div>
        `;
      }
    }

    // --- TAB 1: HERÓIS ---
    function getDisplayedHeroes() {
      const q = normalizeText(heroSearchQuery);
      if (q) {
        return HEROES_DATA.filter(h =>
          normalizeText(h.name).includes(q) ||
          normalizeText(h.cnName).includes(q) ||
          normalizeText(h.route).includes(q) ||
          normalizeText(h.role).includes(q)
        );
      }
      if (heroLaneFilter === 'Aleatórios') {
        const shuffled = [...HEROES_DATA].sort(() => Math.random() - 0.5);
        return shuffled.slice(0, 6);
      }
      return HEROES_DATA.filter(h => h.route === heroLaneFilter);
    }

    function buildHeroesTabHTML() {
      const lanes = ['Aleatórios', 'Rota Superior', 'Selva', 'Meio', 'Atirador', 'Suporte'];
      const list = getDisplayedHeroes();

      return `
        <section class="space-y-5">
          <div class="hok-panel rounded-2xl p-5 flex flex-col md:flex-row md:items-center justify-between gap-4">
            <div>
              <h2 class="font-display font-bold text-xl sm:text-2xl gold-title">Heróis do Servidor Brasileiro (2026)</h2>
              <p class="text-xs sm:text-sm text-slate-300 mt-1">
                Ao abrir, exibe heróis aleatórios. Selecione uma das 5 rotas ou clique em um herói para ver história, passiva, habilidades, prioridade e quando escolher.
              </p>
            </div>
            <div class="flex flex-wrap gap-2">
              <button type="button" onclick="randomizeHeroesView()" class="px-3.5 py-2 rounded-xl bg-cyan-500/20 hover:bg-cyan-500/30 border border-cyan-400/40 text-cyan-200 text-xs font-bold flex items-center gap-1.5">
                <i class="fa-solid fa-shuffle"></i> Sortear Aleatórios
              </button>
            </div>
          </div>

          <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3">
            <div class="flex flex-wrap gap-2">
              ${lanes.map(l => `
                <button
                  type="button"
                  onclick="setHeroLane('${l}')"
                  class="px-3.5 py-2 rounded-xl text-xs sm:text-sm font-bold border transition ${
                    heroLaneFilter === l && !heroSearchQuery
                      ? 'bg-gradient-to-r from-gold-400 to-amber-500 text-obsidian border-gold-300'
                      : 'bg-slate-900/90 text-slate-300 border-slate-700 hover:border-gold-400'
                  }"
                >
                  ${l}
                </button>
              `).join('')}
            </div>

            <input
              type="text"
              value="${heroSearchQuery}"
              oninput="onHeroSearchInput(this.value)"
              placeholder="Buscar herói ou função..."
              class="px-3.5 py-2 rounded-xl bg-slate-950/90 border border-slate-700 focus:border-gold-400 text-xs sm:text-sm text-white focus:outline-none w-full sm:w-64"
            />
          </div>

          ${list.length === 0 ? `
            <div class="hok-panel rounded-2xl p-6 text-center text-sm text-slate-300">
              Nenhum herói encontrado para "<strong>${heroSearchQuery}</strong>".
            </div>
          ` : `
            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-4">
              ${list.map(h => `
                <article
                  onclick="openHeroDetail('${h.id}')"
                  class="hok-card rounded-2xl p-4 cursor-pointer flex flex-col justify-between gap-3"
                >
                  <div class="space-y-3">
                    <div class="relative">
                      ${renderHeroPortrait(h, 'h-36 w-full', 'rounded-xl')}
                      <span class="absolute top-2 left-2 px-2 py-0.5 rounded-md bg-slate-950/85 border border-gold-400/35 text-[10px] font-bold text-gold-300">
                        ${h.route}
                      </span>
                    </div>
                    <div>
                      <div class="flex items-center justify-between gap-2">
                        <h3 class="font-display font-bold text-base sm:text-lg text-white">${h.name}</h3>
                        <span class="text-[11px] text-cyan-300 font-semibold">${h.cnName}</span>
                      </div>
                      <p class="text-xs font-bold text-gold-300 mt-0.5">${h.role}</p>
                      <p class="text-xs text-slate-300 mt-1.5 line-clamp-2">${h.style}</p>
                    </div>
                  </div>
                  <div class="pt-2 border-t border-slate-800 flex items-center justify-between text-xs text-cyan-300 font-bold">
                    <span>Ver ficha completa</span>
                    <i class="fa-solid fa-arrow-up-right-from-square"></i>
                  </div>
                </article>
              `).join('')}
            </div>
          `}
        </section>
      `;
    }

    function setHeroLane(lane) {
      heroSearchQuery = '';
      heroLaneFilter = lane;
      trackTabStudy('herois', `lane_${lane}`);
      renderCurrentTab();
    }

    function randomizeHeroesView() {
      heroSearchQuery = '';
      heroLaneFilter = 'Aleatórios';
      trackTabStudy('herois', `rand_${Date.now()}`);
      renderCurrentTab();
    }

    function onHeroSearchInput(val) {
      heroSearchQuery = val;
      renderCurrentTab();
    }

    function openHeroDetail(heroId) {
      const h = HEROES_DATA.find(x => x.id === heroId);
      if (!h) return;
      trackTabStudy('herois', h.id);
      const customUrl = customPortraits[h.id] || '';

      openCenterModal(`${h.name} (${h.cnName})`, `
        <div class="space-y-4">
          <div class="flex flex-col sm:flex-row gap-4 items-start">
            ${renderHeroPortrait(h, 'h-40 w-full sm:w-52', 'rounded-2xl')}
            <div class="space-y-2 flex-1">
              <div class="flex flex-wrap items-center gap-2">
                <span class="px-2.5 py-0.5 rounded-full bg-gold-500/20 text-gold-300 text-xs font-bold">${h.route}</span>
                <span class="text-xs font-bold text-cyan-300">${h.role}</span>
              </div>
              <p class="text-xs sm:text-sm text-slate-200 leading-relaxed"><strong>Estilo:</strong> ${h.style}</p>
              <p class="text-xs sm:text-sm text-slate-300 leading-relaxed"><strong>História:</strong> ${h.lore}</p>
            </div>
          </div>

          <div class="p-3 rounded-xl bg-slate-900/90 border border-slate-700/80 space-y-2.5">
            <div class="flex items-center justify-between gap-2">
              <label class="block text-[11px] font-bold text-cyan-300 uppercase">
                <i class="fa-solid fa-lock mr-1 text-gold-400"></i> Alterar Foto do Herói (Senha: gemini@2026)
              </label>
              ${photoAdminUnlocked ? `
                <button type="button" onclick="lockPhotoAdminSession()" class="text-[11px] text-amber-300 hover:underline font-semibold">
                  Bloquear Sessão
                </button>
              ` : ''}
            </div>
            <input
              id="hero-admin-pass-input"
              type="password"
              placeholder="${photoAdminUnlocked ? 'Sessão liberada (ou digite gemini@2026)' : 'Digite a senha gemini@2026...'}"
              class="w-full px-3 py-2 rounded-lg bg-slate-950 border border-slate-700 text-xs text-white focus:border-cyan-400 focus:outline-none"
            />
            <div class="flex flex-col sm:flex-row gap-2">
              <input
                id="hero-custom-url-input"
                type="url"
                value="${customUrl}"
                placeholder="Cole link direto da imagem (ex.: https://.../heroi.png)..."
                class="flex-1 px-3 py-2 rounded-lg bg-slate-950 border border-slate-700 text-xs text-white focus:border-gold-400 focus:outline-none"
              />
              <button
                type="button"
                onclick="saveCustomPortrait('${h.id}', document.getElementById('hero-custom-url-input')?.value || '', document.getElementById('hero-admin-pass-input')?.value || '')"
                class="px-3.5 py-2 rounded-lg bg-gold-500 text-obsidian text-xs font-extrabold whitespace-nowrap"
              >
                Salvar Foto
              </button>
              <label class="px-3.5 py-2 rounded-lg bg-cyan-500/20 hover:bg-cyan-500/30 border border-cyan-400/40 text-cyan-200 text-xs font-extrabold whitespace-nowrap cursor-pointer text-center">
                Enviar Arquivo
                <input type="file" accept="image/*" onchange="handleHeroPhotoFileChange(event, '${h.id}')" class="hidden" />
              </label>
              ${customUrl ? `
                <button
                  type="button"
                  onclick="saveCustomPortrait('${h.id}', '', document.getElementById('hero-admin-pass-input')?.value || '')"
                  class="px-3 py-2 rounded-lg bg-slate-800 hover:bg-rose-500/20 text-rose-300 text-xs font-bold whitespace-nowrap"
                >
                  Restaurar
                </button>
              ` : ''}
            </div>
          </div>

          <div class="p-3.5 rounded-xl bg-cyan-950/35 border border-cyan-500/30">
            <p class="text-xs font-extrabold uppercase text-cyan-300 mb-1">Passiva</p>
            <p class="text-xs sm:text-sm text-slate-200">${h.passive}</p>
          </div>

          <div class="space-y-2">
            <p class="text-xs font-extrabold uppercase text-gold-400">Habilidades</p>
            ${h.skills.map(s => `
              <div class="p-3 rounded-xl bg-slate-900/90 border border-slate-800 text-xs sm:text-sm text-slate-200">${s}</div>
            `).join('')}
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
            <div class="p-3.5 rounded-xl bg-amber-950/30 border border-amber-500/30">
              <p class="text-xs font-extrabold uppercase text-amber-300 mb-1">Prioridade de Evolução</p>
              <p class="text-xs sm:text-sm text-slate-200">${h.priority}</p>
            </div>
            <div class="p-3.5 rounded-xl bg-emerald-950/30 border border-emerald-500/30">
              <p class="text-xs font-extrabold uppercase text-emerald-300 mb-1">Quando Escolher</p>
              <p class="text-xs sm:text-sm text-slate-200">${h.whenPick}</p>
            </div>
          </div>
        </div>
      `);
    }

    // --- TAB 2: TIER LIST (S+, S, A, B, C + BR vs CN + AUGRAN IN SELVA) ---
    function renderTierRows(ranksObj, badgeStyles, filterNorm) {
      const bandLabels = {
        'S+': 'Meta Dominante',
        'S': 'Forte no Meta',
        'A': 'Sólido / Viável',
        'B': 'Situacional',
        'C': 'Nicho'
      };
      return Object.entries(ranksObj).map(([tier, names]) => {
        const filtered = filterNorm
          ? names.filter(n => normalizeText(n).includes(filterNorm))
          : names;
        if (filterNorm && filtered.length === 0) return '';
        return `
          <div class="flex flex-col sm:flex-row sm:items-center gap-2.5 p-3 rounded-xl bg-slate-950/85 border border-slate-800">
            <div class="flex items-center gap-2 shrink-0 sm:w-44">
              <span class="w-11 h-8 rounded-lg flex items-center justify-center font-display font-black text-xs ${badgeStyles[tier] || ''}">
                ${tier}
              </span>
              <span class="text-[11px] font-bold text-slate-400">${bandLabels[tier] || ''}</span>
            </div>
            <div class="flex flex-wrap gap-1.5">
              ${filtered.map(n => {
                const pureName = n.split(' (')[0];
                const heroMatch = HEROES_DATA.find(h => normalizeText(h.name) === normalizeText(pureName));
                return `
                  <span class="px-2.5 py-1 rounded-lg bg-slate-800/95 border border-gold-500/25 text-xs font-semibold text-slate-100 inline-flex items-center gap-1.5">
                    ${heroMatch ? renderHeroPortrait(heroMatch, 'w-5 h-5', 'rounded-full') : '<span class="w-2 h-2 rounded-full bg-gold-400"></span>'}
                    <span>${n}</span>
                  </span>
                `;
              }).join('')}
            </div>
          </div>
        `;
      }).join('');
    }

    function buildTierListTabHTML() {
      const lanes = ['Rota Superior', 'Selva', 'Meio', 'Atirador', 'Suporte'];
      const laneData = TIER_LIST_DATA[tierLaneFilter] || TIER_LIST_DATA['Rota Superior'];
      const ranks = tierServerMode === 'CN' ? laneData.cn : laneData.br;
      const filterNorm = normalizeText(tierSearchQuery);

      const badgeStyles = {
        'S+': 'bg-gradient-to-r from-rose-600 to-amber-500 text-white',
        'S': 'bg-amber-500/20 text-amber-300 border border-amber-400/50',
        'A': 'bg-cyan-500/20 text-cyan-300 border border-cyan-400/40',
        'B': 'bg-emerald-500/20 text-emerald-300 border border-emerald-400/40',
        'C': 'bg-slate-800 text-slate-300 border border-slate-600'
      };

      return `
        <section class="space-y-5">
          <div class="hok-panel rounded-2xl p-5 flex flex-col lg:flex-row lg:items-center justify-between gap-4">
            <div>
              <div class="flex flex-wrap items-center gap-2">
                <h2 class="font-display font-bold text-xl sm:text-2xl gold-title">Tier List • Servidor BR &amp; Meta Chinês (KPL)</h2>
                <span class="px-2.5 py-0.5 rounded-full bg-cyan-500/15 border border-cyan-400/35 text-[11px] font-bold text-cyan-300">
                  ${laneData.laneCode}
                </span>
              </div>
              <p class="text-xs sm:text-sm text-slate-300 mt-1">
                Organizado nas faixas S+, S, A, B e C por rota. Augran posicionado na Selva e destaques da Rota Superior no topo.
              </p>
            </div>
            <div class="flex flex-wrap items-center gap-2">
              <button
                type="button"
                onclick="setTierServer('BR')"
                class="px-3.5 py-2 rounded-xl text-xs font-extrabold border transition ${
                  !tierCompareSideBySide && tierServerMode === 'BR'
                    ? 'bg-emerald-500 text-obsidian border-emerald-300'
                    : 'bg-slate-900 text-slate-300 border-slate-700'
                }"
              >
                🇧🇷 Servidor BR
              </button>
              <button
                type="button"
                onclick="setTierServer('CN')"
                class="px-3.5 py-2 rounded-xl text-xs font-extrabold border transition ${
                  !tierCompareSideBySide && tierServerMode === 'CN'
                    ? 'bg-rose-500 text-white border-rose-300'
                    : 'bg-slate-900 text-slate-300 border-slate-700'
                }"
              >
                🇨🇳 Rank Chinês
              </button>
              <button
                type="button"
                onclick="toggleTierCompare()"
                class="px-3.5 py-2 rounded-xl text-xs font-extrabold border transition ${
                  tierCompareSideBySide
                    ? 'bg-gold-500 text-obsidian border-gold-300'
                    : 'bg-slate-900 text-gold-300 border-gold-500/40'
                }"
              >
                <i class="fa-solid fa-columns mr-1"></i> BR x CN
              </button>
            </div>
          </div>

          <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3">
            <div class="flex flex-wrap gap-2">
              ${lanes.map(l => `
                <button
                  type="button"
                  onclick="setTierLane('${l}')"
                  class="px-3.5 py-2 rounded-xl text-xs sm:text-sm font-bold border transition ${
                    tierLaneFilter === l
                      ? 'bg-gradient-to-r from-gold-400 to-amber-500 text-obsidian border-gold-300'
                      : 'bg-slate-900/90 text-slate-300 border-slate-700 hover:border-gold-400'
                  }"
                >
                  ${l}
                </button>
              `).join('')}
            </div>

            <input
              type="text"
              value="${tierSearchQuery}"
              oninput="onTierFilterInput(this.value)"
              placeholder="Filtrar herói..."
              class="px-3.5 py-2 rounded-xl bg-slate-950/90 border border-slate-700 focus:border-gold-400 text-xs sm:text-sm text-white focus:outline-none w-full sm:w-52"
            />
          </div>

          ${tierCompareSideBySide ? `
            <div class="grid grid-cols-1 lg:grid-cols-2 gap-4">
              <div class="hok-card rounded-2xl p-5 space-y-3">
                <div class="flex items-center justify-between border-b border-slate-800 pb-2.5">
                  <h3 class="font-bold text-base text-emerald-300">🇧🇷 ${tierLaneFilter} — BR</h3>
                  <span class="text-[11px] text-slate-400">2026</span>
                </div>
                <div class="space-y-2">${renderTierRows(laneData.br, badgeStyles, filterNorm)}</div>
              </div>
              <div class="hok-card rounded-2xl p-5 space-y-3">
                <div class="flex items-center justify-between border-b border-slate-800 pb-2.5">
                  <h3 class="font-bold text-base text-rose-300">🇨🇳 ${tierLaneFilter} — China (KPL)</h3>
                  <span class="text-[11px] text-slate-400">2026</span>
                </div>
                <div class="space-y-2">${renderTierRows(laneData.cn, badgeStyles, filterNorm)}</div>
              </div>
            </div>
          ` : `
            <div class="hok-card rounded-2xl p-5 space-y-3">
              <div class="flex flex-wrap items-center justify-between gap-2 border-b border-slate-800 pb-3">
                <h3 class="font-bold text-base sm:text-lg text-white">
                  ${tierLaneFilter} — ${tierServerMode === 'CN' ? 'Rank Chinês (KPL)' : 'Servidor Brasileiro'}
                </h3>
                <span class="text-xs text-cyan-300 font-semibold">${laneData.metaStats}</span>
              </div>
              <div class="space-y-2.5">${renderTierRows(ranks, badgeStyles, filterNorm)}</div>
            </div>
          `}

          <div class="hok-panel rounded-2xl p-4 text-xs sm:text-sm text-slate-300 leading-relaxed">
            <strong class="text-gold-300">Análise do Meta:</strong> ${laneData.summary}
          </div>
        </section>
      `;
    }

    function setTierLane(lane) {
      tierLaneFilter = lane;
      trackTabStudy('tierlist', `lane_${lane}`);
      renderCurrentTab();
    }

    function setTierServer(mode) {
      tierCompareSideBySide = false;
      tierServerMode = mode;
      trackTabStudy('tierlist', `server_${mode}`);
      renderCurrentTab();
    }

    function toggleTierCompare() {
      tierCompareSideBySide = !tierCompareSideBySide;
      trackTabStudy('tierlist', 'compare');
      renderCurrentTab();
    }

    function onTierFilterInput(val) {
      tierSearchQuery = val;
      renderCurrentTab();
    }

    // --- TAB 3: ROTAS ---
    function buildRotasTabHTML() {
      return `
        <section class="space-y-5">
          <div class="hok-panel rounded-2xl p-5">
            <h2 class="font-display font-bold text-xl sm:text-2xl gold-title">Guia Competitivo &amp; Top Servidor por Rota</h2>
            <p class="text-xs sm:text-sm text-slate-300 mt-1">
              Clique em qualquer uma das 5 rotas para abrir a tela completa com funcionamento, objetivo principal, erros comuns, comportamento em TF, comunicação, foco de alvo e evolução.
            </p>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-4">
            ${LANES_GUIDE_DATA.map(lane => `
              <article onclick="openLaneGuideModal('${lane.name}')" class="hok-card rounded-2xl p-5 cursor-pointer flex flex-col justify-between gap-4">
                <div class="space-y-2.5">
                  <div class="flex items-center justify-between">
                    <span class="px-2.5 py-0.5 rounded-full bg-gold-500/20 text-gold-300 text-[11px] font-extrabold border border-gold-400/40">${lane.code}</span>
                    <i class="fa-solid fa-compass text-cyan-400"></i>
                  </div>
                  <h3 class="font-display font-bold text-lg text-white">${lane.name}</h3>
                  <p class="text-xs text-slate-300 leading-relaxed line-clamp-3"><strong>Objetivo:</strong> ${lane.objective}</p>
                  <p class="text-xs text-amber-200/90 line-clamp-2"><strong>Função:</strong> ${lane.coreRole}</p>
                </div>
                <div class="pt-3 border-t border-slate-800 flex items-center justify-between text-xs font-bold text-cyan-300">
                  <span>Abrir guia completo da rota</span>
                  <i class="fa-solid fa-arrow-right"></i>
                </div>
              </article>
            `).join('')}
          </div>
        </section>
      `;
    }

    function openLaneGuideModal(laneName) {
      const lane = LANES_GUIDE_DATA.find(l => l.name === laneName);
      if (!lane) return;
      trackTabStudy('rotas', lane.name);

      openCenterModal(`${lane.name} (${lane.code}) — Guia Completo`, `
        <div class="space-y-4">
          <div class="p-4 rounded-xl bg-slate-950/90 border border-gold-500/30 space-y-2">
            <p class="text-xs font-extrabold uppercase text-gold-400">Objetivo Principal</p>
            <p class="text-xs sm:text-sm text-slate-200 leading-relaxed">${lane.objective}</p>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
            <div class="p-4 rounded-xl bg-cyan-950/35 border border-cyan-500/30 space-y-1.5">
              <p class="text-xs font-extrabold uppercase text-cyan-300">Função Fundamental</p>
              <p class="text-xs sm:text-sm text-slate-200 leading-relaxed">${lane.coreRole}</p>
            </div>
            <div class="p-4 rounded-xl bg-rose-950/30 border border-rose-500/30 space-y-1.5">
              <p class="text-xs font-extrabold uppercase text-rose-300">Por Que Jogadores Não Se Destacam</p>
              <p class="text-xs sm:text-sm text-slate-200 leading-relaxed">${lane.whyFail}</p>
            </div>
          </div>

          <div class="p-4 rounded-xl bg-slate-900/90 border border-slate-800 space-y-1.5">
            <p class="text-xs font-extrabold uppercase text-amber-300">Comportamento em Team Fight &amp; Emboscadas</p>
            <p class="text-xs sm:text-sm text-slate-200 leading-relaxed">${lane.tfBehavior}</p>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
            <div class="p-4 rounded-xl bg-purple-950/30 border border-purple-500/30 space-y-1.5">
              <p class="text-xs font-extrabold uppercase text-purple-300">Comunicação &amp; Callouts</p>
              <p class="text-xs sm:text-sm text-slate-200 leading-relaxed">${lane.comms}</p>
            </div>
            <div class="p-4 rounded-xl bg-amber-950/30 border border-amber-500/30 space-y-1.5">
              <p class="text-xs font-extrabold uppercase text-gold-300">Qual Alvo Focar</p>
              <p class="text-xs sm:text-sm text-slate-200 leading-relaxed">${lane.targetPriority}</p>
            </div>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
            <div class="p-4 rounded-xl bg-emerald-950/30 border border-emerald-500/30 space-y-1.5">
              <p class="text-xs font-extrabold uppercase text-emerald-300">O Que Fazer</p>
              <ul class="list-disc list-inside space-y-1 text-xs sm:text-sm text-slate-200">
                ${lane.dos.map(d => `<li>${d}</li>`).join('')}
              </ul>
            </div>
            <div class="p-4 rounded-xl bg-rose-950/30 border border-rose-500/30 space-y-1.5">
              <p class="text-xs font-extrabold uppercase text-rose-300">O Que Não Fazer</p>
              <ul class="list-disc list-inside space-y-1 text-xs sm:text-sm text-slate-200">
                ${lane.donts.map(d => `<li>${d}</li>`).join('')}
              </ul>
            </div>
          </div>

          <div class="p-4 rounded-xl bg-gold-500/10 border border-gold-400/40">
            <p class="text-xs font-extrabold uppercase text-gold-300 mb-1">Como Melhorar na Rota</p>
            <p class="text-xs sm:text-sm text-slate-100 leading-relaxed">${lane.howToImprove}</p>
          </div>
        </div>
      `);
    }

    // --- TAB 4: BUILDS / ITENS ---
    function getDisplayedItems() {
      if (itemCategoryFilter === 'Aleatórios') {
        return [...ITEMS_DATA].sort(() => Math.random() - 0.5).slice(0, 4);
      }
      return ITEMS_DATA.filter(it => it.category === itemCategoryFilter);
    }

    function buildItemsTabHTML() {
      const categories = ['Aleatórios', 'Ataque', 'Defesa', 'Mágico', 'Mobilidade', 'Selva', 'Suporte'];
      const items = getDisplayedItems();

      return `
        <section class="space-y-5">
          <div class="hok-panel rounded-2xl p-5 flex flex-col md:flex-row md:items-center justify-between gap-4">
            <div>
              <h2 class="font-display font-bold text-xl sm:text-2xl gold-title">Builds &amp; Itens (Servidor BR)</h2>
              <p class="text-xs sm:text-sm text-slate-300 mt-1">
                Inicia exibindo itens aleatórios. Escolha uma categoria (Ataque, Defesa, Mágico, Mobilidade, Selva, Suporte) e clique em qualquer item para ver função, uso, quando usar/evitar, como combater e rotas indicadas.
              </p>
            </div>
            <button type="button" onclick="randomizeItemsView()" class="px-3.5 py-2 rounded-xl bg-cyan-500/20 hover:bg-cyan-500/30 border border-cyan-400/40 text-cyan-200 text-xs font-bold flex items-center gap-1.5 self-start md:self-auto">
              <i class="fa-solid fa-shuffle"></i> Sortear Itens
            </button>
          </div>

          <div class="flex flex-wrap gap-2">
            ${categories.map(c => `
              <button
                type="button"
                onclick="setItemCategory('${c}')"
                class="px-3.5 py-2 rounded-xl text-xs sm:text-sm font-bold border transition ${
                  itemCategoryFilter === c
                    ? 'bg-gradient-to-r from-gold-400 to-amber-500 text-obsidian border-gold-300'
                    : 'bg-slate-900/90 text-slate-300 border-slate-700 hover:border-gold-400'
                }"
              >
                ${c}
              </button>
            `).join('')}
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4">
            ${items.map(it => `
              <article onclick="openItemDetail('${it.id}')" class="hok-card rounded-2xl p-4 cursor-pointer flex flex-col justify-between gap-3">
                <div class="space-y-2.5">
                  <div class="flex items-center justify-between">
                    ${renderItemPortrait(it, 'w-11 h-11', 'rounded-xl', 'text-lg')}
                    <span class="px-2 py-0.5 rounded-md bg-slate-900 text-[10px] font-bold text-cyan-300 border border-cyan-500/30">${it.category}</span>
                  </div>
                  <h3 class="font-display font-bold text-base text-white">${it.name}</h3>
                  <p class="text-xs text-slate-300 leading-relaxed line-clamp-3">${it.summary}</p>
                </div>
                <div class="pt-2 border-t border-slate-800 text-[11px] font-bold text-gold-300 flex items-center justify-between">
                  <span>Rotas: ${it.lanes.join(', ')}</span>
                  <i class="fa-solid fa-chevron-right"></i>
                </div>
              </article>
            `).join('')}
          </div>
        </section>
      `;
    }

    function setItemCategory(cat) {
      itemCategoryFilter = cat;
      trackTabStudy('builds', `cat_${cat}`);
      renderCurrentTab();
    }

    function randomizeItemsView() {
      itemCategoryFilter = 'Aleatórios';
      trackTabStudy('builds', `rand_${Date.now()}`);
      renderCurrentTab();
    }

    function openItemDetail(itemId) {
      const it = ITEMS_DATA.find(x => x.id === itemId);
      if (!it) return;
      trackTabStudy('builds', it.id);
      const customItemUrl = customItemPhotos[it.id] || '';

      openCenterModal(`${it.name} — ${it.category}`, `
        <div class="space-y-4">
          <div class="p-4 rounded-xl bg-slate-950/90 border border-gold-500/30 flex items-center gap-4">
            ${renderItemPortrait(it, 'w-14 h-14', 'rounded-2xl', 'text-2xl')}
            <div>
              <span class="text-[11px] font-bold uppercase text-cyan-300">${it.category} • Rotas: ${it.lanes.join(', ')}</span>
              <h4 class="font-display font-bold text-xl text-white">${it.name}</h4>
              <p class="text-xs sm:text-sm text-slate-300 mt-1">${it.summary}</p>
            </div>
          </div>

          <div class="p-3 rounded-xl bg-slate-900/90 border border-slate-700/80 space-y-2.5">
            <div class="flex items-center justify-between gap-2">
              <label class="block text-[11px] font-bold text-cyan-300 uppercase">
                <i class="fa-solid fa-lock mr-1 text-gold-400"></i> Alterar Foto do Item (Senha: gemini@2026)
              </label>
              ${photoAdminUnlocked ? `
                <button type="button" onclick="lockPhotoAdminSession()" class="text-[11px] text-amber-300 hover:underline font-semibold">
                  Bloquear Sessão
                </button>
              ` : ''}
            </div>
            <input
              id="item-admin-pass-input"
              type="password"
              placeholder="${photoAdminUnlocked ? 'Sessão liberada (ou digite gemini@2026)' : 'Digite a senha gemini@2026...'}"
              class="w-full px-3 py-2 rounded-lg bg-slate-950 border border-slate-700 text-xs text-white focus:border-cyan-400 focus:outline-none"
            />
            <div class="flex flex-col sm:flex-row gap-2">
              <input
                id="item-custom-url-input"
                type="url"
                value="${customItemUrl}"
                placeholder="Cole link direto da imagem do item (ex.: https://.../item.png)..."
                class="flex-1 px-3 py-2 rounded-lg bg-slate-950 border border-slate-700 text-xs text-white focus:border-gold-400 focus:outline-none"
              />
              <button
                type="button"
                onclick="saveCustomItemPhoto('${it.id}', document.getElementById('item-custom-url-input')?.value || '', document.getElementById('item-admin-pass-input')?.value || '')"
                class="px-3.5 py-2 rounded-lg bg-gold-500 text-obsidian text-xs font-extrabold whitespace-nowrap"
              >
                Salvar Foto
              </button>
              <label class="px-3.5 py-2 rounded-lg bg-cyan-500/20 hover:bg-cyan-500/30 border border-cyan-400/40 text-cyan-200 text-xs font-extrabold whitespace-nowrap cursor-pointer text-center">
                Enviar Arquivo
                <input type="file" accept="image/*" onchange="handleItemPhotoFileChange(event, '${it.id}')" class="hidden" />
              </label>
              ${customItemUrl ? `
                <button
                  type="button"
                  onclick="saveCustomItemPhoto('${it.id}', '', document.getElementById('item-admin-pass-input')?.value || '')"
                  class="px-3 py-2 rounded-lg bg-slate-800 hover:bg-rose-500/20 text-rose-300 text-xs font-bold whitespace-nowrap"
                >
                  Restaurar
                </button>
              ` : ''}
            </div>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
            <div class="p-3.5 rounded-xl bg-slate-900/90 border border-slate-800">
              <p class="text-xs font-extrabold uppercase text-gold-300 mb-1">Para Que Serve</p>
              <p class="text-xs sm:text-sm text-slate-200">${it.purpose}</p>
            </div>
            <div class="p-3.5 rounded-xl bg-slate-900/90 border border-slate-800">
              <p class="text-xs font-extrabold uppercase text-cyan-300 mb-1">Como Usar</p>
              <p class="text-xs sm:text-sm text-slate-200">${it.howToUse}</p>
            </div>
            <div class="p-3.5 rounded-xl bg-emerald-950/30 border border-emerald-500/30">
              <p class="text-xs font-extrabold uppercase text-emerald-300 mb-1">Quando Usar</p>
              <p class="text-xs sm:text-sm text-slate-200">${it.whenUse}</p>
            </div>
            <div class="p-3.5 rounded-xl bg-rose-950/30 border border-rose-500/30">
              <p class="text-xs font-extrabold uppercase text-rose-300 mb-1">Quando Não Usar</p>
              <p class="text-xs sm:text-sm text-slate-200">${it.whenNotUse}</p>
            </div>
          </div>

          <div class="p-3.5 rounded-xl bg-amber-950/30 border border-amber-500/30">
            <p class="text-xs font-extrabold uppercase text-amber-300 mb-1">Como Combater Quando o Inimigo Usar</p>
            <p class="text-xs sm:text-sm text-slate-200">${it.howToCounter}</p>
          </div>
        </div>
      `);
    }

    // --- TAB 5: PESQUISA DE BUILDS POR NOME (EXACT FULL NAME ONLY) ---
    function buildExactSearchTabHTML() {
      const sampleNames = ['Biron', 'Dharma', 'Mayene', 'Guan Yu', 'Fuzi', 'Augran', 'Pei', 'Angela', 'Mai Shiranui', 'Loong', 'Marco Polo', 'Liu Shan'];

      return `
        <section class="space-y-5">
          <div class="hok-panel rounded-2xl p-5 space-y-3">
            <h2 class="font-display font-bold text-xl sm:text-2xl gold-title">Pesquisa de Builds por Nome</h2>
            <p class="text-xs sm:text-sm text-slate-300">
              Digite o <strong>nome completo exato</strong> do herói do servidor brasileiro e confirme (Enter ou botão). Não há busca automática enquanto digita nem adivinhação de erros/trechos.
            </p>
            <div class="flex flex-wrap gap-1.5 pt-1">
              <span class="text-[11px] text-slate-400 mr-1">Nomes exatos disponíveis:</span>
              ${sampleNames.map(n => `<span class="px-2 py-0.5 rounded bg-slate-900 border border-slate-700 text-[11px] text-gold-300">${n}</span>`).join('')}
            </div>
          </div>

          <form onsubmit="submitExactHeroBuildSearch(event)" class="hok-card rounded-2xl p-5 flex flex-col sm:flex-row gap-3">
            <input
              id="exact-hero-build-input"
              type="text"
              placeholder="Digite o nome completo do herói (ex.: Biron)..."
              class="flex-1 px-4 py-3 rounded-xl bg-slate-950 border border-slate-700 focus:border-gold-400 text-sm text-white focus:outline-none"
            />
            <button
              type="submit"
              class="px-6 py-3 rounded-xl bg-gradient-to-r from-gold-400 to-amber-500 hover:from-gold-300 hover:to-amber-400 text-obsidian font-extrabold text-sm shadow-lg transition active:scale-95"
            >
              Confirmar Busca
            </button>
          </form>

          ${exactBuildError ? `
            <div class="hok-panel rounded-2xl p-5 border border-rose-500/40 text-xs sm:text-sm text-rose-200">
              <i class="fa-solid fa-circle-exclamation mr-1.5 text-rose-400"></i> ${exactBuildError}
            </div>
          ` : ''}

          ${exactBuildResult ? `
            <div class="hok-card rounded-2xl p-5 sm:p-6 space-y-5 border-2 border-gold-400/50">
              <div class="flex flex-col sm:flex-row sm:items-center gap-4 border-b border-slate-800 pb-4">
                ${renderHeroPortrait(exactBuildResult.hero, 'h-24 w-32', 'rounded-2xl')}
                <div class="space-y-1">
                  <div class="flex flex-wrap items-center gap-2">
                    <h3 class="font-display font-bold text-xl text-white">${exactBuildResult.hero.name}</h3>
                    <span class="px-2.5 py-0.5 rounded-full bg-gold-500/20 text-gold-300 text-xs font-bold">${exactBuildResult.hero.route}</span>
                    <span class="text-xs font-semibold text-cyan-300">${exactBuildResult.hero.role}</span>
                  </div>
                  <p class="text-xs sm:text-sm text-slate-200 leading-relaxed">${exactBuildResult.build.summary}</p>
                </div>
              </div>

              <div class="grid grid-cols-1 md:grid-cols-3 gap-4">
                <div class="p-4 rounded-xl bg-slate-950/90 border border-cyan-500/30 space-y-2">
                  <h4 class="font-bold text-sm text-cyan-300 uppercase">Build Tanque</h4>
                  <ul class="space-y-1.5 text-xs sm:text-sm text-slate-200">
                    ${exactBuildResult.build.tank.map((item, idx) => `<li><strong>${idx + 1}.</strong> ${item}</li>`).join('')}
                  </ul>
                </div>

                <div class="p-4 rounded-xl bg-slate-950/90 border border-rose-500/30 space-y-2">
                  <h4 class="font-bold text-sm text-rose-300 uppercase">Build de Dano</h4>
                  <ul class="space-y-1.5 text-xs sm:text-sm text-slate-200">
                    ${exactBuildResult.build.damage.map((item, idx) => `<li><strong>${idx + 1}.</strong> ${item}</li>`).join('')}
                  </ul>
                </div>

                <div class="p-4 rounded-xl bg-slate-950/90 border border-gold-500/30 space-y-2">
                  <h4 class="font-bold text-sm text-gold-300 uppercase">Build Híbrida</h4>
                  <ul class="space-y-1.5 text-xs sm:text-sm text-slate-200">
                    ${exactBuildResult.build.hybrid.map((item, idx) => `<li><strong>${idx + 1}.</strong> ${item}</li>`).join('')}
                  </ul>
                </div>
              </div>
            </div>
          ` : ''}
        </section>
      `;
    }

    function submitExactHeroBuildSearch(event) {
      if (event) event.preventDefault();
      const input = document.getElementById('exact-hero-build-input');
      const typed = (input ? input.value : '').trim();
      const normTyped = normalizeText(typed);

      exactBuildResult = null;
      exactBuildError = '';

      if (!normTyped) {
        exactBuildError = 'Digite o nome completo do herói antes de confirmar a busca.';
        renderCurrentTab();
        return;
      }

      const hero = HEROES_DATA.find(h => normalizeText(h.name) === normTyped);
      const build = hero ? HERO_BUILDS_DATA[normTyped] : null;

      if (!hero || !build) {
        exactBuildError = `Nenhum herói encontrado com o nome completo "${typed}". Digite o nome completo exato do herói no servidor brasileiro.`;
        renderCurrentTab();
        return;
      }

      exactBuildResult = { hero, build };
      trackTabStudy('busca_build', hero.id);
      renderCurrentTab();
    }

    // --- TAB 6: TREINO (AQUECER 15 Q A-E + PROVA 20 Q ESCRITAS) ---
    function prepareAquecerSet() {
      aquecerQuestions = [...AQUECER_BANK]
        .sort(() => Math.random() - 0.5)
        .slice(0, 15);
      aquecerAnswers = {};
      aquecerResult = null;
    }

    function buildTreinoTabHTML() {
      return `
        <section class="space-y-5">
          <div class="hok-panel rounded-2xl p-5">
            <h2 class="font-display font-bold text-xl sm:text-2xl gold-title">Centro de Treino • Aquecer &amp; Prova</h2>
            <p class="text-xs sm:text-sm text-slate-300 mt-1">
              Escolha <strong>Aquecer</strong> (15 questões de A a E, nota de 0 a 10, +20 XP a cada 2 acertos, mínimo 10 XP para 1 acerto e 0 XP para 0 acertos) ou <strong>Prova</strong> (20 questões dissertativas do cenário competitivo, 20 XP por acerto).
            </p>
            <div class="flex flex-wrap gap-3 mt-4">
              <button
                type="button"
                onclick="startTreinoMode('aquecer')"
                class="px-5 py-2.5 rounded-xl text-xs sm:text-sm font-extrabold border transition ${
                  quizMode === 'aquecer'
                    ? 'bg-gradient-to-r from-cyan-400 to-blue-500 text-obsidian border-cyan-200'
                    : 'bg-slate-900 text-cyan-200 border-cyan-500/40 hover:bg-cyan-500/15'
                }"
              >
                🔥 Aquecer (15 Questões • A–E)
              </button>
              <button
                type="button"
                onclick="startTreinoMode('prova')"
                class="px-5 py-2.5 rounded-xl text-xs sm:text-sm font-extrabold border transition ${
                  quizMode === 'prova'
                    ? 'bg-gradient-to-r from-gold-400 to-amber-500 text-obsidian border-gold-200'
                    : 'bg-slate-900 text-gold-300 border-gold-500/40 hover:bg-gold-500/15'
                }"
              >
                🏆 Prova Competitiva (20 Questões Escritas)
              </button>
            </div>
          </div>

          ${quizMode === 'aquecer' ? buildAquecerSectionHTML() : ''}
          ${quizMode === 'prova' ? buildProvaSectionHTML() : ''}
        </section>
      `;
    }

    function startTreinoMode(mode) {
      quizMode = mode;
      trackTabStudy('treino', `mode_${mode}`);
      if (mode === 'aquecer') {
        prepareAquecerSet();
      } else if (mode === 'prova') {
        provaResult = null;
      }
      renderCurrentTab();
    }

    function buildAquecerSectionHTML() {
      if (aquecerResult) {
        return `
          <div class="hok-card rounded-2xl p-6 border-2 border-gold-400 space-y-4 text-center">
            <h3 class="font-display font-bold text-xl sm:text-2xl gold-title">Parabéns! Você terminou o aquecimento!</h3>
            <p class="text-sm sm:text-base text-white">
              Aqui está sua nota: <strong class="text-gold-300 text-xl">${aquecerResult.grade} / 10</strong>
              <span class="block text-xs sm:text-sm text-slate-300 mt-1">
                Acertos: <strong>${aquecerResult.correctCount} de 15</strong> • XP Ganho: <strong class="text-cyan-300">+${aquecerResult.xpEarned} XP</strong>
              </span>
            </p>
            <div class="flex flex-wrap justify-center gap-3 pt-2">
              <button
                type="button"
                onclick="retryAquecerFresh()"
                class="px-5 py-2.5 rounded-xl bg-gradient-to-r from-gold-400 to-amber-500 text-obsidian font-extrabold text-xs sm:text-sm shadow-lg"
              >
                Refazer Aquecimento (Novas Questões)
              </button>
              <button
                type="button"
                onclick="quizMode = null; renderCurrentTab();"
                class="px-4 py-2.5 rounded-xl bg-slate-800 text-slate-200 font-bold text-xs sm:text-sm"
              >
                Voltar à Escolha
              </button>
            </div>
          </div>
        `;
      }

      const letters = ['A', 'B', 'C', 'D', 'E'];
      return `
        <div class="space-y-4">
          ${aquecerQuestions.map((item, idx) => `
            <div class="hok-card rounded-2xl p-4 sm:p-5 space-y-3">
              <p class="font-bold text-xs sm:text-sm text-white">
                <span class="text-gold-400 mr-1.5">Questão ${idx + 1}/15:</span> ${item.q}
              </p>
              <div class="space-y-1.5">
                ${item.opts.map((optText, oIdx) => {
                  const letter = letters[oIdx];
                  const selected = aquecerAnswers[idx] === letter;
                  return `
                    <label class="flex items-start gap-2.5 p-2.5 rounded-xl border cursor-pointer text-xs sm:text-sm transition ${
                      selected
                        ? 'bg-cyan-500/20 border-cyan-400 text-white'
                        : 'bg-slate-950/75 border-slate-800 text-slate-300 hover:border-slate-600'
                    }">
                      <input
                        type="radio"
                        name="aq_${idx}"
                        value="${letter}"
                        ${selected ? 'checked' : ''}
                        onchange="selectAquecerAnswer(${idx}, '${letter}')"
                        class="mt-0.5 accent-cyan-400"
                      />
                      <span><strong>${letter})</strong> ${optText}</span>
                    </label>
                  `;
                }).join('')}
              </div>
            </div>
          `).join('')}

          <div class="flex justify-end">
            <button
              type="button"
              onclick="confirmAquecerQuiz()"
              class="px-6 py-3 rounded-xl bg-gradient-to-r from-gold-400 to-amber-500 hover:from-gold-300 hover:to-amber-400 text-obsidian font-extrabold text-sm shadow-xl transition active:scale-95"
            >
              Confirmar Prova de Aquecimento
            </button>
          </div>
        </div>
      `;
    }

    function selectAquecerAnswer(qIdx, letter) {
      aquecerAnswers[qIdx] = letter;
    }

    function confirmAquecerQuiz() {
      let correctCount = 0;
      aquecerQuestions.forEach((q, idx) => {
        if (aquecerAnswers[idx] === q.ans) correctCount += 1;
      });

      const grade = Number(((correctCount / 15) * 10).toFixed(1));
      let xpEarned = 0;
      if (correctCount === 0) {
        xpEarned = 0;
      } else if (correctCount === 1) {
        xpEarned = 10;
      } else {
        xpEarned = Math.floor(correctCount / 2) * 20;
      }

      aquecerResult = { correctCount, grade, xpEarned };
      if (xpEarned > 0) {
        grantXP(xpEarned, `Aquecimento (${correctCount}/15 acertos)`);
      } else {
        showToast('0 acertos no aquecimento (+0 XP). Refaça para evoluir!');
      }
      renderCurrentTab();
    }

    function retryAquecerFresh() {
      prepareAquecerSet();
      renderCurrentTab();
    }

    function buildProvaSectionHTML() {
      if (provaResult) {
        return `
          <div class="hok-card rounded-2xl p-6 border-2 border-gold-400 space-y-4 text-center">
            <h3 class="font-display font-bold text-xl sm:text-2xl gold-title">Prova Competitiva Concluída!</h3>
            <p class="text-sm sm:text-base text-white">
              Nota: <strong class="text-gold-300 text-xl">${provaResult.grade} / 10</strong>
              <span class="block text-xs sm:text-sm text-slate-300 mt-1">
                Questões Respondidas: <strong>${provaResult.validCount} de 20</strong> • XP Ganho: <strong class="text-cyan-300">+${provaResult.xpEarned} XP</strong>
              </span>
            </p>
            <div class="flex flex-wrap justify-center gap-3 pt-2">
              <button
                type="button"
                onclick="provaResult = null; renderCurrentTab();"
                class="px-5 py-2.5 rounded-xl bg-gradient-to-r from-gold-400 to-amber-500 text-obsidian font-extrabold text-xs sm:text-sm"
              >
                Refazer Prova
              </button>
              <button
                type="button"
                onclick="quizMode = null; renderCurrentTab();"
                class="px-4 py-2.5 rounded-xl bg-slate-800 text-slate-200 font-bold text-xs sm:text-sm"
              >
                Voltar à Escolha
              </button>
            </div>
          </div>
        `;
      }

      return `
        <div class="space-y-4">
          ${PROVA_QUESTIONS.map((promptText, idx) => {
            const val = provaAnswers[idx] || '';
            return `
              <div class="hok-card rounded-2xl p-4 sm:p-5 space-y-2.5">
                <label for="prova_q_${idx}" class="block font-bold text-xs sm:text-sm text-white leading-relaxed">${promptText}</label>
                <textarea
                  id="prova_q_${idx}"
                  rows="3"
                  oninput="onProvaTextInput(${idx}, this.value)"
                  placeholder="Escreva sua resposta tática (curta ou detalhada, sem limite rígido de tamanho)..."
                  class="w-full px-3.5 py-2.5 rounded-xl bg-slate-950/90 border border-slate-700 focus:border-gold-400 text-xs sm:text-sm text-white focus:outline-none"
                >${val}</textarea>
              </div>
            `;
          }).join('')}

          <div class="flex justify-end">
            <button
              type="button"
              onclick="confirmProvaExam()"
              class="px-6 py-3 rounded-xl bg-gradient-to-r from-gold-400 to-amber-500 hover:from-gold-300 hover:to-amber-400 text-obsidian font-extrabold text-sm shadow-xl transition active:scale-95"
            >
              Confirmar Prova Competitiva
            </button>
          </div>
        </div>
      `;
    }

    function onProvaTextInput(idx, val) {
      provaAnswers[idx] = val;
    }

    function confirmProvaExam() {
      let validCount = 0;
      for (let i = 0; i < PROVA_QUESTIONS.length; i += 1) {
        const txt = String(provaAnswers[i] || '').trim();
        if (txt.length >= 8) validCount += 1;
      }

      const xpEarned = validCount * 20;
      const grade = Number(((validCount / 20) * 10).toFixed(1));
      provaResult = { validCount, xpEarned, grade };

      if (xpEarned > 0) {
        grantXP(xpEarned, `Prova Competitiva (${validCount}/20 questões • 20 XP cada)`);
      } else {
        showToast('Nenhuma resposta preenchida na prova (+0 XP).');
      }
      renderCurrentTab();
    }

    // --- TAB 7: ANOTAÇÕES (SALVAR NO SITE OU BAIXAR .TXT) ---
    function buildAnotacoesTabHTML() {
      const lanes = ['Rota Superior', 'Selva', 'Meio', 'Atirador', 'Suporte'];
      return `
        <section class="space-y-5">
          <div class="hok-panel rounded-2xl p-5 flex flex-wrap items-center justify-between gap-3">
            <div>
              <h2 class="font-display font-bold text-xl sm:text-2xl gold-title">Anotações Táticas</h2>
              <p class="text-xs sm:text-sm text-slate-300 mt-1">
                Escolha qual rota você estudou, escreva seus aprendizados e salve no site (acessível em <strong>Salvos</strong>) ou baixe como arquivo <strong>.txt</strong>.
              </p>
            </div>
            <button type="button" onclick="openSavedNotesModal()" class="px-4 py-2 rounded-xl bg-purple-500/20 hover:bg-purple-500/30 border border-purple-400/40 text-purple-200 text-xs font-bold">
              Abrir Salvos (${state.savedNotes.length})
            </button>
          </div>

          <div class="hok-card rounded-2xl p-5 space-y-4">
            <div>
              <label class="block text-xs font-extrabold uppercase text-gold-300 mb-2">Qual rota você estudou?</label>
              <div class="flex flex-wrap gap-2">
                ${lanes.map(l => `
                  <button
                    type="button"
                    onclick="setNoteLane('${l}')"
                    class="px-3.5 py-2 rounded-xl text-xs font-bold border transition ${
                      noteSelectedLane === l
                        ? 'bg-gradient-to-r from-gold-400 to-amber-500 text-obsidian border-gold-300'
                        : 'bg-slate-900 text-slate-300 border-slate-700'
                    }"
                  >
                    ${l}
                  </button>
                `).join('')}
              </div>
            </div>

            <div>
              <label for="tactical-note-textarea" class="block text-xs font-extrabold uppercase text-cyan-300 mb-2">
                Seus Conhecimentos Táticos
              </label>
              <textarea
                id="tactical-note-textarea"
                rows="6"
                placeholder="Escreva o que você aprendeu sobre rotação, controle de onda, matchups, TF ou comunicação..."
                class="w-full px-4 py-3 rounded-xl bg-slate-950/90 border border-slate-700 focus:border-gold-400 text-xs sm:text-sm text-white focus:outline-none"
              ></textarea>
            </div>

            <div class="flex flex-wrap items-center gap-3">
              <button
                type="button"
                onclick="saveTacticalNoteToSite()"
                class="px-5 py-2.5 rounded-xl bg-gradient-to-r from-gold-400 to-amber-500 hover:from-gold-300 hover:to-amber-400 text-obsidian font-extrabold text-xs sm:text-sm shadow-lg"
              >
                <i class="fa-solid fa-bookmark mr-1.5"></i> Salvar no Site
              </button>
              <button
                type="button"
                onclick="downloadTacticalNoteTxt()"
                class="px-5 py-2.5 rounded-xl bg-cyan-500/20 hover:bg-cyan-500/30 border border-cyan-400/50 text-cyan-200 font-extrabold text-xs sm:text-sm"
              >
                <i class="fa-solid fa-download mr-1.5"></i> Baixar Arquivo (.txt)
              </button>
            </div>
          </div>
        </section>
      `;
    }

    function setNoteLane(lane) {
      noteSelectedLane = lane;
      trackTabStudy('anotacoes', `lane_${lane}`);
      renderCurrentTab();
    }

    function saveTacticalNoteToSite() {
      const ta = document.getElementById('tactical-note-textarea');
      const content = (ta ? ta.value : '').trim();
      if (!content) {
        showToast('Escreva sua anotação antes de salvar.');
        return;
      }

      const entry = {
        id: `note_${Date.now()}_${Math.random().toString(36).slice(2, 6)}`,
        lane: noteSelectedLane,
        content,
        updatedAt: new Date().toLocaleString('pt-BR')
      };

      state.savedNotes.unshift(entry);
      if (ta) ta.value = '';
      trackTabStudy('anotacoes', entry.id);
      saveState();
      showToast('Anotação salva em "Salvos"!');
    }

    function downloadTacticalNoteTxt() {
      const ta = document.getElementById('tactical-note-textarea');
      const content = (ta ? ta.value : '').trim();
      if (!content) {
        showToast('Escreva sua anotação antes de baixar o arquivo.');
        return;
      }

      try {
        const text = `HoK Academy Pro - Anotação Tática\nRota: ${noteSelectedLane}\nData: ${new Date().toLocaleString('pt-BR')}\n\n${content}`;
        const blob = new Blob([text], { type: 'text/plain;charset=utf-8' });
        const url = URL.createObjectURL(blob);
        const a = document.createElement('a');
        a.href = url;
        a.download = `anotacao_${normalizeText(noteSelectedLane).replace(/\s+/g, '_')}.txt`;
        document.body.appendChild(a);
        a.click();
        document.body.removeChild(a);
        URL.revokeObjectURL(url);
        trackTabStudy('anotacoes', `dl_${Date.now()}`);
        showToast('Arquivo .txt baixado!');
      } catch (err) {
        showToast('Não foi possível baixar o arquivo neste ambiente.');
      }
    }

    function openSavedNotesModal() {
      const notes = state.savedNotes || [];
      const bodyHtml = notes.length === 0
        ? `<p class="text-center text-slate-400 py-8">Você ainda não possui anotações salvas. Vá até a aba <strong>7. Anotações</strong> para criar e salvar.</p>`
        : notes.map(n => `
          <div class="p-4 rounded-xl bg-slate-950/90 border border-slate-800 space-y-2.5">
            <div class="flex flex-wrap items-center justify-between gap-2">
              <span class="px-2.5 py-0.5 rounded-full bg-gold-500/20 text-gold-300 text-xs font-bold">${n.lane}</span>
              <span class="text-[11px] text-slate-400">${n.updatedAt}</span>
            </div>
            <textarea id="edit_note_${n.id}" rows="3" class="w-full px-3 py-2 rounded-lg bg-slate-900 border border-slate-700 text-xs sm:text-sm text-white focus:border-cyan-400 focus:outline-none">${n.content}</textarea>
            <div class="flex items-center justify-end gap-2">
              <button type="button" onclick="updateSavedNote('${n.id}')" class="px-3 py-1.5 rounded-lg bg-cyan-500/20 hover:bg-cyan-500/30 text-cyan-200 text-xs font-bold">
                Salvar Edição
              </button>
              <button type="button" onclick="deleteSavedNote('${n.id}')" class="px-3 py-1.5 rounded-lg bg-rose-500/20 hover:bg-rose-500/30 text-rose-200 text-xs font-bold">
                Excluir
              </button>
            </div>
          </div>
        `).join('');

      openCenterModal(`Anotações Salvas (${notes.length})`, `<div class="space-y-3">${bodyHtml}</div>`);
    }

    function updateSavedNote(noteId) {
      const ta = document.getElementById(`edit_note_${noteId}`);
      const nextText = (ta ? ta.value : '').trim();
      if (!nextText) {
        showToast('A anotação editada não pode ficar vazia.');
        return;
      }
      const target = state.savedNotes.find(x => x.id === noteId);
      if (target) {
        target.content = nextText;
        target.updatedAt = new Date().toLocaleString('pt-BR');
        saveState();
        showToast('Anotação atualizada!');
        openSavedNotesModal();
      }
    }

    function deleteSavedNote(noteId) {
      state.savedNotes = state.savedNotes.filter(x => x.id !== noteId);
      saveState();
      showToast('Anotação removida.');
      openSavedNotesModal();
    }

    // --- TAB 8: MÚSICA (PASTA / ATÉ 100 MÚSICAS + 10 MIN 2º PLANO) ---
    function buildMusicaTabHTML() {
      const currentTrack = audioTracks[currentTrackIndex] || null;
      const audioEl = document.getElementById('audio-engine');
      const isPlaying = Boolean(audioEl && !audioEl.paused && currentTrack);

      return `
        <section class="space-y-5">
          <div class="hok-panel rounded-2xl p-5 flex flex-col md:flex-row md:items-center justify-between gap-4">
            <div>
              <h2 class="font-display font-bold text-xl sm:text-2xl gold-title">Player de Música (Até 100 Faixas)</h2>
              <p class="text-xs sm:text-sm text-slate-300 mt-1">
                Selecione uma pasta ou vários arquivos de áudio (limite de <strong>100 músicas</strong>). Continua disponível com janela de <strong>10 minutos</strong> em segundo plano/fora do site.
              </p>
            </div>
            <div class="flex flex-wrap gap-2">
              <label class="px-4 py-2.5 rounded-xl bg-gradient-to-r from-gold-400 to-amber-500 text-obsidian font-extrabold text-xs sm:text-sm cursor-pointer shadow-lg">
                <i class="fa-solid fa-folder-open mr-1.5"></i> Selecionar Pasta
                <input type="file" webkitdirectory directory multiple accept="audio/*" onchange="onAudioFolderSelected(event)" class="hidden" />
              </label>
              <label class="px-4 py-2.5 rounded-xl bg-cyan-500/20 hover:bg-cyan-500/30 border border-cyan-400/50 text-cyan-200 font-extrabold text-xs sm:text-sm cursor-pointer">
                <i class="fa-solid fa-file-audio mr-1.5"></i> Selecionar Músicas
                <input type="file" multiple accept="audio/*" onchange="onAudioFolderSelected(event)" class="hidden" />
              </label>
            </div>
          </div>

          <div class="hok-card rounded-2xl p-5 space-y-4">
            <div class="flex flex-wrap items-center justify-between gap-2">
              <div>
                <p class="text-[11px] uppercase font-bold text-cyan-300">Faixa Atual (${audioTracks.length}/100)</p>
                <h3 class="font-bold text-base sm:text-lg text-white">${currentTrack ? currentTrack.name : 'Nenhuma música carregada'}</h3>
              </div>
              <span class="px-3 py-1 rounded-full bg-emerald-500/15 border border-emerald-400/40 text-emerald-300 text-xs font-mono">
                Segundo Plano: ${formatSecondsMMSS(bgSessionRemainingSec)}
              </span>
            </div>

            <div class="flex flex-wrap items-center justify-between gap-4">
              <div class="flex items-center gap-3">
                <button type="button" onclick="prevAudioTrack()" class="w-10 h-10 rounded-xl bg-slate-800 hover:bg-slate-700 text-white flex items-center justify-center">
                  <i class="fa-solid fa-backward-step"></i>
                </button>
                <button type="button" onclick="toggleAudioPlayback()" class="w-12 h-12 rounded-2xl bg-gradient-to-r from-gold-400 to-amber-500 text-obsidian flex items-center justify-center font-bold shadow-lg">
                  <i class="fa-solid ${isPlaying ? 'fa-pause' : 'fa-play'} text-lg"></i>
                </button>
                <button type="button" onclick="nextAudioTrack()" class="w-10 h-10 rounded-xl bg-slate-800 hover:bg-slate-700 text-white flex items-center justify-center">
                  <i class="fa-solid fa-forward-step"></i>
                </button>
              </div>

              <div class="flex items-center gap-2.5 flex-1 max-w-xs">
                <i class="fa-solid fa-volume-high text-gold-300 text-sm"></i>
                <input
                  type="range"
                  min="0"
                  max="1"
                  step="0.02"
                  value="${audioVolume}"
                  oninput="setAudioVolume(this.value)"
                  class="w-full accent-gold-400"
                />
                <span class="text-xs font-mono text-slate-300 w-10 text-right">${Math.round(audioVolume * 100)}%</span>
              </div>
            </div>

            <div class="border-t border-slate-800 pt-3 max-h-72 overflow-y-auto space-y-1.5">
              ${audioTracks.length === 0 ? `
                <p class="text-xs sm:text-sm text-slate-400 text-center py-6">
                  Nenhuma música selecionada ainda. Escolha uma pasta ou arquivos de áudio acima.
                </p>
              ` : audioTracks.map((tr, idx) => {
                const active = idx === currentTrackIndex;
                return `
                  <button
                    type="button"
                    onclick="playTrackAtIndex(${idx})"
                    class="w-full text-left px-3.5 py-2.5 rounded-xl flex items-center justify-between text-xs sm:text-sm transition ${
                      active
                        ? 'bg-gold-500/20 border border-gold-400 text-gold-200 font-bold'
                        : 'bg-slate-950/75 hover:bg-slate-900 border border-slate-800 text-slate-200'
                    }"
                  >
                    <span class="truncate pr-2">${idx + 1}. ${tr.name}</span>
                    <i class="fa-solid ${active ? 'fa-volume-high text-gold-300' : 'fa-play text-slate-500'}"></i>
                  </button>
                `;
              }).join('')}
            </div>
          </div>
        </section>
      `;
    }

    function onAudioFolderSelected(event) {
      try {
        const files = Array.from(event.target.files || []).filter(f => f.type.startsWith('audio/') || /\.(mp3|wav|ogg|m4a|flac|aac)$/i.test(f.name));
        if (files.length === 0) {
          showToast('Nenhum arquivo de áudio encontrado na seleção.');
          return;
        }
        if (files.length > 100) {
          showToast(`Limite máximo de 100 músicas excedido (${files.length} detectadas). Reduza para até 100 músicas.`);
          event.target.value = '';
          return;
        }

        audioTracks.forEach(t => {
          try { URL.revokeObjectURL(t.url); } catch (e) {}
        });

        audioTracks = files.map(file => ({
          name: file.name.replace(/\.[^/.]+$/, ''),
          url: URL.createObjectURL(file)
        }));
        currentTrackIndex = 0;
        bgSessionRemainingSec = 600;
        startBackgroundAudioCountdown();
        trackTabStudy('musica', `folder_${audioTracks.length}`);
        playTrackAtIndex(0);
      } catch (err) {
        surfaceRuntimeError('seleção de pasta de músicas');
      }
    }

    function playTrackAtIndex(index) {
      try {
        if (!audioTracks.length) return;
        currentTrackIndex = ((index % audioTracks.length) + audioTracks.length) % audioTracks.length;
        const track = audioTracks[currentTrackIndex];
        const audio = document.getElementById('audio-engine');
        if (audio && track) {
          audio.src = track.url;
          audio.volume = audioVolume;
          const p = audio.play();
          if (p && typeof p.catch === 'function') p.catch(() => {});
        }
        refreshAudioBars();
        if (state.activeTab === 'musica') renderCurrentTab();
      } catch (err) {}
    }

    function toggleAudioPlayback() {
      try {
        const audio = document.getElementById('audio-engine');
        if (!audio || !audioTracks.length) {
          showToast('Selecione uma pasta ou músicas primeiro.');
          return;
        }
        if (!audio.src) {
          playTrackAtIndex(currentTrackIndex);
          return;
        }
        if (audio.paused) {
          bgSessionRemainingSec = 600;
          startBackgroundAudioCountdown();
          const p = audio.play();
          if (p && typeof p.catch === 'function') p.catch(() => {});
        } else {
          audio.pause();
        }
        refreshAudioBars();
        if (state.activeTab === 'musica') renderCurrentTab();
      } catch (err) {}
    }

    function nextAudioTrack() {
      if (!audioTracks.length) return;
      playTrackAtIndex(currentTrackIndex + 1);
    }

    function prevAudioTrack() {
      if (!audioTracks.length) return;
      playTrackAtIndex(currentTrackIndex - 1);
    }

    function setAudioVolume(val) {
      try {
        audioVolume = Math.min(1, Math.max(0, Number(val) || 0));
        const audio = document.getElementById('audio-engine');
        if (audio) audio.volume = audioVolume;
        if (state.activeTab === 'musica') renderCurrentTab();
      } catch (err) {}
    }

    function startBackgroundAudioCountdown() {
      try {
        if (bgSessionInterval) clearInterval(bgSessionInterval);
        bgSessionInterval = setInterval(() => {
          try {
            const audio = document.getElementById('audio-engine');
            if (!audio || audio.paused) return;
            bgSessionRemainingSec -= 1;
            if (bgSessionRemainingSec <= 0) {
              bgSessionRemainingSec = 0;
              audio.pause();
              clearInterval(bgSessionInterval);
              bgSessionInterval = null;
              showToast('Tempo de 10 minutos em segundo plano concluído. Retome no player quando quiser.');
            }
            refreshAudioBars();
          } catch (e) {}
        }, 1000);
      } catch (err) {}
    }

    function refreshAudioBars() {
      try {
        const bar = document.getElementById('background-audio-bar');
        const audio = document.getElementById('audio-engine');
        const track = audioTracks[currentTrackIndex];

        if (!bar) return;
        if (!track || !audio || !audio.src) {
          bar.classList.add('hidden');
          return;
        }

        bar.classList.remove('hidden');
        setText('mini-audio-track', track.name);
        setText('mini-audio-bg-timer', `2º Plano: ${formatSecondsMMSS(bgSessionRemainingSec)}`);
        const miniBtn = document.getElementById('mini-audio-play-btn');
        if (miniBtn) {
          miniBtn.innerHTML = audio.paused ? '<i class="fa-solid fa-play"></i>' : '<i class="fa-solid fa-pause"></i>';
        }
      } catch (err) {}
    }

    // --- TAB 9: PAPEL DE PAREDE (CELULAR / COMPUTADOR + VISIBILIDADE) ---
    function isMobileViewport() {
      return window.innerWidth <= 768;
    }

    function applyWallpaperStyles() {
      try {
        const layer = document.getElementById('wallpaper-layer');
        const mobilePref = isMobileViewport();
        const chosenUrl = mobilePref
          ? (state.wallpaper.mobile || state.wallpaper.desktop)
          : (state.wallpaper.desktop || state.wallpaper.mobile);

        if (layer) {
          layer.style.backgroundImage = chosenUrl ? `url("${chosenUrl}")` : 'none';
          layer.style.backgroundSize = mobilePref ? 'cover' : 'cover';
          layer.style.backgroundPosition = mobilePref ? 'center center' : 'center top';
        }

        const overlayAlpha = Number(state.wallpaper.overlay ?? 0.72);
        const panelAlpha = Number(state.wallpaper.panel ?? 0.72);
        const cardAlpha = Math.min(0.95, panelAlpha + 0.06);
        const blurPx = Number(state.wallpaper.blur ?? 4);

        document.documentElement.style.setProperty('--bg-overlay', `rgba(7, 9, 15, ${overlayAlpha})`);
        document.documentElement.style.setProperty('--panel-opacity', String(panelAlpha));
        document.documentElement.style.setProperty('--card-opacity', String(cardAlpha));
        document.documentElement.style.setProperty('--bg-blur', `${blurPx}px`);
      } catch (err) {}
    }

    function toggleWallpaperInspection(forceState) {
      try {
        const next = typeof forceState === 'boolean'
          ? forceState
          : !document.body.classList.contains('inspect-wallpaper');

        document.body.classList.toggle('inspect-wallpaper', next);
        const label = document.getElementById('quick-wallpaper-label');
        const icon = document.getElementById('quick-wallpaper-icon');
        if (label) label.textContent = next ? 'Mostrar Site' : 'Ver Papel de Parede';
        if (icon) icon.className = next ? 'fa-solid fa-eye-slash' : 'fa-solid fa-eye';
      } catch (err) {}
    }

    function buildWallpaperTabHTML() {
      const deviceLabel = isMobileViewport() ? 'Celular (Mobile)' : 'Computador (Desktop)';
      const activeUrl = isMobileViewport()
        ? (state.wallpaper.mobile || state.wallpaper.desktop)
        : (state.wallpaper.desktop || state.wallpaper.mobile);

      return `
        <section class="space-y-5">
          <div class="hok-panel rounded-2xl p-5 flex flex-col sm:flex-row sm:items-center justify-between gap-4">
            <div>
              <h2 class="font-display font-bold text-xl sm:text-2xl gold-title">Papel de Parede (Celular &amp; Computador)</h2>
              <p class="text-xs sm:text-sm text-slate-300 mt-1">
                Aparelho detectado: <strong class="text-cyan-300">${deviceLabel}</strong>. Adapta automaticamente o enquadramento entre celular e computador e permite ajustar a visibilidade.
              </p>
            </div>
            <button
              type="button"
              onclick="toggleWallpaperInspection()"
              class="px-4 py-2.5 rounded-xl bg-gradient-to-r from-cyan-400 to-blue-500 text-obsidian font-extrabold text-xs sm:text-sm whitespace-nowrap shadow-lg"
            >
              <i class="fa-solid fa-eye mr-1.5"></i> Ver Papel de Parede
            </button>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
            <div class="hok-card rounded-2xl p-5 space-y-3">
              <h3 class="font-bold text-sm sm:text-base text-gold-300">📱 Papel de Parede para Celular</h3>
              <label class="inline-block px-4 py-2 rounded-xl bg-slate-800 hover:bg-slate-700 border border-slate-600 text-xs font-bold text-white cursor-pointer">
                Escolher Imagem Mobile
                <input type="file" accept="image/*" onchange="onWallpaperFileUpload(event, 'mobile')" class="hidden" />
              </label>
              <p class="text-[11px] text-slate-400">${state.wallpaper.mobile ? 'Imagem mobile configurada.' : 'Nenhuma imagem mobile enviada.'}</p>
            </div>

            <div class="hok-card rounded-2xl p-5 space-y-3">
              <h3 class="font-bold text-sm sm:text-base text-cyan-300">💻 Papel de Parede para Computador</h3>
              <label class="inline-block px-4 py-2 rounded-xl bg-slate-800 hover:bg-slate-700 border border-slate-600 text-xs font-bold text-white cursor-pointer">
                Escolher Imagem Desktop
                <input type="file" accept="image/*" onchange="onWallpaperFileUpload(event, 'desktop')" class="hidden" />
              </label>
              <p class="text-[11px] text-slate-400">${state.wallpaper.desktop ? 'Imagem desktop configurada.' : 'Nenhuma imagem desktop enviada.'}</p>
            </div>
          </div>

          <div class="hok-card rounded-2xl p-5 space-y-4">
            <h3 class="font-bold text-sm sm:text-base text-white">Visibilidade &amp; Transparência do Fundo</h3>

            <div class="grid grid-cols-1 sm:grid-cols-3 gap-4 text-xs">
              <div class="space-y-1.5">
                <div class="flex justify-between">
                  <span class="text-slate-300 font-semibold">Camada Escura</span>
                  <span class="font-mono text-gold-300">${Math.round((state.wallpaper.overlay ?? 0.72) * 100)}%</span>
                </div>
                <input
                  type="range" min="0.10" max="0.92" step="0.02"
                  value="${state.wallpaper.overlay ?? 0.72}"
                  oninput="updateWallpaperSlider('overlay', this.value)"
                  class="w-full accent-gold-400"
                />
              </div>

              <div class="space-y-1.5">
                <div class="flex justify-between">
                  <span class="text-slate-300 font-semibold">Opacidade dos Painéis</span>
                  <span class="font-mono text-cyan-300">${Math.round((state.wallpaper.panel ?? 0.72) * 100)}%</span>
                </div>
                <input
                  type="range" min="0.25" max="0.95" step="0.02"
                  value="${state.wallpaper.panel ?? 0.72}"
                  oninput="updateWallpaperSlider('panel', this.value)"
                  class="w-full accent-cyan-400"
                />
              </div>

              <div class="space-y-1.5">
                <div class="flex justify-between">
                  <span class="text-slate-300 font-semibold">Desfoque (Blur)</span>
                  <span class="font-mono text-emerald-300">${state.wallpaper.blur ?? 4}px</span>
                </div>
                <input
                  type="range" min="0" max="16" step="1"
                  value="${state.wallpaper.blur ?? 4}"
                  oninput="updateWallpaperSlider('blur', this.value)"
                  class="w-full accent-emerald-400"
                />
              </div>
            </div>

            <div class="flex flex-wrap items-center justify-between gap-3 pt-2 border-t border-slate-800">
              <div class="flex flex-wrap gap-2">
                <button type="button" onclick="applyWallpaperPreset('nítido')" class="px-3 py-1.5 rounded-lg bg-slate-800 hover:bg-slate-700 text-xs font-bold text-cyan-200">
                  Fundo Bem Visível
                </button>
                <button type="button" onclick="applyWallpaperPreset('equilibrado')" class="px-3 py-1.5 rounded-lg bg-slate-800 hover:bg-slate-700 text-xs font-bold text-gold-200">
                  Equilibrado
                </button>
                <button type="button" onclick="clearWallpaperImages()" class="px-3 py-1.5 rounded-lg bg-rose-500/20 hover:bg-rose-500/30 text-rose-200 text-xs font-bold">
                  Limpar Imagens
                </button>
              </div>
              <span class="text-[11px] text-slate-400">${activeUrl ? 'Papel de parede ativo.' : 'Sem imagem carregada.'}</span>
            </div>
          </div>
        </section>
      `;
    }

    function onWallpaperFileUpload(event, targetKey) {
      try {
        const file = event.target.files && event.target.files[0];
        if (!file) return;
        const reader = new FileReader();
        reader.onload = () => {
          try {
            state.wallpaper[targetKey] = String(reader.result || '');
            state.wallpaper.overlay = Math.min(Number(state.wallpaper.overlay ?? 0.72), 0.56);
            state.wallpaper.panel = Math.min(Number(state.wallpaper.panel ?? 0.72), 0.58);
            trackTabStudy('papel_parede', `upload_${targetKey}`);
            saveState();
            applyWallpaperStyles();
            renderCurrentTab();
            showToast('Papel de parede aplicado com transparência ajustada!');
          } catch (e) {
            surfaceRuntimeError('aplicação de papel de parede');
          }
        };
        reader.onerror = () => surfaceRuntimeError('leitura de imagem de fundo');
        reader.readAsDataURL(file);
      } catch (err) {}
    }

    function updateWallpaperSlider(key, val) {
      state.wallpaper[key] = Number(val);
      saveState();
      applyWallpaperStyles();
      if (state.activeTab === 'papel_parede') renderCurrentTab();
    }

    function applyWallpaperPreset(preset) {
      if (preset === 'nítido') {
        state.wallpaper.overlay = 0.42;
        state.wallpaper.panel = 0.45;
        state.wallpaper.blur = 2;
      } else {
        state.wallpaper.overlay = 0.72;
        state.wallpaper.panel = 0.72;
        state.wallpaper.blur = 4;
      }
      saveState();
      applyWallpaperStyles();
      renderCurrentTab();
      showToast(`Ajuste "${preset}" aplicado.`);
    }

    function clearWallpaperImages() {
      state.wallpaper.desktop = '';
      state.wallpaper.mobile = '';
      saveState();
      applyWallpaperStyles();
      renderCurrentTab();
      showToast('Imagens de fundo removidas.');
    }

    // --- TAB 10: INÍCIO (CATALOG + COALA GAMER GUIDE) ---
    function buildInicioTabHTML() {
      const cats = ['Todos', 'Competitivo', 'Rotação', 'Luta em Equipe', 'Luta Solo', 'Ranqueada'];
      const q = normalizeText(catalogSearchQuery);
      const filtered = CATALOG_TOPICS.filter(c => {
        const catOk = catalogCategoryFilter === 'Todos' || c.category === catalogCategoryFilter;
        const qOk = !q || normalizeText(c.title).includes(q) || normalizeText(c.summary).includes(q) || normalizeText(c.detail).includes(q);
        return catOk && qOk;
      });

      return `
        <section class="space-y-5">
          <div class="hok-panel rounded-2xl p-5 sm:p-6 flex flex-col lg:flex-row lg:items-center justify-between gap-4">
            <div class="space-y-1.5">
              <h2 class="font-display font-bold text-xl sm:text-2xl gold-title">Início • Catálogo Tático &amp; Evolução</h2>
              <p class="text-xs sm:text-sm text-slate-300 max-w-3xl">
                Explore fundamentos de Competitivo, Ranqueada, Luta Solo, Luta em Equipe e Rotação. Leia ou clique em tópicos (5+ na aba liberam <strong>+50 XP diário</strong>) e evolua até o <strong>Nível 20</strong> para liberar seu Companheiro.
              </p>
            </div>
            <button
              type="button"
              onclick="openKoalaModal(true)"
              class="px-4 py-2.5 rounded-xl bg-cyan-500/20 hover:bg-cyan-500/30 border border-cyan-400/50 text-cyan-200 text-xs sm:text-sm font-bold flex items-center gap-2 self-start lg:self-auto whitespace-nowrap"
            >
              <i class="fa-solid fa-headphones"></i> Chamar Coala Gamer
            </button>
          </div>

          <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3">
            <div class="flex flex-wrap gap-2">
              ${cats.map(c => `
                <button
                  type="button"
                  onclick="setCatalogCategory('${c}')"
                  class="px-3.5 py-2 rounded-xl text-xs sm:text-sm font-bold border transition ${
                    catalogCategoryFilter === c
                      ? 'bg-gradient-to-r from-gold-400 to-amber-500 text-obsidian border-gold-300'
                      : 'bg-slate-900/90 text-slate-300 border-slate-700 hover:border-gold-400'
                  }"
                >
                  ${c}
                </button>
              `).join('')}
            </div>

            <input
              type="text"
              value="${catalogSearchQuery}"
              oninput="onCatalogSearchInput(this.value)"
              placeholder="Buscar tema (dive, freeze, call, comp...)"
              class="px-3.5 py-2 rounded-xl bg-slate-950/90 border border-slate-700 focus:border-gold-400 text-xs sm:text-sm text-white focus:outline-none w-full sm:w-72"
            />
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4">
            ${filtered.map((item, idx) => `
              <article onclick="openCatalogTopicModal(${idx})" class="hok-card rounded-2xl p-5 cursor-pointer flex flex-col justify-between gap-3">
                <div class="space-y-2">
                  <div class="flex items-center justify-between text-[11px]">
                    <span class="px-2.5 py-0.5 rounded-full bg-gold-500/20 text-gold-300 font-bold">${item.category}</span>
                    <span class="text-cyan-300 font-semibold">${item.level}</span>
                  </div>
                  <h3 class="font-display font-bold text-base sm:text-lg text-white">${item.title}</h3>
                  <p class="text-xs text-slate-300 leading-relaxed">${item.summary}</p>
                </div>
                <div class="pt-2 border-t border-slate-800 text-xs font-bold text-cyan-300 flex items-center justify-between">
                  <span>Ler guia detalhado</span>
                  <i class="fa-solid fa-book-open"></i>
                </div>
              </article>
            `).join('')}
          </div>
        </section>
      `;
    }

    function setCatalogCategory(cat) {
      catalogCategoryFilter = cat;
      trackTabStudy('inicio', `cat_${cat}`);
      renderCurrentTab();
    }

    function onCatalogSearchInput(val) {
      catalogSearchQuery = val;
      renderCurrentTab();
    }

    function openCatalogTopicModal(idx) {
      const topic = CATALOG_TOPICS[idx];
      if (!topic) return;
      trackTabStudy('inicio', `topic_${topic.title}`);

      openCenterModal(topic.title, `
        <div class="space-y-3">
          <div class="flex flex-wrap gap-2">
            <span class="px-2.5 py-0.5 rounded-full bg-gold-500/20 text-gold-300 text-xs font-bold">${topic.category}</span>
            <span class="px-2.5 py-0.5 rounded-full bg-cyan-500/20 text-cyan-300 text-xs font-bold">${topic.level}</span>
          </div>
          <p class="text-xs sm:text-sm font-semibold text-amber-200">${topic.summary}</p>
          <p class="text-xs sm:text-sm text-slate-200 leading-relaxed bg-slate-950/80 p-4 rounded-xl border border-slate-800">${topic.detail}</p>
        </div>
      `);
    }

    // =========================================================================
    // 7. LEVEL 20 COMPANION (PET) SYSTEM — STRICTLY LOCKED BELOW LEVEL 20
    // =========================================================================
    function onPetButtonClick() {
      if (state.level < 20) {
        const missing = 20 - state.level;
        openCenterModal('Companheiro Bloqueado • Nível 20 Necessário', `
          <div class="text-center space-y-4 py-2">
            <div class="w-16 h-16 rounded-2xl bg-amber-500/15 border border-gold-400/50 flex items-center justify-center mx-auto text-3xl">
              🔒
            </div>
            <h4 class="font-display font-bold text-xl text-gold-300">Desbloqueio no Nível 20</h4>
            <p class="text-xs sm:text-sm text-slate-200 leading-relaxed max-w-md mx-auto">
              Seu nível atual é <strong>Nível ${state.level}</strong>. Faltam <strong>${missing} nível(is)</strong> para desbloquear seu Companheiro (animal, humano ou personagem), dar banho, alimentar com carne/água e equipar acessórios.
            </p>
            <p class="text-xs text-cyan-300">
              Dica: explore 5+ itens nas abas para confirmar +50 XP diários e faça Aquecimento ou Prova na aba <strong>6. Treino</strong>.
            </p>
          </div>
        `);
        return;
      }

      state.pet.unlocked = true;
      saveState();
      openUnlockedPetModal();
    }

    function openUnlockedPetModal() {
      if (!state.pet.name) {
        openCenterModal('Escolha Seu Companheiro • Nível 20+', `
          <div class="space-y-4">
            <p class="text-xs sm:text-sm text-slate-200 leading-relaxed">
              Parabéns por alcançar o <strong>Nível 20</strong>! Digite o nome de um <strong>animal, humano ou personagem</strong> que você quer cuidar e confirme sua escolha.
            </p>
            <div class="flex flex-col sm:flex-row gap-2.5">
              <input
                id="pet-choice-name-input"
                type="text"
                placeholder="Ex.: Leão, Dragão, Guerreiro..."
                class="flex-1 px-4 py-2.5 rounded-xl bg-slate-950 border border-slate-700 focus:border-gold-400 text-sm text-white focus:outline-none"
              />
              <button
                type="button"
                onclick="confirmPetChoice()"
                class="px-5 py-2.5 rounded-xl bg-gradient-to-r from-gold-400 to-amber-500 text-obsidian font-extrabold text-sm"
              >
                Confirmar Escolha
              </button>
            </div>
          </div>
        `);
        return;
      }

      const stageLabel = state.pet.level >= 20 ? 'Adulto' : (state.pet.level >= 10 ? 'Adolescente / Jovem' : 'Filhote');
      const equippedObj = PET_ACCESSORIES.find(a => a.id === state.pet.equippedAccessory);

      openCenterModal(`${state.pet.name} • Fase ${stageLabel} (Nv. ${state.pet.level})`, `
        <div class="space-y-4">
          <div class="relative p-5 rounded-2xl bg-slate-950/90 border border-gold-500/35 text-center overflow-hidden">
            ${petBathAnimActive ? `
              <div class="pointer-events-none absolute inset-0 flex justify-around">
                <span class="text-2xl text-cyan-300 water-anim">💧</span>
                <span class="text-xl text-white soap-anim">🫧</span>
                <span class="text-2xl text-cyan-300 water-anim" style="animation-delay:0.25s">💧</span>
                <span class="text-xl text-cyan-200 soap-anim" style="animation-delay:0.5s">🫧</span>
              </div>
            ` : ''}

            <div class="text-5xl mb-2">
              ${state.pet.level >= 20 ? '🦁' : (state.pet.level >= 10 ? '🐯' : '💤')}
            </div>
            <h4 class="font-display font-bold text-xl text-white">
              ${state.pet.name} ${equippedObj ? `<span class="text-sm text-gold-300">${equippedObj.badge} ${equippedObj.name}</span>` : ''}
            </h4>
            <p class="text-xs text-cyan-300 mt-1">
              Fase: <strong>${stageLabel}</strong> • Nível do Pet: <strong>${state.pet.level}</strong> • Vida: <strong>${state.pet.hp} / 100</strong> • Higiene: <strong>${state.pet.cleanliness}%</strong>
            </p>
            <p class="text-xs text-amber-300 mt-1">
              Estoque de Carne: <strong>${state.pet.meat}</strong> • Seu XP disponível: <strong>${state.xp} XP</strong>
            </p>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-3 gap-2.5">
            <button type="button" onclick="buyPetMeatPack()" class="p-3 rounded-xl bg-amber-500/15 hover:bg-amber-500/25 border border-amber-400/40 text-amber-200 text-xs font-bold">
              🍖 Comprar 5 Carnes + Água (10 XP)
            </button>
            <button type="button" onclick="feedPetOneMeat()" class="p-3 rounded-xl bg-emerald-500/15 hover:bg-emerald-500/25 border border-emerald-400/40 text-emerald-200 text-xs font-bold">
              🥩 Alimentar (+10 Vida / Carne)
            </button>
            <button type="button" onclick="bathePetAction()" class="p-3 rounded-xl bg-cyan-500/15 hover:bg-cyan-500/25 border border-cyan-400/40 text-cyan-200 text-xs font-bold">
              🛁 Dar Banho (50 XP)
            </button>
          </div>

          <div class="space-y-2">
            <p class="text-xs font-extrabold uppercase text-gold-300">Acessórios (Equipam Automaticamente ao Comprar)</p>
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-2">
              ${PET_ACCESSORIES.map(acc => {
                const owned = state.pet.ownedAccessories.includes(acc.id);
                const equipped = state.pet.equippedAccessory === acc.id;
                return `
                  <button
                    type="button"
                    onclick="buyOrEquipAccessory('${acc.id}')"
                    class="p-3 rounded-xl border text-left flex items-center justify-between text-xs transition ${
                      equipped
                        ? 'bg-gold-500/25 border-gold-400 text-gold-200 font-bold'
                        : 'bg-slate-900/90 border-slate-700 hover:border-gold-400/60 text-slate-200'
                    }"
                  >
                    <span>${acc.badge} <strong>${acc.name}</strong></span>
                    <span class="font-mono text-[11px] ${owned ? 'text-emerald-300' : 'text-gold-300'}">
                      ${equipped ? 'Equipado' : (owned ? 'Equipar' : `${acc.cost} XP`)}
                    </span>
                  </button>
                `;
              }).join('')}
            </div>
          </div>
        </div>
      `);
    }

    function confirmPetChoice() {
      const inp = document.getElementById('pet-choice-name-input');
      const chosen = (inp ? inp.value : '').trim();
      if (!chosen) {
        showToast('Digite o nome do seu companheiro antes de confirmar.');
        return;
      }
      state.pet.unlocked = true;
      state.pet.name = chosen;
      state.pet.level = 1;
      state.pet.hp = 0;
      state.pet.meat = 0;
      state.pet.cleanliness = 100;
      saveState();
      showToast(`${chosen} agora é o seu companheiro!`);
      openUnlockedPetModal();
    }

    function buyPetMeatPack() {
      if (state.xp < 10) {
        showToast('Você precisa de pelo menos 10 XP para comprar 5 carnes e água.');
        return;
      }
      state.xp -= 10;
      state.pet.meat += 5;
      saveState();
      showToast('Comprou 5 pedaços de carne + água por 10 XP!');
      openUnlockedPetModal();
    }

    function feedPetOneMeat() {
      if (state.pet.meat <= 0) {
        showToast('Sem carne no estoque. Compre por 10 XP!');
        return;
      }
      state.pet.meat -= 1;
      state.pet.hp += 10;
      while (state.pet.hp >= 100) {
        state.pet.hp -= 100;
        state.pet.level += 1;
        state.pet.meat += 1;
      }
      saveState();
      openUnlockedPetModal();
    }

    function bathePetAction() {
      if (state.xp < 50) {
        showToast('Você precisa de 50 XP para dar banho.');
        return;
      }
      state.xp -= 50;
      state.pet.cleanliness = 100;
      petBathAnimActive = true;
      saveState();
      openUnlockedPetModal();
      setTimeout(() => {
        petBathAnimActive = false;
        const modal = document.getElementById('center-modal');
        if (modal && !modal.classList.contains('hidden')) openUnlockedPetModal();
      }, 2200);
    }

    function buyOrEquipAccessory(accId) {
      const acc = PET_ACCESSORIES.find(a => a.id === accId);
      if (!acc) return;

      if (state.pet.ownedAccessories.includes(accId)) {
        state.pet.equippedAccessory = accId;
        saveState();
        showToast(`${acc.name} equipado!`);
        openUnlockedPetModal();
        return;
      }

      if (state.xp < acc.cost) {
        showToast(`Você precisa de ${acc.cost} XP para adquirir ${acc.name}.`);
        return;
      }

      state.xp -= acc.cost;
      state.pet.ownedAccessories.push(accId);
      state.pet.equippedAccessory = accId;
      saveState();
      showToast(`${acc.name} comprado e equipado automaticamente!`);
      openUnlockedPetModal();
    }

    // =========================================================================
    // 8. KOALA GAMER GUIDE & PT-BR SPEECH
    // =========================================================================
    function openKoalaModal(autoSpeak = false) {
      try {
        const modal = document.getElementById('koala-modal');
        if (!modal) return;
        modal.classList.remove('hidden');
        renderKoalaStep();
        if (autoSpeak && koalaVoiceEnabled) {
          speakKoalaCurrent();
        }
      } catch (err) {}
    }

    function closeKoalaModal(markDismissed = false) {
      try {
        stopKoalaSpeech();
        const modal = document.getElementById('koala-modal');
        if (modal) modal.classList.add('hidden');
        if (markDismissed) {
          state.koalaDismissed = true;
          saveState();
        }
      } catch (err) {}
    }

    function renderKoalaStep() {
      try {
        const step = KOALA_GUIDE_STEPS[koalaStepIndex] || KOALA_GUIDE_STEPS[0];
        setText('koala-step-counter', String(koalaStepIndex + 1));
        setText('koala-step-heading', step.heading);
        setText('koala-step-body', step.body);

        const toggleBtn = document.getElementById('koala-voice-toggle');
        if (toggleBtn) toggleBtn.textContent = koalaVoiceEnabled ? 'Voz: Ligada' : 'Voz: Silenciada';

        const nextBtn = document.getElementById('koala-next-step-btn');
        if (nextBtn) nextBtn.textContent = koalaStepIndex >= KOALA_GUIDE_STEPS.length - 1 ? 'Concluir' : 'Próximo';
      } catch (err) {}
    }

    function nextKoalaGuideStep() {
      if (koalaStepIndex < KOALA_GUIDE_STEPS.length - 1) {
        koalaStepIndex += 1;
        renderKoalaStep();
        if (koalaVoiceEnabled) speakKoalaCurrent();
      } else {
        closeKoalaModal(true);
      }
    }

    function prevKoalaGuideStep() {
      if (koalaStepIndex > 0) {
        koalaStepIndex -= 1;
        renderKoalaStep();
        if (koalaVoiceEnabled) speakKoalaCurrent();
      }
    }

    function skipKoalaTutorial() {
      closeKoalaModal(true);
      showToast('Tutorial do Coala pulado. Você pode abrir o guia quando quiser.');
    }

    function jumpToRotasFromKoala() {
      closeKoalaModal(true);
      selectTab('rotas');
    }

    function toggleKoalaVoiceMode() {
      koalaVoiceEnabled = !koalaVoiceEnabled;
      if (!koalaVoiceEnabled) {
        stopKoalaSpeech();
      } else {
        speakKoalaCurrent();
      }
      renderKoalaStep();
    }

    function speakKoalaCurrent() {
      if (!koalaVoiceEnabled) return;
      try {
        if (!('speechSynthesis' in window) || typeof SpeechSynthesisUtterance === 'undefined') {
          showToast('Narração por voz indisponível neste navegador.');
          return;
        }
        window.speechSynthesis.cancel();
        const step = KOALA_GUIDE_STEPS[koalaStepIndex] || KOALA_GUIDE_STEPS[0];
        const utter = new SpeechSynthesisUtterance(`${step.heading}. ${step.body}`);
        utter.lang = 'pt-BR';
        const voices = typeof window.speechSynthesis.getVoices === 'function' ? window.speechSynthesis.getVoices() : [];
        const ptVoice = voices.find(v => String(v.lang || '').toLowerCase().startsWith('pt'));
        if (ptVoice) utter.voice = ptVoice;
        window.speechSynthesis.speak(utter);
      } catch (err) {
        console.warn('Falha ao reproduzir voz em pt-BR:', err);
      }
    }

    function stopKoalaSpeech() {
      try {
        if ('speechSynthesis' in window && typeof window.speechSynthesis.cancel === 'function') {
          window.speechSynthesis.cancel();
        }
      } catch (err) {}
    }

    // =========================================================================
    // 9. MODAL, TOAST & STRING HELPERS
    // =========================================================================
    function openCenterModal(title, htmlBody) {
      try {
        const modal = document.getElementById('center-modal');
        if (!modal) return;
        setText('center-modal-title', title);
        const body = document.getElementById('center-modal-body');
        if (body) body.innerHTML = htmlBody;
        modal.classList.remove('hidden');
      } catch (err) {
        surfaceRuntimeError('abertura de janela');
      }
    }

    function closeCenterModal() {
      try {
        const modal = document.getElementById('center-modal');
        if (modal) modal.classList.add('hidden');
      } catch (err) {}
    }

    let toastTimeout = null;
    function showToast(message, durationMs = 3400) {
      try {
        const el = document.getElementById('toast-banner');
        if (!el) return;
        el.textContent = String(message || '');
        el.classList.remove('hidden');
        if (toastTimeout) clearTimeout(toastTimeout);
        toastTimeout = setTimeout(() => {
          try { el.classList.add('hidden'); } catch (e) {}
        }, durationMs);
      } catch (err) {}
    }

    function setText(id, val) {
      try {
        const el = document.getElementById(id);
        if (el) el.textContent = String(val ?? '');
      } catch (err) {}
    }

    function normalizeText(str) {
      try {
        return String(str || '')
          .normalize('NFD')
          .replace(/[\u0300-\u036f]/g, '')
          .toLowerCase()
          .trim();
      } catch (err) {
        return String(str || '').toLowerCase().trim();
      }
    }

    function formatSecondsMMSS(totalSec) {
      const sec = Math.max(0, Math.floor(Number(totalSec) || 0));
      const m = String(Math.floor(sec / 60)).padStart(2, '0');
      const s = String(sec % 60).padStart(2, '0');
      return `${m}:${s}`;
    }

    // =========================================================================
    // 10. GUARANTEED INITIALIZATION WITH FULL TRY/CATCH SAFETY
    // =========================================================================
    try {
      window.addEventListener('resize', () => {
        try {
          applyWallpaperStyles();
          if (state.activeTab === 'papel_parede') renderCurrentTab();
        } catch (err) {
          console.warn('Erro no redimensionamento:', err);
        }
      });
    } catch (err) {}

    function bootHoKAcademyPro() {
      try {
        checkDailyResetIfNeeded();
      } catch (e) { surfaceRuntimeError('reset diário'); }

      try {
        applyWallpaperStyles();
      } catch (e) { surfaceRuntimeError('estilo de fundo'); }

      try {
        refreshHUD();
      } catch (e) { surfaceRuntimeError('atualização do painel'); }

      try {
        renderTabsBar();
      } catch (e) { surfaceRuntimeError('barra de abas'); }

      try {
        renderCurrentTab();
      } catch (e) {
        surfaceRuntimeError('conteúdo inicial');
        const container = document.getElementById('active-tab-container');
        if (container) container.innerHTML = buildInicioTabHTML();
      }

      try {
        refreshStudyClaimBar();
        updateDailyCountdown();
        setInterval(updateDailyCountdown, 1000);
      } catch (e) { surfaceRuntimeError('temporizador diário'); }

      try {
        const audio = document.getElementById('audio-engine');
        if (audio) {
          audio.addEventListener('ended', nextAudioTrack);
        }
      } catch (e) {}

      try {
        if ('speechSynthesis' in window) {
          window.speechSynthesis.onvoiceschanged = () => {
            try { window.speechSynthesis.getVoices(); } catch (vErr) {}
          };
        }
      } catch (e) {}

      try {
        if (!state.koalaDismissed) {
          setTimeout(() => openKoalaModal(false), 400);
        }
      } catch (e) {}
    }

    if (document.readyState === 'loading') {
      document.addEventListener('DOMContentLoaded', bootHoKAcademyPro);
    } else {
      bootHoKAcademyPro();
    }
  </script>
</body>
</html>
```
