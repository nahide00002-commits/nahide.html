<!DOCTYPE html>
<html lang="tr">
<head>
    <meta charset="UTF-8">
    <title>Elma Toplama Oyunu</title>
    <style>
        body {
            margin: 0;
            background: #87CEEB; /* Gökyüzü rengi */
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            height: 100vh;
            font-family: 'Arial', sans-serif;
            overflow: hidden;
        }
        canvas {
            background: linear-gradient(to bottom, #87CEEB 0%, #87CEEB 70%, #228B22 70%, #228B22 100%);
            border: 4px solid #fff;
            border-radius: 10px;
            cursor: crosshair;
            box-shadow: 0 10px 30px rgba(0,0,0,0.3);
        }
        .stats {
            position: absolute;
            top: 20px;
            display: flex;
            gap: 50px;
            font-size: 24px;
            font-weight: bold;
            color: #fff;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.5);
        }
    </style>
</head>
<body>

<div class="stats">
    <div>Puan: <span id="score">0</span></div>
    <div>Can: <span id="lives">3</span></div>
</div>

<canvas id="gameCanvas"></canvas>

<script>
    const canvas = document.getElementById('gameCanvas');
    const ctx = canvas.getContext('2d');
    const scoreEl = document.getElementById('score');
    const livesEl = document.getElementById('lives');

    canvas.width = 800;
    canvas.height = 600;

    let score = 0;
    let lives = 3;
    let apples = [];
    let gameActive = true;

    class Apple {
        constructor() {
            this.radius = 20;
            this.x = Math.random() * (canvas.width - this.radius * 2) + this.radius;
            this.y = 150; // Ağaç dalları seviyesinden başlar
            this.speed = Math.random() * 2 + 2;
            this.color = Math.random() > 0.2 ? '#ff0000' : '#ffff00'; // %80 kırmızı, %20 sarı elma
        }

        draw() {
            // Elma Gövdesi
            ctx.beginPath();
            ctx.arc(this.x, this.y, this.radius, 0, Math.PI * 2);
            ctx.fillStyle = this.color;
            ctx.fill();
            ctx.closePath();

            // Sapı
            ctx.beginPath();
            ctx.rect(this.x - 2, this.y - this.radius - 5, 4, 8);
            ctx.fillStyle = '#5d4037';
            ctx.fill();
            ctx.closePath();
        }

        update() {
            this.y += this.speed;
        }
    }

    // Tıklama Kontrolü
    canvas.
