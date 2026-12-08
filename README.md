
<svg xmlns="http://www.w3.org/2000/svg" width="1200" height="360" viewBox="0 0 1200 360">
  <defs>
    <linearGradient id="background" x1="0" y1="0" x2="1" y2="1">
      <stop offset="0%" stop-color="#080B18"/>
      <stop offset="55%" stop-color="#151333"/>
      <stop offset="100%" stop-color="#071C2B"/>
    </linearGradient>
    <linearGradient id="neon" x1="0" y1="0" x2="1" y2="0">
      <stop offset="0%" stop-color="#A78BFA"/>
      <stop offset="50%" stop-color="#22D3EE"/>
      <stop offset="100%" stop-color="#34D399"/>
    </linearGradient>
    <radialGradient id="planet">
      <stop offset="0%" stop-color="#C4B5FD"/>
      <stop offset="100%" stop-color="#5B21B6"/>
    </radialGradient>
    <filter id="glow">
      <feGaussianBlur stdDeviation="5" result="blur"/>
      <feMerge>
        <feMergeNode in="blur"/>
        <feMergeNode in="SourceGraphic"/>
      </feMerge>
    </filter>
  </defs>

  <rect width="1200" height="360" rx="24" fill="url(#background)"/>

  <g fill="#FFFFFF" opacity=".65">
    <circle cx="75" cy="65" r="2"/>
    <circle cx="320" cy="290" r="2"/>
    <circle cx="520" cy="55" r="1.5"/>
    <circle cx="730" cy="310" r="2"/>
    <circle cx="1080" cy="55" r="2"/>
    <circle cx="1130" cy="265" r="1.5"/>
    <circle cx="650" cy="170" r="1.5"/>
  </g>

  <path d="M65 285 H1135" stroke="url(#neon)" stroke-width="1.5" opacity=".8"/>

  <text x="75" y="92" fill="#22D3EE" font-family="monospace" font-size="17" letter-spacing="5">
    DATA  /  INTELLIGENCE  /  ENGINEERING
  </text>

  <text x="72" y="163" fill="#FFFFFF" font-family="Arial, sans-serif" font-size="49" font-weight="bold">
    SATYA SAI KUMAR
  </text>

  <text x="76" y="208" fill="#C4B5FD" font-family="monospace" font-size="21" letter-spacing="2">
    DATA ANALYST  ×  GENAI ENGINEER
  </text>

  <text x="76" y="248" fill="#AAB5D1" font-family="Arial, sans-serif" font-size="17">
    Building intelligent systems from data, code and AI.
  </text>

  <g transform="translate(920 170)" fill="none" stroke="url(#neon)" filter="url(#glow)">
    <ellipse rx="155" ry="52" transform="rotate(-28)" stroke-width="2.5"/>
    <ellipse rx="155" ry="52" transform="rotate(32)" stroke-width="2"/>
    <ellipse rx="135" ry="85" transform="rotate(80)" stroke-width="1.5" opacity=".7"/>
    <circle r="46" fill="url(#planet)" stroke="none"/>
    <circle cx="125" cy="-64" r="9" fill="#22D3EE" stroke="none"/>
    <circle cx="-135" cy="18" r="7" fill="#A78BFA" stroke="none"/>
    <circle cx="12" cy="94" r="6" fill="#34D399" stroke="none"/>
  </g>

  <text x="76" y="322" fill="#94A3B8" font-family="monospace" font-size="13" letter-spacing="2">
    PYTHON  •  SQL  •  POWER BI  •  RAG  •  AGENTIC AI
  </text>
</svg>
