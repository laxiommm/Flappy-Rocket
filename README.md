<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Flappy Rocket - AI Generated</title>
    <style>
        body { margin: 0; overflow: hidden; background: #050505; font-family: 'Courier New', Courier, monospace; }
        canvas { display: block; margin: 0 auto; background: linear-gradient(to bottom, #000022 0%, #000044 100%); }
        #ui { position: absolute; top: 20px; left: 20px; color: #00ffcc; font-size: 24px; pointer-events: none; }
    </style>
</head>
<body>
    <div id="ui">Score: 0</div>
    <canvas id="gameCanvas"></canvas>

    <script>
        const canvas = document.getElementById('gameCanvas');
        const ctx = canvas.getContext('2d');
        const scoreElement = document.getElementById('ui');

        // Game Constants
        canvas.width = 400;
        canvas.height = 600;
        const GRAVITY = 0.25;
        const JUMP = -4.5;
        const PIPE_SPEED = 2.5;
        const PIPE_SPAWN_RATE = 1500; // ms

        // Game State
        let rocket = { x: 50, y: 300, velocity: 0, width: 30, height: 20 };
        let pipes = [];
        let score = 0;
        let gameActive = true;

        // Controls
        window.addEventListener('keydown', () => { if(gameActive) rocket.velocity = JUMP; else resetGame(); });
        window.addEventListener('touchstart', () => { if(gameActive) rocket.velocity = JUMP; else resetGame(); });

        function createPipe() {
            const gap = 150;
            const minPipeHeight = 50;
            const randomY = Math.random() * (canvas.height - gap - (minPipeHeight * 2)) + minPipeHeight;
            pipes.push({ x: canvas.width, y: randomY, gap: gap, width: 50, passed: false });
        }

        function resetGame() {
            rocket = { x: 50, y: 300, velocity: 0, width: 30, height: 20 };
            pipes = [];
            score = 0;
            gameActive = true;
            scoreElement.innerText = "Score: 0";
            requestAnimationFrame(update);
        }

        function update() {
            if (!gameActive) return;

            // Rocket Physics
            rocket.velocity += GRAVITY;
            rocket.y += rocket.velocity;

            // Pipe Logic
            if (pipes.length === 0 || canvas.width - pipes[pipes.length - 1].x >= 200) {
                createPipe();
            }

            pipes.forEach((pipe, index) => {
                pipe.x -= PIPE_SPEED;

                // Collision Detection
                if (
                    rocket.x < pipe.x + pipe.width &&
                    rocket.x + rocket.width > pipe.x &&
                    (rocket.y < pipe.y || rocket.y + rocket.height > pipe.y + pipe.gap)
                ) {
                    gameOver();
                }

                // Score Tracking
                if (!pipe.passed && rocket.x > pipe.x + pipe.width) {
                    score++;
                    pipe.passed = true;
                    scoreElement.innerText = `Score: ${score}`;
                }

                // Remove off-screen pipes
                if (pipe.x + pipe.width < 0) pipes.splice(index, 1);
            });

            // Screen Bounds
            if (rocket.y > canvas.height || rocket.y < 0) gameOver();

            draw();
            requestAnimationFrame(update);
        }

        function draw() {
            ctx.clearRect(0, 0, canvas.width, canvas.height);

            // Draw Rocket (Simple Triangle for Rocket Shape)
            ctx.fillStyle = "#00ffcc";
            ctx.beginPath();
            ctx.moveTo(rocket.x, rocket.y);
            ctx.lineTo(rocket.x + rocket.width, rocket.y + rocket.height / 2);
            ctx.lineTo(rocket.x, rocket.y + rocket.height);
            ctx.fill();

            // Draw Pipes (Asteroids/Space Barriers)
            ctx.fillStyle = "#555555";
            pipes.forEach(pipe => {
                ctx.fillRect(pipe.x, 0, pipe.width, pipe.y); // Top
                ctx.fillRect(pipe.x, pipe.y + pipe.gap, pipe.width, canvas.height); // Bottom
            });
        }

        function gameOver() {
            gameActive = false;
            ctx.fillStyle = "rgba(0,0,0,0.5)";
            ctx.fillRect(0, 0, canvas.width, canvas.height);
            ctx.fillStyle = "white";
            ctx.font = "30px Courier New";
            ctx.textAlign = "center";
            ctx.fillText("CRASHED!", canvas.width/2, canvas.height/2);
            ctx.font = "15px Courier New";
            ctx.fillText("Press Any Key to Restart", canvas.width/2, canvas.height/2 + 40);
        }

        createPipe();
        update();
    </script>
</body>
</html>
