<svg viewBox="0 0 800 180" width="100%" height="180" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <style>
      .bg { fill: #0d1117; }
      .grid { stroke: #00ff4115; stroke-width: 1; }
      .title { 
        font-family: 'Courier New', Courier, monospace; 
        font-size: 42px; 
        font-weight: 900; 
        fill: #00ff41; 
        letter-spacing: 6px;
        filter: drop-shadow(0 0 8px #00ff41);
        animation: glitch 3s infinite;
      }
      .subtitle {
        font-family: 'Courier New', Courier, monospace;
        font-size: 15px;
        fill: #c9d1d9;
        letter-spacing: 3px;
      }
      .cursor {
        fill: #00ff41;
        animation: blink 1s step-end infinite;
      }
      .rain {
        font-family: monospace;
        font-size: 14px;
        fill: #00ff41;
        opacity: 0.25;
        animation: fall 6s linear infinite;
      }
      .rain-fast {
        font-family: monospace;
        font-size: 12px;
        fill: #00ff41;
        opacity: 0.15;
        animation: fall 4s linear infinite;
      }
      @keyframes blink {
        0%, 100% { opacity: 1; }
        50% { opacity: 0; }
      }
      @keyframes fall {
        0% { transform: translateY(-100px); }
        100% { transform: translateY(250px); }
      }
      @keyframes glitch {
        0%, 95%, 100% { transform: translate(0); opacity: 1; }
        96% { transform: translate(-2px, 2px); opacity: 0.8; }
        97% { transform: translate(2px, -2px); opacity: 0.9; }
        98% { transform: translate(-1px, -1px); }
      }
    </style>
  </defs>

0 1 0 1 1 0 0 1
1 0 0 1 0 1 1 0
0 0 1 1 0 1 0 1
1 1 0 0 1 0 1 1
0 1 1 0 1 1 0 0
1 0 1 0 0 1 1 0
0 1 0 0 1 0 1 1

<SYSTEM_OVERRIDE/>

FULL-STACK ARCHITECT | SECOPS | AI ENGINEER



<svg viewBox="0 0 800 10" width="100%" height="10" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <style>
      .pulse {
        stroke: #00ff41;
        stroke-width: 2;
        stroke-dasharray: 800;
        stroke-dashoffset: 800;
        animation: draw 4s ease-in-out infinite alternate;
      }
      @keyframes draw {
        to { stroke-dashoffset: 0; }
      }
    </style>
  </defs>
  <line x1="0" y1="5" x2="800" y2="5" stroke="#30363d" stroke-width="1" />
  <line x1="0" y1="5" x2="800" y2="5" class="pulse" />
</svg>
