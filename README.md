```html
<!DOCTYPE html>
<html lang="en" class="scroll-smooth">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>FreshMart - Organic & Farm Fresh Groceries</title>
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      theme: {
        extend: {
          colors: {
            brand: {
              50: '#f0fdf4',
              100: '#dcfce7',
              500: '#22c55e',
              600: '#16a34a',
              700: '#15803d',
              800: '#166534',
              900: '#14532d',
            }
          }
        }
      }
    }
  </script>
  <!-- Google Fonts -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@300;400;500;600;700;800&display=swap" rel="stylesheet">
  <!-- Lucide Icons -->
  <script src="https://unpkg.com/lucide@latest"></script>
  <style>
    body {
      font-family: 'Plus Jakarta Sans', sans-serif;
    }
    /* Hide scrollbars but keep functionality */
    .no-scrollbar::-webkit-scrollbar {
      display: none;
    }
    .no-scrollbar {
      -ms-overflow-style: none;
      scrollbar-width: none;
    }
  </style>
</head>
<body class="bg-stone-50 text-stone-800 flex flex-col min-h-screen">

  <!-- TOP PROMO BAR -->
  <div class="bg-brand-900 text-brand-100 text-xs py-2 px-4 text-center font-medium tracking-wide">
    ✨ Free delivery on orders over $35! Use code <span class="underline font-bold">FRESH35</span> at checkout.
  </div>

  <!-- NAVIGATION HEADER -->
  <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-stone-100 shadow-sm transition-all duration-300">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-16 sm:h-20 flex items-center justify-between gap-4">
      
      <!-- Logo -->
      <a href="#" class="flex items-center gap-2 flex-shrink-0">
        <div class="w-10 h-10 bg-brand-600 rounded-xl flex items-center justify-center text-white shadow-md shadow-brand-500/20">
          <i data-lucide="leaf" class="w-5 h-5"></i>
        </div>
        <span class="text-xl sm:text-2xl font-extrabold tracking-tight text-stone-900">
          Fresh<span class="text-brand-600">Mart</span>
        </span>
      </a>

      <!-- Search Bar Desktop -->
      <div class="hidden md:flex flex-1 max-w-md relative">
        <input type="text" id="desktop-search" placeholder="Search fresh organic produce, bakery, dairy..." 
          class="w-full pl-10 pr-4 py-2 border border-stone-200 rounded-full focus:outline-none focus:ring-2 focus:ring-brand-500 focus:border-brand-500 text-sm transition-all">
        <i data-lucide="search" class="w-5 h-5 text-stone-400 absolute left-3.5 top-2.5"></i>
      </div>

      <!-- Action Utilities -->
      <div class="flex items-center gap-4">
        <!-- AI Recipe Assistant Trigger -->
        <button onclick="toggleAiAssistant()" class="flex items-center gap-2 text-stone-700 hover:text-brand-600 bg-brand-50 hover:bg-brand-100 border border-brand-100 px-3.5 py-2 rounded-full text-xs sm:text-sm font-semibold transition-all">
          <span class="relative flex h-2 w-2">
            <span class="animate-ping absolute inline-flex h-full w-full rounded-full bg-brand-400 opacity-75"></span>
            <span class="relative inline-flex rounded-full h-2 w-2 bg-brand-500"></span>
          </span>
          <i data-lucide="sparkles" class="w-4 h-4 text-brand-600"></i>
          <span class="hidden sm:inline">AI Fresh Chef</span>
        </button>

        <!-- Cart Trigger -->
        <button onclick="toggleCart()" class="relative p-2.5 hover:bg-stone-100 rounded-full text-stone-700 transition-all">
          <i data-lucide="shopping-basket" class="w-6 h-6"></i>
          <span id="cart-badge" class="absolute -top-1 -right-1 bg-brand-600 text-white text-[10px] font-bold w-5 h-5 rounded-full flex items-center justify-center shadow-sm border border-white scale-0 transition-transform duration-300">0</span>
        </button>
      </div>
    </div>

    <!-- Mobile Search Row -->
    <div class="px-4 pb-3 md:hidden">
      <div class="relative">
        <input type="text" id="mobile-search" placeholder="Search fresh groceries..." 
          class="w-full pl-10 pr-4 py-2 border border-stone-200 rounded-full focus:outline-none focus:ring-2 focus:ring-brand-500 focus:border-brand-500 text-sm transition-all">
        <i data-lucide="search" class="w-5 h-5 text-stone-400 absolute left-3.5 top-2.5"></i>
      </div>
    </div>
  </header>

  <!-- HERO BANNER -->
  <section class="relative bg-gradient-to-br from-brand-50 via-emerald-50/30 to-amber-50/20 py-12 sm:py-20 overflow-hidden">
    <!-- Decorative Floating SVGs/Shapes -->
    <div class="absolute -top-10 -right-10 w-40 h-40 bg-brand-200/40 rounded-full filter blur-2xl"></div>
    <div class="absolute bottom-5 left-5 w-48 h-48 bg-amber-100/40 rounded-full filter blur-3xl"></div>

    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative grid grid-cols-1 lg:grid-cols-12 gap-8 items-center">
      <!-- Text Area -->
      <div class="lg:col-span-7 space-y-6 text-center lg:text-left">
        <span class="inline-flex items-center gap-1.5 px-3 py-1 bg-brand-100 text-brand-800 text-xs sm:text-sm font-semibold rounded-full">
          <i data-lucide="sparkles" class="w-4 h-4"></i>
          100% Organic & Locally Sourced
        </span>
        <h1 class="text-4xl sm:text-5xl lg:text-6xl font-black text-stone-900 tracking-tight leading-[1.1]">
          Fresh food, straight from <span class="text-brand-600 underline decoration-wavy decoration-amber-400">the soil</span> to you.
        </h1>
        <p class="text-stone-600 text-base sm:text-lg max-w-xl mx-auto lg:mx-0">
          We bring farm-fresh organic vegetables, juicy premium fruits, clean dairy, and newly baked artisanal goods directly to your doorstep. Same day delivery guaranteed.
        </p>
        <div class="flex flex-col sm:flex-row gap-3 justify-center lg:justify-start">
          <a href="#shop-now" class="inline-flex items-center justify-center px-6 py-3.5 bg-brand-600 hover:bg-brand-700 text-white font-bold rounded-xl shadow-lg shadow-brand-600/25 transition-all transform hover:-translate-y-0.5">
            Shop Fresh Produce
            <i data-lucide="chevron-right" class="w-5 h-5 ml-2"></i>
          </a>
          <button onclick="toggleAiAssistant()" class="inline-flex items-center justify-center px-6 py-3.5 bg-white hover:bg-stone-50 border border-stone-200 text-stone-700 font-semibold rounded-xl shadow-sm transition-all">
            <i data-lucide="sparkles" class="w-5 h-5 mr-2 text-brand-600"></i>
            Ask Fresh Chef a Recipe
          </button>
        </div>

        <!-- Mini benefits badge row -->
        <div class="pt-4 grid grid-cols-3 gap-4 border-t border-stone-200/60 max-w-md mx-auto lg:mx-0">
          <div class="text-center lg:text-left">
            <div class="text-xl sm:text-2xl font-extrabold text-stone-900">45 Min</div>
            <div class="text-xs text-stone-500">Delivery Time</div>
          </div>
          <div class="text-center lg:text-left">
            <div class="text-xl sm:text-2xl font-extrabold text-stone-900">100%</div>
            <div class="text-xs text-stone-500">Eco Friendly Packaging</div>
          </div>
          <div class="text-center lg:text-left">
            <div class="text-xl sm:text-2xl font-extrabold text-stone-900">50+</div>
            <div class="text-xs text-stone-500">Local Farmers</div>
          </div>
        </div>
      </div>

      <!-- Feature Visual Area -->
      <div class="lg:col-span-5 relative hidden lg:block">
        <div class="relative mx-auto w-80 h-80 bg-brand-100 rounded-[40px] flex items-center justify-center shadow-inner overflow-hidden border border-brand-200/50">
          <!-- Central decorative illustration via SVG/Emojis in an elegant style -->
          <div class="text-[120px] animate-bounce duration-1000 select-none">🥗</div>
          <!-- Surrounding floating indicators -->
          <div class="absolute top-6 left-6 bg-white px-3 py-1.5 rounded-full shadow-md flex items-center gap-1.5 border border-stone-100">
            <span class="text-sm">🥑</span>
            <span class="text-xs font-bold text-stone-700">Always Fresh</span>
          </div>
          <div class="absolute bottom-8 right-4 bg-white px-3 py-1.5 rounded-full shadow-md flex items-center gap-1.5 border border-stone-100">
            <span class="text-sm">🍓</span>
            <span class="text-xs font-bold text-stone-700">Sweet & Organic</span>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- MAIN SHOP SECTION -->
  <main id="shop-now" class="flex-grow max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-10 w-full">

    <!-- Categories & Sort Header -->
    <div class="flex flex-col gap-6 mb-8">
      <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4">
        <div>
          <h2 class="text-2xl sm:text-3xl font-extrabold text-stone-900 tracking-tight">Our Harvest & Pantry</h2>
          <p class="text-stone-500 text-sm mt-1">Hand-picked premium quality products packed sustainably</p>
        </div>

        <!-- Sorting Selector -->
        <div class="flex items-center gap-2 self-start sm:self-auto">
          <label for="sort-select" class="text-xs font-semibold text-stone-500 uppercase tracking-wider">Sort By</label>
          <select id="sort-select" onchange="applySorting()" class="bg-white border border-stone-200 text-stone-700 text-sm rounded-lg py-1.5 px-3 focus:outline-none focus:ring-2 focus:ring-brand-500">
            <option value="featured">Featured</option>
            <option value="price-low">Price: Low to High</option>
            <option value="price-high">Price: High to Low</option>
            <option value="rating">Top Rated</option>
          </select>
        </div>
      </div>

      <!-- Categories Row (Horizontal scroll) -->
      <div class="flex gap-2 overflow-x-auto pb-2 no-scrollbar -mx-4 px-4 sm:mx-0 sm:px-0">
        <button onclick="filterCategory('all')" id="cat-all" class="category-btn px-4 py-2 rounded-full text-sm font-semibold transition-all bg-brand-600 text-white shadow-md shadow-brand-500/10 whitespace-nowrap">
          🌾 All Items
        </button>
        <button onclick="filterCategory('vegetables')" id="cat-vegetables" class="category-btn px-4 py-2 rounded-full text-sm font-semibold transition-all bg-white text-stone-600 hover:bg-stone-100 whitespace-nowrap border border-stone-200">
          🥕 Vegetables
        </button>
        <button onclick="filterCategory('fruits')" id="cat-fruits" class="category-btn px-4 py-2 rounded-full text-sm font-semibold transition-all bg-white text-stone-600 hover:bg-stone-100 whitespace-nowrap border border-stone-200">
          🍓 Fruits
        </button>
        <button onclick="filterCategory('dairy')" id="cat-dairy" class="category-btn px-4 py-2 rounded-full text-sm font-semibold transition-all bg-white text-stone-600 hover:bg-stone-100 whitespace-nowrap border border-stone-200">
          🥛 Dairy & Eggs
        </button>
        <button onclick="filterCategory('bakery')" id="cat-bakery" class="category-btn px-4 py-2 rounded-full text-sm font-semibold transition-all bg-white text-stone-600 hover:bg-stone-100 whitespace-nowrap border border-stone-200">
          🍞 Bakery & Grains
        </button>
        <button onclick="filterCategory('pantry')" id="cat-pantry" class="category-btn px-4 py-2 rounded-full text-sm font-semibold transition-all bg-white text-stone-600 hover:bg-stone-100 whitespace-nowrap border border-stone-200">
          🍯 Honey & Pantry
        </button>
      </div>
    </div>

    <!-- Active Filter Indicator / Empty State Search Notice -->
    <div id="filter-notice" class="hidden text-stone-500 text-sm mb-4"></div>

    <!-- Products Grid -->
    <div id="products-grid" class="grid grid-cols-2 sm:grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-4 sm:gap-6">
      <!-- Populated dynamically via JS -->
    </div>

    <!-- Empty state for no products -->
    <div id="empty-products" class="hidden text-center py-16">
      <div class="text-6xl mb-4">🥑🔍</div>
      <h3 class="text-lg font-bold text-stone-800">No Fresh Goods Match Your Search</h3>
      <p class="text-stone-500 text-sm max-w-xs mx-auto mt-1">Try resetting your category or exploring something delicious like "Apple" or "Milk"!</p>
      <button onclick="resetSearchAndFilter()" class="mt-4 px-4 py-2 bg-brand-600 hover:bg-brand-700 text-white rounded-full text-sm font-bold shadow-md transition-all">
        Show All Items
      </button>
    </div>

  </main>

  <!-- FEATURES PROMO BANNER -->
  <section class="bg-stone-100 py-12 border-t border-stone-200">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 grid grid-cols-1 md:grid-cols-3 gap-8">
      <div class="flex items-start gap-4">
        <div class="w-12 h-12 rounded-xl bg-brand-100 flex items-center justify-center text-brand-700 flex-shrink-0">
          <i data-lucide="truck" class="w-6 h-6"></i>
        </div>
        <div>
          <h3 class="font-bold text-stone-900">Same-Day Ultra Delivery</h3>
          <p class="text-xs sm:text-sm text-stone-500 mt-1">Order before 2 PM and get your fresh groceries delivered to your kitchen counter today!</p>
        </div>
      </div>
      <div class="flex items-start gap-4">
        <div class="w-12 h-12 rounded-xl bg-amber-100 flex items-center justify-center text-amber-700 flex-shrink-0">
          <i data-lucide="shield-check" class="w-6 h-6"></i>
        </div>
        <div>
          <h3 class="font-bold text-stone-900">Verified Quality Guarantee</h3>
          <p class="text-xs sm:text-sm text-stone-500 mt-1">We maintain rigid standards. Not satisfied with any item's freshness? Immediate replacement or full refund.</p>
        </div>
      </div>
      <div class="flex items-start gap-4">
        <div class="w-12 h-12 rounded-xl bg-emerald-100 flex items-center justify-center text-emerald-700 flex-shrink-0">
          <i data-lucide="sprout" class="w-6 h-6"></i>
        </div>
        <div>
          <h3 class="font-bold text-stone-900">Direct Farm Support</h3>
          <p class="text-xs sm:text-sm text-stone-500 mt-1">We cut out intermediate handlers. Over 70% of item values are paid straight to your local family farms.</p>
        </div>
      </div>
    </div>
  </section>

  <!-- FOOTER -->
  <footer class="bg-stone-900 text-stone-400 py-12 border-t border-stone-800">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 grid grid-cols-1 md:grid-cols-4 gap-8">
      <div class="space-y-4">
        <a href="#" class="flex items-center gap-2">
          <div class="w-8 h-8 bg-brand-600 rounded-lg flex items-center justify-center text-white">
            <i data-lucide="leaf" class="w-4 h-4"></i>
          </div>
          <span class="text-lg font-extrabold tracking-tight text-white">
            Fresh<span class="text-brand-500">Mart</span>
          </span>
        </a>
        <p class="text-xs sm:text-sm leading-relaxed">
          Nourishing your life with healthy, organic, sustainable farm-to-table groceries. Let's make green healthy cooking simple.
        </p>
      </div>

      <div>
        <h4 class="text-white text-sm font-bold uppercase tracking-wider mb-3">Fresh Links</h4>
        <ul class="text-xs sm:text-sm space-y-2">
          <li><a href="#" class="hover:text-brand-500 transition-colors">Our Farms</a></li>
          <li><a href="#" class="hover:text-brand-500 transition-colors">Weekly Deals</a></li>
          <li><a href="#" class="hover:text-brand-500 transition-colors">Seasonal Crops</a></li>
          <li><a href="#" class="hover:text-brand-500 transition-colors">Sustainable Logistics</a></li>
        </ul>
      </div>

      <div>
        <h4 class="text-white text-sm font-bold uppercase tracking-wider mb-3">Support</h4>
        <ul class="text-xs sm:text-sm space-y-2">
          <li><a href="#" class="hover:text-brand-500 transition-colors">Delivery Regions</a></li>
          <li><a href="#" class="hover:text-brand-500 transition-colors">Track Fresh Basket</a></li>
          <li><a href="#" class="hover:text-brand-500 transition-colors">Harvest Refunds</a></li>
          <li><a href="#" class="hover:text-brand-500 transition-colors">Contact Grower Care</a></li>
        </ul>
      </div>

      <div>
        <h4 class="text-white text-sm font-bold uppercase tracking-wider mb-3">Stay Healthy</h4>
        <p class="text-xs text-stone-500 leading-normal mb-3">Receive weekly farm harvest newsletters and seasonal discounts!</p>
        <div class="flex">
          <input type="email" placeholder="Your email" class="bg-stone-800 text-white border border-stone-700 text-xs rounded-l-lg py-2 px-3 w-full focus:outline-none focus:ring-1 focus:ring-brand-500">
          <button class="bg-brand-600 hover:bg-brand-700 text-white font-bold text-xs rounded-r-lg px-4 transition-all">Join</button>
        </div>
      </div>
    </div>

    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 mt-12 pt-6 border-t border-stone-800/80 text-center text-xs text-stone-500 flex flex-col sm:flex-row items-center justify-between gap-4">
      <p>&copy; 2026 FreshMart Inc. All Rights Reserved. Nourishing families beautifully.</p>
      <div class="flex gap-4">
        <a href="#" class="hover:underline">Privacy Policy</a>
        <a href="#" class="hover:underline">Terms of Harvest</a>
      </div>
    </div>
  </footer>

  <!-- CART SIDE DRAWER -->
  <div id="cart-drawer" class="fixed inset-0 z-50 overflow-hidden hidden" aria-labelledby="slide-over-title" role="dialog" aria-modal="true">
    <div class="absolute inset-0 overflow-hidden">
      <!-- Overlay Backdrop -->
      <div id="cart-backdrop" onclick="toggleCart()" class="absolute inset-0 bg-stone-900/60 backdrop-blur-xs transition-opacity duration-300 opacity-0"></div>

      <div class="pointer-events-none fixed inset-y-0 right-0 flex max-w-full pl-10">
        <div id="cart-panel" class="pointer-events-auto w-screen max-w-md transform transition-transform duration-300 ease-out translate-x-full bg-white flex flex-col shadow-2xl">
          <!-- Drawer Header -->
          <div class="px-6 py-5 border-b border-stone-100 flex items-center justify-between">
            <h2 class="text-lg font-bold text-stone-900 flex items-center gap-2">
              <i data-lucide="shopping-basket" class="w-5 h-5 text-brand-600"></i>
              Your Shopping Basket
            </h2>
            <button onclick="toggleCart()" class="p-1 hover:bg-stone-100 rounded-lg text-stone-400 hover:text-stone-700 transition-colors">
              <i data-lucide="x" class="w-6 h-6"></i>
            </button>
          </div>

          <!-- Drawer Body / Basket Items -->
          <div class="flex-grow overflow-y-auto px-6 py-4 space-y-4 no-scrollbar" id="cart-items-container">
            <!-- Dynamic Cart Items -->
          </div>

          <!-- Drawer Footer with Pricing & AI Sparkle Hook -->
          <div class="border-t border-stone-100 px-6 py-5 bg-stone-50 space-y-4">
            <!-- AI Recipe Assistant Quick Action -->
            <div id="cart-ai-hook" class="hidden p-3 bg-brand-50 border border-brand-100 rounded-xl flex items-center justify-between gap-3 shadow-inner">
              <div class="flex items-center gap-2.5">
                <div class="w-8 h-8 rounded-lg bg-brand-100 flex items-center justify-center text-brand-700 flex-shrink-0 animate-pulse">
                  <i data-lucide="sparkles" class="w-4 h-4"></i>
                </div>
                <div>
                  <h4 class="text-xs font-bold text-stone-800">Unlock AI Chef Recipes!</h4>
                  <p class="tex
