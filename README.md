# Create an index.html file for a Mario 2D Platformer Web Game
mario_html_content = """<!DOCTYPE html>
<html lang="ko">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>슈퍼 마리오 미니 게임</title>
    <style>
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Pretendard', -apple-system, BlinkMacSystemFont, system-ui, Roboto, sans-serif;
        }

        body {
            background-color: #1a1a1a;
            color: #fff;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            padding: 20px;
        }

        .game-title {
            font-size: 28px;
            font-weight: 800;
            color: #ff4b4b;
            text-shadow: 2px 2px 0px #fff;
            margin-bottom: 15px;
        }

        .canvas-container {
            position: relative;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.5);
            border-radius: 12px;
            overflow: hidden;
            border: 4px solid #fff;
        }

        canvas {
            display: block;
            background: #6b8cff;
        }

        .controls-info {
            margin-top: 15px;
            background: #2a2a2a;
            padding: 12px 20px;
            border-radius: 8px;
            font-size: 14px;
            color: #ccc;
            text-align: center;
        }

        .key {
            background: #444;
            color: #fff;
            padding: 2px 8px;
            border-radius: 4px;
            font-weight: bold;
        }
    </style>
</head>
<body>

<div class="game-title">🍄 슈퍼 마리오 미니 런 🍄</div>

<div class="canvas-container">
    <canvas id="gameCanvas" width="600" height="350"></canvas>
</div>

<div class="controls-info">
    조작법: <span class="key">←</span> <span class="key">→</span> 이동 | <span class="key">Space</span> 또는 <span class="key">↑</span> 점프
</div>

<script>
    const canvas = document.getElementById('gameCanvas');
    const ctx = canvas.getContext('2d');

    // 게임 상태 변수
    let score = 0;
    let gameOver = false;
    let gameWon = false;

    // 키 입력 상태
    const keys = {
        left: false,
        right: false,
        jump: false
    };

    // 마리오 (플레이어)
    const mario = {
        x: 50,
        y: 200,
        width: 24,
        height: 32,
        vx: 0,
        vy: 0,
        speed: 4,
        jumpPower: -10,
        gravity: 0.5,
        grounded: false
    };

    // 바닥/플랫폼
    const platforms = [
        { x: 0, y: 300, width: 250, height: 50 },
        { x: 300, y: 300, width: 350, height: 50 },
        { x: 150, y: 220, width: 80, height: 20 },
        { x: 380, y: 180, width: 80, height: 20 }
    ];

    // 코인
    const coins = [
        { x: 180, y: 180, radius: 8, collected: false },
        { x: 210, y: 180, radius: 8, collected: false },
        { x: 400, y: 140, radius: 8, collected: false },
        { x: 430, y: 140, radius: 8, collected: false }
    ];

    // 굼바 (적)
    const goomba = {
        x: 400,
        y: 276,
        width: 24,
        height: 24,
        vx: -1.5,
        alive: true
    };

    // 깃발 (도착점)
    const flag = {
        x: 580,
        y: 180,
        width: 8,
        height: 120
    };

    // 이벤트 리스너
    window.addEventListener('keydown', (e) => {
        if (e.key === 'ArrowLeft' || e.key === 'a') keys.left = true;
        if (e.key === 'ArrowRight' || e.key === 'd') keys.right = true;
        if (e.key === 'ArrowUp' || e.key === 'w' || e.key === ' ') {
            if (mario.grounded) {
                mario.vy = mario.jumpPower;
                mario.grounded = false;
            }
        }
        if ((gameOver || gameWon) && e.key === 'r') {
            resetGame();
        }
    });

    window.addEventListener('keyup', (e) => {
        if (e.key === 'ArrowLeft' || e.key === 'a') keys.left = false;
        if (e.key === 'ArrowRight' || e.key === 'd') keys.right = false;
    });

    function resetGame() {
        mario.x = 50;
        mario.y = 200;
        mario.vx = 0;
        mario.vy = 0;
        mario.grounded = false;

        goomba.x = 400;
        goomba.alive = true;

        coins.forEach(c => c.collected = false);

        score = 0;
        gameOver = false;
        gameWon = false;
        update();
    }

    function update() {
        if (gameOver || gameWon) return;

        // 좌우 이동
        if (keys.left) mario.vx = -mario.speed;
        else if (keys.right) mario.vx = mario.speed;
        else mario.vx = 0;

        // 중력 적용
        mario.vy += mario.gravity;

        // 위치 업데이트
        mario.x += mario.vx;
        mario.y += mario.vy;

        // 화면 밖 낙하 체크
        if (mario.y > canvas.height) {
            gameOver = true;
        }

        // 플랫폼 충돌 검사
        mario.grounded = false;
        for (let plat of platforms) {
            if (mario.x < plat.x + plat.width &&
                mario.x + mario.width > plat.x &&
                mario.y + mario.height >= plat.y &&
                mario.y + mario.height <= plat.y + plat.height &&
                mario.vy >= 0) {
                
                mario.y = plat.y - mario.height;
                mario.vy = 0;
                mario.grounded = true;
            }
        }

        // 굼바 이동 및 충돌
        if (goomba.alive) {
            goomba.x += goomba.vx;
            if (goomba.x < 300 || goomba.x > 530) goomba.vx *= -1;

            // 마리오와 굼바 충돌 검사
            if (mario.x < goomba.x + goomba.width &&
                mario.x + mario.width > goomba.x &&
                mario.y < goomba.y + goomba.height &&
                mario.y + mario.height > goomba.y) {
                
                // 위에서 밟았을 때
                if (mario.vy > 0 && mario.y + mario.height - mario.vy <= goomba.y + 10) {
                    goomba.alive = false;
                    mario.vy = mario.jumpPower * 0.7; // 밟고 살짝 튐
                    score += 100;
                } else {
                    gameOver = true;
                }
            }
        }

        // 코인 수집
        coins.forEach(coin => {
            if (!coin.collected) {
                let dx = (mario.x + mario.width / 2) - coin.x;
                let dy = (mario.y + mario.height / 2) - coin.y;
                let dist = Math.sqrt(dx * dx + dy * dy);
                if (dist < coin.radius + 12) {
                    coin.collected = true;
                    score += 50;
                }
            }
        });

        // 깃발 도착 (승리 조건)
        if (mario.x + mario.width >= flag.x) {
            gameWon = true;
        }

        draw();
        requestAnimationFrame(update);
    }

    function draw() {
        // 배경 Clean
        ctx.fillStyle = '#6b8cff';
        ctx.fillRect(0, 0, canvas.width, canvas.height);

        // 구름 그리기
        ctx.fillStyle = '#ffffff';
        ctx.beginPath();
        ctx.arc(100, 80, 20, 0, Math.PI * 2);
        ctx.arc(120, 70, 25, 0, Math.PI * 2);
        ctx.arc(140, 80, 20, 0, Math.PI * 2);
        ctx.fill();

        // 플랫폼 그리기
        platforms.forEach(plat => {
            ctx.fillStyle = '#c84c0c'; // 붉은 벽돌 색상
            ctx.fillRect(plat.x, plat.y, plat.width, plat.height);
            ctx.strokeStyle = '#000';
            ctx.strokeRect(plat.x, plat.y, plat.width, plat.height);
        });

        // 코인 그리기
        coins.forEach(coin => {
            if (!coin.collected) {
                ctx.fillStyle = '#fcd000';
                ctx.beginPath();
                ctx.arc(coin.x, coin.y, coin.radius, 0, Math.PI * 2);
                ctx.fill();
                ctx.strokeStyle = '#b89800';
                ctx.stroke();
            }
        });

        // 깃발 그리기
        ctx.fillStyle = '#ffffff';
        ctx.fillRect(flag.x, flag.y, flag.width, flag.height);
        ctx.fillStyle = '#22c55e'; // 초록 깃발
        ctx.beginPath();
        ctx.moveTo(flag.x + flag.width, flag.y);
        ctx.lineTo(flag.x + flag.width + 30, flag.y + 15);
        ctx.lineTo(flag.x + flag.width, flag.y + 30);
        ctx.fill();

        // 굼바 그리기
        if (goomba.alive) {
            ctx.fillStyle = '#8b4513';
            ctx.fillRect(goomba.x, goomba.y, goomba.width, goomba.height);
            // 눈
            ctx.fillStyle = '#fff';
            ctx.fillRect(goomba.x + 4, goomba.y + 4, 4, 8);
            ctx.fillRect(goomba.x + 16, goomba.y + 4, 4, 8);
        }

        // 마리오 그리기
        ctx.fillStyle = '#ff0000'; // 빨간 옷
        ctx.fillRect(mario.x, mario.y, mario.width, mario.height);
        ctx.fillStyle = '#0000ff'; // 파란 멜빵
        ctx.fillRect(mario.x, mario.y + 16, mario.width, 16);

        // 점수 표시
        ctx.fillStyle = '#ffffff';
        ctx.font = 'bold 16px sans-serif';
        ctx.fillText(`SCORE: ${score}`, 20, 30);

        // Game Over / Win 문구
        if (gameOver) {
            ctx.fillStyle = 'rgba(0, 0, 0, 0.7)';
            ctx.fillRect(0, 0, canvas.width, canvas.height);
            ctx.fillStyle = '#ff4b4b';
            ctx.font = 'bold 32px sans-serif';
            ctx.textAlign = 'center';
            ctx.fillText('GAME OVER', canvas.width / 2, canvas.height / 2 - 10);
            ctx.fillStyle = '#ffffff';
            ctx.font = '16px sans-serif';
            ctx.fillText('R 키를 눌러 다시 시작하세요', canvas.width / 2, canvas.height / 2 + 25);
            ctx.textAlign = 'left';
        } else if (gameWon) {
            ctx.fillStyle = 'rgba(0, 0, 0, 0.7)';
            ctx.fillRect(0, 0, canvas.width, canvas.height);
            ctx.fillStyle = '#22c55e';
            ctx.font = 'bold 32px sans-serif';
            ctx.textAlign = 'center';
            ctx.fillText('STAGE CLEAR! 🎉', canvas.width / 2, canvas.height / 2 - 10);
            ctx.fillStyle = '#ffffff';
            ctx.font = '16px sans-serif';
            ctx.fillText(`최종 점수: ${score}점 | R 키를 눌러 다시 시작`, canvas.width / 2, canvas.height / 2 + 25);
            ctx.textAlign = 'left';
        }
    }

    // 게임 시작
    update();
</script>
</body>
</html>
"""

with open("index.html", "w", encoding="utf-8") as f:
    f.write(mario_html_content)

print("Mario index.html successfully created.")
