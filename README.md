<div align="center">

<!-- ANIMATED BANNER SVG -->
<svg width="860" height="220" viewBox="0 0 860 220" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <!-- Background gradient -->
    <linearGradient id="bgGrad" x1="0%" y1="0%" x2="100%" y2="100%">
      <stop offset="0%" style="stop-color:#0a0a0a;stop-opacity:1" />
      <stop offset="50%" style="stop-color:#0d0505;stop-opacity:1" />
      <stop offset="100%" style="stop-color:#050d0d;stop-opacity:1" />
    </linearGradient>

    <!-- Cyan glow filter -->
    <filter id="cyanGlow" x="-20%" y="-20%" width="140%" height="140%">
      <feGaussianBlur stdDeviation="3" result="coloredBlur"/>
      <feMerge>
        <feMergeNode in="coloredBlur"/>
        <feMergeNode in="SourceGraphic"/>
      </feMerge>
    </filter>

    <!-- Red glow filter -->
    <filter id="redGlow" x="-20%" y="-20%" width="140%" height="140%">
      <feGaussianBlur stdDeviation="4" result="coloredBlur"/>
      <feMerge>
        <feMergeNode in="coloredBlur"/>
        <feMergeNode in="SourceGraphic"/>
      </feMerge>
    </filter>

    <!-- Strong glow for name -->
    <filter id="nameGlow" x="-30%" y="-30%" width="160%" height="160%">
      <feGaussianBlur stdDeviation="6" result="coloredBlur"/>
      <feMerge>
        <feMergeNode in="coloredBlur"/>
        <feMergeNode in="coloredBlur"/>
        <feMergeNode in="SourceGraphic"/>
      </feMerge>
    </filter>

    <!-- Scanline pattern -->
    <pattern id="scanlines" width="860" height="4" patternUnits="userSpaceOnUse">
      <line x1="0" y1="0" x2="860" y2="0" stroke="#00ffff" stroke-width="0.15" stroke-opacity="0.08"/>
    </pattern>

    <!-- Grid pattern -->
    <pattern id="grid" width="40" height="40" patternUnits="userSpaceOnUse">
      <path d="M 40 0 L 0 0 0 40" fill="none" stroke="#00ffff" stroke-width="0.3" stroke-opacity="0.12"/>
    </pattern>

    <!-- Clip path for banner -->
    <clipPath id="bannerClip">
      <rect width="860" height="220" rx="6" ry="6"/>
    </clipPath>
  </defs>

  <g clip-path="url(#bannerClip)">
    <!-- Background -->
    <rect width="860" height="220" fill="url(#bgGrad)"/>

    <!-- Grid overlay -->
    <rect width="860" height="220" fill="url(#grid)"/>

    <!-- Scanlines -->
    <rect width="860" height="220" fill="url(#scanlines)"/>

    <!-- Corner bracket decorations - TOP LEFT -->
    <polyline points="10,30 10,10 30,10" fill="none" stroke="#ff2244" stroke-width="2.5" filter="url(#redGlow)"/>
    <!-- TOP RIGHT -->
    <polyline points="830,10 850,10 850,30" fill="none" stroke="#ff2244" stroke-width="2.5" filter="url(#redGlow)"/>
    <!-- BOTTOM LEFT -->
    <polyline points="10,190 10,210 30,210" fill="none" stroke="#ff2244" stroke-width="2.5" filter="url(#redGlow)"/>
    <!-- BOTTOM RIGHT -->
    <polyline points="830,210 850,210 850,190" fill="none" stroke="#ff2244" stroke-width="2.5" filter="url(#redGlow)"/>

    <!-- Top horizontal accent line -->
    <line x1="40" y1="10" x2="820" y2="10" stroke="#00ffff" stroke-width="0.8" stroke-opacity="0.4" filter="url(#cyanGlow)"/>
    <!-- Bottom horizontal accent line -->
    <line x1="40" y1="210" x2="820" y2="210" stroke="#00ffff" stroke-width="0.8" stroke-opacity="0.4" filter="url(#cyanGlow)"/>

    <!-- Animated horizontal scanner beam -->
    <rect x="0" y="0" width="860" height="2" fill="#00ffff" opacity="0.15">
      <animateTransform attributeName="transform" type="translate" from="0,0" to="0,218" dur="3s" repeatCount="indefinite"/>
      <animate attributeName="opacity" values="0;0.2;0.2;0" keyTimes="0;0.1;0.9;1" dur="3s" repeatCount="indefinite"/>
    </rect>

    <!-- Left side vertical accent -->
    <line x1="30" y1="20" x2="30" y2="200" stroke="#00ffff" stroke-width="0.5" stroke-opacity="0.25"/>
    <!-- Right side vertical accent -->
    <line x1="830" y1="20" x2="830" y2="200" stroke="#00ffff" stroke-width="0.5" stroke-opacity="0.25"/>

    <!-- Decorative dots - left -->
    <circle cx="50" cy="110" r="2" fill="#ff2244" opacity="0.7" filter="url(#redGlow)">
      <animate attributeName="opacity" values="0.7;0.2;0.7" dur="1.5s" repeatCount="indefinite"/>
    </circle>
    <circle cx="60" cy="110" r="1.5" fill="#ff2244" opacity="0.5">
      <animate attributeName="opacity" values="0.5;0.1;0.5" dur="1.8s" repeatCount="indefinite"/>
    </circle>
    <!-- Decorative dots - right -->
    <circle cx="810" cy="110" r="2" fill="#ff2244" opacity="0.7" filter="url(#redGlow)">
      <animate attributeName="opacity" values="0.2;0.7;0.2" dur="1.5s" repeatCount="indefinite"/>
    </circle>
    <circle cx="800" cy="110" r="1.5" fill="#ff2244" opacity="0.5">
      <animate attributeName="opacity" values="0.1;0.5;0.1" dur="1.8s" repeatCount="indefinite"/>
    </circle>

    <!-- STATUS label top-left -->
    <text x="48" y="28" font-family="'Courier New', monospace" font-size="9" fill="#00ffff" opacity="0.6" letter-spacing="3">SYS::ONLINE</text>
    <!-- STATUS label top-right -->
    <text x="680" y="28" font-family="'Courier New', monospace" font-size="9" fill="#ff2244" opacity="0.6" letter-spacing="3">ACCESS::GRANTED</text>

    <!-- Greeting text -->
    <text x="430" y="72" text-anchor="middle" font-family="'Courier New', monospace" font-size="13"
      fill="#00ffff" letter-spacing="5" filter="url(#cyanGlow)">
      ✦ SELAMAT PAGI KAWANKU ✦
      <animate attributeName="opacity" values="1;0.6;1" dur="2.5s" repeatCount="indefinite"/>
    </text>

    <!-- Horizontal divider -->
    <line x1="180" y1="83" x2="680" y2="83" stroke="#ff2244" stroke-width="0.6" stroke-opacity="0.5"/>
    <circle cx="180" cy="83" r="2" fill="#ff2244" opacity="0.7"/>
    <circle cx="680" cy="83" r="2" fill="#ff2244" opacity="0.7"/>

    <!-- MAIN NAME — layered for glitch effect -->
    <!-- Shadow/glitch layer 1 (red shift) -->
    <text x="433" y="135" text-anchor="middle" font-family="'Courier New', monospace" font-size="28"
      font-weight="bold" fill="#ff2244" opacity="0.5" letter-spacing="2">
      FRANCIS ADRIAN IDUL
      <animate attributeName="x" values="433;436;432;433" keyTimes="0;0.3;0.6;1" dur="4s" repeatCount="indefinite"/>
      <animate attributeName="opacity" values="0.5;0.8;0.3;0.5" dur="4s" repeatCount="indefinite"/>
    </text>
    <!-- Shadow/glitch layer 2 (cyan shift) -->
    <text x="427" y="135" text-anchor="middle" font-family="'Courier New', monospace" font-size="28"
      font-weight="bold" fill="#00ffff" opacity="0.3" letter-spacing="2">
      FRANCIS ADRIAN IDUL
      <animate attributeName="x" values="427;424;430;427" keyTimes="0;0.3;0.6;1" dur="4s" repeatCount="indefinite"/>
      <animate attributeName="opacity" values="0.3;0.5;0.2;0.3" dur="4s" repeatCount="indefinite"/>
    </text>
    <!-- Main name layer -->
    <text x="430" y="135" text-anchor="middle" font-family="'Courier New', monospace" font-size="28"
      font-weight="bold" fill="#ffffff" letter-spacing="2" filter="url(#nameGlow)">
      FRANCIS ADRIAN IDUL
    </text>

    <!-- Second divider -->
    <line x1="180" y1="150" x2="680" y2="150" stroke="#ff2244" stroke-width="0.6" stroke-opacity="0.5"/>
    <circle cx="180" cy="150" r="2" fill="#00ffff" opacity="0.7"/>
    <circle cx="680" cy="150" r="2" fill="#00ffff" opacity="0.7"/>

    <!-- Welcome text -->
    <text x="430" y="175" text-anchor="middle" font-family="'Courier New', monospace" font-size="11"
      fill="#00ffff" letter-spacing="4" opacity="0.85" filter="url(#cyanGlow)">
      ◈  WELCOME TO MY REPOSITORY  ◈
    </text>

    <!-- Bottom status bar -->
    <text x="48" y="200" font-family="'Courier New', monospace" font-size="8" fill="#00ffff" opacity="0.4" letter-spacing="2">
      INIT::PROFILE_LOAD █████████░ 98%
    </text>
    <text x="630" y="200" font-family="'Courier New', monospace" font-size="8" fill="#ff2244" opacity="0.4" letter-spacing="2">
      VER::2025.04.X
    </text>

    <!-- Animated blinking cursor bottom center -->
    <rect x="420" y="205" width="20" height="2" fill="#00ffff" opacity="0.6">
      <animate attributeName="opacity" values="0.6;0;0.6" dur="1s" repeatCount="indefinite"/>
    </rect>
  </g>
