<img width="1000" height="480" alt="31044666-73d0-422a-8fab-1aec0b6f9641" src="https://github.com/user-attachments/assets/8dacfd8d-0074-4229-bf8e-64bb61f50689" />


<svg xmlns="http://www.w3.org/2000/svg" width="1000" height="480" viewBox="0 0 1000 480">
  <defs>
    <linearGradient id="bg" x2="1" y2="1">
      <stop stop-color="#050d1b"/>
      <stop offset=".55" stop-color="#0b1d36"/>
      <stop offset="1" stop-color="#17102f"/>
    </linearGradient>
    <linearGradient id="monitor" x2="0" y2="1">
      <stop stop-color="#203c5b"/>
      <stop offset="1" stop-color="#091729"/>
    </linearGradient>
    <linearGradient id="screen" x2="0" y2="1">
      <stop stop-color="#123b59"/>
      <stop offset="1" stop-color="#071522"/>
    </linearGradient>
    <linearGradient id="platform" x2="0" y2="1">
      <stop stop-color="#203957"/>
      <stop offset="1" stop-color="#0b1729"/>
    </linearGradient>
    <filter id="glow">
      <feGaussianBlur stdDeviation="5" result="blur"/>
      <feMerge>
        <feMergeNode in="blur"/>
        <feMergeNode in="SourceGraphic"/>
      </feMerge>
    </filter>
    <pattern id="grid" width="32" height="32" patternUnits="userSpaceOnUse">
      <path d="M32 0H0V32" fill="none" stroke="#274361" stroke-width=".7" opacity=".45"/>
    </pattern>
  </defs>

  <!-- Background -->
  <rect width="1000" height="480" rx="16" fill="url(#bg)"/>
  <rect width="1000" height="480" rx="16" fill="url(#grid)"/>

  <!-- Stars -->
  <g fill="#9cefff">
    <circle cx="105" cy="92" r="2"><animate attributeName="opacity" values=".2;1;.2" dur="3s" repeatCount="indefinite"/></circle>
    <circle cx="220" cy="175" r="1.5"><animate attributeName="opacity" values="1;.2;1" dur="2s" repeatCount="indefinite"/></circle>
    <circle cx="820" cy="92" r="2"><animate attributeName="opacity" values=".2;1;.2" dur="3.5s" repeatCount="indefinite"/></circle>
    <circle cx="900" cy="210" r="1.5"><animate attributeName="opacity" values="1;.2;1" dur="2.5s" repeatCount="indefinite"/></circle>
  </g>

  <!-- Floating pixels -->
  <g fill="#00e5ff" filter="url(#glow)">
    <rect x="180" y="210" width="5" height="5">
      <animate attributeName="y" values="210;185;210" dur="4s" repeatCount="indefinite"/>
      <animate attributeName="opacity" values=".2;1;.2" dur="4s" repeatCount="indefinite"/>
    </rect>
    <rect x="810" y="180" width="5" height="5">
      <animate attributeName="y" values="180;155;180" dur="3.5s" repeatCount="indefinite"/>
    </rect>
    <rect x="740" y="100" width="4" height="4">
      <animate attributeName="y" values="100;80;100" dur="3s" repeatCount="indefinite"/>
    </rect>
  </g>

  <!-- Floor shadow -->
  <ellipse cx="505" cy="400" rx="335" ry="42" fill="#020713" opacity=".8"/>

  <!-- Isometric platform -->
  <path d="M170 315L500 155L835 315L505 468Z" fill="url(#platform)" stroke="#426587" stroke-width="2"/>
  <path d="M170 315L505 468V443L170 291Z" fill="#091426"/>
  <path d="M505 468L835 315V291L505 443Z" fill="#10152b"/>
  <path d="M170 315L500 155L835 315L505 468Z" fill="none" stroke="#00cfff" stroke-width="1.5" opacity=".8"/>
  <path d="M225 315L500 185L780 315L505 445Z" fill="none" stroke="#456484" opacity=".5"/>

  <!-- Monitor base -->
  <path d="M440 280L555 280L580 333L420 333Z" fill="#243c59"/>
  <path d="M420 333L580 333L600 345L400 345Z" fill="#091729" stroke="#456585"/>
  <path d="M440 280L555 280L568 305L432 305Z" fill="#365474"/>

  <!-- Monitor body -->
  <path d="M320 95L650 95L720 135L390 135Z" fill="#3b5775" stroke="#7893ad"/>
  <path d="M390 135L720 135L720 280L390 280Z" fill="url(#monitor)" stroke="#5d7c9b" stroke-width="2"/>
  <path d="M320 95L390 135V280L320 240Z" fill="#101e33" stroke="#3c5874"/>
  <path d="M320 95L650 95L720 135L390 135Z" fill="#344d6c"/>

  <!-- Screen -->
  <path d="M348 116L644 116L690 143L394 143Z" fill="#081827"/>
  <path d="M394 143L690 143L690 257L394 257Z" fill="url(#screen)" stroke="#00cfff" stroke-width="1.5"/>
  <path d="M348 116L394 143V257L348 230Z" fill="#102b43"/>

  <!-- Screen glow -->
  <path d="M394 143H690V257H394Z" fill="#00dfff" opacity=".04">
    <animate attributeName="opacity" values=".02;.12;.02" dur="3s" repeatCount="indefinite"/>
  </path>

  <!-- Screen text -->
  <text x="540" y="200" text-anchor="middle" font-family="monospace" font-size="43" font-weight="bold" letter-spacing="3" fill="#e0fbff" filter="url(#glow)">OmneX</text>
  <path d="M470 215H610" stroke="#00e5ff" stroke-width="2"/>
  <text x="540" y="238" text-anchor="middle" font-family="monospace" font-size="11" letter-spacing="4" fill="#86bdd6">CODEX TEAM</text>
  <rect x="617" y="226" width="5" height="12" fill="#00e5ff">
    <animate attributeName="opacity" values="1;0;1" dur="1s" repeatCount="indefinite"/>
  </rect>

  <!-- Screen controls -->
  <circle cx="674" cy="270" r="3" fill="#00e5ff"/>
  <circle cx="688" cy="270" r="3" fill="#627f9d"/>

  <!-- Keyboard -->
  <path d="M420 345L580 345L650 380L490 380Z" fill="#1b3049" stroke="#5a7897"/>
  <path d="M435 350L580 350L630 375L490 375Z" fill="#081626"/>
  <g fill="#31516e" stroke="#7293ad" stroke-width=".5">
    <path d="M445 353L465 353L473 357L453 357Z"/>
    <path d="M470 353L490 353L498 357L478 357Z"/>
    <path d="M495 353L515 353L523 357L503 357Z"/>
    <path d="M520 353L540 353L548 357L528 357Z"/>
    <path d="M545 353L565 353L573 357L553 357Z"/>
    <path d="M460 361L480 361L488 365L468 365Z"/>
    <path d="M485 361L505 361L513 365L493 365Z"/>
    <path d="M510 361L530 361L538 365L518 365Z"/>
    <path d="M535 361L555 361L563 365L543 365Z"/>
    <path d="M490 369L555 369L570 374L505 374Z" fill="#17617e"/>
  </g>

  <!-- Plant -->
  <path d="M250 325L296 325L290 360L256 360Z" fill="#27435d" stroke="#6a879e"/>
  <path d="M256 325H296L291 337H260Z" fill="#456581"/>
  <path d="M277 325Q253 294 268 281Q286 291 280 325" fill="#2dbb91"/>
  <path d="M280 325Q287 285 313 282Q316 309 280 325" fill="#49d2a5"/>
  <path d="M277 325Q266 299 242 301Q245 322 277 325" fill="#218c77"/>

  <!-- Coffee cup -->
  <path d="M722 325H760L754 359H728Z" fill="#29445f" stroke="#7792ad"/>
  <path d="M760 332Q785 330 770 350L756 352" fill="none" stroke="#7792ad" stroke-width="5"/>
  <path d="M728 331H757" stroke="#00dfff" stroke-width="2"/>
  <path d="M738 317Q726 304 739 292" fill="none" stroke="#91edff" stroke-width="2">
    <animate attributeName="opacity" values=".1;.9;.1" dur="2.5s" repeatCount="indefinite"/>
  </path>

  <!-- Platform lights -->
  <g fill="#00e5ff" filter="url(#glow)">
    <rect x="270" y="395" width="9" height="4"/>
    <rect x="735" y="390" width="9" height="4"/>
    <rect x="502" y="432" width="10" height="4"/>
  </g>

  <!-- Violet pixels -->
  <g fill="#a78bfa">
    <rect x="250" y="115" width="5" height="5">
      <animate attributeName="y" values="115;95;115" dur="4s" repeatCount="indefinite"/>
    </rect>
    <rect x="775" y="145" width="5" height="5">
      <animate attributeName="y" values="145;125;145" dur="3s" repeatCount="indefinite"/>
    </rect>
  </g>

  <!-- Footer details -->
  <path d="M70 420H185M815 65H930" stroke="#385a79"/>
  <path d="M70 414H120M880 71H930" stroke="#00dfff" stroke-width="2"/>
  <text x="75" y="445" font-family="monospace" font-size="10" letter-spacing="2" fill="#83a6c2">OMNEX / PERSONAL SPACE</text>
  <text x="925" y="445" text-anchor="end" font-family="monospace" font-size="10" letter-spacing="2" fill="#83a6c2">CODEX TEAM</text>
