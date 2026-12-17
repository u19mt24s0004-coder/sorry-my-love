
<!DOCTYPE html>
<html>
<head>
    <title>Sorry My Love ❤️</title>
    <style>
        body {
            background: linear-gradient(135deg, #ff758c, #ff7eb3);
            font-family: Arial, sans-serif;
            text-align: center;
            color: white;
            padding: 20px;
        }

        .container {
            background: rgba(255,255,255,0.2);
            padding: 25px;
            border-radius: 20px;
            max-width: 600px;
            margin: 30px auto;
            box-shadow: 0 0 20px #ffcfdf;
        }

        h1 {
            color: white;
            font-size: 32px;
        }

        p {
            font-size: 18px;
            line-height: 1.6;
        }

        button {
            background: #ff1744;
            color: white;
            border: none;
            padding: 14px 25px;
            border-radius: 30px;
            font-size: 18px;
            cursor: pointer;
        }

        button:hover {
            background: #d50045;
        }

        #love {
            display: none;
            margin-top: 25px;
            font-weight: bold;
            line-height: 2;
        }

        .heart {
            font-size: 25px;
            animation: beat 1s infinite alternate;
        }

        @keyframes beat {
            to { transform: scale(1.3); }
        }
    </style>
</head>

<body>

<div class="container">

    <h1>I'm Sorry, My Love ❤️</h1>

    <div class="heart">❤️ 💕 ❤️</div>

    <p>
        My Dear Love 🥺❤️,<br><br>

        I'm really sorry for hurting you.
        I never wanted to make you sad.
        You mean so much to me, and I
        don't want a small mistake to
        come between us.<br><br>

        You are my happiness, my favourite
        person, my smile and my world. 🌍❤️

        I know just saying sorry cannot
        change everything, but I promise
        to understand you better and try
        my best not to repeat my mistakes.

        Please forgive me, my princess. 🥺💗

        I don't want to lose the beautiful
        bond we share. I want to make more
        memories, share more smiles and
        love you more every single day.

        <br><br>
        <b>You're special to me. I LOVE YOU SO MUCH! ❤️</b>
    </p>

    <button onclick="showLove()">
        Open My Heart ❤️
    </button>

    <div id="love"></div>

</div>

<script>
function showLove() {
    let message = "";

    for (let i = 1; i <= 100; i++) {
        message += "I LOVE YOU ❤️<br>";
    }

    document.getElementById("love").innerHTML = message;
    document.getElementById("love").style.display = "block";
}
</script>

</body>
</html>
