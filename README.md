# Eid.greeting
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Advance Eid Mubarak - Step by Step Hearts</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #0f0c29 0%, #302b63 50%, #24243e 100%);
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            overflow: hidden;
            position: relative;
        }

        /* Background Animation */
        .bg-animation {
            position: absolute;
            width: 100%;
            height: 100%;
            overflow: hidden;
            z-index: 1;
        }

        .star {
            position: absolute;
            width: 2px;
            height: 2px;
            background: white;
            border-radius: 50%;
            animation: twinkle 3s infinite;
        }

        @keyframes twinkle {
            0%, 100% { opacity: 0.2; }
            50% { opacity: 1; }
        }

        .container {
            text-align: center;
            z-index: 10;
            width: 100%;
            max-width: 400px;
            padding: 20px;
        }

        /* Step Counter */
        .step-counter {
            color: #ffd700;
            font-size: 1.2rem;
            margin-bottom: 20px;
            text-shadow: 0 0 10px rgba(255, 215, 0, 0.5);
            min-height: 30px;
        }

        /* Heart Container */
        .heart-stage {
            position: relative;
            width: 250px;
            height: 250px;
            margin: 0 auto 30px;
            display: flex;
            justify-content: center;
            align-items: center;
        }

        /* Base Heart Styles */
        .heart {
            position: relative;
            width: 100px;
            height: 100px;
            transform: rotate(-45deg);
            opacity: 0;
            transform: scale(0) rotate(-45deg);
            transition: all 0.8s cubic-bezier(0.68, -0.55, 0.265, 1.55);
        }

        .heart.active {
            opacity: 1;
            transform: scale(1) rotate(-45deg);
            animation: heartbeat 1.5s ease-in-out infinite;
        }

        .heart::before,
        .heart::after {
            content: '';
            position: absolute;
            width: 100px;
            height: 100px;
            border-radius: 50%;
        }

        .heart::before {
            top: -50px;
            left: 0;
        }

        .heart::after {
            left: 50px;
            top: 0;
        }

        /* Color Variations */
        .heart.red {
            background: #e74c3c;
            box-shadow: 0 0 30px rgba(231, 76, 60, 0.6);
        }
        .heart.red::before, .heart.red::after { background: #e74c3c; }

        .heart.blue {
            background: #3498db;
            box-shadow: 0 0 30px rgba(52, 152, 219, 0.6);
        }
        .heart.blue::before, .heart.blue::after { background: #3498db; }

        .heart.yellow {
            background: #f1c40f;
            box-shadow: 0 0 30px rgba(241, 196, 15, 0.6);
        }
        .heart.yellow::before, .heart.yellow::after { background: #f1c40f; }

        .heart.green {
            background: #2ecc71;
            box-shadow: 0 0 30px rgba(46, 204, 113, 0.6);
        }
        .heart.green::before, .heart.green::after { background: #2ecc71; }

        .heart.purple {
            background: #9b59b6;
            box-shadow: 0 0 30px rgba(155, 89, 182, 0.6);
        }
        .heart.purple::before, .heart.purple::after { background: #9b59b6; }

        .heart.orange {
            background: #e67e22;
            box-shadow: 0 0 30px rgba(230, 126, 34, 0.6);
        }
        .heart.orange::before, .heart.orange::after { background: #e67e22; }

        .heart.pink {
            background: #ff6b9d;
            box-shadow: 0 0 40px rgba(255, 107, 157, 0.8);
        }
        .heart.pink::before, .heart.pink::after { background: #ff6b9d; }

        @keyframes heartbeat {
            0%, 100% { transform: scale(1) rotate(-45deg); }
            25% { transform: scale(1.1) rotate(-45deg); }
            50% { transform: scale(1) rotate(-45deg); }
            75% { transform: scale(1.05) rotate(-45deg); }
        }

        /* Opening Animation */
        .heart.opening {
            animation: heartOpen 1s ease-in-out forwards;
        }

        @keyframes heartOpen {
            0% { transform: scale(1) rotate(-45deg); }
            50% { transform: scale(1.3) rotate(-45deg); }
            100% { 
                transform: scale(1.5) rotate(-45deg);
                opacity: 0;
            }
        }

        /* Final Message */
        .final-message {
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            opacity: 0;
            transition: all 1s ease;
            text-align: center;
            width: 280px;
        }

        .final-message.show {
            opacity: 1;
            animation: messageGlow 2s ease-in-out infinite alternate;
        }

        @keyframes messageGlow {
            from { filter: drop-shadow(0 0 20px rgba(255, 215, 0, 0.5)); }
            to { filter: drop-shadow(0 0 40px rgba(255, 215, 0, 0.9)); }
        }

        .final-emoji {
            font-size: 60px;
            margin-bottom: 15px;
            display: block;
        }

        .final-text {
            color: #ffd700;
            font-size: 1.8rem;
            font-weight: bold;
            margin-bottom: 10px;
            text-shadow: 0 0 20px rgba(255, 215, 0, 0.8);
        }

        .final-sub {
            color: #fff;
            font-size: 1.1rem;
            line-height: 1.5;
        }

        /* Controls */
        .controls {
            margin-top: 20px;
        }

        .btn {
            background: linear-gradient(135deg, #ffd700 0%, #ffed4e 100%);
            color: #1a1a2e;
            border: none;
            padding: 15px 35px;
            font-size: 1rem;
            font-weight: bold;
            border-radius: 50px;
            cursor: pointer;
            box-shadow: 0 5px 20px rgba(255, 215, 0, 0.4);
            transition: all 0.3s ease;
            text-transform: uppercase;
            letter-spacing: 1px;
            margin: 5px;
        }

        .btn:hover, .btn:active {
            transform: translateY(-3px);
            box-shadow: 0 8px 30px rgba(255, 215, 0, 0.6);
        }

        .btn:disabled {
            opacity: 0.5;
            cursor: not-allowed;
            transform: none;
        }

        /* Progress Bar */
        .progress-container {
            width: 100%;
            height: 6px;
            background: rgba(255, 255, 255, 0.2);
            border-radius: 10px;
            margin-bottom: 30px;
            overflow: hidden;
        }

        .progress-bar {
            height: 100%;
            background: linear-gradient(90deg, #ffd700, #ff6b6b, #3498db, #f1c40f, #2ecc71, #9b59b6);
            width: 0%;
            transition: width 0.5s ease;
            border-radius: 10px;
        }

        /* Crescent Moon Decoration */
        .moon {
            position: absolute;
            top: 20px;
            right: 20px;
            width: 50px;
            height: 50px;
            border-radius: 50%;
            box-shadow: -12px 0 0 0 #ffd700;
            transform: rotate(-20deg);
            animation: moonFloat 4s ease-in-out infinite;
            z-index: 5;
        }

        @keyframes moonFloat {
            0%, 100% { transform: rotate(-20deg) translateY(0); }
            50% { transform: rotate(-20deg) translateY(-10px); }
        }

        /* Sparkles */
        .sparkle {
            position: absolute;
            color: #ffd700;
            font-size: 20px;
            animation: sparkleAnim 2s linear infinite;
            opacity: 0;
        }

        @keyframes sparkleAnim {
            0% { opacity: 0; transform: scale(0) rotate(0deg); }
            50% { opacity: 1; transform: scale(1) rotate(180deg); }
            100% { opacity: 0; transform: scale(0) rotate(360deg); }
        }

        /* Mobile Optimizations */
        @media (max-width: 480px) {
            .heart-stage { width: 200px; height: 200px; }
            .heart, .heart::before, .heart::after {
                width: 80px;
                height: 80px;
            }
            .heart::before { top: -40px; }
            .heart::after { left: 40px; }
            
            .final-text { font-size: 1.5rem; }
            .final-sub { font-size: 1rem; }
            .final-emoji { font-size: 50px; }
            .btn { padding: 12px 25px; font-size: 0.9rem; }
        }

        /* Hidden initially */
        .hidden { display: none; }
    </style>
</head>
<body>
    <!-- Background Stars -->
    <div class="bg-animation" id="stars"></div>
    
    <!-- Moon -->
    <div class="moon"></div>

    <div class="container">
        <!-- Progress Bar -->
        <div class="progress-container">
            <div class="progress-bar" id="progressBar"></div>
        </div>

        <!-- Step Counter -->
        <div class="step-counter" id="stepText">❤️ Step 1: Red Heart of Love</div>

        <!-- Heart Stage -->
        <div class="heart-stage" id="heartStage">
            <!-- Hearts will be inserted here by JS -->
            <div class="final-message" id="finalMessage">
                <span class="final-emoji">🌙✨🕌</span>
                <div class="final-text">Advance Eid Mubarak!</div>
                <div class="final-sub">Enjoy Your Holidays!<br>May Allah bless you with joy & peace</div>
            </div>
        </div>

        <!-- Controls -->
        <div class="controls">
            <button class="btn" id="nextBtn" onclick="nextStep()">Open Heart ❤️</button>
            <button class="btn hidden" id="shareBtn" onclick="shareGreeting()">Share Greeting 📤</button>
            <button class="btn hidden" id="replayBtn" onclick="replay()">Watch Again 🔄</button>
        </div>
    </div>

    <script>
        // Heart steps configuration
        const steps = [
            { color: 'red', text: '❤️ Step 1: Red Heart of Love', emoji: '❤️' },
            { color: 'blue', text: '💙 Step 2: Blue Heart of Peace', emoji: '💙' },
            { color: 'yellow', text: '💛 Step 3: Yellow Heart of Joy', emoji: '💛' },
            { color: 'green', text: '💚 Step 4: Green Heart of Growth', emoji: '💚' },
            { color: 'purple', text: '💜 Step 5: Purple Heart of Blessings', emoji: '💜' },
            { color: 'orange', text: '🧡 Step 6: Orange Heart of Warmth', emoji: '🧡' },
            { color: 'pink', text: '🌸 Final: Pink Heart of Eid Love', emoji: '🌸' }
        ];

        let currentStep = 0;
        let hearts = [];

        // Initialize stars background
        function createStars() {
            const container = document.getElementById('stars');
            for (let i = 0; i < 50; i++) {
                const star = document.createElement('div');
                star.className = 'star';
                star.style.left = Math.random() * 100 + '%';
                star.style.top = Math.random() * 100 + '%';
                star.style.animationDelay = Math.random() * 3 + 's';
                container.appendChild(star);
            }
        }

        // Create sparkles
        function createSparkles() {
            const stage = document.getElementById('heartStage');
            const colors = ['#ffd700', '#ff6b6b', '#3498db', '#f1c40f'];
            
            for (let i = 0; i < 6; i++) {
                const sparkle = document.createElement('div');
                sparkle.className = 'sparkle';
                sparkle.innerHTML = '✨';
                sparkle.style.left = Math.random() * 100 + '%';
                sparkle.style.top = Math.random() * 100 + '%';
                sparkle.style.color = colors[Math.floor(Math.random() * colors.length)];
                sparkle.style.animationDelay = Math.random() * 2 + 's';
                stage.appendChild(sparkle);
            }
        }

        // Next step function
        function nextStep() {
            const btn = document.getElementById('nextBtn');
            const stepText = document.getElementById('stepText');
            const progressBar = document.getElementById('progressBar');
            const stage = document.getElementById('heartStage');

            // Disable button temporarily
            btn.disabled = true;

            if (currentStep < steps.length) {
                // Create new heart
                const heart = document.createElement('div');
                heart.className = `heart ${steps[currentStep].color}`;
                heart.id = `heart-${currentStep}`;
                stage.appendChild(heart);
                hearts.push(heart);

                // Update text
                stepText.textContent = steps[currentStep].text;
                
                // Activate heart with delay
                setTimeout(() => {
                    heart.classList.add('active');
                    
                    // Haptic feedback
                    if (navigator.vibrate) navigator.vibrate(100);
                    
                    // Update progress
                    const progress = ((currentStep + 1) / steps.length) * 100;
                    progressBar.style.width = progress + '%';
                    
                    // If not last step, open previous heart
                    if (currentStep > 0) {
                        const prevHeart = document.getElementById(`heart-${currentStep - 1}`);
                        prevHeart.classList.remove('active');
                        prevHeart.classList.add('opening');
                        setTimeout(() => {
                            if (prevHeart && prevHeart.parentNode) {
                                prevHeart.style.opacity = '0';
                            }
                        }, 800);
                    }
                    
                    currentStep++;
                    
                    // Update button text
                    if (currentStep < steps.length) {
                        btn.innerHTML = `Next Heart ${steps[currentStep].emoji} →`;
                        btn.disabled = false;
                    } else {
                        // Final step - show message
                        setTimeout(() => {
                            const lastHeart = document.getElementById(`heart-${steps.length - 1}`);
                            lastHeart.classList.remove('active');
                            lastHeart.classList.add('opening');
                            
                            setTimeout(() => {
                                lastHeart.style.opacity = '0';
                                document.getElementById('finalMessage').classList.add('show');
                                stepText.textContent = '🎉 Eid Mubarak! 🎉';
                                stepText.style.fontSize = '1.5rem';
                                stepText.style.color = '#ff6b9d';
                                
                                // Change buttons
                                btn.classList.add('hidden');
                                document.getElementById('shareBtn').classList.remove('hidden');
                                document.getElementById('replayBtn').classList.remove('hidden');
                                
                                // Celebration vibration
                                if (navigator.vibrate) navigator.vibrate([100, 50, 100, 50, 200]);
                            }, 800);
                        }, 1500);
                    }
                }, 100);
            }
        }

        // Share function
        function shareGreeting() {
            const shareData = {
                title: 'Advance Eid Mubarak',
                text: '🌙 Advance Eid Mubarak! Enjoy Your Holidays! Step-by-step colorful hearts greeting for you! ✨',
                url: window.location.href
            };

            if (navigator.share) {
                navigator.share(shareData).catch(() => {
                    copyToClipboard();
                });
            } else {
                copyToClipboard();
            }
        }

        function copyToClipboard() {
            const text = `🌙 Advance Eid Mubarak! Enjoy Your Holidays! ✨\n${window.location.href}`;
            navigator.clipboard.writeText(text).then(() => {
                alert('Link copied! Share it with your friends and family!');
            }).catch(() => {
                prompt('Copy this link:', window.location.href);
            });
        }

        // Replay function
        function replay() {
            // Reset everything
            currentStep = 0;
            hearts = [];
            document.getElementById('heartStage').innerHTML = `
                <div class="final-message" id="finalMessage">
                    <span class="final-emoji">🌙✨🕌</span>
                    <div class="final-text">Advance Eid Mubarak!</div>
                    <div class="final-sub">Enjoy Your Holidays!<br>May Allah bless you with joy & peace</div>
                </div>
            `;
            document.getElementById('finalMessage').classList.remove('show');
            
            document.getElementById('stepText').textContent = '❤️ Step 1: Red Heart of Love';
            document.getElementById('stepText').style.fontSize = '1.2rem';
            document.getElementById('stepText').style.color = '#ffd700';
            
            document.getElementById('progressBar').style.width = '0%';
            
            document.getElementById('nextBtn').classList.remove('hidden');
            document.getElementById('nextBtn').innerHTML = 'Open Heart ❤️';
            document.getElementById('nextBtn').disabled = false;
            
            document.getElementById('shareBtn').classList.add('hidden');
            document.getElementById('replayBtn').classList.add('hidden');
            
            createSparkles();
        }

        // Initialize
        window.onload = function() {
            createStars();
            createSparkles();
            
            // Auto-start hint
            setTimeout(() => {
                if (currentStep === 0) {
                    document.getElementById('stepText').style.animation = 'pulse 1s infinite';
                }
            }, 1000);
        };

        // Prevent double-tap zoom on mobile
        let lastTouchEnd = 0;
        document.addEventListener('touchend', (e) => {
            const now = Date.now();
            if (now - lastTouchEnd <= 300) e.preventDefault();
            lastTouchEnd = now;
        }, false);
    </script>
</body>
</html>