</svg>

<!-- INTRO -->
<h1 align="center">Hey, I'm OmneX</h1>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=17&duration=2800&pause=1000&color=55DDF5&center=true&vCenter=true&width=520&lines=Part+of+CODEX+Team;Programming+%2F+Linux+%2F+Termux;Always+curious+about+how+things+work." alt="Introduction animation"/>
</p>

<p align="center">
  I'm from <b>CODEX Team</b>.<br/>
  I enjoy programming, exploring technology, and building things.<br/>
  Most of my time goes into Python, Linux, experimenting and learning something new.
</p>

<p align="center">
  <a href="https://github.com/oxcodexx">
    <img src="https://img.shields.io/badge/GitHub-oxcodexx-101c32?style=flat&logo=github&logoColor=white"/>
  </a>
  <a href="https://t.me/OmneXpy">
    <img src="https://img.shields.io/badge/Telegram-Personal-101c32?style=flat&logo=telegram&logoColor=26A5E4"/>
  </a>
  <a href="https://t.me/termuxcodex">
    <img src="https://img.shields.io/badge/CODEX-Team-101c32?style=flat&logo=telegram&logoColor=9B8AFF"/>
  </a>
</p>

<br/>

<!-- LANGUAGES -->
<h2 align="center">⌁ Languages I Use</h2>

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,js,c,bash,html,css&theme=dark" alt="Python JavaScript C Bash HTML CSS"/>
</p>

