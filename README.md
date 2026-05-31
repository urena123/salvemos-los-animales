<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Salvemos los Animales</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:Arial, sans-serif;
}

body{
    background:#f5f7f5;
    color:#333;
}

header{
    background:linear-gradient(135deg,#2e7d32,#1b5e20);
    color:white;
    text-align:center;
    padding:60px 20px;
}

header h1{
    font-size:3rem;
    margin-bottom:10px;
}

header p{
    max-width:700px;
    margin:auto;
    font-size:1.1rem;
}

.donar-principal{
    margin-top:25px;
}

.donar-principal a{
    background:#ff9800;
    color:white;
    text-decoration:none;
    padding:15px 30px;
    border-radius:10px;
    font-weight:bold;
}

.container{
    max-width:1200px;
    margin:auto;
    padding:40px 20px;
}

.animales{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(300px,1fr));
    gap:25px;
}

.card{
    background:white;
    border-radius:15px;
    overflow:hidden;
    box-shadow:0 4px 15px rgba(0,0,0,.1);
    transition:.3s;
}

.card:hover{
    transform:translateY(-8px);
}

.card img{
    width:100%;
    height:230px;
    object-fit:cover;
}

.info{
    padding:20px;
}

.info h2{
    color:#2e7d32;
    margin-bottom:10px;
}

.info p{
    line-height:1.5;
    margin-bottom:15px;
}

.btn{
    display:inline-block;
    width:100%;
    text-align:center;
    text-decoration:none;
    background:#ff9800;
    color:white;
    padding:12px;
    border-radius:8px;
    font-weight:bold;
}

.btn:hover{
    background:#f57c00;
}

footer{
    background:#1b5e20;
    color:white;
    text-align:center;
    padding:30px;
    margin-top:50px;
}
</style>
</head>
<body>

<header>
    <h1>🐾 Salvemos los Animales</h1>

    <p>
        Miles de especies están en peligro de extinción.
        Tu ayuda puede marcar la diferencia apoyando programas
        de conservación y rescate animal.
    </p>

    <div class="donar-principal">
        <a href="https://www.paypal.com/US/fundraiser/charity/206790"
           target="_blank">
           Donar Ahora
        </a>
    </div>
</header>

<section class="container">

<div class="animales">

<div class="card">
<img src="https://images.unsplash.com/photo-1549366021-9f761d450615?auto=format&fit=crop&w=1200&q=80">
<div class="info">
<h2>Tigre de Bengala</h2>
<p>
Cada año disminuye su población debido a la pérdida
de hábitat y la caza furtiva.
</p>
<a class="btn"
href="https://www.paypal.com/US/fundraiser/charity/206790"
target="_blank">
Donar para proteger
</a>
</div>
</div>

<div class="card">
<img src="https://images.unsplash.com/photo-1564349683136-77e08dba1ef7?auto=format&fit=crop&w=1200&q=80">
<div class="info">
<h2>Panda Gigante</h2>
<p>
La conservación de bosques de bambú es esencial para
su supervivencia.
</p>
<a class="btn"
href="https://www.paypal.com/US/fundraiser/charity/206790"
target="_blank">
Donar para proteger
</a>
</div>
</div>

<div class="card">
<img src="https://images.unsplash.com/photo-1557050543-4d5f4e07ef46?auto=format&fit=crop&w=1200&q=80">
<div class="info">
<h2>Rinoceronte Negro</h2>
<p>
La caza ilegal continúa siendo una de las mayores amenazas.
</p>
<a class="btn"
href="https://www.paypal.com/US/fundraiser/charity/206790"
target="_blank">
Donar para proteger
</a>
</div>
</div>

<div class="card">
<img src="https://images.unsplash.com/photo-1437622368342-7a3d73a34c8f?auto=format&fit=crop&w=1200&q=80">
<div class="info">
<h2>Tortuga Marina</h2>
<p>
La contaminación de los océanos pone en riesgo su futuro.
</p>
<a class="btn"
href="https://www.paypal.com/US/fundraiser/charity/206790"
target="_blank">
Donar para proteger
</a>
</div>
</div>

<div class="card">
<img src="https://images.unsplash.com/photo-1504173010664-32509aeebb62?auto=format&fit=crop&w=1200&q=80">
<div class="info">
<h2>Elefante Asiático</h2>
<p>
Necesita espacios seguros y protegidos para sobrevivir.
</p>
<a class="btn"
href="https://www.paypal.com/US/fundraiser/charity/206790"
target="_blank">
Donar para proteger
</a>
</div>
</div>

<div class="card">
<img src="https://images.unsplash.com/photo-1516934024742-b461fba47600?auto=format&fit=crop&w=1200&q=80">
<div class="info">
<h2>Leopardo de las Nieves</h2>
<p>
Una especie emblemática amenazada por la pérdida de hábitat.
</p>
<a class="btn"
href="https://www.paypal.com/US/fundraiser/charity/206790"
target="_blank">
Donar para proteger
</a>
</div>
</div>

</div>

</section>

<footer>
<p>
© 2026 Salvemos los Animales | Apoyando la conservación de especies en peligro.
</p>
</footer>

</body>
</html>
