<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Rebelde Live - Portal de Micro-Tareas, Reclutamiento & Recompensas</title>
    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        tiktokBlack: '#121212',
                        tiktokDarkCard: '#1e1e24',
                        tiktokCyan: '#00f2fe',
                        tiktokPink: '#fe2c55',
                        tiktokGray: '#2a2a35',
                        backstagePurple: '#8b5cf6'
                    }
                }
            }
        }
    </script>
    <!-- FontAwesome Icons -->
    <link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css" rel="stylesheet">
    <style>
        body { background-color: #121212; color: #ffffff; font-family: system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, sans-serif; }
        .tab-btn.active { border-bottom: 3px solid #00f2fe; color: #00f2fe; font-weight: bold; }
        .no-scrollbar::-webkit-scrollbar { display: none; }
        .no-scrollbar { -ms-overflow-style: none; scrollbar-width: none; }
        input[type="range"] { accent-color: #00f2fe; }
    </style>
</head>
<body class="min-h-screen flex flex-col justify-between">

    <div>
        <!-- HEADER / BRANDING & MODO ADMIN CON CLAVE SECRETA -->
        <header class="border-b border-gray-800 bg-tiktokBlack/95 sticky top-0 z-40 backdrop-blur-md">
            <div class="max-w-6xl mx-auto px-4 py-4 flex flex-col sm:flex-row justify-between items-center gap-4">
                <div class="flex items-center gap-3">
                    <div class="w-11 h-11 rounded-full bg-gradient-to-tr from-tiktokCyan to-tiktokPink flex items-center justify-center font-black text-black text-2xl shadow-lg">
                        R
                    </div>
                    <div>
                        <h1 class="text-2xl font-black tracking-wider text-white">REBELDE <span class="text-tiktokCyan">LIVE</span></h1>
                        <p class="text-xs text-gray-400 font-medium">Portal Oficial de Micro-Tareas e Incentivos</p>
                    </div>
                </div>

                <div class="flex items-center gap-3">
                    <!-- BOTÓN MODO ADMIN PROTEGIDO POR CLAVE (Karen) -->
                    <button onclick="toggleAdminPanel()" class="bg-gray-800 hover:bg-gray-700 text-xs text-tiktokCyan px-3.5 py-2 rounded-xl border border-tiktokCyan/30 font-bold transition flex items-center gap-2 shadow-md">
                        <i class="fas fa-lock text-xs"></i> Panel Admin (Karen)
                    </button>
                    <div class="bg-tiktokGray px-3.5 py-1.5 rounded-full border border-gray-700 text-xs text-gray-300 flex items-center gap-2">
                        <i class="fas fa-calendar-check text-tiktokCyan"></i> Cierre: <span class="text-white font-bold">Mensual</span>
                    </div>
                </div>
            </div>
        </header>

        <!-- PANEL DE ADMINISTRACIÓN EDITABLE (Protegido con clave secreta) -->
        <div id="admin-panel" class="hidden bg-tiktokDarkCard border-b border-tiktokCyan/50 p-6 max-w-6xl mx-auto my-4 rounded-2xl shadow-2xl space-y-4">
            <div class="flex justify-between items-center border-b border-gray-800 pb-3">
                <h3 class="text-lg font-bold text-tiktokCyan flex items-center gap-2">
                    <i class="fas fa-user-shield"></i> Panel de Gestión Exclusivo de Karen (Protegido)
                </h3>
                <button onclick="toggleAdminPanel()" class="text-gray-400 hover:text-white"><i class="fas fa-times"></i></button>
            </div>
            
            <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                <!-- AGREGAR CAMPAÑA DE VIDEO -->
                <div class="bg-tiktokBlack p-4 rounded-xl border border-gray-800 space-y-3">
                    <h4 class="font-bold text-sm text-white">🎬 Publicar Nueva Campaña de Video UGC</h4>
                    <input type="text" id="admin-video-title" placeholder="Título de la Campaña (ej. Video Hablando de la Agencia)" class="w-full bg-tiktokGray text-xs p-2.5 rounded-lg border border-gray-700 text-white">
                    <textarea id="admin-video-desc" placeholder="Descripción y Requisitos (duración, edición, tema...)" class="w-full bg-tiktokGray text-xs p-2.5 rounded-lg border border-gray-700 text-white h-16"></textarea>
                    <select id="admin-video-cat" class="w-full bg-tiktokGray text-xs p-2.5 rounded-lg border border-gray-700 text-white">
                        <option value="Simple ($30,000 COP)">Categoría Simple ($30,000 COP)</option>
                        <option value="Intermedio ($40,000 COP)">Categoría Intermedia ($40,000 COP)</option>
                        <option value="Avanzado (Desde $100,000 COP)">Categoría Avanzada (Desde $100,000 COP)</option>
                    </select>
                    <button onclick="addVideoCampaign()" class="w-full bg-tiktokCyan hover:bg-cyan-400 text-black font-bold text-xs py-2 rounded-lg">
                        + Publicar Campaña en Pantalla
                    </button>
                </div>

                <!-- AGREGAR PAQUETE DE FLYERS -->
                <div class="bg-tiktokBlack p-4 rounded-xl border border-gray-800 space-y-3">
                    <h4 class="font-bold text-sm text-white">🎨 Publicar Nuevo Paquete de Flyers</h4>
                    <input type="text" id="admin-flyer-title" placeholder="Título del Paquete (ej. Pack 5 Flyers Eventos)" class="w-full bg-tiktokGray text-xs p-2.5 rounded-lg border border-gray-700 text-white">
                    <textarea id="admin-flyer-desc" placeholder="Descripción del diseño e imágenes asignadas..." class="w-full bg-tiktokGray text-xs p-2.5 rounded-lg border border-gray-700 text-white h-16"></textarea>
                    <input type="text" id="admin-flyer-price" placeholder="Precio Asignado (ej. $20,000 COP)" class="w-full bg-tiktokGray text-xs p-2.5 rounded-lg border border-gray-700 text-white">
                    <button onclick="addFlyerPackage()" class="w-full bg-tiktokPink hover:bg-rose-600 text-white font-bold text-xs py-2 rounded-lg">
                        + Publicar Paquete
                    </button>
                </div>
            </div>
        </div>

        <!-- BANNER DE AVISO DE LIQUIDACIÓN -->
        <section class="bg-gradient-to-r from-tiktokDarkCard via-tiktokGray to-tiktokDarkCard border-b border-gray-800 py-2.5">
            <div class="max-w-6xl mx-auto px-4 text-center text-xs text-gray-300 font-medium">
                📢 <span class="text-tiktokCyan font-bold">Liquidación Mensual:</span> Todas las recompensas e incentivos acumulados se verifican y pagan mes a mes.
            </div>
        </section>

        <!-- NAVEGACIÓN DE SECCIONES -->
        <nav class="max-w-6xl mx-auto px-4 mt-6 w-full">
            <div class="flex border-b border-gray-800 overflow-x-auto no-scrollbar gap-2 sm:gap-6 text-sm">
                <button onclick="switchTab('cazatalentos')" id="btn-cazatalentos" class="tab-btn active py-3.5 px-4 whitespace-nowrap transition flex items-center gap-2">
                    <i class="fas fa-search-dollar text-tiktokCyan"></i> 1. Cazatalentos (Backstage)
                </button>
                <button onclick="switchTab('live-recruiters')" id="btn-live-recruiters" class="tab-btn py-3.5 px-4 whitespace-nowrap text-gray-400 hover:text-white transition flex items-center gap-2">
                    <i class="fas fa-broadcast-tower text-tiktokPink"></i> 2. Reclutadores LIVE
                </button>
                <button onclick="switchTab('videos-payments')" id="btn-videos-payments" class="tab-btn py-3.5 px-4 whitespace-nowrap text-gray-400 hover:text-white transition flex items-center gap-2">
                    <i class="fas fa-video text-tiktokCyan"></i> 3. Central de Videos UGC
                </button>
                <button onclick="switchTab('flyers-graphics')" id="btn-flyers-graphics" class="tab-btn py-3.5 px-4 whitespace-nowrap text-gray-400 hover:text-white transition flex items-center gap-2">
                    <i class="fas fa-paint-brush text-tiktokPink"></i> 4. Creación de Flyers
                </button>
            </div>
        </nav>

        <!-- CONTENIDO PRINCIPAL -->
        <main class="max-w-6xl mx-auto px-4 py-8 w-full">

            <!-- SECCIÓN 1: CAZATALENTOS (BACKSTAGE) -->
            <div id="tab-cazatalentos" class="tab-content block space-y-8">
                <div class="bg-tiktokDarkCard p-6 rounded-2xl border border-gray-800 shadow-xl space-y-6">
                    <div class="flex flex-col sm:flex-row justify-between items-start sm:items-center gap-4 border-b border-gray-800 pb-4">
                        <div>
                            <h2 class="text-xl font-bold text-white flex items-center gap-2">
                                <i class="fas fa-user-check text-backstagePurple"></i> Módulo Cazatalentos: Prospección en Backstage
                            </h2>
                            <p class="text-xs sm:text-sm text-gray-400 mt-1">Verifica usuarios sin agencia en la plataforma Backstage y envía mensajes con las plantillas personalizadas de la agencia.</p>
                        </div>
                        <a href="https://wa.me/573114835387?text=Hola%20Karen!%20Quiero%20aplicar%20y%20activar%20mi%20usuario%20en%20Backstage%20para%20Cazatalentos." target="_blank" class="bg-backstagePurple hover:bg-violet-600 text-white font-bold py-2.5 px-5 rounded-xl transition text-xs sm:text-sm shadow-lg whitespace-nowrap flex items-center gap-2">
                            <i class="fab fa-whatsapp text-base"></i> Aplica & Activa Usuario Backstage
                        </a>
                    </div>

                    <!-- TARJETAS DE TAREAS CAZATALENTOS -->
                    <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                        <!-- TAREA 1 -->
                        <div class="bg-tiktokBlack p-5 rounded-2xl border border-gray-800 space-y-3">
                            <div class="flex justify-between items-start">
                                <span class="bg-tiktokCyan/10 text-tiktokCyan text-xs px-2.5 py-1 rounded-full font-bold">Tarea 1: Verificación</span>
                                <span class="text-lg font-black text-tiktokCyan">$3,000 COP / 1,000 Usuarios</span>
                            </div>
                            <h3 class="font-bold text-white text-base">Comprobar Usuarios Libres en Backstage</h3>
                            <p class="text-xs text-gray-300 leading-relaxed">
                                Comprueba en la plataforma Backstage los creadores que estén libres (sin agencia) y diligencia la tabla de Excel compartida entregada por Karen.
                            </p>
                        </div>

                        <!-- TAREA 2 -->
                        <div class="bg-tiktokBlack p-5 rounded-2xl border border-gray-800 space-y-3">
                            <div class="flex justify-between items-start">
                                <span class="bg-tiktokPink/10 text-tiktokPink text-xs px-2.5 py-1 rounded-full font-bold">Tarea 2: Mensajería</span>
                                <span class="text-lg font-black text-tiktokPink">$5,000 COP / 1,000 Mensajes</span>
                            </div>
                            <h3 class="font-bold text-white text-base">Envío de Mensajes por Backstage</h3>
                            <p class="text-xs text-gray-300 leading-relaxed">
                                Envía mensajes a los creadores desde Backstage utilizando las plantillas oficiales asignadas para Pequeños Creadores o creadores con etiqueta <strong>Élite</strong>.
                            </p>
                        </div>
                    </div>

                    <!-- SIMULADOR & BARRA DE PROGRESO DE CAZATALENTOS -->
                    <div class="bg-tiktokBlack p-5 rounded-2xl border border-gray-800 space-y-4">
                        <h3 class="text-sm font-bold text-white flex items-center gap-2">
                            <i class="fas fa-calculator text-tiktokCyan"></i> Simulador de Ganancias Personales ($ COP)
                        </h3>
                        
                        <div class="grid grid-cols-1 md:grid-cols-2 gap-4 text-xs">
                            <div>
                                <label class="block text-gray-400 mb-1">Miles de Usuarios Libres Verificados en Excel (1 = 1,000 usuarios):</label>
                                <input type="number" id="caza-listas" value="0" min="0" oninput="calcCazatalentos()" class="w-full bg-tiktokGray text-white p-2.5 rounded-xl border border-gray-700">
                            </div>
                            <div>
                                <label class="block text-gray-400 mb-1">Miles de Mensajes Enviados por Backstage (1 = 1,000 msjs):</label>
                                <input type="number" id="caza-msjs" value="0" min="0" oninput="calcCazatalentos()" class="w-full bg-tiktokGray text-white p-2.5 rounded-xl border border-gray-700">
                            </div>
                        </div>

                        <div class="space-y-1 pt-2">
                            <div class="flex justify-between text-xs font-bold">
                                <span class="text-gray-400">Total Acumulado Cazatalentos</span>
                                <span id="caza-total-text" class="text-emerald-400">$0 COP</span>
                            </div>
                            <div class="w-full bg-gray-800 h-3 rounded-full overflow-hidden">
                                <div id="caza-progress-bar" class="bg-gradient-to-r from-tiktokCyan to-emerald-400 h-full w-0 transition-all duration-300"></div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>

            <!-- SECCIÓN 2: ESCUADRÓN RECLUTADORES LIVE -->
            <div id="tab-live-recruiters" class="tab-content hidden space-y-8">
                <div class="bg-tiktokDarkCard p-6 rounded-2xl border border-gray-800 shadow-xl space-y-8">
                    
                    <div class="flex flex-col sm:flex-row justify-between items-start sm:items-center gap-4 border-b border-gray-800 pb-4">
                        <div>
                            <h2 class="text-xl font-bold text-white flex items-center gap-2">
                                <i class="fas fa-broadcast-tower text-tiktokCyan"></i> Escuadrón Reclutadores LIVE (Creadores Elite)
                            </h2>
                            <p class="text-xs sm:text-sm text-gray-400 mt-1">Transmite en TikTok LIVE desde tu propia cuenta pero enfocado en reclutar. Ganas por transmisión + bonos por el rendimiento de tus reclutados.</p>
                        </div>
                        <a href="https://wa.me/573114835387?text=Hola%20Karen!%20Quiero%20aplicar%20como%20Reclutador%20LIVE%20con%20mi%20cuenta%20de%20TikTok." target="_blank" class="bg-tiktokPink hover:bg-rose-600 text-white font-bold py-2.5 px-5 rounded-xl transition text-xs sm:text-sm shadow-lg whitespace-nowrap flex items-center gap-2">
                            <i class="fab fa-whatsapp text-base"></i> Aplicar como Reclutador LIVE
                        </a>
                    </div>

                    <!-- BARRAS DE PROGRESO INDIVIDUALES -->
                    <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                        
                        <!-- BARRA 1: TRANSMISIÓN PROPIA (DÍAS Y HORAS) -->
                        <div class="bg-tiktokBlack p-5 rounded-2xl border border-gray-800 space-y-4">
                            <h3 class="text-sm font-bold text-tiktokCyan flex items-center gap-2">
                                <i class="fas fa-clock"></i> 1. Progreso: Días y Horas Transmitidas
                            </h3>
                            <p class="text-xs text-gray-400">Nivel 1 (8d/20h = $0.32 USD) hasta Nivel 5 (22d/90h = $5.00 USD).</p>
                            
                            <div class="space-y-3">
                                <div>
                                    <label class="text-xs text-gray-300">Días Transmitidos: <span id="val-dias" class="font-bold text-tiktokCyan">0 días</span></label>
                                    <input type="range" id="range-dias" min="0" max="22" value="0" oninput="calcLiveProgress()" class="w-full">
                                </div>
                                <div>
                                    <label class="text-xs text-gray-300">Horas Válidas: <span id="val-horas" class="font-bold text-tiktokCyan">0 hrs</span></label>
                                    <input type="range" id="range-horas" min="0" max="90" value="0" oninput="calcLiveProgress()" class="w-full">
                                </div>
                            </div>

                            <div class="bg-tiktokDarkCard p-3 rounded-xl border border-gray-800 flex justify-between items-center text-xs">
                                <span>Bono Desbloqueado:</span>
                                <span id="bono-tiempo" class="font-bold text-emerald-400">$0.00 USD</span>
                            </div>
                        </div>

                        <!-- BARRA 2: DIAMANTES PROPIOS (INCLUYE DESDE 40K = $3 USD) -->
                        <div class="bg-tiktokBlack p-5 rounded-2xl border border-gray-800 space-y-4">
                            <h3 class="text-sm font-bold text-tiktokPink flex items-center gap-2">
                                <i class="fas fa-gem"></i> 2. Progreso: Diamantes Propio (Pagos Creador)
                            </h3>
                            <p class="text-xs text-gray-400">40k ($3) | 80k ($5) | 150k ($10) | 300k ($20) | 500k ($30 USD).</p>

                            <div class="space-y-3">
                                <label class="text-xs text-gray-300">Diamantes Acumulados: <span id="val-diamantes" class="font-bold text-tiktokPink">0</span></label>
                                <input type="range" id="range-diamantes" min="0" max="500000" step="10000" value="0" oninput="calcLiveProgress()" class="w-full">
                            </div>

                            <div class="bg-tiktokDarkCard p-3 rounded-xl border border-gray-800 flex justify-between items-center text-xs">
                                <span>Pago Fijo Diamantes:</span>
                                <span id="bono-diamantes" class="font-bold text-emerald-400">$0.00 USD</span>
                            </div>
                        </div>
                    </div>

                    <!-- BARRA 3: CREADORES RECLUTADOS Y REQUISITOS DE DÍAS/HORAS -->
                    <div class="bg-tiktokBlack p-5 rounded-2xl border border-tiktokPink/40 space-y-4">
                        <h3 class="text-sm font-bold text-white flex items-center gap-2">
                            <i class="fas fa-users-cog text-tiktokPink"></i> 3. KPI Reclutamiento de Alto Potencial (Incentivos por Reclutados)
                        </h3>
                        
                        <div class="grid grid-cols-1 md:grid-cols-2 gap-4 text-xs">
                            <div>
                                <label class="block text-gray-400 mb-1">Creadores Ingresados (mínimo 8d / 20h = $3.00 USD c/u):</label>
                                <input type="number" id="num-reclutados" value="0" min="0" oninput="calcLiveProgress()" class="w-full bg-tiktokGray text-white p-2.5 rounded-xl border border-gray-700">
                            </div>
                            <div>
                                <label class="block text-gray-400 mb-1">Reclutados con 80k Diamantes (mín. 8d / 20h = +$10 USD):</label>
                                <input type="number" id="num-rec-80k" value="0" min="0" oninput="calcLiveProgress()" class="w-full bg-tiktokGray text-white p-2.5 rounded-xl border border-gray-700">
                            </div>
                            <div>
                                <label class="block text-gray-400 mb-1">Reclutados con 150k Diamantes (mín. 22d / 90h = +$20 USD):</label>
                                <input type="number" id="num-rec-150k" value="0" min="0" oninput="calcLiveProgress()" class="w-full bg-tiktokGray text-white p-2.5 rounded-xl border border-gray-700">
                            </div>
                            <div>
                                <label class="block text-gray-400 mb-1">Reclutados con 500k Diamantes (mín. 22d / 90h = +$55 USD):</label>
                                <input type="number" id="num-rec-500k" value="0" min="0" oninput="calcLiveProgress()" class="w-full bg-tiktokGray text-white p-2.5 rounded-xl border border-gray-700">
                            </div>
                        </div>

                        <div class="bg-tiktokDarkCard p-4 rounded-xl border border-gray-800 flex justify-between items-center">
                            <span class="text-xs text-gray-300 font-bold">Total Bonos por Reclutamiento:</span>
                            <span id="total-reclutamiento-text" class="text-base font-black text-emerald-400">$0.00 USD</span>
                        </div>
                    </div>

                    <!-- COMPETENCIA TOP 3 Y MENSAJE DE PREMIOS FUTUROS -->
                    <div class="bg-gradient-to-r from-tiktokBlack via-tiktokGray to-tiktokBlack p-6 rounded-2xl border border-tiktokCyan/40 text-center space-y-4">
                        <h3 class="text-sm font-bold text-tiktokCyan flex items-center justify-center gap-2">
                            <i class="fas fa-crown text-yellow-400"></i> Competencia Mensual: TOP 3 Reclutadores
                        </h3>
                        <div class="grid grid-cols-3 gap-3 max-w-lg mx-auto text-xs">
                            <div class="bg-tiktokBlack p-3 rounded-xl border border-yellow-500/50">
                                <div class="text-yellow-400 font-bold">🥇 Top 1</div>
                                <div class="font-extrabold text-white my-1">+$20.00 USD</div>
                            </div>
                            <div class="bg-tiktokBlack p-3 rounded-xl border border-gray-400/50">
                                <div class="text-gray-300 font-bold">🥈 Top 2</div>
                                <div class="font-extrabold text-white my-1">+$10.00 USD</div>
                            </div>
                            <div class="bg-tiktokBlack p-3 rounded-xl border border-amber-600/50">
                                <div class="text-amber-500 font-bold">🥉 Top 3</div>
                                <div class="font-extrabold text-white my-1">+$5.00 USD</div>
                            </div>
                        </div>

                        <!-- MENSAJE MOTIVACIONAL DE FUTURO -->
                        <div class="bg-tiktokDarkCard/80 p-3.5 rounded-xl border border-gray-800 text-xs text-gray-300 max-w-2xl mx-auto leading-relaxed">
                            🚀 <strong>¡Esto va para grande!</strong> En las próximas temporadas, los premios para el Top de Reclutadores incluirán <strong>celulares de alta gama</strong>, bonos especiales en efectivo y <strong>viajes de integración de la agencia</strong>.
                        </div>
                    </div>
                </div>
            </div>

            <!-- SECCIÓN 3: CENTRAL DE VIDEOS UGC (CON CATEGORÍAS Y 2 BOTONES) -->
            <div id="tab-videos-payments" class="tab-content hidden space-y-6">
                <div class="bg-tiktokDarkCard p-6 rounded-2xl border border-gray-800 shadow-xl space-y-6">
                    <h2 class="text-xl font-bold text-white flex items-center gap-2">
                        <i class="fas fa-video text-tiktokCyan"></i> Central de Videos UGC (Campañas Abiertas)
                    </h2>

                    <!-- DISCLAIMER DE APROBACIÓN DE VIDEOS -->
                    <div class="bg-tiktokBlack p-4 rounded-xl border border-tiktokCyan/30 text-xs text-gray-300 leading-relaxed space-y-1">
                        <span class="text-tiktokCyan font-bold">📌 Disclaimer & Proceso de Aprobación:</span>
                        <p>Todo contenido de video está sujeto a la evaluación y aprobación previa de la agencia. Nos comunicaremos contigo para confirmar la aprobación antes de realizar la liquidación mensual de tu pago.</p>
                    </div>

                    <!-- TARJETAS DE CATEGORÍAS DE VIDEOS -->
                    <div class="grid grid-cols-1 md:grid-cols-3 gap-4 text-xs mb-6">
                        <div class="bg-tiktokBlack p-4 rounded-xl border border-emerald-500/30">
                            <span class="text-emerald-400 font-bold">Categoría 1: Simples</span>
                            <div class="text-sm font-extrabold text-white my-1">$30,000 COP / Video</div>
                            <p class="text-gray-400">Edición básica y contenido testimonial directo aprobado por la agencia.</p>
                        </div>
                        <div class="bg-tiktokBlack p-4 rounded-xl border border-yellow-500/30">
                            <span class="text-yellow-400 font-bold">Categoría 2: Intermedios</span>
                            <div class="text-sm font-extrabold text-white my-1">$40,000 COP / Video</div>
                            <p class="text-gray-400">Videos dinámicos con mayor ritmo, texto en pantalla y recursos gráficos.</p>
                        </div>
                        <div class="bg-tiktokBlack p-4 rounded-xl border border-tiktokPink/30">
                            <span class="text-tiktokPink font-bold">Categoría 3: Avanzados</span>
                            <div class="text-sm font-extrabold text-white my-1">Desde $100,000 COP</div>
                            <p class="text-gray-400">Producción elaborada según el tiempo y nivel de edición solicitado.</p>
                        </div>
                    </div>

                    <!-- CONTENEDOR DE CAMPAÑAS ACTIVAS -->
                    <div id="video-campaigns-container" class="space-y-4">
                        <!-- CAMPAÑA 1 -->
                        <div class="bg-tiktokBlack p-5 rounded-2xl border border-gray-800 flex flex-col md:flex-row justify-between items-start md:items-center gap-4">
                            <div class="space-y-2 flex-1">
                                <div class="flex items-center gap-2">
                                    <span class="bg-emerald-500/20 text-emerald-400 text-[11px] px-2.5 py-0.5 rounded-full font-bold">Categoría Simple</span>
                                    <h3 class="font-bold text-base text-white">Video "Hablando bien de Rebelde Live"</h3>
                                </div>
                                <p class="text-xs text-gray-300 leading-relaxed">
                                    Graba un video vertical de 30-60 segundos contando tu experiencia o recomendando unirse a la agencia.
                                </p>
                                <div class="text-sm font-extrabold text-tiktokCyan">
                                    💵 Pago Asignado: $30,000 COP
                                </div>
                            </div>
                            <div class="flex flex-col sm:flex-row gap-2 w-full md:w-auto">
                                <button onclick="openDeliverModal('Video Hablando bien de Rebelde Live')" class="bg-tiktokCyan hover:bg-cyan-400 text-black font-bold py-2.5 px-4 rounded-xl transition text-xs whitespace-nowrap">
                                    <i class="fas fa-folder-open mr-1"></i> Enviar Borrador (Drive)
                                </button>
                                <a href="https://wa.me/573114835387?text=Hola%20Karen!%20Ya%20subi%20mi%20video%20para%20la%20campa%C3%B1a:%20Video%20Hablando%20bien%20de%20Rebelde%20Live." target="_blank" class="bg-emerald-600 hover:bg-emerald-500 text-white font-bold py-2.5 px-4 rounded-xl transition text-xs text-center whitespace-nowrap">
                                    <i class="fab fa-whatsapp mr-1"></i> Ya subí mi video
                                </a>
                            </div>
                        </div>

                        <!-- CAMPAÑA 2 -->
                        <div class="bg-tiktokBlack p-5 rounded-2xl border border-gray-800 flex flex-col md:flex-row justify-between items-start md:items-center gap-4">
                            <div class="space-y-2 flex-1">
                                <div class="flex items-center gap-2">
                                    <span class="bg-yellow-500/20 text-yellow-400 text-[11px] px-2.5 py-0.5 rounded-full font-bold">Categoría Intermedia</span>
                                    <h3 class="font-bold text-base text-white">Video "Promoción Convocatoria de Streamers"</h3>
                                </div>
                                <p class="text-xs text-gray-300 leading-relaxed">
                                    Video dinámico con ritmo y llamadas a la acción promoviendo la convocatoria de creadores para TikTok LIVE.
                                </p>
                                <div class="text-sm font-extrabold text-tiktokCyan">
                                    💵 Pago Asignado: $40,000 COP
                                </div>
                            </div>
                            <div class="flex flex-col sm:flex-row gap-2 w-full md:w-auto">
                                <button onclick="openDeliverModal('Video Promocion Convocatoria')" class="bg-tiktokCyan hover:bg-cyan-400 text-black font-bold py-2.5 px-4 rounded-xl transition text-xs whitespace-nowrap">
                                    <i class="fas fa-folder-open mr-1"></i> Enviar Borrador (Drive)
                                </button>
                                <a href="https://wa.me/573114835387?text=Hola%20Karen!%20Ya%20subi%20mi%20video%20para%20la%20campa%C3%B1a:%20Video%20Promocion%20Convocatoria." target="_blank" class="bg-emerald-600 hover:bg-emerald-500 text-white font-bold py-2.5 px-4 rounded-xl transition text-xs text-center whitespace-nowrap">
                                    <i class="fab fa-whatsapp mr-1"></i> Ya subí mi video
                                </a>
                            </div>
                        </div>
                    </div>
                </div>
            </div>

            <!-- SECCIÓN 4: CREACIÓN DE FLYERS -->
            <div id="tab-flyers-graphics" class="tab-content hidden space-y-6">
                <div class="bg-tiktokDarkCard p-6 rounded-2xl border border-gray-800 shadow-xl space-y-6">
                    <h2 class="text-xl font-bold text-white flex items-center gap-2">
                        <i class="fas fa-paint-brush text-tiktokPink"></i> Creación de Flyers y Contenido Gráfico
                    </h2>

                    <!-- DISCLAIMER DE COORDINACIÓN PREVIA -->
                    <div class="bg-tiktokBlack p-4 rounded-xl border border-tiktokPink/30 text-xs text-gray-300 leading-relaxed space-y-2">
                        <span class="text-tiktokPink font-bold">📌 Disclaimer & Proceso de Creación de Flyers:</span>
                        <p>Para participar en la creación de flyers y contenido gráfico, debes coordinar previamente con Karen por WhatsApp (+573114835387). Te entregaremos las pautas, imágenes y la información correspondiente para que estructures el flyer y la descripción. Revisaremos y aprobaremos la pieza gráfica antes de su liquidación.</p>
                    </div>

                    <div id="flyer-packages-container" class="grid grid-cols-1 md:grid-cols-3 gap-6">
                        <div class="bg-tiktokBlack p-5 rounded-2xl border border-gray-800 flex flex-col justify-between space-y-4">
                            <div>
                                <span class="text-xs font-bold text-tiktokPink bg-tiktokPink/10 px-2.5 py-1 rounded-full">Paquete Individual</span>
                                <h3 class="text-base font-bold text-white mt-3">1 Flyer Promocional</h3>
                                <p class="text-xs text-gray-400 mt-2 leading-relaxed">Diseño de 1 flyer en formato vertical según las pautas entregadas por la agencia + propuesta de copy.</p>
                                <div class="text-lg font-extrabold text-white mt-3">Coordinar Pago por WhatsApp</div>
                            </div>
                            <a href="https://wa.me/573114835387?text=Hola%20Karen!%20Quiero%20participar%20en%20la%20creacion%20de%20un%20Flyer%20y%20contenido%20grafico." target="_blank" class="w-full bg-tiktokPink hover:bg-rose-600 text-white font-bold py-2.5 rounded-xl transition text-xs text-center block">
                                <i class="fab fa-whatsapp mr-1"></i> Avisar por WhatsApp para Recibir Pautas
                            </a>
                        </div>
                    </div>
                </div>
            </div>

        </main>
    </div>

    <!-- FOOTER -->
    <footer class="border-t border-gray-800 py-6 text-center text-xs text-gray-500 bg-tiktokBlack mt-8">
        <div class="max-w-6xl mx-auto px-4">
            <p>© 2026 Rebelde Live Agency. Todos los derechos reservados.</p>
        </div>
    </footer>

    <!-- MODAL DE ENTREGA AL CORREO -->
    <div id="deliver-modal" class="fixed inset-0 bg-black/80 backdrop-blur-sm hidden flex items-center justify-center p-4 z-50">
        <div class="bg-tiktokDarkCard border border-gray-700 p-6 rounded-2xl max-w-md w-full space-y-4 shadow-2xl">
            <div class="flex justify-between items-center border-b border-gray-800 pb-3">
                <h3 id="deliver-modal-title" class="text-base font-bold text-white">Enviar Borrador (Google Drive)</h3>
                <button onclick="closeModal('deliver-modal')" class="text-gray-400 hover:text-white"><i class="fas fa-times"></i></button>
            </div>
            
            <p class="text-xs text-gray-300">Pega el enlace de tu carpeta de Google Drive (con permiso de lectura) para compartirlo al correo <strong>kanguritow15@gmail.com</strong>.</p>
            
            <div class="space-y-3">
                <div>
                    <label class="block text-xs text-gray-400 mb-1">Tu Usuario de TikTok / Nombre:</label>
                    <input type="text" id="deliver-user" placeholder="@tuusuario" class="w-full bg-tiktokBlack border border-gray-700 rounded-xl p-2.5 text-xs text-white">
                </div>
                <div>
                    <label class="block text-xs text-gray-400 mb-1">Enlace de Google Drive:</label>
                    <input type="url" id="deliver-drive" placeholder="https://drive.google.com/..." class="w-full bg-tiktokBlack border border-gray-700 rounded-xl p-2.5 text-xs text-white">
                </div>
            </div>

            <div class="flex justify-end gap-3 pt-2">
                <button onclick="closeModal('deliver-modal')" class="px-4 py-2 rounded-xl bg-gray-800 text-xs text-gray-300 font-bold">Cancelar</button>
                <button onclick="submitDeliverEmail()" class="px-4 py-2 rounded-xl bg-emerald-600 text-white font-bold text-xs flex items-center gap-1.5">
                    <i class="fas fa-envelope"></i> Compartir a Correo
                </button>
            </div>
        </div>
    </div>

    <!-- JS DE INTERACTIVIDAD CON PROTECCIÓN DE CLAVE SECRETA -->
    <script>
        let selectedItem = '';
        let isAdminUnlocked = false;

        function switchTab(tabId) {
            document.querySelectorAll('.tab-content').forEach(el => el.classList.add('hidden'));
            document.querySelectorAll('.tab-btn').forEach(btn => {
                btn.classList.remove('active');
                btn.classList.add('text-gray-400');
            });

            document.getElementById('tab-' + tabId).classList.remove('hidden');
            const activeBtn = document.getElementById('btn-' + tabId);
            activeBtn.classList.add('active');
            activeBtn.classList.remove('text-gray-400');
        }

        /* FUNCIÓN DE SEGURIDAD CON CLAVE PARA EL PANEL DE KAREN */
        function toggleAdminPanel() {
            const adminPanel = document.getElementById('admin-panel');
            if (adminPanel.classList.contains('hidden')) {
                if (!isAdminUnlocked) {
                    const pass = prompt('🔐 Ingresa la clave secreta de administración de Karen:');
                    if (pass === 'rebelde2026' || pass === '2026') {
                        isAdminUnlocked = true;
                        alert('✅ Acceso concedido al Panel de Karen.');
                        adminPanel.classList.remove('hidden');
                    } else if (pass !== null) {
                        alert('❌ Clave incorrecta. Solo Karen puede modificar las campañas.');
                    }
                } else {
                    adminPanel.classList.remove('hidden');
                }
            } else {
                adminPanel.classList.add('hidden');
            }
        }

        function calcCazatalentos() {
            const listas = parseFloat(document.getElementById('caza-listas').value) || 0;
            const msjs = parseFloat(document.getElementById('caza-msjs').value) || 0;

            const totalCOP = (listas * 3000) + (msjs * 5000);
            document.getElementById('caza-total-text').innerText = `$${totalCOP.toLocaleString('es-CO')} COP`;
            
            const pct = Math.min(((listas * 10) + (msjs * 10)), 100);
            document.getElementById('caza-progress-bar').style.width = pct + '%';
        }

        function calcLiveProgress() {
            const dias = parseInt(document.getElementById('range-dias').value);
            const horas = parseInt(document.getElementById('range-horas').value);
            const diamantes = parseInt(document.getElementById('range-diamantes').value);

            document.getElementById('val-dias').innerText = dias + ' días';
            document.getElementById('val-horas').innerText = horas + ' hrs';
            document.getElementById('val-diamantes').innerText = diamantes.toLocaleString('es-CO');

            let bonoTiempo = 0;
            if(dias >= 8 && horas >= 20) bonoTiempo = 0.32;
            if(dias >= 12 && horas >= 35) bonoTiempo = 1.00;
            if(dias >= 15 && horas >= 50) bonoTiempo = 2.00;
            if(dias >= 18 && horas >= 70) bonoTiempo = 3.50;
            if(dias >= 22 && horas >= 90) bonoTiempo = 5.00;

            document.getElementById('bono-tiempo').innerText = `$${bonoTiempo.toFixed(2)} USD`;

            let bonoDiamantes = 0;
            if(diamantes >= 40000) bonoDiamantes = 3;
            if(diamantes >= 80000) bonoDiamantes = 5;
            if(diamantes >= 150000) bonoDiamantes = 10;
            if(diamantes >= 300000) bonoDiamantes = 20;
            if(diamantes >= 500000) bonoDiamantes = 30;

            document.getElementById('bono-diamantes').innerText = `$${bonoDiamantes.toFixed(2)} USD`;

            const recs = parseInt(document.getElementById('num-reclutados').value) || 0;
            const rec80k = parseInt(document.getElementById('num-rec-80k').value) || 0;
            const rec150k = parseInt(document.getElementById('num-rec-150k').value) || 0;
            const rec500k = parseInt(document.getElementById('num-rec-500k').value) || 0;

            const totalRec = (recs * 3) + (rec80k * 10) + (rec150k * 20) + (rec500k * 55);
            document.getElementById('total-reclutamiento-text').innerText = `$${totalRec.toFixed(2)} USD`;
        }

        function openDeliverModal(title) {
            selectedItem = title;
            document.getElementById('deliver-modal-title').innerText = 'Enviar Borrador: ' + title;
            document.getElementById('deliver-modal').classList.remove('hidden');
        }

        function closeModal(id) {
            document.getElementById(id).classList.add('hidden');
        }

        function submitDeliverEmail() {
            const user = document.getElementById('deliver-user').value;
            const link = document.getElementById('deliver-drive').value;

            if(!user || !link) {
                alert('Por favor ingresa tu usuario y enlace de Google Drive.');
                return;
            }

            const mailto = `mailto:kanguritow15@gmail.com?subject=Entrega%20de%20Borrador:%20${encodeURIComponent(selectedItem)}&body=Hola%20Karen%20/%20Rebelde%20Live!%0AEnvio%20el%20enlace%20de%20Google%20Drive%20de%20mi%20borrador%20para:%20${encodeURIComponent(selectedItem)}%0A-%20Usuario:%20${encodeURIComponent(user)}%0A-%20Enlace%20Drive:%20${encodeURIComponent(link)}`;
            window.location.href = mailto;
            closeModal('deliver-modal');
        }

        function addVideoCampaign() {
            const title = document.getElementById('admin-video-title').value;
            const desc = document.getElementById('admin-video-desc').value;
            const cat = document.getElementById('admin-video-cat').value;

            if(!title) {
                alert('Ingresa el título de la campaña.');
                return;
            }

            const container = document.getElementById('video-campaigns-container');
            const html = `
                <div class="bg-tiktokBlack p-5 rounded-2xl border border-gray-800 flex flex-col md:flex-row justify-between items-start md:items-center gap-4">
                    <div class="space-y-2 flex-1">
                        <div class="flex items-center gap-2">
                            <span class="bg-tiktokCyan/20 text-tiktokCyan text-[11px] px-2.5 py-0.5 rounded-full font-bold">${cat}</span>
                            <h3 class="font-bold text-base text-white">${title}</h3>
                        </div>
                        <p class="text-xs text-gray-300 leading-relaxed">${desc}</p>
                    </div>
                    <div class="flex flex-col sm:flex-row gap-2 w-full md:w-auto">
                        <button onclick="openDeliverModal('${title}')" class="bg-tiktokCyan hover:bg-cyan-400 text-black font-bold py-2.5 px-4 rounded-xl transition text-xs whitespace-nowrap">
                            <i class="fas fa-folder-open mr-1"></i> Enviar Borrador (Drive)
                        </button>
                        <a href="https://wa.me/573114835387?text=Hola%20Karen!%20Ya%20subi%20mi%20video%20para%20la%20campa%C3%B1a:%20${encodeURIComponent(title)}" target="_blank" class="bg-emerald-600 hover:bg-emerald-500 text-white font-bold py-2.5 px-4 rounded-xl transition text-xs text-center whitespace-nowrap">
                            <i class="fab fa-whatsapp mr-1"></i> Ya subí mi video
                        </a>
                    </div>
                </div>
            `;
            container.insertAdjacentHTML('beforeend', html);
            alert('¡Campaña agregada con éxito!');
            toggleAdminPanel();
        }

        function addFlyerPackage() {
            const title = document.getElementById('admin-flyer-title').value;
            const desc = document.getElementById('admin-flyer-desc').value;
            const price = document.getElementById('admin-flyer-price').value;

            if(!title) {
                alert('Ingresa el título del paquete de flyers.');
                return;
            }

            const container = document.getElementById('flyer-packages-container');
            const html = `
                <div class="bg-tiktokBlack p-5 rounded-2xl border border-gray-800 flex flex-col justify-between space-y-4">
                    <div>
                        <span class="text-xs font-bold text-tiktokPink bg-tiktokPink/10 px-2.5 py-1 rounded-full">Paquete Personalizado</span>
                        <h3 class="text-base font-bold text-white mt-3">${title}</h3>
                        <p class="text-xs text-gray-400 mt-2 leading-relaxed">${desc}</p>
                        <div class="text-lg font-extrabold text-white mt-3">${price}</div>
                    </div>
                    <a href="https://wa.me/573114835387?text=Hola%20Karen!%20Quiero%20participar%20en%20el%20paquete:%20${encodeURIComponent(title)}" target="_blank" class="w-full bg-tiktokPink hover:bg-rose-600 text-white font-bold py-2.5 rounded-xl transition text-xs text-center block">
                        <i class="fab fa-whatsapp mr-1"></i> Avisar por WhatsApp para Recibir Pautas
                    </a>
                </div>
            `;
            container.insertAdjacentHTML('beforeend', html);
            alert('¡Paquete publicado con éxito!');
            toggleAdminPanel();
        }
    </script>
</body>
</html>
