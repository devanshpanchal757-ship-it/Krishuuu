<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>For Krishuu ❤️</title>
    <style>
        body { font-family: 'Arial', sans-serif; background-color: #ffdeeb; display: flex; justify-content: center; align-items: center; height: 100vh; margin: 0; overflow: hidden; }
        .container { text-align: center; background: white; padding: 50px; border-radius: 30px; box-shadow: 0 15px 35px rgba(0,0,0,0.1); width: 80%; max-width: 400px; }
        h1 { color: #e91e63; font-size: 2rem; margin-bottom: 30px; }
        .buttons { display: flex; justify-content: center; gap: 20px; align-items: center; min-height: 100px; position: relative; }
        button { padding: 15px 35px; font-size: 1.2rem; border: none; border-radius: 50px; cursor: pointer; transition: 0.2s; font-weight: bold; }
        #yesBtn { background-color: #4caf50; color: white; }
        #noBtn { background-color: #f44336; color: white; position: absolute; z-index: 999; }
        .hidden { display: none; }
        .gif { width: 100%; max-width: 250px; margin-bottom: 20px; border-radius: 15px; }
        .final-name { font-size: 2.5rem; color: #d81b60; display: block; margin-top: 10px; }
    </style>
</head>
<body>

    <div class="container" id="mainCard">
        <img class="gif" src="https://media.giphy.com/media/v1.Y2lkPTc5MGI3NjExOHIwdW1ubmR6bm94bmZ6eHh4eHh4eHh4eHh4eHh4eHh4eHh4eHh4ZSZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/KzM1lAfJjCW3TMVC9m/giphy.gif" alt="Cute Bear">
        <h1>Krishuu, will you be my Valentine? ❤️</h1>
        <div class="buttons">
            <button id="yesBtn" onclick="celebrate()">Yes</button>
            <button id="noBtn" onmouseover="moveButton()" onclick="moveButton()">No</button>
        </div>
    </div>

    <div class="container hidden" id="successCard">
        <img class="gif" src="https://media.giphy.com/media/v1.Y2lkPTc5MGI3NjExOHIwdW1ubmR6bm94bmZ6eHh4eHh4eHh4eHh4eHh4eHh4eHh4eHh4ZSZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/l41lH4ADRtAYnGsLe/giphy.gif" alt="Celebrate">
        <h1>YAYYY! ❤️</h1>
        <h1 class="final-name">Krishuuu</h1>
        <p>I am the luckiest person in the world! 🥰</p>
    </div>

    <script>
        function moveButton() {
            const btn = document.getElementById('noBtn');
            // Calculate random position within the viewport
            const x = Math.random() * (window.innerWidth - btn.offsetWidth);
            const y = Math.random() * (window.innerHeight - btn.offsetHeight);
            btn.style.left = x + 'px';
            btn.style.top = y + 'px';
        }

        function celebrate() {
            document.getElementById('mainCard').classList.add('hidden');
            document.getElementById('successCard').classList.remove('hidden');
        }
    </script>
</body>
</html>
# Krishuuu
