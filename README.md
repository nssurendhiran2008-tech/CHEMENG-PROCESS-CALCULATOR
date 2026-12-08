# CHEMENG-PROCESS-CALCULATOR
Interactive Chemical Engineering Process Calculator for Reynolds number, Heat Exchanger LMTD, Ideal Gas, Antoine Vapor Pressure, and Mass Balance.

CODE:-
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ChemEng Process Pro | Process Engineering Calculator</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Inter & JetBrains Mono -->
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&family=JetBrains+Mono:wght@400;500;600&display=swap" rel="stylesheet">
    <!-- Lucide Icons -->
    <script src="https://unpkg.com/lucide@latest"></script>
    <style>
        /* Custom Animations & Visual Effects */
        @keyframes flowStream {
            0% { stroke-dashoffset: 40; }
            100% { stroke-dashoffset: 0; }
        }
        @keyframes pulseGlow {
            0%, 100% { opacity: 0.65; transform: scale(1); }
            50% { opacity: 1; transform: scale(1.03); }
        }
        .animate-flow {
            stroke-dasharray: 8 6;
            animation: flowStream var(--flow-speed, 1s) linear infinite;
        }
        .animate-flow-reverse {
            stroke-dasharray: 8 6;
            animation: flowStream var(--flow-speed, 1s) linear infinite reverse;
        }
        .paused-anim {
            animation-play-state: paused !important;
        }
        .glass-panel {
            backdrop-filter: blur(12px);
            -webkit-backdrop-filter: blur(12px);
        }
        .module-transition {
            animation: fadeSlideIn 0.35s cubic-bezier(0.16, 1, 0.3, 1);
        }
        @keyframes fadeSlideIn {
            from { opacity: 0; transform: translateY(8px); }
            to { opacity: 1; transform: translateY(0); }
        }
        /* Dynamic Theme Variables */
        :root {
            --accent-50: #f0f9ff;
            --accent-100: #e0f2fe;
            --accent-400: #38bdf8;
            --accent-500: #0ea5e9;
            --accent-600: #0284c7;
            --accent-700: #0369a1;
        }
        .theme-emerald {
            --accent-50: #ecfdf5;
            --accent-100: #d1fae5;
            --accent-400: #34d399;
            --accent-500: #10b981;
            --accent-600: #059669;
            --accent-700: #047857;
        }
        .theme-amber {
            --accent-50: #fffbeb;
            --accent-100: #fef3c7;
            --accent-400: #fbbf24;
            --accent-500: #f59e0b;
            --accent-600: #d97706;
            --accent-700: #b45309;
        }
        .theme-violet {
            --accent-50: #f5f3ff;
            --accent-100: #ede9fe;
            --accent-400: #a78bfa;
            --accent-500: #8b5cf6;
            --accent-600: #7c3aed;
            --accent-700: #6d28d9;
        }
        .bg-accent-500 { background-color: var(--accent-500); }
        .bg-accent-50 { background-color: var(--accent-50); }
        .text-accent-400 { color: var(--accent-400); }
        .text-accent-700 { color: var(--accent-700); }
        .border-accent-200 { border-color: var(--accent-100); }
        .border-accent-500 { border-color: var(--accent-500); }
    </style>
    <script>
        tailwind.config = {
            darkMode: 'class',
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                        mono: ['JetBrains Mono', 'monospace'],
                    },
                    colors: {
                        brand: {
                            50: 'var(--accent-50)',
                            100: 'var(--accent-100)',
                            400: 'var(--accent-400)',
                            500: 'var(--accent-500)',
                            600: 'var(--accent-600)',
                            700: 'var(--accent-700)',
                            900: '#0c4a6e',
                        }
                    }
                }
            }
        }
    </script>
