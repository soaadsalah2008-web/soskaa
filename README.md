```html
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>متجر 𝓼𝓸𝓼𝓴𝓪𝓪 | عالم الجمال واللطافة 🐾</title>

    <!-- خطوط عربية عصرية وناعمة -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;500;600;700;800&family=Tajawal:wght@400;500;700;800&display=swap" rel="stylesheet">

    <!-- مكتبة Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>

    <!-- أيقونات Lucide -->
    <script src="https://unpkg.com/lucide@latest"></script>

    <!-- إعدادات ألوان متجر soskaa الوردية -->
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Cairo', 'Tajawal', 'sans-serif'],
                    },
                    colors: {
                        pinky: {
                            50: '#FFF5F8',
                            100: '#FFE4EE',
                            200: '#FFC6DC',
                            300: '#FF9EC2',
                            400: '#FF8FB1',
                            500: '#FF6B9D',
                            600: '#E84A7F',
                            700: '#C92F64',
                        }
                    }
                }
            }
        }
    </script>

    <style>
        body {
            background-color: #FFF5F8;
            color: #4A2535;
            -webkit-tap-highlight-color: transparent;
        }

        ::-webkit-scrollbar {
            width: 5px;
            height: 5px;
        }
        ::-webkit-scrollbar-track {
            background: #FFF5F8;
        }
        ::-webkit-scrollbar-thumb {
            background: #FFC6DC;
            border-radius: 9999px;
        }

        /* أزرار دائرية بتصميم أذني القطة الكيوت 🐾 */
        .cat-btn {
            position: relative;
            border-radius: 9999px !important;
            transition: transform 0.2s cubic-bezier(0.34, 1.56, 0.64, 1), background-color 0.2s ease, box-shadow 0.2s ease;
            overflow: visible !important;
            cursor: pointer;
            user-select: none;
        }
        .cat-btn:hover {
            transform: translateY(-2px) scale(1.015);
        }
        .cat-btn:active {
            transform: scale(0.96);
        }

        .cat-ears::before,
        .cat-ears::after {
            content: '';
            position: absolute;
            top: -7px;
            width: 14px;
            height: 14px;
            background: inherit;
            border-radius: 4px 12px 0 0;
            z-index: 0;
            pointer-events: none;
            transition: transform 0.2s ease;
        }
        .cat-ears::before {
            right: 18px;
            transform: rotate(-18deg);
        }
        .cat-ears::after {
            left: 18px;
            transform: rotate(18deg) scaleX(-1);
        }
        .cat-ears:hover::before {
            transform: rotate(-24deg) translateY(-2px);
        }
        .cat-ears:hover::after {
            transform: rotate(24deg) scaleX(-1) translateY(-2px);
        }

        .fade-up {
            animation: fadeUp 0.25s ease-out forwards;
        }
        @keyframes fadeUp {
            from { opacity: 0; transform: translateY(8px); }
            to { opacity: 1; transform: translateY(0); }
        }

        .chat-pink-bg {
            background-color: #FFF9FB;
            background-image: radial-gradient(#FFC6DC 0.85px, transparent 0.85px);
            background-size: 18px 18px;
        }
    </style>
</head>
<body class="min-h-screen flex flex-col pb-24">

    <!-- حاوية الإشعارات البصرية المنبثقة -->
    <div id="toast-box" class="fixed top-4 left-1/2 -translate-x-1/2 z-[120] flex flex-col gap-2 w-[92%] max-w-sm pointer-events-none"></div>

    <!-- ========================================================= -->
    <!-- الشريط العلوي الموحد (Top Bar) -->
    <!-- ========================================================= -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-pinky-100 px-4 py-3 shadow-sm">
        <div class="max-w-3xl mx-auto flex items-center justify-between gap-2">
            <!-- شعار المتجر -->
            <div id="brand-logo-btn" class="flex items-center gap-2.5 cursor-pointer select-none">
                <div class="w-10 h-10 rounded-full bg-gradient-to-tr from-pinky-500 to-pinky-300 flex items-center justify-center text-white shadow-md shadow-pinky-500/20 text-lg">
                    🐱
                </div>
                <div>
                    <h1 class="text-xl font-extrabold text-pinky-600 tracking-wide leading-none">𝓼𝓸𝓼𝓴𝓪𝓪</h1>
                    <span id="header-user-badge" class="text-[11px] font-bold text-pinky-400 block mt-0.5">أهلاً بكِ في متجرنا 🐾</span>
                </div>
            </div>

            <!-- أزرار الهيدر: السحابة + السلة + الدخول/الخروج -->
            <div class="flex items-center gap-2">
                <button type="button" id="top-cloud-btn" title="إعدادات السحابة و Firebase" class="w-9 h-9 rounded-full bg-pinky-50 text-pinky-500 hover:bg-pinky-100 flex items-center justify-center transition relative cursor-pointer">
                    <i data-lucide="cloud" class="w-4 h-4"></i>
                    <span id="cloud-status-dot" class="w-2.5 h-2.5 rounded-full bg-emerald-400 border-2 border-white absolute -top-0.5 -right-0.5"></span>
                </button>

                <button type="button" id="top-cart-btn" class="relative px-3.5 py-2 rounded-full bg-pinky-100 text-pinky-600 font-bold text-xs flex items-center gap-1.5 hover:bg-pinky-200 transition cursor-pointer">
                    <span>🐾</span>
                    <span>السلة</span>
                    <span id="cart-count-badge" class="bg-pinky-500 text-white text-[10px] font-extrabold px-1.5 py-0.5 rounded-full">0</span>
                </button>

                <button type="button" id="auth-action-btn" class="px-3.5 py-2 rounded-full bg-pinky-500 text-white font-bold text-xs flex items-center gap-1.5 shadow-sm shadow-pinky-500/20 hover:bg-pinky-600 transition cursor-pointer">
                    <i id="auth-action-icon" data-lucide="log-in" class="w-3.5 h-3.5"></i>
                    <span id="auth-action-text">دخول</span>
                </button>
            </div>
        </div>
    </header>

    <!-- ========================================================= -->
    <!-- المحتوى الرئيسي للتطبيق -->
    <!-- ========================================================= -->
    <main class="flex-1 w-full max-w-3xl mx-auto px-4 pt-5">

        <!-- 1. شاشة تسجيل الدخول الأولية -->
        <section id="view-login" class="fade-up max-w-md mx-auto py-3">
            <div class="bg-white rounded-[32px] p-6 sm:p-8 shadow-xl shadow-pinky-500/10 border border-pinky-100 text-center">
                <div class="w-20 h-20 rounded-full bg-pinky-100 mx-auto flex items-center justify-center text-4xl mb-3 shadow-inner">
                    😻
                </div>
                <h2 class="text-2xl font-extrabold text-pinky-600">متجر 𝓼𝓸𝓼𝓴𝓪𝓪</h2>
                <p class="text-xs text-pinky-400 font-semibold mt-1 mb-5">اختاري نوع الحساب للدخول بسهولة 🐾</p>

                <!-- تبويبات اختيار الدور: عميل / موظف / مدير -->
                <div class="grid grid-cols-3 gap-2 bg-pinky-50 p-1.5 rounded-full mb-6 border border-pinky-100" role="tablist">
                    <button type="button" id="role-tab-customer" data-role="customer" class="role-tab-btn py-2.5 rounded-full text-xs font-extrabold bg-pinky-500 text-white shadow-sm transition cursor-pointer">
                        🛍️ عميل
                    </button>
                    <button type="button" id="role-tab-employee" data-role="employee" class="role-tab-btn py-2.5 rounded-full text-xs font-extrabold text-pinky-600 hover:bg-pinky-100 transition cursor-pointer">
                        👩‍💼 موظف
                    </button>
                    <button type="button" id="role-tab-admin" data-role="admin" class="role-tab-btn py-2.5 rounded-full text-xs font-extrabold text-pinky-600 hover:bg-pinky-100 transition cursor-pointer">
                        👑 مدير
                    </button>
                </div>

                <!-- نموذج دخول العميل -->
                <form id="form-login-customer" class="space-y-4 text-right">
                    <div>
                        <label for="cust-login-name" class="block text-xs font-bold text-pinky-700 mb-1.5 pr-2">الاسم الثلاثي *</label>
                        <input type="text" id="cust-login-name" required placeholder="مثال: سلمى أحمد محمود" class="w-full px-4 py-3 rounded-full bg-pinky-50/70 border border-pinky-200 text-sm focus:outline-none focus:ring-2 focus:ring-pinky-400 focus:bg-white transition">
                    </div>
                    <div>
                        <label for="cust-login-phone" class="block text-xs font-bold text-pinky-700 mb-1.5 pr-2">رقم الموبايل *</label>
                        <input type="tel" id="cust-login-phone" required placeholder="01XXXXXXXXX" class="w-full px-4 py-3 rounded-full bg-pinky-50/70 border border-pinky-200 text-sm focus:outline-none focus:ring-2 focus:ring-pinky-400 focus:bg-white transition">
                    </div>
                    <div class="pt-3">
                        <button type="submit" id="btn-submit-customer" class="cat-btn cat-ears w-full py-3.5 bg-gradient-to-r from-pinky-500 to-pinky-400 text-white font-extrabold text-sm shadow-lg shadow-pinky-500/30 flex items-center justify-center gap-2">
                            <span class="relative z-10">دخول المتجر</span>
                            <span class="relative z-10">🐾</span>
                        </button>
                    </div>
                    <div class="text-center pt-2">
                        <button type="button" id="btn-browse-guest" class="text-xs font-bold text-pinky-500 hover:text-pinky-700 underline cursor-pointer py-1 px-2">
                            تصفح كزائر ✨
                        </button>
                    </div>
                </form>

                <!-- نموذج دخول الموظف -->
                <form id="form-login-employee" class="hidden space-y-4 text-right">
                    <div>
                        <label for="emp-login-name" class="block text-xs font-bold text-pinky-700 mb-1.5 pr-2">الاسم الثلاثي *</label>
                        <input type="text" id="emp-login-name" required placeholder="اكتبي اسمك الثلاثي المسجل" class="w-full px-4 py-3 rounded-full bg-pinky-50/70 border border-pinky-200 text-sm focus:outline-none focus:ring-2 focus:ring-pinky-400 focus:bg-white transition">
                    </div>
                    <div>
                        <label for="emp-login-code" class="block text-xs font-bold text-pinky-700 mb-1.5 pr-2">كود الدخول *</label>
                        <input type="password" id="emp-login-code" required placeholder="أدخلي كود الموظف" class="w-full px-4 py-3 rounded-full bg-pinky-50/70 border border-pinky-200 text-sm focus:outline-none focus:ring-2 focus:ring-pinky-400 focus:bg-white transition">
                    </div>
                    <div class="pt-3">
                        <button type="submit" id="btn-submit-employee" class="cat-btn cat-ears w-full py-3.5 bg-gradient-to-r from-pinky-500 to-pinky-400 text-white font-extrabold text-sm shadow-lg shadow-pinky-500/30 flex items-center justify-center gap-2">
                            <span class="relative z-10">دخول لوحة الموظف</span>
                            <span class="relative z-10">🐾</span>
                        </button>
                    </div>
                </form>

                <!-- نموذج دخول المدير -->
                <form id="form-login-admin" class="hidden space-y-4 text-right">
                    <div class="bg-pinky-50 p-3 rounded-2xl text-center border border-pinky-100">
                        <span class="text-xs font-bold text-pinky-600">مرحباً أستاذة سعاد صلاح 👑</span>
                    </div>
                    <div>
                        <label for="admin-login-pass" class="block text-xs font-bold text-pinky-700 mb-1.5 pr-2">كلمة المرور *</label>
                        <input type="password" id="admin-login-pass" required placeholder="أدخلي كلمة مرور المدير" class="w-full px-4 py-3 rounded-full bg-pinky-50/70 border border-pinky-200 text-sm focus:outline-none focus:ring-2 focus:ring-pinky-400 focus:bg-white transition">
                    </div>
                    <div class="pt-3">
                        <button type="submit" id="btn-submit-admin" class="cat-btn cat-ears w-full py-3.5 bg-gradient-to-r from-pinky-600 to-pinky-500 text-white font-extrabold text-sm shadow-lg shadow-pinky-500/30 flex items-center justify-center gap-2">
                            <span class="relative z-10">دخول لوحة المدير</span>
                            <span class="relative z-10">🐾</span>
                        </button>
                    </div>
                </form>
            </div>
        </section>

        <!-- 2. الصفحة الرئيسية للمتجر (المنتجات والخصومات) -->
        <section id="view-home" class="hidden fade-up space-y-5">
            <div class="bg-gradient-to-l from-pinky-500 via-pinky-400 to-pinky-300 rounded-[28px] p-6 text-white shadow-lg shadow-pinky-500/20 relative overflow-hidden">
                <div class="relative z-10 max-w-md">
                    <span class="inline-block bg-white/25 backdrop-blur-sm px-3 py-1 rounded-full text-xs font-bold mb-2">✨ تشكيلة 𝓼𝓸𝓼𝓴𝓪𝓪 المميزة</span>
                    <h2 class="text-2xl sm:text-3xl font-extrabold leading-snug mb-1">دلّلي نفسك بأجمل المنتجات والعروض!</h2>
                    <p class="text-xs sm:text-sm text-pinky-50 font-medium mb-4">خصومات حصرية وتوصيل سريع لحد باب بيتك 🐾</p>
                    <button type="button" id="hero-discounts-btn" class="cat-btn px-5 py-2.5 bg-white text-pinky-600 font-extrabold text-xs shadow-md flex items-center gap-1.5">
                        <span>تصفحي الخصومات الآن</span>
                        <span>🎁</span>
                    </button>
                </div>
                <div class="absolute -left-4 -bottom-4 text-8xl opacity-25 select-none pointer-events-none">🐾</div>
            </div>

            <div class="space-y-3">
                <div class="relative">
                    <i data-lucide="search" class="w-4 h-4 text-pinky-400 absolute right-4 top-1/2 -translate-y-1/2"></i>
                    <input type="text" id="store-search-input" placeholder="ابحثي عن منتج في 𝓼𝓸𝓼𝓴𝓪𝓪..." class="w-full pr-11 pl-4 py-3 rounded-full bg-white border border-pinky-200 text-sm shadow-sm focus:outline-none focus:ring-2 focus:ring-pinky-400">
                </div>

                <div class="flex items-center gap-2 overflow-x-auto pb-1">
                    <button type="button" id="store-filter-all" data-filter="all" class="store-filter-btn cat-btn px-5 py-2 bg-pinky-500 text-white text-xs font-extrabold shadow-sm flex-shrink-0">
                        🐾 كل المنتجات
                    </button>
                    <button type="button" id="store-filter-discounts" data-filter="discounts" class="store-filter-btn cat-btn px-5 py-2 bg-white text-pinky-600 border border-pinky-200 text-xs font-extrabold flex-shrink-0">
                        🔥 العروض والخصومات
                    </button>
                </div>
            </div>

            <div id="store-products-grid" class="grid grid-cols-1 sm:grid-cols-2 gap-4"></div>
        </section>

        <!-- 3. سلة المشتريات وإتمام الطلب -->
        <section id="view-cart" class="hidden fade-up space-y-5">
            <div class="flex items-center justify-between">
                <h2 class="text-xl font-extrabold text-pinky-700 flex items-center gap-2">
                    <span>🛍️</span>
                    <span>سلة مشترياتك</span>
                </h2>
                <button type="button" id="cart-continue-shopping-btn" class="text-xs font-bold text-pinky-500 hover:underline cursor-pointer">
                    + إضافة منتجات أخرى
                </button>
            </div>

            <div id="cart-items-container" class="space-y-3"></div>

            <div id="cart-checkout-box" class="hidden bg-white rounded-[28px] p-5 border border-pinky-100 shadow-sm space-y-4">
                <div class="flex items-center justify-between border-b border-pinky-100 pb-3">
                    <span class="text-sm font-bold text-pinky-700">الإجمالي النهائي:</span>
                    <span id="cart-total-price" class="text-xl font-extrabold text-pinky-600">0 ج.م</span>
                </div>

                <div class="space-y-3">
                    <div>
                        <label for="checkout-address" class="block text-xs font-bold text-pinky-700 mb-1 pr-2">عنوان التوصيل بالتفصيل *</label>
                        <input type="text" id="checkout-address" placeholder="المحافظة - المنطقة - اسم الشارع - رقم العقار" class="w-full px-4 py-3 rounded-full bg-pinky-50/70 border border-pinky-200 text-sm focus:outline-none focus:ring-2 focus:ring-pinky-400">
                    </div>
                    <div>
                        <label for="checkout-notes" class="block text-xs font-bold text-pinky-700 mb-1 pr-2">ملاحظات إضافية (اختياري)</label>
                        <input type="text" id="checkout-notes" placeholder="أي تفاصيل إضافية تودين إضافتها للطلب..." class="w-full px-4 py-3 rounded-full bg-pinky-50/70 border border-pinky-200 text-sm focus:outline-none focus:ring-2 focus:ring-pinky-400">
                    </div>
                </div>

                <button type="button" id="btn-submit-order" class="cat-btn cat-ears w-full py-3.5 bg-gradient-to-r from-pinky-500 to-pinky-400 text-white font-extrabold text-sm shadow-lg shadow-pinky-500/30 flex items-center justify-center gap-2 mt-2">
                    <span class="relative z-10">تأكيد وإرسال الطلب الآن</span>
                    <span class="relative z-10">🐾</span>
                </button>
            </div>
        </section>

        <!-- 4. طلباتي -->
        <section id="view-my-orders" class="hidden fade-up space-y-4">
            <h2 class="text-xl font-extrabold text-pinky-700 flex items-center gap-2">
                <span>📦</span>
                <span>طلباتي السابقة والحالية</span>
            </h2>
            <div id="customer-orders-list" class="space-y-3"></div>
        </section>

        <!-- 5. الشات (العميل مع الإدارة / الموظف مع المدير) -->
        <section id="view-chat" class="hidden fade-up">
            <div class="bg-white rounded-[28px] border border-pinky-100 shadow-sm overflow-hidden flex flex-col h-[calc(100vh-185px)] min-h-[420px]">
                <div class="bg-gradient-to-r from-pinky-500 to-pinky-400 px-5 py-3.5 text-white flex items-center justify-between">
                    <div class="flex items-center gap-3">
                        <div class="w-10 h-10 rounded-full bg-white/20 flex items-center justify-center text-xl">
                            🐱
                        </div>
                        <div>
                            <h3 id="single-chat-title" class="font-extrabold text-sm">محادثة إدارة متجر 𝓼𝓸𝓼𝓴𝓪𝓪</h3>
                            <p id="single-chat-subtitle" class="text-[11px] text-pinky-100">متواجدون للرد على استفساراتك 🐾</p>
                        </div>
                    </div>
                </div>

                <div id="single-chat-messages" class="flex-1 overflow-y-auto p-4 space-y-3 chat-pink-bg"></div>

                <form id="form-single-chat" class="p-3 bg-white border-t border-pinky-100 flex items-center gap-2">
                    <input type="text" id="single-chat-input" placeholder="اكتبي رسالتك هنا..." autocomplete="off" class="flex-1 px-4 py-2.5 rounded-full bg-pinky-50 border border-pinky-200 text-sm focus:outline-none focus:ring-2 focus:ring-pinky-400">
                    <button type="submit" class="cat-btn px-5 py-2.5 bg-pinky-500 text-white font-bold text-xs flex items-center gap-1 shadow-sm">
                        <span>إرسال</span>
                        <span>🐾</span>
                    </button>
                </form>
            </div>
        </section>

        <!-- 6. لوحة الموظف -->
        <section id="view-employee" class="hidden fade-up space-y-5">
            <div class="bg-gradient-to-l from-pinky-500 to-pinky-400 rounded-[28px] p-5 text-white shadow-md">
                <div class="flex items-center justify-between mb-4">
                    <div>
                        <span class="text-xs bg-white/20 px-3 py-1 rounded-full font-bold">لوحة الموظف 👩‍💼</span>
                        <h2 id="emp-dash-name" class="text-xl font-extrabold mt-1">اسم الموظف</h2>
                    </div>
                    <div class="text-3xl">🐾</div>
                </div>
                <div class="grid grid-cols-2 gap-3">
                    <div class="bg-white/15 backdrop-blur-sm rounded-2xl p-3 text-center">
                        <span class="text-xs text-pinky-100 block">الأوردرات المنجزة</span>
                        <span id="emp-dash-orders-count" class="text-2xl font-extrabold">0</span>
                    </div>
                    <div class="bg-white/15 backdrop-blur-sm rounded-2xl p-3 text-center">
                        <span class="text-xs text-pinky-100 block">إجمالي مبيعاتي</span>
                        <span id="emp-dash-sales-total" class="text-2xl font-extrabold">0 ج.م</span>
                    </div>
                </div>
            </div>

            <div class="grid grid-cols-2 gap-2.5">
                <button type="button" id="emp-sub-orders" class="cat-btn py-3 bg-pinky-500 text-white font-extrabold text-xs shadow-sm">
                    📦 متابعة وتأكيد الطلبات
                </button>
                <button type="button" id="emp-open-chat-btn" class="cat-btn py-3 bg-white text-pinky-600 border border-pinky-200 font-extrabold text-xs relative">
                    💬 شات خاص مع المدير
                </button>
            </div>

            <div id="emp-orders-container" class="space-y-3"></div>
        </section>

        <!-- 7. لوحة تحكم المدير (سعاد صلاح) -->
        <section id="view-admin" class="hidden fade-up space-y-5">
            <div class="bg-white rounded-[28px] p-5 border border-pinky-100 shadow-sm">
                <div class="flex items-center justify-between mb-4">
                    <div>
                        <span class="text-xs font-bold text-pinky-500 bg-pinky-50 px-3 py-1 rounded-full">👑 الإدارة العامة</span>
                        <h2 class="text-xl font-extrabold text-pinky-700 mt-1">أهلاً أستاذة سعاد صلاح</h2>
                    </div>
                    <div class="w-12 h-12 rounded-full bg-pinky-100 flex items-center justify-center text-2xl">
                        😻
                    </div>
                </div>

                <div class="space-y-2">
                    <button type="button" id="admin-menu-products" data-section="products" class="admin-menu-btn w-full p-3.5 rounded-full bg-pinky-500 text-white font-extrabold text-xs flex items-center justify-between px-5 shadow-sm transition cursor-pointer">
                        <span class="flex items-center gap-2"><span>🎀</span> إدارة المنتجات والخصومات ورفع الصور</span>
                        <span>🐾</span>
                    </button>

                    <button type="button" id="admin-menu-orders" data-section="orders" class="admin-menu-btn w-full p-3.5 rounded-full bg-pinky-50 text-pinky-700 hover:bg-pinky-100 font-extrabold text-xs flex items-center justify-between px-5 transition cursor-pointer">
                        <span class="flex items-center gap-2"><span>📦</span> إدارة وتأكيد طلبات العملاء</span>
                        <span id="admin-pending-orders-badge" class="bg-pinky-500 text-white px-2.5 py-0.5 rounded-full text-[11px]">0</span>
                    </button>

                    <button type="button" id="admin-menu-employees" data-section="employees" class="admin-menu-btn w-full p-3.5 rounded-full bg-pinky-50 text-pinky-700 hover:bg-pinky-100 font-extrabold text-xs flex items-center justify-between px-5 transition cursor-pointer">
                        <span class="flex items-center gap-2"><span>👩‍💼</span> إدارة الموظفين ومتابعة شغلهم وأكوادهم</span>
                        <span id="admin-emp-count-badge" class="bg-pinky-200 text-pinky-700 px-2.5 py-0.5 rounded-full text-[11px]">0</span>
                    </button>

                    <button type="button" id="admin-menu-customers" data-section="customers" class="admin-menu-btn w-full p-3.5 rounded-full bg-pinky-50 text-pinky-700 hover:bg-pinky-100 font-extrabold text-xs flex items-center justify-between px-5 transition cursor-pointer">
                        <span class="flex items-center gap-2"><span>👥</span> العملاء المسجلين والشات معهم</span>
                        <span id="admin-cust-count-badge" class="bg-pinky-200 text-pinky-700 px-2.5 py-0.5 rounded-full text-[11px]">0</span>
                    </button>

                    <button type="button" id="admin-menu-chats" data-section="chats" class="admin-menu-btn w-full p-3.5 rounded-full bg-pinky-50 text-pinky-700 hover:bg-pinky-100 font-extrabold text-xs flex items-center justify-between px-5 transition cursor-pointer">
                        <span class="flex items-center gap-2"><span>💬</span> مركز الرسائل (شات الموظفين والعملاء)</span>
                        <span id="admin-unread-chats-badge" class="hidden bg-rose-500 text-white px-2.5 py-0.5 rounded-full text-[11px]">جديد</span>
                    </button>
                </div>
            </div>

            <!-- قسم المنتجات -->
            <div id="admin-sec-products" class="space-y-4">
                <div class="bg-white rounded-[28px] p-5 border border-pinky-100 shadow-sm">
                    <h3 class="font-extrabold text-base text-pinky-700 mb-4 flex items-center gap-2">
                        <span>✨</span>
                        <span>إضافة منتج جديد للمتجر</span>
                    </h3>
                    <form id="form-add-product" class="space-y-3">
                        <div>
                            <label for="prod-name" class="block text-xs font-bold text-pinky-700 mb-1 pr-2">اسم المنتج *</label>
                            <input type="text" id="prod-name" required placeholder="مثال: طقم عناية بالبشرة وردي" class="w-full px-4 py-2.5 rounded-full bg-pinky-50 border border-pinky-200 text-sm focus:outline-none focus:ring-2 focus:ring-pinky-400">
                        </div>

                        <div>
                            <label for="prod-details" class="block text-xs font-bold text-pinky-700 mb-1 pr-2">تفاصيل المنتج *</label>
                            <textarea id="prod-details" required rows="2" placeholder="اكتبي وصف وتفاصيل المنتج هنا..." class="w-full px-4 py-2.5 rounded-2xl bg-pinky-50 border border-pinky-200 text-sm focus:outline-none focus:ring-2 focus:ring-pinky-400"></textarea>
                        </div>

                        <div class="grid grid-cols-2 gap-3">
                            <div>
                                <label for="prod-price" class="block text-xs font-bold text-pinky-700 mb-1 pr-2">السعر الأساسي (ج.م) *</label>
                                <input type="number" id="prod-price" required min="1" placeholder="250" class="w-full px-4 py-2.5 rounded-full bg-pinky-50 border border-pinky-200 text-sm focus:outline-none focus:ring-2 focus:ring-pinky-400">
                            </div>
                            <div>
                                <label for="prod-discount-price" class="block text-xs font-bold text-pinky-700 mb-1 pr-2">السعر بعد الخصم (اختياري)</label>
                                <input type="number" id="prod-discount-price" min="0" placeholder="199" class="w-full px-4 py-2.5 rounded-full bg-pinky-50 border border-pinky-200 text-sm focus:outline-none focus:ring-2 focus:ring-pinky-400">
                            </div>
                        </div>

                        <div>
                            <label for="prod-image-url" class="block text-xs font-bold text-pinky-700 mb-1 pr-2">صورة المنتج (رفع من جهازك أو رابط صورة) *</label>
                            <div class="flex flex-col sm:flex-row gap-2">
                                <input type="text" id="prod-image-url" required placeholder="https://example.com/image.jpg أو ارفعي من جهازك" class="flex-1 px-4 py-2.5 rounded-full bg-pinky-50 border border-pinky-200 text-sm focus:outline-none focus:ring-2 focus:ring-pinky-400">
                                <label for="prod-image-file" class="cat-btn px-4 py-2.5 bg-pinky-100 hover:bg-pinky-200 text-pinky-700 font-extrabold text-xs flex items-center justify-center gap-1.5 cursor-pointer flex-shrink-0 border border-pinky-200">
                                    <span>📷</span>
                                    <span>رفع من الجهاز</span>
                                </label>
                                <input type="file" id="prod-image-file" accept="image/*" class="hidden">
                            </div>
                        </div>

                        <div id="prod-image-preview-box" class="hidden bg-pinky-50 rounded-2xl p-3 border border-pinky-200 text-center">
                            <span class="text-[11px] font-bold text-pinky-500 block mb-2">معاينة صورة المنتج:</span>
                            <img id="prod-image-preview" src="" alt="معاينة" class="w-32 h-32 object-cover rounded-2xl mx-auto shadow-sm border-2 border-white">
                        </div>

                        <div class="pt-2">
                            <button type="submit" class="cat-btn cat-ears w-full py-3 bg-pinky-500 text-white font-extrabold text-sm shadow-md flex items-center justify-center gap-2">
                                <span class="relative z-10">رفع ونشر المنتج الآن</span>
                                <span class="relative z-10">🐾</span>
                            </button>
                        </div>
                    </form>
                </div>

                <div class="space-y-3">
                    <h3 class="font-extrabold text-sm text-pinky-700 px-2">المنتجات المعروضة حالياً:</h3>
                    <div id="admin-products-list" class="space-y-3"></div>
                </div>
            </div>

            <!-- قسم الطلبات -->
            <div id="admin-sec-orders" class="hidden space-y-3">
                <h3 class="font-extrabold text-base text-pinky-700 px-2">📦 جميع طلبات العملاء:</h3>
                <div id="admin-orders-list" class="space-y-3"></div>
            </div>

            <!-- قسم الموظفين -->
            <div id="admin-sec-employees" class="hidden space-y-4">
                <div class="flex items-center justify-between px-1">
                    <h3 class="font-extrabold text-base text-pinky-700">👩‍💼 فريق العمل والموظفين</h3>
                    <button type="button" id="btn-open-add-employee" class="cat-btn px-4 py-2.5 bg-pinky-500 text-white font-extrabold text-xs shadow-sm flex items-center gap-1.5">
                        <span>+ إضافة موظف</span>
                        <span>🐾</span>
                    </button>
                </div>
                <div id="admin-employees-list" class="space-y-3"></div>
            </div>

            <!-- قسم العملاء -->
            <div id="admin-sec-customers" class="hidden space-y-3">
                <h3 class="font-extrabold text-base text-pinky-700 px-2">👥 العملاء المسجلين في المتجر:</h3>
                <div id="admin-customers-list" class="space-y-3"></div>
            </div>

            <!-- قسم مركز الشات للمدير -->
            <div id="admin-sec-chats" class="hidden space-y-3">
                <div class="bg-white rounded-[28px] border border-pinky-100 shadow-sm overflow-hidden">
                    <div class="p-4 bg-pinky-50 border-b border-pinky-100 space-y-2">
                        <label for="admin-chat-target-select" class="block text-xs font-extrabold text-pinky-700">اختاري الشخص للمحادثة الخاصة:</label>
                        <select id="admin-chat-target-select" class="w-full px-4 py-2.5 rounded-full bg-white border border-pinky-200 text-xs font-bold text-pinky-700 focus:outline-none">
                            <option value="">-- اختاري موظف أو عميل لبدء الشات --</option>
                        </select>
                    </div>

                    <div id="admin-chat-messages" class="h-80 overflow-y-auto p-4 space-y-3 chat-pink-bg">
                        <div class="text-center text-xs text-pinky-400 py-10">اختاري موظفاً أو عميلاً من القائمة بالأعلى لعرض المحادثة الخاصة 🐾</div>
                    </div>

                    <form id="form-admin-chat" class="p-3 bg-white border-t border-pinky-100 flex items-center gap-2">
                        <input type="text" id="admin-chat-input" placeholder="اكتبي رسالتك هنا..." autocomplete="off" class="flex-1 px-4 py-2.5 rounded-full bg-pinky-50 border border-pinky-200 text-sm focus:outline-none">
                        <button type="submit" class="cat-btn px-5 py-2.5 bg-pinky-500 text-white font-bold text-xs flex items-center gap-1">
                            <span>إرسال</span>
                            <span>🐾</span>
                        </button>
                    </form>
                </div>
            </div>
        </section>

    </main>

    <!-- ========================================================= -->
    <!-- شريط التنقل السفلي (Bottom Navigation) -->
    <!-- ========================================================= -->
    <nav id="bottom-nav" class="fixed bottom-0 inset-x-0 z-40 bg-white/95 backdrop-blur-md border-t border-pinky-100 px-2 py-2 shadow-[0_-4px_20px_rgba(255,107,157,0.08)]">
        <div class="max-w-md mx-auto flex items-center justify-around">
            <button type="button" id="bnav-home" data-nav="home" class="bnav-btn flex flex-col items-center gap-0.5 px-3 py-1.5 rounded-full text-pinky-600 bg-pinky-50 font-extrabold text-[11px] transition cursor-pointer">
                <span class="text-lg">🏠</span>
                <span>المتجر</span>
            </button>

            <button type="button" id="bnav-cart" data-nav="cart" class="bnav-btn flex flex-col items-center gap-0.5 px-3 py-1.5 rounded-full text-pinky-400 font-bold text-[11px] transition relative cursor-pointer">
                <span class="text-lg">🛍️</span>
                <span>السلة</span>
                <span id="bnav-cart-dot" class="hidden w-2 h-2 rounded-full bg-pinky-500 absolute top-1.5 right-3"></span>
            </button>

            <button type="button" id="bnav-my-orders" data-nav="my-orders" class="bnav-btn flex flex-col items-center gap-0.5 px-3 py-1.5 rounded-full text-pinky-400 font-bold text-[11px] transition cursor-pointer">
                <span class="text-lg">📦</span>
                <span>طلباتي</span>
            </button>

            <button type="button" id="bnav-chat" data-nav="chat" class="bnav-btn flex flex-col items-center gap-0.5 px-3 py-1.5 rounded-full text-pinky-400 font-bold text-[11px] transition relative cursor-pointer">
                <span class="text-lg">💬</span>
                <span>الشات</span>
            </button>

            <button type="button" id="bnav-dashboard" data-nav="dashboard" class="hidden bnav-btn flex flex-col items-center gap-0.5 px-3 py-1.5 rounded-full text-pinky-400 font-bold text-[11px] transition cursor-pointer">
                <span class="text-lg">👑</span>
                <span id="bnav-dashboard-label">الإدارة</span>
            </button>
        </div>
    </nav>

    <!-- ========================================================= -->
    <!-- النوافذ المنبثقة (Modals) -->
    <!-- ========================================================= -->

    <!-- نافذة إضافة موظف -->
    <div id="modal-add-employee" class="fixed inset-0 bg-pinky-900/40 backdrop-blur-sm z-50 hidden items-center justify-center p-4">
        <div class="bg-white rounded-[32px] max-w-md w-full p-6 shadow-2xl border border-pinky-100 fade-up">
            <div class="flex items-center justify-between pb-3 border-b border-pinky-100">
                <h3 class="font-extrabold text-lg text-pinky-700 flex items-center gap-2">
                    <span>👩‍💼</span>
                    <span>إضافة موظف جديد</span>
                </h3>
                <button type="button" data-close-modal="modal-add-employee" class="close-modal-btn w-8 h-8 rounded-full bg-pinky-50 text-pinky-500 flex items-center justify-center cursor-pointer">✕</button>
            </div>

            <form id="form-create-employee" class="mt-4 space-y-4">
                <div>
                    <label for="new-emp-name" class="block text-xs font-bold text-pinky-700 mb-1 pr-2">اسم الموظف الثلاثي *</label>
                    <input type="text" id="new-emp-name" required placeholder="مثال: مريم خالد حسن" class="w-full px-4 py-3 rounded-full bg-pinky-50 border border-pinky-200 text-sm focus:outline-none focus:ring-2 focus:ring-pinky-400">
                </div>
                <div>
                    <label for="new-emp-code" class="block text-xs font-bold text-pinky-700 mb-1 pr-2">كود الدخول الخاص بالموظف *</label>
                    <input type="text" id="new-emp-code" required placeholder="مثال: soskaa2026" class="w-full px-4 py-3 rounded-full bg-pinky-50 border border-pinky-200 text-sm focus:outline-none focus:ring-2 focus:ring-pinky-400">
                </div>
                <div>
                    <label for="new-emp-phone" class="block text-xs font-bold text-pinky-700 mb-1 pr-2">رقم الموبايل (اختياري)</label>
                    <input type="tel" id="new-emp-phone" placeholder="01XXXXXXXXX" class="w-full px-4 py-3 rounded-full bg-pinky-50 border border-pinky-200 text-sm focus:outline-none focus:ring-2 focus:ring-pinky-400">
                </div>
                <div class="pt-2">
                    <button type="submit" class="cat-btn cat-ears w-full py-3.5 bg-pinky-500 text-white font-extrabold text-sm shadow-md flex items-center justify-center gap-2">
                        <span class="relative z-10">إنشاء حساب الموظف</span>
                        <span class="relative z-10">🐾</span>
                    </button>
                </div>
            </form>
        </div>
    </div>

    <!-- نافذة تغيير كود الموظف -->
    <div id="modal-edit-emp-code" class="fixed inset-0 bg-pinky-900/40 backdrop-blur-sm z-50 hidden items-center justify-center p-4">
        <div class="bg-white rounded-[32px] max-w-sm w-full p-6 shadow-2xl border border-pinky-100 fade-up">
            <div class="flex items-center justify-between pb-3 border-b border-pinky-100">
                <h3 class="font-extrabold text-base text-pinky-700">🔑 تغيير كود دخول الموظف</h3>
                <button type="button" data-close-modal="modal-edit-emp-code" class="close-modal-btn w-8 h-8 rounded-full bg-pinky-50 text-pinky-500 flex items-center justify-center cursor-pointer">✕</button>
            </div>
            <form id="form-edit-emp-code" class="mt-4 space-y-4">
                <input type="hidden" id="edit-code-emp-id">
                <p id="edit-code-emp-label" class="text-xs font-bold text-pinky-500"></p>
                <div>
                    <label for="edit-code-new-val" class="block text-xs font-bold text-pinky-700 mb-1 pr-2">الكود الجديد *</label>
                    <input type="text" id="edit-code-new-val" required placeholder="أدخلي الكود الجديد" class="w-full px-4 py-3 rounded-full bg-pinky-50 border border-pinky-200 text-sm focus:outline-none">
                </div>
                <button type="submit" class="cat-btn w-full py-3 bg-pinky-500 text-white font-extrabold text-sm">حفظ الكود الجديد 🐾</button>
            </form>
        </div>
    </div>

    <!-- نافذة تعديل الخصم -->
    <div id="modal-edit-discount" class="fixed inset-0 bg-pinky-900/40 backdrop-blur-sm z-50 hidden items-center justify-center p-4">
        <div class="bg-white rounded-[32px] max-w-sm w-full p-6 shadow-2xl border border-pinky-100 fade-up">
            <div class="flex items-center justify-between pb-3 border-b border-pinky-100">
                <h3 class="font-extrabold text-base text-pinky-700">🏷️ تعديل سعر وخصم المنتج</h3>
                <button type="button" data-close-modal="modal-edit-discount" class="close-modal-btn w-8 h-8 rounded-full bg-pinky-50 text-pinky-500 flex items-center justify-center cursor-pointer">✕</button>
            </div>
            <form id="form-edit-discount" class="mt-4 space-y-4">
                <input type="hidden" id="edit-disc-prod-id">
                <p id="edit-disc-prod-name" class="text-xs font-extrabold text-pinky-600"></p>
                <div>
                    <label for="edit-disc-base-price" class="block text-xs font-bold text-pinky-700 mb-1 pr-2">السعر الأساسي (ج.م)</label>
                    <input type="number" id="edit-disc-base-price" required min="1" class="w-full px-4 py-2.5 rounded-full bg-pinky-50 border border-pinky-200 text-sm">
                </div>
                <div>
                    <label for="edit-disc-new-price" class="block text-xs font-bold text-pinky-700 mb-1 pr-2">السعر بعد الخصم (اتركيه فارغاً لإلغاء الخصم)</label>
                    <input type="number" id="edit-disc-new-price" min="0" class="w-full px-4 py-2.5 rounded-full bg-pinky-50 border border-pinky-200 text-sm">
                </div>
                <button type="submit" class="cat-btn w-full py-3 bg-pinky-500 text-white font-extrabold text-sm">تحديث السعر والخصم 🐾</button>
            </form>
        </div>
    </div>

    <!-- نافذة إعدادات Firebase السحابية -->
    <div id="modal-firebase" class="fixed inset-0 bg-pinky-900/40 backdrop-blur-sm z-50 hidden items-center justify-center p-4">
        <div class="bg-white rounded-[32px] max-w-md w-full p-6 shadow-2xl border border-pinky-100 fade-up">
            <div class="flex items-center justify-between pb-3 border-b border-pinky-100">
                <h3 class="font-extrabold text-base text-pinky-700 flex items-center gap-2">
                    <span>☁️</span>
                    <span>ربط قاعدة بيانات Firebase</span>
                </h3>
                <button type="button" data-close-modal="modal-firebase" class="close-modal-btn w-8 h-8 rounded-full bg-pinky-50 text-pinky-500 flex items-center justify-center cursor-pointer">✕</button>
            </div>
            <div class="mt-3 space-y-3 text-xs text-pinky-700">
                <p id="firebase-status-text" class="bg-pinky-50 p-3 rounded-2xl font-semibold leading-relaxed">
                    التطبيق يعمل حالياً ويعمل تلقائياً سواء بـ Firebase أو التخزين المحلي. الصقي كود <code class="bg-white px-1.5 py-0.5 rounded text-pinky-600">firebaseConfig</code> للمزامنة الفورية عبر الإنترنت:
                </p>
                <textarea id="firebase-config-input" rows="5" placeholder='{"apiKey": "...", "authDomain": "...", "projectId": "...", ...}' class="w-full p-3 rounded-2xl bg-pinky-50 border border-pinky-200 font-mono text-[11px] focus:outline-none text-left" dir="ltr"></textarea>
                <div class="flex gap-2">
                    <button type="button" id="btn-save-firebase" class="cat-btn flex-1 py-3 bg-pinky-500 text-white font-extrabold text-xs">حفظ وتفعيل الربط 🐾</button>
                    <button type="button" id="btn-clear-firebase" class="cat-btn px-4 py-3 bg-pinky-100 text-pinky-700 font-bold text-xs">إعادة ضبط</button>
                </div>
            </div>
        </div>
    </div>

    <!-- ========================================================= -->
    <!-- السكريبت الرئيسي (Firebase + LocalStorage + Event Binding) -->
    <!-- ========================================================= -->
    <script type="module">
        import { initializeApp } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-app.js";
        import { getAuth, signInAnonymously, signInWithCustomToken } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-auth.js";
        import { getFirestore, doc, setDoc, deleteDoc, onSnapshot, collection } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-firestore.js";

        const ADMIN_PASSWORD = "soaad.salah2392008";
        const DEFAULT_EMP_CODE = "soskaa8002932";
        const LOCAL_STORAGE_KEY = "soskaa_store_realtime_v2";
        const CUSTOM_FB_KEY = "soskaa_custom_firebase_config";
        const MAX_FIRESTORE_IMAGE_CHARS = 780000;

        let db = null;
        let auth = null;
        let fbUser = null;
        let useCloud = false;
        const appId = typeof __app_id !== 'undefined' ? __app_id : 'soskaa-pink-store';

        // دالة موحدة لضبط ساعة الشات الثابتة والدقيقة
        function formatChatClock(timestampOrDate = Date.now()) {
            const d = timestampOrDate instanceof Date ? timestampOrDate : new Date(Number(timestampOrDate) || Date.now());
            if (isNaN(d.getTime())) return formatChatClock(Date.now());
            const hours24 = d.getHours();
            const minutes = String(d.getMinutes()).padStart(2, '0');
            const period = hours24 >= 12 ? 'م' : 'ص';
            const hours12 = String(hours24 % 12 || 12).padStart(2, '0');
            return `${hours12}:${minutes} ${period}`;
        }

        function resolveMessageTime(msg) {
            if (msg && typeof msg.timestamp === 'number' && !isNaN(msg.timestamp)) {
                return formatChatClock(msg.timestamp);
            }
            if (msg && typeof msg.time === 'string' && msg.time.trim()) {
                return msg.time.trim();
            }
            return formatChatClock(Date.now());
        }

        const defaultStoreData = {
            products: [
                {
                    id: "prod_1",
                    name: "مجموعة عناية وردية فاخرة",
                    details: "ترطيب عميق ولمسة ناعمة تدوم طوال اليوم برائحة الورد والقطط اللطيفة.",
                    price: 350,
                    discountPrice: 279,
                    imageUrl: "https://placehold.co/500x360/FFE4EE/E84A7F?text=soskaa+Pink+Care+🐾"
                },
                {
                    id: "prod_2",
                    name: "مقلمة وحقيبة قطط مخملية",
                    details: "خامة مخملية ناعمة جداً بتصميم قطط كيوت مناسب للجامعة والعمل والشنطة اليومية.",
                    price: 180,
                    discountPrice: null,
                    imageUrl: "https://placehold.co/500x360/FFF0F5/C92F64?text=Cute+Cat+Pouch+🐱"
                },
                {
                    id: "prod_3",
                    name: "معطر جسم بنفحات الفانيليا والتوت",
                    details: "ثبات رائع وانتعاش يدوم لساعات طويلة بعبوة وردية أنيقة.",
                    price: 290,
                    discountPrice: 220,
                    imageUrl: "https://placehold.co/500x360/FFE4EE/E84A7F?text=Berry+Vanilla+Mist+✨"
                }
            ],
            employees: [
                {
                    id: "emp_default",
                    name: "سارة محمد علي",
                    code: "soskaa8002932",
                    phone: "01000000000",
                    active: true,
                    ordersCount: 0,
                    totalSales: 0
                }
            ],
            customers: [],
            orders: [],
            messages: []
        };

        const state = {
            currentUser: null,
            products: [],
            employees: [],
            customers: [],
            orders: [],
            messages: [],
            cart: [],
            storeFilter: 'all',
            adminChatTargetId: ''
        };

        // =====================================================
        // الإشعارات والنماذج
        // =====================================================
        function showToast(msg, type = 'success') {
            const box = document.getElementById('toast-box');
            if (!box) return;
            const toast = document.createElement('div');
            const bg = type === 'error' ? 'bg-rose-500' : (type === 'info' ? 'bg-pinky-600' : 'bg-pinky-500');
            toast.className = `${bg} text-white px-5 py-3 rounded-full shadow-lg text-xs font-extrabold text-center fade-up pointer-events-auto`;
            toast.textContent = msg;
            box.appendChild(toast);
            setTimeout(() => {
                toast.style.opacity = '0';
                toast.style.transition = 'opacity 0.3s ease';
                setTimeout(() => toast.remove(), 300);
            }, 3000);
        }

        function playCuteNotificationSound() {
            try {
                const AudioCtx = window.AudioContext || window.webkitAudioContext;
                if (!AudioCtx) return;
                const ctx = new AudioCtx();
                const osc = ctx.createOscillator();
                const gain = ctx.createGain();
                osc.type = 'sine';
                osc.frequency.setValueAtTime(587.33, ctx.currentTime);
                osc.frequency.exponentialRampToValueAtTime(880, ctx.currentTime + 0.15);
                gain.gain.setValueAtTime(0.08, ctx.currentTime);
                gain.gain.exponentialRampToValueAtTime(0.001, ctx.currentTime + 0.25);
                osc.connect(gain);
                gain.connect(ctx.destination);
                osc.start();
                osc.stop(ctx.currentTime + 0.25);
            } catch (e) {}
        }

        function openModal
