# Valentine-
startFireworks() {
    const canvas = document.getElementById("fireworks");
    const ctx = canvas.getContext("2d");

    canvas.width = window.innerWidth;
    canvas.height = window.innerHeight;

    let animationId;
    const maxDuration = 5000; // Stop after 5 seconds

    const drawFirework = () => {
        ctx.fillStyle = "rgba(0,0,0,0.2)";
        ctx.fillRect(0, 0, canvas.width, canvas.height);

        for (let i = 0; i < 50; i++) {
            ctx.beginPath();
            ctx.arc(
                this.random(0, canvas.width),
                this.random(0, canvas.height),
                this.random(2, 5),
                0,
                Math.PI * 2
            );
            ctx.fillStyle = `hsl(${this.random(0, 360)}, 100%, 60%)`;
            ctx.fill();
        }
    };

    animationId = setInterval(drawFirework, 500);
    setTimeout(() => clearInterval(animationId), maxDuration);
}
<!DOCTYPE html>
<html>
<head>
    <title>For Sisakhanya 💌</title>
    <style>
        body {
            background: linear-gradient(to right, #ffdde1, #ee9ca7);
            text-align: center;
            font-family: Arial, sans-serif;
            padding-top: 100px;
            overflow: hidden;
            margin: 0;
        }

        h1 {
            font-size: 38px;
            color: #d6336c;
        }

        p {
            font-size: 20px;
            color: #6c757d;
        }

        button {
            padding: 15px 30px;
            font-size: 18px;
            border: none;
            border-radius: 25px;
            cursor: pointer;
            margin: 20px;
            transition: 0.3s;
            position: relative;
        }

        .yes {
            background-color: #ff4d6d;
            color: white;
        }

        .no {
            background-color: #6c757d;
            color: white;
            position: absolute;
        }

        #counter {
            margin-top: 20px;
            font-size: 18px;
        }

        canvas {
            position: fixed;
            top: 0;
            left: 0;
            pointer-events: none;
        }
    </style>
</head>
<body>

    <h1>Sisakhanya Ngqisha (cutie) 💖</h1>
    <p>You make my world brighter every single day ☀️</p>
    <h1>Will you be my Valentine? 💘</h1>

    <button class="yes" id="yesBtn" onclick="sayYes()">Yes 💕</button>
    <button class="no" id="noBtn"
        onclick="shrinkNo()"
        onmouseover="moveButton()">No 😢</button>

    <div id="counter"></div>

    <canvas id="fireworks"></canvas>

    <script>
        let noSize = 18;
        let yesSize = 18;
        let noClicks = 0;

        function shrinkNo() {
            noClicks++;
            noSize -= 3;
            yesSize += 4;

            const noButton = document.getElementById("noBtn");
            const yesButton = document.getElementById("yesBtn");
            const counter = document.getElementById("counter");

            noButton.style.fontSize = noSize + "px";
            yesButton.style.fontSize = yesSize + "px";

            counter.innerHTML = "Trying to say no: " + noClicks + " times 😭";

            if (noClicks >= 5) {
                noButton.innerHTML = "Yes 💕";
                noButton.className = "yes";
                noButton.onclick = sayYes;
                noButton.onmouseover = null;
                counter.innerHTML = "Nice try 😌 You were meant to say YES 💖";
            }

            if (noSize <= 6) {
                noButton.style.display = "none";
            }
        }

        function moveButton() {
            const button = document.getElementById("noBtn");
            button.style.top = Math.random() * window.innerHeight + "px";
            button.style.left = Math.random() * window.innerWidth + "px";
        }

        function sayYes() {
            document.body.innerHTML = `
                <h1>She said YES!!! 💍💖</h1>
                <p>I care about you loads 💕</p>
                <p>I can’t wait to spend Valentine’s Day with you, Sisakhanya 😍</p>
                <p>You’re my favourite person forever 💘</p>
                <canvas id="fireworks"></canvas>
            `;
            startFireworks();
        }

        function startFireworks() {
            const canvas = document.getElementById("fireworks");
            const ctx = canvas.getContext("2d");

            canvas.width = window.innerWidth;
            canvas.height = window.innerHeight;

            function random(min, max) {
                return Math.random() * (max - min) + min;
            }

            function drawFirework() {
                ctx.fillStyle = "rgba(0,0,0,0.2)";
                ctx.fillRect(0, 0, canvas.width, canvas.height);

                for (let i = 0; i < 50; i++) {
                    ctx.beginPath();
                    ctx.arc(
                        random(0, canvas.width),
                        random(0, canvas.height),
                        random(2, 5),
                        0,
                        Math.PI * 2
                    );
                    ctx.fillStyle = "hsl(" + random(0, 360) + ",100%,60%)";
                    ctx.fill();
                }
            }

            setInterval(drawFirework, 500);
        }
    </script>

</body>
</html>
