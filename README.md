```html
<!DOCTYPE html>
<html lang="pt-BR" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>SERVE ARTS — A serviço do Reino | Streetwear Cristão</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Inter, Space Grotesk, Permanent Marker & Caveat (para estética streetwear/script) -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Caveat:wght@700&family=Inter:wght@400;500;600;700;800;900&family=Permanent+Marker&family=Space+Grotesk:wght@500;700&display=swap" rel="stylesheet">
    
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        cream: '#FBF3C6',
                        ink: '#131313',
                        gold: '#D4AF37',
                        goldDark: '#B59224',
                        asphalt: '#262626',
                    },
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                        display: ['Space Grotesk', 'sans-serif'],
                        script: ['Caveat', 'cursive'],
                        street: ['Permanent Marker', 'cursive'],
                    },
                    boxShadow: {
                        'brutal': '4px 4px 0px #131313',
                        'brutal-lg': '8px 8px 0px #131313',
                        'brutal-gold': '4px 4px 0px #D4AF37',
                    }
                }
            }
        }
    </script>
    <style>
        /* Estilos customizados para identidade streetwear */
        body {
            background-color: #FBF3C6;
            color: #131313;
            overflow-x: hidden;
        }
        /* Efeito de textura granulada sutil no fundo */
        .noise-bg {
            background-image: radial-gradient(#131313 0.65px, transparent 0.65px);
            background-size: 24px 24px;
            background-position: 0 0;
        }
        /* Animação do letreiro contínuo (Marquee) */
        @keyframes marquee {
            0% { transform: translateX(0%); }
            100% { transform: translateX(-50%); }
        }
        .animate-marquee {
            display: flex;
            width: max-content;
            animation: marquee 24s linear infinite;
        }
        .animate-marquee:hover {
            animation-play-state: paused;
        }
        /* Barra de rolagem estilizada */
        ::-webkit-scrollbar {
            width: 8px;
        }
        ::-webkit-scrollbar-track {
            background: #FBF3C6;
        }
        ::-webkit-scrollbar-thumb {
            background: #131313;
            border-radius: 9999px;
        }
    </style>
</head>
<body class="font-sans antialiased selection:bg-ink selection:text-cream">

    <!-- ================= CABEÇALHO FIXO ================= -->
    <header class="fixed top-0 left-0 right-0 z-40 bg-cream/95 backdrop-blur-md border-b-2 border-ink">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
            
            <!-- Logotipo SERVE ARTS SVG Nítido com Coroa Rabiscada -->
            <a href="#" class="flex items-center group focus:outline-none" aria-label="SERVE ARTS Início">
                <svg class="h-12 sm:h-14 w-auto transition-transform duration-300 group-hover:scale-105" viewBox="0 0 260 95" fill="none" xmlns="http://www.w3.org/2000/svg">
                    <!-- Respingos de tinta -->
                    <circle cx="22" cy="30" r="2.2" fill="#131313"/>
                    <circle cx="15" cy="48" r="1.5" fill="#131313"/>
                    <circle cx="238" cy="65" r="2.5" fill="#131313"/>
                    <circle cx="225" cy="78" r="1.6" fill="#131313"/>
                    <circle cx="72" cy="18" r="1.4" fill="#131313"/>
                    <!-- Coroa Rabiscada no topo esquerdo -->
                    <path d="M26 39L19 19L34 29L43 13L53 28L67 16L60 36" stroke="#131313" stroke-width="3.2" stroke-linecap="round" stroke-linejoin="round"/>
                    <path d="M28 41C38 37 50 36 59 38" stroke="#131313" stroke-width="3" stroke-linecap="round"/>
                    <!-- Sombra preta estilo throw-up/bubble -->
                    <rect x="26" y="37" width="194" height="36" rx="14" fill="#131313"/>
                    <text x="33" y="64" fill="#131313" stroke="#131313" stroke-width="8" stroke-linejoin="round" font-family="'Inter', sans-serif" font-weight="900" font-size="34" letter-spacing="1">SERVE</text>
                    <!-- Letras SERVE brancas com contorno -->
                    <text x="31" y="62" fill="#FFFFFF" stroke="#131313" stroke-width="2.5" stroke-linejoin="round" font-family="'Inter', sans-serif" font-weight="900" font-size="34" letter-spacing="1">SERVE</text>
                    <!-- Assinatura "arts" script no canto inferior direito -->
                    <rect x="166" y="54" width="66" height="26" rx="10" fill="#131313"/>
                    <text x="173" y="74" fill="#FFFFFF" font-family="'Caveat', cursive" font-weight="700" font-size="30">arts</text>
                    <!-- Subtítulo "a serviço do Reino" -->
                    <text x="48" y="83" fill="#131313" font-family="'Space Grotesk', sans-serif" font-weight="700" font-size="11.5" letter-spacing="0.8">a serviço do Reino</text>
                </svg>
            </a>

            <!-- Navegação Desktop -->
            <nav class="hidden md:flex items-center gap-8 font-display font-bold text-sm uppercase tracking-wider">
                <a href="#drop-atual" class="hover:text-goldDark transition-colors py-1 border-b-2 border-transparent hover:border-ink">Drop Atual</a>
                <a href="#manifesto" class="hover:text-goldDark transition-colors py-1 border-b-2 border-transparent hover:border-ink">Sobre a Marca</a>
                <a href="#tabela-medidas" class="hover:text-goldDark transition-colors py-1 border-b-2 border-transparent hover:border-ink">Tabela de Medidas</a>
                <a href="#contato" class="hover:text-goldDark transition-colors py-1 border-b-2 border-transparent hover:border-ink">Contato</a>
            </nav>

            <!-- Botão Carrinho + Menu Mobile -->
            <div class="flex items-center gap-3">
                <button onclick="toggleCart()" class="relative flex items-center gap-2 bg-ink text-cream px-4 py-2.5 rounded-full font-display font-bold text-xs sm:text-sm uppercase tracking-wider hover:bg-asphalt transition-all shadow-brutal-gold active:translate-y-0.5 cursor-pointer" aria-label="Abrir Carrinho">
                    <svg class="w-5 h-5 text-gold" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M16 11V7a4 4 0 00-8 0v4M5 9h14l1 12H4L5 9z" />
                    </svg>
                    <span class="hidden sm:inline">Sacola</span>
                    <span id="cart-badge" class="bg-gold text-ink text-xs font-black w-5 h-5 rounded-full flex items-center justify-center">0</span>
                </button>

                <!-- Botão Hamburger Mobile -->
                <button onclick="toggleMobileMenu()" class="md:hidden p-2.5 rounded-xl border-2 border-ink bg-white text-ink hover:bg-ink hover:text-cream transition-colors" aria-label="Menu">
                    <svg id="menu-icon" class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M4 6h16M4 12h16M4 18h16" />
                    </svg>
                </button>
            </div>
        </div>

        <!-- Menu Mobile Dropdown -->
        <div id="mobile-menu" class="hidden md:hidden bg-cream border-t-2 border-ink px-4 py-5 space-y-3 shadow-xl">
            <a href="#drop-atual" onclick="toggleMobileMenu()" class="block font-display font-bold text-base uppercase tracking-wider py-2 px-3 rounded-xl hover:bg-ink hover:text-cream transition-colors">Drop Atual</a>
            <a href="#manifesto" onclick="toggleMobileMenu()" class="block font-display font-bold text-base uppercase tracking-wider py-2 px-3 rounded-xl hover:bg-ink hover:text-cream transition-colors">Sobre a Marca</a>
            <a href="#tabela-medidas" onclick="toggleMobileMenu()" class="block font-display font-bold text-base uppercase tracking-wider py-2 px-3 rounded-xl hover:bg-ink hover:text-cream transition-colors">Tabela de Medidas</a>
            <a href="#contato" onclick="toggleMobileMenu()" class="block font-display font-bold text-base uppercase tracking-wider py-2 px-3 rounded-xl hover:bg-ink hover:text-cream transition-colors">Contato</a>
        </div>
    </header>

    <!-- ================= SEÇÃO HERO ================= -->
    <section class="relative pt-28 pb-16 sm:pt-36 sm:pb-24 noise-bg border-b-2 border-ink overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-10 lg:gap-8 items-center">
                
                <!-- Coluna de Texto Hero -->
                <div class="lg:col-span-7 space-y-6 text-left">
                    <div class="inline-flex items-center gap-2 bg-ink text-cream px-4 py-1.5 rounded-full text-xs sm:text-sm font-display font-bold uppercase tracking-widest shadow-brutal-gold">
                        <span class="w-2 h-2 rounded-full bg-gold animate-pulse"></span>
                        Drop Oficial • A serviço do Reino
                    </div>

                    <h1 class="font-display font-black text-5xl sm:text-6xl lg:text-7xl uppercase tracking-tight leading-[0.95] text-ink">
                        VISTA SEU <br>
                        <span class="relative inline-block mt-1">
                            <span class="relative z-10 text-white px-3 py-1 bg-ink rounded-2xl inline-block transform -rotate-1 border-2 border-ink shadow-brutal-gold">PROPÓSITO.</span>
                        </span>
                    </h1>

                    <p class="text-base sm:text-lg text-ink/85 max-w-xl font-medium leading-relaxed">
                        Streetwear cristão autoral com estética urbana de verdade. Peças criadas para levar a mensagem do Reino das ruas ao dia a dia, sem clichês e com acabamento premium.
                    </p>

                    <div class="flex flex-wrap items-center gap-4 pt-2">
                        <a href="#drop-atual" class="inline-flex items-center justify-center gap-3 bg-ink text-cream hover:bg-asphalt font-display font-bold text-sm sm:text-base uppercase tracking-wider px-8 py-4 rounded-2xl border-2 border-ink shadow-brutal-gold transition-all hover:-translate-y-0.5">
                            EXPLORAR DROP
                            <svg class="w-5 h-5 text-gold" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M17 8l4 4m0 0l-4 4m4-4H3" />
                            </svg>
                        </a>
                        <a href="#tabela-medidas" class="inline-flex items-center justify-center bg-white text-ink hover:bg-cream font-display font-bold text-sm sm:text-base uppercase tracking-wider px-6 py-4 rounded-2xl border-2 border-ink shadow-brutal transition-all hover:-translate-y-0.5">
                            Guia de Tamanhos
                        </a>
                    </div>

                    <!-- Selos rápidos -->
                    <div class="grid grid-cols-3 gap-4 pt-6 border-t-2 border-ink/15 max-w-lg">
                        <div>
                            <p class="font-display font-black text-xl sm:text-2xl text-ink">100%</p>
                            <p class="text-xs font-semibold text-ink/75 uppercase">Algodão Premium</p>
                        </div>
                        <div>
                            <p class="font-display font-black text-xl sm:text-2xl text-ink">AUTORAL</p>
                            <p class="text-xs font-semibold text-ink/75 uppercase">Estampas Exclusivas</p>
                        </div>
                        <div>
                            <p class="font-display font-black text-xl sm:text-2xl text-ink">DIRECT</p>
                            <p class="text-xs font-semibold text-ink/75 uppercase">Pedido via WhatsApp</p>
                        </div>
                    </div>
                </div>

                <!-- Coluna Visual Hero (Composição Editorial com as Fotos Reais) -->
                <div class="lg:col-span-5 relative">
                    <div class="relative mx-auto max-w-md lg:max-w-none">
                        <!-- Card principal -->
                        <div class="relative rounded-3xl overflow-hidden border-2 border-ink bg-white shadow-brutal-lg">
                            <img src="1000549443.jpg" onerror="this.src='https://placehold.co/600x600/2b1e16/FBF3C6?text=SERVE+ARTS+DROP'" alt="Coleção SERVE ARTS Streetwear" class="w-full h-[380px] sm:h-[440px] object-cover object-center">
                            <div class="absolute bottom-4 left-4 right-4 bg-ink/95 backdrop-blur-sm text-cream p-4 rounded-2xl border border-gold/40 flex items-center justify-between">
                                <div>
                                    <span class="text-[11px] font-bold uppercase tracking-widest text-gold block">Destaque do Drop</span>
                                    <p class="font-display font-bold text-sm sm:text-base">Vivendo como Luz em Meio às Trevas</p>
                                </div>
                                <span class="bg-gold text-ink font-display font-black text-sm px-3 py-1.5 rounded-xl">R$ 70</span>
                            </div>
                        </div>

                        <!-- Badge flutuante com coroa rabiscada -->
                        <div class="hidden sm:flex absolute -top-5 -right-5 bg-gold text-ink border-2 border-ink rounded-2xl p-3 shadow-brutal items-center gap-2 transform rotate-3">
                            <svg class="w-7 h-7" viewBox="0 0 60 45" fill="none">
                                <path d="M8 34L4 12L19 23L30 7L41 23L56 11L50 34H8Z" stroke="#131313" stroke-width="4" stroke-linecap="round" stroke-linejoin="round"/>
                            </svg>
                            <div class="leading-tight">
                                <span class="block font-display font-black text-xs uppercase">Criada para</span>
                                <span class="block font-script font-bold text-lg">servir.</span>
                            </div>
                        </div>
                    </div>
                </div>

            </div>
        </div>
    </section>

    <!-- ================= FAIXA MARQUEE STREETWEAR ================= -->
    <div class="bg-ink text-cream py-3.5 border-b-2 border-ink overflow-hidden select-none">
        <div class="animate-marquee flex items-center gap-8 font-display font-bold text-xs sm:text-sm uppercase tracking-widest">
            <span class="flex items-center gap-3"><span class="text-gold">★</span> SERVE ARTS — A SERVIÇO DO REINO</span>
            <span class="flex items-center gap-3"><span class="text-gold">★</span> STREETWEAR CRISTÃO AUTORAL</span>
            <span class="flex items-center gap-3"><span class="text-gold">★</span> CRIADA PARA SERVIR. FEITA PARA DURAR.</span>
            <span class="flex items-center gap-3"><span class="text-gold">★</span> ENVIO PARA TODO O BRASIL</span>
            <span class="flex items-center gap-3"><span class="text-gold">★</span> SERVE ARTS — A SERVIÇO DO REINO</span>
            <span class="flex items-center gap-3"><span class="text-gold">★</span> STREETWEAR CRISTÃO AUTORAL</span>
            <span class="flex items-center gap-3"><span class="text-gold">★</span> CRIADA PARA SERVIR. FEITA PARA DURAR.</span>
            <span class="flex items-center gap-3"><span class="text-gold">★</span> ENVIO PARA TODO O BRASIL</span>
        </div>
    </div>

    <!-- ================= VITRINE INTERATIVA — DROP ATUAL ================= -->
    <section id="drop-atual" class="py-16 sm:py-24 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex flex-col md:flex-row md:items-end justify-between mb-12 gap-4">
            <div>
                <span class="inline-block bg-gold/30 border border-ink text-ink font-display font-bold text-xs uppercase tracking-widest px-3 py-1 rounded-full mb-3">
                    Coleção Oficial
                </span>
                <h2 class="font-display font-black text-3xl sm:text-5xl uppercase tracking-tight text-ink">
                    DROP ATUAL
                </h2>
            </div>
            <p class="text-sm sm:text-base text-ink/80 max-w-md font-medium">
                Selecione o tamanho desejado, clique na foto para ampliar os detalhes da estampa e adicione suas peças à sacola.
            </p>
        </div>

        <!-- Grid dos 3 Produtos Reais -->
        <div id="products-grid" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <!-- Os cards serão renderizados via JavaScript para controle completo de tamanho e modal -->
        </div>
    </section>

    <!-- ================= TABELA DE MEDIDAS ================= -->
    <section id="tabela-medidas" class="py-16 sm:py-20 bg-white border-y-2 border-ink">
        <div class="max-w-5xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center max-w-2xl mx-auto mb-10">
                <span class="inline-block bg-cream border-2 border-ink text-ink font-display font-bold text-xs uppercase tracking-widest px-3.5 py-1 rounded-full mb-3 shadow-brutal">
                    Caimento Streetwear
                </span>
                <h2 class="font-display font-black text-3xl sm:text-4xl uppercase tracking-tight text-ink">
                    TABELA DE MEDIDAS
                </h2>
                <p class="text-sm sm:text-base text-ink/75 mt-2 font-medium">
                    Modelagem <strong>Streetwear Regular / Boxy</strong> com gola ribana estruturada. Para um visual mais oversized, recomendamos escolher 1 tamanho acima do habitual.
                </p>
            </div>

            <div class="bg-cream rounded-3xl border-2 border-ink shadow-brutal-lg overflow-hidden">
                <div class="overflow-x-auto">
                    <table class="w-full text-left border-collapse">
                        <thead>
                            <tr class="bg-ink text-cream font-display uppercase text-xs sm:text-sm tracking-wider">
                                <th class="py-4 px-6">Tamanho</th>
                                <th class="py-4 px-6">Largura (Tórax)</th>
                                <th class="py-4 px-6">Comprimento</th>
                                <th class="py-4 px-6">Manga</th>
                                <th class="py-4 px-6">Sugestão de Fit</th>
                            </tr>
                        </thead>
                        <tbody class="divide-y-2 divide-ink/15 font-medium text-sm sm:text-base">
                            <tr class="hover:bg-gold/15 transition-colors">
                                <td class="py-4 px-6 font-display font-black text-lg">P</td>
                                <td class="py-4 px-6">52 cm</td>
                                <td class="py-4 px-6">70 cm</td>
                                <td class="py-4 px-6">21 cm</td>
                                <td class="py-4 px-6 text-xs sm:text-sm text-ink/80">Ajustado / Regular</td>
                            </tr>
                            <tr class="hover:bg-gold/15 transition-colors">
                                <td class="py-4```html
