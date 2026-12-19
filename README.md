# Cute-Kitty-virtual
A game of a cat, care of it. play games and many more! made by Luna Saichini

html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Purrfect Hatch - Virtual Cat</title>
    <!-- Tailwind CSS for UI layout -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Tone.js for synthesized cat sounds (Meow, Purr, Cry, Scratch) -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/tone/14.8.49/Tone.js"></script>
    <!-- Google Fonts: Fredoka for a cute, playful vibe -->
    <link href="https://fonts.googleapis.com/css2?family=Fredoka:wght@400;600;700&display=swap" rel="stylesheet">
    <style>
        * {
            box-sizing: border-box;
            user-select: none;
            -webkit-user-select: none;
            touch-action: none;
        }
        #bottom-nav-bar,
        #bottom-nav-bar * {
            touch-action: pan-x;
        }
        body {
            font-family: 'Fredoka', sans-serif;
            margin: 0;
            padding: 0;
            overflow: hidden;
            background-color: #fdf2f8;
            height: 100vh;
            width: 100vw;
            display: flex;
            flex-direction: column;
        }
        /* Room Themes */
        .room-bedroom { background: linear-gradient(180deg, #e0e7ff 0%, #c7d2fe 65%, #f5d0fe 65%, #fbcfe8 100%); }
        .room-feeding { background: linear-gradient(180deg, #fef3c7 0%, #fde68a 65%, #d6d3d1 65%, #a8a29e 100%); }
        .room-playground { background: linear-gradient(180deg, #bae6fd 0%, #7dd3fc 65%, #86efac 65%, #4ade80 100%); }
        .room-shower { background: linear-gradient(180deg, #cffafe 0%, #a5f3fc 65%, #e2e8f0 65%, #cbd5e1 100%); }
        .room-clothing { background: linear-gradient(180deg, #fae8ff 0%, #f5d0fe 65%, #fef08a 65%, #fde047 100%); }
        .room-shop { background: linear-gradient(180deg, #dcfce7 0%, #bbf7d0 65%, #fed7aa 65%, #fdba74 100%); }
        .room-games { background: linear-gradient(180deg, #fce7f3 0%, #fbcfe8 65%, #ddd6fe 65%, #c4b5fd 100%); }
        .bedroom-dark { filter: brightness(0.45) contrast(1.1); transition: filter 0.5s ease; }

        /* Animations */
        @keyframes shake {
            0%, 100% { transform: translateX(0) rotate(0deg); }
            20% { transform: translateX(-8px) rotate(-5deg); }
            40% { transform: translateX(8px) rotate(5deg); }
            60% { transform: translateX(-6px) rotate(-3deg); }
            80% { transform: translateX(6px) rotate(3deg); }
        }
        .animate-shake { animation: shake 0.4s ease-in-out; }

        @keyframes floatUp {
            0% { transform: translateY(0) scale(1); opacity: 1; }
            100% { transform: translateY(-60px) scale(1.4); opacity: 0; }
        }
        .floating-particle {
            position: absolute;
            pointer-events: none;
            animation: floatUp 1s ease-out forwards;
            font-size: 24px;
            z-index: 40;
        }

        /* Scratch Mark Effect */
        @keyframes scratchFade {
            0% { opacity: 1; transform: scale(1); }
            100% { opacity: 0; transform: scale(1.1); }
        }
        .scratch-overlay {
            position: fixed;
            inset: 0;
            pointer-events: none;
            z-index: 50;
            display: flex;
            align-items: center;
            justify-content: center;
            animation: scratchFade 0.6s ease-out forwards;
        }

        /* Ear Twitch Animations */
        @keyframes earTwitchLeft {
            0%, 92%, 100% { transform: rotate(0deg); }
            94% { transform: rotate(-18deg); }
            96% { transform: rotate(5deg); }
            98% { transform: rotate(-10deg); }
        }
        @keyframes earTwitchRight {
            0%, 88%, 100% { transform: rotate(0deg); }
            90% { transform: rotate(18deg); }
            92% { transform: rotate(-5deg); }
            94% { transform: rotate(10deg); }
        }
        .ear-left { transform-origin: 65px 80px; animation: earTwitchLeft 5s infinite; }
        .ear-right { transform-origin: 135px 80px; animation: earTwitchRight 6.5s infinite; }

        /* Tail Wag */
        @keyframes tailWag {
            0%, 100% { transform: rotate(-5deg); }
            50% { transform: rotate(15deg); }
        }
        .cat-tail { transform-origin: 135px 175px; animation: tailWag 2s ease-in-out infinite; }
        .tail-angry { animation-duration: 0.4s !important; }

        /* Bubbles & Water Splash */
        @keyframes waterSplash {
            0% { transform: scale(0.5) translateY(0); opacity: 0.9; }
            100% { transform: scale(1.6) translateY(25px); opacity: 0; }
        }
        .water-splash {
            position: absolute;
            background: rgba(56, 189, 248, 0.75);
            border-radius: 50%;
            pointer-events: none;
            animation: waterSplash 0.6s ease-out forwards;
            z-index: 45;
        }
        .foam-bubb
