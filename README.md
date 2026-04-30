<div align="center">

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1000 1000" width="100%" height="100%">
  <defs>
    <!-- Matte Obsidian Black Background Gradient -->
    <radialGradient id="bgGlow" cx="50%" cy="40%" r="55%">
      <stop offset="0%" stop-color="#14141a" />
      <stop offset="70%" stop-color="#0a0a0c" />
      <stop offset="100%" stop-color="#050505" />
    </radialGradient>

    <!-- 3D Brushed Chrome Silver Gradient -->
    <linearGradient id="chrome" x1="10%" y1="0%" x2="90%" y2="100%">
      <stop offset="0%" stop-color="#2a2a2a" />
      <stop offset="15%" stop-color="#888888" />
      <stop offset="30%" stop-color="#ffffff" />
      <stop offset="50%" stop-color="#555555" />
      <stop offset="70%" stop-color="#cccccc" />
      <stop offset="85%" stop-color="#ffffff" />
      <stop offset="100%" stop-color="#333333" />
    </linearGradient>

    <!-- Electric Cobalt Blue Accent Gradient -->
    <linearGradient id="cobalt" x1="0%" y1="100%" x2="100%" y2="0%">
      <stop offset="0%" stop-color="#001a4d" />
      <stop offset="40%" stop-color="#0047ab" />
      <stop offset="100%" stop-color="#00bfff" />
    </linearGradient>

    <!-- Premium Drop Shadow Filter -->
    <filter id="premiumShadow" x="-20%" y="-20%" width="140%" height="140%">
      <feDropShadow dx="0" dy="12" stdDeviation="16" flood-color="#000000" flood-opacity="0.9" />
    </filter>

    <!-- Subtle Glow Filter for Cobalt Arrow Tip -->
    <filter id="cobaltGlow" x="-50%" y="-50%" width="200%" height="200%">
      <feGaussianBlur stdDeviation="6" result="blur" />
      <feComposite in="SourceGraphic" in2="blur" operator="over" />
    </filter>
  </defs>

  <!-- Background Layer -->
  <rect width="1000" height="1000" fill="url(#bgGlow)" />

  <!-- Systemized Architectural Grid (Digital Noir Blueprint) -->
  <g stroke="#00bfff" stroke-width="1" opacity="0.06">
    <line x1="100" y1="375" x2="900" y2="375" />
    <line x1="500" y1="100" x2="500" y2="650" />
    <circle cx="500" cy="375" r="300" fill="none" />
    <circle cx="500" cy="375" r="150" fill="none" stroke-dasharray="8 8" />
  </g>

  <!-- Central Logo Mark Group -->
  <g filter="url(#premiumShadow)">

    <!-- Interlocked "DW" Monogram Base (Brushed Chrome) -->
    <path d="
      M 250 150
      L 250 600
      L 400 600
      L 450 550
      L 450 200
      L 400 150
      Z
      M 410 190
      L 490 350
      L 570 410
      L 670 210
      L 690 230
      L 590 430
      L 510 390
      L 430 230
      Z"
      fill="url(#chrome)" />

    <!-- 3D Highlight for the D (Vertical Pillar) -->
    <line x1="265" y1="170" x2="265" y2="580" stroke="#ffffff" stroke-width="2" opacity="0.4" stroke-linecap="round" />

    <!-- 3D Highlight for the W (Pipeline Stroke) -->
    <line x1="630" y1="320" x2="680" y2="240" stroke="#ffffff" stroke-width="2" opacity="0.5" stroke-linecap="round" />

    <!-- Singular Electric Cobalt Blue Arrow Tip -->
    <path d="M 670 210 L 700 190 L 690 230 Z" fill="url(#cobalt)" filter="url(#cobaltGlow)" />

  </g>

  <!-- Sleek Divider Line -->
  <line x1="350" y1="650" x2="650" y2="650" stroke="url(#cobalt)" stroke-width="2" opacity="0.8" filter="url(#premiumShadow)" />

  <!-- Typography Layer -->
  <g filter="url(#premiumShadow)">
    <!-- "D WEST" in Authoritative Modern Serif (Bodoni / Didot) -->
    <text x="500" y="730" font-family="'Bodoni MT', Didot, 'Didot LT STD', 'Times New Roman', serif" font-weight="bold" font-size="68" fill="url(#chrome)" text-anchor="middle" letter-spacing="6">D WEST</text>

    <!-- "LIFE" in Wide-Spaced Futuristic Sans-Serif -->
    <text x="500" y="800" font-family="'Helvetica Neue', Helvetica, Arial, sans-serif" font-weight="900" font-size="32" fill="url(#chrome)" text-anchor="middle" letter-spacing="16">LIFE</text>
  </g>

</svg>

</div>
