# A3-Castelo-infinito 
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Acervo Digital - Entrada do Castelo Infinito (A-Frame)</title>

  <!-- Tailwind CSS para a interface UI 2D sobreposta -->
  <script src="https://cdn.tailwindcss.com"></script>

  <!-- A-Frame Library (aframe.io) -->
  <script src="https://aframe.io/releases/1.5.0/aframe.min.js"></script>

  <!-- Tone.js para efeitos sonoros sintetizados (Biwa / Koto tradicional) -->
  <script src="https://cdnjs.cloudflare.com/ajax/libs/tone/14.8.49/Tone.js"></script>

  <style>
    @import url('https://fonts.googleapis.com/css2?family=Cinzel:wght@600;800&family=Inter:wght@300;400;600&display=swap');

    body {
      margin: 0;
      overflow: hidden;
      font-family: 'Inter', sans-serif;
      background-color: #0b0706;
    }

    .font-jp-title {
      font-family: 'Cinzel', serif;
    }

    /* Efeito de brilho dourado/âmbar sutil */
    .shoji-glow {
      box-shadow: 0 0 25px rgba(245, 158, 11, 0.25);
    }
  </style>
</head>
<body>

  <!-- OVERLAY DE BOAS-VINDAS (Necessário para desbloquear áudio no navegador) -->
  <div id="intro-overlay" class="fixed inset-0 z-50 flex items-center justify-center bg-black/90 backdrop-blur-md p-4 transition-opacity duration-700">
    <div class="max-w-lg w-full bg-stone-950 border border-amber-700/50 rounded-2xl p-6 sm:p-8 text-center shoji-glow">
      <div class="inline-block px-3 py-1 mb-4 text-xs font-semibold tracking-widest uppercase text-amber-400 bg-amber-950/60 border border-amber-700/40 rounded-full">
        Exposição Virtual 3D • A-Frame
      </div>
      <h1 class="font-jp-title text-2xl sm:text-4xl font-extrabold text-amber-100 mb-3 tracking-wide">
        CASTELO INFINITO
      </h1>
      <p class="text-stone-300 text-sm sm:text-base mb-6 leading-relaxed">
        Adentre os salões labirínticos de arquitetura impossível. Explore a entrada dimensional e interaja com as <strong>3 obras de arte</strong> suspensas no vazio para revelar seus segredos e ativar o som do <em>Biwa</em>.
      </p>

      <div class="grid grid-cols-2 gap-3 text-left text-xs text-stone-400 bg-stone-900/80 p-4 rounded-xl mb-6 border border-stone-800">
        <div>
          <span class="text-amber-400 font-semibold block mb-1">🖥️ Computador:</span>
          Arraste o mouse para olhar • WASD / Setas para andar • Clique nas obras ou salas • Espaço para Respiração
        </div>
        <div>
          <span class="text-amber-400 font-semibold block mb-1">📱 Celular / VR:</span>
          Mova o aparelho ou deslize • Aponte o anel central para interagir • Toque duplo para Respiração
        </div>
      </div>

      <button id="enter-btn" class="w-full py-3.5 px-6 bg-gradient-to-r from-amber-700 via-amber-600 to-red-800 hover:from-amber-600 hover:to-red-700 text-white font-semibold rounded-xl shadow-lg transition-all transform hover:scale-[1.02] active:scale-95 cursor-pointer">
        Entrar no Castelo Infinito
      </button>
    </div>
  </div>

  <!-- HUD SUPERIOR (Controles rápidos e status) -->
  <div id="hud-bar" class="hidden fixed top-4 left-4 right-4 z-30 flex flex-wrap items-center justify-between gap-2 pointer-events-none">
    <div class="bg-stone-950/80 backdrop-blur-md border border-amber-800/40 px-4 py-2 rounded-xl pointer-events-auto flex items-center gap-3">
      <span class="w-2.5 h-2.5 rounded-full bg-amber-500 animate-pulse"></span>
      <div>
        <h2 class="font-jp-title text-xs sm:text-sm font-bold text-amber-200 tracking-wider">ENTRADA DO CASTELO INFINITO</h2>
        <p class="text-[11px] text-stone-400">Clique nas 3 obras ou nas salas flutuantes ao fundo</p>
      </div>
    </div>

    <div class="flex items-center gap-2 pointer-events-auto">
      <button id="replay-entry-btn" class="bg-stone-950/85 hover:bg-red-950/90 text-amber-200 border border-amber-700/50 px-3.5 py-2 rounded-xl text-xs font-medium transition flex items-center gap-2 cursor-pointer shadow-md" title="Repetir a queda dimensional de entrada">
        <span>🌀</span>
        <span class="hidden sm:inline">Reentrar no Portal</span>
      </button>
      <button id="biwa-btn" class="bg-stone-950/85 hover:bg-amber-950/90 text-amber-200 border border-amber-700/50 px-3.5 py-2 rounded-xl text-xs font-medium transition flex items-center gap-2 cursor-pointer shadow-md" title="Tocar acorde do Biwa para alterar a atmosfera">
        <span>🪕</span>
        <span class="hidden sm:inline">Tocar Biwa (Alterar Sala)</span>
      </button>
      <button id="breathing-toggle-btn" class="bg-gradient-to-r from-red-900/90 to-amber-800/90 hover:from-red-800 hover:to-amber-700 text-amber-100 border border-amber-500/60 px-3.5 py-2 rounded-xl text-xs font-semibold transition flex items-center gap-2 cursor-pointer shadow-md" title="Alternar Estilo de Respiração (Sol / Lua)">
        <span id="breathing-icon">🔥</span>
        <span id="breathing-label">Respiração do Sol</span>
      </button>
    </div>
  </div>

  <!-- INDICADOR DE TÉCNICA DE RESPIRAÇÃO / AÇÃO (Inferior Central) -->
  <div id="technique-banner" class="hidden fixed bottom-6 left-1/2 -translate-x-1/2 z-30 pointer-events-none text-center transition-all duration-300 opacity-0">
    <div class="bg-stone-950/85 backdrop-blur-md border border-amber-500/50 px-5 py-2 rounded-full shadow-xl">
      <span id="technique-text" class="font-jp-title text-xs sm:text-sm font-bold tracking-widest text-amber-300 uppercase">
        Hinokami Kagura • Enbu
      </span>
    </div>
  </div>

  <!-- FLASH DE TRANSIÇÃO DO PORTAL (Efeito visual ao atravessar as portas Shoji) -->
  <div id="portal-flash" class="pointer-events-none fixed inset-0 z-30 bg-amber-500/0 transition-colors duration-500"></div>

  <!-- MODAL DE DETALHES DA OBRA DE ARTE (Exibido ao clicar/interagir) -->
  <div id="art-modal" class="hidden fixed inset-0 z-40 flex items-end sm:items-center justify-center bg-black/70 backdrop-blur-sm p-4 transition-opacity">
    <div class="max-w-xl w-full bg-stone-950 border border-amber-600/60 rounded-2xl overflow-hidden shadow-2xl transform transition-all">
      <!-- Cabeçalho com cor temática da obra -->
      <div id="modal-banner" class="h-2 w-full bg-gradient-to-r from-amber-500 to-red-600"></div>

      <div class="p-6 sm:p-7">
        <div class="flex items-start justify-between gap-4 mb-4">
          <div>
            <span id="modal-tag" class="text-[11px] font-bold uppercase tracking-widest text-amber-400 block mb-1">
              Obra I • Acervo Dimensional
            </span>
            <h3 id="modal-title" class="font-jp-title text-xl sm:text-2xl font-bold text-white">
              Título da Obra
            </h3>
          </div>
          <button id="close-modal-btn" class="p-2 rounded-lg bg-stone-900 hover:bg-stone-800 text-stone-400 hover:text-white transition cursor-pointer" aria-label="Fechar">
            ✕
          </button>
        </div>

        <!-- Visualização ampliada -->
        <div class="w-full h-48 sm:h-56 rounded-xl overflow-hidden border border-stone-800 mb-5 bg-stone-900 flex items-center justify-center">
          <img id="modal-preview-img" src="" alt="Visualização da Obra" class="w-full h-full object-cover" />
        </div>

        <p id="modal-desc" class="text-stone-300 text-sm leading-relaxed mb-4">
          Descrição detalhada da obra de arte.
        </p>

        <div class="flex flex-wrap items-center justify-between gap-3 pt-4 border-t border-stone-800/80 text-xs text-stone-400">
          <span id="modal-meta">Técnica: Pintura Digital & Luz Volumétrica</span>
          <button id="action-effect-btn" class="px-4 py-2 rounded-lg bg-amber-700 hover:bg-amber-600 text-white font-semibold transition cursor-pointer">
            Ativar Ressonância da Obra
          </button>
        </div>
      </div>
    </div>
  </div>

  <!-- CENA 3D A-FRAME -->
  <a-scene
    id="infinity-scene"
    fog="type: exponential; color: #0c0705; density: 0.032"
    renderer="antialias: true; colorManagement: true; toneMapping: ACESFilmic"
    cursor="rayOrigin: mouse"
    raycaster="objects: .interactive-art, .interactive-bg-room">

    <!-- Gerenciamento de Assets (Texturas procedurais geradas via JavaScript + links externos) -->
    <a-assets id="scene-assets">
      <img id="tex-shoji" crossorigin="anonymous" />
      <img id="tex-wood" crossorigin="anonymous" />
      <img id="tex-tatami" crossorigin="anonymous" />
      <img id="tex-art-1" crossorigin="anonymous" />
      <img id="tex-art-2" crossorigin="anonymous" />
      <img id="tex-art-3" crossorigin="anonymous" />
    </a-assets>

    <!-- Céu abissal do Castelo Infinito -->
    <a-sky id="castle-sky" color="#090504"></a-sky>

    <!-- Iluminação Geral Dramática (Âmbar e Carmesim) -->
    <a-light id="ambient-light" type="ambient" color="#5c3a21" intensity="0.7"></a-light>
    <a-light id="main-point-light" type="point" position="0 7 0" color="#ff9d42" intensity="1.8" distance="35" decay="1.5"></a-light>
    <a-light type="point" position="0 -6 -10" color="#b91c1c" intensity="1.4" distance="30"></a-light>

    <!-- JOGADOR / CÂMERA COM CURSOR PARA VR E DESKTOP -->
    <a-entity id="rig" position="0 26 22" rotation="-42 0 0">
      <a-camera look-controls="pointerLockEnabled: false" wasd-controls="acceleration: 28">
        <!-- Retícula central para interação por olhar (Gaze) ou toque -->
        <a-entity
          cursor="fuse: true; fuseTimeout: 1400"
          position="0 0 -1"
          geometry="primitive: ring; radiusInner: 0.014; radiusOuter: 0.022"
          material="color: #fbbf24; shader: flat; opacity: 0.85"
          raycaster="objects: .interactive-art, .interactive-bg-room"
          animation__fusing="property: scale; startEvents: fusing; easing: easeInCubic; dur: 1400; from: 1 1 1; to: 1.8 1.8 1.8"
          animation__mouseleave="property: scale; startEvents: mouseleave; easing: easeOutCubic; dur: 200; to: 1 1 1">
        </a-entity>
      </a-camera>
    </a-entity>

    <!-- =====================================================================
         PORTAL DE ENTRADA DIMENSIONAL (Portas Shoji Suspensas no Vazio)
         ===================================================================== -->
    <a-entity id="dimensional-portal" position="0 18 17" rotation="-35 0 0">
      <a-box position="0 3.2 0" width="7.4" height="0.4" depth="0.5" color="#1c0d0a"></a-box>
      <a-box position="0 -3.2 0" width="7.4" height="0.4" depth="0.5" color="#1c0d0a"></a-box>
      <a-box position="-3.5 0 0" width="0.4" height="6.8" depth="0.5" color="#1c0d0a"></a-box>
      <a-box position="3.5 0 0" width="0.4" height="6.8" depth="0.5" color="#1c0d0a"></a-box>

      <a-plane id="portal-door-left" position="-1.65 0 0" width="3.3" height="6.0" src="#tex-shoji"
               material="emissive: #ff9838; emissiveIntensity: 0.85; side: double"></a-plane>

      <a-plane id="portal-door-right" position="1.65 0 0" width="3.3" height="6.0" src="#tex-shoji"
               material="emissive: #ff9838; emissiveIntensity: 0.85; side: double"></a-plane>

      <a-light type="point" position="0 0 1" color="#fbbf24" intensity="2.5" distance="18"></a-light>
    </a-entity>

    <!-- =====================================================================
         ARQUITETURA DA ENTRADA DO CASTELO INFINITO
         ===================================================================== -->

    <!-- Plataforma Principal de Entrada (Ponte / Passarela de Madeira) -->
    <a-entity id="entrance-bridge">
      <a-box position="0 -0.2 1" width="6.5" height="0.4" depth="18" src="#tex-tatami" repeat="3 9" material="roughness: 0.8"></a-box>
      <a-box position="-3.35 0.1 1" width="0.3" height="0.8" depth="18.2" src="#tex-wood"></a-box>
      <a-box position="3.35 0.1 1" width="0.3" height="0.8" depth="18.2" src="#tex-wood"></a-box>

      <a-box position="-3.35 0.95 1" width="0.18" height="0.15" depth="18.2" color="#4a1511"></a-box>
      <a-box position="3.35 0.95 1" width="0.18" height="0.15" depth="18.2" color="#4a1511"></a-box>
    </a-entity>

    <!-- Salão Central Suspenso (Onde ficam as 3 Obras de Arte) -->
    <a-entity id="main-sanctuary" position="0 0 -9">
      <a-box position="0 -0.25 0" width="14" height="0.5" depth="12" src="#tex-tatami" repeat="6 5"></a-box>

      <!-- Pilares Monumentais de Madeira -->
      <a-box position="-6.5 4.5 -5.5" width="0.7" height="10" depth="0.7" src="#tex-wood"></a-box>
      <a-box position="6.5 4.5 -5.5" width="0.7" height="10" depth="0.7" src="#tex-wood"></a-box>
      <a-box position="-6.5 4.5 5.5" width="0.7" height="10" depth="0.7" src="#tex-wood"></a-box>
      <a-box position="6.5 4.5 5.5" width="0.7" height="10" depth="0.7" src="#tex-wood"></a-box>

      <!-- Vigas Superiores e Telhado Invertido Suspenso -->
      <a-box position="0 9.2 0" width="15" height="0.6" depth="13" src="#tex-wood"></a-box>
      <a-box position="0 8.5 -5.5" width="13.5" height="0.5" depth="0.5" color="#3b120e"></a-box>

      <!-- Parede de Fundo com Painéis Shoji Iluminados -->
      <a-plane position="0 4.3 -5.6" width="12.4" height="8.2" src="#tex-shoji" repeat="4 2" material="emissive: #ff9838; emissiveIntensity: 0.45"></a-plane>

      <!-- Lanternas Tradicionais Pendentes -->
      <a-entity position="-4.5 6.2 -3.5" animation="property: rotation; to: 0 0 4; dir: alternate; dur: 2600; loop: true; easing: easeInOutSine">
        <a-cylinder radius="0.02" height="2.5" position="0 1.25 0" color="#1c1917"></a-cylinder>
        <a-box width="0.55" height="0.75" depth="0.55" color="#f59e0b" material="emissive: #f97316; emissiveIntensity: 0.9"></a-box>
      </a-entity>

      <a-entity position="4.5 6.2 -3.5" animation="property: rotation; to: 0 0 -4; dir: alternate; dur: 2900; loop: true; easing: easeInOutSine">
        <a-cylinder radius="0.02" height="2.5" position="0 1.25 0" color="#1c1917"></a-cylinder>
        <a-box width="0.55" height="0.75" depth="0.55" color="#f59e0b" material="emissive: #f97316; emissiveIntensity: 0.9"></a-box>
      </a-entity>

      <!-- =================================================================
           AS 3 OBRAS DE ARTE INTERATIVAS
           ================================================================= -->

      <!-- OBRA 1 (Esquerda): Presságio da Destruição (Akaza) -->
      <a-entity id="art-pedestal-1" position="-4.2 2.4 -2.2" rotation="0 32 0">
        <a-box width="2.7" height="3.5" depth="0.18" color="#1c0d0a"></a-box>
        <a-box width="2.5" height="3.3" depth="0.21" color="#b45309"></a-box>

        <a-plane
          id="art-canvas-1"
          class="interactive-art"
          data-art-id="1"
          position="0 0 0.12"
          width="2.3"
          height="3.1"
          src="#tex-art-1"
          material="shader: standard; roughness: 0.3; metalness: 0.1"
          animation__hover="property: scale; startEvents: mouseenter; to: 1.06 1.06 1.06; dur: 250"
          animation__leave="property: scale; startEvents: mouseleave; to: 1 1 1; dur: 250">
        </a-plane>

        <a-light type="point" position="0 0.5 1.2" color="#fb923c" intensity="0.9" distance="5"></a-light>
        <a-box position="0 -2.1 0.1" width="1.95" height="0.32" depth="0.08" color="#1c1917">
          <a-text value="I. PRESSAGIO DA DESTRUICAO" align="center" color="#fda4af" width="3.0" position="0 0 0.05"></a-text>
        </a-box>
      </a-entity>

      <!-- OBRA 2 (Centro - Destaque): Imperador (Michael Kaiser) -->
      <a-entity id="art-pedestal-2" position="0 2.7 -4.6" rotation="0 0 0"
                animation="property: position; to: 0 2.95 -4.6; dir: alternate; dur: 3200; loop: true; easing: easeInOutSine">
        <a-box width="3.3" height="4.1" depth="0.22" color="#1c0d0a"></a-box>
        <a-box width="3.05" height="3.85" depth="0.25" color="#dc2626"></a-box>

        <a-plane
          id="art-canvas-2"
          class="interactive-art"
          data-art-id="2"
          position="0 0 0.14"
          width="2.8"
          height="3.6"
          src="#tex-art-2"
          material="shader: standard; roughness: 0.25; metalness: 0.2"
          animation__hover="property: scale; startEvents: mouseenter; to: 1.06 1.06 1.06; dur: 250"
          animation__leave="property: scale; startEvents: mouseleave; to: 1 1 1; dur: 250">
        </a-plane>

        <a-light type="point" position="0 0.5 1.5" color="#f87171" intensity="1.2" distance="6"></a-light>
        <a-box position="0 -2.45 0.1" width="2.0" height="0.35" depth="0.08" color="#1c1917">
          <a-text value="II. IMPERADOR" align="center" color="#93c5fd" width="3.4" position="0 0 0.05"></a-text>
        </a-box>
      </a-entity>

      <!-- OBRA 3 (Direita): Guerra (Asa Mitaka) -->
      <a-entity id="art-pedestal-3" position="4.2 2.4 -2.2" rotation="0 -32 0">
        <a-box width="2.7" height="3.5" depth="0.18" color="#1c0d0a"></a-box>
        <a-box width="2.5" height="3.3" depth="0.21" color="#6d28d9"></a-box>

        <a-plane
          id="art-canvas-3"
          class="interactive-art"
          data-art-id="3"
          position="0 0 0.12"
          width="2.3"
          height="3.1"
          src="#tex-art-3"
          material="shader: standard; roughness: 0.3; metalness: 0.15"
          animation__hover="property: scale; startEvents: mouseenter; to: 1.06 1.06 1.06; dur: 250"
          animation__leave="property: scale; startEvents: mouseleave; to: 1 1 1; dur: 250">
        </a-plane>

        <a-light type="point" position="0 0.5 1.2" color="#f87171" intensity="0.9" distance="5"></a-light>
        <a-box position="0 -2.1 0.1" width="1.7" height="0.32" depth="0.08" color="#1c1917">
          <a-text value="III. GUERRA" align="center" color="#fca5a5" width="3.2" position="0 0 0.05"></a-text>
        </a-box>
      </a-entity>
    </a-entity>

    <!-- =====================================================================
         ESTRUTURAS FLUTUANTES DESAFIANDO A GRAVIDADE (Efeito Castelo Infinito)
         ===================================================================== -->
    <a-entity id="floating-architecture"></a-entity>

    <!-- =====================================================================
         EFEITOS DE RESPIRAÇÃO & PARTÍCULAS DIMENSIONAIS (Brasas e Cortes 3D)
         ===================================================================== -->
    <a-entity id="ambient-embers"></a-entity>
    <a-entity id="slash-effects-container"></a-entity>

  </a-scene>

  <script>
    /**
     * DADOS DO ACERVO DIGITAL (As 3 Obras de Arte Interativas)
     */
    const ARTWORKS_DATA = {
      1: {
        tag: "Obra I • Lua Superior Três — Akaza",
        title: "Presságio da Destruição",
        desc: "Inspirada em Akaza, o temível Lua Superior Três, esta obra retrata a aura de combate avassaladora da técnica Destruição Mortífera (Hakai Satsu). O brilho intenso e a composição geométrica evocam a Bússola de Agulhas que detecta o espírito de luta dos oponentes nos corredores do Castelo Infinito.",
        meta: "Acervo Dimensional • Série Luas Superiores — Akaza (2026)",
        bannerClass: "from-rose-600 via-pink-700 to-indigo-900",
        skyColor: "#190612",
        lightColor: "#f43f5e",
        note: "D3"
      },
      2: {
        tag: "Obra II • Blue Lock — Michael Kaiser",
        title: "Imperador",
        desc: "Dedicada a Michael Kaiser, o autoproclamado 'Imperador' do campo e prodígio da Seleção Alemã em Blue Lock, esta obra traduz sua arrogância calculada, precisão cirúrgica e o impacto fulminante do Kaiser Impact em meio ao caos arquitetônico do Castelo Infinito.",
        meta: "Acervo Dimensional • Série Blue Lock — Michael Kaiser (2026)",
        bannerClass: "from-sky-500 via-blue-700 to-rose-700",
        skyColor: "#061024",
        lightColor: "#38bdf8",
        note: "A2"
      },
      3: {
        tag: "Obra III • Chainsaw Man — Asa Mitaka",
        title: "Guerra",
        desc: "Retratando Asa Mitaka em sua conexão sombria com o Demônio da Guerra (Yoru) em Chainsaw Man, esta obra captura o conflito interno entre a fragilidade humana de Asa e o impulso implacável de transformar aquilo que lhe pertence em armas mortais dentro de um cenário distorcido.",
        meta: "Acervo Dimensional • Série Chainsaw Man — Asa Mitaka (2026)",
        bannerClass: "from-red-700 via-rose-800 to-stone-900",
        skyColor: "#1a0507",
        lightColor: "#ef4444",
        note: "E3"
      }
    };

    let currentActiveArtId = null;
    let biwaSynth = null;
    let roomShifted = false;
    let currentBreathingStyle = 'sun'; // 'sun' (Hinokami Kagura) ou 'moon' (Tsuki no Kokyu)
    let slashIndex = 0;

    const BREATHING_FORMS = {
      sun: [
        "Hinokami Kagura • Primeira Forma: Valsa (Enbu)",
        "Hinokami Kagura • Halo Solar do Dragão",
        "Hinokami Kagura • Sol Ardente",
        "Hinokami Kagura • Roda de Fogo (Kasha)"
      ],
      moon: [
        "Respiração da Lua • Primeira Forma: Lua Sombria",
        "Respiração da Lua • Flores de Pérola ao Luar",
        "Respiração da Lua • Lua Crescente Solitária",
        "Respiração da Lua • Espelho do Infortúnio"
      ]
    };

    /**
     * Auxiliar para carregar imagem do Google Drive com fallback procedural
     */
    function loadDriveImageWithFallback(driveFileId, texElementId, canvasPlaneId, fallbackDataUrl) {
      const texEl = document.getElementById(texElementId);
      texEl.src = fallbackDataUrl;

      const driveDirectUrl = `https://lh3.googleusercontent.com/d/${driveFileId}=w1000`;
      const driveImg = new Image();
      driveImg.crossOrigin = 'anonymous';
      driveImg.onload = () => {
        texEl.src = driveDirectUrl;
        const plane = document.getElementById(canvasPlaneId);
        if (plane) {
          plane.setAttribute('material', 'src', `#${texElementId}`);
        }
      };
      driveImg.onerror = () => {
        const altDriveUrl = `https://drive.google.com/uc?export=view&id=${driveFileId}`;
        const altImg = new Image();
        altImg.crossOrigin = 'anonymous';
        altImg.onload = () => {
          texEl.src = altDriveUrl;
          const plane = document.getElementById(canvasPlaneId);
          if (plane) {
            plane.setAttribute('material', 'src', `#${texElementId}`);
          }
        };
        altImg.src = altDriveUrl;
      };
      driveImg.src = driveDirectUrl;
    }

    /**
     * 1. GERAÇÃO PROCEDURAL DE TEXTURAS E OBRAS DE ARTE EM CANVAS
     */
    function generateProceduralAssets() {
      // A. Textura Shoji (Portas de papel japonês iluminadas)
      const shojiCanvas = document.createElement('canvas');
      shojiCanvas.width = 512;
      shojiCanvas.height = 512;
      const sCtx = shojiCanvas.getContext('2d');
      const sGrad = sCtx.createRadialGradient(256, 256, 30, 256, 256, 320);
      sGrad.addColorStop(0, '#fffbeb');
      sGrad.addColorStop(1, '#d97706');
      sCtx.fillStyle = sGrad;
      sCtx.fillRect(0, 0, 512, 512);
      sCtx.strokeStyle = '#29150c';
      sCtx.lineWidth = 14;
      sCtx.strokeRect(0, 0, 512, 512);
      sCtx.lineWidth = 6;
      for (let i = 1; i < 4; i++) {
        sCtx.beginPath();
        sCtx.moveTo(i * 128, 0);
        sCtx.lineTo(i * 128, 512);
        sCtx.stroke();
        sCtx.beginPath();
        sCtx.moveTo(0, i * 128);
        sCtx.lineTo(512, i * 128);
        sCtx.stroke();
      }
      document.getElementById('tex-shoji').src = shojiCanvas.toDataURL();

      // B. Textura de Madeira Escura
      const woodCanvas = document.createElement('canvas');
      woodCanvas.width = 256;
      woodCanvas.height = 256;
      const wCtx = woodCanvas.getContext('2d');
      wCtx.fillStyle = '#24110c';
      wCtx.fillRect(0, 0, 256, 256);
      wCtx.strokeStyle = '#3b1c14';
      wCtx.lineWidth = 2;
      for (let y = 0; y < 256; y += 8) {
        wCtx.beginPath();
        wCtx.moveTo(0, y);
        wCtx.bezierCurveTo(80, y + 4, 170, y - 4, 256, y);
        wCtx.stroke();
      }
      document.getElementById('tex-wood').src = woodCanvas.toDataURL();

      // C. Textura de Tatame Japonês
      const tatamiCanvas = document.createElement('canvas');
      tatamiCanvas.width = 256;
      tatamiCanvas.height = 256;
      const tCtx = tatamiCanvas.getContext('2d');
      tCtx.fillStyle = '#4d462b';
      tCtx.fillRect(0, 0, 256, 256);
      tCtx.fillStyle = 'rgba(255,255,255,0.04)';
      for (let y = 0; y < 256; y += 4) {
        tCtx.fillRect(0, y, 256, 1);
      }
      tCtx.strokeStyle = '#1f291a';
      tCtx.lineWidth = 10;
      tCtx.strokeRect(0, 0, 256, 256);
      document.getElementById('tex-tatami').src = tatamiCanvas.toDataURL();

      // D. Obra 1 Fallback + Google Drive
      const art1 = document.createElement('canvas');
      art1.width = 512;
      art1.height = 680;
      const a1 = art1.getContext('2d');
      const g1 = a1.createLinearGradient(0, 0, 512, 680);
      g1.addColorStop(0, '#190612');
      g1.addColorStop(0.5, '#9d174d');
      g1.addColorStop(1, '#14050d');
      a1.fillStyle = g1;
      a1.fillRect(0, 0, 512, 680);
      a1.beginPath();
      a1.arc(256, 320, 145, 0, Math.PI * 2);
      a1.strokeStyle = '#fb7185';
      a1.lineWidth = 8;
      a1.stroke();
      loadDriveImageWithFallback('1qAqFavVwhlyL5zyqFs7DkBcytZLBnq-S', 'tex-art-1', 'art-canvas-1', art1.toDataURL());

      // E. Obra 2 Fallback + Google Drive
      const art2 = document.createElement('canvas');
      art2.width = 512;
      art2.height = 680;
      const a2 = art2.getContext('2d');
      a2.fillStyle = '#061024';
      a2.fillRect(0, 0, 512, 680);
      a2.strokeStyle = '#38bdf8';
      a2.lineWidth = 4;
      a2.strokeRect(48, 64, 416, 552);
      loadDriveImageWithFallback('1M6QlFq2Ah6lmWBgduph8LYye_GVcGhbm', 'tex-art-2', 'art-canvas-2', art2.toDataURL());

      // F. Obra 3 Fallback + Google Drive
      const art3 = document.createElement('canvas');
      art3.width = 512;
      art3.height = 680;
      const a3 = art3.getContext('2d');
      const g3 = a3.createLinearGradient(0, 0, 0, 680);
      g3.addColorStop(0, '#1a0507');
      g3.addColorStop(0.6, '#7f1d1d');
      g3.addColorStop(1, '#09090b');
      a3.fillStyle = g3;
      a3.fillRect(0, 0, 512, 680);
      loadDriveImageWithFallback('1cTkuINYmBm7bnxrAC_RCN4gc3wphTQ0r', 'tex-art-3', 'art-canvas-3', art3.toDataURL());
    }

    /**
     * 2. CONSTRUÇÃO DA ARQUITETURA LABIRÍNTICA FLUTUANTE E PARTÍCULAS
     */
    function buildInfinityCastleSurroundings() {
      const container = document.getElementById('floating-architecture');
      const structures = [
        { pos: "-16 8 -22", rot: "0 25 90", scale: "1.2 1.2 1.2" },
        { pos: "18 11 -24", rot: "180 -30 0", scale: "1.3 1.3 1.3" },
        { pos: "-19 -5 -12", rot: "0 45 -90", scale: "1.1 1.1 1.1" },
        { pos: "19 -4 -14", rot: "15 -50 180", scale: "1.1 1.1 1.1" },
        { pos: "0 17 -25", rot: "180 0 0", scale: "1.5 1.2 1.4" },
        { pos: "0 -12 -18", rot: "0 180 0", scale: "1.4 1.2 1.4" },
        { pos: "-14 14 2", rot: "0 70 90", scale: "1 1 1" },
        { pos: "15 12 4", rot: "180 -75 0", scale: "1 1 1" }
      ];

      structures.forEach((st, idx) => {
        const room = document.createElement('a-entity');
        room.setAttribute('position', st.pos);
        room.setAttribute('rotation', st.rot);
        room.setAttribute('scale', st.scale);
        room.setAttribute('class', 'interactive-bg-room');
        room.dataset.summoned = 'false';
        room.dataset.roomIndex = idx + 1;

        room.setAttribute('animation__float', `property: position; to: ${st.pos.split(' ')[0]} ${parseFloat(st.pos.split(' ')[1]) + (idx % 2 === 0 ? 1.2 : -1.2)} ${st.pos.split(' ')[2]}; dir: alternate; dur: ${4500 + idx * 600}; loop: true; easing: easeInOutSine`);

        const floor = document.createElement('a-box');
        floor.setAttribute('width', '7');
        floor.setAttribute('height', '0.4');
        floor.setAttribute('depth', '7');
        floor.setAttribute('src', '#tex-wood');

        const shoji = document.createElement('a-plane');
        shoji.setAttribute('position', '0 2.5 -3.3');
        shoji.setAttribute('width', '6.4');
        shoji.setAttribute('height', '4.6');
        shoji.setAttribute('src', '#tex-shoji');
        shoji.setAttribute('material', 'emissive: #f97316; emissiveIntensity: 0.55; side: double');

        const stairs = document.createElement('a-box');
        stairs.setAttribute('position', '2.5 1.2 2.2');
        stairs.setAttribute('rotation', '35 0 0');
        stairs.setAttribute('width', '1.8');
        stairs.setAttribute('height', '0.25');
        stairs.setAttribute('depth', '5.5');
        stairs.setAttribute('color', '#3b150e');

        room.appendChild(floor);
        room.appendChild(shoji);
        room.appendChild(stairs);

        room.addEventListener('click', (e) => {
          e.stopPropagation();
          summonBackgroundRoom(room, shoji, st);
        });

        room.addEventListener('mouseenter', () => {
          if (room.dataset.summoned === 'false') {
            shoji.setAttribute('material', 'emissive: #fbbf24; emissiveIntensity: 1.05; side: double');
          }
        });

        room.addEventListener('mouseleave', () => {
          if (room.dataset.summoned === 'false') {
            shoji.setAttribute('material', 'emissive: #f97316; emissiveIntensity: 0.55; side: double');
          }
        });

        container.appendChild(room);
      });

      const embersContainer = document.getElementById('ambient-embers');
      for (let i = 0; i < 45; i++) {
        const ember = document.createElement('a-sphere');
        const x = (Math.random() - 0.5) * 26;
        const y = Math.random() * 12;
        const z = (Math.random() - 0.5) * 26 - 4;
        const radius = 0.03 + Math.random() * 0.04;
        ember.setAttribute('position', `${x} ${y} ${z}`);
        ember.setAttribute('radius', radius);
        ember.setAttribute('color', i % 3 === 0 ? '#ef4444' : '#fbbf24');
        ember.setAttribute('material', 'shader: flat; opacity: 0.8');
        ember.setAttribute('animation', {
          property: 'position',
          to: `${x + (Math.random() - 0.5) * 2} ${y + 3 + Math.random() * 3} ${z + (Math.random() - 0.5) * 2}`,
          dir: 'alternate',
          dur: 3000 + Math.random() * 3500,
          loop: true,
          easing: 'easeInOutSine'
        });
        embersContainer.appendChild(ember);
      }
    }

    /**
     * 3. SINTETIZADOR DE ÁUDIO TRADICIONAL (Som de Biwa via Tone.js)
     */
    function initAudio() {
      if (!biwaSynth && typeof Tone !== 'undefined') {
        biwaSynth = new Tone.PluckSynth({
          attackNoise: 1.8,
          dampening: 2800,
          resonance: 0.94
        }).toDestination();
      }
    }

    function playBiwaChord(baseNote = "D3") {
      try {
        initAudio();
        if (Tone.context.state !== 'running') {
          Tone.start();
        }
        if (biwaSynth) {
          biwaSynth.triggerAttack(baseNote);
          setTimeout(() => biwaSynth.triggerAttack("A3"), 140);
        }
      } catch (e) {
        console.warn("Áudio aguardando interação:", e);
      }
    }

    /**
     * 4. LÓGICA DE INTERAÇÃO COM AS OBRAS, ARQUITETURA E RESPIRAÇÃO
     */
    function openArtworkModal(artId) {
      const data = ARTWORKS_DATA[artId];
      if (!data) return;

      currentActiveArtId = artId;
      playBiwaChord(data.note);

      document.getElementById('modal-tag').textContent = data.tag;
      document.getElementById('modal-title').textContent = data.title;
      document.getElementById('modal-desc').textContent = data.desc;
      document.getElementById('modal-meta').textContent = data.meta;

      const banner = document.getElementById('modal-banner');
      banner.className = `h-2 w-full bg-gradient-to-r ${data.bannerClass}`;

      const artImgSrc = document.getElementById(`tex-art-${artId}`).src;
      document.getElementById('modal-preview-img').src = artImgSrc;

      document.getElementById('art-modal').classList.remove('hidden');
    }

    function triggerArtworkResonance() {
      if (!currentActiveArtId) return;
      const data = ARTWORKS_DATA[currentActiveArtId];

      const sky = document.getElementById('castle-sky');
      const scene = document.getElementById('infinity-scene');
      const mainLight = document.getElementById('main-point-light');

      sky.setAttribute('color', data.skyColor);
      scene.setAttribute('fog', `type: exponential; color: ${data.skyColor}; density: 0.03`);
      mainLight.setAttribute('color', data.lightColor);
      mainLight.setAttribute('intensity', '2.4');

      playBiwaChord(data.note);
      document.getElementById('art-modal').classList.add('hidden');
    }

    function shiftCastleArchitecture() {
      playBiwaChord("G2");
      const floating = document.getElementById('floating-architecture');
      roomShifted = !roomShifted;

      floating.setAttribute('animation__biwa', {
        property: 'rotation',
        to: roomShifted ? '0 0 90' : '0 0 0',
        dur: 1600,
        easing: 'easeInOutBack'
      });
    }

    function summonBackgroundRoom(roomEl, shojiEl, originalSpec) {
      const isSummoned = roomEl.dataset.summoned === 'true';
      const roomIdx = roomEl.dataset.roomIndex;
      const origParts = originalSpec.pos.split(' ').map(Number);

      const angle = (roomIdx * 0.85) - 1.4;
      const summonedPos = `${(Math.sin(angle) * 9.5).toFixed(2)} ${(2.5 + (roomIdx % 3) * 1.4).toFixed(2)} ${(-11 + Math.cos(angle) * 3.5).toFixed(2)}`;
      const targetPos = isSummoned ? originalSpec.pos : summonedPos;

      roomEl.dataset.summoned = isSummoned ? 'false' : 'true';
      roomEl.removeAttribute('animation__float');

      roomEl.setAttribute('animation__travel', {
        property: 'position',
        to: targetPos,
        dur: 1400,
        easing: 'easeInOutCubic'
      });

      roomEl.setAttribute('animation__twist', {
        property: 'rotation',
        to: isSummoned ? originalSpec.rot : `${(origParts[0] + 180) % 360} 0 0`,
        dur: 1400,
        easing: 'easeInOutCubic'
      });

      shojiEl.setAttribute('material', {
        emissive: isSummoned ? '#f97316' : '#ef4444',
        emissiveIntensity: isSummoned ? 0.55 : 1.35,
        side: 'double'
      });

      setTimeout(() => {
        const baseParts = targetPos.split(' ').map(Number);
        const floatDelta = roomIdx % 2 === 0 ? 1.1 : -1.1;
        roomEl.setAttribute('animation__float', {
          property: 'position',
          to: `${baseParts[0]} ${(baseParts[1] + floatDelta).toFixed(2)} ${baseParts[2]}`,
          dir: 'alternate',
          dur: 4200,
          loop: true,
          easing: 'easeInOutSine'
        });
      }, 1450);

      playBiwaChord(isSummoned ? "A2" : "D3");
      const banner = document.getElementById('technique-banner');
      const techText = document.getElementById('technique-text');
      techText.textContent = isSummoned
        ? `Biwa • Sala Dimensional #${roomIdx} Recolhida ao Abismo`
        : `Biwa • Sala Dimensional #${roomIdx} Invocada para o Salão`;
      techText.className = 'font-jp-title text-xs sm:text-sm font-bold tracking-widest uppercase text-amber-300';
      banner.classList.remove('hidden', 'opacity-0');
      banner.classList.add('opacity-100');

      clearTimeout(window.techBannerTimer);
      window.techBannerTimer = setTimeout(() => {
        banner.classList.remove('opacity-100');
        banner.classList.add('opacity-0');
      }, 1700);
    }

    function performBreathingSlash() {
      const forms = BREATHING_FORMS[currentBreathingStyle];
      const formName = forms[slashIndex % forms.length];
      slashIndex++;

      const isSun = currentBreathingStyle === 'sun';
      const primaryColor = isSun ? '#f97316' : '#a855f7';
      const secondaryColor = isSun ? '#fef08a' : '#e9d5ff';

      playBiwaChord(isSun ? "E3" : "B2");

      const banner = document.getElementById('technique-banner');
      const techText = document.getElementById('technique-text');
      techText.textContent = formName;
      techText.className = `font-jp-title text-xs sm:text-sm font-bold tracking-widest uppercase ${isSun ? 'text-amber-300' : 'text-purple-300'}`;
      banner.classList.remove('hidden', 'opacity-0');
      banner.classList.add('opacity-100');

      clearTimeout(window.techBannerTimer);
      window.techBannerTimer = setTimeout(() => {
        banner.classList.remove('opacity-100');
        banner.classList.add('opacity-0');
      }, 1800);

      const rig = document.getElementById('rig');
      const container = document.getElementById('slash-effects-container');
      const slash = document.createElement('a-torus');

      const rigPos = rig.getAttribute('position') || { x: 0, y: 0, z: 8 };
      slash.setAttribute('position', `${rigPos.x} ${rigPos.y + 1.5} ${rigPos.z - 3.2}`);
      slash.setAttribute('rotation', `${(Math.random() - 0.5) * 50} 0 ${(Math.random() - 0.5) * 110}`);
      slash.setAttribute('radius', '1.8');
      slash.setAttribute('tube', '0.06');
      slash.setAttribute('arc', '135');
      slash.setAttribute('color', primaryColor);
      slash.setAttribute('material', `emissive: ${secondaryColor}; emissiveIntensity: 1.5; transparent: true; opacity: 0.95; side: double`);

      slash.setAttribute('animation__fly', {
        property: 'position',
        to: `${rigPos.x} ${rigPos.y + 1.5} ${rigPos.z - 12}`,
        dur: 550,
        easing: 'easeOutCubic'
      });
      slash.setAttribute('animation__scale', {
        property: 'scale',
        to: '1.8 1.8 1.8',
        dur: 550,
        easing: 'easeOutQuad'
      });
      slash.setAttribute('animation__fade', {
        property: 'material.opacity',
        to: '0',
        dur: 550,
        easing: 'easeInQuad'
      });

      container.appendChild(slash);
      setTimeout(() => {
        if (slash.parentNode) slash.parentNode.removeChild(slash);
      }, 600);
    }

    /**
     * 5. INICIALIZAÇÃO DE EVENTOS AO CARREGAR A PÁGINA
     */
    window.addEventListener('DOMContentLoaded', () => {
      generateProceduralAssets();
      buildInfinityCastleSurroundings();

      document.getElementById('enter-btn').addEventListener('click', () => {
        const overlay = document.getElementById('intro-overlay');
        overlay.classList.add('opacity-0');
        setTimeout(() => {
          overlay.classList.add('hidden');
          document.getElementById('hud-bar').classList.remove('hidden');
          triggerDimensionalEntrance();
        }, 500);
      });

      document.getElementById('replay-entry-btn').addEventListener('click', () => {
        triggerDimensionalEntrance();
      });

      document.querySelectorAll('.interactive-art').forEach((el) => {
        el.addEventListener('click', (e) => {
          e.stopPropagation();
          const artId = el.getAttribute('data-art-id');
          openArtworkModal(artId);
        });
      });

      document.getElementById('close-modal-btn').addEventListener('click', () => {
        document.getElementById('art-modal').classList.add('hidden');
      });

      document.getElementById('action-effect-btn').addEventListener('click', triggerArtworkResonance);

      document.getElementById('biwa-btn').addEventListener('click', shiftCastleArchitecture);

      document.getElementById('breathing-toggle-btn').addEventListener('click', () => {
        currentBreathingStyle = currentBreathingStyle === 'sun' ? 'moon' : 'sun';
        const isSun = currentBreathingStyle === 'sun';
        document.getElementById('breathing-icon').textContent = isSun ? '🔥' : '🌙';
        document.getElementById('breathing-label').textContent = isSun ? 'Respiração do Sol' : 'Respiração da Lua';
        const btn = document.getElementById('breathing-toggle-btn');
        btn.className = isSun
          ? 'bg-gradient-to-r from-red-900/90 to-amber-800/90 hover:from-red-800 hover:to-amber-700 text-amber-100 border border-amber-500/60 px-3.5 py-2 rounded-xl text-xs font-semibold transition flex items-center gap-2 cursor-pointer shadow-md'
          : 'bg-gradient-to-r from-purple-950/90 to-indigo-900/90 hover:from-purple-900 hover:to-indigo-800 text-purple-100 border border-purple-500/60 px-3.5 py-2 rounded-xl text-xs font-semibold transition flex items-center gap-2 cursor-pointer shadow-md';
        performBreathingSlash();
      });

      window.addEventListener('keydown', (e) => {
        if (e.code === 'Space' && document.getElementById('intro-overlay').classList.contains('hidden')) {
          e.preventDefault();
          performBreathingSlash();
        }
      });

      document.getElementById('infinity-scene').addEventListener('dblclick', () => {
        if (document.getElementById('intro-overlay').classList.contains('hidden') &&
            document.getElementById('art-modal').classList.contains('hidden')) {
          performBreathingSlash();
        }
      });
    });

    /**
     * 6. SEQUÊNCIA INTERATIVA DE ENTRADA NO CASTELO INFINITO
     */
    function triggerDimensionalEntrance() {
      const rig = document.getElementById('rig');
      const doorLeft = document.getElementById('portal-door-left');
      const doorRight = document.getElementById('portal-door-right');
      const portal = document.getElementById('dimensional-portal');
      const flash = document.getElementById('portal-flash');
      const floating = document.getElementById('floating-architecture');

      portal.setAttribute('visible', 'true');
      doorLeft.setAttribute('position', '-1.65 0 0');
      doorRight.setAttribute('position', '1.65 0 0');
      rig.setAttribute('position', '0 26 22');
      rig.setAttribute('rotation', '-42 0 0');

      playBiwaChord("D2");

      setTimeout(() => {
        doorLeft.setAttribute('animation', {
          property: 'position',
          to: '-4.8 0 0',
          dur: 950,
          easing: 'easeOutCubic'
        });
        doorRight.setAttribute('animation', {
          property: 'position',
          to: '4.8 0 0',
          dur: 950,
          easing: 'easeOutCubic'
        });
      }, 350);

      setTimeout(() => {
        playBiwaChord("A2");
        flash.classList.remove('bg-amber-500/0');
        flash.classList.add('bg-amber-400/40');

        setTimeout(() => {
          flash.classList.remove('bg-amber-400/40');
          flash.classList.add('bg-amber-500/0');
        }, 450);

        rig.setAttribute('animation__fall', {
          property: 'position',
          from: '0 26 22',
          to: '0 0 8',
          dur: 2800,
          easing: 'easeInOutQuart'
        });

        rig.setAttribute('animation__level', {
          property: 'rotation',
          from: '-42 0 0',
          to: '0 0 0',
          dur: 2800,
          easing: 'easeInOutCubic'
        });

        floating.setAttribute('animation__entryspin', {
          property: 'rotation',
          from: '0 0 -45',
          to: '0 0 0',
          dur: 3000,
          easing: 'easeOutCubic'
        });
      }, 1100);

      setTimeout(() => {
        playBiwaChord("D3");
        portal.setAttribute('visible', 'false');
      }, 3950);
    }
  </script>
</body>
</html>
