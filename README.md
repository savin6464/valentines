<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Happy Valentine’s Day ❤️</title>

<style>
body {
    margin: 0;
    padding: 0;
    font-family: 'Segoe UI', sans-serif;
    background: linear-gradient(135deg, #ff8fb1, #ffc1d9);
    color: white;
    text-align: center;
    overflow: hidden;
}

/* Content */
.container {
    position: relative;
    z-index: 3;
    padding: 80px 20px;
}

/* Roses */
.rose {
    position: fixed;
    bottom: -80px;
    background-image: url('https://pngimg.com/uploads/rose/rose_PNG659.png');
    background-size: cover;
    pointer-events: none;
    opacity: 0.85;
    animation: floatRose linear forwards;
}

@keyframes floatRose {
    0% {
        transform: translateY(0) rotate(0deg);
        opacity: 0;
    }
    20% {
        opacity: 0.9;
    }
    100% {
        transform: translateY(-120vh) rotate(15deg);
        opacity: 0;
    }
}

/* Petals */
.petal {
    position: fixed;
    top: -40px;
    background-image: url('https://pngimg.com/uploads/rose_petals/rose_petals_PNG45.png');
    background-size: cover;
    pointer-events: none;
    opacity: 0.75;
    animation: fall linear forwards;
}

@keyframes fall {
    0% {
        transform: translateX(0) translateY(0) rotate(0deg);
        opacity: 0;
    }
    100% {
        transform: translateX(120px) translateY(100vh) rotate(360deg);
        opacity: 0;
    }
}

button {
    padding: 14px 32px;
    font-size: 1.1em;
    border: none;
    border-radius: 30px;
    background: white;
    color: #ff4e8a;
    cursor: pointer;
}

.hidden {
    display: none;
}
</style>
</head>

<body>

<div class="container">
    <h1>Happy Valentine’s Day, Hanna 🌹</h1>
    <p>
        Yes ginawa ko ito 🙄. Sorry na :(
    </p>
    <button onclick="reveal()">Click if Sungit💖</button>
    <p id="msg" class="hidden">
        You are my favorite person, my safe place,
        and the most beautiful part of my life.
        I love you always ❤️
    </p>
</div>

<script>
function reveal() {
    document.getElementById("msg").classList.remove("hidden");
}

/* Floating roses */
function createRose() {
    const rose = document.createElement("div");
    rose.classList.add("rose");

    const size = Math.random() * 40 + 60;
    rose.style.width = size + "px";
    rose.style.height = size + "px";

    rose.style.left = Math.random() * 100 + "vw";
    rose.style.animationDuration = (Math.random() * 8 + 10) + "s";

    document.body.appendChild(rose);
    setTimeout(() => rose.remove(), 20000);
}

/* Falling petals */
function createPetal() {
    const petal = document.createElement("div");
    petal.classList.add("petal");

    const size = Math.random() * 14 + 16;
    petal.style.width = size + "px";
    petal.style.height = size + "px";

    petal.style.left = Math.random() * 100 + "vw";
    petal.style.animationDuration = (Math.random() * 5 + 6) + "s";

    document.body.appendChild(petal);
    setTimeout(() => petal.remove(), 12000);
}

setInterval(createRose, 2500);
setInterval(createPetal, 500);
</script>

</body>
</html>
