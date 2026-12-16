<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <meta name="apple-mobile-web-app-capable" content="yes">
    <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
    <meta name="apple-mobile-web-app-title" content="MicroFacture">
    <meta name="mobile-web-app-capable" content="yes">
    <meta name="theme-color" content="#0f172a">
    <title>MicroFacture — Gestion & Facturation Micro-Entreprise</title>
    <!-- Chargement de Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Police Inter -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&display=swap" rel="stylesheet">
    <!-- Icônes Lucide -->
    <script src="https://unpkg.com/lucide@latest"></script>
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                    },
                    colors: {
                        brand: {
                            50: '#eef2ff',
                            100: '#e0e7ff',
                            500: '#6366f1',
                            600: '#4f46e5',
                            700: '#4338ca',
                            900: '#312e81',
                        }
                    }
                }
            }
        }
    </script>
    <style>
        /* Styles spécifiques pour l'impression d'une facture */
        @media print {
            body * {
                visibility: hidden;
            }
            #print-area, #print-area * {
                visibility: visible;
            }
            #print-area {
                position: fixed;
                left: 0;
                top: 0;
                width: 100%;
                margin: 0;
                padding: 20px;
                background: white !important;
                box-shadow: none !important;
                border: none !important;
            }
            .no-print {
                display: none !important;
            }
        }

        /* Barre de défilement personnalisée subtile */
        ::-webkit-scrollbar {
            width: 6px;
            height: 6px;
        }
        ::-webkit-scrollbar-track {
            background: #f1f5f9;
        }
        ::-webkit-scrollbar-thumb {
            background: #cbd5e1;
            border-radius: 9999px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: #94a3b8;
        }
    </style>
