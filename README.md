<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>My Valentine ❤️</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      font-family: 'Poppins', sans-serif;
    }

    body {
      height: 100vh;
      background: linear-gradient(135deg, #ff4e8a, #ff758c);
      display: flex;
      justify-content: center;
      align-items: center;
      overflow: hidden;
      color: white;
      text-align: center;
    }

    .card {
      background: rgba(255, 255, 255, 0.15);
      padding: 35px;
      border-radius: 20px;
      backdrop-filter: blur(10px);
      box-shadow: 0 10px 30px rgba(0,0,0,0.3);
      z-index: 2;
      max-width: 380px;
    }

    h1 {
      font-size: 2rem;
      margin-bottom: 12px;
    }

    p {
      font-size: 1.05rem;
      margin-bottom: 18px;
    }

    button {
      background: #fff;
      color: #ff4e8a;
      border: none;
      padding: 12px 22px;
      border-radius: 30px;
      font-size: 1rem;
      cursor: pointer;
      margin: 6px;
      transition: 0.3s;
    }

    button:hover {
      transform: scale(1.1);
      background: #ffe6ee;
    }

    #proposal, #loveMessage {
      display: none;
    }

    /* Floating hearts */
    .heart {
      position: absolute;
      bottom: -20px;
      font-size: 20px;
      animation: floatUp 6s linear infinite;
      opacity: 0.8;
    }

    @keyframes floatUp {
      0% {
        transform: translateY(0) scale(1);
        opacity: 1;
      }
      100% {
        transform: translateY(-110vh) scale(1.5);
        opacity: 0;
      }
    }
  </style>
</head>
<body>

  <!-- Background Music -->
  <audio id="bgMusic" loop>
    <source src="https://www.soundhelix.com/examples/mp3/SoundHelix-Song-1.mp3" type="audio/mpeg">
  </audio>

  <div class="card" id="card">
    <h1>Hey ❤️</h1>
    <p>You make my world brighter every single day.</p>
    <button onclick="startLove()">Click Here 💕</button>

    <div id="proposal">
      <h1>Will you be my Valentine? 💍❤️</h1>
      <button onclick="sayYes()">Yes 😍</button>
      <button onclick="sayNo()">No 🙈</button>
    </div>

    <div id="loveMessage">
      <h1>❤️ My Love ❤️</h1>
      <p>
        <!-- ✏️ CUSTOM LOVE MESSAGE (EDIT THIS) -->
        From the moment you entered my life, everything felt warmer and happier.  
        Your smile is my favorite sight, and your presence makes every day special.  
        I promise to care, respect, and stand by you always.  
        This is just the beginning of our beautiful journey together 💕
      </p>
    </div>
  </div>

  <script>
    const music = document.getElementById("bgMusic");

    function startLove() {
      music.play();
      document.getElementById("proposal").style.display = "block";
    }

    function sayYes() {
      document.getElementById("proposal").style.display = "none";
      document.getElementById("loveMessage").style.display = "block";
    }

    function sayNo() {
      alert("It’s okay 😊 My feelings remain the same ❤️");
    }

    function createHeart() {
      const heart = document.createElement("div");
      heart.classList.add("heart");
      heart.innerHTML = "❤️";
      heart.style.left = Math.random() * 100 + "vw";
      heart.style.animationDuration = (Math.random() * 3 + 3) + "s";

      document.body.appendChild(heart);

      setTimeout(() => {
        heart.remove();
      }, 6000);
    }

    setInterval(createHeart, 300);
  </script>

</body>
</html>
