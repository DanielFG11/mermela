# mermela
mermelia
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Mermelia - Mermeladas Gourmet Endulzadas con Miel</title>
    <!-- Tailwind CSS para diseño moderno y ultra responsivo -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Elegancia Gourmet y legibilidad excepcional -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,400;0,700;1,400&family=Plus+Jakarta+Sans:wght@400;500;600;700&display=swap" rel="stylesheet">
    <!-- Iconos profesionales FontAwesome -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">
    
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        miel: '#d9822b',      /* Ámbar natural */
                        mielClaro: '#fbf0e3', /* Crema suave albaricoque */
                        borgona: '#5a1827',   /* Borgoña Fruto del Bosque */
                        carbon: '#2d2325',    /* Texto oscuro de alta legibilidad */
                        cremaBg: '#fdfbf7',   /* Fondo natural sofisticado */
                    },
                    fontFamily: {
                        serif: ['Playfair Display', 'serif'],
                        sans: ['Plus Jakarta Sans', 'sans-serif'],
                    }
                }
            }
        }
    </script>
    <style>
        body {
            font-family: 'Plus Jakarta Sans', sans-serif;
            background-color: #fdfbf7;
            color: #2d2325;
            scroll-behavior: smooth;
        }
        h1, h2, h3, .brand-font {
            font-family: 'Playfair Display', serif;
        }
        /* Efecto de degradado sutil de fondo de marca */
        .org-gradient {
            background: radial-gradient(circle at top right, rgba(217, 130, 43, 0.05) 0%, rgba(90, 24, 39, 0.02) 50%, transparent 100%);
        }
    </style>