</head>
<body class="bg-slate-50 text-slate-800 font-sans antialiased selection:bg-brand-100 selection:text-brand-900">

    <!-- Conteneur principal de l'application -->
    <div class="min-h-screen flex flex-col md:flex-row">

        <!-- Barre latérale de navigation (Desktop) & En-tête mobile -->
        <aside class="w-full md:w-64 bg-slate-900 text-white flex-shrink-0 flex flex-col justify-between no-print">
            <div>
                <!-- Logo et Titre -->
                <div class="p-5 flex items-center justify-between border-b border-slate-800">
                    <div class="flex items-center space-x-3">
                        <div class="w-9 h-9 rounded-xl bg-brand-600 flex items-center justify-center shadow-lg shadow-brand-600/30">
                            <i data-lucide="file-spreadsheet" class="w-5 h-5 text-white"></i>
                        </div>
                        <div>
                            <h1 class="font-bold text-lg tracking-tight leading-none">MicroFacture</h1>
                            <span class="text-xs text-slate-400">Auto-Entrepreneur</span>
                        </div>
                    </div>
                    <!-- Bouton menu mobile -->
                    <button id="mobile-menu-btn" class="md:hidden p-2 rounded-lg text-slate-400 hover:text-white hover:bg-slate-800">
                        <i data-lucide="menu" class="w-6 h-6"></i>
                    </button>
                </div>

                <!-- Indicateur de synchronisation cloud & Installation Mobile -->
                <div class="px-5 py-2.5 bg-slate-800/40 border-b border-slate-800/80 flex items-center justify-between text-xs">
                    <span id="sync-status" class="flex items-center space-x-2 text-slate-400">
                        <span class="w-2 h-2 rounded-full bg-amber-400 animate-pulse"></span>
                        <span>Connexion au cloud...</span>
                    </span>
                    <button onclick="openInstallModal()" class="text-brand-400 hover:text-brand-300 font-semibold flex items-center gap-1">
                        <i data-lucide="smartphone" class="w-3.5 h-3.5"></i>
                        <span>App Mobile</span>
                    </button>
                </div>

                <!-- Liens de navigation -->
                <nav id="sidebar-nav" class="hidden md:flex flex-col p-4 space-y-1.5">
                    <button onclick="switchTab('dashboard')" data-tab="dashboard" class="nav-btn active flex items-center space-x-3 px-3.5 py-2.5 rounded-xl text-sm font-medium transition-all bg-brand-600 text-white shadow-sm">
                        <i data-lucide="layout-dashboard" class="w-4 h-4"></i>
                        <span>Tableau de bord</span>
                    </button>
                    <button onclick="switchTab('invoices')" data-tab="invoices" class="nav-btn flex items-center space-x-3 px-3.5 py-2.5 rounded-xl text-sm font-medium text-slate-300 hover:bg-slate-800 hover:text-white transition-all">
                        <i data-lucide="file-text" class="w-4 h-4"></i>
                        <span>Factures & Devis</span>
                    </button>
                    <button onclick="switchTab('clients')" data-tab="clients" class="nav-btn flex items-center space-x-3 px-3.5 py-2.5 rounded-xl text-sm font-medium text-slate-300 hover:bg-slate-800 hover:text-white transition-all">
                        <i data-lucide="users" class="w-4 h-4"></i>
                        <span>Clients</span>
                    </button>
                    <button onclick="switchTab('settings')" data-tab="settings" class="nav-btn flex items-center space-x-3 px-3.5 py-2.5 rounded-xl text-sm font-medium text-slate-300 hover:bg-slate-800 hover:text-white transition-all">
                        <i data-lucide="settings" class="w-4 h-4"></i>
                        <span>Mon Entreprise</span>
                    </button>
                </nav>
            </div>

            <!-- Indicateur de plafond micro-entreprise (Desktop) -->
            <div class="hidden md:block p-4 m-4 rounded-2xl bg-slate-800/70 border border-slate-700/60">
                <div class="flex items-center justify-between text-xs mb-1.5">
                    <span class="text-slate-400">Seuil Franchise TVA</span>
                    <span id="sidebar-tva-percent" class="font-semibold text-emerald-400">0%</span>
                </div>
                <div class="w-full bg-slate-700 rounded-full h-2 mb-2 overflow-hidden">
                    <div id="sidebar-tva-bar" class="bg-emerald-500 h-2 rounded-full transition-all duration-500" style="width: 0%"></div>
                </div>
                <p id="sidebar-tva-text" class="text-[11px] text-slate-400 leading-tight">0 € / 37 500 € (Services)</p>
            </div>
        </aside>

        <!-- Zone de contenu principale -->
        <main class="flex-1 flex flex-col min-w-0 overflow-x-hidden">
            
            <!-- Barre supérieure -->
            <header class="bg-white border-b border-slate-200 px-6 py-4 flex flex-col sm:flex-row sm:items-center sm:justify-between gap-4 no-print">
                <div>
                    <h2 id="page-title" class="text-xl font-bold text-slate-900">Tableau de bord</h2>
                    <p id="page-subtitle" class="text-sm text-slate-500">Aperçu de votre activité et suivi de vos encaissements</p>
                </div>
                <div class="flex items-center space-x-3">
                    <button onclick="openInvoiceModal('DEVIS')" class="px-4 py-2.5 rounded-xl border border-slate-300 bg-white text-slate-700 text-sm font-medium hover:bg-slate-50 transition-all flex items-center space-x-2 shadow-sm">
                        <i data-lucide="file-plus" class="w-4 h-4 text-slate-500"></i>
                        <span>Nouveau Devis</span>
                    </button>
                    <button onclick="openInvoiceModal('FACTURE')" class="px-4 py-2.5 rounded-xl bg-brand-600 text-white text-sm font-medium hover:bg-brand-700 transition-all flex items-center space-x-2 shadow-sm shadow-brand-600/20">
                        <i data-lucide="plus" class="w-4 h-4"></i>
                        <span>Nouvelle Facture</span>
                    </button>
                </div>
            </header>

            <!-- Zone des vues dynamiques -->
            <div class="p-6 flex-1 max-w-7xl w-full mx-auto space-y-6">

                <!-- VUE 1 : TABLEAU DE BORD -->
                <section id="view-dashboard" class="space-y-6">
                    <!-- Cartes de statistiques -->
                    <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4">
                        <div class="bg-white p-5 rounded-2xl border border-slate-200/80 shadow-sm">
                            <div class="flex items-center justify-between mb-3">
                                <span class="text-xs font-semibold uppercase tracking-wider text-slate-400">CA Encaissé (Année)</span>
                                <div class="w-9 h-9 rounded-xl bg-emerald-50 text-emerald-600 flex items-center justify-center">
                                    <i data-lucide="wallet" class="w-5 h-5"></i>
                                </div>
                            </div>
                            <div id="kpi-paid" class="text-2xl font-bold text-slate-900">0,00 €</div>
                            <p class="text-xs text-emerald-600 mt-1 flex items-center gap-1">
                                <i data-lucide="check-circle-2" class="w-3.5 h-3.5"></i>
                                <span>Base déclarative URSSAF</span>
                            </p>
                        </div>

                        <div class="bg-white p-5 rounded-2xl border border-slate-200/80 shadow-sm">
                            <div class="flex items-center justify-between mb-3">
                                <span class="text-xs font-semibold uppercase tracking-wider text-slate-400">En attente de paiement</span>
                                <div class="w-9 h-9 rounded-xl bg-amber-50 text-amber-600 flex items-center justify-center">
                                    <i data-lucide="clock" class="w-5 h-5"></i>
                                </div>
                            </div>
                            <div id="kpi-pending" class="text-2xl font-bold text-slate-900">0,00 €</div>
                            <p id="kpi-pending-count" class="text-xs text-slate-500 mt-1">0 facture envoyée</p>
                        </div>

                        <div class="bg-white p-5 rounded-2xl border border-slate-200/80 shadow-sm">
                            <div class="flex items-center justify-between mb-3">
                                <span class="text-xs font-semibold uppercase tracking-wider text-slate-400">Estimation Cotisations</span>
                                <div class="w-9 h-9 rounded-xl bg-brand-50 text-brand-600 flex items-center justify-center">
                                    <i data-lucide="landmark" class="w-5 h-5"></i>
                                </div>
                            </div>
                            <div id="kpi-urssaf" class="text-2xl font-bold text-slate-900">0,00 €</div>
                            <p id="kpi-urssaf-rate" class="text-xs text-slate-500 mt-1">Taux estimé : 24,6 % (BNC)</p>
                        </div>

                        <div class="bg-white p-5 rounded-2xl border border-slate-200/80 shadow-sm">
                            <div class="flex items-center justify-between mb-3">
                                <span class="text-xs font-semibold uppercase tracking-wider text-slate-400">Devis en cours</span>
                                <div class="w-9 h-9 rounded-xl bg-purple-50 text-purple-600 flex items-center justify-center">
                                    <i data-lucide="file-signature" class="w-5 h-5"></i>
                                </div>
                            </div>
                            <div id="kpi-quotes" class="text-2xl font-bold text-slate-900">0,00 €</div>
                            <p id="kpi-quotes-count" class="text-xs text-slate-500 mt-1">0 devis en attente</p>
                        </div>
                    </div>

                    <!-- Suivi des plafonds légaux Micro-Entreprise -->
                    <div class="bg-white p-6 rounded-2xl border border-slate-200/80 shadow-sm">
                        <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2 mb-4">
                            <div>
                                <h3 class="font-semibold text-slate-900">Suivi des plafonds légaux (Micro-Entreprise)</h3>
                                <p class="text-xs text-slate-500">Calculé automatiquement sur votre chiffre d'affaires encaissé cette année.</p>
                            </div>
                            <span id="activity-badge" class="inline-flex items-center px-3 py-1 rounded-full text-xs font-medium bg-brand-50 text-brand-700">
                                Prestations de services (BNC/BIC)
                            </span>
                        </div>
                        <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                            <!-- Barre Franchise en base de TVA -->
                            <div class="p-4 rounded-xl bg-slate-50 border border-slate-100">
                                <div class="flex justify-between text-sm font-medium mb-1">
                                    <span class="text-slate-700">Seuil de franchise en base de TVA</span>
                                    <span id="dash-tva-label" class="text-slate-900 font-semibold">0 € / 37 500 €</span>
                                </div>
                                <div class="w-full bg-slate-200 rounded-full h-2.5 my-2 overflow-hidden">
                                    <div id="dash-tva-bar" class="bg-emerald-500 h-2.5 rounded-full transition-all duration-500" style="width: 0%"></div>
                                </div>
                                <p class="text-xs text-slate-500">Tant que vous restez sous ce seuil, vous facturez en franchise de TVA (Art. 293 B du CGI).</p>
                            </div>
                            <!-- Barre Plafond CA Micro-Entreprise -->
                            <div class="p-4 rounded-xl bg-slate-50 border border-slate-100">
                                <div class="flex justify-between text-sm font-medium mb-1">
                                    <span class="text-slate-700">Plafond annuel Micro-Entreprise</span>
                                    <span id="dash-ca-label" class="text-slate-900 font-semibold">0 € / 77 700 €</span>
                                </div>
                                <div class="w-full bg-slate-200 rounded-full h-2.5 my-2 overflow-hidden">
                                    <div id="dash-ca-bar" class="bg-brand-600 h-2.5 rounded-full transition-all duration-500" style="width: 0%"></div>
                                </div>
                                <p class="text-xs text-slate-500">Plafond annuel de chiffre d'affaires pour conserver le régime micro-social.</p>
                            </div>
                        </div>
                    </div>

                    <!-- Dernières factures -->
                    <div class="bg-white rounded-2xl border border-slate-200/80 shadow-sm overflow-hidden">
                        <div class="px-6 py-4 border-b border-slate-100 flex items-center justify-between">
                            <h3 class="font-semibold text-slate-900">Derniers documents</h3>
                            <button onclick="switchTab('invoices')" class="text-sm font-medium text-brand-600 hover:text-brand-700">Voir tout →</button>
                        </div>
                        <div class="overflow-x-auto">
                            <table class="w-full text-left border-collapse">
                                <thead>
                                    <tr class="bg-slate-50/70 text-slate-500 text-xs uppercase tracking-wider border-b border-slate-100">
                                        <th class="py-3 px-6 font-medium">Numéro</th>
                                        <th class="py-3 px-6 font-medium">Client</th>
                                        <th class="py-3 px-6 font-medium">Date</th>
                                        <th class="py-3 px-6 font-medium">Montant</th>
                                        <th class="py-3 px-6 font-medium">Statut</th>
                                        <th class="py-3 px-6 font-medium text-right">Actions</th>
                                    </tr>
                                </thead>
                                <tbody id="dashboard-recent-list" class="divide-y divide-slate-100 text-sm">
                                    <!-- Rempli dynamiquement -->
                                </tbody>
                            </table>
                        </div>
                    </div>
                </section>

                <!-- VUE 2 : FACTURES & DEVIS -->
                <section id="view-invoices" class="hidden space-y-4">
                    <!-- Filtres et recherche -->
                    <div class="bg-white p-4 rounded-2xl border border-slate-200/80 shadow-sm flex flex-col sm:flex-row gap-3 justify-between items-center">
                        <div class="flex flex-wrap gap-2 w-full sm:w-auto">
                            <button onclick="filterInvoices('ALL')" data-filter="ALL" class="filter-btn active px-3.5 py-1.5 rounded-xl text-xs font-medium bg-slate-900 text-white transition-all">Tous</button>
                            <button onclick="filterInvoices('FACTURE')" data-filter="FACTURE" class="filter-btn px-3.5 py-1.5 rounded-xl text-xs font-medium bg-slate-100 text-slate-600 hover:bg-slate-200 transition-all">Factures</button>
                            <button onclick="filterInvoices('DEVIS')" data-filter="DEVIS" class="filter-btn px-3.5 py-1.5 rounded-xl text-xs font-medium bg-slate-100 text-slate-600 hover:bg-slate-200 transition-all">Devis</button>
                            <button onclick="filterInvoices('PAYEE')" data-filter="PAYEE" class="filter-btn px-3.5 py-1.5 rounded-xl text-xs font-medium bg-slate-100 text-slate-600 hover:bg-slate-200 transition-all">Payées</button>
                            <button onclick="filterInvoices('EN_ATTENTE')" data-filter="EN_ATTENTE" class="filter-btn px-3.5 py-1.5 rounded-xl text-xs font-medium bg-slate-100 text-slate-600 hover:bg-slate-200 transition-all">En attente</button>
                        </div>
                        <div class="relative w-full sm:w-64">
                            <i data-lucide="search" class="w-4 h-4 text-slate-400 absolute left-3.5 top-1/2 -translate-y-1/2"></i>
                            <input type="text" id="invoice-search" oninput="renderInvoicesList()" placeholder="Rechercher N° ou client..." class="w-full pl-9 pr-4 py-2 rounded-xl border border-slate-200 text-sm focus:outline-none focus:ring-2 focus:ring-brand-500">
                        </div>
                    </div>

                    <!-- Liste complète des factures -->
                    <div class="bg-white rounded-2xl border border-slate-200/80 shadow-sm overflow-hidden">
                        <div class="overflow-x-auto">
                            <table class="w-full text-left border-collapse">
                                <thead>
                                    <tr class="bg-slate-50/70 text-slate-500 text-xs uppercase tracking-wider border-b border-slate-100">
                                        <th class="py-3.5 px-6 font-medium">Type & N°</th>
                                        <th class="py-3.5 px-6 font-medium">Client</th>
                                        <th class="py-3.5 px-6 font-medium">Émission</th>
                                        <th class="py-3.5 px-6 font-medium">Échéance</th>
                                        <th class="py-3.5 px-6 font-medium">Total Net</th>
                                        <th class="py-3.5 px-6 font-medium">Statut</th>
                                        <th class="py-3.5 px-6 font-medium text-right">Actions</th>
                                    </tr>
                                </thead>
                                <tbody id="invoices-full-list" class="divide-y divide-slate-100 text-sm">
                                    <!-- Rempli dynamiquement -->
                                </tbody>
                            </table>
                        </div>
                    </div>
                </section>

                <!-- VUE 3 : CLIENTS -->
                <section id="view-clients" class="hidden space-y-4">
                    <div class="flex flex-col sm:flex-row justify-between items-start sm:items-center gap-4 bg-white p-4 rounded-2xl border border-slate-200/80 shadow-sm">
                        <div class="relative w-full sm:w-72">
                            <i data-lucide="search" class="w-4 h-4 text-slate-400 absolute left-3.5 top-1/2 -translate-y-1/2"></i>
                            <input type="text" id="client-search" oninput="renderClientsList()" placeholder="Rechercher un client..." class="w-full pl-9 pr-4 py-2 rounded-xl border border-slate-200 text-sm focus:outline-none focus:ring-2 focus:ring-brand-500">
                        </div>
                        <button onclick="openClientModal()" class="w-full sm:w-auto px-4 py-2.5 rounded-xl bg-slate-900 text-white text-sm font-medium hover:bg-slate-800 transition-all flex items-center justify-center space-x-2">
                            <i data-lucide="user-plus" class="w-4 h-4"></i>
                            <span>Ajouter un client</span>
                        </button>
                    </div>

                    <div id="clients-grid" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4">
                        <!-- Cartes clients remplies dynamiquement -->
                    </div>
                </section>

                <!-- VUE 4 : PARAMÈTRES MICRO-ENTREPRISE -->
                <section id="view-settings" class="hidden max-w-3xl">
                    <form id="settings-form" onsubmit="saveSettings(event)" class="bg-white p-6 rounded-2xl border border-slate-200/80 shadow-sm space-y-6">
                        <div>
                            <h3 class="text-lg font-bold text-slate-900">Identité de votre Micro-Entreprise</h3>
                            <p class="text-sm text-slate-500">Ces informations apparaîtront automatiquement en en-tête de vos factures et devis.</p>
                        </div>

                        <!-- Recherche rapide dans l'annuaire officiel pour pré-remplir son entreprise -->
                        <div class="p-4 rounded-xl bg-brand-50/70 border border-brand-200/80 space-y-2 relative">
                            <label class="flex items-center gap-1.5 text-xs font-bold text-brand-900">
                                <i data-lucide="building-2" class="w-4 h-4 text-brand-600"></i>
                                <span>Pré-remplir via l'Annuaire Officiel des Entreprises (INSEE / RNE)</span>
                            </label>
                            <div class="relative">
                                <input type="text" id="settings-rne-search" oninput="searchOfficialCompany(this.value, 'settings')" placeholder="Tapez votre nom, enseigne ou numéro SIRET..." class="w-full px-3.5 py-2 rounded-xl border border-brand-200 bg-white text-sm focus:ring-2 focus:ring-brand-500 focus:outline-none">
                                <div id="settings-rne-results" class="hidden absolute left-0 right-0 mt-1 bg-white border border-slate-200 rounded-xl shadow-xl z-30 max-h-60 overflow-y-auto divide-y divide-slate-100"></div>
                            </div>
                        </div>

                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                            <div>
                                <label class="block text-xs font-semibold text-slate-700 mb-1">Nom & Prénom / Nom commercial *</label>
                                <input type="text" id="set-name" required class="w-full px-3.5 py-2.5 rounded-xl border border-slate-200 text-sm focus:ring-2 focus:ring-brand-500 focus:outline-none">
                            </div>
                            <div>
                                <label class="block text-xs font-semibold text-slate-700 mb-1">Numéro SIRET (14 chiffres) *</label>
                                <input type="text" id="set-siret" required class="w-full px-3.5 py-2.5 rounded-xl border border-slate-200 text-sm focus:ring-2 focus:ring-brand-500 focus:outline-none">
                            </div>
                            <div class="sm:col-span-2">
                                <label class="block text-xs font-semibold text-slate-700 mb-1">Adresse professionnelle complète *</label>
                                <input type="text" id="set-address" required class="w-full px-3.5 py-2.5 rounded-xl border border-slate-200 text-sm focus:ring-2 focus:ring-brand-500 focus:outline-none">
                            </div>
                            <div>
                                <label class="block text-xs font-semibold text-slate-700 mb-1">Email de contact</label>
                                <input type="email" id="set-email" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-200 text-sm focus:ring-2 focus:ring-brand-500 focus:outline-none">
                            </div>
                            <div>
                                <label class="block text-xs font-semibold text-slate-700 mb-1">Téléphone</label>
                                <input type="text" id="set-phone" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-200 text-sm focus:ring-2 focus:ring-brand-500 focus:outline-none">
                            </div>
                        </div>

                        <hr class="border-slate-100">

                        <div>
                            <h4 class="text-sm font-bold text-slate-900 mb-3">Régime Fiscal & Coordonnées Bancaires</h4>
                            <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                                <div>
                                    <label class="block text-xs font-semibold text-slate-700 mb-1">Type d'activité principale</label>
                                    <select id="set-activity" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-200 text-sm focus:ring-2 focus:ring-brand-500 focus:outline-none bg-white">
                                        <option value="BNC">Prestations de services BNC (Plafond 77 700 € / TVA 37 500 €)</option>
                                        <option value="BIC_SERVICE">Prestations de services BIC (Plafond 77 700 € / TVA 37 500 €)</option>
                                        <option value="VENTE">Achat / Revente de marchandises (Plafond 188 700 € / TVA 85 000 €)</option>
                                    </select>
                                </div>
                                <div>
                                    <label class="block text-xs font-semibold text-slate-700 mb-1">Taux cotisations URSSAF estimé (%)</label>
                                    <input type="number" step="0.1" id="set-urssaf" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-200 text-sm focus:ring-2 focus:ring-brand-500 focus:outline-none">
                                </div>
                                <div class="sm:col-span-2">
                                    <label class="block text-xs font-semibold text-slate-700 mb-1">IBAN (pour le règlement par virement sur les factures)</label>
                                    <input type="text" id="set-iban" placeholder="FR76 ...." class="w-full px-3.5 py-2.5 rounded-xl border border-slate-200 text-sm focus:ring-2 focus:ring-brand-500 focus:outline-none">
                                </div>
                                <div class="sm:col-span-2 flex items-center space-x-3 pt-1">
                                    <input type="checkbox" id="set-tva-exempt" class="w-4 h-4 text-brand-600 rounded border-slate-300 focus:ring-brand-500">
                                    <label for="set-tva-exempt" class="text-sm text-slate-700">Bénéficiaire de la franchise en base de TVA (affiche « TVA non applicable, art. 293 B du CGI »)</label>
                                </div>
                            </div>
                        </div>

                        <div class="pt-2 flex justify-end">
                            <button type="submit" class="px-5 py-2.5 rounded-xl bg-brand-600 text-white text-sm font-medium hover:bg-brand-700 transition-all shadow-sm">
                                Enregistrer les paramètres
                            </button>
                        </div>
                    </form>
                </section>

            </div>
        </main>
    </div>

    <!-- ===================================================================== -->
    <!-- MODALE : CRÉATION / ÉDITION DE FACTURE OU DEVIS                       -->
    <!-- ===================================================================== -->
    <div id="invoice-modal" class="fixed inset-0 bg-slate-900/60 backdrop-blur-sm z-50 hidden items-center justify-center p-4 overflow-y-auto no-print">
        <div class="bg-white rounded-2xl max-w-4xl w-full shadow-2xl border border-slate-200 overflow-hidden my-8">
            <div class="px-6 py-4 bg-slate-50 border-b border-slate-200 flex items-center justify-between">
                <div class="flex items-center space-x-3">
                    <span id="modal-doc-badge" class="px-2.5 py-1 rounded-lg text-xs font-bold uppercase bg-brand-100 text-brand-700">FACTURE</span>
                    <h3 id="modal-doc-title" class="font-bold text-slate-900">Nouvelle Facture</h3>
                </div>
                <button onclick="closeInvoiceModal()" class="p-1.5 rounded-lg text-slate-400 hover:text-slate-600 hover:bg-slate-200/60">
                    <i data-lucide="x" class="w-5 h-5"></i>
                </button>
            </div>

            <form id="invoice-form" onsubmit="saveInvoice(event)" class="p-6 space-y-6 max-h-[82vh] overflow-y-auto">
                <input type="hidden" id="inv-id">
                <input type="hidden" id="inv-type">

                <!-- En-tête document -->
                <div class="grid grid-cols-1 sm:grid-cols-3 gap-4">
                    <div>
                        <label class="block text-xs font-semibold text-slate-700 mb-1">Numéro du document *</label>
                        <input type="text" id="inv-number" required class="w-full px-3.5 py-2 rounded-xl border border-slate-200 text-sm font-mono bg-slate-50 focus:bg-white focus:ring-2 focus:ring-brand-500 focus:outline-none">
                    </div>
                    <div>
                        <div class="flex items-center justify-between mb-1">
                            <label class="block text-xs font-semibold text-slate-700">Client *</label>
                            <button type="button" onclick="openClientModal()" class="text-[11px] font-semibold text-brand-600 hover:text-brand-700">+ Nouveau client</button>
                        </div>
                        <select id="inv-client" required class="w-full px-3.5 py-2 rounded-xl border border-slate-200 text-sm bg-white focus:ring-2 focus:ring-brand-500 focus:outline-none">
                            <!-- Options remplies dynamiquement -->
                        </select>
                    </div>
                    <div>
                        <label class="block text-xs font-semibold text-slate-700 mb-1">Statut</label>
                        <select id="inv-status" class="w-full px-3.5 py-2 rounded-xl border border-slate-200 text-sm bg-white focus:ring-2 focus:ring-brand-500 focus:outline-none">
                            <option value="EN_ATTENTE">En attente</option>
                            <option value="PAYEE">Payée / Acceptée</option>
                            <option value="BROUILLON">Brouillon</option>
                        </select>
                    </div>
                    <div>
                        <label class="block text-xs font-semibold text-slate-700 mb-1">Date d'émission *</label>
                        <input type="date" id="inv-date" required class="w-full px-3.5 py-2 rounded-xl border border-slate-200 text-sm focus:ring-2 focus:ring-brand-500 focus:outline-none">
                    </div>
                    <div>
                        <label class="block text-xs font-semibold text-slate-700 mb-1">Date d'échéance / Validité *</label>
                        <input type="date" id="inv-due-date" required class="w-full px-3.5 py-2 rounded-xl border border-slate-200 text-sm focus:ring-2 focus:ring-brand-500 focus:outline-none">
                    </div>
                    <div>
                        <label class="block text-xs font-semibold text-slate-700 mb-1">Mode de règlement</label>
                        <select id="inv-payment-method" class="w-full px-3.5 py-2 rounded-xl border border-slate-200 text-sm bg-white focus:ring-2 focus:ring-brand-500 focus:outline-none">
                            <option value="Virement bancaire">Virement bancaire</option>
                            <option value="Carte bancaire">Carte bancaire</option>
                            <option value="Chèque">Chèque</option>
                            <option value="Espèces">Espèces</option>
                        </select>
                    </div>
                </div>

                <!-- Lignes de prestation -->
                <div class="space-y-3">
                    <div class="flex items-center justify-between">
                        <label class="text-xs font-bold uppercase tracking-wider text-slate-500">Prestations / Produits</label>
                        <button type="button" onclick="addInvoiceLine()" class="text-xs font-semibold text-brand-600 hover:text-brand-700 flex items-center gap-1">
                            <i data-lucide="plus-circle" class="w-4 h-4"></i>
                            <span>Ajouter une ligne</span>
                        </button>
                    </div>

                    <div class="border border-slate-200 rounded-xl overflow-hidden">
                        <table class="w-full text-left border-collapse">
                            <thead>
                                <tr class="bg-slate-50 text-slate-500 text-xs border-b border-slate-200">
                                    <th class="py-2.5 px-3 font-medium">Description</th>
                                    <th class="py-2.5 px-3 font-medium w-24">Qté</th>
                                    <th class="py-2.5 px-3 font-medium w-32">Prix Unitaire (€)</th>
                                    <th class="py-2.5 px-3 font-medium w-28 text-right">Total</th>
                                    <th class="py-2.5 px-2 w-10"></th>
                                </tr>
                            </thead>
                            <tbody id="invoice-lines-container" class="divide-y divide-slate-100">
                                <!-- Lignes ajoutées dynamiquement -->
                            </tbody>
                        </table>
                    </div>
                </div>

                <!-- Totaux et Notes -->
                <div class="grid grid-cols-1 md:grid-cols-2 gap-6 items-start pt-2">
                    <div>
                        <label class="block text-xs font-semibold text-slate-700 mb-1">Notes ou conditions particulières</label>
                        <textarea id="inv-notes" rows="3" placeholder="Ex: Acompte de 30% à la commande. Pénalités de retard..." class="w-full px-3.5 py-2 rounded-xl border border-slate-200 text-sm focus:ring-2 focus:ring-brand-500 focus:outline-none"></textarea>
                    </div>
                    <div class="bg-slate-50 p-4 rounded-xl border border-slate-200/80 space-y-2">
                        <div class="flex justify-between text-sm text-slate-600">
                            <span>Total HT</span>
                            <span id="modal-total-ht" class="font-medium">0,00 €</span>
                        </div>
                        <div class="flex justify-between text-xs text-slate-500">
                            <span>TVA</span>
                            <span id="modal-tva-note">Non applicable (Art. 293 B CGI)</span>
                        </div>
                        <div class="border-t border-slate-200 pt-2 flex justify-between text-base font-bold text-slate-900">
                            <span>Net à payer</span>
                            <span id="modal-total-ttc" class="text-brand-600">0,00 €</span>
                        </div>
                    </div>
                </div>

                <div class="flex justify-end space-x-3 pt-4 border-t border-slate-100">
                    <button type="button" onclick="closeInvoiceModal()" class="px-4 py-2.5 rounded-xl border border-slate-300 text-slate-700 text-sm font-medium hover:bg-slate-50">Annuler</button>
                    <button type="submit" class="px-5 py-2.5 rounded-xl bg-brand-600 text-white text-sm font-medium hover:bg-brand-700 shadow-sm">Enregistrer le document</button>
                </div>
            </form>
        </div>
    </div>

    <!-- ===================================================================== -->
    <!-- MODALE : AJOUT / ÉDITION CLIENT                                       -->
    <!-- ===================================================================== -->
    <div id="client-modal" class="fixed inset-0 bg-slate-900/60 backdrop-blur-sm z-[60] hidden items-center justify-center p-4 no-print">
        <div class="bg-white rounded-2xl max-w-lg w-full shadow-2xl border border-slate-200 overflow-hidden">
            <div class="px-6 py-4 bg-slate-50 border-b border-slate-200 flex items-center justify-between">
                <h3 id="client-modal-title" class="font-bold text-slate-900">Nouveau Client</h3>
                <button type="button" onclick="closeClientModal()" class="p-1.5 rounded-lg text-slate-400 hover:text-slate-600">
                    <i data-lucide="x" class="w-5 h-5"></i>
                </button>
            </div>
            <form id="client-form" onsubmit="saveClient(event)" class="p-6 space-y-4">
                <input type="hidden" id="cli-id">

                <!-- Recherche officielle Annuaire des Entreprises (INSEE / RNE) -->
                <div class="p-3.5 rounded-xl bg-slate-50 border border-slate-200/90 space-y-2 relative">
                    <div class="flex items-center justify-between">
                        <label class="flex items-center gap-1.5 text-xs font-bold text-slate-800">
                            <i data-lucide="search" class="w-3.5 h-3.5 text-brand-600"></i>
                            <span>Recherche Annuaire Officiel (INSEE / SIRET)</span>
                        </label>
                        <span class="text-[10px] font-medium px-2 py-0.5 rounded-full bg-emerald-100 text-emerald-800">Base État Français</span>
                    </div>
                    <div class="relative">
                        <input type="text" id="client-rne-search" oninput="searchOfficialCompany(this.value, 'client')" placeholder="Rechercher par nom d'entreprise ou SIRET..." class="w-full px-3.5 py-2 rounded-xl border border-slate-200 bg-white text-sm focus:ring-2 focus:ring-brand-500 focus:outline-none">
                        <div id="client-rne-results" class="hidden absolute left-0 right-0 mt-1 bg-white border border-slate-200 rounded-xl shadow-xl z-30 max-h-60 overflow-y-auto divide-y divide-slate-100"></div>
                    </div>
                    <p class="text-[11px] text-slate-500">Pour un client particulier, remplissez simplement les champs ci-dessous.</p>
                </div>

                <div>
                    <label class="block text-xs font-semibold text-slate-700 mb-1">Nom du client ou Raison sociale *</label>
                    <input type="text" id="cli-name" required placeholder="Ex: SAS Studio Horizon" class="w-full px-3.5 py-2 rounded-xl border border-slate-200 text-sm focus:ring-2 focus:ring-brand-500 focus:outline-none">
                </div>
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                    <div>
                        <label class="block text-xs font-semibold text-slate-700 mb-1">Email</label>
                        <input type="email" id="cli-email" placeholder="contact@client.fr" class="w-full px-3.5 py-2 rounded-xl border border-slate-200 text-sm focus:ring-2 focus:ring-brand-500 focus:outline-none">
                    </div>
                    <div>
                        <label class="block text-xs font-semibold text-slate-700 mb-1">SIRET (si professionnel)</label>
                        <input type="text" id="cli-siret" placeholder="Optionnel pour particuliers" class="w-full px-3.5 py-2 rounded-xl border border-slate-200 text-sm focus:ring-2 focus:ring-brand-500 focus:outline-none">
                    </div>
                </div>
                <div>
                    <label class="block text-xs font-semibold text-slate-700 mb-1">Adresse complète *</label>
                    <input type="text" id="cli-address" required placeholder="12 Rue de la République, 75001 Paris" class="w-full px-3.5 py-2 rounded-xl border border-slate-200 text-sm focus:ring-2 focus:ring-brand-500 focus:outline-none">
                </div>
                <div class="flex justify-end space-x-3 pt-4 border-t border-slate-100">
                    <button type="button" onclick="closeClientModal()" class="px-4 py-2 rounded-xl border border-slate-300 text-slate-700 text-sm font-medium hover:bg-slate-50">Annuler</button>
                    <button type="submit" class="px-5 py-2 rounded-xl bg-slate-900 text-white text-sm font-medium hover:bg-slate-800">Enregistrer</button>
                </div>
            </form>
        </div>
    </div>

    <!-- ===================================================================== -->
    <!-- MODALE : APERÇU & IMPRESSION PDF DE LA FACTURE                        -->
    <!-- ===================================================================== -->
    <div id="preview-modal" class="fixed inset-0 bg-slate-900/70 backdrop-blur-sm z-50 hidden items-center justify-center p-4 overflow-y-auto">
        <div class="bg-white rounded-2xl max-w-4xl w-full shadow-2xl overflow-hidden my-8">
            <!-- Barre d'actions aperçu -->
            <div class="px-6 py-4 bg-slate-900 text-white flex flex-wrap items-center justify-between gap-3 no-print">
                <div class="flex items-center space-x-2">
                    <i data-lucide="eye" class="w-5 h-5 text-brand-400"></i>
                    <span class="font-semibold text-sm">Aperçu du document officiel</span>
                </div>
                <div class="flex items-center space-x-2">
                    <button id="btn-convert-quote" onclick="convertQuoteToInvoice()" class="hidden px-3.5 py-2 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-semibold flex items-center space-x-1.5 transition-all">
                        <i data-lucide="arrow-right-circle" class="w-4 h-4"></i>
                        <span>Convertir en Facture</span>
                    </button>
                    <button onclick="window.print()" class="px-4 py-2 rounded-xl bg-brand-600 hover:bg-brand-700 text-white text-xs font-semibold flex items-center space-x-1.5 transition-all">
                        <i data-lucide="printer" class="w-4 h-4"></i>
                        <span>Imprimer / PDF</span>
                    </button>
                    <button onclick="closePreviewModal()" class="p-2 rounded-xl bg-slate-800 hover:bg-slate-700 text-slate-300">
                        <i data-lucide="x" class="w-4 h-4"></i>
                    </button>
                </div>
            </div>

            <!-- Feuille A4 de facture -->
            <div id="print-area" class="p-8 sm:p-12 bg-white text-slate-800 space-y-8">
                <!-- En-tête Émetteur & Titre Document -->
                <div class="flex flex-col sm:flex-row justify-between items-start gap-6 border-b border-slate-200 pb-8">
                    <div>
                        <h2 id="prev-company-name" class="text-xl font-bold text-slate-900">Votre Micro-Entreprise</h2>
                        <p id="prev-company-address" class="text-sm text-slate-600 mt-1">Adresse</p>
                        <p id="prev-company-siret" class="text-xs font-mono text-slate-500 mt-1">SIRET : </p>
                        <p id="prev-company-contact" class="text-xs text-slate-500 mt-0.5"></p>
                    </div>
                    <div class="sm:text-right">
                        <span id="prev-doc-type" class="inline-block px-3 py-1 rounded-lg bg-slate-900 text-white text-xs font-bold tracking-widest uppercase mb-2">FACTURE</span>
                        <h3 id="prev-doc-number" class="text-2xl font-bold font-mono text-slate-900">FAC-2026-001</h3>
                        <p class="text-xs text-slate-500 mt-2">Date d'émission : <strong id="prev-doc-date" class="text-slate-700"></strong></p>
                        <p class="text-xs text-slate-500">Échéance : <strong id="prev-doc-due" class="text-slate-700"></strong></p>
                    </div>
                </div>

                <!-- Encadré Client -->
                <div class="flex justify-end">
                    <div class="w-full sm:w-1/2 bg-slate-50 p-5 rounded-xl border border-slate-200/80">
                        <span class="text-[11px] font-bold uppercase tracking-wider text-slate-400">Facturé à</span>
                        <h4 id="prev-client-name" class="font-bold text-slate-900 text-base mt-1">Nom du Client</h4>
                        <p id="prev-client-address" class="text-sm text-slate-600 mt-1">Adresse du client</p>
                        <p id="prev-client-siret" class="text-xs font-mono text-slate-500 mt-1"></p>
                    </div>
                </div>

                <!-- Tableau des prestations -->
                <div>
                    <table class="w-full text-left border-collapse">
                        <thead>
                            <tr class="border-b-2 border-slate-900 text-xs uppercase tracking-wider text-slate-600">
                                <th class="py-3 font-bold">Désignation</th>
                                <th class="py-3 font-bold text-center w-20">Qté</th>
                                <th class="py-3 font-bold text-right w-32">Prix U.</th>
                                <th class="py-3 font-bold text-right w-32">Total</th>
                            </tr>
                        </thead>
                        <tbody id="prev-lines" class="divide-y divide-slate-200 text-sm">
                            <!-- Lignes injectées -->
                        </tbody>
                    </table>
                </div>

                <!-- Totaux & Mentions légales -->
                <div class="flex flex-col sm:flex-row justify-between items-start gap-8 pt-4">
                    <div class="space-y-3 max-w-md text-xs text-slate-500">
                        <p id="prev-tva-mention" class="font-semibold text-slate-700 bg-slate-100 px-3 py-2 rounded-lg inline-block">
                            TVA non applicable, art. 293 B du CGI.
                        </p>
                        <div>
                            <p class="font-semibold text-slate-700">Modalités de règlement :</p>
                            <p id="prev-payment-info">Règlement par virement bancaire.</p>
                            <p id="prev-iban" class="font-mono text-slate-700 mt-0.5"></p>
                        </div>
                        <p id="prev-notes" class="italic text-slate-500"></p>
                    </div>

                    <div class="w-full sm:w-64 bg-slate-900 text-white p-5 rounded-xl space-y-2">
                        <div class="flex justify-between text-xs text-slate-300">
                            <span>Total HT</span>
                            <span id="prev-total-ht">0,00 €</span>
                        </div>
                        <div class="border-t border-slate-700 pt-2 flex justify-between items-baseline">
                            <span class="text-sm font-medium">Net à payer</span>
                            <span id="prev-total-ttc" class="text-xl font-bold">0,00 €</span>
                        </div>
                    </div>
                </div>

                <!-- Pied de page légal obligatoire en France -->
                <div class="border-t border-slate-200 pt-6 text-[11px] text-slate-400 text-center leading-relaxed">
                    En cas de retard de paiement, une pénalité égale à 3 fois le taux d'intérêt légal sera exigible (Art. L441-10 du Code de commerce), ainsi qu'une indemnité forfaitaire pour frais de recouvrement de 40 € (Art. D441-5 du Code de commerce). Pas d'escompte pour paiement anticipé.
                </div>
            </div>
        </div>
    </div>

    <!-- Notification Toast -->
    <div id="toast" class="fixed bottom-20 md:bottom-5 right-5 bg-slate-900 text-white px-4 py-3 rounded-xl shadow-xl text-sm font-medium flex items-center space-x-2.5 transform translate-y-20 opacity-0 transition-all duration-300 z-50 no-print">
        <i data-lucide="check-circle" class="w-4 h-4 text-emerald-400"></i>
        <span id="toast-message">Action effectuée</span>
    </div>

    <!-- Barre de navigation mobile en bas (façon App native) -->
    <nav class="md:hidden fixed bottom-0 left-0 right-0 bg-white border-t border-slate-200 px-2 py-1.5 flex justify-around items-center z-40 no-print shadow-[0_-4px_12px_rgba(0,0,0,0.04)]">
        <button onclick="switchTab('dashboard')" data-tab="dashboard" class="mobile-nav-btn flex flex-col items-center p-1.5 text-brand-600 font-semibold text-[11px]">
            <i data-lucide="layout-dashboard" class="w-5 h-5 mb-0.5"></i>
            <span>Accueil</span>
        </button>
        <button onclick="switchTab('invoices')" data-tab="invoices" class="mobile-nav-btn flex flex-col items-center p-1.5 text-slate-500 text-[11px]">
            <i data-lucide="file-text" class="w-5 h-5 mb-0.5"></i>
            <span>Factures</span>
        </button>
        <button onclick="openInvoiceModal('FACTURE')" class="flex flex-col items-center justify-center -mt-5 w-12 h-12 rounded-full bg-brand-600 text-white shadow-lg shadow-brand-600/30">
            <i data-lucide="plus" class="w-6 h-6"></i>
        </button>
        <button onclick="switchTab('clients')" data-tab="clients" class="mobile-nav-btn flex flex-col items-center p-1.5 text-slate-500 text-[11px]">
            <i data-lucide="users" class="w-5 h-5 mb-0.5"></i>
            <span>Clients</span>
        </button>
        <button onclick="switchTab('settings')" data-tab="settings" class="mobile-nav-btn flex flex-col items-center p-1.5 text-slate-500 text-[11px]">
            <i data-lucide="settings" class="w-5 h-5 mb-0.5"></i>
            <span>Réglages</span>
        </button>
    </nav>

    <!-- Modale Guide d'installation sur Mobile -->
    <div id="install-modal" class="fixed inset-0 bg-slate-900/70 backdrop-blur-sm z-[70] hidden items-center justify-center p-4 no-print">
        <div class="bg-white rounded-2xl max-w-md w-full shadow-2xl border border-slate-200 overflow-hidden">
            <div class="px-6 py-4 bg-slate-900 text-white flex items-center justify-between">
                <div class="flex items-center space-x-2">
                    <i data-lucide="smartphone" class="w-5 h-5 text-brand-400"></i>
                    <h3 class="font-bold text-sm">Installer sur votre téléphone</h3>
                </div>
                <button onclick="closeInstallModal()" class="p-1 text-slate-400 hover:text-white">
                    <i data-lucide="x" class="w-5 h-5"></i>
                </button>
            </div>
            <div class="p-6 space-y-4 text-sm text-slate-600">
                <p>Vous pouvez utiliser <strong>MicroFacture</strong> comme une application autonome en plein écran sur votre mobile :</p>
                <div id="pwa-install-btn-container" class="hidden">
                    <button onclick="triggerPwaInstall()" class="w-full py-3 rounded-xl bg-brand-600 text-white font-semibold hover:bg-brand-700 transition-all shadow-md">
                        Installer l'application maintenant
                    </button>
                </div>
                <div class="p-3.5 rounded-xl bg-slate-50 border border-slate-200 space-y-2">
                    <p class="font-bold text-slate-900 text-xs uppercase">Sur Android (Chrome) :</p>
                    <p class="text-xs">Appuyez sur le menu <strong>⋮</strong> en haut à droite puis sélectionnez <strong>« Ajouter à l'écran d'accueil »</strong> ou <strong>« Installer l'application »</strong>.</p>
                </div>
                <div class="p-3.5 rounded-xl bg-slate-50 border border-slate-200 space-y-2">
                    <p class="font-bold text-slate-900 text-xs uppercase">Sur iPhone / iPad (Safari) :</p>
                    <p class="text-xs">Appuyez sur le bouton <strong>Partager</strong> (carré avec flèche vers le haut) en bas de l'écran, puis choisissez <strong>« Sur l'écran d'accueil »</strong>.</p>
                </div>
                <button onclick="closeInstallModal()" class="w-full py-2.5 rounded-xl border border-slate-300 text-slate-700 font-medium hover:bg-slate-50">Fermer</button>
            </div>
        </div>
    </div>

    <script type="module">
        import { initializeApp } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-app.js";
        import { getAuth, signInAnonymously, signInWithCustomToken, onAuthStateChanged } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-auth.js";
        import { getFirestore, doc, setDoc, deleteDoc, onSnapshot, collection } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-firestore.js";

        // =========================================================================
        // CONFIGURATION ET INITIALISATION FIREBASE
        // =========================================================================
        const appId = typeof __app_id !== 'undefined' ? __app_id : 'default-app-id';
        const firebaseConfig = typeof __firebase_config !== 'undefined' ? JSON.parse(__firebase_config) : null;

        let db = null;
        let auth = null;
        let currentUser = null;
        let isSeeded = false;

        // =========================================================================
        // ÉTAT DE L'APPLICATION
        // =========================================================================
        const defaultSettings = {
            name: 'Alex Martin — Conseil & Design',
            siret: '894 512 309 00018',
            address: '24 Avenue des Vosges, 57600 Forbach',
            email: 'alex.martin@studio-freelance.fr',
            phone: '06 42 18 90 12',
            activity: 'BNC',
            urssafRate: 24.6,
            iban: 'FR76 3000 4000 1200 0045 6789 012',
            tvaExempt: true
        };

        const state = {
            settings: { ...defaultSettings },
            clients: [],
            invoices: [],
            currentFilter: 'ALL',
            previewDocId: null
        };

        // =========================================================================
        // UTILITAIRES DE FORMATAGE & UI
        // =========================================================================
        function updateSyncStatus(status, text) {
            const el = document.getElementById('sync-status');
            if (!el) return;
            const colorClass = status === 'ok' ? 'bg-emerald-400' : (status === 'error' ? 'bg-rose-400' : 'bg-amber-400 animate-pulse');
            el.innerHTML = `<span class="w-2 h-2 rounded-full ${colorClass}"></span><span>${text}</span>`;
        }

        function formatCurrency(amount) {
            return new Intl.NumberFormat('fr-FR', { style: 'currency', currency: 'EUR' }).format(amount);
        }

        function formatDate(dateStr) {
            if (!dateStr) return '-';
            const [y, m, d] = dateStr.split('-');
            return `${d}/${m}/${y}`;
        }

        function getDocTotal(docItem) {
            return (docItem.lines || []).reduce((sum, line) => sum + (Number(line.qty) * Number(line.price)), 0);
        }

        function getClientById(id) {
            return state.clients.find(c => c.id === id) || { name: 'Client supprimé', address: '', siret: '', email: '' };
        }

        function showToast(msg) {
            const toast = document.getElementById('toast');
            document.getElementById('toast-message').textContent = msg;
            toast.classList.remove('translate-y-20', 'opacity-0');
            setTimeout(() => {
                toast.classList.add('translate-y-20', 'opacity-0');
            }, 3000);
        }

        // =========================================================================
        // SYNCHRONISATION CLOUD (FIRESTORE)
        // =========================================================================
        async function initCloudStorage() {
            if (!firebaseConfig) {
                updateSyncStatus('error', 'Mode hors-ligne (Config absente)');
                seedLocalFallback();
                return;
            }

            try {
                const app = initializeApp(firebaseConfig);
                auth = getAuth(app);
                db = getFirestore(app);

                // Authentification obligatoire avant toute requête (Règle 3)
                if (typeof __initial_auth_token !== 'undefined' && __initial_auth_token) {
                    await signInWithCustomToken(auth, __initial_auth_token);
                } else {
                    await signInAnonymously(auth);
                }

                onAuthStateChanged(auth, (user) => {
                    if (!user) return;
                    currentUser = user;
                    updateSyncStatus('ok', 'Données sauvegardées (Cloud)');
                    setupFirestoreListeners(user.uid);
                });
            } catch (err) {
                console.error("Erreur d'initialisation cloud:", err);
                updateSyncStatus('error', 'Erreur de synchronisation');
            }
        }

        function setupFirestoreListeners(userId) {
            if (!currentUser || !db) return;

            // 1. Écoute des paramètres de l'entreprise
            const settingsRef = doc(db, 'artifacts', appId, 'users', userId, 'settings', 'profile');
            onSnapshot(settingsRef, (snap) => {
                if (snap.exists()) {
                    state.settings = { ...defaultSettings, ...snap.data() };
                } else {
                    setDoc(settingsRef, defaultSettings).catch(console.error);
                }
                loadSettingsForm();
                refreshAll();
            }, (error) => {
                console.error("Erreur lecture paramètres:", error);
            });

            // 2. Écoute des clients
            const clientsCol = collection(db, 'artifacts', appId, 'users', userId, 'clients');
            onSnapshot(clientsCol, (snapshot) => {
                state.clients = snapshot.docs.map(d => ({ id: d.id, ...d.data() }));
                // Tri en mémoire par nom
                state.clients.sort((a, b) => (a.name || '').localeCompare(b.name || ''));

                // Initialisation d'exemples au tout premier lancement si vide
                if (state.clients.length === 0 && !isSeeded) {
                    seedInitialData(userId);
                }
                refreshAll();
            }, (error) => {
                console.error("Erreur lecture clients:", error);
            });

            // 3. Écoute des factures & devis
            const invoicesCol = collection(db, 'artifacts', appId, 'users', userId, 'invoices');
            onSnapshot(invoicesCol, (snapshot) => {
                state.invoices = snapshot.docs.map(d => ({ id: d.id, ...d.data() }));
                // Tri en mémoire par date croissante (l'affichage inverse ensuite pour avoir les plus récents)
                state.invoices.sort((a, b) => (a.createdAt || 0) - (b.createdAt || 0));
                refreshAll();
            }, (error) => {
                console.error("Erreur lecture factures:", error);
            });
        }

        async function seedInitialData(userId) {
            if (!currentUser || !db || isSeeded) return;
            isSeeded = true;

            const sampleClients = [
                {
                    id: 'cli-1',
                    name: 'Agence Web Est',
                    email: 'compta@agenceweb-est.fr',
                    siret: '812 345 678 00021',
                    address: '10 Place Kléber, 67000 Strasbourg'
                },
                {
                    id: 'cli-2',
                    name: 'Boulangerie Artisanale Le Levain',
                    email: 'contact@lelevain.fr',
                    siret: '798 112 445 00010',
                    address: '5 Rue Nationale, 57600 Stiring-Wendel'
                }
            ];

            const sampleInvoices = [
                {
                    id: 'inv-1',
                    type: 'FACTURE',
                    number: 'FAC-2026-001',
                    clientId: 'cli-1',
                    date: '2026-11-10',
                    dueDate: '2026-12-10',
                    status: 'PAYEE',
                    paymentMethod: 'Virement bancaire',
                    notes: 'Merci pour votre confiance.',
                    createdAt: Date.now() - 20000,
                    lines: [
                        { desc: 'Refonte maquettes UI/UX site vitrine', qty: 4, price: 450 },
                        { desc: 'Intégration responsive & optimisation SEO', qty: 2, price: 400 }
                    ]
                },
                {
                    id: 'inv-2',
                    type: 'FACTURE',
                    number: 'FAC-2026-002',
                    clientId: 'cli-2',
                    date: '2026-12-02',
                    dueDate: '2027-01-02',
                    status: 'EN_ATTENTE',
                    paymentMethod: 'Virement bancaire',
                    notes: 'Règlement à 30 jours.',
                    createdAt: Date.now() - 10000,
                    lines: [
                        { desc: 'Création identité visuelle & logo', qty: 1, price: 850 }
                    ]
                }
            ];

            try {
                for (const c of sampleClients) {
                    await setDoc(doc(db, 'artifacts', appId, 'users', userId, 'clients', c.id), c);
                }
                for (const inv of sampleInvoices) {
                    await setDoc(doc(db, 'artifacts', appId, 'users', userId, 'invoices', inv.id), inv);
                }
            } catch (err) {
                console.error("Erreur lors de l'initialisation des exemples:", err);
            }
        }

        function seedLocalFallback() {
            state.clients = [
                { id: 'cli-1', name: 'Agence Web Est', email: 'compta@agenceweb-est.fr', siret: '812 345 678 00021', address: '10 Place Kléber, 67000 Strasbourg' }
            ];
            refreshAll();
        }

        // =========================================================================
        // NAVIGATION ENTRE LES ONGLETS
        // =========================================================================
        const tabMeta = {
            dashboard: { title: 'Tableau de bord', subtitle: 'Aperçu de votre activité et suivi de vos encaissements' },
            invoices: { title: 'Factures & Devis', subtitle: 'Gérez vos documents commerciaux et suivez les règlements' },
            clients: { title: 'Répertoire Clients', subtitle: 'Vos clients professionnels et particuliers' },
            settings: { title: 'Mon Entreprise', subtitle: 'Configurez vos mentions légales, SIRET et paramètres fiscaux' }
        };

        window.switchTab = function(tabId) {
            ['dashboard', 'invoices', 'clients', 'settings'].forEach(id => {
                document.getElementById(`view-${id}`).classList.add('hidden');
            });
            document.getElementById(`view-${tabId}`).classList.remove('hidden');

            document.getElementById('page-title').textContent = tabMeta[tabId].title;
            document.getElementById('page-subtitle').textContent = tabMeta[tabId].subtitle;

            document.querySelectorAll('.nav-btn').forEach(btn => {
                if (btn.dataset.tab === tabId) {
                    btn.classList.add('bg-brand-600', 'text-white', 'shadow-sm');
                    btn.classList.remove('text-slate-300', 'hover:bg-slate-800');
                } else {
                    btn.classList.remove('bg-brand-600', 'text-white', 'shadow-sm');
                    btn.classList.add('text-slate-300', 'hover:bg-slate-800');
                }
            });

            document.querySelectorAll('.mobile-nav-btn').forEach(btn => {
                if (btn.dataset.tab === tabId) {
                    btn.classList.add('text-brand-600', 'font-semibold');
                    btn.classList.remove('text-slate-500');
                } else {
                    btn.classList.remove('text-brand-600', 'font-semibold');
                    btn.classList.add('text-slate-500');
                }
            });

            if (window.innerWidth < 768) {
                document.getElementById('sidebar-nav').classList.add('hidden');
            }

            refreshAll();
        };

        // =========================================================================
        // CONFIGURATION PWA (INSTALLATION DIRECTE SUR MOBILE)
        // =========================================================================
        let deferredPrompt = null;

        function setupPWA() {
            // Création dynamique d'une icône SVG et d'un manifeste PWA pour l'écran d'accueil
            const svgIcon = `<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 512 512"><rect width="512" height="512" rx="112" fill="#4f46e5"/><path d="M160 128h128l64 64v192a32 32 0 0 1-32 32H160a32 32 0 0 1-32-32V160a32 32 0 0 1 32-32z" fill="#ffffff"/><path d="M288 128v64h64" fill="#c7d2fe"/><rect x="176" y="240" width="160" height="24" rx="12" fill="#4f46e5"/><rect x="176" y="296" width="112" height="24" rx="12" fill="#6366f1"/></svg>`;
            const iconUrl = 'data:image/svg+xml;base64,' + btoa(svgIcon);

            const appleIcon = document.createElement('link');
            appleIcon.rel = 'apple-touch-icon';
            appleIcon.href = iconUrl;
            document.head.appendChild(appleIcon);

            const manifest = {
                name: 'MicroFacture — Auto-Entrepreneur',
                short_name: 'MicroFacture',
                start_url: window.location.href,
                display: 'standalone',
                background_color: '#f8fafc',
                theme_color: '#0f172a',
                icons: [{ src: iconUrl, sizes: '512x512', type: 'image/svg+xml', purpose: 'any maskable' }]
            };
            const manifestBlob = new Blob([JSON.stringify(manifest)], { type: 'application/json' });
            const manifestLink = document.createElement('link');
            manifestLink.rel = 'manifest';
            manifestLink.href = URL.createObjectURL(manifestBlob);
            document.head.appendChild(manifestLink);

            window.addEventListener('beforeinstallprompt', (e) => {
                e.preventDefault();
                deferredPrompt = e;
                const container = document.getElementById('pwa-install-btn-container');
                if (container) container.classList.remove('hidden');
            });
        }

        window.openInstallModal = function() {
            document.getElementById('install-modal').classList.remove('hidden');
            document.getElementById('install-modal').classList.add('flex');
            lucide.createIcons();
        };

        window.closeInstallModal = function() {
            document.getElementById('install-modal').classList.add('hidden');
            document.getElementById('install-modal').classList.remove('flex');
        };

        window.triggerPwaInstall = async function() {
            if (!deferredPrompt) return;
            deferredPrompt.prompt();
            await deferredPrompt.userChoice;
            deferredPrompt = null;
            closeInstallModal();
        };

        document.getElementById('mobile-menu-btn').addEventListener('click', () => {
            document.getElementById('sidebar-nav').classList.toggle('hidden');
        });

        // =========================================================================
        // CALCULS & RENDU DU TABLEAU DE BORD
        // =========================================================================
        function renderDashboard() {
            let paidTotal = 0;
            let pendingTotal = 0;
            let pendingCount = 0;
            let quotesTotal = 0;
            let quotesCount = 0;

            state.invoices.forEach(docItem => {
                const total = getDocTotal(docItem);
                if (docItem.type === 'FACTURE') {
                    if (docItem.status === 'PAYEE') {
                        paidTotal += total;
                    } else if (docItem.status === 'EN_ATTENTE') {
                        pendingTotal += total;
                        pendingCount++;
                    }
                } else if (docItem.type === 'DEVIS' && docItem.status !== 'PAYEE') {
                    quotesTotal += total;
                    quotesCount++;
                }
            });

            const urssafEst = paidTotal * (state.settings.urssafRate / 100);

            document.getElementById('kpi-paid').textContent = formatCurrency(paidTotal);
            document.getElementById('kpi-pending').textContent = formatCurrency(pendingTotal);
            document.getElementById('kpi-pending-count').textContent = `${pendingCount} facture(s) en attente`;
            document.getElementById('kpi-urssaf').textContent = formatCurrency(urssafEst);
            document.getElementById('kpi-urssaf-rate').textContent = `Taux estimé : ${state.settings.urssafRate} %`;
            document.getElementById('kpi-quotes').textContent = formatCurrency(quotesTotal);
            document.getElementById('kpi-quotes-count').textContent = `${quotesCount} devis en cours`;

            const isVente = state.settings.activity === 'VENTE';
            const tvaLimit = isVente ? 85000 : 37500;
            const caLimit = isVente ? 188700 : 77700;

            const tvaPct = Math.min(100, Math.round((paidTotal / tvaLimit) * 100));
            const caPct = Math.min(100, Math.round((paidTotal / caLimit) * 100));

            document.getElementById('dash-tva-label').textContent = `${formatCurrency(paidTotal)} / ${formatCurrency(tvaLimit)}`;
            document.getElementById('dash-tva-bar').style.width = `${tvaPct}%`;
            document.getElementById('dash-tva-bar').className = `h-2.5 rounded-full transition-all duration-500 ${tvaPct > 85 ? 'bg-amber-500' : 'bg-emerald-500'}`;

            document.getElementById('dash-ca-label').textContent = `${formatCurrency(paidTotal)} / ${formatCurrency(caLimit)}`;
            document.getElementById('dash-ca-bar').style.width = `${caPct}%`;

            document.getElementById('sidebar-tva-percent').textContent = `${tvaPct}%`;
            document.getElementById('sidebar-tva-bar').style.width = `${tvaPct}%`;
            document.getElementById('sidebar-tva-text').textContent = `${Math.round(paidTotal).toLocaleString('fr-FR')} € / ${tvaLimit.toLocaleString('fr-FR')} €`;

            const recentList = document.getElementById('dashboard-recent-list');
            const recentDocs = [...state.invoices].reverse().slice(0, 5);

            if (recentDocs.length === 0) {
                recentList.innerHTML = `<tr><td colspan="6" class="py-8 text-center text-slate-400">Aucun document créé pour le moment.</td></tr>`;
                return;
            }

            recentList.innerHTML = recentDocs.map(docItem => {
                const client = getClientById(docItem.clientId);
                const total = getDocTotal(docItem);
                return `
                    <tr class="hover:bg-slate-50/80 transition-colors">
                        <td class="py-3.5 px-6 font-mono font-semibold text-slate-900">
                            <span class="inline-block w-2 h-2 rounded-full mr-2 ${docItem.type === 'FACTURE' ? 'bg-brand-600' : 'bg-purple-500'}"></span>
                            ${docItem.number}
                        </td>
                        <td class="py-3.5 px-6 text-slate-700 font-medium">${client.name}</td>
                        <td class="py-3.5 px-6 text-slate-500">${formatDate(docItem.date)}</td>
                        <td class="py-3.5 px-6 font-semibold text-slate-900">${formatCurrency(total)}</td>
                        <td class="py-3.5 px-6">${getStatusBadge(docItem)}</td>
                        <td class="py-3.5 px-6 text-right space-x-1">
                            <button onclick="openPreviewModal('${docItem.id}')" title="Aperçu PDF" class="p-1.5 text-slate-500 hover:text-brand-600 hover:bg-brand-50 rounded-lg transition-colors">
                                <i data-lucide="eye" class="w-4 h-4"></i>
                            </button>
                            ${docItem.status !== 'PAYEE' ? `
                            <button onclick="markAsPaid('${docItem.id}')" title="Marquer comme payée" class="p-1.5 text-slate-500 hover:text-emerald-600 hover:bg-emerald-50 rounded-lg transition-colors">
                                <i data-lucide="check-circle" class="w-4 h-4"></i>
                            </button>` : ''}
                        </td>
                    </tr>
                `;
            }).join('');
        }

        function getStatusBadge(docItem) {
            if (docItem.status === 'PAYEE') {
                const label = docItem.type === 'DEVIS' ? 'Accepté' : 'Payée';
                return `<span class="inline-flex items-center px-2.5 py-0.5 rounded-full text-xs font-medium bg-emerald-50 text-emerald-700 border border-emerald-200/60">${label}</span>`;
            }
            if (docItem.status === 'EN_ATTENTE') {
                return `<span class="inline-flex items-center px-2.5 py-0.5 rounded-full text-xs font-medium bg-amber-50 text-amber-700 border border-amber-200/60">En attente</span>`;
            }
            return `<span class="inline-flex items-center px-2.5 py-0.5 rounded-full text-xs font-medium bg-slate-100 text-slate-600">Brouillon</span>`;
        }

        // =========================================================================
        // GESTION DE LA LISTE DES FACTURES & DEVIS
        // =========================================================================
        window.filterInvoices = function(filter) {
            state.currentFilter = filter;
            document.querySelectorAll('.filter-btn').forEach(btn => {
                if (btn.dataset.filter === filter) {
                    btn.classList.add('bg-slate-900', 'text-white');
                    btn.classList.remove('bg-slate-100', 'text-slate-600');
                } else {
                    btn.classList.remove('bg-slate-900', 'text-white');
                    btn.classList.add('bg-slate-100', 'text-slate-600');
                }
            });
            renderInvoicesList();
        };

        window.renderInvoicesList = function() {
            const search = (document.getElementById('invoice-search').value || '').toLowerCase();
            const tbody = document.getElementById('invoices-full-list');

            const filtered = [...state.invoices].reverse().filter(docItem => {
                const client = getClientById(docItem.clientId);
                const matchesSearch = docItem.number.toLowerCase().includes(search) || client.name.toLowerCase().includes(search);
                if (!matchesSearch) return false;

                if (state.currentFilter === 'FACTURE') return docItem.type === 'FACTURE';
                if (state.currentFilter === 'DEVIS') return docItem.type === 'DEVIS';
                if (state.currentFilter === 'PAYEE') return docItem.status === 'PAYEE';
                if (state.currentFilter === 'EN_ATTENTE') return docItem.status === 'EN_ATTENTE';
                return true;
            });

            if (filtered.length === 0) {
                tbody.innerHTML = `<tr><td colspan="7" class="py-10 text-center text-slate-400">Aucun document ne correspond à votre recherche.</td></tr>`;
                return;
            }

            tbody.innerHTML = filtered.map(docItem => {
                const client = getClientById(docItem.clientId);
                const total = getDocTotal(docItem);
                return `
                    <tr class="hover:bg-slate-50/80 transition-colors">
                        <td class="py-3.5 px-6">
                            <span class="text-[10px] font-bold uppercase px-2 py-0.5 rounded mr-1.5 ${docItem.type === 'FACTURE' ? 'bg-brand-50 text-brand-700' : 'bg-purple-50 text-purple-700'}">${docItem.type}</span>
                            <span class="font-mono font-semibold text-slate-900">${docItem.number}</span>
                        </td>
                        <td class="py-3.5 px-6 font-medium text-slate-800">${client.name}</td>
                        <td class="py-3.5 px-6 text-slate-500">${formatDate(docItem.date)}</td>
                        <td class="py-3.5 px-6 text-slate-500">${formatDate(docItem.dueDate)}</td>
                        <td class="py-3.5 px-6 font-bold text-slate-900">${formatCurrency(total)}</td>
                        <td class="py-3.5 px-6">${getStatusBadge(docItem)}</td>
                        <td class="py-3.5 px-6 text-right space-x-1">
                            <button onclick="openPreviewModal('${docItem.id}')" title="Voir / Imprimer PDF" class="p-1.5 text-slate-500 hover:text-brand-600 hover:bg-brand-50 rounded-lg">
                                <i data-lucide="printer" class="w-4 h-4"></i>
                            </button>
                            <button onclick="editInvoice('${docItem.id}')" title="Modifier" class="p-1.5 text-slate-500 hover:text-slate-900 hover:bg-slate-100 rounded-lg">
                                <i data-lucide="pencil" class="w-4 h-4"></i>
                            </button>
                            ${docItem.status !== 'PAYEE' ? `
                            <button onclick="markAsPaid('${docItem.id}')" title="Encaisser" class="p-1.5 text-slate-500 hover:text-emerald-600 hover:bg-emerald-50 rounded-lg">
                                <i data-lucide="check-circle" class="w-4 h-4"></i>
                            </button>` : ''}
                            <button onclick="deleteInvoice('${docItem.id}')" title="Supprimer" class="p-1.5 text-slate-400 hover:text-rose-600 hover:bg-rose-50 rounded-lg">
                                <i data-lucide="trash-2" class="w-4 h-4"></i>
                            </button>
                        </td>
                    </tr>
                `;
            }).join('');
            lucide.createIcons();
        };

        window.markAsPaid = async function(id) {
            const docItem = state.invoices.find(d => d.id === id);
            if (!docItem) return;

            if (currentUser && db) {
                try {
                    await setDoc(doc(db, 'artifacts', appId, 'users', currentUser.uid, 'invoices', id), {
                        ...docItem,
                        status: 'PAYEE'
                    });
                    showToast(`${docItem.number} marquée comme réglée !`);
                } catch (err) {
                    console.error("Erreur mise à jour statut:", err);
                    showToast('Erreur lors de la sauvegarde.');
                }
            }
        };

        window.deleteInvoice = async function(id) {
            if (currentUser && db) {
                try {
                    await deleteDoc(doc(db, 'artifacts', appId, 'users', currentUser.uid, 'invoices', id));
                    showToast('Document supprimé.');
                } catch (err) {
                    console.error("Erreur suppression document:", err);
                    showToast('Erreur lors de la suppression.');
                }
            }
        };

        // =========================================================================
        // MODALE CRÉATION / ÉDITION FACTURE & DEVIS
        // =========================================================================
        function generateNextNumber(type) {
            const year = new Date().getFullYear();
            const prefix = type === 'FACTURE' ? `FAC-${year}-` : `DEV-${year}-`;
            const count = state.invoices.filter(d => d.type === type).length + 1;
            return prefix + String(count).padStart(3, '0');
        }

        function populateClientSelect(selectedId = null) {
            const select = document.getElementById('inv-client');
            if (state.clients.length === 0) {
                select.innerHTML = `<option value="">-- Créez d'abord un client --</option>`;
                return;
            }
            select.innerHTML = state.clients.map(c => 
                `<option value="${c.id}" ${c.id === selectedId ? 'selected' : ''}>${c.name}</option>`
            ).join('');
        }

        window.openInvoiceModal = function(type = 'FACTURE') {
            document.getElementById('inv-id').value = '';
            document.getElementById('inv-type').value = type;
            document.getElementById('modal-doc-badge').textContent = type;
            document.getElementById('modal-doc-badge').className = `px-2.5 py-1 rounded-lg text-xs font-bold uppercase ${type === 'FACTURE' ? 'bg-brand-100 text-brand-700' : 'bg-purple-100 text-purple-700'}`;
            document.getElementById('modal-doc-title').textContent = type === 'FACTURE' ? 'Nouvelle Facture' : 'Nouveau Devis';

            document.getElementById('inv-number').value = generateNextNumber(type);
            populateClientSelect();
            document.getElementById('inv-status').value = 'EN_ATTENTE';

            const today = new Date();
            const due = new Date();
            due.setDate(today.getDate() + 30);

            document.getElementById('inv-date').value = today.toISOString().split('T')[0];
            document.getElementById('inv-due-date').value = due.toISOString().split('T')[0];
            document.getElementById('inv-notes').value = '';

            const container = document.getElementById('invoice-lines-container');
            container.innerHTML = '';
            addInvoiceLine('Prestation de conseil / développement', 1, 500);

            updateModalTotals();
            document.getElementById('invoice-modal').classList.remove('hidden');
            document.getElementById('invoice-modal').classList.add('flex');
            lucide.createIcons();
        };

        window.editInvoice = function(id) {
            const docItem = state.invoices.find(d => d.id === id);
            if (!docItem) return;

            document.getElementById('inv-id').value = docItem.id;
            document.getElementById('inv-type').value = docItem.type;
            document.getElementById('modal-doc-badge').textContent = docItem.type;
            document.getElementById('modal-doc-title').textContent = `Modifier ${docItem.number}`;
            document.getElementById('inv-number').value = docItem.number;
            populateClientSelect(docItem.clientId);
            document.getElementById('inv-status').value = docItem.status;
            document.getElementById('inv-date').value = docItem.date;
            document.getElementById('inv-due-date').value = docItem.dueDate;
            document.getElementById('inv-payment-method').value = docItem.paymentMethod || 'Virement bancaire';
            document.getElementById('inv-notes').value = docItem.notes || '';

            const container = document.getElementById('invoice-lines-container');
            container.innerHTML = '';
            (docItem.lines || []).forEach(line => addInvoiceLine(line.desc, line.qty, line.price));

            updateModalTotals();
            document.getElementById('invoice-modal').classList.remove('hidden');
            document.getElementById('invoice-modal').classList.add('flex');
            lucide.createIcons();
        };

        window.closeInvoiceModal = function() {
            document.getElementById('invoice-modal').classList.add('hidden');
            document.getElementById('invoice-modal').classList.remove('flex');
        };

        window.addInvoiceLine = function(desc = '', qty = 1, price = 0) {
            const container = document.getElementById('invoice-lines-container');
            const tr = document.createElement('tr');
            tr.className = 'invoice-line-row';
            tr.innerHTML = `
                <td class="p-2">
                    <input type="text" required value="${desc}" placeholder="Description de la prestation" class="line-desc w-full px-3 py-1.5 rounded-lg border border-slate-200 text-sm focus:ring-2 focus:ring-brand-500 focus:outline-none">
                </td>
                <td class="p-2">
                    <input type="number" step="0.5" min="0.5" required value="${qty}" oninput="updateModalTotals()" class="line-qty w-full px-2.5 py-1.5 rounded-lg border border-slate-200 text-sm text-center focus:ring-2 focus:ring-brand-500 focus:outline-none">
                </td>
                <td class="p-2">
                    <input type="number" step="0.01" min="0" required value="${price}" oninput="updateModalTotals()" class="line-price w-full px-2.5 py-1.5 rounded-lg border border-slate-200 text-sm text-right focus:ring-2 focus:ring-brand-500 focus:outline-none">
                </td>
                <td class="p-2 text-right font-semibold text-sm text-slate-800 line-total">
                    ${formatCurrency(qty * price)}
                </td>
                <td class="p-2 text-center">
                    <button type="button" onclick="removeInvoiceLine(this)" class="text-slate-400 hover:text-rose-600 p-1">
                        <i data-lucide="trash" class="w-4 h-4"></i>
                    </button>
                </td>
            `;
            container.appendChild(tr);
            lucide.createIcons();
            updateModalTotals();
        };

        window.removeInvoiceLine = function(btn) {
            const rows = document.querySelectorAll('.invoice-line-row');
            if (rows.length > 1) {
                btn.closest('tr').remove();
                updateModalTotals();
            }
        };

        window.updateModalTotals = function() {
            let total = 0;
            document.querySelectorAll('.invoice-line-row').forEach(row => {
                const qty = parseFloat(row.querySelector('.line-qty').value) || 0;
                const price = parseFloat(row.querySelector('.line-price').value) || 0;
                const lineTotal = qty * price;
                row.querySelector('.line-total').textContent = formatCurrency(lineTotal);
                total += lineTotal;
            });

            document.getElementById('modal-total-ht').textContent = formatCurrency(total);
            document.getElementById('modal-total-ttc').textContent = formatCurrency(total);
            document.getElementById('modal-tva-note').textContent = state.settings.tvaExempt 
                ? 'Non applicable (Art. 293 B CGI)' 
                : 'Exonéré / Selon régime';
        };

        window.saveInvoice = async function(e) {
            e.preventDefault();
            if (!currentUser || !db) return;

            const clientId = document.getElementById('inv-client').value;
            if (!clientId) {
                showToast('Veuillez sélectionner ou créer un client.');
                return;
            }

            const existingId = document.getElementById('inv-id').value;
            const docId = existingId || 'doc-' + Date.now();
            const existingDoc = existingId ? state.invoices.find(d => d.id === existingId) : null;
            const lines = [];

            document.querySelectorAll('.invoice-line-row').forEach(row => {
                lines.push({
                    desc: row.querySelector('.line-desc').value,
                    qty: parseFloat(row.querySelector('.line-qty').value) || 1,
                    price: parseFloat(row.querySelector('.line-price').value) || 0
                });
            });

            const docData = {
                id: docId,
                type: document.getElementById('inv-type').value,
                number: document.getElementById('inv-number').value,
                clientId,
                status: document.getElementById('inv-status').value,
                date: document.getElementById('inv-date').value,
                dueDate: document.getElementById('inv-due-date').value,
                paymentMethod: document.getElementById('inv-payment-method').value,
                notes: document.getElementById('inv-notes').value,
                createdAt: existingDoc?.createdAt || Date.now(),
                lines
            };

            try {
                await setDoc(doc(db, 'artifacts', appId, 'users', currentUser.uid, 'invoices', docId), docData);
                showToast(existingId ? 'Document mis à jour !' : `${docData.type === 'FACTURE' ? 'Facture' : 'Devis'} enregistré !`);
                closeInvoiceModal();
            } catch (err) {
                console.error("Erreur sauvegarde facture:", err);
                showToast('Erreur lors de la sauvegarde.');
            }
        };

        // =========================================================================
        // GESTION DES CLIENTS
        // =========================================================================
        window.renderClientsList = function() {
            const search = (document.getElementById('client-search').value || '').toLowerCase();
            const grid = document.getElementById('clients-grid');

            const filtered = state.clients.filter(c => 
                (c.name || '').toLowerCase().includes(search) || 
                (c.email && c.email.toLowerCase().includes(search))
            );

            if (filtered.length === 0) {
                grid.innerHTML = `<div class="col-span-full py-12 text-center text-slate-400 bg-white rounded-2xl border border-slate-200">Aucun client trouvé.</div>`;
                return;
            }

            grid.innerHTML = filtered.map(client => {
                const clientInvoices = state.invoices.filter(d => d.clientId === client.id && d.type === 'FACTURE');
                const totalBilled = clientInvoices.reduce((sum, d) => sum + getDocTotal(d), 0);

                return `
                    <div class="bg-white p-5 rounded-2xl border border-slate-200/80 shadow-sm flex flex-col justify-between hover:border-brand-300 transition-all">
                        <div>
                            <div class="flex items-start justify-between gap-2">
                                <div class="w-10 h-10 rounded-xl bg-slate-100 text-slate-700 font-bold flex items-center justify-center text-sm">
                                    ${(client.name || 'CL').substring(0, 2).toUpperCase()}
                                </div>
                                <div class="flex space-x-1">
                                    <button onclick="openClientModal('${client.id}')" class="p-1.5 text-slate-400 hover:text-slate-700 rounded-lg">
                                        <i data-lucide="pencil" class="w-4 h-4"></i>
                                    </button>
                                </div>
                            </div>
                            <h4 class="font-bold text-slate-900 mt-3">${client.name}</h4>
                            <p class="text-xs text-slate-500 mt-1 flex items-center gap-1.5">
                                <i data-lucide="map-pin" class="w-3.5 h-3.5 flex-shrink-0"></i>
                                <span>${client.address}</span>
                            </p>
                            ${client.email ? `
                            <p class="text-xs text-slate-500 mt-1 flex items-center gap-1.5">
                                <i data-lucide="mail" class="w-3.5 h-3.5 flex-shrink-0"></i>
                                <span>${client.email}</span>
                            </p>` : ''}
                            ${client.siret ? `
                            <p class="text-[11px] font-mono text-slate-400 mt-2">SIRET : ${client.siret}</p>` : ''}
                        </div>

                        <div class="mt-4 pt-3 border-t border-slate-100 flex items-center justify-between text-xs">
                            <span class="text-slate-500">${clientInvoices.length} facture(s)</span>
                            <span class="font-bold text-slate-900">${formatCurrency(totalBilled)}</span>
                        </div>
                    </div>
                `;
            }).join('');
            lucide.createIcons();
        };

        window.openClientModal = function(id = null) {
            const searchInput = document.getElementById('client-rne-search');
            const resultsBox = document.getElementById('client-rne-results');
            if (searchInput) searchInput.value = '';
            if (resultsBox) resultsBox.classList.add('hidden');

            if (id) {
                const client = state.clients.find(c => c.id === id);
                if (!client) return;
                document.getElementById('client-modal-title').textContent = 'Modifier le client';
                document.getElementById('cli-id').value = client.id;
                document.getElementById('cli-name').value = client.name;
                document.getElementById('cli-email').value = client.email || '';
                document.getElementById('cli-siret').value = client.siret || '';
                document.getElementById('cli-address').value = client.address;
            } else {
                document.getElementById('client-modal-title').textContent = 'Nouveau Client';
                document.getElementById('cli-id').value = '';
                document.getElementById('client-form').reset();
            }
            document.getElementById('client-modal').classList.remove('hidden');
            document.getElementById('client-modal').classList.add('flex');
            lucide.createIcons();
        };

        window.closeClientModal = function() {
            document.getElementById('client-modal').classList.add('hidden');
            document.getElementById('client-modal').classList.remove('flex');
        };

        window.saveClient = async function(e) {
            e.preventDefault();
            const existingId = document.getElementById('cli-id').value;
            const clientId = existingId || 'cli-' + Date.now();
            const clientData = {
                id: clientId,
                name: document.getElementById('cli-name').value.trim(),
                email: document.getElementById('cli-email').value.trim(),
                siret: document.getElementById('cli-siret').value.trim(),
                address: document.getElementById('cli-address').value.trim()
            };

            if (currentUser && db) {
                try {
                    await setDoc(doc(db, 'artifacts', appId, 'users', currentUser.uid, 'clients', clientId), clientData);
                    showToast(existingId ? 'Client mis à jour !' : 'Nouveau client ajouté !');
                } catch (err) {
                    console.error("Erreur sauvegarde client:", err);
                    showToast('Erreur lors de la sauvegarde.');
                    return;
                }
            } else {
                const idx = state.clients.findIndex(c => c.id === clientId);
                if (idx >= 0) state.clients[idx] = clientData;
                else state.clients.push(clientData);
                refreshAll();
                showToast('Client enregistré localement.');
            }

            closeClientModal();
            if (!document.getElementById('invoice-modal').classList.contains('hidden')) {
                populateClientSelect(clientId);
            }
        };

        // =========================================================================
        // PARAMÈTRES DE LA MICRO-ENTREPRISE
        // =========================================================================
        function loadSettingsForm() {
            document.getElementById('set-name').value = state.settings.name || '';
            document.getElementById('set-siret').value = state.settings.siret || '';
            document.getElementById('set-address').value = state.settings.address || '';
            document.getElementById('set-email').value = state.settings.email || '';
            document.getElementById('set-phone').value = state.settings.phone || '';
            document.getElementById('set-activity').value = state.settings.activity || 'BNC';
            document.getElementById('set-urssaf').value = state.settings.urssafRate ?? 24.6;
            document.getElementById('set-iban').value = state.settings.iban || '';
            document.getElementById('set-tva-exempt').checked = state.settings.tvaExempt !== false;
        }

        window.saveSettings = async function(e) {
            e.preventDefault();
            const updatedSettings = {
                name: document.getElementById('set-name').value.trim(),
                siret: document.getElementById('set-siret').value.trim(),
                address: document.getElementById('set-address').value.trim(),
                email: document.getElementById('set-email').value.trim(),
                phone: document.getElementById('set-phone').value.trim(),
                activity: document.getElementById('set-activity').value,
                urssafRate: parseFloat(document.getElementById('set-urssaf').value) || 24.6,
                iban: document.getElementById('set-iban').value.trim(),
                tvaExempt: document.getElementById('set-tva-exempt').checked
            };

            state.settings = updatedSettings;
            if (currentUser && db) {
                try {
                    await setDoc(doc(db, 'artifacts', appId, 'users', currentUser.uid, 'settings', 'profile'), updatedSettings);
                    showToast('Paramètres enregistrés dans le cloud !');
                } catch (err) {
                    console.error("Erreur sauvegarde paramètres:", err);
                    showToast('Erreur lors de la sauvegarde.');
                }
            } else {
                refreshAll();
                showToast('Paramètres enregistrés.');
            }
        };

        // =========================================================================
        // APERÇU PDF & CONVERSION DEVIS -> FACTURE
        // =========================================================================
        window.openPreviewModal = function(id) {
            const docItem = state.invoices.find(d => d.id === id);
            if (!docItem) return;
            state.previewDocId = id;

            const client = getClientById(docItem.clientId);
            const total = getDocTotal(docItem);

            document.getElementById('prev-company-name').textContent = state.settings.name;
            document.getElementById('prev-company-address').textContent = state.settings.address;
            document.getElementById('prev-company-siret').textContent = `SIRET : ${state.settings.siret}`;
            document.getElementById('prev-company-contact').textContent = [state.settings.email, state.settings.phone].filter(Boolean).join(' • ');

            document.getElementById('prev-doc-type').textContent = docItem.type;
            document.getElementById('prev-doc-number').textContent = docItem.number;
            document.getElementById('prev-doc-date').textContent = formatDate(docItem.date);
            document.getElementById('prev-doc-due').textContent = formatDate(docItem.dueDate);

            document.getElementById('prev-client-name').textContent = client.name;
            document.getElementById('prev-client-address').textContent = client.address;
            document.getElementById('prev-client-siret').textContent = client.siret ? `SIRET : ${client.siret}` : '';

            document.getElementById('prev-lines').innerHTML = (docItem.lines || []).map(line => `
                <tr>
                    <td class="py-3 text-slate-800">${line.desc}</td>
                    <td class="py-3 text-center text-slate-600">${line.qty}</td>
                    <td class="py-3 text-right text-slate-600">${formatCurrency(line.price)}</td>
                    <td class="py-3 text-right font-semibold text-slate-900">${formatCurrency(line.qty * line.price)}</td>
                </tr>
            `).join('');

            document.getElementById('prev-tva-mention').style.display = state.settings.tvaExempt ? 'inline-block' : 'none';
            document.getElementById('prev-payment-info').textContent = `Règlement par ${docItem.paymentMethod || 'virement bancaire'}.`;
            document.getElementById('prev-iban').textContent = state.settings.iban ? `IBAN : ${state.settings.iban}` : '';
            document.getElementById('prev-notes').textContent = docItem.notes || '';

            document.getElementById('prev-total-ht').textContent = formatCurrency(total);
            document.getElementById('prev-total-ttc').textContent = formatCurrency(total);

            const convertBtn = document.getElementById('btn-convert-quote');
            if (docItem.type === 'DEVIS') convertBtn.classList.remove('hidden');
            else convertBtn.classList.add('hidden');

            document.getElementById('preview-modal').classList.remove('hidden');
            document.getElementById('preview-modal').classList.add('flex');
            lucide.createIcons();
        };

        window.closePreviewModal = function() {
            document.getElementById('preview-modal').classList.add('hidden');
            document.getElementById('preview-modal').classList.remove('flex');
        };

        window.convertQuoteToInvoice = async function() {
            const quote = state.invoices.find(d => d.id === state.previewDocId);
            if (!quote || !currentUser || !db) return;

            const newId = 'doc-' + Date.now();
            const today = new Date();
            const due = new Date();
            due.setDate(today.getDate() + 30);

            const newInvoice = {
                ...quote,
                id: newId,
                type: 'FACTURE',
                number: generateNextNumber('FACTURE'),
                status: 'EN_ATTENTE',
                date: today.toISOString().split('T')[0],
                dueDate: due.toISOString().split('T')[0],
                createdAt: Date.now()
            };

            try {
                await setDoc(doc(db, 'artifacts', appId, 'users', currentUser.uid, 'invoices', newId), newInvoice);
                closePreviewModal();
                showToast(`Devis converti en facture ${newInvoice.number} !`);
            } catch (err) {
                console.error("Erreur conversion devis:", err);
                showToast('Erreur lors de la conversion.');
            }
        };

        // =========================================================================
        // RECHERCHE OFFICIELLE ANNUAIRE DES ENTREPRISES (API GOUV / INSEE / RNE)
        // =========================================================================
        let rneSearchTimeout = null;
        window.rneSearchCache = {};

        window.searchOfficialCompany = function(query, target) {
            clearTimeout(rneSearchTimeout);
            const resultsBox = document.getElementById(`${target}-rne-results`);
            if (!resultsBox) return;

            const trimmed = (query || '').trim();
            if (trimmed.length < 3) {
                resultsBox.classList.add('hidden');
                return;
            }

            resultsBox.innerHTML = `<div class="p-3 text-xs text-slate-500 flex items-center gap-2"><span class="w-2 h-2 rounded-full bg-brand-600 animate-ping"></span>Recherche dans le répertoire officiel...</div>`;
            resultsBox.classList.remove('hidden');

            rneSearchTimeout = setTimeout(async () => {
                try {
                    const url = `https://recherche-entreprises.api.gouv.fr/search?q=${encodeURIComponent(trimmed)}&per_page=6`;
                    const response = await fetch(url);
                    if (!response.ok) throw new Error('Erreur réseau API');
                    const data = await response.json();
                    const results = data.results || [];

                    if (results.length === 0) {
                        resultsBox.innerHTML = `<div class="p-3 text-xs text-slate-500">Aucune entreprise trouvée pour « ${trimmed} ».</div>`;
                        return;
                    }

                    resultsBox.innerHTML = results.map((company, index) => {
                        const siege = company.siege || {};
                        const name = company.nom_complet || company.nom_raison_sociale || 'Entreprise sans nom';
                        const siret = siege.siret || company.siren || '';
                        const address = siege.adresse || [siege.geo_adresse, siege.code_postal, siege.libelle_commune].filter(Boolean).join(' ');
                        const isActive = company.etat_administratif === 'A';
                        const cacheKey = `${target}_${index}`;

                        window.rneSearchCache[cacheKey] = { name, siret, address };

                        return `
                            <button type="button" onclick="selectOfficialCompany('${cacheKey}', '${target}')" class="w-full text-left p-3 hover:bg-brand-50/70 transition-colors flex flex-col gap-0.5">
                                <div class="flex items-center justify-between gap-2">
                                    <span class="font-semibold text-xs text-slate-900 truncate">${name}</span>
                                    <span class="text-[10px] px-1.5 py-0.5 rounded font-medium flex-shrink-0 ${isActive ? 'bg-emerald-50 text-emerald-700' : 'bg-rose-50 text-rose-700'}">
                                        ${isActive ? 'Active' : 'Fermée'}
                                    </span>
                                </div>
                                <span class="text-[11px] font-mono text-slate-500">SIRET : ${siret}</span>
                                <span class="text-[11px] text-slate-500 truncate">${address}</span>
                            </button>
                        `;
                    }).join('');
                } catch (err) {
                    console.error('Erreur API Recherche Entreprises:', err);
                    resultsBox.innerHTML = `<div class="p-3 text-xs text-rose-600">Impossible de joindre l'annuaire officiel pour le moment.</div>`;
                }
            }, 350);
        };

        window.selectOfficialCompany = function(cacheKey, target) {
            const item = window.rneSearchCache[cacheKey];
            if (!item) return;

            if (target === 'client') {
                document.getElementById('cli-name').value = item.name;
                document.getElementById('cli-siret').value = item.siret;
                document.getElementById('cli-address').value = item.address;
                document.getElementById('client-rne-search').value = '';
                document.getElementById('client-rne-results').classList.add('hidden');
                showToast('Informations du client importées depuis le RNE !');
            } else if (target === 'settings') {
                document.getElementById('set-name').value = item.name;
                document.getElementById('set-siret').value = item.siret;
                document.getElementById('set-address').value = item.address;
                document.getElementById('settings-rne-search').value = '';
                document.getElementById('settings-rne-results').classList.add('hidden');
                showToast('Coordonnées importées ! N\'oubliez pas d\'enregistrer.');
            }
        };

        // Fermer les menus déroulants RNE en cliquant à l'extérieur
        document.addEventListener('click', (e) => {
            ['client', 'settings'].forEach(target => {
                const input = document.getElementById(`${target}-rne-search`);
                const box = document.getElementById(`${target}-rne-results`);
                if (input && box && !input.contains(e.target) && !box.contains(e.target)) {
                    box.classList.add('hidden');
                }
            });
        });

        // =========================================================================
        // INITIALISATION GLOBALE
        // =========================================================================
        function refreshAll() {
            renderDashboard();
            renderInvoicesList();
            renderClientsList();
            lucide.createIcons();
        }

        window.addEventListener('DOMContentLoaded', () => {
            setupPWA();
            loadSettingsForm();
            refreshAll();
            initCloudStorage();
        });
    </script>
</body>
</html>
