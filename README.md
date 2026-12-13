
<!DOCTYPE html>
<html lang="si" class="scroll-smooth">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>ලංකා සතොස - පදවිය ශාඛාව | Lanka Sathosa - Padaviya</title>
  <script src="https://cdn.tailwindcss.com/3.4.17"></script>
  <script src="https://unpkg.com/lucide@0.460.0/dist/umd/lucide.min.js"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&family=Noto+Sans+Sinhala:wght@400;500;600;700;800&display=swap" rel="stylesheet" />
  <script>
    tailwind.config = {
      theme: {
        extend: {
          colors: {
            sathosa: {
              red: '#C8102E',
              darkRed: '#9E0B22',
              gold: '#F5A623',
              amber: '#FFF7E6',
              cream: '#FAFAF8'
            }
          },
          fontFamily: {
            sans: ['"Noto Sans Sinhala"', '"Inter"', 'system-ui', 'sans-serif']
          }
        }
      }
    };
  </script>
  <style>
    body {
      font-family: 'Noto Sans Sinhala', 'Inter', system-ui, sans-serif;
      background-color: #FAFAF8;
      color: #1F2937;
    }
    .no-scrollbar::-webkit-scrollbar { display: none; }
    .no-scrollbar { -ms-overflow-style: none; scrollbar-width: none; }
  </style>
