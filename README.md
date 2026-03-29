<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">

<title>Chocolates Gourmet Luxo</title>

<link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.min.css" rel="stylesheet">
<link href="https://unpkg.com/aos@2.3.4/dist/aos.css" rel="stylesheet">

<style>
html { scroll-behavior: smooth; }

body {
  background:#f8f5f0;
  font-family:'Segoe UI';
}

.navbar {
  background:#3e2723;
  box-shadow:0 2px 10px rgba(0,0,0,0.2);
}

.hero {
  background:url('https://images.unsplash.com/photo-1511381939415-e44015466834') center/cover;
  height:100vh;
  display:flex;
  align-items:center;
  justify-content:center;
  text-align:center;
  color:#fff;
}

.hero h1 { font-size:4rem; }

.section-title {
  margin:80px 0 30px;
  text-align:center;
  color:#3e2723;
}

.btn-gold {
  background:#c9a227;
  color:#fff;
  border:none;
  transition:0.3s;
}

.btn-gold:hover {
  background:#a6821f;
  transform:scale(1.05);
}

.img-full {
  width:100%;
  height:260px;
  object-fit:cover;
  border-radius:12px;
}

.card {
  border:none;
  box-shadow:0 6px 15px rgba(0,0,0,0.15);
}

.destaque {
  background:url('https://images.unsplash.com/photo-1606313564200-e75d5e30476d') center/cover;
  padding:120px 20px;
  text-align:center;
  color:#fff;
}

.whatsapp-float {
  position:fixed;
  bottom:20px;
  right:20px;
  background:#25d366;
  color:#fff;
  border-radius:50%;
  padding:15px 18px;
  font-size:24px;
  box-shadow:0 4px 10px rgba(0,0,0,0.3);
  text-decoration:none;
}

footer {
  background:#3e2723;
  color:#fff;
  text-align:center;
  padding:20px;
  margin-top:50px;
}
</style>
</head>

<body>

<!-- NAVBAR -->
<nav class="navbar navbar-expand-lg navbar-dark fixed-top">
<div class="container">
<a class="navbar-brand">🍫 Chocolates Luxo</a>

<ul class="navbar-nav ms-auto">
<li class="nav-item"><a class="nav-link" href="#home">Home</a></li>
<li class="nav-item"><a class="nav-link" href="#produtos">Produtos</a></li>
<li class="nav-item"><a class="nav-link" href="#galeria">Galeria</a></li>
<li class="nav-item"><a class="nav-link" href="#contato">Contato</a></li>
</ul>
</div>
</nav>

<!-- HERO -->
<section id="home" class="hero">
<div data-aos="fade-up">
<h1>Chocolate de Alto Padrão</h1>
<p>Elegância, sabor e exclusividade</p>
<a href="#produtos" class="btn btn-gold mt-3">Ver Produtos</a>
</div>
</section>

<!-- SEÇÃO VENDAS -->
<section class="container text-center">
<h2 class="section-title" data-aos="fade-up">Por que escolher nossos chocolates?</h2>

<div class="row g-4">
<div class="col-md-4" data-aos="fade-up" data-aos-delay="100">
<img src="https://images.unsplash.com/photo-1587241321921-91a834d6d191" class="img-full">
<p class="mt-2">Ingredientes Premium</p>
</div>

<div class="col-md-4" data-aos="fade-up" data-aos-delay="200">
<img src="https://images.unsplash.com/photo-1571506165871-ee72a35bc9d4" class="img-full">
<p class="mt-2">Produção Artesanal</p>
</div>

<div class="col-md-4" data-aos="fade-up" data-aos-delay="300">
<img src="https://images.unsplash.com/photo-1549007994-cb92caebd54b" class="img-full">
<p class="mt-2">Experiência Sofisticada</p>
</div>
</div>
</section>

<!-- DESTAQUE 
<section class="destaque">
<h1 class="section-title" data-aos="fade-up">Uma Explosão de Sabores em Cada Mordida!</h1>
</section>-->

