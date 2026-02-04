<!DOCTYPE html><html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Jkgadgets | Professional Electronics Store</title>
  <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&display=swap" rel="stylesheet">
  <style>
    * { margin: 0; padding: 0; box-sizing: border-box; }
    body { font-family: 'Poppins', sans-serif; background: #f4f6f8; color: #333; }header {
  background: #0b0f19;
  color: #fff;
  padding: 15px 40px;
  display: flex;
  justify-content: space-between;
  align-items: center;
}
header h1 { font-size: 26px; letter-spacing: 1px; }
nav a {
  color: #fff;
  margin-left: 25px;
  text-decoration: none;
  font-weight: 500;
}
nav a:hover { color: #0d6efd; }

.hero {
  background: linear-gradient(to right, #0d6efd, #0a58ca);
  color: #fff;
  padding: 80px 20px;
  text-align: center;
}
.hero h2 { font-size: 42px; margin-bottom: 15px; }
.hero p { font-size: 18px; margin-bottom: 25px; }
.hero a {
  background: #fff;
  color: #0d6efd;
  padding: 12px 30px;
  border-radius: 30px;
  text-decoration: none;
  font-weight: 600;
}

.section-title {
  text-align: center;
  margin: 60px 0 30px;
  font-size: 32px;
}

.products {
  padding: 0 40px 60px;
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
  gap: 30px;
}

.card {
  background: #fff;
  border-radius: 15px;
  overflow: hidden;
  box-shadow: 0 10px 25px rgba(0,0,0,0.08);
  transition: transform 0.3s;
}
.card:hover { transform: translateY(-8px); }
.card img { width: 100%; height: 200px; object-fit: cover; }
.card-content { padding: 20px; }
.card h3 { margin-bottom: 10px; font-size: 20px; }
.price { color: #0d6efd; font-size: 18px; font-weight: 600; margin-bottom: 15px; }
.card button {
  width: 100%;
  padding: 12px;
  background: #0d6efd;
  border: none;
  color: #fff;
  font-size: 15px;
  border-radius: 8px;
  cursor: pointer;
}
.card button:hover { background: #0a58ca; }

.contact {
  background: #fff;
  padding: 50px 20px;
  text-align: center;
}
.contact h3 { font-size: 28px; margin-bottom: 10px; }
.contact p { font-size: 16px; }
.contact a {
  display: inline-block;
  margin-top: 15px;
  background: #25D366;
  color: #fff;
  padding: 12px 25px;
  border-radius: 25px;
  text-decoration: none;
  font-weight: 600;
}

footer {
  background: #0b0f19;
  color: #bbb;
  text-align: center;
  padding: 20px;
  font-size: 14px;
}

@media(max-width: 768px) {
  header { flex-direction: column; }
  nav { margin-top: 10px; }
  .hero h2 { font-size: 32px; }
}

  </style>
</head>
<body><header>
  <h1>Jkgadgets</h1>
  <nav>
    <a href="#">Home</a>
    <a href="#products">Products</a>
    <a href="#contact">Contact</a>
  </nav>
</header><section class="hero">
  <h2>Premium Electronic Gadgets</h2>
  <p>Quality products • Trusted service • Best prices</p><p style="margin-top:10px;font-size:16px;">Delivery available all over Cyprus 🇨🇾</p>
  <a href="#products">Shop Now</a>
</section><h2 class="section-title" id="products">Featured Products</h2><section class="products">
  <div class="card">
    <img src="https://via.placeholder.com/400x300" alt="Smartphone">
    <div class="card-content">
      <h3>Smartphone Pro</h3>
      <div class="price">€299</div>
      <button>Order Now</button>
    </div>
  </div>  <div class="card">
    <img src="https://via.placeholder.com/400x300" alt="Headphones">
    <div class="card-content">
      <h3>Wireless Headphones</h3>
      <div class="price">€79</div>
      <button>Order Now</button>
    </div>
  </div>  <div class="card">
    <img src="https://via.placeholder.com/400x300" alt="Laptop">
    <div class="card-content">
      <h3>High Performance Laptop</h3>
      <div class="price">€799</div>
      <button>Order Now</button>
    </div>
  </div>
</section><section class="contact" id="contact">
  <h3>Contact & Orders</h3>
  <p>Call or WhatsApp us for quick orders</p>
  <a href="https://wa.me/35795509994">WhatsApp: +357 95 509 994</a>
</section><footer>
  <p>© 2026 Jkgadgets. All rights reserved.</p>
</footer></body>
</html>
