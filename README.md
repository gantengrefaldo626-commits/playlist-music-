<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Playlist Musik</title>

  <style>
    /* --- Style untuk Splash Screen --- */
    #splash-screen {
      position: fixed;
      top: 0;
      left: 0;
      width: 100%;
      height: 100vh;
      background: #121212;
      display: flex;
      flex-direction: column;
      justify-content: center;
      align-items: center;
      z-index: 9999;
      transition: opacity 0.5s ease, visibility 0.5s;
    }

    .loader {
      border: 5px solid #1e1e1e;
      border-top: 5px solid #1db954;
      border-radius: 50%;
      width: 50px;
      height: 50px;
      animation: spin 1s linear infinite;
      margin-bottom: 20px;
    }

    @keyframes spin {
      0% { transform: rotate(0deg); }
      100% { transform: rotate(360deg); }
    }

    .fade-out {
      opacity: 0;
      visibility: hidden;
    }

    /* --- Style Asli Kamu --- */
    body {
      margin: 0;
      font-family: Arial;
      background: #121212;
      color: white;
    }

    h1 {
      text-align: center;
      padding: 15px;
      background: #1db954;
      margin: 0;
      position: sticky;
      top: 0;
      z-index: 100;
    }

    .playlist {
      padding: 10px;
    }

    .card {
      background: #1e1e1e;
      margin-bottom: 15px;
      padding: 10px;
      border-radius: 10px;
    }

    iframe {
      width: 100%;
      height: 220px;
      border-radius: 10px;
      border: none;
    }
  </style>
</head>

<body>

<div id="splash-screen">
  <div class="loader"></div>
  <h2 style="color: #1db954;">Memuat Musik...</h2>
</div>

<h1>🎧 Playlist Musik Favorit</h1>

<div class="playlist">
  <div class="card">
    <h3>Lagu 1</h3>
    <iframe src="https://www.youtube.com/embed/NAo38Q9c4xA?rel=0" allowfullscreen></iframe>
  </div>

  <div class="card">
    <h3>Lagu 2</h3>
    <iframe src="https://www.youtube.com/embed/R1Pmcy74Kfs?rel=0" allowfullscreen></iframe>
  </div>

  <div class="card">
    <h3>Lagu 3</h3>
    <iframe src="https://www.youtube.com/embed/J-dv_DcDD_A?rel=0" allowfullscreen></iframe>
  </div>

  <div class="card">
    <h3>Lagu 4</h3>
    <iframe src="https://www.youtube.com/embed/tQ0yjYUFKAE?rel=0" allowfullscreen></iframe>
  </div>

  <div class="card">
    <h3>Lagu 5</h3>
    <iframe src="https://www.youtube.com/embed/pE49WK-oNjU?rel=0" allowfullscreen></iframe>
  </div>

  <div class="card">
    <h3>Lagu 6</h3>
    <iframe src="https://www.youtube.com/embed/tcYodQoapMg?rel=0" allowfullscreen></iframe>
  </div>

  <div class="card">
    <h3>Lagu 7</h3>
    <iframe src="https://www.youtube.com/embed/ffxKSjUwKdU?rel=0" allowfullscreen></iframe>
  </div>

  <div class="card">
    <h3>Lagu 8</h3>
    <iframe src="https://www.youtube.com/embed/Ph54wQG8ynk?rel=0" allowfullscreen></iframe>
  </div>

  <div class="card">
    <h3>Lagu 9</h3>
    <iframe src="https://www.youtube.com/embed/KEG7b851Ric?rel=0" allowfullscreen></iframe>
  </div>

  <div class="card">
    <h3>Lagu 10</h3>
    <iframe src="https://www.youtube.com/embed/fk4BbF7B29w?rel=0" allowfullscreen></iframe>
  </div>
</div>

<script>
  // Menghilangkan splash screen setelah 2.5 detik
  window.addEventListener('load', function() {
    const splash = document.getElementById('splash-screen');
    setTimeout(() => {
      splash.classList.add('fade-out');
    }, 2500); // 2500ms = 2.5 detik
  });
</script>

</body>
</html>
