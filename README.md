# Emilly-Gustavo-
Trabalho e front-end



<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>One Piece - Piratas do DOM</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <header>
        <h1>One Piece <span>Tripulação</span></h1>
        <div class="search-container">
            <input type="text" id="search-input" placeholder="Busque um pirata (Ex: Luffy, Zoro, Nami)...">
            <button id="search-btn">Buscar</button>
            <button id="random-btn">Pirata Aleatório</button>
        </div>
    </header>

    <main class="main-container">
        <section class="characters-section">
            <h2>Personagens do Mundo</h2>
            <div id="characters-grid" class="grid-container">
                </div>
        </section>

        <aside class="favorites-section">
            <h2>Sua Tripulação (<span id="fav-count">0</span>)</h2>
            <div id="favorites-list" class="fav-list-container">
                </div>
        </aside>
    </main>

    <script src="app.js"></script>
</body>
</html>
