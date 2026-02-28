<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<title>Para Ingrid 💖</title>
<style>
    body {
        margin: 0;
        height: 100vh;
        background: linear-gradient(135deg, #ff9a9e, #fad0c4);
        display: flex;
        justify-content: center;
        align-items: center;
        font-family: 'Arial', sans-serif;
    }
    .card {
        background: white;
        padding: 40px;
        border-radius: 20px;
        text-align: center;
        box-shadow: 0 20px 40px rgba(0,0,0,0.2);
        max-width: 90%;
    }
    h1 {
        color: #ff4d6d;
        margin-bottom: 10px;
    }
    p {
        font-size: 18px;
        margin-bottom: 30px;
    }
    .buttons {
        position: relative;
        height: 120px;
    }
    button {
        padding: 15px 30px;
        font-size: 18px;
        border: none;
        border-radius: 30px;
        cursor: pointer;
        transition: all 0.3s ease;
        position: absolute;
    }
    #yes {
        background: #ff4d6d;
        color: white;
        left: 50%;
        transform: translateX(-50%);
    }
    #no {
        background: #ccc;
        color: #333;
        left: 20%;
        top: 60px;
    }
</style>
</head>
<body>

<div class="card">
    <h1>Ingrid 💖</h1>
    <p>¿Te gustaría tener una cita conmigo? 😌</p>

    <div class="buttons">
        <button id="yes">Sí 💕</button>
        <button id="no">No 🙄</button>
    </div>
</div>

<script>
    const noBtn = document.getElementById("no");
    const yesBtn = document.getElementById("yes");

    noBtn.addEventListener("mouseover", () => {
        const x = Math.random() * 200 - 100;
        const y = Math.random() * 80 - 40;
        noBtn.style.transform = `translate(${x}px, ${y}px)`;
    });

    yesBtn.addEventListener("click", () => {
        document.body.innerHTML = `
        <div style="
            height:100vh;
            display:flex;
            justify-content:center;
            align-items:center;
            background:linear-gradient(135deg,#ff9a9e,#fad0c4);
            font-family:Arial;
            text-align:center;">
            <div style="
                background:white;
                padding:40px;
                border-radius:20px;
                box-shadow:0 20px 40px rgba(0,0,0,.2);">
                <h1 style="color:#ff4d6d;">Sabía que dirías que sí 💘</h1>
                <p style="font-size:20px;">Prometo una cita bonita, risas<br>y pasarla increíble contigo 😏✨</p>
            </div>
        </div>`;
    });
</script>

</body>
</html>
