```html
<!DOCTYPE html>
<html lang="pt-BR" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>AleTransportes - Soluções em Fretes, Mudanças e Logística</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- FontAwesome para Ícones -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <!-- Google Fonts - Inter -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Inter', sans-serif;
        }
    </style>
</head>
<body class="bg-slate-50 text-slate-800 antialiased min-h-screen flex flex-col justify-between">

    <!-- Header / Nav -->
    <header class="fixed top-0 left-0 right-0 bg-white/95 backdrop-blur-md shadow-sm z-50 transition-all duration-300">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex items-center justify-between h-20">
                <!-- Logo -->
                <div class="flex items-center space-x-2">
                    <div class="bg-blue-600 text-white p-2.5 rounded-lg shadow-md flex items-center justify-center">
                        <i class="fa-solid fa-truck-fast text-xl"></i>
                    </div>
                    <div>
                        <span class="text-2xl font-black tracking-tight text-slate-900">Ale<span class="text-blue-600">Transportes</span></span>
                        <p class="text-[9px] text-slate-500 tracking-widest uppercase font-semibold">Segurança & Pontualidade</p>
                    </div>
                </div>

                <!-- Desktop Navigation -->
                <nav class="hidden md:flex items-center space-x-8">
                    <a href="#inicio" class="text-slate-600 hover:text-blue-600 font-medium transition-colors">Início</a>
                    <a href="#servicos" class="text-slate-600 hover:text-blue-600 font-medium transition-colors">Serviços</a>
                    <a href="#sobre" class="text-slate-600 hover:text-blue-600 font-medium transition-colors">Sobre Nós</a>
                    <a href="#simulador" class="text-slate-600 hover:text-blue-600 font-medium transition-colors">Simulador</a>
                    <a href="#contato" class="text-slate-600 hover:text-blue-600 font-medium transition-colors">Contato</a>
                </nav>

                <!-- Desktop CTA Button -->
                <div class="hidden md:flex items-center">
                    <a href="https://wa.me/5511966662071?text=Olá,%20gostaria%20de%20solicitar%20um%20orçamento%20de%20transporte." 
                       target="_blank" 
                       class="inline-flex items-center justify-center px-5 py-2.5 rounded-full text-sm font-semibold text-white bg-emerald-600 hover:bg-emerald-700 shadow-lg shadow-emerald-600/20 hover:shadow-emerald-700/30 transition-all transform hover:-translate-y-0.5">
                        <i class="fa-brands fa-whatsapp text-lg mr-2"></i>
                        Fazer Orçamento
                    </a>
                </div>

                <!-- Mobile menu button -->
                <div class="md:hidden">
                    <button type="button" id="mobile-menu-btn" class="text-slate-600 hover:text-blue-600 p-2 focus:outline-none" aria-label="Menu">
                        <i class="fa-solid fa-bars text-2xl" id="menu-icon"></i>
                    </button>
                </div>
            </div>
        </div>

        <!-- Mobile Menu (Hidden by default) -->
        <div class="hidden md:hidden bg-white border-t border-slate-100" id="mobile-menu">
            <div class="px-4 pt-2 pb-6 space-y-3">
                <a href="#inicio" class="block px-3 py-2.5 rounded-md text-base font-medium text-slate-700 hover:bg-slate-50 hover:text-blue-600 transition-all">Início</a>
                <a href="#servicos" class="block px-3 py-2.5 rounded-md text-base font-medium text-slate-700 hover:bg-slate-50 hover:text-blue-600 transition-all">Serviços</a>
                <a href="#sobre" class="block px-3 py-2.5 rounded-md text-base font-medium text-slate-700 hover:bg-slate-50 hover:text-blue-600 transition-all">Sobre Nós</a>
                <a href="#simulador" class="block px-3 py-2.5 rounded-md text-base font-medium text-slate-700 hover:bg-slate-50 hover:text-blue-600 transition-all">Simulador</a>
                <a href="#contato" class="block px-3 py-2.5 rounded-md text-base font-medium text-slate-700 hover:bg-slate-50 hover:text-blue-600 transition-all">Contato</a>
                <div class="pt-2 border-t border-slate-100">
                    <a href="https://wa.me/5511966662071?text=Olá,%20gostaria%20de%20solicitar%20um%20orçamento%20de%20transporte." 
                       target="_blank" 
                       class="w-full inline-flex items-center justify-center px-4 py-3 rounded-xl text-base font-semibold text-white bg-emerald-600 hover:bg-emerald-700 shadow-md transition-all">
                        <i class="fa-brands fa-whatsapp text-xl mr-2"></i>
                        Falar no WhatsApp
                    </a>
                </div>
            </div>
        </div>
    </header>

    <!-- Content Area -->
    <main class="flex-grow pt-20">
        
        <!-- Hero Section -->
        <section id="inicio" class="relative bg-gradient-to-br from-slate-900 via-blue-950 to-slate-900 text-white overflow-hidden py-20 lg:py-32">
            <!-- Background effects -->
            <div class="absolute inset-0 opacity-15 bg-[radial-gradient(#3b82f6_1px,transparent_1px)] [background-size:16px_16px]"></div>
            <div class="absolute -top-40 -right-40 w-96 h-96 bg-blue-500 rounded-full filter blur-[120px] opacity-20"></div>
            <div class="absolute -bottom-40 -left-40 w-96 h-96 bg-emerald-500 rounded-full filter blur-[120px] opacity-10"></div>

            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
                    <!-- Text Content -->
                    <div class="lg:col-span-7 space-y-6 text-center lg:text-left">
                        <span class="inline-flex items-center px-3 py-1 rounded-full text-xs font-semibold bg-blue-500/10 text-blue-400 border border-blue-500/20">
                            <i class="fa-solid fa-shield-halved mr-1.5"></i> Transporte 100% Seguro
                        </span>
                        <h1 class="text-4xl sm:text-5xl lg:text-6xl font-black tracking-tight leading-tight">
                            Levamos suas cargas com <span class="text-transparent bg-clip-text bg-gradient-to-r from-blue-400 to-emerald-400">cuidado e agilidade</span>
                        </h1>
                        <p class="text-lg text-slate-300 max-w-2xl mx-auto lg:mx-0">
                            A AleTransportes é especializada em fretes, carretos, mudanças e logística empresarial. Atendimento rápido, equipe de confiança e o melhor custo-benefício de São Paulo e região.
                        </p>
                        
                        <!-- CTA Actions -->
                        <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4 pt-4">
                            <a href="#simulador" class="w-full sm:w-auto inline-flex items-center justify-center px-8 py-4 rounded-xl text-base font-bold text-white bg-blue-600 hover:bg-blue-500 shadow-xl shadow-blue-600/20 transition-all transform hover:-translate-y-0.5">
                                <i class="fa-solid fa-calculator mr-2"></i>
                                Calcular Frete
                            </a>
                            <a href="#servicos" class="w-full sm:w-auto inline-flex items-center justify-center px-8 py-4 rounded-xl text-base font-bold text-slate-300 hover:text-white bg-white/5 hover:bg-white/10 border border-white/10 hover:border-white/20 transition-all">
                                Nossos Serviços
                            </a>
                        </div>

                        <!-- Quick Badges -->
                        <div class="grid grid-cols-3 gap-4 pt-8 border-t border-slate-800 text-center lg:text-left">
                            <div>
                                <h3 class="text-2xl sm:text-3xl font-bold text-white">100%</h3>
                                <p class="text-xs sm:text-sm text-slate-400">Segurança & Cuidado</p>
                            </div>
                            <div>
                                <h3 class="text-2xl sm:text-3xl font-bold text-white">Rápido</h3>
                                <p class="text-xs sm:text-sm text-slate-400">Suporte Dedicado</p>
                            </div>
                            <div>
                                <h3 class="text-2xl sm:text-3xl font-bold text-white">Pontual</h3>
                                <p class="text-xs sm:text-sm text-slate-400">Compromisso com Prazo</p>
                            </div>
                        </div>
                    </div>

                    <!-- Image / Illustration Card -->
                    <div class="lg:col-span-5">
                        <div class="bg-gradient-to-br from-slate-800/80 to-slate-900/80 p-6 rounded-2xl border border-slate-700/50 shadow-2xl backdrop-blur-sm">
                            <div class="flex items-center justify-between border-b border-slate-700/50 pb-4 mb-6">
                                <div class="flex items-center space-x-2">
                                    <div class="w-3 h-3 rounded-full bg-red-500"></div>
                                    <div class="w-3 h-3 rounded-full bg-yellow-500"></div>
                                    <div class="w-3 h-3 rounded-full bg-green-500"></div>
                                </div>
                                <span class="text-xs text-slate-400 font-mono">rastreamento_ativo.py</span>
                            </div>
                            
                            <!-- Visual info cards -->
                            <div class="space-y-4">
                                <div class="bg-slate-800/50 p-4 rounded-xl border border-slate-700/30 flex items-center space-x-4">
                                    <div class="bg-blue-500/20 text-blue-400 p-3 rounded-lg">
                                        <i class="fa-solid fa-route text-xl"></i>
                                    </div>
                                    <div>
                                        <p class="text-xs text-slate-400">Origem → Destino</p>
                                        <p class="text-sm font-semibold text-white">Segurança de Ponta a Ponta</p>
                                    </div>
                                </div>

                                <div class="bg-slate-800/50 p-4 rounded-xl border border-slate-700/30 flex items-center space-x-4">
                                    <div class="bg-emerald-500/20 text-emerald-400 p-3 rounded-lg">
                                        <i class="fa-solid fa-box-open text-xl"></i>
                                    </div>
                                    <div>
                                        <p class="text-xs text-slate-400">Tipo de Carga</p>
                                        <p class="text-sm font-semibold text-white">Frágil, Pesada ou Residencial</p>
                                    </div>
                                </div>

                                <div class="bg-slate-800/50 p-4 rounded-xl border border-slate-700/30 flex items-center space-x-4">
                                    <div class="bg-amber-500/20 text-amber-400 p-3 rounded-lg">
                                        <i class="fa-solid fa-clock text-xl"></i>
                                    </div>
                                    <div>
                                        <p class="text-xs text-slate-400">Atendimento</p>
                                        <p class="text-sm font-semibold text-white">Fale Conosco pelo WhatsApp</p>
                                    </div>
                                </div>
                            </div>
                            
                            <!-- Small Quick Quote Badge -->
                            <div class="mt-6 bg-blue-600/20 border border-blue-500/30 rounded-xl p-4 text-center">
                                <span class="text-xs text-blue-300 font-medium block mb-1">Precisa falar com o Alexandre?</span>
                                <a href="tel:+5511966662071" class="text-white font-bold text-lg hover:underline inline-flex items-center">
                                    <i class="fa-solid fa-phone mr-2 text-blue-400"></i> (11) 96666-2071
                                </a>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- Diferenciais / Stats -->
        <section class="py-12 bg-slate-100 border-y border-slate-200">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
                <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
                    <!-- Diferencial 1 -->
                    <div class="flex items-start space-x-4">
                        <div class="bg-white p-3 rounded-xl shadow-sm text-blue-600">
                            <i class="fa-solid fa-truck-ramp-box text-2xl"></i>
                        </div>
                        <div>
                            <h4 class="text-lg font-bold text-slate-900">Embalagem & Cuidado</h4>
                            <p class="text-sm text-slate-600">Seus pertences protegidos e transportados com total zelo profissional.</p>
                        </div>
                    </div>
                    <!-- Diferencial 2 -->
                    <div class="flex items-start space-x-4">
                        <div class="bg-white p-3 rounded-xl shadow-sm text-blue-600">
                            <i class="fa-solid fa-calendar-check text-2xl"></i>
                        </div>
                        <div>
                            <h4 class="text-lg font-bold text-slate-900">Horários Flexíveis</h4>
                            <p class="text-sm text-slate-600">Agendamentos que se adaptam perfeitamente à sua rotina ou necessidade.</p>
                        </div>
                    </div>
                    <!-- Diferencial 3 -->
                    <div class="flex items-start space-x-4">
                        <div class="bg-white p-3 rounded-xl shadow-sm text-blue-600">
                            <i class="fa-solid fa-file-invoice-dollar text-2xl"></i>
                        </div>
                        <div>
                            <h4 class="text-lg font-bold text-slate-900">Preço Justo & Transparente</h4>
                            <p class="text-sm text-slate-600">Orçamentos sob medida sem taxas surpresa de última hora.</p>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- Services Section -->
        <section id="servicos" class="py-20 bg-white">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
                <!-- Section Header -->
                <div class="text-center max-w-3xl mx-auto mb-16">
                    <h2 class="text-xs font-bold text-blue-600 tracking-wider uppercase mb-2">O que fazemos</h2>
                    <p class="text-3xl sm:text-4xl font-black text-slate-900 tracking-tight">
                        Serviços Completos de Transporte para Qualquer Necessidade
                    </p>
                    <div class="h-1 w-16 bg-blue-600 mx-auto mt-4 rounded-full"></div>
                </div>

                <!-- Grid -->
                <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
                    <!-- Service 1 -->
                    <div class="bg-slate-50 hover:bg-white p-8 rounded-2xl border border-slate-100 hover:border-blue-100 shadow-sm hover:shadow-xl transition-all group duration-300">
                        <div class="bg-blue-100 text-blue-600 w-14 h-14 rounded-xl flex items-center justify-center mb-6 group-hover:bg-blue-600 group-hover:text-white transition-all">
                            <i class="fa-solid fa-house-chimney text-2xl"></i>
                        </div>
                        <h3 class="text-xl font-bold text-slate-900 mb-3">Mudanças Residenciais</h3>
                        <p class="text-slate-600 text-sm leading-relaxed mb-6">
                            Transportamos sua mudança completa com o máximo de segurança. Desde pequenos itens até móveis grandes, garantindo que tudo chegue intacto ao seu novo lar.
                        </p>
                        <a href="https://wa.me/5511966662071?text=Olá Alexandre,%20gostaria%20de%20um%20orçamento%20para%20Mudança%20Residencial." 
                           target="_blank" 
                           class="inline-flex items-center text-sm font-semibold text-blue-600 hover:text-blue-700">
                            Solicitar orçamento <i class="fa-solid fa-arrow-right ml-1.5 transition-transform group-hover:translate-x-1"></i>
                        </a>
                    </div>

                    <!-- Service 2 -->
                    <div class="bg-slate-50 hover:bg-white p-8 rounded-2xl border border-slate-100 hover:border-blue-100 shadow-sm hover:shadow-xl transition-all group duration-300">
                        <div class="bg-blue-100 text-blue-600 w-14 h-14 rounded-xl flex items-center justify-center mb-6 group-hover:bg-blue-600 group-hover:text-white transition-all">
                            <i class="fa-solid fa-box text-2xl"></i>
                        </div>
                        <h3 class="text-xl font-bold text-slate-900 mb-3">Carretos e Fretes Rápidos</h3>
                        <p class="text-slate-600 text-sm leading-relaxed mb-6">
                            Precisa levar um sofá, uma geladeira ou poucas caixas? Nosso serviço de carretos rápidos resolve sua necessidade com rapidez, eficiência e preços excelentes.
                        </p>
                        <a href="https://wa.me/5511966662071?text=Olá Alexandre,%20gostaria%20de%20um%20orçamento%20para%20Carretos/Fretes." 
                           target="_blank" 
                           class="inline-flex items-center text-sm font-semibold text-blue-600 hover:text-blue-700">
                            Solicitar orçamento <i class="fa-solid fa-arrow-right ml-1.5 transition-transform group-hover:translate-x-1"></i>
                        </a>
                    </div>

                    <!-- Service 3 -->
                    <div class="bg-slate-50 hover:bg-white p-8 rounded-2xl border border-slate-100 hover:border-blue-100 shadow-sm hover:shadow-xl transition-all group duration-300">
                        <div class="bg-blue-100 text-blue-600 w-14 h-14 rounded-xl flex items-center justify-center mb-6 group-hover:bg-blue-600 group-hover:text-white transition-all">
                            <i class="fa-solid fa-briefcase text-2xl"></i>
                        </div>
                        <h3 class="text-xl font-bold text-slate-900 mb-3">Transporte Comercial</h3>
                        <p class="text-slate-600 text-sm leading-relaxed mb-6">
                            Mudança de escritórios, consultórios ou logística de mercadorias. Atendemos empresas com seriedade e emitimos documentação necessária para o transporte.
    
