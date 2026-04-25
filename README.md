<!DOCTYPE html>
<html lang="tr">
<head>
    <meta charset="UTF-8">
    <title>JS Drift Yarışı</title>
    <style>
        body {
            margin: 0;
            background: #222;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            height: 100vh;
            color: white;
            font-family: sans-serif;
            overflow: hidden;
        }
        canvas {
            background: #333;
            border: 5px solid #555;
            border-radius: 10px;
            box-shadow: 0 0 20px rgba(0,0,0,0.5);
        }
        .ui { margin-top: 10px; text-align: center; }
        kbd { background: #555; padding: 2px 5px; border-radius: 3px; }
    </style>
</head>
<body>

<div class="ui">
    <h2>2D Araba Sürüş Simülatörü</h2>
    <p>Hareket: <kbd>W</kbd> <kbd>A</kbd> <kbd>S</kbd> <kbd>D</kbd> | Hız: <span id="speedDisplay">0</span> km/h</p>
</div>

<canvas id="gameCanvas"></canvas>

<script>
    const canvas = document.getElementById('gameCanvas');
    const ctx = canvas.getContext('2d');
    const speedDisplay = document.getElementById('speedDisplay');

    canvas.width = 800;
    canvas.height = 600;

    // Araba Nesnesi
    const car = {
        x: canvas.width / 2,
        y: canvas.height / 2,
        width: 40,
        height: 20,
        angle: 0,
        speed: 0,
        acceleration: 0.2,
        friction: 0.98,
        maxSpeed: 7,
        turnSpeed: 0.05,
        color: "#ff3333"
    };

    const keys = {};

    window.addEventListener('keydown', e => keys[e.key.toLowerCase()] = true);
    window.addEventListener('keyup', e => keys[e.key.toLowerCase()] = false);

    function update() {
        // İleri - Geri Hareket
        if (keys['w']) {
            if (car.speed < car.maxSpeed) car.speed += car.acceleration;
        }
        if (keys['s']) {
            if (car.speed > -car.maxSpeed / 2) car.speed -= car.acceleration;
        }

        // Sürtünme (Yavaşlama)
        if (!keys['w'] && !keys['s']) {
            car.speed *= car.friction;
            if (Math.abs(car.speed) < 0.1) car.speed = 0;
        }

        // Dönüş Mantığı (Araba hareket ediyorsa dönebilir)
        if (Math.abs(car.speed) > 0.1) {
            const reverse = car.speed < 0 ? -1 : 1;
            if (keys['a']) car.angle -= car.turnSpeed * (car.speed / 4) * reverse;
            if (keys['d']) car.angle += car.turnSpeed * (car.speed / 4) * reverse;
        }

        // Pozisyon Güncelleme (Trigonometri)
        car.x += Math.cos(car.angle) * car.speed;
        car.y += Math.sin(car.angle) * car.speed;

        // Ekran Sınırları (Kenardan çıkınca diğer taraftan girer)
        if (car.x > canvas.width) car.x = 0;
        if (car.x < 0) car.x = canvas.width;
        if (car.y > canvas.height) car.y = 0;
        if (car.y < 0) car.y = canvas.height;

        speedDisplay.innerText = Math.round(Math.abs(car.speed) * 20);
    }

    function draw() {
        ctx.clearRect(0, 0, canvas.width, canvas.height);

        // Arka plan çizgileri (Hareket hissi için)
        ctx.strokeStyle = "#444";
        for(let i=0; i<canvas.width; i+=50) {
            ctx.beginPath(); ctx.moveTo(i, 0); ctx.lineTo(i, canvas.height); ctx.stroke();
        }
        for(let i=0; i<canvas.height; i+=50) {
            ctx.beginPath(); ctx.moveTo(0, i); ctx.lineTo(canvas.width, i); ctx.stroke();
        }

        // Arabayı Çiz
        ctx.save();
        ctx.translate(car.x, car.y);
        ctx.rotate(car.angle);

        // Araba Gövdesi
        ctx.fillStyle = car.color;
        ctx.fillRect(-car.width/2, -car.height/2, car.width, car.height);

        // Camlar
        ctx.fillStyle = "#333";
        ctx.fillRect(car.width/6, -car.height/2 + 2, car.width/4, car.height - 4);

        // Farlar
        ctx.fillStyle = "yellow";
        ctx.fillRect(car.width/2 - 5, -car.height/2, 5, 5);
        ctx.fillRect(car.width/2 - 5, car.height/2 - 5, 5, 5);

        ctx.restore();
    }

    function gameLoop() {
        update();
        draw();
        requestAnimationFrame(gameLoop);
    }

    gameLoop();
</script>

</body>
</html>
