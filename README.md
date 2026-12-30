 ██████╗██╗   ██╗██████╗ ███████╗██████╗ ███████╗███████╗ ██████╗
██╔════╝╚██╗ ██╔╝██╔══██╗██╔════╝██╔══██╗██╔════╝██╔════╝██╔════╝
██║      ╚████╔╝ ██████╔╝█████╗  ██████╔╝███████╗█████╗  ██║     
██║       ╚██╔╝  ██╔══██╗██╔══╝  ██╔══██╗╚════██║██╔══╝  ██║     
╚██████╗   ██║   ██████╔╝███████╗██║  ██║███████║███████╗╚██████╗
 ╚═════╝   ╚═╝   ╚═════╝ ╚══════╝╚═╝  ╚═╝╚══════╝╚══════╝ ╚═════╝
$ ./whoami.sh
[+] User: Cyber Operative
[+] Role: Security Researcher & Full-Stack Developer
[+] Focus: Vulnerability Assessment, Network Defense, OSINT
[+] Mission: Breaking things ethically to make them unbreakable.
[+] Status: Always learning. Always patching.
DomainTools & TechnologiesOffensive SecurityMetasploit, Burp Suite, Nmap, SQLMap, HydraDefensive SecurityWireshark, Snort, Splunk, Sysmon, Fail2banLanguagesPython, C/C++, Bash, PowerShell, Go, RustPlatformsKali Linux, Parrot OS, Docker, AWS Security⚠️ ETHICAL HACKING NOTICE:
All tools, scripts, and write-ups in my repositories are strictly for educational purposes and authorized penetration testing. Unauthorized access to computer systems is illegal.💻 Interactive Matrix Rain (HTML / CSS / JS Source)Because GitHub blocks <script> tags in README.md, you can copy the code below into an index.html file and deploy it to GitHub Pages to get a fully animated, interactive falling Matrix background!<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Cybersecurity Terminal | Matrix</title>
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }
    body {
      background-color: #050505;
      color: #00ff41;
      font-family: 'Courier New', Courier, monospace;
      overflow: hidden;
      height: 100vh;
    }
    canvas {
      display: block;
      position: fixed;
      top: 0;
      left: 0;
      z-index: 1;
    }
    .hud-overlay {
      position: relative;
      z-index: 2;
      max-width: 750px;
      margin: 8vh auto;
      padding: 25px;
      background: rgba(5, 15, 5, 0.85);
      border: 1px solid #00ff41;
      box-shadow: 0 0 20px rgba(0, 255, 65, 0.3);
      border-radius: 6px;
    }
    h1 {
      text-shadow: 0 0 8px #00ff41;
      margin-bottom: 10px;
    }
    .btn {
      display: inline-block;
      margin-top: 15px;
      padding: 8px 16px;
      color: #050505;
      background: #00ff41;
      text-decoration: none;
      font-weight: bold;
      border-radius: 3px;
      cursor: pointer;
      transition: 0.2s;
    }
    .btn:hover {
      background: #ffffff;
      box-shadow: 0 0 12px #00ff41;
    }
  </style>
</head>
<body>

  <canvas id="matrix"></canvas>

  <div class="hud-overlay">
    <h1>&gt; ACCESS GRANTED</h1>
    <p>Welcome to the Cybersecurity Hub. Click below to toggle matrix speed.</p>
    <button class="btn" onclick="toggleSpeed()">[ TOGGLE OVERCLOCK ]</button>
  </div>

  <script>
    const canvas = document.getElementById('matrix');
    const ctx = canvas.getContext('2d');

    canvas.width = window.innerWidth;
    canvas.height = window.innerHeight;

    const chars = 'ABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789@#$%^&*()*&^%+-/~{[|`]}';
    const fontSize = 14;
    const columns = canvas.width / fontSize;
    const drops = Array(Math.floor(columns)).fill(1);

    let speed = 50;
    let intervalId;

    function drawMatrix() {
      ctx.fillStyle = 'rgba(0, 0, 0, 0.05)';
      ctx.fillRect(0, 0, canvas.width, canvas.height);

      ctx.fillStyle = '#00ff41';
      ctx.font = fontSize + 'px monospace';

      for (let i = 0; i < drops.length; i++) {
        const text = chars[Math.floor(Math.random() * chars.length)];
        ctx.fillText(text, i * fontSize, drops[i] * fontSize);

        if (drops[i] * fontSize > canvas.height && Math.random() > 0.975) {
          drops[i] = 0;
        }
        drops[i]++;
      }
    }

    function startMatrix() {
      clearInterval(intervalId);
      intervalId = setInterval(drawMatrix, speed);
    }

    function toggleSpeed() {
      speed = speed === 50 ? 20 : 50;
      startMatrix();
    }

    window.addEventListener('resize', () => {
      canvas.width = window.innerWidth;
      canvas.height = window.innerHeight;
    });

    startMatrix();
  </script>
</body>
</html>
