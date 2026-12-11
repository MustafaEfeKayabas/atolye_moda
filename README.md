<!DOCTYPE html>
<html lang="tr" class="h-full">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ATÖLYEMODA - 3D Studio v3.0 | Kıyafet Tasarım Stüdyosu</title>
    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- FontAwesome 6 Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.2/css/all.min.css">
    <!-- Google Fonts -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Cinzel:wght@600;700&family=Inter:wght@300;400;500;600;700;800&family=Montserrat:wght@700;800;900&family=Pacifico&family=Space+Grotesk:wght@500;600;700&display=swap" rel="stylesheet">
    
    <script>
        tailwind.config = {
            darkMode: 'class',
            theme: {
                extend: {
                    colors: {
                        studio: {
                            950: '#0b0e14',
                            900: '#11151c',
                            850: '#161b24',
                            800: '#1e2430',
                            700: '#2b3342',
                            600: '#3d475a',
                            border: '#262f3d',
                            card: '#151922',
                            cardHover: '#1c222e'
                        },
                        amberBrand: {
                            400: '#fbbf24',
                            500: '#f59e0b',
                            600: '#d97706',
                            700: '#b45309'
                        }
                    },
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                        heading: ['Montserrat', 'sans-serif'],
                        tech: ['Space Grotesk', 'sans-serif'],
                        luxury: ['Cinzel', 'serif'],
                        cursive: ['Pacifico', 'cursive']
                    }
                }
            }
        }
    </script>
    <style>
        /* 3D Perspective Studio Grid */
        .studio-viewport {
            perspective: 1200px;
        }

        .perspective-floor-grid {
            position: absolute;
            bottom: -65px;
            left: 50%;
            transform: translateX(-50%) perspective(480px) rotateX(68deg);
            width: 1000px;
            height: 520px;
            background-size: 38px 38px;
            background-image: 
                linear-gradient(to right, rgba(255, 255, 255, 0.07) 1px, transparent 1px),
                linear-gradient(to bottom, rgba(255, 255, 255, 0.07) 1px, transparent 1px);
            mask-image: radial-gradient(ellipse 65% 55% at 50% 35%, rgba(0, 0, 0, 0.95) 15%, transparent 75%);
            -webkit-mask-image: radial-gradient(ellipse 65% 55% at 50% 35%, rgba(0, 0, 0, 0.95) 15%, transparent 75%);
            pointer-events: none;
            z-index: 1;
        }

        /* Spotlight illumination behind 3D model */
        .studio-spotlight {
            position: absolute;
            top: 42%;
            left: 50%;
            transform: translate(-50%, -50%);
            width: 680px;
            height: 680px;
            background: radial-gradient(circle, rgba(255, 255, 255, 0.07) 0%, rgba(30, 41, 59, 0.03) 45%, transparent 72%);
            pointer-events: none;
            z-index: 1;
        }

        /* 3D Garment container with smooth interactive tilt */
        .garment-3d-stage {
            transform-style: preserve-3d;
            transition: transform 0.25s cubic-bezier(0.2, 0.8, 0.2, 1);
        }

        /* Custom scrollbar */
        .custom-scrollbar::-webkit-scrollbar {
            width: 5px;
            height: 5px;
        }
        .custom-scrollbar::-webkit-scrollbar-track {
            background: #11151c;
        }
        .custom-scrollbar::-webkit-scrollbar-thumb {
            background: #2b3342;
            border-radius: 4px;
        }
        .custom-scrollbar::-webkit-scrollbar-thumb:hover {
            background: #f59e0b;
        }

        /* Active Navigation Tab */
        .nav-tab.active {
            color: #f59e0b;
            border-bottom: 2px solid #f59e0b;
            background-color: rgba(245, 158, 11, 0.06);
        }

        /* Interactive Canvas Element */
        .design-element {
            cursor: move;
            user-select: none;
            touch-action: none;
            transition: outline 0.15s ease;
        }
        .design-element.selected {
            outline: 2px dashed #f59e0b;
            outline-offset: 4px;
            box-shadow: 0 0 12px rgba(245, 158, 11, 0.35);
        }

        /* Printable area dashed border */
        .print-boundary {
            border: 1.5px dashed rgba(245, 158, 11, 0.45);
            background: rgba(245, 158, 11, 0.02);
            transition: all 0.2s ease;
        }
        .print-boundary:hover {
            border-color: rgba(245, 158, 11, 0.85);
            background: rgba(245, 158, 11, 0.04);
        }

        /* Resize Handles for Design Elements */
        .design-element .resize-handle {
            position: absolute;
            width: 12px;
            height: 12px;
            background: #f59e0b;
            border: 2px solid #0b0e14;
            border-radius: 3px;
            cursor: nwse-resize;
            display: none;
            z-index: 50;
            touch-action: none;
        }
        .design-element.selected .resize-handle {
            display: block;
        }
        .design-element .resize-handle.rh-tl { top: -6px; left: -6px; cursor: nwse-resize; }
        .design-element .resize-handle.rh-tr { top: -6px; right: -6px; cursor: nesw-resize; }
        .design-element .resize-handle.rh-bl { bottom: -6px; left: -6px; cursor: nesw-resize; }
        .design-element .resize-handle.rh-br { bottom: -6px; right: -6px; cursor: nwse-resize; }

        /* Product Card Active Highlight */
        .product-card.active {
            border-color: #f59e0b !important;
            box-shadow: 0 0 0 1px #f59e0b, 0 8px 24px -4px rgba(245, 158, 11, 0.35);
            background: linear-gradient(180deg, rgba(245, 158, 11, 0.12) 0%, rgba(21, 25, 34, 0.95) 100%) !important;
        }
    </style>
