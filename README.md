<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Portfolio Website</title>
  <meta name="viewport" content="width=device-width, initial-scale=1">

  <!-- Bootstrap CSS -->
  <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/css/bootstrap.min.css" rel="stylesheet">

  <style>
    body {
      background-color: #000;
      color: #fff;
    }
    .navbar { background-color: #1f2a30; }
    .hero { padding: 100px 0; }
    .hero img { width: 300px; height: 300px; border-radius: 50%; }
    .btn-custom { background: #12aa40; border: none; }
    .btn-custom:hover { background: #12aa40; }
    .section { padding: 80px 0; border-top: 1px solid #aaa; }
    .card { background: #aaa; color: #fff; }
    footer { padding: 20px; text-align: center; color: #aaa; }
  </style>
</head>
<body>

<!-- NAVBAR -->
<nav class="navbar navbar-expand-lg navbar-dark fixed-top">
  <div class="container">
    <a class="navbar-brand" href="#home">Navbar</a>
    <button class="navbar-toggler" data-bs-toggle="collapse" data-bs-target="#navMenu">
      <span class="navbar-toggler-icon"></span>
    </button>
    <div class="collapse navbar-collapse" id="navMenu">
      <ul class="navbar-nav me-auto">
        <li class="nav-item"><a class="nav-link" href="#home">Home</a></li>
        <li class="nav-item"><a class="nav-link" href="#worked">Worked With</a></li>
        <li class="nav-item"><a class="nav-link" href="#projects">Projects</a></li>
        <li class="nav-item"><a class="nav-link" href="#contact">Contact Me</a></li>
      </ul>
      <button class="btn btn-success">Search</button>
    </div>
  </div>
</nav>

<!-- HOME -->
<section id="home" class="hero section">
  <div class="container">
    <div class="row align-items-center">
      <div class="col-md-6">
        <h1>Your Name</h1>
        <p>Lorem ipsum dolor sit amet consectetur adipisicing elit. Excepturi cumque fugit eveniet placeat culpa.</p>
        <a href="#contact" class="btn btn-custom">Let's get started ></a>
      </div>
      <div class="col-md-6 text-center">
        <img src="https://cdn-icons-png.flaticon.com/512/4140/4140048.png" alt="profile">
      </div>
    </div>
  </div>
</section>

<!-- WORKED WITH -->
<section id="worked" class="section">
  <div class="container">
    <h2>Worked With</h2>
    <p>Lorem ipsum dolor sit amet consectetur adipisicing elit.</p>
  </div>
</section>

<!-- PROJECTS -->
<section id="projects" class="section">
  <div class="container">
    <div class="row g-4">
      <div class="col-md-3">
        <div class="card p-3">
          <h5>Featured</h5>
          <p>Special title treatment</p>
          <button class="btn btn-custom">Go somewhere</button>
        </div>
      </div>
      <div class="col-md-3">
        <div class="card p-3">
          <h5>Featured</h5>
          <p>Special title treatment</p>
          <button class="btn btn-custom">Go somewhere</button>
        </div>
      </div>
      <div class="col-md-3">
        <div class="card p-3">
          <h5>Featured</h5>
          <p>Special title treatment</p>
          <button class="btn btn-custom">Go somewhere</button>
        </div>
      </div>
      <div class="col-md-3">
        <div class="card p-3">
          <h5>Featured</h5>
          <p>Special title treatment</p>
          <button class="btn btn-custom">Go somewhere</button>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- CONTACT -->
<section id="contact" class="section">
  <div class="container">
    <div class="row justify-content-center">
      <div class="col-md-6 bg-light text-dark p-4 rounded">
        <h3>Contact me</h3>
        <p>Lorem ipsum dolor sit amet consectetur adipisicing elit.</p>
        <form>
          <input type="email" class="form-control mb-3" placeholder="Email address">
          <textarea class="form-control mb-3" placeholder="Write message here"></textarea>
          <button class="btn btn-custom w-100">Submit</button>
        </form>
      </div>
    </div>
  </div>
</section>

<footer>
  Copyright your name
</footer>

<!-- Bootstrap JS -->
<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/js/bootstrap.bundle.min.js"></script>
</body>
</html>