</head>
<body class="antialiased selection:bg-red-100 selection:text-sathosa-red">

  <!-- Top Bar -->
  <div class="bg-sathosa-darkRed text-white text-xs sm:text-sm py-2 px-4">
    <div class="max-w-7xl mx-auto flex flex-wrap items-center justify-between gap-2">
      <div class="flex items-center gap-2">
        <i data-lucide="map-pin" class="w-4 h-4 text-sathosa-gold shrink-0"></i>
        <span data-i18n="topLocation">ලංකා සතොස — පදවිය ශාඛාව (අනුරාධපුර දිස්ත්‍රික්කය)</span>
      </div>
      <a href="tel:1998" class="inline-flex items-center gap-1.5 hover:text-sathosa-gold transition-colors font-medium">
        <i data-lucide="phone-call" class="w-3.5 h-3.5 text-sathosa-gold"></i>
        <span data-i18n="hotlineText">ක්ෂණික ඇමතුම්: 1998</span>
      </a>
    </div>
  </div>

  <!-- Navbar -->
  <header class="sticky top-0 z-40 bg-white/95 backdrop-blur border-b border-gray-200 shadow-sm">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-16 flex items-center justify-between gap-3">
      <a href="#home" class="flex items-center gap-2.5 shrink-0">
        <div class="w-10 h-10 rounded-xl bg-sathosa-red flex items-center justify-center shadow-sm">
          <i data-lucide="shopping-basket" class="w-5 h-5 text-sathosa-gold"></i>
        </div>
        <div class="leading-tight">
          <div class="font-extrabold text-base sm:text-lg text-sathosa-red tracking-tight" data-i18n="brandTitle">ලංකා සතොස</div>
          <div class="text-xs font-semibold text-gray-600" data-i18n="brandSub">පදවිය ශාඛාව</div>
        </div>
      </a>

      <nav class="hidden md:flex items-center gap-6 text-sm font-semibold text-gray-700">
        <a href="#home" class="hover:text-sathosa-red transition-colors" data-i18n="navHome">මුල් පිටුව</a>
        <a href="#products" class="hover:text-sathosa-red transition-colors" data-i18n="navProducts">භාණ්ඩ</a>
        <a href="#packs" class="hover:text-sathosa-red transition-colors" data-i18n="navPacks">සහන මලු</a>
        <a href="#about" class="hover:text-sathosa-red transition-colors" data-i18n="navAbout">ශාඛා තොරතුරු</a>
        <a href="#contact" class="hover:text-sathosa-red transition-colors" data-i18n="navContact">සම්බන්ධ වන්න</a>
      </nav>

      <div class="flex items-center gap-2 sm:gap-3">
        <button id="langToggleBtn" type="button" class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-lg border border-gray-300 bg-gray-50 hover:bg-gray-100 text-xs sm:text-sm font-semibold text-gray-800 transition-colors">
          <i data-lucide="languages" class="w-4 h-4 text-sathosa-red"></i>
          <span id="langToggleLabel">English</span>
        </button>

        <button id="openCartBtn" type="button" class="relative inline-flex items-center gap-2 px-3.5 py-2 rounded-xl bg-sathosa-red hover:bg-sathosa-darkRed text-white text-xs sm:text-sm font-semibold shadow-sm transition-colors">
          <i data-lucide="shopping-cart" class="w-4 h-4"></i>
          <span class="hidden sm:inline" data-i18n="cartBtn">බඩු ලැයිස්තුව</span>
          <span id="cartCountBadge" class="inline-flex items-center justify-center min-w-[1.25rem] h-5 px-1 rounded-full bg-sathosa-gold text-gray-900 text-xs font-bold">0</span>
        </button>

        <button id="mobileMenuBtn" type="button" aria-label="Menu" class="md:hidden p-2 rounded-lg border border-gray-200 text-gray-700 hover:bg-gray-100">
          <i data-lucide="menu" class="w-5 h-5"></i>
        </button>
      </div>
    </div>

    <div id="mobileMenu" class="hidden md:hidden border-t border-gray-200 bg-white px-4 py-3 space-y-2 text-sm font-semibold text-gray-700">
      <a href="#home" class="block py-1.5 hover:text-sathosa-red" data-i18n="navHome">මුල් පිටුව</a>
      <a href="#products" class="block py-1.5 hover:text-sathosa-red" data-i18n="navProducts">භාණ්ඩ</a>
      <a href="#packs" class="block py-1.5 hover:text-sathosa-red" data-i18n="navPacks">සහන මලු</a>
      <a href="#about" class="block py-1.5 hover:text-sathosa-red" data-i18n="navAbout">ශාඛා තොරතුරු</a>
      <a href="#contact" class="block py-1.5 hover:text-sathosa-red" data-i18n="navContact">සම්බන්ධ වන්න</a>
    </div>
  </header>

  <!-- Hero Section -->
  <section id="home" class="relative overflow-hidden bg-gradient-to-br from-gray-950 via-red-950 to-gray-900 py-16 sm:py-24">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 grid lg:grid-cols-2 gap-10 items-center">
      <div class="space-y-5">
        <span class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-sathosa-gold/20 border border-sathosa-gold/40 text-sathosa-gold text-xs sm:text-sm font-semibold">
          <i data-lucide="shield-check" class="w-4 h-4"></i>
          <span data-i18n="heroBadge">රාජ්‍ය වෙළඳ ජාලයේ විශ්වාසනීය සේවාව</span>
        </span>
        <h1 class="text-3xl sm:text-5xl font-extrabold text-white leading-tight" data-i18n="heroTitle">
          ලංකා සතොස — පදවිය ශාඛාව
        </h1>
        <p class="text-sm sm:text-lg text-gray-200 leading-relaxed" data-i18n="heroSubtitle">
          පදවිය ජනතාවගේ දෛනික අත්‍යවශ්‍ය ආහාර ද්‍රව්‍ය, සහල්, වියළි ආහාර සහ නැවුම් ගොවි නිෂ්පාදන සාධාරණ සහන මිලට එකම වහලක් යටින්.
        </p>
        <div class="flex flex-wrap gap-3 pt-1">
          <a href="#products" class="inline-flex items-center gap-2 px-5 py-3 rounded-xl bg-sathosa-red hover:bg-sathosa-darkRed text-white font-bold text-sm sm:text-base shadow-lg transition-all">
            <i data-lucide="shopping-bag" class="w-4 h-4"></i>
            <span data-i18n="heroCtaPrimary">භාණ්ඩ පරීක්ෂා කරන්න</span>
          </a>
          <a href="#packs" class="inline-flex items-center gap-2 px-5 py-3 rounded-xl bg-white/15 hover:bg-white/25 backdrop-blur text-white border border-white/30 font-bold text-sm sm:text-base transition-all">
            <i data-lucide="package" class="w-4 h-4 text-sathosa-gold"></i>
            <span data-i18n="heroCtaSecondary">සහන මලු බලන්න</span>
          </a>
        </div>
      </div>

      <!-- Decorative Vector Banner -->
      <div class="hidden lg:flex justify-center">
        <div class="w-full max-w-md rounded-3xl bg-white/10 border border-white/15 p-8 backdrop-blur text-center space-y-4">
          <div class="w-20 h-20 rounded-2xl bg-sathosa-red mx-auto flex items-center justify-center shadow-lg">
            <i data-lucide="store" class="w-10 h-10 text-sathosa-gold"></i>
          </div>
          <div class="text-white font-extrabold text-2xl">ලංකා සතොස</div>
          <div class="text-sathosa-gold font-semibold text-sm">පදවිය • අනුරාධපුර</div>
          <div class="grid grid-cols-2 gap-3 pt-2 text-left">
            <div class="bg-black/25 rounded-xl p-3 text-xs text-gray-200">
              <div class="font-bold text-white">450+</div>
              <div>ශාඛා ජාලය</div>
            </div>
            <div class="bg-black/25 rounded-xl p-3 text-xs text-gray-200">
              <div class="font-bold text-sathosa-gold">1998</div>
              <div>ක්ෂණික ඇමතුම්</div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- Key Highlights -->
  <section class="bg-white border-b border-gray-200">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-6">
      <div class="grid grid-cols-2 lg:grid-cols-4 gap-4">
        <div class="flex items-center gap-3 p-3 rounded-xl bg-sathosa-amber/60 border border-amber-100">
          <div class="w-10 h-10 rounded-lg bg-sathosa-red/10 text-sathosa-red flex items-center justify-center shrink-0">
            <i data-lucide="store" class="w-5 h-5"></i>
          </div>
          <div>
            <div class="font-bold text-sm text-gray-900" data-i18n="stat1Title">ශාඛා 450+ ජාලය</div>
            <div class="text-xs text-gray-600" data-i18n="stat1Sub">දිවයින පුරා විහිදුණු සේවය</div>
          </div>
        </div>
        <div class="flex items-center gap-3 p-3 rounded-xl bg-sathosa-amber/60 border border-amber-100">
          <div class="w-10 h-10 rounded-lg bg-sathosa-red/10 text-sathosa-red flex items-center justify-center shrink-0">
            <i data-lucide="tag" class="w-5 h-5"></i>
          </div>
          <div>
            <div class="font-bold text-sm text-gray-900" data-i18n="stat2Title">සාධාරණ සහන මිල</div>
            <div class="text-xs text-gray-600" data-i18n="stat2Sub">අත්‍යවශ්‍ය ආහාර මිල පාලනය</div>
          </div>
        </div>
        <div class="flex items-center gap-3 p-3 rounded-xl bg-sathosa-amber/60 border border-amber-100">
          <div class="w-10 h-10 rounded-lg bg-sathosa-red/10 text-sathosa-red flex items-center justify-center shrink-0">
            <i data-lucide="sprout" class="w-5 h-5"></i>
          </div>
          <div>
            <div class="font-bold text-sm text-gray-900" data-i18n="stat3Title">දේශීය නිෂ්පාදන</div>
            <div class="text-xs text-gray-600" data-i18n="stat3Sub">සුළු හා මධ්‍ය පරිමාණ ව්‍යවසාය</div>
          </div>
        </div>
        <div class="flex items-center gap-3 p-3 rounded-xl bg-sathosa-amber/60 border border-amber-100">
          <div class="w-10 h-10 rounded-lg bg-sathosa-red/10 text-sathosa-red flex items-center justify-center shrink-0">
            <i data-lucide="headphones" class="w-5 h-5"></i>
          </div>
          <div>
            <div class="font-bold text-sm text-gray-900" data-i18n="stat4Title">ක්ෂණික ඇමතුම් 1998</div>
            <div class="text-xs text-gray-600" data-i18n="stat4Sub">පාරිභෝගික සේවා සහාය</div>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- Featured Value Packs -->
  <section id="packs" class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-12">
    <div class="flex flex-col sm:flex-row sm:items-end justify-between gap-4 mb-8">
      <div>
        <span class="text-xs font-bold uppercase tracking-wider text-sathosa-red" data-i18n="packsEyebrow">විශේෂ එකතුව</span>
        <h2 class="text-2xl sm:text-3xl font-extrabold text-gray-900 mt-1" data-i18n="packsHeading">පවුලේ සහන මලු සහ නැවුම් නිෂ්පාදන</h2>
      </div>
      <p class="text-xs text-gray-500 max-w-md" data-i18n="samplePriceNote">
        * මෙහි දැක්වෙන මිල ගණන් ඔබගේ බඩු ලැයිස්තුව ඇස්තමේන්තු කිරීම සඳහා වූ නියැදි මිල ගණන් (LKR) වේ.
      </p>
    </div>

    <div class="grid md:grid-cols-2 gap-6">
      <div class="bg-white rounded-2xl overflow-hidden border border-gray-200 shadow-sm hover:shadow-md transition-shadow flex flex-col sm:flex-row">
        <div class="w-full sm:w-48 bg-gradient-to-br from-red-600 to-amber-500 flex items-center justify-center p-8 shrink-0">
          <i data-lucide="shopping-bag" class="w-16 h-16 text-white"></i>
        </div>
        <div class="p-6 flex flex-col justify-between flex-1">
          <div>
            <span class="inline-block px-2.5 py-0.5 rounded-full bg-red-50 text-sathosa-red text-xs font-bold mb-2" data-i18n="pack1Badge">ජනප්‍රිය පැකේජය</span>
            <h3 class="text-xl font-bold text-gray-900" data-i18n="pack1Title">පවුලේ අත්‍යවශ්‍ය වියළි ආහාර මල්ල</h3>
            <p class="text-sm text-gray-600 mt-2" data-i18n="pack1Desc">නාඩු සහල් 5kg, මයිසූර් පරිප්පු 1kg, සුදු සීනි 1kg, පොල් තෙල් 750ml, තේ කොළ 200g සහ කුළුබඩු එකතුව.</p>
          </div>
          <div class="mt-5 flex items-center justify-between gap-3 pt-4 border-t border-gray-100">
            <div>
              <div class="text-xs text-gray-500" data-i18n="sampleLabel">නියැදි මිල</div>
              <div class="text-lg font-extrabold text-sathosa-red">Rs. 3,450</div>
            </div>
            <button type="button" data-add-id="pack_dry" class="inline-flex items-center gap-1.5 px-4 py-2 rounded-xl bg-sathosa-red hover:bg-sathosa-darkRed text-white text-sm font-semibold transition-colors">
              <i data-lucide="plus" class="w-4 h-4"></i>
              <span data-i18n="addBtn">එකතු කරන්න</span>
            </button>
          </div>
        </div>
      </div>

      <div class="bg-white rounded-2xl overflow-hidden border border-gray-200 shadow-sm hover:shadow-md transition-shadow flex flex-col sm:flex-row">
        <div class="w-full sm:w-48 bg-gradient-to-br from-emerald-600 to-lime-500 flex items-center justify-center p-8 shrink-0">
          <i data-lucide="apple" class="w-16 h-16 text-white"></i>
        </div>
        <div class="p-6 flex flex-col justify-between flex-1">
          <div>
            <span class="inline-block px-2.5 py-0.5 rounded-full bg-emerald-50 text-emerald-700 text-xs font-bold mb-2" data-i18n="pack2Badge">ගොවිපලෙන් කෙලින්ම</span>
            <h3 class="text-xl font-bold text-gray-900" data-i18n="pack2Title">පදවිය නැවුම් එළවළු සහ පලතුරු මල්ල</h3>
            <p class="text-sm text-gray-600 mt-2" data-i18n="pack2Desc">ප්‍රදේශයේ ගොවීන්ගෙන් ලබාගත් නැවුම් එළවළු වර්ග 5ක්, රතු ලූනු, අමු මිරිස් සහ සෘතුමය පලතුරු.</p>
          </div>
          <div class="mt-5 flex items-center justify-between gap-3 pt-4 border-t border-gray-100">
            <div>
              <div class="text-xs text-gray-500" data-i18n="sampleLabel">නියැදි මිල</div>
              <div class="text-lg font-extrabold text-sathosa-red">Rs. 1,650</div>
            </div>
            <button type="button" data-add-id="pack_fresh" class="inline-flex items-center gap-1.5 px-4 py-2 rounded-xl bg-sathosa-red hover:bg-sathosa-darkRed text-white text-sm font-semibold transition-colors">
              <i data-lucide="plus" class="w-4 h-4"></i>
              <span data-i18n="addBtn">එකතු කරන්න</span>
            </button>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- Product Catalog -->
  <section id="products" class="bg-white border-y border-gray-200 py-12">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="flex flex-col md:flex-row md:items-center justify-between gap-4 mb-6">
        <div>
          <span class="text-xs font-bold uppercase tracking-wider text-sathosa-red" data-i18n="catalogEyebrow">භාණ්ඩ නාමාවලිය</span>
          <h2 class="text-2xl sm:text-3xl font-extrabold text-gray-900 mt-1" data-i18n="catalogHeading">අත්‍යවශ්‍ය භාණ්ඩ පරීක්ෂා කරන්න</h2>
        </div>

        <div class="relative w-full md:w-80">
          <i data-lucide="search" class="w-4 h-4 text-gray-400 absolute left-3.5 top-1/2 -translate-y-1/2"></i>
          <input id="searchInput" type="text" placeholder="භාණ්ඩ සොයන්න (උදා: සහල්, පරිප්පු)..." class="w-full pl-10 pr-4 py-2.5 rounded-xl border border-gray-300 bg-gray-50 focus:bg-white focus:outline-none focus:ring-2 focus:ring-sathosa-red/30 focus:border-sathosa-red text-sm" />
        </div>
      </div>

      <div id="categoryTabs" class="flex items-center gap-2 overflow-x-auto no-scrollbar pb-4 mb-6"></div>
      <div id="productGrid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-5"></div>

      <div id="emptyState" class="hidden text-center py-12">
        <i data-lucide="search-x" class="w-10 h-10 text-gray-400 mx-auto mb-3"></i>
        <p class="text-gray-600 font-medium" data-i18n="emptySearch">ඔබ සෙවූ භාණ්ඩය හමු නොවීය. වෙනත් වචනයකින් උත්සාහ කරන්න.</p>
      </div>
    </div>
  </section>

  <!-- About & Branch Info -->
  <section id="about" class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-12">
    <div class="grid lg:grid-cols-3 gap-6">
      <div class="lg:col-span-2 bg-white rounded-2xl p-6 sm:p-8 border border-gray-200 shadow-sm space-y-6">
        <div>
          <span class="text-xs font-bold uppercase tracking-wider text-sathosa-red" data-i18n="aboutEyebrow">ලංකා සතොස ගැන</span>
          <h2 class="text-2xl font-extrabold text-gray-900 mt-1" data-i18n="aboutHeading">ජනතාව වෙනුවෙන් කැපවුණු රාජ්‍ය සිල්ලර වෙළඳ ජාලය</h2>
          <p class="text-sm sm:text-base text-gray-600 mt-3 leading-relaxed" data-i18n="aboutBody">
            2005 වසරේදී ආරම්භ කරන ලද ලංකා සතොස සමාගම, වෙළඳ, වාණිජ හා ආහාර සුරක්ෂිතතා අමාත්‍යාංශය යටතේ ක්‍රියාත්මක වන ශ්‍රී ලංකාවේ විශාලතම රාජ්‍ය සිල්ලර වෙළඳ ජාලයයි. පදවිය ශාඛාව හරහා ප්‍රදේශයේ පාරිභෝගික ජනතාවට ගුණාත්මක අත්‍යවශ්‍ය ආහාර ද්‍රව්‍ය සාධාරණ මිලට ලබා දීම අපගේ අරමුණයි.
          </p>
        </div>

        <div class="grid sm:grid-cols-2 gap-4">
          <div class="p-4 rounded-xl bg-red-50/70 border border-red-100">
            <div class="flex items-center gap-2 font-bold text-sathosa-red mb-1.5">
              <i data-lucide="eye" class="w-4 h-4"></i>
              <span data-i18n="visionTitle">අපගේ දැක්ම</span>
            </div>
            <p class="text-sm text-gray-700" data-i18n="visionText">
              ශ්‍රී ලංකාවේ අත්‍යවශ්‍ය ආහාර ද්‍රව්‍යවල මිල තීරකයා (Price Setter) බවට පත්වීම.
            </p>
          </div>
          <div class="p-4 rounded-xl bg-amber-50/70 border border-amber-100">
            <div class="flex items-center gap-2 font-bold text-amber-800 mb-1.5">
              <i data-lucide="target" class="w-4 h-4"></i>
              <span data-i18n="missionTitle">අපගේ මෙහෙවර</span>
            </div>
            <p class="text-sm text-gray-700" data-i18n="missionText">
              අත්‍යවශ්‍ය ආහාර ද්‍රව්‍යවල ජීවන වියදම අඩු කිරීම, ආහාර සුරක්ෂිතතාව තහවුරු කිරීම සහ දේශීය සුළු හා මධ්‍ය පරිමාණ ව්‍යවසායකයින් සැපයුම් ජාලයට සම්බන්ධ කිරීම.
            </p>
          </div>
        </div>
      </div>

      <div class="bg-gray-900 text-white rounded-2xl p-6 sm:p-8 flex flex-col justify-between space-y-6">
        <div class="space-y-4">
          <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-sathosa-red text-white text-xs font-bold">
            <i data-lucide="building-2" class="w-3.5 h-3.5"></i>
            <span data-i18n="branchCardBadge">ශාඛා විස්තර</span>
          </div>
          <h3 class="text-xl font-bold" data-i18n="branchCardTitle">ලංකා සතොස — පදවිය</h3>

          <ul class="space-y-3 text-sm text-gray-300">
            <li class="flex items-start gap-3">
              <i data-lucide="map-pin" class="w-4 h-4 text-sathosa-gold shrink-0 mt-0.5"></i>
              <span data-i18n="branchAddress">පදවිය නගරය, අනුරාධපුර දිස්ත්‍රික්කය, උතුරු මැද පළාත</span>
            </li>
            <li class="flex items-start gap-3">
              <i data-lucide="phone" class="w-4 h-4 text-sathosa-gold shrink-0 mt-0.5"></i>
              <span data-i18n="branchHotline">පාරිභෝගික ක්ෂණික ඇමතුම්: 1998</span>
            </li>
            <li class="flex items-start gap-3">
              <i data-lucide="mail" class="w-4 h-4 text-sathosa-gold shrink-0 mt-0.5"></i>
              <span>info@lankasathosa.org</span>
            </li>
            <li class="flex items-start gap-3">
              <i data-lucide="landmark" class="w-4 h-4 text-sathosa-gold shrink-0 mt-0.5"></i>
              <span data-i18n="headOffice">ප්‍රධාන කාර්යාලය: අංක 27, සතොස ලේකම් ගොඩනැගිල්ල, වොක්ෂෝල් වීදිය, කොළඹ 02</span>
            </li>
          </ul>
        </div>

        <a href="https://lankasathosa.org" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center gap-2 w-full py-2.5 px-4 rounded-xl bg-sathosa-gold hover:bg-amber-400 text-gray-900 font-bold text-sm transition-colors">
          <span data-i18n="officialSiteBtn">නිල වෙබ් අඩවිය (lankasathosa.org)</span>
          <i data-lucide="external-link" class="w-4 h-4"></i>
        </a>
      </div>
    </div>
  </section>

  <!-- Contact Form -->
  <section id="contact" class="bg-white border-t border-gray-200 py-12">
    <div class="max-w-3xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="text-center mb-8">
        <span class="text-xs font-bold uppercase tracking-wider text-sathosa-red" data-i18n="contactEyebrow">පාරිභෝගික අදහස්</span>
        <h2 class="text-2xl sm:text-3xl font-extrabold text-gray-900 mt-1" data-i18n="contactHeading">පදවිය ශාඛාවට පණිවිඩයක් එවන්න</h2>
        <p class="text-sm text-gray-600 mt-2" data-i18n="contactSub">භාණ්ඩ තොග විමසීම්, යෝජනා හෝ පැමිණිලි පහතින් යොමු කරන්න.</p>
      </div>

      <form id="contactForm" class="bg-sathosa-cream rounded-2xl p-6 sm:p-8 border border-gray-200 space-y-4">
        <div class="grid sm:grid-cols-2 gap-4">
          <div>
            <label for="contactName" class="block text-xs font-bold text-gray-700 mb-1" data-i18n="formName">ඔබේ නම</label>
            <input id="contactName" type="text" required class="w-full px-3.5 py-2.5 rounded-xl border border-gray-300 bg-white focus:outline-none focus:ring-2 focus:ring-sathosa-red/30 focus:border-sathosa-red text-sm" />
          </div>
          <div>
            <label for="contactPhone" class="block text-xs font-bold text-gray-700 mb-1" data-i18n="formPhone">දුරකථන අංකය</label>
            <input id="contactPhone" type="tel" required placeholder="07X XXX XXXX" class="w-full px-3.5 py-2.5 rounded-xl border border-gray-300 bg-white focus:outline-none focus:ring-2 focus:ring-sathosa-red/30 focus:border-sathosa-red text-sm" />
          </div>
        </div>
        <div>
          <label for="contactMessage" class="block text-xs font-bold text-gray-700 mb-1" data-i18n="formMsg">පණිවිඩය / විමසීම</label>
          <textarea id="contactMessage" rows="3" required class="w-full px-3.5 py-2.5 rounded-xl border border-gray-300 bg-white focus:outline-none focus:ring-2 focus:ring-sathosa-red/30 focus:border-sathosa-red text-sm"></textarea>
        </div>
        <button type="submit" class="w-full sm:w-auto inline-flex items-center justify-center gap-2 px-6 py-3 rounded-xl bg-sathosa-red hover:bg-sathosa-darkRed text-white font-bold text-sm transition-colors">
          <i data-lucide="send" class="w-4 h-4"></i>
          <span data-i18n="formSubmit">පණිවිඩය යවන්න</span>
        </button>
      </form>
    </div>
  </section>

  <!-- Footer -->
  <footer class="bg-gray-950 text-gray-400 text-xs sm:text-sm py-8 px-4">
    <div class="max-w-7xl mx-auto flex flex-col sm:flex-row items-center justify-between gap-4">
      <div class="flex items-center gap-2">
        <span class="font-bold text-white" data-i18n="footerBrand">ලංකා සතොස — පදවිය ශාඛාව</span>
        <span>•</span>
        <span data-i18n="footerRight">සැමට සහන මිලට ගුණාත්මක සේවාවක්</span>
      </div>
      <div class="text-gray-500" data-i18n="footerCredit">ලංකා සතොස සමාගම | ක්ෂණික ඇමතුම්: 1998</div>
    </div>
  </footer>

  <!-- Cart Drawer -->
  <div id="cartOverlay" class="fixed inset-0 z-50 hidden">
    <div id="cartBackdrop" class="absolute inset-0 bg-black/50"></div>
    <aside class="absolute right-0 top-0 bottom-0 w-full max-w-md bg-white shadow-2xl flex flex-col">
      <div class="p-5 border-b border-gray-200 flex items-center justify-between">
        <div class="flex items-center gap-2">
          <i data-lucide="shopping-cart" class="w-5 h-5 text-sathosa-red"></i>
          <h3 class="font-extrabold text-lg text-gray-900" data-i18n="drawerTitle">ඔබේ බඩු ලැයිස්තුව</h3>
        </div>
        <button id="closeCartBtn" type="button" class="p-1.5 rounded-lg hover:bg-gray-100 text-gray-500">
          <i data-lucide="x" class="w-5 h-5"></i>
        </button>
      </div>

      <div id="cartItemsContainer" class="flex-1 overflow-y-auto p-5 space-y-3"></div>

      <div class="p-5 border-t border-gray-200 bg-gray-50 space-y-4">
        <div class="flex items-center justify-between text-base font-extrabold text-gray-900">
          <span data-i18n="totalLabel">ඇස්තමේන්තු මුළු මුදල:</span>
          <span id="cartTotalValue" class="text-sathosa-red">Rs. 0</span>
        </div>

        <form id="orderForm" class="space-y-2.5">
          <input id="orderName" type="text" required placeholder="ඔබේ නම / Your Name" class="w-full px-3 py-2 rounded-lg border border-gray-300 bg-white text-sm focus:outline-none focus:border-sathosa-red" />
          <input id="orderPhone" type="tel" required placeholder="දුරකථන අංකය / Phone (07X...)" class="w-full px-3 py-2 rounded-lg border border-gray-300 bg-white text-sm focus:outline-none focus:border-sathosa-red" />
          <input id="orderArea" type="text" placeholder="ප්‍රදේශය (උදා: පදවිය / පරාක්‍රමපුර)" class="w-full px-3 py-2 rounded-lg border border-gray-300 bg-white text-sm focus:outline-none focus:border-sathosa-red" />
          <div class="flex gap-2 pt-1">
            <button id="clearCartBtn" type="button" class="px-3.5 py-2.5 rounded-xl border border-gray-300 text-gray-700 hover:bg-gray-200 text-xs font-bold transition-colors" data-i18n="clearBtn">හිස් කරන්න</button>
            <button id="submitOrderBtn" type="submit" class="flex-1 py-2.5 px-4 rounded-xl bg-sathosa-red hover:bg-sathosa-darkRed text-white font-bold text-sm transition-colors" data-i18n="confirmOrderBtn">ලැයිස්තුව සකසන්න</button>
          </div>
        </form>
      </div>
    </aside>
  </div>

  <!-- Order Summary Modal -->
  <div id="orderModal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-black/60">
    <div class="bg-white rounded-2xl max-w-md w-full p-6 shadow-2xl space-y-4">
      <div class="w-12 h-12 rounded-full bg-emerald-100 text-emerald-600 flex items-center justify-center mx-auto">
        <i data-lucide="check-circle-2" class="w-7 h-7"></i>
      </div>
      <h3 class="text-xl font-extrabold text-center text-gray-900" data-i18n="modalTitle">බඩු ලැයිස්තුව සූදානම්!</h3>
      <div id="orderSummaryBody" class="text-sm text-gray-700 bg-gray-50 p-4 rounded-xl border border-gray-200 space-y-2 max-h-60 overflow-y-auto"></div>
      <button id="closeModalBtn" type="button" class="w-full py-2.5 rounded-xl bg-sathosa-red hover:bg-sathosa-darkRed text-white font-bold text-sm transition-colors" data-i18n="modalClose">හරි</button>
    </div>
  </div>

  <!-- Toast -->
  <div id="toast" class="fixed bottom-5 left-1/2 -translate-x-1/2 z-50 hidden items-center gap-2 px-4 py-2.5 rounded-xl bg-gray-900 text-white text-sm font-medium shadow-lg">
    <i data-lucide="check" class="w-4 h-4 text-sathosa-gold"></i>
    <span id="toastMsg"></span>
  </div>

  <script>
    const I18N = {
      si: {
        topLocation: 'ලංකා සතොස — පදවිය ශාඛාව (අනුරාධපුර දිස්ත්‍රික්කය)',
        hotlineText: 'ක්ෂණික ඇමතුම්: 1998',
        brandTitle: 'ලංකා සතොස',
        brandSub: 'පදවිය ශාඛාව',
        navHome: 'මුල් පිටුව',
        navProducts: 'භාණ්ඩ',
        navPacks: 'සහන මලු',
        navAbout: 'ශාඛා තොරතුරු',
        navContact: 'සම්බන්ධ වන්න',
        cartBtn: 'බඩු ලැයිස්තුව',
        heroBadge: 'රාජ්‍ය වෙළඳ ජාලයේ විශ්වාසනීය සේවාව',
        heroTitle: 'ලංකා සතොස — පදවිය ශාඛාව',
        heroSubtitle: 'පදවිය ජනතාවගේ දෛනික අත්‍යවශ්‍ය ආහාර ද්‍රව්‍ය, සහල්, වියළි ආහාර සහ නැවුම් ගොවි නිෂ්පාදන සාධාරණ සහන මිලට එකම වහලක් යටින්.',
        heroCtaPrimary: 'භාණ්ඩ පරීක්ෂා කරන්න',
        heroCtaSecondary: 'සහන මලු බලන්න',
        stat1Title: 'ශාඛා 450+ ජාලය',
        stat1Sub: 'දිවයින පුරා විහිදුණු සේවය',
        stat2Title: 'සාධාරණ සහන මිල',
        stat2Sub: 'අත්‍යවශ්‍ය ආහාර මිල පාලනය',
        stat3Title: 'දේශීය නිෂ්පාදන',
        stat3Sub: 'සුළු හා මධ්‍ය පරිමාණ ව්‍යවසාය',
        stat4Title: 'ක්ෂණික ඇමතුම් 1998',
        stat4Sub: 'පාරිභෝගික සේවා සහාය',
        packsEyebrow: 'විශේෂ එකතුව',
        packsHeading: 'පවුලේ සහන මලු සහ නැවුම් නිෂ්පාදන',
        samplePriceNote: '* මෙහි දැක්වෙන මිල ගණන් ඔබගේ බඩු ලැයිස්තුව ඇස්තමේන්තු කිරීම සඳහා වූ නියැදි මිල ගණන් (LKR) වේ.',
        pack1Badge: 'ජනප්‍රිය පැකේජය',
        pack1Title: 'පවුලේ අත්‍යවශ්‍ය වියළි ආහාර මල්ල',
        pack1Desc: 'නාඩු සහල් 5kg, මයිසූර් පරිප්පු 1kg, සුදු සීනි 1kg, පොල් තෙල් 750ml, තේ කොළ 200g සහ කුළුබඩු එකතුව.',
        pack2Badge: 'ගොවිපලෙන් කෙලින්ම',
        pack2Title: 'පදවිය නැවුම් එළවළු සහ පලතුරු මල්ල',
        pack2Desc: 'ප්‍රදේශයේ ගොවීන්ගෙන් ලබාගත් නැවුම් එළවළු වර්ග 5ක්, රතු ලූනු, අමු මිරිස් සහ සෘතුමය පලතුරු.',
        sampleLabel: 'නියැදි මිල',
        addBtn: 'එකතු කරන්න',
        catalogEyebrow: 'භාණ්ඩ නාමාවලිය',
        catalogHeading: 'අත්‍යවශ්‍ය භාණ්ඩ පරීක්ෂා කරන්න',
        searchPlaceholder: 'භාණ්ඩ සොයන්න (උදා: සහල්, පරිප්පු)...',
        emptySearch: 'ඔබ සෙවූ භාණ්ඩය හමු නොවීය. වෙනත් වචනයකින් උත්සාහ කරන්න.',
        aboutEyebrow: 'ලංකා සතොස ගැන',
        aboutHeading: 'ජනතාව වෙනුවෙන් කැපවුණු රාජ්‍ය සිල්ලර වෙළඳ ජාලය',
        aboutBody: '2005 වසරේදී ආරම්භ කරන ලද ලංකා සතොස සමාගම, වෙළඳ, වාණිජ හා ආහාර සුරක්ෂිතතා අමාත්‍යාංශය යටතේ ක්‍රියාත්මක වන ශ්‍රී ලංකාවේ විශාලතම රාජ්‍ය සිල්ලර වෙළඳ ජාලයයි. පදවිය ශාඛාව හරහා ප්‍රදේශයේ පාරිභෝගික ජනතාවට ගුණාත්මක අත්‍යවශ්‍ය ආහාර ද්‍රව්‍ය සාධාරණ මිලට ලබා දීම අපගේ අරමුණයි.',
        visionTitle: 'අපගේ දැක්ම',
        visionText: 'ශ්‍රී ලංකාවේ අත්‍යවශ්‍ය ආහාර ද්‍රව්‍යවල මිල තීරකයා (Price Setter) බවට පත්වීම.',
        missionTitle: 'අපගේ මෙහෙවර',
        missionText: 'අත්‍යවශ්‍ය ආහාර ද්‍රව්‍යවල ජීවන වියදම අඩු කිරීම, ආහාර සුරක්ෂිතතාව තහවුරු කිරීම සහ දේශීය සුළු හා මධ්‍ය පරිමාණ ව්‍යවසායකයින් සැපයුම් ජාලයට සම්බන්ධ කිරීම.',
        branchCardBadge: 'ශාඛා විස්තර',
        branchCardTitle: 'ලංකා සතොස — පදවිය',
        branchAddress: 'පදවිය නගරය, අනුරාධපුර දිස්ත්‍රික්කය, උතුරු මැද පළාත',
        branchHotline: 'පාරිභෝගික ක්ෂණික ඇමතුම්: 1998',
        headOffice: 'ප්‍රධාන කාර්යාලය: අංක 27, සතොස ලේකම් ගොඩනැගිල්ල, වොක්ෂෝල් වීදිය, කොළඹ 02',
        officialSiteBtn: 'නිල වෙබ් අඩවිය (lankasathosa.org)',
        contactEyebrow: 'පාරිභෝගික අදහස්',
        contactHeading: 'පදවිය ශාඛාවට පණිවිඩයක් එවන්න',
        contactSub: 'භාණ්ඩ තොග විමසීම්, යෝජනා හෝ පැමිණිලි පහතින් යොමු කරන්න.',
        formName: 'ඔබේ නම',
        formPhone: 'දුරකථන අංකය',
        formMsg: 'පණිවිඩය / විමසීම',
        formSubmit: 'පණිවිඩය යවන්න',
        footerBrand: 'ලංකා සතොස — පදවිය ශාඛාව',
        footerRight: 'සැමට සහන මිලට ගුණාත්මක සේවාවක්',
        footerCredit: 'ලංකා සතොස සමාගම | ක්ෂණික ඇමතුම්: 1998',
        drawerTitle: 'ඔබේ බඩු ලැයිස්තුව',
        totalLabel: 'ඇස්තමේන්තු මුළු මුදල:',
        clearBtn: 'හිස් කරන්න',
        confirmOrderBtn: 'ලැයිස්තුව සකසන්න',
        modalTitle: 'බඩු ලැයිස්තුව සූදානම්!',
        modalClose: 'හරි',
        emptyCart: 'ඔබේ බඩු ලැයිස්තුව දැනට හිස්ය. භාණ්ඩ එකතු කරන්න.',
        addedToast: 'ලැයිස්තුවට එකතු කරන ලදී',
        contactSuccess: 'ඔබේ පණිවිඩය සාර්ථකව සටහන් කර ගන්නා ලදී!',
        emptyCartAlert: 'කරුණාකර පළමුව භාණ්ඩ එකතු කරන්න.'
      },
      en: {
        topLocation: 'Lanka Sathosa — Padaviya Outlet (Anuradhapura District)',
        hotlineText: 'Hotline: 1998',
        brandTitle: 'Lanka Sathosa',
        brandSub: 'Padaviya Outlet',
        navHome: 'Home',
        navProducts: 'Products',
        navPacks: 'Value Packs',
        navAbout: 'Branch Info',
        navContact: 'Contact',
        cartBtn: 'Shopping List',
        heroBadge: 'Trusted State-Owned Retail Network',
        heroTitle: 'Lanka Sathosa — Padaviya Outlet',
        heroSubtitle: 'Essential food commodities, rice, dry rations, and fresh local produce for the Padaviya community at fair concessionary prices under one roof.',
        heroCtaPrimary: 'Browse Products',
        heroCtaSecondary: 'View Value Packs',
        stat1Title: '450+ Outlets',
        stat1Sub: 'Islandwide retail network',
        stat2Title: 'Fair Pricing',
        stat2Sub: 'Essential commodity price setter',
        stat3Title: 'Local SME Goods',
        stat3Sub: 'Supporting Sri Lankan producers',
        stat4Title: '1998 Hotline',
        stat4Sub: 'Dedicated customer support',
        packsEyebrow: 'Featured Selection',
        packsHeading: 'Family Value Packs & Fresh Produce',
        samplePriceNote: '* Displayed prices are sample reference prices (LKR) for estimating your shopping list.',
        pack1Badge: 'Popular Pack',
        pack1Title: 'Family Essential Dry Ration Pack',
        pack1Desc: 'Nadu Rice 5kg, Red Lentils 1kg, White Sugar 1kg, Coconut Oil 750ml, Ceylon Tea 200g & spice assortment.',
        pack2Badge: 'Farm Fresh',
        pack2Title: 'Padaviya Fresh Vegetables & Fruit Basket',
        pack2Desc: '5 varieties of locally sourced fresh vegetables, red onions, green chilies, and seasonal tropical fruits.',
        sampleLabel: 'Sample Price',
        addBtn: 'Add to List',
        catalogEyebrow: 'Product Catalog',
        catalogHeading: 'Explore Essential Items',
        searchPlaceholder: 'Search products (e.g., Rice, Dhal)...',
        emptySearch: 'No matching items found. Try another search term.',
        aboutEyebrow: 'About Lanka Sathosa',
        aboutHeading: 'Sri Lanka’s Largest State-Owned Retail Network',
        aboutBody: 'Established in 2005 under the Ministry of Trade, Commerce & Food Security, Lanka Sathosa operates over 450 outlets islandwide. Our Padaviya outlet serves the local community with quality essential goods at affordable prices.',
        visionTitle: 'Our Vision',
        visionText: 'Be the price setter of essential food commodities in Sri Lanka.',
        missionTitle: 'Our Mission',
        missionText: 'Reduce the cost of living of essential food products, ensure food security, link SMEs to the demand chain, and deliver high-quality customer service.',
        branchCardBadge: 'Outlet Details',
        branchCardTitle: 'Lanka Sathosa — Padaviya',
        branchAddress: 'Padaviya Town, Anuradhapura District, North Central Province',
        branchHotline: 'Customer Hotline: 1998',
        headOffice: 'Head Office: No. 27, Sathosa Secretariat Building, Vauxhall Street, Colombo 02',
        officialSiteBtn: 'Official Website (lankasathosa.org)',
        contactEyebrow: 'Customer Feedback',
        contactHeading: 'Send a Message to Padaviya Outlet',
        contactSub: 'Reach out for stock inquiries, suggestions, or customer feedback.',
        formName: 'Your Name',
        formPhone: 'Phone Number',
        formMsg: 'Message / Inquiry',
        formSubmit: 'Send Message',
        footerBrand: 'Lanka Sathosa — Padaviya Outlet',
        footerRight: 'Quality Essentials at Fair Prices',
        footerCredit: 'Lanka Sathosa Limited | Hotline: 1998',
        drawerTitle: 'Your Shopping List',
        totalLabel: 'Estimated Total:',
        clearBtn: 'Clear',
        confirmOrderBtn: 'Prepare List',
        modalTitle: 'Shopping List Ready!',
        modalClose: 'Done',
        emptyCart: 'Your shopping list is empty. Add items to get started.',
        addedToast: 'Added to shopping list',
        contactSuccess: 'Thank you! Your message has been recorded.',
        emptyCartAlert: 'Please add at least one item first.'
      }
    };

    const CATEGORIES = [
      { id: 'all', si: 'සියල්ල', en: 'All' },
      { id: 'rice', si: 'සහල් සහ ධාන්‍ය', en: 'Rice & Grains' },
      { id: 'dry', si: 'වියළි ආහාර', en: 'Dry Rations' },
      { id: 'produce', si: 'එළවළු සහ පලතුරු', en: 'Fresh Produce' },
      { id: 'dairy', si: 'කිරි සහ පාන', en: 'Dairy & Beverages' },
      { id: 'household', si: 'ගෘහ භාණ්ඩ', en: 'Household' }
    ];

    const PRODUCTS = [
      { id: 'nadu_5kg', cat: 'rice', si: 'සුදු නාඩු සහල් (5kg)', en: 'White Nadu Rice (5kg)', unit: '5 kg', price: 1150, icon: 'wheat' },
      { id: 'samba_5kg', cat: 'rice', si: 'කීරි සම්බා සහල් (5kg)', en: 'Keeri Samba Rice (5kg)', unit: '5 kg', price: 1350, icon: 'wheat' },
      { id: 'dhal_1kg', cat: 'dry', si: 'මයිසූර් පරිප්පු (1kg)', en: 'Red Lentils / Dhal (1kg)', unit: '1 kg', price: 320, icon: 'bean' },
      { id: 'sugar_1kg', cat: 'dry', si: 'සුදු සීනි (1kg)', en: 'White Sugar (1kg)', unit: '1 kg', price: 280, icon: 'candy' },
      { id: 'oil_750ml', cat: 'dry', si: 'පිරිසිදු පොල් තෙල් (750ml)', en: 'Pure Coconut Oil (750ml)', unit: '750 ml', price: 650, icon: 'droplet' },
      { id: 'sprats_250g', cat: 'dry', si: 'වියළි හාල්මැස්සන් (250g)', en: 'Dried Sprats (250g)', unit: '250 g', price: 420, icon: 'fish' },
      { id: 'onions_1kg', cat: 'produce', si: 'රතු ලූනු (1kg)', en: 'Red Onions (1kg)', unit: '1 kg', price: 460, icon: 'leaf' },
      { id: 'potato_1kg', cat: 'produce', si: 'අර්තාපල් (1kg)', en: 'Potatoes (1kg)', unit: '1 kg', price: 380, icon: 'carrot' },
      { id: 'tea_200g', cat: 'dairy', si: 'සතොස තේ කොළ (200g)', en: 'Sathosa Ceylon Tea (200g)', unit: '200 g', price: 390, icon: 'coffee' },
      { id: 'milk_400g', cat: 'dairy', si: 'කිරි පිටි (400g)', en: 'Full Cream Milk Powder (400g)', unit: '400 g', price: 1050, icon: 'milk' },
      { id: 'soap_pack', cat: 'household', si: 'රෙදි සෝදන සබන් (පැකට්)', en: 'Laundry Soap Pack', unit: '4 bars', price: 540, icon: 'sparkles' },
      { id: 'flour_1kg', cat: 'rice', si: 'තිරිඟු පිටි (1kg)', en: 'Wheat Flour (1kg)', unit: '1 kg', price: 240, icon: 'package' },
      { id: 'pack_dry', cat: 'dry', si: 'පවුලේ වියළි ආහාර මල්ල', en: 'Family Dry Ration Pack', unit: 'Bundle', price: 3450, icon: 'shopping-bag', hiddenInGrid: true },
      { id: 'pack_fresh', cat: 'produce', si: 'නැවුම් එළවළු සහ පලතුරු මල්ල', en: 'Fresh Produce Basket', unit: 'Bundle', price: 1650, icon: 'apple', hiddenInGrid: true }
    ];

    const state = { lang: 'si', activeCategory: 'all', searchQuery: '', cart: {} };

    function formatLKR(amount) {
      return 'Rs. ' + Number(amount).toLocaleString('en-US');
    }

    function showToast(message) {
      const toast = document.getElementById('toast');
      document.getElementById('toastMsg').textContent = message;
      toast.classList.remove('hidden');
      toast.classList.add('flex');
      clearTimeout(window._toastTimer);
      window._toastTimer = setTimeout(() => {
        toast.classList.add('hidden');
        toast.classList.remove('flex');
      }, 2400);
    }

    function applyTranslations() {
      const dict = I18N[state.lang];
      document.documentElement.lang = state.lang;
      document.querySelectorAll('[data-i18n]').forEach((el) => {
        const key = el.getAttribute('data-i18n');
        if (dict[key]) el.textContent = dict[key];
      });
      document.getElementById('searchInput').placeholder = dict.searchPlaceholder;
      document.getElementById('langToggleLabel').textContent = state.lang === 'si' ? 'English' : 'සිංහල';
    }

    function renderCategories() {
      document.getElementById('categoryTabs').innerHTML = CATEGORIES.map((cat) => {
        const active = state.activeCategory === cat.id;
        const cls = active
          ? 'bg-sathosa-red text-white border-sathosa-red shadow-sm'
          : 'bg-gray-100 text-gray-700 border-gray-200 hover:bg-gray-200';
        return `<button type="button" data-cat="${cat.id}" class="shrink-0 px-4 py-2 rounded-full border text-xs sm:text-sm font-semibold transition-colors ${cls}">${cat[state.lang]}</button>`;
      }).join('');
    }

    function renderProducts() {
      const grid = document.getElementById('productGrid');
      const emptyState = document.getElementById('emptyState');
      const q = state.searchQuery.trim().toLowerCase();
      const filtered = PRODUCTS.filter((p) => {
        if (p.hiddenInGrid) return false;
        const matchCat = state.activeCategory === 'all' || p.cat === state.activeCategory;
        const matchQuery = !q || p.si.toLowerCase().includes(q) || p.en.toLowerCase().includes(q);
        return matchCat && matchQuery;
      });

      if (filtered.length === 0) {
        grid.innerHTML = '';
        emptyState.classList.remove('hidden');
        return;
      }

      emptyState.classList.add('hidden');
      const dict = I18N[state.lang];

      grid.innerHTML = filtered.map((p) => {
        const qty = state.cart[p.id] || 0;
        const actionHtml = qty === 0
          ? `<button type="button" data-add-id="${p.id}" class="w-full py-2 px-3 rounded-xl bg-sathosa-red hover:bg-sathosa-darkRed text-white text-xs sm:text-sm font-bold inline-flex items-center justify-center gap-1.5 transition-colors">
               <i data-lucide="plus" class="w-4 h-4"></i>
               <span>${dict.addBtn}</span>
             </button>`
          : `<div class="flex items-center justify-between bg-red-50 border border-red-200 rounded-xl px-2 py-1">
               <button type="button" data-dec-id="${p.id}" class="w-7 h-7 rounded-lg bg-white text-sathosa-red font-bold hover:bg-gray-100">-</button>
               <span class="text-sm font-extrabold text-gray-900">${qty}</span>
               <button type="button" data-inc-id="${p.id}" class="w-7 h-7 rounded-lg bg-sathosa-red text-white font-bold hover:bg-sathosa-darkRed">+</button>
             </div>`;

        return `
          <div class="bg-sathosa-cream rounded-2xl p-4 border border-gray-200 flex flex-col justify-between hover:border-sathosa-red/40 transition-colors">
            <div>
              <div class="flex items-center justify-between mb-3">
                <div class="w-10 h-10 rounded-xl bg-white border border-gray-200 text-sathosa-red flex items-center justify-center">
                  <i data-lucide="${p.icon}" class="w-5 h-5"></i>
                </div>
                <span class="text-xs font-semibold px-2.5 py-0.5 rounded-full bg-amber-100 text-amber-900">${p.unit}</span>
              </div>
              <h3 class="font-bold text-gray-900 text-sm sm:text-base leading-snug">${p[state.lang]}</h3>
              <p class="text-xs text-gray-500 mt-1">${state.lang === 'si' ? p.en : p.si}</p>
            </div>
            <div class="mt-4 pt-3 border-t border-gray-200/80 space-y-3">
              <div class="flex items-baseline justify-between">
                <span class="text-xs text-gray-500">${dict.sampleLabel}</span>
                <span class="text-base font-extrabold text-sathosa-red">${formatLKR(p.price)}</span>
              </div>
              ${actionHtml}
            </div>
          </div>`;
      }).join('');

      if (window.lucide) window.lucide.createIcons();
    }

    function renderCart() {
      const container = document.getElementById('cartItemsContainer');
      const badge = document.getElementById('cartCountBadge');
      const totalEl = document.getElementById('cartTotalValue');
      const dict = I18N[state.lang];
      const entries = Object.entries(state.cart).filter(([, qty]) => qty > 0);
      badge.textContent = String(entries.reduce((sum, [, qty]) => sum + qty, 0));

      if (entries.length === 0) {
        container.innerHTML = `<div class="text-center py-12 text-gray-500 text-sm">${dict.emptyCart}</div>`;
        totalEl.textContent = formatLKR(0);
        return;
      }

      let totalAmount = 0;
      container.innerHTML = entries.map(([id, qty]) => {
        const item = PRODUCTS.find((p) => p.id === id);
        if (!item) return '';
        const lineTotal = item.price * qty;
        totalAmount += lineTotal;
        return `
          <div class="flex items-center justify-between gap-3 p-3 rounded-xl bg-gray-50 border border-gray-200">
            <div class="min-w-0 flex-1">
              <div class="font-bold text-sm text-gray-900 truncate">${item[state.lang]}</div>
              <div class="text-xs text-gray-500">${formatLKR(item.price)} × ${qty} = <span class="font-bold text-sathosa-red">${formatLKR(lineTotal)}</span></div>
            </div>
            <div class="flex items-center gap-1.5 shrink-0">
              <button type="button" data-dec-id="${item.id}" class="w-7 h-7 rounded-lg border border-gray-300 bg-white text-gray-700 font-bold hover:bg-gray-100">-</button>
              <span class="w-6 text-center text-xs font-bold">${qty}</span>
              <button type="button" data-inc-id="${item.id}" class="w-7 h-7 rounded-lg border border-gray-300 bg-white text-gray-700 font-bold hover:bg-gray-100">+</button>
              <button type="button" data-remove-id="${item.id}" class="p-1.5 text-gray-400 hover:text-sathosa-red" aria-label="Remove">
                <i data-lucide="trash-2" class="w-4 h-4"></i>
              </button>
            </div>
          </div>`;
      }).join('');

      totalEl.textContent = formatLKR(totalAmount);
      if (window.lucide) window.lucide.createIcons();
    }

    function updateCart(id, delta) {
      const next = (state.cart[id] || 0) + delta;
      if (next <= 0) delete state.cart[id];
      else state.cart[id] = next;
      renderProducts();
      renderCart();
    }

    function toggleCart(open) {
      document.getElementById('cartOverlay').classList.toggle('hidden', !open);
    }

    document.addEventListener('DOMContentLoaded', () => {
      applyTranslations();
      renderCategories();
      renderProducts();
      renderCart();
      if (window.lucide) window.lucide.createIcons();

      document.getElementById('langToggleBtn').addEventListener('click', () => {
        state.lang = state.lang === 'si' ? 'en' : 'si';
        applyTranslations();
        renderCategories();
        renderProducts();
        renderCart();
        if (window.lucide) window.lucide.createIcons();
      });

      document.getElementById('mobileMenuBtn').addEventListener('click', () => {
        document.getElementById('mobileMenu').classList.toggle('hidden');
      });

      document.getElementById('mobileMenu').addEventListener('click', (e) => {
        if (e.target.tagName === 'A') document.getElementById('mobileMenu').classList.add('hidden');
      });

      document.getElementById('categoryTabs').addEventListener('click', (e) => {
        const btn = e.target.closest('[data-cat]');
        if (!btn) return;
        state.activeCategory = btn.getAttribute('data-cat');
        renderCategories();
        renderProducts();
      });

      document.getElementById('searchInput').addEventListener('input', (e) => {
        state.searchQuery = e.target.value;
        renderProducts();
      });

      document.body.addEventListener('click', (e) => {
        const addBtn = e.target.closest('[data-add-id]');
        if (addBtn) {
          updateCart(addBtn.getAttribute('data-add-id'), 1);
          showToast(I18N[state.lang].addedToast);
          return;
        }
        const incBtn = e.target.closest('[data-inc-id]');
        if (incBtn) { updateCart(incBtn.getAttribute('data-inc-id'), 1); return; }
        const decBtn = e.target.closest('[data-dec-id]');
        if (decBtn) { updateCart(decBtn.getAttribute('data-dec-id'), -1); return; }
        const remBtn = e.target.closest('[data-remove-id]');
        if (remBtn) {
          delete state.cart[remBtn.getAttribute('data-remove-id')];
          renderProducts();
          renderCart();
        }
      });

      document.getElementById('openCartBtn').addEventListener('click', () => toggleCart(true));
      document.getElementById('closeCartBtn').addEventListener('click', () => toggleCart(false));
      document.getElementById('cartBackdrop').addEventListener('click', () => toggleCart(false));

      document.getElementById('clearCartBtn').addEventListener('click', () => {
        state.cart = {};
        renderProducts();
        renderCart();
      });

      document.getElementById('orderForm').addEventListener('submit', (e) => {
        e.preventDefault();
        const entries = Object.entries(state.cart).filter(([, qty]) => qty > 0);
        if (entries.length === 0) { showToast(I18N[state.lang].emptyCartAlert); return; }
        const name = document.getElementById('orderName').value.trim();
        const phone = document.getElementById('orderPhone').value.trim();
        const area = document.getElementById('orderArea').value.trim() || (state.lang === 'si' ? 'පදවිය' : 'Padaviya');
        let total = 0;

        const lines = entries.map(([id, qty]) => {
          const item = PRODUCTS.find((p) => p.id === id);
          if (!item) return '';
          const sub = item.price * qty;
          total += sub;
          return `<div class="flex justify-between"><span>${item[state.lang]} × ${qty}</span><span class="font-bold">${formatLKR(sub)}</span></div>`;
        }).join('');

        document.getElementById('orderSummaryBody').innerHTML = `
          <div class="pb-2 border-b border-gray-200">
            <div><strong>${state.lang === 'si' ? 'නම' : 'Name'}:</strong> ${name}</div>
            <div><strong>${state.lang === 'si' ? 'දුරකථන' : 'Phone'}:</strong> ${phone}</div>
            <div><strong>${state.lang === 'si' ? 'ප්‍රදේශය' : 'Area'}:</strong> ${area}</div>
          </div>
          <div class="space-y-1 pt-1">${lines}</div>
          <div class="pt-2 border-t border-gray-200 flex justify-between font-extrabold text-sathosa-red">
            <span>${I18N[state.lang].totalLabel}</span>
            <span>${formatLKR(total)}</span>
          </div>`;

        toggleCart(false);
        const modal = document.getElementById('orderModal');
        modal.classList.remove('hidden');
        modal.classList.add('flex');
        state.cart = {};
        document.getElementById('orderForm').reset();
        renderProducts();
        renderCart();
      });

      document.getElementById('closeModalBtn').addEventListener('click', () => {
        const modal = document.getElementById('orderModal');
        modal.classList.add('hidden');
        modal.classList.remove('flex');
      });

      document.getElementById('contactForm').addEventListener('submit', (e) => {
        e.preventDefault();
        e.target.reset();
        showToast(I18N[state.lang].contactSuccess);
      });
    });
  </script>
</body>
</html>
