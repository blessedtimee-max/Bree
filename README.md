<!DOCTYPE html>
<html>
<head>
    <title>For Bree ❤️</title>
    <style>
        body {
            background: linear-gradient(to right, #ff9a9e, #fad0c4);
            font-family: Arial, sans-serif;
            text-align: center;
            padding-top: 100px;
            color: white;
        }

        h1 {
            font-size: 28px;
            width: 70%;
            margin: auto;
        }

        .buttons {
            margin-top: 40px;
        }

        button {
            font-size: 20px;
            padding: 10px 25px;
            margin: 10px;
            border: none;
            border-radius: 25px;
            cursor: pointer;
            transition: 0.3s;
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
    </style>
</head>
<body>

    <h1>
        Bree… I really, really like you. Being around you makes me happy in a way I can't explain. 
        I don't want this to just be "talking" anymore. I want something real with you. 
        Will you be my girlfriend? ❤️
    </h1>

    <div class="buttons">
        <button id="yesBtn" onclick="yesClicked()">Yes 💖</button>
        <button id="noBtn" onmouseover="moveNo()">No 😢</button>
    </div>

    <script>
        function yesClicked() {
            document.body.innerHTML = "<h1>YOU JUST MADE ME THE HAPPIEST PERSON EVER 😭💖</h1>";
        }

        function moveNo() {
            var button = document.getElementById("noBtn");
            button.style.top = Math.random() * window.innerHeight + "px";
            button.style.left = Math.random() * window.innerWidth + "px";
        }
    </script>

</body>
</html>
