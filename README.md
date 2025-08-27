# my-web-side
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title></title>
    <style>
        body {
            font-family: Arial, sans-serif;
            margin: 0;
            padding: 0;
            background-color: #121212;
            color: #e0e0e0;
        }
        header {
            background-color: #1f1f1f;
            text-align: center;
            padding: 2em;
        }
        nav {
            background-color: #2c2c2c;
            padding: 1em;
        }
        nav a {
            color: #e0e0e0;
            margin: 0 1em;
            text-decoration: none;
            font-weight: bold;
        }
        nav a:hover {
            color: #bb86fc;
        }
        .container {
            max-width: 800px;
            margin: 2em auto;
            padding: 0 1em;
            text-align: center;
        }
        .button {
            background-color: #bb86fc;
            color: #121212;
            padding: 0.5em 1em;
            border: none;
            border-radius: 5px;
            cursor: pointer;
            font-size: 1em;
        }
        .button:hover {
            background-color: #9b59b6;
        }
        footer {
            background-color: #2c2c2c;
            color: #e0e0e0;
            text-align: center;
            padding: 1em;
            position: fixed;
            bottom: 0;
            width: 100%;
        }
    </style>
</head>
<body>
    <header>
    </header>
    <nav>
        <a href="#home"></a>
        <a href="#about"></a>
        <a href="#contact"></a>
    </nav>
    <div class="container">
        <button class="button" onclick="showMessage()"></button>
    </div>
    <footer>
    </footer>
    <script>
        function showMessage() {
            alert("");
        }
    </script>
</body>
</html>
