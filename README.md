<!DOCTYPE html>
<html lang="bg">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Radio Rashi - Онлайн Радио</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        /* Цветове от логото на Радио Раши */
        :root {
            --bg-blue: #00a2e8;       /* Синият цвят от логото */
            --text-gold: #c68936;     /* Златистият цвят от надписа */
            --dark-blue: #007cb3;     /* Тъмно синьо за акценти */
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            background-color: var(--bg-blue);
            color: #ffffff;
            display: flex;
            flex-direction: column;
            min-height: 100vh;
            text-align: center;
        }

        /* Хедър с цвят като надписа в логото */
        header {
            background-color: var(--text-gold);
            padding: 20px;
            box-shadow: 0 4px 15px rgba(0,0,0,0.2);
        }

        header img {
            max-width: 100%;
            height: auto;
            max-height: 120px;
            display: block;
            margin: 0 auto;
        }

        .container {
            flex: 1;
            max-width: 800px;
            margin: 0 auto;
            padding: 40px 20px;
        }

        /* Описание */
        .description-box {
            background: rgba(255, 255, 255, 0.15);
            padding: 25px;
            border-radius: 15px;
            backdrop-filter: blur(5px);
            margin-bottom: 40px;
            border: 1px solid rgba(255, 255, 255, 0.2);
            font-size: 1.2rem;
            line-height: 1.6;
        }

        /* Кръгъл Плейър */
        .player-container {
            background: rgba(0, 0, 0, 0.3);
            padding: 40px;
            border-radius: 50%;
            width: 260px;
            height: 260px;
            margin: 0 auto 40px auto;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            border: 5px solid var(--text-gold);
            box-shadow: 0 8px 25px rgba(0,0,0,0.3);
            position: relative;
        }

        .play-btn {
            background-color: var(--text-gold);
            border: none;
            width: 100px;
            height: 100px;
            border-radius: 50%;
            color: white;
            font-size: 2.5rem;
            cursor: pointer;
            display: flex;
            justify-content: center;
            align-items: center;
            transition: transform 0.2s, background-color 0.2s;
            box-shadow: 0 4px 10px rgba(0,0,0,0.3);
            padding-left: 5px; /* Напасване на иконата за Play */
        }

        .play-btn.playing {
            padding-left: 0; /* Махане на разстоянието при Pause */
            background-color: #ffffff;
            color: var(--text-gold);
        }

        .play-btn:hover {
            transform: scale(1.1);
        }

        .player-status {
            margin-top: 15px;
            font-weight: bold;
            text-transform: uppercase;
            letter-spacing: 1px;
            font-size: 0.9rem;
            color: #ffffff;
        }

        /* Линкове и бутони */
        .links-container {
            display: flex;
            justify-content: center;
            gap: 20px;
            flex-wrap: wrap;
        }

        .btn-link {
            background-color: var(--text-gold);
            color: white;
            text-decoration: none;
            padding: 12px 25px;
            border-radius: 25px;
            font-weight: bold;
            transition: background-color 0.2s, transform 0.2s;
            box-shadow: 0 4px 10px rgba(0,0,0,0.15);
            display: inline-flex;
            align-items: center;
            gap: 10px;
        }

        .btn-link:hover {
            background-color: #b0752b;
            transform: translateY(-2px);
        }

        .btn-facebook {
            background-color: #1877f2;
        }

        .btn-facebook:hover {
            background-color: #145dbf;
        }

        /* Футър */
        footer {
            background-color: rgba(0, 0, 0, 0.4);
            padding: 20px;
            font-size: 1rem;
            margin-top: auto;
            border-top: 1px solid rgba(255,255,255,0.1);
        }
    </style>
</head>
<body>

    <header>
        <img src="Logo.png" alt="Radio Rashi Лого">
    </header>

    <div class="container">

        <div class="description-box">
            Радио Раши е интернет онлайн радио, което е създадено с развлекателна цел. Аудиторията на радиото включва хора на възраст от 18 до 50 години.
        </div>

        <div class="player-container">
            <button class="play-btn" id="playBtn" onclick="togglePlay()">
                <i class="fas fa-play" id="playIcon"></i>
            </button>
            <div class="player-status" id="playerStatus">Натисни Play</div>
        </div>

        <audio id="radioStream" src="https://s2.free-shoutcast.com/stream/18214" preload="none"></audio>

        <div class="links-container">
            <a href="https://radiorashi.alle.bg/" target="_blank" class="btn-link">
                <i class="fas fa-globe"></i> Официален Сайт (Alle.bg)
            </a>
            <a href="https://www.facebook.com/groups/1148360759208564" target="_blank" class="btn-link btn-facebook">
                <i class="fab fa-facebook-f"></i> Facebook Група
            </a>
        </div>

    </div>

    <footer>
        &copy;2026 - Radio_Rashi
    </footer>

    <script>
        const audio = document.getElementById('radioStream');
        const playBtn = document.getElementById('playBtn');
        const playIcon = document.getElementById('playIcon');
        const playerStatus = document.getElementById('playerStatus');

        function togglePlay() {
            if (audio.paused) {
                // Първо презареждаме стрийма, за да не свири със закъснение, ако е бил на пауза
                audio.load(); 
                audio.play();
                playIcon.className = 'fas fa-pause';
                playBtn.classList.add('playing');
                playerStatus.innerText = 'Слушате На Живо';
            } else {
                audio.pause();
                playIcon.className = 'fas fa-play';
                playBtn.classList.remove('playing');
                playerStatus.innerText = 'Натисни Play';
            }
        }
    </script>

</body>
</html>
