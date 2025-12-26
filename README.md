# Pong
Um jogo divertido e legal de se competi com seus amigos...
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <title>Pong</title>
  <style>
    canvas {
      background: black;
      display: block;
      margin: auto;
    }
  </style>
</head>
<body>

<canvas id="game" width="600" height="400"></canvas>

<script>
  const canvas = document.getElementById("game");
  const ctx = canvas.getContext("2d");

  // Bola
  let ballX = 300, ballY = 200;
  let ballSpeedX = 4, ballSpeedY = 4;

  // Jogadores
  let playerY = 150;
  let aiY = 150;

  function draw() {
    ctx.clearRect(0, 0, canvas.width, canvas.height);

    // Bola
    ctx.fillStyle = "white";
    ctx.beginPath();
    ctx.arc(ballX, ballY, 8, 0, Math.PI * 2);
    ctx.fill();

    // Jogador
    ctx.fillRect(10, playerY, 10, 100);

    // IA
    ctx.fillRect(580, aiY, 10, 100);
  }

  function update() {
    ballX += ballSpeedX;
    ballY += ballSpeedY;

    // Colisão com parede
    if (ballY < 0 || ballY > canvas.height) {
      ballSpeedY *= -1;
    }

    // Colisão com jogador
    if (ballX < 20 && ballY > playerY && ballY < playerY + 100) {
      ballSpeedX *= -1;
    }

    // Colisão com IA
    if (ballX > 570 && ballY > aiY && ballY < aiY + 100) {
      ballSpeedX *= -1;
    }

    // IA segue a bola
    aiY += (ballY - (aiY + 50)) * 0.05;
  }

  document.addEventListener("mousemove", e => {
    playerY = e.clientY - 50;
  });

  function loop() {
    update();
    draw();
    requestAnimationFrame(loop);
  }

  loop();
</script>

</body>
</html>
