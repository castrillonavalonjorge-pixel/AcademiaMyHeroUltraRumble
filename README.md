<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Academia My Hero Ultra Rumble</title>
<style>
body {
    font-family: 'Arial', sans-serif;
    margin: 0;
    background: #0d0d0d;
    color: #f0f0f0;
}

header {
    background: #ff4b4b;
    color: white;
    text-align: center;
    padding: 30px 20px;
    font-size: 2em;
    font-weight: bold;
}

header p {
    font-size: 1em;
    font-weight: normal;
    margin-top: 10px;
}

nav {
    background: #1a1a1a;
    padding: 10px;
    text-align: center;
}

nav a {
    color: #ff4b4b;
    margin: 0 10px;
    text-decoration: none;
    font-weight: bold;
    font-size: 1em;
}

nav a:hover {
    color: #fff;
}

section {
    padding: 30px 20px;
    max-width: 1000px;
    margin: 20px auto;
    background: #1a1a1a;
    border-radius: 10px;
}

h2 {
    color: #ff4b4b;
    text-align: center;
}

.cursos, .heroes, .videos {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(200px,1fr));
    gap: 20px;
    margin-top: 20px;
}

.curso, .heroe, .video {
    background: #2c2c2c;
    padding: 15px;
    border-radius: 10px;
    text-align: center;
    transition: transform 0.3s;
}

.curso:hover, .heroe:hover, .video:hover {
    transform: scale(1.05);
}

footer {
    background: #ff4b4b;
    color: white;
    text-align: center;
    padding: 20px;
    margin-top: 30px;
}

iframe {
    width: 100%;
    height: 200px;
    border: none;
    border-radius: 10px;
}
</style>
</head>
<body>

<header>
Academia My Hero Ultra Rumble
<p>¡Entrena como un héroe y domina tus Quirks!</p>
</header>

<nav>
<a href="#inicio">Inicio</a>
<a href="#cursos">Entrenamientos</a>
<a href="#heroes">Héroes</a>
<a href="#videos">Videos</a>
<a href="#contacto">Contacto</a>
</nav>

<section id="inicio">
<h2>Bienvenido</h2>
<p>En nuestra academia te entrenamos para convertirte en un verdadero héroe. Aprende a usar tus habilidades únicas, mejorar tu estrategia y enfrentarte a cualquier desafío.</p>
</section>

<section id="cursos">
<h2>Entrenamientos</h2>
<div class="cursos">
  <div class="curso">
    <h3>Combate cuerpo a cuerpo</h3>
    <p>Aprende técnicas avanzadas para enfrentamientos directos y control de enemigos.</p>
  </div>
  <div class="curso">
    <h3>Uso de Quirks</h3>
    <p>Domina tu Quirk y descubre cómo usarlo en situaciones reales de combate.</p>
  </div>
  <div class="curso">
    <h3>Estrategia y trabajo en equipo</h3>
    <p>Coordina con otros héroes y desarrolla tácticas para misiones exitosas.</p>
  </div>
  <div class="curso">
    <h3>Resistencia y entrenamiento físico</h3>
    <p>Fortalece tu cuerpo para soportar largas batallas y misiones peligrosas.</p>
  </div>
</div>
</section>

<section id="heroes">
<h2>Héroes Destacados</h2>
<div class="heroes">
  <div class="heroe">
    <h3>Izuku Midoriya</h3>
    <p>El héroe en entrenamiento con el poder de One For All.</p>
  </div>
  <div class="heroe">
    <h3>Katsuki Bakugo</h3>
    <p>Explosiones poderosas y espíritu competitivo.</p>
  </div>
  <div class="heroe">
    <h3>Shoto Todoroki</h3>
    <p>Habilidades de hielo y fuego combinadas para combates estratégicos.</p>
  </div>
</div>
</section>

<section id="videos">
<h2>Videos de Ayuda</h2>
<div class="videos">
  <div class="video">
    <h3>Guía Básica de Combate</h3>
    <iframe src="https://www.youtube.com/embed/VIDEO_ID_1" allowfullscreen></iframe>
  </div>
  <div class="video">
    <h3>Cómo usar Quirks Eficazmente</h3>
    <iframe src="https://www.youtube.com/embed/VIDEO_ID_2" allowfullscreen></iframe>
  </div>
  <div class="video">
    <h3>Tips de Estrategia y Equipo</h3>
    <iframe src="https://www.youtube.com/embed/VIDEO_ID_3" allowfullscreen></iframe>
  </div>
</div>
</section>

<section id="contacto">
<h2>Contacto</h2>
<p>Email: castrillonavonjorge@gmail.com</p>
</section>

<footer>
<p>© 2026 Academia My Hero Ultra Rumble</p>
</footer>

</body>
</html>