</svg>

---

<!-- STATS BADGES -->
![Profile Views](https://komarev.com/ghpvc/?username=FrancisAdrianIdul&color=ff2244&style=flat-square&label=PROFILE+VIEWS)
![GitHub followers](https://img.shields.io/github/followers/FrancisAdrianIdul?color=00ffff&style=flat-square&label=FOLLOWERS)
![Stars](https://img.shields.io/github/stars/FrancisAdrianIdul?color=ff2244&style=flat-square&label=TOTAL+STARS)

---

<!-- TYPING ANIMATION via readme-typing-svg -->
<img src="https://readme-typing-svg.demolab.com?font=Share+Tech+Mono&size=18&duration=3000&pause=800&color=00FFFF&center=true&vCenter=true&width=700&lines=%3E+Initializing+profile...;%3E+Loading+data...;%3E+Student+%7C+Developer+%7C+Creator;%3E+National+Business+School+Cagayan;%3E+Welcome%2C+traveler.+System+is+online." alt="Typing SVG" />

---

## `[ SYSTEM PROFILE ]`

```
╔══════════════════════════════════════════════════════════╗
║  OPERATOR  : Francis Adrian Idul                         ║
║  STATUS    : Active                                      ║
║  LOCATION  : Manolo Fortich, Philippines                        ║
║  MISSION   : Learn. Build. Innovate.                     ║
╚══════════════════════════════════════════════════════════╝
```

---

## `[ TECH STACK ]`

<div align="center">

![HTML5](https://img.shields.io/badge/HTML5-ff2244?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-00ffff?style=for-the-badge&logo=css3&logoColor=black)
![JavaScript](https://img.shields.io/badge/JavaScript-ff2244?style=for-the-badge&logo=javascript&logoColor=black)
![Python](https://img.shields.io/badge/Python-00ffff?style=for-the-badge&logo=python&logoColor=black)
![Git](https://img.shields.io/badge/Git-ff2244?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-00ffff?style=for-the-badge&logo=github&logoColor=black)

</div>

---

## `[ GITHUB STATS ]`

<div align="center">

<img height="160" src="https://github-readme-stats.vercel.app/api?username=FrancisAdrianIdul&show_icons=true&theme=radical&bg_color=0a0a0a&border_color=ff2244&title_color=00ffff&icon_color=ff2244&text_color=ffffff&hide_border=false" />
<img height="160" src="https://github-readme-stats.vercel.app/api/top-langs/?username=FrancisAdrianIdul&layout=compact&theme=radical&bg_color=0a0a0a&border_color=00ffff&title_color=ff2244&text_color=ffffff" />

</div>

---

## `[ STREAK ]`

<div align="center">

<img src="https://streak-stats.demolab.com/?user=FrancisAdrianIdul&theme=radical&background=0a0a0a&border=ff2244&ring=00ffff&fire=ff2244&currStreakLabel=00ffff&sideLabels=ff2244" />

</div>

---

<div align="center">

```
> END OF TRANSMISSION _______________________________ [EOF]
```

*"The ones who are crazy enough to think they can change the world, are the ones who do."*

</div>
