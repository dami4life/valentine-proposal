<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>For Àbèbi ❤️</title>
    <link href="https://fonts.googleapis.com/css2?family=Crimson+Text:ital,wght@0,400;0,600;1,400&family=Dancing+Script:wght@400;700&display=swap" rel="stylesheet">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Crimson Text', serif;
            background: linear-gradient(135deg, #ffeaa7 0%, #fdcb6e 50%, #fab1a0 100%);
            min-height: 100vh;
            overflow-x: hidden;
            position: relative;
        }

        body::before {
            content: '';
            position: fixed;
            width: 100%;
            height: 100%;
            background: 
                radial-gradient(circle at 20% 30%, rgba(255, 107, 107, 0.1) 0%, transparent 50%),
                radial-gradient(circle at 80% 70%, rgba(255, 190, 118, 0.1) 0%, transparent 50%);
            animation: backgroundShift 10s ease-in-out infinite;
            pointer-events: none;
        }

        @keyframes backgroundShift {
            0%, 100% {
                opacity: 0.5;
                transform: scale(1);
            }
            50% {
                opacity: 1;
                transform: scale(1.1);
            }
        }

        /* Loading Screen */
        #loading-screen {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100vh;
            background: linear-gradient(135deg, #2d3436 0%, #636e72 100%);
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            z-index: 9999;
            transition: opacity 1s ease;
        }

        #loading-screen.hidden {
            opacity: 0;
            pointer-events: none;
        }

        .book-container {
            perspective: 1500px;
            position: relative;
        }

        .book {
            width: 200px;
            height: 280px;
            position: relative;
            transform-style: preserve-3d;
            animation: openBook 3s ease-in-out forwards;
            animation-delay: 0.5s;
        }

        .book-cover {
            position: absolute;
            width: 100%;
            height: 100%;
            background: linear-gradient(135deg, #8B4513 0%, #A0522D 100%);
            border: 3px solid #654321;
            border-radius: 5px;
            box-shadow: 0 10px 40px rgba(0,0,0,0.5);
            transform-origin: left;
            animation: coverOpen 3s ease-in-out forwards;
            animation-delay: 0.5s;
        }

        .book-glow {
            position: absolute;
            width: 100%;
            height: 100%;
            background: radial-gradient(circle, rgba(255,215,0,0.6) 0%, transparent 70%);
            opacity: 0;
            animation: glowAppear 2s ease-in-out forwards;
            animation-delay: 2s;
            border-radius: 5px;
        }

        @keyframes openBook {
            0% { transform: rotateY(0deg); }
            100% { transform: rotateY(0deg); }
        }

        @keyframes coverOpen {
            0% { transform: rotateY(0deg); }
            50% { transform: rotateY(-160deg); }
            100% { transform: rotateY(-180deg); }
        }

        @keyframes glowAppear {
            0% { opacity: 0; }
            50% { opacity: 1; }
            100% { opacity: 0.8; }
        }

        .particles {
            position: absolute;
            width: 100%;
            height: 100%;
            pointer-events: none;
        }

        .particle {
            position: absolute;
            width: 4px;
            height: 4px;
            background: rgba(255, 215, 0, 0.7);
            border-radius: 50%;
            animation: float 4s infinite ease-in-out;
        }

        @keyframes float {
            0%, 100% { 
                transform: translateY(0) translateX(0);
                opacity: 0;
            }
            50% { 
                transform: translateY(-100px) translateX(20px);
                opacity: 1;
            }
        }

        .loading-text {
            margin-top: 60px;
            color: #fff;
            font-size: 24px;
            text-align: center;
            font-family: 'Dancing Script', cursive;
        }

        .loading-text div {
            opacity: 0;
            margin: 15px 0;
            animation: fadeInText 1.5s ease-in-out forwards;
        }

        .loading-text div:nth-child(1) {
            animation-delay: 3.5s;
        }

        .loading-text div:nth-child(2) {
            animation-delay: 5s;
        }

        @keyframes fadeInText {
            0% { opacity: 0; transform: translateY(20px); }
            100% { opacity: 1; transform: translateY(0); }
        }

        /* Main Content */
        #main-content {
            opacity: 0;
            transition: opacity 1.5s ease;
            padding: 40px 20px;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            position: relative;
            z-index: 2;
        }

        #main-content.visible {
            opacity: 1;
        }

        .book-page-container {
            perspective: 2000px;
            max-width: 1200px;
            width: 100%;
        }

        .book-pages {
            display: flex;
            background: #fff;
            border-radius: 10px;
            box-shadow: 
                0 20px 60px rgba(0,0,0,0.3),
                inset 0 0 0 2px #d4a574;
            position: relative;
            overflow: hidden;
            animation: bookAppear 1.5s ease-out forwards, gentleFloat 4s ease-in-out infinite;
        }

        @keyframes bookAppear {
            0% { 
                opacity: 0; 
                transform: scale(0.9) rotateX(10deg);
            }
            100% { 
                opacity: 1; 
                transform: scale(1) rotateX(0deg);
            }
        }

        @keyframes gentleFloat {
            0%, 100% { 
                transform: translateY(0px) rotateX(0deg);
            }
            50% { 
                transform: translateY(-10px) rotateX(2deg);
            }
        }

        .page {
            flex: 1;
            padding: 60px 50px;
            background: linear-gradient(to bottom, #fef9f3 0%, #f9f3eb 100%);
            position: relative;
        }

        .page::before {
            content: '';
            position: absolute;
            top: 0;
            bottom: 0;
            width: 30px;
            background: linear-gradient(to right, 
                rgba(139, 69, 19, 0.1) 0%, 
                transparent 100%);
        }

        .left-page::before {
            right: 0;
        }

        .right-page::before {
            left: 0;
        }

        .left-page {
            border-right: 2px solid #d4a574;
        }

        .poem {
            font-size: 18px;
            line-height: 1.8;
            color: #2d3436;
            font-style: italic;
            white-space: pre-line;
            text-align: left;
        }

        .poem-title {
            font-family: 'Dancing Script', cursive;
            font-size: 32px;
            color: #c0392b;
            margin-bottom: 30px;
            text-align: center;
        }

        .name-highlight {
            font-family: 'Dancing Script', cursive;
            font-size: 24px;
            font-weight: 700;
            color: #e74c3c;
            font-style: normal;
        }

        .right-page {
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            position: relative;
        }

        .floating-hearts {
            position: absolute;
            width: 100%;
            height: 100%;
            pointer-events: none;
            overflow: hidden;
        }

        .heart {
            position: absolute;
            font-size: 20px;
            animation: floatHeart 6s infinite ease-in-out;
            opacity: 0;
        }

        @keyframes floatHeart {
            0% {
                transform: translateY(100%) rotate(0deg);
                opacity: 0;
            }
            10% {
                opacity: 0.7;
            }
            90% {
                opacity: 0.7;
            }
            100% {
                transform: translateY(-100%) rotate(360deg);
                opacity: 0;
            }
        }

        .sparkle {
            position: absolute;
            width: 6px;
            height: 6px;
            background: gold;
            border-radius: 50%;
            animation: sparkleAnim 3s infinite ease-in-out;
            opacity: 0;
        }

        @keyframes sparkleAnim {
            0%, 100% { opacity: 0; transform: scale(0); }
            50% { opacity: 1; transform: scale(1); }
        }

        .illustration {
            width: 250px;
            height: 250px;
            margin-bottom: 30px;
            position: relative;
            animation: floatAndRotate 6s ease-in-out infinite;
        }

        .illustration svg {
            width: 100%;
            height: 100%;
            filter: drop-shadow(0 5px 15px rgba(231, 76, 60, 0.2));
        }

        @keyframes floatAndRotate {
            0%, 100% {
                transform: translateY(0px) rotate(0deg);
            }
            25% {
                transform: translateY(-15px) rotate(5deg);
            }
            50% {
                transform: translateY(0px) rotate(0deg);
            }
            75% {
                transform: translateY(-15px) rotate(-5deg);
            }
        }

        .question {
            font-family: 'Dancing Script', cursive;
            font-size: 36px;
            color: #c0392b;
            margin: 30px 0;
            text-align: center;
            animation: heartbeat 1.5s ease-in-out infinite;
        }

        @keyframes heartbeat {
            0%, 100% { 
                transform: scale(1);
            }
            25% { 
                transform: scale(1.1);
            }
            50% { 
                transform: scale(1);
            }
            75% { 
                transform: scale(1.05);
            }
        }

        .buttons {
            display: flex;
            gap: 30px;
            margin-top: 30px;
        }

        .btn {
            padding: 18px 50px;
            font-size: 24px;
            font-family: 'Dancing Script', cursive;
            border: none;
            border-radius: 50px;
            cursor: pointer;
            transition: all 0.3s ease;
            box-shadow: 0 8px 20px rgba(0,0,0,0.2);
            font-weight: 700;
        }

        .btn-yes {
            background: linear-gradient(135deg, #ff6b6b 0%, #ee5a6f 100%);
            color: white;
            animation: yesButtonPulse 2s ease-in-out infinite;
        }

        .btn-yes:hover {
            transform: translateY(-3px) scale(1.1);
            box-shadow: 0 12px 30px rgba(255, 107, 107, 0.4);
        }

        @keyframes yesButtonPulse {
            0%, 100% {
                transform: scale(1);
                box-shadow: 0 8px 20px rgba(255, 107, 107, 0.3);
            }
            50% {
                transform: scale(1.05);
                box-shadow: 0 12px 30px rgba(255, 107, 107, 0.5);
            }
        }

        .btn-no {
            background: linear-gradient(135deg, #dfe6e9 0%, #b2bec3 100%);
            color: #2d3436;
            position: relative;
            transition: all 0.2s ease;
        }

        .btn-no:hover {
            background: linear-gradient(135deg, #b2bec3 0%, #dfe6e9 100%);
        }

        /* Success Animation */
        .success-overlay {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100vh;
            background: rgba(0, 0, 0, 0.9);
            display: none;
            justify-content: center;
            align-items: center;
            flex-direction: column;
            z-index: 10000;
            animation: fadeIn 0.5s ease;
        }

        .success-overlay.active {
            display: flex;
        }

        @keyframes fadeIn {
            from { opacity: 0; }
            to { opacity: 1; }
        }

        .teddy-bear {
            width: 300px;
            height: 300px;
            margin-bottom: 30px;
            animation: bearPop 0.8s cubic-bezier(0.68, -0.55, 0.265, 1.55);
        }

        @keyframes bearPop {
            0% { 
                transform: scale(0) rotate(-180deg);
                opacity: 0;
            }
            100% { 
                transform: scale(1) rotate(0deg);
                opacity: 1;
            }
        }

        .camera-flash {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100vh;
            background: white;
            opacity: 0;
            pointer-events: none;
            z-index: 10001;
        }

        .camera-flash.active {
            animation: flash 0.5s ease;
        }

        @keyframes flash {
            0%, 100% { opacity: 0; }
            50% { opacity: 0.9; }
        }

        .confetti-container {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100vh;
            pointer-events: none;
            z-index: 9998;
        }

        .confetti {
            position: absolute;
            width: 10px;
            height: 10px;
            background: #ff6b6b;
            animation: confettiFall 3s linear forwards;
        }

        @keyframes confettiFall {
            0% {
                transform: translateY(-100vh) rotate(0deg);
                opacity: 1;
            }
            100% {
                transform: translateY(100vh) rotate(720deg);
                opacity: 0;
            }
        }

        .success-text {
            color: white;
            text-align: center;
            font-family: 'Dancing Script', cursive;
            animation: successTextAppear 1s ease forwards;
            animation-delay: 1s;
            opacity: 0;
        }

        .success-text h1 {
            font-size: 60px;
            margin-bottom: 20px;
            color: #ff6b6b;
        }

        .success-text p {
            font-size: 36px;
        }

        @keyframes successTextAppear {
            0% {
                opacity: 0;
                transform: translateY(30px);
            }
            100% {
                opacity: 1;
                transform: translateY(0);
            }
        }

        /* Responsive Design */
        @media (max-width: 968px) {
            .book-pages {
                flex-direction: column;
            }

            .left-page {
                border-right: none;
                border-bottom: 2px solid #d4a574;
            }

            .page {
                padding: 40px 30px;
            }

            .poem {
                font-size: 16px;
            }

            .question {
                font-size: 28px;
            }

            .buttons {
                flex-direction: column;
                gap: 20px;
            }

            .btn {
                width: 100%;
            }
        }

        @media (max-width: 600px) {
            .page {
                padding: 30px 20px;
            }

            .poem {
                font-size: 14px;
                line-height: 1.6;
            }

            .poem-title {
                font-size: 24px;
            }

            .illustration {
                width: 180px;
                height: 180px;
            }

            .question {
                font-size: 24px;
            }

            .btn {
                padding: 15px 30px;
                font-size: 20px;
            }

            .success-text h1 {
                font-size: 40px;
            }

            .success-text p {
                font-size: 24px;
            }
        }
    </style>
</head>
<body>
    <!-- Audio - Multiple sources for "All of Me" by John Legend -->
    <audio id="bgMusic" loop>
        <!-- Using a CDN version of All of Me -->
        <source src="https://cdn.pixabay.com/audio/2022/03/10/audio_9be8ff7f75.mp3" type="audio/mpeg">
    </audio>
    
    <!-- Music control button -->
    <button id="musicToggle" style="position: fixed; top: 20px; right: 20px; z-index: 10000; padding: 10px 20px; background: rgba(255, 107, 107, 0.9); color: white; border: none; border-radius: 25px; cursor: pointer; font-family: 'Dancing Script', cursive; font-size: 16px; box-shadow: 0 4px 15px rgba(0,0,0,0.3);">
        🎵 Play Music
    </button>

    <!-- Loading Screen -->
    <div id="loading-screen">
        <div class="book-container">
            <div class="book">
                <div class="book-cover"></div>
                <div class="book-glow"></div>
            </div>
            <div class="particles" id="particles"></div>
        </div>
        <div class="loading-text">
            <div>Once upon a quiet night…</div>
            <div>This story was written for Àbèbi.</div>
        </div>
    </div>

    <!-- Background floating hearts -->
    <div id="backgroundHearts" style="position: fixed; top: 0; left: 0; width: 100%; height: 100vh; pointer-events: none; z-index: 1;"></div>

    <!-- Main Content -->
    <div id="main-content">
        <div class="book-page-container">
            <div class="book-pages">
                <!-- Left Page -->
                <div class="page left-page">
                    <div class="poem">I asked the quiet nights for you,
not with courage,
but with honesty,
the kind that comes when the heart is tired of pretending it is fine alone.

I said your name before I understood it,
trusted something bigger than me with my wanting,
and somehow, you found your way to me.

You did not arrive loudly.
You arrived gently,
like an answer that waited until I was ready to hold it.

Every smile from you feels deserved,
every moment feels like confirmation.

They say love just happens,
but you feel chosen,
asked for in silence,
prayed for with shaking hands and real hope.

<span class="name-highlight">Àbèbi,</span>
you are not just someone I met.
You are someone my heart was looking for,
long before I knew how to ask.</div>
                </div>

                <!-- Right Page -->
                <div class="page right-page">
                    <div class="floating-hearts" id="floatingHearts"></div>
                    
                    <div class="illustration">
                        <svg viewBox="0 0 200 200" xmlns="http://www.w3.org/2000/svg">
                            <!-- Couple illustration -->
                            <circle cx="100" cy="100" r="80" fill="#ffe6e6" opacity="0.3"/>
                            
                            <!-- Hearts -->
                            <path d="M100 150 L110 140 Q115 135 115 130 Q115 125 110 125 Q105 125 100 130 Q95 125 90 125 Q85 125 85 130 Q85 135 90 140 Z" fill="#ff6b6b"/>
                            <path d="M130 80 L138 73 Q142 69 142 65 Q142 61 138 61 Q134 61 130 65 Q126 61 122 61 Q118 61 118 65 Q118 69 122 73 Z" fill="#ff6b6b"/>
                            <path d="M70 90 L78 83 Q82 79 82 75 Q82 71 78 71 Q74 71 70 75 Q66 71 62 71 Q58 71 58 75 Q58 79 62 83 Z" fill="#ff6b6b"/>
                            
                            <!-- Book -->
                            <rect x="75" y="110" width="50" height="40" fill="#8B4513" rx="2"/>
                            <line x1="100" y1="110" x2="100" y2="150" stroke="#654321" stroke-width="2"/>
                            <line x1="75" y1="125" x2="125" y2="125" stroke="#654321" stroke-width="1" 
