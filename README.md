# Site-importante-
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Sabores do Chef - Restaurante</title>
    <!-- Font Awesome para ícones -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        } 

        /* Paleta de cores para restaurante */
        :root {
            --primary: #c17817;        /* Dourado mostarda - apetite */
            --primary-dark: #9e5e0e;   /* Tom mais escuro */
            --secondary: #4a2c2c;       /* Marrom vinho - elegância */
            --accent: #d94e4e;          /* Vermelho tomate - frescor */
            --light: #fff9f0;            /* Creme suave - fundo */
            --dark: #2c1810;             /* Marrom escuro - texto */
            --gray: #666666;              /* Cinza para textos secundários */
            --white: #ffffff;
        } 

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            color: var(--dark);
            background-color: var(--light);
            line-height: 1.6;
        } 

        /* Header e Navegação */
        header {
            background-color: var(--white);
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
            position: fixed;
            width: 100%;
            top: 0;
            z-index: 1000;
        } 

        nav {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 1rem 5%;
            max-width: 1200px;
            margin: 0 auto;
        } 

        .logo {
            font-size: 1.8rem;
            font-weight: bold;
            color: var(--primary);
        } 

        .logo span {
            color: var(--accent);
        } 

        .nav-links {
            display: flex;
            list-style: none;
            gap: 2rem;
        } 

        .nav-links a {
            text-decoration: none;
            color: var(--dark);
            font-weight: 500;
            transition: color 0.3s;
            font-size: 1.1rem;
        } 

        .nav-links a:hover {
            color: var(--primary);
        } 

        .nav-links a.active {
            color: var(--primary);
            border-bottom: 2px solid var(--primary);
        } 

        .mobile-menu {
            display: none;
            font-size: 1.5rem;
            cursor: pointer;
            color: var(--primary);
        } 

        /* Hero Section */
        .hero {
            height: 80vh;
            background: linear-gradient(rgba(0,0,0,0.6), rgba(0,0,0,0.6)), url('https://images.unsplash.com/photo-1517248135467-4c7edcad34c4?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=2070&q=80');
            background-size: cover;
            background-position: center;
            background-attachment: fixed;
            display: flex;
            align-items: center;
            justify-content: center;
            text-align: center;
            color: var(--white);
            margin-top: 70px;
        } 

        .hero-content {
            max-width: 800px;
            padding: 0 2rem;
        } 

        .hero h1 {
            font-size: 3.5rem;
            margin-bottom: 1rem;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.5);
        } 

        .hero p {
            font-size: 1.2rem;
            margin-bottom: 2rem;
            text-shadow: 1px 1px 2px rgba(0,0,0,0.5);
        } 

        .btn {
            display: inline-block;
            padding: 1rem 2.5rem;
            background-color: var(--primary);
            color: var(--white);
            text-decoration: none;
            border-radius: 50px;
            font-weight: bold;
            transition: transform 0.3s, background-color 0.3s;
            border: none;
            cursor: pointer;
            font-size: 1.1rem;
        } 

        .btn:hover {
            background-color: var(--primary-dark);
            transform: scale(1.05);
        } 

        .btn-secondary {
            background-color: transparent;
            border: 2px solid var(--primary);
            margin-left: 1rem;
        } 

        .btn-secondary:hover {
            background-color: var(--primary);
        } 

        /* Seções gerais */
        section {
            padding: 5rem 5%;
            max-width: 1200px;
            margin: 0 auto;
        } 

        .section-title {
            text-align: center;
            font-size: 2.5rem;
            margin-bottom: 3rem;
            color: var(--secondary);
            position: relative;
        } 

        .section-title::after {
            content: '';
            display: block;
            width: 80px;
            height: 3px;
            background: var(--primary);
            margin: 1rem auto;
        } 

        /* Cardápio */
        .menu-categories {
            display: flex;
            justify-content: center;
            gap: 1rem;
            margin-bottom: 3rem;
            flex-wrap: wrap;
        } 

        .category-btn {
            padding: 0.8rem 1.8rem;
            border: none;
            background: var(--white);
            color: var(--dark);
            border-radius: 30px;
            cursor: pointer;
            font-weight: 500;
            transition: all 0.3s;
            box-shadow: 0 2px 5px rgba(0,0,0,0.1);
        } 

        .category-btn.active {
            background: var(--primary);
            color: var(--white);
        } 

        .menu-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 2rem;
        } 

        .menu-item {
            background: var(--white);
            border-radius: 10px;
            overflow: hidden;
            box-shadow: 0 3px 10px rgba(0,0,0,0.1);
            transition: transform 0.3s;
        } 

        .menu-item:hover {
            transform: translateY(-5px);
        } 

        .menu-item img {
            width: 100%;
            height: 200px;
            object-fit: cover;
        } 

        .menu-info {
            padding: 1.5rem;
        } 

        .menu-info h3 {
            color: var(--secondary);
            margin-bottom: 0.5rem;
            font-size: 1.3rem;
        } 

        .menu-info p {
            color: var(--gray);
            margin-bottom: 1rem;
            font-size: 0.95rem;
        } 

        .menu-footer {
            display: flex;
            justify-content: space-between;
            align-items: center;
        } 

        .price {
            color: var(--primary);
            font-weight: bold;
            font-size: 1.3rem;
        } 

        .add-to-cart {
            background: var(--accent);
            color: var(--white);
            border: none;
            padding: 0.5rem 1rem;
            border-radius: 5px;
            cursor: pointer;
            transition: background-color 0.3s;
        } 

        .add-to-cart:hover {
            background: #b33e3e;
        } 

        /* Sobre nós */
        .about-content {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 3rem;
            align-items: center;
        } 

        .about-text h3 {
            color: var(--primary);
            font-size: 2rem;
            margin-bottom: 1rem;
        } 

        .about-text p {
            margin-bottom: 1rem;
            color: var(--gray);
        } 

        .about-features {
            list-style: none;
            margin-top: 2rem;
        } 

        .about-features li {
            margin-bottom: 1rem;
            display: flex;
            align-items: center;
            gap: 1rem;
        } 

        .about-features i {
            color: var(--primary);
            font-size: 1.2rem;
        } 

        .about-image {
            border-radius: 10px;
            overflow: hidden;
            box-shadow: 0 5px 15px rgba(0,0,0,0.2);
        } 

        .about-image img {
            width: 100%;
            height: 100%;
            object-fit: cover;
        } 

        /* Reservas */
        .reservation-form {
            max-width: 600px;
            margin: 0 auto;
            background: var(--white);
            padding: 2rem;
            border-radius: 10px;
            box-shadow: 0 5px 15px rgba(0,0,0,0.1);
        } 

        .form-group {
            margin-bottom: 1.5rem;
        } 

        .form-group label {
            display: block;
            margin-bottom: 0.5rem;
            color: var(--secondary);
            font-weight: 500;
        } 

        .form-group input,
        .form-group select,
        .form-group textarea {
            width: 100%;
            padding: 0.8rem;
            border: 1px solid #ddd;
            border-radius: 5px;
            font-size: 1rem;
            transition: border-color 0.3s;
        } 

        .form-group input:focus,
        .form-group select:focus,
        .form-group textarea:focus {
            outline: none;
            border-color: var(--primary);
        } 

        .form-row {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 1rem;
        } 

        /* Galeria */
        .gallery-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 1rem;
        } 

        .gallery-item {
            position: relative;
            overflow: hidden;
            border-radius: 10px;
            cursor: pointer;
        } 

        .gallery-item img {
            width: 100%;
            height: 250px;
            object-fit: cover;
            transition: transform 0.3s;
        } 

        .gallery-item:hover img {
            transform: scale(1.1);
        } 

        .gallery-overlay {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0,0,0,0.5);
            display: flex;
            align-items: center;
            justify-content: center;
            opacity: 0;
            transition: opacity 0.3s;
        } 

        .gallery-item:hover .gallery-overlay {
            opacity: 1;
        } 

        .gallery-overlay i {
            color: var(--white);
            font-size: 2rem;
        } 

        /* Contato */
        .contact-content {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 3rem;
        } 

        .contact-info {
            background: var(--white);
            padding: 2rem;
            border-radius: 10px;
            box-shadow: 0 5px 15px rgba(0,0,0,0.1);
        } 

        .contact-item {
            display: flex;
            align-items: center;
            gap: 1rem;
            margin-bottom: 2rem;
        } 

        .contact-item i {
            font-size: 1.5rem;
            color: var(--primary);
            width: 40px;
        } 

        .contact-item h3 {
            color: var(--secondary);
            margin-bottom: 0.3rem;
        } 

        .contact-item p {
            color: var(--gray);
        } 

        .map {
            border-radius: 10px;
            overflow: hidden;
            box-shadow: 0 5px 15px rgba(0,0,0,0.1);
        } 

        .map iframe {
            width: 100%;
            height: 100%;
            min-height: 300px;
        } 

        /* Carrinho flutuante */
        .cart-floating {
            position: fixed;
            bottom: 2rem;
            right: 2rem;
            background: var(--primary);
            color: var(--white);
            width: 60px;
            height: 60px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            cursor: pointer;
            box-shadow: 0 5px 15px rgba(0,0,0,0.3);
            z-index: 999;
            transition: transform 0.3s;
        } 

        .cart-floating:hover {
            transform: scale(1.1);
        } 

        .cart-count {
            position: absolute;
            top: -5px;
            right: -5px;
            background: var(--accent);
            color: var(--white);
            width: 25px;
            height: 25px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 0.8rem;
            font-weight: bold;
        } 

        .cart-panel {
            position: fixed;
            top: 0;
            right: -400px;
            width: 350px;
            height: 100vh;
            background: var(--white);
            box-shadow: -5px 0 15px rgba(0,0,0,0.1);
            z-index: 1001;
            transition: right 0.3s;
            padding: 2rem;
            overflow-y: auto;
        } 

        .cart-panel.active {
            right: 0;
        } 

        .cart-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 2rem;
        } 

        .cart-header h3 {
            color: var(--secondary);
        } 

        .close-cart {
            cursor: pointer;
            font-size: 1.5rem;
            color: var(--gray);
        } 

        .cart-items {
            margin-bottom: 2rem;
        } 

        .cart-item {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 1rem 0;
            border-bottom: 1px solid #eee;
        } 

        .cart-item-info h4 {
            color: var(--secondary);
            margin-bottom: 0.3rem;
        } 

        .cart-item-price {
            color: var(--primary);
            font-weight: bold;
        } 

        .cart-total {
            font-size: 1.3rem;
            font-weight: bold;
            color: var(--secondary);
            margin: 1rem 0;
            text-align: right;
        } 

        .checkout-btn {
            width: 100%;
            padding: 1rem;
            background: var(--primary);
            color: var(--white);
            border: none;
            border-radius: 5px;
            font-weight: bold;
            cursor: pointer;
            transition: background-color 0.3s;
        } 

        .checkout-btn:hover {
            background: var(--primary-dark);
        } 

        .overlay {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0,0,0,0.5);
            z-index: 1000;
            display: none;
        } 

        .overlay.active {
            display: block;
        } 

        /* Footer */
        footer {
            background: var(--secondary);
            color: var(--white);
            padding: 3rem 5% 1rem;
        } 

        .footer-content {
            max-width: 1200px;
            margin: 0 auto;
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 2rem;
        } 

        .footer-section h3 {
            margin-bottom: 1rem;
            color: var(--primary);
        } 

        .footer-section p {
            margin-bottom: 0.5rem;
            color: #ddd;
        } 

        .footer-section i {
            margin-right: 0.5rem;
            color: var(--primary);
        } 

        .social-links {
            display: flex;
            gap: 1rem;
            margin-top: 1rem;
        } 

        .social-links a {
            color: var(--white);
            font-size: 1.5rem;
            transition: color 0.3s;
        } 

        .social-links a:hover {
            color: var(--primary);
        } 

        .footer-bottom {
            text-align: center;
            margin-top: 3rem;
            padding-top: 2rem;
            border-top: 1px solid rgba(255,255,255,0.1);
        } 

        /* Responsividade */
        @media (max-width: 768px) {
            .nav-links {
                display: none;
                position: absolute;
                top: 70px;
                left: 0;
                width: 100%;
                background: var(--white);
                flex-direction: column;
                padding: 2rem;
                text-align: center;
                box-shadow: 0 2px 10px rgba(0,0,0,0.1);
            } 

            .nav-links.active {
                display: flex;
            } 

            .mobile-menu {
                display: block;
            } 

            .hero h1 {
                font-size: 2.5rem;
            } 

            .hero-buttons {
                display: flex;
                flex-direction: column;
                gap: 1rem;
            } 

            .btn-secondary {
                margin-left: 0;
            } 

            .about-content {
                grid-template-columns: 1fr;
            } 

            .contact-content {
                grid-template-columns: 1fr;
            } 

            .form-row {
                grid-template-columns: 1fr;
            } 

            .cart-panel {
                width: 100%;
                right: -100%;
            }
        } 

        @media (max-width: 480px) {
            .hero h1 {
                font-size: 2rem;
            } 

            .section-title {
                font-size: 2rem;
            }
        } 

        /* Loading e animações */
        @keyframes fadeIn {
            from {
                opacity: 0;
                transform: translateY(20px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        } 

        .fade-in {
            animation: fadeIn 0.5s ease-in-out;
        } 

        /* Notificações */
        .notification {
            position: fixed;
            bottom: 2rem;
            left: 2rem;
            background: var(--primary);
            color: var(--white);
            padding: 1rem 2rem;
            border-radius: 5px;
            box-shadow: 0 3px 10px rgba(0,0,0,0.2);
            z-index: 1002;
            display: none;
        } 

        .notification.show {
            display: block;
            animation: fadeIn 0.3s;
        }
    </style>
</head>
<body>
    <!-- Header -->
    <header>
        <nav>
            <div class="logo">Sabores<span> do Chef</span></div>
            <ul class="nav-links">
                <li><a href="#home" class="active">Início</a></li>
                <li><a href="#menu">Cardápio</a></li>
                <li><a href="#about">Sobre Nós</a></li>
                <li><a href="#reservations">Reservas</a></li>
                <li><a href="#gallery">Galeria</a></li>
                <li><a href="#contact">Contato</a></li>
            </ul>
            <div class="mobile-menu">
                <i class="fas fa-bars"></i>
            </div>
        </nav>
    </header> 

    <!-- Hero Section -->
    <section id="home" class="hero">
        <div class="hero-content">
            <h1>Experiência Gastronômica Única</h1>
            <p>Sabores que encantam, momentos inesquecíveis. Cozinha contemporânea com ingredientes selecionados.</p>
            <div class="hero-buttons">
                <a href="#reservations" class="btn">Faça sua Reserva</a>
                <a href="#menu" class="btn btn-secondary">Ver Cardápio</a>
            </div>
        </div>
    </section> 

    <!-- Menu Section -->
    <section id="menu">
        <h2 class="section-title">Nosso Cardápio</h2>
        <div class="menu-categories">
            <button class="category-btn active" data-category="all">Todos</button>
            <button class="category-btn" data-category="entradas">Entradas</button>
            <button class="category-btn" data-category="principais">Pratos Principais</button>
            <button class="category-btn" data-category="sobremesas">Sobremesas</button>
            <button class="category-btn" data-category="bebidas">Bebidas</button>
        </div>
        <div class="menu-grid" id="menu-grid">
            <!-- Itens do menu serão inseridos via JavaScript -->
        </div>
    </section> 

    <!-- About Section -->
    <section id="about">
        <h2 class="section-title">Sobre Nós</h2>
        <div class="about-content">
            <div class="about-text">
                <h3>Mais de 20 anos de tradição</h3>
                <p>O Sabores do Chef nasceu do sonho de oferecer uma experiência gastronômica única, combinando técnicas clássicas com inovação. Nossa cozinha é comandada pelo Chef Carlos Silva, formado na França e com passagens por restaurantes estrelados.</p>
                <p>Valorizamos ingredientes frescos e de produtores locais, criando pratos que contam histórias e despertam emoções. Cada visita ao Sabores do Chef é uma jornada de sabores.</p>
                <ul class="about-features">
                    <li><i class="fas fa-check-circle"></i> Ingredientes frescos e selecionados</li>
                    <li><i class="fas fa-check-circle"></i> Chef com experiência internacional</li>
                    <li><i class="fas fa-check-circle"></i> Ambiente aconchegante e sofisticado</li>
                    <li><i class="fas fa-check-circle"></i> Atendimento personalizado</li>
                </ul>
            </div>
            <div class="about-image">
                <img src="https://images.unsplash.com/photo-1555396273-367ea4eb4db5?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=1974&q=80" alt="Chef no restaurante">
            </div>
        </div>
    </section> 

    <!-- Reservations Section -->
    <section id="reservations">
        <h2 class="section-title">Faça sua Reserva</h2>
        <form class="reservation-form" id="reservation-form">
            <div class="form-group">
                <label for="name">Nome completo</label>
                <input type="text" id="name" required>
            </div>
            <div class="form-group">
                <label for="email">E-mail</label>
                <input type="email" id="email" required>
            </div>
            <div class="form-group">
                <label for="phone">Telefone</label>
                <input type="tel" id="phone" required>
            </div>
            <div class="form-row">
                <div class="form-group">
                    <label for="date">Data</label>
                    <input type="date" id="date" required>
                </div>
                <div class="form-group">
                    <label for="time">Horário</label>
                    <input type="time" id="time" required>
                </div>
            </div>
            <div class="form-row">
                <div class="form-group">
                    <label for="guests">Número de pessoas</label>
                    <select id="guests" required>
                        <option value="">Selecione</option>
                        <option value="1">1 pessoa</option>
                        <option value="2">2 pessoas</option>
                        <option value="3">3 pessoas</option>
                        <option value="4">4 pessoas</option>
                        <option value="5">5 pessoas</option>
                        <option value="6">6 pessoas</option>
                        <option value="7">7 pessoas</option>
                        <option value="8">8 pessoas</option>
                    </select>
                </div>
                <div class="form-group">
                    <label for="occasion">Ocasião</label>
                    <select id="occasion">
                        <option value="">Selecione</option>
                        <option value="jantar">Jantar</option>
                        <option value="almoco">Almoço</option>
                        <option value="aniversario">Aniversário</option>
                        <option value="empresarial">Evento empresarial</option>
                        <option value="outro">Outro</option>
                    </select>
                </div>
            </div>
            <div class="form-group">
                <label for="observations">Observações</label>
                <textarea id="observations" rows="3" placeholder="Alguma preferência especial?"></textarea>
            </div>
            <button type="submit" class="btn" style="width: 100%;">Reservar Mesa</button>
        </form>
    </section> 

    <!-- Gallery Section -->
    <section id="gallery">
        <h2 class="section-title">Galeria</h2>
        <div class="gallery-grid">
            <div class="gallery-item">
                <img src="https://images.unsplash.com/photo-1544025162-d76694265947?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=2069&q=80" alt="Prato 1">
                <div class="gallery-overlay">
                    <i class="fas fa-search-plus"></i>
                </div>
            </div>
            <div class="gallery-item">
                <img src="https://images.unsplash.com/photo-1473093295043-cdd812d0e601?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=2070&q=80" alt="Prato 2">
                <div class="gallery-overlay">
                    <i class="fas fa-search-plus"></i>
                </div>
            </div>
            <div class="gallery-item">
                <img src="https://images.unsplash.com/photo-1512621776951-a57141f2eefd?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=2070&q=80" alt="Prato 3">
                <div class="gallery-overlay">
                    <i class="fas fa-search-plus"></i>
                </div>
            </div>
            <div class="gallery-item">
                <img src="https://images.unsplash.com/photo-1504674900247-0877df9cc836?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=2070&q=80" alt="Prato 4">
                <div class="gallery-overlay">
                    <i class="fas fa-search-plus"></i>
                </div>
            </div>
            <div class="gallery-item">
                <img src="https://images.unsplash.com/photo-1565299624946-b28f40a0ae38?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=1981&q=80" alt="Prato 5">
                <div class="gallery-overlay">
                    <i class="fas fa-search-plus"></i>
                </div>
            </div>
            <div class="gallery-item">
                <img src="https://images.unsplash.com/photo-1551782450-a2132b4ba21d?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=2069&q=80" alt="Prato 6">
                <div class="gallery-overlay">
                    <i class="fas fa-search-plus"></i>
                </div>
            </div>
        </div>
    </section> 

    <!-- Contact Section -->
    <section id="contact">
        <h2 class="section-title">Contato</h2>
        <div class="contact-content">
            <div class="contact-info">
                <div class="contact-item">
                    <i class="fas fa-map-marker-alt"></i>
                    <div>
                        <h3>Endereço</h3>
                        <p>Av. Paulista, 1000 - Bela Vista<br>São Paulo - SP, 01310-100</p>
                    </div>
                </div>
                <div class="contact-item">
                    <i class="fas fa-phone"></i>
                    <div>
                        <h3>Telefone</h3>
                        <p>(11) 3456-7890</p>
                    </div>
                </div>
                <div class="contact-item">
                    <i class="fas fa-envelope"></i>
                    <div>
                        <h3>E-mail</h3>
                        <p>contato@saboresdochef.com.br</p>
                    </div>
                </div>
                <div class="contact-item">
                    <i class="fas fa-clock"></i>
                    <div>
                        <h3>Horário de Funcionamento</h3>
                        <p>Segunda a Quinta: 19h às 00h<br>Sexta e Sábado: 19h às 02h<br>Domingo: 12h às 17h</p>
                    </div>
                </div>
            </div>
            <div class="map">
                <iframe src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d3657.197581238665!2d-46.65690368502218!3d-23.56135446750265!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x94ce59c8da0aa315%3A0xd59f9431f2c9776a!2sAv.%20Paulista%2C%201000%20-%20Bela%20Vista%2C%20S%C3%A3o%20Paulo%20-%20SP%2C%2001310-100!5e0!3m2!1spt-BR!2sbr!4v1635957832000!5m2!1spt-BR!2sbr" allowfullscreen="" loading="lazy"></iframe>
            </div>
        </div>
    </section> 

    <!-- Footer -->
    <footer>
        <div class="footer-content">
            <div class="footer-section">
                <h3>Sabores do Chef</h3>
                <p>Uma experiência gastronômica única em São Paulo. Cozinha contemporânea com ingredientes selecionados.</p>
                <div class="social-links">
                    <a href="#"><i class="fab fa-facebook"></i></a>
                    <a href="#"><i class="fab fa-instagram"></i></a>
                    <a href="#"><i class="fab fa-whatsapp"></i></a>
                    <a href="#"><i class="fab fa-tripadvisor"></i></a>
                </div>
            </div>
            <div class="footer-section">
                <h3>Links Rápidos</h3>
                <p><i class="fas fa-chevron-right"></i> <a href="#home" style="color: #ddd; text-decoration: none;">Início</a></p>
                <p><i class="fas fa-chevron-right"></i> <a href="#menu" style="color: #ddd; text-decoration: none;">Cardápio</a></p>
                <p><i class="fas fa-chevron-right"></i> <a href="#about" style="color: #ddd; text-decoration: none;">Sobre Nós</a></p>
                <p><i class="fas fa-chevron-right"></i> <a href="#reservations" style="color: #ddd; text-decoration: none;">Reservas</a></p>
            </div>
            <div class="footer-section">
                <h3>Newsletter</h3>
                <p>Cadastre-se para receber novidades e promoções</p>
                <form style="margin-top: 1rem;">
                    <input type="email" placeholder="Seu e-mail" style="width: 100%; padding: 0.5rem; border: none; border-radius: 5px;">
                    <button type="submit" style="width: 100%; margin-top: 0.5rem; padding: 0.5rem; background: var(--primary); color: var(--white); border: none; border-radius: 5px; cursor: pointer;">Cadastrar</button>
                </form>
            </div>
        </div>
        <div class="footer-bottom">
            <p>&copy; 2024 Sabores do Chef. Todos os direitos reservados.</p>
        </div>
    </footer> 

    <!-- Carrinho flutuante -->
    <div class="cart-floating" id="cart-floating">
        <i class="fas fa-shopping-bag"></i>
        <span class="cart-count" id="cart-count">0</span>
    </div> 

    <!-- Painel do carrinho -->
    <div class="cart-panel" id="cart-panel">
        <div class="cart-header">
            <h3>Seu Pedido</h3>
            <i class="fas fa-times close-cart" id="close-cart"></i>
        </div>
        <div class="cart-items" id="cart-items">
            <!-- Itens do carrinho serão inseridos aqui -->
        </div>
        <div class="cart-total" id="cart-total">
            Total: R$ 0,00
        </div>
        <button class="checkout-btn" id="checkout-btn">Finalizar Pedido</button>
    </div> 

    <!-- Overlay -->
    <div class="overlay" id="overlay"></div> 

    <!-- Notificação -->
    <div class="notification" id="notification"></div> 

    <script>
        // Dados do menu
        const menuItems = [
            {
                id: 1,
                name: "Bruschetta Caprese",
                description: "Pão italiano, tomate fresco, manjericão e mussarela de búfala",
                price: 32.90,
                category: "entradas",
                image: "https://images.unsplash.com/photo-1572695157366-5e585ab2b69f?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=2070&q=80"
            },
            {
                id: 2,
                name: "Carpaccio de Carne",
                description: "Filé mignon fatiado, rúcula, lascas de parmesão e molho mostarda",
                price: 45.90,
                category: "entradas",
                image: "https://images.unsplash.com/photo-1611143669185-af224c5e96a2?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=2066&q=80"
            },
            {
                id: 3,
                name: "Risotto de Funghi",
                description: "Arroz arbóreo, mix de cogumelos frescos, vinho branco e parmesão",
                price: 68.90,
                category: "principais",
                image: "https://images.unsplash.com/photo-1534422298391-e4f8c172dddb?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=2069&q=80"
            },
            {
                id: 4,
                name: "Filé Mignon ao Molho Madeira",
                description: "Filé mignon grelhado, molho madeira, purê de batata e legumes",
                price: 89.90,
                category: "principais",
                image: "https://images.unsplash.com/photo-1600891964092-4316c288032e?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=2070&q=80"
            },
            {
                id: 5,
                name: "Tiramisu",
                description: "Sobremesa italiana com café, mascarpone e cacau",
                price: 28.90,
                category: "sobremesas",
                image: "https://images.unsplash.com/photo-1571877227200-a0d98ea607e9?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=2070&q=80"
            },
            {
                id: 6,
                name: "Petit Gateau",
                description: "Bolo de chocolate com recheio cremoso, sorvete de creme",
                price: 32.90,
                category: "sobremesas",
                image: "https://images.unsplash.com/photo-1624353365286-3f8d62daad51?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=2070&q=80"
            },
            {
                id: 7,
                name: "Vinho Tinto Casa",
                description: "Taça de vinho tinto da casa",
                price: 22.90,
                category: "bebidas",
                image: "https://images.unsplash.com/photo-1510812431401-41d2bd2722f3?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=2070&q=80"
            },
            {
                id: 8,
                name: "Coquetel da Casa",
                description: "Coquetel especial com frutas vermelhas e espumante",
                price: 28.90,
                category: "bebidas",
                image: "https://images.unsplash.com/photo-1536935338788-846bb9981813?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=2072&q=80"
        &n
