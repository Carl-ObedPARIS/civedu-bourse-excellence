# civedu-bourse-excellence<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>CIVEDU Bourse Excellence</title>

<style>
body {
    margin: 0;
    font-family: Arial, sans-serif;
    background-color: #f4fbff;
}

header {
    background-color: #87CEEB;
    color: white;
    padding: 20px;
    text-align: center;
}

nav {
    background-color: white;
    padding: 15px;
    text-align: center;
}

nav a {
    text-decoration: none;
    margin: 15px;
    color: #0077b6;
    font-weight: bold;
}

.container {
    padding: 40px;
    text-align: center;
}

button {
    background-color: #87CEEB;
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

.login-box {
    background-color: white;
    width: 300px;
    margin: auto;
    padding: 30px;
    border-radius: 10px;
    box-shadow: 0px 0px 10px rgba(0,0,0,0.1);
}

input {
    width: 100%;
    padding: 10px;
    margin: 10px 0;
    border: 1px solid #87CEEB;
    border-radius: 5px;
}

.dashboard {
    display: none;
    background-color: white;
    margin: 40px;
    padding: 30px;
    border-radius: 10px;
}

.card {
    background-color: #e0f7ff;
    padding: 20px;
    margin: 15px 0;
    border-radius: 8px;
}
</style>
</head>

<body>

<header>
<h1>CIVEDU Bourse Excellence</h1>
<p>Plateforme Officielle des Boursiers</p>
</header>

<nav>
<a href="#" onclick="showHome()">Accueil</a>
<a href="#" onclick="showLogin()">Connexion</a>
</nav>

<div class="container" id="home">
<h2>Bienvenue sur la plateforme des boursiers</h2>
<p>Suivez votre dossier, consultez vos paiements et regardez les vidéos d'information.</p>
<button onclick="showLogin()">Se connecter</button>
</div>

<div class="container" id="login" style="display:none;">
<div class="login-box">
<h2>Connexion</h2>
<input type="email" placeholder="Email">
<input type="password" placeholder="Mot de passe">
<button onclick="showDashboard()">Se connecter</button>
</div>
</div>

<div class="dashboard" id="dashboard">
<h2>Tableau de Bord Boursier</h2>

<div class="card">
<strong>Nom :</strong> KOUASSI Jean
</div>

<div class="card">
<strong>Université :</strong> Université Nationale
</div>

<div class="card">
<strong>Statut :</strong> Validé
</div>

<div class="card">
<strong>Montant de la bourse :</strong> 500 000 FCFA
</div>

<div class="card">
<strong>Vidéo d'information :</strong><br><br>
<iframe width="100%" height="200" 
src="https://www.youtube.com/embed/dQw4w9WgXcQ" 
frameborder="0" allowfullscreen>
</iframe>
</div>

<button onclick="logout()">Se déconnecter</button>
</div>

<script>
function showHome() {
    document.getElementById("home").style.display = "block";
    document.getElementById("login").style.display = "none";
    document.getElementById("dashboard").style.display = "none";
}

function showLogin() {
    document.getElementById("home").style.display = "none";
    document.getElementById("login").style.display = "block";
    document.getElementById("dashboard").style.display = "none";
}

function showDashboard() {
    document.getElementById("home").style.display = "none";
    document.getElementById("login").style.display = "none";
    document.getElementById("dashboard").style.display = "block";
}

function logout() {
    showHome();
}
</script>

</body>
</html>
