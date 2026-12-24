
<svg xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink" width="1000" height="480" viewBox="0 0 1000 480">
  <defs>
    <linearGradient id="bg" x2="1" y2="1">
      <stop stop-color="#071321"/>
      <stop offset=".55" stop-color="#0b1d35"/>
      <stop offset="1" stop-color="#100f2c"/>
    </linearGradient>
    <linearGradient id="screen" x2="0" y2="1">
      <stop stop-color="#102c49"/>
      <stop offset="1" stop-color="#071525"/>
    </linearGradient>
    <linearGradient id="cyan" x2="1" y2="1">
      <stop stop-color="#8af5ff"/>
      <stop offset="1" stop-color="#00a9d6"/>
    </linearGradient>
    <linearGradient id="violet" x2="1" y2="1">
      <stop stop-color="#a88aff"/>
      <stop offset="1" stop-color="#5540b8"/>
    </linearGradient>
    <filter id="glow">
      <feGaussianBlur stdDeviation="5" result="blur"/>
      <feMerge>
        <feMergeNode in="blur"/>
        <feMergeNode in="SourceGraphic"/>
      </feMerge>
    </filter>
    <pattern id="grid" width="40" height="40" patternUnits="userSpaceOnUse">
      <path d="M40 0H0V40" fill="none" stroke="#23405e" stroke-width=".7" opacity=".42"/>
    </pattern>
  </defs>

  <!-- Atmosphere -->
  <rect width="1000" height="480" rx="18" fill="url(#bg)"/>
  <rect width="1000" height="480" rx="18" fill="url(#grid)" opacity=".55"/>

  <!-- Distant pixel stars -->
  <g fill="#65dfff">
    <circle cx="100" cy="80" r="2"><animate attributeName="opacity" values=".2;1;.2" dur="3s" repeatCount="indefinite"/></circle>
    <circle cx="240" cy="155" r="1.5"><animate attributeName="opacity" values="1;.25;1" dur="2.4s" repeatCount="indefinite"/></circle>
    <circle cx="800" cy="80" r="2"><animate attributeName="opacity" values=".2;1;.2" dur="3.5s" repeatCount="indefinite"/></circle>
    <circle cx="900" cy="180" r="1.5"><animate attributeName="opacity" values="1;.2;1" dur="2.7s" repeatCount="indefinite"/></circle>
    <rect x="165" y="260" width="4" height="4" opacity=".5"/>
    <rect x="850" y="280" width="4" height="4" opacity=".6"/>
    <rect x="720" y="120" width="3" height="3" opacity=".7"/>
  </g>

  <!-- Floating pixel particles -->
  <g fill="#00dfff" filter="url(#glow)">
    <rect x="155" y="185" width="5" height="5">
      <animate attributeName="y" values="185;165;185" dur="5s" repeatCount="indefinite"/>
      <animate attributeName="opacity" values=".2;1;.2" dur="5s" repeatCount="indefinite"/>
    </rect>
    <rect x="830" y="220" width="5" height="5">
      <animate attributeName="y" values="220;195;220" dur="4s" repeatCount="indefinite"/>
      <animate attributeName="opacity" values=".2;1;.2" dur="4s" repeatCount="indefinite"/>
    </rect>
    <rect x="700" y="90" width="4" height="4">
      <animate attributeName="y" values="90;72;90" dur="3.8s" repeatCount="indefinite"/>
    </rect>
  </g>

  <!-- Ambient floor shadow -->
  <ellipse cx="510" cy="392" rx="330" ry="48" fill="#020914" opacity=".75"/>
  <ellipse cx="510" cy="385" rx="245" ry="30" fill="#00bce9" opacity=".08">
    <animate attributeName="opacity" values=".04;.13;.04" dur="4s" repeatCount="indefinite"/>
  </ellipse>

  <!-- Isometric floating platform -->
  <path d="M180 325L500 175L830 325L505 468Z" fill="#101d36" stroke="#29486b" stroke-width="2"/>
  <path d="M180 325L505 468V445L180 303Z" fill="#091426"/>
  <path d="M505 468L830 325V303L505 445Z" fill="#12152e"/>
  <path d="M180 325L500 175L830 325L505 468Z" fill="none" stroke="#00c8ee" stroke-width="1.4" opacity=".65"/>
  <path d="M230 325L500 205L780 325L505 445Z" fill="none" stroke="#37577c" opacity=".45"/>

  <!-- Monitor stand -->
  <path d="M450 286L555 286L580 337L425 337Z" fill="#1a2d49" stroke="#456487"/>
  <path d="M450 286L555 286L568 312L438 312Z" fill="#263d5d"/>
  <path d="M425 337L580 337L600 348L407 348Z" fill="#0c172a" stroke="#39516e"/>

  <!-- Monitor outer casing -->
  <path d="M322 106L650 106L716 144L388 144Z" fill="#263b59" stroke="#62809d" stroke-width="1.5"/>
  <path d="M388 144L716 144L716 286L388 286Z" fill="#142740" stroke="#456585" stroke-width="2"/>
  <path d="M322 106L388 144V286L322 248Z" fill="#0b1a2d" stroke="#39536f" stroke-width="1.5"/>
  <path d="M322 106L650 106L716 144L388 144Z" fill="#304866"/>

  <!-- Screen -->
  <path d="M348 126L641 126L686 152L393 152Z" fill="#071625"/>
  <path d="M393 152L686 152L686 263L393 263Z" fill="url(#screen)" stroke="#00bde7" stroke-width="1.4"/>
  <path d="M348 126L393 152V263L348 237Z" fill="#0b2037"/>
  <path d="M393 152L686 152" stroke="#6ceaff" opacity=".45"/>
  <path d="M393 263L686 263" stroke="#00d8ff" opacity=".4"/>

  <!-- Screen light -->
  <path d="M393 152L686 152L686 263L393 263Z" fill="#00bfe8" opacity=".045">
    <animate attributeName="opacity" values=".02;.09;.02" dur="3.8s" repeatCount="indefinite"/>
  </path>

  <!-- Monitor typography -->
  <text x="535" y="204" text-anchor="middle" font-family="monospace" font-size="42" font-weight="bold" letter-spacing="3" fill="#d9faff" filter="url(#glow)">OmneX</text>
  <path d="M467 219H605" stroke="#00d8ff" stroke-width="2" opacity=".8"/>
  <text x="535" y="239" text-anchor="middle" font-family="monospace" font-size="10" letter-spacing="4" fill="#7aaecb">CODEX TEAM</text>
  <rect x="611" y="228" width="5" height="10" fill="#00e5ff">
    <animate attributeName="opacity" values="1;0;1" dur="1s" repeatCount="indefinite"/>
  </rect>

  <!-- Monitor controls -->
  <circle cx="667" cy="277" r="3" fill="#00dfff"/>
  <circle cx="681" cy="277" r="3" fill="#536e8a"/>

  <!-- Keyboard -->
  <path d="M438 350L585 350L647 381L497 381Z" fill="#172a43" stroke="#496582"/>
  <path d="M450 354L582 354L629 377L498 377Z" fill="#091a2d"/>
  <g fill="#294764" stroke="#5c819e" stroke-width=".5">
    <path d="M458 358L475 358L482 362L465 362Z"/>
    <path d="M480 358L497 358L504 362L487 362Z"/>
    <path d="M502 358L519 358L526 362L509 362Z"/>
    <path d="M524 358L541 358L548 362L531 362Z"/>
    <path d="M546 358L563 358L570 362L553 362Z"/>
    <path d="M568 358L585 358L592 362L575 362Z"/>
    <path d="M470 365L487 365L494 369L477 369Z"/>
    <path d="M492 365L509 365L516 369L499 369Z"/>
    <path d="M514 365L531 365L538 369L521 369Z"/>
    <path d="M536 365L553 365L560 369L543 369Z"/>
    <path d="M558 365L575 365L582 369L565 369Z"/>
    <path d="M492 372L553 372L566 376L505 376Z" fill="#176080"/>
  </g>

  <!-- Small plant -->
  <path d="M256 322L300 322L294 357L262 357Z" fill="#253c58" stroke="#5c7894"/>
  <path d="M262 322L300 322L294 333L265 333Z" fill="#3a5a77"/>
  <path d="M279 322Q257 296 267 282Q282 287 281 315" fill="#35a88c"/>
  <path d="M280 322Q285 284 308 278Q314 302 284 322" fill="#43c6a0"/>
  <path d="M278 322Q269 300 246 299Q246 321 278 322" fill="#258a79"/>

  <!-- Mug -->
  <path d="M716 330L754 330L749 361L721 361Z" fill="#1c3554" stroke="#5e85a7"/>
  <path d="M754 337Q779 332 768 352L751 354" fill="none" stroke="#5e85a7" stroke-width="5"/>
  <path d="M723 334L752 334" stroke="#00dfff" stroke-width="2" opacity=".7"/>
  <path d="M733 323Q723 309 736 299" fill="none" stroke="#8defff" stroke-width="2" opacity=".6">
    <animate attributeName="opacity" values=".1;.8;.1" dur="2.8s" repeatCount="indefinite"/>
  </path>

  <!-- Pixel lights on platform -->
  <g fill="#00dfff" filter="url(#glow)">
    <rect x="275" y="390" width="8" height="4"/>
    <rect x="730" y="390" width="8" height="4"/>
    <rect x="500" y="430" width="9" height="4"/>
  </g>
  <g stroke="#00dfff" stroke-width="1" opacity=".6">
    <path d="M210 325L240 338"/>
    <path d="M775 325L805 312"/>
  </g>

  <!-- Floating violet pixels -->
  <g fill="#a88aff">
    <rect x="245" y="120" width="5" height="5">
      <animate attributeName="y" values="120;102;120" dur="4.5s" repeatCount="indefinite"/>
    </rect>
    <rect x="770" y="145" width="5" height="5">
      <animate attributeName="y" values="145;125;145" dur="3.6s" repeatCount="indefinite"/>
    </rect>
  </g>

  <!-- Fine accent lines -->
  <path d="M75 420H190M810 65H925" stroke="#315577" stroke-width="1"/>
  <path d="M75 414H115M885 71H925" stroke="#00dfff" stroke-width="2"/>
  <text x="78" y="445" font-family="monospace" font-size="10" fill="#6e91ad" letter-spacing="2">OMNEX / PERSONAL SPACE</text>
  <text x="922" y="445" text-anchor="end" font-family="monospace" font-size="10" fill="#6e91ad" letter-spacing="2">CODEX TEAM</text>
</svg>

