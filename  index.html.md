<!DOCTYPE html>  
<html lang="uz">  
<head>  
  <meta charset="UTF-8">  
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">  
  <title>Star Roulette</title>  
  <script src="https://telegram.org"></script>  
  <style>  
    * { box-sizing: border-box; margin: 0; padding: 0; font-family: -apple-system, BlinkMacSystemFont, sans-serif; }  
    body {  
      background: #0f172a;  
      color: #fff;  
      display: flex;  
      flex-direction: column;  
      align-items: center;  
      justify-content: space-between;  
      min-height: 100vh;  
      padding: 20px;  
      overflow: hidden;  
    }  
    .header {  
      width: 100%;  
      display: flex;  
      justify-content: space-between;  
      align-items: center;  
      background: #1e293b;  
      padding: 12px 18px;  
      border-radius: 16px;  
      box-shadow: 0 4px 15px rgba(0,0,0,0.3);  
    }  
    .balance { font-size: 18px; font-weight: bold; color: #fbbf24; }  
    .wheel-container {  
      position: relative;  
      width: 310px;  
      height: 310px;  
      display: flex;  
      align-items: center;  
      justify-content: center;  
    }  
    .pointer {  
      position: absolute;  
      top: -18px;  
      z-index: 10;  
      width: 0;  
      height: 0;  
      border-left: 16px solid transparent;  
      border-right: 16px solid transparent;  
      border-top: 32px solid #ef4444;  
      filter: drop-shadow(0 4px 6px rgba(0,0,0,0.5));  
    }  
    canvas {  
      width: 100%;  
      height: 100%;  
      border-radius: 50%;  
      border: 8px solid #334155;  
      box-shadow: 0 0 25px rgba(251, 191, 36, 0.3);  
      transition: transform 4s cubic-bezier(0.17, 0.67, 0.12, 0.99);  
    }  
    .center-dot {  
      position: absolute;  
      width: 44px;  
      height: 44px;  
      background: #fff;  
      border: 5px solid #0f172a;  
      border-radius: 50%;  
      z-index: 5;  
      display: flex;  
      align-items: center;  
      justify-content: center;  
      font-size: 18px;  
    }  
    .spin-btn {  
      width: 100%;  
      max-width: 320px;  
      padding: 16px;  
      font-size: 18px;  
      font-weight: bold;  
      color: #0f172a;  
      background: linear-gradient(135deg, #fbbf24, #f59e0b);  
      border: none;  
      border-radius: 16px;  
      cursor: pointer;  
      box-shadow: 0 6px 20px rgba(245, 158, 11, 0.4);  
      transition: transform 0.1s;  
    }  
    .spin-btn:active { transform: scale(0.97); }  
    .spin-btn:disabled { opacity: 0.5; cursor: not-allowed; }  
    .modal {  
      display: none;  
      position: fixed;  
      inset: 0;  
      background: rgba(0,0,0,0.8);  
      align-items: center;  
      justify-content: center;  
      z-index: 20;  
      padding: 20px;  
    }  
    .modal-box {  
      background: #1e293b;  
      padding: 25px;  
      border-radius: 20px;  
      text-align: center;  
      max-width: 300px;  
      width: 100%;  
      border: 2px solid #fbbf24;  
    }  
    .modal-gift { font-size: 60px; margin: 10px 0; }  
    .modal-btn {  
      margin-top: 15px;  
      padding: 12px 24px;  
      background: #fbbf24;  
      color: #0f172a;  
      border: none;  
      border-radius: 12px;  
      font-weight: bold;  
      font-size: 16px;  
      width: 100%;  
    }  
  </style>  
</head>  
<body>  
  
  <div class="header">  
    <div>🎰 Star Roulette</div>  
    <div class="balance">⭐️ <span id="stars">100</span></div>  
  </div>  
  
  <div class="wheel-container">  
    <div class="pointer"></div>  
    <canvas id="wheel" width="400" height="400"></canvas>  
    <div class="center-dot">⭐️</div>  
  </div>  
  
  <button class="spin-btn" id="spinBtn" onclick="spinWheel()">AYLANTIRISH (15 ⭐️)</button>  
  
  <div class="modal" id="winModal">  
    <div class="modal-box">  
      <h3>Tabriklaymiz!</h3>  
      <div class="modal-gift" id="winIcon">🧸</div>  
      <p id="winText">Siz Ayiqcha yutdingiz!</p>  
      <button class="modal-btn" onclick="closeModal()">Qabul qilish</button>  
    </div>  
  </div>  
  
  <script>  
    const tg = window.Telegram.WebApp;  
    tg.expand();  
  
    let stars = 100;  
    const cost = 15;  
    let currentDeg = 0;  
    let isSpinning = false;  
  
    const prizes = [  
      { label: "🧸 15⭐", name: "Ayiqcha (15 ⭐)", icon: "🧸", color: "#3b82f6" },  
      { label: "💝 15⭐", name: "Yurakcha (15 ⭐)", icon: "💝", color: "#ec4899" },  
      { label: "🌹 25⭐", name: "Atirgul (25 ⭐)", icon: "🌹", color: "#ef4444" },  
      { label: "🎁 25⭐", name: "Sovg'a (25 ⭐)", icon: "🎁", color: "#8b5cf6" },  
      { label: "🍾 50⭐", name: "Shampan (50 ⭐)", icon: "🍾", color: "#10b981" },  
      { label: "💎 100⭐", name: "Olmos (100 ⭐)", icon: "💎", color: "#f59e0b" }  
    ];  
  
    const canvas = document.getElementById("wheel");  
    const ctx = canvas.getContext("2d");  
    const arc = (2 * Math.PI) / prizes.length;  
  
    function drawWheel() {  
      prizes.forEach((prize, i) => {  
        const angle = i * arc;  
        ctx.beginPath();  
        ctx.fillStyle = prize.color;  
        ctx.moveTo(200, 200);  
        ctx.arc(200, 200, 200, angle, angle + arc);  
        ctx.fill();  
  
        ctx.save();  
        ctx.translate(200, 200);  
        ctx.rotate(angle + arc / 2);  
        ctx.textAlign = "right";  
        ctx.fillStyle = "#fff";  
        ctx.font = "bold 22px sans-serif";  
        ctx.fillText(prize.label, 175, 8);  
        ctx.restore();  
      });  
    }  
  
    drawWheel();  
  
    function spinWheel() {  
      if (isSpinning) return;  
      if (stars < cost) {  
        alert("Yulduzchalar yetarli emas!");  
        return;  
      }  
  
      isSpinning = true;  
      stars -= cost;  
      document.getElementById("stars").innerText = stars;  
      document.getElementById("spinBtn").disabled = true;  
  
      if (tg.HapticFeedback) tg.HapticFeedback.impactOccurred("medium");  
  
      const randomExtra = Math.floor(Math.random() * 360);  
      const totalRotate = 1800 + randomExtra;  
      currentDeg += totalRotate;  
  
      canvas.style.transform = `rotate(${currentDeg}deg)`;  
  
      setTimeout(() => {  
        const normalizedDeg = (360 - (currentDeg % 360) + 270) % 360;  
        const sliceDeg = 360 / prizes.length;  
        const winIndex = Math.floor(normalizedDeg / sliceDeg);  
        const winner = prizes[winIndex];  
  
        if (tg.HapticFeedback) tg.HapticFeedback.notificationOccurred("success");  
  
        document.getElementById("winIcon").innerText = winner.icon;  
        document.getElementById("winText").innerText = `Siz ${winner.name} yutdingiz!`;  
        document.getElementById("winModal").style.display = "flex";  
  
        isSpinning = false;  
        document.getElementById("spinBtn").disabled = false;  
      }, 4100);  
    }  
  
    function closeModal() {  
      document.getElementById("winModal").style.display = "none";  
    }  
  </script>  
</body>  
</html>  
