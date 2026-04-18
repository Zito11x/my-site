<!DOCTYPE html><html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Мой сайт</title>
    <style>
        body {
            margin: 0;
            font-family: Arial, sans-serif;
            background: linear-gradient(135deg, #667eea, #764ba2);
            color: white;
        }
        header {
            padding: 20px;
            text-align: center;
            background: rgba(0,0,0,0.3);
        }
        nav a {
            margin: 0 15px;
            color: white;
            text-decoration: none;
            font-weight: bold;
        }
        .container {
            padding: 50px 20px;
            text-align: center;
        }
        h1 {
            font-size: 56px;
            margin-bottom: 20px;
        }
        p {
            font-size: 20px;
            opacity: 0.9;
        }
        button {
            margin-top: 20px;
            padding: 12px 24px;
            font-size: 16px;
            border: none;
            border-radius: 8px;
            background: white;
            color: #764ba2;
            cursor: pointer;
            transition: 0.3s;
        }
        button:hover {
            transform: scale(1.05);
        }
        footer {
            text-align: center;
            padding: 15px;
            background: rgba(0,0,0,0.3);
            position: fixed;
            bottom: 0;
            width: 100%;
        }
    </style>
</head>
<body><header>
    <h2>Мой сайт</h2>
    <nav>
        <a href="#">Главная</a>
        <a href="#about">О нас</a>
        <a href="#contact">Контакты</a>
    </nav>
</header><div class="container">
    <h1>Савелий лох</h1>
    <p>Это уже не просто текст, а полноценный сайт 😎</p>
    <button onclick="showMessage()">Нажми меня</button>
</div><footer>
    © 2026 Мой сайт
</footer><script>
    function showMessage() {
        alert("Ты нажал кнопку!");
    }
</script></body>
</html>