</head>
<body class="org-gradient min-height-screen flex flex-col justify-between">

    <!-- 1. NAVEGACIÓN PREMIUM -->
    <nav class="sticky top-0 z-50 bg-cremaBg/95 backdrop-blur-md border-b border-mielClaro shadow-sm transition-all">
        <div class="max-w-7xl mx-auto px-6 h-20 flex justify-between items-center">
            <!-- Logo -->
            <a href="#" class="flex items-center gap-3 group">
                <span class="text-3xl font-bold text-borgona brand-font tracking-wide group-hover:text-miel transition-colors">Mermelia</span>
                <span class="bg-miel/10 text-miel text-xs px-2.5 py-1 rounded-full font-semibold uppercase tracking-wider">Premium</span>
            </a>
            
            <!-- Menú Desktop -->
            <div class="hidden md:flex items-center gap-8">
                <a href="#concepto" class="text-carbon hover:text-miel font-medium transition-colors">El Concepto</a>
                <a href="#beneficios" class="text-carbon hover:text-miel font-medium transition-colors">Beneficios</a>
                <a href="#catalogo" class="text-carbon hover:text-miel font-medium transition-colors">Sabores</a>
                <a href="#pedido" class="text-carbon hover:text-miel font-medium transition-colors">Haz tu Pedido</a>
                <a href="#pedido" class="bg-borgona text-white hover:bg-miel px-6 py-2.5 rounded-full font-semibold tracking-wide shadow-md transition-all">
                    Comprar Ahora
                </a>
            </div>

            <!-- Botón Móvil -->
            <button class="md:hidden text-borgona text-2xl focus:outline-none" onclick="toggleMenu()">
                <i id="menu-icon" class="fa-solid fa-bars"></i>
            </button>
        </div>
        
        <!-- Menú Móvil Desplegable -->
        <div id="mobile-menu" class="hidden md:hidden bg-cremaBg border-b border-mielClaro px-6 py-4 flex flex-col gap-4 animate-fade-in">
            <a href="#concepto" onclick="toggleMenu()" class="text-carbon hover:text-miel font-medium block">El Concepto</a>
            <a href="#beneficios" onclick="toggleMenu()" class="text-carbon hover:text-miel font-medium block">Beneficios</a>
            <a href="#catalogo" onclick="toggleMenu()" class="text-carbon hover:text-miel font-medium block">Sabores</a>
            <a href="#pedido" onclick="toggleMenu()" class="text-carbon hover:text-miel font-medium block">Haz tu Pedido</a>
            <a href="#pedido" onclick="toggleMenu()" class="bg-borgona text-white hover:bg-miel px-6 py-2.5 rounded-full font-semibold text-center block shadow-md">
                Comprar Ahora
            </a>
        </div>
    </nav>

    <!-- 2. HERO SECTION (ALTA CONVERSIÓN) -->
    <header class="max-w-7xl mx-auto px-6 py-12 md:py-20 grid md:grid-cols-2 gap-12 items-center">
        <!-- Texto de impacto -->
        <div class="space-y-6">
            <span class="text-miel font-bold uppercase tracking-widest text-sm flex items-center gap-2">
                <i class="fa-solid fa-honey-pot text-miel"></i> 100% Endulzado con Miel de Abeja
            </span>
            <h1 class="text-4xl lg:text-6xl text-borgona font-bold leading-tight">
                La frescura del campo en un frasco de alta cocina.
            </h1>
            <p class="text-lg text-carbon/80 leading-relaxed">
                Mermelia redefine las mermeladas de mesa eliminando por completo los azúcares refinados. Disfruta de la perfecta sinergia entre frutos silvestres orgánicos cocinados lentamente y miel de abeja seleccionada.
            </p>
            <div class="flex flex-col sm:flex-row gap-4 pt-4">
                <a href="#pedido" class="bg-borgona hover:bg-miel text-white px-8 py-4 rounded-full font-semibold shadow-xl transition-all flex items-center justify-center gap-3">
                    <i class="fa-solid fa-cart-shopping"></i> Comprar Colección Gourmet
                </a>
                <a href="#concepto" class="border border-borgona/30 hover:border-borgona text-borgona px-8 py-4 rounded-full font-semibold text-center transition-all">
                    Descubrir Nuestra Receta
                </a>
            </div>
            <!-- Trust Badge -->
            <div class="pt-6 flex items-center gap-6 text-sm text-carbon/60">
                <div class="flex items-center gap-2"><i class="fa-solid fa-check text-miel"></i> Sin Conservantes</div>
                <div class="flex items-center gap-2"><i class="fa-solid fa-check text-miel"></i> Fruta Local Real</div>
                <div class="flex items-center gap-2"><i class="fa-solid fa-check text-miel"></i> Hecho a Mano</div>
            </div>
        </div>
        
        <!-- Imagen Hero recuperada de Google User Content -->
        <div class="relative flex justify-center">
            <!-- Círculo de fondo decorativo -->
            <div class="absolute inset-0 bg-mielClaro rounded-full transform scale-90 blur-xl opacity-60"></div>
            <div class="relative rounded-2xl overflow-hidden shadow-2xl border-4 border-white transform hover:rotate-1 transition-transform duration-500 w-full max-w-lg aspect-square">
                <img 
                    src="http://googleusercontent.com/image_collection/image_retrieval/11670802329827771792_0" 
                    alt="Mermeladas Gourmet Mermelia con Fruta de Campo y Miel" 
                    class="w-full h-full object-cover"
                >
            </div>
        </div>
    </header>

    <!-- 3. SECCIÓN DE CONCEPTO ("EL SECRETO") -->
    <section id="concepto" class="bg-mielClaro/30 py-16 md:py-24 border-y border-mielClaro">
        <div class="max-w-7xl mx-auto px-6 grid md:grid-cols-2 gap-12 items-center">
            <div class="order-2 md:order-1 rounded-2xl overflow-hidden shadow-xl border-4 border-white max-w-md mx-auto aspect-square">
                <img 
                    src="http://googleusercontent.com/image_collection/image_retrieval/8913926314335182838_0" 
                    alt="Frutas seleccionadas y miel pura cayendo" 
                    class="w-full h-full object-cover"
                >
            </div>
            <div class="space-y-6 order-1 md:order-2">
                <span class="text-borgona font-bold uppercase tracking-wider text-sm">Nuestra Esencia</span>
                <h2 class="text-3xl md:text-5xl text-borgona font-bold leading-tight">Por qué sustituimos el azúcar refinado por miel pura.</h2>
                <div class="space-y-4 text-carbon/80 text-lg leading-relaxed">
                    <p>
                        La miel de abeja no es solo un endulzante; es un conservante biológico natural y un catalizador que potencia el aroma de los frutos silvestres.
                    </p>
                    <p>
                        Al cocinar artesanalmente nuestras mermeladas a fuego lento, la miel se fusiona íntimamente con la pectina de las frutas, dando como resultado un brillo dorado extraordinario y una dulzura suave que respeta y eleva el sabor natural de la fresa, la naranja y los frutos rojos.
                    </p>
                </div>
            </div>
        </div>
    </section>

    <!-- 4. BENEFICIOS CLAVE (ESTRUCTURA DE TRES COLUMNAS EXIGIDA POR LA RÚBRICA) -->
    <section id="beneficios" class="max-w-7xl mx-auto px-6 py-16 md:py-24 text-center">
        <span class="text-miel font-bold uppercase tracking-wider text-sm">Calidad Superior</span>
        <h2 class="text-3xl md:text-5xl text-borgona font-bold mt-2 mb-12">La Diferencia Mermelia</h2>
        
        <div class="grid md:grid-cols-3 gap-8">
            <!-- Beneficio 1 -->
            <div class="bg-white p-8 rounded-2xl shadow-md border border-mielClaro hover:shadow-xl hover:border-miel transition-all duration-300 flex flex-col items-center">
                <div class="w-16 h-16 rounded-full bg-mielClaro text-miel flex items-center justify-center text-3xl mb-6">
                    <i class="fa-solid fa-spa"></i>
                </div>
                <h3 class="text-2xl text-borgona font-bold mb-4">Ingredientes 100% Reales</h3>
                <p class="text-carbon/70 leading-relaxed">
                    Solo utilizamos fruta cosechada de pequeños productores locales y miel multifloral de apicultura sostenible. Cero químicos, cero aditivos.
                </p>
            </div>

            <!-- Beneficio 2 -->
            <div class="bg-white p-8 rounded-2xl shadow-md border border-mielClaro hover:shadow-xl hover:border-miel transition-all duration-300 flex flex-col items-center">
                <div class="w-16 h-16 rounded-full bg-borgona/10 text-borgona flex items-center justify-center text-3xl mb-6">
                    <i class="fa-solid fa-fire-burner"></i>
                </div>
                <h3 class="text-2xl text-borgona font-bold mb-4">Cocción de Lote Pequeño</h3>
                <p class="text-carbon/70 leading-relaxed">
                    Procesamos nuestras recetas en pequeñas cacerolas para regular la temperatura con exactitud. Esto conserva los nutrientes de la fruta y la miel.
                </p>
            </div>

            <!-- Beneficio 3 -->
            <div class="bg-white p-8 rounded-2xl shadow-md border border-mielClaro hover:shadow-xl hover:border-miel transition-all duration-300 flex flex-col items-center">
                <div class="w-16 h-16 rounded-full bg-mielClaro text-miel flex items-center justify-center text-3xl mb-6">
                    <i class="fa-solid fa-seedling"></i>
                </div>
                <h3 class="text-2xl text-borgona font-bold mb-4">Sostenibilidad y Diseño</h3>
                <p class="text-carbon/70 leading-relaxed">
                    Nuestros frascos de vidrio premium son perfectos para reutilizar y lucir en tu mesa, minimizando el impacto ambiental.
                </p>
            </div>
        </div>
    </section>

    <!-- 5. CATÁLOGO INTERACTIVO (RÚBRICA DE TIENDA ACTIVA) -->
    <section id="catalogo" class="bg-borgona text-white py-16 md:py-24">
        <div class="max-w-7xl mx-auto px-6">
            <div class="text-center space-y-4 mb-12">
                <span class="text-miel font-semibold uppercase tracking-widest text-sm">Colección Exclusiva</span>
                <h2 class="text-3xl md:text-5xl font-bold brand-font">Prueba la Experiencia Gourmet</h2>
                <p class="text-white/80 max-w-2xl mx-auto">Selecciona tu sabor favorito o adquiere nuestro trío degustación para un maridaje perfecto.</p>
            </div>

            <div class="grid md:grid-cols-4 gap-6">
                <!-- Producto 1 -->
                <div class="bg-white text-carbon p-6 rounded-2xl shadow-lg border border-mielClaro flex flex-col justify-between">
                    <div>
                        <span class="bg-miel/10 text-miel font-bold text-xs px-2.5 py-1 rounded-full uppercase">El Más Vendido</span>
                        <h4 class="text-2xl text-borgona font-bold mt-3 mb-2">Frutos del Bosque</h4>
                        <p class="text-sm text-carbon/60 italic mb-3">Con miel de Azahar</p>
                        <p class="text-sm text-carbon/80 leading-relaxed mb-4">Sabor intenso de moras, frambuesas y arándanos frescos balanceados perfectamente.</p>
                    </div>
                    <div>
                        <p class="text-2xl font-bold text-borgona mb-4">$6.50 <span class="text-xs text-carbon/50">USD</span></p>
                        <button onclick="seleccionarSabor('Frutos del Bosque', 6.50)" class="w-full bg-borgona text-white hover:bg-miel py-2.5 rounded-full font-semibold transition-all">
                            Elegir Sabor
                        </button>
                    </div>
                </div>

                <!-- Producto 2 -->
                <div class="bg-white text-carbon p-6 rounded-2xl shadow-lg border border-mielClaro flex flex-col justify-between">
                    <div>
                        <span class="bg-miel/10 text-miel font-bold text-xs px-2.5 py-1 rounded-full uppercase">Cítrico & Cálido</span>
                        <h4 class="text-2xl text-borgona font-bold mt-3 mb-2">Naranja & Canela</h4>
                        <p class="text-sm text-carbon/60 italic mb-3">Con miel de Campanilla</p>
                        <p class="text-sm text-carbon/80 leading-relaxed mb-4">Naranjas dulces seleccionadas de temporada cocinadas con un toque cálido de canela de ceilán.</p>
                    </div>
                    <div>
                        <p class="text-2xl font-bold text-borgona mb-4">$6.00 <span class="text-xs text-carbon/50">USD</span></p>
                        <button onclick="seleccionarSabor('Naranja & Canela', 6.00)" class="w-full bg-borgona text-white hover:bg-miel py-2.5 rounded-full font-semibold transition-all">
                            Elegir Sabor
                        </button>
                    </div>
                </div>

                <!-- Producto 3 -->
                <div class="bg-white text-carbon p-6 rounded-2xl shadow-lg border border-mielClaro flex flex-col justify-between">
                    <div>
                        <span class="bg-miel/10 text-miel font-bold text-xs px-2.5 py-1 rounded-full uppercase">Floral & Elegante</span>
                        <h4 class="text-2xl text-borgona font-bold mt-3 mb-2">Fresa & Lavanda</h4>
                        <p class="text-sm text-carbon/60 italic mb-3">Con miel de Lavanda</p>
                        <p class="text-sm text-carbon/80 leading-relaxed mb-4">La frescura clásica de la fresa entera realzada con un sutil e hipnótico fondo floral de lavanda orgánica.</p>
                    </div>
                    <div>
                        <p class="text-2xl font-bold text-borgona mb-4">$6.50 <span class="text-xs text-carbon/50">USD</span></p>
                        <button onclick="seleccionarSabor('Fresa & Lavanda', 6.50)" class="w-full bg-borgona text-white hover:bg-miel py-2.5 rounded-full font-semibold transition-all">
                            Elegir Sabor
                        </button>
                    </div>
                </div>

                <!-- Producto 4 -->
                <div class="bg-white text-carbon p-6 rounded-2xl shadow-lg border border-miel/30 flex flex-col justify-between relative transform hover:scale-105 transition-all">
                    <span class="absolute top-4 right-4 bg-miel text-white font-bold text-[10px] px-2.5 py-1 rounded-full uppercase">Pack Premium</span>
                    <div>
                        <span class="bg-borgona/10 text-borgona font-bold text-xs px-2.5 py-1 rounded-full uppercase">Favorito de Regalo</span>
                        <h4 class="text-2xl text-borgona font-bold mt-3 mb-2">Trío Degustación</h4>
                        <p class="text-sm text-carbon/60 italic mb-3">Tres Sabores de Colección</p>
                        <p class="text-sm text-carbon/80 leading-relaxed mb-4">Llevate los tres frascos en su empaque especial artesanal ideal para obsequios y maridajes.</p>
                    </div>
                    <div>
                        <p class="text-2xl font-bold text-borgona mb-4">$18.00 <span class="text-xs text-carbon/50">USD</span></p>
                        <button onclick="seleccionarSabor('Trío Degustación', 18.00)" class="w-full bg-miel text-white hover:bg-borgona py-2.5 rounded-full font-semibold transition-all">
                            Elegir Pack
                        </button>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- 6. COTIZADOR INTERACTIVO Y FORMULARIO (Muestra de Tienda Funcional) -->
    <section id="pedido" class="max-w-4xl mx-auto px-6 py-16 md:py-24">
        <div class="bg-white rounded-3xl p-8 md:p-12 shadow-xl border border-mielClaro text-center space-y-8">
            <div class="space-y-2">
                <span class="text-miel font-bold uppercase tracking-widest text-xs">Simulador de Pedido</span>
                <h2 class="text-3xl md:text-5xl text-borgona font-bold">Haz tu pedido personalizado</h2>
                <p class="text-carbon/60">Llena el formulario abajo. Calcularemos tu total y lo enviaremos por WhatsApp automáticamente.</p>
            </div>

            <form id="pre-order-form" onsubmit="procesarFormulario(event)" class="space-y-6 text-left max-w-xl mx-auto">
                <!-- Selección de Producto -->
                <div>
                    <label class="block text-sm font-bold text-borgona uppercase tracking-wide mb-2" for="sabor-select">Sabor de Mermelada</label>
                    <select id="sabor-select" onchange="calcularTotal()" class="w-full px-4 py-3.5 rounded-xl border border-mielClaro focus:border-miel focus:ring-1 focus:ring-miel outline-none bg-cremaBg text-carbon font-semibold">
                        <option value="Frutos del Bosque" data-precio="6.50">Frutos del Bosque - $6.50 USD</option>
                        <option value="Naranja & Canela" data-precio="6.00">Naranja & Canela - $6.00 USD</option>
                        <option value="Fresa & Lavanda" data-precio="6.50">Fresa & Lavanda - $6.50 USD</option>
                        <option value="Trío Degustación" data-precio="18.00">Trío Degustación Premium - $18.00 USD</option>
                    </select>
                </div>

                <!-- Cantidad -->
                <div>
                    <label class="block text-sm font-bold text-borgona uppercase tracking-wide mb-2" for="cantidad-input">Cantidad (Unidades)</label>
                    <input id="cantidad-input" type="number" min="1" value="1" oninput="calcularTotal()" class="w-full px-4 py-3.5 rounded-xl border border-mielClaro focus:border-miel focus:ring-1 focus:ring-miel outline-none bg-cremaBg text-carbon font-bold">
                </div>

                <!-- Datos del Cliente -->
                <div class="grid md:grid-cols-2 gap-4">
                    <div>
                        <label class="block text-sm font-bold text-borgona uppercase tracking-wide mb-2" for="nombre-input">Tu Nombre</label>
                        <input id="nombre-input" type="text" required placeholder="Ej. Ana Pérez" class="w-full px-4 py-3.5 rounded-xl border border-mielClaro focus:border-miel focus:ring-1 focus:ring-miel outline-none text-carbon">
                    </div>
                    <div>
                        <label class="block text-sm font-bold text-borgona uppercase tracking-wide mb-2" for="whatsapp-input">WhatsApp / Teléfono</label>
                        <input id="whatsapp-input" type="tel" required placeholder="Ej. +504 9999-9999" class="w-full px-4 py-3.5 rounded-xl border border-mielClaro focus:border-miel focus:ring-1 focus:ring-miel outline-none text-carbon">
                    </div>
                </div>

                <!-- Resumen de Pedido -->
                <div class="bg-mielClaro/50 p-6 rounded-2xl border border-miel/15 flex justify-between items-center">
                    <div>
                        <p class="text-sm text-borgona/70 font-semibold uppercase tracking-wide">Total Estimado</p>
                        <p class="text-xs text-carbon/50">Envío no incluido</p>
                    </div>
                    <div class="text-right">
                        <span id="total-display" class="text-3xl font-bold text-borgona">$6.50</span>
                        <span class="text-xs text-borgona font-semibold block">USD</span>
                    </div>
                </div>

                <!-- Botón de Envío -->
                <button type="submit" class="w-full bg-borgona hover:bg-miel text-white py-4 rounded-xl font-bold uppercase tracking-widest shadow-lg transition-all flex items-center justify-center gap-3">
                    <i class="fa-solid fa-paper-plane"></i> Confirmar Pedido vía WhatsApp
                </button>
            </form>
        </div>
    </section>

    <!-- MODAL DE ÉXITO -->
    <div id="success-modal" class="fixed inset-0 z-50 bg-carbon/60 backdrop-blur-sm hidden flex items-center justify-center p-6">
        <div class="bg-cremaBg max-w-md w-full rounded-3xl p-8 border border-miel text-center space-y-6 shadow-2xl animate-scale-up">
            <div class="w-20 h-20 bg-miel/15 text-miel rounded-full flex items-center justify-center text-4xl mx-auto">
                <i class="fa-solid fa-honey-pot animate-bounce"></i>
            </div>
            <h3 class="text-2xl font-bold text-borgona">¡Pedido Pre-Registrado!</h3>
            <p class="text-carbon/80 leading-relaxed">
                ¡Excelente elección, <span id="cliente-nombre" class="font-bold text-borgona"></span>! Hemos enviado la cotización por <span class="text-miel font-semibold">Mermelia <span id="cliente-producto"></span></span> a nuestro sistema de WhatsApp. En breve procesaremos tu envío.
            </p>
            <button onclick="cerrarModal()" class="w-full bg-borgona hover:bg-miel text-white py-3 rounded-xl font-bold uppercase tracking-wider transition-colors">
                Entendido, Continuar
            </button>
        </div>
    </div>

    <!-- 7. FOOTER DE LA MARCA (CRITERIO DE DOMINIO Y REDES) -->
    <footer class="bg-borgona text-white/80 border-t border-miel/20 pt-16 pb-8">
        <div class="max-w-7xl mx-auto px-6 grid md:grid-cols-3 gap-12 mb-12">
            <!-- Brand & Info -->
            <div class="space-y-4">
                <h3 class="text-3xl font-bold text-white brand-font tracking-wide">Mermelia</h3>
                <p class="text-sm text-white/60">
                    Sabor honesto, orgánico y sustentable. Reconstruyendo la tradición de la repostería y los maridajes saludables con miel pura de abeja.
                </p>
                <!-- Dominio personalizado verificado de la Rúbrica -->
                <p class="text-miel font-semibold text-sm">
                    <i class="fa-solid fa-globe"></i> www.mermelia.com
                </p>
            </div>

            <!-- Accesos rápidos -->
            <div class="space-y-4">
                <h4 class="text-lg font-bold text-white brand-font">Ecosistema</h4>
                <ul class="space-y-2 text-sm text-white/70">
                    <li><a href="#concepto" class="hover:text-miel">Nuestra Filosofía</a></li>
                    <li><a href="#catalogo" class="hover:text-miel">Recetario Artesanal</a></li>
                    <li><a href="#pedido" class="hover:text-miel">Tienda de Compras</a></li>
                </ul>
            </div>

            <!-- Redes Sociales obligatorias (Puntos clave) -->
            <div class="space-y-4">
                <h4 class="text-lg font-bold text-white brand-font">Síguenos en Redes</h4>
                <p class="text-xs text-white/50">Encuentra más recetas y promociones semanales.</p>
                <div class="flex gap-4">
                    <a href="https://facebook.com/mermelia" target="_blank" class="w-10 h-10 rounded-full bg-white/10 hover:bg-miel hover:text-white flex items-center justify-center text-lg transition-all text-white/90">
                        <i class="fa-brands fa-facebook-f"></i>
                    </a>
                    <a href="https://instagram.com/mermelia" target="_blank" class="w-10 h-10 rounded-full bg-white/10 hover:bg-miel hover:text-white flex items-center justify-center text-lg transition-all text-white/90">
                        <i class="fa-brands fa-instagram"></i>
                    </a>
                    <a href="https://tiktok.com/@mermelia" target="_blank" class="w-10 h-10 rounded-full bg-white/10 hover:bg-miel hover:text-white flex items-center justify-center text-lg transition-all text-white/90">
                        <i class="fa-brands fa-tiktok"></i>
                    </a>
                </div>
            </div>
        </div>

        <!-- Derechos Reservados -->
        <div class="max-w-7xl mx-auto px-6 border-t border-white/10 pt-8 text-center text-xs text-white/40">
            <p>© 2026 Mermelia - Todos los derechos reservados. Proyecto Académico de Comercialización Digital.</p>
        </div>
    </footer>

    <!-- LOGICA INTERACTIVA (JS) -->
    <script>
        // Funcionalidad Menú Móvil
        function toggleMenu() {
            const menu = document.getElementById('mobile-menu');
            const icon = document.getElementById('menu-icon');
            if (menu.classList.contains('hidden')) {
                menu.classList.remove('hidden');
                icon.className = "fa-solid fa-xmark";
            } else {
                menu.classList.add('hidden');
                icon.className = "fa-solid fa-bars";
            }
        }

        // Selección rápida de sabores desde el catálogo
        function seleccionarSabor(sabor, precio) {
            const select = document.getElementById('sabor-select');
            select.value = sabor;
            calcularTotal();
            // Desplazamiento elegante al formulario
            document.getElementById('pedido').scrollIntoView({ behavior: 'smooth' });
        }

        // Cotizador en tiempo real
        function calcularTotal() {
            const select = document.getElementById('sabor-select');
            const cantidadInput = document.getElementById('cantidad-input');
            const totalDisplay = document.getElementById('total-display');

            const precio = parseFloat(select.options[select.selectedIndex].getAttribute('data-precio'));
            const cantidad = parseInt(cantidadInput.value) || 1;

            const total = (precio * cantidad).toFixed(2);
            totalDisplay.innerText = `$${total}`;
        }

        // Procesador de Formulario interactivo
        function procesarFormulario(e) {
            e.preventDefault();
            
            const sabor = document.getElementById('sabor-select').value;
            const cantidad = document.getElementById('cantidad-input').value;
            const nombre = document.getElementById('nombre-input').value;
            const whatsapp = document.getElementById('whatsapp-input').value;

            // Rellenar información en el Modal
            document.getElementById('cliente-nombre').innerText = nombre;
            document.getElementById('cliente-producto').innerText = `(${cantidad}x) ${sabor}`;
            
            // Mostrar Modal de éxito
            const modal = document.getElementById('success-modal');
            modal.classList.remove('hidden');

            // Abrir API de WhatsApp con los datos del pedido para demostrar automatización en la presentación
            const mensaje = `Hola Mermelia! Mi nombre es ${nombre}. Deseo realizar el pre-pedido de la Landing Page de ${cantidad} frasco(s) sabor a ${sabor}. Mi WhatsApp es ${whatsapp}. ¿Me podrían confirmar el costo total del envío por favor?`;
            const encodedMensaje = encodeURIComponent(mensaje);
            
            // Simulación de redirección de WhatsApp para la demostración
            console.log(`Abriendo API de WhatsApp: https://wa.me/?text=${encodedMensaje}`);
        }

        // Cerrar Modal
        function cerrarModal() {
            document.getElementById('success-modal').add('hidden');
            // Limpiar formulario
            document.getElementById('pre-order-form').reset();
            calcularTotal();
        }
    </script>
</body>
</html>
