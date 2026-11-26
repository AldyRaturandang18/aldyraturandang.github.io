html
<!DOCTYPE html>
<html lang="id" class="scroll-smooth" data-photo-locked="false">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Aldy Raturandang — Profil Profesional &amp; CV</title>
  <meta name="description" content="Website profil profesional Aldy Raturandang — Mahasiswa Manajemen Universitas Sam Ratulangi dengan pengalaman pelayanan pelanggan (KFC), operasional kasir (POS), dan produksi pengemasan (Aquwar)." />

  <!-- Google Fonts: Inter -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800;900&display=swap" rel="stylesheet" />

  <!-- Tailwind CSS CDN -->
  <script src="https://cdn.tailwindcss.com"></script>

  <!-- Konfigurasi Tailwind CSS -->
  <script>
    tailwind.config = {
      darkMode: 'class',
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'ui-sans-serif', 'system-ui', '-apple-system', 'sans-serif'],
          },
          boxShadow: {
            soft: '0 20px 45px -15px rgba(15, 23, 42, 0.14)',
            card: '0 8px 28px -8px rgba(15, 23, 42, 0.08)',
            glow: '0 0 42px -10px rgba(79, 70, 229, 0.4)',
          },
          keyframes: {
            floatGentle: {
              '0%, 100%': { transform: 'translateY(0px)' },
              '50%': { transform: 'translateY(-6px)' },
            },
          },
          animation: {
            'float-gentle': 'floatGentle 5s ease-in-out infinite',
          },
        },
      },
    };
  </script>
