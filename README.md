<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>RJ SHOP OFFICIAL - ERP System</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/js/all.min.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/xlsx/0.18.5/xlsx.full.min.js"></script>
    <link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@300;400;500;600;700&display=swap" rel="stylesheet">
    
    <style>
        body { font-family: 'Plus Jakarta Sans', sans-serif; background-color: #f8fafc; color: #1e293b; }
        .sidebar-transition { transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1); }
        .glass-card { background: white; border: 1px solid #e2e8f0; box-shadow: 0 4px 6px -1px rgb(0 0 0 / 0.1); }
        .status-badge { padding: 4px 10px; border-radius: 9999px; font-size: 11px; font-weight: 700; text-transform: uppercase; }
        #ai-chat-window { display: none; }
        @media print { .no-print { display: none !important; } }
        input, select { border: 1px solid #cbd5e1 !important; transition: border 0.2s; }
        input:focus { border-color: #2563eb !important; outline: none; }
    </style>
</head>
<body class="min-h-screen">

    <!-- LOADING SCREEN -->
    <div id="loader" class="fixed inset-0 z-[9999] bg-white flex flex-col items-center justify-center transition-opacity duration-500">
        <div class="w-16 h-16 border-4 border-blue-600 border-t-transparent rounded-full animate-spin mb-4"></div>
        <h2 class="text-xl font-bold tracking-tighter text-blue-600 uppercase italic">RJ SHOP OFFICIAL</h2>
    </div>

    <!-- TOAST NOTIFICATION -->
    <div id="toast-container" class="fixed top-5 right-5 z-[10000] space-y-2"></div>

    <!-- AI ASSISTANT BUTTON -->
    <button onclick="toggleAIChat()" class="fixed bottom-6 right-6 w-14 h-14 bg-blue-600 text-white rounded-full shadow-2xl z-[100] flex items-center justify-center hover:scale-110 transition-transform">
        <i class="fas fa-robot text-2xl"></i>
    </button>

    <!-- AI CHAT WINDOW -->
    <div id="ai-chat-window" class="fixed bottom-24 right-6 w-80 sm:w-96 h-[500px] bg-white shadow-2xl rounded-3xl z-[100] border border-slate-200 flex flex-col overflow-hidden animate-in slide-in-from-bottom duration-300">
        <div class="p-4 bg-blue-600 text-white flex items-center justify-between">
            <div class="flex items-center gap-2">
                <i class="fas fa-headset"></i>
                <span class="font-bold">RJ Assistant AI</span>
            </div>
            <button onclick="toggleAIChat()"><i class="fas fa-times"></i></button>
        </div>
        <div id="chat-messages" class="flex-1 p-4 overflow-y-auto space-y-4 text-sm bg-slate-50">
            <div class="bg-blue-600 text-white p-3 rounded-2xl rounded-tl-none mr-8">
                Halo Admin! Saya asisten RJ SHOP OFFICIAL. Ada kendala dalam operasional hari ini?
            </div>
        </div>
        <div class="p-4 border-t bg-white flex gap-2">
            <input type="text" id="ai-input" class="flex-1 bg-slate-100 rounded-xl px-4 py-2 text-sm" placeholder="Tulis keluhan atau pertanyaan...">
            <button onclick="askAI()" class="bg-blue-600 text-white w-10 h-10 rounded-xl flex items-center justify-center"><i class="fas fa-paper-plane"></i></button>
        </div>
    </div>

    <!-- LOGIN PAGE -->
    <div id="login-page" class="flex items-center justify-center min-h-screen p-4 bg-slate-50">
        <div class="max-w-md w-full bg-white p-10 rounded-3xl shadow-xl border border-slate-100">
            <div class="text-center mb-8">
                <div class="w-20 h-20 bg-blue-600 text-white rounded-3xl flex items-center justify-center mx-auto mb-4 text-4xl font-bold shadow-lg">RJ</div>
                <h1 class="text-3xl font-black text-slate-800 uppercase tracking-tight">RJ SHOP OFFICIAL</h1>
                <p class="text-slate-400 text-sm mt-2">Enterprise Resource Planning System</p>
            </div>
            <form id="login-form" class="space-y-4">
                <div>
                    <label class="text-xs font-bold text-slate-500 uppercase ml-1">Username</label>
                    <input type="text" id="username" class="w-full px-4 py-3 rounded-xl bg-slate-50 mt-1" value="admin" required>
                </div>
                <div>
                    <label class="text-xs font-bold text-slate-500 uppercase ml-1">Password</label>
                    <input type="password" id="password" class="w-full px-4 py-3 rounded-xl bg-slate-50 mt-1" value="12345" required>
                </div>
                <button type="submit" class="w-full py-4 bg-blue-600 text-white rounded-xl font-bold shadow-lg hover:bg-blue-700 hover:-translate-y-1 transition-all">Masuk Ke Sistem</button>
            </form>
        </div>
    </div>

    <!-- MAIN APP -->
    <div id="main-app" class="hidden flex min-h-screen">
        <!-- SIDEBAR -->
        <aside id="sidebar" class="w-72 bg-white border-r border-slate-200 fixed h-full z-50 sidebar-transition -translate-x-full lg:translate-x-0 overflow-y-auto">
            <div class="p-6">
                <div class="flex items-center gap-3 mb-8">
                    <div class="w-10 h-10 bg-blue-600 text-white rounded-xl flex items-center justify-center font-black">RJ</div>
                    <span class="font-black text-xl tracking-tighter">RJ SHOP</span>
                </div>

                <nav class="space-y-1">
                    <p class="text-[10px] font-bold text-slate-400 uppercase tracking-widest px-4 mb-2">Menu Utama</p>
                    <button onclick="switchView('dashboard')" class="nav-link w-full flex items-center gap-3 px-4 py-3 rounded-xl text-slate-500 hover:bg-slate-50" data-view="dashboard"><i class="fas fa-home w-5"></i> Dashboard</button>
                    <button onclick="switchView('produk')" class="nav-link w-full flex items-center gap-3 px-4 py-3 rounded-xl text-slate-500 hover:bg-slate-50" data-view="produk"><i class="fas fa-tshirt w-5"></i> Katalog & HPP</button>
                    <button onclick="switchView('vendor')" class="nav-link w-full flex items-center gap-3 px-4 py-3 rounded-xl text-slate-500 hover:bg-slate-50" data-view="vendor"><i class="fas fa-truck-ramp-box w-5"></i> Manajemen Vendor</button>
                    <button onclick="switchView('produksi')" class="nav-link w-full flex items-center gap-3 px-4 py-3 rounded-xl text-slate-500 hover:bg-slate-50" data-view="produksi"><i class="fas fa-industry w-5"></i> SPK Produksi</button>
                    <button onclick="switchView('karyawan')" class="nav-link w-full flex items-center gap-3 px-4 py-3 rounded-xl text-slate-500 hover:bg-slate-50" data-view="karyawan"><i class="fas fa-users w-5"></i> Karyawan & Gaji</button>
                    <button onclick="switchView('gudang')" class="nav-link w-full flex items-center gap-3 px-4 py-3 rounded-xl text-slate-500 hover:bg-slate-50" data-view="gudang"><i class="fas fa-box w-5"></i> Stok Gudang</button>
                    <button onclick="switchView('penjualan')" class="nav-link w-full flex items-center gap-3 px-4 py-3 rounded-xl text-slate-500 hover:bg-slate-50" data-view="penjualan"><i class="fas fa-shopping-cart w-5"></i> Penjualan</button>
                    <button onclick="switchView('laporan')" class="nav-link w-full flex items-center gap-3 px-4 py-3 rounded-xl text-slate-500 hover:bg-slate-50" data-view="laporan"><i class="fas fa-chart-line w-5"></i> Laba Rugi</button>
                    
                    <button onclick="toggleAIChat()" class="w-full flex items-center gap-3 px-4 py-3 rounded-xl text-blue-600 bg-blue-50 mt-4 font-bold italic"><i class="fas fa-comment-dots"></i> Tanya AI RJ</button>
                    <button onclick="logout()" class="w-full flex items-center gap-3 px-4 py-3 rounded-xl text-red-500 mt-10 hover:bg-red-50"><i class="fas fa-sign-out-alt w-5"></i> Keluar</button>
                </nav>
            </div>
        </aside>

        <!-- MAIN CONTENT -->
        <main class="flex-1 flex flex-col lg:ml-72 min-w-0">
            <header class="h-16 bg-white/80 backdrop-blur-md border-b sticky top-0 z-40 px-6 flex items-center justify-between no-print">
                <div class="flex items-center gap-4">
                    <button onclick="toggleSidebar()" class="lg:hidden text-slate-600"><i class="fas fa-bars"></i></button>
                    <h2 id="view-title" class="font-black text-slate-700 uppercase tracking-tight">Dashboard</h2>
                </div>
                <div class="flex items-center gap-6">
                    <div id="clock-container" class="text-right hidden sm:block">
                        <div id="real-time-clock" class="font-bold text-blue-600">00:00:00</div>
                        <div id="real-time-date" class="text-[10px] text-slate-400 font-bold uppercase">Kamis, 01 Jan 2024</div>
                    </div>
                </div>
            </header>

            <div id="content-container" class="p-6 max-w-7xl mx-auto w-full">
                <!-- VIEW: DASHBOARD -->
                <section id="view-dashboard" class="space-y-6">
                    <div class="grid grid-cols-1 md:grid-cols-4 gap-4">
                        <div class="glass-card p-6 rounded-3xl border-l-4 border-l-blue-600">
                            <h3 class="text-slate-400 text-[10px] font-black uppercase mb-1">Kas Masuk</h3>
                            <p id="stat-omset" class="text-2xl font-black text-slate-800">Rp 0</p>
                        </div>
                        <div class="glass-card p-6 rounded-3xl border-l-4 border-l-green-600">
                            <h3 class="text-slate-400 text-[10px] font-black uppercase mb-1">Output Produksi</h3>
                            <p id="stat-output" class="text-2xl font-black text-slate-800">0 Pcs</p>
                        </div>
                        <div class="glass-card p-6 rounded-3xl border-l-4 border-l-orange-600">
                            <h3 class="text-slate-400 text-[10px] font-black uppercase mb-1">Stok Tersedia</h3>
                            <p id="stat-stok" class="text-2xl font-black text-slate-800">0 Pcs</p>
                        </div>
                        <div class="glass-card p-6 rounded-3xl border-l-4 border-l-red-600">
                            <h3 class="text-slate-400 text-[10px] font-black uppercase mb-1">Total Karyawan</h3>
                            <p id="stat-karyawan" class="text-2xl font-black text-slate-800">0 Orang</p>
                        </div>
                    </div>
                    
                    <div class="grid grid-cols-1 lg:grid-cols-2 gap-6">
                        <div class="glass-card p-6 rounded-3xl">
                            <div class="flex justify-between items-center mb-6">
                                <h3 class="font-bold">Performa Produksi</h3>
                                <button class="text-blue-600 text-xs font-bold">Detail</button>
                            </div>
                            <canvas id="prodChart" height="200"></canvas>
                        </div>
                        <div class="glass-card p-6 rounded-3xl">
                            <h3 class="font-bold mb-4">Aktivitas Terkini</h3>
                            <div id="recent-activity" class="space-y-4">
                                <!-- Dynamic -->
                            </div>
                        </div>
                    </div>
                </section>

                <!-- VIEW: PRODUK (KATALOG & HPP) -->
                <section id="view-produk" class="hidden space-y-6">
                    <div class="flex flex-col sm:flex-row justify-between items-start sm:items-center gap-4">
                        <div>
                            <h3 class="text-2xl font-black">Katalog & Kalkulator HPP</h3>
                            <p class="text-slate-500 text-sm">Hitung Harga Pokok Produksi secara otomatis.</p>
                        </div>
                        <div class="flex gap-2 w-full sm:w-auto">
                            <button onclick="exportTableToExcel('table-produk', 'KatalogProduk')" class="bg-slate-200 px-4 py-2 rounded-xl text-sm font-bold"><i class="fas fa-download mr-2"></i> Ekspor</button>
                            <button onclick="openModal('modal-produk')" class="bg-blue-600 text-white px-4 py-2 rounded-xl text-sm font-bold flex-1 sm:flex-none"><i class="fas fa-plus mr-2"></i> Produk Baru</button>
                        </div>
                    </div>
                    
                    <div class="glass-card rounded-3xl overflow-hidden">
                        <div class="overflow-x-auto">
                            <table id="table-produk" class="w-full text-left">
                                <thead class="bg-slate-50 border-b">
                                    <tr>
                                        <th class="p-4 text-xs font-bold uppercase text-slate-500">Produk</th>
                                        <th class="p-4 text-xs font-bold uppercase text-slate-500">Rincian HPP (Kain + Upah + DLL)</th>
                                        <th class="p-4 text-xs font-bold uppercase text-slate-500">Total HPP</th>
                                        <th class="p-4 text-xs font-bold uppercase text-slate-500">Harga Jual</th>
                                        <th class="p-4 text-xs font-bold uppercase text-slate-500">Aksi</th>
                                    </tr>
                                </thead>
                                <tbody id="produk-list" class="divide-y"></tbody>
                            </table>
                        </div>
                    </div>
                </section>

                <!-- VIEW: VENDOR -->
                <section id="view-vendor" class="hidden space-y-6">
                    <div class="flex justify-between items-center">
                        <h3 class="text-2xl font-black">Manajemen Vendor</h3>
                        <button onclick="openModal('modal-vendor')" class="bg-blue-600 text-white px-4 py-2 rounded-xl text-sm font-bold"><i class="fas fa-plus mr-2"></i> Tambah Vendor</button>
                    </div>
                    <div id="vendor-grid" class="grid grid-cols-1 md:grid-cols-3 gap-6"></div>
                </section>

                <!-- VIEW: KARYAWAN & GAJI -->
                <section id="view-karyawan" class="hidden space-y-6">
                    <div class="flex flex-col sm:flex-row justify-between items-start sm:items-center gap-4">
                        <h3 class="text-2xl font-black">Karyawan & Payroll</h3>
                        <div class="flex gap-2 w-full sm:w-auto">
                            <input type="month" id="filter-gaji-bulan" class="p-2 rounded-xl text-sm" onchange="renderKaryawan()">
                            <button onclick="exportTableToExcel('table-karyawan', 'LaporanGaji')" class="bg-slate-200 px-4 py-2 rounded-xl text-sm font-bold"><i class="fas fa-download mr-2"></i> Ekspor</button>
                            <button onclick="openModal('modal-karyawan')" class="bg-blue-600 text-white px-4 py-2 rounded-xl text-sm font-bold"><i class="fas fa-user-plus mr-2"></i> Tambah</button>
                        </div>
                    </div>

                    <div class="glass-card p-6 rounded-3xl bg-blue-600 text-white">
                        <h4 class="text-xs font-bold uppercase opacity-80">Total Gaji Bulan Ini</h4>
                        <p id="total-payroll" class="text-3xl font-black">Rp 0</p>
                    </div>

                    <div class="glass-card rounded-3xl overflow-hidden">
                        <div class="overflow-x-auto">
                            <table id="table-karyawan" class="w-full text-left">
                                <thead class="bg-slate-50 border-b">
                                    <tr>
                                        <th class="p-4 text-xs font-bold">KARYAWAN</th>
                                        <th class="p-4 text-xs font-bold">POSISI</th>
                                        <th class="p-4 text-xs font-bold">HASIL KERJA (PCS)</th>
                                        <th class="p-4 text-xs font-bold">UPAH/PCS</th>
                                        <th class="p-4 text-xs font-bold">TOTAL GAJI</th>
                                        <th class="p-4 text-xs font-bold">AKSI</th>
                                    </tr>
                                </thead>
                                <tbody id="karyawan-table-body" class="divide-y"></tbody>
                            </table>
                        </div>
                    </div>
                </section>

                <!-- VIEW: STOK GUDANG -->
                <section id="view-gudang" class="hidden space-y-6">
                    <div class="flex justify-between items-center">
                        <h3 class="text-2xl font-black">Stok Gudang</h3>
                        <button onclick="openModal('modal-stok-manual')" class="bg-blue-600 text-white px-4 py-2 rounded-xl text-sm font-bold"><i class="fas fa-edit mr-2"></i> Koreksi Stok</button>
                    </div>
                    <div class="grid grid-cols-1 md:grid-cols-4 gap-4" id="stok-grid"></div>
                </section>

                <!-- VIEW: PENJUALAN -->
                <section id="view-penjualan" class="hidden space-y-6">
                    <div class="flex justify-between items-center">
                        <h3 class="text-2xl font-black">Sistem Penjualan</h3>
                        <button onclick="openModal('modal-penjualan')" class="bg-green-600 text-white px-4 py-2 rounded-xl text-sm font-bold"><i class="fas fa-cash-register mr-2"></i> Transaksi Baru</button>
                    </div>
                    <div class="glass-card rounded-3xl overflow-hidden">
                        <table class="w-full text-left">
                            <thead class="bg-slate-50 border-b">
                                <tr>
                                    <th class="p-4 text-xs font-bold">TANGGAL</th>
                                    <th class="p-4 text-xs font-bold">PRODUK</th>
                                    <th class="p-4 text-xs font-bold">QTY</th>
                                    <th class="p-4 text-xs font-bold">TOTAL HARGA</th>
                                    <th class="p-4 text-xs font-bold">AKSI</th>
                                </tr>
                            </thead>
                            <tbody id="penjualan-list" class="divide-y"></tbody>
                        </table>
                    </div>
                </section>

                <!-- VIEW: LABA RUGI -->
                <section id="view-laporan" class="hidden space-y-6">
                    <div class="flex flex-col sm:flex-row justify-between items-start sm:items-center gap-4">
                        <h3 class="text-2xl font-black">Laporan Laba Rugi</h3>
                        <div class="flex gap-2">
                            <input type="date" id="filter-lap-mulai" class="p-2 rounded-xl text-sm border">
                            <input type="date" id="filter-lap-sampai" class="p-2 rounded-xl text-sm border">
                            <button onclick="renderLaporan()" class="bg-blue-600 text-white px-4 py-2 rounded-xl text-sm font-bold">Filter</button>
                            <button onclick="exportTableToExcel('table-laporan', 'LabaRugi')" class="bg-slate-200 px-4 py-2 rounded-xl text-sm font-bold">Ekspor</button>
                        </div>
                    </div>

                    <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
                        <div class="glass-card p-8 rounded-3xl bg-green-50 border-green-200">
                            <p class="text-xs font-bold text-green-600 uppercase">Total Pendapatan</p>
                            <p id="lap-pendapatan" class="text-3xl font-black text-green-700">Rp 0</p>
                        </div>
                        <div class="glass-card p-8 rounded-3xl bg-red-50 border-red-200">
                            <p class="text-xs font-bold text-red-600 uppercase">Total Biaya & Gaji</p>
                            <p id="lap-pengeluaran" class="text-3xl font-black text-red-700">Rp 0</p>
                        </div>
                        <div class="glass-card p-8 rounded-3xl bg-blue-50 border-blue-200">
                            <p class="text-xs font-bold text-blue-600 uppercase">Laba Bersih</p>
                            <p id="lap-laba" class="text-3xl font-black text-blue-700">Rp 0</p>
                        </div>
                    </div>

                    <div class="glass-card rounded-3xl overflow-hidden">
                        <table id="table-laporan" class="w-full text-left">
                            <thead class="bg-slate-50 border-b">
                                <tr>
                                    <th class="p-4 font-bold">Kategori</th>
                                    <th class="p-4 font-bold text-right">Nilai</th>
                                </tr>
                            </thead>
                            <tbody id="laporan-body" class="divide-y"></tbody>
                        </table>
                    </div>
                </section>
            </div>
        </main>
    </div>

    <!-- MODALS SECTION (Simplified for clarity) -->
    
    <!-- MODAL PRODUK -->
    <div id="modal-produk" class="fixed inset-0 z-[100] hidden bg-black/50 backdrop-blur-sm flex items-center justify-center p-4">
        <div class="bg-white w-full max-w-xl rounded-3xl p-8 shadow-2xl max-h-[90vh] overflow-y-auto">
            <h3 class="text-2xl font-black mb-2">Produk & Kalkulasi HPP</h3>
            <p class="text-slate-500 text-xs mb-6">HPP = (Biaya Kain + Aksesoris + Upah Produksi + Biaya Operasional)</p>
            <form id="form-produk" class="grid grid-cols-2 gap-4">
                <div class="col-span-2">
                    <label class="text-[10px] font-bold text-slate-400">Nama Produk Jadi</label>
                    <input type="text" id="p_nama" class="w-full p-3 bg-slate-50 rounded-xl" placeholder="Contoh: Kaos Oversize RJ" required>
                </div>
                <div>
                    <label class="text-[10px] font-bold text-slate-400">Biaya Kain /Pcs</label>
                    <input type="number" id="p_kain" class="w-full p-3 bg-slate-50 rounded-xl" value="0" oninput="calcHPP()">
                </div>
                <div>
                    <label class="text-[10px] font-bold text-slate-400">Upah Jahit /Pcs</label>
                    <input type="number" id="p_upah" class="w-full p-3 bg-slate-50 rounded-xl" value="0" oninput="calcHPP()">
                </div>
                <div>
                    <label class="text-[10px] font-bold text-slate-400">Aksesoris/Packing</label>
                    <input type="number" id="p_acc" class="w-full p-3 bg-slate-50 rounded-xl" value="0" oninput="calcHPP()">
                </div>
                <div>
                    <label class="text-[10px] font-bold text-slate-400">Overhead/Lainnya</label>
                    <input type="number" id="p_ovh" class="w-full p-3 bg-slate-50 rounded-xl" value="0" oninput="calcHPP()">
                </div>
                <div class="col-span-2 bg-blue-50 p-4 rounded-2xl flex justify-between items-center border border-blue-100">
                    <span class="font-bold text-blue-600 uppercase text-xs">Total HPP Otomatis</span>
                    <span id="p_hpp_total" class="text-xl font-black text-blue-800">Rp 0</span>
                </div>
                <div class="col-span-2">
                    <label class="text-[10px] font-bold text-slate-400">Harga Jual Toko</label>
                    <input type="number" id="p_jual" class="w-full p-3 bg-blue-600 text-white rounded-xl font-bold" placeholder="Rp" required>
                </div>
                <button type="button" onclick="closeModal('modal-produk')" class="py-3 bg-slate-100 rounded-xl font-bold">Batal</button>
                <button type="submit" class="py-3 bg-blue-600 text-white rounded-xl font-bold">Simpan Produk</button>
            </form>
        </div>
    </div>

    <!-- MODAL PENJUALAN -->
    <div id="modal-penjualan" class="fixed inset-0 z-[100] hidden bg-black/50 backdrop-blur-sm flex items-center justify-center p-4">
        <div class="bg-white w-full max-w-md rounded-3xl p-8 shadow-2xl">
            <h3 class="text-2xl font-black mb-6">Transaksi Penjualan</h3>
            <form id="form-penjualan" class="space-y-4">
                <div>
                    <label class="text-[10px] font-bold">Pilih Produk</label>
                    <select id="sel_produk" class="w-full p-3 bg-slate-50 rounded-xl" onchange="updatePrice()"></select>
                </div>
                <div>
                    <label class="text-[10px] font-bold">Jumlah (Qty)</label>
                    <input type="number" id="sel_qty" class="w-full p-3 bg-slate-50 rounded-xl" value="1" oninput="updatePrice()">
                </div>
                <div class="p-4 bg-green-50 border border-green-100 rounded-2xl flex justify-between items-center">
                    <span class="font-bold text-green-600">TOTAL HARGA</span>
                    <span id="sel_total_view" class="text-xl font-black text-green-700">Rp 0</span>
                </div>
                <div class="flex gap-2">
                    <button type="button" onclick="closeModal('modal-penjualan')" class="flex-1 py-3 bg-slate-100 rounded-xl font-bold">Batal</button>
                    <button type="submit" class="flex-1 py-3 bg-green-600 text-white rounded-xl font-bold">Bayar & Kurangi Stok</button>
                </div>
            </form>
        </div>
    </div>

    <!-- SCRIPT UTAMA -->
    <script>
        const appId = 'rj-shop-official-v2';
        
        // --- DATA STORE (REALTIME EMULATION) ---
        const store = {
            karyawan: JSON.parse(localStorage.getItem(appId + '_karyawan')) || [
                { id: 'K01', nama: 'Agus Penjahit', posisi: 'Penjahit', upah: 7000 },
                { id: 'K02', nama: 'Siska QC', posisi: 'Quality Control', upah: 2000 }
            ],
            produk: JSON.parse(localStorage.getItem(appId + '_produk')) || [
                { id: 'P01', nama: 'T-Shirt Cotton 30s', hpp: 35000, jual: 85000, rincian: {kain: 20000, upah: 7000, acc: 5000, ovh: 3000}, stok: 50 }
            ],
            vendor: JSON.parse(localStorage.getItem(appId + '_vendor')) || [
                { id: 'V01', nama: 'CV Tekstil Jaya', jenis: 'Suplier Kain', kontak: '0812345678' }
            ],
            output: JSON.parse(localStorage.getItem(appId + '_output')) || [],
            penjualan: JSON.parse(localStorage.getItem(appId + '_penjualan')) || [],
            save: function() {
                localStorage.setItem(appId + '_karyawan', JSON.stringify(this.karyawan));
                localStorage.setItem(appId + '_produk', JSON.stringify(this.produk));
                localStorage.setItem(appId + '_vendor', JSON.stringify(this.vendor));
                localStorage.setItem(appId + '_output', JSON.stringify(this.output));
                localStorage.setItem(appId + '_penjualan', JSON.stringify(this.penjualan));
                renderAll();
            }
        };

        // --- AUTH & NAV ---
        document.getElementById('login-form').addEventListener('submit', (e) => {
            e.preventDefault();
            document.getElementById('login-page').classList.add('hidden');
            document.getElementById('main-app').classList.remove('hidden');
            switchView('dashboard');
            initCharts();
            startClock();
        });

        function switchView(v) {
            document.querySelectorAll('section').forEach(s => s.classList.add('hidden'));
            document.getElementById('view-' + v).classList.remove('hidden');
            document.getElementById('view-title').innerText = v === 'laporan' ? 'LABA RUGI' : v.toUpperCase();
            
            document.querySelectorAll('.nav-link').forEach(l => {
                l.classList.remove('bg-blue-600', 'text-white', 'font-bold');
                if(l.dataset.view === v) l.classList.add('bg-blue-600', 'text-white', 'font-bold');
            });
            if(window.innerWidth < 1024) toggleSidebar();
        }

        // --- CORE FUNCTIONS ---
        function renderAll() {
            renderDashboard();
            renderProduk();
            renderKaryawan();
            renderStok();
            renderPenjualan();
            renderLaporan();
            renderVendor();
        }

        function renderDashboard() {
            const omset = store.penjualan.reduce((a, b) => a + b.total, 0);
            const totalOutput = store.output.reduce((a, b) => a + b.qty, 0);
            const totalStok = store.produk.reduce((a, b) => a + b.stok, 0);
            
            document.getElementById('stat-omset').innerText = 'Rp ' + omset.toLocaleString();
            document.getElementById('stat-output').innerText = totalOutput + ' Pcs';
            document.getElementById('stat-stok').innerText = totalStok + ' Pcs';
            document.getElementById('stat-karyawan').innerText = store.karyawan.length + ' Orang';
        }

        function renderProduk() {
            const list = document.getElementById('produk-list');
            const select = document.getElementById('sel_produk');
            list.innerHTML = '';
            select.innerHTML = '<option value="">Pilih Produk...</option>';

            store.produk.forEach((p, idx) => {
                list.innerHTML += `
                    <tr>
                        <td class="p-4 font-bold text-slate-700">${p.nama}</td>
                        <td class="p-4 text-xs text-slate-500">
                            Kain: ${p.rincian.kain.toLocaleString()} | Upah: ${p.rincian.upah.toLocaleString()} | Acc: ${p.rincian.acc.toLocaleString()} | Ovh: ${p.rincian.ovh.toLocaleString()}
                        </td>
                        <td class="p-4 font-bold text-blue-600">Rp ${p.hpp.toLocaleString()}</td>
                        <td class="p-4 font-bold text-green-600">Rp ${p.jual.toLocaleString()}</td>
                        <td class="p-4">
                            <button onclick="editProduk(${idx})" class="text-blue-500 hover:underline text-xs mr-2">Edit</button>
                            <button onclick="hapusProduk(${idx})" class="text-red-500 hover:underline text-xs">Hapus</button>
                        </td>
                    </tr>
                `;
                select.innerHTML += `<option value="${p.id}" data-price="${p.jual}">${p.nama} (Stok: ${p.stok})</option>`;
            });
        }

        function renderKaryawan() {
            const body = document.getElementById('karyawan-table-body');
            body.innerHTML = '';
            let totalPayroll = 0;

            store.karyawan.forEach((k, idx) => {
                // Kalkulasi output per karyawan bulan ini (filter realtime)
                const bulanIni = document.getElementById('filter-gaji-bulan').value || new Date().toISOString().slice(0, 7);
                const outputK = store.output.filter(o => o.karyawanId === k.id && o.tgl.startsWith(bulanIni));
                const totalPcs = outputK.reduce((a, b) => a + b.qty, 0);
                const gaji = totalPcs * k.upah;
                totalPayroll += gaji;

                body.innerHTML += `
                    <tr>
                        <td class="p-4 font-bold">${k.nama}</td>
                        <td class="p-4 text-xs uppercase">${k.posisi}</td>
                        <td class="p-4 font-bold">${totalPcs}</td>
                        <td class="p-4">Rp ${k.upah.toLocaleString()}</td>
                        <td class="p-4 font-black text-blue-600">Rp ${gaji.toLocaleString()}</td>
                        <td class="p-4 flex gap-2">
                             <button onclick="tambahOutput('${k.id}')" class="bg-green-100 text-green-700 p-2 rounded-lg text-[10px] font-bold">+ OUTPUT</button>
                             <button onclick="editKaryawan(${idx})" class="text-slate-400 hover:text-blue-600"><i class="fas fa-edit"></i></button>
                        </td>
                    </tr>
                `;
            });
            document.getElementById('total-payroll').innerText = 'Rp ' + totalPayroll.toLocaleString();
        }

        function renderStok() {
            const grid = document.getElementById('stok-grid');
            grid.innerHTML = '';
            store.produk.forEach(p => {
                const color = p.stok < 10 ? 'border-red-500 bg-red-50' : 'border-slate-200 bg-white';
                grid.innerHTML += `
                    <div class="glass-card p-6 rounded-3xl border-t-4 ${color}">
                        <h4 class="text-xs font-bold text-slate-400 uppercase">${p.nama}</h4>
                        <p class="text-3xl font-black">${p.stok} <span class="text-sm font-normal text-slate-400">Pcs</span></p>
                    </div>
                `;
            });
        }

        function renderPenjualan() {
            const list = document.getElementById('penjualan-list');
            list.innerHTML = '';
            store.penjualan.sort((a,b) => new Date(b.tgl) - new Date(a.tgl)).forEach((s, idx) => {
                list.innerHTML += `
                    <tr>
                        <td class="p-4 text-xs font-mono">${s.tgl}</td>
                        <td class="p-4 font-bold">${s.produk}</td>
                        <td class="p-4">${s.qty}</td>
                        <td class="p-4 font-bold text-green-600">Rp ${s.total.toLocaleString()}</td>
                        <td class="p-4">
                            <button onclick="editJual(${idx})" class="text-blue-500 text-xs mr-2">Edit</button>
                            <button onclick="hapusJual(${idx})" class="text-red-500 text-xs">Hapus</button>
                        </td>
                    </tr>
                `;
            });
        }

        function renderLaporan() {
            const tPendapatan = store.penjualan.reduce((a, b) => a + b.total, 0);
            const tModalProduk = store.penjualan.reduce((a, b) => {
                const prod = store.produk.find(p => p.nama === b.produk);
                return a + (prod ? prod.hpp * b.qty : 0);
            }, 0);
            
            const tGaji = store.output.reduce((a, b) => {
                const k = store.karyawan.find(item => item.id === b.karyawanId);
                return a + (k ? k.upah * b.qty : 0);
            }, 0);

            const totalBiaya = tModalProduk + tGaji;
            const laba = tPendapatan - totalBiaya;

            document.getElementById('lap-pendapatan').innerText = 'Rp ' + tPendapatan.toLocaleString();
            document.getElementById('lap-pengeluaran').innerText = 'Rp ' + totalBiaya.toLocaleString();
            document.getElementById('lap-laba').innerText = 'Rp ' + laba.toLocaleString();

            const body = document.getElementById('laporan-body');
            body.innerHTML = `
                <tr><td class="p-4">Penjualan Kotor</td><td class="p-4 text-right font-bold text-green-600">+ Rp ${tPendapatan.toLocaleString()}</td></tr>
                <tr><td class="p-4">HPP Terjual (Modal Kain & Acc)</td><td class="p-4 text-right text-red-500">- Rp ${tModalProduk.toLocaleString()}</td></tr>
                <tr><td class="p-4">Biaya Gaji Karyawan (Output)</td><td class="p-4 text-right text-red-500">- Rp ${tGaji.toLocaleString()}</td></tr>
                <tr class="bg-blue-50 font-black"><td class="p-4">TOTAL LABA BERSIH</td><td class="p-4 text-right text-blue-600">Rp ${laba.toLocaleString()}</td></tr>
            `;
        }

        function renderVendor() {
            const grid = document.getElementById('vendor-grid');
            grid.innerHTML = '';
            store.vendor.forEach(v => {
                grid.innerHTML += `
                    <div class="glass-card p-6 rounded-3xl">
                        <div class="flex justify-between items-start mb-4">
                            <div class="w-10 h-10 bg-slate-100 rounded-xl flex items-center justify-center"><i class="fas fa-truck text-slate-500"></i></div>
                            <span class="text-[10px] font-bold bg-blue-50 text-blue-600 px-2 py-1 rounded">${v.jenis}</span>
                        </div>
                        <h4 class="font-bold">${v.nama}</h4>
                        <p class="text-xs text-slate-500 mt-1"><i class="fas fa-phone mr-1"></i> ${v.kontak}</p>
                    </div>
                `;
            });
        }

        // --- EVENT HANDLERS ---
        function calcHPP() {
            const kain = parseInt(document.getElementById('p_kain').value) || 0;
            const upah = parseInt(document.getElementById('p_upah').value) || 0;
            const acc = parseInt(document.getElementById('p_acc').value) || 0;
            const ovh = parseInt(document.getElementById('p_ovh').value) || 0;
            const total = kain + upah + acc + ovh;
            document.getElementById('p_hpp_total').innerText = 'Rp ' + total.toLocaleString();
            return total;
        }

        document.getElementById('form-produk').addEventListener('submit', (e) => {
            e.preventDefault();
            const hpp = calcHPP();
            store.produk.push({
                id: 'P' + Date.now(),
                nama: document.getElementById('p_nama').value,
                hpp: hpp,
                jual: parseInt(document.getElementById('p_jual').value),
                rincian: {
                    kain: parseInt(document.getElementById('p_kain').value),
                    upah: parseInt(document.getElementById('p_upah').value),
                    acc: parseInt(document.getElementById('p_acc').value),
                    ovh: parseInt(document.getElementById('p_ovh').value)
                },
                stok: 0
            });
            store.save();
            closeModal('modal-produk');
            showToast('Produk Berhasil Ditambahkan');
        });

        function updatePrice() {
            const select = document.getElementById('sel_produk');
            const qty = document.getElementById('sel_qty').value;
            const price = select.options[select.selectedIndex].dataset.price || 0;
            const total = price * qty;
            document.getElementById('sel_total_view').innerText = 'Rp ' + total.toLocaleString();
        }

        document.getElementById('form-penjualan').addEventListener('submit', (e) => {
            e.preventDefault();
            const pId = document.getElementById('sel_produk').value;
            const qty = parseInt(document.getElementById('sel_qty').value);
            const pIdx = store.produk.findIndex(p => p.id === pId);

            if(pIdx !== -1) {
                if(store.produk[pIdx].stok < qty) {
                    showToast('Stok Tidak Mencukupi!', 'error');
                    return;
                }
                store.produk[pIdx].stok -= qty;
                store.penjualan.push({
                    tgl: new Date().toLocaleString(),
                    produk: store.produk[pIdx].nama,
                    qty: qty,
                    total: store.produk[pIdx].jual * qty
                });
                store.save();
                closeModal('modal-penjualan');
                showToast('Penjualan Berhasil!');
            }
        });

        function tambahOutput(kId) {
            const qty = prompt("Masukkan jumlah hasil kerja (Pcs):");
            if(qty && !isNaN(qty)) {
                store.output.push({
                    karyawanId: kId,
                    qty: parseInt(qty),
                    tgl: new Date().toISOString(),
                    produk: 'Produksi'
                });
                // Tambahkan stok ke produk secara random (simulasi penjahit mengerjakan produk tertentu)
                if(store.produk.length > 0) store.produk[0].stok += parseInt(qty);
                store.save();
                showToast('Output Dicatat & Stok Bertambah');
            }
        }

        // --- UI UTILS ---
        function toggleSidebar() { document.getElementById('sidebar').classList.toggle('-translate-x-full'); }
        function openModal(id) { document.getElementById(id).classList.remove('hidden'); }
        function closeModal(id) { document.getElementById(id).classList.add('hidden'); }
        function toggleAIChat() { const w = document.getElementById('ai-chat-window'); w.style.display = w.style.display === 'flex' ? 'none' : 'flex'; }
        
        function showToast(m, type='success') {
            const t = document.createElement('div');
            t.className = `p-4 rounded-2xl text-white font-bold shadow-2xl ${type==='success'?'bg-green-600':'bg-red-600'} animate-bounce`;
            t.innerText = m;
            document.getElementById('toast-container').appendChild(t);
            setTimeout(() => t.remove(), 3000);
        }

        function exportTableToExcel(tableId, filename) {
            const table = document.getElementById(tableId);
            const wb = XLSX.utils.table_to_book(table);
            XLSX.writeFile(wb, `${filename}_${new Date().toLocaleDateString()}.xlsx`);
        }

        async function askAI() {
            const input = document.getElementById('ai-input');
            const msg = input.value;
            if(!msg) return;

            const chat = document.getElementById('chat-messages');
            chat.innerHTML += `<div class="bg-slate-200 p-3 rounded-2xl rounded-tr-none ml-8 text-slate-700">${msg}</div>`;
            input.value = '';

            try {
                const prompt = `Anda AI RJ, asisten ERP RJ SHOP OFFICIAL. 
                Data Toko: ${store.produk.length} produk, ${store.karyawan.length} karyawan. 
                User bertanya: ${msg}. Jawab profesional sebagai asisten admin.`;

                const response = await fetch(`https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-09-2025:generateContent?key=${apiKey}`, {
                    method: 'POST',
                    headers: { 'Content-Type': 'application/json' },
                    body: JSON.stringify({ contents: [{ parts: [{ text: prompt }] }] })
                });
                const res = await response.json();
                const aiMsg = res.candidates[0].content.parts[0].text;
                chat.innerHTML += `<div class="bg-blue-600 text-white p-3 rounded-2xl rounded-tl-none mr-8">${aiMsg}</div>`;
            } catch(e) {
                chat.innerHTML += `<div class="bg-red-100 text-red-600 p-3 rounded-2xl mr-8 text-xs">Gagal terhubung ke otak AI. Silakan coba lagi.</div>`;
            }
            chat.scrollTop = chat.scrollHeight;
        }

        function startClock() {
            setInterval(() => {
                const now = new Date();
                document.getElementById('real-time-clock').innerText = now.toLocaleTimeString('id-ID');
                document.getElementById('real-time-date').innerText = now.toLocaleDateString('id-ID', {weekday:'long', day:'numeric', month:'long', year:'numeric'});
            }, 1000);
        }

        function initCharts() {
            const ctx = document.getElementById('prodChart').getContext('2d');
            new Chart(ctx, {
                type: 'line',
                data: {
                    labels: ['Sen', 'Sel', 'Rab', 'Kam', 'Jum', 'Sab', 'Min'],
                    datasets: [{
                        label: 'Produksi Selesai (Pcs)',
                        data: [12, 19, 15, 25, 22, 30, 20],
                        borderColor: '#2563eb',
                        backgroundColor: 'rgba(37, 99, 235, 0.1)',
                        fill: true,
                        tension: 0.4
                    }]
                },
                options: { responsive: true, plugins: { legend: { display: false } } }
            });
        }

        function logout() { location.reload(); }

        // Initialize
        window.onload = () => {
            setTimeout(() => {
                document.getElementById('loader').classList.add('opacity-0');
                setTimeout(() => document.getElementById('loader').style.display = 'none', 500);
                renderAll();
            }, 1000);
        };
    </script>
</body>
</html>
