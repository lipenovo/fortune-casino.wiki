Welcome to the fortune-casino wiki!
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Jogo de Caça-Níquel</title>
    <link rel="stylesheet" href="styles.css">
</head>
<body>
    <div class="slot-machine">
        <div class="reel" id="reel1"></div>
        <div class="reel" id="reel2"></div>
        <div class="reel" id="reel3"></div>
    </div>
    <button class="button" onclick="spin()">Girar</button>
    <div id="message"></div>
    <audio id="spin-sound" src="spin.mp3"></audio>
    <audio id="win-sound" src="win.mp3"></audio>
    <audio id="lose-sound" src="lose.mp3"></audio>
    <script src="script.js"></script>
</body>
</html>
body {
    font-family: Arial, sans-serif;
    text-align: center;
    background-color: #f4f4f4;
}

.slot-machine {
    display: flex;
    justify-content: center;
    margin-top: 50px;
}

.reel {
    width: 100px;
    height: 100px;
    border: 2px solid #333;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 36px;
    background-color: #fff;
    margin: 0 5px;
    transition: transform 0.5s ease;
}

.button {
    display: block;
    margin: 20px auto;
    padding: 10px 20px;
    font-size: 18px;
    cursor: pointer;
}

#message {
    font-size: 24px;
    margin-top: 20px;
    font-weight: bold;
}
const symbols = ['🍒', '🍋', '🍊', '🍉', '⭐'];
const reels = [document.getElementById('reel1'), document.getElementById('reel2'), document.getElementById('reel3')];
const messageElement = document.getElementById('message');
const spinSound = document.getElementById('spin-sound');
const winSound = document.getElementById('win-sound');
const loseSound = document.getElementById('lose-sound');

function getRandomSymbol() {
    return symbols[Math.floor(Math.random() * symbols.length)];
}

function spin() {
    spinSound.play();
    reels.forEach(reel => {
        reel.style.transform = 'rotateX(0deg)';
        setTimeout(() => {
            reel.innerText = getRandomSymbol();
            reel.style.transform = 'rotateX(360deg)';
        }, 100);
    });

    setTimeout(checkResult, 500); // Ajuste o tempo conforme a duração da animação
}

function checkResult() {
    const reelSymbols = reels.map(reel => reel.innerText);
    const allSame = reelSymbols.every(symbol => symbol === reelSymbols[0]);

    if (allSame) {
        messageElement.innerText = 'Você ganhou!';
        messageElement.style.color = 'green';
        winSound.play();
    } else {
        messageElement.innerText = 'Tente novamente!';
        messageElement.style.color = 'red';
        loseSound.play();
    }
}