<!DOCTYPE html>
<html lang="pt-BR" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>SERVE ARTS — A serviço do Reino | Streetwear Cristão</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Inter, Space Grotesk, Permanent Marker & Caveat (para estética streetwear/script) -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Caveat:wght@700&family=Inter:wght@400;500;600;700;800;900&family=Permanent+Marker&family=Space+Grotesk:wght@500;700&display=swap" rel="stylesheet">
    
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        cream: '#FBF3C6',
                        ink: '#131313',
                        gold: '#D4AF37',
                        goldDark: '#B59224',
                        asphalt: '#262626',
                    },
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                        display: ['Space Grotesk', 'sans-serif'],
                        script: ['Caveat', 'cursive'],
                        street: ['Permanent Marker', 'cursive'],
                    },
                    boxShadow: {
                        'brutal': '4px 4px 0px #131313',
                        'brutal-lg': '8px 8px 0px #131313',
                        'brutal-gold': '4px 4px 0px #D4AF37',
                    }
                }
            }
        }
    </script>
    <style>
        /* Estilos customizados para identidade streetwear */
        body {
            background-color: #FBF3C6;
            color: #131313;
            overflow-x: hidden;
        }
        /* Efeito de textura granulada sutil no fundo */
        .noise-bg {
            background-image: radial-gradient(#131313 0.65px, transparent 0.65px);
            background-size: 24px 24px;
            background-position: 0 0;
        }
        /* Animação do letreiro contínuo (Marquee) */
        @keyframes marquee {
            0% { transform: translateX(0%); }
            100% { transform: translateX(-50%); }
        }
        .animate-marquee {
            display: flex;
            width: max-content;
            animation: marquee 24s linear infinite;
        }
        .animate-marquee:hover {
            animation-play-state: paused;
        }
        /* Barra de rolagem estilizada */
        ::-webkit-scrollbar {
            width: 8px;
        }
        ::-webkit-scrollbar-track {
            background: #FBF3C6;
        }
        ::-webkit-scrollbar-thumb {
            background: #131313;
            border-radius: 9999px;
        }
    </style>
</head>
<body class="font-sans antialiased selection:bg-ink selection:text-cream">

    <!-- ================= CABEÇALHO FIXO ================= -->
    <header class="fixed top-0 left-0 right-0 z-40 bg-cream/95 backdrop-blur-md border-b-2 border-ink">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
            
            <!-- Logotipo SERVE ARTS SVG Nítido com Coroa Rabiscada -->
            <a href="#" class="flex items-center group focus:outline-none" aria-label="SERVE ARTS Início">
                <svg class="h-12 sm:h-14 w-auto transition-transform duration-300 group-hover:scale-105" viewBox="0 0 260 95" fill="none" xmlns="http://www.w3.org/2000/svg">
                    <!-- Respingos de tinta -->
                    <circle cx="22" cy="30" r="2.2" fill="#131313"/>
                    <circle cx="15" cy="48" r="1.5" fill="#131313"/>
                    <circle cx="238" cy="65" r="2.5" fill="#131313"/>
                    <circle cx="225" cy="78" r="1.6" fill="#131313"/>
                    <circle cx="72" cy="18" r="1.4" fill="#131313"/>
                    <!-- Coroa Rabiscada no topo esquerdo -->
                    <path d="M26 39L19 19L34 29L43 13L53 28L67 16L60 36" stroke="#131313" stroke-width="3.2" stroke-linecap="round" stroke-linejoin="round"/>
                    <path d="M28 41C38 37 50 36 59 38" stroke="#131313" stroke-width="3" stroke-linecap="round"/>
                    <!-- Sombra preta estilo throw-up/bubble -->
                    <rect x="26" y="37" width="194" height="36" rx="14" fill="#131313"/>
                    <text x="33" y="64" fill="#131313" stroke="#131313" stroke-width="8" stroke-linejoin="round" font-family="'Inter', sans-serif" font-weight="900" font-size="34" letter-spacing="1">SERVE</text>
                    <!-- Letras SERVE brancas com contorno -->
                    <text x="31" y="62" fill="#FFFFFF" stroke="#131313" stroke-width="2.5" stroke-linejoin="round" font-family="'Inter', sans-serif" font-weight="900" font-size="34" letter-spacing="1">SERVE</text>
                    <!-- Assinatura "arts" script no canto inferior direito -->
                    <rect x="166" y="54" width="66" height="26" rx="10" fill="#131313"/>
                    <text x="173" y="74" fill="#FFFFFF" font-family="'Caveat', cursive" font-weight="700" font-size="30">arts</text>
                    <!-- Subtítulo "a serviço do Reino" -->
                    <text x="48" y="83" fill="#131313" font-family="'Space Grotesk', sans-serif" font-weight="700" font-size="11.5" letter-spacing="0.8">a serviço do Reino</text>
                </svg>
            </a>

            <!-- Navegação Desktop -->
            <nav class="hidden md:flex items-center gap-8 font-display font-bold text-sm uppercase tracking-wider">
                <a href="#drop-atual" class="hover:text-goldDark transition-colors py-1 border-b-2 border-transparent hover:border-ink">Drop Atual</a>
                <a href="#manifesto" class="hover:text-goldDark transition-colors py-1 border-b-2 border-transparent hover:border-ink">Sobre a Marca</a>
                <a href="#tabela-medidas" class="hover:text-goldDark transition-colors py-1 border-b-2 border-transparent hover:border-ink">Tabela de Medidas</a>
                <a href="#contato" class="hover:text-goldDark transition-colors py-1 border-b-2 border-transparent hover:border-ink">Contato</a>
            </nav>

            <!-- Botão Carrinho + Menu Mobile -->
            <div class="flex items-center gap-3">
                <button onclick="toggleCart()" class="relative flex items-center gap-2 bg-ink text-cream px-4 py-2.5 rounded-full font-display font-bold text-xs sm:text-sm uppercase tracking-wider hover:bg-asphalt transition-all shadow-brutal-gold active:translate-y-0.5 cursor-pointer" aria-label="Abrir Carrinho">
                    <svg class="w-5 h-5 text-gold" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M16 11V7a4 4 0 00-8 0v4M5 9h14l1 12H4L5 9z" />
                    </svg>
                    <span class="hidden sm:inline">Sacola</span>
                    <span id="cart-badge" class="bg-gold text-ink text-xs font-black w-5 h-5 rounded-full flex items-center justify-center">0</span>
                </button>

                <!-- Botão Hamburger Mobile -->
                <button onclick="toggleMobileMenu()" class="md:hidden p-2.5 rounded-xl border-2 border-ink bg-white text-ink hover:bg-ink hover:text-cream transition-colors" aria-label="Menu">
                    <svg id="menu-icon" class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M4 6h16M4 12h16M4 18h16" />
                    </svg>
                </button>
            </div>
        </div>

        <!-- Menu Mobile Dropdown -->
        <div id="mobile-menu" class="hidden md:hidden bg-cream border-t-2 border-ink px-4 py-5 space-y-3 shadow-xl">
            <a href="#drop-atual" onclick="toggleMobileMenu()" class="block font-display font-bold text-base uppercase tracking-wider py-2 px-3 rounded-xl hover:bg-ink hover:text-cream transition-colors">Drop Atual</a>
            <a href="#manifesto" onclick="toggleMobileMenu()" class="block font-display font-bold text-base uppercase tracking-wider py-2 px-3 rounded-xl hover:bg-ink hover:text-cream transition-colors">Sobre a Marca</a>
            <a href="#tabela-medidas" onclick="toggleMobileMenu()" class="block font-display font-bold text-base uppercase tracking-wider py-2 px-3 rounded-xl hover:bg-ink hover:text-cream transition-colors">Tabela de Medidas</a>
            <a href="#contato" onclick="toggleMobileMenu()" class="block font-display font-bold text-base uppercase tracking-wider py-2 px-3 rounded-xl hover:bg-ink hover:text-cream transition-colors">Contato</a>
        </div>
    </header>

    <!-- ================= SEÇÃO HERO ================= -->
    <section class="relative pt-28 pb-16 sm:pt-36 sm:pb-24 noise-bg border-b-2 border-ink overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-10 lg:gap-8 items-center">
                
                <!-- Coluna de Texto Hero -->
                <div class="lg:col-span-7 space-y-6 text-left">
                    <div class="inline-flex items-center gap-2 bg-ink text-cream px-4 py-1.5 rounded-full text-xs sm:text-sm font-display font-bold uppercase tracking-widest shadow-brutal-gold">
                        <span class="w-2 h-2 rounded-full bg-gold animate-pulse"></span>
                        Drop Oficial • A serviço do Reino
                    </div>

                    <h1 class="font-display font-black text-5xl sm:text-6xl lg:text-7xl uppercase tracking-tight leading-[0.95] text-ink">
                        VISTA SEU <br>
                        <span class="relative inline-block mt-1">
                            <span class="relative z-10 text-white px-3 py-1 bg-ink rounded-2xl inline-block transform -rotate-1 border-2 border-ink shadow-brutal-gold">PROPÓSITO.</span>
                        </span>
                    </h1>

                    <p class="text-base sm:text-lg text-ink/85 max-w-xl font-medium leading-relaxed">
                        Streetwear cristão autoral com estética urbana de verdade. Peças criadas para levar a mensagem do Reino das ruas ao dia a dia, sem clichês e com acabamento premium.
                    </p>

                    <div class="flex flex-wrap items-center gap-4 pt-2">
                        <a href="#drop-atual" class="inline-flex items-center justify-center gap-3 bg-ink text-cream hover:bg-asphalt font-display font-bold text-sm sm:text-base uppercase tracking-wider px-8 py-4 rounded-2xl border-2 border-ink shadow-brutal-gold transition-all hover:-translate-y-0.5">
                            EXPLORAR DROP
                            <svg class="w-5 h-5 text-gold" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M17 8l4 4m0 0l-4 4m4-4H3" />
                            </svg>
                        </a>
                        <a href="#tabela-medidas" class="inline-flex items-center justify-center bg-white text-ink hover:bg-cream font-display font-bold text-sm sm:text-base uppercase tracking-wider px-6 py-4 rounded-2xl border-2 border-ink shadow-brutal transition-all hover:-translate-y-0.5">
                            Guia de Tamanhos
                        </a>
                    </div>

                    <!-- Selos rápidos -->
                    <div class="grid grid-cols-3 gap-4 pt-6 border-t-2 border-ink/15 max-w-lg">
                        <div>
                            <p class="font-display font-black text-xl sm:text-2xl text-ink">100%</p>
                            <p class="text-xs font-semibold text-ink/75 uppercase">Algodão Premium</p>
                        </div>
                        <div>
                            <p class="font-display font-black text-xl sm:text-2xl text-ink">AUTORAL</p>
                            <p class="text-xs font-semibold text-ink/75 uppercase">Estampas Exclusivas</p>
                        </div>
                        <div>
                            <p class="font-display font-black text-xl sm:text-2xl text-ink">DIRECT</p>
                            <p class="text-xs font-semibold text-ink/75 uppercase">Pedido via WhatsApp</p>
                        </div>
                    </div>
                </div>

                <!-- Coluna Visual Hero (Composição Editorial com as Fotos Reais) -->
                <div class="lg:col-span-5 relative">
                    <div class="relative mx-auto max-w-md lg:max-w-none">
                        <!-- Card principal -->
                        <div class="relative rounded-3xl overflow-hidden border-2 border-ink bg-white shadow-brutal-lg">
                            <img src="1000549443.jpg" onerror="this.src='https://placehold.co/600x600/2b1e16/FBF3C6?text=SERVE+ARTS+DROP'" alt="Coleção SERVE ARTS Streetwear" class="w-full h-[380px] sm:h-[440px] object-cover object-center">
                            <div class="absolute bottom-4 left-4 right-4 bg-ink/95 backdrop-blur-sm text-cream p-4 rounded-2xl border border-gold/40 flex items-center justify-between">
                                <div>
                                    <span class="text-[11px] font-bold uppercase tracking-widest text-gold block">Destaque do Drop</span>
                                    <p class="font-display font-bold text-sm sm:text-base">Vivendo como Luz em Meio às Trevas</p>
                                </div>
                                <span class="bg-gold text-ink font-display font-black text-sm px-3 py-1.5 rounded-xl">R$ 70</span>
                            </div>
                        </div>

                        <!-- Badge flutuante com coroa rabiscada -->
                        <div class="hidden sm:flex absolute -top-5 -right-5 bg-gold text-ink border-2 border-ink rounded-2xl p-3 shadow-brutal items-center gap-2 transform rotate-3">
                            <svg class="w-7 h-7" viewBox="0 0 60 45" fill="none">
                                <path d="M8 34L4 12L19 23L30 7L41 23L56 11L50 34H8Z" stroke="#131313" stroke-width="4" stroke-linecap="round" stroke-linejoin="round"/>
                            </svg>
                            <div class="leading-tight">
                                <span class="block font-display font-black text-xs uppercase">Criada para</span>
                                <span class="block font-script font-bold text-lg">servir.</span>
                            </div>
                        </div>
                    </div>
                </div>

            </div>
        </div>
    </section>

    <!-- ================= FAIXA MARQUEE STREETWEAR ================= -->
    <div class="bg-ink text-cream py-3.5 border-b-2 border-ink overflow-hidden select-none">
        <div class="animate-marquee flex items-center gap-8 font-display font-bold text-xs sm:text-sm uppercase tracking-widest">
            <span class="flex items-center gap-3"><span class="text-gold">★</span> SERVE ARTS — A SERVIÇO DO REINO</span>
            <span class="flex items-center gap-3"><span class="text-gold">★</span> STREETWEAR CRISTÃO AUTORAL</span>
            <span class="flex items-center gap-3"><span class="text-gold">★</span> CRIADA PARA SERVIR. FEITA PARA DURAR.</span>
            <span class="flex items-center gap-3"><span class="text-gold">★</span> ENVIO PARA TODO O BRASIL</span>
            <span class="flex items-center gap-3"><span class="text-gold">★</span> SERVE ARTS — A SERVIÇO DO REINO</span>
            <span class="flex items-center gap-3"><span class="text-gold">★</span> STREETWEAR CRISTÃO AUTORAL</span>
            <span class="flex items-center gap-3"><span class="text-gold">★</span> CRIADA PARA SERVIR. FEITA PARA DURAR.</span>
            <span class="flex items-center gap-3"><span class="text-gold">★</span> ENVIO PARA TODO O BRASIL</span>
        </div>
    </div>

    <!-- ================= VITRINE INTERATIVA — DROP ATUAL ================= -->
    <section id="drop-atual" class="py-16 sm:py-24 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex flex-col md:flex-row md:items-end justify-between mb-12 gap-4">
            <div>
                <span class="inline-block bg-gold/30 border border-ink text-ink font-display font-bold text-xs uppercase tracking-widest px-3 py-1 rounded-full mb-3">
                    Coleção Oficial
                </span>
                <h2 class="font-display font-black text-3xl sm:text-5xl uppercase tracking-tight text-ink">
                    DROP ATUAL
                </h2>
            </div>
            <p class="text-sm sm:text-base text-ink/80 max-w-md font-medium">
                Selecione o tamanho desejado, clique na foto para ampliar os detalhes da estampa e adicione suas peças à sacola.
            </p>
        </div>

        <!-- Grid dos 3 Produtos Reais -->
        <div id="products-grid" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <!-- Os cards serão renderizados via JavaScript para controle completo de tamanho e modal -->
        </div>
    </section>

    <!-- ================= TABELA DE MEDIDAS ================= -->
    <section id="tabela-medidas" class="py-16 sm:py-20 bg-white border-y-2 border-ink">
        <div class="max-w-5xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center max-w-2xl mx-auto mb-10">
                <span class="inline-block bg-cream border-2 border-ink text-ink font-display font-bold text-xs uppercase tracking-widest px-3.5 py-1 rounded-full mb-3 shadow-brutal">
                    Caimento Streetwear
                </span>
                <h2 class="font-display font-black text-3xl sm:text-4xl uppercase tracking-tight text-ink">
                    TABELA DE MEDIDAS
                </h2>
                <p class="text-sm sm:text-base text-ink/75 mt-2 font-medium">
                    Modelagem <strong>Streetwear Regular / Boxy</strong> com gola ribana estruturada. Para um visual mais oversized, recomendamos escolher 1 tamanho acima do habitual.
                </p>
            </div>

            <div class="bg-cream rounded-3xl border-2 border-ink shadow-brutal-lg overflow-hidden">
                <div class="overflow-x-auto">
                    <table class="w-full text-left border-collapse">
                        <thead>
                            <tr class="bg-ink text-cream font-display uppercase text-xs sm:text-sm tracking-wider">
                                <th class="py-4 px-6">Tamanho</th>
                                <th class="py-4 px-6">Largura (Tórax)</th>
                                <th class="py-4 px-6">Comprimento</th>
                                <th class="py-4 px-6">Manga</th>
                                <th class="py-4 px-6">Sugestão de Fit</th>
                            </tr>
                        </thead>
                        <tbody class="divide-y-2 divide-ink/15 font-medium text-sm sm:text-base">
                            <tr class="hover:bg-gold/15 transition-colors">
                                <td class="py-4 px-6 font-display font-black text-lg">P</td>
                                <td class="py-4 px-6">52 cm</td>
                                <td class="py-4 px-6">70 cm</td>
                                <td class="py-4 px-6">21 cm</td>
                                <td class="py-4 px-6 text-xs sm:text-sm text-ink/80">Ajustado / Regular</td>
                            </tr>
                            <tr class="hover:bg-gold/15 transition-colors">
                                <td class="py-4                     <span class="relative z-10 text-white px-3 py-1 bg-ink rounded-2xl inline-block transform -rotate-1 border-2 border-ink shadow-brutal-gold">PROPÓSITO.</span>
                        </span>
                    </h1>

                    <p class="text-base sm:text-lg text-ink/85 max-w-xl font-medium leading-relaxed">
                        Streetwear cristão autoral com estética urbana de verdade. Peças criadas para levar a mensagem do Reino das ruas ao dia a dia, sem clichês e com acabamento premium.
                    </p>

                    <div class="flex flex-wrap items-center gap-4 pt-2">
                        <a href="#drop-atual" class="inline-flex items-center justify-center gap-3 bg-ink text-cream hover:bg-asphalt font-display font-bold text-sm sm:text-base uppercase tracking-wider px-8 py-4 rounded-2xl border-2 border-ink shadow-brutal-gold transition-all hover:-translate-y-0.5">
                            EXPLORAR DROP
                            <svg class="w-5 h-5 text-gold" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M17 8l4 4m0 0l-4 4m4-4H3" />
                            </svg>
                        </a>
                        <a href="#tabela-medidas" class="inline-flex items-center justify-center bg-white text-ink hover:bg-cream font-display font-bold text-sm sm:text-base uppercase tracking-wider px-6 py-4 rounded-2xl border-2 border-ink shadow-brutal transition-all hover:-translate-y-0.5">
                            Guia de Tamanhos
                        </a>
                    </div>

                    <!-- Selos rápidos -->
                    <div class="grid grid-cols-3 gap-4 pt-6 border-t-2 border-ink/15 max-w-lg">
                        <div>
                            <p class="font-display font-black text-xl sm:text-2xl text-ink">100%</p>
                            <p class="text-xs font-semibold text-ink/75 uppercase">Algodão Premium</p>
                        </div>
                        <div>
                            <p class="font-display font-black text-xl sm:text-2xl text-ink">AUTORAL</p>
                            <p class="text-xs font-semibold text-ink/75 uppercase">Estampas Exclusivas</p>
                        </div>
                        <div>
                            <p class="font-display font-black text-xl sm:text-2xl text-ink">DIRECT</p>
                            <p class="text-xs font-semibold text-ink/75 uppercase">Pedido via WhatsApp</p>
                        </div>
                    </div>
                </div>

                <!-- Coluna Visual Hero (Composição Editorial com as Fotos Reais) -->
                <div class="lg:col-span-5 relative">
                    <div class="relative mx-auto max-w-md lg:max-w-none">
                        <!-- Card principal -->
                        <div class="relative rounded-3xl overflow-hidden border-2 border-ink bg-white shadow-brutal-lg">
                            <img src="1000549443.jpg" onerror="this.src='https://placehold.co/600x600/2b1e16/FBF3C6?text=SERVE+ARTS+DROP'" alt="Coleção SERVE ARTS Streetwear" class="w-full h-[380px] sm:h-[440px] object-cover object-center">
                            <div class="absolute bottom-4 left-4 right-4 bg-ink/95 backdrop-blur-sm text-cream p-4 rounded-2xl border border-gold/40 flex items-center justify-between">
                                <div>
                                    <span class="text-[11px] font-bold uppercase tracking-widest text-gold block">Destaque do Drop</span>
                                    <p class="font-display font-bold text-sm sm:text-base">Vivendo como Luz em Meio às Trevas</p>
                                </div>
                                <span class="bg-gold text-ink font-display font-black text-sm px-3 py-1.5 rounded-xl">R$ 70</span>
                            </div>
                        </div>

                        <!-- Badge flutuante com coroa rabiscada -->
                        <div class="hidden sm:flex absolute -top-5 -right-5 bg-gold text-ink border-2 border-ink rounded-2xl p-3 shadow-brutal items-center gap-2 transform rotate-3">
                            <svg class="w-7 h-7" viewBox="0 0 60 45" fill="none">
                                <path d="M8 34L4 12L19 23L30 7L41 23L56 11L50 34H8Z" stroke="#131313" stroke-width="4" stroke-linecap="round" stroke-linejoin="round"/>
                            </svg>
                            <div class="leading-tight">
                                <span class="block font-display font-black text-xs uppercase">Criada para</span>
                                <span class="block font-script font-bold text-lg">servir.</span>
                            </div>
                        </div>
                    </div>
                </div>

            </div>
        </div>
    </section>

    <!-- ================= FAIXA MARQUEE STREETWEAR ================= -->
    <div class="bg-ink text-cream py-3.5 border-b-2 border-ink overflow-hidden select-none">
        <div class="animate-marquee flex items-center gap-8 font-display font-bold text-xs sm:text-sm uppercase tracking-widest">
            <span class="flex items-center gap-3"><span class="text-gold">★</span> SERVE ARTS — A SERVIÇO DO REINO</span>
            <span class="flex items-center gap-3"><span class="text-gold">★</span> STREETWEAR CRISTÃO AUTORAL</span>
            <span class="flex items-center gap-3"><span class="text-gold">★</span> CRIADA PARA SERVIR. FEITA PARA DURAR.</span>
            <span class="flex items-center gap-3"><span class="text-gold">★</span> ENVIO PARA TODO O BRASIL</span>
            <span class="flex items-center gap-3"><span class="text-gold">★</span> SERVE ARTS — A SERVIÇO DO REINO</span>
            <span class="flex items-center gap-3"><span class="text-gold">★</span> STREETWEAR CRISTÃO AUTORAL</span>
            <span class="flex items-center gap-3"><span class="text-gold">★</span> CRIADA PARA SERVIR. FEITA PARA DURAR.</span>
            <span class="flex items-center gap-3"><span class="text-gold">★</span> ENVIO PARA TODO O BRASIL</span>
        </div>
    </div>

    <!-- ================= VITRINE INTERATIVA — DROP ATUAL ================= -->
    <section id="drop-atual" class="py-16 sm:py-24 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex flex-col md:flex-row md:items-end justify-between mb-12 gap-4">
            <div>
                <span class="inline-block bg-gold/30 border border-ink text-ink font-display font-bold text-xs uppercase tracking-widest px-3 py-1 rounded-full mb-3">
                    Coleção Oficial
                </span>
                <h2 class="font-display font-black text-3xl sm:text-5xl uppercase tracking-tight text-ink">
                    DROP ATUAL
                </h2>
            </div>
            <p class="text-sm sm:text-base text-ink/80 max-w-md font-medium">
                Selecione o tamanho desejado, clique na foto para ampliar os detalhes da estampa e adicione suas peças à sacola.
            </p>
        </div>

        <!-- Grid dos 3 Produtos Reais -->
        <div id="products-grid" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <!-- Os cards serão renderizados via JavaScript para controle completo de tamanho e modal -->
        </div>
    </section>

    <!-- ================= TABELA DE MEDIDAS ================= -->
    <section id="tabela-medidas" class="py-16 sm:py-20 bg-white border-y-2 border-ink">
        <div class="max-w-5xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center max-w-2xl mx-auto mb-10">
                <span class="inline-block bg-cream border-2 border-ink text-ink font-display font-bold text-xs uppercase tracking-widest px-3.5 py-1 rounded-full mb-3 shadow-brutal">
                    Caimento Streetwear
                </span>
                <h2 class="font-display font-black text-3xl sm:text-4xl uppercase tracking-tight text-ink">
                    TABELA DE MEDIDAS
                </h2>
                <p class="text-sm sm:text-base text-ink/75 mt-2 font-medium">
                    Modelagem <strong>Streetwear Regular / Boxy</strong> com gola ribana estruturada. Para um visual mais oversized, recomendamos escolher 1 tamanho acima do habitual.
                </p>
            </div>

            <div class="bg-cream rounded-3xl border-2 border-ink shadow-brutal-lg overflow-hidden">
                <div class="overflow-x-auto">
                    <table class="w-full text-left border-collapse">
                        <thead>
                            <tr class="bg-ink text-cream font-display uppercase text-xs sm:text-sm tracking-wider">
                                <th class="py-4 px-6">Tamanho</th>
                                <th class="py-4 px-6">Largura (Tórax)</th>
                                <th class="py-4 px-6">Comprimento</th>
                                <th class="py-4 px-6">Manga</th>
                                <th class="py-4 px-6">Sugestão de Fit</th>
                            </tr>
                        </thead>
                        <tbody class="divide-y-2 divide-ink/15 font-medium text-sm sm:text-base">
                            <tr class="hover:bg-gold/15 transition-colors">
                                <td class="py-4 px-6 font-display font-black text-lg">P</td>
                                <td class="py-4 px-6">52 cm</td>
                                <td class="py-4 px-6">70 cm</td>
                                <td class="py-4 px-6">21 cm</td>
                                <td class="py-4 px-6 text-xs sm:text-sm text-ink/80">Ajustado / Regular</td>
                            </tr>
                            <tr class="hover:bg-gold/15 transition-colors">
                                <td class="py-4
