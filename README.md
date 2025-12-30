# 2026
2026_special
2026_Special/
│── index.html
│── style.css
│── script.js
│── images/
│     ├── <img width="1200" height="1600" alt="image" src="https://github.com/user-attachments/assets/518ebbd5-4d2f-4da5-a14b-ed1cdaa7cdc3" />

│     ├──<img width="1200" height="1600" alt="image" src="https://github.com/user-attachments/assets/a0356282-7ed4-4492-b0ab-8a383d4bd125" />

│     ├── <img width="1200" height="1600" alt="image" src="https://github.com/user-attachments/assets/4df2fa82-8765-44b1-9f75-09d67316cc4e" />

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Welcome 2026 ❤️</title>
<link rel="stylesheet" href="style.css">
</head>

<body>

<div class="screen">
  <h1>✨ Welcome 2026 ✨</h1>
  <p id="emotion">This year begins with you ❤️</p>

  <img id="photo" src="images/1.jpg">

  <div class="btns">
    <button onclick="playVoice()">🎧 Hear Me</button>
    <button onclick="nextMemory()">📸 Memories</button>
  </div>
</div>

<audio id="voice" src="audio/voice.mp3"></audio>
<audio autoplay loop src="audio/bg.mp3"></audio>

<script src="https://cdn.jsdelivr.net/npm/canvas-confetti@1.6.0/dist/confetti.browser.min.js"></script>
<script src="script.js"></script>

</body>
</html>
body {
  margin: 0;
  height: 100vh;
  background: linear-gradient(135deg, #ff758c, #ff7eb3);
  font-family: 'Segoe UI', sans-serif;
  display: flex;
  align-items: center;
  justify-content: center;
  color: white;
}

.screen {
  width: 90%;
  text-align: center;
}

h1 {
  font-size: 2rem;
}

#emotion {
  font-size: 1.1rem;
  margin: 15px 0;
}

#photo {
  width: 100%;
  max-width: 330px;
  border-radius: 25px;
  box-shadow: 0 15px 30px rgba(0,0,0,0.3);
  transition: transform 0.4s;
}

#photo:active {
  transform: scale(0.95);
}

.btns {
  margin-top: 20px;
}

button {
  width: 45%;
  padding: 12px;
  margin: 5px;
  border: none;
  border-radius: 25px;
  font-size: 1rem;
  background: white;
  color: #ff4d6d;
}
let photos = [
<img width="1200" height="1600" alt="image" src="https://github.com/user-attachments/assets/b3db84d9-72e2-438d-ad38-797df20f5e8d" />
<img width="1200" height="1600" alt="image" src="https://github.com/user-attachments/assets/389f2585-3e9b-4c15-99b1-d616ca73f0fc" />
<img width="1200" height="1600" alt="image" src="https://github.com/user-attachments/assets/14d10a99-e2a4-4700-a3ff-7f83922df5cd" />

];

let emotions = [
  "You made my past beautiful ❤️",
  "Thank you for being my constant 🌟",
  "2026 feels warmer with you 🤍",
  "Some people become family by heart 💫",
  "No matter what, I’m always here 🫂"
];

let i = 0;

function nextMemory() {
  i = (i + 1) % photos.length;
  document.getElementById("photo").src = photos[i];
}

function playVoice() {
  document.getElementById("voice").play();
}

setInterval(() => {
  document.getElementById("emotion").innerText =
    emotions[Math.floor(Math.random() * emotions.length)];
}, 4000);

setTimeout(() => {
  confetti({
    particleCount: 200,
    spread: 80
  });
}, 2000);
