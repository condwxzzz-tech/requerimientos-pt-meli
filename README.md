[Uploading index.html…]()
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Sistema de Gestión de Requerimientos Logísticos PT–MeLi</title>
    <!-- Tailwind CSS para diseño moderno y adaptable -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Fuente Inter para legibilidad limpia -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
    <!-- Lucide Icons para iconografía profesional -->
    <script src="https://unpkg.com/lucide@latest"></script>
    <style>
        body {
            font-family: 'Inter', sans-serif;
            background-color: #f4f7f9;
        }
        /* Personalización sutil de barra de desplazamiento */
        ::-webkit-scrollbar {
            width: 6px;
            height: 6px;
        }
        ::-webkit-scrollbar-track {
            background: #e2e8f0;
            border-radius: 9999px;
        }
        ::-webkit-scrollbar-thumb {
            background: #94a3b8;
            border-radius: 9999px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: #64748b;
        }
        .mex-pill-active {
            background: linear-gradient(135deg, #2b7cb3 0%, #1e5a85 100%);
            color: #ffffff;
            border-color: #1e5a85;
            box-shadow: 0 4px 12px rgba(43, 124, 179, 0.25);
        }
    </style>
</head>
<body class="text-slate-800 antialiased min-h-screen flex flex-col">

    <!-- ENCABEZADO CORPORATIVO: PLASTIC TRADE & MERCADO LIBRE -->
    <header class="bg-white border-b border-slate-200 sticky top-0 z-30 shadow-sm">
        <div class="max-w-[1440px] mx-auto px-4 sm:px-6 lg:px-8 py-3">
            <!-- Título Superior del Sistema -->
            <div class="pb-2.5 mb-2.5 border-b border-slate-100 flex items-center justify-between">
                <h1 class="text-sm sm:text-base font-extrabold tracking-tight text-slate-800">
                    Sistema de Gestión de Requerimientos Logísticos <span class="text-[#2b7cb3]">PT–MeLi</span>
                </h1>
            </div>

            <div class="flex flex-col md:flex-row md:items-center md:justify-between gap-4">
                <!-- Logos de Alianza Operativa -->
                <div class="flex items-center justify-between md:justify-start gap-4 sm:gap-6">
                    <!-- Logo Plastic Trade (Isotipo triangular fiel al original con trazos entrelazados y barra verde) -->
                    <div class="flex items-center gap-3">
                        <svg class="w-14 h-12 flex-shrink-0" viewBox="0 0 130 112" fill="none" xmlns="http://www.w3.org/2000/svg" aria-label="Logo Plastic Trade">
                            <!-- Brazo superior y diagonal derecha descendente azul -->
                            <polygon points="64,4 54,21 97,94 117,94" fill="#3484ba"/>
                            <!-- Brazo izquierdo ascendente e interior en ángulo azul -->
                            <polygon points="48,32 3,108 23,108 48,65 65,94 85,94" fill="#3484ba"/>
                            <!-- Base horizontal inferior azul -->
                            <polygon points="46,91 36,108 126,108 116,91" fill="#3484ba"/>
                            <!-- Barra recta horizontal verde en el hueco inferior derecho -->
                            <polygon points="73,77 69,85 112,85 107,77" fill="#76b843"/>
                        </svg>
                        <div>
                            <div class="flex items-baseline italic tracking-wider font-extrabold text-xl sm:text-2xl leading-none" style="font-stretch: expanded;">
                                <span class="text-[#3484ba]">PLASTIC</span>
                                <span class="text-[#76b843] ml-2">TRADE</span>
                            </div>
                            <p class="text-[10px] sm:text-[11px] font-semibold tracking-[0.26em] text-[#737373] mt-1.5 uppercase">
                                SMART PACKAGING
                            </p>
                        </div>
                    </div>

                    <!-- Separador Vertical -->
                    <div class="h-10 w-px bg-slate-200 hidden sm:block"></div>

                    <!-- Logo Mercado Libre  -->
                    <div class="flex items-center gap-2.5 bg-slate-50 px-3 py-1.5 rounded-xl border border-slate-200/80">
                        <svg class="w-12 h-9 flex-shrink-0" viewBox="0 0 120 86" fill="none" xmlns="http://www.w3.org/2000/svg" aria-label="Logo Mercado Libre">
                            <!-- Sombra base azul marino -->
                            <ellipse cx="60" cy="45" rx="56" ry="37" fill="#2d3277"/>
                            <!-- Óvalo principal amarillo -->
                            <ellipse cx="60" cy="41" rx="54" ry="35" fill="#ffe600" stroke="#2d3277" stroke-width="3.5"/>
                            <!-- Silueta blanca del apretón de manos -->
                            <path d="M12 31C23 34 33 35 41 33C47 28 55 26 63 29C71 32 78 34 86 33C94 32 101 29 108 26L111 39C102 42 94 44 86 44L83 48C85 51 83 55 79 56C78 59 74 61 70 60C68 63 64 64 60 62C56 65 51 64 49 60C46 62 41 61 39 57C35 58 31 55 31 51C24 49 17 47 9 44L12 31Z" fill="#ffffff"/>
                            <!-- Líneas de detalle del apretón de manos -->
                            <path d="M11 31C22 34 32 35 40 33M109 27C100 31 92 33 84 33C75 33 67 27 59 27C51 27 45 31 39 36C36 39 38 43 42 43C46 43 50 38 55 37C60 36 65 39 70 44L82 54" stroke="#2d3277" stroke-width="3.2" stroke-linecap="round" stroke-linejoin="round"/>
                            <path d="M9 44C17 47 24 48 31 49M111 40C102 43 94 45 86 45" stroke="#2d3277" stroke-width="3.2" stroke-linecap="round"/>
                            <!-- Dedos entrelazados --> 
                            <path d="M32 49C31 53 34 56 38 55C38 59 42 61 46 59C47 63 52 64 55 61C57 64 62 64 64 60" stroke="#2d3277" stroke-width="3" stroke-linecap="round" stroke-linejoin="round"/>
                            <path d="M64 60L71 54M70 59L77 53M76 56L82 51" stroke="#2d3277" stroke-width="2.8" stroke-linecap="round"/>
                        </svg>
                        <div class="leading-tight">
                            <span class="block text-xs font-extrabold text-[#2d3277]">Mercado Libre</span>
                            <span class="block text-[11px] font-medium text-[#64748b]">Operación Logística</span>
                        </div>
                    </div>
                </div>

                <!-- Acción Principal del Sistema -->
                <div class="flex flex-wrap items-center gap-2.5">
                    <button onclick="abrirModalFormulario()" class="inline-flex items-center gap-2 px-4 py-2.5 rounded-xl text-xs sm:text-sm font-semibold text-white bg-gradient-to-r from-[#2b7cb3] to-[#236694] hover:from-[#236694] hover:to-[#1a4e73] shadow-md shadow-[#2b7cb3]/25 transition cursor-pointer">
                        <i data-lucide="plus-circle" class="w-4 h-4"></i>
                        <span>Nuevo Requerimiento</span>
                    </button>
                </div>
            </div>
        </div>
    </header>

    <!-- CONTENIDO PRINCIPAL -->
    <main class="flex-1 max-w-[1440px] w-full mx-auto px-4 sm:px-6 lg:px-8 py-6 space-y-6">

        <!-- BARRA DE SECCIONES POR CENTRO DE DISTRIBUCIÓN -->
        <section class="bg-white rounded-2xl border border-slate-200 p-4 shadow-sm">
            <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2 mb-3">
                <div class="flex items-center gap-2">
                    <span class="w-2.5 h-2.5 rounded-full bg-[#76b843]"></span>
                    <h2 class="text-sm font-bold uppercase tracking-wider text-slate-700">Todos los Centros de Distribución</h2>
                </div>
                <span class="text-xs text-slate-500">Selecciona un centro para filtrar sus pendientes o registrar uno nuevo en esa sección</span>
            </div>

            <!-- Contenedor de Pestañas de los 15 Centros -->
            <div id="contenedor-pestanas-mex" class="flex items-center gap-2 overflow-x-auto pb-2 pt-1">
            </div>
        </section>

        <!-- TARJETAS DE INDICADORES (KPIs) DE LA SECCIÓN ACTUAL -->
        <section class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-5 gap-3 sm:gap-4">
            <!-- Total -->
            <div class="bg-white rounded-2xl border border-slate-200 p-4 shadow-sm flex items-center justify-between">
                <div>
                    <p class="text-xs font-semibold text-slate-500 uppercase">Total en Vista</p>
                    <p id="kpi-total" class="text-2xl font-extrabold text-slate-800 mt-1">0</p>
                    <p id="kpi-subtitulo" class="text-[11px] text-[#2b7cb3] font-medium mt-0.5">Todos los centros</p>
                </div>
                <div class="w-10 h-10 rounded-xl bg-blue-50 text-[#2b7cb3] flex items-center justify-center">
                    <i data-lucide="layers" class="w-5 h-5"></i>
                </div>
            </div>

            <!-- Pendiente -->
            <div class="bg-white rounded-2xl border border-slate-200 p-4 shadow-sm flex items-center justify-between">
                <div>
                    <p class="text-xs font-semibold text-amber-600 uppercase">Pendientes</p>
                    <p id="kpi-pendiente" class="text-2xl font-extrabold text-slate-800 mt-1">0</p>
                    <p class="text-[11px] text-slate-400 mt-0.5">Por iniciar</p>
                </div>
                <div class="w-10 h-10 rounded-xl bg-amber-50 text-amber-600 flex items-center justify-center">
                    <i data-lucide="clock" class="w-5 h-5"></i>
                </div>
            </div>

            <!-- En proceso -->
            <div class="bg-white rounded-2xl border border-slate-200 p-4 shadow-sm flex items-center justify-between">
                <div>
                    <p class="text-xs font-semibold text-sky-600 uppercase">En Proceso</p>
                    <p id="kpi-proceso" class="text-2xl font-extrabold text-slate-800 mt-1">0</p>
                    <p class="text-[11px] text-slate-400 mt-0.5">En ejecución</p>
                </div>
                <div class="w-10 h-10 rounded-xl bg-sky-50 text-sky-600 flex items-center justify-center">
                    <i data-lucide="loader-2" class="w-5 h-5"></i>
                </div>
            </div>

            <!-- Enviado -->
            <div class="bg-white rounded-2xl border border-slate-200 p-4 shadow-sm flex items-center justify-between">
                <div>
                    <p class="text-xs font-semibold text-indigo-600 uppercase">En espera</p>
                    <p id="kpi-enviado" class="text-2xl font-extrabold text-slate-800 mt-1">0</p>
                    <p class="text-[11px] text-slate-400 mt-0.5">En validación</p>
                </div>
                <div class="w-10 h-10 rounded-xl bg-indigo-50 text-indigo-600 flex items-center justify-center">
                    <i data-lucide="send" class="w-5 h-5"></i>
                </div>
            </div>

            <!-- Concluido -->
            <div class="bg-white rounded-2xl border border-slate-200 p-4 shadow-sm flex items-center justify-between col-span-2 sm:col-span-1">
                <div>
                    <p class="text-xs font-semibold text-[#5a9430] uppercase">Concluidos</p>
                    <p id="kpi-concluido" class="text-2xl font-extrabold text-slate-800 mt-1">0</p>
                    <p class="text-[11px] text-slate-400 mt-0.5">Atendidos y cerrados</p>
                </div>
                <div class="w-10 h-10 rounded-xl bg-emerald-50 text-[#76b843] flex items-center justify-center">
                    <i data-lucide="check-circle-2" class="w-5 h-5"></i>
                </div>
            </div>
        </section>

        <!-- BARRA DE BÚSQUEDA, FILTROS Y TABLA DE REQUERIMIENTOS -->
        <section class="bg-white rounded-2xl border border-slate-200 shadow-sm overflow-hidden">
            <!-- Controles de filtrado -->
            <div class="p-4 sm:p-5 border-b border-slate-200 bg-slate-50/60 flex flex-col lg:flex-row lg:items-center justify-between gap-4">
                <div>
                    <div class="flex items-center gap-2.5">
                        <h3 id="titulo-tabla-seccion" class="text-base sm:text-lg font-bold text-slate-800">Todos los Centros de Distribución</h3>
                        <span id="badge-conteo-tabla" class="px-2.5 py-0.5 text-xs font-bold rounded-full bg-[#2b7cb3]/10 text-[#2b7cb3]">0 registros</span>
                    </div>
                    <p class="text-xs text-slate-500 mt-0.5">Catálogo de seguimiento y control de requerimientos logísticos</p>
                </div>

                <div class="flex flex-col sm:flex-row items-stretch sm:items-center gap-3">
                    <!-- Buscador -->
                    <div class="relative flex-1 sm:w-64">
                        <i data-lucide="search" class="w-4 h-4 text-slate-400 absolute left-3.5 top-1/2 -translate-y-1/2"></i>
                        <input type="text" id="input-busqueda" oninput="renderizarInterfaz()" placeholder="Buscar ID, responsable, categoría..." class="w-full pl-10 pr-4 py-2 text-sm bg-white border border-slate-300 rounded-xl focus:outline-none focus:ring-2 focus:ring-[#2b7cb3] focus:border-transparent">
                    </div>

                    <!-- Filtro por Categoría -->
                    <select id="filtro-categoria" onchange="renderizarInterfaz()" class="px-3.5 py-2 text-sm bg-white border border-slate-300 rounded-xl font-medium text-slate-700 focus:outline-none focus:ring-2 focus:ring-[#2b7cb3]">
                        <option value="TODAS">Todas las categorías</option>
                        <option value="Equipos y Herramientas">Equipos y Herramientas</option>
                        <option value="Equipo de Protección Personal EPP">Equipo de Protección Personal EPP</option>
                        <option value="Mantenimiento">Mantenimiento</option>
                        <option value="Documentación y permisos">Documentación y permisos</option>
                        <option value="Personal y asuntos laborales">Personal y asuntos laborales</option>
                        <option value="Coordinación de ingreso de equipos">Coordinación de ingreso de equipos</option>
                        <option value="Transporte y coordinación de unidades">Transporte y coordinación de unidades</option>
                    </select>

                    <!-- Filtro por Estado -->
                    <select id="filtro-estado" onchange="renderizarInterfaz()" class="px-3.5 py-2 text-sm bg-white border border-slate-300 rounded-xl font-medium text-slate-700 focus:outline-none focus:ring-2 focus:ring-[#2b7cb3]">
                        <option value="TODOS">Todos los estados</option>
                        <option value="Pendiente">Pendiente</option>
                        <option value="En proceso">En proceso</option>
                        <option value="En espera">En espera</option>
                        <option value="Concluido">Concluido</option>
                    </select>
                </div>
            </div>

            <!-- Tabla Responsiva -->
            <div class="overflow-x-auto">
                <table class="w-full text-left border-collapse">
                    <thead>
                        <tr class="bg-slate-100/80 border-b border-slate-200 text-[11px] font-bold uppercase tracking-wider text-slate-600">
                            <th class="py-3.5 px-4">ID Req.</th>
                            <th class="py-3.5 px-4">Centro</th>
                            <th class="py-3.5 px-4">Recepción</th>
                            <th class="py-3.5 px-4">Categoría</th>
                            <th class="py-3.5 px-4 min-w-[230px]">Descripción del Requerimiento</th>
                            <th class="py-3.5 px-4">Responsable</th>
                            <th class="py-3.5 px-4">Compromiso</th>
                            <th class="py-3.5 px-4">Días restantes</th>
                            <th class="py-3.5 px-4">Estado</th>
                            <th class="py-3.5 px-4 text-right">Acciones</th>
                        </tr>
                    </thead>
                    <tbody id="cuerpo-tabla-pendientes" class="divide-y divide-slate-200 text-sm">
                        <!-- Filas generadas dinámicamente desde la variable única -->
                    </tbody>
                </table>
            </div>

            <!-- Estado Vacío -->
            <div id="estado-vacio" class="hidden py-14 px-6 text-center">
                <div class="w-14 h-14 rounded-2xl bg-slate-100 text-slate-400 flex items-center justify-center mx-auto mb-3">
                    <i data-lucide="clipboard-list" class="w-7 h-7"></i>
                </div>
                <h4 class="text-base font-bold text-slate-700">Sin requerimientos en esta vista</h4>
                <p id="texto-estado-vacio" class="text-xs sm:text-sm text-slate-500 max-w-md mx-auto mt-1">
                    No hay requerimientos registrados aún. Pulsa el botón para agregar el primer pendiente (REQ-001).
                </p>
                <button onclick="abrirModalFormulario()" class="mt-4 inline-flex items-center gap-2 px-4 py-2 rounded-xl text-xs font-semibold text-white bg-[#2b7cb3] hover:bg-[#236694] transition cursor-pointer">
                    <i data-lucide="plus" class="w-4 h-4"></i>
                    Registrar primer requerimiento
                </button>
            </div>
        </section>
    </main>

    <!-- ===================================================================== -->
    <!-- MODAL 1: FORMULARIO DE REGISTRO Y EDICIÓN (SECCIONES A, B, C Y D)     -->
    <!-- ===================================================================== -->
    <div id="modal-formulario" class="fixed inset-0 z-50 hidden items-center justify-center bg-slate-900/60 backdrop-blur-xs p-3 sm:p-5 overflow-y-auto">
        <div class="bg-white rounded-2xl shadow-2xl border border-slate-200 w-full max-w-4xl max-h-[92vh] flex flex-col overflow-hidden my-auto">
            <!-- Cabecera del Modal -->
            <div class="px-5 py-4 bg-gradient-to-r from-[#2b7cb3] to-[#1e5a85] text-white flex items-center justify-between">
                <div class="flex items-center gap-2.5">
                    <i data-lucide="file-plus-2" class="w-5 h-5 text-[#ffe600]"></i>
                    <div>
                        <h3 id="titulo-modal-form" class="font-bold text-base sm:text-lg leading-tight">Registrar Nuevo Requerimiento</h3>
                        <p class="text-xs text-blue-100">Completa los campos del catálogo logístico Plastic Trade – Mercado Libre</p>
                    </div>
                </div>
                <button onclick="cerrarModalFormulario()" class="p-1.5 rounded-lg text-white/80 hover:text-white hover:bg-white/10 transition cursor-pointer">
                    <i data-lucide="x" class="w-5 h-5"></i>
                </button>
            </div>

            <!-- Cuerpo del Formulario con Scroll -->
            <form id="form-requerimiento" onsubmit="guardarRequerimiento(event)" class="p-5 sm:p-6 overflow-y-auto space-y-6">
                <input type="hidden" id="indice-edicion" value="-1">

                <!-- SECCIÓN A: IDENTIFICACIÓN Y RECEPCIÓN DEL REQUERIMIENTO -->
                <div class="rounded-xl border border-slate-200 overflow-hidden">
                    <div class="bg-[#4f7932] text-white px-4 py-2 text-xs sm:text-sm font-bold tracking-wide flex items-center gap-2">
                        <span>A. Identificación y recepción del requerimiento</span>
                    </div>
                    <div class="p-4 bg-[#f4f9f1] grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4">
                        <!-- 1. ID del requerimiento -->
                        <div>
                            <label class="block text-xs font-bold text-slate-700 mb-1">1. ID del requerimiento *</label>
                            <input type="text" id="campo-id" required placeholder="Ej. REQ-001" class="w-full px-3 py-2 text-sm bg-white border border-slate-300 rounded-xl font-mono font-semibold focus:ring-2 focus:ring-[#2b7cb3] focus:outline-none">
                        </div>

                        <!-- 2. Fecha de recepción -->
                        <div>
                            <label class="block text-xs font-bold text-slate-700 mb-1">2. Fecha de recepción *</label>
                            <input type="date" id="campo-fecha-recepcion" required class="w-full px-3 py-2 text-sm bg-white border border-slate-300 rounded-xl focus:ring-2 focus:ring-[#2b7cb3] focus:outline-none">
                        </div>

                        <!-- 3. Centro de distribución -->
                        <div>
                            <label class="block text-xs font-bold text-slate-700 mb-1">3. Centro de distribución *</label>
                            <select id="campo-centro" required class="w-full px-3 py-2 text-sm bg-white border border-slate-300 rounded-xl font-semibold text-slate-800 focus:ring-2 focus:ring-[#2b7cb3] focus:outline-none">
                                <!-- Opciones llenadas por JS -->
                            </select>
                        </div>

                        <!-- 4. Categoría -->
                        <div>
                            <label class="block text-xs font-bold text-slate-700 mb-1">4. Categoría *</label>
                            <select id="campo-categoria" required class="w-full px-3 py-2 text-sm bg-white border border-slate-300 rounded-xl focus:ring-2 focus:ring-[#2b7cb3] focus:outline-none">
                                <option value="Equipos y Herramientas">Equipos y Herramientas</option>
                                <option value="Equipo de Protección Personal EPP">Equipo de Protección Personal EPP</option>
                                <option value="Mantenimiento">Mantenimiento</option>
                                <option value="Documentación y permisos">Documentación y permisos</option>
                                <option value="Personal y asuntos laborales">Personal y asuntos laborales</option>
                                <option value="Coordinación de ingreso de equipos">Coordinación de ingreso de equipos</option>
                                <option value="Transporte y coordinación de unidades">Transporte y coordinación de unidades</option>
                            </select>
                        </div>

                        <!-- 5. Descripción del requerimiento -->
                        <div class="sm:col-span-2 lg:col-span-4">
                            <label class="block text-xs font-bold text-slate-700 mb-1">5. Descripción del requerimiento *</label>
                            <textarea id="campo-descripcion" rows="2" required placeholder="Explicación detallada de lo solicitado, características, cantidades o condiciones necesarias (ej. Sustitución de llanta del apilador)" class="w-full px-3 py-2 text-sm bg-white border border-slate-300 rounded-xl focus:ring-2 focus:ring-[#2b7cb3] focus:outline-none"></textarea>
                        </div>
                    </div>
                </div>

                <!-- SECCIÓN B: ASIGNACIÓN Y PROGRAMACIÓN -->
                <div class="rounded-xl border border-slate-200 overflow-hidden">
                    <div class="bg-[#4f7932] text-white px-4 py-2 text-xs sm:text-sm font-bold tracking-wide flex items-center gap-2">
                        <span>B. Asignación y programación</span>
                    </div>
                    <div class="p-4 bg-[#f4f9f1] grid grid-cols-1 sm:grid-cols-3 gap-4">
                        <!-- 6. Responsable principal -->
                        <div>
                            <label class="block text-xs font-bold text-slate-700 mb-1">6. Responsable principal *</label>
                            <input type="text" id="campo-responsable" required placeholder="Ej. Braulio" class="w-full px-3 py-2 text-sm bg-white border border-slate-300 rounded-xl focus:ring-2 focus:ring-[#2b7cb3] focus:outline-none">
                        </div>

                        <!-- 7. Personal de apoyo -->
                        <div>
                            <label class="block text-xs font-bold text-slate-700 mb-1">7. Personal de apoyo</label>
                            <input type="text" id="campo-apoyo" placeholder="Ej. Técnico de mantenimiento" class="w-full px-3 py-2 text-sm bg-white border border-slate-300 rounded-xl focus:ring-2 focus:ring-[#2b7cb3] focus:outline-none">
                        </div>

                        <!-- 8. Fecha compromiso -->
                        <div>
                            <label class="block text-xs font-bold text-slate-700 mb-1">8. Fecha compromiso *</label>
                            <input type="date" id="campo-fecha-compromiso" required class="w-full px-3 py-2 text-sm bg-white border border-slate-300 rounded-xl focus:ring-2 focus:ring-[#2b7cb3] focus:outline-none">
                        </div>
                    </div>
                </div>

                <!-- SECCIÓN C: SEGUIMIENTO Y CONTROL -->
                <div class="rounded-xl border border-slate-200 overflow-hidden">
                    <div class="bg-[#4f7932] text-white px-4 py-2 text-xs sm:text-sm font-bold tracking-wide flex items-center gap-2">
                        <span>C. Seguimiento y control</span>
                    </div>
                    <div class="p-4 bg-[#f4f9f1] grid grid-cols-1 sm:grid-cols-2 gap-4">
                        <!-- 9. Documentación relacionada -->
                        <div>
                            <label class="block text-xs font-bold text-slate-700 mb-1">9. Documentación relacionada</label>
                            <input type="text" id="campo-documentacion" placeholder="Ej. Permiso de ingreso, cotización #402" class="w-full px-3 py-2 text-sm bg-white border border-slate-300 rounded-xl focus:ring-2 focus:ring-[#2b7cb3] focus:outline-none">
                        </div>

                        <!-- 10. Estado -->
                        <div>
                            <label class="block text-xs font-bold text-slate-700 mb-1">10. Estado *</label>
                            <select id="campo-estado" required class="w-full px-3 py-2 text-sm bg-white border border-slate-300 rounded-xl font-semibold text-slate-800 focus:ring-2 focus:ring-[#2b7cb3] focus:outline-none">
                                <option value="Pendiente">Pendiente</option>
                                <option value="En proceso">En proceso</option>
                                <option value="En espera">En espera</option>
                                <option value="Concluido">Concluido</option>
                            </select>
                        </div>

                        <!-- 11. Descripción del avance -->
                        <div class="sm:col-span-2">
                            <label class="block text-xs font-bold text-slate-700 mb-1">11. Descripción del avance</label>
                            <textarea id="campo-avance" rows="2" placeholder="Actividades realizadas y acciones pendientes (ej. Se solicitó al proveedor la disponibilidad de la refacción.)" class="w-full px-3 py-2 text-sm bg-white border border-slate-300 rounded-xl focus:ring-2 focus:ring-[#2b7cb3] focus:outline-none"></textarea>
                        </div>
                    </div>
                </div>

                <!-- SECCIÓN D: CIERRE DEL REQUERIMIENTO -->
                <div class="rounded-xl border border-slate-200 overflow-hidden">
                    <div class="bg-[#4f7932] text-white px-4 py-2 text-xs sm:text-sm font-bold tracking-wide flex items-center gap-2">
                        <span>D. Cierre del requerimiento</span>
                    </div>
                    <div class="p-4 bg-[#f4f9f1] grid grid-cols-1 sm:grid-cols-2 gap-4">
                        <!-- 12. Resultado de atención -->
                        <div class="sm:col-span-2">
                            <label class="block text-xs font-bold text-slate-700 mb-1">12. Resultado de atención</label>
                            <textarea id="campo-resultado" rows="2" placeholder="Descripción del resultado obtenido al atender el requerimiento (ej. Se realizó el cambio de llanta del apilador)" class="w-full px-3 py-2 text-sm bg-white border border-slate-300 rounded-xl focus:ring-2 focus:ring-[#2b7cb3] focus:outline-none"></textarea>
                        </div>

                        <!-- 13. Evidencia de cierre (Texto/Enlace + Archivo opcional) -->
                        <div>
                            <label class="block text-xs font-bold text-slate-700 mb-1">13. Evidencia de cierre (Descripción o enlace)</label>
                            <input type="text" id="campo-evidencia-texto" placeholder="Ej. Fotografía del equipo reparado / URL respaldo" class="w-full px-3 py-2 text-sm bg-white border border-slate-300 rounded-xl focus:ring-2 focus:ring-[#2b7cb3] focus:outline-none">
                        </div>

                        <div>
                            <label class="block text-xs font-bold text-slate-700 mb-1">Adjuntar comprobante / fotografía (Opcional)</label>
                            <div class="flex items-center gap-2.5">
                                <div class="flex-1 min-w-0">
                                    <input type="file" id="campo-evidencia-archivo" accept="image/*,.pdf" onchange="procesarArchivoEvidencia(event)" class="w-full text-xs text-slate-600 file:mr-3 file:py-2 file:px-3 file:rounded-xl file:border-0 file:text-xs file:font-semibold file:bg-[#2b7cb3]/10 file:text-[#2b7cb3] hover:file:bg-[#2b7cb3]/20 cursor-pointer">
                                    <p id="nombre-archivo-cargado" class="text-[11px] text-emerald-700 font-medium mt-1 truncate hidden"></p>
                                </div>
                                <div id="contenedor-preview-evidencia" class="hidden flex-shrink-0 w-12 h-12 rounded-xl border border-slate-300 bg-white overflow-hidden shadow-xs">
                                    <img id="img-preview-evidencia" src="" alt="Vista previa" class="w-full h-full object-cover">
                                </div>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Botones de Acción del Formulario -->
                <div class="flex items-center justify-end gap-3 pt-2 border-t border-slate-200">
                    <button type="button" onclick="cerrarModalFormulario()" class="px-4 py-2.5 rounded-xl text-sm font-semibold text-slate-600 bg-slate-100 hover:bg-slate-200 transition cursor-pointer">
                        Cancelar
                    </button>
                    <button type="submit" class="inline-flex items-center gap-2 px-5 py-2.5 rounded-xl text-sm font-semibold text-white bg-gradient-to-r from-[#76b843] to-[#5d9632] hover:from-[#5d9632] hover:to-[#4a7a26] shadow-md shadow-[#76b843]/25 transition cursor-pointer">
                        <i data-lucide="save" class="w-4 h-4"></i>
                        <span>Guardar en Sistema</span>
                    </button>
                </div>
            </form>
        </div>
    </div>

    <!-- ===================================================================== -->
    <!-- MODAL 2: FICHA DE DETALLE COMPLETO DEL REQUERIMIENTO                  -->
    <!-- ===================================================================== -->
    <div id="modal-detalle" class="fixed inset-0 z-50 hidden items-center justify-center bg-slate-900/60 backdrop-blur-xs p-3 sm:p-5 overflow-y-auto">
        <div class="bg-white rounded-2xl shadow-2xl border border-slate-200 w-full max-w-3xl max-h-[90vh] flex flex-col overflow-hidden my-auto">
            <div class="px-5 py-4 bg-slate-800 text-white flex items-center justify-between">
                <div class="flex items-center gap-2.5">
                    <span id="detalle-id-badge" class="px-2.5 py-1 rounded-lg bg-[#ffe600] text-[#2d3277] font-mono font-extrabold text-xs">REQ-001</span>
                    <h3 class="font-bold text-base sm:text-lg">Ficha Técnica del Requerimiento</h3>
                </div>
                <button onclick="cerrarModalDetalle()" class="p-1.5 rounded-lg text-slate-300 hover:text-white hover:bg-white/10 transition cursor-pointer">
                    <i data-lucide="x" class="w-5 h-5"></i>
                </button>
            </div>
            <div id="contenido-modal-detalle" class="p-5 sm:p-6 overflow-y-auto space-y-5 text-sm">
                <!-- Se llena dinámicamente -->
            </div>
            <div class="px-5 py-3.5 bg-slate-50 border-t border-slate-200 flex justify-end">
                <button onclick="cerrarModalDetalle()" class="px-4 py-2 rounded-xl text-xs sm:text-sm font-semibold text-slate-700 bg-white border border-slate-300 hover:bg-slate-100 transition cursor-pointer">
                    Cerrar vista
                </button>
            </div>
        </div>
    </div>

    <!-- NOTIFICACIÓN FLOTANTE (TOAST) -->
    <div id="toast-notificacion" class="fixed bottom-5 right-5 z-50 hidden items-center gap-3 px-4 py-3 rounded-xl bg-slate-900 text-white text-xs sm:text-sm font-medium shadow-xl border border-slate-700">
        <i data-lucide="check-circle" class="w-4 h-4 text-[#76b843]"></i>
        <span id="toast-mensaje">Operación realizada con éxito</span>
    </div>

    <!-- ===================================================================== -->
    <!-- LÓGICA DE APLICACIÓN EN JAVASCRIPT (VARIABLE ÚNICA EN MEMORIA)        -->
    <!-- ===================================================================== -->
    <script>
        // Clave local limpia para persistir la variable en el mismo navegador sin crear archivos
        const STORAGE_KEY = 'pt_ml_registro_pendientes_v3';
        const USER_STORAGE_KEY = 'pt_ml_usuario_activo_v1';

        // Lista oficial de los 15 Centros de Distribución según catálogo operativo
        const CENTROS_MEX = [
            'MXSC01',
            'MX02/ MXCD02',
            'MXRC03',
            'MXCD05',
            'MX06/MXCD06',
            'MXCD07',
            'MX08',
            'MX09',
            'MX10',
            'MX11',
            'MX12',
            'MX13',
            'MXCD14',
            'XEM03',
            'XEM04'
        ];

        // =========================================================================
        // VARIABLE ÚNICA PRINCIPAL DEL SISTEMA
        // Inicia completamente vacía; toda la información registrada se guarda aquí.
        // =========================================================================
        let registroPendientes = [];

        // Estado actual de la interfaz (filtro de centro seleccionado y datos temporales de imagen)
        let mexSeleccionado = 'TODOS';
        let imagenTemporalDataUrl = '';
        let usuarioRegistro = cargarUsuarioActivo();

        function cargarUsuarioActivo() {
            try {
                return localStorage.getItem(USER_STORAGE_KEY) || 'operador_pt_meli';
            } catch (e) {
                return 'operador_pt_meli';
            }
        }

        function setActiveUser(nuevoUsuario) {
            const limpio = (nuevoUsuario || '').trim();
            if (!limpio) return;
            usuarioRegistro = limpio;
            try {
                localStorage.setItem(USER_STORAGE_KEY, usuarioRegistro);
            } catch (e) {}
            if (typeof window.syncFirebasePendientes === 'function') {
                window.syncFirebasePendientes();
            }
        }

        // Inicialización al cargar la página
        document.addEventListener('DOMContentLoaded', () => {
            cargarDesdeMemoriaLocal();
            inicializarSelectoresMex();
            renderizarInterfaz();
            lucide.createIcons();
        });

        // Carga los datos guardados en localStorage hacia la variable única `registroPendientes`
        function cargarDesdeMemoriaLocal() {
            try {
                const guardado = localStorage.getItem(STORAGE_KEY);
                if (guardado) {
                    const parsed = JSON.parse(guardado);
                    if (Array.isArray(parsed)) {
                        registroPendientes = parsed;
                        return;
                    }
                }
            } catch (e) {
                console.warn('No se pudo leer localStorage, usando memoria en sesión:', e);
            }
            // Inicia en cero sin datos de ejemplo precargados
            registroPendientes = [];
        }

        // Sincroniza la variable única `registroPendientes` para que sobreviva recargas en local y nube
        function sincronizarMemoriaLocal() {
            try {
                localStorage.setItem(STORAGE_KEY, JSON.stringify(registroPendientes));
            } catch (e) {
                console.warn('Almacenamiento local lleno o restringido, los datos permanecen en la variable activa:', e);
            }
            if (typeof window.syncFirebasePendientes === 'function') {
                window.syncFirebasePendientes();
            }
        }

        // Llena el select del formulario con las 15 opciones oficiales
        function inicializarSelectoresMex() {
            const selectCentro = document.getElementById('campo-centro');
            selectCentro.innerHTML = '';
            CENTROS_MEX.forEach(centro => {
                const option = document.createElement('option');
                option.value = centro;
                option.textContent = centro;
                selectCentro.appendChild(option);
            });
        }

        // Renderiza las pestañas de los 15 centros con sus contadores individuales
        function renderizarPestanasMex() {
            const contenedor = document.getElementById('contenedor-pestanas-mex');
            contenedor.innerHTML = '';

            // Botón "TODOS"
            const totalGlobal = registroPendientes.length;
            const btnTodos = document.createElement('button');
            btnTodos.type = 'button';
            btnTodos.onclick = () => seleccionarSeccionMex('TODOS');
            btnTodos.className = `flex-shrink-0 inline-flex items-center gap-2 px-3.5 py-2 rounded-xl text-xs font-bold border transition cursor-pointer ${
                mexSeleccionado === 'TODOS'
                    ? 'mex-pill-active'
                    : 'bg-slate-50 text-slate-700 border-slate-200 hover:bg-slate-100'
            }`;
            btnTodos.innerHTML = `
                <span>Todos</span>
                <span class="px-1.5 py-0.5 rounded-md text-[11px] ${mexSeleccionado === 'TODOS' ? 'bg-white/20 text-white' : 'bg-slate-200 text-slate-700'}">${totalGlobal}</span>
            `;
            contenedor.appendChild(btnTodos);

            // Botones de los 15 centros oficiales
            CENTROS_MEX.forEach(centro => {
                const conteo = registroPendientes.filter(item => item.centroDistribucion === centro).length;
                const activo = mexSeleccionado === centro;

                const btn = document.createElement('button');
                btn.type = 'button';
                btn.onclick = () => seleccionarSeccionMex(centro);
                btn.className = `flex-shrink-0 inline-flex items-center gap-2 px-3 py-2 rounded-xl text-xs font-bold border transition cursor-pointer ${
                    activo
                        ? 'mex-pill-active'
                        : conteo > 0
                            ? 'bg-blue-50/60 text-[#1e5a85] border-[#2b7cb3]/30 hover:bg-blue-100/70'
                            : 'bg-white text-slate-600 border-slate-200 hover:bg-slate-50'
                }`;

                btn.innerHTML = `
                    <span>${escaparHTML(centro)}</span>
                    <span class="px-1.5 py-0.5 rounded-md text-[11px] ${
                        activo
                            ? 'bg-white/25 text-white'
                            : conteo > 0
                                ? 'bg-[#76b843] text-white'
                                : 'bg-slate-100 text-slate-500'
                    }">${conteo}</span>
                `;
                contenedor.appendChild(btn);
            });
        }

        // Cambia la sección activa al hacer clic en un centro o "Todos"
        function seleccionarSeccionMex(centro) {
            mexSeleccionado = centro;
            renderizarInterfaz();
        }

        // Función maestra de renderizado de la interfaz
        function renderizarInterfaz() {
            renderizarPestanasMex();

            // 1. Filtrar por sección seleccionada
            const registrosPorMex = mexSeleccionado === 'TODOS'
                ? registroPendientes
                : registroPendientes.filter(r => r.centroDistribucion === mexSeleccionado);

            // 2. Actualizar KPIs de la sección actual
            document.getElementById('kpi-total').textContent = registrosPorMex.length;
            document.getElementById('kpi-subtitulo').textContent = mexSeleccionado === 'TODOS' ? 'Todos los centros (15)' : `Centro ${mexSeleccionado}`;
            document.getElementById('kpi-pendiente').textContent = registrosPorMex.filter(r => r.estado === 'Pendiente').length;
            document.getElementById('kpi-proceso').textContent = registrosPorMex.filter(r => r.estado === 'En proceso').length;
            document.getElementById('kpi-enviado').textContent = registrosPorMex.filter(r => r.estado === 'En espera').length;
            document.getElementById('kpi-concluido').textContent = registrosPorMex.filter(r => r.estado === 'Concluido').length;

            // 3. Aplicar búsqueda, filtro por categoría y filtro por estado
            const textoBusqueda = document.getElementById('input-busqueda').value.trim().toLowerCase();
            const categoriaFiltro = document.getElementById('filtro-categoria').value;
            const estadoFiltro = document.getElementById('filtro-estado').value;

            const filtrados = registrosPorMex.filter(reg => {
                const coincideEstado = estadoFiltro === 'TODOS' || reg.estado === estadoFiltro;
                const coincideCategoria = categoriaFiltro === 'TODAS' || reg.categoria === categoriaFiltro;
                const coincideTexto = !textoBusqueda || [
                    reg.id,
                    reg.centroDistribucion,
                    reg.categoria,
                    reg.descripcion,
                    reg.responsablePrincipal,
                    reg.personalApoyo,
                    reg.descripcionAvance,
                    reg.usuarioRegistro
                ].some(campo => (campo || '').toLowerCase().includes(textoBusqueda));

                return coincideEstado && coincideCategoria && coincideTexto;
            });

            // 4. Actualizar encabezados de tabla
            document.getElementById('titulo-tabla-seccion').textContent =
                mexSeleccionado === 'TODOS'
                    ? 'Todos los Centros de Distribución'
                    : `Centro de Distribución ${mexSeleccionado}`;
            document.getElementById('badge-conteo-tabla').textContent = `${filtrados.length} ${filtrados.length === 1 ? 'registro' : 'registros'}`;

            // 5. Renderizar filas de la tabla
            const tbody = document.getElementById('cuerpo-tabla-pendientes');
            const estadoVacio = document.getElementById('estado-vacio');
            tbody.innerHTML = '';

            if (filtrados.length === 0) {
                estadoVacio.classList.remove('hidden');
                document.getElementById('texto-estado-vacio').textContent =
                    registroPendientes.length === 0
                        ? 'No hay requerimientos registrados aún. Pulsa el botón para agregar el primer pendiente (REQ-001).'
                        : mexSeleccionado === 'TODOS'
                            ? 'No hay requerimientos que coincidan con los filtros aplicados.'
                            : `Aún no hay requerimientos registrados en ${mexSeleccionado} con los filtros actuales.`;
            } else {
                estadoVacio.classList.add('hidden');

                filtrados.forEach(reg => {
                    // Obtener el índice real dentro de la variable única `registroPendientes`
                    const indiceReal = registroPendientes.indexOf(reg);
                    const tr = document.createElement('tr');
                    tr.className = 'hover:bg-slate-50/90 transition group';

                    tr.innerHTML = `
                        <td class="py-3.5 px-4 font-mono font-bold text-[#2b7cb3] whitespace-nowrap">
                            ${escaparHTML(reg.id)}
                        </td>
                        <td class="py-3.5 px-4 whitespace-nowrap">
                            <span class="px-2.5 py-1 rounded-lg text-xs font-bold bg-slate-100 text-slate-700 border border-slate-200">
                                ${escaparHTML(reg.centroDistribucion)}
                            </span>
                        </td>
                        <td class="py-3.5 px-4 text-xs text-slate-600 whitespace-nowrap">
                            ${formatearFechaLegible(reg.fechaRecepcion)}
                        </td>
                        <td class="py-3.5 px-4 whitespace-nowrap">
                            <span class="text-xs font-semibold text-slate-700 bg-blue-50/80 px-2.5 py-1 rounded-lg border border-blue-100">
                                ${escaparHTML(reg.categoria)}
                            </span>
                        </td>
                        <td class="py-3.5 px-4">
                            <p class="font-medium text-slate-800 line-clamp-2">${escaparHTML(reg.descripcion)}</p>
                            ${reg.descripcionAvance ? `<p class="text-xs text-slate-500 mt-0.5 line-clamp-1"><span class="font-semibold">Avance:</span> ${escaparHTML(reg.descripcionAvance)}</p>` : ''}
                        </td>
                        <td class="py-3.5 px-4 whitespace-nowrap">
                            <div class="flex items-center gap-2">
                                <span class="w-6 h-6 rounded-full bg-[#2b7cb3]/15 text-[#2b7cb3] text-[11px] font-bold flex items-center justify-center">
                                    ${escaparHTML((reg.responsablePrincipal || '?').charAt(0).toUpperCase())}
                                </span>
                                <div>
                                    <p class="text-xs font-bold text-slate-800">${escaparHTML(reg.responsablePrincipal)}</p>
                                    ${reg.personalApoyo ? `<p class="text-[11px] text-slate-400">${escaparHTML(reg.personalApoyo)}</p>` : ''}
                                </div>
                            </div>
                        </td>
                        <td class="py-3.5 px-4 text-xs font-medium text-slate-600 whitespace-nowrap">
                            ${formatearFechaLegible(reg.fechaCompromiso)}
                        </td>
                        <td class="py-3.5 px-4 whitespace-nowrap">
                            ${calcularBadgeDiasRestantes(reg.fechaCompromiso, reg.estado)}
                        </td>
                        <td class="py-3.5 px-4 whitespace-nowrap">
                            ${obtenerBadgeEstado(reg.estado)}
                        </td>
                        <td class="py-3.5 px-4 text-right whitespace-nowrap">
                            <div class="inline-flex items-center gap-1">
                                <button onclick="verDetalleRequerimiento(${indiceReal})" title="Ver ficha completa (A, B, C, D)" class="p-2 rounded-lg text-slate-500 hover:text-[#2b7cb3] hover:bg-blue-50 transition cursor-pointer">
                                    <i data-lucide="eye" class="w-4 h-4"></i>
                                </button>
                                <button onclick="editarRequerimiento(${indiceReal})" title="Editar / Actualizar seguimiento" class="p-2 rounded-lg text-slate-500 hover:text-[#76b843] hover:bg-emerald-50 transition cursor-pointer">
                                    <i data-lucide="pencil" class="w-4 h-4"></i>
                                </button>
                                <button onclick="eliminarRequerimiento(${indiceReal})" title="Eliminar registro" class="p-2 rounded-lg text-slate-400 hover:text-rose-600 hover:bg-rose-50 transition cursor-pointer">
                                    <i data-lucide="trash-2" class="w-4 h-4"></i>
                                </button>
                            </div>
                        </td>
                    `;
                    tbody.appendChild(tr);
                });
            }

            lucide.createIcons();
        }

        // =========================================================================
        // GESTIÓN DEL FORMULARIO (ALTAS Y EDICIONES EN `registroPendientes`)
        // =========================================================================
        function generarSiguienteId() {
            const numeros = registroPendientes
                .map(r => {
                    const match = (r.id || '').match(/(\d+)$/);
                    return match ? parseInt(match[1], 10) : 0;
                })
                .filter(n => !isNaN(n));
            const maxNum = numeros.length > 0 ? Math.max(...numeros) : 0;
            return `REQ-${String(maxNum + 1).padStart(3, '0')}`;
        }

        function abrirModalFormulario() {
            document.getElementById('form-requerimiento').reset();
            document.getElementById('indice-edicion').value = '-1';
            document.getElementById('titulo-modal-form').textContent = 'Registrar Nuevo Requerimiento';
            imagenTemporalDataUrl = '';
            document.getElementById('nombre-archivo-cargado').classList.add('hidden');
            actualizarPreviewEvidencia('');

            // Valores predeterminados inteligentes
            document.getElementById('campo-id').value = generarSiguienteId();
            const hoy = new Date().toISOString().split('T')[0];
            document.getElementById('campo-fecha-recepcion').value = hoy;

            // Si el usuario está dentro de una pestaña específica, preseleccionarla
            if (mexSeleccionado !== 'TODOS') {
                document.getElementById('campo-centro').value = mexSeleccionado;
            } else {
                document.getElementById('campo-centro').value = CENTROS_MEX[0];
            }

            const modal = document.getElementById('modal-formulario');
            modal.classList.remove('hidden');
            modal.classList.add('flex');
        }

        function editarRequerimiento(indice) {
            const reg = registroPendientes[indice];
            if (!reg) return;

            document.getElementById('indice-edicion').value = indice;
            document.getElementById('titulo-modal-form').textContent = `Editar Requerimiento (${reg.id})`;

            // Sección A
            document.getElementById('campo-id').value = reg.id || '';
            document.getElementById('campo-fecha-recepcion').value = reg.fechaRecepcion || '';
            document.getElementById('campo-centro').value = reg.centroDistribucion || CENTROS_MEX[0];
            document.getElementById('campo-categoria').value = reg.categoria || 'Equipos y Herramientas';
            document.getElementById('campo-descripcion').value = reg.descripcion || '';

            // Sección B
            document.getElementById('campo-responsable').value = reg.responsablePrincipal || '';
            document.getElementById('campo-apoyo').value = reg.personalApoyo || '';
            document.getElementById('campo-fecha-compromiso').value = reg.fechaCompromiso || '';

            // Sección C
            document.getElementById('campo-documentacion').value = reg.documentacionRelacionada || '';
            document.getElementById('campo-estado').value = reg.estado || 'Pendiente';
            document.getElementById('campo-avance').value = reg.descripcionAvance || '';

            // Sección D
            document.getElementById('campo-resultado').value = reg.resultadoAtencion || '';
            document.getElementById('campo-evidencia-texto').value = reg.evidenciaCierre || '';
            imagenTemporalDataUrl = reg.evidenciaArchivoData || '';

            const labelArchivo = document.getElementById('nombre-archivo-cargado');
            if (imagenTemporalDataUrl) {
                labelArchivo.textContent = 'Comprobante adjunto previamente guardado en memoria.';
                labelArchivo.classList.remove('hidden');
            } else {
                labelArchivo.classList.add('hidden');
            }
            actualizarPreviewEvidencia(imagenTemporalDataUrl);

            const modal = document.getElementById('modal-formulario');
            modal.classList.remove('hidden');
            modal.classList.add('flex');
        }

        function cerrarModalFormulario() {
            const modal = document.getElementById('modal-formulario');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
        }

        function actualizarPreviewEvidencia(dataUrl) {
            const contenedor = document.getElementById('contenedor-preview-evidencia');
            const img = document.getElementById('img-preview-evidencia');
            if (dataUrl && dataUrl.startsWith('data:image')) {
                img.src = dataUrl;
                contenedor.classList.remove('hidden');
            } else {
                img.src = '';
                contenedor.classList.add('hidden');
            }
        }

        function procesarArchivoEvidencia(event) {
            const archivo = event.target.files[0];
            if (!archivo) return;

            const reader = new FileReader();
            reader.onload = function(e) {
                imagenTemporalDataUrl = e.target.result;
                const label = document.getElementById('nombre-archivo-cargado');
                label.textContent = `Archivo listo: ${archivo.name}`;
                label.classList.remove('hidden');
                actualizarPreviewEvidencia(imagenTemporalDataUrl);
            };
            reader.readAsDataURL(archivo);
        }

        function guardarRequerimiento(event) {
            event.preventDefault();

            const indice = parseInt(document.getElementById('indice-edicion').value, 10);

            // Objeto estructurado con los 13 campos de las Secciones A, B, C y D
            const objetoRequerimiento = {
                // A. Identificación y recepción del requerimiento
                id: document.getElementById('campo-id').value.trim().toUpperCase(),
                fechaRecepcion: document.getElementById('campo-fecha-recepcion').value,
                centroDistribucion: document.getElementById('campo-centro').value,
                categoria: document.getElementById('campo-categoria').value,
                descripcion: document.getElementById('campo-descripcion').value.trim(),

                // B. Asignación y programación
                responsablePrincipal: document.getElementById('campo-responsable').value.trim(),
                personalApoyo: document.getElementById('campo-apoyo').value.trim(),
                fechaCompromiso: document.getElementById('campo-fecha-compromiso').value,

                // C. Seguimiento y control
                documentacionRelacionada: document.getElementById('campo-documentacion').value.trim(),
                estado: document.getElementById('campo-estado').value,
                descripcionAvance: document.getElementById('campo-avance').value.trim(),

                // D. Cierre del requerimiento
                resultadoAtencion: document.getElementById('campo-resultado').value.trim(),
                evidenciaCierre: document.getElementById('campo-evidencia-texto').value.trim(),
                evidenciaArchivoData: imagenTemporalDataUrl,

                usuarioRegistro: usuarioRegistro,
                ultimaActualizacion: new Date().toISOString()
            };

            // Guardar dentro de la variable única `registroPendientes`
            if (indice >= 0 && indice < registroPendientes.length) {
                registroPendientes[indice] = objetoRequerimiento;
                mostrarToast(`Requerimiento ${objetoRequerimiento.id} actualizado en memoria.`);
            } else {
                registroPendientes.unshift(objetoRequerimiento);
                mostrarToast(`Requerimiento ${objetoRequerimiento.id} registrado en ${objetoRequerimiento.centroDistribucion}.`);
            }

            sincronizarMemoriaLocal();
            cerrarModalFormulario();
            renderizarInterfaz();
        }

        function eliminarRequerimiento(indice) {
            const reg = registroPendientes[indice];
            if (!reg) return;

            registroPendientes.splice(indice, 1);
            sincronizarMemoriaLocal();
            renderizarInterfaz();
            mostrarToast(`Registro ${reg.id} eliminado.`);
        }

        // =========================================================================
        // FICHA DE DETALLE COMPLETO (SECCIONES A, B, C, D)
        // =========================================================================
        function verDetalleRequerimiento(indice) {
            const reg = registroPendientes[indice];
            if (!reg) return;

            document.getElementById('detalle-id-badge').textContent = reg.id;

            const bloqueImagen = reg.evidenciaArchivoData
                ? (reg.evidenciaArchivoData.startsWith('data:image')
                    ? `<div class="mt-3"><p class="text-xs font-semibold text-slate-500 mb-1.5">Comprobante visual adjunto:</p><img src="${reg.evidenciaArchivoData}" alt="Evidencia de cierre" class="max-h-56 rounded-xl border border-slate-200 shadow-xs"></div>`
                    : `<div class="mt-2"><a href="${reg.evidenciaArchivoData}" download="evidencia_${reg.id}" class="inline-flex items-center gap-1.5 text-xs font-bold text-[#2b7cb3] underline">Descargar archivo adjunto</a></div>`)
                : '';

            document.getElementById('contenido-modal-detalle').innerHTML = `
                <!-- Sección A -->
                <div class="rounded-xl border border-emerald-200 bg-emerald-50/40 p-4">
                    <h4 class="text-xs font-extrabold uppercase tracking-wider text-[#5a9430] mb-3">A. Identificación y recepción del requerimiento</h4>
                    <div class="grid grid-cols-2 sm:grid-cols-4 gap-3 text-xs">
                        <div><span class="text-slate-500 block">ID Requerimiento:</span><strong class="font-mono text-slate-800">${escaparHTML(reg.id)}</strong></div>
                        <div><span class="text-slate-500 block">Fecha recepción:</span><strong class="text-slate-800">${formatearFechaLegible(reg.fechaRecepcion)}</strong></div>
                        <div><span class="text-slate-500 block">Centro distribución:</span><strong class="text-[#2b7cb3]">${escaparHTML(reg.centroDistribucion)}</strong></div>
                        <div><span class="text-slate-500 block">Categoría:</span><strong class="text-slate-800">${escaparHTML(reg.categoria)}</strong></div>
                    </div>
                    <div class="mt-3 pt-3 border-t border-emerald-200/60 text-xs">
                        <span class="text-slate-500 block mb-1">Descripción del requerimiento:</span>
                        <p class="text-slate-800 font-medium leading-relaxed">${escaparHTML(reg.descripcion)}</p>
                    </div>
                </div>

                <!-- Sección B -->
                <div class="rounded-xl border border-emerald-200 bg-emerald-50/40 p-4">
                    <h4 class="text-xs font-extrabold uppercase tracking-wider text-[#5a9430] mb-3">B. Asignación y programación</h4>
                    <div class="grid grid-cols-1 sm:grid-cols-4 gap-3 text-xs">
                        <div><span class="text-slate-500 block">Responsable principal:</span><strong class="text-slate-800">${escaparHTML(reg.responsablePrincipal)}</strong></div>
                        <div><span class="text-slate-500 block">Personal de apoyo:</span><strong class="text-slate-800">${escaparHTML(reg.personalApoyo || 'No asignado')}</strong></div>
                        <div><span class="text-slate-500 block">Fecha compromiso:</span><strong class="text-slate-800">${formatearFechaLegible(reg.fechaCompromiso)}</strong></div>
                        <div><span class="text-slate-500 block">Días restantes:</span><div class="mt-1">${calcularBadgeDiasRestantes(reg.fechaCompromiso, reg.estado)}</div></div>
                    </div>
                </div>

                <!-- Sección C -->
                <div class="rounded-xl border border-emerald-200 bg-emerald-50/40 p-4">
                    <h4 class="text-xs font-extrabold uppercase tracking-wider text-[#5a9430] mb-3">C. Seguimiento y control</h4>
                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-3 text-xs">
                        <div><span class="text-slate-500 block">Documentación relacionada:</span><strong class="text-slate-800">${escaparHTML(reg.documentacionRelacionada || 'Sin documentos referenciados')}</strong></div>
                        <div><span class="text-slate-500 block">Estado actual:</span><div class="mt-1">${obtenerBadgeEstado(reg.estado)}</div></div>
                    </div>
                    <div class="mt-3 pt-3 border-t border-emerald-200/60 text-xs">
                        <span class="text-slate-500 block mb-1">Descripción del avance:</span>
                        <p class="text-slate-800 font-medium">${escaparHTML(reg.descripcionAvance || 'Sin avances registrados aún.')}</p>
                    </div>
                </div>

                <!-- Sección D -->
                <div class="rounded-xl border border-emerald-200 bg-emerald-50/40 p-4">
                    <h4 class="text-xs font-extrabold uppercase tracking-wider text-[#5a9430] mb-3">D. Cierre del requerimiento</h4>
                    <div class="space-y-2 text-xs">
                        <div>
                            <span class="text-slate-500 block">Resultado de atención:</span>
                            <p class="text-slate-800 font-medium mt-0.5">${escaparHTML(reg.resultadoAtencion || 'Pendiente de cierre.')}</p>
                        </div>
                        <div>
                            <span class="text-slate-500 block">Evidencia de cierre:</span>
                            <p class="text-slate-800 font-medium mt-0.5">${escaparHTML(reg.evidenciaCierre || 'Sin evidencia adjunta.')}</p>
                        </div>
                        ${bloqueImagen}
                    </div>
                </div>
            `;

            const modal = document.getElementById('modal-detalle');
            modal.classList.remove('hidden');
            modal.classList.add('flex');
        }

        function cerrarModalDetalle() {
            const modal = document.getElementById('modal-detalle');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
        }

        // =========================================================================
        // UTILIDADES VISUALES Y CÁLCULO DE DÍAS RESTANTES EN TIEMPO REAL
        // =========================================================================
        function calcularBadgeDiasRestantes(fechaCompromisoISO, estado) {
            if (estado === 'Concluido') {
                return `<span class="inline-flex items-center px-2.5 py-1 rounded-full text-xs font-bold bg-emerald-100 text-emerald-800 border border-emerald-200">Concluido</span>`;
            }
            if (!fechaCompromisoISO) {
                return `<span class="inline-flex items-center px-2.5 py-1 rounded-full text-xs font-semibold bg-slate-100 text-slate-500 border border-slate-200">Sin fecha</span>`;
            }

            const partes = fechaCompromisoISO.split('-');
            if (partes.length !== 3) {
                return `<span class="inline-flex items-center px-2.5 py-1 rounded-full text-xs font-semibold bg-slate-100 text-slate-500 border border-slate-200">Sin fecha</span>`;
            }

            const hoy = new Date();
            hoy.setHours(0, 0, 0, 0);

            const fechaLimite = new Date(
                parseInt(partes[0], 10),
                parseInt(partes[1], 10) - 1,
                parseInt(partes[2], 10)
            );
            fechaLimite.setHours(0, 0, 0, 0);

            const msPorDia = 1000 * 60 * 60 * 24;
            const diffDias = Math.round((fechaLimite.getTime() - hoy.getTime()) / msPorDia);

            if (diffDias > 3) {
                return `<span class="inline-flex items-center px-2.5 py-1 rounded-full text-xs font-bold bg-sky-100 text-sky-800 border border-sky-200">Faltan ${diffDias} días</span>`;
            }
            if (diffDias >= 1) {
                const etiqueta = diffDias === 1 ? 'Falta 1 día' : `Faltan ${diffDias} días`;
                return `<span class="inline-flex items-center px-2.5 py-1 rounded-full text-xs font-bold bg-amber-100 text-amber-800 border border-amber-200">${etiqueta}</span>`;
            }
            if (diffDias === 0) {
                return `<span class="inline-flex items-center px-2.5 py-1 rounded-full text-xs font-bold bg-orange-100 text-orange-800 border border-orange-300">Vence hoy</span>`;
            }

            const diasAtraso = Math.abs(diffDias);
            const etiquetaAtraso = diasAtraso === 1 ? 'Vencido hace 1 día' : `Vencido hace ${diasAtraso} días`;
            return `<span class="inline-flex items-center px-2.5 py-1 rounded-full text-xs font-bold bg-rose-100 text-rose-800 border border-rose-200">${etiquetaAtraso}</span>`;
        }

        function obtenerBadgeEstado(estado) {
            const estilos = {
                'Pendiente': 'bg-amber-100 text-amber-800 border-amber-200',
                'En proceso': 'bg-sky-100 text-sky-800 border-sky-200',
                'En espera': 'bg-indigo-100 text-indigo-800 border-indigo-200',
                'Concluido': 'bg-emerald-100 text-emerald-800 border-emerald-200'
            };
            const clase = estilos[estado] || 'bg-slate-100 text-slate-700 border-slate-200';
            return `<span class="inline-flex items-center px-2.5 py-1 rounded-full text-xs font-bold border ${clase}">${escaparHTML(estado)}</span>`;
        }

        function formatearFechaLegible(fechaISO) {
            if (!fechaISO) return '—';
            const partes = fechaISO.split('-');
            if (partes.length !== 3) return fechaISO;
            return `${partes[2]}/${partes[1]}/${partes[0]}`;
        }

        function escaparHTML(texto) {
            if (texto === null || texto === undefined) return '';
            return String(texto)
                .replace(/&/g, '&amp;')
                .replace(/</g, '&lt;')
                .replace(/>/g, '&gt;')
                .replace(/"/g, '&quot;')
                .replace(/'/g, '&#039;');
        }

        function mostrarToast(mensaje) {
            const toast = document.getElementById('toast-notificacion');
            document.getElementById('toast-mensaje').textContent = mensaje;
            toast.classList.remove('hidden');
            toast.classList.add('flex');
            lucide.createIcons();

            clearTimeout(window.toastTimeout);
            window.toastTimeout = setTimeout(() => {
                toast.classList.add('hidden');
                toast.classList.remove('flex');
            }, 3200);
        }
    </script>

    <!-- Integración Firebase (App, Analytics y Firestore en tiempo real) -->
    <script type="module">
        import { initializeApp } from "https://www.gstatic.com/firebasejs/10.14.1/firebase-app.js";
        import { getAnalytics } from "https://www.gstatic.com/firebasejs/10.14.1/firebase-analytics.js";
        import {
            getFirestore,
            doc,
            setDoc,
            onSnapshot
        } from "https://www.gstatic.com/firebasejs/10.14.1/firebase-firestore.js";

        const firebaseConfig = {
            apiKey: "AIzaSyAT9-j4f0Ac5D_dkFosOaPFJJ7IZrTCb24",
            authDomain: "base-de-datos-2b71e.firebaseapp.com",
            projectId: "base-de-datos-2b71e",
            storageBucket: "base-de-datos-2b71e.firebasestorage.app",
            messagingSenderId: "1033306751015",
            appId: "1:1033306751015:web:099b6b70c830be43500e02",
            measurementId: "G-FDXRGDJP1J"
        };

        const app = initializeApp(firebaseConfig);
        try {
            if (window.location.protocol !== "file:") {
                getAnalytics(app);
            }
        } catch (e) {
            // Analytics es opcional en entornos locales file://
        }

        const db = getFirestore(app);
        const COLECCION_FIREBASE = "requerimientos_pt_meli";

        function getUserDocRef() {
            const safeUser = encodeURIComponent(usuarioRegistro || "operador_pt_meli");
            return doc(db, COLECCION_FIREBASE, safeUser);
        }

        let applyingRemoteSnapshot = false;
        let unsubscribeSnapshot = null;

        window.syncFirebasePendientes = async function() {
            if (applyingRemoteSnapshot) return;
            try {
                await setDoc(getUserDocRef(), {
                    usuario: usuarioRegistro,
                    registros: registroPendientes,
                    actualizadoEn: new Date().toISOString()
                }, { merge: true });
            } catch (err) {
                console.warn("No se pudo sincronizar con Firestore:", err);
            }
        };

        function subscribeUserPendientes() {
            if (typeof unsubscribeSnapshot === "function") {
                unsubscribeSnapshot();
            }
            unsubscribeSnapshot = onSnapshot(getUserDocRef(), (snap) => {
                if (!snap.exists()) return;
                const data = snap.data();
                if (Array.isArray(data.registros)) {
                    applyingRemoteSnapshot = true;
                    registroPendientes = data.registros;
                    try {
                        localStorage.setItem(STORAGE_KEY, JSON.stringify(registroPendientes));
                    } catch (e) {}
                    renderizarInterfaz();
                    applyingRemoteSnapshot = false;
                }
            }, (err) => {
                console.warn("Escucha en tiempo real de Firestore pausada:", err);
            });
        }

        const originalSetActiveUser = window.setActiveUser;
        window.setActiveUser = function(nuevoUsuario) {
            if (typeof originalSetActiveUser === "function") {
                originalSetActiveUser(nuevoUsuario);
            }
            subscribeUserPendientes();
        };

        subscribeUserPendientes();
    </script>
</body>
</html>
