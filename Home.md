Welcome to the Doubleshop- wiki!
<!DOCTYPE html>
<html lang="pt-br">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Doubleshop</title>
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.0/css/all.min.css" />
  <style>
    * {
      box-sizing: border-box;
    }

    body {
      margin: 0;
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
      background-color: #0e0e0e;
      color: white;
    }

    header {
      background-color: #1f1f1f;
      padding: 20px;
      text-align: center;
    }

    header h1 {
      color: #00ff88;
      margin: 0;
    }

    nav {
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      gap: 15px;
      background-color: #141414;
      padding: 10px;
    }

    nav a {
      color: #ccc;
      text-decoration: none;
      font-size: 0.95em;
    }

    section {
      padding: 30px 20px;
      text-align: center;
    }

    section img {
      max-width: 100%;
      height: auto;
      margin: 20px 0;
      border-radius: 10px;
    }

    .cta-button {
      background-color: #00ff88;
      color: #000;
      padding: 15px 30px;
      border: none;
      border-radius: 8px;
      font-size: 1.1em;
      cursor: pointer;
      text-decoration: none;
      display: inline-block;
      margin-top: 15px;
    }

    .cta-button:hover {
      background-color: #00cc6f;
    }

    footer {
      background-color: #1f1f1f;
      text-align: center;
      padding: 20px;
      font-size: 0.85em;
      color: #777;
    }

    .icon {
      font-size: 2em;
      margin-bottom: 10px;
      color: #00ff88;
    }

    @media (max-width: 600px) {
      nav {
        flex-direction: column;
      }

      .cta-button {
        width: 100%;
        padding: 15px;
      }
    }
  </style>
</head>
<body>
  <header>
    <h1>Doubleshop</h1>
    <p>Empreendedorismo e tecnologia ao seu alcance</p>
  </header>

  <nav>
    <a href="#inicio"><i class="fas fa-home"></i> Início</a>
    <a href="#produtos"><i class="fas fa-box"></i> Produtos</a>
    <a href="#oportunidade"><i class="fas fa-rocket"></i> Empreenda</a>
  </nav>

  <section id="inicio">
    <i class="fas fa-lightbulb icon"></i>
    <h2>Bem-vindo à Doubleshop</h2>
    <p>Sua loja de inovação, crescimento financeiro e oportunidades digitais.</p>
    <img src="https://via.placeholder.com/600x300?text=Inovação+e+Crescimento" alt="Inovação e Crescimento">
  </section>

  <section id="produtos">
    <i class="fas fa-laptop-code icon"></i>
    <h2>O que oferecemos</h2>
    <p>Produtos digitais e ferramentas para impulsionar seu negócio.</p>
    <p>Foco em qualidade, tecnologia e resultados reais.</p>
    <img src="https://via.placeholder.com/600x300?text=Produtos+Digitais" alt="Produtos Digitais">
  </section>

  <section id="oportunidade">
    <i class="fas fa-handshake icon"></i>
    <h2>Empreenda com a gente</h2>
    <p>Descubra como transformar seu tempo e suas ideias em lucro.</p>
    <a href="https://pay.kiwify.com.br/RqeQi11" class="cta-button">Quero Começar Agora</a>
    <img src="https://via.placeholder.com/600x300?text=Empreenda+Agora" alt="Empreenda Agora">
  </section>

  <footer>
    <p>&copy; 2025 Doubleshop. Todos os direitos reservados.</p>
  </footer>
</body>
</html>