<p align="center">
  <sub>
    Python &nbsp;·&nbsp; JavaScript &nbsp;·&nbsp; C
    &nbsp;·&nbsp; Bash &nbsp;·&nbsp; HTML5 &nbsp;·&nbsp; CSS3
  </sub>
</p>

<br/>

<!-- TOOLS -->
<h2 align="center">⌁ Tools & Environments</h2>

<p align="center">
  <img src="https://skillicons.dev/icons?i=git,vscode,neovim,linux&theme=dark" alt="Git VS Code Neovim Linux"/>
  &nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/android/android-original.svg" width="48" height="48" alt="Android / Termux"/>
</p>

<p align="center">
  <sub>
    Git &nbsp;·&nbsp; VS Code &nbsp;·&nbsp; Neovim
    &nbsp;·&nbsp; Linux &nbsp;·&nbsp; Termux
  </sub>
</p>

<br/>

<!-- GITHUB ACTIVITY -->
<h2 align="center">⌁ GitHub Activity</h2>

<p align="center">
  <img
    src="https://github-readme-stats.vercel.app/api?username=oxcodexx&show_icons=true&hide_border=true&bg_color=0B1D36&title_color=62E6FF&text_color=C8D9ED&icon_color=9B8AFF&ring_color=62E6FF"
    height="175"
    alt="GitHub statistics"
  />
  <img
    src="https://github-readme-stats.vercel.app/api/top-langs/?username=oxcodexx&layout=compact&hide_border=true&bg_color=0B1D36&title_color=62E6FF&text_color=C8D9ED"
    height="175"
    alt="Most used languages"
  />
</p>

<p align="center">
  <img
    src="https://streak-stats.demolab.com?user=oxcodexx&hide_border=true&background=0B1D36&ring=62E6FF&fire=9B8AFF&currStreakLabel=62E6FF&sideLabels=C8D9ED&currStreakNum=FFFFFF&sideNums=FFFFFF&dates=8196B0"
    width="75%"
    alt="GitHub contribution streak"
  />
</p>

<p align="center">
  <img
    src="https://github-readme-activity-graph.vercel.app/graph?username=oxcodexx&bg_color=071525&color=C8D9ED&line=42D9F5&point=9B8AFF&area=true&area_color=123C59&hide_border=true"
    width="100%"
    alt="GitHub contribution activity graph"
  />
</p>

<br/>

<!-- CONNECT -->
<h2 align="center">⌁ Find Me Around</h2>

<p align="center">
  <a href="https://github.com/oxcodexx">
    <img src="https://cdn.simpleicons.org/github/FFFFFF" width="30" alt="GitHub"/>
  </a>
  &nbsp;&nbsp;&nbsp;
  <a href="https://t.me/OmneXpy">
    <img src="https://cdn.simpleicons.org/telegram/26A5E4" width="30" alt="Telegram"/>
  </a>
  &nbsp;&nbsp;&nbsp;
  <a href="https://t.me/termuxcodex">
    <img src="https://cdn.simpleicons.org/telegram/9B8AFF" width="30" alt="CODEX Team"/>
  </a>
</p>

<p align="center">
  <sub>Thanks for stopping by.</sub>
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&height=3&color=0:00D9FF,50:536DFF,100:9B8AFF&section=footer" width="100%" alt="Footer separator"/>
</p>