</head>
<body class="bg-slate-50 dark:bg-slate-950 text-slate-800 dark:text-slate-100 font-sans antialiased min-h-screen flex flex-col transition-colors duration-300">

    <!-- Top Navigation Bar -->
    <header class="bg-slate-900/95 glass-panel text-white shadow-lg sticky top-0 z-30 border-b border-slate-800">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-16 flex items-center justify-between">
            <div class="flex items-center space-x-3">
                <div class="bg-brand-500 p-2 rounded-xl text-white shadow-lg shadow-brand-500/30 transition-all duration-300">
                    <i data-lucide="flask-conical" class="w-6 h-6"></i>
                </div>
                <div>
                    <h1 class="font-bold text-lg tracking-tight leading-none">ChemEng <span class="text-brand-400 transition-colors">Process Pro</span></h1>
                    <p class="text-xs text-slate-400 mt-0.5">Interactive Simulation & Unit Operations Suite</p>
                </div>
            </div>
            
            <!-- Quick Tools & Customization Trigger -->
            <div class="flex items-center space-x-2 sm:space-x-3">
                <button onclick="toggleUnitModal()" class="flex items-center space-x-1.5 bg-slate-800 hover:bg-slate-700 text-slate-200 px-3 py-2 rounded-lg text-sm font-medium transition border border-slate-700">
                    <i data-lucide="arrow-left-right" class="w-4 h-4 text-brand-400"></i>
                    <span class="hidden sm:inline">Units</span>
                </button>
                <button onclick="toggleCustomDrawer()" class="flex items-center space-x-1.5 bg-brand-500/20 hover:bg-brand-500/30 text-brand-400 px-3 py-2 rounded-lg text-sm font-medium transition border border-brand-500/40">
                    <i data-lucide="sliders-horizontal" class="w-4 h-4"></i>
                    <span class="hidden sm:inline">Customize</span>
                </button>
                <button onclick="resetAllDefaults()" class="p-2 text-slate-400 hover:text-white rounded-lg hover:bg-slate-800 transition" title="Reset All to STP">
                    <i data-lucide="rotate-ccw" class="w-5 h-5"></i>
                </button>
            </div>
        </div>
    </header>

    <!-- Main Layout -->
    <div class="flex-1 max-w-7xl w-full mx-auto px-4 sm:px-6 lg:px-8 py-6 flex flex-col md:flex-row gap-6">
        
        <!-- Sidebar Navigation (Module Selector) -->
        <aside class="w-full md:w-64 flex-shrink-0">
            <div class="bg-white dark:bg-slate-900 rounded-xl shadow-sm border border-slate-200 dark:border-slate-800 overflow-hidden sticky top-22 transition-colors">
                <div class="p-3 bg-slate-100 dark:bg-slate-800/70 border-b border-slate-200 dark:border-slate-800 flex items-center justify-between">
                    <h2 class="text-xs font-semibold uppercase tracking-wider text-slate-500 dark:text-slate-400">Process Modules</h2>
                    <span class="w-2 h-2 rounded-full bg-emerald-400 animate-pulse" title="Live Solver Active"></span>
                </div>
                <nav class="flex md:flex-col overflow-x-auto md:overflow-x-visible p-2 gap-1.5" id="module-nav">
                    <button onclick="switchModule('reynolds')" data-module="reynolds" class="nav-btn active flex items-center space-x-3 px-3 py-2.5 rounded-lg text-sm font-medium text-left whitespace-nowrap transition bg-brand-50 dark:bg-brand-500/15 text-brand-700 dark:text-brand-400 border border-brand-200 dark:border-brand-500/30">
                        <i data-lucide="waves" class="w-4 h-4 flex-shrink-0"></i>
                        <span>Fluid Flow & Reynolds</span>
                    </button>
                    <button onclick="switchModule('lmtd')" data-module="lmtd" class="nav-btn flex items-center space-x-3 px-3 py-2.5 rounded-lg text-sm font-medium text-left whitespace-nowrap transition text-slate-600 dark:text-slate-400 hover:bg-slate-50 dark:hover:bg-slate-800">
                        <i data-lucide="flame" class="w-4 h-4 flex-shrink-0"></i>
                        <span>Heat Exchanger (LMTD)</span>
                    </button>
                    <button onclick="switchModule('idealgas')" data-module="idealgas" class="nav-btn flex items-center space-x-3 px-3 py-2.5 rounded-lg text-sm font-medium text-left whitespace-nowrap transition text-slate-600 dark:text-slate-400 hover:bg-slate-50 dark:hover:bg-slate-800">
                        <i data-lucide="wind" class="w-4 h-4 flex-shrink-0"></i>
                        <span>Ideal Gas & EOS</span>
                    </button>
                    <button onclick="switchModule('antoine')" data-module="antoine" class="nav-btn flex items-center space-x-3 px-3 py-2.5 rounded-lg text-sm font-medium text-left whitespace-nowrap transition text-slate-600 dark:text-slate-400 hover:bg-slate-50 dark:hover:bg-slate-800">
                        <i data-lucide="thermometer" class="w-4 h-4 flex-shrink-0"></i>
                        <span>Antoine Vapor Pressure</span>
                    </button>
                    <button onclick="switchModule('massbalance')" data-module="massbalance" class="nav-btn flex items-center space-x-3 px-3 py-2.5 rounded-lg text-sm font-medium text-left whitespace-nowrap transition text-slate-600 dark:text-slate-400 hover:bg-slate-50 dark:hover:bg-slate-800">
                        <i data-lucide="git-merge" class="w-4 h-4 flex-shrink-0"></i>
                        <span>Mixer Mass Balance</span>
                    </button>
                </nav>
            </div>

            <!-- Quick Reference Card (Desktop) -->
            <div class="hidden md:block mt-6 bg-slate-900 text-slate-300 rounded-xl p-4 shadow-md border border-slate-800 text-xs space-y-2.5">
                <div class="flex items-center space-x-2 text-white font-semibold border-b border-slate-800 pb-2">
                    <i data-lucide="book-open" class="w-4 h-4 text-brand-400"></i>
                    <span>Universal Constants</span>
                </div>
                <div class="flex justify-between font-mono">
                    <span class="text-slate-400">Gas Const (R):</span>
                    <span>8.314 J/mol·K</span>
                </div>
                <div class="flex justify-between font-mono">
                    <span class="text-slate-400">R (Litre·atm):</span>
                    <span>0.08206 L·atm/mol·K</span>
                </div>
                <div class="flex justify-between font-mono">
                    <span class="text-slate-400">Std Gravity (g):</span>
                    <span>9.80665 m/s²</span>
                </div>
                <div class="flex justify-between font-mono">
                    <span class="text-slate-400">Precision:</span>
                    <span id="sidebar-prec-badge" class="text-brand-400">2 Decimals</span>
                </div>
            </div>
        </aside>

        <!-- Main Workspace Content -->
        <main class="flex-1 min-w-0">
            
            <!-- ========================================== -->
            <!-- MODULE 1: FLUID FLOW & REYNOLDS NUMBER     -->
            <!-- ========================================== -->
            <section id="mod-reynolds" class="module-section module-transition space-y-6">
                <div class="bg-white dark:bg-slate-900 rounded-xl shadow-sm border border-slate-200 dark:border-slate-800 p-6 transition-colors">
                    <div class="flex flex-col sm:flex-row sm:items-center justify-between border-b border-slate-100 dark:border-slate-800 pb-4 mb-6 gap-2">
                        <div>
                            <h2 class="text-xl font-bold text-slate-900 dark:text-white">Pipe Flow, Reynolds Number & Pressure Drop</h2>
                            <p class="text-sm text-slate-500 dark:text-slate-400">Determine flow regime, friction factor, and Darcy-Weisbach head loss.</p>
                        </div>
                        <span class="inline-flex items-center px-2.5 py-1 rounded-md text-xs font-mono font-medium bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-slate-300 border border-slate-200 dark:border-slate-700 self-start">
                            Re = (ρ · v · D) / μ
                        </span>
                    </div>

                    <!-- Fluid & Pipe Material Presets -->
                    <div class="grid grid-cols-1 md:grid-cols-2 gap-4 mb-6">
                        <div>
                            <label class="block text-xs font-semibold uppercase tracking-wider text-slate-500 dark:text-slate-400 mb-2">Fluid Presets (20°C)</label>
                            <div class="flex flex-wrap gap-1.5">
                                <button onclick="setFluidPreset(998.2, 0.001002, 'Water')" class="px-2.5 py-1.5 text-xs font-medium rounded-lg bg-blue-50 dark:bg-blue-950/50 text-blue-700 dark:text-blue-300 border border-blue-200 dark:border-blue-800 hover:bg-blue-100 transition">Water</button>
                                <button onclick="setFluidPreset(1.204, 0.0000181, 'Air')" class="px-2.5 py-1.5 text-xs font-medium rounded-lg bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-slate-300 border border-slate-200 dark:border-slate-700 hover:bg-slate-200 transition">Air (1 atm)</button>
                                <button onclick="setFluidPreset(870, 0.03, 'Crude Oil')" class="px-2.5 py-1.5 text-xs font-medium rounded-lg bg-amber-50 dark:bg-amber-950/50 text-amber-800 dark:text-amber-300 border border-amber-200 dark:border-amber-800 hover:bg-amber-100 transition">Crude Oil</button>
                                <button onclick="setFluidPreset(789, 0.0012, 'Ethanol')" class="px-2.5 py-1.5 text-xs font-medium rounded-lg bg-emerald-50 dark:bg-emerald-950/50 text-emerald-700 dark:text-emerald-300 border border-emerald-200 dark:border-emerald-800 hover:bg-emerald-100 transition">Ethanol</button>
                            </div>
                        </div>
                        <div>
                            <label class="block text-xs font-semibold uppercase tracking-wider text-slate-500 dark:text-slate-400 mb-2">Pipe Material Roughness (ε)</label>
                            <div class="flex flex-wrap gap-1.5">
                                <button onclick="setPipeRoughness(0.000045, 'Commercial Steel')" class="px-2.5 py-1.5 text-xs font-medium rounded-lg bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-slate-300 border border-slate-200 dark:border-slate-700 hover:bg-slate-200 transition">Steel (0.045mm)</button>
                                <button onclick="setPipeRoughness(0.0000015, 'Drawn Copper/PVC')" class="px-2.5 py-1.5 text-xs font-medium rounded-lg bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-slate-300 border border-slate-200 dark:border-slate-700 hover:bg-slate-200 transition">PVC/Copper (0.0015mm)</button>
                                <button onclick="setPipeRoughness(0.00026, 'Cast Iron')" class="px-2.5 py-1.5 text-xs font-medium rounded-lg bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-slate-300 border border-slate-200 dark:border-slate-700 hover:bg-slate-200 transition">Cast Iron (0.26mm)</button>
                            </div>
                        </div>
                    </div>

                    <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">
                        <!-- Inputs -->
                        <div class="lg:col-span-7 space-y-4">
                            <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                                <div>
                                    <label class="block text-sm font-medium text-slate-700 dark:text-slate-300 mb-1">Fluid Density (ρ)</label>
                                    <div class="relative rounded-lg shadow-sm">
                                        <input type="number" id="re-density" value="998.2" step="any" oninput="calcReynolds()" class="w-full rounded-lg border-slate-300 dark:border-slate-700 dark:bg-slate-800 border p-2.5 pr-16 font-mono text-sm focus:ring-2 focus:ring-brand-500 outline-none">
                                        <span class="absolute inset-y-0 right-3 flex items-center text-xs text-slate-400 font-mono">kg/m³</span>
                                    </div>
                                </div>
                                <div>
                                    <label class="block text-sm font-medium text-slate-700 dark:text-slate-300 mb-1">Dynamic Viscosity (μ)</label>
                                    <div class="relative rounded-lg shadow-sm">
                                        <input type="number" id="re-viscosity" value="0.001002" step="any" oninput="calcReynolds()" class="w-full rounded-lg border-slate-300 dark:border-slate-700 dark:bg-slate-800 border p-2.5 pr-16 font-mono text-sm focus:ring-2 focus:ring-brand-500 outline-none">
                                        <span class="absolute inset-y-0 right-3 flex items-center text-xs text-slate-400 font-mono">Pa·s</span>
                                    </div>
                                </div>
                                <div>
                                    <label class="block text-sm font-medium text-slate-700 dark:text-slate-300 mb-1">Pipe Inner Diameter (D)</label>
                                    <div class="relative rounded-lg shadow-sm">
                                        <input type="number" id="re-diameter" value="0.05" step="any" oninput="calcReynolds()" class="w-full rounded-lg border-slate-300 dark:border-slate-700 dark:bg-slate-800 border p-2.5 pr-12 font-mono text-sm focus:ring-2 focus:ring-brand-500 outline-none">
                                        <span class="absolute inset-y-0 right-3 flex items-center text-xs text-slate-400 font-mono">m</span>
                                    </div>
                                </div>
                                <div>
                                    <div class="flex justify-between items-center mb-1">
                                        <label class="block text-sm font-medium text-slate-700 dark:text-slate-300">Flow Velocity (v)</label>
                                        <span class="text-xs font-mono text-brand-500" id="vel-slider-val">1.5 m/s</span>
                                    </div>
                                    <div class="relative rounded-lg shadow-sm">
                                        <input type="number" id="re-velocity" value="1.5" step="any" oninput="syncVelSlider(this.value)" class="w-full rounded-lg border-slate-300 dark:border-slate-700 dark:bg-slate-800 border p-2.5 pr-12 font-mono text-sm focus:ring-2 focus:ring-brand-500 outline-none">
                                        <span class="absolute inset-y-0 right-3 flex items-center text-xs text-slate-400 font-mono">m/s</span>
                                    </div>
                                    <input type="range" id="re-vel-slider" min="0.05" max="10" step="0.05" value="1.5" oninput="syncVelInput(this.value)" class="w-full h-1.5 bg-slate-200 dark:bg-slate-700 rounded-lg appearance-none cursor-pointer mt-2 accent-brand-500">
                                </div>
                                <div>
                                    <label class="block text-sm font-medium text-slate-700 dark:text-slate-300 mb-1">Pipe Length (L)</label>
                                    <div class="relative rounded-lg shadow-sm">
                                        <input type="number" id="re-length" value="100" step="any" oninput="calcReynolds()" class="w-full rounded-lg border-slate-300 dark:border-slate-700 dark:bg-slate-800 border p-2.5 pr-12 font-mono text-sm focus:ring-2 focus:ring-brand-500 outline-none">
                                        <span class="absolute inset-y-0 right-3 flex items-center text-xs text-slate-400 font-mono">m</span>
                                    </div>
                                </div>
                
