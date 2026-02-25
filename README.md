<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Harvest Haven | Premium Agricultural Products</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.2/gsap.min.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.2/ScrollTrigger.min.js"></script>
    <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;600;700&family=Inter:wght@300;400;500;600&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        * { margin: 0; padding: 0; box-sizing: border-box; }
        body { font-family: 'Inter', sans-serif; overflow-x: hidden; background: #0f172a; }
        .font-display { font-family: 'Playfair Display', serif; }
        ::-webkit-scrollbar { width: 8px; }
        ::-webkit-scrollbar-track { background: #0f172a; }
        ::-webkit-scrollbar-thumb { background: #10b981; border-radius: 4px; }
        #canvas-container { position: fixed; top: 0; left: 0; width: 100%; height: 100vh; z-index: -1; pointer-events: none; }
        .glass { background: rgba(255, 255, 255, 0.05); backdrop-filter: blur(20px); border: 1px solid rgba(255, 255, 255, 0.1); }
        .glass-dark { background: rgba(15, 23, 42, 0.8); backdrop-filter: blur(20px); border: 1px solid rgba(255, 255, 255, 0.05); }
        @keyframes float { 0%, 100% { transform: translateY(0px) rotate(0deg); } 50% { transform: translateY(-20px) rotate(2deg); } }
        .floating { animation: float 6s ease-in-out infinite; }
        .product-card { transition: all 0.4s cubic-bezier(0.4, 0, 0.2, 1); }
        .product-card:hover { transform: translateY(-10px) scale(1.02); box-shadow: 0 25px 50px -12px rgba(16, 185, 129, 0.25); }
        .cart-sidebar { transform: translateX(100%); transition: transform 0.3s cubic-bezier(0.4, 0, 0.2, 1); }
        .cart-sidebar.open { transform: translateX(0); }
        .nav-link { position: relative; }
        .nav-link::after { content: ''; position: absolute; bottom: -2px; left: 0; width: 0; height: 2px; background: #10b981; transition: width 0.3s ease; }
        .nav-link:hover::after { width: 100%; }
        @keyframes blob { 0%, 100% { border-radius: 60% 40% 30% 70% / 60% 30% 70% 40%; } 50% { border-radius: 30% 60% 70% 40% / 50% 60% 30% 60%; } }
        .blob { animation: blob 8s ease-in-out infinite; }
        .text-gradient { background: linear-gradient(135deg, #10b981 0%, #f59e0b 100%); -webkit-background-clip: text; -webkit-text-fill-color: transparent; background-clip: text; }
        .cursor-dot { width: 8px; height: 8px; background: #10b981; border-radius: 50%; position: fixed; pointer-events: none; z-index: 9999; transition: transform 0.1s; }
        .cursor-outline { width: 40px; height: 40px; border: 2px solid #10b981; border-radius: 50%; position: fixed; pointer-events: none; z-index: 9998; transition: transform 0.15s, opacity 0.15s; }
        .mobile-menu { clip-path: circle(0% at calc(100% - 40px) 40px); transition: clip-path 0.5s ease-in-out; }
        .mobile-menu.open { clip-path: circle(150% at calc(100% - 40px) 40px); }
        .feature-icon { transition: all 0.3s ease; }
        .feature-card:hover .feature-icon { transform: scale(1.1) rotate(5deg); color: #10b981; }
        .btn-shine { position: relative; overflow: hidden; }
        .btn-shine::before { content: ''; position: absolute; top: 0; left: -100%; width: 100%; height: 100%; background: linear-gradient(90deg, transparent, rgba(255,255,255,0.3), transparent); transition: left 0.5s; }
        .btn-shine:hover::before { left: 100%; }
        .organic-shape { position: absolute; filter: blur(80px); opacity: 0.4; z-index: -1; }
        #particles { position: fixed; top: 0; left: 0; width: 100%; height: 100%; pointer-events: none; z-index: 1; }
        html { scroll-behavior: smooth; }
        .reveal { opacity: 0; transform: translateY(30px); transition: all 0.8s ease; }
        .reveal.active { opacity: 1; transform: translateY(0); }
        .img-zoom { overflow: hidden; }
        .img-zoom img { transition: transform 0.5s ease; }
        .img-zoom:hover img { transform: scale(1.1); }
        @keyframes pulse { 0%, 100% { transform: scale(1); } 50% { transform: scale(1.2); } }
        .cart-pulse { animation: pulse 0.3s ease; }
    </style>
</head>
<body class="text-white antialiased">
    <div class="cursor-dot hidden md:block"></div>
    <div class="cursor-outline hidden md:block"></div>
    <div id="canvas-container"></div>
    <canvas id="particles"></canvas>

    <!-- Navigation -->
    <nav class="fixed top-0 w-full z-50 glass-dark transition-all duration-300" id="navbar">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex justify-between items-center h-20">
                <div class="flex items-center space-x-2 cursor-pointer" onclick="window.scrollTo(0,0)">
                    <div class="w-10 h-10 bg-gradient-to-br from-emerald-400 to-amber-400 rounded-full flex items-center justify-center">
                        <i class="fas fa-leaf text-white text-lg"></i>
                    </div>
                    <span class="font-display text-2xl font-bold text-white">Harvest<span class="text-emerald-400">Haven</span></span>
                </div>
                <div class="hidden md:flex items-center space-x-8">
                    <a href="#home" class="nav-link text-sm font-medium text-gray-300 hover:text-white transition">Home</a>
                    <a href="#products" class="nav-link text-sm font-medium text-gray-300 hover:text-white transition">Products</a>
                    <a href="#about" class="nav-link text-sm font-medium text-gray-300 hover:text-white transition">Our Story</a>
                    <a href="#features" class="nav-link text-sm font-medium text-gray-300 hover:text-white transition">Why Us</a>
                    <a href="#contact" class="nav-link text-sm font-medium text-gray-300 hover:text-white transition">Contact</a>
                </div>
                <div class="flex items-center space-x-4">
                    <button onclick="toggleSearch()" class="p-2 text-gray-300 hover:text-white transition"><i class="fas fa-search text-lg"></i></button>
                    <button onclick="toggleCart()" class="p-2 text-gray-300 hover:text-white transition relative">
                        <i class="fas fa-shopping-basket text-lg"></i>
                        <span id="cart-count" class="absolute -top-1 -right-1 w-5 h-5 bg-emerald-500 text-white text-xs rounded-full flex items-center justify-center font-bold">0</span>
                    </button>
                    <button class="hidden md:block px-6 py-2 bg-gradient-to-r from-emerald-500 to-emerald-600 rounded-full text-sm font-semibold hover:shadow-lg hover:shadow-emerald-500/30 transition btn-shine">Shop Now</button>
                    <button onclick="toggleMobileMenu()" class="md:hidden p-2 text-gray-300"><i class="fas fa-bars text-xl"></i></button>
                </div>
            </div>
        </div>
    </nav>

    <!-- Mobile Menu -->
    <div id="mobile-menu" class="mobile-menu fixed inset-0 bg-slate-900 z-40 flex flex-col items-center justify-center space-y-8">
        <button onclick="toggleMobileMenu()" class="absolute top-6 right-6 text-white text-2xl"><i class="fas fa-times"></i></button>
        <a href="#home" onclick="toggleMobileMenu()" class="text-2xl font-display text-white hover:text-emerald-400 transition">Home</a>
        <a href="#products" onclick="toggleMobileMenu()" class="text-2xl font-display text-white hover:text-emerald-400 transition">Products</a>
        <a href="#about" onclick="toggleMobileMenu()" class="text-2xl font-display text-white hover:text-emerald-400 transition">Our Story</a>
        <a href="#features" onclick="toggleMobileMenu()" class="text-2xl font-display text-white hover:text-emerald-400 transition">Why Us</a>
        <a href="#contact" onclick="toggleMobileMenu()" class="text-2xl font-display text-white hover:text-emerald-400 transition">Contact</a>
    </div>

    <!-- Search Overlay -->
    <div id="search-overlay" class="fixed inset-0 bg-black/80 backdrop-blur-sm z-50 hidden opacity-0 transition-opacity duration-300">
        <div class="flex items-center justify-center h-full px-4">
            <div class="w-full max-w-2xl">
                <div class="relative">
                    <input type="text" placeholder="Search for fresh produce..." class="w-full px-6 py-4 bg-white/10 border border-white/20 rounded-full text-white placeholder-gray-400 text-lg focus:outline-none focus:border-emerald-400 transition">
                    <button onclick="toggleSearch()" class="absolute right-4 top-1/2 transform -translate-y-1/2 text-gray-400 hover:text-white"><i class="fas fa-times text-xl"></i></button>
                </div>
            </div>
        </div>
    </div>

    <!-- Cart Sidebar -->
    <div id="cart-sidebar" class="cart-sidebar fixed top-0 right-0 w-full max-w-md h-full bg-slate-900 z-50 shadow-2xl flex flex-col">
        <div class="p-6 border-b border-white/10 flex justify-between items-center">
            <h3 class="font-display text-2xl font-bold">Your Basket</h3>
            <button onclick="toggleCart()" class="text-gray-400 hover:text-white transition"><i class="fas fa-times text-xl"></i></button>
        </div>
        <div id="cart-items" class="flex-1 overflow-y-auto p-6 space-y-4">
            <div class="text-center text-gray-400 py-12">
                <i class="fas fa-shopping-basket text-4xl mb-4 opacity-50"></i>
                <p>Your basket is empty</p>
            </div>
        </div>
        <div class="p-6 border-t border-white/10 bg-slate-800/50">
            <div class="flex justify-between items-center mb-4">
                <span class="text-gray-400">Subtotal</span>
                <span id="cart-total" class="text-2xl font-bold text-emerald-400">$0.00</span>
            </div>
            <button onclick="checkout()" class="w-full py-3 bg-gradient-to-r from-emerald-500 to-emerald-600 rounded-full font-semibold hover:shadow-lg hover:shadow-emerald-500/30 transition btn-shine">Proceed to Checkout</button>
        </div>
    </div>
    <div id="cart-overlay" onclick="toggleCart()" class="fixed inset-0 bg-black/50 backdrop-blur-sm z-40 hidden opacity-0 transition-opacity duration-300"></div>

    <!-- Hero Section -->
    <section id="home" class="relative min-h-screen flex items-center justify-center overflow-hidden pt-20">
        <div class="organic-shape w-96 h-96 bg-emerald-500 rounded-full top-20 -left-48 blob"></div>
        <div class="organic-shape w-64 h-64 bg-amber-500 rounded-full bottom-20 -right-32 blob" style="animation-delay: -4s;"></div>
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
            <div class="grid lg:grid-cols-2 gap-12 items-center">
                <div class="text-center lg:text-left space-y-8 reveal active">
                    <div class="inline-flex items-center space-x-2 px-4 py-2 rounded-full bg-white/5 border border-white/10 text-sm text-emerald-400">
                        <span class="w-2 h-2 bg-emerald-400 rounded-full animate-pulse"></span>
                        <span>100% Organic & Certified</span>
                    </div>
                    <h1 class="font-display text-5xl md:text-7xl font-bold leading-tight">
                        From Our <span class="text-gradient">Fields</span><br>
                        To Your <span class="text-amber-400">Table</span>
                    </h1>
                    <p class="text-lg text-gray-300 max-w-xl mx-auto lg:mx-0">Experience the taste of nature with our premium, sustainably grown agricultural products. Fresh from the farm, delivered with love.</p>
                    <div class="flex flex-col sm:flex-row gap-4 justify-center lg:justify-start">
                        <button onclick="document.getElementById('products').scrollIntoView({behavior: 'smooth'})" class="px-8 py-4 bg-gradient-to-r from-emerald-500 to-emerald-600 rounded-full font-semibold text-lg hover:shadow-lg hover:shadow-emerald-500/30 transition transform hover:scale-105 btn-shine">Explore Products</button>
                        <button onclick="document.getElementById('about').scrollIntoView({behavior: 'smooth'})" class=
