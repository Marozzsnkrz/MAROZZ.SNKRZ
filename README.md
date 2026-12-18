```html
<!DOCTYPE html>
<html lang="ar" dir="rtl" class="dark">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>MAROZZ SNKRZ | متجر السنيكرز ولوحة المالك</title>

  <!-- Google Fonts: Cairo (Arabic UI) & Oswald (Bold English Brand/Numbers) -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;500;600;700;800;900&family=Oswald:wght@500;600;700&display=swap" rel="stylesheet" />

  <!-- Tailwind CSS CDN -->
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      darkMode: 'class',
      theme: {
        extend: {
          colors: {
            brand: {
              bg: '#0A0A0A',
              surface: '#111111',
              card: '#161616',
              border: '#262626',
              red: '#E10600',
              redHover: '#FF1A14',
              muted: '#9CA3AF'
            }
          },
          fontFamily: {
            sans: ['Cairo', 'system-ui', 'sans-serif'],
            display: ['Oswald', 'Cairo', 'sans-serif']
          }
        }
      }
    };
  </script>

  <style>
    * { box-sizing: border-box; -webkit-tap-highlight-color: transparent; }
    html, body {
      background-color: #0A0A0A;
      color: #FFFFFF;
      font-family: 'Cairo', system-ui, sans-serif;
      overflow-x: hidden;
      scroll-behavior: smooth;
    }
    .font-en { font-family: 'Oswald', 'Cairo', sans-serif; letter-spacing: 0.03em; }
    .no-scrollbar::-webkit-scrollbar { display: none; }
    .no-scrollbar { -ms-overflow-style: none; scrollbar-width: none; }

    /* Custom Scrollbar for Desktop */
    ::-webkit-scrollbar { width: 6px; height: 6px; }
    ::-webkit-scrollbar-track { background: #0A0A0A; }
    ::-webkit-scrollbar-thumb { background: #2A2A2A; border-radius: 9999px; }
    ::-webkit-scrollbar-thumb:hover { background: #E10600; }

    /* Animations */
    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(8px); }
      to { opacity: 1; transform: translateY(0); }
    }
    @keyframes slideInRight {
      from { transform: translateX(-100%); opacity: 0.8; }
      to { transform: translateX(0); opacity: 1; }
    }
    @keyframes pulseDot {
      0%, 100% { opacity: 1; transform: scale(1); }
      50% { opacity: 0.45; transform: scale(0.85); }
    }
    .animate-fade { animation: fadeIn 0.28s ease-out forwards; }
    .animate-drawer { animation: slideInRight 0.28s cubic-bezier(0.16, 1, 0.3, 1) forwards; }
    .live-dot { animation: pulseDot 1.8s infinite; }

    /* Subtle Hero Lightning Grid */
    .hero-bg {
      background:
        radial-gradient(ellipse 65% 55% at 20% 25%, rgba(225, 6, 0, 0.18), transparent 65%),
        radial-gradient(ellipse 50% 45% at 85% 75%, rgba(225, 6, 0, 0.10), transparent 60%),
        linear-gradient(180deg, #0A0A0A 0%, #0E0E0E 60%, #0A0A0A 100%);
    }
    .street-grid {
      background-image:
        linear-gradient(rgba(255,255,255,0.03) 1px, transparent 1px),
        linear-gradient(90deg, rgba(255,255,255,0.03) 1px, transparent 1px);
      background-size: 36px 36px;
    }

    /* Glassy dark surface */
    .glass-header {
      background: rgba(10, 10, 10, 0.88);
      backdrop-filter: blur(14px);
      -webkit-backdrop-filter: blur(14px);
    }
  </style>
</head>
<body class="min-h-screen flex flex-col selection:bg-brand-red selection:text-white">

  <!-- Toast Container -->
  <div id="toast-container" class="fixed top-4 left-1/2 -translate-x-1/2 z-[120] flex flex-col gap-2 w-[92%] max-w-md pointer-events-none"></div>

  <!-- Top Announcement Bar -->
  <div id="announcement-bar" class="hidden bg-brand-red text-white text-xs sm:text-sm font-bold text-center py-2 px-4 tracking-wide">
    <span id="announcement-text"></span>
  </div>

  <!-- Sticky Header -->
  <header class="sticky top-0 z-40 glass-header border-b border-brand-border/80">
    <div class="max-w-7xl mx-auto px-3 sm:px-6 h-16 flex items-center justify-between gap-2">
      <!-- Brand Logo -->
      <button id="brand-home-btn" class="flex items-center gap-2.5 group shrink-0 text-right focus:outline-none">
        <div class="w-9 h-9 sm:w-10 sm:h-10 rounded-xl bg-brand-surface border border-brand-border flex items-center justify-center group-hover:border-brand-red transition-colors">
          <!-- Custom Inline SVG M + Red Lightning Bolt -->
          <svg viewBox="0 0 64 64" class="w-7 h-7" fill="none" xmlns="http://www.w3.org/2000/svg" aria-label="MAROZZ Logo">
            <path d="M8 50V14H18L32 34L46 14H56V50H46V29L32 48L18 29V50H8Z" fill="#FFFFFF"/>
            <path d="M36 6L24 31H34L27 58L44 27H33L36 6Z" fill="#E10600" stroke="#0A0A0A" stroke-width="2" stroke-linejoin="round"/>
          </svg>
        </div>
        <div class="flex flex-col leading-none">
          <span id="header-store-name" class="font-en font-bold text-lg sm:text-xl text-white tracking-wider">MAROZZ <span class="text-brand-red">SNKRZ</span></span>
          <span class="text-[10px] text-brand-muted font-semibold tracking-wider hidden sm:block">STREETWEAR & SNEAKERS</span>
        </div>
      </button>

      <!-- Header Actions -->
      <div class="flex items-center gap-1.5 sm:gap-2.5">
        <!-- Search Toggle -->
        <button id="search-toggle-btn" aria-label="بحث" class="p-2.5 rounded-xl bg-brand-surface border border-brand-border hover:border-brand-red/70 text-white transition-colors">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M21 21l-4.35-4.35m0 0A7.5 7.5 0 1010.5 18a7.5 7.5 0 006.15-3.35z"/>
          </svg>
        </button>

        <!-- Cart Button -->
        <button id="cart-open-btn" aria-label="سلة التسوق" class="relative p-2.5 rounded-xl bg-brand-surface border border-brand-border hover:border-brand-red/70 text-white transition-colors">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M3 3h2l.4 2M7 13h10l4-8H5.4M7 13L5.4 5M7 13l-2.293 2.293c-.63.63-.184 1.707.707 1.707H17m0 0a2 2 0 100 4 2 2 0 000-4zm-8 2a2 2 0 11-4 0 2 2 0 014 0z"/>
          </svg>
          <span id="cart-badge" class="hidden absolute -top-1.5 -left-1.5 min-w-[20px] h-5 px-1 rounded-full bg-brand-red text-white text-[11px] font-bold font-en flex items-center justify-center shadow-lg">0</span>
        </button>

        <!-- Owner Dashboard Button -->
        <button id="owner-open-btn" class="flex items-center gap-1.5 px-3 py-2.5 rounded-xl bg-brand-red hover:bg-brand-redHover text-white text-xs sm:text-sm font-bold transition-colors shadow-lg shadow-brand-red/20">
          <svg class="w-4 h-4 shrink-0" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M12 15v2m-6 4h12a2 2 0 002-2v-6a2 2 0 00-2-2H6a2 2 0 00-2 2v6a2 2 0 002 2zm10-10V7a4 4 0 00-8 0v4h8z"/>
          </svg>
          <span>لوحة المالك</span>
        </button>
      </div>
    </div>

    <!-- Expandable Search Bar -->
    <div id="header-search-bar" class="hidden border-t border-brand-border/70 bg-brand-surface/95 px-3 sm:px-6 py-2.5">
      <div class="max-w-7xl mx-auto relative flex items-center">
        <svg class="w-4 h-4 text-brand-muted absolute right-3.5 pointer-events-none" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M21 21l-4.35-4.35m0 0A7.5 7.5 0 1010.5 18a7.5 7.5 0 006.15-3.35z"/>
        </svg>
        <input id="store-search-input" type="search" placeholder="ابحث عن موديل أو براند (مثال: Jordan 4, Nike, Adidas)..." class="w-full bg-brand-bg border border-brand-border focus:border-brand-red rounded-xl py-2.5 pr-10 pl-10 text-sm text-white placeholder-brand-muted outline-none transition-colors" />
        <button id="store-search-clear" class="hidden absolute left-3 text-brand-muted hover:text-white text-xs font-bold p-1">مسح</button>
      </div>
    </div>
  </header>

  <!-- Main Storefront View -->
  <main id="storefront-view" class="flex-1">
    <!-- Hero Section -->
    <section class="hero-bg street-grid relative overflow-hidden border-b border-brand-border/70">
      <!-- Accent Lightning Lines -->
      <svg class="absolute -left-16 top-0 h-full w-64 opacity-20 pointer-events-none" viewBox="0 0 200 400" fill="none">
        <path d="M120 0L40 200H110L60 400L170 170H95L120 0Z" fill="#E10600"/>
      </svg>

      <div class="max-w-7xl mx-auto px-4 sm:px-6 py-10 sm:py-16 relative z-10">
        <div class="max-w-2xl">
          <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-brand-surface border border-brand-border text-[11px] sm:text-xs font-bold text-white mb-4">
            <span class="w-2 h-2 rounded-full bg-brand-red live-dot"></span>
            <span>تحديث مباشر للموديلات والأسعار</span>
          </div>
          <h1 id="hero-title" class="text-3xl sm:text-5xl font-black text-white leading-tight mb-3">
            ستايلك يبدأ من <span class="text-brand-red">الخطوة الأولى</span>
          </h1>
          <p id="hero-subtitle" class="text-sm sm:text-base text-brand-muted leading-relaxed mb-6 max-w-xl">
            أحدث موديلات السنيكرز والستريت وير المختارة بعناية — جودة عالية، مقاسات كاملة، وشحن سريع لجميع المحافظات.
          </p>
          <div class="flex flex-wrap items-center gap-3">
            <a href="#catalog-section" class="inline-flex items-center justify-center gap-2 px-6 py-3 rounded-xl bg-brand-red hover:bg-brand-redHover text-white font-bold text-sm transition-all shadow-lg shadow-brand-red/25">
              <span>تصفح الموديلات</span>
              <svg class="w-4 h-4 rotate-180" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M14 5l7 7m0 0l-7 7m7-7H3"/>
              </svg>
            </a>
            <button id="hero-offers-btn" class="inline-flex items-center justify-center gap-2 px-5 py-3 rounded-xl bg-brand-surface hover:bg-brand-card border border-brand-border text-white font-bold text-sm transition-colors">
              <span>العروض والخصومات</span>
              <span class="text-brand-red font-en">%</span>
            </button>
          </div>
        </div>
      </div>
    </section>

    <!-- Catalog Section -->
    <section id="catalog-section" class="max-w-7xl mx-auto px-3 sm:px-6 py-6 sm:py-10">
      <!-- Filter Chips Row -->
      <div class="flex items-center justify-between gap-3 mb-4">
        <h2 class="text-lg sm:text-xl font-black text-white flex items-center gap-2">
          <span class="w-1.5 h-5 bg-brand-red rounded-full inline-block"></span>
          <span>الكولكشن</span>
          <span id="catalog-count" class="text-xs font-en text-brand-muted bg-brand-surface border border-brand-border px-2 py-0.5 rounded-full">0</span>
        </h2>
        <div id="sync-status-pill" class="inline-flex items-center gap-1.5 text-[11px] font-semibold text-emerald-400 bg-emerald-500/10 border border-emerald-500/20 px-2.5 py-1 rounded-full">
          <span class="w-1.5 h-1.5 rounded-full bg-emerald-400 live-dot"></span>
          <span id="sync-status-text">جاري الاتصال...</span>
        </div>
      </div>

      <div id="filter-chips" class="flex items-center gap-2 overflow-x-auto no-scrollbar pb-3 mb-4">
        <!-- Populated dynamically -->
      </div>

      <!-- Loading Skeleton -->
      <div id="store-loading" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-4 gap-3 sm:gap-5">
        <div class="bg-brand-surface border border-brand-border rounded-2xl p-3 animate-pulse">
          <div class="aspect-square rounded-xl bg-brand-card mb-3"></div>
          <div class="h-4 bg-brand-card rounded w-3/4 mb-2"></div>
          <div class="h-3 bg-brand-card rounded w-1/2"></div>
        </div>
        <div class="bg-brand-surface border border-brand-border rounded-2xl p-3 animate-pulse">
          <div class="aspect-square rounded-xl bg-brand-card mb-3"></div>
          <div class="h-4 bg-brand-card rounded w-3/4 mb-2"></div>
          <div class="h-3 bg-brand-card rounded w-1/2"></div>
        </div>
        <div class="bg-brand-surface border border-brand-border rounded-2xl p-3 animate-pulse hidden sm:block">
          <div class="aspect-square rounded-xl bg-brand-card mb-3"></div>
          <div class="h-4 bg-brand-card rounded w-3/4 mb-2"></div>
          <div class="h-3 bg-brand-card rounded w-1/2"></div>
        </div>
        <div class="bg-brand-surface border border-brand-border rounded-2xl p-3 animate-pulse hidden lg:block">
          <div class="aspect-square rounded-xl bg-brand-card mb-3"></div>
          <div class="h-4 bg-brand-card rounded w-3/4 mb-2"></div>
          <div class="h-3 bg-brand-card rounded w-1/2"></div>
        </div>
      </div>

      <!-- Product Grid (2 col mobile, 3 tablet, 4 desktop) -->
      <div id="product-grid" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-4 gap-3 sm:gap-5"></div>

      <!-- Empty State -->
      <div id="store-empty" class="hidden text-center py-16 px-4 bg-brand-surface border border-brand-border rounded-2xl mt-4">
        <div class="w-14 h-14 mx-auto mb-3 rounded-2xl bg-brand-card border border-brand-border flex items-center justify-center text-brand-muted">
          <svg class="w-7 h-7" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M21 21l-4.35-4.35M17 10.5a6.5 6.5 0 11-13 0 6.5 6.5 0 0113 0z"/>
          </svg>
        </div>
        <p class="text-base font-bold text-white mb-1">لا توجد موديلات مطابقة</p>
        <p class="text-xs text-brand-muted mb-4">جرّب تغيير الفلتر أو البحث بكلمة مختلفة.</p>
        <button id="reset-filters-btn" class="px-5 py-2 rounded-xl bg-brand-red text-white text-xs font-bold">عرض كل الموديلات</button>
      </div>
    </section>
  </main>

  <!-- Footer -->
  <footer class="bg-brand-surface border-t border-brand-border mt-auto">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 py-8 flex flex-col sm:flex-row items-center justify-between gap-4">
      <div class="flex items-center gap-3">
        <div class="w-9 h-9 rounded-xl bg-brand-bg border border-brand-border flex items-center justify-center">
          <svg viewBox="0 0 64 64" class="w-6 h-6" fill="none">
            <path d="M8 50V14H18L32 34L46 14H56V50H46V29L32 48L18 29V50H8Z" fill="#FFFFFF"/>
            <path d="M36 6L24 31H34L27 58L44 27H33L36 6Z" fill="#E10600"/>
          </svg>
        </div>
        <div>
          <p class="font-en font-bold text-base text-white">MAROZZ <span class="text-brand-red">SNKRZ</span></p>
          <p class="text-[11px] text-brand-muted">جميع الحقوق محفوظة © <span id="footer-year">2026</span></p>
        </div>
      </div>

      <!-- Social Links (Only shown if set in Settings) -->
      <div id="footer-socials" class="flex items-center gap-2"></div>

      <button id="footer-owner-btn" class="text-xs font-bold text-brand-muted hover:text-white transition-colors underline underline-offset-4">
        دخول المالك
      </button>
    </div>
  </footer>

  <!-- ========================================================= -->
  <!-- PRODUCT DETAIL MODAL                                      -->
  <!-- ========================================================= -->
  <div id="product-modal" class="hidden fixed inset-0 z-50 flex items-end sm:items-center justify-center bg-black/80 backdrop-blur-sm p-0 sm:p-4">
    <div class="bg-brand-surface border border-brand-border rounded-t-3xl sm:rounded-3xl w-full max-w-2xl max-h-[92vh] overflow-y-auto animate-fade">
      <div class="sticky top-0 z-10 flex items-center justify-between px-4 py-3 bg-brand-surface/95 backdrop-blur border-b border-brand-border">
        <span id="pm-brand" class="text-xs font-en font-bold uppercase tracking-wider text-brand-red">BRAND</span>
        <button id="pm-close-btn" class="p-2 rounded-xl bg-brand-card hover:bg-brand-border text-white transition-colors" aria-label="إغلاق">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/>
          </svg>
        </button>
      </div>

      <div class="p-4 sm:p-6">
        <div id="pm-img-wrap" class="aspect-[4/3] sm:aspect-[16/10] w-full rounded-2xl overflow-hidden flex items-center justify-center mb-4 relative border border-brand-border">
          <!-- Image or SVG rendered here -->
        </div>

        <div class="flex flex-wrap items-start justify-between gap-2 mb-3">
          <div>
            <h3 id="pm-name" class="text-xl sm:text-2xl font-black font-en text-white"></h3>
            <div id="pm-badges" class="flex flex-wrap gap-1.5 mt-1.5"></div>
          </div>
          <div class="text-left">
            <div id="pm-price" class="text-xl sm:text-2xl font-black text-white"></div>
            <div id="pm-old-price" class="text-xs text-brand-muted line-through"></div>
          </div>
        </div>

        <p id="pm-desc" class="text-sm text-brand-muted leading-relaxed mb-5"></p>

        <!-- Size Picker -->
        <div class="mb-5">
          <div class="flex items-center justify-between mb-2">
            <label class="text-sm font-bold text-white">اختر المقاس:</label>
            <span id="pm-stock-info" class="text-xs font-semibold text-brand-muted"></span>
          </div>
          <div id="pm-sizes" class="flex flex-wrap gap-2"></div>
        </div>

        <!-- Actions -->
        <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5">
          <button id="pm-add-cart-btn" class="w-full py-3.5 px-4 rounded-xl bg-brand-red hover:bg-brand-redHover text-white font-bold text-sm flex items-center justify-center gap-2 transition-colors disabled:opacity-40 disabled:cursor-not-allowed">
            <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M3 3h2l.4 2M7 13h10l4-8H5.4M7 13L5.4 5M7 13l-2.293 2.293c-.63.63-.184 1.707.707 1.707H17"/>
            </svg>
            <span>أضف للسلة</span>
          </button>
          <button id="pm-whatsapp-btn" class="w-full py-3.5 px-4 rounded-xl bg-[#25D366] hover:bg-[#1fb858] text-black font-black text-sm flex items-center justify-center gap-2 transition-colors">
            <span>اطلب الآن واتساب</span>
          </button>
        </div>
      </div>
    </div>
  </div>

  <!-- ========================================================= -->
  <!-- SHOPPING CART DRAWER                                      -->
  <!-- ========================================================= -->
  <div id="cart-drawer" class="hidden fixed inset-0 z-50 flex justify-end bg-black/75 backdrop-blur-sm">
    <div id="cart-backdrop" class="flex-1"></div>
    <aside class="w-full max-w-md bg-brand-surface border-r border-brand-border h-full flex flex-col animate-drawer">
      <div class="flex items-center justify-between px-4 py-4 border-b border-brand-border">
        <h3 class="text-lg font-black text-white flex items-center gap-2">
          <span>سلة التسوق</span>
          <span id="cart-drawer-count" class="text-xs font-en bg-brand-red text-white px-2 py-0.5 rounded-full">0</span>
        </h3>
        <button id="cart-close-btn" class="p-2 rounded-xl bg-brand-card hover:bg-brand-border text-white">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/>
          </svg>
        </button>
      </div>

      <div class="flex-1 overflow-y-auto p-4 space-y-4">
        <div id="cart-items-list" class="space-y-3"></div>
        <div id="cart-empty-state" class="text-center py-12">
          <p class="text-sm font-bold text-white mb-1">السلة فارغة حالياً</p>
          <p class="text-xs text-brand-muted">أضف الموديلات التي تعجبك واطلبها مباشرة.</p>
        </div>

        <!-- Totals -->
        <div id="cart-totals-box" class="hidden bg-brand-card border border-brand-border rounded-2xl p-3.5 space-y-2 text-sm">
          <div class="flex justify-between text-brand-muted">
            <span>المجموع الفرعي:</span>
            <span id="cart-subtotal" class="font-bold text-white">0 ج.م</span>
          </div>
          <div class="flex justify-between text-brand-muted">
            <span>الشحن:</span>
            <span id="cart-shipping" class="font-bold text-white">0 ج.م</span>
          </div>
          <div id="cart-free-ship-note" class="hidden text-[11px] text-emerald-400 font-semibold"></div>
          <div class="border-t border-brand-border pt-2 flex justify-between text-base font-black">
            <span>الإجمالي:</span>
            <span id="cart-total" class="text-brand-red">0 ج.م</span>
          </div>
        </div>

        <!-- Customer Checkout Form -->
        <form id="checkout-form" class="hidden space-y-3 pt-2">
          <h4 class="text-sm font-black text-white border-b border-brand-border pb-2">بيانات التوصيل</h4>
          <div>
            <label class="block text-xs font-bold text-brand-muted mb-1">الاسم الكامل *</label>
            <input id="co-name" type="text" required placeholder="مثال: أحمد محمد" class="w-full bg-brand-bg border border-brand-border focus:border-brand-red rounded-xl px-3.5 py-2.5 text-sm text-white outline-none" />
          </div>
          <div>
            <label class="block text-xs font-bold text-brand-muted mb-1">رقم الموبايل *</label>
            <input id="co-phone" type="tel" required placeholder="01xxxxxxxxx" class="w-full bg-brand-bg border border-brand-border focus:border-brand-red rounded-xl px-3.5 py-2.5 text-sm text-white outline-none text-left" dir="ltr" />
          </div>
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5">
            <div>
              <label class="block text-xs font-bold text-brand-muted mb-1">المحافظة *</label>
              <input id="co-city" type="text" required placeholder="القاهرة / الجيزة..." class="w-full bg-brand-bg border border-brand-border focus:border-brand-red rounded-xl px-3.5 py-2.5 text-sm text-white outline-none" />
            </div>
            <div>
              <label class="block text-xs font-bold text-brand-muted mb-1">العنوان بالتفصيل *</label>
              <input id="co-address" type="text" required placeholder="الشارع، رقم العمارة..." class="w-full bg-brand-bg border border-brand-border focus:border-brand-red rounded-xl px-3.5 py-2.5 text-sm text-white outline-none" />
            </div>
          </div>
          <div>
            <label class="block text-xs font-bold text-brand-muted mb-1">ملاحظات إضافية (اختياري)</label>
            <textarea id="co-notes" rows="2" placeholder="أي تفاصيل أخرى للتوصيل..." class="w-full bg-brand-bg border border-brand-border focus:border-brand-red rounded-xl px-3.5 py-2 text-sm text-white outline-none resize-none"></textarea>
          </div>

          <button id="co-submit-btn" type="submit" class="w-full py-3.5 px-4 rounded-xl bg-[#25D366] hover:bg-[#1fb858] text-black font-black text-sm flex items-center justify-center gap-2 transition-colors shadow-lg">
            <span>تأكيد الطلب عبر واتساب</span>
          </button>
        </form>
      </div>
    </aside>
  </div>

  <!-- ========================================================= -->
  <!-- OWNER DASHBOARD FULLSCREEN MODAL                          -->
  <!-- ========================================================= -->
  <div id="owner-modal" class="hidden fixed inset-0 z-50 bg-brand-bg flex flex-col overflow-hidden">
    <!-- Dashboard Top Header -->
    <div class="bg-brand-surface border-b border-brand-border px-3 sm:px-6 h-16 flex items-center justify-between gap-2 shrink-0">
      <div class="flex items-center gap-2.5 min-w-0">
        <div class="w-8 h-8 rounded-lg bg-brand-red flex items-center justify-center shrink-0">
          <svg class="w-4 h-4 text-white" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M12 15v2m-6 4h12a2 2 0 002-2v-6a2 2 0 00-2-2H6a2 2 0 00-2 2v6a2 2 0 002 2zm10-10V7a4 4 0 00-8 0v4h8z"/>
          </svg>
        </div>
        <div class="min-w-0">
          <h2 class="text-sm sm:text-base font-black text-white truncate">لوحة المالك — MAROZZ SNKRZ</h2>
          <div class="flex items-center gap-2 text-[10px] sm:text-xs">
            <span class="inline-flex items-center gap-1 text-emerald-400 font-bold">
              <span class="w-1.5 h-1.5 rounded-full bg-emerald-400 live-dot"></span>
              متصل بقاعدة البيانات مباشرة
            </span>
            <span id="owner-email-display" class="text-brand-muted truncate hidden sm:inline"></span>
          </div>
        </div>
      </div>

      <div class="flex items-center gap-2 shrink-0">
        <button id="owner-signout-btn" class="hidden px-3 py-2 rounded-xl bg-brand-card hover:bg-brand-border border border-brand-border text-xs font-bold text-white">تسجيل خروج</button>
        <button id="owner-close-btn" class="px-3 py-2 rounded-xl bg-brand-card hover:bg-brand-border border border-brand-border text-xs font-bold text-white">العودة للمتجر</button>
      </div>
    </div>

    <!-- Owner Auth Screen (Shown when not authorized) -->
    <div id="owner-auth-screen" class="flex-1 overflow-y-auto flex items-center justify-center p-4">
      <div class="w-full max-w-md bg-brand-surface border border-brand-border rounded-3xl p-6 sm:p-8 shadow-2xl">
        <div class="w-14 h-14 mx-auto mb-4 rounded-2xl bg-brand-red/15 border border-brand-red/40 flex items-center justify-center text-brand-red">
          <svg class="w-7 h-7" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M12 15v2m-6 4h12a2 2 0 002-2v-6a2 2 0 00-2-2H6a2 2 0 00-2 2v6a2 2 0 002 2zm10-10V7a4 4 0 00-8 0v4h8z"/>
          </svg>
        </div>

        <h3 id="auth-title" class="text-xl font-black text-center text-white mb-1">تسجيل دخول المالك</h3>
        <p id="auth-subtitle" class="text-xs text-center text-brand-muted mb-6 leading-relaxed">
          سجّل دخولك بحساب Firebase الخاص بالمالك لتعديل المنتجات، الأسعار، الصور، وإدارة الطلبات.
        </p>

        <!-- First-time Setup Notice -->
        <div id="auth-setup-banner" class="hidden mb-5 p-3.5 rounded-2xl bg-amber-500/10 border border-amber-500/30 text-amber-300 text-xs leading-relaxed">
          <p class="font-bold mb-1">إعداد أول مرة للمتجر:</p>
          <p>لم يتم ربط حساب مالك بعد. يمكنك إنشاء حساب بريد إلكتروني وكلمة مرور جديدة بالأسفل أو ربط حسابك الحالي مباشرة كمالك للمتجر.</p>
          <button id="bind-current-account-btn" class="mt-2.5 w-full py-2 px-3 rounded-xl bg-amber-500 hover:bg-amber-400 text-black font-black text-xs transition-colors">
            تعيين هذا الحساب كمالك المتجر
          </button>
        </div>

        <!-- Unauthorized Notice -->
        <div id="auth-unauthorized-banner" class="hidden mb-5 p-3.5 rounded-2xl bg-red-500/10 border border-red-500/30 text-red-300 text-xs leading-relaxed">
          <p class="font-bold mb-1">هذا الحساب غير مصرح له بالدخول كمالك.</p>
          <p id="auth-owner-hint" class="text-[11px] opacity-90"></p>
        </div>

        <!-- Auth Error Box -->
        <div id="auth-error-box" class="hidden mb-4 p-3 rounded-xl bg-red-500/15 border border-red-500/40 text-red-300 text-xs font-semibold"></div>

        <!-- Email / Password Form -->
        <form id="owner-auth-form" class="space-y-3.5">
          <div>
            <label class="block text-xs font-bold text-brand-muted mb-1">البريد الإلكتروني</label>
            <input id="auth-email" type="email" required placeholder="owner@marozz.com" dir="ltr" class="w-full bg-brand-bg border border-brand-border focus:border-brand-red rounded-xl px-3.5 py-2.5 text-sm text-white outline-none text-left" />
          </div>
          <div>
            <label class="block text-xs font-bold text-brand-muted mb-1">كلمة المرور</label>
            <input id="auth-password" type="password" required minlength="6" placeholder="••••••••" dir="ltr" class="w-full bg-brand-bg border border-brand-border focus:border-brand-red rounded-xl px-3.5 py-2.5 text-sm text-white outline-none text-left" />
          </div>

          <button id="auth-submit-btn" type="submit" class="w-full py-3 rounded-xl bg-brand-red hover:bg-brand-redHover text-white font-black text-sm transition-colors">
            دخول للوحة المالك
          </button>
        </form>

        <div class="mt-4 text-center">
          <button id="auth-mode-toggle" class="text-xs font-bold text-brand-muted hover:text-white underline underline-offset-4">
            أول مرة؟ إنشاء حساب مالك جديد
          </button>
        </div>
      </div>
    </div>

    <!-- Owner Dashboard Authenticated Content -->
    <div id="owner-dashboard-content" class="hidden flex-1 flex flex-col overflow-hidden">
      <!-- Live Stats Strip -->
      <div class="bg-brand-surface/70 border-b border-brand-border px-3 sm:px-6 py-3 overflow-x-auto no-scrollbar shrink-0">
        <div class="max-w-7xl mx-auto grid grid-cols-3 sm:grid-cols-6 gap-2 min-w-[320px]">
          <div class="bg-brand-card border border-brand-border rounded-xl p-2.5 text-center">
            <div id="stat-total" class="text-lg font-black font-en text-white">0</div>
            <div class="text-[10px] text-brand-muted font-bold">إجمالي الموديلات</div>
          </div>
          <div class="bg-brand-card border border-brand-border rounded-xl p-2.5 text-center">
            <div id="stat-available" class="text-lg font-black font-en text-emerald-400">0</div>
            <div class="text-[10px] text-brand-muted font-bold">متاح الآن</div>
          </div>
          <div class="bg-brand-card border border-brand-border rounded-xl p-2.5 text-center">
            <div id="stat-out" class="text-lg font-black font-en text-red-400">0</div>
            <div class="text-[10px] text-brand-muted font-bold">نفذت الكمية</div>
          </div>
          <div class="bg-brand-card border border-brand-border rounded-xl p-2.5 text-center">
            <div id="stat-discounts" class="text-lg font-black font-en text-amber-400">0</div>
            <div class="text-[10px] text-brand-muted font-bold">عروض وخصومات</div>
          </div>
          <div class="bg-brand-card border border-brand-border rounded-xl p-2.5 text-center">
            <div id="stat-noprice" class="text-lg font-black font-en text-purple-400">0</div>
            <div class="text-[10px] text-brand-muted font-bold">بدون سعر</div>
          </div>
          <div class="bg-brand-card border border-brand-border rounded-xl p-2.5 text-center">
            <div id="stat-orders" class="text-lg font-black font-en text-brand-red">0</div>
            <div class="text-[10px] text-brand-muted font-bold">طلبات جديدة</div>
          </div>
        </div>
      </div>

      <!-- Tabs Navigation -->
      <div class="bg-brand-surface border-b border-brand-border px-3 sm:px-6 shrink-0">
        <div class="max-w-7xl mx-auto flex gap-1 sm:gap-2 overflow-x-auto no-scrollbar">
          <button data-tab="products" class="owner-tab px-4 py-3 text-xs sm:text-sm font-black border-b-2 border-brand-red text-white whitespace-nowrap">
            المنتجات والأسعار
          </button>
          <button data-tab="orders" class="owner-tab px-4 py-3 text-xs sm:text-sm font-bold border-b-2 border-transparent text-brand-muted hover:text-white whitespace-nowrap flex items-center gap-1.5">
            <span>الطلبات</span>
            <span id="tab-orders-badge" class="hidden px-1.5 py-0.5 text-[10px] font-en bg-brand-red text-white rounded-full">0</span>
          </button>
          <button data-tab="settings" class="owner-tab px-4 py-3 text-xs sm:text-sm font-bold border-b-2 border-transparent text-brand-muted hover:text-white whitespace-nowrap">
            إعدادات المتجر
          </button>
        </div>
      </div>

      <!-- Tab Panels Scroll Area -->
      <div class="flex-1 overflow-y-auto p-3 sm:p-6">
        <div class="max-w-7xl mx-auto">

          <!-- TAB 1: PRODUCTS & PRICES -->
          <div id="tab-products" class="owner-tab-panel space-y-4">
            <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3">
              <div class="flex-1 flex items-center gap-2">
                <input id="admin-search-input" type="search" placeholder="ابحث عن موديل في الكتالوج..." class="flex-1 max-w-sm bg-brand-surface border border-brand-border focus:border-brand-red rounded-xl px-3.5 py-2.5 text-sm text-white outline-none" />
              </div>
              <button id="admin-add-product-btn" class="px-4 py-2.5 rounded-xl bg-brand-red hover:bg-brand-redHover text-white font-black text-sm flex items-center justify-center gap-2 shrink-0 shadow-lg shadow-brand-red/20">
                <span>+ إضافة موديل جديد</span>
              </button>
            </div>

            <!-- Admin Quick Filters -->
            <div id="admin-filters" class="flex items-center gap-2 overflow-x-auto no-scrollbar pb-1">
              <button data-af="all" class="admin-filter-btn px-3 py-1.5 rounded-full text-xs font-bold bg-brand-red text-white shrink-0">الكل</button>
              <button data-af="available" class="admin-filter-btn px-3 py-1.5 rounded-full text-xs font-bold bg-brand-surface border border-brand-border text-brand-muted shrink-0">متاح</button>
              <button data-af="out" class="admin-filter-btn px-3 py-1.5 rounded-full text-xs font-bold bg-brand-surface border border-brand-border text-brand-muted shrink-0">نفذ</button>
              <button data-af="noimg" class="admin-filter-btn px-3 py-1.5 rounded-full text-xs font-bold bg-brand-surface border border-brand-border text-brand-muted shrink-0">بدون صورة</button>
              <button data-af="noprice" class="admin-filter-btn px-3 py-1.5 rounded-full text-xs font-bold bg-brand-surface border border-brand-border text-brand-muted shrink-0">بدون سعر</button>
            </div>

            <!-- Admin Product List (Responsive Cards/Rows) -->
            <div id="admin-products-list" class="space-y-3"></div>
          </div>

          <!-- TAB 2: ORDERS -->
          <div id="tab-orders" class="owner-tab-panel hidden space-y-4">
            <div class="flex items-center justify-between">
              <h3 class="text-base font-black text-white">طلبات العملاء الواردة</h3>
              <span id="orders-count-label" class="text-xs text-brand-muted font-bold">0 طلب</span>
            </div>
            <div id="admin-orders-list" class="space-y-3"></div>
          </div>

          <!-- TAB 3: STORE SETTINGS -->
          <div id="tab-settings" class="owner-tab-panel hidden space-y-5">
            <form id="settings-form" class="bg-brand-surface border border-brand-border rounded-2xl p-4 sm:p-6 space-y-5">
              <h3 class="text-base font-black text-white border-b border-brand-border pb-3">إعدادات المتجر الأساسية</h3>

              <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                <div>
                  <label class="block text-xs font-bold text-brand-muted mb-1">اسم المتجر</label>
                  <input id="set-storeName" type="text" class="w-full bg-brand-bg border border-brand-border focus:border-brand-red rounded-xl px-3.5 py-2.5 text-sm text-white outline-none" />
                </div>
                <div>
                  <label class="block text-xs font-bold text-brand-muted mb-1">شريط الإعلانات العلوي (اتركه فارغاً للإخفاء)</label>
                  <input id="set-announcement" type="text" placeholder="مثال: شحن مجاني للطلبات فوق 2500 ج.م 🔥" class="w-full bg-brand-bg border border-brand-border focus:border-brand-red rounded-xl px-3.5 py-2.5 text-sm text-white outline-none" />
                </div>
                <div>
                  <label class="block text-xs font-bold text-brand-muted mb-1">عنوان البانر الرئيسي</label>
                  <input id="set-heroTitle" type="text" class="w-full bg-brand-bg border border-brand-border focus:border-brand-red rounded-xl px-3.5 py-2.5 text-sm text-white outline-none" />
                </div>
                <div>
                  <label class="block text-xs font-bold text-brand-muted mb-1">وصف البانر الرئيسي</label>
                  <input id="set-heroSubtitle" type="text" class="w-full bg-brand-bg border border-brand-border focus:border-brand-red rounded-xl px-3.5 py-2.5 text-sm text-white outline-none" />
                </div>
              </div>

              <div class="grid grid-cols-1 sm:grid-cols-3 gap-4 pt-2 border-t border-brand-border">
                <div>
                  <label class="block text-xs font-bold text-brand-muted mb-1">رقم الواتساب (مثال: 010... يتحول تلقائياً لـ 2010...)</label>
                  <div class="flex gap-2">
                    <input id="set-whatsapp" type="tel" dir="ltr" placeholder="01012345678" class="flex-1 bg-brand-bg border border-brand-border focus:border-brand-red rounded-xl px-3 py-2.5 text-sm text-white outline-none text-left" />
                    <button id="test-wa-btn" type="button" class="px-3 py-2 rounded-xl bg-[#25D366]/15 border border-[#25D366]/40 text-[#25D366] text-xs font-bold shrink-0">تجربة</button>
                  </div>
                </div>
                <div>
                  <label class="block text-xs font-bold text-brand-muted mb-1">تكلفة الشحن (ج.م)</label>
                  <input id="set-shippingFee" type="number" min="0" class="w-full bg-brand-bg border border-brand-border focus:border-brand-red rounded-xl px-3.5 py-2.5 text-sm text-white outline-none font-en" />
                </div>
                <div>
                  <label class="block text-xs font-bold text-brand-muted mb-1">حد الشحن المجاني (0 = معطل)</label>
                  <input id="set-freeShippingMin" type="number" min="0" class="w-full bg-brand-bg border border-brand-border focus:border-brand-red rounded-xl px-3.5 py-2.5 text-sm text-white outline-none font-en" />
                </div>
              </div>

              <div class="grid grid-cols-1 sm:grid-cols-3 gap-4 pt-2 border-t border-brand-border">
                <div>
                  <label class="block text-xs font-bold text-brand-muted mb-1">رابط Instagram</label>
                  <input id="set-instagram" type="url" dir="ltr" placeholder="https://instagram.com/..." class="w-full bg-brand-bg border border-brand-border focus:border-brand-red rounded-xl px-3.5 py-2.5 text-sm text-white outline-none text-left" />
                </div>
                <div>
                  <label class="block text-xs font-bold text-brand-muted mb-1">رابط Facebook</label>
                  <input id="set-facebook" type="url" dir="ltr" placeholder="https://facebook.com/..." class="w-full bg-brand-bg border border-brand-border focus:border-brand-red rounded-xl px-3.5 py-2.5 text-sm text-white outline-none text-left" />
                </div>
                <div>
                  <label class="block text-xs font-bold text-brand-muted mb-1">رابط TikTok</label>
                  <input id="set-tiktok" type="url" dir="ltr" placeholder="https://tiktok.com/@..." class="w-full bg-brand-bg border border-brand-border focus:border-brand-red rounded-xl px-3.5 py-2.5 text-sm text-white outline-none text-left" />
                </div>
              </div>

              <div class="flex items-center justify-between bg-brand-card border border-brand-border rounded-xl p-3.5">
                <div>
                  <p class="text-sm font-bold text-white">عرض الأسعار للعملاء</p>
                  <p class="text-xs text-brand-muted">عند الإيقاف سيظهر "السعر عند الاستفسار" على جميع الموديلات.</p>
                </div>
                <label class="relative inline-flex items-center cursor-pointer">
                  <input id="set-showPrices" type="checkbox" class="sr-only peer" />
                  <div class="w-11 h-6 bg-brand-border rounded-full peer peer-checked:bg-brand-red after:content-[''] after:absolute after:top-0.5 after:right-0.5 after:bg-white after:rounded-full after:h-5 after:w-5 after:transition-all peer-checked:after:-translate-x-5"></div>
                </label>
              </div>

              <button id="save-settings-btn" type="submit" class="w-full sm:w-auto px-8 py-3 rounded-xl bg-brand-red hover:bg-brand-redHover text-white font-black text-sm transition-colors">
                حفظ إعدادات المتجر
              </button>
            </form>

            <!-- Tools & Backup Card -->
            <div class="bg-brand-surface border border-brand-border rounded-2xl p-4 sm:p-6 space-y-4">
              <h3 class="text-base font-black text-white border-b border-brand-border pb-3">النسخ الاحتياطي والأدوات المتقدمة</h3>
              <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-3">
                <button id="export-json-btn" type="button" class="px-4 py-3 rounded-xl bg-brand-card hover:bg-brand-border border border-brand-border text-xs font-bold text-white transition-colors">
                  تصدير نسخة احتياطية (JSON)
                </button>
                <label class="px-4 py-3 rounded-xl bg-brand-card hover:bg-brand-border border border-brand-border text-xs font-bold text-white text-center cursor-pointer transition-colors">
                  استيراد نسخة احتياطية (JSON)
                  <input id="import-json-input" type="file" accept="application/json" class="hidden" />
                </label>
                <button id="seed-missing-btn" type="button" class="px-4 py-3 rounded-xl bg-brand-card hover:bg-brand-border border border-brand-border text-xs font-bold text-amber-300 transition-colors">
                  إضافة الموديلات الافتراضية الناقصة
                </button>
                <button id="view-rules-btn" type="button" class="px-4 py-3 rounded-xl bg-brand-card hover:bg-brand-border border border-brand-border text-xs font-bold text-emerald-400 transition-colors">
                  عرض قواعد الأمان (Firestore Rules)
                </button>
              </div>
            </div>
          </div>

        </div>
      </div>
    </div>
  </div>

  <!-- ========================================================= -->
  <!-- ADD / EDIT PRODUCT MODAL                                  -->
  <!-- ========================================================= -->
  <div id="product-form-modal" class="hidden fixed inset-0 z-[60] flex items-end sm:items-center justify-center bg-black/80 backdrop-blur-sm p-0 sm:p-4">
    <div class="bg-brand-surface border border-brand-border rounded-t-3xl sm:rounded-3xl w-full max-w-2xl max-h-[94vh] flex flex-col overflow-hidden animate-fade">
      <div class="flex items-center justify-between px-4 sm:px-6 py-4 border-b border-brand-border shrink-0">
        <h3 id="pf-title" class="text-base sm:text-lg font-black text-white">إضافة موديل جديد</h3>
        <button id="pf-close-btn" class="p-2 rounded-xl bg-brand-card hover:bg-brand-border text-white">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/>
          </svg>
        </button>
      </div>

      <form id="product-form" class="flex-1 overflow-y-auto p-4 sm:p-6 space-y-4">
        <input id="pf-id" type="hidden" />

        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
          <div>
            <label class="block text-xs font-bold text-brand-muted mb-1">اسم الموديل *</label>
            <input id="pf-name" type="text" required placeholder="مثال: Jordan 4 Retro" class="w-full bg-brand-bg border border-brand-border focus:border-brand-red rounded-xl px-3.5 py-2.5 text-sm text-white outline-none" />
          </div>
          <div>
            <label class="block text-xs font-bold text-brand-muted mb-1">الماركة / القسم *</label>
            <select id="pf-brand" class="w-full bg-brand-bg border border-brand-border focus:border-brand-red rounded-xl px-3.5 py-2.5 text-sm text-white outline-none">
              <option value="Jordan">Jordan</option>
              <option value="Nike">Nike</option>
              <option value="Adidas">Adidas</option>
              <option value="Asics">Asics</option>
              <option value="New Balance">New Balance</option>
              <option value="Zara">Zara</option>
              <option value="أخرى">أخرى</option>
            </select>
          </div>
        </div>

        <div class="grid grid-cols-2 sm:grid-cols-4 gap-3">
          <div>
            <label class="block text-xs font-bold text-brand-muted mb-1">السعر الحالي (ج.م)</label>
            <input id="pf-price" type="number" min="0" value="0" class="w-full bg-brand-bg border border-brand-border focus:border-brand-red rounded-xl px-3 py-2.5 text-sm text-white outline-none font-en" />
          </div>
          <div>
            <label class="block text-xs font-bold text-brand-muted mb-1">السعر قبل الخصم</label>
            <input id="pf-oldPrice" type="number" min="0" value="0" class="w-full bg-brand-bg border border-brand-border focus:border-brand-red rounded-xl px-3 py-2.5 text-sm text-white outline-none font-en" />
          </div>
          <div>
            <label class="block text-xs font-bold text-brand-muted mb-1">الشارة</label>
            <select id="pf-badge" class="w-full bg-brand-bg border border-brand-border focus:border-brand-red rounded-xl px-2.5 py-2.5 text-sm text-white outline-none">
              <option value="">بدون</option>
              <option value="جديد">جديد</option>
              <option value="خصم">خصم</option>
              <option value="الأكثر مبيعاً">الأكثر مبيعاً</option>
              <option value="كمية محدودة">كمية محدودة</option>
            </select>
          </div>
          <div>
            <label class="block text-xs font-bold text-brand-muted mb-1">الكمية بالمخزون</label>
            <input id="pf-stock" type="number" min="0" placeholder="اختياري" class="w-full bg-brand-bg border border-brand-border focus:border-brand-red rounded-xl px-3 py-2.5 text-sm text-white outline-none font-en" />
          </div>
        </div>

        <div id="pf-discount-preview" class="hidden text-xs font-bold text-emerald-400"></div>

        <div class="grid grid-cols-2 gap-3">
          <div>
            <label class="block text-xs font-bold text-brand-muted mb-1">خلفية كارت المنتج</label>
            <div class="grid grid-cols-2 gap-2">
              <label class="cursor-pointer">
                <input type="radio" name="pf-cardBg" value="black" checked class="sr-only peer" />
                <div class="py-2 rounded-xl border border-brand-border bg-brand-bg text-center text-xs font-bold text-brand-muted peer-checked:border-brand-red peer-checked:text-white">أسود</div>
              </label>
              <label class="cursor-pointer">
                <input type="radio" name="pf-cardBg" value="white" class="sr-only peer" />
                <div class="py-2 rounded-xl border border-brand-border bg-white text-center text-xs font-bold text-neutral-600 peer-checked:border-brand-red peer-checked:ring-2 peer-checked:ring-brand-red peer-checked:text-black">أبيض</div>
              </label>
            </div>
          </div>
          <div>
            <label class="block text-xs font-bold text-brand-muted mb-1">الحالة</label>
            <label class="flex items-center justify-between bg-brand-bg border border-brand-border rounded-xl px-3 py-2 cursor-pointer">
              <span class="text-xs font-bold text-white">متاح للبيع</span>
              <input id="pf-available" type="checkbox" checked class="w-4 h-4 accent-brand-red" />
            </label>
          </div>
        </div>

        <!-- Sizes Selector -->
        <div>
          <label class="block text-xs font-bold text-brand-muted mb-2">المقاسات المتاحة:</label>
          <div id="pf-sizes-chips" class="flex flex-wrap gap-1.5 mb-2"></div>
          <div class="flex gap-2 max-w-[220px]">
            <input id="pf-custom-size" type="text" placeholder="مقاس مخصص" class="flex-1 bg-brand-bg border border-brand-border rounded-xl px-3 py-1.5 text-xs text-white outline-none" />
            <button id="pf-add-size-btn" type="button" class="px-3 py-1.5 rounded-xl bg-brand-card border border-brand-border text-xs font-bold text-white">إضافة</button>
          </div>
        </div>

        <!-- Real Image Uploader -->
        <div class="bg-brand-card border border-brand-border rounded-2xl p-3.5 space-y-3">
          <div class="flex items-center justify-between">
            <label class="text-xs font-black text-white">صورة المنتج (ضغط تلقائي سريع)</label>
            <button id="pf-toggle-url-btn" type="button" class="text-[11px] font-bold text-brand-red hover:underline">استخدام رابط خارجي</button>
          </div>

          <!-- Upload Dropzone -->
          <div id="pf-dropzone" class="border-2 border-dashed border-brand-border hover:border-brand-red rounded-xl p-4 text-center cursor-pointer transition-colors bg-brand-bg/50">
            <input id="pf-file-input" type="file" accept="image/*" class="hidden" />
            <svg class="w-7 h-7 mx-auto mb-1.5 text-brand-muted" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M4 16l4.586-4.586a2 2 0 012.828 0L16 16m-2-2l1.586-1.586a2 2 0 012.828 0L20 14m-6-6h.01M6 20h12a2 2 0 002-2V6a2 2 0 00-2-2H6a2 2 0 00-2 2v12a2 2 0 002 2z"/>
            </svg>
            <p class="text-xs font-bold text-white">اضغط لرفع صورة من الكاميرا أو المعرض</p>
            <p class="text-[10px] text-brand-muted mt-0.5">أو اسحب الصورة هنا — سيتم ضغطها لأقل من 280KB تلقائياً</p>
          </div>

          <!-- URL Input (Toggleable) -->
          <div id="pf-url-wrap" class="hidden">
            <input id="pf-imageUrl" type="url" dir="ltr" placeholder="https://example.com/sneaker.jpg" class="w-full bg-brand-bg border border-brand-border focus:border-brand-red rounded-xl px-3.5 py-2 text-xs text-white outline-none text-left" />
          </div>

          <!-- Preview -->
          <div id="pf-img-preview-wrap" class="hidden flex items-center gap-3 bg-brand-bg border border-brand-border rounded-xl p-2.5">
            <img id="pf-img-preview" src="" alt="Preview" class="w-16 h-16 object-contain rounded-lg bg-black border border-brand-border" />
            <div class="flex-1 min-w-0">
              <div id="pf-img-stats" class="text-[11px] font-bold text-emerald-400"></div>
              <button id="pf-remove-img-btn" type="button" class="mt-1 text-[11px] font-bold text-red-400 hover:underline">إزالة الصورة</button>
            </div>
          </div>
        </div>

        <div>
          <label class="block text-xs font-bold text-brand-muted mb-1">وصف مختصر</label>
          <textarea id="pf-description" rows="2" placeholder="تفاصيل الخامة أو الفيت..." class="w-full bg-brand-bg border border-brand-border focus:border-brand-red rounded-xl px-3.5 py-2 text-sm text-white outline-none resize-none"></textarea>
        </div>

        <div class="flex gap-2.5 pt-2">
          <button id="pf-save-btn" type="submit" class="flex-1 py-3 rounded-xl bg-brand-red hover:bg-brand-redHover text-white font-black text-sm transition-colors">
            حفظ الموديل
          </button>
          <button id="pf-cancel-btn" type="button" class="px-5 py-3 rounded-xl bg-brand-card border border-brand-border text-white font-bold text-sm">
            إلغاء
          </button>
        </div>
      </form>
    </div>
  </div>

  <!-- ========================================================= -->
  <!-- CUSTOM CONFIRM MODAL (No window.confirm)                  -->
  <!-- ========================================================= -->
  <div id="confirm-modal" class="hidden fixed inset-0 z-[80] flex items-center justify-center bg-black/80 backdrop-blur-sm p-4">
    <div class="bg-brand-surface border border-brand-border rounded-2xl w-full max-w-sm p-5 text-center animate-fade">
      <h4 id="confirm-title" class="text-base font-black text-white mb-2">تأكيد الحذف</h4>
      <p id="confirm-message" class="text-xs text-brand-muted mb-5 leading-relaxed"></p>
      <div class="flex gap-2.5">
        <button id="confirm-yes-btn" class="flex-1 py-2.5 rounded-xl bg-brand-red hover:bg-brand-redHover text-white font-black text-sm">نعم، حذف</button>
        <button id="confirm-no-btn" class="flex-1 py-2.5 rounded-xl bg-brand-card border border-brand-border text-white font-bold text-sm">إلغاء</button>
      </div>
    </div>
  </div>

  <!-- ========================================================= -->
  <!-- FIRESTORE SECURITY RULES MODAL                            -->
  <!-- ========================================================= -->
  <div id="rules-modal" class="hidden fixed inset-0 z-[80] flex items-center justify-center bg-black/80 backdrop-blur-sm p-4">
    <div class="bg-brand-surface border border-brand-border rounded-2xl w-full max-w-xl p-5 space-y-3 animate-fade">
      <div class="flex items-center justify-between">
        <h4 class="text-base font-black text-white">قواعد الأمان لـ Firestore (Security Rules)</h4>
        <button id="rules-close-btn" class="p-1.5 rounded-lg bg-brand-card text-white text-xs font-bold">إغلاق</button>
      </div>
      <p class="text-xs text-brand-muted">انسخ هذه القواعد وضعها في لوحة تحكم Firebase عند النشر الخارجي لحماية تعديلات المنتجات والإعدادات:</p>
      <pre id="rules-code" dir="ltr" class="bg-brand-bg border border-brand-border rounded-xl p-3.5 text-[11px] text-emerald-300 overflow-x-auto leading-relaxed font-mono"></pre>
      <button id="copy-rules-btn" class="w-full py-2.5 rounded-xl bg-brand-red hover:bg-brand-redHover text-white font-black text-xs">نسخ القواعد</button>
    </div>
  </div>

  <!-- ========================================================= -->
  <!-- FIREBASE & APPLICATION SCRIPT (ES MODULE)                 -->
  <!-- ========================================================= -->
  <script type="module">
    import { initializeApp } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-app.js";
    import {
      getAuth,
      signInAnonymously,
      signInWithCustomToken,
      signInWithEmailAndPassword,
      createUserWithEmailAndPassword,
      signOut,
      onAuthStateChanged
    } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-auth.js";
    import {
      getFirestore,
      doc,
      setDoc,
      updateDoc,
      deleteDoc,
      addDoc,
      onSnapshot,
      collection,
      writeBatch,
      getDocs
    } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-firestore.js";

    // ---------- ENVIRONMENT CONFIG ----------
    const appId = typeof __app_id !== 'undefined' ? __app_id : 'marozz-snkrz-app';
    let firebaseConfig = null;
    try {
      firebaseConfig = typeof __firebase_config !== 'undefined' ? JSON.parse(__firebase_config) : null;
    } catch (e) {
      console.error('Failed to parse __firebase_config:', e);
    }

    // ---------- STATE ----------
    let app = null, auth = null, db = null;
    let currentUser = null;
    let authMode = 'signin'; // 'signin' | 'signup'
    let products = [];
    let orders = [];
    let cart = [];
    let storeSettings = {
      storeName: 'MAROZZ SNKRZ',
      heroTitle: 'ستايلك يبدأ من الخطوة الأولى',
      heroSubtitle: 'أحدث موديلات السنيكرز والستريت وير المختارة بعناية — جودة عالية، مقاسات كاملة، وشحن سريع لجميع المحافظات.',
      announcement: '',
      whatsapp: '',
      shippingFee: 70,
      freeShippingMin: 0,
      instagram: '',
      facebook: '',
      tiktok: '',
      showPrices: true,
      ownerUid: '',
      ownerEmail: ''
    };

    let activeFilter = 'الكل';
    let storeSearch = '';
    let adminFilter = 'all';
    let adminSearch = '';
    let activeProductModal = null;
    let selectedModalSize = null;
    let currentFormSizes = [40, 41, 42, 43, 44, 45];
    let currentCompressedDataUrl = '';
    let pendingConfirmAction = null;
    let seedingDone = false;

    const DEFAULT_SIZES_ALL = [36, 37, 38, 39, 40, 41, 42, 43, 44, 45, 46];
    const FILTER_OPTIONS = ['الكل', 'خصومات', 'Jordan', 'Nike', 'Adidas', 'Asics', 'New Balance', 'Zara', 'متاح فقط'];

    const SEED_PRODUCTS = [
      { name: 'Adidas Adistar', brand: 'Adidas', price: 1500, oldPrice: 1700, badge: 'خصم', available: true, cardBg: 'black', sizes: [40,41,42,43,44,45], sortOrder: 1, description: 'موديل رياضي عصري مريح جداً للمشي والاستخدام اليومي.' },
      { name: 'Asics Gel', brand: 'Asics', price: 1500, oldPrice: 1700, badge: 'خصم', available: true, cardBg: 'black', sizes: [40,41,42,43,44,45], sortOrder: 2, description: 'نعل Gel مريح مع تصميم ستريت وير أنيق.' },
      { name: 'Nike Air Force 1', brand: 'Nike', price: 1200, oldPrice: 1400, badge: 'خصم', available: true, cardBg: 'white', sizes: [40,41,42,43,44,45], sortOrder: 3, description: 'كلاسيك Nike الأيقوني، أساسي في كل دولاب.' },
      { name: 'Jordan 4 White Oreo', brand: 'Jordan', price: 0, oldPrice: 0, badge: 'جديد', available: true, cardBg: 'black', sizes: [40,41,42,43,44,45], sortOrder: 4, description: 'تفاصيل White Oreo الفخمة مع خامة ممتازة.' },
      { name: 'Jordan 4 Black Cat', brand: 'Jordan', price: 0, oldPrice: 0, badge: 'جديد', available: true, cardBg: 'white', sizes: [40,41,42,43,44,45], sortOrder: 5, description: 'لون أسود كامل جريء ومناسب لكل الإطلالات.' },
      { name: 'Jordan 4 Fire Red', brand: 'Jordan', price: 0, oldPrice: 0, badge: 'جديد', available: true, cardBg: 'black', sizes: [40,41,42,43,44,45], sortOrder: 6, description: 'لمسات الأحمر الناري الكلاسيكية من Jordan 4.' },
      { name: 'Jordan 4 White Cement', brand: 'Jordan', price: 0, oldPrice: 0, badge: 'جديد', available: true, cardBg: 'black', sizes: [40,41,42,43,44,45], sortOrder: 7, description: 'تصميم White Cement الأسطوري بتفاصيل متقنة.' },
      { name: 'New Balance 530', brand: 'New Balance', price: 0, oldPrice: 0, badge: 'جديد', available: true, cardBg: 'white', sizes: [40,41,42,43,44,45], sortOrder: 8, description: 'خفة وراحة فائقة بلمسة ريترو تريندي.' },
      { name: 'Zara Platform', brand: 'Zara', price: 0, oldPrice: 0, badge: 'جديد', available: true, cardBg: 'black', sizes: [37,38,39,40,41], sortOrder: 9, description: 'نعل بلاتفورم أنيق يجمع بين الراحة والستايل.' }
    ];

    // ---------- HELPERS ----------
    function escapeHtml(str) {
      return String(str ?? '')
        .replace(/&/g, '&amp;')
        .replace(/</g, '&lt;')
        .replace(/>/g, '&gt;')
        .replace(/"/g, '&quot;')
        .replace(/'/g, '&#39;');
    }

    function showToast(msg, type = 'info') {
      const container = document.getElementById('toast-container');
      if (!container) return;
      const el = document.createElement('div');
      const colors = {
        success: 'bg-emerald-600/95 border-emerald-400/50 text-white',
        error: 'bg-red-600/95 border-red-400/50 text-white',
        warning: 'bg-amber-500/95 border-amber-300/50 text-black',
        info: 'bg-brand-card/95 border-brand-border text-white'
      };
      el.className = `pointer-events-auto border rounded-2xl px-4 py-3 text-xs sm:text-sm font-bold shadow-2xl text-center animate-fade ${colors[type] || colors.info}`;
      el.textContent = msg;
      container.appendChild(el);
      setTimeout(() => {
        el.style.opacity = '0';
        el.style.transition = 'opacity 0.25s';
        setTimeout(() => el.remove(), 260);
      }, 3200);
    }

    function openConfirm(title, message, onYes) {
      document.getElementById('confirm-title').textContent = title;
      document.getElementById('confirm-message').textContent = message;
      pendingConfirmAction = onYes;
      document.getElementById('confirm-modal').classList.remove('hidden');
    }

    function normalizeWhatsApp(raw) {
      let digits = String(raw || '').replace(/\D/g, '');
      if (digits.startsWith('00')) digits = digits.slice(2);
      if (digits.startsWith('01') && digits.length === 11) digits = '20' + digits.slice(1);
      else if (digits.startsWith('1') && digits.length === 10) digits = '20' + digits;
      return digits;
    }

    function calcDiscount(price, oldPrice) {
      const p = Number(price) || 0;
      const o = Number(oldPrice) || 0;
      if (p > 0 && o > p) return Math.round(((o - p) / o) * 100);
      return 0;
    }

    function formatPriceText(product) {
      if (!storeSettings.showPrices || !(Number(product.price) > 0)) {
        return 'السعر عند الاستفسار';
      }
      return `${Number(product.price).toLocaleString('en-US')} ج.م`;
    }

    function sneakerPlaceholderSvg(cardBg = 'black') {
      const isWhite = cardBg === 'white';
      const stroke = isWhite ? '#111111' : '#FFFFFF';
      const fillSub = isWhite ? '#E5E7EB' : '#1F1F1F';
      const accent = '#E10600';
      return `
        <svg viewBox="0 0 240 140" class="w-4/5 h-4/5 opacity-90" fill="none" xmlns="http://www.w3.org/2000/svg">
          <path d="M22 98C22 86 28 60 36 46L70 58C88 64 104 42 122 36C128 34 134 40 138 48C144 60 158 72 182 78C204 83 218 90 218 102C218 110 210 114 198 114H36C27 114 22 108 22 98Z" fill="${fillSub}" stroke="${stroke}" stroke-width="3.5" stroke-linejoin="round"/>
          <path d="M24 102H216" stroke="${accent}" stroke-width="4" stroke-linecap="round"/>
          <path d="M88 64L104 72M98 54L114 62M108 44L124 52" stroke="${stroke}" stroke-width="3" stroke-linecap="round"/>
          <path d="M138 88L164 76L158 92L182 84" stroke="${accent}" stroke-width="3.5" stroke-linecap="round" stroke-linejoin="round"/>
        </svg>
      `;
    }

    function getProductMediaHtml(product, imgClass = 'w-full h-full object-contain p-2') {
      const src = product.imageDataUrl || product.imageUrl || '';
      if (src) {
        return `<img src="${escapeHtml(src)}" alt="${escapeHtml(product.name)}" class="${imgClass}" loading="lazy" />`;
      }
      return sneakerPlaceholderSvg(product.cardBg);
    }

    function translateAuthError(code) {
      const map = {
        'auth/invalid-email': 'صيغة البريد الإلكتروني غير صحيحة.',
        'auth/user-not-found': 'لا يوجد حساب مسجل بهذا البريد الإلكتروني.',
        'auth/wrong-password': 'كلمة المرور غير صحيحة.',
        'auth/invalid-credential': 'بيانات الدخول غير صحيحة. تأكد من البريد وكلمة المرور.',
        'auth/email-already-in-use': 'هذا البريد الإلكتروني مستخدم بالفعل. يمكنك تسجيل الدخول به.',
        'auth/weak-password': 'كلمة المرور ضعيفة، يجب أن تكون 6 أحرف على الأقل.',
        'auth/too-many-requests': 'محاولات كثيرة متتالية، يرجى الانتظار قليلاً ثم المحاولة مرة أخرى.',
        'auth/operation-not-allowed': 'تسجيل الدخول بالبريد الإلكتروني غير مفعّل في إعدادات Firebase.'
      };
      return map[code] || `حدث خطأ في المصادقة (${code || 'غير معروف'}).`;
    }

    // ---------- FIRESTORE PATH HELPERS (RULE 1) ----------
    function productsColRef() {
      return collection(db, 'artifacts', appId, 'public', 'data', 'products');
    }
    function productDocRef(id) {
      return doc(db, 'artifacts', appId, 'public', 'data', 'products', id);
    }
    function settingsDocRef() {
      return doc(db, 'artifacts', appId, 'public', 'data', 'settings', 'store');
    }
    function ordersColRef() {
      return collection(db, 'artifacts', appId, 'public', 'data', 'orders');
    }
    function orderDocRef(id) {
      return doc(db, 'artifacts', appId, 'public', 'data', 'orders', id);
    }

    // ---------- INITIALIZE FIREBASE ----------
    async function initFirebase() {
      const statusText = document.getElementById('sync-status-text');
      if (!firebaseConfig) {
        statusText.textContent = 'وضع العرض فقط';
        products = SEED_PRODUCTS.map((p, i) => ({ id: 'local-' + i, ...p }));
        renderAll();
        return;
      }

      try {
        app = initializeApp(firebaseConfig);
        auth = getAuth(app);
        db = getFirestore(app);

        // RULE 3: Authenticate FIRST before attaching Firestore listeners
        if (typeof __initial_auth_token !== 'undefined' && __initial_auth_token) {
          await signInWithCustomToken(auth, __initial_auth_token);
        } else {
          await signInAnonymously(auth);
        }

        onAuthStateChanged(auth, (user) => {
          currentUser = user;
          updateOwnerAuthUI();
          if (user) {
            attachFirestoreListeners();
          }
        });
      } catch (err) {
        console.error('Firebase init error:', err);
        statusText.textContent = 'خطأ في الاتصال';
        showToast('تعذّر الاتصال بقاعدة البيانات مباشرة.', 'error');
      }
    }

    let listenersAttached = false;
    function attachFirestoreListeners() {
      if (listenersAttached || !currentUser || !db) return;
      listenersAttached = true;

      const statusText = document.getElementById('sync-status-text');

      // 1. Settings listener
      onSnapshot(settingsDocRef(), (snap) => {
        if (snap.exists()) {
          storeSettings = { ...storeSettings, ...snap.data() };
        }
        renderSettingsToStorefront();
        fillSettingsForm();
        updateOwnerAuthUI();
        renderStoreGrid();
        renderCart();
      }, (err) => {
        console.error('Settings snapshot error:', err);
      });

      // 2. Products listener
      onSnapshot(productsColRef(), async (snap) => {
        document.getElementById('store-loading')?.classList.add('hidden');
        statusText.textContent = 'متصل مباشرة';

        if (snap.empty && !seedingDone) {
          seedingDone = true;
          try {
            const batch = writeBatch(db);
            const now = Date.now();
            SEED_PRODUCTS.forEach((p, idx) => {
              const newDoc = doc(productsColRef());
              batch.set(newDoc, {
                ...p,
                stock: null,
                imageDataUrl: '',
                imageUrl: '',
                createdAt: now + idx,
                updatedAt: now + idx
              });
            });
            await batch.commit();
            return;
          } catch (seedErr) {
            console.error('Seed error:', seedErr);
          }
        }

        products = snap.docs.map(d => ({ id: d.id, ...d.data() }));
        products.sort((a, b) => (a.sortOrder ?? 999) - (b.sortOrder ?? 999) || (b.createdAt ?? 0) - (a.createdAt ?? 0));
        renderAll();
      }, (err) => {
        console.error('Products snapshot error:', err);
        statusText.textContent = 'تعذّر التحديث';
        document.getElementById('store-loading')?.classList.add('hidden');
      });

      // 3. Orders listener
      onSnapshot(ordersColRef(), (snap) => {
        orders = snap.docs.map(d => ({ id: d.id, ...d.data() }));
        orders.sort((a, b) => (b.createdAt ?? 0) - (a.createdAt ?? 0));
        renderAdminStats();
        renderAdminOrders();
      }, (err) => {
        console.error('Orders snapshot error:', err);
      });
    }

    function isAuthorizedOwner() {
      if (!currentUser || !storeSettings.ownerUid) return false;
      return currentUser.uid === storeSettings.ownerUid;
    }

    function updateOwnerAuthUI() {
      const authScreen = document.getElementById('owner-auth-screen');
      const dashContent = document.getElementById('owner-dashboard-content');
      const signoutBtn = document.getElementById('owner-signout-btn');
      const emailDisplay = document.getElementById('owner-email-display');
      const setupBanner = document.getElementById('auth-setup-banner');
      const unauthBanner = document.getElementById('auth-unauthorized-banner');
      const ownerHint = document.getElementById('auth-owner-hint');

      if (!authScreen || !dashContent) return;

      if (isAuthorizedOwner()) {
        authScreen.classList.add('hidden');
        dashContent.classList.remove('hidden');
        signoutBtn.classList.remove('hidden');
        emailDisplay.textContent = currentUser.email || storeSettings.ownerEmail || 'مالك المتجر';
        emailDisplay.classList.remove('hidden');
        renderAdminStats();
        renderAdminProducts();
        renderAdminOrders();
        fillSettingsForm();
      } else {
        authScreen.classList.remove('hidden');
        dashContent.classList.add('hidden');
        signoutBtn.classList.add('hidden');
        emailDisplay.classList.add('hidden');

        if (!storeSettings.ownerUid) {
          setupBanner.classList.remove('hidden');
          unauthBanner.classList.add('hidden');
        } else {
          setupBanner.classList.add('hidden');
          if (currentUser && !currentUser.isAnonymous) {
            unauthBanner.classList.remove('hidden');
            ownerHint.textContent = `المالك المسجل: ${storeSettings.ownerEmail || storeSettings.ownerUid}`;
          } else {
            unauthBanner.classList.add('hidden');
          }
        }
      }
    }

    // ---------- RENDER STOREFRONT ----------
    function renderAll() {
      renderSettingsToStorefront();
      renderFilterChips();
      renderStoreGrid();
      renderAdminStats();
      renderAdminProducts();
      renderAdminOrders();
      renderCart();
    }

    function renderSettingsToStorefront() {
      const annBar = document.getElementById('announcement-bar');
      const annText = document.getElementById('announcement-text');
      if (storeSettings.announcement && storeSettings.announcement.trim()) {
        annText.textContent = storeSettings.announcement.trim();
        annBar.classList.remove('hidden');
      } else {
        annBar.classList.add('hidden');
      }

      if (storeSettings.heroTitle) {
        document.getElementById('hero-title').textContent = storeSettings.heroTitle;
      }
      if (storeSettings.heroSubtitle) {
        document.getElementById('hero-subtitle').textContent = storeSettings.heroSubtitle;
      }

      // Socials
      const socialsEl = document.getElementById('footer-socials');
      const links = [];
      if (storeSettings.instagram) links.push({ label: 'Instagram', url: storeSettings.instagram });
      if (storeSettings.facebook) links.push({ label: 'Facebook', url: storeSettings.facebook });
      if (storeSettings.tiktok) links.push({ label: 'TikTok', url: storeSettings.tiktok });
      socialsEl.innerHTML = links.map(l => `
        <a href="${escapeHtml(l.url)}" target="_blank" rel="noopener noreferrer" class="px-3 py-1.5 rounded-xl bg-brand-card border border-brand-border hover:border-brand-red text-xs font-bold text-white transition-colors">
          ${escapeHtml(l.label)}
        </a>
      `).join('');
    }

    function renderFilterChips() {
      const wrap = document.getElementById('filter-chips');
      wrap.innerHTML = FILTER_OPTIONS.map(f => {
        const active = f === activeFilter;
        return `
          <button data-filter="${escapeHtml(f)}" class="store-filter-chip shrink-0 px-4 py-2 rounded-full text-xs sm:text-sm font-bold transition-all ${
            active
              ? 'bg-brand-red text-white shadow-lg shadow-brand-red/25'
              : 'bg-brand-surface border border-brand-border text-brand-muted hover:text-white hover:border-brand-muted'
          }">
            ${escapeHtml(f)}
          </button>
        `;
      }).join('');

      wrap.querySelectorAll('.store-filter-chip').forEach(btn => {
        btn.addEventListener('click', () => {
          activeFilter = btn.dataset.filter;
          renderFilterChips();
          renderStoreGrid();
        });
      });
    }

    function getFilteredProducts() {
      const q = storeSearch.trim().toLowerCase();
      return products.filter(p => {
        if (q && !(`${p.name} ${p.brand} ${p.description || ''}`).toLowerCase().includes(q)) return false;
        if (activeFilter === 'الكل') return true;
        if (activeFilter === 'خصومات') return calcDiscount(p.price, p.oldPrice) > 0 || p.badge === 'خصم';
        if (activeFilter === 'متاح فقط') return p.available !== false;
        return (p.brand || '').toLowerCase() === activeFilter.toLowerCase();
      });
    }

    function renderStoreGrid() {
      const grid = document.getElementById('product-grid');
      const empty = document.getElementById('store-empty');
      const countEl = document.getElementById('catalog-count');
      const list = getFilteredProducts();
      countEl.textContent = String(list.length);

      if (!list.length) {
        grid.innerHTML = '';
        empty.classList.remove('hidden');
        return;
      }
      empty.classList.add('hidden');

      grid.innerHTML = list.map(p => {
        const isWhite = p.cardBg === 'white';
        const disc = calcDiscount(p.price, p.oldPrice);
        const isAvail = p.available !== false;
        const hasPrice = storeSettings.showPrices && Number(p.price) > 0;

        let badgeHtml = '';
        if (!isAvail) {
          badgeHtml = `<span class="px-2 py-0.5 rounded-lg bg-neutral-900/90 border border-red-500/50 text-red-400 text-[10px] font-bold">نفذت الكمية</span>`;
        } else if (disc > 0) {
          badgeHtml = `<span class="px-2 py-0.5 rounded-lg bg-brand-red text-white text-[10px] font-black">خصم ${disc}%</span>`;
        } else if (p.badge) {
          badgeHtml = `<span class="px-2 py-0.5 rounded-lg ${p.badge === 'جديد' ? 'bg-white text-black' : 'bg-brand-red text-white'} text-[10px] font-black">${escapeHtml(p.badge)}</span>`;
        }

        return `
          <article data-id="${escapeHtml(p.id)}" class="product-card group bg-brand-surface border border-brand-border hover:border-brand-red/70 rounded-2xl overflow-hidden flex flex-col cursor-pointer transition-all duration-200 ${!isAvail ? 'opacity-75' : ''}">
            <div class="relative aspect-square ${isWhite ? 'bg-white' : 'bg-[#0D0D0D]'} flex items-center justify-center overflow-hidden">
              ${getProductMediaHtml(p, 'w-full h-full object-contain p-2.5 group-hover:scale-105 transition-transform duration-300')}
              <div class="absolute top-2 right-2 flex flex-col gap-1 items-start">${badgeHtml}</div>
              <span class="absolute bottom-2 left-2 px-2 py-0.5 rounded-md bg-black/70 text-white text-[10px] font-en font-bold uppercase">${escapeHtml(p.brand || '')}</span>
            </div>
            <div class="p-3 flex flex-col flex-1">
              <h3 class="font-en font-bold text-sm sm:text-base text-white leading-snug line-clamp-2 mb-1.5">${escapeHtml(p.name)}</h3>
              <div class="mt-auto flex flex-wrap items-baseline justify-between gap-1">
                <span class="${hasPrice ? 'text-sm sm:text-base font-black text-white' : 'text-[11px] font-bold text-brand-muted'}">${escapeHtml(formatPriceText(p))}</span>
                ${hasPrice && Number(p.oldPrice) > Number(p.price)
                  ? `<span class="text-[11px] text-brand-muted line-through font-en">${Number(p.oldPrice).toLocaleString('en-US')}</span>`
                  : ''}
              </div>
            </div>
          </article>
        `;
      }).join('');

      grid.querySelectorAll('.product-card').forEach(card => {
        card.addEventListener('click', () => {
          const prod = products.find(x => x.id === card.dataset.id);
          if (prod) openProductModal(prod);
        });
      });
    }

    // ---------- PRODUCT DETAIL MODAL ----------
    function openProductModal(product) {
      activeProductModal = product;
      const sizes = Array.isArray(product.sizes) && product.sizes.length ? product.sizes : [40,41,42,43,44,45];
      selectedModalSize = sizes[0];

      document.getElementById('pm-brand').textContent = product.brand || 'MAROZZ';
      document.getElementById('pm-name').textContent = product.name || '';
      document.getElementById('pm-desc').textContent = product.description || 'موديل مميز متوفر الآن لدى MAROZZ SNKRZ.';

      const imgWrap = document.getElementById('pm-img-wrap');
      imgWrap.className = `aspect-[4/3] sm:aspect-[16/10] w-full rounded-2xl overflow-hidden flex items-center justify-center mb-4 relative border border-brand-border ${product.cardBg === 'white' ? 'bg-white' : 'bg-[#0D0D0D]'}`;
      imgWrap.innerHTML = getProductMediaHtml(product, 'w-full h-full object-contain p-3');

      const hasPrice = storeSettings.showPrices && Number(product.price) > 0;
      document.getElementById('pm-price').textContent = formatPriceText(product);
      document.getElementById('pm-old-price').textContent = (hasPrice && Number(product.oldPrice) > Number(product.price))
        ? `${Number(product.oldPrice).toLocaleString('en-US')} ج.م`
        : '';

      const badgesEl = document.getElementById('pm-badges');
      const disc = calcDiscount(product.price, product.oldPrice);
      const b = [];
      if (product.available === false) b.push(`<span class="px-2 py-0.5 rounded-lg bg-red-500/20 text-red-400 text-xs font-bold">نفذت الكمية</span>`);
      else b.push(`<span class="px-2 py-0.5 rounded-lg bg-emerald-500/20 text-emerald-400 text-xs font-bold">متاح</span>`);
      if (disc > 0) b.push(`<span class="px-2 py-0.5 rounded-lg bg-brand-red text-white text-xs font-bold">خصم ${disc}%</span>`);
      else if (product.badge) b.push(`<span class="px-2 py-0.5 rounded-lg bg-brand-card border border-brand-border text-white text-xs font-bold">${escapeHtml(product.badge)}</span>`);
      badgesEl.innerHTML = b.join('');

      document.getElementById('pm-stock-info').textContent = (product.stock !== null && product.stock !== undefined && product.stock !== '')
        ? `المتبقي بالمخزون: ${product.stock}`
        : '';

      renderModalSizes(sizes);

      const addBtn = document.getElementById('pm-add-cart-btn');
      addBtn.disabled = product.available === false;

      document.getElementById('product-modal').classList.remove('hidden');
    }

    function renderModalSizes(sizes) {
      const wrap = document.getElementById('pm-sizes');
      wrap.innerHTML = sizes.map(sz => {
        const active = String(sz) === String(selectedModalSize);
        return `
          <button type="button" data-size="${escapeHtml(sz)}" class="pm-size-btn min-w-[46px] h-11 px-3 rounded-xl font-en font-bold text-sm transition-all ${
            active ? 'bg-brand-red text-white shadow-lg shadow-brand-red/30' : 'bg-brand-card border border-brand-border text-white hover:border-brand-red'
          }">${escapeHtml(sz)}</button>
        `;
      }).join('');
      wrap.querySelectorAll('.pm-size-btn').forEach(btn => {
        btn.addEventListener('click', () => {
          selectedModalSize = btn.dataset.size;
          renderModalSizes(sizes);
        });
      });
    }

    // ---------- SHOPPING CART ----------
    function addToCart(product, size) {
      if (!product || product.available === false) return;
      const key = `${product.id}__${size}`;
      const existing = cart.find(i => i.key === key);
      if (existing) {
        existing.qty += 1;
      } else {
        cart.push({
          key,
          id: product.id,
          name: product.name,
          brand: product.brand,
          size: String(size),
          price: Number(product.price) || 0,
          image: product.imageDataUrl || product.imageUrl || '',
          cardBg: product.cardBg || 'black',
          qty: 1
        });
      }
      renderCart();
      showToast(`تمت إضافة ${product.name} (مقاس ${size}) للسلة`, 'success');
    }

    function renderCart() {
      const totalQty = cart.reduce((s, i) => s + i.qty, 0);
      const badge = document.getElementById('cart-badge');
      badge.textContent = String(totalQty);
      badge.classList.toggle('hidden', totalQty === 0);
      document.getElementById('cart-drawer-count').textContent = String(totalQty);

      const listEl = document.getElementById('cart-items-list');
      const emptyEl = document.getElementById('cart-empty-state');
      const totalsBox = document.getElementById('cart-totals-box');
      const checkoutForm = document.getElementById('checkout-form');

      if (!cart.length) {
        listEl.innerHTML = '';
        emptyEl.classList.remove('hidden');
        totalsBox.classList.add('hidden');
        checkoutForm.classList.add('hidden');
        return;
      }

      emptyEl.classList.add('hidden');
      totalsBox.classList.remove('hidden');
      checkoutForm.classList.remove('hidden');

      listEl.innerHTML = cart.map(item => `
        <div class="flex gap-3 bg-brand-card border border-brand-border rounded-2xl p-2.5">
          <div class="w-16 h-16 rounded-xl ${item.cardBg === 'white' ? 'bg-white' : 'bg-black'} flex items-center justify-center overflow-hidden shrink-0">
            ${item.image ? `<img src="${escapeHtml(item.image)}" class="w-full h-full object-contain p-1" />` : sneakerPlaceholderSvg(item.cardBg)}
          </div>
          <div class="flex-1 min-w-0">
            <h4 class="font-en font-bold text-sm text-white truncate">${escapeHtml(item.name)}</h4>
            <p class="text-[11px] text-brand-muted">المقاس: <span class="text-white font-en font-bold">${escapeHtml(item.size)}</span></p>
            <div class="flex items-center justify-between mt-1.5">
              <span class="text-xs font-black text-brand-red">
                ${(storeSettings.showPrices && item.price > 0) ? `${(item.price * item.qty).toLocaleString('en-US')} ج.م` : 'عند الاستفسار'}
              </span>
              <div class="flex items-center gap-1.5">
                <button data-key="${escapeHtml(item.key)}" data-act="dec" class="cart-qty-btn w-7 h-7 rounded-lg bg-brand-bg border border-brand-border text-white font-bold">-</button>
                <span class="text-xs font-en font-bold w-5 text-center">${item.qty}</span>
                <button data-key="${escapeHtml(item.key)}" data-act="inc" class="cart-qty-btn w-7 h-7 rounded-lg bg-brand-bg border border-brand-border text-white font-bold">+</button>
                <button data-key="${escapeHtml(item.key)}" data-act="rm" class="cart-qty-btn mr-1 text-red-400 text-xs font-bold p-1">✕</button>
              </div>
            </div>
          </div>
        </div>
      `).join('');

      listEl.querySelectorAll('.cart-qty-btn').forEach(btn => {
        btn.addEventListener('click', () => {
          const item = cart.find(x => x.key === btn.dataset.key);
          if (!item) return;
          if (btn.dataset.act === 'inc') item.qty += 1;
          else if (btn.dataset.act === 'dec') item.qty = Math.max(1, item.qty - 1);
          else if (btn.dataset.act === 'rm') cart = cart.filter(x => x.key !== btn.dataset.key);
          renderCart();
        });
      });

      const subtotal = cart.reduce((s, i) => s + ((storeSettings.showPrices && i.price > 0) ? i.price * i.qty : 0), 0);
      const freeMin = Number(storeSettings.freeShippingMin) || 0;
      const baseShip = Number(storeSettings.shippingFee) || 0;
      const isFreeShip = freeMin > 0 && subtotal >= freeMin;
      const shipping = isFreeShip ? 0 : baseShip;
      const total = subtotal + shipping;

      document.getElementById('cart-subtotal').textContent = `${subtotal.toLocaleString('en-US')} ج.م`;
      document.getElementById('cart-shipping').textContent = isFreeShip ? 'مجاني' : `${shipping.toLocaleString('en-US')} ج.م`;
      document.getElementById('cart-total').textContent = `${total.toLocaleString('en-US')} ج.م`;

      const freeNote = document.getElementById('cart-free-ship-note');
      if (freeMin > 0) {
        freeNote.classList.remove('hidden');
        freeNote.textContent = isFreeShip
          ? 'مبروك! حصلت على شحن مجاني 🎉'
          : `متبقي ${(freeMin - subtotal).toLocaleString('en-US')} ج.م للحصول على شحن مجاني.`;
      } else {
        freeNote.classList.add('hidden');
      }
    }

    // ---------- OWNER DASHBOARD RENDER ----------
    function renderAdminStats() {
      const total = products.length;
      const avail = products.filter(p => p.available !== false).length;
      const out = total - avail;
      const discounts = products.filter(p => calcDiscount(p.price, p.oldPrice) > 0 || p.badge === 'خصم').length;
      const noprice = products.filter(p => !(Number(p.price) > 0)).length;
      const newOrders = orders.filter(o => (o.status || 'جديد') === 'جديد').length;

      document.getElementById('stat-total').textContent = String(total);
      document.getElementById('stat-available').textContent = String(avail);
      document.getElementById('stat-out').textContent = String(out);
      document.getElementById('stat-discounts').textContent = String(discounts);
      document.getElementById('stat-noprice').textContent = String(noprice);
      document.getElementById('stat-orders').textContent = String(newOrders);

      const badge = document.getElementById('tab-orders-badge');
      badge.textContent = String(newOrders);
      badge.classList.toggle('hidden', newOrders === 0);
    }

    function renderAdminProducts() {
      const listEl = document.getElementById('admin-products-list');
      if (!listEl) return;

      const q = adminSearch.trim().toLowerCase();
      const filtered = products.filter(p => {
        if (q && !(`${p.name} ${p.brand}`).toLowerCase().includes(q)) return false;
        if (adminFilter === 'available') return p.available !== false;
        if (adminFilter === 'out') return p.available === false;
        if (adminFilter === 'noimg') return !(p.imageDataUrl || p.imageUrl);
        if (adminFilter === 'noprice') return !(Number(p.price) > 0);
        return true;
      });

      if (!filtered.length) {
        listEl.innerHTML = `<div class="text-center py-10 bg-brand-surface border border-brand-border rounded-2xl text-sm text-brand-muted">لا توجد موديلات مطابقة للبحث.</div>`;
        return;
      }

      listEl.innerHTML = filtered.map(p => {
        const isAvail = p.available !== false;
        return `
          <div class="bg-brand-surface border border-brand-border rounded-2xl p-3 flex flex-col lg:flex-row lg:items-center gap-3">
            <div class="flex items-center gap-3 flex-1 min-w-0">
              <div class="w-16 h-16 rounded-xl ${p.cardBg === 'white' ? 'bg-white' : 'bg-black'} border border-brand-border flex items-center justify-center overflow-hidden shrink-0">
                ${getProductMediaHtml(p, 'w-full h-full object-contain p-1')}
              </div>
              <div class="min-w-0 flex-1">
                <div class="flex items-center gap-2 flex-wrap">
                  <h4 class="font-en font-bold text-sm sm:text-base text-white truncate">${escapeHtml(p.name)}</h4>
                  <span class="text-[10px] font-en bg-brand-card border border-brand-border px-1.5 py-0.5 rounded text-brand-muted">${escapeHtml(p.brand)}</span>
                </div>
                <div class="flex items-center gap-2 mt-1.5 flex-wrap">
                  <button data-id="${escapeHtml(p.id)}" class="adm-toggle-avail px-2.5 py-1 rounded-lg text-[11px] font-bold transition-colors ${
                    isAvail ? 'bg-emerald-500/15 border border-emerald-500/30 text-emerald-400' : 'bg-red-500/15 border border-red-500/30 text-red-400'
                  }">${isAvail ? 'متاح' : 'نفذت الكمية'}</button>
                  <span class="text-[11px] text-brand-muted">${(p.sizes || []).length} مقاس</span>
                </div>
              </div>
            </div>

            <!-- Inline Price Edit -->
            <div class="flex items-center gap-2 flex-wrap sm:flex-nowrap">
              <div class="flex items-center gap-1.5">
                <input data-id="${escapeHtml(p.id)}" type="number" min="0" value="${Number(p.price) || 0}" placeholder="السعر" class="adm-price-input w-24 bg-brand-bg border border-brand-border focus:border-brand-red rounded-xl px-2.5 py-2 text-xs font-en text-white outline-none" title="السعر الحالي" />
                <input data-id="${escapeHtml(p.id)}" type="number" min="0" value="${Number(p.oldPrice) || 0}" placeholder="قبل" class="adm-oldprice-input w-24 bg-brand-bg border border-brand-border focus:border-brand-red rounded-xl px-2.5 py-2 text-xs font-en text-brand-muted outline-none" title="السعر قبل الخصم" />
                <button data-id="${escapeHtml(p.id)}" class="adm-save-price px-3 py-2 rounded-xl bg-brand-red hover:bg-brand-redHover text-white text-xs font-bold shrink-0">حفظ</button>
              </div>
              <div class="flex items-center gap-1.5 mr-auto lg:mr-0">
                <button data-id="${escapeHtml(p.id)}" class="adm-edit-btn px-3 py-2 rounded-xl bg-brand-card hover:bg-brand-border border border-brand-border text-white text-xs font-bold">تعديل</button>
                <button data-id="${escapeHtml(p.id)}" class="adm-del-btn px-3 py-2 rounded-xl bg-red-500/10 hover:bg-red-500/20 border border-red-500/30 text-red-400 text-xs font-bold">حذف</button>
              </div>
            </div>
          </div>
        `;
      }).join('');

      // Inline Price Save
      listEl.querySelectorAll('.adm-save-price').forEach(btn => {
        btn.addEventListener('click', async () => {
          const id = btn.dataset.id;
          const pInput = listEl.querySelector(`.adm-price-input[data-id="${id}"]`);
          const oInput = listEl.querySelector(`.adm-oldprice-input[data-id="${id}"]`);
          const price = Number(pInput.value) || 0;
          const oldPrice = Number(oInput.value) || 0;
          try {
            btn.textContent = '...';
            await updateDoc(productDocRef(id), { price, oldPrice, updatedAt: Date.now() });
            showToast('تم تحديث السعر مباشرة!', 'success');
          } catch (e) {
            console.error(e);
            showToast('تعذّر حفظ السعر، تأكد من الصلاحيات.', 'error');
          } finally {
            btn.textContent = 'حفظ';
          }
        });
      });

      // Toggle Availability
      listEl.querySelectorAll('.adm-toggle-avail').forEach(btn => {
        btn.addEventListener('click', async () => {
          const prod = products.find(x => x.id === btn.dataset.id);
          if (!prod) return;
          try {
            await updateDoc(productDocRef(prod.id), { available: prod.available === false, updatedAt: Date.now() });
            showToast(prod.available === false ? 'تم التغيير إلى متاح' : 'تم التغيير إلى نفذت الكمية', 'success');
          } catch (e) {
            console.error(e);
            showToast('تعذّر تحديث الحالة.', 'error');
          }
        });
      });

      // Edit Modal
      listEl.querySelectorAll('.adm-edit-btn').forEach(btn => {
        btn.addEventListener('click', () => {
          const prod = products.find(x => x.id === btn.dataset.id);
          if (prod) openProductFormModal(prod);
        });
      });

      // Delete
      listEl.querySelectorAll('.adm-del-btn').forEach(btn => {
        btn.addEventListener('click', () => {
          const prod = products.find(x => x.id === btn.dataset.id);
          if (!prod) return;
          openConfirm('حذف الموديل', `هل أنت متأكد من حذف "${prod.name}" نهائياً من المتجر؟`, async () => {
            try {
              await deleteDoc(productDocRef(prod.id));
              showToast('تم حذف الموديل بنجاح.', 'success');
            } catch (e) {
              console.error(e);
              showToast('تعذّر حذف الموديل.', 'error');
            }
          });
        });
      });
    }

    function renderAdminOrders() {
      const listEl = document.getElementById('admin-orders-list');
      const countLbl = document.getElementById('orders-count-label');
      if (!listEl) return;
      countLbl.textContent = `${orders.length} طلب`;

      if (!orders.length) {
        listEl.innerHTML = `<div class="text-center py-12 bg-brand-surface border border-brand-border rounded-2xl text-sm text-brand-muted">لا توجد طلبات حتى الآن.</div>`;
        return;
      }

      const statuses = ['جديد', 'تم التأكيد', 'جاري الشحن', 'تم التسليم', 'ملغي'];
      listEl.innerHTML = orders.map(o => {
        const itemsHtml = (o.items || []).map(i => `
          <div class="flex justify-between text-xs text-brand-muted">
            <span>${escapeHtml(i.name)} — مقاس ${escapeHtml(i.size)} × ${i.qty}</span>
            <span class="font-en text-white">${(Number(i.price) * Number(i.qty) || 0).toLocaleString('en-US')}</span>
          </div>
        `).join('');
        const waNum = normalizeWhatsApp(o.phone);
        const dateStr = o.createdAt ? new Date(o.createdAt).toLocaleString('ar-EG') : '';
        return `
          <div class="bg-brand-surface border border-brand-border rounded-2xl p-4 space-y-3">
            <div class="flex flex-wrap items-start justify-between gap-2 border-b border-brand-border pb-2.5">
              <div>
                <h4 class="text-sm font-black text-white">${escapeHtml(o.customerName)}</h4>
                <p class="text-xs text-brand-muted" dir="ltr">${escapeHtml(o.phone)} • ${escapeHtml(dateStr)}</p>
                <p class="text-xs text-brand-muted mt-0.5">${escapeHtml(o.city)} — ${escapeHtml(o.address)}</p>
                ${o.notes ? `<p class="text-[11px] text-amber-300 mt-1">ملاحظات: ${escapeHtml(o.notes)}</p>` : ''}
              </div>
              <div class="flex items-center gap-2">
                <select data-id="${escapeHtml(o.id)}" class="ord-status-select bg-brand-bg border border-brand-border rounded-xl px-2.5 py-1.5 text-xs font-bold text-white outline-none">
                  ${statuses.map(st => `<option value="${st}" ${(o.status || 'جديد') === st ? 'selected' : ''}>${st}</option>`).join('')}
                </select>
              </div>
            </div>

            <div class="space-y-1 bg-brand-card border border-brand-border rounded-xl p-2.5">${itemsHtml}</div>

            <div class="flex flex-wrap items-center justify-between gap-2">
              <div class="text-xs font-bold text-white">
                الإجمالي: <span class="text-brand-red font-en text-sm">${Number(o.total || 0).toLocaleString('en-US')} ج.م</span>
                <span class="text-brand-muted font-normal">(شحن: ${Number(o.shippingFee || 0)} ج.م)</span>
              </div>
              <div class="flex items-center gap-2">
                ${waNum ? `<a href="https://wa.me/${waNum}" target="_blank" rel="noopener noreferrer" class="px-3 py-1.5 rounded-xl bg-[#25D366]/15 border border-[#25D366]/40 text-[#25D366] text-xs font-bold">تواصل واتساب</a>` : ''}
                <button data-id="${escapeHtml(o.id)}" class="ord-del-btn px-3 py-1.5 rounded-xl bg-red-500/10 border border-red-500/30 text-red-400 text-xs font-bold">حذف</button>
              </div>
            </div>
          </div>
        `;
      }).join('');

      listEl.querySelectorAll('.ord-status-select').forEach(sel => {
        sel.addEventListener('change', async () => {
          try {
            await updateDoc(orderDocRef(sel.dataset.id), { status: sel.value });
            showToast('تم تحديث حالة الطلب.', 'success');
          } catch (e) {
            console.error(e);
            showToast('تعذّر تحديث حالة الطلب.', 'error');
          }
        });
      });

      listEl.querySelectorAll('.ord-del-btn').forEach(btn => {
        btn.addEventListener('click', () => {
          openConfirm('حذف الطلب', 'هل أنت متأكد من حذف هذا الطلب نهائياً؟', async () => {
            try {
              await deleteDoc(orderDocRef(btn.dataset.id));
              showToast('تم حذف الطلب.', 'success');
            } catch (e) {
              console.error(e);
              showToast('تعذّر حذف الطلب.', 'error');
            }
          });
        });
      });
    }

    function fillSettingsForm() {
      const f = id => document.getElementById(id);
      if (!f('set-storeName')) return;
      f('set-storeName').value = storeSettings.storeName || 'MAROZZ SNKRZ';
      f('set-announcement').value = storeSettings.announcement || '';
      f('set-heroTitle').value = storeSettings.heroTitle || '';
      f('set-heroSubtitle').value = storeSettings.heroSubtitle || '';
      f('set-whatsapp').value = storeSettings.whatsapp || '';
      f('set-shippingFee').value = storeSettings.shippingFee ?? 70;
      f('set-freeShippingMin').value = storeSettings.freeShippingMin ?? 0;
      f('set-instagram').value = storeSettings.instagram || '';
      f('set-facebook').value = storeSettings.facebook || '';
      f('set-tiktok').value = storeSettings.tiktok || '';
      f('set-showPrices').checked = storeSettings.showPrices !== false;
    }

    // ---------- ADD / EDIT PRODUCT MODAL & IMAGE COMPRESSION ----------
    function openProductFormModal(product = null) {
      document.getElementById('pf-title').textContent = product ? 'تعديل الموديل' : 'إضافة موديل جديد';
      document.getElementById('pf-id').value = product ? product.id : '';
      document.getElementById('pf-name').value = product ? product.name : '';
      document.getElementById('pf-brand').value = product ? product.brand : 'Jordan';
      document.getElementById('pf-price').value = product ? (Number(product.price) || 0) : 0;
      document.getElementById('pf-oldPrice').value = product ? (Number(product.oldPrice) || 0) : 0;
      document.getElementById('pf-badge').value = product ? (product.badge || '') : 'جديد';
      document.getElementById('pf-stock').value = (product && product.stock !== null && product.stock !== undefined) ? product.stock : '';
      document.getElementById('pf-available').checked = product ? (product.available !== false) : true;
      document.getElementById('pf-description').value = product ? (product.description || '') : '';
      document.getElementById('pf-imageUrl').value = product ? (product.imageUrl || '') : '';

      const bgVal = product?.cardBg === 'white' ? 'white' : 'black';
      document.querySelector(`input[name="pf-cardBg"][value="${bgVal}"]`).checked = true;

      currentFormSizes = product && Array.isArray(product.sizes) ? [...product.sizes] : [40,41,42,43,44,45];
      renderFormSizeChips();

      currentCompressedDataUrl = product ? (product.imageDataUrl || '') : '';
      updateFormImagePreview(currentCompressedDataUrl || (product?.imageUrl || ''), currentCompressedDataUrl ? 'صورة محفوظة مسبقاً' : '');
      updateDiscountPreview();

      document.getElementById('product-form-modal').classList.remove('hidden');
    }

    function renderFormSizeChips() {
      const wrap = document.getElementById('pf-sizes-chips');
      const all = Array.from(new Set([...DEFAULT_SIZES_ALL, ...currentFormSizes.map(Number).filter(Boolean)])).sort((a, b) => a - b);
      const customStrings = currentFormSizes.filter(s => isNaN(Number(s)));
      const display = [...all, ...customStrings];

      wrap.innerHTML = display.map(sz => {
        const active = currentFormSizes.map(String).includes(String(sz));
        return `
          <button type="button" data-sz="${escapeHtml(sz)}" class="pf-sz-btn min-w-[40px] h-9 px-2.5 rounded-xl font-en font-bold text-xs transition-all ${
            active ? 'bg-brand-red text-white' : 'bg-brand-bg border border-brand-border text-brand-muted'
          }">${escapeHtml(sz)}</button>
        `;
      }).join('');

      wrap.querySelectorAll('.pf-sz-btn').forEach(btn => {
        btn.addEventListener('click', () => {
          const val = isNaN(Number(btn.dataset.sz)) ? btn.dataset.sz : Number(btn.dataset.sz);
          const idx = currentFormSizes.findIndex(x => String(x) === String(val));
          if (idx >= 0) currentFormSizes.splice(idx, 1);
          else currentFormSizes.push(val);
          renderFormSizeChips();
        });
      });
    }

    function updateDiscountPreview() {
      const p = Number(document.getElementById('pf-price').value) || 0;
      const o = Number(document.getElementById('pf-oldPrice').value) || 0;
      const el = document.getElementById('pf-discount-preview');
      const disc = calcDiscount(p, o);
      if (disc > 0) {
        el.textContent = `نسبة الخصم المحسوبة تلقائياً: ${disc}%`;
        el.classList.remove('hidden');
      } else {
        el.classList.add('hidden');
      }
    }

    function updateFormImagePreview(src, statsText = '') {
      const wrap = document.getElementById('pf-img-preview-wrap');
      const img = document.getElementById('pf-img-preview');
      const stats = document.getElementById('pf-img-stats');
      if (src) {
        img.src = src;
        stats.textContent = statsText || 'معاينة الصورة';
        wrap.classList.remove('hidden');
      } else {
        wrap.classList.add('hidden');
        img.src = '';
      }
    }

    async function compressImageFile(file) {
      return new Promise((resolve, reject) => {
        const reader = new FileReader();
        reader.onerror = () => reject(new Error('تعذّر قراءة الصورة.'));
        reader.onload = () => {
          const img = new Image();
          img.onerror = () => reject(new Error('ملف الصورة غير صالح.'));
          img.onload = () => {
            const maxW = 900;
            let w = img.width;
            let h = img.height;
            if (w > maxW) {
              h = Math.round((h * maxW) / w);
              w = maxW;
            }
            const canvas = document.createElement('canvas');
            canvas.width = w;
            canvas.height = h;
            const ctx = canvas.getContext('2d');
            ctx.drawImage(img, 0, 0, w, h);

            const targetBytes = 280 * 1024;
            let quality = 0.78;
            let dataUrl = canvas.toDataURL('image/webp', quality);
            if (!dataUrl.startsWith('data:image/webp')) {
              dataUrl = canvas.toDataURL('image/jpeg', quality);
            }

            while (dataUrl.length * 0.75 > targetBytes && quality > 0.25) {
              quality -= 0.08;
              dataUrl = dataUrl.startsWith('data:image/webp')
                ? canvas.toDataURL('image/webp', quality)
                : canvas.toDataURL('image/jpeg', quality);
            }

            const origKB = Math.round(file.size / 1024);
            const compKB = Math.round((dataUrl.length * 0.75) / 1024);
            resolve({ dataUrl, origKB, compKB });
          };
          img.src = reader.result;
        };
        reader.readAsDataURL(file);
      });
    }

    // ---------- EVENT WIRING ----------
    function bindEvents() {
      document.getElementById('footer-year').textContent = String(new Date().getFullYear());

      // Header Navigation
      document.getElementById('brand-home-btn').addEventListener('click', () => {
        activeFilter = 'الكل';
        storeSearch = '';
        document.getElementById('store-search-input').value = '';
        renderFilterChips();
        renderStoreGrid();
        window.scrollTo({ top: 0, behavior: 'smooth' });
      });

      document.getElementById('search-toggle-btn').addEventListener('click', () => {
        const bar = document.getElementById('header-search-bar');
        bar.classList.toggle('hidden');
        if (!bar.classList.contains('hidden')) document.getElementById('store-search-input').focus();
      });

      document.getElementById('store-search-input').addEventListener('input', (e) => {
        storeSearch = e.target.value;
        document.getElementById('store-search-clear').classList.toggle('hidden', !storeSearch);
        renderStoreGrid();
      });

      document.getElementById('store-search-clear').addEventListener('click', () => {
        storeSearch = '';
        document.getElementById('store-search-input').value = '';
        document.getElementById('store-search-clear').classList.add('hidden');
        renderStoreGrid();
      });

      document.getElementById('hero-offers-btn').addEventListener('click', () => {
        activeFilter = 'خصومات';
        renderFilterChips();
        renderStoreGrid();
        document.getElementById('catalog-section').scrollIntoView({ behavior: 'smooth' });
      });

      document.getElementById('reset-filters-btn').addEventListener('click', () => {
        activeFilter = 'الكل';
        storeSearch = '';
        document.getElementById('store-search-input').value = '';
        renderFilterChips();
        renderStoreGrid();
      });

      // Product Modal
      document.getElementById('pm-close-btn').addEventListener('click', () => {
        document.getElementById('product-modal').classList.add('hidden');
      });
      document.getElementById('pm-add-cart-btn').addEventListener('click', () => {
        if (!activeProductModal) return;
        addToCart(activeProductModal, selectedModalSize || '42');
        document.getElementById('product-modal').classList.add('hidden');
        document.getElementById('cart-drawer').classList.remove('hidden');
      });
      document.getElementById('pm-whatsapp-btn').addEventListener('click', () => {
        if (!activeProductModal) return;
        const wa = normalizeWhatsApp(storeSettings.whatsapp);
        if (!wa) {
          showToast('أضف رقم الواتساب أولاً من إعدادات المتجر في لوحة المالك.', 'warning');
          return;
        }
        const priceTxt = formatPriceText(activeProductModal);
        const msg = `مرحباً ${storeSettings.storeName}، أريد طلب:\n• ${activeProductModal.name}\n• المقاس: ${selectedModalSize || '-'}\n• السعر: ${priceTxt}`;
        window.open(`https://wa.me/${wa}?text=${encodeURIComponent(msg)}`, '_blank', 'noopener,noreferrer');
      });

      // Cart Drawer
      document.getElementById('cart-open-btn').addEventListener('click', () => {
        document.getElementById('cart-drawer').classList.remove('hidden');
      });
      document.getElementById('cart-close-btn').addEventListener('click', () => {
        document.getElementById('cart-drawer').classList.add('hidden');
      });
      document.getElementById('cart-backdrop').addEventListener('click', () => {
        document.getElementById('cart-drawer').classList.add('hidden');
      });

      // Checkout Form Submit
      document.getElementById('checkout-form').addEventListener('submit', async (e) => {
        e.preventDefault();
        if (!cart.length) return;
        const btn = document.getElementById('co-submit-btn');
        btn.disabled = true;

        const customerName = document.getElementById('co-name').value.trim();
        const phone = document.getElementById('co-phone').value.trim();
        const city = document.getElementById('co-city').value.trim();
        const address = document.getElementById('co-address').value.trim();
        const notes = document.getElementById('co-notes').value.trim();

        const subtotal = cart.reduce((s, i) => s + ((storeSettings.showPrices && i.price > 0) ? i.price * i.qty : 0), 0);
        const freeMin = Number(storeSettings.freeShippingMin) || 0;
        const baseShip = Number(storeSettings.shippingFee) || 0;
        const shippingFee = (freeMin > 0 && subtotal >= freeMin) ? 0 : baseShip;
        const total = subtotal + shippingFee;

        const orderPayload = {
          customerName, phone, city, address, notes,
          items: cart.map(i => ({ id: i.id, name: i.name, size: i.size, qty: i.qty, price: i.price })),
          subtotal, shippingFee, total,
          status: 'جديد',
          createdAt: Date.now()
        };

        try {
          if (db && currentUser) {
            await addDoc(ordersColRef(), orderPayload);
          }

          const wa = normalizeWhatsApp(storeSettings.whatsapp);
          const lines = cart.map(i => `- ${i.name} | مقاس ${i.size} | كمية ${i.qty}`).join('\n');
          const msg = `طلب جديد من ${storeSettings.storeName}\nالاسم: ${customerName}\nالموبايل: ${phone}\nالعنوان: ${city} - ${address}\n\nالمنتجات:\n${lines}\n\nالشحن: ${shippingFee} ج.م\nالإجمالي: ${total} ج.م${notes ? `\nملاحظات: ${notes}` : ''}`;

          cart = [];
          renderCart();
          document.getElementById('checkout-form').reset();
          document.getElementById('cart-drawer').classList.add('hidden');

          if (wa) {
            showToast('تم حفظ الطلب بنجاح! جاري فتح واتساب...', 'success');
            window.open(`https://wa.me/${wa}?text=${encodeURIComponent(msg)}`, '_blank', 'noopener,noreferrer');
          } else {
            showToast('تم تسجيل الطلب في لوحة المالك! يُرجى إضافة رقم الواتساب في الإعدادات.', 'warning');
          }
        } catch (err) {
          console.error(err);
          showToast('تعذّر إرسال الطلب، حاول مرة أخرى.', 'error');
        } finally {
          btn.disabled = false;
        }
      });

      // Owner Modal Open / Close
      const openOwner = () => {
        updateOwnerAuthUI();
        document.getElementById('owner-modal').classList.remove('hidden');
      };
      document.getElementById('owner-open-btn').addEventListener('click', openOwner);
      document.getElementById('footer-owner-btn').addEventListener('click', openOwner);
      document.getElementById('owner-close-btn').addEventListener('click', () => {
        document.getElementById('owner-modal').classList.add('hidden');
      });

      // Owner Auth Form
      document.getElementById('auth-mode-toggle').addEventListener('click', () => {
        authMode = authMode === 'signin' ? 'signup' : 'signin';
        document.getElementById('auth-title').textContent = authMode === 'signin' ? 'تسجيل دخول المالك' : 'إنشاء حساب مالك جديد';
        document.getElementById('auth-submit-btn').textContent = authMode === 'signin' ? 'دخول للوحة المالك' : 'إنشاء الحساب وتعيينه كمالك';
        document.getElementById('auth-mode-toggle').textContent = authMode === 'signin' ? 'أول مرة؟ إنشاء حساب مالك جديد' : 'لديك حساب بالفعل؟ تسجيل الدخول';
        document.getElementById('auth-error-box').classList.add('hidden');
      });

      document.getElementById('owner-auth-form').addEventListener('submit', async (e) => {
        e.preventDefault();
        if (!auth) {
          showToast('Firebase غير متاح حالياً.', 'error');
          return;
        }
        const email = document.getElementById('auth-email').value.trim();
        const password = document.getElementById('auth-password').value;
        const errBox = document.getElementById('auth-error-box');
        errBox.classList.add('hidden');

        const btn = document.getElementById('auth-submit-btn');
        btn.disabled = true;
        try {
          let cred;
          if (authMode === 'signup') {
            cred = await createUserWithEmailAndPassword(auth, email, password);
          } else {
            cred = await signInWithEmailAndPassword(auth, email, password);
          }
          currentUser = cred.user;

          // If no ownerUid is set yet, bind this account automatically
          if (!storeSettings.ownerUid) {
            await setDoc(settingsDocRef(), {
              ...storeSettings,
              ownerUid: currentUser.uid,
              ownerEmail: currentUser.email || email,
              updatedAt: Date.now()
            }, { merge: true });
            showToast('تم تعيين هذا الحساب كمالك المتجر بنجاح!', 'success');
          } else if (currentUser.uid === storeSettings.ownerUid) {
            showToast('مرحباً بك في لوحة المالك!', 'success');
          }
          updateOwnerAuthUI();
        } catch (err) {
          errBox.textContent = translateAuthError(err.code);
          errBox.classList.remove('hidden');
        } finally {
          btn.disabled = false;
        }
      });

      // Bind current authenticated account as owner (first-time setup)
      document.getElementById('bind-current-account-btn').addEventListener('click', async () => {
        if (!currentUser || !db) return;
        try {
          await setDoc(settingsDocRef(), {
            ...storeSettings,
            ownerUid: currentUser.uid,
            ownerEmail: currentUser.email || 'حساب مالك مربوط',
            updatedAt: Date.now()
          }, { merge: true });
          showToast('تم تعيين حسابك الحالي كمالك للمتجر!', 'success');
          updateOwnerAuthUI();
        } catch (err) {
          console.error(err);
          showToast('تعذّر ربط الحساب كمالك.', 'error');
        }
      });

      // Sign Out
      document.getElementById('owner-signout-btn').addEventListener('click', async () => {
        if (!auth) return;
        try {
          await signOut(auth);
          await signInAnonymously(auth);
          showToast('تم تسجيل الخروج.', 'info');
        } catch (err) {
          console.error(err);
        }
      });

      // Owner Tabs
      document.querySelectorAll('.owner-tab').forEach(tab => {
        tab.addEventListener('click', () => {
          document.querySelectorAll('.owner-tab').forEach(t => {
            t.classList.remove('border-brand-red', 'text-white', 'font-black');
            t.classList.add('border-transparent', 'text-brand-muted', 'font-bold');
          });
          tab.classList.add('border-brand-red', 'text-white', 'font-black');
          tab.classList.remove('border-transparent', 'text-brand-muted', 'font-bold');

          document.querySelectorAll('.owner-tab-panel').forEach(p => p.classList.add('hidden'));
          document.getElementById(`tab-${tab.dataset.tab}`).classList.remove('hidden');
        });
      });

      // Admin Search & Filters
      document.getElementById('admin-search-input').addEventListener('input', (e) => {
        adminSearch = e.target.value;
        renderAdminProducts();
      });
      document.querySelectorAll('.admin-filter-btn').forEach(btn => {
        btn.addEventListener('click', () => {
          adminFilter = btn.dataset.af;
          document.querySelectorAll('.admin-filter-btn').forEach(b => {
            b.className = 'admin-filter-btn px-3 py-1.5 rounded-full text-xs font-bold bg-brand-surface border border-brand-border text-brand-muted shrink-0';
          });
          btn.className = 'admin-filter-btn px-3 py-1.5 rounded-full text-xs font-bold bg-brand-red text-white shrink-0';
          renderAdminProducts();
        });
      });

      // Product Form Modal
      document.getElementById('admin-add-product-btn').addEventListener('click', () => openProductFormModal(null));
      document.getElementById('pf-close-btn').addEventListener('click', () => document.getElementById('product-form-modal').classList.add('hidden'));
      document.getElementById('pf-cancel-btn').addEventListener('click', () => document.getElementById('product-form-modal').classList.add('hidden'));
      document.getElementById('pf-price').addEventListener('input', updateDiscountPreview);
      document.getElementById('pf-oldPrice').addEventListener('input', updateDiscountPreview);

      document.getElementById('pf-add-size-btn').addEventListener('click', () => {
        const input = document.getElementById('pf-custom-size');
        const val = input.value.trim();
        if (!val) return;
        const parsed = isNaN(Number(val)) ? val : Number(val);
        if (!currentFormSizes.map(String).includes(String(parsed))) {
          currentFormSizes.push(parsed);
          renderFormSizeChips();
        }
        input.value = '';
      });

      // Image Dropzone & Compression
      const dropzone = document.getElementById('pf-dropzone');
      const fileInput = document.getElementById('pf-file-input');
      dropzone.addEventListener('click', () => fileInput.click());
      dropzone.addEventListener('dragover', (e) => { e.preventDefault(); dropzone.classList.add('border-brand-red'); });
      dropzone.addEventListener('dragleave', () => dropzone.classList.remove('border-brand-red'));
      dropzone.addEventListener('drop', async (e) => {
        e.preventDefault();
        dropzone.classList.remove('border-brand-red');
        const file = e.dataTransfer.files?.[0];
        if (file) await handleImageSelection(file);
      });
      fileInput.addEventListener('change', async (e) => {
        const file = e.target.files?.[0];
        if (file) await handleImageSelection(file);
        fileInput.value = '';
      });

      async function handleImageSelection(file) {
        if (!file.type.startsWith('image/')) {
          showToast('يرجى اختيار ملف صورة صالح.', 'error');
          return;
        }
        try {
          showToast('جاري ضغط الصورة...', 'info');
          const res = await compressImageFile(file);
          currentCompressedDataUrl = res.dataUrl;
          updateFormImagePreview(res.dataUrl, `تم الضغط: ${res.origKB}KB ← ${res.compKB}KB`);
        } catch (err) {
          showToast(err.message || 'فشل معالجة الصورة.', 'error');
        }
      }

      document.getElementById('pf-toggle-url-btn').addEventListener('click', () => {
        document.getElementById('pf-url-wrap').classList.toggle('hidden');
      });
      document.getElementById('pf-imageUrl').addEventListener('input', (e) => {
        if (e.target.value.trim()) updateFormImagePreview(e.target.value.trim(), 'رابط صورة خارجي');
      });
      document.getElementById('pf-remove-img-btn').addEventListener('click', () => {
        currentCompressedDataUrl = '';
        document.getElementById('pf-imageUrl').value = '';
        updateFormImagePreview('');
      });

      // Product Form Save
      document.getElementById('product-form').addEventListener('submit', async (e) => {
        e.preventDefault();
        const id = document.getElementById('pf-id').value;
        const stockRaw = document.getElementById('pf-stock').value;
        const payload = {
          name: document.getElementById('pf-name').value.trim(),
          brand: document.getElementById('pf-brand').value,
          price: Number(document.getElementById('pf-price').value) || 0,
          oldPrice: Number(document.getElementById('pf-oldPrice').value) || 0,
          badge: document.getElementById('pf-badge').value,
          stock: stockRaw === '' ? null : Number(stockRaw),
          cardBg: document.querySelector('input[name="pf-cardBg"]:checked')?.value || 'black',
          available: document.getElementById('pf-available').checked,
          sizes: currentFormSizes.length ? currentFormSizes : [40,41,42,43,44,45],
          description: document.getElementById('pf-description').value.trim(),
          imageDataUrl: currentCompressedDataUrl,
          imageUrl: document.getElementById('pf-imageUrl').value.trim(),
          updatedAt: Date.now()
        };

        const btn = document.getElementById('pf-save-btn');
        btn.disabled = true;
        try {
          if (id) {
            await updateDoc(productDocRef(id), payload);
            showToast('تم تعديل الموديل وحفظه مباشرة!', 'success');
          } else {
            await addDoc(productsColRef(), { ...payload, createdAt: Date.now(), sortOrder: products.length + 1 });
            showToast('تمت إضافة الموديل الجديد للمتجر!', 'success');
          }
          document.getElementById('product-form-modal').classList.add('hidden');
        } catch (err) {
          console.error(err);
          showToast('تعذّر حفظ الموديل، تحقق من الاتصال أو الصلاحيات.', 'error');
        } finally {
          btn.disabled = false;
        }
      });

      // Settings Form Save
      document.getElementById('settings-form').addEventListener('submit', async (e) => {
        e.preventDefault();
        const waNormalized = normalizeWhatsApp(document.getElementById('set-whatsapp').value);
        const payload = {
          storeName: document.getElementById('set-storeName').value.trim() || 'MAROZZ SNKRZ',
          announcement: document.getElementById('set-announcement').value.trim(),
          heroTitle: document.getElementById('set-heroTitle').value.trim(),
          heroSubtitle: document.getElementById('set-heroSubtitle').value.trim(),
          whatsapp: waNormalized,
          shippingFee: Number(document.getElementById('set-shippingFee').value) || 0,
          freeShippingMin: Number(document.getElementById('set-freeShippingMin').value) || 0,
          instagram: document.getElementById('set-instagram').value.trim(),
          facebook: document.getElementById('set-facebook').value.trim(),
          tiktok: document.getElementById('set-tiktok').value.trim(),
          showPrices: document.getElementById('set-showPrices').checked,
          updatedAt: Date.now()
        };
        try {
          await setDoc(settingsDocRef(), payload, { merge: true });
          showToast('تم حفظ إعدادات المتجر وتطبيقها فوراً!', 'success');
        } catch (err) {
          console.error(err);
          showToast('تعذّر حفظ الإعدادات.', 'error');
        }
      });

      document.getElementById('test-wa-btn').addEventListener('click', () => {
        const wa = normalizeWhatsApp(document.getElementById('set-whatsapp').value);
        if (!wa) { showToast('أدخل رقم واتساب أولاً.', 'warning'); return; }
        window.open(`https://wa.me/${wa}?text=${encodeURIComponent('رسالة اختبار من لوحة مالك MAROZZ SNKRZ')}`, '_blank', 'noopener,noreferrer');
      });

      // Export JSON
      document.getElementById('export-json-btn').addEventListener('click', () => {
        const data = { exportedAt: new Date().toISOString(), settings: storeSettings, products };
        const blob = new Blob([JSON.stringify(data, null, 2)], { type: 'application/json' });
        const url = URL.createObjectURL(blob);
        const a = document.createElement('a');
        a.href = url;
        a.download = `marozz-backup-${Date.now()}.json`;
        a.click();
        URL.revokeObjectURL(url);
        showToast('تم تصدير النسخة الاحتياطية.', 'success');
      });

      // Import JSON
      document.getElementById('import-json-input').addEventListener('change', async (e) => {
        const file = e.target.files?.[0];
        if (!file) return;
        try {
          const text = await file.text();
          const parsed = JSON.parse(text);
          if (parsed.settings && typeof parsed.settings === 'object') {
            await setDoc(settingsDocRef(), { ...parsed.settings, ownerUid: storeSettings.ownerUid, ownerEmail: storeSettings.ownerEmail }, { merge: true });
          }
          if (Array.isArray(parsed.products)) {
            const batch = writeBatch(db);
            parsed.products.forEach(p => {
              const ref = p.id ? productDocRef(p.id) : doc(productsColRef());
              const { id, ...rest } = p;
              batch.set(ref, { ...rest, updatedAt: Date.now() }, { merge: true });
            });
            await batch.commit();
          }
          showToast('تم استيراد النسخة الاحتياطية بنجاح!', 'success');
        } catch (err) {
          console.error(err);
          showToast('ملف JSON غير صالح أو تعذّر الاستيراد.', 'error');
        }
        e.target.value = '';
      });

      // Seed Missing Starter Models
      document.getElementById('seed-missing-btn').addEventListener('click', async () => {
        try {
          const existingNames = new Set(products.map(p => (p.name || '').toLowerCase().trim()));
          const missing = SEED_PRODUCTS.filter(p => !existingNames.has(p.name.toLowerCase().trim()));
          if (!missing.length) {
            showToast('جميع الموديلات الافتراضية موجودة بالفعل.', 'info');
            return;
          }
          const batch = writeBatch(db);
          const now = Date.now();
          missing.forEach((p, idx) => {
            batch.set(doc(productsColRef()), { ...p, stock: null, imageDataUrl: '', imageUrl: '', createdAt: now + idx, updatedAt: now + idx });
          });
          await batch.commit();
          showToast(`تمت إضافة ${missing.length} موديل افتراضي ناقص.`, 'success');
        } catch (err) {
          console.error(err);
          showToast('تعذّر إضافة الموديلات.', 'error');
        }
      });

      // Firestore Rules Modal
      const rulesSnippet = `rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /artifacts/{appId}/public/data {
      function isOwner() {
        return request.auth != null &&
          request.auth.uid == get(/databases/$(database)/documents/artifacts/$(appId)/public/data/settings/store).data.ownerUid;
      }

      match /products/{productId} {
        allow read: if true;
        allow write: if isOwner();
      }

      match /settings/store {
        allow read: if true;
        allow create: if request.auth != null && !exists(/databases/$(database)/documents/artifacts/$(appId)/public/data/settings/store);
        allow update, delete: if isOwner();
      }

      match /orders/{orderId} {
        allow create: if true;
        allow read, update, delete: if isOwner();
      }
    }
  }
}`;
      document.getElementById('view-rules-btn').addEventListener('click', () => {
        document.getElementById('rules-code').textContent = rulesSnippet;
        document.getElementById('rules-modal').classList.remove('hidden');
      });
      document.getElementById('rules-close-btn').addEventListener('click', () => {
        document.getElementById('rules-modal').classList.add('hidden');
      });
      document.getElementById('copy-rules-btn').addEventListener('click', () => {
        const ta = document.createElement('textarea');
        ta.value = rulesSnippet;
        document.body.appendChild(ta);
        ta.select();
        document.execCommand('copy');
        ta.remove();
        showToast('تم نسخ قواعد الأمان!', 'success');
      });

      // Confirm Modal
      document.getElementById('confirm-no-btn').addEventListener('click', () => {
        document.getElementById('confirm-modal').classList.add('hidden');
        pendingConfirmAction = null;
      });
      document.getElementById('confirm-yes-btn').addEventListener('click', async () => {
        document.getElementById('confirm-modal').classList.add('hidden');
        if (typeof pendingConfirmAction === 'function') {
          await pendingConfirmAction();
          pendingConfirmAction = null;
        }
      });
    }

    // ---------- BOOT ----------
    window.addEventListener('DOMContentLoaded', () => {
      bindEvents();
      renderFilterChips();
      initFirebase();
    });
  </script>
</body>
</html>
```
