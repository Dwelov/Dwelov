<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title></title>
  <script src="https://cdn.tailwindcss.com"></script>
  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    html, body {
      width: 100%;
      height: 100%;
      overflow: hidden;
      background: radial-gradient(circle at 50% 42%, #0F172A 0%, #0A0A0A 78%, #050505 100%);
    }

    /* Ambient subtle grid */
    .mesh-backdrop {
      background-size: 44px 44px;
      background-image:
        linear-gradient(to right, rgba(5, 150, 105, 0.06) 1px, transparent 1px),
        linear-gradient(to bottom, rgba(5, 150, 105, 0.06) 1px, transparent 1px);
    }

    /* Gentle floating animations for logo nodes */
    @keyframes floatA {
      0%, 100% { transform: translateY(0px); }
      50% { transform: translateY(-7px); }
    }
    @keyframes floatB {
      0%, 100% { transform: translateY(0px); }
      50% { transform: translateY(7px); }
    }
    @keyframes floatC {
      0%, 100% { transform: translateY(0px); }
      50% { transform: translateY(-5px); }
    }

    /* Traveling energy pulses along mesh lines */
    @keyframes meshPulse {
      to { stroke-dashoffset: -48; }
    }
    @keyframes meshPulseReverse {
      to { stroke-dashoffset: 48; }
    }

    /* Headphone & screen subtle pulse */
    @keyframes neonBreath {
      0%, 100% { opacity: 0.65; }
      50% { opacity: 1; }
    }

    /* Coffee steam */
    @keyframes steamRise {
      0% { transform: translateY(0) scaleX(1); opacity: 0; }
      35% { opacity: 0.6; }
      75% { transform: translateY(-15px) scaleX(1.15); opacity: 0.25; }
      100% { transform: translateY(-26px) scaleX(0.9); opacity: 0; }
    }

    /* Blinking cursor bar on laptop */
    @keyframes cursorBlink {
      0%, 49% { opacity: 1; }
      50%, 100% { opacity: 0; }
    }

    .node-float-1 { animation: floatA 4.6s ease-in-out infinite; }
    .node-float-2 { animation: floatB 5.2s ease-in-out infinite; }
    .node-float-3 { animation: floatC 4.9s ease-in-out infinite 0.6s; }
    .node-float-4 { animation: floatA 5.5s ease-in-out infinite 1.1s; }

    .mesh-edge {
      stroke-dasharray: 4 8;
      animation: meshPulse 2.4s linear infinite;
    }
    .mesh-edge-rev {
      stroke-dasharray: 3 9;
      animation: meshPulseReverse 2.8s linear infinite;
    }

    .neon-breath { animation: neonBreath 3s ease-in-out infinite; }
    .cursor-blink { animation: cursorBlink 1.1s step-end infinite; }

    .steam-1 { animation: steamRise 3.2s ease-out infinite; }
    .steam-2 { animation: steamRise 3.2s ease-out infinite 1.1s; }
    .steam-3 { animation: steamRise 3.2s ease-out infinite 2.2s; }

    /* Purely visual hover scale/glow on logo nodes (zero text) */
    .logo-node {
      cursor: pointer;
      transition: filter 0.3s ease;
    }
    .logo-node .node-ring {
      transition: stroke 0.3s ease, fill 0.3s ease, transform 0.3s cubic-bezier(0.22, 1, 0.36, 1);
      transform-box: fill-box;
      transform-origin: center;
    }
    .logo-node .node-icon {
      transition: transform 0.3s cubic-bezier(0.22, 1, 0.36, 1);
      transform-box: fill-box;
      transform-origin: center;
    }
    .logo-node:hover .node-ring {
      stroke: #00FF66;
      fill: #132238;
      transform: scale(1.1);
    }
    .logo-node:hover .node-icon {
      transform: scale(1.12);
    }
    .logo-node:hover {
      filter: drop-shadow(0 0 14px rgba(0, 255, 102, 0.55));
    }
  </style>
</head>
<body class="w-screen h-screen flex items-center justify-center mesh-backdrop select-none">

  <!-- Full-Viewport Centered Purely Visual SVG Scene -->
  <div class="w-full h-full flex items-center justify-center p-2 sm:p-4">
    <svg
      viewBox="0 0 900 660"
      preserveAspectRatio="xMidYMid meet"
      class="w-full h-full max-w-[1200px] max-h-[96vh]"
      role="img"
      aria-hidden="true"
    >
      <defs>
        <!-- Ambient Center Halo -->
        <radialGradient id="centerHalo" cx="50%" cy="46%" r="48%">
          <stop offset="0%" stop-color="#059669" stop-opacity="0.22" />
          <stop offset="55%" stop-color="#0EA5E9" stop-opacity="0.06" />
          <stop offset="100%" stop-color="#0A0A0A" stop-opacity="0" />
        </radialGradient>

        <!-- Lamp Cone Gradient -->
        <linearGradient id="lampBeamGrad" x1="0.2" y1="0" x2="0.7" y2="1">
          <stop offset="0%" stop-color="#00FF66" stop-opacity="0.34" />
          <stop offset="55%" stop-color="#059669" stop-opacity="0.11" />
          <stop offset="100%" stop-color="#0A0A0A" stop-opacity="0" />
        </linearGradient>

        <!-- Laptop Screen Glow -->
        <linearGradient id="screenGlowGrad" x1="0" y1="0" x2="1" y2="1">
          <stop offset="0%" stop-color="#00FF66" stop-opacity="0.28" />
          <stop offset="50%" stop-color="#38BDF8" stop-opacity="0.12" />
          <stop offset="100%" stop-color="#0A0A0A" stop-opacity="0" />
        </linearGradient>

        <!-- Desk & Hoodie Gradients -->
        <linearGradient id="deskTopGrad" x1="0" y1="0" x2="0" y2="1">
          <stop offset="0%" stop-color="#1E293B" />
          <stop offset="100%" stop-color="#0F172A" />
        </linearGradient>

        <linearGradient id="hoodieGrad" x1="0" y1="0" x2="1" y2="1">
          <stop offset="0%" stop-color="#1E293B" />
          <stop offset="100%" stop-color="#0F172A" />
        </linearGradient>

        <!-- Neon Glow Filter -->
        <filter id="neonGlow" x="-35%" y="-35%" width="170%" height="170%">
          <feGaussianBlur stdDeviation="4.5" result="blur" />
          <feMerge>
            <feMergeNode in="blur" />
            <feMergeNode in="SourceGraphic" />
          </feMerge>
        </filter>

        <!-- Node Outer Glow -->
        <filter id="nodeShadow" x="-30%" y="-30%" width="160%" height="160%">
          <feDropShadow dx="0" dy="6" stdDeviation="8" flood-color="#000000" flood-opacity="0.65" />
        </filter>
      </defs>

      <!-- Soft Radial Ambient Aura -->
      <circle cx="450" cy="310" r="340" fill="url(#centerHalo)" />

      <!-- Orbital Constellation Rings -->
      <g opacity="0.28">
        <ellipse cx="450" cy="275" rx="310" ry="185" fill="none" stroke="#059669" stroke-width="1" stroke-dasharray="5 7" />
        <ellipse cx="450" cy="275" rx="220" ry="130" fill="none" stroke="#38BDF8" stroke-width="0.9" stroke-dasharray="2 8" />
      </g>

      <!-- =====================================================================
           INTERCONNECTED GLOWING LOGO MESH (EDGES & TRAVELING PULSES)
           Node Coordinates:
           1. Python:    (160, 290)
           2. LangGraph: (215, 155)
           3. OpenAI:    (355, 82)
           4. Claude:    (545, 82)
           5. MCP:       (685, 155)
           6. Qdrant:    (740, 290)
           7. Docker:    (450, 185)
           Laptop Core:  (465, 420)
           ===================================================================== -->
      <g id="mesh-connections">
        <!-- Base Static Structural Mesh Lines -->
        <g stroke="#059669" stroke-width="1.3" opacity="0.42" fill="none">
          <!-- Outer Arch Perimeter -->
          <path d="M160 290 L215 155 L355 82 L545 82 L685 155 L740 290" />
          <!-- Cross-Mesh Chords to Central Docker Node (450, 185) -->
          <path d="M160 290 L450 185 L740 290" />
          <path d="M215 155 L450 185 L685 155" />
          <path d="M355 82 L450 185 L545 82" />
          <!-- Long Cross-Constellation Links -->
          <path d="M215 155 L545 82" />
          <path d="M355 82 L685 155" />
          <!-- Converging Feeders Down to Student's Laptop Core (465, 420) -->
          <path d="M160 290 Q285 375 465 420" />
          <path d="M215 155 Q310 295 465 420" />
          <path d="M450 185 L465 420" />
          <path d="M685 155 Q600 295 465 420" />
          <path d="M740 290 Q625 375 465 420" />
        </g>

        <!-- Animated Neon Emerald & Cyan Data Pulses -->
        <g fill="none" stroke-linecap="round">
          <path d="M160 290 L215 155 L355 82 L545 82 L685 155 L740 290" stroke="#00FF66" stroke-width="1.8" opacity="0.85" class="mesh-edge" />
          <path d="M160 290 L450 185 L740 290" stroke="#38BDF8" stroke-width="1.6" opacity="0.8" class="mesh-edge-rev" />
          <path d="M215 155 L450 185 L685 155" stroke="#00FF66" stroke-width="1.5" opacity="0.75" class="mesh-edge" />
          <path d="M355 82 L450 185 L545 82" stroke="#38BDF8" stroke-width="1.5" opacity="0.75" class="mesh-edge-rev" />
          <path d="M160 290 Q285 375 465 420" stroke="#00FF66" stroke-width="1.7" opacity="0.85" class="mesh-edge" />
          <path d="M450 185 L465 420" stroke="#00FF66" stroke-width="2" opacity="0.9" class="mesh-edge" />
          <path d="M740 290 Q625 375 465 420" stroke="#38BDF8" stroke-width="1.7" opacity="0.85" class="mesh-edge-rev" />
        </g>

        <!-- Glowing Mesh Junction Dots -->
        <g fill="#00FF66" filter="url(#neonGlow)">
          <circle cx="305" cy="238" r="2.5" />
          <circle cx="595" cy="238" r="2.5" />
          <circle cx="450" cy="82" r="2.5" />
          <circle cx="457" cy="302" r="3" />
        </g>
      </g>

      <!-- =====================================================================
           7 PURELY GRAPHICAL VECTOR BRAND / TECH ICONS (ZERO TEXT)
           ===================================================================== -->
      <g id="tech-mesh-nodes">

        <!-- 1. PYTHON (Left-Lower Orbit: 160, 290) -->
        <g class="node-float-1">
          <g class="logo-node" transform="translate(160, 290)" filter="url(#nodeShadow)">
            <circle class="node-ring" cx="0" cy="0" r="34" fill="#0F172A" stroke="#059669" stroke-width="2" />
            <circle cx="0" cy="0" r="28" fill="none" stroke="#38BDF8" stroke-width="0.7" opacity="0.35" />
            <g class="node-icon" transform="translate(-18, -18) scale(1.125)">
              <!-- Iconic Blue & Yellow Interlocking Python Snakes -->
              <path d="M15.8 3C10.9 3 11.2 5.1 11.2 5.1V7.4H16V8.2H8.8C8.8 8.2 5 7.8 5 13.1C5 18.4 8.3 18.2 8.3 18.2H10.3V15.7C10.3 15.7 10.2 12.4 13.5 12.4H18.4C18.4 12.4 21.3 12.5 21.3 9.6V5.7C21.3 5.7 21.7 3 15.8 3ZM13.2 4.6C13.7 4.6 14.1 5 14.1 5.5C14.1 6 13.7 6.4 13.2 6.4C12.7 6.4 12.3 6 12.3 5.5C12.3 5 12.7 4.6 13.2 4.6Z" fill="#3776AB" />
              <path d="M16.2 29C21.1 29 20.8 26.9 20.8 26.9V24.6H16V23.8H23.2C23.2 23.8 27 24.2 27 18.9C27 13.6 23.7 13.8 23.7 13.8H21.7V16.3C21.7 16.3 21.8 19.6 18.5 19.6H13.6C13.6 19.6 10.7 19.5 10.7 22.4V26.3C10.7 26.3 10.3 29 16.2 29ZM18.8 27.4C18.3 27.4 17.9 27 17.9 26.5C17.9 26 18.3 25.6 18.8 25.6C19.3 25.6 19.7 26 19.7 26.5C19.7 27 19.3 27.4 18.8 27.4Z" fill="#FFD43B" />
            </g>
          </g>
        </g>

        <!-- 2. LANGGRAPH (Left-Upper Orbit: 215, 155) -->
        <g class="node-float-2">
          <g class="logo-node" transform="translate(215, 155)" filter="url(#nodeShadow)">
            <circle class="node-ring" cx="0" cy="0" r="34" fill="#0F172A" stroke="#059669" stroke-width="2" />
            <circle cx="0" cy="0" r="28" fill="none" stroke="#00FF66" stroke-width="0.7" opacity="0.35" />
            <g class="node-icon" transform="translate(-18, -18) scale(1.125)">
              <!-- Interconnected Agent State Nodes & Directed Curved Edges -->
              <path d="M9 14 C12 8, 19 7, 22 9" fill="none" stroke="#00FF66" stroke-width="2" stroke-linecap="round" />
              <path d="M23 12 C25 16, 25 19, 23 21" fill="none" stroke="#38BDF8" stroke-width="2" stroke-linecap="round" />
              <path d="M20 24 C15 26, 11 23, 9 19" fill="none" stroke="#00FF66" stroke-width="2" stroke-linecap="round" />
              <!-- Mini Directed Arrowheads -->
              <polygon points="22.5,9.5 18.5,8.5 20.5,11.5" fill="#00FF66" />
              <polygon points="22.8,21.5 21.5,18 24.8,18.8" fill="#38BDF8" />
              <polygon points="8.8,18.5 11.8,20.5 8.8,22" fill="#00FF66" />
              <!-- State Nodes -->
              <circle cx="8" cy="16" r="3.6" fill="#0F172A" stroke="#00FF66" stroke-width="2.2" />
              <circle cx="23" cy="9.5" r="3.6" fill="#0F172A" stroke="#38BDF8" stroke-width="2.2" />
              <circle cx="22.5" cy="23.5" r="3.6" fill="#0F172A" stroke="#00FF66" stroke-width="2.2" />
            </g>
          </g>
        </g>

        <!-- 3. OPENAI (Top-Left Crown: 355, 82) -->
        <g class="node-float-3">
          <g class="logo-node" transform="translate(355, 82)" filter="url(#nodeShadow)">
            <circle class="node-ring" cx="0" cy="0" r="34" fill="#0F172A" stroke="#059669" stroke-width="2" />
            <circle cx="0" cy="0" r="28" fill="none" stroke="#00FF66" stroke-width="0.7" opacity="0.35" />
            <g class="node-icon" transform="translate(-18, -18) scale(1.125)">
              <!-- Iconic Geometric Hexagonal Bloom Knot -->
              <g stroke="#10A37F" stroke-width="2.1" stroke-linecap="round" stroke-linejoin="round" fill="none">
                <path d="M16 5.2C18.4 5.2 20.4 6.8 21 9.1L25.4 11.6C27.5 12.8 28.4 15.3 27.6 17.6C28.4 19.9 27.5 22.4 25.4 23.6L21 26.1C20.4 28.4 18.4 30 16 30C13.6 30 11.6 28.4 11 26.1L6.6 23.6C4.5 22.4 3.6 19.9 4.4 17.6C3.6 15.3 4.5 12.8 6.6 11.6L11 9.1C11.6 6.8 13.6 5.2 16 5.2Z" />
                <polygon points="16,11.8 20.5,14.4 20.5,19.6 16,22.2 11.5,19.6 11.5,14.4" stroke="#00FF66" stroke-width="1.8" />
                <line x1="16" y1="5.2" x2="16" y2="11.8" />
                <line x1="25.4" y1="11.6" x2="20.5" y2="14.4" />
                <line x1="25.4" y1="23.6" x2="20.5" y2="19.6" />
                <line x1="16" y1="30" x2="16" y2="22.2" />
                <line x1="6.6" y1="23.6" x2="11.5" y2="19.6" />
                <line x1="6.6" y1="11.6" x2="11.5" y2="14.4" />
              </g>
            </g>
          </g>
        </g>

        <!-- 4. CLAUDE / ANTHROPIC (Top-Right Crown: 545, 82) -->
        <g class="node-float-4">
          <g class="logo-node" transform="translate(545, 82)" filter="url(#nodeShadow)">
            <circle class="node-ring" cx="0" cy="0" r="34" fill="#0F172A" stroke="#059669" stroke-width="2" />
            <circle cx="0" cy="0" r="28" fill="none" stroke="#D97757" stroke-width="0.7" opacity="0.4" />
            <g class="node-icon" transform="translate(-18, -18) scale(1.125)">
              <!-- Iconic Warm Amber/Coral Geometric Sunburst Spark -->
              <g stroke="#D97757" stroke-width="2.6" stroke-linecap="round">
                <line x1="16" y1="4.5" x2="16" y2="27.5" />
                <line x1="4.5" y1="16" x2="27.5" y2="16" />
                <line x1="7.8" y1="7.8" x2="24.2" y2="24.2" />
                <line x1="24.2" y1="7.8" x2="7.8" y2="24.2" />
              </g>
              <g stroke="#F59E0B" stroke-width="1.8" stroke-linecap="round">
                <line x1="11.6" y1="5.4" x2="20.4" y2="26.6" />
                <line x1="20.4" y1="5.4" x2="11.6" y2="26.6" />
                <line x1="5.4" y1="11.6" x2="26.6" y2="20.4" />
                <line x1="5.4" y1="20.4" x2="26.6" y2="11.6" />
              </g>
              <circle cx="16" cy="16" r="2.6" fill="#0F172A" />
            </g>
          </g>
        </g>

        <!-- 5. MCP / MODEL CONTEXT PROTOCOL (Right-Upper Orbit: 685, 155) -->
        <g class="node-float-1">
          <g class="logo-node" transform="translate(685, 155)" filter="url(#nodeShadow)">
            <circle class="node-ring" cx="0" cy="0" r="34" fill="#0F172A" stroke="#059669" stroke-width="2" />
            <circle cx="0" cy="0" r="28" fill="none" stroke="#00FF66" stroke-width="0.7" opacity="0.35" />
            <g class="node-icon" transform="translate(-18, -18) scale(1.125)">
              <!-- Geometric Plug-and-Node Bridge Symbol -->
              <rect x="4.5" y="9.5" width="8.5" height="13" rx="2.5" fill="none" stroke="#00FF66" stroke-width="2.1" />
              <rect x="19" y="9.5" width="8.5" height="13" rx="2.5" fill="none" stroke="#38BDF8" stroke-width="2.1" />
              <line x1="13" y1="13.5" x2="19" y2="13.5" stroke="#00FF66" stroke-width="2.2" stroke-linecap="round" />
              <line x1="13" y1="18.5" x2="19" y2="18.5" stroke="#38BDF8" stroke-width="2.2" stroke-linecap="round" />
              <circle cx="8.75" cy="16" r="1.7" fill="#00FF66" />
              <circle cx="23.25" cy="16" r="1.7" fill="#38BDF8" />
            </g>
          </g>
        </g>

        <!-- 6. QDRANT (Right-Lower Orbit: 740, 290) -->
        <g class="node-float-2">
          <g class="logo-node" transform="translate(740, 290)" filter="url(#nodeShadow)">
            <circle class="node-ring" cx="0" cy="0" r="34" fill="#0F172A" stroke="#059669" stroke-width="2" />
            <circle cx="0" cy="0" r="28" fill="none" stroke="#F43F5E" stroke-width="0.7" opacity="0.35" />
            <g class="node-icon" transform="translate(-18, -18) scale(1.125)">
              <!-- Isometric 3D Vector Crystal Cube -->
              <polygon points="16,4.5 26.5,10.5 26.5,21.5 16,27.5 5.5,21.5 5.5,10.5" fill="rgba(244,63,94,0.14)" stroke="#F43F5E" stroke-width="2" stroke-linejoin="round" />
              <polyline points="5.5,10.5 16,16.5 26.5,10.5" fill="none" stroke="#FB7185" stroke-width="1.9" stroke-linejoin="round" />
              <line x1="16" y1="16.5" x2="16" y2="27.5" stroke="#F43F5E" stroke-width="1.9" stroke-linecap="round" />
              <polygon points="16,11.5 20.5,14 20.5,19 16,21.5 11.5,19 11.5,14" fill="rgba(0,255,102,0.2)" stroke="#00FF66" stroke-width="1.4" />
            </g>
          </g>
        </g>

        <!-- 7. DOCKER (Center Mesh Hub Above Student: 450, 185) -->
        <g class="node-float-3">
          <g class="logo-node" transform="translate(450, 185)" filter="url(#nodeShadow)">
            <circle class="node-ring" cx="0" cy="0" r="34" fill="#0F172A" stroke="#059669" stroke-width="2" />
            <circle cx="0" cy="0" r="28" fill="none" stroke="#38BDF8" stroke-width="0.7" opacity="0.4" />
            <g class="node-icon" transform="translate(-18, -18) scale(1.125)">
              <!-- Minimalist Whale Carrying Stacked Container Blocks -->
              <rect x="7.5" y="13.5" width="3.3" height="2.8" rx="0.5" fill="#38BDF8" />
              <rect x="11.7" y="13.5" width="3.3" height="2.8" rx="0.5" fill="#38BDF8" />
              <rect x="15.9" y="13.5" width="3.3" height="2.8" rx="0.5" fill="#38BDF8" />
              <rect x="20.1" y="13.5" width="3.3" height="2.8" rx="0.5" fill="#00FF66" />
              <rect x="11.7" y="9.8" width="3.3" height="2.8" rx="0.5" fill="#38BDF8" />
              <rect x="15.9" y="9.8" width="3.3" height="2.8" rx="0.5" fill="#00FF66" />
              <rect x="15.9" y="6.1" width="3.3" height="2.8" rx="0.5" fill="#38BDF8" />
              <!-- Whale Body & Tail -->
              <path d="M4.5 17.5 H24.5 C25.8 15.8 27.6 15.6 28.8 16.4 C28.2 18 27 19.1 25.5 19.5 C24.3 23.4 20.5 25.8 15.2 25.8 C9.2 25.8 4.5 22.4 4.5 17.5 Z" fill="rgba(56,189,248,0.22)" stroke="#38BDF8" stroke-width="1.8" stroke-linejoin="round" />
              <circle cx="21.5" cy="20.2" r="1.1" fill="#00FF66" />
            </g>
          </g>
        </g>
      </g>

      <!-- =====================================================================
           CENTERPIECE FOREGROUND: STUDENT SITTING AT DESK WITH LAPTOP
           ===================================================================== -->
      <g id="student-workstation" transform="translate(70, 120)">

        <!-- Ergonomic Chair Backrest -->
        <g id="chair-back">
          <rect x="208" y="185" width="112" height="165" rx="28" fill="#1E293B" stroke="#334155" stroke-width="2.5" />
          <rect x="222" y="200" width="84" height="135" rx="18" fill="#0F172A" stroke="#059669" stroke-width="1.2" opacity="0.85" />
          <path d="M235 280 Q264 292 293 280" fill="none" stroke="#00FF66" stroke-width="2" stroke-linecap="round" opacity="0.65" />
        </g>

        <!-- Student Character -->
        <g id="student">
          <!-- Sitting Legs -->
          <path d="M255 345 L335 345 Q355 345 358 368 L368 448 L334 448 L322 378 L252 378 Z" fill="#1E293B" stroke="#334155" stroke-width="2" />
          <!-- Sneaker -->
          <path d="M332 448 L384 448 Q392 448 392 458 L392 464 L328 464 Z" fill="#0F172A" stroke="#00FF66" stroke-width="1.5" />
          <line x1="336" y1="459" x2="386" y2="459" stroke="#059669" stroke-width="2" />

          <!-- Tech Hoodie Torso -->
          <path d="M225 225 C225 202 248 192 272 192 C298 192 315 208 320 236 L332 348 L234 348 Z" fill="url(#hoodieGrad)" stroke="#334155" stroke-width="2" />
          <!-- Emerald Trim & Drawstrings -->
          <path d="M284 196 L296 245" stroke="#059669" stroke-width="2.5" stroke-linecap="round" />
          <line x1="292" y1="218" x2="294" y2="246" stroke="#00FF66" stroke-width="1.5" stroke-linecap="round" />
          <line x1="299" y1="216" x2="302" y2="242" stroke="#00FF66" stroke-width="1.5" stroke-linecap="round" />

          <!-- Neck -->
          <rect x="262" y="172" width="22" height="26" rx="8" fill="#E2A784" />

          <!-- Head -->
          <g transform="translate(244, 112)">
            <path d="M16 24 C16 10 28 4 44 4 C60 4 68 14 68 30 C68 48 58 62 42 62 C26 62 16 50 16 24 Z" fill="#F1B894" />
            <!-- Hair -->
            <path d="M13 28 C11 10 25 -2 46 0 C64 2 73 12 71 25 C65 16 55 13 42 15 C30 17 22 23 18 34 C15 32 13 30 13 28 Z" fill="#0F172A" stroke="#1E293B" stroke-width="1.5" />
            <!-- Glasses Reflecting Emerald/Cyan Screen -->
            <rect x="46" y="26" width="20" height="12" rx="3" fill="rgba(0, 255, 102, 0.16)" stroke="#00FF66" stroke-width="1.6" />
            <line x1="36" y1="30" x2="46" y2="30" stroke="#00FF66" stroke-width="1.6" />
            <!-- Eye -->
            <circle cx="57" cy="32" r="2.2" fill="#0F172A" />
            <!-- Subtle Focused Expression -->
            <path d="M54 47 Q59 49 63 46" fill="none" stroke="#9A5B40" stroke-width="1.8" stroke-linecap="round" />
          </g>

          <!-- Over-Ear Studio Headphones -->
          <g id="headphones">
            <path d="M272 114 C272 104 294 104 296 116" fill="none" stroke="#334155" stroke-width="5" stroke-linecap="round" />
            <path d="M272 114 C272 104 294 104 296 116" fill="none" stroke="#059669" stroke-width="2" stroke-linecap="round" />
            <rect x="263" y="131" width="18" height="26" rx="8" fill="#1E293B" stroke="#00FF66" stroke-width="1.8" />
            <circle cx="272" cy="144" r="4" fill="#00FF66" class="neon-breath" />
          </g>

          <!-- Arm & Hand Typing on Laptop -->
          <path d="M266 226 L282 292 L352 308" fill="none" stroke="#1E293B" stroke-width="24" stroke-linecap="round" stroke-linejoin="round" />
          <path d="M266 226 L282 292 L352 308" fill="none" stroke="#334155" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" />
          <ellipse cx="358" cy="309" rx="11" ry="6" fill="#F1B894" />
        </g>

        <!-- Ergonomic Chair Seat & Base -->
        <g id="chair-base">
          <rect x="218" y="344" width="122" height="18" rx="9" fill="#1E293B" stroke="#334155" stroke-width="2" />
          <rect x="271" y="362" width="14" height="82" fill="#334155" />
          <path d="M225 456 L278 440 L330 456" fill="none" stroke="#475569" stroke-width="6" stroke-linecap="round" />
          <circle cx="225" cy="460" r="5" fill="#059669" />
          <circle cx="278" cy="460" r="5" fill="#059669" />
          <circle cx="330" cy="460" r="5" fill="#059669" />
        </g>

        <!-- Minimalist Desk Lamp & Light Cone -->
        <g id="desk-lamp">
          <polygon points="548,176 355,316 615,316" fill="url(#lampBeamGrad)" />
          <rect x="556" y="306" width="54" height="10" rx="4" fill="#1E293B" stroke="#059669" stroke-width="1.5" />
          <path d="M583 306 L602 232 L554 176" fill="none" stroke="#475569" stroke-width="5" stroke-linecap="round" stroke-linejoin="round" />
          <circle cx="602" cy="232" r="5" fill="#059669" />
          <path d="M536 184 L568 162 L576 175 L544 194 Z" fill="#1E293B" stroke="#00FF66" stroke-width="1.5" />
          <circle cx="545" cy="186" r="7" fill="#00FF66" filter="url(#neonGlow)" />
        </g>

        <!-- Glowing Open Laptop (Purely Abstract UI Bars & Nodes — Zero Text) -->
        <g id="laptop" transform="translate(345, 224)">
          <!-- Screen Ambient Glow -->
          <polygon points="62,0 -35,92 85,92 128,88" fill="url(#screenGlowGrad)" />

          <!-- Laptop Screen -->
          <g transform="skewX(-12)">
            <rect x="52" y="0" width="84" height="86" rx="6" fill="#0F172A" stroke="#00FF66" stroke-width="2" />
            <rect x="57" y="6" width="74" height="72" rx="3" fill="#080D18" />

            <!-- Abstract Non-Text UI Blocks & Code Bars -->
            <rect x="63" y="13" width="26" height="4" rx="2" fill="#00FF66" />
            <rect x="93" y="13" width="14" height="4" rx="2" fill="#38BDF8" />

            <rect x="67" y="22" width="44" height="3.5" rx="1.75" fill="#059669" />
            <rect x="67" y="30" width="36" height="3.5" rx="1.75" fill="#38BDF8" />
            <rect x="72" y="38" width="46" height="3.5" rx="1.75" fill="#00FF66" />
            <rect x="72" y="46" width="28" height="3.5" rx="1.75" fill="#64748B" />
            <rect x="67" y="54" width="40" height="3.5" rx="1.75" fill="#059669" />

            <!-- Abstract Mini Node Dots & Blinking Bar -->
            <circle cx="69" cy="66" r="2.2" fill="#00FF66" />
            <circle cx="77" cy="66" r="2.2" fill="#38BDF8" />
            <rect x="84" y="64.5" width="9" height="3" rx="1.5" fill="#00FF66" class="cursor-blink" />
          </g>

          <!-- Laptop Base -->
          <rect x="0" y="84" width="116" height="8" rx="4" fill="#334155" stroke="#00FF66" stroke-width="1.2" />
        </g>

        <!-- Steaming Coffee Mug (Purely Geometric — Zero Text) -->
        <g id="coffee-mug" transform="translate(495, 276)">
          <path d="M10 -4 Q6 -12 11 -20" fill="none" stroke="#00FF66" stroke-width="1.6" stroke-linecap="round" class="steam-1" />
          <path d="M18 -6 Q22 -14 17 -22" fill="none" stroke="#38BDF8" stroke-width="1.6" stroke-linecap="round" class="steam-2" />
          <path d="M25 -3 Q21 -11 26 -19" fill="none" stroke="#059669" stroke-width="1.6" stroke-linecap="round" class="steam-3" />
          <rect x="4" y="4" width="26" height="36" rx="5" fill="#1E293B" stroke="#059669" stroke-width="2" />
          <path d="M30 11 H35 A5 5 0 0 1 35 29 H30" fill="none" stroke="#059669" stroke-width="2.5" />
          <!-- Minimalist Geometric Accent Band -->
          <line x1="10" y1="22" x2="24" y2="22" stroke="#00FF66" stroke-width="2" stroke-linecap="round" />
        </g>

        <!-- Minimalist Notebooks Stack -->
        <g transform="translate(175, 294)">
          <rect x="0" y="12" width="68" height="10" rx="3" fill="#1E293B" stroke="#059669" stroke-width="1.5" />
          <rect x="6" y="2" width="58" height="10" rx="3" fill="#0F172A" stroke="#00FF66" stroke-width="1.3" />
        </g>

        <!-- Sleek Minimalist Workstation Desk -->
        <g id="desk">
          <rect x="155" y="314" width="465" height="3" rx="1.5" fill="#00FF66" opacity="0.65" />
          <rect x="145" y="316" width="485" height="16" rx="6" fill="url(#deskTopGrad)" stroke="#334155" stroke-width="2" />
          <rect x="175" y="332" width="14" height="132" rx="3" fill="#1E293B" stroke="#334155" stroke-width="1.5" />
          <rect x="585" y="332" width="14" height="132" rx="3" fill="#1E293B" stroke="#334155" stroke-width="1.5" />
          <line x1="120" y1="465" x2="650" y2="465" stroke="#059669" stroke-width="2" stroke-linecap="round" opacity="0.5" />
        </g>
      </g>
    </svg>
  </div>

</body>
</html>