<!-- PRODUTOS -->
<section id="produtos" class="container">
<h2 class="section-title">Produtos</h2>

<div class="row g-4">

<div class="col-md-3" data-aos="zoom-in">
<div class="card">
<img src="D:\teste\HTML\Sites de Chocolates Gurme\teste6\Trufas Luxo.jpg">
<div class="card-body text-center">
<h6>Trufa Luxo</h6>
 <p>R$ 19,90</p>
<a href="https://wa.me/5561985191855" class="btn btn-gold">Encomendar</a>
</div>
</div>
</div>

<div class="col-md-3" data-aos="zoom-in">
<div class="card">
<img src="D:\teste\HTML\Sites de Chocolates Gurme\teste6\Choco2.jpg">
<div class="card-body text-center">
<h6>Chocolate Premium</h6>
<p>R$ 39,90</p>
<a href="https://wa.me/5561985191855" class="btn btn-gold">Encomendar</a>
</div>
</div>
</div>

<div class="col-md-3" data-aos="zoom-in">
<div class="card">
<img src="D:\teste\HTML\Sites de Chocolates Gurme\teste6\Choco1.jpg">
<div class="card-body text-center">
<h6>Pães de Mel</h6>
<p>R$ 10,90</p>
<a href="https://wa.me/5561985191855" class="btn btn-gold">Encomendar</a>
</div>
</div>
</div>

<div class="col-md-3" data-aos="zoom-in">
<div class="card">
<img src="D:\teste\HTML\Sites de Chocolates Gurme\teste6\Choco3.jpg">
<div class="card-body text-center">
<h6>Bombons Gourmet</h6>
<p>R$ 79,90</p>
<a href="https://wa.me/5561985191855" class="btn btn-gold">Encomendar</a>
</div>
</div>
</div>

</div>
</section>

<!-- GALERIA -->
<section id="galeria" class="container">
<h2 class="section-title">Galeria</h2>

<div class="row g-4">
<div class="col-md-4"><img src="D:\teste\HTML\Sites de Chocolates Gurme\teste6\Choco1.jpg" class="img-full"></div>
<div class="col-md-4"><img src="D:\teste\HTML\Sites de Chocolates Gurme\teste6\Choco2.jpg" class="img-full"></div>
<div class="col-md-4"><img src="D:\teste\HTML\Sites de Chocolates Gurme\teste6\Choco3.jpg" class="img-full"></div>

<div class="col-md-6"><img src="D:\teste\HTML\Sites de Chocolates Gurme\teste6\Choco4.jpg" class="img-full"></div>
<div class="col-md-6"><img src="https://images.unsplash.com/photo-1571506165871-ee72a35bc9d4" class="img-full"></div>

<div class="col-md-4"><img src="D:\teste\HTML\Sites de Chocolates Gurme\teste6\Choco5.jpg" class="img-full"></div>
<div class="col-md-4"><img src="D:\teste\HTML\Sites de Chocolates Gurme\teste6\Choco6.jpg" class="img-full"></div>
<div class="col-md-4"><img src="D:\teste\HTML\Sites de Chocolates Gurme\teste6\Choco7.jpg" class="img-full"></div>

<div class="col-md-12"><img src="D:\teste\HTML\Sites de Chocolates Gurme\teste6\Background.jpg" class="img-full"></div>
</div>
</section>

<!-- CONTATO -->
<section id="contato" class="container text-center">
<h2 class="section-title">Contato</h2>

<a href="https://wa.me/5561985191855?text=Olá! Quero comprar chocolates gourmet"
class="btn btn-gold btn-lg">
📲 Entre em Contato WhatsApp
</a>
</section>

<!-- BOTÃO FLUTUANTE -->
<a href="https://wa.me/5561985191855?text=Olá! Quero mais informações"
class="whatsapp-float">💬</a>

<footer>
<p>© 2026 Chocolates Gourmet Luxo</p>
</footer>

<script src="https://unpkg.com/aos@2.3.4/dist/aos.js"></script>
<script>
AOS.init({ duration:1000 });
</script>

</body>
</html>
