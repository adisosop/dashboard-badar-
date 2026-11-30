<!DOCTYPE html>
<html lang="ms-MY" class="h-full bg-gray-50">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Dashboard Digital BADAR - Badan Dakwah dan Kerohanian</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        emerald: {
                            50: '#ecfdf5',
                            100: '#d1fae5',
                            200: '#a7f3d0',
                            500: '#10b981',
                            600: '#059669',
                            700: '#047857',
                            800: '#065f46',
                            900: '#064e3b',
                        },
                        gold: {
                            light: '#fde68a',
                            main: '#f59e0b',
                            dark: '#d97706',
                        }
                    }
                }
            }
        }
    </script>
    <style>
        body { font-family: 'Inter', sans-serif; }
        /* Hide scrollbar for sidebar */
        .no-scrollbar::-webkit-scrollbar { display: none; }
        .no-scrollbar { -ms-overflow-style: none; scrollbar-width: none; }
        /* Animation for modal */
        .modal-fade-in { animation: fadeIn 0.3s ease-out; }
        @keyframes fadeIn { from { opacity: 0; transform: scale(0.95); } to { opacity: 1; transform: scale(1); } }
    </style>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&display=swap" rel="stylesheet">
</head>
<body class="h-full flex flex-col overflow-hidden bg-gray-50">

    <!-- Top Header (Mobile/Desktop visible) -->
    <header class="bg-white shadow-sm z-30 fixed top-0 left-0 right-0 h-16 flex items-center justify-between px-4 md:px-8 border-b border-emerald-100">
        <div class="flex items-center gap-4">
            <!-- Mobile Menu Button -->
            <button id="mobile-menu-btn" class="md:hidden text-emerald-800 hover:text-emerald-600 focus:outline-none">
                <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16"></path></svg>
            </button>
            <div class="flex items-center gap-3">
                <div class="w-10 h-10 rounded-full bg-emerald-700 flex items-center justify-center text-white font-bold text-xl">B</div>
                <h1 class="text-2xl font-bold text-emerald-900">Dashboard <span class="text-gold-main">BADAR</span></h1>
            </div>
        </div>
        <div class="flex items-center gap-4">
            <span id="ajk-status-badge" class="hidden text-xs px-3 py-1 bg-gold-light text-emerald-900 rounded-full font-medium">Mod AJK Aktif</span>
            <button id="login-btn" class="px-5 py-2.5 text-sm font-semibold bg-emerald-700 text-white rounded-full hover:bg-emerald-800 transition duration-150 flex items-center gap-2">
                <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M11 16l-4-4m0 0l4-4m-4 4h14m-5 4v1a3 3 0 01-3 3H6a3 3 0 01-3-3V7a3 3 0 013-3h7a3 3 0 013 3v1"></path></svg>
                Log Masuk AJK
            </button>
            <button id="logout-btn" class="hidden px-5 py-2.5 text-sm font-semibold bg-gray-100 text-emerald-900 rounded-full hover:bg-gray-200 transition duration-150">
                Log Keluar
            </button>
        </div>
    </header>

    <div class="flex flex-1 overflow-hidden pt-16">
        <!-- Sidebar Navigation -->
        <nav id="sidebar" class="fixed inset-y-0 left-0 z-20 w-64 bg-emerald-900 text-emerald-100 transform -translate-x-full md:translate-x-0 transition-transform duration-300 ease-in-out pt-20 px-4 pb-8 overflow-y-auto no-scrollbar">
            <ul class="space-y-2">
                <li><a href="#" onclick="showSection('pengenalan')" class="nav-link flex items-center gap-3 px-4 py-3 rounded-lg hover:bg-emerald-800 transition bg-emerald-700"><svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 12l2-2m0 0l7-7 7 7M5 10v10a1 1 0 001 1h3m10-11l2 2m-2-2v10a1 1 0 01-1 1h-3m-6 0a1 1 0 001-1v-4a1 1 0 011-1h2a1 1 0 011 1v4a1 1 0 001 1m-6 0h6"></path></svg> Pengenalan BADAR</a></li>
                <li><a href="#" onclick="showSection('carta')" class="nav-link flex items-center gap-3 px-4 py-3 rounded-lg hover:bg-emerald-800 transition"><svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 20h5v-2a3 3 0 00-5.356-1.857M17 20H7m10 0v-2c0-.656-.126-1.283-.356-1.857M7 20H2v-2a3 3 0 015.356-1.857M7 20v-2c0-.656.126-1.283.356-1.857m0 0a5.002 5.002 0 019.288 0M15 7a3 3 0 11-6 0 3 3 0 016 0zm6 3a2 2 0 11-4 0 2 2 0 014 0zM7 10a2 2 0 11-4 0 2 2 0 014 0z"></path></svg> Carta Organisasi</a></li>
                <li><a href="#" onclick="showSection('aktiviti')" class="nav-link flex items-center gap-3 px-4 py-3 rounded-lg hover:bg-emerald-800 transition"><svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8 7V3m8 4V3m-9 8h10M5 21h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v12a2 2 0 002 2z"></path></svg> Aktiviti Lajnah</a></li>
                <li><a href="#" onclick="showSection('doa')" class="nav-link flex items-center gap-3 px-4 py-3 rounded-lg hover:bg-emerald-800 transition"><svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 11H5m14 0a2 2 0 012 2v6a2 2 0 01-2 2H5a2 2 0 01-2-2v-6a2 2 0 012-2m14 0V9a2 2 0 00-2-2M5 11V9a2 2 0 012-2m0 0V5a2 2 0 012-2h6a2 2 0 012 2v2M7 7h10"></path></svg> Doa Harian</a></li>
                <li><a href="#" onclick="showSection('zikir')" class="nav-link flex items-center gap-3 px-4 py-3 rounded-lg hover:bg-emerald-800 transition"><svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z"></path></svg> Zikir Harian & Tasbih</a></li>
                <li><a href="#" onclick="showSection('hadis')" class="nav-link flex items-center gap-3 px-4 py-3 rounded-lg hover:bg-emerald-800 transition"><svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 6.253v13m0-13C10.832 5.477 9.246 5 7.5 5S4.168 5.477 3 6.253v13C4.168 18.477 5.754 18 7.5 18s3.332.477 4.5 1.253m0-13C13.168 5.477 14.754 5 16.5 5c1.747 0 3.332.477 4.5 1.253v13C19.832 18.477 18.247 18 16.5 18c-1.746 0-3.332.477-4.5 1.253"></path></svg> 40 Hadis Penghayatan</a></li>
                <li><a href="#" onclick="showSection('sirah')" class="nav-link flex items-center gap-3 px-4 py-3 rounded-lg hover:bg-emerald-800 transition"><svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 6v6h6m0 4a2 2 0 110-4 2 2 0 010 4z"></path></svg> Short Story Sirah</a></li>
            </ul>
            <div class="mt-10 pt-6 border-t border-emerald-700 text-center text-xs text-emerald-300">
                <p>&copy; 2024 BADAR SMA (Agama) Dato' Haji Abu Hassan Haji Sail</p>
                <p class="mt-1">Dibangunkan untuk kemudahan warga BADAR.</p>
            </div>
        </nav>

        <!-- Main Content Area -->
        <main id="main-content" class="flex-1 overflow-y-auto p-4 md:p-8 bg-gray-50 md:ml-64">
            
            <!-- ========================= MODUL 1: PENGENALAN ========================= -->
            <section id="section-pengenalan" class="content-section space-y-8">
                <div class="bg-white p-8 rounded-2xl shadow-lg border-l-4 border-emerald-600">
                    <div class="flex items-center gap-5 mb-6 border-b border-gray-100 pb-5">
                        <div class="bg-emerald-100 text-emerald-800 p-4 rounded-2xl">
                            <svg class="w-8 h-8" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 12l2-2m0 0l7-7 7 7M5 10v10a1 1 0 001 1h3m10-11l2 2m-2-2v10a1 1 0 01-1 1h-3m-6 0a1 1 0 001-1v-4a1 1 0 011-1h2a1 1 0 011 1v4a1 1 0 001 1m-6 0h6"></path></svg>
                        </div>
                        <div>
                            <h2 class="text-3xl font-extrabold text-emerald-900">Pengenalan BADAR</h2>
                            <p class="text-emerald-600 text-lg mt-1">Badan Dakwah dan Kerohanian (BADAR)</p>
                        </div>
                    </div>
                    <div class="grid md:grid-cols-2 gap-10 text-gray-700 leading-relaxed">
                        <div>
                            <h4 class="font-bold text-lg text-emerald-800 mb-3">Latar Belakang</h4>
                            <p>BADAR ditubuhkan sebagai platform utama untuk pelajar menyemarakkan syiar Islam di sekolah. Ia berfungsi sebagai penggerak utama program kerohanian, dakwah, dan kebajikan berasaskan nilai-nilai Al-Quran dan Sunnah.</p>
                            <h4 class="font-bold text-lg text-emerald-800 mt-6 mb-3">Visi</h4>
                            <p>Menjadi pemangkin kepada pembentukan sahsiah pelajar yang berilmu, beriman, dan beramal soleh ke arah kecemerlangan dunia dan akhirat.</p>
                        </div>
                        <div>
                            <h4 class="font-bold text-lg text-emerald-800 mb-3">Objektif Utama</h4>
                            <ul class="list-disc list-inside space-y-2">
                                <li>Meningkatkan kefahaman dan penghayatan agama Islam.</li>
                                <li>Mengeratkan ukhuwah Islamiah dalam kalangan warga sekolah.</li>
                                <li>Membina kepimpinan pelajar yang berintegriti dan berjiwa dakwah.</li>
                                <li>Melatih pelajar menguruskan aktiviti dan program kerohanian.</li>
                            </ul>
                        </div>
                    </div>
                </div>
            </section>

            <!-- ========================= MODUL 2: CARTA ORGANISASI ========================= -->
            <section id="section-carta" class="content-section hidden space-y-8">
                <div class="flex items-center justify-between gap-5 mb-4">
                    <h2 class="text-3xl font-extrabold text-emerald-900">Carta Organisasi HICOM 2024/2025</h2>
                    <div id="ajk-edit-carta" class="hidden">
                        <button onclick="openAjkModal('carta')" class="px-4 py-2 text-sm bg-gold-main text-white rounded-lg hover:bg-gold-dark">Kemaskini Ahli</button>
                    </div>
                </div>
                <!-- Hierarchical Grid -->
                <div class="grid grid-cols-1 md:grid-cols-5 gap-6">
                    <!-- President -->
                    <div class="md:col-start-3 flex justify-center">
                        <div class="hicom-card w-full max-w-xs bg-white p-6 rounded-3xl shadow-xl text-center border border-gold-light relative transform transition hover:scale-105" data-id="p1">
                            <div class="absolute -top-4 left-1/2 -translate-x-1/2 bg-gold-main text-white text-xs px-3 py-1 rounded-full font-bold">PRESIDEN</div>
                            <img src="https://i.pravatar.cc/150?u=ali" alt="Ali" class="w-24 h-24 rounded-full mx-auto mb-4 border-4 border-white ring-2 ring-gold-main/30 shadow-md">
                            <h4 class="text-xl font-bold text-emerald-900">Muhammad Ali Bin Ahmad</h4>
                            <p class="text-emerald-700 font-medium mt-1">5 Al-Farabi</p>
                        </div>
                    </div>

                    <!-- Line separator -->
                    <div class="md:col-span-5 hidden md:block h-8 border-b-2 border-dashed border-emerald-300 relative">
                        <span class="absolute -bottom-3 left-1/2 -translate-x-1/2 w-6 h-6 rounded-full bg-emerald-300"></span>
                    </div>

                    <!-- VPs -->
                    <div class="md:col-span-2 flex justify-center">
                        <div class="hicom-card w-full max-w-xs bg-white p-6 rounded-2xl shadow-lg text-center border border-emerald-100 relative" data-id="p2">
                             <div class="absolute -top-4 left-1/2 -translate-x-1/2 bg-emerald-700 text-white text-xs px-3 py-1 rounded-full font-bold">TIMBALAN PRESIDEN 1</div>
                            <img src="https://i.pravatar.cc/150?u=fatimah" alt="Fatimah" class="w-20 h-20 rounded-full mx-auto mb-4 border-2 border-emerald-100">
                            <h4 class="text-lg font-bold text-emerald-900">Fatimah Az-Zahra Binti Omar</h4>
                            <p class="text-emerald-700 font-medium mt-1">5 Al-Ghazali</p>
                        </div>
                    </div>
                    <div class="md:col-span-2 md:col-start-4 flex justify-center">
                         <div class="hicom-card w-full max-w-xs bg-white p-6 rounded-2xl shadow-lg text-center border border-emerald-100 relative" data-id="p3">
                            <div class="absolute -top-4 left-1/2 -translate-x-1/2 bg-emerald-700 text-white text-xs px-3 py-1 rounded-full font-bold">TIMBALAN PRESIDEN 2</div>
                            <img src="https://i.pravatar.cc/150?u=umar" alt="Umar" class="w-20 h-20 rounded-full mx-auto mb-4 border-2 border-emerald-100">
                            <h4 class="text-lg font-bold text-emerald-900">Umar Bin Abdul Aziz</h4>
                            <p class="text-emerald-700 font-medium mt-1">4 Ibnu Sina</p>
                        </div>
                    </div>

                    <!-- Secretaries & Treasurers -->
                     <div class="md:col-span-1 flex justify-center"><div class="hicom-card w-full bg-white p-4 rounded-xl shadow text-center border border-emerald-50" data-id="p4"><p class="text-xs text-emerald-800 font-bold mb-2">SETIAUSAHA AGUNG</p><img src="https://i.pravatar.cc/150?u=hassan" alt="Hassan" class="w-14 h-14 rounded-full mx-auto mb-2"><p class="font-semibold text-sm text-emerald-900">Hassan Al-Banna</p></div></div>
                     <div class="md:col-span-1 flex justify-center"><div class="hicom-card w-full bg-white p-4 rounded-xl shadow text-center border border-emerald-50" data-id="p5"><p class="text-xs text-emerald-800 font-bold mb-2">PEN. SETIAUSAHA</p><img src="https://i.pravatar.cc/150?u=aminah" alt="Aminah" class="w-14 h-14 rounded-full mx-auto mb-2"><p class="font-semibold text-sm text-emerald-900">Aminah Wudud</p></div></div>
                     <div class="md:col-span-1 md:col-start-4 flex justify-center"><div class="hicom-card w-full bg-white p-4 rounded-xl shadow text-center border border-emerald-50" data-id="p6"><p class="text-xs text-emerald-800 font-bold mb-2">BENDAHARI AGUNG</p><img src="https://i.pravatar.cc/150?u=saleh" alt="Saleh" class="w-14 h-14 rounded-full mx-auto mb-2"><p class="font-semibold text-sm text-emerald-900">Salahuddin Al-Ayyubi</p></div></div>
                     <div class="md:col-span-1 flex justify-center"><div class="hicom-card w-full bg-white p-4 rounded-xl shadow text-center border border-emerald-50" data-id="p7"><p class="text-xs text-emerald-800 font-bold mb-2">PEN. BENDAHARI</p><img src="https://i.pravatar.cc/150?u=mariam" alt="Mariam" class="w-14 h-14 rounded-full mx-auto mb-2"><p class="font-semibold text-sm text-emerald-900">Mariam Al-Imran</p></div></div>
                </div>
                
                 <!-- Lajnah Heads -->
                <h3 class="text-2xl font-bold text-emerald-800 mt-10 mb-5">Ketua-Ketua Lajnah</h3>
                <div class="grid grid-cols-2 sm:grid-cols-4 lg:grid-cols-6 gap-6">
                    <!-- Sample Lajnah Heads -->
                    <div class="hicom-card bg-white p-4 rounded-xl shadow text-center border border-emerald-50" data-id="l1"><p class="text-xs text-gold-dark font-bold mb-3 uppercase tracking-wider">Dakwah & Tarbiah</p><img src="https://i.pravatar.cc/150?u=syamil" alt="Syamil" class="w-16 h-16 rounded-full mx-auto mb-3 border-2 border-emerald-100"><p class="font-semibold text-sm text-emerald-900">Syamil Haqqi</p><p class="text-xs text-gray-600">5 Al-Farabi</p></div>
                    <div class="hicom-card bg-white p-4 rounded-xl shadow text-center border border-emerald-50" data-id="l2"><p class="text-xs text-gold-dark font-bold mb-3 uppercase tracking-wider">Ibadah & Program</p><img src="https://i.pravatar.cc/150?u=husna" alt="Husna" class="w-16 h-16 rounded-full mx-auto mb-3 border-2 border-emerald-100"><p class="font-semibold text-sm text-emerald-900">Nurul Husna</p><p class="text-xs text-gray-600">4 Ibnu Khaldun</p></div>
                    <div class="hicom-card bg-white p-4 rounded-xl shadow text-center border border-emerald-50" data-id="l3"><p class="text-xs text-gold-dark font-bold mb-3 uppercase tracking-wider">Kebajikan & 3K</p><img src="https://i.pravatar.cc/150?u=muaz" alt="Muaz" class="w-16 h-16 rounded-full mx-auto mb-3 border-2 border-emerald-100"><p class="font-semibold text-sm text-emerald-900">Muaz Bin Jabal</p><p class="text-xs text-gray-600">5 Ar-Razi</p></div>
                    <div class="hicom-card bg-white p-4 rounded-xl shadow text-center border border-emerald-50" data-id="l4"><p class="text-xs text-gold-dark font-bold mb-3 uppercase tracking-wider">Multimedia & Publikasi</p><img src="https://i.pravatar.cc/150?u=zikri" alt="Zikri" class="w-16 h-16 rounded-full mx-auto mb-3 border-2 border-emerald-100"><p class="font-semibold text-sm text-emerald-900">Muhammad Zikri</p><p class="text-xs text-gray-600">3 Al-Biruni</p></div>
                    <div class="hicom-card bg-white p-4 rounded-xl shadow text-center border border-emerald-50" data-id="l5"><p class="text-xs text-gold-dark font-bold mb-3 uppercase tracking-wider">Tazkirah & Buletin</p><img src="https://i.pravatar.cc/150?u=sofi" alt="Sofi" class="w-16 h-16 rounded-full mx-auto mb-3 border-2 border-emerald-100"><p class="font-semibold text-sm text-emerald-900">Sofi Al-Jufri</p><p class="text-xs text-gray-600">4 An-Nawawi</p></div>
                    <div class="hicom-card bg-white p-4 rounded-xl shadow text-center border border-emerald-50" data-id="l6"><p class="text-xs text-gold-dark font-bold mb-3 uppercase tracking-wider">Perhubungan Luar</p><img src="https://i.pravatar.cc/150?u=latifah" alt="Latifah" class="w-16 h-16 rounded-full mx-auto mb-3 border-2 border-emerald-100"><p class="font-semibold text-sm text-emerald-900">Latifah Aisyah</p><p class="text-xs text-gray-600">5 Al-Farabi</p></div>
                </div>
            </section>

            <!-- ========================= MODUL 3: AKTIVITI ========================= -->
            <section id="section-aktiviti" class="content-section hidden space-y-8">
                <div class="flex items-center justify-between gap-5 mb-4">
                    <h2 class="text-3xl font-extrabold text-emerald-900">Aktiviti Lajnah & Program Bulanan</h2>
                    <div id="ajk-edit-aktiviti" class="hidden">
                        <button onclick="openAjkModal('aktiviti', 'add')" class="px-4 py-2 text-sm bg-gold-main text-white rounded-lg hover:bg-gold-dark">+ Tambah Aktiviti</button>
                    </div>
                </div>
                
                <!-- Filter Controls -->
                <div class="bg-white p-5 rounded-xl shadow flex items-center gap-4 flex-wrap border border-emerald-100">
                    <span class="text-emerald-900 font-medium">Tapis:</span>
                    <button onclick="filterActivities('Semua')" class="px-4 py-1.5 rounded-full text-sm font-semibold bg-emerald-700 text-white filter-btn active-filter">Semua</button>
                    <button onclick="filterActivities('Dakwah')" class="px-4 py-1.5 rounded-full text-sm font-semibold bg-emerald-100 text-emerald-800 hover:bg-emerald-200 filter-btn">Dakwah</button>
                    <button onclick="filterActivities('Ibadah')" class="px-4 py-1.5 rounded-full text-sm font-semibold bg-emerald-100 text-emerald-800 hover:bg-emerald-200 filter-btn">Ibadah</button>
                    <button onclick="filterActivities('Kebajikan')" class="px-4 py-1.5 rounded-full text-sm font-semibold bg-emerald-100 text-emerald-800 hover:bg-emerald-200 filter-btn">Kebajikan</button>
                    <button onclick="filterActivities('Multimedia')" class="px-4 py-1.5 rounded-full text-sm font-semibold bg-emerald-100 text-emerald-800 hover:bg-emerald-200 filter-btn">Multimedia</button>
                    <button onclick="filterActivities('Umum')" class="px-4 py-1.5 rounded-full text-sm font-semibold bg-emerald-100 text-emerald-800 hover:bg-emerald-200 filter-btn">Umum</button>
                </div>

                <!-- Activities List (Grid) -->
                <div id="aktiviti-container" class="grid grid-cols-1 lg:grid-cols-2 gap-8">
                    <!-- DUMMY DATA will be inserted here by JS -->
                </div>
            </section>

            <!-- ========================= MODUL 4: DOA HARIAN ========================= -->
            <section id="section-doa" class="content-section hidden space-y-8">
                 <div class="flex items-center justify-between gap-5 mb-4">
                    <h2 class="text-3xl font-extrabold text-emerald-900">Koleksi Doa Harian</h2>
                     <div id="ajk-edit-doa" class="hidden">
                        <button onclick="openAjkModal('doa', 'add')" class="px-4 py-2 text-sm bg-gold-main text-white rounded-lg hover:bg-gold-dark">+ Tambah Doa</button>
                    </div>
                 </div>
                <!-- Search Bar -->
                <div class="relative">
                    <input type="text" id="doa-search" placeholder="Cari doa (cth: selepas solat)..." class="w-full pl-12 pr-4 py-4 rounded-xl border border-gray-200 focus:ring-2 focus:ring-emerald-300 focus:border-emerald-500 text-lg">
                    <svg class="w-6 h-6 text-emerald-500 absolute left-4 top-1/2 -translate-y-1/2" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z"></path></svg>
                </div>

                <!-- Doa List Container -->
                <div id="doa-container" class="space-y-6">
                     <!-- DUMMY DATA will be inserted here by JS -->
                </div>
                <div id="no-doa-found" class="hidden text-center py-10 text-gray-500">Tiada doa dijumpai dengan kata kunci tersebut.</div>

            </section>

            <!-- ========================= MODUL 5: ZIKIR & TASBIH ========================= -->
            <section id="section-zikir" class="content-section hidden grid grid-cols-1 xl:grid-cols-3 gap-8">
                 <div class="xl:col-span-2 space-y-8">
                    <h2 class="text-3xl font-extrabold text-emerald-900">Zikir Harian & Tasbih</h2>
                    <div class="bg-white p-8 rounded-2xl shadow-xl border-l-4 border-gold-main space-y-6">
                        <div class="flex items-center gap-6 border-b border-gray-100 pb-5 mb-5">
                            <div class="bg-emerald-100 text-emerald-800 p-4 rounded-2xl">
                                <svg class="w-10 h-10" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z"></path></svg>
                            </div>
                            <h4 class="text-2xl font-bold text-emerald-800">Tasbih Digital Interaktif</h4>
                        </div>
                        <div class="grid sm:grid-cols-3 gap-8 text-center items-center">
                             <div class="bg-emerald-50 p-8 rounded-3xl shadow-inner">
                                 <p class="text-emerald-700 font-medium">Kiraan Semasa</p>
                                 <div id="tasbih-count" class="text-7xl font-black text-emerald-900 my-3 tabular-nums">0</div>
                                 <p class="text-emerald-600 text-xs">Klik butang di sebelah kanan</p>
                             </div>
                             <div class="sm:col-span-2 flex flex-col sm:flex-row gap-4">
                                 <button onclick="incrementTasbih()" class="flex-1 h-32 flex items-center justify-center gap-3 bg-emerald-600 text-white rounded-3xl text-3xl font-bold hover:bg-emerald-700 transform active:scale-95 transition duration-100 shadow-lg">
                                     <svg class="w-10 h-10" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 4v16m8-8H4"></path></svg>
                                     Kira
                                 </button>
                                 <button onclick="resetTasbih()" class="w-24 h-32 flex items-center justify-center bg-gray-100 text-emerald-800 rounded-3xl hover:bg-gray-200 transition shadow">
                                     <svg class="w-7 h-7" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 4v5h.582m15.356 2A8.001 8.001 0 004.582 9m0 0H9m11 11v-5h-.581m0 0a8.003 8.003 0 01-15.357-2m15.357 2H15"></path></svg>
                                 </button>
                             </div>
                        </div>
                         <p class="text-xs text-gray-500 italic mt-6 text-center">Gunakan tasbih ini untuk membaca zikir harian anda. Tekan ruang kosong skrin untuk klik "Kira" dengan lebih mudah (juga berfungsi pada telefon).</p>
                    </div>
                 </div>
                 <div class="space-y-6">
                     <h3 class="text-xl font-bold text-emerald-800 mt-5 mb-5">Zikir Pilihan</h3>
                     <div class="bg-white p-5 rounded-xl shadow space-y-5 border border-emerald-50">
                        <p class="font-semibold text-emerald-900">Zikir 1: SubhanAllah Wa Bihamdihi</p>
                        <p class="font-semibold text-emerald-900">Zikir 2: Astaghfirullah</p>
                        <p class="font-semibold text-emerald-900">Zikir 3: La ilaha illallah</p>
                         <p class="font-semibold text-emerald-900">Zikir 4: Allahumma Salli 'ala Muhammad</p>
                         <p class="font-semibold text-emerald-900">Zikir 5: Hasbunallah Wa Ni'mal Wakil</p>
                         <p class="text-sm text-emerald-600 pt-3 border-t border-gray-100">Amalkan zikir-zikir ini setiap hari, sekurang-kurangnya 100 kali sehari setiap satu.</p>
                    </div>
                 </div>
            </section>

            <!-- ========================= MODUL 6: 40 HADIS ========================= -->
            <section id="section-hadis" class="content-section hidden space-y-8">
                <div class="flex items-center justify-between gap-5 mb-4">
                    <h2 class="text-3xl font-extrabold text-emerald-900">40 Hadis Penghayatan Pilihan</h2>
                    <div id="ajk-edit-hadis" class="hidden">
                        <button onclick="openAjkModal('hadis', 'add')" class="px-4 py-2 text-sm bg-gold-main text-white rounded-lg hover:bg-gold-dark">+ Tambah Hadis</button>
                    </div>
                 </div>
                <p class="text-gray-600 text-lg leading-relaxed">Koleksi 40 Hadis Nabi SAW sebagai panduan amalan dan akhlak harian. Klik pada kad untuk melihat perincian dan pengajaran.</p>
                <div id="hadis-container" class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-6">
                    <!-- DUMMY DATA will be inserted here by JS -->
                </div>
            </section>

            <!-- ========================= MODUL 7: SIRAH NABAWIYAH ========================= -->
            <section id="section-sirah" class="content-section hidden space-y-8">
                <div class="flex items-center justify-between gap-5 mb-4">
                    <h2 class="text-3xl font-extrabold text-emerald-900">Short Story Sirah: Teladan Rasulullah</h2>
                    <div id="ajk-edit-sirah" class="hidden">
                        <button onclick="openAjkModal('sirah', 'add')" class="px-4 py-2 text-sm bg-gold-main text-white rounded-lg hover:bg-gold-dark">+ Tambah Kisah</button>
                    </div>
                 </div>
                <p class="text-gray-600 text-lg leading-relaxed">Kisah-kisah pendek penuh teladan daripada kehidupan Nabi Muhammad SAW dan para sahabat untuk kita hayati.</p>
                 <div id="sirah-container" class="grid grid-cols-1 md:grid-cols-3 gap-8">
                    <!-- DUMMY DATA will be inserted here by JS -->
                </div>
            </section>

        </main>
    </div>

    <!-- ========================= GLOBAL MODAL (For Detail View & AJK Edit) ========================= -->
    <div id="global-modal" class="fixed inset-0 z-50 hidden overflow-y-auto bg-gray-900/50 backdrop-blur-sm p-4 transition-opacity duration-300 ease-out" aria-labelledby="modal-title" role="dialog" aria-modal="true">
        <div class="flex min-h-full items-center justify-center">
            <div id="modal-content" class="relative transform rounded-2xl bg-white shadow-2xl transition-all sm:my-8 sm:w-full sm:max-w-3xl p-6 md:p-10 modal-fade-in max-h-[90vh] overflow-y-auto no-scrollbar">
                <button onclick="closeGlobalModal()" class="absolute top-5 right-5 text-gray-400 hover:text-gray-600 focus:outline-none">
                    <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"></path></svg>
                </button>
                <div id="modal-dynamic-content">
                    <!-- Content injected by JS -->
                </div>
            </div>
        </div>
    </div>


    <!-- ========================= JavaScript ========================= -->
    <script>
        // --- STATE & CONFIG ---
        const sidebar = document.getElementById('sidebar');
        const mainContent = document.getElementById('main-content');
        const mobileMenuBtn = document.getElementById('mobile-menu-btn');
        const navLinks = document.querySelectorAll('.nav-link');
        const contentSections = document.querySelectorAll('.content-section');
        let isAjkLoggedIn = localStorage.getItem('ajk_logged_in') === 'true';
        const DEFAULT_AJK_PASS = 'badar2026';

        // --- TASBIH LOGIC ---
        let tasbihCount = 0;
        const tasbihCountDisplay = document.getElementById('tasbih-count');
        mainContent.addEventListener('click', (e) => {
            if (document.getElementById('section-zikir').classList.contains('active-section')) {
                // Allow clicking anywhere in main content to increment if zikir section is active,
                // BUT NOT when clicking on buttons within that section.
                if (!e.target.closest('button') && !e.target.closest('input') && !e.target.closest('textarea')) {
                    incrementTasbih();
                }
            }
        });

        function incrementTasbih() {
            tasbihCount++;
            tasbihCountDisplay.innerText = tasbihCount;
             // Simple haptic feedback if supported
            if (navigator.vibrate) navigator.vibrate(10);
        }
        function resetTasbih() {
            tasbihCount = 0;
            tasbihCountDisplay.innerText = tasbihCount;
        }


        // --- UI & NAVIGATION ---
        mobileMenuBtn.addEventListener('click', toggleSidebar);
        function toggleSidebar() { sidebar.classList.toggle('-translate-x-full'); }
        function showSection(sectionId) {
            contentSections.forEach(sec => sec.classList.remove('active-section', 'animate-fade-in'));
            const targetSec = document.getElementById('section-' + sectionId);
            targetSec.classList.add('active-section', 'animate-fade-in');
            navLinks.forEach(link => link.classList.remove('bg-emerald-700'));
            event.currentTarget.classList.add('bg-emerald-700');
            if (window.innerWidth < 768) toggleSidebar(); // Auto close sidebar on mobile
            updateAjkVisibility();
        }

        // Initialize sections
        contentSections[0].classList.add('active-section');

        // --- DUMMY DATA ---
        const data = {
            aktiviti: [
                { id: 1, lajnah: 'Dakwah', tajuk: 'Kuliah Maghreb Perdana', tarikh: '15/10/2024', tempat: 'Surau Al-Falah', desc: 'Penceramah jemputan dari UIA. Terbuka kepada semua pelajar & guru.', status: 'Akan Datang' },
                { id: 2, lajnah: 'Ibadah', tajuk: 'Qiyamullail Perdana', tarikh: '27/10/2024', tempat: 'Dewan Utama', desc: 'Program qiamullail, tazkirah, dan solat subuh berjemaah.', status: 'Akan Datang' },
                { id: 3, lajnah: 'Kebajikan', tajuk: 'Ziarah Asnaf & Fakir Miskin', tarikh: '02/11/2024', tempat: 'Kg. Berdekatan', desc: 'Mengedarkan sumbangan barangan dapur kepada keluarga terpilih.', status: 'Akan Datang' },
                 { id: 4, lajnah: 'Multimedia', tajuk: 'Tayangan Filem & Diskusi: Salahuddin', tarikh: '12/11/2024', tempat: 'Audi Visual', desc: 'Tayangan filem epik Islam & sesi perkongsian nilai kepimpinan.', status: 'Akan Datang' },
                { id: 5, lajnah: 'Umum', tajuk: 'Majlis Pelancaran Bulan Dakwah', tarikh: '01/10/2024', tempat: 'Perhimpunan Pagi', desc: 'Disempurnakan oleh Pengetua. Pelbagai aktiviti menarik diumumkan.', status: 'Selesai' }
            ],
            doa: [
                { id: 1, tajuk: 'Doa Selepas Solat Fardu', arab: 'اللَّهُمَّ أَعِنِّي عَلَى ذِكْرِكَ وَشُكْرِكَ وَحُسْنِ عِبَادَتِكَ', rumi: 'Allahumma a\'inni ala zikrika wa shukrika wa husni 'ibadatika', terjemahan: 'Ya Allah, tolonglah daku untuk mengingati-Mu, bersyukur kepada-Mu, dan memperelokkan ibadat kepada-Mu.' },
                { id: 2, tajuk: 'Doa Masuk Tandas', arab: 'بِسْمِ اللهِ اللَّهُمَّ إِنِّي أَعُوذُ بِكَ مِنَ الْخُبُثِ وَالْخَبَائِثِ', rumi: 'Bismillahi Allahumma inni a\'uzu bika minal khubuthi wal khabaithi', terjemahan: 'Dengan nama Allah. Ya Allah, sesungguhnya aku berlindung dengan-Mu daripada syaitan jantan dan syaitan betina.' },
                 { id: 3, tajuk: 'Doa Keluar Tandas', arab: 'غُفْرَانَكَ الْحَمْدُ لِلَّهِ الَّذِي أَذْهَبَ عَنِّي الْأَذَى وَعَافَانِي', rumi: 'Ghufranaka. Alhamdulillahi alladzi azhaba 'annil aza wa 'afani', terjemahan: 'Aku memohon keampunan-Mu. Segala puji bagi Allah yang telah menghilangkan penyakit dariku dan menyembuhkanku.' },
                { id: 4, tajuk: 'Doa Sebelum Makan', arab: 'اللَّهُمَّ بَارِكْ لَنَا فِيمَا رَزَقْتَنَا وَقِنَا عَذَابَ النَّارِ', rumi: 'Allahumma barik lana fima razaqtana wa qina 'azabannar', terjemahan: 'Ya Allah, berkatilah kami pada rezeki yang telah Engkau kurniakan kepada kami dan peliharalah kami daripada azab neraka.' },
            ],
            hadis: [
                { id: 1, tajuk: 'Hadis 1: Niat', hadis: 'إِنَّمَا الأَعْمَالُ بِالنِّيَّاتِ', terjemahan: 'Sesungguhnya setiap amalan itu bergantung pada niatnya...', pengajaran: 'Pentingnya keikhlasan dalam melakukan sesuatu perkara kerana Allah SWT.' },
                { id: 2, tajuk: 'Hadis 2: Iman & Cabang', hadis: 'الْإِيمَانُ بِضْعٌ وَسَبْعُونَ شُعْبَةً...', terjemahan: 'Iman mempunyai tujuh puluh lebih cabang...', pengajaran: 'Iman bukan sahaja di hati, tetapi dizahirkan melalui perbuatan baik & akhlak.' },
                 { id: 3, tajuk: 'Hadis 3: Kebersihan', hadis: 'الطُّهُورُ شَطْرُ الْإِيمَانِ', terjemahan: 'Kebersihan itu sebahagian daripada iman.', pengajaran: 'Islam amat mementingkan kebersihan diri, pakaian, dan persekitaran.' },
                { id: 4, tajuk: 'Hadis 4: Berkata Baik', hadis: 'مَنْ كَانَ يُؤْمِنُ بِاللَّهِ وَالْيَوْمِ الْآخِرِ فَلْيَقُلْ خَيْرًا أَوْ لِيَصْمُتْ', terjemahan: 'Barangsiapa yang beriman kepada Allah & hari akhir, hendaklah dia berkata baik atau diam.', pengajaran: 'Jaga lisan daripada menyakiti orang lain atau melakukan dosa.' },
                { id: 5, tajuk: 'Hadis 5: Menuntut Ilmu', hadis: 'طَلَبُ الْعِلْمِ فَرِيضَةٌ عَلَى كُلِّ مُسْلِمٍ', terjemahan: 'Menuntut ilmu itu wajib ke atas setiap Muslim.', pengajaran: 'Mempelajari agama adalah kewajipan untuk melaksanakan perintah Allah dengan betul.' },
            ],
            sirah: [
                { id: 1, tajuk: 'Kisah 1: Kejujuran Nabi SAW', short: 'Muhammad muda digelar Al-Amin (Yang Dipercayai) kerana kejujurannya dalam perniagaan & amanah...', full: 'Kisah bagaimana Baginda SAW memulangkan barang kepada pemiliknya walaupun mereka memusuhinya. Teladan: Kejujuran adalah kunci kepercayaan dan kunci kejayaan di dunia & akhirat.' },
                 { id: 2, tajuk: 'Kisah 2: Kasih Sayang Nabi SAW Terhadap Haiwan', short: 'Rasulullah menegur seorang sahabat yang menyakiti seekor burung...', full: 'Baginda SAW mengajar umatnya untuk menyayangi makhluk Allah. Teladan: Islam melarang kezaliman terhadap haiwan dan menggalakkan belas kasihan kepada semua makhluk.' },
                 { id: 3, tajuk: 'Kisah 3: Semangat Menuntut Ilmu Bilal bin Rabah', short: 'Walaupun pernah menjadi hamba, Bilal tidak pernah berputus asa untuk mempelajari Islam...', full: 'Kisah pengorbanan Bilal untuk mendapatkan ilmu daripada Rasulullah SAW. Teladan: Ilmu agama boleh dituntut oleh sesiapa sahaja tanpa mengira latar belakang. Usaha & kesungguhan adalah kunci.' }
            ]
        };


        // --- MODULE RENDERERS ---
        function renderAktiviti() {
            const container = document.getElementById('aktiviti-container');
            const filtered = currentFilter === 'Semua' ? data.aktiviti : data.aktiviti.filter(a => a.lajnah.includes(currentFilter));
            container.innerHTML = filtered.map(item => `
                <div class="bg-white p-6 rounded-2xl shadow-lg border border-emerald-100 relative group">
                     ${isAjkLoggedIn ? `<button onclick="openAjkModal('aktiviti', 'edit', ${item.id})" class="absolute top-3 right-3 px-3 py-1 bg-emerald-600 text-white text-xs rounded-lg opacity-0 group-hover:opacity-100 transition">Edit</button>` : ''}
                    <div class="flex items-start gap-4">
                        <div class="bg-emerald-100 text-emerald-800 p-3 rounded-xl">
                             <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8 7V3m8 4V3m-9 8h10M5 21h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v12a2 2 0 002 2z"></path></svg>
                        </div>
                         <div class="flex-1">
                            <div class="flex items-center justify-between gap-2 mb-1">
                                <span class="text-xs font-bold text-gold-dark uppercase tracking-wider">${item.lajnah}</span>
                                <span class="text-xs px-3 py-0.5 rounded-full ${item.status === 'Selesai' ? 'bg-green-100 text-green-800' : 'bg-gold-light text-emerald-900'}">${item.status}</span>
                            </div>
                            <h4 class="text-lg font-bold text-emerald-950">${item.tajuk}</h4>
                             <p class="text-emerald-800 font-medium mt-1 text-sm flex items-center gap-2"><svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8 7V3m8 4V3m-9 8h10M5 21h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v12a2 2 0 002 2z"></path></svg> ${item.tarikh} • ${item.tempat}</p>
                             <p class="text-gray-600 mt-3 text-sm">${item.desc}</p>
                        </div>
                    </div>
                </div>
            `).join('');
             document.getElementById('no-aktiviti-found').classList.toggle('hidden', filtered.length > 0);
        }
        let currentFilter = 'Semua';
        function filterActivities(lajnah) {
            currentFilter = lajnah;
            document.querySelectorAll('.filter-btn').forEach(btn => btn.classList.remove('bg-emerald-700', 'text-white', 'active-filter'));
            event.currentTarget.classList.add('bg-emerald-700', 'text-white', 'active-filter');
            renderAktiviti();
        }

        function renderDoa() {
            const container = document.getElementById('doa-container');
            const searchVal = document.getElementById('doa-search').value.toLowerCase();
            const filtered = data.doa.filter(d => d.tajuk.toLowerCase().includes(searchVal) || d.rumi.toLowerCase().includes(searchVal) || d.terjemahan.toLowerCase().includes(searchVal));
            
            container.innerHTML = filtered.map(item => `
                <div class="bg-white p-6 rounded-2xl shadow border border-emerald-50 group relative">
                    ${isAjkLoggedIn ? `<button onclick="openAjkModal('doa', 'edit', ${item.id})" class="absolute top-3 right-3 px-3 py-1 bg-emerald-600 text-white text-xs rounded-lg opacity-0 group-hover:opacity-100 transition">Edit</button>` : ''}
                    <div class="text-right space-y-4">
                        <h4 class="text-xl font-bold text-emerald-950 text-left">${item.tajuk}</h4>
                        <p class="text-3xl text-emerald-800 leading-relaxed font-['Amiri'] text-right">${item.arab}</p>
                        <p class="text-emerald-600 italic text-sm text-left">" ${item.rumi} "</p>
                         <p class="text-gray-700 text-left font-medium border-t border-gray-100 pt-4 mt-4">Erti: ${item.terjemahan}</p>
                    </div>
                </div>
            `).join('');
            document.getElementById('no-doa-found').classList.toggle('hidden', filtered.length > 0);
        }
        document.getElementById('doa-search').addEventListener('input', renderDoa);

        function renderHadis() {
            const container = document.getElementById('hadis-container');
            container.innerHTML = data.hadis.map(item => `
                <div onclick="showHadisDetail(${item.id})" class="bg-white p-6 rounded-2xl shadow border border-emerald-50 cursor-pointer hover:shadow-lg transition duration-150 group relative">
                     ${isAjkLoggedIn ? `<button onclick="event.stopPropagation(); openAjkModal('hadis', 'edit', ${item.id})" class="absolute top-3 right-3 px-3 py-1 bg-emerald-600 text-white text-xs rounded-lg opacity-0 group-hover:opacity-100 transition">Edit</button>` : ''}
                    <div class="text-center space-y-3">
                         <p class="text-xs font-bold text-gold-dark uppercase tracking-wider">${item.tajuk}</p>
                        <p class="text-2xl text-emerald-800 font-['Amiri'] leading-relaxed">${item.hadis}</p>
                        <p class="text-emerald-600 text-sm pt-3 border-t border-gray-100">Klik untuk lanjut</p>
                    </div>
                </div>
            `).join('');
        }
        function showHadisDetail(id) {
            const item = data.hadis.find(h => h.id === id);
            openGlobalModal(`
                <div class="text-center space-y-6">
                     <p class="text-sm font-bold text-gold-dark uppercase tracking-wider">${item.tajuk}</p>
                    <p class="text-3xl text-emerald-900 font-['Amiri'] leading-relaxed">${item.hadis}</p>
                     <p class="text-emerald-700 italic text-lg pt-4 border-t border-gray-100">" ${item.terjemahan} "</p>
                     <div class="text-left text-gray-700 mt-8 bg-gray-50 p-6 rounded-xl space-y-2">
                        <p class="font-bold text-emerald-900">Pengajaran:</p>
                        <p>${item.pengajaran}</p>
                     </div>
                </div>
            `);
        }

        function renderSirah() {
            const container = document.getElementById('sirah-container');
            container.innerHTML = data.sirah.map(item => `
                <div onclick="showSirahDetail(${item.id})" class="bg-white p-8 rounded-2xl shadow border border-emerald-50 cursor-pointer hover:shadow-xl transition duration-150 group relative">
                     ${isAjkLoggedIn ? `<button onclick="event.stopPropagation(); openAjkModal('sirah', 'edit', ${item.id})" class="absolute top-3 right-3 px-3 py-1 bg-emerald-600 text-white text-xs rounded-lg opacity-0 group-hover:opacity-100 transition">Edit</button>` : ''}
                    <div class="space-y-4">
                         <h4 class="text-2xl font-bold text-emerald-900">${item.tajuk}</h4>
                        <p class="text-gray-600 leading-relaxed line-clamp-3">${item.short}</p>
                        <p class="text-emerald-600 font-semibold pt-4 border-t border-gray-100">Baca Kisah Penuh</p>
                    </div>
                </div>
            `).join('');
        }
         function showSirahDetail(id) {
            const item = data.sirah.find(s => s.id === id);
            openGlobalModal(`
                <div class="space-y-6 text-left">
                    <h4 class="text-3xl font-extrabold text-emerald-900">${item.tajuk}</h4>
                     <div class="prose prose-emerald max-w-none text-gray-700 leading-relaxed text-lg">
                        <p class="font-semibold text-gray-800">${item.short}</p>
                        <p class="mt-6 pt-6 border-t border-gray-100">${item.full}</p>
                    </div>
                </div>
            `);
        }


        // --- AJK EDIT MODAL & LOGIC ---
        const loginBtn = document.getElementById('login-btn');
        const logoutBtn = document.getElementById('logout-btn');
        const ajkStatusBadge = document.getElementById('ajk-status-badge');

        loginBtn.addEventListener('click', handleLogin);
        logoutBtn.addEventListener('click', handleLogout);

        function handleLogin() {
            const pass = prompt("Sila masukkan kata laluan AJK (lalai: badar2026):");
            if (pass === DEFAULT_AJK_PASS) {
                isAjkLoggedIn = true;
                localStorage.setItem('ajk_logged_in', 'true');
                updateAjkVisibility();
                alert("Log masuk berjaya! Mod Suntingan diaktifkan.");
            } else if (pass !== null) {
                alert("Kata laluan salah.");
            }
        }
        function handleLogout() {
            isAjkLoggedIn = false;
            localStorage.removeItem('ajk_logged_in');
            updateAjkVisibility();
            alert("Anda telah log keluar.");
        }

        function updateAjkVisibility() {
             loginBtn.classList.toggle('hidden', isAjkLoggedIn);
             logoutBtn.classList.toggle('hidden', !isAjkLoggedIn);
             ajkStatusBadge.classList.toggle('hidden', !isAjkLoggedIn);
             
             // Show add buttons for logged-in modules
             document.getElementById('ajk-edit-carta').classList.toggle('hidden', !isAjkLoggedIn);
             document.getElementById('ajk-edit-aktiviti').classList.toggle('hidden', !isAjkLoggedIn);
             document.getElementById('ajk-edit-doa').classList.toggle('hidden', !isAjkLoggedIn);
             document.getElementById('ajk-edit-hadis').classList.toggle('hidden', !isAjkLoggedIn);
             document.getElementById('ajk-edit-sirah').classList.toggle('hidden', !isAjkLoggedIn);
             
             // Re-render to show edit buttons on cards
             renderAktiviti(); renderDoa(); renderHadis(); renderSirah();
             // Carta needs re-bind if they are data-driven, but here they are static elements.
             // We can just show the "Kemaskini Ahli" button which is done above.
        }

        // Initialize
        updateAjkVisibility();
        renderAktiviti(); renderDoa(); renderHadis(); renderSirah();


        // --- AJK MODAL FORM HANDLING ---
        const globalModal = document.getElementById('global-modal');
        const modalDynamicContent = document.getElementById('modal-dynamic-content');

        function openGlobalModal(contentHtml) {
            modalDynamicContent.innerHTML = contentHtml;
            globalModal.classList.remove('hidden');
             document.body.classList.add('overflow-hidden');
        }
        function closeGlobalModal() {
            globalModal.classList.add('hidden');
            document.body.classList.remove('overflow-hidden');
            modalDynamicContent.innerHTML = ''; // Clean up
        }
        
        // Close modal when clicking outside content
        globalModal.addEventListener('click', (e) => {
            if (e.target === globalModal) closeGlobalModal();
        });
        // Close modal with Escape key
        document.addEventListener('keydown', (e) => {
            if (e.key === 'Escape' && !globalModal.classList.contains('hidden')) closeGlobalModal();
        });


        function openAjkModal(moduleName, action, itemId) {
            let title = "";
            let fields = [];
            let item = null;

            if (action === 'edit') {
                item = data[moduleName].find(i => i.id === itemId);
                title = `Edit ${moduleName.charAt(0).toUpperCase() + moduleName.slice(1)} ID: ${itemId}`;
            } else {
                title = `Tambah ${moduleName.charAt(0).toUpperCase() + moduleName.slice(1)} Baru`;
            }

            // Define fields based on module
            if (moduleName === 'aktiviti') {
                fields = [ { name: 'lajnah', label: 'Lajnah', type: 'select', options: ['Dakwah', 'Ibadah', 'Kebajikan', 'Multimedia', 'Umum'], value: item?.lajnah || '' }, { name: 'tajuk', label: 'Tajuk Program', type: 'text', value: item?.tajuk || '' }, { name: 'tarikh', label: 'Tarikh', type: 'text', value: item?.tarikh || '' }, { name: 'tempat', label: 'Tempat', type: 'text', value: item?.tempat || '' }, { name: 'desc', label: 'Penerangan Ringkas', type: 'textarea', value: item?.desc || '' }, { name: 'status', label: 'Status', type: 'select', options: ['Akan Datang', 'Selesai'], value: item?.status || '' } ];
            } else if (moduleName === 'doa') {
                fields = [ { name: 'tajuk', label: 'Tajuk Doa', type: 'text', value: item?.tajuk || '' }, { name: 'arab', label: 'Teks Arab', type: 'textarea', value: item?.arab || '' }, { name: 'rumi', label: 'Bacaan Rumi', type: 'textarea', value: item?.rumi || '' }, { name: 'terjemahan', label: 'Terjemahan BM', type: 'textarea', value: item?.terjemahan || '' } ];
            } else if (moduleName === 'hadis') {
                fields = [ { name: 'tajuk', label: 'Tajuk/Rujukan', type: 'text', value: item?.tajuk || '' }, { name: 'hadis', label: 'Teks Hadis (Arab)', type: 'textarea', value: item?.hadis || '' }, { name: 'terjemahan', label: 'Terjemahan', type: 'textarea', value: item?.terjemahan || '' }, { name: 'pengajaran', label: 'Pengajaran/Penghayatan', type: 'textarea', value: item?.pengajaran || '' } ];
            } else if (moduleName === 'sirah') {
                 fields = [ { name: 'tajuk', label: 'Tajuk Kisah', type: 'text', value: item?.tajuk || '' }, { name: 'short', label: 'Ringkasan (Card)', type: 'textarea', value: item?.short || '' }, { name: 'full', label: 'Kisah Penuh (Modal)', type: 'textarea', value: item?.full || '' } ];
            } else if (moduleName === 'carta') {
                 // The carta is complex (heirarchical). For simplicity, I'll just show a message.
                 // A full CRUD for the org chart is beyond the scope of a single-file demo without a DB.
                 openGlobalModal(`
                     <div class="space-y-5">
                         <h4 class="text-2xl font-bold text-emerald-900">Kemaskini Carta Organisasi HICOM</h4>
                         <p class="text-gray-700">Untuk mengemas kini gambar profil, nama, atau jawatan ahli HICOM, sila hubungi Lajnah Multimedia & Publikasi.</p>
                         <p class="text-gray-600 italic text-sm">Suntingan secara langsung melalui dashboard ini untuk carta organisasi memerlukan sambungan pangkalan data (Firebase/SQL) untuk memastikan data kekal & dikongsi bersama.</p>
                     </div>
                 `);
                 return;
            }

            // Build Form HTML
            const formHtml = `
                <form id="ajk-form" onsubmit="handleAjkSubmit(event, '${moduleName}', '${action}', ${itemId || null})" class="space-y-6">
                    <h4 class="text-2xl font-bold text-emerald-900 border-b pb-4">${title}</h4>
                    ${fields.map(field => {
                        if (field.type === 'select') {
                            return `<div><label class="block text-sm font-medium text-emerald-800 mb-1">${field.label}</label><select name="${field.name}" class="w-full p-3 border border-gray-200 rounded-lg" required>${field.options.map(opt => `<option value="${opt}" ${opt === field.value ? 'selected' : ''}>${opt}</option>`).join('')}</select></div>`;
                        } else if (field.type === 'textarea') {
                             return `<div><label class="block text-sm font-medium text-emerald-800 mb-1">${field.label}</label><textarea name="${field.name}" rows="4" class="w-full p-3 border border-gray-200 rounded-lg" required>${field.value}</textarea></div>`;
                        } else {
                            return `<div><label class="block text-sm font-medium text-emerald-800 mb-1">${field.label}</label><input type="text" name="${field.name}" value="${field.value}" class="w-full p-3 border border-gray-200 rounded-lg" required></div>`;
                        }
                    }).join('')}
                    <div class="flex gap-4 pt-6 border-t">
                        <button type="submit" class="flex-1 px-6 py-3 bg-emerald-700 text-white rounded-xl font-semibold hover:bg-emerald-800">Simpan Perubahan</button>
                        ${action === 'edit' ? `<button type="button" onclick="handleAjkDelete('${moduleName}', ${itemId})" class="px-6 py-3 bg-red-100 text-red-800 rounded-xl font-semibold hover:bg-red-200">Padam</button>` : ''}
                    </div>
                    <p class="text-xs text-gray-500 italic">Catatan: Perubahan ini hanya disimpan sementara dalam 'LocalStorage'. Muat semula halaman akan mengembalikan data asal. Untuk penyimpanan kekal, kod perlu disambungkan ke Firebase.</p>
                </form>
            `;
            openGlobalModal(formHtml);
        }

        function handleAjkSubmit(event, moduleName, action, itemId) {
            event.preventDefault();
            const formData = new FormData(event.target);
            const newItem = Object.fromEntries(formData.entries());

            if (action === 'edit') {
                const index = data[moduleName].findIndex(i => i.id === itemId);
                if (index !== -1) {
                    newItem.id = itemId; // Keep original ID
                    data[moduleName][index] = newItem;
                }
            } else {
                 newItem.id = Date.now(); // Generate simple new ID
                 data[moduleName].push(newItem);
            }
            
            // Re-render the specific section
            if (moduleName === 'aktiviti') renderAktiviti();
            else if (moduleName === 'doa') renderDoa();
            else if (moduleName === 'hadis') renderHadis();
            else if (moduleName === 'sirah') renderSirah();

            closeGlobalModal();
            alert(`${moduleName.charAt(0).toUpperCase() + moduleName.slice(1)} berjaya dikemaskini (sementara).`);
             // Note: In a real app, you would send this data to an API/Firebase here.
        }

         function handleAjkDelete(moduleName, itemId) {
            if (!confirm(`Adakah anda pasti untuk memadam ${moduleName.charAt(0).toUpperCase() + moduleName.slice(1)} ID: ${itemId}?`)) return;
            data[moduleName] = data[moduleName].filter(i => i.id !== itemId);
             
            // Re-render the specific section
            if (moduleName === 'aktiviti') renderAktiviti();
            else if (moduleName === 'doa') renderDoa();
            else if (moduleName === 'hadis') renderHadis();
            else if (moduleName === 'sirah') renderSirah();
            
            closeGlobalModal();
             alert(`${moduleName.charAt(0).toUpperCase() + moduleName.slice(1)} berjaya dipadam (sementara).`);
        }
        
        // ----------------------------------------------------------------------------
        // NOTE FOR FUTURE DEVELOPMENT (FIREBASE CONNECTION):
        // To make these changes permanent and shared, you would replace the `data` object
        // and submission functions with calls to Firebase Firestore.
        //
        // E.g., for `handleAjkSubmit`:
        // const db = firebase.firestore();
        // if (action === 'edit') {
        //   await db.collection(moduleName).doc(itemId.toString()).update(newItem);
        // } else {
        //   await db.collection(moduleName).add(newItem);
        // }
        // ----------------------------------------------------------------------------

    </script>
</body>
</html>
