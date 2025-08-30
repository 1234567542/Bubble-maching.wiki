Welcome to the Bubble-maching wiki!
<!DOCTYPE html>  <html lang="en">  
<head>  
    <meta charset="UTF-8">  
    <meta name="viewport" content="width=device-width, initial-scale=1.0">  
    <title>💰 Bubble Shooter - Earn Real Money</title>  
    <style>  
        * {  
            margin: 0;  
            padding: 0;  
            box-sizing: border-box;  
        }  body {  
        font-family: 'Arial', sans-serif;  
        background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);  
        color: white;  
        overflow-x: hidden;  
    }  

    .container {  
        max-width: 1200px;  
        margin: 0 auto;  
        padding: 10px;  
    }  

    .header {  
        text-align: center;  
        padding: 20px 0;  
        background: rgba(0,0,0,0.3);  
        border-radius: 15px;  
        margin-bottom: 20px;  
    }  

    .header h1 {  
        font-size: 2.5rem;  
        margin-bottom: 10px;  
        text-shadow: 2px 2px 4px rgba(0,0,0,0.5);  
    }  

    .stats-container {  
        display: grid;  
        grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));  
        gap: 15px;  
        margin-bottom: 20px;  
    }  

    .stat-card {  
        background: rgba(255,255,255,0.1);  
        padding: 20px;  
        border-radius: 10px;  
        text-align: center;  
        backdrop-filter: blur(10px);  
        border: 1px solid rgba(255,255,255,0.2);  
    }  

    .stat-value {  
        font-size: 2rem;  
        font-weight: bold;  
        color: #4ade80;  
    }  

    .stat-label {  
        font-size: 0.9rem;  
        opacity: 0.8;  
        margin-top: 5px;  
    }  

    .game-container {  
        display: flex;  
        gap: 20px;  
        margin-bottom: 20px;  
    }  

    .game-area {  
        flex: 2;  
        background: rgba(0,0,0,0.4);  
        border-radius: 15px;  
        padding: 20px;  
        position: relative;  
    }  

    .sidebar {  
        flex: 1;  
        display: flex;  
        flex-direction: column;  
        gap: 15px;  
    }  

    .sidebar-card {  
        background: rgba(255,255,255,0.1);  
        border-radius: 10px;  
        padding: 20px;  
        backdrop-filter: blur(10px);  
        border: 1px solid rgba(255,255,255,0.2);  
    }  

    .sidebar-card h3 {  
        margin-bottom: 15px;  
        color: #4ade80;  
        font-size: 1.2rem;  
    }  

    .wallet-controls {  
        display: flex;  
        gap: 10px;  
        margin-top: 15px;  
    }  

    .btn {  
        padding: 10px 20px;  
        border: none;  
        border-radius: 8px;  
        cursor: pointer;  
        font-weight: bold;  
        transition: all 0.3s;  
        text-decoration: none;  
        display: inline-block;  
        text-align: center;  
    }  

    .btn-primary {  
        background: linear-gradient(45deg, #4ade80, #22c55e);  
        color: white;  
    }  

    .btn-primary:hover {  
        transform: translateY(-2px);  
        box-shadow: 0 5px 15px rgba(74, 222, 128, 0.4);  
    }  

    .btn-secondary {  
        background: linear-gradient(45deg, #3b82f6, #2563eb);  
        color: white;  
    }  

    .btn-secondary:hover {  
        transform: translateY(-2px);  
        box-shadow: 0 5px 15px rgba(59, 130, 246, 0.4);  
    }  

    .achievement-item {  
        display: flex;  
        justify-content: space-between;  
        align-items: center;  
        padding: 10px;  
        background: rgba(255,255,255,0.1);  
        border-radius: 8px;  
        margin-bottom: 10px;  
    }  

    .achievement-item.completed {  
        background: rgba(74, 222, 128, 0.2);  
        border-left: 4px solid #4ade80;  
    }  

    .leaderboard-item {  
        display: flex;  
        justify-content: space-between;  
        align-items: center;  
        padding: 10px;  
        background: rgba(255,255,255,0.1);  
        border-radius: 8px;  
        margin-bottom: 8px;  
    }  

    .rank {  
        width: 30px;  
        height: 30px;  
        border-radius: 50%;  
        background: linear-gradient(45deg, #fbbf24, #f59e0b);  
        display: flex;  
        align-items: center;  
        justify-content: center;  
        font-weight: bold;  
    }  

    .mobile-controls {  
        position: fixed;  
        bottom: 20px;  
        left: 50%;  
        transform: translateX(-50%);  
        display: none;  
        gap: 10px;  
        z-index: 1000;  
    }  

    .mobile-btn {  
        width: 60px;  
        height: 60px;  
        border-radius: 50%;  
        background: rgba(74, 222, 128, 0.8);  
        border: none;  
        color: white;  
        font-size: 1.5rem;  
        cursor: pointer;  
        display: flex;  
        align-items: center;  
        justify-content: center;  
        backdrop-filter: blur(10px);  
    }  

    .game-canvas {  
        width: 100%;  
        max-width: 600px;  
        height: 400px;  
        background: radial-gradient(circle at center, #1a1a2e 0%, #16213e 50%, #0f3460 100%);  
        border-radius: 10px;  
        border: 2px solid rgba(255,255,255,0.2);  
        position: relative;  
        overflow: hidden;  
        cursor: crosshair;  
    }  

    .notification {  
        position: fixed;  
        top: 20px;  
        right: 20px;  
        background: linear-gradient(45deg, #4ade80, #22c55e);  
        color: white;  
        padding: 15px 20px;  
        border-radius: 10px;  
        transform: translateX(400px);  
        transition: transform 0.3s;  
        z-index: 1000;  
        box-shadow: 0 5px 15px rgba(0,0,0,0.3);  
    }  

    .notification.show {  
        transform: translateX(0);  
    }  

    @media (max-width: 768px) {  
        .game-container {  
            flex-direction: column;  
        }  
          
        .sidebar {  
            order: -1;  
        }  

        .stats-container {  
            grid-template-columns: repeat(2, 1fr);  
        }  

        .mobile-controls {  
            display: flex;  
        }  

        .header h1 {  
            font-size: 2rem;  
        }  

        .wallet-controls {  
            flex-direction: column;  
        }  
    }  

    .loading {  
        display: flex;  
        align-items: center;  
        justify-content: center;  
        height: 400px;  
        font-size: 1.2rem;  
    }  

    .spinner {  
        width: 40px;  
        height: 40px;  
        border: 4px solid rgba(255,255,255,0.3);  
        border-top: 4px solid #4ade80;  
        border-radius: 50%;  
        animation: spin 1s linear infinite;  
        margin-right: 10px;  
    }  

    @keyframes spin {  
        0% { transform: rotate(0deg); }  
        100% { transform: rotate(360deg); }  
    }  

    .bubble {  
        position: absolute;  
        border-radius: 50%;  
        border: 2px solid rgba(255,255,255,0.3);  
        transition: all 0.3s;  
    }  

    .bubble:hover {  
        transform: scale(1.1);  
        box-shadow: 0 0 20px rgba(255,255,255,0.5);  
    }  

    .cannon {  
        position: absolute;  
        bottom: 20px;  
        left: 50%;  
        transform: translateX(-50%);  
        width: 50px;  
        height: 50px;  
        background: linear-gradient(45deg, #fbbf24, #f59e0b);  
        border-radius: 50%;  
        display: flex;  
        align-items: center;  
        justify-content: center;  
        font-size: 1.5rem;  
        box-shadow: 0 4px 15px rgba(0,0,0,0.3);  
    }  

    .aim-line {  
        position: absolute;  
        width: 2px;  
        background: rgba(255,255,255,0.5);  
        transform-origin: bottom;  
        bottom: 70px;  
        left: 50%;  
        transform: translateX(-50%);  
        pointer-events: none;  
    }  

    .game-over {  
        position: absolute;  
        top: 50%;  
        left: 50%;  
        transform: translate(-50%, -50%);  
        background: rgba(0,0,0,0.9);  
        padding: 40px;  
        border-radius: 15px;  
        text-align: center;  
        backdrop-filter: blur(10px);  
        border: 2px solid rgba(255,255,255,0.2);  
    }  

    .daily-reward {  
        background: linear-gradient(45deg, #8b5cf6, #7c3aed);  
        margin-top: 10px;  
    }  
</style>

</head>  
<body>  
    <div class="container">  
        <!-- Header -->  
        <div class="header">  
            <h1>💰 Bubble Shooter - Earn Real Money</h1>  
            <p>Pop bubbles, earn coins, withdraw to UPI!</p>  
        </div>  <!-- Stats -->  
    <div class="stats-container">  
        <div class="stat-card">  
            <div class="stat-value" id="balance">₹0.00</div>  
            <div class="stat-label">Wallet Balance</div>  
        </div>  
        <div class="stat-card">  
            <div class="stat-value" id="totalEarnings">₹0.00</div>  
            <div class="stat-label">Total Earnings</div>  
        </div>  
        <div class="stat-card">  
            <div class="stat-value" id="todayEarnings">₹0.00</div>  
            <div class="stat-label">Today's Earnings</div>  
        </div>  
        <div class="stat-card">  
            <div class="stat-value" id="streak">0</div>  
            <div class="stat-label">Day Streak</div>  
        </div>  
    </div>  

    <!-- Game Container -->  
    <div class="game-container">  
        <!-- Game Area -->  
        <div class="game-area">  
            <div id="gameContainer">  
                <div class="loading">  
                    <div class="spinner"></div>  
                    Loading Game...  
                </div>  
            </div>  
        </div>  

        <!-- Sidebar -->  
        <div class="sidebar">  
            <!-- Wallet -->  
            <div class="sidebar-card">  
                <h3>💳 Wallet</h3>  
                <p>Balance: <strong id="walletBalance">₹0.00</strong></p>  
                <p>UPI ID: <code>9753623807@ibl</code></p>  
                <div class="wallet-controls">  
                    <button class="btn btn-primary" onclick="withdrawMoney()">Withdraw</button>  
                    <button class="btn btn-secondary" onclick="showTransactions()">History</button>  
                </div>  
            </div>  

            <!-- Daily Rewards -->  
            <div class="sidebar-card">  
                <h3>🎁 Daily Rewards</h3>  
                <p>Login Streak: <strong id="loginStreak">0 days</strong></p>  
                <p>Next Reward: <strong id="nextReward">₹0.25</strong></p>  
                <button class="btn daily-reward" onclick="claimDailyReward()">Claim Daily Bonus</button>  
            </div>  

            <!-- Achievements -->  
            <div class="sidebar-card">  
                <h3>🏆 Achievements</h3>  
                <div id="achievements">  
                    <div class="achievement-item">  
                        <span>First Pop</span>  
                        <span>₹0.10</span>  
                    </div>  
                    <div class="achievement-item">  
                        <span>Combo Master</span>  
                        <span>₹0.50</span>  
                    </div>  
                    <div class="achievement-item">  
                        <span>Daily Player</span>  
                        <span>₹1.00</span>  
                    </div>  
                </div>  
            </div>  

            <!-- Leaderboard -->  
            <div class="sidebar-card">  
                <h3>🥇 Leaderboard</h3>  
                <div id="leaderboard">  
                    <div class="leaderboard-item">  
                        <div style="display: flex; align-items: center; gap: 10px;">  
                            <div class="rank">1</div>  
                            <span>Player1</span>  
                        </div>  
                        <span>₹125.00</span>  
                    </div>  
                    <div class="leaderboard-item">  
                        <div style="display: flex; align-items: center; gap: 10px;">  
                            <div class="rank">2</div>  
                            <span>Player2</span>  
                        </div>  
                        <span>₹98.50</span>  
                    </div>  
                    <div class="leaderboard-item">  
                        <div style="display: flex; align-items: center; gap: 10px;">  
                            <div class="rank">3</div>  
                            <span>You</span>  
                        </div>  
                        <span id="yourRank">₹0.00</span>  
                    </div>  
                </div>  
            </div>  
        </div>  
    </div>  

    <!-- Mobile Controls -->  
    <div class="mobile-controls">  
        <button class="mobile-btn" onclick="gameEngine.shoot()">🎯</button>  
        <button class="mobile-btn" onclick="gameEngine.aimLeft()">⬅️</button>  
        <button class="mobile-btn" onclick="gameEngine.aimRight()">➡️</button>  
    </div>  
</div>  

<!-- Notification -->  
<div class="notification" id="notification"></div>  

<script>  
    // Game Engine  
    class BubbleShooterGame {  
        constructor() {  
            this.canvas = null;  
            this.ctx = null;  
            this.gameWidth = 600;  
            this.gameHeight = 400;  
            this.bubbles = [];  
            this.currentBubble = null;  
            this.bubbleRadius = 20;  
            this.colors = ['#ff6b6b', '#4ecdc4', '#45b7d1', '#96ceb4', '#ffeaa7', '#dda0dd', '#98d8c8'];  
            this.score = 0;  
            this.gameRunning = false;  
            this.aimAngle = 0;  
            this.cannonX = 300;  
            this.cannonY = 350;  
            this.bubbleSpeed = 8;  
            this.init();  
        }  

        init() {  
            this.createCanvas();  
            this.createBubbleGrid();  
            this.createCurrentBubble();  
            this.bindEvents();  
            this.gameLoop();  
        }  

        createCanvas() {  
            const gameContainer = document.getElementById('gameContainer');  
            gameContainer.innerHTML = `  
                <div class="game-canvas" style="position: relative;">  
                    <canvas id="gameCanvas" width="600" height="400" style="width: 100%; height: 100%; max-width: 600px;"></canvas>  
                    <div class="cannon">🎯</div>  
                    <div class="aim-line" id="aimLine" style="display: none;"></div>  
                </div>  
            `;  
              
            this.canvas = document.getElementById('gameCanvas');  
            this.ctx = this.canvas.getContext('2d');  
            this.gameRunning = true;  
        }  

        createBubbleGrid() {  
            this.bubbles = [];  
            const rows = 6;  
            const cols = 12;  
              
            for (let row = 0; row < rows; row++) {  
                for (let col = 0; col < cols; col++) {  
                    if (Math.random() > 0.3) {  
                        const x = col * (this.bubbleRadius * 2) + (row % 2) * this.bubbleRadius + this.bubbleRadius;  
                        const y = row * (this.bubbleRadius * 1.8) + this.bubbleRadius;  
                          
                        if (x < this.gameWidth - this.bubbleRadius) {  
                            this.bubbles.push({  
                                x: x,  
                                y: y,  
                                color: this.colors[Math.floor(Math.random() * this.colors.length)],  
                                radius: this.bubbleRadius  
                            });  
                        }  
                    }  
                }  
            }  
        }  

        createCurrentBubble() {  
            this.currentBubble = {  
                x: this.cannonX,  
                y: this.cannonY,  
                vx: 0,  
                vy: 0,  
                color: this.colors[Math.floor(Math.random() * this.colors.length)],  
                radius: this.bubbleRadius,  
                moving: false  
            };  
        }  

        bindEvents() {  
            this.canvas.addEventListener('mousemove', (e) => {  
                if (!this.gameRunning || this.currentBubble.moving) return;  
                  
                const rect = this.canvas.getBoundingClientRect();  
                const scaleX = this.canvas.width / rect.width;  
                const scaleY = this.canvas.height / rect.height;  
                  
                const mouseX = (e.clientX - rect.left) * scaleX;  
                const mouseY = (e.clientY - rect.top) * scaleY;  
                  
                this.aimAngle = Math.atan2(mouseY - this.cannonY, mouseX - this.cannonX);  
                this.updateAimLine();  
            });  

            this.canvas.addEventListener('click', () => {  
                this.shoot();  
            });  

            // Touch events for mobile  
            this.canvas.addEventListener('touchstart', (e) => {  
                e.preventDefault();  
                const touch = e.touches[0];  
                const rect = this.canvas.getBoundingClientRect();  
                const scaleX = this.canvas.width / rect.width;  
                const scaleY = this.canvas.height / rect.height;  
                  
                const touchX = (touch.clientX - rect.left) * scaleX;  
                const touchY = (touch.clientY - rect.top) * scaleY;  
                  
                this.aimAngle = Math.atan2(touchY - this.cannonY, touchX - this.cannonX);  
                this.shoot();  
            });  
        }  

        updateAimLine() {  
            const aimLine = document.getElementById('aimLine');  
            if (aimLine && !this.currentBubble.moving) {  
                const length = 100;  
                const endX = this.cannonX + Math.cos(this.aimAngle) * length;  
                const endY = this.cannonY + Math.sin(this.aimAngle) * length;  
                  
                if (endY < this.cannonY) {  
                    aimLine.style.display = 'block';  
                    aimLine.style.height = length + 'px';  
                    aimLine.style.transform = `translateX(-50%) rotate(${this.aimAngle + Math.PI/2}rad)`;  
                } else {  
                    aimLine.style.display = 'none';  
                }  
            }  
        }  

        shoot() {  
            if (!this.gameRunning || this.currentBubble.moving) return;  
              
            // Only allow shooting upward  
            if (this.aimAngle > -Math.PI && this.aimAngle < 0) {  
                this.currentBubble.vx = Math.cos(this.aimAngle) * this.bubbleSpeed;  
                this.currentBubble.vy = Math.sin(this.aimAngle) * this.bubbleSpeed;  
                this.currentBubble.moving = true;  
                  
                document.getElementById('aimLine').style.display = 'none';  
                  
                // Play shoot sound  
                this.playSound('shoot');  
            }  
        }  

        aimLeft() {  
            this.aimAngle = Math.max(this.aimAngle - 0.1, -Math.PI + 0.1);  
            this.updateAimLine();  
        }  

        aimRight() {  
            this.aimAngle = Math.min(this.aimAngle + 0.1, -0.1);  
            this.updateAimLine();  
        }  

        update() {  
            if (!this.gameRunning) return;  

            if (this.currentBubble.moving) {  
                // Update bubble position  
                this.currentBubble.x += this.currentBubble.vx;  
                this.currentBubble.y += this.currentBubble.vy;  

                // Wall collision  
                if (this.currentBubble.x <= this.bubbleRadius || this.currentBubble.x >= this.gameWidth - this.bubbleRadius) {  
                    this.currentBubble.vx *= -1;  
                }  

                // Check collision with existing bubbles  
                let collisionDetected = false;  
                for (let bubble of this.bubbles) {  
                    const dx = this.currentBubble.x - bubble.x;  
                    const dy = this.currentBubble.y - bubble.y;  
                    const distance = Math.sqrt(dx * dx + dy * dy);  

                    if (distance <= this.bubbleRadius * 2) {  
                        collisionDetected = true;  
                        break;  
                    }  
                }  

                // Check if bubble reached top  
                if (this.currentBubble.y <= this.bubbleRadius || collisionDetected) {  
                    this.attachBubble();  
                }  
            }  
        }  

        attachBubble() {  
            // Find nearest grid position  
            let nearestX = Math.round((this.currentBubble.x - this.bubbleRadius) / (this.bubbleRadius * 2)) * (this.bubbleRadius * 2) + this.bubbleRadius;  
            let nearestY = Math.round((this.currentBubble.y - this.bubbleRadius) / (this.bubbleRadius * 1.8)) * (this.bubbleRadius * 1.8) + this.bubbleRadius;  

            // Add to bubbles array  
            this.bubbles.push({  
                x: nearestX,  
                y: nearestY,  
                color: this.currentBubble.color,  
                radius: this.bubbleRadius  
            });  

            // Check for matches  
            this.checkMatches(nearestX, nearestY, this.currentBubble.color);  

            // Create new bubble  
            this.createCurrentBubble();  

            // Check win condition  
            if (this.bubbles.length === 0) {  
                this.gameWin();  
            }  

            // Check lose condition  
            const lowestBubble = Math.max(...this.bubbles.map(b => b.y));  
            if (lowestBubble > this.cannonY - 50) {  
                this.gameOver();  
            }  
        }  

        checkMatches(x, y, color) {  
            const matches = [];  
            const visited = new Set();  
              
            const findMatches = (bx, by) => {  
                const key = `${bx},${by}`;  
                if (visited.has(key)) return;  
                visited.add(key);  

                for (let bubble of this.bubbles) {  
                    const dx = bubble.x - bx;  
                    const dy = bubble.y - by;  
                    const distance = Math.sqrt(dx * dx + dy * dy);  

                    if (distance <= this.bubbleRadius * 2.1 && bubble.color === color) {  
                        if (!matches.some(m => m.x === bubble.x && m.y === bubble.y)) {  
                            matches.push(bubble);  
                            findMatches(bubble.x, bubble.y);  
                        }  
                    }  
                }  
            };  

            findMatches(x, y);  

            if (matches.length >= 3) {  
                // Remove matched bubbles  
                matches.forEach(match => {  
                    const index = this.bubbles.findIndex(b => b.x === match.x && b.y === match.y);  
                    if (index > -1) {  
                        this.bubbles.splice(index, 1);  
                    }  
                });  

                // Award points and money  
                const points = matches.length * 10;  
                const money = matches.length >= 5 ? 0.25 : matches.length >= 3 ? 0.10 : 0;  
                  
                this.score += points;  
                if (money > 0) {  
                    earnMoney(money, `Popped ${matches.length} bubbles!`);  
                }  

                // Play pop sound  
                this.playSound('pop');  

                // Check for floating bubbles  
                this.removeFloatingBubbles();  
            }  
        }  

        removeFloatingBubbles() {  
            const connected = new Set();  
              
            // Find all bubbles connected to the top  
            const findConnected = (bubble) => {  
                const key = `${bubble.x},${bubble.y}`;  
                if (connected.has(key)) return;  
                connected.add(key);  

                for (let other of this.bubbles) {  
                    if (other !== bubble) {  
                        const dx = other.x - bubble.x;  
                        const dy = other.y - bubble.y;  
                        const distance = Math.sqrt(dx * dx + dy * dy);  

                        if (distance <= this.bubbleRadius * 2.1 && !connected.has(`${other.x},${other.y}`)) {  
                            findConnected(other);  
                        }  
                    }  
                }  
            };  

            // Start from top row bubbles  
            this.bubbles.filter(b => b.y <= this.bubbleRadius * 2).forEach(findConnected);  

            // Remove unconnected bubbles  
            const floating = this.bubbles.filter(b => !connected.has(`${b.x},${b.y}`));  
            floating.forEach(bubble => {  
                const index = this.bubbles.findIndex(b => b.x === bubble.x && b.y === bubble.y);  
                if (index > -1) {  
                    this.bubbles.splice(index, 1);  
                    earnMoney(0.05, 'Floating bubble bonus!');  
                }  
            });  
        }  

        render() {  
            // Clear canvas  
            this.ctx.clearRect(0, 0, this.gameWidth, this.gameHeight);  

            // Draw bubbles  
            this.bubbles.forEach(bubble => {  
                this.drawBubble(bubble.x, bubble.y, bubble.radius, bubble.color);  
            });  

            // Draw current bubble  
            if (this.currentBubble) {  
                this.drawBubble(this.currentBubble.x, this.currentBubble.y, this.currentBubble.radius, this.currentBubble.color);  
            }  

            // Draw score  
            this.ctx.fillStyle = 'white';  
            this.ctx.font = '20px Arial';  
            this.ctx.fillText(`Score: ${this.score}`, 10, 30);  
        }  

        drawBubble(x, y, radius, color) {  
            this.ctx.beginPath();  
            this.ctx.arc(x, y, radius, 0, Math.PI * 2);  
            this.ctx.fillStyle = color;  
            this.ctx.fill();  
            this.ctx.strokeStyle = 'rgba(255,255,255,0.3)';  
            this.ctx.lineWidth = 2;  
            this.ctx.stroke();  
              
            // Add shine effect  
            this.ctx.beginPath();  
            this.ctx.arc(x - radius/3, y - radius/3, radius/3, 0, Math.PI * 2);  
            this.ctx.fillStyle = 'rgba(255,255,255,0.3)';  
            this.ctx.fill();  
        }  

        gameLoop() {  
            this.update();  
            this.render();  
            requestAnimationFrame(() => this.gameLoop());  
        }  

        gameWin() {  
            this.gameRunning = false;  
            earnMoney(1.0, 'Level Complete Bonus!');  
            showNotification('🎉 Level Complete! +₹1.00 bonus!', 'success');  
              
            setTimeout(() => {  
                this.score = 0;  
                this.createBubbleGrid();  
                this.createCurrentBubble();  
                this.gameRunning = true;  
            }, 2000);  
        }  

        gameOver() {  
            this.gameRunning = false;  
            showNotification('Game Over! Try again!', 'info');  
              
            setTimeout(() => {  
                this.score = 0;  
                this.createBubbleGrid();  
                this.createCurrentBubble();  
                this.gameRunning = true;  
            }, 2000);  
        }  

        playSound(type) {  
            // Simple procedural sound generation  
            const audioContext = new (window.AudioContext || window.webkitAudioContext)();  
            const oscillator = audioContext.createOscillator();  
            const gainNode = audioContext.createGain();  
              
            oscillator.connect(gainNode);  
            gainNode.connect(audioContext.destination);  
              
            if (type === 'shoot') {  
                oscillator.frequency.setValueAtTime(400, audioContext.currentTime);  
                oscillator.frequency.exponentialRampToValueAtTime(200, audioContext.currentTime + 0.1);  
            } else if (type === 'pop') {  
                oscillator.frequency.setValueAtTime(800, audioContext.currentTime);  
                oscillator.frequency.exponentialRampToValueAtTime(400, audioContext.currentTime + 0.2);  
            }  
              
            gainNode.gain.setValueAtTime(0.1, audioContext.currentTime);  
            gainNode.gain.exponentialRampToValueAtTime(0.01, audioContext.currentTime + 0.2);  
              
            oscillator.start(audioContext.currentTime);  
            oscillator.stop(audioContext.currentTime + 0.2);  
        }  
    }  

    // Earning System  
    class EarningSystem {  
        constructor() {  
            this.balance = parseFloat(localStorage.getItem('balance') || '0');  
            this.totalEarnings = parseFloat(localStorage.getItem('totalEarnings') || '0');  
            this.todayEarnings = parseFloat(localStorage.getItem('todayEarnings') || '0');  
            this.streak = parseInt(localStorage.getItem('streak') || '0');  
            this.lastLogin = localStorage.getItem('lastLogin') || '';  
            this.achievements = JSON.parse(localStorage.getItem('achievements') || '{}');  
              
            this.checkDailyReset();  
            this.updateUI();  
        }  

        checkDailyReset() {  
            const today = new Date().toDateString();  
            const lastLoginDate = new Date(this.lastLogin).toDateString();  
              
            if (today !== lastLoginDate) {  
                if (this.lastLogin && this.isConsecutiveDay(today, lastLoginDate)) {  
                    this.streak++;  
                } else if (this.lastLogin) {  
                    this.streak = 1;  
                } else {  
                    this.streak = 1;  
                }  
                  
                this.todayEarnings = 0;  
                this.lastLogin = today;  
                this.saveData();  
            }  
        }  

        isConsecutiveDay(today, lastLogin) {  
            const todayDate = new Date(today);  
            const lastLoginDate = new Date(lastLogin);  
            const timeDiff = todayDate.getTime() - lastLoginDate.getTime();  
            const daysDiff = Math.ceil(timeDiff / (1000 * 3600 * 24));  
            return daysDiff === 1;  
        }  

        earnMoney(amount, reason) {  
            this.balance += amount;  
            this.totalEarnings += amount;  
            this.todayEarnings += amount;  
            this.saveData();  
            this.updateUI();  
            showNotification(`+₹${amount.toFixed(2)} - ${reason}`, 'success');  
        }  

        saveData() {  
            localStorage.setItem('balance', this.balance.toString());  
            localStorage.setItem('totalEarnings', this.totalEarnings.toString());  
            localStorage.setItem('todayEarnings', this.todayEarnings.toString());  
            localStorage.setItem('streak', this.streak.toString());  
            localStorage.setItem('lastLogin', this.lastLogin);  
            localStorage.setItem('achievements', JSON.stringify(this.achievements));  
        }  

        updateUI() {  
            document.getElementById('balance').textContent = `₹${this.balance.toFixed(2)}`;  
            document.getElementById('totalEarnings').textContent = `₹${this.totalEarnings.toFixed(2)}`;  
            document.getElementById('todayEarnings').textContent = `₹${this.todayEarnings.toFixed(2)}`;  
            document.getElementById('streak').textContent = this.streak.toString();  
            document.getElementById('walletBalance').textContent = `₹${this.balance.toFixed(2)}`;  
            document.getElementById('loginStreak').textContent = `${this.streak} days`;  
            document.getElementById('yourRank').textContent = `₹${this.totalEarnings.toFixed(2)}`;  
              
            const nextRewardAmount = this.getNextDailyReward();  
            document.getElementById('nextReward').textContent = `₹${nextRewardAmount.toFixed(2)}`;  
        }  

        getNextDailyReward() {  
            const baseReward = 0.25;  
            const streakBonus = Math.min(this.streak * 0.05, 0.50);  
            return baseReward + streakBonus;  
        }  

        claimDailyReward() {  
            const today = new Date().toDateString();  
            const lastClaim = localStorage.getItem('lastDailyClaim') || '';  
              
            if (today !== lastClaim) {  
                const reward = this.getNextDailyReward();  
                this.earnMoney(reward, 'Daily Login Bonus!');  
                localStorage.setItem('lastDailyClaim', today);  
                  
                // Streak milestone bonuses  
                if (this.streak === 7) {  
                    this.earnMoney(1.0, '7-Day Streak Bonus!');  
                } else if (this.streak === 14) {  
                    this.earnMoney(2.0, '14-Day Streak Bonus!');  
                } else if (this.streak === 30) {  
                    this.earnMoney(5.0, '30-Day Streak Bonus!');  
                }  
            } else {  
                showNotification('Daily reward already claimed today!', 'info');  
            }  
        }  

        withdraw(amount) {  
            if (amount < 10) {  
                showNotification('Minimum withdrawal amount is ₹10', 'error');  
                return false;  
            }  
              
            if (amount > this.balance) {  
                showNotification('Insufficient balance!', 'error');  
                return false;  
            }  
              
            this.balance -= amount;  
            this.saveData();  
            this.updateUI();  
              
            // Simulate UPI transfer  
            showNotification(`₹${amount} withdrawn to UPI: 9753623807@ibl`, 'success');  
            return true;  
        }  
    }  

    // Global instances  
    let gameEngine;  
    let earningSystem;  

    // Initialize game when page loads  
    window.addEventListener('load', () => {  
        earningSystem = new EarningSystem();  
        gameEngine = new BubbleShooterGame();  
    });  

    // Utility functions  
    function earnMoney(amount, reason) {  
        if (earningSystem) {  
            earningSystem.earnMoney(amount, reason);  
        }  
    }  

    function showNotification(message, type = 'info') {  
        const notification = document.getElementById('notification');  
        notification.textContent = message;  
        notification.className = `notification show ${type}`;  
          
        setTimeout(() => {  
            notification.classList.remove('show');  
        }, 3000);  
    }  

    function withdrawMoney() {  
        const amount = prompt('Enter withdrawal amount (Min: ₹10):');  
        if (amount && !isNaN(amount)) {  
            const withdrawAmount = parseFloat(amount);  
            earningSystem.withdraw(withdrawAmount);  
        }  
    }  

    function showTransactions() {  
        alert(`Transaction History:\n\nTotal Earnings: ₹${earningSystem.totalEarnings.toFixed(2)}\nToday's Earnings: ₹${earningSystem.todayEarnings.toFixed(2)}\nCurrent Balance: ₹${earningSystem.balance.toFixed(2)}\nLogin Streak: ${earningSystem.streak} days`);  
    }  

    function claimDailyReward() {  
        earningSystem.claimDailyReward();  
    }  

    // Auto-claim daily reward on first visit  
    setTimeout(() => {  
        if (earningSystem) {  
            earningSystem.claimDailyReward();  
        }  
    }, 2000);  
</script>

</body>  
</html>  
🎯 INSTANT SETUP INSTRUCTIONS  