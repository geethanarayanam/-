<html lang="te">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Ugadi Wishes - Parabhava Nama</title>
    <style>
        :root {
            --mango-yellow: #FFD700;
            --curtain-red: #B22222;
            --gold: #D4AF37;
        }

        body, html {
            margin: 0;
            padding: 0;
            height: 100%;
            overflow: hidden;
            font-family: 'Segoe UI', Arial, sans-serif;
            background-color: var(--mango-yellow);
        }

        /* --- STAGE 1: CURTAINS --- */
        .curtain-container {
            position: fixed;
            width: 100%;
            height: 100%;
            display: flex;
            z-index: 100;
            transition: visibility 2s;
        }

        .curtain {
            width: 50%;
            height: 100%;
            background-color: var(--curtain-red);
            background-image: repeating-linear-gradient(90deg, transparent, transparent 20px, rgba(0,0,0,0.1) 21px);
            transition: transform 1.5s ease-in-out;
        }

        .left-curtain { border-right: 3px solid var(--gold); }
        .right-curtain { border-left: 3px solid var(--gold); }

        #goldButton {
            position: absolute;
            left: 50%;
            top: 50%;
            transform: translate(-50%, -50%);
            padding: 15px 40px;
            font-size: 24px;
            background: linear-gradient(45deg, #BF953F, #FCF6BA, #B38728);
            color: #4b2c20;
            border: 2px solid white;
            border-radius: 50px;
            cursor: pointer;
            z-index: 110;
            font-weight: bold;
            box-shadow: 0 5px 15px rgba(0,0,0,0.3);
        }

        .open .left-curtain { transform: translateX(-100%); }
        .open .right-curtain { transform: translateX(100%); }
        .open #goldButton { display: none; }

        /* --- STAGE 2: THE OM --- */
        #omSection {
            display: none;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            height: 100vh;
        }

        .om-symbol {
            font-size: 150px;
            color: #FF4500;
            cursor: pointer;
            filter: drop-shadow(0 0 10px rgba(255,69,0,0.5));
            animation: pulse 2s infinite;
        }

        @keyframes pulse {
            0% { transform: scale(1); }
            50% { transform: scale(1.1); }
            100% { transform: scale(1); }
        }

        /* --- STAGE 3: WISHES --- */
        #wishSection {
            display: none;
            padding: 20px;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            height: 100vh;
            text-align: center;
        }

        .wish-card {
            background: rgba(255, 255, 255, 0.9);
            padding: 30px;
            border-radius: 20px;
            border: 4px solid var(--gold);
            max-width: 500px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.2);
            animation: fadeIn 1s ease-in;
        }

        h1 { color: var(--curtain-red); margin: 10px 0; }
        p { font-size: 1.2rem; color: #333; }

        .flower {
            position: absolute;
            top: -10%;
            animation: fall linear forwards;
        }

        @keyframes fall {
            to { transform: translateY(110vh) rotate(360deg); }
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }
    </style>
</head>
<body>

    <div class="curtain-container" id="curtainWrapper">
        <div class="curtain left-curtain"></div>
        <button id="goldButton" onclick="openCurtains()">శుభోదయం</button>
        <div class="curtain right-curtain"></div>
    </div>

    <div id="omSection">
        <div class="om-symbol" onclick="revealWishes()">ఓం</div>
        <h2 style="color: #8B4513;">ఆశీస్సుల కోసం క్లిక్ చేయండి</h2>
    </div>

    <div id="wishSection">
        <div class="wish-card">
            <h2 style="color: #8B4513;">శ్రీ పరాభవ నామ సంవత్సర</h2>
            <h1>ఉగాది శుభాకాంక్షలు!</h1>
            <p>మీకు, మీ కుటుంబ సభ్యులకు ఉగాది శుభాకాంక్షలు.</p>
            <hr style="border: 0; border-top: 1px solid var(--gold);">
            <p style="font-weight: bold; color: #B22222;">
                శ్రీ వేంకటేశ్వర స్వామి వారి పరిపూర్ణ అనుగ్రహంతో <br>
                మీకు సకల శుభాలు, ఆయురారోగ్యాలు కలగాలని కోరుకుంటున్నాను.
            </p>
        </div>
        <button style="margin-top:20px; padding:10px 20px; cursor:pointer;" onclick="location.reload()">మళ్ళీ చూడండి</button>
    </div>

    <script>
        function openCurtains() {
            document.getElementById('curtainWrapper').classList.add('open');
            setTimeout(() => {
                document.getElementById('curtainWrapper').style.display = 'none';
                document.getElementById('omSection').style.display = 'flex';
            }, 1500);
        }

        function revealWishes() {
            document.getElementById('omSection').style.display = 'none';
            document.getElementById('wishSection').style.display = 'flex';
            startFlowers();
        }

        function startFlowers() {
            const symbols = ['🌸', '🌼', '🥭', '🌿'];
            for(let i=0; i<30; i++) {
                setTimeout(() => {
                    let flower = document.createElement('div');
                    flower.className = 'flower';
                    flower.innerHTML = symbols[Math.floor(Math.random() * symbols.length)];
                    flower.style.left = Math.random() * 100 + 'vw';
                    flower.style.fontSize = (Math.random() * 20 + 20) + 'px';
                    flower.style.animationDuration = (Math.random() * 3 + 2) + 's';
                    document.body.appendChild(flower);
                }, i * 100);
            }
        }
    </script>
</body>
</html>
