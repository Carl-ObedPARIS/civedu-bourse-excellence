<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>CIVEDU Bourse Excellence</title>

<style>
body {
    margin: 0;
    font-family: Arial, sans-serif;
    background-color: #f5fcff;
}

header {
    background-color: #87CEFA;
    color: white;
    padding: 20px;
    text-align: center;
}

header img {
    width: 120px;
}

nav {
    background: white;
    padding: 15px;
    text-align: center;
}

nav a {
    margin: 15px;
    text-decoration: none;
    color: #0077b6;
    font-weight: bold;
}

.section {
    padding: 50px 20px;
    text-align: center;
}

.blue-section {
    background-color: #e6f7ff;
}

button {
    background-color: #87CEFA;
    border: none;
    padding: 12px 25px;
    color: white;
    font-size: 16px;
    border-radius: 5px;
    cursor: pointer;
}

button:hover {
    background-color: #00b4d8;
}

.card {
    background: white;
    padding: 20px;
    margin: 20px auto;
    width: 80%;
    max-width: 500px;
    border-radius: 10px;
    box-shadow: 0px 0px 10px rgba(0,0,0,0.1);
}

input, textarea {
    width: 90%;
    padding: 10px;
    margin: 10px 0;
    border: 1px solid #87CEFA;
    border-radius: 5px;
}

footer {
    background-color: #87CEFA;
    color: white;
    text-align: center;
    padding: 15px;
}
</style>
</head>

<body>

<header>
<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/4/4f/Compassion_International_logo.svg/512px-Compassion_International_logo.svg.png" alt="Compassion Logo">
<h1>CIVEDU Bourse Excellence</h1>
<p>Plateforme des Boursiers Haïtiens</p>
</header>

<nav>
<a href="#visiteurs">Visiteurs</a>
<a href="#boursiers">Boursiers</a>
<a href="#candidature">Candidature</a>
</nav>

<section class="section" id="visiteurs">
<h2>Espace Visiteurs</h2>
<p>Soutenez plus de 1000 boursiers haïtiens dans leur parcours académique.</p>
<button onclick="alert('Module de don à connecter plus tard')">
Faites un don aujourd'hui 💙
</button>
</section>

<section class="section blue-section" id="boursiers">
<h2>Plus de 1000 Boursiers Haïtiens</h2>

<div class="card">
<h3>Espace Boursier</h3>
<p>Connectez-vous pour suivre votre dossier et vos paiements.</p>
<button onclick="alert('Page de connexion à créer')">Connexion</button>
</div>

</section>

<section class="section" id="candidature">
<h2>Postuler pour une Bourse</h2>

<div class="card">
<form>
<input type="text" placeholder="Nom complet" required>
<input type="email" placeholder="Email" required>
<input type="text" placeholder="Université" required>
<textarea placeholder="Motivation"></textarea>
<button type="submit">Envoyer la candidature</button>
</form>
</div>

</section>

<footer>
© 2026 CIVEDU Bourse Excellence - Tous droits réservés
</footer>

</body>
</html>