</head>
<body class="font-sans antialiased bg-slate-50 text-slate-800 dark:bg-slate-950 dark:text-slate-100 transition-colors duration-300 selection:bg-indigo-600 selection:text-white overflow-x-hidden">

  <!-- ==================== TOAST NOTIFICATION (PENGGANTI ALERT) ==================== -->
  <div
    id="toastContainer"
    role="status"
    aria-live="polite"
    class="fixed bottom-5 right-5 z-50 flex flex-col gap-2.5 pointer-events-none max-w-xs sm:max-w-sm print:hidden"
  ></div>

  <!-- ==================== TOMBOL KEMBALI KE ATAS ==================== -->
  <button
    id="backToTopBtn"
    type="button"
    aria-label="Kembali ke atas"
    title="Kembali ke atas"
    class="print:hidden fixed bottom-5 left-5 z-40 p-3 rounded-2xl bg-slate-900/90 dark:bg-white/95 text-white dark:text-slate-900 shadow-soft backdrop-blur-md opacity-0 translate-y-4 pointer-events-none transition-all duration-300 hover:scale-105"
  >
    <svg class="w-5 h-5" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2.2">
      <path stroke-linecap="round" stroke-linejoin="round" d="M5 15l7-7 7 7" />
    </svg>
  </button>

  <!-- ==================== MODAL PERMANENKAN FOTO PROFIL (OTOMATIS DIHAPUS SAAT EKSPOR) ==================== -->
  <div
    id="permanentPhotoModal"
    role="dialog"
    aria-modal="true"
    aria-labelledby="modalTitle"
    class="permanent-setup-only hidden fixed inset-0 z-50 flex items-center justify-center p-4 bg-slate-950/70 backdrop-blur-sm print:hidden"
  >
    <div class="w-full max-w-md rounded-3xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 p-6 sm:p-7 shadow-soft space-y-5">
      <div class="flex items-start justify-between gap-3">
        <div>
          <span class="inline-flex items-center gap-1.5 px-2.5 py-1 rounded-full bg-indigo-50 dark:bg-indigo-950 text-indigo-700 dark:text-indigo-300 text-[11px] font-bold">
            Pengaturan 1 Kali Saja
          </span>
          <h3 id="modalTitle" class="text-lg font-extrabold text-slate-900 dark:text-white mt-2">
            Permanenkan Foto Profil
          </h3>
          <p class="text-xs text-slate-500 dark:text-slate-400 mt-1 leading-relaxed">
            Pilih foto <strong>1000448778_2.jpg</strong> sekali saja. Foto akan langsung tersimpan permanen di browser ini, dan Anda dapat mengunduh <strong>file HTML baru</strong> yang fotonya sudah tertanam permanen di dalam kode.
          </p>
        </div>
        <button
          id="closeModalBtn"
          type="button"
          aria-label="Tutup jendela"
          class="p-2 rounded-xl text-slate-400 hover:text-slate-700 dark:hover:text-white hover:bg-slate-100 dark:hover:bg-slate-800 transition-colors"
        >
          <svg class="w-5 h-5" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
            <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
          </svg>
        </button>
      </div>

      <!-- Area Drop / Pilih Foto -->
      <label
        id="modalDropZone"
        for="permanentFileInput"
        class="flex flex-col items-center justify-center gap-3 p-6 rounded-2xl border-2 border-dashed border-slate-300 dark:border-slate-700 hover:border-indigo-500 dark:hover:border-indigo-400 bg-slate-50 dark:bg-slate-950/60 cursor-pointer transition-colors text-center"
      >
        <div class="w-16 h-16 rounded-2xl overflow-hidden bg-slate-200 dark:bg-slate-800 flex items-center justify-center shadow-sm">
          <img id="modalPreviewImg" src="" alt="Pratinjau foto" class="hidden w-full h-full object-cover object-top" />
          <svg id="modalUploadIcon" class="w-7 h-7 text-indigo-600 dark:text-indigo-400" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
            <path stroke-linecap="round" stroke-linejoin="round" d="M4 16l4.586-4.586a2 2 0 012.828 0L16 16m-2-2l1.586-1.586a2 2 0 012.828 0L20 14m-6-6h.01M6 20h12a2 2 0 002-2V6a2 2 0 00-2-2H6a2 2 0 00-2 2v12a2 2 0 002 2z" />
          </svg>
        </div>
        <div>
          <p class="text-sm font-bold text-slate-800 dark:text-slate-100">Klik atau seret foto profil ke sini</p>
          <p id="modalFileStatus" class="text-xs text-slate-500 dark:text-slate-400 mt-0.5">Format JPG / PNG • Disarankan 1000448778_2.jpg</p>
        </div>
        <input id="permanentFileInput" type="file" accept="image/*" class="hidden" />
      </label>

      <!-- Tombol Ekspor Kode HTML Permanen (Aktif setelah foto dipilih) -->
      <div id="exportActionsBox" class="hidden space-y-2.5 pt-1">
        <button
          id="downloadPermanentHtmlBtn"
          type="button"
          class="w-full inline-flex items-center justify-center gap-2 px-4 py-3 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white text-sm font-semibold shadow-sm transition-colors"
        >
          <svg class="w-4 h-4" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
            <path stroke-linecap="round" stroke-linejoin="round" d="M4 16v1a3 3 0 003 3h10a3 3 0 003-3v-1m-4-4l-4 4m0 0l-4-4m4 4V4" />
          </svg>
          <span>Unduh HTML Permanen (Foto Tertanam)</span>
        </button>

        <button
          id="copyPermanentHtmlBtn"
          type="button"
          class="w-full inline-flex items-center justify-center gap-2 px-4 py-2.5 rounded-xl border border-slate-300 dark:border-slate-700 bg-white dark:bg-slate-800 hover:bg-slate-100 dark:hover:bg-slate-700 text-slate-700 dark:text-slate-200 text-xs font-semibold transition-colors"
        >
          <svg class="w-4 h-4" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
            <path stroke-linecap="round" stroke-linejoin="round" d="M8 16H6a2 2 0 01-2-2V6a2 2 0 012-2h8a2 2 0 012 2v2m-6 12h8a2 2 0 002-2v-8a2 2 0 00-2-2h-8a2 2 0 00-2 2v8a2 2 0 002 2z" />
          </svg>
          <span>Salin Kode HTML Permanen</span>
        </button>
      </div>
    </div>
  </div>

  <!-- ==================== NAVIGASI UTAMA (STICKY) ==================== -->
  <header class="sticky top-0 z-40 w-full backdrop-blur-xl bg-white/85 dark:bg-slate-950/85 border-b border-slate-200/80 dark:border-slate-800/80 print:hidden">
    <!-- Progres Bar Scroll -->
    <div class="w-full h-0.5 bg-slate-200/60 dark:bg-slate-800/60 overflow-hidden">
      <div id="scrollProgressBar" class="h-full w-0 bg-gradient-to-r from-indigo-600 via-sky-500 to-emerald-500 transition-all duration-150"></div>
    </div>

    <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="flex items-center justify-between h-16">
        <!-- Brand + Mini Avatar Profil -->
        <a href="#beranda" class="flex items-center gap-3 group focus:outline-none">
          <div class="relative w-10 h-10 rounded-xl overflow-hidden ring-2 ring-slate-200 dark:ring-slate-700 group-hover:ring-indigo-500 transition-all shadow-sm bg-slate-900 shrink-0">
            <img
              id="navAvatarImg"
              src="1000448778_2.jpg"
              alt="Foto profil Aldy Raturandang"
              onerror="handleNavAvatarFallback(this)"
              class="w-full h-full object-cover object-top"
            />
          </div>
          <div class="flex flex-col leading-tight">
            <span class="font-extrabold text-slate-900 dark:text-white text-sm sm:text-base tracking-tight group-hover:text-indigo-600 dark:group-hover:text-indigo-400 transition-colors">
              Aldy Raturandang
            </span>
            <span class="text-[11px] font-medium text-slate-500 dark:text-slate-400 hidden sm:inline">
              Profil Profesional &amp; CV
            </span>
          </div>
        </a>

        <!-- Menu Navigasi Desktop -->
        <nav aria-label="Navigasi utama" class="hidden md:flex items-center gap-1">
          <a href="#beranda" data-nav="beranda" class="nav-link px-3.5 py-2 rounded-xl text-sm font-medium text-slate-600 dark:text-slate-300 hover:text-slate-900 dark:hover:text-white hover:bg-slate-100 dark:hover:bg-slate-800/70 transition-colors">Beranda</a>
          <a href="#tentang" data-nav="tentang" class="nav-link px-3.5 py-2 rounded-xl text-sm font-medium text-slate-600 dark:text-slate-300 hover:text-slate-900 dark:hover:text-white hover:bg-slate-100 dark:hover:bg-slate-800/70 transition-colors">Tentang</a>
          <a href="#pengalaman" data-nav="pengalaman" class="nav-link px-3.5 py-2 rounded-xl text-sm font-medium text-slate-600 dark:text-slate-300 hover:text-slate-900 dark:hover:text-white hover:bg-slate-100 dark:hover:bg-slate-800/70 transition-colors">Pengalaman</a>
          <a href="#pendidikan" data-nav="pendidikan" class="nav-link px-3.5 py-2 rounded-xl text-sm font-medium text-slate-600 dark:text-slate-300 hover:text-slate-900 dark:hover:text-white hover:bg-slate-100 dark:hover:bg-slate-800/70 transition-colors">Pendidikan</a>
          <a href="#kemampuan" data-nav="kemampuan" class="nav-link px-3.5 py-2 rounded-xl text-sm font-medium text-slate-600 dark:text-slate-300 hover:text-slate-900 dark:hover:text-white hover:bg-slate-100 dark:hover:bg-slate-800/70 transition-colors">Kemampuan</a>
          <a href="#kontak" data-nav="kontak" class="nav-link px-3.5 py-2 rounded-xl text-sm font-medium text-slate-600 dark:text-slate-300 hover:text-slate-900 dark:hover:text-white hover:bg-slate-100 dark:hover:bg-slate-800/70 transition-colors">Kontak</a>
        </nav>

        <!-- Tombol Aksi Kanan -->
        <div class="flex items-center gap-2">
          <!-- Toggle Mode Gelap / Terang -->
          <button
            id="themeToggleBtn"
            type="button"
            aria-label="Ubah mode warna"
            title="Ubah mode terang/gelap"
            class="p-2.5 rounded-xl border border-slate-200 dark:border-slate-800 bg-white dark:bg-slate-900 text-slate-600 dark:text-slate-300 hover:bg-slate-100 dark:hover:bg-slate-800 transition-colors"
          >
            <svg class="w-4 h-4 hidden dark:block" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
              <path stroke-linecap="round" stroke-linejoin="round" d="M12 3v1m0 16v1m9-9h-1M4 12H3m15.364 6.364l-.707-.707M6.343 6.343l-.707-.707m12.728 0l-.707.707M6.343 17.657l-.707.707M16 12a4 4 0 11-8 0 4 4 0 018 0z" />
            </svg>
            <svg class="w-4 h-4 block dark:hidden" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
              <path stroke-linecap="round" stroke-linejoin="round" d="M20.354 15.354A9 9 0 018.646 3.646 9.003 9.003 0 0012 21a9.003 9.003 0 008.354-5.646z" />
            </svg>
          </button>

          <!-- Tombol Cetak CV -->
          <button
            id="printCvBtn"
            type="button"
            class="hidden sm:inline-flex items-center gap-2 px-4 py-2 rounded-xl bg-gradient-to-r from-slate-900 to-slate-800 dark:from-white dark:to-slate-200 text-white dark:text-slate-900 text-sm font-semibold hover:opacity-95 transition-all shadow-sm"
          >
            <svg class="w-4 h-4" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
              <path stroke-linecap="round" stroke-linejoin="round" d="M17 17h2a2 2 0 002-2v-4a2 2 0 00-2-2H5a2 2 0 00-2 2v4a2 2 0 002 2h2m2 4h6a2 2 0 002-2v-4a2 2 0 00-2-2H9a2 2 0 00-2 2v4a2 2 0 002 2zm8-12V5a2 2 0 00-2-2H9a2 2 0 00-2 2v4h10z" />
            </svg>
            <span>Cetak CV</span>
          </button>

          <!-- Tombol Menu Mobile -->
          <button
            id="mobileMenuBtn"
            type="button"
            aria-label="Buka menu navigasi"
            aria-expanded="false"
            class="md:hidden p-2.5 rounded-xl border border-slate-200 dark:border-slate-800 bg-white dark:bg-slate-900 text-slate-700 dark:text-slate-200 hover:bg-slate-100 dark:hover:bg-slate-800 transition-colors"
          >
            <svg id="menuOpenIcon" class="w-5 h-5" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
              <path stroke-linecap="round" stroke-linejoin="round" d="M4 6h16M4 12h16M4 18h16" />
            </svg>
            <svg id="menuCloseIcon" class="w-5 h-5 hidden" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
              <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
            </svg>
          </button>
        </div>
      </div>
    </div>

    <!-- Dropdown Menu Mobile -->
    <div id="mobileMenu" class="hidden md:hidden border-t border-slate-200 dark:border-slate-800 bg-white dark:bg-slate-950 px-4 pt-2 pb-4 space-y-1">
      <a href="#beranda" class="mobile-nav-link block px-3.5 py-2.5 rounded-xl text-sm font-medium text-slate-700 dark:text-slate-200 hover:bg-slate-100 dark:hover:bg-slate-800">Beranda</a>
      <a href="#tentang" class="mobile-nav-link block px-3.5 py-2.5 rounded-xl text-sm font-medium text-slate-700 dark:text-slate-200 hover:bg-slate-100 dark:hover:bg-slate-800">Tentang Saya</a>
      <a href="#pengalaman" class="mobile-nav-link block px-3.5 py-2.5 rounded-xl text-sm font-medium text-slate-700 dark:text-slate-200 hover:bg-slate-100 dark:hover:bg-slate-800">Pengalaman Kerja</a>
      <a href="#pendidikan" class="mobile-nav-link block px-3.5 py-2.5 rounded-xl text-sm font-medium text-slate-700 dark:text-slate-200 hover:bg-slate-100 dark:hover:bg-slate-800">Pendidikan</a>
      <a href="#kemampuan" class="mobile-nav-link block px-3.5 py-2.5 rounded-xl text-sm font-medium text-slate-700 dark:text-slate-200 hover:bg-slate-100 dark:hover:bg-slate-800">Kemampuan</a>
      <a href="#kontak" class="mobile-nav-link block px-3.5 py-2.5 rounded-xl text-sm font-medium text-slate-700 dark:text-slate-200 hover:bg-slate-100 dark:hover:bg-slate-800">Kontak</a>
      <div class="pt-2">
        <button
          id="mobilePrintBtn"
          type="button"
          class="w-full inline-flex items-center justify-center gap-2 px-4 py-2.5 rounded-xl bg-slate-900 dark:bg-white text-white dark:text-slate-900 text-sm font-semibold"
        >
          <svg class="w-4 h-4" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
            <path stroke-linecap="round" stroke-linejoin="round" d="M17 17h2a2 2 0 002-2v-4a2 2 0 00-2-2H5a2 2 0 00-2 2v4a2 2 0 002 2h2m2 4h6a2 2 0 002-2v-4a2 2 0 00-2-2H9a2 2 0 00-2 2v4a2 2 0 002 2zm8-12V5a2 2 0 00-2-2H9a2 2 0 00-2 2v4h10z" />
          </svg>
          <span>Cetak / Simpan PDF</span>
        </button>
      </div>
    </div>
  </header>

  <!-- ==================== KONTEN UTAMA ==================== -->
  <main>

    <!-- ==================== HERO SECTION ==================== -->
    <section id="beranda" class="relative overflow-hidden pt-8 pb-16 sm:pt-14 sm:pb-24">
      <!-- Dekorasi Latar Belakang Halus -->
      <div aria-hidden="true" class="pointer-events-none absolute inset-0 -z-10">
        <div class="absolute -top-24 right-0 w-80 h-80 sm:w-[28rem] sm:h-[28rem] rounded-full bg-indigo-500/10 dark:bg-indigo-500/20 blur-3xl"></div>
        <div class="absolute top-1/2 -left-24 w-72 h-72 sm:w-96 sm:h-96 rounded-full bg-sky-400/10 dark:bg-sky-500/15 blur-3xl"></div>
        <div class="absolute bottom-0 right-1/3 w-64 h-64 rounded-full bg-emerald-400/10 dark:bg-emerald-500/10 blur-3xl"></div>
      </div>

      <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-10 lg:gap-12 items-center">

          <!-- Kolom Foto Profil Permanen (Menonjol & Bersih Tanpa Tombol Mengganggu) -->
          <div class="lg:col-span-5 order-1 lg:order-2 flex justify-center">
            <div class="relative w-full max-w-xs sm:max-w-sm">
              <!-- Efek Cahaya Gradien di Belakang Bingkai -->
              <div aria-hidden="true" class="absolute -inset-1.5 rounded-[2rem] bg-gradient-to-tr from-indigo-600 via-sky-500 to-emerald-500 opacity-25 dark:opacity-35 blur-lg"></div>

              <!-- Bingkai Kartu Foto Profil -->
              <div class="group relative rounded-[1.85rem] bg-white dark:bg-slate-900 border border-slate-200/90 dark:border-slate-800 p-3 shadow-soft transition-all duration-300">
                <div class="relative aspect-[4/5] w-full rounded-2xl overflow-hidden bg-slate-900 shadow-inner">
                  <img
                    id="profilePhotoImg"
                    src="1000448778_2.jpg"
                    alt="Foto Profil Aldy Raturandang"
                    onerror="handlePhotoFallback(this)"
                    class="w-full h-full object-cover object-top transition-transform duration-500 group-hover:scale-[1.03]"
                  />

                  <!-- Gradien Elegan di Bawah Foto -->
                  <div aria-hidden="true" class="pointer-events-none absolute inset-x-0 bottom-0 h-28 bg-gradient-to-t from-slate-950/80 via-slate-950/25 to-transparent"></div>

                  <!-- Lencana Verifikasi CV -->
                  <div class="absolute top-3 left-3 inline-flex items-center gap-1.5 px-3 py-1.5 rounded-full bg-slate-950/70 backdrop-blur-md border border-white/15 text-white text-[11px] font-semibold shadow-sm">
                    <span class="w-2 h-2 rounded-full bg-emerald-400"></span>
                    <span>Profil Resmi CV</span>
                  </div>

                  <!-- Nama & Domisili pada Foto -->
                  <div class="absolute bottom-3.5 left-4 right-4 text-white flex items-end justify-between gap-2">
                    <div>
                      <p class="text-sm font-bold leading-tight drop-shadow-sm">Aldy Raturandang</p>
                      <p class="text-[11px] text-slate-200/90 drop-shadow-sm">Manado, Sulawesi Utara</p>
                    </div>
                    <span class="px-2.5 py-1 rounded-lg bg-white/15 backdrop-blur-md border border-white/20 text-[10px] font-semibold text-white">
                      UNSRAT
                    </span>
                  </div>
                </div>

                <!-- Bar Informasi Bawah Bingkai -->
                <div class="pt-3.5 pb-1 px-2 flex items-center justify-between gap-2">
                  <div class="flex items-center gap-2.5 min-w-0">
                    <span class="w-8 h-8 rounded-xl bg-indigo-50 dark:bg-indigo-950/80 text-indigo-600 dark:text-indigo-400 flex items-center justify-center shrink-0">
                      <svg class="w-4 h-4" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z" />
                        <path stroke-linecap="round" stroke-linejoin="round" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z" />
                      </svg>
                    </span>
                    <div class="truncate">
                      <p class="text-xs font-bold text-slate-900 dark:text-white truncate">Wanea Lingkungan IV</p>
                      <p class="text-[11px] text-slate-500 dark:text-slate-400 truncate">Manado, Indonesia</p>
                    </div>
                  </div>
                  <a
                    href="https://instagram.com/aldyjrmya"
                    target="_blank"
                    rel="noopener noreferrer"
                    class="inline-flex items-center gap-1 px-3 py-1.5 rounded-xl bg-slate-100 dark:bg-slate-800 hover:bg-indigo-600 hover:text-white dark:hover:bg-indigo-600 text-xs font-semibold text-slate-700 dark:text-slate-200 transition-colors shrink-0"
                  >
                    <span>@aldyjrmya</span>
                  </a>
                </div>

                <!-- Tombol Setup Permanen (Hanya tampil saat file foto lokal belum ada di Preview; otomatis hilang setelah diekspor) -->
                <div id="sandboxSetupBar" class="permanent-setup-only hidden print:hidden mt-3 pt-3 border-t border-slate-100 dark:border-slate-800">
                  <button
                    id="openPermanentModalBtn"
                    type="button"
                    class="w-full inline-flex items-center justify-center gap-2 px-3.5 py-2.5 rounded-xl bg-indigo-50 dark:bg-indigo-950/70 hover:bg-indigo-600 text-indigo-700 dark:text-indigo-300 hover:text-white text-xs font-bold border border-indigo-200/80 dark:border-indigo-800/70 transition-all"
                  >
                    <svg class="w-4 h-4" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                      <path stroke-linecap="round" stroke-linejoin="round" d="M12 15v2m-6 4h12a2 2 0 002-2v-6a2 2 0 00-2-2H6a2 2 0 00-2 2v6a2 2 0 002 2zm10-10V7a4 4 0 00-8 0v4h8z" />
                    </svg>
                    <span>Pasang &amp; Permanenkan Foto ke HTML</span>
                  </button>
                </div>
              </div>

              <!-- Badge Mengambang Dekoratif (Desktop) -->
              <div class="hidden sm:flex print:hidden animate-float-gentle absolute -left-8 top-12 items-center gap-2.5 px-3.5 py-2.5 rounded-2xl bg-white/95 dark:bg-slate-900/95 border border-slate-200/90 dark:border-slate-700/80 shadow-soft backdrop-blur-md">
                <div class="w-8 h-8 rounded-xl bg-emerald-100 dark:bg-emerald-950 text-emerald-600 dark:text-emerald-400 flex items-center justify-center">
                  <svg class="w-4 h-4" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2.2">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z" />
                  </svg>
                </div>
                <div class="leading-tight">
                  <p class="text-xs font-bold text-slate-900 dark:text-white">POS &amp; Kasir</p>
                  <p class="text-[10px] text-slate-500 dark:text-slate-400">Multi-Posisi KFC</p>
                </div>
              </div>
            </div>
          </div>

          <!-- Kolom Kiri: Identitas, Peran Dinamis & CTA -->
          <div class="lg:col-span-7 order-2 lg:order-1 space-y-6">
            <!-- Status Ketersediaan -->
            <div class="inline-flex items-center gap-2.5 px-4 py-1.5 rounded-full bg-emerald-50 dark:bg-emerald-950/60 border border-emerald-200/90 dark:border-emerald-800/70 text-emerald-700 dark:text-emerald-300 text-xs font-semibold shadow-sm">
              <span class="relative flex h-2.5 w-2.5">
                <span class="animate-ping absolute inline-flex h-full w-full rounded-full bg-emerald-400 opacity-75"></span>
                <span class="relative inline-flex rounded-full h-2.5 w-2.5 bg-emerald-500"></span>
              </span>
              <span>Terbuka untuk Peluang Kerja • Shift &amp; Part-Time</span>
            </div>

            <!-- Nama & Peran -->
            <div class="space-y-3">
              <p class="text-xs sm:text-sm font-bold uppercase tracking-widest text-indigo-600 dark:text-indigo-400">
                Halo, Saya
              </p>
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-black tracking-tight text-slate-900 dark:text-white leading-[1.08]">
                Aldy <span class="bg-gradient-to-r from-indigo-600 via-sky-600 to-emerald-600 dark:from-indigo-400 dark:via-sky-400 dark:to-emerald-400 bg-clip-text text-transparent">Raturandang</span>
              </h1>
              <div class="flex flex-wrap items-center gap-2 pt-1">
                <span class="text-base sm:text-lg font-semibold text-slate-700 dark:text-slate-200">
                  Mahasiswa Manajemen UNSRAT &bull;
                </span>
                <span
                  id="dynamicRoleText"
                  class="inline-flex items-center px-3 py-1 rounded-xl bg-indigo-50 dark:bg-indigo-950/80 border border-indigo-200/80 dark:border-indigo-800/60 text-indigo-700 dark:text-indigo-300 text-sm sm:text-base font-bold transition-opacity duration-300"
                >
                  Pelayanan Pelanggan &amp; Kasir (POS)
                </span>
              </div>
            </div>

            <!-- Ringkasan Singkat -->
            <p class="text-base text-slate-600 dark:text-slate-400 leading-relaxed max-w-2xl">
              Mahasiswa aktif Fakultas Ekonomi dan Bisnis Universitas Sam Ratulangi dengan pengalaman nyata di industri makanan cepat saji (<strong>KFC</strong>) dan produksi pengemasan (<strong>Aquwar</strong>). Terbiasa bekerja dengan target waktu, disiplin menjaga standar kualitas serta higienitas, dan siap berkontribusi secara fleksibel.
            </p>

            <!-- Tombol CTA -->
            <div class="flex flex-wrap items-center gap-3 pt-1 print:hidden">
              <a
                href="#kontak"
                class="inline-flex items-center justify-center gap-2 px-5 py-3 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white font-semibold text-sm transition-all shadow-sm hover:shadow-glow"
              >
                <svg class="w-4 h-4" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M3 8l7.89 5.26a2 2 0 002.22 0L21 8M5 19h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z" />
                </svg>
                <span>Hubungi Saya</span>
              </a>

              <a
                href="https://wa.me/6289517495408?text=Halo%20Aldy%20Raturandang%2C%20saya%20telah%20melihat%20website%20profil%20profesional%20Anda."
                target="_blank"
                rel="noopener noreferrer"
                class="inline-flex items-center justify-center gap-2 px-5 py-3 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white font-semibold text-sm transition-all shadow-sm"
              >
                <svg class="w-4 h-4" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z" />
                </svg>
                <span>Chat WhatsApp</span>
              </a>

              <button
                type="button"
                onclick="copyText('aldyraturandang@gmail.com', 'Alamat email berhasil disalin!')"
                class="inline-flex items-center justify-center gap-2 px-4 py-3 rounded-xl border border-slate-300 dark:border-slate-700 bg-white dark:bg-slate-900 text-slate-700 dark:text-slate-200 hover:bg-slate-100 dark:hover:bg-slate-800 font-semibold text-sm transition-colors"
              >
                <svg class="w-4 h-4" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M8 16H6a2 2 0 01-2-2V6a2 2 0 012-2h8a2 2 0 012 2v2m-6 12h8a2 2 0 002-2v-8a2 2 0 00-2-2h-8a2 2 0 00-2 2v8a2 2 0 002 2z" />
                </svg>
                <span>Salin Email</span>
              </button>
            </div>

            <!-- Sorotan Statistik -->
            <div class="grid grid-cols-3 gap-3 sm:gap-4 pt-5 border-t border-slate-200 dark:border-slate-800">
              <div class="p-3.5 sm:p-4 rounded-2xl bg-white dark:bg-slate-900/90 border border-slate-200/80 dark:border-slate-800 shadow-card hover:border-indigo-300 dark:hover:border-indigo-700 transition-colors">
                <p class="text-xl sm:text-2xl font-black text-slate-900 dark:text-white">2+</p>
                <p class="text-xs text-slate-500 dark:text-slate-400 mt-0.5 leading-snug">Pengalaman Industri</p>
              </div>
              <div class="p-3.5 sm:p-4 rounded-2xl bg-white dark:bg-slate-900/90 border border-slate-200/80 dark:border-slate-800 shadow-card hover:border-indigo-300 dark:hover:border-indigo-700 transition-colors">
                <p class="text-xl sm:text-2xl font-black text-indigo-600 dark:text-indigo-400">4 Posisi</p>
                <p class="text-xs text-slate-500 dark:text-slate-400 mt-0.5 leading-snug">Kasir, Packer, Kitchen, Backup</p>
              </div>
              <div class="p-3.5 sm:p-4 rounded-2xl bg-white dark:bg-slate-900/90 border border-slate-200/80 dark:border-slate-800 shadow-card hover:border-indigo-300 dark:hover:border-indigo-700 transition-colors">
                <p class="text-xl sm:text-2xl font-black text-slate-900 dark:text-white">UNSRAT</p>
                <p class="text-xs text-slate-500 dark:text-slate-400 mt-0.5 leading-snug">S1 Manajemen (Aktif)</p>
              </div>
            </div>
          </div>

        </div>
      </div>
    </section>

    <!-- ==================== TENTANG SAYA & DATA DIRI ==================== -->
    <section id="tentang" class="reveal-section opacity-0 translate-y-6 transition-all duration-700 py-16 sm:py-22 bg-white dark:bg-slate-900/50 border-y border-slate-200/80 dark:border-slate-800/80">
      <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="mb-10 flex flex-col sm:flex-row sm:items-end justify-between gap-3">
          <div>
            <p class="text-xs font-bold uppercase tracking-widest text-indigo-600 dark:text-indigo-400">Ringkasan Profil</p>
            <h2 class="text-2xl sm:text-3xl font-extrabold text-slate-900 dark:text-white mt-1 tracking-tight">Tentang Saya &amp; Data Diri</h2>
          </div>
          <p class="text-xs sm:text-sm text-slate-500 dark:text-slate-400 max-w-md">
            Kombinasi kedisiplinan operasional lapangan dan wawasan akademik di bidang Manajemen.
          </p>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 sm:gap-8">
          <!-- Narasi Profil & Nilai Kerja -->
          <div class="lg:col-span-7 rounded-3xl bg-slate-50 dark:bg-slate-900 border border-slate-200/90 dark:border-slate-800 p-6 sm:p-8 flex flex-col justify-between gap-6 shadow-card">
            <div class="space-y-4">
              <div class="inline-flex items-center gap-2.5 text-sm font-bold text-slate-900 dark:text-white">
                <span class="w-9 h-9 rounded-xl bg-indigo-600 text-white flex items-center justify-center shadow-sm">
                  <svg class="w-4 h-4" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M16 7a4 4 0 11-8 0 4 4 0 018 0zM12 14a7 7 0 00-7 7h14a7 7 0 00-7-7z" />
                  </svg>
                </span>
                <span>Profil Profesional</span>
              </div>
              <blockquote class="pl-4 border-l-4 border-indigo-500 text-slate-700 dark:text-slate-300 leading-relaxed text-base">
                Mahasiswa aktif Universitas Sam Ratulangi dengan pengalaman kerja di bidang produksi (pengemasan) dan pelayanan pelanggan (restoran cepat saji). Terbiasa bekerja dengan target waktu, menjaga standar kualitas dan kebersihan, serta mengoperasikan sistem kasir (POS). Cepat belajar, disiplin, dan siap bekerja dalam sistem shift maupun part-time.
              </blockquote>
            </div>

            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5 pt-2">
              <div class="flex items-start gap-3 p-4 rounded-2xl bg-white dark:bg-slate-950/70 border border-slate-200/80 dark:border-slate-800 hover:border-indigo-300 dark:hover:border-indigo-800 transition-colors">
                <div class="w-9 h-9 rounded-xl bg-indigo-50 dark:bg-indigo-950 text-indigo-600 dark:text-indigo-400 flex items-center justify-center shrink-0">
                  <svg class="w-4 h-4" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z" />
                  </svg>
                </div>
                <div>
                  <h3 class="text-sm font-bold text-slate-900 dark:text-white">Orientasi Target Waktu</h3>
                  <p class="text-xs text-slate-500 dark:text-slate-400 mt-0.5">Terbiasa bekerja cepat dan akurat di jam sibuk.</p>
                </div>
              </div>

              <div class="flex items-start gap-3 p-4 rounded-2xl bg-white dark:bg-slate-950/70 border border-slate-200/80 dark:border-slate-800 hover:border-emerald-300 dark:hover:border-emerald-800 transition-colors">
                <div class="w-9 h-9 rounded-xl bg-emerald-50 dark:bg-emerald-950 text-emerald-600 dark:text-emerald-400 flex items-center justify-center shrink-0">
                  <svg class="w-4 h-4" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z" />
                  </svg>
                </div>
                <div>
                  <h3 class="text-sm font-bold text-slate-900 dark:text-white">Kualitas &amp; Higienitas</h3>
                  <p class="text-xs text-slate-500 dark:text-slate-400 mt-0.5">Teliti menjaga standar produk dan kebersihan area.</p>
                </div>
              </div>

              <div class="flex items-start gap-3 p-4 rounded-2xl bg-white dark:bg-slate-950/70 border border-slate-200/80 dark:border-slate-800 hover:border-sky-300 dark:hover:border-sky-800 transition-colors">
                <div class="w-9 h-9 rounded-xl bg-sky-50 dark:bg-sky-950 text-sky-600 dark:text-sky-400 flex items-center justify-center shrink-0">
                  <svg class="w-4 h-4" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M4 4v5h.582m15.356 2A8.001 8.001 0 004.582 9m0 0H9m11 11v-5h-.581m0 0a8.003 8.003 0 01-15.357-2m15.357 2H15" />
                  </svg>
                </div>
                <div>
                  <h3 class="text-sm font-bold text-slate-900 dark:text-white">Fleksibel Lintas Posisi</h3>
                  <p class="text-xs text-slate-500 dark:text-slate-400 mt-0.5">Siap sistem shift, part-time, dan merangkap peran.</p>
                </div>
              </div>

              <div class="flex items-start gap-3 p-4 rounded-2xl bg-white dark:bg-slate-950/70 border border-slate-200/80 dark:border-slate-800 hover:border-amber-300 dark:hover:border-amber-800 transition-colors">
                <div class="w-9 h-9 rounded-xl bg-amber-50 dark:bg-amber-950 text-amber-600 dark:text-amber-400 flex items-center justify-center shrink-0">
                  <svg class="w-4 h-4" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M13 10V3L4 14h7v7l9-11h-7z" />
                  </svg>
                </div>
                <div>
                  <h3 class="text-sm font-bold text-slate-900 dark:text-white">Cepat Belajar &amp; Disiplin</h3>
                  <p class="text-xs text-slate-500 dark:text-slate-400 mt-0.5">Sigap beradaptasi dengan SOP dan software baru.</p>
                </div>
              </div>
            </div>
          </div>

          <!-- Kartu Data Diri -->
          <div class="lg:col-span-5 rounded-3xl bg-slate-50 dark:bg-slate-900 border border-slate-200/90 dark:border-slate-800 p-6 sm:p-8 shadow-card flex flex-col justify-between">
            <div>
              <div class="flex items-center justify-between mb-5">
                <div class="inline-flex items-center gap-2.5 text-sm font-bold text-slate-900 dark:text-white">
                  <span class="w-9 h-9 rounded-xl bg-slate-900 dark:bg-white text-white dark:text-slate-900 flex items-center justify-center">
                    <svg class="w-4 h-4" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                      <path stroke-linecap="round" stroke-linejoin="round" d="M10 6H5a2 2 0 00-2 2v9a2 2 0 002 2h14a2 2 0 002-2V8a2 2 0 00-2-2h-5m-4 0V5a2 2 0 114 0v1m-4 0a2 2 0 104 0m-5 8a2 2 0 100-4 2 2 0 000 4zm0 0c1.306 0 2.417.835 2.83 2M9 14a3.001 3.001 0 00-2.83 2M15 11h3m-3 4h2" />
                    </svg>
                  </span>
                  <span>Data Diri</span>
                </div>
                <span id="ageBadge" class="px-2.5 py-1 rounded-lg bg-indigo-100 dark:bg-indigo-950 text-indigo-700 dark:text-indigo-300 text-xs font-bold">
                  21 Tahun
                </span>
              </div>

              <dl class="divide-y divide-slate-200/90 dark:divide-slate-800 text-sm">
                <div class="py-3 flex flex-col sm:flex-row sm:justify-between gap-1">
                  <dt class="text-slate-500 dark:text-slate-400 font-medium">Nama Lengkap</dt>
                  <dd class="font-semibold text-slate-900 dark:text-white sm:text-right">Aldy Raturandang</dd>
                </div>
                <div class="py-3 flex flex-col sm:flex-row sm:justify-between gap-1">
                  <dt class="text-slate-500 dark:text-slate-400 font-medium">Tempat, Tgl Lahir</dt>
                  <dd class="font-semibold text-slate-900 dark:text-white sm:text-right">Manado, 18 Agustus 2005</dd>
                </div>
                <div class="py-3 flex flex-col sm:flex-row sm:justify-between gap-1">
                  <dt class="text-slate-500 dark:text-slate-400 font-medium">Jenis Kelamin</dt>
                  <dd class="font-semibold text-slate-900 dark:text-white sm:text-right">Laki-Laki</dd>
                </div>
                <div class="py-3 flex flex-col sm:flex-row sm:justify-between gap-1">
                  <dt class="text-slate-500 dark:text-slate-400 font-medium">Status</dt>
                  <dd class="font-semibold text-slate-900 dark:text-white sm:text-right">Belum Menikah</dd>
                </div>
                <div class="py-3 flex flex-col sm:flex-row sm:justify-between gap-1">
                  <dt class="text-slate-500 dark:text-slate-400 font-medium">Kewarganegaraan</dt>
                  <dd class="font-semibold text-slate-900 dark:text-white sm:text-right">Indonesia</dd>
                </div>
                <div class="py-3 flex flex-col sm:flex-row sm:justify-between gap-1">
                  <dt class="text-slate-500 dark:text-slate-400 font-medium">Alamat</dt>
                  <dd class="font-semibold text-slate-900 dark:text-white sm:text-right">Wanea Lingkungan IV, Manado</dd>
                </div>
              </dl>
            </div>

            <div class="mt-4 pt-4 border-t border-slate-200 dark:border-slate-800 flex items-center justify-between text-xs text-slate-500 dark:text-slate-400">
              <span>Ketersediaan Kerja</span>
              <span class="font-semibold text-emerald-600 dark:text-emerald-400">Shift / Part-Time / Full-Time</span>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- ==================== PENGALAMAN KERJA ==================== -->
    <section id="pengalaman" class="reveal-section opacity-0 translate-y-6 transition-all duration-700 py-16 sm:py-22">
      <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex flex-col sm:flex-row sm:items-end justify-between gap-4 mb-10">
          <div>
            <p class="text-xs font-bold uppercase tracking-widest text-indigo-600 dark:text-indigo-400">Rekam Jejak Profesional</p>
            <h2 class="text-2xl sm:text-3xl font-extrabold text-slate-900 dark:text-white mt-1 tracking-tight">Pengalaman Kerja</h2>
          </div>

          <div class="inline-flex p-1.5 rounded-2xl bg-slate-200/75 dark:bg-slate-800/80 self-start print:hidden" role="group" aria-label="Filter pengalaman kerja">
            <button type="button" data-filter="all" class="exp-filter-btn px-3.5 py-2 rounded-xl text-xs font-semibold bg-white dark:bg-slate-900 text-slate-900 dark:text-white shadow-sm transition-all">Semua (2)</button>
            <button type="button" data-filter="service" class="exp-filter-btn px-3.5 py-2 rounded-xl text-xs font-semibold text-slate-600 dark:text-slate-300 hover:text-slate-900 dark:hover:text-white transition-all">Pelayanan (F&amp;B)</button>
            <button type="button" data-filter="production" class="exp-filter-btn px-3.5 py-2 rounded-xl text-xs font-semibold text-slate-600 dark:text-slate-300 hover:text-slate-900 dark:hover:text-white transition-all">Produksi</button>
          </div>
        </div>

        <div class="relative space-y-6 before:hidden md:before:block before:absolute before:inset-y-5 before:left-6 before:w-0.5 before:bg-gradient-to-b before:from-indigo-500 before:via-slate-300 dark:before:via-slate-700 before:to-transparent">

          <!-- Pengalaman 1: KFC -->
          <article data-category="service" class="exp-card relative md:pl-16 transition-all duration-300">
            <div aria-hidden="true" class="hidden md:flex absolute left-3.5 top-8 w-5 h-5 rounded-full bg-indigo-600 border-4 border-slate-50 dark:border-slate-950 shadow-sm"></div>

            <div class="rounded-3xl bg-white dark:bg-slate-900 border border-slate-200/90 dark:border-slate-800 p-6 sm:p-8 shadow-card hover:shadow-soft hover:border-indigo-300/80 dark:hover:border-indigo-700/80 transition-all">
              <div class="flex flex-col sm:flex-row sm:items-start justify-between gap-4 mb-5">
                <div class="flex items-start gap-4">
                  <div class="w-12 h-12 rounded-2xl bg-gradient-to-br from-rose-600 to-red-700 text-white font-black text-sm flex items-center justify-center shrink-0 shadow-sm">
                    KFC
                  </div>
                  <div class="space-y-1">
                    <span class="inline-block px-2.5 py-0.5 rounded-lg bg-indigo-50 dark:bg-indigo-950/80 text-indigo-700 dark:text-indigo-300 text-xs font-semibold">
                      Restoran Cepat Saji &amp; Pelayanan
                    </span>
                    <h3 class="text-xl font-bold text-slate-900 dark:text-white">Staf Dining</h3>
                    <p class="text-sm font-semibold text-slate-600 dark:text-slate-300">
                      PT Fast Food Indonesia Tbk (KFC)
                    </p>
                  </div>
                </div>
                <div class="inline-flex items-center gap-1.5 px-3.5 py-1.5 rounded-xl bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-slate-300 text-xs font-semibold self-start">
                  <svg class="w-3.5 h-3.5 text-indigo-500" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M21 13.255A23.931 23.931 0 0112 15c-3.183 0-6.22-.62-9-1.745M16 6V4a2 2 0 00-2-2h-4a2 2 0 00-2 2v2m4 6h.01M5 20h14a2 2 0 002-2V8a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z" />
                  </svg>
                  <span>Multi-Posisi Operasional</span>
                </div>
              </div>

              <ul class="space-y-3 text-sm sm:text-base text-slate-600 dark:text-slate-300">
                <li class="flex items-start gap-3">
                  <span class="w-5 h-5 rounded-full bg-emerald-100 dark:bg-emerald-950 text-emerald-600 dark:text-emerald-400 flex items-center justify-center shrink-0 mt-0.5">
                    <svg class="w-3.5 h-3.5" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2.5">
                      <path stroke-linecap="round" stroke-linejoin="round" d="M5 13l4 4L19 7" />
                    </svg>
                  </span>
                  <span>Menyiapkan dan mengemas pesanan <em>dine-in</em> dan <em>take-away</em> sesuai standar perusahaan.</span>
                </li>
                <li class="flex items-start gap-3">
                  <span class="w-5 h-5 rounded-full bg-emerald-100 dark:bg-emerald-950 text-emerald-600 dark:text-emerald-400 flex items-center justify-center shrink-0 mt-0.5">
                    <svg class="w-3.5 h-3.5" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2.5">
                      <path stroke-linecap="round" stroke-linejoin="round" d="M5 13l4 4L19 7" />
                    </svg>
                  </span>
                  <span>Menjaga kebersihan area dining dan area kerja sesuai standar higienitas.</span>
                </li>
                <li class="flex items-start gap-3">
                  <span class="w-5 h-5 rounded-full bg-emerald-100 dark:bg-emerald-950 text-emerald-600 dark:text-emerald-400 flex items-center justify-center shrink-0 mt-0.5">
                    <svg class="w-3.5 h-3.5" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2.5">
                      <path stroke-linecap="round" stroke-linejoin="round" d="M5 13l4 4L19 7" />
                    </svg>
                  </span>
                  <span>Dipercaya merangkap beberapa posisi (<strong>kasir, packer, kitchen, backup</strong>) sehingga mampu bekerja fleksibel sesuai kebutuhan operasional.</span>
                </li>
              </ul>

              <div class="flex flex-wrap gap-2 mt-6 pt-5 border-t border-slate-100 dark:border-slate-800">
                <span class="px-3 py-1 rounded-full bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-slate-300 text-xs font-medium">Sistem Kasir (POS)</span>
                <span class="px-3 py-1 rounded-full bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-slate-300 text-xs font-medium">Dine-in &amp; Take-away</span>
                <span class="px-3 py-1 rounded-full bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-slate-300 text-xs font-medium">Standar Higienitas</span>
                <span class="px-3 py-1 rounded-full bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-slate-300 text-xs font-medium">Fleksibilitas Shift</span>
              </div>
            </div>
          </article>

          <!-- Pengalaman 2: Aquwar -->
          <article data-category="production" class="exp-card relative md:pl-16 transition-all duration-300">
            <div aria-hidden="true" class="hidden md:flex absolute left-3.5 top-8 w-5 h-5 rounded-full bg-sky-500 border-4 border-slate-50 dark:border-slate-950 shadow-sm"></div>

            <div class="rounded-3xl bg-white dark:bg-slate-900 border border-slate-200/90 dark:border-slate-800 p-6 sm:p-8 shadow-card hover:shadow-soft hover:border-sky-300/80 dark:hover:border-sky-700/80 transition-all">
              <div class="flex flex-col sm:flex-row sm:items-start justify-between gap-4 mb-5">
                <div class="flex items-start gap-4">
                  <div class="w-12 h-12 rounded-2xl bg-gradient-to-br from-sky-500 to-blue-700 text-white font-black text-sm flex items-center justify-center shrink-0 shadow-sm">
                    AQW
                  </div>
                  <div class="space-y-1">
                    <span class="inline-block px-2.5 py-0.5 rounded-lg bg-sky-50 dark:bg-sky-950/80 text-sky-700 dark:text-sky-300 text-xs font-semibold">
                      Produksi &amp; Pengemasan
                    </span>
                    <h3 class="text-xl font-bold text-slate-900 dark:text-white">Staf Produksi &amp; Pengemasan</h3>
                    <p class="text-sm font-semibold text-slate-600 dark:text-slate-300">
                      PT Bintang Semesta (Aquwar)
                    </p>
                  </div>
                </div>
                <div class="inline-flex items-center gap-1.5 px-3.5 py-1.5 rounded-xl bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-slate-300 text-xs font-semibold self-start">
                  <svg class="w-3.5 h-3.5 text-sky-500" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M20 7l-8-4-8 4m16 0l-8 4m8-4v10l-8 4m0-10L4 7m8 4v10M4 7v10l8 4" />
                  </svg>
                  <span>Quality &amp; Packaging</span>
                </div>
              </div>

              <ul class="space-y-3 text-sm sm:text-base text-slate-600 dark:text-slate-300">
                <li class="flex items-start gap-3">
                  <span class="w-5 h-5 rounded-full bg-emerald-100 dark:bg-emerald-950 text-emerald-600 dark:text-emerald-400 flex items-center justify-center shrink-0 mt-0.5">
                    <svg class="w-3.5 h-3.5" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2.5">
                      <path stroke-linecap="round" stroke-linejoin="round" d="M5 13l4 4L19 7" />
                    </svg>
                  </span>
                  <span>Mengemas produk sesuai prosedur dan standar kualitas perusahaan.</span>
                </li>
                <li class="flex items-start gap-3">
                  <span class="w-5 h-5 rounded-full bg-emerald-100 dark:bg-emerald-950 text-emerald-600 dark:text-emerald-400 flex items-center justify-center shrink-0 mt-0.5">
                    <svg class="w-3.5 h-3.5" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2.5">
                      <path stroke-linecap="round" stroke-linejoin="round" d="M5 13l4 4L19 7" />
                    </svg>
                  </span>
                  <span>Memeriksa kualitas produk sebelum dikemas dan memastikan produk layak kirim.</span>
                </li>
                <li class="flex items-start gap-3">
                  <span class="w-5 h-5 rounded-full bg-emerald-100 dark:bg-emerald-950 text-emerald-600 dark:text-emerald-400 flex items-center justify-center shrink-0 mt-0.5">
                    <svg class="w-3.5 h-3.5" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2.5">
                      <path stroke-linecap="round" stroke-linejoin="round" d="M5 13l4 4L19 7" />
                    </svg>
                  </span>
                  <span>Melakukan pengecekan serta menjaga kebersihan dan kerapian area kerja.</span>
                </li>
              </ul>

              <div class="flex flex-wrap gap-2 mt-6 pt-5 border-t border-slate-100 dark:border-slate-800">
                <span class="px-3 py-1 rounded-full bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-slate-300 text-xs font-medium">SOP Pengemasan</span>
                <span class="px-3 py-1 rounded-full bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-slate-300 text-xs font-medium">Kontrol Kualitas</span>
                <span class="px-3 py-1 rounded-full bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-slate-300 text-xs font-medium">Ketelitian Kerja</span>
                <span class="px-3 py-1 rounded-full bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-slate-300 text-xs font-medium">Kebersihan Area</span>
              </div>
            </div>
          </article>

        </div>
      </div>
    </section>

    <!-- ==================== PENDIDIKAN ==================== -->
    <section id="pendidikan" class="reveal-section opacity-0 translate-y-6 transition-all duration-700 py-16 sm:py-22 bg-white dark:bg-slate-900/50 border-y border-slate-200/80 dark:border-slate-800/80">
      <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="mb-10">
          <p class="text-xs font-bold uppercase tracking-widest text-indigo-600 dark:text-indigo-400">Latar Belakang Akademik</p>
          <h2 class="text-2xl sm:text-3xl font-extrabold text-slate-900 dark:text-white mt-1 tracking-tight">Pendidikan</h2>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
          <!-- UNSRAT -->
          <div class="group rounded-3xl bg-slate-50 dark:bg-slate-900 border border-slate-200/90 dark:border-slate-800 hover:border-indigo-400/70 dark:hover:border-indigo-700 p-6 sm:p-8 shadow-card hover:shadow-soft transition-all flex flex-col justify-between gap-6">
            <div class="space-y-4">
              <div class="flex items-center justify-between gap-2">
                <div class="w-12 h-12 rounded-2xl bg-indigo-600 text-white flex items-center justify-center shadow-sm group-hover:scale-105 transition-transform">
                  <svg class="w-6 h-6" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                    <path d="M12 14l9-5-9-5-9 5 9 5z" />
                    <path d="M12 14l6.16-3.422a12.083 12.083 0 01.665 6.479A11.952 11.952 0 0012 20.055a11.952 11.952 0 00-6.824-2.998 12.078 12.078 0 01.665-6.479L12 14z" />
                    <path stroke-linecap="round" stroke-linejoin="round" d="M12 14l9-5-9-5-9 5 9 5zm0 0l6.16-3.422a12.083 12.083 0 01.665 6.479A11.952 11.952 0 0012 20.055a11.952 11.952 0 00-6.824-2.998 12.078 12.078 0 01.665-6.479L12 14zm-4 6v-7.5l4-2.222" />
                  </svg>
                </div>
                <span class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full bg-emerald-100 dark:bg-emerald-950 text-emerald-700 dark:text-emerald-300 text-xs font-bold">
                  <span class="w-1.5 h-1.5 rounded-full bg-emerald-500"></span>
                  2025 – Sekarang
                </span>
              </div>

              <div>
                <h3 class="text-xl font-bold text-slate-900 dark:text-white">Universitas Sam Ratulangi, Manado</h3>
                <p class="text-sm font-semibold text-indigo-600 dark:text-indigo-400 mt-1">
                  Program Studi Manajemen
                </p>
                <p class="text-sm text-slate-600 dark:text-slate-400 mt-0.5">
                  Fakultas Ekonomi dan Bisnis
                </p>
              </div>
            </div>

            <div class="pt-4 border-t border-slate-200 dark:border-slate-800 flex items-center justify-between text-xs text-slate-500 dark:text-slate-400">
              <span>Status: <strong class="text-slate-800 dark:text-slate-200">Mahasiswa Aktif</strong></span>
              <span>Manado, Sulawesi Utara</span>
            </div>
          </div>

          <!-- SMK Kristen Getsemani -->
          <div class="group rounded-3xl bg-slate-50 dark:bg-slate-900 border border-slate-200/90 dark:border-slate-800 hover:border-slate-400/70 dark:hover:border-slate-600 p-6 sm:p-8 shadow-card hover:shadow-soft transition-all flex flex-col justify-between gap-6">
            <div class="space-y-4">
              <div class="flex items-center justify-between gap-2">
                <div class="w-12 h-12 rounded-2xl bg-slate-900 dark:bg-slate-800 text-white flex items-center justify-center shadow-sm group-hover:scale-105 transition-transform">
                  <svg class="w-6 h-6" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M9.75 17L9 20l-1 1h8l-1-1-.75-3M3 13h18M5 17h14a2 2 0 002-2V5a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z" />
                  </svg>
                </div>
                <span class="px-3 py-1 rounded-full bg-slate-200 dark:bg-slate-800 text-slate-700 dark:text-slate-300 text-xs font-bold">
                  2021 – 2023
                </span>
              </div>

              <div>
                <h3 class="text-xl font-bold text-slate-900 dark:text-white">SMK Kristen Getsemani, Manado</h3>
                <p class="text-sm font-semibold text-indigo-600 dark:text-indigo-400 mt-1">
                  Jurusan Teknik Komputer
                </p>
                <p class="text-sm text-slate-600 dark:text-slate-400 mt-0.5">
                  Sekolah Menengah Kejuruan
                </p>
              </div>
            </div>

            <div class="pt-4 border-t border-slate-200 dark:border-slate-800 flex items-center justify-between text-xs text-slate-500 dark:text-slate-400">
              <span>Status: <strong class="text-slate-800 dark:text-slate-200">Lulus</strong></span>
              <span>Manado, Sulawesi Utara</span>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- ==================== KEMAMPUAN & BAHASA ==================== -->
    <section id="kemampuan" class="reveal-section opacity-0 translate-y-6 transition-all duration-700 py-16 sm:py-22">
      <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="mb-10">
          <p class="text-xs font-bold uppercase tracking-widest text-indigo-600 dark:text-indigo-400">Keahlian Utama</p>
          <h2 class="text-2xl sm:text-3xl font-extrabold text-slate-900 dark:text-white mt-1 tracking-tight">Kemampuan &amp; Bahasa</h2>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">
          <div class="lg:col-span-8 grid grid-cols-1 sm:grid-cols-2 gap-5">
            <!-- Skill 1 -->
            <div class="rounded-3xl bg-white dark:bg-slate-900 border border-slate-200/90 dark:border-slate-800 p-6 shadow-card hover:shadow-soft hover:-translate-y-1 transition-all flex flex-col justify-between gap-4">
              <div>
                <div class="w-11 h-11 rounded-2xl bg-indigo-50 dark:bg-indigo-950 text-indigo-600 dark:text-indigo-400 flex items-center justify-center mb-4">
                  <svg class="w-5 h-5" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M17 8h2a2 2 0 012 2v6a2 2 0 01-2 2h-2v4l-4-4H9a1.994 1.994 0 01-1.414-.586m0 0L11 14h4a2 2 0 002-2V6a2 2 0 00-2-2H5a2 2 0 00-2 2v6a2 2 0 002 2h2v4l.586-.586z" />
                  </svg>
                </div>
                <h3 class="text-base font-bold text-slate-900 dark:text-white">Pelayanan Pelanggan</h3>
                <p class="text-sm text-slate-600 dark:text-slate-400 mt-1.5 leading-relaxed">
                  Komunikatif, ramah, dan sigap menangani kebutuhan maupun pertanyaan pelanggan.
                </p>
              </div>
              <div>
                <div class="flex justify-between text-[11px] font-semibold text-slate-500 dark:text-slate-400 mb-1.5">
                  <span>Tingkat Kesiapan</span>
                  <span class="text-indigo-600 dark:text-indigo-400">Sangat Baik</span>
                </div>
                <div class="w-full h-1.5 rounded-full bg-slate-100 dark:bg-slate-800 overflow-hidden">
                  <div class="skill-bar h-full w-0 rounded-full bg-indigo-500 transition-all duration-1000" data-width="95%"></div>
                </div>
              </div>
            </div>

            <!-- Skill 2 -->
            <div class="rounded-3xl bg-white dark:bg-slate-900 border border-slate-200/90 dark:border-slate-800 p-6 shadow-card hover:shadow-soft hover:-translate-y-1 transition-all flex flex-col justify-between gap-4">
              <div>
                <div class="w-11 h-11 rounded-2xl bg-emerald-50 dark:bg-emerald-950 text-emerald-600 dark:text-emerald-400 flex items-center justify-center mb-4">
                  <svg class="w-5 h-5" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M9 7h6m0 10v-3m-3 3h.01M9 17h.01M9 14h.01M12 14h.01M15 11h.01M12 11h.01M9 11h.01M7 21h10a2 2 0 002-2V5a2 2 0 00-2-2H7a2 2 0 00-2 2v14a2 2 0 002 2z" />
                  </svg>
                </div>
                <h3 class="text-base font-bold text-slate-900 dark:text-white">Operasional Kasir (POS)</h3>
                <p class="text-sm text-slate-600 dark:text-slate-400 mt-1.5 leading-relaxed">
                  Mampu mengoperasikan software dan mesin Point of Sale (POS) secara akurat dan cepat.
                </p>
              </div>
              <div>
                <div class="flex justify-between text-[11px] font-semibold text-slate-500 dark:text-slate-400 mb-1.5">
                  <span>Tingkat Kesiapan</span>
                  <span class="text-emerald-600 dark:text-emerald-400">Mahir</span>
                </div>
                <div class="w-full h-1.5 rounded-full bg-slate-100 dark:bg-slate-800 overflow-hidden">
                  <div class="skill-bar h-full w-0 rounded-full bg-emerald-500 transition-all duration-1000" data-width="92%"></div>
                </div>
              </div>
            </div>

            <!-- Skill 3 -->
            <div class="rounded-3xl bg-white dark:bg-slate-900 border border-slate-200/90 dark:border-slate-800 p-6 shadow-card hover:shadow-soft hover:-translate-y-1 transition-all flex flex-col justify-between gap-4">
              <div>
                <div class="w-11 h-11 rounded-2xl bg-sky-50 dark:bg-sky-950 text-sky-600 dark:text-sky-400 flex items-center justify-center mb-4">
                  <svg class="w-5 h-5" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M17 20h5v-2a3 3 0 00-5.356-1.857M17 20H7m10 0v-2c0-.656-.126-1.283-.356-1.857M7 20H2v-2a3 3 0 015.356-1.857M7 20v-2c0-.656.126-1.283.356-1.857m0 0a5.002 5.002 0 019.288 0M15 7a3 3 0 11-6 0 3 3 0 016 0z" />
                  </svg>
                </div>
                <h3 class="text-base font-bold text-slate-900 dark:text-white">Kerja Tim &amp; Fleksibilitas</h3>
                <p class="text-sm text-slate-600 dark:text-slate-400 mt-1.5 leading-relaxed">
                  Terbiasa berpindah posisi lintas peran operasional dan bekerja secara profesional dalam sistem shift.
                </p>
              </div>
              <div>
                <div class="flex justify-between text-[11px] font-semibold text-slate-500 dark:text-slate-400 mb-1.5">
                  <span>Tingkat Kesiapan</span>
                  <span class="text-sky-600 dark:text-sky-400">Sangat Baik</span>
                </div>
                <div class="w-full h-1.5 rounded-full bg-slate-100 dark:bg-slate-800 overflow-hidden">
                  <div class="skill-bar h-full w-0 rounded-full bg-sky-500 transition-all duration-1000" data-width="96%"></div>
                </div>
              </div>
            </div>

            <!-- Skill 4 -->
            <div class="rounded-3xl bg-white dark:bg-slate-900 border border-slate-200/90 dark:border-slate-800 p-6 shadow-card hover:shadow-soft hover:-translate-y-1 transition-all flex flex-col justify-between gap-4">
              <div>
                <div class="w-11 h-11 rounded-2xl bg-amber-50 dark:bg-amber-950 text-amber-600 dark:text-amber-400 flex items-center justify-center mb-4">
                  <svg class="w-5 h-5" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M9 5H7a2 2 0 00-2 2v12a2 2 0 002 2h10a2 2 0 002-2V7a2 2 0 00-2-2h-2M9 5a2 2 0 002 2h2a2 2 0 002-2M9 5a2 2 0 012-2h2a2 2 0 012 2m-6 9l2 2 4-4" />
                  </svg>
                </div>
                <h3 class="text-base font-bold text-slate-900 dark:text-white">Disiplin &amp; Ketelitian</h3>
                <p class="text-sm text-slate-600 dark:text-slate-400 mt-1.5 leading-relaxed">
                  Konsisten menjaga standar kualitas produk, ketepatan prosedur, serta kebersihan area kerja.
                </p>
              </div>
              <div>
                <div class="flex justify-between text-[11px] font-semibold text-slate-500 dark:text-slate-400 mb-1.5">
                  <span>Tingkat Kesiapan</span>
                  <span class="text-amber-600 dark:text-amber-400">Sangat Baik</span>
                </div>
                <div class="w-full h-1.5 rounded-full bg-slate-100 dark:bg-slate-800 overflow-hidden">
                  <div class="skill-bar h-full w-0 rounded-full bg-amber-500 transition-all duration-1000" data-width="94%"></div>
                </div>
              </div>
            </div>
          </div>

          <!-- Kartu Kemampuan Bahasa -->
          <div class="lg:col-span-4 rounded-3xl bg-gradient-to-br from-slate-900 via-slate-900 to-indigo-950 text-white border border-slate-800 p-6 sm:p-8 shadow-soft flex flex-col justify-between gap-6">
            <div>
              <div class="w-11 h-11 rounded-2xl bg-white/10 text-indigo-300 flex items-center justify-center mb-4">
                <svg class="w-5 h-5" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M3 5h12M9 3v2m1.048 9.5A18.022 18.022 0 016.412 9m6.088 9h7M11 21l5-10 5 10M12.751 5C11.783 10.77 8.07 15.61 3 18.129" />
                </svg>
              </div>
              <h3 class="text-lg font-bold">Kemampuan Bahasa</h3>
              <p class="text-xs text-slate-400 mt-1">Komunikasi lisan dan tulisan dalam lingkungan kerja.</p>

              <div class="space-y-5 mt-6">
                <div>
                  <div class="flex items-center justify-between text-sm mb-2">
                    <span class="font-semibold">Bahasa Indonesia</span>
                    <span class="text-xs font-semibold px-2.5 py-0.5 rounded-md bg-emerald-500/20 text-emerald-300">Aktif</span>
                  </div>
                  <div class="w-full h-2 rounded-full bg-white/10 overflow-hidden">
                    <div class="skill-bar h-full w-0 rounded-full bg-emerald-400 transition-all duration-1000" data-width="100%"></div>
                  </div>
                  <p class="text-xs text-slate-400 mt-1.5">Fasih berbicara dan menulis secara profesional.</p>
                </div>

                <div>
                  <div class="flex items-center justify-between text-sm mb-2">
                    <span class="font-semibold">Bahasa Inggris</span>
                    <span class="text-xs font-semibold px-2.5 py-0.5 rounded-md bg-indigo-500/20 text-indigo-300">Pasif</span>
                  </div>
                  <div class="w-full h-2 rounded-full bg-white/10 overflow-hidden">
                    <div class="skill-bar h-full w-0 rounded-full bg-indigo-400 transition-all duration-1000" data-width="58%"></div>
                  </div>
                  <p class="text-xs text-slate-400 mt-1.5">Memahami teks dan percakapan dasar.</p>
                </div>
              </div>
            </div>

            <div class="pt-5 border-t border-white/10 space-y-2">
              <p class="text-xs font-semibold text-slate-300">Keunggulan Tambahan</p>
              <div class="flex flex-wrap gap-1.5">
                <span class="px-2.5 py-1 rounded-lg bg-white/10 text-[11px] font-medium text-slate-200">Lulusan Teknik Komputer</span>
                <span class="px-2.5 py-1 rounded-lg bg-white/10 text-[11px] font-medium text-slate-200">Siap Shift</span>
                <span class="px-2.5 py-1 rounded-lg bg-white/10 text-[11px] font-medium text-slate-200">Siap Part-Time</span>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- ==================== KONTAK & PESAN CEPAT ==================== -->
    <section id="kontak" class="reveal-section opacity-0 translate-y-6 transition-all duration-700 py-16 sm:py-22 bg-white dark:bg-slate-900/50 border-t border-slate-200/80 dark:border-slate-800/80">
      <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="mb-10">
          <p class="text-xs font-bold uppercase tracking-widest text-indigo-600 dark:text-indigo-400">Terhubung Dengan Saya</p>
          <h2 class="text-2xl sm:text-3xl font-extrabold text-slate-900 dark:text-white mt-1 tracking-tight">Kontak &amp; Informasi</h2>
          <p class="text-sm sm:text-base text-slate-600 dark:text-slate-400 mt-2 max-w-2xl">
            Tertarik untuk berdiskusi mengenai peluang kerja shift, part-time, maupun full-time? Hubungi saya secara langsung melalui salah satu kontak di bawah ini.
          </p>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-12 gap-8">
          <div class="lg:col-span-6 grid grid-cols-1 sm:grid-cols-2 gap-4">
            <!-- Telepon / WhatsApp -->
            <div class="rounded-2xl bg-slate-50 dark:bg-slate-900 border border-slate-200 dark:border-slate-800 hover:border-emerald-300 dark:hover:border-emerald-800 p-5 flex flex-col justify-between gap-4 transition-colors">
              <div class="flex items-center justify-between">
                <span class="w-10 h-10 rounded-xl bg-emerald-100 dark:bg-emerald-950 text-emerald-700 dark:text-emerald-300 flex items-center justify-center">
                  <svg class="w-5 h-5" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z" />
                  </svg>
                </span>
                <button
                  type="button"
                  onclick="copyText('089517495408', 'Nomor telepon berhasil disalin!')"
                  class="print:hidden text-xs font-semibold text-slate-500 hover:text-slate-900 dark:text-slate-400 dark:hover:text-white px-2.5 py-1.5 rounded-lg hover:bg-slate-200/70 dark:hover:bg-slate-800 transition-colors"
                >
                  Salin
                </button>
              </div>
              <div>
                <p class="text-xs font-medium text-slate-500 dark:text-slate-400">Telepon / WhatsApp</p>
                <a href="tel:089517495408" class="text-sm font-bold text-slate-900 dark:text-white hover:text-indigo-600 dark:hover:text-indigo-400 transition-colors break-all">
                  089517495408
                </a>
              </div>
            </div>

            <!-- Email -->
            <div class="rounded-2xl bg-slate-50 dark:bg-slate-900 border border-slate-200 dark:border-slate-800 hover:border-indigo-300 dark:hover:border-indigo-800 p-5 flex flex-col justify-between gap-4 transition-colors">
              <div class="flex items-center justify-between">
                <span class="w-10 h-10 rounded-xl bg-indigo-100 dark:bg-indigo-950 text-indigo-700 dark:text-indigo-300 flex items-center justify-center">
                  <svg class="w-5 h-5" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M3 8l7.89 5.26a2 2 0 002.22 0L21 8M5 19h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z" />
                  </svg>
                </span>
                <button
                  type="button"
                  onclick="copyText('aldyraturandang@gmail.com', 'Email berhasil disalin!')"
                  class="print:hidden text-xs font-semibold text-slate-500 hover:text-slate-900 dark:text-slate-400 dark:hover:text-white px-2.5 py-1.5 rounded-lg hover:bg-slate-200/70 dark:hover:bg-slate-800 transition-colors"
                >
                  Salin
                </button>
              </div>
              <div>
                <p class="text-xs font-medium text-slate-500 dark:text-slate-400">Email</p>
                <a href="mailto:aldyraturandang@gmail.com" class="text-sm font-bold text-slate-900 dark:text-white hover:text-indigo-600 dark:hover:text-indigo-400 transition-colors break-all">
                  aldyraturandang@gmail.com
                </a>
              </div>
            </div>

            <!-- Sosial Media -->
            <div class="rounded-2xl bg-slate-50 dark:bg-slate-900 border border-slate-200 dark:border-slate-800 hover:border-pink-300 dark:hover:border-pink-800 p-5 flex flex-col justify-between gap-4 transition-colors">
              <div class="flex items-center justify-between">
                <span class="w-10 h-10 rounded-xl bg-pink-100 dark:bg-pink-950 text-pink-700 dark:text-pink-300 flex items-center justify-center">
                  <svg class="w-5 h-5" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M16 12a4 4 0 10-8 0 4 4 0 008 0zm0 0v1.5a2.5 2.5 0 005 0V12a9 9 0 10-9 9m4.5-1.206a8.959 8.959 0 01-4.5 1.207" />
                  </svg>
                </span>
                <button
                  type="button"
                  onclick="copyText('@aldyjrmya', 'Username sosial media berhasil disalin!')"
                  class="print:hidden text-xs font-semibold text-slate-500 hover:text-slate-900 dark:text-slate-400 dark:hover:text-white px-2.5 py-1.5 rounded-lg hover:bg-slate-200/70 dark:hover:bg-slate-800 transition-colors"
                >
                  Salin
                </button>
              </div>
              <div>
                <p class="text-xs font-medium text-slate-500 dark:text-slate-400">Sosial Media</p>
                <a href="https://instagram.com/aldyjrmya" target="_blank" rel="noopener noreferrer" class="text-sm font-bold text-slate-900 dark:text-white hover:text-indigo-600 dark:hover:text-indigo-400 transition-colors">
                  @aldyjrmya
                </a>
              </div>
            </div>

            <!-- Alamat -->
            <div class="rounded-2xl bg-slate-50 dark:bg-slate-900 border border-slate-200 dark:border-slate-800 hover:border-amber-300 dark:hover:border-amber-800 p-5 flex flex-col justify-between gap-4 transition-colors">
              <div class="flex items-center justify-between">
                <span class="w-10 h-10 rounded-xl bg-amber-100 dark:bg-amber-950 text-amber-700 dark:text-amber-300 flex items-center justify-center">
                  <svg class="w-5 h-5" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z" />
                    <path stroke-linecap="round" stroke-linejoin="round" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z" />
                  </svg>
                </span>
                <button
                  type="button"
                  onclick="copyText('Wanea Lingkungan IV, Manado', 'Alamat berhasil disalin!')"
                  class="print:hidden text-xs font-semibold text-slate-500 hover:text-slate-900 dark:text-slate-400 dark:hover:text-white px-2.5 py-1.5 rounded-lg hover:bg-slate-200/70 dark:hover:bg-slate-800 transition-colors"
                >
                  Salin
                </button>
              </div>
              <div>
                <p class="text-xs font-medium text-slate-500 dark:text-slate-400">Alamat</p>
                <p class="text-sm font-bold text-slate-900 dark:text-white">
                  Wanea Lingkungan IV, Manado
                </p>
              </div>
            </div>
          </div>

          <!-- Formulir Pesan Cepat -->
          <div class="lg:col-span-6 rounded-3xl bg-slate-50 dark:bg-slate-900 border border-slate-200 dark:border-slate-800 p-6 sm:p-8 shadow-card print:hidden">
            <h3 class="text-lg font-bold text-slate-900 dark:text-white">Kirim Pesan Cepat</h3>
            <p class="text-xs text-slate-500 dark:text-slate-400 mt-1 mb-5">
              Isi pesan singkat Anda dan kirim langsung ke WhatsApp atau Email saya dengan satu klik.
            </p>

            <form id="quickContactForm" class="space-y-4">
              <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                <div>
                  <label for="senderName" class="block text-xs font-semibold text-slate-700 dark:text-slate-300 mb-1.5">Nama Anda / Perusahaan</label>
                  <input
                    id="senderName"
                    type="text"
                    required
                    placeholder="Contoh: HRD PT Maju Bersama"
                    class="w-full px-3.5 py-2.5 rounded-xl bg-white dark:bg-slate-950 border border-slate-300 dark:border-slate-700 text-sm text-slate-900 dark:text-white placeholder:text-slate-400 focus:outline-none focus:ring-2 focus:ring-indigo-500"
                  />
                </div>
                <div>
                  <label for="senderSubject" class="block text-xs font-semibold text-slate-700 dark:text-slate-300 mb-1.5">Keperluan</label>
                  <input
                    id="senderSubject"
                    type="text"
                    required
                    placeholder="Contoh: Undangan Wawancara"
                    class="w-full px-3.5 py-2.5 rounded-xl bg-white dark:bg-slate-950 border border-slate-300 dark:border-slate-700 text-sm text-slate-900 dark:text-white placeholder:text-slate-400 focus:outline-none focus:ring-2 focus:ring-indigo-500"
                  />
                </div>
              </div>

              <div>
                <label for="senderMessage" class="block text-xs font-semibold text-slate-700 dark:text-slate-300 mb-1.5">Pesan</label>
                <textarea
                  id="senderMessage"
                  rows="3"
                  required
                  placeholder="Tulis pesan Anda di sini..."
                  class="w-full px-3.5 py-2.5 rounded-xl bg-white dark:bg-slate-950 border border-slate-300 dark:border-slate-700 text-sm text-slate-900 dark:text-white placeholder:text-slate-400 focus:outline-none focus:ring-2 focus:ring-indigo-500 resize-none"
                ></textarea>
              </div>

              <div class="flex flex-wrap gap-3 pt-1">
                <button
                  type="submit"
                  class="flex-1 min-w-[150px] inline-flex items-center justify-center gap-2 px-4 py-3 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white text-sm font-semibold transition-colors shadow-sm"
                >
                  <span>Kirim via WhatsApp</span>
                </button>
                <button
                  type="button"
                  id="sendEmailBtn"
                  class="flex-1 min-w-[150px] inline-flex items-center justify-center gap-2 px-4 py-3 rounded-xl bg-slate-900 dark:bg-white hover:bg-slate-800 dark:hover:bg-slate-200 text-white dark:text-slate-900 text-sm font-semibold transition-colors shadow-sm"
                >
                  <span>Kirim via Email</span>
                </button>
              </div>
            </form>
          </div>
        </div>
      </div>
    </section>

  </main>

  <!-- ==================== FOOTER ==================== -->
  <footer class="py-8 border-t border-slate-200 dark:border-slate-800 bg-slate-50 dark:bg-slate-950">
    <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 flex flex-col sm:flex-row items-center justify-between gap-4">
      <p class="text-xs sm:text-sm text-slate-500 dark:text-slate-400 text-center sm:text-left">
        &copy; <span id="currentYear">2026</span> <strong class="text-slate-800 dark:text-slate-200">Aldy Raturandang</strong>. Dibuat secara profesional dari CV resmi.
      </p>
      <div class="flex flex-wrap items-center justify-center gap-3 print:hidden">
        <a href="#beranda" class="text-xs font-semibold text-slate-600 dark:text-slate-300 hover:text-indigo-600 dark:hover:text-indigo-400 transition-colors">Beranda</a>
        <span class="text-slate-300 dark:text-slate-700">&bull;</span>
        <a href="#pengalaman" class="text-xs font-semibold text-slate-600 dark:text-slate-300 hover:text-indigo-600 dark:hover:text-indigo-400 transition-colors">Pengalaman</a>
        <span class="text-slate-300 dark:text-slate-700">&bull;</span>
        <a href="#kontak" class="text-xs font-semibold text-slate-600 dark:text-slate-300 hover:text-indigo-600 dark:hover:text-indigo-400 transition-colors">Kontak</a>
        <!-- Tautan diskret di footer untuk mengekspor HTML permanen (hilang otomatis di file hasil ekspor) -->
        <span class="permanent-setup-only text-slate-300 dark:text-slate-700">&bull;</span>
        <button
          id="footerPermanentBtn"
          type="button"
          class="permanent-setup-only text-xs font-semibold text-indigo-600 dark:text-indigo-400 hover:underline"
        >
          Kelola Foto Permanen
        </button>
      </div>
    </div>
  </footer>

  <!-- ==================== JAVASCRIPT UTAMA ==================== -->
  <script>
    /**
     * Konfigurasi jalur foto profil permanen.
     * Jika file ini diletakkan satu folder dengan 1000448778_2.jpg (atau di-hosting),
     * foto langsung tampil otomatis dan permanen tanpa pengaturan apa pun.
     */
    const PROFILE_PHOTO_CONFIG = {
      primarySrc: '1000448778_2.jpg',
      secondarySrc: '1000448778.jpg',
      storageKey: 'aldy_permanent_profile_photo_v2',
    };

    // Menyimpan data foto teroptimasi dalam sesi aktif untuk ekspor HTML permanen
    let lockedPhotoDataUrl = null;

    /**
     * Menampilkan notifikasi toast modern (pengganti alert).
     * @param {string} message - Isi pesan.
     * @param {'success'|'error'|'info'} [type='info'] - Tema warna toast.
     */
    function showToast(message, type = 'info') {
      try {
        const container = document.getElementById('toastContainer');
        if (!container) return;

        const toast = document.createElement('div');
        const styles = {
          success: 'bg-emerald-600 text-white border-emerald-500',
          error: 'bg-rose-600 text-white border-rose-500',
          info: 'bg-slate-900 dark:bg-white text-white dark:text-slate-900 border-slate-800 dark:border-slate-200',
        };

        toast.className = `pointer-events-auto flex items-center gap-2.5 px-4 py-3 rounded-2xl border text-xs sm:text-sm font-semibold shadow-soft transition-all duration-300 opacity-0 translate-y-2 ${styles[type] || styles.info}`;
        toast.textContent = message;
        container.appendChild(toast);

        requestAnimationFrame(() => {
          toast.classList.remove('opacity-0', 'translate-y-2');
          toast.classList.add('opacity-100', 'translate-y-0');
        });

        setTimeout(() => {
          toast.classList.remove('opacity-100', 'translate-y-0');
          toast.classList.add('opacity-0', 'translate-y-2');
          setTimeout(() => toast.remove(), 300);
        }, 3200);
      } catch (err) {
        console.error('Gagal menampilkan toast:', err);
      }
    }

    /**
     * Menyalin teks ke clipboard secara aman (mendukung lingkungan iframe).
     * @param {string} text - Teks yang disalin.
     * @param {string} successMessage - Pesan toast saat berhasil.
     */
    function copyText(text, successMessage) {
      try {
        const tempArea = document.createElement('textarea');
        tempArea.value = text;
        tempArea.setAttribute('readonly', '');
        tempArea.className = 'fixed -left-[9999px] top-0 opacity-0';
        document.body.appendChild(tempArea);
        tempArea.select();
        tempArea.setSelectionRange(0, text.length);
        const ok = document.execCommand('copy');
        document.body.removeChild(tempArea);

        if (ok) {
          showToast(successMessage || 'Berhasil disalin!', 'success');
        } else {
          showToast('Gagal menyalin otomatis. Silakan salin manual.', 'error');
        }
      } catch (err) {
        console.error('Gagal menyalin:', err);
        showToast('Tidak dapat menyalin teks.', 'error');
      }
    }

    /**
     * Fallback bertahap untuk foto profil utama bila file lokal belum ada di direktori preview.
     * @param {HTMLImageElement} imgEl
     */
    function handlePhotoFallback(imgEl) {
      try {
        if (document.documentElement.dataset.photoLocked === 'true') return;
        if (imgEl.dataset.savedLoaded === 'true') return;

        const step = Number(imgEl.dataset.fallbackStep || '0');
        if (step === 0) {
          imgEl.dataset.fallbackStep = '1';
          imgEl.src = PROFILE_PHOTO_CONFIG.secondarySrc;
          return;
        }
        if (step === 1) {
          imgEl.dataset.fallbackStep = '2';
          imgEl.dataset.fallbackApplied = 'true';
          imgEl.src = 'https://placehold.co/480x600/0f172a/f8fafc?text=Aldy+Raturandang';
          const setupBar = document.getElementById('sandboxSetupBar');
          if (setupBar) setupBar.classList.remove('hidden');
        }
      } catch (err) {
        console.error('Fallback foto gagal:', err);
      }
    }

    /**
     * Fallback bertahap untuk mini avatar di bilah navigasi.
     * @param {HTMLImageElement} imgEl
     */
    function handleNavAvatarFallback(imgEl) {
      try {
        if (document.documentElement.dataset.photoLocked === 'true') return;
        if (imgEl.dataset.savedLoaded === 'true') return;

        const step = Number(imgEl.dataset.fallbackStep || '0');
        if (step === 0) {
          imgEl.dataset.fallbackStep = '1';
          imgEl.src = PROFILE_PHOTO_CONFIG.secondarySrc;
          return;
        }
        if (step === 1) {
          imgEl.dataset.fallbackStep = '2';
          imgEl.src = 'https://placehold.co/100x100/0f172a/f8fafc?text=AR';
        }
      } catch (err) {
        console.error('Fallback avatar gagal:', err);
      }
    }

    /**
     * Membuka IndexedDB untuk penyimpanan foto permanen di browser.
     * @returns {Promise<IDBDatabase>}
     */
    function openPhotoDatabase() {
      return new Promise((resolve, reject) => {
        if (!window.indexedDB) {
          reject(new Error('IndexedDB tidak didukung'));
          return;
        }
        const request = window.indexedDB.open('AldyPermanentProfileDB', 1);
        request.onupgradeneeded = (e) => {
          const db = e.target.result;
          if (!db.objectStoreNames.contains('photos')) {
            db.createObjectStore('photos');
          }
        };
        request.onsuccess = () => resolve(request.result);
        request.onerror = () => reject(request.error);
      });
    }

    /**
     * Menyimpan foto teroptimasi ke IndexedDB dan localStorage agar 100% persisten di browser.
     * @param {string} dataUrl - Data URL foto teroptimasi.
     */
    async function persistPhotoInBrowser(dataUrl) {
      try {
        localStorage.setItem(PROFILE_PHOTO_CONFIG.storageKey, dataUrl);
      } catch (lsErr) {
        console.warn('localStorage penuh/tidak tersedia:', lsErr);
      }

      try {
        const db = await openPhotoDatabase();
        await new Promise((resolve, reject) => {
          const tx = db.transaction('photos', 'readwrite');
          tx.objectStore('photos').put(dataUrl, 'profileMain');
          tx.oncomplete = () => resolve();
          tx.onerror = () => reject(tx.error);
        });
      } catch (idbErr) {
        console.warn('IndexedDB tidak tersedia:', idbErr);
      }
    }

    /**
     * Memuat foto permanen dari penyimpanan browser (localStorage / IndexedDB).
     * @returns {Promise<string|null>}
     */
    async function loadPersistedPhotoFromBrowser() {
      try {
        const fromLs = localStorage.getItem(PROFILE_PHOTO_CONFIG.storageKey);
        if (fromLs) return fromLs;
      } catch (lsErr) {
        console.warn('Gagal membaca localStorage:', lsErr);
      }

      try {
        const db = await openPhotoDatabase();
        return await new Promise((resolve, reject) => {
          const tx = db.transaction('photos', 'readonly');
          const req = tx.objectStore('photos').get('profileMain');
          req.onsuccess = () => resolve(req.result || null);
          req.onerror = () => reject(req.error);
        });
      } catch (idbErr) {
        return null;
      }
    }

    /**
     * Mengoptimalkan ukuran file gambar yang dipilih (maksimal lebar 720px, JPEG 88%)
     * agar cepat dimuat dan ringan saat ditanam permanen ke dalam file HTML.
     * @param {File} file - File gambar dari input/drop.
     * @returns {Promise<string>} Data URL gambar teroptimasi.
     */
    function optimizeImageFile(file) {
      return new Promise((resolve, reject) => {
        const reader = new FileReader();
        reader.onerror = () => reject(new Error('Gagal membaca file gambar'));
        reader.onload = (ev) => {
          const img = new Image();
          img.onerror = () => reject(new Error('File bukan gambar yang valid'));
          img.onload = () => {
            try {
              const maxWidth = 720;
              let targetWidth = img.naturalWidth || img.width;
              let targetHeight = img.naturalHeight || img.height;

              if (targetWidth > maxWidth) {
                const ratio = maxWidth / targetWidth;
                targetWidth = maxWidth;
                targetHeight = Math.round(targetHeight * ratio);
              }

              const canvas = document.createElement('canvas');
              canvas.width = targetWidth;
              canvas.height = targetHeight;
              const ctx = canvas.getContext('2d');
              ctx.drawImage(img, 0, 0, targetWidth, targetHeight);
              resolve(canvas.toDataURL('image/jpeg', 0.88));
            } catch (canvasErr) {
              // Jika gagal kompresi, gunakan hasil FileReader langsung
              resolve(ev.target.result);
            }
          };
          img.src = ev.target.result;
        };
        reader.readAsDataURL(file);
      });
    }

    /**
     * Membangun string kode HTML baru yang bersih dengan foto profil sudah tertanam permanen
     * dan seluruh tombol/modal pengaturan foto dihapus otomatis.
     * @param {string} photoDataUrl - Data URL foto permanen.
     * @returns {string} Kode HTML lengkap siap pakai.
     */
    function buildPermanentStandaloneHtml(photoDataUrl) {
      const clonedRoot = document.documentElement.cloneNode(true);
      clonedRoot.dataset.photoLocked = 'true';

      // Hapus semua elemen pengaturan foto agar hasil HTML 100% bersih untuk pengunjung
      clonedRoot.querySelectorAll('.permanent-setup-only').forEach((el) => el.remove());

      // Bersihkan toast aktif dan reset progres scroll pada dokumen hasil ekspor
      const toastClone = clonedRoot.querySelector('#toastContainer');
      if (toastClone) toastClone.innerHTML = '';

      const progressClone = clonedRoot.querySelector('#scrollProgressBar');
      if (progressClone) progressClone.style.width = '0%';

      // Pastikan seluruh seksi tetap tampil rapi saat file dibuka
      clonedRoot.querySelectorAll('.reveal-section').forEach((sec) => {
        sec.classList.remove('opacity-0', 'translate-y-6');
        sec.classList.add('opacity-100', 'translate-y-0');
      });

      // Tanam foto permanen pada foto hero utama dan mini avatar navigasi
      const clonedHeroImg = clonedRoot.querySelector('#profilePhotoImg');
      if (clonedHeroImg) {
        clonedHeroImg.setAttribute('src', photoDataUrl);
        clonedHeroImg.removeAttribute('onerror');
        clonedHeroImg.removeAttribute('data-fallback-step');
        clonedHeroImg.removeAttribute('data-fallback-applied');
        clonedHeroImg.setAttribute('data-saved-loaded', 'true');
      }

      const clonedNavImg = clonedRoot.querySelector('#navAvatarImg');
      if (clonedNavImg) {
        clonedNavImg.setAttribute('src', photoDataUrl);
        clonedNavImg.removeAttribute('onerror');
        clonedNavImg.removeAttribute('data-fallback-step');
        clonedNavImg.setAttribute('data-saved-loaded', 'true');
      }

      return '<!DOCTYPE html>\n' + clonedRoot.outerHTML;
    }

    /**
     * Menghitung usia secara otomatis berdasarkan tanggal lahir 18 Agustus 2005.
     * @returns {number}
     */
    function calculateAge() {
      const today = new Date();
      const birthDate = new Date(2005, 7, 18);
      let age = today.getFullYear() - birthDate.getFullYear();
      const m = today.getMonth() - birthDate.getMonth();
      if (m < 0 || (m === 0 && today.getDate() < birthDate.getDate())) {
        age--;
      }
      return age;
    }

    /**
     * Inisialisasi seluruh fitur interaktif halaman.
     */
    document.addEventListener('DOMContentLoaded', () => {
      try {
        // 1. Tahun & Usia Dinamis
        const yearEl = document.getElementById('currentYear');
        if (yearEl) yearEl.textContent = new Date().getFullYear();

        const ageBadge = document.getElementById('ageBadge');
        if (ageBadge) ageBadge.textContent = `${calculateAge()} Tahun`;

        // 2. Mode Gelap / Terang
        const rootHtml = document.documentElement;
        const themeToggleBtn = document.getElementById('themeToggleBtn');
        const savedTheme = localStorage.getItem('aldy_profile_theme');

        if (
          savedTheme === 'dark' ||
          (!savedTheme && window.matchMedia && window.matchMedia('(prefers-color-scheme: dark)').matches)
        ) {
          rootHtml.classList.add('dark');
        }

        if (themeToggleBtn) {
          themeToggleBtn.addEventListener('click', () => {
            const isDark = rootHtml.classList.toggle('dark');
            localStorage.setItem('aldy_profile_theme', isDark ? 'dark' : 'light');
            showToast(isDark ? 'Mode gelap diaktifkan' : 'Mode terang diaktifkan', 'info');
          });
        }

        // 3. Menu Mobile
        const mobileMenuBtn = document.getElementById('mobileMenuBtn');
        const mobileMenu = document.getElementById('mobileMenu');
        const menuOpenIcon = document.getElementById('menuOpenIcon');
        const menuCloseIcon = document.getElementById('menuCloseIcon');

        function closeMobileMenu() {
          if (!mobileMenu || !mobileMenuBtn) return;
          mobileMenu.classList.add('hidden');
          mobileMenuBtn.setAttribute('aria-expanded', 'false');
          if (menuOpenIcon) menuOpenIcon.classList.remove('hidden');
          if (menuCloseIcon) menuCloseIcon.classList.add('hidden');
        }

        if (mobileMenuBtn && mobileMenu) {
          mobileMenuBtn.addEventListener('click', () => {
            const isHidden = mobileMenu.classList.toggle('hidden');
            mobileMenuBtn.setAttribute('aria-expanded', String(!isHidden));
            if (menuOpenIcon) menuOpenIcon.classList.toggle('hidden', !isHidden);
            if (menuCloseIcon) menuCloseIcon.classList.toggle('hidden', isHidden);
          });

          document.querySelectorAll('.mobile-nav-link').forEach((link) => {
            link.addEventListener('click', closeMobileMenu);
          });
        }

        // 4. Tombol Cetak CV
        const triggerPrint = () => {
          closeMobileMenu();
          window.print();
        };
        const printCvBtn = document.getElementById('printCvBtn');
        const mobilePrintBtn = document.getElementById('mobilePrintBtn');
        if (printCvBtn) printCvBtn.addEventListener('click', triggerPrint);
        if (mobilePrintBtn) mobilePrintBtn.addEventListener('click', triggerPrint);

        // 5. Rotasi Peran Dinamis
        const roleEl = document.getElementById('dynamicRoleText');
        const roles = [
          'Pelayanan Pelanggan & Kasir (POS)',
          'Operasional Restoran Cepat Saji',
          'Produksi & Pengemasan (QC)',
          'Siap Kerja Shift & Part-Time',
        ];
        let roleIndex = 0;

        if (roleEl) {
          setInterval(() => {
            roleEl.classList.add('opacity-0');
            setTimeout(() => {
              roleIndex = (roleIndex + 1) % roles.length;
              roleEl.textContent = roles[roleIndex];
              roleEl.classList.remove('opacity-0');
            }, 300);
          }, 3400);
        }

        // 6. Sistem Foto Profil Permanen & Ekspor Kode HTML Permanen
        const isLockedExport = rootHtml.dataset.photoLocked === 'true';
        const profileImg = document.getElementById('profilePhotoImg');
        const navAvatarImg = document.getElementById('navAvatarImg');
        const sandboxSetupBar = document.getElementById('sandboxSetupBar');
        const modal = document.getElementById('permanentPhotoModal');
        const openModalBtn = document.getElementById('openPermanentModalBtn');
        const footerPermanentBtn = document.getElementById('footerPermanentBtn');
        const closeModalBtn = document.getElementById('closeModalBtn');
        const fileInput = document.getElementById('permanentFileInput');
        const modalDropZone = document.getElementById('modalDropZone');
        const modalPreviewImg = document.getElementById('modalPreviewImg');
        const modalUploadIcon = document.getElementById('modalUploadIcon');
        const modalFileStatus = document.getElementById('modalFileStatus');
        const exportActionsBox = document.getElementById('exportActionsBox');
        const downloadPermanentHtmlBtn = document.getElementById('downloadPermanentHtmlBtn');
        const copyPermanentHtmlBtn = document.getElementById('copyPermanentHtmlBtn');

        /**
         * Memasang Data URL foto ke seluruh elemen profil dan memperbarui modal.
         * @param {string} dataUrl
         */
        function applyPermanentPhoto(dataUrl) {
          lockedPhotoDataUrl = dataUrl;
          if (profileImg) {
            profileImg.dataset.savedLoaded = 'true';
            profileImg.dataset.fallbackApplied = 'false';
            profileImg.src = dataUrl;
          }
          if (navAvatarImg) {
            navAvatarImg.dataset.savedLoaded = 'true';
            navAvatarImg.src = dataUrl;
          }
          if (sandboxSetupBar) {
            sandboxSetupBar.classList.add('hidden');
          }
          if (modalPreviewImg && modalUploadIcon) {
            modalPreviewImg.src = dataUrl;
            modalPreviewImg.classList.remove('hidden');
            modalUploadIcon.classList.add('hidden');
          }
          if (modalFileStatus) {
            modalFileStatus.textContent = 'Foto aktif & tersimpan permanen di browser ini.';
          }
          if (exportActionsBox) {
            exportActionsBox.classList.remove('hidden');
          }
        }

        function openModal() {
          if (modal) modal.classList.remove('hidden');
        }

        function closeModal() {
          if (modal) modal.classList.add('hidden');
        }

        if (!isLockedExport) {
          // Pulihkan foto permanen otomatis jika pernah disimpan di browser
          loadPersistedPhotoFromBrowser().then((savedDataUrl) => {
            if (savedDataUrl) {
              applyPermanentPhoto(savedDataUrl);
            }
          });

          if (openModalBtn) openModalBtn.addEventListener('click', openModal);
          if (footerPermanentBtn) footerPermanentBtn.addEventListener('click', openModal);
          if (closeModalBtn) closeModalBtn.addEventListener('click', closeModal);
          if (modal) {
            modal.addEventListener('click', (e) => {
              if (e.target === modal) closeModal();
            });
          }

          async function handlePhotoSelection(file) {
            if (!file) return;
            if (!file.type || !file.type.startsWith('image/')) {
              showToast('Harap pilih file gambar (JPG atau PNG).', 'error');
              return;
            }
            try {
              const optimizedUrl = await optimizeImageFile(file);
              applyPermanentPhoto(optimizedUrl);
              await persistPhotoInBrowser(optimizedUrl);
              showToast('Foto profil permanen tersimpan! Kini Anda dapat mengunduh HTML permanen.', 'success');
            } catch (err) {
              console.error('Gagal memproses foto:', err);
              showToast('Gagal memproses file gambar.', 'error');
            }
          }

          if (fileInput) {
            fileInput.addEventListener('change', (e) => {
              const file = e.target.files && e.target.files[0];
              handlePhotoSelection(file);
            });
          }

          if (modalDropZone) {
            ['dragenter', 'dragover'].forEach((evt) => {
              modalDropZone.addEventListener(evt, (e) => {
                e.preventDefault();
                modalDropZone.classList.add('border-indigo-500', 'bg-indigo-50/50', 'dark:bg-indigo-950/40');
              });
            });
            ['dragleave', 'drop'].forEach((evt) => {
              modalDropZone.addEventListener(evt, (e) => {
                e.preventDefault();
                modalDropZone.classList.remove('border-indigo-500', 'bg-indigo-50/50', 'dark:bg-indigo-950/40');
              });
            });
            modalDropZone.addEventListener('drop', (e) => {
              const file = e.dataTransfer && e.dataTransfer.files && e.dataTransfer.files[0];
              if (file) handlePhotoSelection(file);
            });
          }

          // Unduh file index.html baru dengan foto sudah tertanam permanen di dalam kode
          if (downloadPermanentHtmlBtn) {
            downloadPermanentHtmlBtn.addEventListener('click', () => {
              if (!lockedPhotoDataUrl) {
                showToast('Pilih foto terlebih dahulu.', 'error');
                return;
              }
              try {
                const permanentHtml = buildPermanentStandaloneHtml(lockedPhotoDataUrl);
                const blob = new Blob([permanentHtml], { type: 'text/html;charset=utf-8' });
                const url = URL.createObjectURL(blob);
                const a = document.createElement('a');
                a.href = url;
                a.download = 'profil-aldy-raturandang-permanen.html';
                document.body.appendChild(a);
                a.click();
                document.body.removeChild(a);
                setTimeout(() => URL.revokeObjectURL(url), 1000);
                showToast('File HTML permanen berhasil diunduh!', 'success');
              } catch (expErr) {
                console.error('Gagal mengekspor HTML:', expErr);
                showToast('Gagal mengunduh file HTML.', 'error');
              }
            });
          }

          // Salin kode HTML baru yang fotonya sudah tertanam permanen
          if (copyPermanentHtmlBtn) {
            copyPermanentHtmlBtn.addEventListener('click', () => {
              if (!lockedPhotoDataUrl) {
                showToast('Pilih foto terlebih dahulu.', 'error');
                return;
              }
              try {
                const permanentHtml = buildPermanentStandaloneHtml(lockedPhotoDataUrl);
                copyText(permanentHtml, 'Kode HTML permanen berhasil disalin!');
              } catch (copyErr) {
                console.error('Gagal menyalin HTML:', copyErr);
                showToast('Gagal menyalin kode HTML.', 'error');
              }
            });
          }
        }

        // 7. Filter Kategori Pengalaman Kerja
        const filterButtons = document.querySelectorAll('.exp-filter-btn');
        const expCards = document.querySelectorAll('.exp-card');

        filterButtons.forEach((btn) => {
          btn.addEventListener('click', () => {
            const selected = btn.getAttribute('data-filter');

            filterButtons.forEach((b) => {
              b.classList.remove('bg-white', 'dark:bg-slate-900', 'text-slate-900', 'dark:text-white', 'shadow-sm');
              b.classList.add('text-slate-600', 'dark:text-slate-300');
            });
            btn.classList.add('bg-white', 'dark:bg-slate-900', 'text-slate-900', 'dark:text-white', 'shadow-sm');
            btn.classList.remove('text-slate-600', 'dark:text-slate-300');

            expCards.forEach((card) => {
              const category = card.getAttribute('data-category');
              card.classList.toggle('hidden', selected !== 'all' && category !== selected);
            });
          });
        });

        // 8. Animasi Scroll Reveal & Skill Bars
        const revealSections = document.querySelectorAll('.reveal-section');
        if ('IntersectionObserver' in window) {
          const revealObserver = new IntersectionObserver(
            (entries, observer) => {
              entries.forEach((entry) => {
                if (entry.isIntersecting) {
                  entry.target.classList.remove('opacity-0', 'translate-y-6');
                  entry.target.classList.add('opacity-100', 'translate-y-0');

                  entry.target.querySelectorAll('.skill-bar').forEach((bar) => {
                    const targetWidth = bar.getAttribute('data-width');
                    if (targetWidth) bar.style.width = targetWidth;
                  });

                  observer.unobserve(entry.target);
                }
              });
            },
            { threshold: 0.12 }
          );

          revealSections.forEach((sec) => revealObserver.observe(sec));
        } else {
          revealSections.forEach((sec) => {
            sec.classList.remove('opacity-0', 'translate-y-6');
            sec.querySelectorAll('.skill-bar').forEach((bar) => {
              bar.style.width = bar.getAttribute('data-width') || '100%';
            });
          });
        }

        // 9. Progres Bar Scroll, Active Nav & Tombol Kembali ke Atas
        const progressBar = document.getElementById('scrollProgressBar');
        const backToTopBtn = document.getElementById('backToTopBtn');
        const navLinks = document.querySelectorAll('.nav-link');
        const trackedSections = document.querySelectorAll('section[id]');

        function handleScrollEffects() {
          const scrollTop = window.scrollY || document.documentElement.scrollTop;
          const docHeight = document.documentElement.scrollHeight - document.documentElement.clientHeight;
          const progress = docHeight > 0 ? Math.min(100, (scrollTop / docHeight) * 100) : 0;

          if (progressBar) progressBar.style.width = `${progress}%`;

          if (backToTopBtn) {
            const showBtn = scrollTop > 360;
            backToTopBtn.classList.toggle('opacity-0', !showBtn);
            backToTopBtn.classList.toggle('translate-y-4', !showBtn);
            backToTopBtn.classList.toggle('pointer-events-none', !showBtn);
            backToTopBtn.classList.toggle('opacity-100', showBtn);
            backToTopBtn.classList.toggle('translate-y-0', showBtn);
          }

          let currentSectionId = 'beranda';
          trackedSections.forEach((section) => {
            if (scrollTop >= section.offsetTop - 130) {
              currentSectionId = section.getAttribute('id');
            }
          });

          navLinks.forEach((link) => {
            const isActive = link.getAttribute('data-nav') === currentSectionId;
            link.classList.toggle('bg-indigo-50', isActive);
            link.classList.toggle('dark:bg-indigo-950/70', isActive);
            link.classList.toggle('text-indigo-700', isActive);
            link.classList.toggle('dark:text-indigo-300', isActive);
            link.classList.toggle('font-semibold', isActive);
          });
        }

        window.addEventListener('scroll', handleScrollEffects, { passive: true });
        handleScrollEffects();

        if (backToTopBtn) {
          backToTopBtn.addEventListener('click', () => {
            window.scrollTo({ top: 0, behavior: 'smooth' });
          });
        }

        // 10. Formulir Pesan Cepat (WhatsApp & Email)
        const contactForm = document.getElementById('quickContactForm');
        const sendEmailBtn = document.getElementById('sendEmailBtn');

        function getValidatedFormValues() {
          const name = document.getElementById('senderName').value.trim();
          const subject = document.getElementById('senderSubject').value.trim();
          const message = document.getElementById('senderMessage').value.trim();

          if (!name || !subject || !message) {
            showToast('Mohon lengkapi nama, keperluan, dan isi pesan.', 'error');
            return null;
          }
          return { name, subject, message };
        }

        if (contactForm) {
          contactForm.addEventListener('submit', (e) => {
            e.preventDefault();
            const data = getValidatedFormValues();
            if (!data) return;

            const waText = `Halo Aldy Raturandang,\n\nNama: ${data.name}\nKeperluan: ${data.subject}\nPesan: ${data.message}`;
            window.open(`https://wa.me/6289517495408?text=${encodeURIComponent(waText)}`, '_blank', 'noopener,noreferrer');
            showToast('Membuka WhatsApp dengan pesan Anda...', 'success');
          });
        }

        if (sendEmailBtn) {
          sendEmailBtn.addEventListener('click', () => {
            const data = getValidatedFormValues();
            if (!data) return;

            const body = `Halo Aldy Raturandang,\n\nNama: ${data.name}\n\n${data.message}`;
            window.location.href = `mailto:aldyraturandang@gmail.com?subject=${encodeURIComponent(data.subject)}&body=${encodeURIComponent(body)}`;
            showToast('Membuka aplikasi email Anda...', 'info');
          });
        }
      } catch (err) {
        console.error('Kesalahan inisialisasi halaman:', err);
      }
    });
  </script>
</body>
</html>