</head>
<body class="bg-studio-950 text-zinc-100 font-sans h-full flex flex-col antialiased selection:bg-amberBrand-500 selection:text-black overflow-hidden">

    <!-- Top Application Bar -->
    <header class="border-b border-studio-border bg-studio-900/90 backdrop-blur-md sticky top-0 z-40 shrink-0">
        <div class="w-full px-4 sm:px-6 h-16 flex items-center justify-between">
            <!-- Brand Logo -->
            <div class="flex items-center space-x-3">
                <div class="w-10 h-10 rounded-xl bg-gradient-to-tr from-amber-600 to-amber-400 flex items-center justify-center text-white shadow-lg shadow-amber-500/25">
                    <i class="fa-solid fa-shirt text-xl"></i>
                </div>
                <div class="flex items-baseline space-x-2">
                    <span class="font-heading text-xl font-extrabold tracking-wider text-white">ATÖLYE<span class="text-amberBrand-500">MODA</span></span>
                    <span class="text-[11px] font-semibold bg-studio-800 text-zinc-400 px-2.5 py-0.5 rounded-md border border-studio-border">3D Studio v3.0</span>
                </div>
            </div>

            <!-- Top Right Action Controls + YENİ FAVORİLER BUTONU -->
            <div class="flex items-center space-x-2.5">
                <button id="btn-open-favorites" class="px-3.5 py-2 text-xs font-semibold text-zinc-300 hover:text-rose-400 bg-studio-850 hover:bg-studio-800 border border-studio-border rounded-xl transition-all flex items-center gap-2 shadow-sm">
                    <i class="fa-solid fa-heart text-rose-500"></i>
                    <span class="hidden sm:inline">Favoriler</span>
                    <span id="favorites-count-badge" class="bg-rose-500 text-white text-[10px] font-extrabold px-1.5 py-0.2 rounded-full">0</span>
                </button>
                <button id="btn-size-chart" class="px-3.5 py-2 text-xs font-semibold text-zinc-300 hover:text-white bg-studio-850 hover:bg-studio-800 border border-studio-border rounded-xl transition-all flex items-center gap-2 shadow-sm">
                    <i class="fa-solid fa-ruler-horizontal text-amberBrand-500"></i>
                    <span class="hidden md:inline">Beden Rehberi</span>
                </button>
                <button id="btn-reset-design" class="px-3.5 py-2 text-xs font-semibold text-zinc-300 hover:text-rose-400 bg-studio-850 hover:bg-studio-800 border border-studio-border rounded-xl transition-all flex items-center gap-2 shadow-sm">
                    <i class="fa-solid fa-rotate-left"></i>
                    <span class="hidden sm:inline">Sıfırla</span>
                </button>
                <button id="btn-save-design" class="px-4 py-2 text-xs font-bold text-emerald-400 hover:text-emerald-300 bg-studio-850 hover:bg-studio-800 border border-studio-border rounded-xl transition-all flex items-center gap-2 shadow-sm">
                    <i class="fa-solid fa-download"></i>
                    <span class="hidden sm:inline">Tasarımı İndir</span>
                </button>
            </div>
        </div>
    </header>

    <!-- Main Studio Layout -->
    <main class="flex-1 flex flex-col lg:flex-row overflow-hidden relative">

        <!-- LEFT PANEL: CUSTOMIZATION & GARMENT CARDS -->
        <aside class="w-full lg:w-[390px] bg-studio-900 border-r border-studio-border flex flex-col z-20 shrink-0 h-[48vh] lg:h-auto border-b lg:border-b-0">
            <!-- Navigation Tabs -->
            <div class="flex border-b border-studio-border bg-studio-950/60 text-xs font-semibold overflow-x-auto custom-scrollbar shrink-0">
                <button class="nav-tab active flex-1 min-w-[70px] py-3 px-2 border-b-2 border-transparent text-zinc-400 hover:text-zinc-200 transition-all flex flex-col items-center gap-1.5" data-tab="garment">
                    <i class="fa-solid fa-shirt text-base text-amberBrand-500"></i>
                    <span>Ürün</span>
                </button>
                <button class="nav-tab flex-1 min-w-[70px] py-3 px-2 border-b-2 border-transparent text-zinc-400 hover:text-zinc-200 transition-all flex flex-col items-center gap-1.5" data-tab="color">
                    <i class="fa-solid fa-palette text-base"></i>
                    <span>Renk</span>
                </button>
                <button class="nav-tab flex-1 min-w-[70px] py-3 px-2 border-b-2 border-transparent text-zinc-400 hover:text-zinc-200 transition-all flex flex-col items-center gap-1.5" data-tab="text">
                    <i class="fa-solid fa-font text-base"></i>
                    <span>Yazı</span>
                </button>
                <button class="nav-tab flex-1 min-w-[70px] py-3 px-2 border-b-2 border-transparent text-zinc-400 hover:text-zinc-200 transition-all flex flex-col items-center gap-1.5" data-tab="graphics">
                    <i class="fa-solid fa-icons text-base"></i>
                    <span>Grafik</span>
                </button>
                <button class="nav-tab flex-1 min-w-[70px] py-3 px-2 border-b-2 border-transparent text-zinc-400 hover:text-zinc-200 transition-all flex flex-col items-center gap-1.5" data-tab="pattern">
                    <i class="fa-solid fa-chess-board text-base"></i>
                    <span>Desen</span>
                </button>
            </div>

            <!-- Tab Content Area -->
            <div class="flex-1 overflow-y-auto p-4 custom-scrollbar">
                
                <!-- TAB 1: PRODUCT CATALOG CARDS (ARAMA, FİLTRELEME VE SIRALAMA EKLENDİ) -->
                <div id="tab-garment" class="tab-pane space-y-3.5">
                    <div class="flex items-center justify-between">
                        <h3 class="text-xs uppercase font-extrabold tracking-wider text-zinc-400">KIYAFET TİPİ SEÇİN</h3>
                        <span id="garment-count-badge" class="text-[11px] text-zinc-500">8 Model Mevcut</span>
                    </div>

                    <!-- YENİ ÖZELLİK 1: ARAMA ÇUBUĞU -->
                    <div class="relative">
                        <i class="fa-solid fa-magnifying-glass absolute left-3.5 top-1/2 -translate-y-1/2 text-zinc-400 text-xs"></i>
                        <input type="text" id="garment-search-input" placeholder="Model ara (Örn: Hoodie, Oversize, Beyaz)..." class="w-full bg-studio-850 border border-studio-border rounded-xl pl-9 pr-8 py-2 text-xs text-white placeholder-zinc-500 focus:outline-none focus:border-amberBrand-500 transition-all">
                        <button id="btn-clear-search" class="hidden absolute right-2.5 top-1/2 -translate-y-1/2 text-zinc-400 hover:text-white text-xs" title="Aramayı Temizle">
                            <i class="fa-solid fa-xmark"></i>
                        </button>
                    </div>

                    <!-- YENİ ÖZELLİK 2: FİLTRELEME VE SIRALAMA -->
                    <div class="grid grid-cols-2 gap-2">
                        <select id="garment-type-filter" class="w-full bg-studio-850 border border-studio-border rounded-xl px-2.5 py-2 text-xs text-zinc-200 focus:outline-none focus:border-amberBrand-500 cursor-pointer">
                            <option value="all">Tip: Tümü</option>
                            <option value="hoodie">Kapüşonlu Hoodie</option>
                            <option value="classic-tshirt">Klasik Tişört</option>
                            <option value="oversized-tshirt">Oversize Tişört</option>
                        </select>
                        <select id="garment-sort-select" class="w-full bg-studio-850 border border-studio-border rounded-xl px-2.5 py-2 text-xs text-zinc-200 focus:outline-none focus:border-amberBrand-500 cursor-pointer">
                            <option value="default">Sırala: Varsayılan</option>
                            <option value="price-asc">Fiyat: Artan</option>
                            <option value="price-desc">Fiyat: Azalan</option>
                            <option value="name-asc">İsim: A - Z</option>
                        </select>
                    </div>

                    <!-- 2-Column Product Grid -->
                    <div class="grid grid-cols-2 gap-3" id="garment-cards-grid">
                        <!-- Generated dynamically by JS -->
                    </div>
                </div>

                <!-- TAB 2: FABRIC COLOR & TECHNIQUE -->
                <div id="tab-color" class="tab-pane hidden space-y-5">
                    <div>
                        <h3 class="text-xs uppercase font-extrabold tracking-wider text-zinc-400 mb-3">KUMAŞ RENGİ</h3>
                        <div class="grid grid-cols-6 gap-2.5" id="color-swatches">
                            <!-- Populated by JS -->
                        </div>
                    </div>

                    <div class="pt-4 border-t border-studio-border">
                        <label for="custom-color-input" class="text-xs font-semibold text-zinc-400 mb-2.5 block">Özel Renk Seçici</label>
                        <div class="flex items-center space-x-3 bg-studio-850 p-2.5 rounded-xl border border-studio-border">
                            <input type="color" id="custom-color-input" value="#32373d" class="w-10 h-10 rounded-lg border-0 bg-transparent cursor-pointer p-0">
                            <div class="flex flex-col">
                                <span class="text-[11px] text-zinc-400">HEX Kodu</span>
                                <span id="custom-color-code" class="text-sm font-mono font-bold text-white uppercase">#32373D</span>
                            </div>
                        </div>
                    </div>

                    <div class="pt-4 border-t border-studio-border">
                        <label class="text-xs font-semibold text-zinc-400 mb-2.5 block">Baskı / Dikiş Tekniği</label>
                        <div class="grid grid-cols-2 gap-2.5">
                            <button class="technique-btn active p-3 rounded-xl border border-amberBrand-500 bg-amberBrand-500/10 text-left transition-all" data-tech="print" data-price="0">
                                <div class="font-bold text-xs text-white">Dijital Baskı</div>
                                <div class="text-zinc-400 text-[10px] mt-0.5">Yüksek Çözünürlüklü</div>
                                <div class="text-amberBrand-400 text-[11px] font-bold mt-1">Ücretsiz</div>
                            </button>
                            <button class="technique-btn p-3 rounded-xl border border-studio-border bg-studio-850 text-left hover:border-zinc-500 transition-all" data-tech="embroidery" data-price="45">
                                <div class="font-bold text-xs text-white">Nakış İşleme</div>
                                <div class="text-zinc-400 text-[10px] mt-0.5">Premium Kabartma</div>
                                <div class="text-amberBrand-400 text-[11px] font-bold mt-1">+45 ₺</div>
                            </button>
                        </div>
                    </div>
                </div>

                <!-- TAB 3: CUSTOM TEXT CREATION -->
                <div id="tab-text" class="tab-pane hidden space-y-4">
                    <h3 class="text-xs uppercase font-extrabold tracking-wider text-zinc-400">ÖZEL YAZI EKLE</h3>
                    
                    <div class="space-y-3.5">
                        <div>
                            <label class="text-xs text-zinc-400 block mb-1.5 font-medium">Metniniz</label>
                            <input type="text" id="input-text-content" placeholder="Örn: VOGUE, MODA 2026..." class="w-full bg-studio-850 border border-studio-border rounded-xl px-3.5 py-2.5 text-sm text-white placeholder-zinc-500 focus:outline-none focus:border-amberBrand-500 transition-all">
                        </div>

                        <div class="grid grid-cols-2 gap-2.5">
                            <div>
                                <label class="text-xs text-zinc-400 block mb-1.5 font-medium">Font Stili</label>
                                <select id="select-font-family" class="w-full bg-studio-850 border border-studio-border rounded-xl px-3 py-2 text-xs text-white focus:outline-none focus:border-amberBrand-500">
                                    <option value="Inter">Modern (Sans-Serif)</option>
                                    <option value="Montserrat">Kalın & Bold</option>
                                    <option value="Space Grotesk">Tech / Sokak</option>
                                    <option value="Cinzel">Klasik & Lüks</option>
                                    <option value="Pacifico">El Yazısı (Vintage)</option>
                                </select>
                            </div>

                            <div>
                                <label class="text-xs text-zinc-400 block mb-1.5 font-medium">Yazı Rengi</label>
                                <div class="flex items-center space-x-2 bg-studio-850 border border-studio-border rounded-xl px-2.5 py-1">
                                    <input type="color" id="input-text-color" value="#ffffff" class="w-8 h-8 rounded-lg bg-transparent cursor-pointer p-0 border-0">
                                    <span id="text-color-hex" class="text-xs font-mono text-zinc-300">#FFF</span>
                                </div>
                            </div>
                        </div>

                        <div>
                            <div class="flex justify-between text-xs text-zinc-400 mb-1.5">
                                <span>Yazı Boyutu</span>
                                <span id="text-size-display" class="font-bold text-amberBrand-500">26px</span>
                            </div>
                            <input type="range" id="input-text-size" min="14" max="72" value="26" class="w-full accent-amberBrand-500 bg-studio-800">
                        </div>

                        <button id="btn-submit-text" class="w-full py-3 bg-gradient-to-r from-amberBrand-500 to-amber-600 hover:from-amberBrand-600 hover:to-amber-700 text-black font-extrabold rounded-xl text-xs transition-all shadow-lg shadow-amber-500/20 flex items-center justify-center gap-2">
                            <i class="fa-solid fa-plus"></i>
                            <span>Yazıyı Tasarıma Ekle</span>
                        </button>
                    </div>
                </div>

                <!-- TAB 4: GRAPHICS & UPLOAD -->
                <div id="tab-graphics" class="tab-pane hidden space-y-4">
                    <h3 class="text-xs uppercase font-extrabold tracking-wider text-zinc-400">GRAFİK & ETİKETLER</h3>
                    
                    <div class="grid grid-cols-4 gap-2" id="graphics-sticker-grid">
                        <!-- Populated by JS -->
                    </div>

                    <div class="pt-4 border-t border-studio-border">
                        <label class="text-xs font-semibold text-zinc-400 block mb-2">Kendi Logonu / Görselini Yükle</label>
                        <label class="flex flex-col items-center justify-center border-2 border-dashed border-studio-border hover:border-amberBrand-500 rounded-2xl p-4 cursor-pointer bg-studio-850/60 hover:bg-studio-850 transition-all text-center group">
                            <i class="fa-solid fa-cloud-arrow-up text-2xl text-amberBrand-500 group-hover:scale-110 transition-transform mb-2"></i>
                            <span class="text-xs text-zinc-200 font-semibold">Görsel Seç veya Sürükle</span>
                            <span class="text-[10px] text-zinc-500 mt-1">PNG, JPG, SVG veya WebP (Max 10MB)</span>
                            <input type="file" id="input-file-upload" accept="image/*" class="hidden">
                        </label>
                    </div>
                </div>

                <!-- TAB 5: FABRIC PATTERNS -->
                <div id="tab-pattern" class="tab-pane hidden space-y-4">
                    <div class="flex items-center justify-between">
                        <h3 class="text-xs uppercase font-extrabold tracking-wider text-zinc-400">KUMAŞ DESENİ</h3>
                        <span id="pattern-active-name" class="text-[11px] text-amberBrand-400 font-bold">Düz Kumaş</span>
                    </div>

                    <!-- 6 Realistic Pattern Presets -->
                    <div class="grid grid-cols-2 gap-2.5" id="pattern-selector-grid">
                        <button class="pattern-btn active p-3 rounded-xl border border-amberBrand-500 bg-amberBrand-500/10 text-left transition-all" data-pattern="none">
                            <div class="w-full h-11 bg-studio-800 rounded-lg mb-2 flex items-center justify-center text-zinc-400 border border-studio-border">
                                <i class="fa-solid fa-ban text-lg"></i>
                            </div>
                            <span class="text-xs font-bold text-white block">Düz Kumaş</span>
                            <span class="text-[10px] text-zinc-500">Desensiz Standart</span>
                        </button>

                        <button class="pattern-btn p-3 rounded-xl border border-studio-border bg-studio-850 text-left hover:border-zinc-500 transition-all" data-pattern="stripes">
                            <div class="w-full h-11 rounded-lg mb-2 flex items-center justify-center text-[11px] font-mono font-bold text-white border border-studio-border" style="background: repeating-linear-gradient(45deg, #1e2430, #1e2430 6px, #3d475a 6px, #3d475a 12px);">
                                STRIPES
                            </div>
                            <span class="text-xs font-bold text-white block">Çizgili Stil</span>
                            <span class="text-[10px] text-zinc-500">Diyagonal Çizgi</span>
                        </button>

                        <button class="pattern-btn p-3 rounded-xl border border-studio-border bg-studio-850 text-left hover:border-zinc-500 transition-all" data-pattern="camo">
                            <div class="w-full h-11 bg-emerald-950/60 rounded-lg mb-2 flex items-center justify-center text-[11px] font-mono font-bold text-emerald-400 border border-emerald-800/40">
                                CAMO
                            </div>
                            <span class="text-xs font-bold text-white block">Kamuflaj</span>
                            <span class="text-[10px] text-zinc-500">Urban Taktik</span>
                        </button>

                        <button class="pattern-btn p-3 rounded-xl border border-studio-border bg-studio-850 text-left hover:border-zinc-500 transition-all" data-pattern="dots">
                            <div class="w-full h-11 rounded-lg mb-2 flex items-center justify-center text-[11px] font-mono font-bold text-amber-400 border border-amber-800/40" style="background: radial-gradient(#f59e0b 2px, #181e29 2px); background-size: 10px 10px;">
                                DOTS
                            </div>
                            <span class="text-xs font-bold text-white block">Puantiyeli</span>
                            <span class="text-[10px] text-zinc-500">Nokta Desen</span>
                        </button>

                        <button class="pattern-btn p-3 rounded-xl border border-studio-border bg-studio-850 text-left hover:border-zinc-500 transition-all" data-pattern="plaid">
                            <div class="w-full h-11 rounded-lg mb-2 flex items-center justify-center text-[11px] font-mono font-bold text-indigo-300 border border-indigo-800/40" style="background: repeating-linear-gradient(0deg, #1e2330 0px, #1e2330 8px, #384566 8px, #384566 16px), repeating-linear-gradient(90deg, transparent 0px, transparent 8px, rgba(255,255,255,0.1) 8px, rgba(255,255,255,0.1) 16px);">
                                PLAID
                            </div>
                            <span class="text-xs font-bold text-white block">Ekose / Kareli</span>
                            <span class="text-[10px] text-zinc-500">Streetwear Flanel</span>
                        </button>

                        <button class="pattern-btn p-3 rounded-xl border border-studio-border bg-studio-850 text-left hover:border-zinc-500 transition-all" data-pattern="houndstooth">
                            <div class="w-full h-11 rounded-lg mb-2 flex items-center justify-center text-[11px] font-mono font-bold text-rose-300 border border-rose-800/40 bg-studio-800">
                                PATTERN
                            </div>
                            <span class="text-xs font-bold text-white block">Kazayağı</span>
                            <span class="text-[10px] text-zinc-500">Lüks Geometrik</span>
                        </button>
                    </div>

                    <!-- Pattern Customization Controls (Color, Scale, Opacity) -->
                    <div id="pattern-adjustments" class="pt-3 border-t border-studio-border space-y-3.5">
                        <!-- Pattern Color -->
                        <div>
                            <label class="text-xs font-semibold text-zinc-400 mb-2 block">Desen Rengi</label>
                            <div class="flex items-center gap-2">
                                <div class="flex gap-1.5 flex-1" id="pattern-color-presets">
                                    <button data-pcolor="#ffffff" class="w-7 h-7 rounded-lg border-2 border-amberBrand-500 bg-white hover:scale-110 transition-transform shadow" title="Beyaz"></button>
                                    <button data-pcolor="#181b20" class="w-7 h-7 rounded-lg border border-studio-border bg-zinc-900 hover:scale-110 transition-transform" title="Siyah"></button>
                                    <button data-pcolor="#f59e0b" class="w-7 h-7 rounded-lg border border-studio-border bg-amber-500 hover:scale-110 transition-transform" title="Altın"></button>
                                    <button data-pcolor="#ef4444" class="w-7 h-7 rounded-lg border border-studio-border bg-red-500 hover:scale-110 transition-transform" title="Kırmızı"></button>
                                    <button data-pcolor="#3b82f6" class="w-7 h-7 rounded-lg border border-studio-border bg-blue-500 hover:scale-110 transition-transform" title="Mavi"></button>
                                    <button data-pcolor="#059669" class="w-7 h-7 rounded-lg border border-studio-border bg-emerald-600 hover:scale-110 transition-transform" title="Haki Yeşil"></button>
                                </div>
                                <input type="color" id="pattern-custom-color" value="#ffffff" class="w-8 h-8 rounded-lg bg-transparent cursor-pointer p-0 border-0 shrink-0" title="Özel Renk Seç">
                            </div>
                        </div>

                        <!-- Pattern Scale (Size) -->
                        <div>
                            <div class="flex justify-between items-center text-xs text-zinc-400 mb-1.5">
                                <span>Desen Boyutu / Sıklığı</span>
                                <span id="pattern-scale-label" class="text-amberBrand-400 font-bold">Standart</span>
                            </div>
                            <div class="grid grid-cols-3 gap-2">
                                <button class="pattern-scale-btn py-1.5 px-2 rounded-lg border border-studio-border bg-studio-850 text-xs font-semibold hover:border-zinc-500 transition-all text-zinc-300" data-scale="0.7">İnce</button>
                                <button class="pattern-scale-btn active py-1.5 px-2 rounded-lg border border-amberBrand-500 bg-amberBrand-500/10 text-xs font-bold text-white transition-all" data-scale="1.0">Standart</button>
                                <button class="pattern-scale-btn py-1.5 px-2 rounded-lg border border-studio-border bg-studio-850 text-xs font-semibold hover:border-zinc-500 transition-all text-zinc-300" data-scale="1.5">Geniş</button>
                            </div>
                        </div>

                        <!-- Pattern Opacity -->
                        <div>
                            <div class="flex justify-between items-center text-xs text-zinc-400 mb-1.5">
                                <span>Desen Belirginliği</span>
                                <span id="pattern-opacity-label" class="text-amberBrand-400 font-bold">40%</span>
                            </div>
                            <input type="range" id="pattern-opacity-slider" min="15" max="85" value="40" class="w-full accent-amberBrand-500 bg-studio-800 h-1.5">
                        </div>
                    </div>
                </div>

            </div>
        </aside>

        <!-- CENTER PANEL: 3D REALISTIC WORKSPACE WITH PERSPECTIVE FLOOR GRID -->
        <section class="flex-1 bg-studio-950 flex flex-col items-center justify-center p-4 sm:p-8 relative min-h-[400px] overflow-hidden studio-viewport" id="viewport-stage">
            
            <!-- Perspective 3D Floor Grid -->
            <div class="perspective-floor-grid"></div>

            <!-- Soft Studio Spotlight behind garment -->
            <div class="studio-spotlight"></div>

            <!-- Selected Element Action Bar (Sil, Renk, Boyut) -->
            <div id="element-action-bar" class="absolute top-5 right-5 z-30 hidden bg-studio-900/95 border border-studio-border px-3.5 py-2.5 rounded-2xl shadow-2xl backdrop-blur-md" style="min-width:280px;">
                <div class="flex items-center justify-between mb-2">
                    <span class="text-zinc-400 font-bold text-xs uppercase tracking-wider">Seçili Öğe</span>
                    <button id="btn-delete-active" class="px-2.5 py-1.5 bg-rose-500/20 text-rose-400 hover:bg-rose-500 hover:text-white rounded-lg transition-all flex items-center gap-1.5 font-bold text-xs">
                        <i class="fa-solid fa-trash-can"></i>
                        <span>Sil</span>
                    </button>
                </div>

                <!-- Element Color Picker -->
                <div class="flex items-center gap-2.5 mb-2 pb-2 border-b border-studio-border/60">
                    <span class="text-[11px] text-zinc-400 font-semibold whitespace-nowrap"><i class="fa-solid fa-droplet mr-1 text-amberBrand-500"></i>Renk:</span>
                    <input type="color" id="element-color-picker" value="#f59e0b" class="w-7 h-7 rounded-lg bg-transparent cursor-pointer p-0 border-0 shrink-0">
                    <div class="flex gap-1 flex-wrap" id="element-quick-colors">
                        <button data-qc="#ffffff" class="w-5 h-5 rounded-md border border-studio-border bg-white hover:scale-110 transition-transform"></button>
                        <button data-qc="#000000" class="w-5 h-5 rounded-md border border-studio-border bg-black hover:scale-110 transition-transform"></button>
                        <button data-qc="#f59e0b" class="w-5 h-5 rounded-md border border-studio-border bg-amber-500 hover:scale-110 transition-transform"></button>
                        <button data-qc="#ef4444" class="w-5 h-5 rounded-md border border-studio-border bg-red-500 hover:scale-110 transition-transform"></button>
                        <button data-qc="#3b82f6" class="w-5 h-5 rounded-md border border-studio-border bg-blue-500 hover:scale-110 transition-transform"></button>
                        <button data-qc="#22c55e" class="w-5 h-5 rounded-md border border-studio-border bg-green-500 hover:scale-110 transition-transform"></button>
                        <button data-qc="#a855f7" class="w-5 h-5 rounded-md border border-studio-border bg-purple-500 hover:scale-110 transition-transform"></button>
                        <button data-qc="#ec4899" class="w-5 h-5 rounded-md border border-studio-border bg-pink-500 hover:scale-110 transition-transform"></button>
                    </div>
                </div>

                <!-- Element Size Slider -->
                <div class="flex items-center gap-2.5">
                    <span class="text-[11px] text-zinc-400 font-semibold whitespace-nowrap"><i class="fa-solid fa-up-right-and-down-left-from-center mr-1 text-amberBrand-500"></i>Boyut:</span>
                    <input type="range" id="element-size-slider" min="14" max="140" value="42" class="flex-1 accent-amberBrand-500 bg-studio-800 h-1.5">
                    <span id="element-size-label" class="text-[11px] font-mono font-bold text-amberBrand-400 w-7 text-right">42</span>
                </div>
            </div>

            <!-- Front / Back View Switcher -->
            <div class="absolute top-5 left-5 z-30 flex items-center gap-1.5 bg-studio-900/90 border border-studio-border p-1.5 rounded-2xl shadow-xl backdrop-blur-md">
                <button id="toggle-view-front" class="px-5 py-2 text-xs font-extrabold rounded-xl bg-amberBrand-500 text-black transition-all shadow-md shadow-amber-500/20">Ön Yüz</button>
                <button id="toggle-view-back" class="px-5 py-2 text-xs font-semibold rounded-xl text-zinc-400 hover:text-white transition-all">Arka Yüz</button>
            </div>

            <!-- 3D Garment Interactive Stage -->
            <div id="garment-stage" class="garment-3d-stage relative z-10 w-[330px] sm:w-[440px] h-[360px] sm:h-[460px] flex items-center justify-center">
                <!-- SVG Vector Garment Canvas -->
                <svg id="garment-vector-canvas" viewBox="0 0 600 600" class="w-full h-full pointer-events-none select-none"></svg>

                <!-- Printable Area Boundary & Layers -->
                <div id="garment-print-box" class="print-boundary absolute rounded-xl overflow-hidden" style="top: 27%; left: 32%; width: 36%; height: 42%;">
                    <div id="design-layer-front" class="w-full h-full relative"></div>
                    <div id="design-layer-back" class="w-full h-full relative hidden"></div>
                </div>
            </div>

            <!-- Studio Interaction Hint -->
            <div class="absolute bottom-4 left-1/2 -translate-x-1/2 z-20 bg-studio-900/80 border border-studio-border px-4 py-1.5 rounded-full text-[11px] text-zinc-400 backdrop-blur-sm flex items-center gap-2 whitespace-nowrap">
                <i class="fa-solid fa-hand-pointer text-amberBrand-500"></i>
                <span>Öğeleri sürükleyebilir ve köşelerinden boyutlandırabilirsiniz</span>
            </div>
        </section>

        <!-- RIGHT PANEL: SUMMARY, SIZE & CHECKOUT + YENİ FAVORİYE EKLEME ETKİLEŞİMİ -->
        <aside class="w-full lg:w-[320px] bg-studio-900 border-l border-studio-border p-5 flex flex-col justify-between z-20 shrink-0 overflow-y-auto custom-scrollbar">
            <div class="space-y-5">
                <!-- Selected Product Header & Favorite Button -->
                <div class="flex items-start justify-between gap-2 pb-4 border-b border-studio-border">
                    <div>
                        <span class="text-[10px] font-extrabold uppercase tracking-wider text-amberBrand-500">AKTİF TASARIM</span>
                        <h2 id="summary-product-name" class="text-base font-heading font-extrabold text-white mt-0.5">Kapüşonlu Hoodie</h2>
                    </div>
                    <!-- YENİ KULLANICI ETKİLEŞİMİ: Mevcut Tasarımı Favoriye Ekleme Butonu -->
                    <button id="btn-toggle-favorite" title="Bu Tasarımı Favorilere Kaydet" class="w-10 h-10 rounded-xl bg-studio-850 hover:bg-rose-500/15 border border-studio-border hover:border-rose-500/50 flex items-center justify-center text-zinc-400 hover:text-rose-500 transition-all shrink-0">
                        <i id="favorite-heart-icon" class="fa-regular fa-heart text-lg"></i>
                    </button>
                </div>

                <!-- Size Selection Pills -->
                <div>
                    <label class="text-xs uppercase font-extrabold tracking-wider text-zinc-400 block mb-2.5">BEDEN SEÇİMİ</label>
                    <div class="grid grid-cols-5 gap-2">
                        <button class="size-pill py-2.5 text-xs font-bold rounded-xl border border-studio-border bg-studio-850 text-zinc-300 hover:border-zinc-500 transition-all" data-size="S">S</button>
                        <button class="size-pill py-2.5 text-xs font-bold rounded-xl border border-studio-border bg-studio-850 text-zinc-300 hover:border-zinc-500 transition-all" data-size="M">M</button>
                        <button class="size-pill active py-2.5 text-xs font-bold rounded-xl border border-amberBrand-500 bg-amberBrand-500 text-black transition-all shadow-md shadow-amber-500/20" data-size="L">L</button>
                        <button class="size-pill py-2.5 text-xs font-bold rounded-xl border border-studio-border bg-studio-850 text-zinc-300 hover:border-zinc-500 transition-all" data-size="XL">XL</button>
                        <button class="size-pill py-2.5 text-xs font-bold rounded-xl border border-studio-border bg-studio-850 text-zinc-300 hover:border-zinc-500 transition-all" data-size="XXL">XXL</button>
                    </div>
                </div>

                <!-- Design Details & Pricing Summary -->
                <div class="pt-4 border-t border-studio-border space-y-2.5 text-xs">
                    <div class="flex justify-between text-zinc-400">
                        <span>Baskı Tekniği</span>
                        <span id="summary-technique-name" class="text-zinc-200 font-semibold">Dijital Baskı</span>
                    </div>
                    <div class="flex justify-between text-zinc-400">
                        <span>Ekstra Öğeler</span>
                        <span id="summary-extras-count" class="text-zinc-200 font-semibold">Yok</span>
                    </div>
                    <div class="flex justify-between text-zinc-400 pt-2 border-t border-studio-border/50">
                        <span>Taban Fiyat</span>
                        <span id="summary-base-price" class="text-zinc-200 font-semibold">699 ₺</span>
                    </div>
                    <div class="flex justify-between text-zinc-400">
                        <span>Özelleştirme</span>
                        <span id="summary-custom-price" class="text-zinc-200 font-semibold">0 ₺</span>
                    </div>
                    <div class="flex justify-between items-center pt-2.5 border-t border-studio-border">
                        <span class="text-sm font-extrabold text-white">Toplam Tutar</span>
                        <span id="summary-total-price" class="text-lg font-heading font-extrabold text-amberBrand-400">699 ₺</span>
                    </div>
                </div>
            </div>

            <!-- Checkout CTA -->
            <div class="pt-5 mt-4 border-t border-studio-border">
                <button id="btn-checkout-cta" class="w-full py-3.5 bg-gradient-to-r from-amberBrand-500 to-amber-600 hover:from-amberBrand-600 hover:to-amber-700 text-black font-extrabold rounded-xl text-xs uppercase tracking-wider transition-all shadow-lg shadow-amber-500/25 flex items-center justify-center gap-2">
                    <i class="fa-solid fa-bag-shopping text-sm"></i>
                    <span>Siparişi Tamamla</span>
                </button>
            </div>
        </aside>
    </main>

    <!-- FAVORITES MODAL (YENİ KULLANICI ETKİLEŞİMİ) -->
    <div id="modal-favorites-window" class="fixed inset-0 bg-black/75 backdrop-blur-sm z-50 hidden flex items-center justify-center p-4">
        <div class="bg-studio-900 border border-studio-border rounded-2xl max-w-md w-full p-5 shadow-2xl">
            <div class="flex items-center justify-between pb-3 border-b border-studio-border">
                <div class="flex items-center gap-2">
                    <i class="fa-solid fa-heart text-rose-500"></i>
                    <h3 class="font-heading font-bold text-base text-white">Favori Tasarımlarım</h3>
                </div>
                <button class="modal-dismiss text-zinc-400 hover:text-white"><i class="fa-solid fa-xmark text-lg"></i></button>
            </div>
            <div id="favorites-modal-list" class="py-4 max-h-[320px] overflow-y-auto custom-scrollbar space-y-2.5">
                <!-- Populated by JS -->
            </div>
        </div>
    </div>

    <!-- SIZE CHART MODAL -->
    <div id="modal-size-chart-window" class="fixed inset-0 bg-black/75 backdrop-blur-sm z-50 hidden flex items-center justify-center p-4">
        <div class="bg-studio-900 border border-studio-border rounded-2xl max-w-md w-full p-5 shadow-2xl">
            <div class="flex items-center justify-between pb-3 border-b border-studio-border">
                <h3 class="font-heading font-bold text-base text-white"><i class="fa-solid fa-ruler text-amberBrand-500 mr-2"></i>Beden Ölçü Tablosu (cm)</h3>
                <button class="modal-dismiss text-zinc-400 hover:text-white"><i class="fa-solid fa-xmark text-lg"></i></button>
            </div>
            <div class="py-4 text-xs">
                <table class="w-full text-left border-collapse">
                    <thead>
                        <tr class="border-b border-studio-border text-zinc-400">
                            <th class="py-2">Beden</th>
                            <th class="py-2">Göğüs (En)</th>
                            <th class="py-2">Boy</th>
                        </tr>
                    </thead>
                    <tbody class="divide-y divide-studio-border/50 text-zinc-200">
                        <tr><td class="py-2 font-bold text-amberBrand-400">S</td><td>52 cm</td><td>70 cm</td></tr>
                        <tr><td class="py-2 font-bold text-amberBrand-400">M</td><td>55 cm</td><td>72 cm</td></tr>
                        <tr><td class="py-2 font-bold text-amberBrand-400">L</td><td>58 cm</td><td>74 cm</td></tr>
                        <tr><td class="py-2 font-bold text-amberBrand-400">XL</td><td>61 cm</td><td>76 cm</td></tr>
                        <tr><td class="py-2 font-bold text-amberBrand-400">XXL</td><td>64 cm</td><td>78 cm</td></tr>
                    </tbody>
                </table>
            </div>
        </div>
    </div>

    <!-- CHECKOUT MODAL -->
    <div id="modal-checkout-window" class="fixed inset-0 bg-black/75 backdrop-blur-sm z-50 hidden flex items-center justify-center p-4">
        <div class="bg-studio-900 border border-studio-border rounded-2xl max-w-md w-full p-5 shadow-2xl">
            <div class="flex items-center justify-between pb-3 border-b border-studio-border">
                <h3 class="font-heading font-bold text-base text-white">Sipariş Özeti & Onay</h3>
                <button class="modal-dismiss text-zinc-400 hover:text-white"><i class="fa-solid fa-xmark text-lg"></i></button>
            </div>
            <form id="form-order" class="space-y-4 pt-4 text-xs">
                <div class="bg-studio-850 p-3.5 rounded-xl border border-studio-border flex items-center justify-between">
                    <div class="flex items-center gap-3">
                        <span id="modal-color-preview" class="w-8 h-8 rounded-lg border border-white/20"></span>
                        <div>
                            <div id="modal-item-title" class="font-bold text-white text-sm">Kapüşonlu Hoodie</div>
                            <div class="text-zinc-400">Beden: <span id="modal-item-size" class="text-white font-bold">L</span> | Renk: <span id="modal-item-color" class="font-mono">#32373D</span></div>
                        </div>
                    </div>
                    <div id="modal-item-total" class="font-heading font-extrabold text-amberBrand-400 text-sm">699 ₺</div>
                </div>

                <div>
                    <label class="text-zinc-400 block mb-1 font-semibold">Ad Soyad</label>
                    <input type="text" required placeholder="Adınız ve Soyadınız" class="w-full bg-studio-850 border border-studio-border rounded-xl px-3.5 py-2.5 text-white focus:outline-none focus:border-amberBrand-500">
                </div>
                <div>
                    <label class="text-zinc-400 block mb-1 font-semibold">Teslimat Adresi</label>
                    <textarea required rows="2" placeholder="Açık teslimat adresiniz..." class="w-full bg-studio-850 border border-studio-border rounded-xl px-3.5 py-2 text-white focus:outline-none focus:border-amberBrand-500"></textarea>
                </div>

                <button type="submit" class="w-full py-3 bg-gradient-to-r from-amberBrand-500 to-amber-600 text-black font-extrabold rounded-xl uppercase tracking-wider shadow-lg">
                    Siparişi Onayla
                </button>
            </form>
        </div>
    </div>

    <!-- STUDIO TOAST NOTIFICATION -->
    <div id="studio-toast" class="fixed bottom-5 right-5 z-50 bg-studio-900 border border-amberBrand-500/50 text-white px-4 py-3 rounded-2xl shadow-2xl text-xs font-semibold flex items-center gap-2.5 transform translate-y-24 opacity-0 transition-all duration-300 pointer-events-none">
        <i class="fa-solid fa-circle-check text-amberBrand-500 text-base"></i>
        <span id="toast-text-status">İşlem tamamlandı</span>
    </div>

    <script>
        // --- ORİJİNAL 8 MODEL KATALOĞU ---
        const CATALOG_ITEMS = [
            { id: 'hoodie-charcoal', name: 'Kapüşonlu Hoodie', type: 'hoodie', color: '#32373d', price: 699 },
            { id: 'hoodie-cream', name: 'Krem Hoodie', type: 'hoodie', color: '#f8fafc', price: 699 },
            { id: 'hoodie-navy', name: 'Lacivert Hoodie', type: 'hoodie', color: '#1e293b', price: 729 },
            { id: 'oversize-black', name: 'Oversize Siyah Tişört', type: 'oversized-tshirt', color: '#181b20', price: 399 },
            { id: 'oversize-sage', name: 'Oversize Adaçayı Tişört', type: 'oversized-tshirt', color: '#6b7f71', price: 419 },
            { id: 'classic-white', name: 'Klasik Beyaz Tişört', type: 'classic-tshirt', color: '#f8fafc', price: 329 },
            { id: 'classic-burgundy', name: 'Klasik Bordo Tişört', type: 'classic-tshirt', color: '#7f1d1d', price: 349 },
            { id: 'oversize-amber', name: 'Oversize Hardal Tişört', type: 'oversized-tshirt', color: '#b45309', price: 429 }
        ];

        const COLOR_SWATCHES = [
            '#32373d', '#181b20', '#f8fafc', '#1e293b', '#7f1d1d', '#065f46',
            '#b45309', '#6b7f71', '#3b82f6', '#7c3aed', '#db2777', '#d1fae5'
        ];

        const STICKER_LIST = [
            'fa-bolt', 'fa-crown', 'fa-fire', 'fa-star',
            'fa-heart', 'fa-dragon', 'fa-skull', 'fa-peace',
            'fa-rocket', 'fa-gem', 'fa-sun', 'fa-moon'
        ];

        // --- Studio Application State ---
        const studioState = {
            activeCardId: 'hoodie-charcoal',
            activeType: 'hoodie',
            activeColor: '#32373d',
            activeSize: 'L',
            currentView: 'front',
            activePattern: 'none',
            patternColor: '#ffffff',
            patternScale: 1.0,
            patternOpacity: 0.40,
            techniquePrice: 0,
            techniqueName: 'Dijital Baskı',
            elementsCount: 0,
            selectedElement: null,
            // Yeni Arama, Filtreleme, Sıralama ve Favoriler State'i
            searchQuery: '',
            filterType: 'all',
            sortBy: 'default',
            favorites: []
        };

        // --- DOM Cache ---
        const svgCanvas = document.getElementById('garment-vector-canvas');
        const printBox = document.getElementById('garment-print-box');
        const layerFront = document.getElementById('design-layer-front');
        const layerBack = document.getElementById('design-layer-back');
        const actionControls = document.getElementById('element-action-bar');
        const garmentStage = document.getElementById('garment-stage');
        const viewportStage = document.getElementById('viewport-stage');

        // --- Startup Initialization ---
        window.addEventListener('DOMContentLoaded', () => {
            renderCardCatalog();
            renderColorSwatches();
            renderStickerGrid();
            render3DGarment();
            initInteractiveTilt();
            initEventHandlers();
            recalculateSummary();
            updateFavoriteButtonUI();
        });

        // --- ARAMA, FİLTRELEME VE SIRALAMA UYGULANMIŞ ÜRÜN KATALOĞU ---
        function getFilteredCatalogItems() {
            let items = CATALOG_ITEMS.filter(item => {
                const matchesSearch = item.name.toLowerCase().includes(studioState.searchQuery.toLowerCase());
                const matchesType = studioState.filterType === 'all' || item.type === studioState.filterType;
                return matchesSearch && matchesType;
            });

            if (studioState.sortBy === 'price-asc') {
                items.sort((a, b) => a.price - b.price);
            } else if (studioState.sortBy === 'price-desc') {
                items.sort((a, b) => b.price - a.price);
            } else if (studioState.sortBy === 'name-asc') {
                items.sort((a, b) => a.name.localeCompare(b.name, 'tr'));
            }

            return items;
        }

        function renderCardCatalog() {
            const container = document.getElementById('garment-cards-grid');
            const badge = document.getElementById('garment-count-badge');
            const filteredItems = getFilteredCatalogItems();

            container.innerHTML = '';
            if (badge) badge.textContent = `${filteredItems.length} Model Mevcut`;

            if (filteredItems.length === 0) {
                container.innerHTML = `
                    <div class="col-span-2 py-8 text-center bg-studio-850/50 rounded-2xl border border-dashed border-studio-border">
                        <i class="fa-solid fa-magnifying-glass text-xl text-zinc-500 mb-2"></i>
                        <p class="text-xs text-zinc-400">Aramanıza uygun kıyafet modeli bulunamadı.</p>
                    </div>
                `;
                return;
            }

            filteredItems.forEach(item => {
                const isSelected = item.id === studioState.activeCardId;
                const card = document.createElement('div');
                card.className = `product-card cursor-pointer rounded-2xl p-3 border transition-all duration-200 flex flex-col items-center justify-between h-48 group ${
                    isSelected ? 'active border-amberBrand-500' : 'border-studio-border bg-studio-card hover:bg-studio-cardHover hover:border-zinc-600'
                }`;
                card.onclick = () => selectCatalogItem(item);

                // Orijinal mini SVG illüstrasyonu
                const miniSvg = generateMiniatureSvg(item.type, item.color);

                card.innerHTML = `
                    <div class="w-full flex-1 flex items-center justify-center p-1 pointer-events-none group-hover:scale-105 transition-transform">
                        ${miniSvg}
                    </div>
                    <div class="w-full text-center mt-2 pt-2 border-t border-studio-border/50">
                        <span class="text-xs font-bold text-white block truncate">${item.name}</span>
                        <span class="text-[11px] font-extrabold text-amberBrand-400 block mt-0.5">${item.price} ₺</span>
                    </div>
                `;
                container.appendChild(card);
            });
        }

        // --- Generate Mini SVG for Cards (Orijinal Çizimler) ---
        function generateMiniatureSvg(type, color) {
            const isWhite = color === '#f8fafc' || color === '#ffffff';
            const strokeColor = isWhite ? '#cbd5e1' : '#1e293b';

            if (type === 'hoodie') {
                return `
                <svg viewBox="0 0 120 120" class="w-24 h-24 filter drop-shadow-md">
                    <path d="M35 30 L45 18 C55 14 65 14 75 18 L85 30 L102 52 L88 58 L86 102 L34 102 L32 58 L18 52 Z" fill="${color}" stroke="${strokeColor}" stroke-width="2"/>
                    <path d="M46 20 C46 36 74 36 74 20" fill="none" stroke="${strokeColor}" stroke-width="2"/>
                    <path d="M48 24 C52 42 68 42 72 24" fill="rgba(0,0,0,0.22)"/>
                    <path d="M54 34 L54 52 M66 34 L66 52" stroke="#ffffff" stroke-width="1.8" stroke-linecap="round"/>
                    <path d="M42 74 L78 74 L84 94 L36 94 Z" fill="none" stroke="${strokeColor}" stroke-width="1.8"/>
                    <path d="M35 30 L85 30" stroke="rgba(255,255,255,0.25)" stroke-width="1.5"/>
                    <path d="M36 58 C38 75 38 90 36 102" stroke="rgba(0,0,0,0.18)" stroke-width="2"/>
                    <path d="M84 58 C82 75 82 90 84 102" stroke="rgba(0,0,0,0.18)" stroke-width="2"/>
                </svg>`;
            } else if (type === 'classic-tshirt') {
                return `
                <svg viewBox="0 0 120 120" class="w-24 h-24 filter drop-shadow-md">
                    <path d="M36 28 L48 22 C56 26 64 26 72 22 L84 28 L98 46 L86 52 L84 100 L36 100 L34 52 L22 46 Z" fill="${color}" stroke="${strokeColor}" stroke-width="2"/>
                    <path d="M48 22 C52 30 68 30 72 22" fill="none" stroke="${strokeColor}" stroke-width="2.2"/>
                    <path d="M50 23 C54 28 66 28 70 23" fill="rgba(0,0,0,0.18)"/>
                    <path d="M36 50 C40 70 40 85 38 98" stroke="rgba(0,0,0,0.12)" stroke-width="2"/>
                    <path d="M84 50 C80 70 80 85 82 98" stroke="rgba(0,0,0,0.12)" stroke-width="2"/>
                </svg>`;
            } else {
                return `
                <svg viewBox="0 0 120 120" class="w-24 h-24 filter drop-shadow-md">
                    <path d="M34 26 L46 20 C55 24 65 24 74 20 L86 26 L102 48 L88 54 L86 102 L34 102 L32 54 L18 48 Z" fill="${color}" stroke="${strokeColor}" stroke-width="2"/>
                    <path d="M46 20 C50 31 70 31 74 20" fill="none" stroke="${strokeColor}" stroke-width="2.5"/>
                    <path d="M48 21 C52 28 68 28 72 21" fill="rgba(0,0,0,0.25)"/>
                    <path d="M34 26 L46 20 M74 20 L86 26" stroke="rgba(255,255,255,0.3)" stroke-width="1.8"/>
                    <path d="M35 52 C40 72 40 88 36 100" stroke="rgba(0,0,0,0.18)" stroke-width="2.5"/>
                    <path d="M85 52 C80 72 80 88 84 100" stroke="rgba(0,0,0,0.18)" stroke-width="2.5"/>
                </svg>`;
            }
        }

        // --- Select Catalog Item ---
        function selectCatalogItem(item) {
            studioState.activeCardId = item.id;
            studioState.activeType = item.type;
            studioState.activeColor = item.color;

            document.getElementById('custom-color-input').value = item.color;
            document.getElementById('custom-color-code').textContent = item.color.toUpperCase();
            
            if (item.type === 'hoodie') {
                printBox.style.top = '27%';
                printBox.style.height = '42%';
            } else {
                printBox.style.top = '25%';
                printBox.style.height = '50%';
            }

            renderCardCatalog();
            renderColorSwatches();
            render3DGarment();
            recalculateSummary();
            updateFavoriteButtonUI();
        }

        // --- Render Color Swatches ---
        function renderColorSwatches() {
            const container = document.getElementById('color-swatches');
            container.innerHTML = '';

            COLOR_SWATCHES.forEach(hex => {
                const btn = document.createElement('button');
                const isSelected = hex.toLowerCase() === studioState.activeColor.toLowerCase();
                btn.className = `w-9 h-9 rounded-xl border-2 transition-all transform hover:scale-110 flex items-center justify-center ${
                    isSelected ? 'border-amberBrand-500 scale-105 shadow-md shadow-amber-500/25' : 'border-studio-border hover:border-zinc-400'
                }`;
                btn.style.backgroundColor = hex;
                btn.onclick = () => {
                    studioState.activeColor = hex;
                    document.getElementById('custom-color-input').value = hex;
                    document.getElementById('custom-color-code').textContent = hex.toUpperCase();
                    renderColorSwatches();
                    render3DGarment();
                    recalculateSummary();
                    updateFavoriteButtonUI();
                };

                if (isSelected) {
                    const checkColor = (hex === '#f8fafc' || hex === '#ffffff' || hex === '#d1fae5') ? '#000000' : '#ffffff';
                    btn.innerHTML = `<i class="fa-solid fa-check text-xs" style="color: ${checkColor}"></i>`;
                }
                container.appendChild(btn);
            });
        }

        // --- Render Stickers in Tab 4 ---
        function renderStickerGrid() {
            const container = document.getElementById('graphics-sticker-grid');
            container.innerHTML = '';

            STICKER_LIST.forEach(icon => {
                const btn = document.createElement('button');
                btn.className = 'h-14 rounded-2xl bg-studio-850 border border-studio-border hover:border-amberBrand-500 flex items-center justify-center text-2xl text-zinc-300 hover:text-amberBrand-500 transition-all hover:scale-105';
                btn.innerHTML = `<i class="fa-solid ${icon}"></i>`;
                btn.onclick = () => addIconElement(icon);
                container.appendChild(btn);
            });
        }

        function isColorLight(hex) {
            if (!hex || typeof hex !== 'string') return false;
            let c = hex.replace('#', '');
            if (c.length === 3) c = c[0] + c[0] + c[1] + c[1] + c[2] + c[2];
            if (c.length !== 6) return false;
            const r = parseInt(c.substring(0, 2), 16);
            const g = parseInt(c.substring(2, 4), 16);
            const b = parseInt(c.substring(4, 6), 16);
            const brightness = (r * 299 + g * 587 + b * 114) / 1000;
            return brightness > 155;
        }

        function generatePatternDefs(pattern, patternColor, scale) {
            if (!pattern || pattern === 'none') return '';
            const s = scale || 1.0;

            if (pattern === 'stripes') {
                const size = 18 * s;
                const width = 4 * s;
                return `
                <pattern id="activeFabricPattern" width="${size}" height="${size}" patternTransform="rotate(45 0 0)" patternUnits="userSpaceOnUse">
                    <line x1="0" y1="0" x2="0" y2="${size}" stroke="${patternColor}" stroke-width="${width}" />
                </pattern>`;
            } else if (pattern === 'dots') {
                const size = 16 * s;
                const r = 2.6 * s;
                return `
                <pattern id="activeFabricPattern" width="${size}" height="${size}" patternUnits="userSpaceOnUse">
                    <circle cx="${size/2}" cy="${size/2}" r="${r}" fill="${patternColor}" />
                </pattern>`;
            } else if (pattern === 'camo') {
                const size = 64 * s;
                return `
                <pattern id="activeFabricPattern" width="${size}" height="${size}" patternUnits="userSpaceOnUse">
                    <rect width="${size}" height="${size}" fill="transparent"/>
                    <path d="M${10*s} ${12*s} Q${26*s} ${4*s} ${38*s} ${16*s} T${48*s} ${36*s} T${22*s} ${46*s} Z" fill="${patternColor}" opacity="0.6"/>
                    <path d="M${32*s} ${28*s} Q${50*s} ${18*s} ${58*s} ${34*s} T${40*s} ${54*s} T${16*s} ${50*s} Z" fill="${patternColor}" opacity="0.35"/>
                    <circle cx="${20*s}" cy="${20*s}" r="${8*s}" fill="${patternColor}" opacity="0.45"/>
                    <circle cx="${45*s}" cy="${48*s}" r="${6*s}" fill="#000000" opacity="0.25"/>
                    <path d="M${2*s} ${42*s} Q${14*s} ${32*s} ${28*s} ${44*s} Z" fill="#000000" opacity="0.3"/>
                </pattern>`;
            } else if (pattern === 'plaid') {
                const size = 32 * s;
                const thick = 8 * s;
                return `
                <pattern id="activeFabricPattern" width="${size}" height="${size}" patternUnits="userSpaceOnUse">
                    <rect width="${size}" height="${size}" fill="transparent"/>
                    <rect x="0" y="0" width="${size}" height="${thick}" fill="${patternColor}" opacity="0.45"/>
                    <rect x="0" y="0" width="${thick}" height="${size}" fill="${patternColor}" opacity="0.45"/>
                    <line x1="0" y1="${20*s}" x2="${size}" y2="${20*s}" stroke="${patternColor}" stroke-width="${1.5*s}" opacity="0.75"/>
                    <line x1="${20*s}" y1="0" x2="${20*s}" y2="${size}" stroke="${patternColor}" stroke-width="${1.5*s}" opacity="0.75"/>
                </pattern>`;
            } else if (pattern === 'houndstooth') {
                const size = 20 * s;
                return `
                <pattern id="activeFabricPattern" width="${size}" height="${size}" patternUnits="userSpaceOnUse">
                    <rect width="${size}" height="${size}" fill="transparent"/>
                    <polygon points="0,0 ${10*s},0 0,${10*s}" fill="${patternColor}" opacity="0.55"/>
                    <polygon points="${10*s},${10*s} ${20*s},${10*s} ${10*s},${20*s}" fill="${patternColor}" opacity="0.55"/>
                    <polygon points="${5*s},${5*s} ${15*s},${5*s} ${15*s},${15*s} ${5*s},${15*s}" fill="${patternColor}" opacity="0.35"/>
                </pattern>`;
            }
            return '';
        }

        function render3DGarment() {
            const type = studioState.activeType;
            const color = studioState.activeColor;
            const isFront = studioState.currentView === 'front';
            const pattern = studioState.activePattern;
            const patternColor = studioState.patternColor;
            const patternScale = studioState.patternScale;
            const patternOpacity = studioState.patternOpacity;

            const patternDefs = generatePatternDefs(pattern, patternColor, patternScale);

            let garmentContent = '';

            if (type === 'hoodie') {
                garmentContent = generateRealisticHoodieSvg(color, isFront, pattern, patternDefs, patternOpacity);
            } else {
                garmentContent = generateRealisticTShirtSvg(color, isFront, pattern, patternDefs, patternOpacity, type === 'classic-tshirt');
            }

            svgCanvas.innerHTML = garmentContent;
        }

        // --- Realistic 3D T-Shirt SVG Engine ---
        function generateRealisticTShirtSvg(baseColor, isFront, pattern, patternDefs, patternOpacity, isClassic) {
            const isLight = isColorLight(baseColor);
            const patternBlend = isLight ? 'multiply' : 'overlay';

            const bodyPath = isClassic
                ? `M175 125 C215 105 240 100 270 115 C285 125 315 125 330 115 C360 100 385 105 425 125 C455 145 490 200 480 250 C465 265 435 270 415 255 C420 310 422 410 425 515 C360 528 240 528 175 515 C178 410 180 310 185 255 C165 270 135 265 120 250 C110 200 145 145 175 125 Z`
                : `M170 120 C215 95 242 90 270 110 C285 122 315 122 330 110 C358 90 385 95 430 120 C465 142 505 205 495 260 C475 275 440 280 420 260 C424 320 426 425 430 530 C365 545 235 545 170 530 C174 425 176 320 180 260 C160 280 125 275 105 260 C95 205 135 142 170 120 Z`;

            return `
            <defs>
                ${patternDefs}
                <filter id="floorShadowBlur" x="-30%" y="-30%" width="160%" height="160%">
                    <feGaussianBlur stdDeviation="16" />
                </filter>
                <linearGradient id="collarInnerGrad" x1="0" y1="0" x2="0" y2="1">
                    <stop offset="0%" stop-color="#000000" stop-opacity="0.9"/>
                    <stop offset="100%" stop-color="#000000" stop-opacity="0.25"/>
                </linearGradient>
                <radialGradient id="torsoHighlight" cx="48%" cy="36%" r="52%">
                    <stop offset="0%" stop-color="#ffffff" stop-opacity="${isLight ? '0.18' : '0.35'}"/>
                    <stop offset="60%" stop-color="#ffffff" stop-opacity="0.04"/>
                    <stop offset="100%" stop-color="#000000" stop-opacity="${isLight ? '0.28' : '0.45'}"/>
                </radialGradient>
                <linearGradient id="ambientShading" x1="0" y1="0" x2="0" y2="1">
                    <stop offset="0%" stop-color="#ffffff" stop-opacity="0.08"/>
                    <stop offset="70%" stop-color="#000000" stop-opacity="0.1"/>
                    <stop offset="100%" stop-color="#000000" stop-opacity="0.35"/>
                </linearGradient>
            </defs>

            <ellipse cx="300" cy="555" rx="180" ry="24" fill="#000000" opacity="0.65" filter="url(#floorShadowBlur)" />

            ${isFront ? `
            <path d="M265 110 C280 92 320 92 335 110 C325 125 275 125 265 110 Z" fill="url(#collarInnerGrad)"/>
            <path d="M265 110 C280 95 320 95 335 110" stroke="rgba(255,255,255,0.18)" stroke-width="1.5" fill="none"/>
            <rect x="290" y="102" width="20" height="8" rx="2" fill="rgba(255,255,255,0.35)"/>
            ` : ''}

            <path d="${bodyPath}" fill="${baseColor}" stroke="rgba(0,0,0,0.45)" stroke-width="2.5" />

            ${pattern !== 'none' ? `
            <path d="${bodyPath}" fill="url(#activeFabricPattern)" opacity="${patternOpacity}" style="mix-blend-mode: ${patternBlend}; pointer-events: none;" />
            ` : ''}

            <path d="${bodyPath}" fill="url(#torsoHighlight)" style="mix-blend-mode: ${isLight ? 'multiply' : 'screen'}; pointer-events: none;" />
            <path d="${bodyPath}" fill="url(#ambientShading)" style="mix-blend-mode: multiply; pointer-events: none;" />

            <path d="M170 120 C182 165 180 215 180 260" stroke="rgba(0,0,0,0.35)" stroke-width="2" fill="none"/>
            <path d="M172 120 C184 165 182 215 182 260" stroke="rgba(255,255,255,0.18)" stroke-width="1.2" fill="none"/>
            <path d="M430 120 C418 165 420 215 420 260" stroke="rgba(0,0,0,0.35)" stroke-width="2" fill="none"/>
            <path d="M428 120 C416 165 418 215 418 260" stroke="rgba(255,255,255,0.18)" stroke-width="1.2" fill="none"/>

            <path d="M180 240 Q210 270 230 290" stroke="rgba(0,0,0,0.35)" stroke-width="3" stroke-linecap="round" fill="none"/>
            <path d="M182 250 Q205 278 220 298" stroke="rgba(255,255,255,0.2)" stroke-width="1.5" stroke-linecap="round" fill="none"/>
            <path d="M420 240 Q390 270 370 290" stroke="rgba(0,0,0,0.35)" stroke-width="3" stroke-linecap="round" fill="none"/>
            <path d="M418 250 Q395 278 380 298" stroke="rgba(255,255,255,0.2)" stroke-width="1.5" stroke-linecap="round" fill="none"/>

            <path d="M186 385 Q235 408 290 402" stroke="rgba(0,0,0,0.22)" stroke-width="2" stroke-linecap="round" fill="none"/>
            <path d="M414 395 Q365 418 310 412" stroke="rgba(0,0,0,0.22)" stroke-width="2" stroke-linecap="round" fill="none"/>

            <path d="M170 120 C215 95 242 90 270 110" stroke="rgba(255,255,255,0.35)" stroke-width="2" fill="none"/>
            <path d="M330 110 C358 90 385 95 430 120" stroke="rgba(255,255,255,0.35)" stroke-width="2" fill="none"/>

            <path d="M120 250 C140 268 165 270 180 260" stroke="rgba(0,0,0,0.4)" stroke-width="2" fill="none"/>
            <path d="M121 247 C141 265 166 267 181 257" stroke="rgba(255,255,255,0.2)" stroke-width="1.2" fill="none"/>
            <path d="M420 260 C435 270 460 268 480 250" stroke="rgba(0,0,0,0.4)" stroke-width="2" fill="none"/>
            <path d="M419 257 C434 267 459 265 479 247" stroke="rgba(255,255,255,0.2)" stroke-width="1.2" fill="none"/>

            ${isFront ? `
            <path d="M265 110 C280 135 320 135 335 110 C338 116 335 124 320 138 C280 138 262 116 265 110 Z" fill="rgba(0,0,0,0.3)"/>
            <path d="M265 110 C280 135 320 135 335 110" stroke="rgba(0,0,0,0.55)" stroke-width="3" fill="none"/>
            <path d="M263 113 C280 138 320 138 337 113" stroke="rgba(255,255,255,0.22)" stroke-width="1.5" fill="none"/>
            ` : `
            <path d="M265 110 C280 102 320 102 335 110 C335 118 320 124 300 124 C280 124 265 118 265 110 Z" fill="rgba(0,0,0,0.25)"/>
            <path d="M265 110 C280 102 320 102 335 110" stroke="rgba(0,0,0,0.55)" stroke-width="3" fill="none"/>
            <path d="M210 160 Q300 175 390 160" stroke="rgba(0,0,0,0.3)" stroke-width="1.8" stroke-dasharray="4,3" fill="none"/>
            `}

            <path d="M170 530 C235 545 365 545 430 530" stroke="rgba(0,0,0,0.55)" stroke-width="2.5" fill="none"/>
            <path d="M172 522 C236 537 364 537 428 522" stroke="rgba(0,0,0,0.25)" stroke-width="1.2" stroke-dasharray="5,3" fill="none"/>
            <path d="M173 518 C236 533 364 533 427 518" stroke="rgba(0,0,0,0.25)" stroke-width="1.2" stroke-dasharray="5,3" fill="none"/>
            `;
        }

        // --- Realistic 3D Hoodie SVG Engine ---
        function generateRealisticHoodieSvg(baseColor, isFront, pattern, patternDefs, patternOpacity) {
            const isLight = isColorLight(baseColor);
            const patternBlend = isLight ? 'multiply' : 'overlay';

            const bodyPath = `M175 140 C210 90 260 70 300 70 C340 70 390 90 425 140 C465 185 500 240 485 295 C465 310 430 315 410 295 C415 360 418 435 420 530 C360 545 240 545 180 530 C182 435 185 360 190 295 C170 315 135 310 115 295 C100 240 135 185 175 140 Z`;

            return `
            <defs>
                ${patternDefs}
                <filter id="hoodieFloorBlur" x="-30%" y="-30%" width="160%" height="160%">
                    <feGaussianBlur stdDeviation="18" />
                </filter>
                <radialGradient id="hoodieHighlight" cx="48%" cy="38%" r="52%">
                    <stop offset="0%" stop-color="#ffffff" stop-opacity="${isLight ? '0.2' : '0.35'}"/>
                    <stop offset="60%" stop-color="#ffffff" stop-opacity="0.04"/>
                    <stop offset="100%" stop-color="#000000" stop-opacity="${isLight ? '0.3' : '0.45'}"/>
                </radialGradient>
                <linearGradient id="hoodieAmbient" x1="0" y1="0" x2="0" y2="1">
                    <stop offset="0%" stop-color="#ffffff" stop-opacity="0.08"/>
                    <stop offset="70%" stop-color="#000000" stop-opacity="0.12"/>
                    <stop offset="100%" stop-color="#000000" stop-opacity="0.38"/>
                </linearGradient>
            </defs>

            <ellipse cx="300" cy="555" rx="190" ry="26" fill="#000000" opacity="0.75" filter="url(#hoodieFloorBlur)" />

            <path d="${bodyPath}" fill="${baseColor}" stroke="rgba(0,0,0,0.45)" stroke-width="2.5"/>

            ${pattern !== 'none' ? `
            <path d="${bodyPath}" fill="url(#activeFabricPattern)" opacity="${patternOpacity}" style="mix-blend-mode: ${patternBlend}; pointer-events: none;" />
            ` : ''}

            <path d="${bodyPath}" fill="url(#hoodieHighlight)" style="mix-blend-mode: ${isLight ? 'multiply' : 'screen'}; pointer-events: none;"/>
            <path d="${bodyPath}" fill="url(#hoodieAmbient)" style="mix-blend-mode: multiply; pointer-events: none;"/>

            <path d="M175 140 C185 185 188 240 190 295" stroke="rgba(0,0,0,0.35)" stroke-width="2.2" fill="none"/>
            <path d="M177 140 C187 185 190 240 192 295" stroke="rgba(255,255,255,0.18)" stroke-width="1.2" fill="none"/>
            <path d="M425 140 C415 185 412 240 410 295" stroke="rgba(0,0,0,0.35)" stroke-width="2.2" fill="none"/>
            <path d="M423 140 C413 185 410 240 408 295" stroke="rgba(255,255,255,0.18)" stroke-width="1.2" fill="none"/>

            ${isFront ? `
            <path d="M220 120 C240 85 270 75 300 75 C330 75 360 85 380 120 C360 160 330 180 300 180 C270 180 240 160 220 120 Z" fill="rgba(0,0,0,0.4)"/>
            <path d="M235 110 C250 85 275 80 300 80 C325 80 350 85 365 110 C350 145 325 160 300 160 C275 160 250 145 235 110 Z" fill="${baseColor}"/>
            ${pattern !== 'none' ? `
            <path d="M235 110 C250 85 275 80 300 80 C325 80 350 85 365 110 C350 145 325 160 300 160 C275 160 250 145 235 110 Z" fill="url(#activeFabricPattern)" opacity="${patternOpacity * 0.75}" style="mix-blend-mode: ${patternBlend};"/>
            ` : ''}
            <path d="M255 110 C270 95 330 95 345 110 C335 140 265 140 255 110 Z" fill="#080a0e"/>
            <circle cx="275" cy="170" r="3.5" fill="#cbd5e1" stroke="#334155" stroke-width="1.5"/>
            <circle cx="325" cy="170" r="3.5" fill="#cbd5e1" stroke="#334155" stroke-width="1.5"/>
            <path d="M275 174 C275 220 265 240 270 270" stroke="#f8fafc" stroke-width="3.5" stroke-linecap="round" fill="none" filter="drop-shadow(0 2px 3px rgba(0,0,0,0.4))"/>
            <rect x="268" y="266" width="4.5" height="11" rx="1.5" fill="#94a3b8"/>
            <path d="M325 174 C325 220 335 240 330 270" stroke="#f8fafc" stroke-width="3.5" stroke-linecap="round" fill="none" filter="drop-shadow(0 2px 3px rgba(0,0,0,0.4))"/>
            <rect x="328" y="266" width="4.5" height="11" rx="1.5" fill="#94a3b8"/>

            <path d="M210 380 L390 380 L415 480 L185 480 Z" fill="${baseColor}" stroke="rgba(0,0,0,0.35)" stroke-width="2"/>
            ${pattern !== 'none' ? `
            <path d="M210 380 L390 380 L415 480 L185 480 Z" fill="url(#activeFabricPattern)" opacity="${patternOpacity}" style="mix-blend-mode: ${patternBlend};"/>
            ` : ''}
            <path d="M210 380 L185 480" stroke="rgba(0,0,0,0.5)" stroke-width="3"/>
            <path d="M390 380 L415 480" stroke="rgba(0,0,0,0.5)" stroke-width="3"/>
            <path d="M210 380 L390 380" stroke="rgba(255,255,255,0.22)" stroke-width="1.8"/>
            <path d="M212 390 L388 390" stroke="rgba(0,0,0,0.25)" stroke-width="1.2" stroke-dasharray="4,3"/>
            <line x1="208" y1="380" x2="216" y2="380" stroke="#f59e0b" stroke-width="2"/>
            <line x1="384" y1="380" x2="392" y2="380" stroke="#f59e0b" stroke-width="2"/>
            ` : `
            <path d="M220 100 C250 60 350 60 380 100 C370 195 230 195 220 100 Z" fill="rgba(0,0,0,0.4)"/>
            <path d="M230 105 C255 75 345 75 370 105 C360 180 240 180 230 105 Z" fill="${baseColor}" stroke="rgba(0,0,0,0.35)" stroke-width="2"/>
            <path d="M300 85 L300 175" stroke="rgba(0,0,0,0.35)" stroke-width="2" stroke-linecap="round"/>
            `}

            <path d="M180 500 C240 515 360 515 420 500 L420 530 C360 545 240 545 180 530 Z" fill="rgba(0,0,0,0.3)"/>
            <path d="M180 500 C240 515 360 515 420 500" stroke="rgba(0,0,0,0.45)" stroke-width="2.5" fill="none"/>
            <path d="M180 530 C240 545 360 545 420 530" stroke="rgba(0,0,0,0.45)" stroke-width="2.5" fill="none"/>
            <path d="M220 508 L220 535 M260 512 L260 538 M300 515 L300 542 M340 512 L340 538 M380 508 L380 535" stroke="rgba(0,0,0,0.25)" stroke-width="1.5"/>
            `;
        }

        // --- Recalculate Pricing & Summary ---
        function recalculateSummary() {
            const currentItem = CATALOG_ITEMS.find(i => i.id === studioState.activeCardId) || CATALOG_ITEMS[0];
            const basePrice = currentItem.price;
            const customPrice = (studioState.elementsCount * 25) + studioState.techniquePrice;
            const totalPrice = basePrice + customPrice;

            document.getElementById('summary-product-name').textContent = currentItem.name;
            document.getElementById('summary-technique-name').textContent = studioState.techniqueName;
            document.getElementById('summary-extras-count').textContent = studioState.elementsCount > 0 
                ? `${studioState.elementsCount} Öğe (+${studioState.elementsCount * 25} ₺)` 
                : 'Yok';

            document.getElementById('summary-base-price').textContent = `${basePrice} ₺`;
            document.getElementById('summary-custom-price').textContent = `${customPrice} ₺`;
            document.getElementById('summary-total-price').textContent = `${totalPrice} ₺`;
        }

        // --- YENİ KULLANICI ETKİLEŞİMİ: FAVORİ TASARIMLARI KAYDETME & YÜKLEME ---
        function getDesignSignature() {
            return `${studioState.activeCardId}_${studioState.activeColor}_${studioState.activePattern}_${studioState.activeSize}_${studioState.elementsCount}`;
        }

        function updateFavoriteButtonUI() {
            const sig = getDesignSignature();
            const isFav = studioState.favorites.some(f => f.signature === sig);
            const heartIcon = document.getElementById('favorite-heart-icon');
            const badge = document.getElementById('favorites-count-badge');

            if (heartIcon) {
                heartIcon.className = isFav ? 'fa-solid fa-heart text-lg text-rose-500' : 'fa-regular fa-heart text-lg';
            }
            if (badge) {
                badge.textContent = studioState.favorites.length;
            }
        }

        function toggleFavoriteDesign() {
            const sig = getDesignSignature();
            const existingIndex = studioState.favorites.findIndex(f => f.signature === sig);

            if (existingIndex > -1) {
                studioState.favorites.splice(existingIndex, 1);
                showStudioToast('Tasarım favorilerden çıkarıldı');
            } else {
                const currentItem = CATALOG_ITEMS.find(i => i.id === studioState.activeCardId) || CATALOG_ITEMS[0];
                studioState.favorites.push({
                    signature: sig,
                    cardId: studioState.activeCardId,
                    type: studioState.activeType,
                    name: currentItem.name,
                    color: studioState.activeColor,
                    size: studioState.activeSize,
                    pattern: studioState.activePattern,
                    totalPrice: document.getElementById('summary-total-price').textContent,
                    frontHTML: layerFront.innerHTML,
                    backHTML: layerBack.innerHTML,
                    elementsCount: studioState.elementsCount
                });
                showStudioToast('Tasarım favorilerinize kaydedildi!');
            }
            updateFavoriteButtonUI();
        }

        function renderFavoritesModalList() {
            const listEl = document.getElementById('favorites-modal-list');
            if (studioState.favorites.length === 0) {
                listEl.innerHTML = `<p class="text-xs text-zinc-400 text-center py-6">Henüz favori tasarım kaydetmediniz.</p>`;
                return;
            }

            listEl.innerHTML = studioState.favorites.map((fav, idx) => `
                <div class="flex items-center justify-between bg-studio-850 p-3 rounded-xl border border-studio-border">
                    <div class="flex items-center gap-3">
                        <span class="w-8 h-8 rounded-lg border border-white/20 shrink-0" style="background-color:${fav.color}"></span>
                        <div>
                            <div class="text-xs font-bold text-white">${fav.name} (${fav.size})</div>
                            <div class="text-[11px] text-amberBrand-400 font-semibold">${fav.totalPrice}</div>
                        </div>
                    </div>
                    <div class="flex items-center gap-1.5">
                        <button onclick="loadFavoriteDesign(${idx})" class="px-2.5 py-1.5 bg-amberBrand-500 text-black font-bold rounded-lg text-[11px] hover:bg-amberBrand-400 transition-all">Yükle</button>
                        <button onclick="deleteFavoriteDesign(${idx})" class="px-2 py-1.5 text-zinc-400 hover:text-rose-400 text-xs"><i class="fa-solid fa-trash"></i></button>
                    </div>
                </div>
            `).join('');
        }

        window.loadFavoriteDesign = function(idx) {
            const fav = studioState.favorites[idx];
            if (!fav) return;
            studioState.activeCardId = fav.cardId;
            studioState.activeType = fav.type;
            studioState.activeColor = fav.color;
            studioState.activeSize = fav.size;
            studioState.activePattern = fav.pattern;
            studioState.elementsCount = fav.elementsCount;

            layerFront.innerHTML = fav.frontHTML;
            layerBack.innerHTML = fav.backHTML;
            document.querySelectorAll('.design-element').forEach(el => {
                makeDraggable(el);
            });

            renderCardCatalog();
            renderColorSwatches();
            render3DGarment();
            recalculateSummary();
            updateFavoriteButtonUI();
            document.getElementById('modal-favorites-window').classList.add('hidden');
            showStudioToast('Favori tasarım stüdyoya yüklendi!');
        };

        window.deleteFavoriteDesign = function(idx) {
            studioState.favorites.splice(idx, 1);
            updateFavoriteButtonUI();
            renderFavoritesModalList();
        };

        // --- Interactive 3D Parallax Tilt Effect ---
        function initInteractiveTilt() {
            viewportStage.addEventListener('mousemove', (e) => {
                const rect = viewportStage.getBoundingClientRect();
                const x = e.clientX - rect.left - rect.width / 2;
                const y = e.clientY - rect.top - rect.height / 2;
                
                const rotateX = -(y / rect.height) * 10;
                const rotateY = (x / rect.width) * 12;

                garmentStage.style.transform = `rotateX(${rotateX}deg) rotateY(${rotateY}deg)`;
            });

            viewportStage.addEventListener('mouseleave', () => {
                garmentStage.style.transform = `rotateX(0deg) rotateY(0deg)`;
            });
        }

        // --- Active Canvas Layer ---
        function getActiveCanvasLayer() {
            return studioState.currentView === 'front' ? layerFront : layerBack;
        }

        // --- Add Text Element to Canvas ---
        function addTextElement(text, font, color, size) {
            if (!text.trim()) return;

            const el = document.createElement('div');
            el.className = 'design-element absolute p-1 font-bold';
            el.style.left = '25%';
            el.style.top = '35%';
            el.style.color = color;
            el.style.fontSize = `${size}px`;
            el.style.fontFamily = font;
            el.dataset.elType = 'text';
            el.dataset.elColor = color;
            el.dataset.elSize = size;
            el.textContent = text;

            addResizeHandles(el);
            makeDraggable(el);
            getActiveCanvasLayer().appendChild(el);
            selectElement(el);

            studioState.elementsCount++;
            recalculateSummary();
            updateFavoriteButtonUI();
            showStudioToast('Özel yazı tasarıma eklendi');
        }

        // --- Add Sticker Icon to Canvas ---
        function addIconElement(iconClass) {
            const el = document.createElement('div');
            el.className = 'design-element absolute p-1';
            el.style.left = '38%';
            el.style.top = '35%';
            el.style.fontSize = '42px';
            el.style.color = '#f59e0b';
            el.dataset.elType = 'icon';
            el.dataset.elColor = '#f59e0b';
            el.dataset.elSize = '42';
            el.innerHTML = `<i class="fa-solid ${iconClass}"></i>`;

            addResizeHandles(el);
            makeDraggable(el);
            getActiveCanvasLayer().appendChild(el);
            selectElement(el);

            studioState.elementsCount++;
            recalculateSummary();
            updateFavoriteButtonUI();
            showStudioToast('Grafik etiketi eklendi');
        }

        // --- Add uploaded image element ---
        function addImageElement(dataUrl) {
            const el = document.createElement('div');
            el.className = 'design-element absolute';
            el.style.left = '32%';
            el.style.top = '32%';
            el.style.width = '96px';
            el.style.height = '96px';
            el.dataset.elType = 'image';
            el.dataset.elSize = '96';
            el.innerHTML = `<img src="${dataUrl}" class="w-full h-full object-contain pointer-events-none filter drop-shadow" draggable="false">`;

            addResizeHandles(el);
            makeDraggable(el);
            getActiveCanvasLayer().appendChild(el);
            selectElement(el);

            studioState.elementsCount++;
            recalculateSummary();
            updateFavoriteButtonUI();
            showStudioToast('Görsel başarıyla yüklendi');
        }

        // --- Resize Handles for all design elements ---
        function addResizeHandles(el) {
            const positions = ['tl', 'tr', 'bl', 'br'];
            positions.forEach(pos => {
                const handle = document.createElement('div');
                handle.className = `resize-handle rh-${pos}`;
                handle.dataset.handlePos = pos;
                handle.addEventListener('pointerdown', (e) => {
                    e.stopPropagation();
                    e.preventDefault();
                    startResize(el, handle, e);
                });
                el.appendChild(handle);
            });
        }

        function startResize(el, handle, e) {
            const startX = e.clientX;
            const startY = e.clientY;
            const startWidth = el.offsetWidth;
            const startHeight = el.offsetHeight;
            const startFontSize = parseFloat(el.style.fontSize) || 42;
            const pos = handle.dataset.handlePos;
            const isImage = el.dataset.elType === 'image';

            handle.setPointerCapture(e.pointerId);

            const onMove = (ev) => {
                let deltaX = ev.clientX - startX;
                let deltaY = ev.clientY - startY;

                if (pos === 'tl' || pos === 'bl') deltaX = -deltaX;
                if (pos === 'tl' || pos === 'tr') deltaY = -deltaY;

                const delta = Math.max(deltaX, deltaY);

                if (isImage) {
                    const newWidth = Math.max(24, startWidth + delta);
                    const ratio = startHeight / startWidth;
                    el.style.width = `${newWidth}px`;
                    el.style.height = `${Math.round(newWidth * ratio)}px`;
                    el.dataset.elSize = String(newWidth);
                } else {
                    const newSize = Math.max(12, Math.min(160, startFontSize + delta * 0.5));
                    el.style.fontSize = `${Math.round(newSize)}px`;
                    el.dataset.elSize = String(Math.round(newSize));
                }

                updateActionBarFromElement(el);
            };

            const onUp = (ev) => {
                handle.removeEventListener('pointermove', onMove);
                handle.removeEventListener('pointerup', onUp);
                try { handle.releasePointerCapture(ev.pointerId); } catch(err){}
            };

            handle.addEventListener('pointermove', onMove);
            handle.addEventListener('pointerup', onUp);
        }

        function applyColorToElement(el, color) {
            if (!el) return;
            el.dataset.elColor = color;
            if (el.dataset.elType === 'image') return;
            el.style.color = color;
        }

        function applySizeToElement(el, size) {
            if (!el) return;
            el.dataset.elSize = String(size);

            if (el.dataset.elType === 'image') {
                el.style.width = `${size}px`;
                el.style.height = `${size}px`;
            } else {
                el.style.fontSize = `${size}px`;
            }
        }

        function updateActionBarFromElement(el) {
            if (!el) return;
            const color = el.dataset.elColor || '#f59e0b';
            const size = parseInt(el.dataset.elSize || '42');

            document.getElementById('element-color-picker').value = color;
            document.getElementById('element-size-slider').value = size;
            document.getElementById('element-size-label').textContent = size;

            const colorRow = document.getElementById('element-color-picker').closest('.flex');
            if (el.dataset.elType === 'image') {
                colorRow.style.opacity = '0.35';
                colorRow.style.pointerEvents = 'none';
            } else {
                colorRow.style.opacity = '1';
                colorRow.style.pointerEvents = 'auto';
            }
        }

        function makeDraggable(el) {
            let isDragging = false;
            let startX, startY, initLeft, initTop;

            el.addEventListener('pointerdown', (e) => {
                e.stopPropagation();
                selectElement(el);

                isDragging = true;
                startX = e.clientX;
                startY = e.clientY;
                initLeft = el.offsetLeft;
                initTop = el.offsetTop;
                el.setPointerCapture(e.pointerId);
            });

            el.addEventListener('pointermove', (e) => {
                if (!isDragging || studioState.selectedElement !== el) return;
                const deltaX = e.clientX - startX;
                const deltaY = e.clientY - startY;

                el.style.left = `${initLeft + deltaX}px`;
                el.style.top = `${initTop + deltaY}px`;
            });

            el.addEventListener('pointerup', (e) => {
                isDragging = false;
                try { el.releasePointerCapture(e.pointerId); } catch(err){}
            });
        }

        function selectElement(el) {
            document.querySelectorAll('.design-element').forEach(i => i.classList.remove('selected'));
            if (el) {
                el.classList.add('selected');
                studioState.selectedElement = el;
                actionControls.classList.remove('hidden');
                updateActionBarFromElement(el);
            } else {
                studioState.selectedElement = null;
                actionControls.classList.add('hidden');
            }
        }

        // --- Event Handlers Setup ---
        function initEventHandlers() {
            // YENİ: Arama Çubuğu Dinleyicileri
            const searchInput = document.getElementById('garment-search-input');
            const clearSearchBtn = document.getElementById('btn-clear-search');
            if (searchInput) {
                searchInput.addEventListener('input', (e) => {
                    studioState.searchQuery = e.target.value;
                    if (clearSearchBtn) clearSearchBtn.classList.toggle('hidden', studioState.searchQuery === '');
                    renderCardCatalog();
                });
            }
            if (clearSearchBtn) {
                clearSearchBtn.addEventListener('click', () => {
                    studioState.searchQuery = '';
                    searchInput.value = '';
                    clearSearchBtn.classList.add('hidden');
                    renderCardCatalog();
                });
            }

            // YENİ: Filtreleme ve Sıralama Dinleyicileri
            const typeFilter = document.getElementById('garment-type-filter');
            if (typeFilter) {
                typeFilter.addEventListener('change', (e) => {
                    studioState.filterType = e.target.value;
                    renderCardCatalog();
                });
            }
            const sortSelect = document.getElementById('garment-sort-select');
            if (sortSelect) {
                sortSelect.addEventListener('change', (e) => {
                    studioState.sortBy = e.target.value;
                    renderCardCatalog();
                });
            }

            // YENİ: Favori Butonu ve Modalı Dinleyicileri
            const favBtn = document.getElementById('btn-toggle-favorite');
            if (favBtn) favBtn.addEventListener('click', toggleFavoriteDesign);

            const openFavModalBtn = document.getElementById('btn-open-favorites');
            if (openFavModalBtn) {
                openFavModalBtn.addEventListener('click', () => {
                    renderFavoritesModalList();
                    document.getElementById('modal-favorites-window').classList.remove('hidden');
                });
            }

            // Navigation tabs
            document.querySelectorAll('.nav-tab').forEach(tab => {
                tab.addEventListener('click', () => {
                    document.querySelectorAll('.nav-tab').forEach(t => t.classList.remove('active'));
                    document.querySelectorAll('.tab-pane').forEach(p => p.classList.add('hidden'));

                    tab.classList.add('active');
                    const tabId = tab.getAttribute('data-tab');
                    document.getElementById(`tab-${tabId}`).classList.remove('hidden');
                });
            });

            // Front/Back Toggle Buttons
            const btnFront = document.getElementById('toggle-view-front');
            const btnBack = document.getElementById('toggle-view-back');

            btnFront.addEventListener('click', () => {
                studioState.currentView = 'front';
                btnFront.className = 'px-5 py-2 text-xs font-extrabold rounded-xl bg-amberBrand-500 text-black transition-all shadow-md shadow-amber-500/20';
                btnBack.className = 'px-5 py-2 text-xs font-semibold rounded-xl text-zinc-400 hover:text-white transition-all';
                layerFront.classList.remove('hidden');
                layerBack.classList.add('hidden');
                render3DGarment();
            });

            btnBack.addEventListener('click', () => {
                studioState.currentView = 'back';
                btnBack.className = 'px-5 py-2 text-xs font-extrabold rounded-xl bg-amberBrand-500 text-black transition-all shadow-md shadow-amber-500/20';
                btnFront.className = 'px-5 py-2 text-xs font-semibold rounded-xl text-zinc-400 hover:text-white transition-all';
                layerBack.classList.remove('hidden');
                layerFront.classList.add('hidden');
                render3DGarment();
            });

            // Custom color picker
            const colorPicker = document.getElementById('custom-color-input');
            colorPicker.addEventListener('input', (e) => {
                const hex = e.target.value;
                studioState.activeColor = hex;
                document.getElementById('custom-color-code').textContent = hex.toUpperCase();
                renderColorSwatches();
                render3DGarment();
                recalculateSummary();
                updateFavoriteButtonUI();
            });

            // Add Text Submit
            document.getElementById('btn-submit-text').addEventListener('click', () => {
                const text = document.getElementById('input-text-content').value;
                const font = document.getElementById('select-font-family').value;
                const color = document.getElementById('input-text-color').value;
                const size = document.getElementById('input-text-size').value;
                addTextElement(text, font, color, size);
                document.getElementById('input-text-content').value = '';
            });

            // Text font size slider
            document.getElementById('input-text-size').addEventListener('input', (e) => {
                document.getElementById('text-size-display').textContent = `${e.target.value}px`;
            });

            // Text color picker
            document.getElementById('input-text-color').addEventListener('input', (e) => {
                document.getElementById('text-color-hex').textContent = e.target.value.toUpperCase();
            });

            // Upload custom graphic
            document.getElementById('input-file-upload').addEventListener('change', (e) => {
                const file = e.target.files[0];
                if (file) {
                    const reader = new FileReader();
                    reader.onload = (event) => {
                        addImageElement(event.target.result);
                    };
                    reader.readAsDataURL(file);
                }
            });

            // Element Action Bar: Color Picker
            document.getElementById('element-color-picker').addEventListener('input', (e) => {
                if (studioState.selectedElement) {
                    applyColorToElement(studioState.selectedElement, e.target.value);
                }
            });

            // Element Action Bar: Quick Color Buttons
            document.querySelectorAll('#element-quick-colors button[data-qc]').forEach(btn => {
                btn.addEventListener('click', () => {
                    const color = btn.getAttribute('data-qc');
                    if (studioState.selectedElement) {
                        applyColorToElement(studioState.selectedElement, color);
                        document.getElementById('element-color-picker').value = color;
                    }
                });
            });

            // Element Action Bar: Size Slider
            document.getElementById('element-size-slider').addEventListener('input', (e) => {
                const size = parseInt(e.target.value);
                document.getElementById('element-size-label').textContent = size;
                if (studioState.selectedElement) {
                    applySizeToElement(studioState.selectedElement, size);
                }
            });

            // Patterns Selector
            const patternNames = {
                'none': 'Düz Kumaş',
                'stripes': 'Çizgili Stil',
                'camo': 'Kamuflaj (Camo)',
                'dots': 'Puantiyeli',
                'plaid': 'Ekose Kareli',
                'houndstooth': 'Kazayağı'
            };

            document.querySelectorAll('.pattern-btn').forEach(btn => {
                btn.addEventListener('click', () => {
                    document.querySelectorAll('.pattern-btn').forEach(b => {
                        b.className = 'pattern-btn p-3 rounded-xl border border-studio-border bg-studio-850 text-left hover:border-zinc-500 transition-all';
                    });
                    btn.className = 'pattern-btn active p-3 rounded-xl border border-amberBrand-500 bg-amberBrand-500/10 text-left transition-all';
                    const pat = btn.getAttribute('data-pattern');
                    studioState.activePattern = pat;
                    const nameLabel = document.getElementById('pattern-active-name');
                    if (nameLabel) nameLabel.textContent = patternNames[pat] || pat;
                    render3DGarment();
                    updateFavoriteButtonUI();
                });
            });

            // Pattern Color Presets
            document.querySelectorAll('#pattern-color-presets button[data-pcolor]').forEach(btn => {
                btn.addEventListener('click', () => {
                    document.querySelectorAll('#pattern-color-presets button[data-pcolor]').forEach(b => {
                        b.className = 'w-7 h-7 rounded-lg border border-studio-border hover:scale-110 transition-transform';
                    });
                    btn.className = 'w-7 h-7 rounded-lg border-2 border-amberBrand-500 hover:scale-110 transition-transform shadow';
                    const color = btn.getAttribute('data-pcolor');
                    studioState.patternColor = color;
                    const customPicker = document.getElementById('pattern-custom-color');
                    if (customPicker) customPicker.value = color;
                    render3DGarment();
                });
            });

            const customPatternPicker = document.getElementById('pattern-custom-color');
            if (customPatternPicker) {
                customPatternPicker.addEventListener('input', (e) => {
                    studioState.patternColor = e.target.value;
                    render3DGarment();
                });
            }

            document.querySelectorAll('.pattern-scale-btn').forEach(btn => {
                btn.addEventListener('click', () => {
                    document.querySelectorAll('.pattern-scale-btn').forEach(b => {
                        b.className = 'pattern-scale-btn py-1.5 px-2 rounded-lg border border-studio-border bg-studio-850 text-xs font-semibold hover:border-zinc-500 transition-all text-zinc-300';
                    });
                    btn.className = 'pattern-scale-btn active py-1.5 px-2 rounded-lg border border-amberBrand-500 bg-amberBrand-500/10 text-xs font-bold text-white transition-all';
                    studioState.patternScale = parseFloat(btn.getAttribute('data-scale'));
                    const scaleLabel = document.getElementById('pattern-scale-label');
                    if (scaleLabel) scaleLabel.textContent = btn.textContent;
                    render3DGarment();
                });
            });

            const patternOpacitySlider = document.getElementById('pattern-opacity-slider');
            if (patternOpacitySlider) {
                patternOpacitySlider.addEventListener('input', (e) => {
                    const val = parseInt(e.target.value);
                    studioState.patternOpacity = val / 100;
                    const opacityLabel = document.getElementById('pattern-opacity-label');
                    if (opacityLabel) opacityLabel.textContent = `${val}%`;
                    render3DGarment();
                });
            }

            // Delete selected element
            document.getElementById('btn-delete-active').addEventListener('click', () => {
                if (studioState.selectedElement) {
                    studioState.selectedElement.remove();
                    selectElement(null);
                    studioState.elementsCount = Math.max(0, studioState.elementsCount - 1);
                    recalculateSummary();
                    updateFavoriteButtonUI();
                    showStudioToast('Öğe silindi');
                }
            });

            // Deselect element on background click
            viewportStage.addEventListener('click', (e) => {
                if (!e.target.closest('.design-element') && !e.target.closest('#element-action-bar')) {
                    selectElement(null);
                }
            });

            // Size selection pills
            document.querySelectorAll('.size-pill').forEach(pill => {
                pill.addEventListener('click', () => {
                    document.querySelectorAll('.size-pill').forEach(p => {
                        p.className = 'size-pill py-2.5 text-xs font-bold rounded-xl border border-studio-border bg-studio-850 text-zinc-300 hover:border-zinc-500 transition-all';
                    });
                    pill.className = 'size-pill active py-2.5 text-xs font-bold rounded-xl border border-amberBrand-500 bg-amberBrand-500 text-black transition-all shadow-md shadow-amber-500/20';
                    studioState.activeSize = pill.getAttribute('data-size');
                    updateFavoriteButtonUI();
                });
            });

            // Technique selection
            document.querySelectorAll('.technique-btn').forEach(btn => {
                btn.addEventListener('click', () => {
                    document.querySelectorAll('.technique-btn').forEach(b => {
                        b.className = 'technique-btn p-3 rounded-xl border border-studio-border bg-studio-850 text-left hover:border-zinc-500 transition-all';
                    });
                    btn.className = 'technique-btn active p-3 rounded-xl border border-amberBrand-500 bg-amberBrand-500/10 text-left transition-all';

                    studioState.techniquePrice = parseInt(btn.getAttribute('data-price'));
                    studioState.techniqueName = btn.querySelector('.font-bold').textContent;
                    recalculateSummary();
                });
            });

            // Reset Design button
            document.getElementById('btn-reset-design').addEventListener('click', () => {
                layerFront.innerHTML = '';
                layerBack.innerHTML = '';
                studioState.elementsCount = 0;
                selectElement(null);
                recalculateSummary();
                updateFavoriteButtonUI();
                showStudioToast('Tasarım sıfırlandı');
            });

            // Size Chart Modal
            document.getElementById('btn-size-chart').addEventListener('click', () => {
                document.getElementById('modal-size-chart-window').classList.remove('hidden');
            });

            // Checkout CTA button
            document.getElementById('btn-checkout-cta').addEventListener('click', () => {
                const currentItem = CATALOG_ITEMS.find(i => i.id === studioState.activeCardId) || CATALOG_ITEMS[0];
                document.getElementById('modal-item-title').textContent = currentItem.name;
                document.getElementById('modal-item-size').textContent = studioState.activeSize;
                document.getElementById('modal-item-color').textContent = studioState.activeColor.toUpperCase();
                document.getElementById('modal-color-preview').style.backgroundColor = studioState.activeColor;
                document.getElementById('modal-item-total').textContent = document.getElementById('summary-total-price').textContent;

                document.getElementById('modal-checkout-window').classList.remove('hidden');
            });

            // Dismiss Modals
            document.querySelectorAll('.modal-dismiss').forEach(btn => {
                btn.addEventListener('click', () => {
                    document.querySelectorAll('.fixed').forEach(m => {
                        if (!m.id.includes('toast')) m.classList.add('hidden');
                    });
                });
            });

            // Order form submission
            document.getElementById('form-order').addEventListener('submit', (e) => {
                e.preventDefault();
                document.getElementById('modal-checkout-window').classList.add('hidden');
                showStudioToast('Siparişiniz başarıyla alındı! Atölyede hazırlanıyor.');
            });

            // Download Design Mockup button
            document.getElementById('btn-save-design').addEventListener('click', () => {
                showStudioToast('Tasarım yüksek çözünürlükte kaydediliyor...');
            });
        }

        // --- Notification Toast ---
        function showStudioToast(msg) {
            const toast = document.getElementById('studio-toast');
            document.getElementById('toast-text-status').textContent = msg;
            toast.classList.remove('translate-y-24', 'opacity-0');

            setTimeout(() => {
                toast.classList.add('translate-y-24', 'opacity-0');
            }, 3200);
        }
    </script>
</body>
</html>
