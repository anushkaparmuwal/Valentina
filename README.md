<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Will You Be My Valentine?</title>
    <style>
        body {
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            background-color: #ffebee;
            font-family: 'Arial', sans-serif;
            margin: 0;
            text-align: center;
        }
        .container {
            background-color: white;
            padding: 50px;
            border-radius: 20px;
            box-shadow: 0 10px 20px rgba(0,0,0,0.1);
        }
        h1 {
            color: #d81b60;
            font-size: 2.5em;
            margin-bottom: 30px;
        }
        .button-container {
            position: relative;
            height: 100px;
            margin-top: 20px;
        }
        button {
            padding: 15px 30px;
            font-size: 18px;
            border: none;
            border-radius: 10px;
            cursor: pointer;
            transition: all 0.3s ease;
            position: absolute;
        }
        #yesBtn {
            background-color: #4caf50;
            color: white;
            left: 30%;
        }
        #noBtn {
            background-color: #f44336;
            color: white;
            left: 55%;
        }
        .hidden {
            display: none;
        }
        #message {
            color: #d81b60;
            font-size: 2em;
            font-weight: bold;
        }
    </style>
</head>
<body>

    <div class="container" id="card">
        <h1>Will you be my Valentine? ❤️</h1>
        <div class="button-container">
            <button id="yesBtn" onclick="yesSelected()">Yes</button>
            <button id="noBtn" onmouseover="moveButton()" onclick="moveButton()">No</button>
        </div>
    </div>

    <div class="container hidden" id="yayMessage">
        <h1>Yay! You made my day! 🥰🎉</h1>
    </div>

    <script>
        function moveButton() {
            var x = Math.random() * (window.innerWidth - 100);
            var y = Math.random() * (window.innerHeight - 100);
            document.getElementById('noBtn').style.left = x + 'px';
            document.getElementById('noBtn').style.top = y + 'px';
        }

        function yesSelected() {
            document.getElementById('card').classList.add('hidden');
            document.getElementById('yayMessage').classList.remove('hidden');
        }
    </script>
</body>
</html>

