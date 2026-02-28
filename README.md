<!DOCTYPE html>
<html>
<head>
<title>I'm Sorry</title>

<style>
body {
    text-align: center;
    font-family: Arial, sans-serif;
    background: #fff0f5; /* light whitish pink */
    margin-top: 150px;
    overflow: hidden;
}

h1 {
    font-size: 55px;
    font-weight: bold;
    color: #d63384; /* slightly deeper pink */
}

button {
    padding: 15px 35px;
    font-size: 18px;
    margin: 20px;
    cursor: pointer;
    border-radius: 10px;
    border: none;
    transition: 0.3s ease;
}

#yesBtn {
    background-color: #c2185b; /* deep pink */
    color: white;
}

#yesBtn:hover {
    background-color: #a3154a;
}

#noBtn {
    background-color: #f8bbd0; /* light pink */
    color: #8e244d;
}

#noBtn:hover {
    background-color: #f48fb1;
}

.flower {
    position: absolute;
    font-size: 30px;
    animation: fall 3s linear forwards;
}

@keyframes fall {
    0% { transform: translateY(-100px); opacity: 1; }
    100% { transform: translateY(800px); opacity: 0; }
}
</style>
</head>

<body>

<h1>I am sorry</h1>

<button id="yesBtn">Ok, fine</button>
<button id="noBtn">No</button>

<script>
let noMessages = [
    "Please...",
    "Are you sure?",
    "Think again 💔",
    "Please 😢",
    "One more chance...",
    "Don't do this",
    "I really mean it 🥺",
    "Last chance?"
];

let noIndex = 0;

document.getElementById("noBtn").onclick = function() {
    this.textContent = noMessages[noIndex];
    noIndex = (noIndex + 1) % noMessages.length;
};

document.getElementById("yesBtn").onclick = function() {
    for(let i = 0; i < 40; i++) {
        let flower = document.createElement("div");
        flower.classList.add("flower");
        flower.innerHTML = "🌸";
        flower.style.left = Math.random() * window.innerWidth + "px";
        flower.style.top = "-50px";
        flower.style.fontSize = (20 + Math.random() * 30) + "px";
        document.body.appendChild(flower);

        setTimeout(() => {
            flower.remove();
        }, 3000);
    }
};
</script>

</body>
</html>
