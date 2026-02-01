#   
<!DOCTYPE html>  
<html lang="en">  
<head>  
  <meta charset="UTF-8">  
  <title>Harshita 💖 My Valentine</title>  
  <style>  
    body {  
      margin: 0;  
      height: 100vh;  
      background: linear-gradient(135deg, #ff758c, #ff7eb3);  
      font-family: 'Segoe UI', sans-serif;  
      display: flex;  
      justify-content: center;  
      align-items: center;  
      color: white;  
      text-align: center;  
      overflow: hidden;  
    }  
  
    .card {  
      background: rgba(255,255,255,0.18);  
      backdrop-filter: blur(12px);  
      padding: 30px;  
      border-radius: 25px;  
      max-width: 350px;  
      box-shadow: 0 20px 40px rgba(0,0,0,0.3);  
      z-index: 2;  
    }  
  
    img {  
      width: 100%;  
      border-radius: 20px;  
      margin-bottom: 20px;  
    }  
  
    h1 {  
      font-size: 2em;  
      margin-bottom: 10px;  
    }  
  
    p {  
      font-size: 1.1em;  
      margin-bottom: 20px;  
    }  
  
    button {  
      padding: 12px 30px;  
      font-size: 18px;  
      border: none;  
      border-radius: 30px;  
      cursor: pointer;  
      margin: 10px;  
    }  
  
    #yes {  
      background: #ff2e63;  
      color: white;  
    }  
  
    #no {  
      background: white;  
      color: #ff2e63;  
      position: relative;  
    }  
  
    /* 💕 Falling hearts */  
    .heart {  
      position: fixed;  
      top: -10px;  
      font-size: 20px;  
      animation: fall linear infinite;  
      opacity: 0.8;  
      z-index: 1;  
    }  
  
    @keyframes fall {  
      to {  
        transform: translateY(110vh);  
      }  
    }  
  </style>  
</head>  
<body>  
  
<div class="card">  
  <img src="harshita.jpg" alt="Us 💕">  
  
  <h1>Harshita 💖</h1>  
  <p>Every moment with you feels special.<br>  
     So I have just one question…</p>  
  
  <h1>Will you be my Valentine? 💘</h1>  
  
  <button id="yes" onclick="yesClick()">Yes 💕</button>  
  <button id="no" onmouseover="moveNo()">No 🙈</button>  
</div>  
  
<!-- 🎵 Romantic Music -->  
<audio autoplay loop>  
  <source src="https://www.bensound.com/bensound-music/bensound-romantic.mp3" type="audio/mpeg">  
</audio>  
  
<script>  
  function moveNo() {  
    const btn = document.getElementById('no');  
    btn.style.left = Math.random() * 200 - 100 + "px";  
    btn.style.top = Math.random() * 200 - 100 + "px";  
  }  
  
  function yesClick() {  
    document.body.innerHTML = `  
      <h1 style="color:white;">Yayyy 💖💖💖</h1>  
      <p style="font-size:1.5em;">You just made my heart very happy 😍</p>  
    `;  
  }  
  
  // 💕 Falling hearts generator  
  setInterval(() => {  
    const heart = document.createElement("div");  
    heart.className = "heart";  
    heart.innerHTML = "❤️";  
    heart.style.left = Math.random() * 100 + "vw";  
    heart.style.animationDuration = (3 + Math.random() * 3) + "s";  
    heart.style.fontSize = (16 + Math.random() * 20) + "px";  
    document.body.appendChild(heart);  
  
    setTimeout(() => {  
      heart.remove();  
    }, 6000);  
  }, 300);  
</script>  
  
</body>  
</html>  
