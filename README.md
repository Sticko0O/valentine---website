# valentine---website
A cute Valentine's Day interactive website
<!DOCTYPE html>
<html>
<head>
    <title>Will You Be My Valentine? ❤️</title>
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <style>
        body {
            text-align: center;
            font-family: Arial, sans-serif;
            background: linear-gradient(to right, #ff9a9e, #fecfef);
            margin-top: 100px;
        }

        h1 {
            font-size: 28px;
            color: white;
        }

        p {
            font-size: 18px;
            color: white;
        }

        button {
            font-size: 18px;
            padding: 10px 20px;
            margin: 10px;
            border: none;
            border-radius: 20px;
            cursor: pointer;
        }

        #yesBtn {
            background-color: #ff4d6d;
            color: white;
        }

        #noBtn {
            background-color: white;
            color: #ff4d6d;
            position: absolute;
        }

        #message {
            font-size: 22px;
            color: white;
            margin-top: 20px;
            display: none;
        }
    </style>
</head>
<body>

    <h1>Hey Jemmy ❤️</h1>
    <p>You make my world brighter every day.</p>
    <p>Will you be my Valentine? 💕</p>

    <button id="yesBtn" onclick="yesAnswer()">YES 💖</button>
    <button id="noBtn" onmouseover="moveButton()">NO 😅</button>

    <div id="message">Yay!! I love you so much! 💘</div>

    <script>
        function yesAnswer() {
            document.getElementById("message").style.display = "block";
        }

        function moveButton() {
            var button = document.getElementById("noBtn");
            var x = Math.random() * window.innerWidth;
            var y = Math.random() * window.innerHeight;
            button.style.left = x + "px";
            button.style.top = y + "px";
        }
    </script>

</body>
</html>
