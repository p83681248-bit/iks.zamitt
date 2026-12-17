<!DOCTYPE html>  
<html lang="ar" dir="rtl">  
<head>  
    <meta charset="UTF-8">  
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">  
    <title>منصة معرفه جودائم - الصف الثاني الثانوي | IKS</title>  
    <!-- Tailwind CSS -->  
    <script src="https://cdn.tailwindcss.com"></script>  
    <!-- Google Fonts: Cairo -->  
    <link rel="preconnect" href="https://fonts.googleapis.com">  
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>  
    <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;500;600;700;800;900&display=swap" rel="stylesheet">  
    <!-- PDF.js for client-side PDF reading -->  
    <script src="https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.min.js"></script>  
    <!-- Three.js for 3D interactive showcase -->  
    <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>  
    <script>  
        tailwind.config = {  
            theme: {  
                extend: {  
                    fontFamily: {  
                        cairo: ['Cairo', 'sans-serif'],  
                    },  
                    colors: {  
                        iks: {  
                            50: '#fff5f5',  
                            100: '#ffe3e3',  
                            200: '#ffc9c9',  
                            500: '#e03131',  
                            600: '#c92a2a',  
                            700: '#b91c1c',  
                            800: '#991b1b',  
                            900: '#7f1d1d',  
                        }  
                    }  
                }  
            }  
        }  
    </script>  
    <style>  
        html, body {  
            overflow-x: hidden;  
            max-width: 100vw;  
            touch-action: manipulation;  
        }  
        /* منع الزوم التلقائي في الهواتف عند الضغط على حقول الإدخال */  
        input, textarea, select {  
            font-size: 16px !important;  
        }  
        body {  
            font-family: 'Cairo', sans-serif;  
            background:  
                radial-gradient(circle at 10% 8%, rgba(201, 42, 42, 0.08) 0%, transparent 40%),  
                radial-gradient(circle at 90% 15%, rgba(37, 99, 235, 0.07) 0%, transparent 42%),  
                linear-gradient(145deg, #f1f5f9 0%, #f8fafc 45%, #fff5f5 100%);  
            color: #1e293b;  
            transition: background 0.3s ease, color 0.3s ease;  
        }  
        /* Enhanced harmonious light-mode system */  
        body:not(.night-mode) header {  
            background: rgba(255, 255, 255, 0.88) !important;  
            backdrop-filter: blur(14px);  
            -webkit-backdrop-filter: blur(14px);  
            border-bottom: 1px solid rgba(15, 23, 42, 0.08) !important;  
            box-shadow: 0 4px 20px -10px rgba(15, 23, 42, 0.12) !important;  
        }  
        body:not(.night-mode) #vertical-drawer-panel {  
            background: linear-gradient(180deg, #ffffff 0%, #f8fafc 60%, #fff5f5 100%) !important;  
            border-left: 1px solid rgba(201, 42, 42, 0.14) !important;  
            box-shadow: -12px 0 36px -18px rgba(15, 23, 42, 0.25) !important;  
        }  
        body:not(.night-mode) main section > div.bg-white:first-child {  
            background: linear-gradient(125deg, #ffffff 0%, #fef2f2 65%, #f1f5f9 100%) !important;  
            border: 1px solid rgba(201, 42, 42, 0.14) !important;  
            border-right: 5px solid #c92a2a !important;  
            box-shadow: 0 10px 28px -18px rgba(15, 23, 42, 0.18) !important;  
        }  
        body:not(.night-mode) main section .bg-white {  
            background: rgba(255, 255, 255, 0.96);  
            border: 1px solid rgba(203, 213, 225, 0.65);  
            box-shadow: 0 8px 24px -16px rgba(15, 23, 42, 0.14);  
        }  
        body:not(.night-mode) table thead {  
            background: linear-gradient(90deg, #f8fafc 0%, #fef2f2 100%) !important;  
            color: #1e293b !important;  
        }  
        body:not(.night-mode) table tbody tr:hover {  
            background-color: #fff5f5 !important;  
        }  
        body.night-mode {  
            background:  
                radial-gradient(circle at 12% 10%, rgba(201, 42, 42, 0.18) 0%, transparent 42%),  
                radial-gradient(circle at 88% 85%, rgba(30, 64, 175, 0.20) 0%, transparent 46%),  
                linear-gradient(145deg, #0b1120 0%, #0f172a 55%, #111827 100%);  
            color: #e2e8f0;  
        }  
        body.night-mode header {  
            background: rgba(15, 23, 42, 0.88) !important;  
            backdrop-filter: blur(14px);  
            -webkit-backdrop-filter: blur(14px);  
            border-bottom: 1px solid rgba(148, 163, 184, 0.14) !important;  
        }  
        body.night-mode .bg-white,  
        body.night-mode .glass-card {  
            background-color: #162032 !important;  
            color: #f1f5f9 !important;  
            border-color: #293548 !important;  
        }  
        /* Enhanced light-mode visual depth */  
        body:not(.night-mode) header {  
            background: linear-gradient(90deg, rgba(255, 255, 255, 0.96) 0%, rgba(255, 241, 242, 0.96) 55%, rgba(238, 242, 255, 0.96) 100%) !important;  
            border-bottom: 1px solid rgba(201, 42, 42, 0.16) !important;  
            box-shadow: 0 8px 24px -14px rgba(15, 23, 42, 0.22) !important;  
        }  
        body:not(.night-mode) #vertical-drawer-panel {  
            background: linear-gradient(180deg, #fff5f5 0%, #ffffff 30%, #f8fafc 100%) !important;  
            border-left: 2px solid rgba(201, 42, 42, 0.2) !important;  
        }  
        body:not(.night-mode) main section > div.bg-white:first-child {  
            background: linear-gradient(120deg, #ffffff 0%, #fff5f5 60%, #eef2ff 100%) !important;  
            border-color: rgba(201, 42, 42, 0.18) !important;  
            border-right: 4px solid #c92a2a !important;  
            box-shadow: 0 12px 28px -18px rgba(201, 42, 42, 0.28) !important;  
        }  
        body:not(.night-mode) main section .bg-white {  
            background: rgba(255, 255, 255, 0.94);  
            border-color: rgba(148, 163, 184, 0.28);  
            box-shadow: 0 10px 26px -18px rgba(15, 23, 42, 0.22);  
        }  
        body.night-mode {  
            background:  
                radial-gradient(circle at top right, #3b1219 0%, transparent 45%),  
                radial-gradient(circle at bottom left, #172554 0%, transparent 45%),  
                linear-gradient(135deg, #0f172a 0%, #020617 100%);  
            color: #f1f5f9;  
        }  
        body.night-mode .bg-white,  
        body.night-mode .glass-card {  
            background-color: #1e293b !important;  
            color: #f1f5f9 !important;  
            border-color: #334155 !important;  
        }  
        body.night-mode .bg-slate-50,  
        body.night-mode .bg-slate-50\/80,  
        body.night-mode .bg-slate-50\/70,  
        body.night-mode .bg-slate-50\/60,  
        body.night-mode .bg-slate-50\/50,  
        body.night-mode .bg-slate-100,  
        body.night-mode .bg-slate-100\/90 {  
            background-color: #0f172a !important;  
            color: #e2e8f0 !important;  
            border-color: #334155 !important;  
        }  
        body.night-mode .text-slate-900,  
        body.night-mode .text-slate-800 {  
            color: #f8fafc !important;  
        }  
        body.night-mode .text-slate-700,  
        body.night-mode .text-slate-600 {  
            color: #cbd5e1 !important;  
        }  
        body.night-mode .text-slate-500,  
        body.night-mode .text-slate-400 {  
            color: #94a3b8 !important;  
        }  
        /* Custom scrollbar */  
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
            background: #c92a2a;  
        }  
        .pixel-bg {  
            background-image:   
                radial-gradient(rgba(255,255,255,0.14) 1px, transparent 1px);  
            background-size: 22px 22px;  
        }  
        .glass-card {  
            background: rgba(255, 255, 255, 0.96);  
            box-shadow: 0 12px 28px -10px rgba(15, 23, 42, 0.08);  
        }  
        .chat-bubble-enter {  
            animation: slideUp 0.15s ease-out forwards;  
        }  
        .chat-bubble-enter {  
            animation: slideUp 0.25s ease-out forwards;  
        }  
        @keyframes slideUp {  
            from { opacity: 0; transform: translateY(10px); }  
            to { opacity: 1; transform: translateY(0); }  
        }  
        .typing-dot {  
            animation: blink 1.4s infinite both;  
        }  
        .typing-dot:nth-child(2) { animation-delay: 0.2s; }  
        .typing-dot:nth-child(3) { animation-delay: 0.4s; }  
        @keyframes blink {  
            0%, 80%, 100% { opacity: 0.2; transform: scale(0.8); }  
            40% { opacity: 1; transform: scale(1.1); }  
        }  
    </style>  
</head>  
<body class="antialiased min-h-screen flex flex-col">  
  
    <!-- Toast Notification Container -->  
    <div id="toast-container" class="fixed top-4 left-4 z-50 flex flex-col gap-2 max-w-sm w-full pointer-events-none"></div>  
  
    <!-- ========================================== -->  
    <!-- 1. LANDING & SPLIT-SCREEN LOGIN VIEW       -->  
    <!-- ========================================== -->  
    <div id="login-view" class="min-h-screen flex flex-col lg:flex-row w-full bg-gradient-to-br from-slate-50 via-white to-iks-50/50">  
          
        <!-- Right Panel (in RTL): Visual IKS Brand Showcase -->  
        <div class="lg:w-5/12 xl:w-1/2 bg-gradient-to-br from-iks-800 via-iks-600 to-iks-500 text-white relative overflow-hidden flex flex-col justify-between p-8 sm:p-12 lg:p-16 pixel-bg lg:rounded-l-[2.5rem] shadow-2xl">  
            <!-- Interactive 3D Canvas Background -->  
            <canvas id="hero-3d-canvas" class="absolute inset-0 w-full h-full pointer-events-auto z-0 opacity-85"></canvas>  
            <!-- Decorative glowing orbs & pixel accents -->  
            <div class="absolute -top-16 -left-16 w-64 h-64 bg-white/10 rounded-full blur-2xl"></div>  
            <div class="absolute -bottom-20 -right-20 w-72 h-72 bg-black/15 rounded-full blur-2xl"></div>  
            <div class="absolute top-12 left-12 w-5 h-5 bg-white/20 rounded-md rotate-12"></div>  
            <div class="absolute top-24 left-24 w-3.5 h-3.5 bg-white/30 rounded-sm"></div>  
            <div class="absolute bottom-24 right-12 w-8 h-8 bg-white/15 rounded-lg -rotate-12"></div>  
  
            <!-- Top badge -->  
            <div class="relative z-10 flex items-center justify-between">  
                <span class="inline-flex items-center gap-2 bg-white/15 backdrop-blur-md border border-white/25 px-4 py-1.5 rounded-full text-xs sm:text-sm font-bold shadow-sm">  
                    <span class="w-2.5 h-2.5 rounded-full bg-emerald-300 animate-pulse"></span>  
                    العام الدراسي 2026 - 2027  
                </span>  
            </div>  
  
            <!-- Center Brand Showcase -->  
            <div class="relative z-10 my-12 lg:my-0 flex flex-col items-center text-center">  
                <!-- SVG Recreation of IKS Logo -->  
                <div class="w-32 h-32 sm:w-40 sm:h-40 rounded-[2rem] shadow-2xl shadow-black/30 bg-white p-2.5 mb-6 ring-4 ring-white/25 transition-transform duration-300 hover:scale-105">  
                    <svg viewBox="0 0 200 200" class="w-full h-full rounded-2xl" xmlns="http://www.w3.org/2000/svg">  
                        <rect width="200" height="200" rx="34" fill="#C92A2A"/>  
                        <!-- Open Book Left Pages -->  
                        <path d="M38 118 L38 56 C55 56 76 62 94 74 L94 128 C76 116 55 114 38 118 Z" fill="#C92A2A" stroke="#FFFFFF" stroke-width="5" stroke-linejoin="round"/>  
                        <path d="M46 110 L46 46 C64 46 82 54 96 68 L96 124 C82 112 64 106 46 110 Z" fill="#FFFFFF"/>  
                        <!-- Open Book Right Page (Dissolving into pixels) -->  
                        <path d="M104 68 C114 57 128 50 144 48 L144 62 L134 62 L134 74 L148 74 L148 92 L130 92 L130 104 L118 104 L118 118 C112 120 108 122 104 124 Z" fill="#FFFFFF"/>  
                        <!-- Digital Pixels Dissolving Right -->  
                        <rect x="148" y="48" width="10" height="10" fill="#FFFFFF" rx="1"/>  
                        <rect x="162" y="54" width="7" height="7" fill="#FFFFFF" rx="1"/>  
                        <rect x="152" y="64" width="8" height="8" fill="#FFFFFF" rx="1"/>  
                        <rect x="164" y="68" width="11" height="11" fill="#FFFFFF" rx="1"/>  
                        <rect x="138" y="78" width="8" height="8" fill="#FFFFFF" rx="1"/>  
                        <rect x="156" y="84" width="9" height="9" fill="#FFFFFF" rx="1"/>  
                        <rect x="170" y="86" width="6" height="6" fill="#FFFFFF" rx="1"/>  
                        <rect x="134" y="96" width="10" height="10" fill="#FFFFFF" rx="1"/>  
                        <rect x="150" y="99" width="7" height="7" fill="#FFFFFF" rx="1"/>  
                        <rect x="162" y="102" width="10" height="10" fill="#FFFFFF" rx="1"/>  
                        <rect x="142" y="112" width="8" height="8" fill="#FFFFFF" rx="1"/>  
                        <rect x="154" y="116" width="6" height="6" fill="#FFFFFF" rx="1"/>  
                        <!-- Bold White Text: IKS -->  
                        <text x="100" y="172" font-family="Cairo, Arial, sans-serif" font-weight="900" font-size="46" fill="#FFFFFF" text-anchor="middle" letter-spacing="4">IKS</text>  
                    </svg>  
                </div>  
  
                <h1 class="text-3xl sm:text-4xl font-black tracking-tight mb-3 drop-shadow-sm">منصة معرفه جودائم</h1>  
                <div class="inline-block bg-white text-iks-700 font-extrabold px-5 py-1.5 rounded-full text-sm sm:text-base shadow-lg mb-5">  
                    بوابة الصف الثاني الثانوي  
                </div>  
                <p class="text-white/95 text-sm sm:text-base leading-relaxed max-w-md font-medium">  
                    بيئة تعليمية ذكية تجمع الطلبة والمعلمين والإدارة في مكان واحد، مدعومة بالذكاء الاصطناعي لقراءة الكتب المدرسية وتحليلها والإجابة عن جميع أسئلتك فوراً.  
                </p>  
            </div>  
  
            <!-- Bottom Feature Pills -->  
            <div class="relative z-10 grid grid-cols-3 gap-3 text-center">  
                <div class="bg-white/15 backdrop-blur-md border border-white/20 rounded-2xl p-3.5 hover:bg-white/20 transition-colors">  
                    <div class="text-lg font-black">AI</div>  
                    <div class="text-xs text-white/90 font-semibold">تحليل الكتب</div>  
                </div>  
                <div class="bg-white/15 backdrop-blur-md border border-white/20 rounded-2xl p-3.5 hover:bg-white/20 transition-colors">  
                    <div class="text-lg font-black">24/7</div>  
                    <div class="text-xs text-white/90 font-semibold">وصول مستمر</div>  
                </div>  
                <div class="bg-white/15 backdrop-blur-md border border-white/20 rounded-2xl p-3.5 hover:bg-white/20 transition-colors">  
                    <div class="text-lg font-black">IKS</div>  
                    <div class="text-xs text-white/90 font-semibold">تعليم رقمي</div>  
                </div>  
            </div>  
        </div>  
  
        <!-- Left Panel (in RTL): Role-Based Login Form -->  
        <div class="lg:w-7/12 xl:w-1/2 flex items-center justify-center p-6 sm:p-10 lg:p-14">  
            <div class="w-full max-w-lg">  
                <div class="glass-card rounded-[2rem] border border-white p-7 sm:p-10">  
                    <div class="text-center mb-7">  
                        <span class="inline-block text-xs font-extrabold uppercase tracking-wider text-iks-600 bg-iks-50 border border-iks-100 px-3.5 py-1 rounded-full mb-3">  
                            مرحباً بك في المنصة  
                        </span>  
                        <h2 id="login-title" class="text-2xl sm:text-3xl font-black text-slate-900 mb-2">تسجيل دخول الطلبة</h2>  
                        <p id="login-subtitle" class="text-slate-500 text-xs sm:text-sm leading-relaxed">أهلاً بك في بوابة الصف الثاني الثانوي، اختر نوع الحساب للمتابعة</p>  
                    </div>  
  
                    <!-- Role Selection Tabs -->  
                    <div class="grid grid-cols-2 gap-2 p-1.5 bg-slate-100/90 rounded-2xl mb-6 border border-slate-200/70" role="tablist">  
                        <button type="button" onclick="switchAuthMode('login')" id="auth-tab-login"  
                            class="flex items-center justify-center gap-1.5 py-2.5 px-3 rounded-xl text-xs sm:text-sm font-bold transition-all bg-iks-600 text-white shadow-md shadow-iks-600/20">  
                            <span>تسجيل دخول</span>  
                        </button>  
                        <button type="button" onclick="switchAuthMode('register')" id="auth-tab-register"  
                            class="flex items-center justify-center gap-1.5 py-2.5 px-3 rounded-xl text-xs sm:text-sm font-bold transition-all text-slate-600 hover:text-iks-600">  
                            <span>إنشاء حساب</span>  
                        </button>  
                    </div>  
  
                    <!-- Security Alert Box -->  
                    <div id="auth-alert-box" class="hidden mb-4 rounded-xl border border-iks-200 bg-iks-50 px-3.5 py-2.5 text-xs font-bold text-iks-800"></div>  
  
                    <!-- Login Form -->  
                    <form id="login-form" onsubmit="handleLogin(event)" class="space-y-4">  
                        <div id="register-name-group" class="hidden">  
                            <label for="display-name" class="block text-xs sm:text-sm font-bold text-slate-700 mb-1.5">الاسم الكامل</label>  
                            <input type="text" id="display-name" placeholder="اكتب اسمك الكامل..."  
                                class="w-full rounded-2xl border border-slate-200 bg-slate-50/80 px-4 py-3 text-sm text-slate-800 placeholder-slate-400 focus:bg-white focus:outline-none focus:border-iks-600 focus:ring-4 focus:ring-iks-100 transition-all">  
                        </div>  
  
                        <div>  
                            <label for="username" class="block text-xs sm:text-sm font-bold text-slate-700 mb-1.5">  
                                <span id="username-label">اسم المستخدم (حروف إنجليزية وأرقام فقط)</span>  
                            </label>  
                            <div class="relative">  
                                <input type="text" id="username" required dir="ltr"  
                                    placeholder="مثال: student123"  
                                    class="w-full rounded-2xl border border-slate-200 bg-slate-50/80 px-4 py-3 text-sm text-slate-800 placeholder-slate-400 focus:bg-white focus:outline-none focus:border-iks-600 focus:ring-4 focus:ring-iks-100 transition-all">  
                            </div>  
                        </div>  
  
                        <div>  
                            <label for="password" class="block text-xs sm:text-sm font-bold text-slate-700 mb-1.5">كلمة المرور (حروف إنجليزية وأرقام فقط)</label>  
                            <div class="relative">  
                                <input type="password" id="password" required dir="ltr"  
                                    placeholder="مثال: Pass1234"  
                                    class="w-full rounded-2xl border border-slate-200 bg-slate-50/80 px-4 py-3 text-sm text-slate-800 placeholder-slate-400 focus:bg-white focus:outline-none focus:border-iks-600 focus:ring-4 focus:ring-iks-100 transition-all">  
                            </div>  
                        </div>  
  
                        <div class="flex items-center justify-between text-xs sm:text-sm pt-1">  
                            <label class="flex items-center gap-2 cursor-pointer text-slate-600 font-medium">  
                                <input type="checkbox" id="remember-me-check" checked class="w-4 h-4 rounded accent-iks-600">  
                                <span>حفظ الجلسة والتحقق الأمني</span>  
                            </label>  
                            <span class="text-[11px] text-slate-400 font-semibold">A-Z, a-z, 0-9 فقط</span>  
                        </div>  
  
                        <button type="submit" id="login-btn"  
                            class="w-full mt-2 bg-gradient-to-l from-iks-700 to-iks-600 hover:from-iks-800 hover:to-iks-700 active:scale-[0.99] text-white font-extrabold text-sm sm:text-base py-3.5 px-6 rounded-2xl shadow-lg shadow-iks-600/25 transition-all flex items-center justify-center gap-2">  
                            <span id="login-btn-text">تسجيل الدخول</span>  
                            <svg class="w-5 h-5 rotate-180" fill="none" stroke="currentColor" viewBox="0 0 24 24">  
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M14 5l7 7m0 0l-7 7m7-7H3"/>  
                            </svg>  
                        </button>  
                    </form>  
  
                    <!-- Quick demo notice -->  
                    <div class="mt-6 pt-5 border-t border-slate-100 text-center">  
                        <p class="text-xs text-slate-500">  
                            أهلاً بك في منصة المعرفه جوادئم • اضغط على <span class="font-bold text-iks-700">"دخول المنصة"</span> للبدء.  
                        </p>  
                    </div>  
                </div>  
            </div>  
        </div>  
    </div>  
  
    <!-- ========================================== -->  
    <!-- 2. INTERNAL APPLICATION DASHBOARD          -->  
    <!-- ========================================== -->  
    <div id="app-view" class="hidden min-h-screen flex-col relative overflow-x-hidden">  
        <!-- Global Full-Platform 3D Background Canvas -->  
        <canvas id="app-3d-canvas" class="fixed inset-0 w-full h-full pointer-events-none z-0 opacity-60"></canvas>  
          
        <!-- Top Navigation Bar -->  
        <header class="sticky top-0 z-30 bg-white/95 backdrop-blur-md border-b border-slate-200/80 shadow-sm">  
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-16 flex items-center justify-between gap-4">  
                  
                <!-- Brand -->  
                <div class="flex items-center gap-3">  
                    <div class="w-10 h-10 rounded-xl overflow-hidden shadow-md ring-2 ring-iks-100 shrink-0 bg-iks-600 p-1">  
                        <svg viewBox="0 0 200 200" class="w-full h-full" xmlns="http://www.w3.org/2000/svg">  
                            <rect width="200" height="200" rx="34" fill="#C92A2A"/>  
                            <path d="M38 118 L38 56 C55 56 76 62 94 74 L94 128 C76 116 55 114 38 118 Z" fill="#C92A2A" stroke="#FFFFFF" stroke-width="5" stroke-linejoin="round"/>  
                            <path d="M46 110 L46 46 C64 46 82 54 96 68 L96 124 C82 112 64 106 46 110 Z" fill="#FFFFFF"/>  
                            <path d="M104 68 C114 57 128 50 144 48 L144 62 L134 62 L134 74 L148 74 L148 92 L130 92 L130 104 L118 104 L118 118 C112 120 108 122 104 124 Z" fill="#FFFFFF"/>  
                            <rect x="148" y="48" width="10" height="10" fill="#FFFFFF" rx="1"/>  
                            <rect x="162" y="54" width="7" height="7" fill="#FFFFFF" rx="1"/>  
                            <rect x="152" y="64" width="8" height="8" fill="#FFFFFF" rx="1"/>  
                            <rect x="164" y="68" width="11" height="11" fill="#FFFFFF" rx="1"/>  
                            <rect x="138" y="78" width="8" height="8" fill="#FFFFFF" rx="1"/>  
                            <rect x="156" y="84" width="9" height="9" fill="#FFFFFF" rx="1"/>  
                            <rect x="170" y="86" width="6" height="6" fill="#FFFFFF" rx="1"/>  
                            <rect x="134" y="96" width="10" height="10" fill="#FFFFFF" rx="1"/>  
                            <rect x="150" y="99" width="7" height="7" fill="#FFFFFF" rx="1"/>  
                            <rect x="162" y="102" width="10" height="10" fill="#FFFFFF" rx="1"/>  
                            <rect x="142" y="112" width="8" height="8" fill="#FFFFFF" rx="1"/>  
                            <rect x="154" y="116" width="6" height="6" fill="#FFFFFF" rx="1"/>  
                            <text x="100" y="172" font-family="Cairo, Arial, sans-serif" font-weight="900" font-size="46" fill="#FFFFFF" text-anchor="middle" letter-spacing="4">IKS</text>  
                        </svg>  
                    </div>  
                    <!-- Top Brand -->  
                    <div class="leading-tight">  
                        <div class="font-extrabold text-slate-800 text-sm sm:text-base">منصة معرفه جودائم</div>  
                        <div class="text-xs text-slate-500 font-medium">الصف الثاني الثانوي</div>  
                    </div>  
                </div>  
  
                <!-- Role Badge & Logout -->  
                <div class="flex flex-wrap items-center gap-2 sm:gap-3">  
                    <!-- Hamburger Menu Button (3 lines) -->  
                    <button type="button" onclick="toggleDrawerMenu()" id="drawer-menu-btn" title="القائمة الرئيسية"  
                        class="inline-flex items-center justify-center w-10 h-10 bg-iks-600 hover:bg-iks-700 text-white rounded-xl shadow-sm transition-colors">  
                        <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">  
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.5" d="M4 6h16M4 12h16M4 18h16"/>  
                        </svg>  
                    </button>  
                    <button onclick="handleLogout()" class="inline-flex items-center gap-1.5 text-slate-600 hover:text-iks-600 hover:bg-iks-50 px-3 py-2 rounded-xl text-xs sm:text-sm font-bold transition-colors border border-transparent hover:border-iks-100">  
                        <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">  
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 16l4-4m0 0l-4-4m4 4H7m6 4v1a3 3 0 01-3 3H6a3 3 0 01-3-3V7a3 3 0 013-3h4a3 3 0 013 3v1"/>  
                        </svg>  
                        <span class="hidden sm:inline">تسجيل الخروج</span>  
                    </button>  
                </div>  
            </div>  
        </header>  
  
        <!-- Vertical Drawer Menu Backdrop & Panel -->  
        <div id="vertical-drawer-backdrop" onclick="toggleDrawerMenu(false)" class="hidden fixed inset-0 z-40 bg-slate-900/50 backdrop-blur-xs transition-opacity"></div>  
        <aside id="vertical-drawer-panel" class="hidden fixed top-0 right-0 z-50 h-full w-72 max-w-[85vw] bg-white shadow-2xl border-l border-slate-200 flex-col">  
            <div class="px-5 py-4 border-b border-slate-200 flex items-center justify-between">  
                <div class="font-extrabold text-slate-800 text-base">القائمة الرئيسية</div>  
                <button type="button" onclick="toggleDrawerMenu(false)" class="w-8 h-8 rounded-lg bg-slate-100 hover:bg-iks-50 text-slate-600 hover:text-iks-700 flex items-center justify-center font-bold">✕</button>  
            </div>  
            <!-- Student / User Badge inside Main Drawer Only -->  
            <div class="px-4 pt-3 pb-2 border-b border-slate-100">  
                <span id="user-role-badge" class="w-full inline-flex items-center gap-2 bg-iks-50 text-iks-700 border border-iks-200 px-3 py-2 rounded-xl text-xs sm:text-sm font-bold">  
                    <span class="w-2 h-2 rounded-full bg-iks-600 shrink-0"></span>  
                    <span id="header-user-display" class="truncate">المستخدم</span>  
                </span>  
            </div>  
            <nav id="vertical-drawer-nav" class="flex-1 overflow-y-auto p-3 flex flex-col gap-1.5">  
                <!-- Populated dynamically with all sections -->  
            </nav>  
        </aside>  
  
        <!-- Main Layout -->  
        <div class="relative z-10 flex-1 max-w-7xl w-full mx-auto px-4 sm:px-6 lg:px-8 py-6 flex flex-col gap-6">  
            <!-- Content Area -->  
            <main class="flex-1 min-w-0">  
                  
                <!-- SECTION 0: Creative Home Dashboard (Default after login/register) -->  
                <section id="section-home" class="space-y-6">  
                    <!-- Welcome Hero Card -->  
                    <div class="relative overflow-hidden rounded-3xl bg-gradient-to-l from-iks-800 via-iks-700 to-slate-900 text-white p-6 sm:p-8 shadow-xl">  
                        <div class="absolute -top-12 -left-12 w-48 h-48 bg-white/10 rounded-full blur-2xl pointer-events-none"></div>  
                        <div class="absolute -bottom-16 -right-10 w-56 h-56 bg-iks-500/20 rounded-full blur-2xl pointer-events-none"></div>  
                        <div class="relative z-10 flex flex-col md:flex-row md:items-center justify-between gap-5">  
                            <div class="space-y-2">  
                                <span class="inline-flex items-center gap-2 bg-white/15 border border-white/20 px-3.5 py-1 rounded-full text-xs font-bold">  
                                    <span class="w-2 h-2 rounded-full bg-emerald-400 animate-pulse"></span>  
                                    بوابة الصف الثاني الثانوي • 2026 - 2027  
                                </span>  
                                <h2 class="text-2xl sm:text-3xl font-black leading-tight">  
                                    مرحباً بك يا <span id="home-user-name">طالبنا العزيز</span> في منصة معرفه جودائم  
                                </h2>  
                                <p class="text-white/85 text-sm sm:text-base max-w-2xl leading-relaxed">  
                                    مساحتك الدراسية المتكاملة؛ اختر القسم الذي تريده من البطاقات السريعة بالأسفل أو من القائمة الجانبية (☰) للبدء.  
                                </p>  
                            </div>  
                            <div class="flex flex-wrap gap-2.5 shrink-0">  
                                <button type="button" onclick="switchSection('schedule')"  
                                    class="bg-white text-iks-700 hover:bg-iks-50 font-extrabold text-xs sm:text-sm px-5 py-3 rounded-2xl shadow-md transition-colors">  
                                    📅 الجدول الدراسي  
                                </button>  
                                <button type="button" onclick="switchSection('exams')"  
                                    class="bg-white/15 hover:bg-white/25 border border-white/25 text-white font-extrabold text-xs sm:text-sm px-5 py-3 rounded-2xl transition-colors">  
                                    📝 الاختبارات  
                                </button>  
                            </div>  
                        </div>  
                    </div>  
  
                    <!-- Live Quick Stats -->  
                    <div class="grid grid-cols-2 lg:grid-cols-4 gap-3 sm:gap-4">  
                        <div class="bg-white rounded-2xl border border-slate-200 p-4 shadow-sm flex items-center gap-3">  
                            <div class="w-11 h-11 rounded-2xl bg-iks-50 text-iks-600 flex items-center justify-center font-black text-lg shrink-0">📚</div>  
                            <div class="min-w-0">  
                                <div id="home-stat-subjects" class="text-xl font-black text-slate-800">4</div>  
                                <div class="text-xs font-bold text-slate-500 truncate">مواد دراسية</div>  
                            </div>  
                        </div>  
                        <div class="bg-white rounded-2xl border border-slate-200 p-4 shadow-sm flex items-center gap-3">  
                            <div class="w-11 h-11 rounded-2xl bg-blue-50 text-blue-600 flex items-center justify-center font-black text-lg shrink-0">📝</div>  
                            <div class="min-w-0">  
                                <div id="home-stat-exams" class="text-xl font-black text-slate-800">0</div>  
                                <div class="text-xs font-bold text-slate-500 truncate">اختبارات إلكترونية</div>  
                            </div>  
                        </div>  
                        <div class="bg-white rounded-2xl border border-slate-200 p-4 shadow-sm flex items-center gap-3">  
                            <div class="w-11 h-11 rounded-2xl bg-amber-50 text-amber-600 flex items-center justify-center font-black text-lg shrink-0">📰</div>  
                            <div class="min-w-0">  
                                <div id="home-stat-news" class="text-xl font-black text-slate-800">0</div>  
                                <div class="text-xs font-bold text-slate-500 truncate">أخبار اليوم</div>  
                            </div>  
                        </div>  
                        <div class="bg-white rounded-2xl border border-slate-200 p-4 shadow-sm flex items-center gap-3">  
                            <div class="w-11 h-11 rounded-2xl bg-emerald-50 text-emerald-600 flex items-center justify-center font-black text-lg shrink-0">💬</div>  
                            <div class="min-w-0">  
                                <div id="home-stat-messages" class="text-xl font-black text-slate-800">0</div>  
                                <div class="text-xs font-bold text-slate-500 truncate">رسائل متبادلة</div>  
                            </div>  
                        </div>  
                    </div>  
  
                    <!-- Quick Access Grid -->  
                    <div>  
                        <h3 class="text-base sm:text-lg font-extrabold text-slate-800 mb-3 px-1">الوصول السريع لأقسام المنصة</h3>  
                        <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-4">  
                            <button type="button" onclick="switchSection('homework')"  
                                class="text-right bg-white hover:border-iks-400 rounded-2xl border border-slate-200 p-5 shadow-sm hover:shadow-md transition-all group">  
                                <div class="w-11 h-11 rounded-xl bg-orange-50 text-orange-600 flex items-center justify-center text-xl mb-3 group-hover:scale-105 transition-transform">📚</div>  
                                <div class="font-extrabold text-slate-800 text-base">الفروض المنزلية</div>  
                                <div class="text-xs text-slate-500 mt-1">تابع واجباتك المنزلية ومواعيد تسليمها أولاً بأول.</div>  
                            </button>  
  
                            <button type="button" onclick="switchSection('schedule')"  
                                class="text-right bg-white hover:border-iks-400 rounded-2xl border border-slate-200 p-5 shadow-sm hover:shadow-md transition-all group">  
                                <div class="w-11 h-11 rounded-xl bg-iks-50 text-iks-600 flex items-center justify-center text-xl mb-3 group-hover:scale-105 transition-transform">📅</div>  
                                <div class="font-extrabold text-slate-800 text-base">الجدول الدراسي</div>  
                                <div class="text-xs text-slate-500 mt-1">تابع حصصك الأسبوعية من الأحد إلى الخميس بسهولة.</div>  
                            </button>  
  
                            <button type="button" onclick="switchSection('exam-dates')"  
                                class="text-right bg-white hover:border-iks-400 rounded-2xl border border-slate-200 p-5 shadow-sm hover:shadow-md transition-all group">  
                                <div class="w-11 h-11 rounded-xl bg-amber-50 text-amber-600 flex items-center justify-center text-xl mb-3 group-hover:scale-105 transition-transform">⏰</div>  
                                <div class="font-extrabold text-slate-800 text-base">مواعيد الامتحانات</div>  
                                <div class="text-xs text-slate-500 mt-1">اعرف تواريخ وأوقات وقاعات الامتحانات القادمة.</div>  
                            </button>  
  
                            <button type="button" onclick="switchSection('news')"  
                                class="text-right bg-white hover:border-iks-400 rounded-2xl border border-slate-200 p-5 shadow-sm hover:shadow-md transition-all group">  
                                <div class="w-11 h-11 rounded-xl bg-blue-50 text-blue-600 flex items-center justify-center text-xl mb-3 group-hover:scale-105 transition-transform">📰</div>  
                                <div class="font-extrabold text-slate-800 text-base">الأخبار اليومية</div>  
                                <div class="text-xs text-slate-500 mt-1">آخر إعلانات المدرسة والأنشطة اليومية للطلبة.</div>  
                            </button>  
  
                            <button type="button" onclick="switchSection('messages')"  
                                class="text-right bg-white hover:border-iks-400 rounded-2xl border border-slate-200 p-5 shadow-sm hover:shadow-md transition-all group">  
                                <div class="w-11 h-11 rounded-xl bg-emerald-50 text-emerald-600 flex items-center justify-center text-xl mb-3 group-hover:scale-105 transition-transform">💬</div>  
                                <div class="font-extrabold text-slate-800 text-base">رسائل الطالب والأستاذ</div>  
                                <div class="text-xs text-slate-500 mt-1">تواصل مباشر مع الأساتذة بالرسائل والصور والصوت.</div>  
                            </button>  
  
                            <button type="button" onclick="switchSection('ai-assistant')"  
                                class="text-right bg-white hover:border-iks-400 rounded-2xl border border-slate-200 p-5 shadow-sm hover:shadow-md transition-all group">  
                                <div class="w-11 h-11 rounded-xl bg-purple-50 text-purple-600 flex items-center justify-center text-xl mb-3 group-hover:scale-105 transition-transform">✨</div>  
                                <div class="font-extrabold text-slate-800 text-base">مساعد الكتب الذكي</div>  
                                <div class="text-xs text-slate-500 mt-1">ارفع كتاباً أو نصاً دراسياً لتحليله وتلخيصه فوراً.</div>  
                            </button>  
  
                            <button type="button" onclick="switchSection('smart-tools')"  
                                class="text-right bg-white hover:border-iks-400 rounded-2xl border border-slate-200 p-5 shadow-sm hover:shadow-md transition-all group">  
                                <div class="w-11 h-11 rounded-xl bg-rose-50 text-rose-600 flex items-center justify-center text-xl mb-3 group-hover:scale-105 transition-transform">🚀</div>  
                                <div class="font-extrabold text-slate-800 text-base">أدوات الذكاء الاصطناعي</div>  
                                <div class="text-xs text-slate-500 mt-1">مُنشئ خطط المذاكرة ومُبسّط الدروس والمفاهيم.</div>  
                            </button>  
                        </div>  
                    </div>  
                </section>  
  
                <!-- SECTION 1: Smart Book AI Assistant -->  
                <section id="section-ai-assistant" class="hidden space-y-5">  
                    <div class="bg-white rounded-2xl border border-slate-200 p-6 shadow-sm flex flex-col sm:flex-row sm:items-center justify-between gap-4">  
                        <div>  
                            <h2 class="text-xl sm:text-2xl font-extrabold text-slate-800 mb-1">مساعد الكتب الذكي</h2>  
                            <p id="chat-subtitle" class="text-slate-500 text-sm">ارفع كتاباً أو ابدأ بطرح سؤال عام</p>  
                        </div>  
                        <div class="flex flex-wrap items-center gap-2">  
                            <span id="book-status-badge" class="hidden text-xs font-bold bg-emerald-50 text-emerald-700 border border-emerald-200 px-3 py-1.5 rounded-full">  
                                كتاب نشط ✓  
                            </span>  
                            <button type="button" onclick="resetChat()"  
                                class="bg-slate-100 hover:bg-slate-200 text-slate-700 font-bold text-xs px-3.5 py-2 rounded-xl transition-colors">  
                                مسح المحادثة  
                            </button>  
                        </div>  
                    </div>  
  
                    <div class="grid grid-cols-1 lg:grid-cols-12 gap-5">  
                        <!-- Upload & Paste Book Sidebar -->  
                        <div class="lg:col-span-4 space-y-4">  
                            <div class="bg-white rounded-2xl border border-slate-200 p-5 shadow-sm space-y-3">  
                                <h3 class="font-extrabold text-slate-800 text-sm sm:text-base">رفع كتاب أو مستند</h3>  
                                <label class="block w-full cursor-pointer rounded-2xl border-2 border-dashed border-iks-200 hover:border-iks-500 bg-iks-50/50 hover:bg-iks-50 p-5 text-center transition-all">  
                                    <div class="text-2xl mb-1.5">📄</div>  
                                    <div class="text-xs sm:text-sm font-extrabold text-iks-700">اضغط لاختيار ملف PDF أو TXT</div>  
                                    <div class="text-[11px] text-slate-500 mt-1">سيتم استخراج النص وتحليله محلياً فوراً</div>  
                                    <input id="book-file-input" type="file" accept=".pdf,.txt,.md" class="hidden" onchange="handleFileUpload(event)">  
                                </label>  
                            </div>  
  
                            <div class="bg-white rounded-2xl border border-slate-200 p-5 shadow-sm space-y-3">  
                                <h3 class="font-extrabold text-slate-800 text-sm sm:text-base">أو الصق نص الدرس مباشرة</h3>  
                                <textarea id="paste-book-text" rows="4" dir="rtl" placeholder="الصق نص الكتاب أو الدرس هنا..."  
                                    class="w-full rounded-xl border border-slate-200 bg-slate-50 p-3 text-sm text-slate-800 focus:bg-white focus:outline-none focus:border-iks-600 focus:ring-2 focus:ring-iks-100"></textarea>  
                                <button type="button" onclick="loadPastedText()"  
                                    class="w-full bg-iks-600 hover:bg-iks-700 text-white font-bold text-xs sm:text-sm py-2.5 rounded-xl transition-colors">  
                                    تحليل النص المضاف  
                                </button>  
                            </div>  
  
                            <!-- Active Book Info Card -->  
                            <div id="active-book-card" class="hidden bg-white rounded-2xl border border-emerald-200 p-4 shadow-sm space-y-2">  
                                <div class="flex items-start justify-between gap-2">  
                                    <div class="min-w-0">  
                                        <div id="active-book-name" class="font-extrabold text-sm text-slate-800 truncate">كتاب دراسي</div>  
                                        <div id="active-book-meta" class="text-[11px] text-emerald-700 font-bold">0 كلمة • 0 KB</div>  
                                    </div>  
                                    <button type="button" onclick="clearBook()" class="text-xs font-bold text-iks-600 hover:underline shrink-0">إزالة</button>  
                                </div>  
                                <p id="active-book-preview" dir="rtl" class="text-xs text-slate-500 line-clamp-3 leading-relaxed"></p>  
                            </div>  
                        </div>  
  
                        <!-- Chat Area -->  
                        <div class="lg:col-span-8 bg-white rounded-2xl border border-slate-200 shadow-sm overflow-hidden flex flex-col h-[540px] min-w-0">  
                            <!-- Chat Messages -->  
                            <div id="chat-messages" class="flex-1 overflow-y-auto overflow-x-hidden p-4 space-y-3 bg-white w-full min-w-0">  
                                <div class="flex items-start gap-3 chat-bubble-enter w-full min-w-0">  
                                    <div class="w-8 h-8 rounded-full bg-iks-600 text-white flex items-center justify-center shrink-0 text-xs font-bold">AI</div>  
                                    <div dir="rtl" class="bg-slate-100 text-slate-900 rounded-2xl rounded-tr-none px-4 py-3 text-[15px] font-medium leading-7 max-w-[85%] min-w-0 break-words">  
                                        مرحباً بك في <strong>مساعد الكتب الذكي</strong>! ارفع ملف كتاب (PDF أو TXT) أو الصق نص الدرس، ثم اسألني أي سؤال أو استخدم الأزرار السريعة بالأسفل.  
                                    </div>  
                                </div>  
                            </div>  
  
                            <!-- Quick Action Buttons -->  
                            <div class="px-3 pt-2.5 pb-1 border-t border-slate-100 bg-slate-50/70 flex flex-wrap gap-2">  
                                <button type="button" onclick="sendQuickPrompt('لخّص لي الكتاب')"  
                                    class="text-xs font-bold bg-white hover:bg-iks-50 text-iks-700 border border-iks-200 px-3 py-1.5 rounded-full transition-colors">  
                                    ✨ لخّص لي الكتاب  
                                </button>  
                                <button type="button" onclick="sendQuickPrompt('استخرج أهم المفاهيم')"  
                                    class="text-xs font-bold bg-white hover:bg-iks-50 text-slate-700 border border-slate-200 px-3 py-1.5 rounded-full transition-colors">  
                                    💡 استخرج أهم المفاهيم  
                                </button>  
                                <button type="button" onclick="sendQuickPrompt('اصنع لي أسئلة اختبار')"  
                                    class="text-xs font-bold bg-white hover:bg-iks-50 text-slate-700 border border-slate-200 px-3 py-1.5 rounded-full transition-colors">  
                                    📝 اصنع لي أسئلة اختبار  
                                </button>  
                            </div>  
  
                            <!-- Chat Input Form -->  
                            <form onsubmit="handleChatSubmit(event)" class="p-3 border-t border-slate-200 bg-slate-50/80 flex items-center gap-2">  
                                <input id="chat-input" type="text" dir="rtl" placeholder="اكتب سؤالك عن الكتاب هنا..."  
                                    class="flex-1 min-w-0 rounded-xl border border-slate-200 bg-white px-4 py-2.5 text-sm text-slate-800 focus:outline-none focus:border-iks-600 focus:ring-2 focus:ring-iks-100">  
                                <button type="submit"  
                                    class="bg-iks-600 hover:bg-iks-700 text-white font-bold text-xs sm:text-sm px-5 py-2.5 rounded-xl transition-colors shrink-0">  
                                    إرسال  
                                </button>  
                            </form>  
                        </div>  
                    </div>  
                </section>  
  
                <!-- SECTION 2: Student & Teacher Messages -->  
                <section id="section-messages" class="hidden space-y-5">  
                    <div class="bg-white rounded-2xl border border-slate-200 p-6 shadow-sm flex flex-col sm:flex-row sm:items-center justify-between gap-4">  
                        <div>  
                            <h2 class="text-xl sm:text-2xl font-extrabold text-slate-800 mb-1">رسائل الطالب والأستاذ</h2>  
                            <p class="text-slate-500 text-sm">تواصل مباشر مع الأساتذة عبر الرسائل النصية، الصور، والرسائل الصوتية.</p>  
                        </div>  
                        <button type="button" onclick="toggleAccountManager()"  
                            class="bg-iks-50 hover:bg-iks-100 text-iks-700 border border-iks-200 font-bold text-xs px-4 py-2.5 rounded-xl transition-colors shrink-0">  
                            + إضافة / إدارة الحسابات  
                        </button>  
                    </div>  
  
                    <!-- Account Manager Card (Hidden by default) -->  
                    <div id="accounts-manager-card" class="hidden bg-white rounded-2xl border border-slate-200 p-5 shadow-sm space-y-3">  
                        <h3 class="font-extrabold text-slate-800 text-sm sm:text-base">إنشاء حساب أستاذ أو طالب جديد للمراسلة</h3>  
                        <div class="grid grid-cols-1 sm:grid-cols-4 gap-3">  
                            <select id="new-acc-role" class="rounded-xl border border-slate-200 bg-slate-50 px-3 py-2.5 text-sm font-bold text-slate-700">  
                                <option value="teacher">حساب أستاذ</option>  
                                <option value="student">حساب طالب</option>  
                            </select>  
                            <input id="new-acc-name" type="text" placeholder="الاسم الكامل..."  
                                class="rounded-xl border border-slate-200 bg-slate-50 px-3.5 py-2.5 text-sm">  
                            <input id="new-acc-detail" type="text" placeholder="المادة / الصف (اختياري)"  
                                class="rounded-xl border border-slate-200 bg-slate-50 px-3.5 py-2.5 text-sm">  
                            <button type="button" onclick="addMessageAccount()"  
                                class="bg-iks-600 hover:bg-iks-700 text-white font-bold text-xs sm:text-sm px-4 py-2.5 rounded-xl transition-colors">  
                                حفظ وإضافة الحساب  
                            </button>  
                        </div>  
                    </div>  
  
                    <div class="grid grid-cols-1 lg:grid-cols-12 gap-5">  
                        <!-- Teachers List & Student Selector -->  
                        <div class="lg:col-span-4 space-y-4">  
                            <div class="bg-white rounded-2xl border border-slate-200 p-4 shadow-sm space-y-2">  
                                <label for="active-student-account" class="block text-xs font-extrabold text-slate-700">حساب الطالب النشط:</label>  
                                <select id="active-student-account" class="w-full rounded-xl border border-slate-200 bg-slate-50 px-3 py-2.5 text-sm font-bold text-slate-700">  
                                    <!-- Populated via JS -->  
                                </select>  
                            </div>  
  
                            <div class="bg-white rounded-2xl border border-slate-200 p-4 shadow-sm space-y-3">  
                                <div class="flex items-center justify-between">  
                                    <h3 class="font-extrabold text-slate-800 text-sm">قائمة حسابات الأساتذة</h3>  
                                    <span id="teachers-count-badge" class="text-[11px] font-bold bg-iks-50 text-iks-700 px-2 py-0.5 rounded-full">0</span>  
                                </div>  
                                <div id="teachers-accounts-list" class="space-y-2 max-h-80 overflow-y-auto">  
                                    <!-- Populated via JS -->  
                                </div>  
                            </div>  
                        </div>  
  
                        <!-- Chat Area -->  
                        <div class="lg:col-span-8 bg-white rounded-2xl border border-slate-200 shadow-sm overflow-hidden flex flex-col h-[520px]">  
                            <div class="px-5 py-3.5 border-b border-slate-200 bg-slate-50/80 flex items-center justify-between gap-3">  
                                <div class="min-w-0">  
                                    <div id="selected-teacher-name" class="font-extrabold text-sm text-slate-800 truncate">اختر حساب أستاذ للبدء</div>  
                                    <div id="selected-teacher-info" class="text-xs text-slate-500 truncate">بيانات الأستاذ ستظهر هنا عند الضغط على حسابه</div>  
                                </div>  
                                <span id="selected-teacher-status" class="hidden text-[11px] font-bold bg-emerald-50 text-emerald-700 border border-emerald-200 px-2.5 py-1 rounded-full shrink-0">متصل</span>  
                            </div>  
  
                            <!-- Messages List -->  
                            <div id="st-messages-list" class="flex-1 overflow-y-auto overflow-x-hidden p-4 space-y-3 bg-white">  
                                <!-- Populated via JS -->  
                            </div>  
  
                            <!-- Attachment Preview -->  
                            <div id="msg-attachment-preview" class="hidden px-4 py-2 bg-iks-50 border-t border-iks-100 flex items-center justify-between gap-2 text-xs font-bold text-iks-700">  
                                <span id="msg-attachment-label" class="truncate"></span>  
                                <button type="button" onclick="clearMessageAttachment()" class="text-iks-700 hover:underline shrink-0">إلغاء المرفق</button>  
                            </div>  
  
                            <!-- Message Input Form -->  
                            <form onsubmit="sendStudentTeacherMessage(event)" class="p-3 border-t border-slate-200 bg-slate-50/80 flex flex-wrap sm:flex-nowrap items-center gap-2">  
                                <label class="cursor-pointer bg-white hover:bg-slate-100 border border-slate-200 text-slate-700 text-xs font-bold px-3 py-2.5 rounded-xl shrink-0 transition-colors" title="إرفاق صورة">  
                                    📷  
                                    <input id="msg-image-input" type="file" accept="image/*" class="hidden" onchange="handleMessageImageSelect(event)">  
                                </label>  
                                <button type="button" id="voice-record-btn" onclick="toggleVoiceRecording()"  
                                    class="bg-white hover:bg-slate-100 border border-slate-200 text-slate-700 text-xs font-bold px-3 py-2.5 rounded-xl shrink-0 transition-colors flex items-center gap-1">  
                                    <span>🎤</span>  
                                    <span id="voice-record-label">صوت</span>  
                                </button>  
                                <input id="msg-body-input" type="text" dir="rtl" placeholder="اكتب رسالتك هنا..."  
                                    class="flex-1 min-w-0 rounded-xl border border-slate-200 bg-white px-4 py-2.5 text-sm text-slate-800 focus:outline-none focus:border-iks-600 focus:ring-2 focus:ring-iks-100">  
                                <button type="submit"  
                                    class="bg-iks-600 hover:bg-iks-700 text-white font-bold text-xs sm:text-sm px-5 py-2.5 rounded-xl transition-colors shrink-0">  
                                    إرسال  
                                </button>  
                            </form>  
                        </div>  
                    </div>  
                </section>  
  
                <!-- SECTION 9: Dedicated Admin Control Center -->  
                <section id="section-exams" class="hidden space-y-5">  
                    <div class="bg-white rounded-2xl border border-slate-200 p-6 shadow-sm">  
                        <h2 class="text-xl sm:text-2xl font-extrabold text-slate-800 mb-1">نظام الاختبارات الإلكترونية</h2>  
                        <p class="text-slate-500 text-sm">يرفع الأستاذ الأسئلة والأجوبة النموذجية، ويصل للطالب إشعار للموافقة وحل الاختبار، ثم يقوم الذكاء الاصطناعي برصد الدرجة تلقائياً.</p>  
                    </div>  
  
                    <!-- Teacher Create Exam Card -->  
                    <div class="bg-white rounded-2xl border border-slate-200 p-6 shadow-sm space-y-4">  
                        <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2">  
                            <h3 class="font-extrabold text-slate-800 text-base">إنشاء اختبار جديد وإرسال إشعار للطالب (للأستاذ)</h3>  
                            <button type="button" onclick="aiGenerateExamQuestions()" class="bg-iks-50 hover:bg-iks-100 text-iks-700 border border-iks-200 font-bold text-xs px-3.5 py-2 rounded-xl transition-colors">  
                                ✨ اقتراح أسئلة (صح وخطأ + اختيار متعدد) من كتاب المادة  
                            </button>  
                        </div>  
                        <div class="grid grid-cols-1 md:grid-cols-4 gap-4">  
                            <div>  
                                <label class="block text-xs font-bold text-slate-700 mb-1">المادة الدراسية</label>  
                                <select id="exam-subject" class="w-full rounded-xl border border-slate-200 bg-slate-50 px-3.5 py-2.5 text-sm font-bold text-slate-700">  
                                    <!-- Populated dynamically with subjects -->  
                                </select>  
                            </div>  
                            <div>  
                                <label class="block text-xs font-bold text-slate-700 mb-1">عنوان الاختبار</label>  
                                <input id="exam-title" type="text" placeholder="مثال: اختبار الوحدة الأولى"  
                                    class="w-full rounded-xl border border-slate-200 bg-slate-50 px-3.5 py-2.5 text-sm">  
                            </div>  
                            <div>  
                                <label class="block text-xs font-bold text-slate-700 mb-1">اسم الأستاذ</label>  
                                <input id="exam-teacher" type="text" placeholder="اكتب اسم الأستاذ..."  
                                    class="w-full rounded-xl border border-slate-200 bg-slate-50 px-3.5 py-2.5 text-sm">  
                            </div>  
                            <div>  
                                <label class="block text-xs font-bold text-slate-700 mb-1">اسم الطالب المستهدف</label>  
                                <input id="exam-student" type="text" placeholder="اكتب اسم الطالب..."  
                                    class="w-full rounded-xl border border-slate-200 bg-slate-50 px-3.5 py-2.5 text-sm">  
                            </div>  
                        </div>  
  
                        <div id="exam-questions-builder" class="space-y-3">  
                            <!-- Question rows added here -->  
                        </div>  
  
                        <div class="flex flex-wrap items-center gap-2.5">  
                            <button type="button" onclick="addExamQuestionRow('tf')" class="bg-slate-100 hover:bg-slate-200 text-slate-800 font-bold text-xs px-3.5 py-2.5 rounded-xl transition-colors">  
                                + إضافة سؤال صح وخطأ  
                            </button>  
                            <button type="button" onclick="addExamQuestionRow('mcq')" class="bg-slate-100 hover:bg-slate-200 text-slate-800 font-bold text-xs px-3.5 py-2.5 rounded-xl transition-colors">  
                                + إضافة سؤال اختيار من متعدد  
                            </button>  
                            <button type="button" onclick="createAndNotifyExam()" class="bg-iks-600 hover:bg-iks-700 text-white font-bold text-sm px-6 py-2.5 rounded-xl transition-colors shadow-sm">  
                                إرسال الاختبار وإشعار الطالب  
                            </button>  
                        </div>  
                    </div>  
  
                    <!-- Student Notifications & Active Exam Area -->  
                    <div id="exams-list-container" class="space-y-4">  
                        <!-- Populated via JS -->  
                    </div>  
                </section>  
  
                <!-- SECTION 5: Daily News -->  
                <section id="section-news" class="hidden space-y-5">  
                    <div class="bg-white rounded-2xl border border-slate-200 p-6 shadow-sm flex flex-col sm:flex-row sm:items-center justify-between gap-4">  
                        <div>  
                            <h2 class="text-xl sm:text-2xl font-extrabold text-slate-800 mb-1">الأخبار اليومية - جودام IKS</h2>  
                            <p class="text-slate-500 text-sm">آخر أخبار المدرسة والأنشطة اليومية للصف الثاني الثانوي.</p>  
                        </div>  
                        <button type="button" onclick="aiDigestNews()" class="bg-iks-50 hover:bg-iks-100 text-iks-700 border border-iks-200 font-bold text-xs px-4 py-2.5 rounded-xl transition-colors">  
                            ✨ ملخص أخبار اليوم بالذكاء الاصطناعي  
                        </button>  
                    </div>  
                    <div id="ai-news-summary-box" class="hidden bg-iks-50 border border-iks-200 rounded-2xl p-4 text-sm text-slate-800 leading-relaxed"></div>  
                    <div class="grid grid-cols-1 md:grid-cols-2 gap-4" id="news-grid"></div>  
                </section>  
  
                <!-- SECTION 6: Exam Dates -->  
                <section id="section-exam-dates" class="hidden space-y-5">  
                    <div class="bg-white rounded-2xl border border-slate-200 p-6 shadow-sm flex flex-col sm:flex-row sm:items-center justify-between gap-4">  
                        <div>  
                            <h2 class="text-xl sm:text-2xl font-extrabold text-slate-800 mb-1">مواعيد الامتحانات</h2>  
                            <p class="text-slate-500 text-sm">جدول مواعيد الاختبارات الشهرية والفصلية للصف الثاني الثانوي.</p>  
                        </div>  
                        <button type="button" onclick="aiExamPrepAdvice()" class="bg-iks-50 hover:bg-iks-100 text-iks-700 border border-iks-200 font-bold text-xs px-4 py-2.5 rounded-xl transition-colors">  
                            ✨ نصيحة مراجعة للامتحانات بالذكاء الاصطناعي  
                        </button>  
                    </div>  
                    <div id="ai-exam-advice-box" class="hidden bg-iks-50 border border-iks-200 rounded-2xl p-4 text-sm text-slate-800 leading-relaxed"></div>  
                    <div class="bg-white rounded-2xl border border-slate-200 overflow-hidden shadow-sm">  
                        <div class="overflow-x-auto">  
                            <table class="w-full text-right text-sm">  
                                <thead class="bg-slate-50 border-b border-slate-200 text-slate-700 font-bold">  
                                    <tr>  
                                        <th class="py-3.5 px-4">المادة</th>  
                                        <th class="py-3.5 px-4">التاريخ</th>  
                                        <th class="py-3.5 px-4">الوقت</th>  
                                        <th class="py-3.5 px-4">القاعة</th>  
                                    </tr>  
                                </thead>  
                                <tbody id="exam-dates-tbody" class="divide-y divide-slate-100"></tbody>  
                            </table>  
                        </div>  
                    </div>  
                </section>  
  
                <!-- SECTION: Homework (الفروض المنزلية) -->  
                <section id="section-homework" class="hidden space-y-5">  
                    <div class="bg-white rounded-2xl border border-slate-200 p-6 shadow-sm flex flex-col sm:flex-row sm:items-center justify-between gap-4">  
                        <div>  
                            <h2 class="text-xl sm:text-2xl font-extrabold text-slate-800 mb-1">الفروض المنزلية والواجبات</h2>  
                            <p class="text-slate-500 text-sm">قائمة الواجبات المنزلية المطلوبة من الطلبة، يتم إضافتها وإدارتها من قِبل الأستاذ أو الأدمن.</p>  
                        </div>  
                        <span id="homework-count-badge" class="inline-flex items-center gap-1.5 text-xs font-extrabold bg-orange-50 text-orange-700 border border-orange-200 px-3.5 py-2 rounded-full self-start sm:self-auto shrink-0">  
                            0 واجبات  
                        </span>  
                    </div>  
                    <div id="homework-list-container" class="grid grid-cols-1 md:grid-cols-2 gap-4">  
                        <!-- Populated dynamically via JS -->  
                    </div>  
                </section>  
  
                <!-- SECTION 7: Study Schedule -->  
                <section id="section-schedule" class="hidden space-y-5">  
                    <div class="bg-white rounded-2xl border border-slate-200 p-6 shadow-sm flex flex-col sm:flex-row sm:items-center justify-between gap-4">  
                        <div>  
                            <h2 class="text-xl sm:text-2xl font-extrabold text-slate-800 mb-1">الجدول الدراسي الأسبوعي</h2>  
                            <p class="text-slate-500 text-sm">توزيع الحصص الدراسية للصف الثاني الثانوي من الأحد إلى الخميس.</p>  
                        </div>  
                        <button type="button" onclick="aiOptimizeSchedule()" class="bg-iks-50 hover:bg-iks-100 text-iks-700 border border-iks-200 font-bold text-xs px-4 py-2.5 rounded-xl transition-colors">  
                            ✨ خطة مذاكرة ذكية للجدول بالذكاء الاصطناعي  
                        </button>  
                    </div>  
                    <div id="ai-schedule-box" class="hidden bg-iks-50 border border-iks-200 rounded-2xl p-4 text-sm text-slate-800 leading-relaxed"></div>  
                    <div class="bg-white rounded-2xl border border-slate-200 overflow-hidden shadow-sm">  
                        <div class="overflow-x-auto">  
                            <table class="w-full text-right text-sm">  
                                <thead class="bg-slate-50 border-b border-slate-200 text-slate-700 font-bold">  
                                    <tr>  
                                        <th class="py-3.5 px-4">اليوم</th>  
                                        <th class="py-3.5 px-4">الحصة 1</th>  
                                        <th class="py-3.5 px-4">الحصة 2</th>  
                                        <th class="py-3.5 px-4">الحصة 3</th>  
                                        <th class="py-3.5 px-4">الحصة 4</th>  
                                    </tr>  
                                </thead>  
                                <tbody id="schedule-tbody" class="divide-y divide-slate-100"></tbody>  
                            </table>  
                        </div>  
                    </div>  
                </section>  
  
                <!-- SECTION 8: Smart Study Tools (Study Plan & Concept Explainer) -->  
                <section id="section-smart-tools" class="hidden space-y-5">  
                    <div class="bg-white rounded-2xl border border-slate-200 p-6 shadow-sm">  
                        <h2 class="text-xl sm:text-2xl font-extrabold text-slate-800 mb-1">أدوات رفع المستوى بالذكاء الاصطناعي</h2>  
                        <p class="text-slate-500 text-sm">أنشئ خطة مذاكرة مخصصة أو اطلب تبسيط أي درس أو قاعدة علمية فوراً.</p>  
                    </div>  
                    <div class="grid grid-cols-1 lg:grid-cols-2 gap-5">  
                        <div class="bg-white rounded-2xl border border-slate-200 p-5 shadow-sm space-y-3">  
                            <h3 class="font-bold text-slate-800 text-base">مُنشئ خطة المذاكرة الذكي</h3>  
                            <input id="study-goal-input" type="text" placeholder="اكتب المادة أو الهدف (مثال: مراجعة الفيزياء والرياضيات)"  
                                class="w-full rounded-xl border border-slate-200 bg-slate-50 px-3.5 py-2.5 text-sm">  
                            <button type="button" onclick="generateSmartStudyPlan()" class="w-full bg-iks-600 hover:bg-iks-700 text-white font-bold text-sm py-2.5 rounded-xl transition-colors">  
                                إنشاء خطة مذاكرة ذكية  
                            </button>  
                            <div id="study-plan-result" class="hidden bg-slate-50 rounded-xl p-4 text-xs sm:text-sm text-slate-700 leading-relaxed border border-slate-200"></div>  
                        </div>  
  
                        <div class="bg-white rounded-2xl border border-slate-200 p-5 shadow-sm space-y-3">  
                            <h3 class="font-bold text-slate-800 text-base">مُبسّط الدروس والمفاهيم</h3>  
                            <input id="concept-simplify-input" type="text" placeholder="اكتب مصطلحاً أو قاعدة (مثال: قانون نيوتن الثاني)"  
                                class="w-full rounded-xl border border-slate-200 bg-slate-50 px-3.5 py-2.5 text-sm">  
                            <button type="button" onclick="simplifyConceptWithAI()" class="w-full bg-slate-800 hover:bg-slate-900 text-white font-bold text-sm py-2.5 rounded-xl transition-colors">  
                                اشرح وبسّط بالذكاء الاصطناعي  
                            </button>  
                            <div id="concept-simplify-result" class="hidden bg-slate-50 rounded-xl p-4 text-xs sm:text-sm text-slate-700 leading-relaxed border border-slate-200"></div>  
                        </div>  
                    </div>  
                </section>  
  
                <!-- SECTION 9: Dedicated Admin Control Center (After Smart Tools) -->  
                <section id="section-admin-panel" class="hidden space-y-5">  
                    <div class="bg-white rounded-2xl border border-slate-200 p-6 shadow-sm">  
                        <span class="text-xs font-bold bg-iks-50 text-iks-700 px-2.5 py-1 rounded-full">نظام الأدمن الخاص</span>  
                        <h2 class="text-xl sm:text-2xl font-extrabold text-slate-800 mt-2 mb-1">لوحة تحكم الأدمن الكاملة</h2>  
                        <p class="text-slate-500 text-sm">ارفع كتب المواد، أضف مواد جديدة، وتحكم بالكامل في الأخبار، مواعيد الامتحانات، الجدول الدراسي، ورسائل الطلبة.</p>  
                    </div>  
  
                    <!-- 1. Add New Subject & Upload Subject Books -->  
                    <div class="bg-white rounded-2xl border border-slate-200 p-6 shadow-sm space-y-4">  
                        <h3 class="font-extrabold text-slate-800 text-base">إضافة مادة جديدة ورفع كتب المواد للذكاء الاصطناعي</h3>  
                        <div class="flex flex-col sm:flex-row gap-3">  
                            <input id="new-subject-name" type="text" placeholder="اكتب اسم مادة جديدة (مثال: الجغرافيا أو التاريخ)..."  
                                class="flex-1 rounded-xl border border-slate-200 bg-slate-50 px-3.5 py-2.5 text-sm">  
                            <button type="button" onclick="addCustomSubject()" class="bg-slate-800 hover:bg-slate-900 text-white font-bold text-xs px-5 py-2.5 rounded-xl transition-colors shrink-0">  
                                + إضافة المادة  
                            </button>  
                        </div>  
  
                        <div class="grid grid-cols-1 md:grid-cols-3 gap-3 pt-2">  
                            <select id="admin-book-subject" class="rounded-xl border border-slate-200 bg-slate-50 px-3.5 py-2.5 text-sm font-bold text-slate-700">  
                                <!-- Populated with subjects -->  
                            </select>  
                            <input id="admin-book-file" type="file" accept=".pdf,.txt,.md"  
                                class="rounded-xl border border-slate-200 bg-slate-50 px-3 py-2 text-xs text-slate-700">  
                            <button type="button" onclick="adminUploadSubjectBook()" class="bg-iks-600 hover:bg-iks-700 text-white font-bold text-xs px-4 py-2.5 rounded-xl transition-colors">  
                                رفع وتحليل كتاب المادة  
                            </button>  
                        </div>  
                        <textarea id="admin-book-text" rows="3" placeholder="أو الصق محتوى كتاب المادة هنا وسيقوم الذكاء الاصطناعي بتحليله وتوليد أسئلة مقترحة منه فوراً..."  
                            class="w-full rounded-xl border border-slate-200 bg-slate-50 p-3 text-xs text-slate-700"></textarea>  
  
                        <div id="admin-subjects-books-list" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-3 pt-2"></div>  
                    </div>  
  
                    <!-- 2. Manage News, Exam Dates, Schedule & Student Messages -->  
                    <div class="grid grid-cols-1 lg:grid-cols-2 gap-5">  
                        <!-- Add Daily News -->  
                        <div class="bg-white rounded-2xl border border-slate-200 p-5 shadow-sm space-y-3">  
                            <h3 class="font-bold text-slate-800 text-base">إضافة خبر يومي جديد</h3>  
                            <input id="admin-news-tag" type="text" placeholder="التصنيف (مثال: إعلان إداري)"  
                                class="w-full rounded-xl border border-slate-200 bg-slate-50 px-3.5 py-2 text-sm">  
                            <input id="admin-news-title" type="text" placeholder="عنوان الخبر..."  
                                class="w-full rounded-xl border border-slate-200 bg-slate-50 px-3.5 py-2 text-sm">  
                            <textarea id="admin-news-body" rows="2" placeholder="تفاصيل الخبر..."  
                                class="w-full rounded-xl border border-slate-200 bg-slate-50 p-3 text-sm"></textarea>  
                            <button type="button" onclick="adminAddNews()" class="w-full bg-iks-600 hover:bg-iks-700 text-white font-bold text-xs py-2.5 rounded-xl transition-colors">  
                                نشر الخبر اليومي  
                            </button>  
                        </div>  
  
                        <!-- Add/Control Exam Dates -->  
                        <div class="bg-white rounded-2xl border border-slate-200 p-5 shadow-sm space-y-3">  
                            <h3 class="font-bold text-slate-800 text-base">التحكم في مواعيد الامتحانات</h3>  
                            <div class="grid grid-cols-2 gap-2.5">  
                                <select id="admin-exam-subject"  
                                    class="rounded-xl border border-slate-200 bg-slate-50 px-3 py-2 text-sm font-bold text-slate-700">  
                                    <!-- Populated dynamically with subjects -->  
                                </select>  
                                <input id="admin-exam-date" type="text" placeholder="التاريخ (مثال: 2026/12/30)"  
                                    class="rounded-xl border border-slate-200 bg-slate-50 px-3 py-2 text-sm">  
                                <input id="admin-exam-time" type="text" placeholder="الوقت (مثال: 09:00 صباحاً)"  
                                    class="rounded-xl border border-slate-200 bg-slate-50 px-3 py-2 text-sm">  
                                <input id="admin-exam-room" type="text" placeholder="القاعة (مثال: قاعة 105)"  
                                    class="rounded-xl border border-slate-200 bg-slate-50 px-3 py-2 text-sm">  
                            </div>  
                            <button type="button" onclick="adminAddExamDate()" class="w-full bg-iks-600 hover:bg-iks-700 text-white font-bold text-xs py-2.5 rounded-xl transition-colors">  
                                إضافة موعد امتحان  
                            </button>  
                        </div>  
  
                        <!-- Control Study Schedule -->  
                        <div class="bg-white rounded-2xl border border-slate-200 p-5 shadow-sm space-y-3">  
                            <h3 class="font-bold text-slate-800 text-base">تعديل الجدول الدراسي</h3>  
                            <select id="admin-sched-day" class="w-full rounded-xl border border-slate-200 bg-slate-50 px-3.5 py-2 text-sm font-bold">  
                                <option value="الأحد">الأحد</option>  
                                <option value="الإثنين">الإثنين</option>  
                                <option value="الثلاثاء">الثلاثاء</option>  
                                <option value="الأربعاء">الأربعاء</option>  
                                <option value="الخميس">الخميس</option>  
                            </select>  
                            <div class="grid grid-cols-2 gap-2">  
                                <select id="admin-sched-p1" class="rounded-xl border border-slate-200 bg-slate-50 px-3 py-2 text-xs font-bold text-slate-700"></select>  
                                <select id="admin-sched-p2" class="rounded-xl border border-slate-200 bg-slate-50 px-3 py-2 text-xs font-bold text-slate-700"></select>  
                                <select id="admin-sched-p3" class="rounded-xl border border-slate-200 bg-slate-50 px-3 py-2 text-xs font-bold text-slate-700"></select>  
                                <select id="admin-sched-p4" class="rounded-xl border border-slate-200 bg-slate-50 px-3 py-2 text-xs font-bold text-slate-700"></select>  
                            </div>  
                            <button type="button" onclick="adminUpdateScheduleRow()" class="w-full bg-slate-800 hover:bg-slate-900 text-white font-bold text-xs py-2.5 rounded-xl transition-colors">  
                                حفظ جدول اليوم  
                            </button>  
                        </div>  
  
                        <!-- Send Message to Students -->  
                        <div class="bg-white rounded-2xl border border-slate-200 p-5 shadow-sm space-y-3">  
                            <h3 class="font-bold text-slate-800 text-base">إرسال رسالة للطلبة من الأدمن</h3>  
                            <input id="admin-msg-target-student" type="text" placeholder="اسم الطالب (أو اكتب: جميع الطلبة)"  
                                class="w-full rounded-xl border border-slate-200 bg-slate-50 px-3.5 py-2 text-sm">  
                            <textarea id="admin-msg-text" rows="2" placeholder="اكتب رسالتك للطلبة..."  
                                class="w-full rounded-xl border border-slate-200 bg-slate-50 p-3 text-sm"></textarea>  
                            <button type="button" onclick="adminSendMessageToStudents()" class="w-full bg-iks-600 hover:bg-iks-700 text-white font-bold text-xs py-2.5 rounded-xl transition-colors">  
                                إرسال الرسالة للطلبة  
                            </button>  
                        </div>  
  
                        <!-- Manage Homework (الفروض المنزلية) -->  
                        <div class="bg-white rounded-2xl border border-slate-200 p-5 shadow-sm space-y-3 lg:col-span-2">  
                            <h3 class="font-bold text-slate-800 text-base">إدارة الفروض المنزلية للطلبة</h3>  
                            <div class="grid grid-cols-1 sm:grid-cols-3 gap-2.5">  
                                <select id="admin-hw-subject"  
                                    class="rounded-xl border border-slate-200 bg-slate-50 px-3.5 py-2 text-sm font-bold text-slate-700">  
                                    <!-- Populated dynamically with subjects -->  
                                </select>  
                                <input id="admin-hw-title" type="text" placeholder="عنوان الواجب (مثال: حل تمارين ص 45)"  
                                    class="rounded-xl border border-slate-200 bg-slate-50 px-3.5 py-2 text-sm">  
                                <input id="admin-hw-due" type="text" placeholder="آخر موعد للتسليم (مثال: الخميس القادم)"  
                                    class="rounded-xl border border-slate-200 bg-slate-50 px-3.5 py-2 text-sm">  
                            </div>  
                            <textarea id="admin-hw-desc" rows="2" placeholder="اكتب تفاصيل الفرض المنزلي (مثال: عندك واجب حل الأسئلة من 1 إلى 5 في الكتاب المدرسي)..."  
                                class="w-full rounded-xl border border-slate-200 bg-slate-50 p-3 text-sm"></textarea>  
                            <div class="flex flex-wrap items-center gap-3">  
                                <label class="cursor-pointer inline-flex items-center gap-2 bg-slate-100 hover:bg-slate-200 border border-slate-200 text-slate-700 font-bold text-xs px-4 py-2.5 rounded-xl transition-colors">  
                                    <span>📷 إضافة صورة للواجب (اختياري)</span>  
                                    <input id="admin-hw-image" type="file" accept="image/*" class="hidden" onchange="handleHomeworkImageSelect(event)">  
                                </label>  
                                <div id="admin-hw-image-preview-wrap" class="hidden items-center gap-2 bg-orange-50 border border-orange-200 px-3 py-1.5 rounded-xl text-xs font-bold text-orange-700">  
                                    <img id="admin-hw-image-preview" src="" alt="معاينة" class="w-8 h-8 rounded-lg object-cover border border-orange-200">  
                                    <span id="admin-hw-image-name" class="max-w-[140px] truncate"></span>  
                                    <button type="button" onclick="clearHomeworkImage()" class="text-iks-700 hover:underline mr-1">إلغاء</button>  
                                </div>  
                            </div>  
                            <button type="button" onclick="adminAddHomework()" class="w-full bg-orange-600 hover:bg-orange-700 text-white font-bold text-xs sm:text-sm py-2.5 rounded-xl transition-colors">  
                                + إضافة الفرض المنزلي للطلبة  
                            </button>  
                        </div>  
                    </div>  
  
                    <!-- 3. Roles & Teacher Subject Assignment -->  
                    <div id="admin-roles-card" class="bg-white rounded-2xl border border-slate-200 p-6 shadow-sm space-y-4">  
                        <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2">  
                            <div>  
                                <h3 class="font-extrabold text-slate-800 text-base">نظام الرتب وتحديد مادة الأستاذ</h3>  
                                <p class="text-xs text-slate-500 mt-0.5">أدخل اسم المستخدم (يوزر الشخص) واختر الرتبة (أدمن، أستاذ، أو طالب)، وإذا كانت الرتبة أستاذ حدد مادته الدراسية.</p>  
                            </div>  
                            <span class="text-xs font-bold bg-iks-50 text-iks-700 px-3 py-1 rounded-full self-start sm:self-auto">إدارة الصلاحيات والرتب</span>  
                        </div>  
  
                        <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-3">  
                            <div>  
                                <label for="role-target-username" class="block text-xs font-bold text-slate-700 mb-1">اسم المستخدم (اليوزر)</label>  
                                <input id="role-target-username" type="text" dir="ltr" placeholder="مثال: ahmed123"  
                                    class="w-full rounded-xl border border-slate-200 bg-slate-50 px-3.5 py-2.5 text-sm text-slate-800">  
                            </div>  
  
                            <div>  
                                <label for="role-select-rank" class="block text-xs font-bold text-slate-700 mb-1">الرتبة</label>  
                                <select id="role-select-rank" onchange="toggleTeacherSubjectField()"  
                                    class="w-full rounded-xl border border-slate-200 bg-slate-50 px-3.5 py-2.5 text-sm font-bold text-slate-700">  
                                    <option value="student">طالب</option>  
                                    <option value="teacher">أستاذ</option>  
                                    <option value="admin">أدمن</option>  
                                </select>  
                            </div>  
  
                            <div id="teacher-subject-field-wrapper" class="hidden">  
                                <label for="role-teacher-subject" class="block text-xs font-bold text-slate-700 mb-1">مادة الأستاذ</label>  
                                <select id="role-teacher-subject"  
                                    class="w-full rounded-xl border border-slate-200 bg-slate-50 px-3.5 py-2.5 text-sm font-bold text-slate-700">  
                                    <!-- Populated dynamically with subjects -->  
                                </select>  
                            </div>  
  
                            <div class="flex items-end">  
                                <button type="button" onclick="assignUserRole()"  
                                    class="w-full bg-iks-600 hover:bg-iks-700 text-white font-bold text-xs sm:text-sm px-4 py-2.5 rounded-xl transition-colors shadow-sm">  
                                    حفظ وتطبيق الرتبة  
                                </button>  
                            </div>  
                        </div>  
  
                        <!-- Assigned Roles Table -->  
                        <div class="overflow-x-auto pt-2">  
                            <table class="w-full text-right text-xs sm:text-sm">  
                                <thead class="bg-slate-50 border-b border-slate-200 text-slate-700 font-bold">  
                                    <tr>  
                                        <th class="py-3 px-4">الاسم</th>  
                                        <th class="py-3 px-4">اسم المستخدم (اليوزر)</th>  
                                        <th class="py-3 px-4">الرتبة</th>  
                                        <th class="py-3 px-4">المادة (للأستاذ)</th>  
                                    </tr>  
                                </thead>  
                                <tbody id="roles-users-tbody" class="divide-y divide-slate-100"></tbody>  
                            </table>  
                        </div>  
                    </div>  
                </section>  
  
                <!-- SECTION 10: Platform Settings -->  
                <section id="section-settings" class="hidden space-y-5">  
                    <div class="bg-white rounded-2xl border border-slate-200 p-6 shadow-sm">  
                        <h2 id="settings-heading" class="text-xl sm:text-2xl font-extrabold text-slate-800">إعدادات المنصة</h2>  
                    </div>  
  
                    <div class="grid grid-cols-1 lg:grid-cols-2 gap-5">  
                        <!-- Theme Settings -->  
                        <div class="bg-white rounded-2xl border border-slate-200 p-6 shadow-sm space-y-4">  
                            <h3 id="settings-theme-title" class="font-extrabold text-slate-800 text-base">الأجواء الليلية والنهارية</h3>  
                            <div class="grid grid-cols-2 gap-3">  
                                <button type="button" id="btn-day-mode" onclick="setPlatformTheme('day')"  
                                    class="py-3 px-4 rounded-xl border border-iks-600 bg-iks-600 text-white font-bold text-xs sm:text-sm transition-all">  
                                    ☀️ أجواء نهارية  
                                </button>  
                                <button type="button" id="btn-night-mode" onclick="setPlatformTheme('night')"  
                                    class="py-3 px-4 rounded-xl border border-slate-200 bg-slate-50 text-slate-700 font-bold text-xs sm:text-sm transition-all">  
                                    🌙 أجواء ليلية  
                                </button>  
                            </div>  
                        </div>  
  
                        <!-- Language Settings -->  
                        <div class="bg-white rounded-2xl border border-slate-200 p-6 shadow-sm space-y-4">  
                            <h3 id="settings-lang-title" class="font-extrabold text-slate-800 text-base">لغة المنصة (العربية / الإنجليزية)</h3>  
                            <div class="grid grid-cols-2 gap-3">  
                                <button type="button" id="btn-lang-ar" onclick="setPlatformLanguage('ar')"  
                                    class="py-3 px-4 rounded-xl border border-iks-600 bg-iks-600 text-white font-bold text-xs sm:text-sm transition-all">  
                                    العربية (AR)  
                                </button>  
                                <button type="button" id="btn-lang-en" onclick="setPlatformLanguage('en')"  
                                    class="py-3 px-4 rounded-xl border border-slate-200 bg-slate-50 text-slate-700 font-bold text-xs sm:text-sm transition-all">  
                                    English (EN)  
                                </button>  
                            </div>  
                        </div>  
  
                        <!-- Account & Switch Settings -->  
                        <div class="bg-white rounded-2xl border border-slate-200 p-6 shadow-sm space-y-4">  
                            <h3 id="settings-account-title" class="font-extrabold text-slate-800 text-base">إدارة الحساب وتسجيل الدخول</h3>  
                            <div class="grid grid-cols-1 gap-3">  
                                <button type="button" onclick="grantAdminToCurrentAccount()"  
                                    class="py-3 px-4 rounded-xl bg-iks-600 hover:bg-iks-700 text-white font-bold text-xs sm:text-sm transition-colors">  
                                    تفعيل صلاحيات الأدمن لحسابي  
                                </button>  
                                <button type="button" onclick="switchToAnotherAccount()"  
                                    class="py-3 px-4 rounded-xl bg-slate-800 hover:bg-slate-900 text-white font-bold text-xs sm:text-sm transition-colors">  
                                    تسجيل دخول بحساب آخر  
                                </button>  
                            </div>  
                            <button type="button" onclick="handleLogout()"  
                                class="w-full py-2.5 px-4 rounded-xl border border-iks-200 bg-iks-50 hover:bg-iks-100 text-iks-700 font-bold text-xs sm:text-sm transition-colors">  
                                تسجيل الخروج من الحساب  
                            </button>  
                        </div>  
  
                        <!-- Extra Platform Options -->  
                        <div class="bg-white rounded-2xl border border-slate-200 p-6 shadow-sm space-y-4">  
                            <h3 id="settings-extra-title" class="font-extrabold text-slate-800 text-base">خيارات إضافية للمنصة</h3>  
                            <div>  
                                <label class="block text-xs font-bold text-slate-600 mb-1.5">حجم الخط</label>  
                                <select onchange="applyFontSizeSetting(this.value)"  
                                    class="w-full rounded-xl border border-slate-200 bg-slate-50 px-3.5 py-2.5 text-sm font-bold text-slate-700">  
                                    <option value="normal">عادي</option>  
                                    <option value="large">متوسط</option>  
                                    <option value="xlarge">كبير</option>  
                                </select>  
                            </div>  
                            <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5">  
                                <button type="button" onclick="copyCurrentSessionInfo()"  
                                    class="py-2.5 px-3 rounded-xl border border-slate-200 bg-slate-50 hover:bg-slate-100 text-slate-700 font-bold text-xs transition-colors">  
                                    نسخ بيانات الجلسة  
                                </button>  
                                <button type="button" onclick="clearTemporaryStudyCache()"  
                                    class="py-2.5 px-3 rounded-xl border border-slate-200 bg-slate-50 hover:bg-slate-100 text-slate-700 font-bold text-xs transition-colors">  
                                    مسح ذاكرة التحليل  
                                </button>  
                            </div>  
                        </div>  
                    </div>  
                </section>  
            </main>  
        </div>  
    </div>  
  
    <script>  
        function isAdminUser() {  
            return currentRole === 'admin';  
        }  
  
        function isTeacherOrAdmin() {  
            return currentRole === 'teacher' || currentRole === 'admin';  
        }  
  
        function canManageScheduleOrExamsOrNews() {  
            return currentRole === 'teacher' || currentRole === 'admin';  
        }  
  
        function renderSidebar(activeSectionId = 'home') {  
            const nav = document.getElementById('sidebar-nav');  
            const drawerNav = document.getElementById('vertical-drawer-nav');  
            const visibleItems = sharedNavItems;  
  
            const buildButtons = (isDrawer) => visibleItems.map(item => {  
                const isActive = item.id === activeSectionId;  
                const baseName = item.id === 'admin-panel' && currentRole === 'teacher'  
                    ? 'إدارة الأستاذ'  
                    : item.name;  
                const baseEnName = item.id === 'admin-panel' && currentRole === 'teacher'  
                    ? 'Teacher Controls'  
                    : item.enName;  
                const labelText = platformLang === 'en' ? baseEnName : baseName;  
                const clickHandler = isDrawer  
                    ? `switchSection('${item.id}'); toggleDrawerMenu(false);`  
                    : `switchSection('${item.id}')`;  
                return `  
                    <button type="button" id="${isDrawer ? 'drawer-' : ''}nav-${item.id}" onclick="${clickHandler}"  
                        class="nav-item ${isDrawer ? 'w-full' : 'shrink-0 lg:w-full'} flex items-center gap-2.5 px-3.5 py-2.5 rounded-xl text-xs sm:text-sm font-bold transition-all ${  
                            isActive  
                                ? 'bg-iks-600 text-white shadow-sm'  
                                : 'text-slate-600 hover:bg-slate-100 hover:text-iks-700'  
                        }">  
                        <svg class="w-4 h-4 shrink-0" fill="none" stroke="currentColor" viewBox="0 0 24 24">  
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="${item.icon}"/>  
                        </svg>  
                        <span>${labelText}</span>  
                    </button>  
                `;  
            }).join('');  
  
            if (nav) nav.innerHTML = buildButtons(false);  
            if (drawerNav) drawerNav.innerHTML = buildButtons(true);  
        }  
  
        function toggleDrawerMenu(forceState) {  
            const backdrop = document.getElementById('vertical-drawer-backdrop');  
            const panel = document.getElementById('vertical-drawer-panel');  
            if (!backdrop || !panel) return;  
            const shouldOpen = typeof forceState === 'boolean' ? forceState : panel.classList.contains('hidden');  
            if (shouldOpen) {  
                backdrop.classList.remove('hidden');  
                panel.classList.remove('hidden');  
                panel.classList.add('flex');  
            } else {  
                backdrop.classList.add('hidden');  
                panel.classList.add('hidden');  
                panel.classList.remove('flex');  
            }  
        }  
  
        function switchSection(sectionId) {  
            let targetId = sectionId;  
            const allowedIds = sharedNavItems.map(item => item.id);  
            if (!allowedIds.includes(targetId)) {  
                targetId = 'home';  
            }  
  
            sharedNavItems.forEach(item => {  
                const sec = document.getElementById(`section-${item.id}`);  
                if (sec) {  
                    if (item.id === targetId) {  
                        sec.classList.remove('hidden');  
                    } else {  
                        sec.classList.add('hidden');  
                    }  
                }  
            });  
  
            if (targetId === 'home') {  
                updateHomeDashboard();  
            }  
            if (targetId === 'admin-panel') {  
                renderRolesTable();  
                renderAdminSubjectsList();  
            }  
            if (targetId === 'settings') {  
                refreshSettingsAccountInfo();  
            }  
            applyRolePermissionsToPanel();  
            renderSidebar(targetId);  
        }  
  
        function updateHomeDashboard() {  
            const nameEl = document.getElementById('home-user-name');  
            if (nameEl) nameEl.textContent = currentUserName || 'طالبنا العزيز';  
            const setStat = (id, val) => {  
                const el = document.getElementById(id);  
                if (el) el.textContent = String(val);  
            };  
            setStat('home-stat-subjects', Object.keys(subjectBooks).length);  
            setStat('home-stat-exams', electronicExams.length);  
            setStat('home-stat-news', dailyNewsItems.length);  
            setStat('home-stat-messages', studentTeacherMessages.length);  
        }  
  
        function applyRolePermissionsToPanel() {  
            const panelSection = document.getElementById('section-admin-panel');  
            if (!panelSection) return;  
  
            const children = Array.from(panelSection.children);  
            const bannerCard = children[0] || null;  
            const booksCard = children[1] || null;  
            const gridCards = children[2] || null;  
            const rolesCard = document.getElementById('admin-roles-card') || children[3] || null;  
  
            if (currentRole === 'teacher') {  
                if (bannerCard) {  
                    const subjText = currentTeacherSubject ? ` (${currentTeacherSubject})` : '';  
                    bannerCard.innerHTML = `  
                        <span class="text-xs font-bold bg-iks-50 text-iks-700 px-2.5 py-1 rounded-full">صلاحيات الأستاذ${subjText}</span>  
                        <h2 class="text-xl sm:text-2xl font-extrabold text-slate-800 mt-2 mb-1">لوحة صلاحيات الأستاذ</h2>  
                        <p class="text-slate-500 text-sm">صلاحياتك تشمل: الجدول الدراسي، مواعيد الامتحانات، الأخبار اليومية، ورسائل الطلاب.</p>  
                    `;  
                }  
                if (booksCard) booksCard.classList.add('hidden');  
                if (rolesCard) rolesCard.classList.add('hidden');  
                if (gridCards) {  
                    gridCards.classList.remove('hidden');  
                    Array.from(gridCards.children).forEach(card => card.classList.remove('hidden'));  
                }  
            } else {  
                if (bannerCard) {  
                    bannerCard.innerHTML = `  
                        <span class="text-xs font-bold bg-iks-50 text-iks-700 px-2.5 py-1 rounded-full">نظام الأدمن الخاص</span>  
                        <h2 class="text-xl sm:text-2xl font-extrabold text-slate-800 mt-2 mb-1">لوحة تحكم الأدمن الكاملة</h2>  
                        <p class="text-slate-500 text-sm">لديك صلاحيات كاملة لكل شيء في الموقع: المواد، الكتب، الرتب، الأخبار، مواعيد الامتحانات، الجدول الدراسي، ورسائل الطلاب.</p>  
                    `;  
                }  
                if (booksCard) booksCard.classList.remove('hidden');  
                if (gridCards) {  
                    gridCards.classList.remove('hidden');  
                    Array.from(gridCards.children).forEach(card => card.classList.remove('hidden'));  
                }  
                if (rolesCard) rolesCard.classList.remove('hidden');  
            }  
        }  
  
        // Application State  
        let authMode = 'login';  
        let currentRole = 'student';  
        let currentUserName = '';  
        let currentSessionToken = '';  
        let failedLoginAttempts = 0;  
        let lockUntilTimestamp = 0;  
        let bookContextText = '';  
        let bookFileName = '';  
        let isGenerating = false;  
  
        let messageAccounts = {  
            students: [],  
            teachers: []  
        };  
        let selectedTeacherId = null;  
        let studentTeacherMessages = [];  
        let pendingImageDataUrl = null;  
        let pendingImageName = '';  
        let pendingAudioDataUrl = null;  
        let pendingAudioDuration = 0;  
        let isRecordingVoice = false;  
        let mediaRecorderInstance = null;  
        let recordedAudioChunks = [];  
        let voiceRecordStartTime = 0;  
  
        let subjectBooks = {  
            'الرياضيات': { bookName: 'كتاب الرياضيات - الصف الثاني الثانوي', content: '' },  
            'اللغة الإنجليزية': { bookName: 'كتاب اللغة الإنجليزية - الصف الثاني الثانوي', content: '' },  
            'تقنية المعلومات': { bookName: 'كتاب تقنية المعلومات - الصف الثاني الثانوي', content: '' },  
            'الأحياء': { bookName: 'كتاب الأحياء - الصف الثاني الثانوي', content: '' },  
            'الفيزياء': { bookName: 'كتاب الفيزياء - الصف الثاني الثانوي', content: '' },  
            'الكيمياء': { bookName: 'كتاب الكيمياء - الصف الثاني الثانوي', content: '' },  
            'الميكانيكا': { bookName: 'كتاب الميكانيكا - الصف الثاني الثانوي', content: '' },  
            'التربية الإسلامية': { bookName: 'كتاب التربية الإسلامية - الصف الثاني الثانوي', content: '' },  
            'الدراسات الأدبية': { bookName: 'كتاب الدراسات الأدبية - الصف الثاني الثانوي', content: '' },  
            'الدراسات اللغوية': { bookName: 'كتاب الدراسات اللغوية - الصف الثاني الثانوي', content: '' },  
            'التربية الوطنية': { bookName: 'كتاب التربية الوطنية - الصف الثاني الثانوي', content: '' }  
        };  
  
        let electronicExams = [];  
        let dailyNewsItems = [];  
        let examDatesItems = [];  
        const STORAGE_HOMEWORK_KEY = 'iks_platform_homework_v1';  
        let homeworkItems = [];  
        let pendingHomeworkImageDataUrl = null;  
        let pendingHomeworkImageName = '';  
        let weeklyScheduleItems = [  
            { day: 'الأحد', p1: 'الرياضيات', p2: 'الفيزياء', p3: 'اللغة العربية', p4: 'الكيمياء' },  
            { day: 'الإثنين', p1: 'اللغة الإنجليزية', p2: 'الرياضيات', p3: 'الأحياء', p4: 'الحاسوب' },  
            { day: 'الثلاثاء', p1: 'الفيزياء', p2: 'الكيمياء', p3: 'الرياضيات', p4: 'التربية الإسلامية' },  
            { day: 'الأربعاء', p1: 'اللغة العربية', p2: 'الرياضيات', p3: 'اللغة الإنجليزية', p4: 'الفيزياء' },  
            { day: 'الخميس', p1: 'الكيمياء', p2: 'الأحياء', p3: 'النشاط العلمي', p4: 'المراجعة' }  
        ];  
  
        const sharedNavItems = [  
            { id: 'home', name: 'الرئيسية', enName: 'Home', icon: 'M3 12l2-2m0 0l7-7 7 7M5 10v10a1 1 0 001 1h3m10-11l2 2m-2-2v10a1 1 0 01-1 1h-3m-6 0a1 1 0 001-1v-4a1 1 0 011-1h2a1 1 0 011 1v4a1 1 0 001 1m-6 0h6' },  
            { id: 'homework', name: 'الفروض المنزلية', enName: 'Homework', icon: 'M12 6.253v13m0-13C10.832 5.477 9.246 5 7.5 5S4.168 5.477 3 6.253v13C4.168 18.477 5.754 18 7.5 18s3.332.477 4.5 1.253m0-13C13.168 5.477 14.754 5 16.5 5c1.747 0 3.332.477 4.5 1.253v13C19.832 18.477 18.247 18 16.5 18c-1.746 0-3.332.477-4.5 1.253' },  
            { id: 'ai-assistant', name: 'مساعد الكتب الذكي', enName: 'Smart Book AI', icon: 'M12 6.253v13m0-13C10.832 5.477 9.246 5 7.5 5S4.168 5.477 3 6.253v13C4.168 18.477 5.754 18 7.5 18s3.332.477 4.5 1.253m0-13C13.168 5.477 14.754 5 16.5 5c1.747 0 3.332.477 4.5 1.253v13C19.832 18.477 18.247 18 16.5 18c-1.746 0-3.332.477-4.5 1.253' },  
            { id: 'messages', name: 'رسائل الطالب والأستاذ', enName: 'Student & Teacher Messages', icon: 'M8 10h.01M12 10h.01M16 10h.01M9 16H5a2 2 0 01-2-2V6a2 2 0 012-2h14a2 2 0 012 2v8a2 2 0 01-2 2h-5l-5 5v-5z' },  
            { id: 'exams', name: 'الاختبارات الإلكترونية', enName: 'Electronic Exams', icon: 'M9 5H7a2 2 0 00-2 2v12a2 2 0 002 2h10a2 2 0 002-2V7a2 2 0 00-2-2h-2M9 5a2 2 0 002 2h2a2 2 0 002-2M9 5a2 2 0 012-2h2a2 2 0 012 2m-6 9l2 2 4-4' },  
            { id: 'news', name: 'الأخبار اليومية', enName: 'Daily News', icon: 'M19 20H5a2 2 0 01-2-2V6a2 2 0 012-2h10a2 2 0 012 2v1m2 13a2 2 0 01-2-2V7m2 13a2 2 0 002-2V9a2 2 0 00-2-2h-2m-4-3H9M7 16h6M7 8h6v4H7V8z' },  
            { id: 'exam-dates', name: 'مواعيد الامتحانات', enName: 'Exam Dates', icon: 'M8 7V3m8 4V3m-9 8h10M5 21h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v12a2 2 0 002 2z' },  
            { id: 'schedule', name: 'الجدول الدراسي', enName: 'Study Schedule', icon: 'M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z' },  
            { id: 'smart-tools', name: 'أدوات الذكاء الاصطناعي', enName: 'AI Study Tools', icon: 'M13 10V3L4 14h7v7l9-11h-7z' },  
            { id: 'admin-panel', name: 'نظام الأدمن الخاص', enName: 'Admin Control', icon: 'M10.325 4.317c.426-1.756 2.924-1.756 3.35 0a1.724 1.724 0 002.573 1.066c1.543-.94 3.31.826 2.37 2.37a1.724 1.724 0 001.065 2.572c1.756.426 1.756 2.924 0 3.35a1.724 1.724 0 00-1.066 2.573c.94 1.543-.826 3.31-2.37 2.37a1.724 1.724 0 00-2.572 1.065c-.426 1.756-2.924 1.756-3.35 0a1.724 1.724 0 00-2.573-1.066c-1.543.94-3.31-.826-2.37-2.37a1.724 1.724 0 00-1.065-2.572c-1.756-.426-1.756-2.924 0-3.35a1.724 1.724 0 001.066-2.573c-.94-1.543.826-3.31 2.37-2.37.996.608 2.296.07 2.572-1.065z' },  
            { id: 'settings', name: 'الإعدادات', enName: 'Settings', icon: 'M12 6V4m0 2a2 2 0 100 4m0-4a2 2 0 110 4m-6 8a2 2 0 100-4m0 4a2 2 0 110-4m0 4v2m0-6V4m6 6v10m6-2a2 2 0 100-4m0 4a2 2 0 110-4m0 4v2m0-6V4' }  
        ];  
  
        const STORAGE_USERS_KEY = 'iks_platform_saved_accounts_v1';  
        const STORAGE_SESSION_KEY = 'iks_platform_active_session_v1';  
  
        function loadSavedAccounts() {  
            try {  
                const raw = localStorage.getItem(STORAGE_USERS_KEY);  
                return raw ? JSON.parse(raw) : [];  
            } catch (err) {  
                console.warn('Error reading saved accounts:', err);  
                return [];  
            }  
        }  
  
        function saveAccountsList(list) {  
            try {  
                localStorage.setItem(STORAGE_USERS_KEY, JSON.stringify(list));  
            } catch (err) {  
                console.warn('Error saving accounts:', err);  
            }  
        }  
  
        function hashCredential(text) {  
            // Simple deterministic integrity digest for local verification  
            let hash = 2166136261;  
            for (let i = 0; i < text.length; i++) {  
                hash ^= text.charCodeAt(i);  
                hash = Math.imul(hash, 16777619);  
            }  
            return (hash >>> 0).toString(16);  
        }  
  
        function isAlphaNumericOnly(value) {  
            return /^[A-Za-z0-9]+$/.test(value);  
        }  
  
        function showAuthAlert(msg) {  
            const box = document.getElementById('auth-alert-box');  
            if (!box) return;  
            box.textContent = msg;  
            box.classList.remove('hidden');  
        }  
  
        function clearAuthAlert() {  
            const box = document.getElementById('auth-alert-box');  
            if (!box) return;  
            box.textContent = '';  
            box.classList.add('hidden');  
        }  
  
        function switchAuthMode(mode) {  
            authMode = mode === 'register' ? 'register' : 'login';  
            clearAuthAlert();  
  
            const tabLogin = document.getElementById('auth-tab-login');  
            const tabRegister = document.getElementById('auth-tab-register');  
            const nameGroup = document.getElementById('register-name-group');  
            const titleEl = document.getElementById('login-title');  
            const subtitleEl = document.getElementById('login-subtitle');  
            const btnText = document.getElementById('login-btn-text');  
  
            if (authMode === 'login') {  
                if (tabLogin) tabLogin.className = 'flex items-center justify-center gap-1.5 py-2.5 px-3 rounded-xl text-xs sm:text-sm font-bold transition-all bg-iks-600 text-white shadow-md shadow-iks-600/20';  
                if (tabRegister) tabRegister.className = 'flex items-center justify-center gap-1.5 py-2.5 px-3 rounded-xl text-xs sm:text-sm font-bold transition-all text-slate-600 hover:text-iks-600';  
                if (nameGroup) nameGroup.classList.add('hidden');  
                if (titleEl) titleEl.textContent = 'تسجيل دخول المنصة';  
                if (subtitleEl) subtitleEl.textContent = 'أدخل اسم المستخدم وكلمة المرور (حروف إنجليزية وأرقام فقط) للدخول';  
                if (btnText) btnText.textContent = 'تسجيل الدخول';  
            } else {  
                if (tabRegister) tabRegister.className = 'flex items-center justify-center gap-1.5 py-2.5 px-3 rounded-xl text-xs sm:text-sm font-bold transition-all bg-iks-600 text-white shadow-md shadow-iks-600/20';  
                if (tabLogin) tabLogin.className = 'flex items-center justify-center gap-1.5 py-2.5 px-3 rounded-xl text-xs sm:text-sm font-bold transition-all text-slate-600 hover:text-iks-600';  
                if (nameGroup) nameGroup.classList.remove('hidden');  
                if (titleEl) titleEl.textContent = 'إنشاء حساب جديد';  
                if (subtitleEl) subtitleEl.textContent = 'أنشئ حسابك أولاً ليتم حفظه في البيانات والتحقق منه عند كل دخول';  
                if (btnText) btnText.textContent = 'إنشاء الحساب والدخول';  
            }  
        }  
  
        function handleLogout() {  
            currentUserName = '';  
            currentSessionToken = '';  
            try {  
                localStorage.removeItem(STORAGE_SESSION_KEY);  
            } catch (err) {  
                console.warn('Session clear warning:', err);  
            }  
            const appView = document.getElementById('app-view');  
            const loginView = document.getElementById('login-view');  
            if (appView) {  
                appView.classList.add('hidden');  
                appView.classList.remove('flex');  
            }  
            if (loginView) loginView.classList.remove('hidden');  
            switchAuthMode('login');  
            showToast('تم تسجيل الخروج وإنهاء الجلسة بأمان.', 'info');  
        }  
  
        function setBookContext(name, text, sizeKb = '0') {  
            bookFileName = name || 'كتاب دراسي';  
            bookContextText = text || '';  
            const card = document.getElementById('active-book-card');  
            const nameEl = document.getElementById('active-book-name');  
            const metaEl = document.getElementById('active-book-meta');  
            const previewEl = document.getElementById('active-book-preview');  
            const statusBadge = document.getElementById('book-status-badge');  
            const subtitle = document.getElementById('chat-subtitle');  
  
            const wordsCount = bookContextText.trim() ? bookContextText.trim().split(/\s+/).length : 0;  
            if (card) card.classList.remove('hidden');  
            if (nameEl) nameEl.textContent = bookFileName;  
            if (metaEl) metaEl.textContent = `${wordsCount} كلمة • ${sizeKb} KB`;  
            if (previewEl) previewEl.textContent = bookContextText.slice(0, 320);  
            if (statusBadge) statusBadge.classList.remove('hidden');  
            if (subtitle) subtitle.textContent = `الكتاب النشط: ${bookFileName}`;  
        }  
  
        function clearBook() {  
            bookContextText = '';  
            bookFileName = '';  
            const card = document.getElementById('active-book-card');  
            const statusBadge = document.getElementById('book-status-badge');  
            const subtitle = document.getElementById('chat-subtitle');  
            const fileInput = document.getElementById('book-file-input');  
            if (card) card.classList.add('hidden');  
            if (statusBadge) statusBadge.classList.add('hidden');  
            if (subtitle) subtitle.textContent = 'ارفع كتاباً أو ابدأ بطرح سؤال عام';  
            if (fileInput) fileInput.value = '';  
            showToast('تمت إزالة الكتاب النشط.', 'info');  
        }  
  
        async function handleFileUpload(event) {  
            const file = event.target.files && event.target.files[0];  
            if (!file) return;  
            try {  
                const sizeKb = (file.size / 1024).toFixed(1);  
                let text = '';  
                if (file.name.toLowerCase().endsWith('.pdf') && window.pdfjsLib) {  
                    if (pdfjsLib.GlobalWorkerOptions) {  
                        pdfjsLib.GlobalWorkerOptions.workerSrc = 'https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.worker.min.js';  
                    }  
                    const buf = await file.arrayBuffer();  
                    const pdf = await pdfjsLib.getDocument({ data: buf }).promise;  
                    for (let i = 1; i <= Math.min(pdf.numPages, 60); i++) {  
                        const page = await pdf.getPage(i);  
                        const content = await page.getTextContent();  
                        let lastY = null;  
                        let pageLines = '';  
                        for (const item of content.items) {  
                            const str = (item.str || '').trim();  
                            if (!str) continue;  
                            const y = item.transform ? Math.round(item.transform[5]) : null;  
                            if (lastY !== null && y !== null && Math.abs(lastY - y) > 6) {  
                                pageLines += '\n' + str;  
                            } else {  
                                pageLines += (pageLines ? ' ' : '') + str;  
                            }  
                            lastY = y;  
                        }  
                        text += pageLines + '\n\n';  
                    }  
                } else {  
                    text = await file.text();  
                }  
  
                if (!text.trim()) {  
                    showToast('لم يتم العثور على نص قابل للقراءة داخل الملف.', 'error');  
                    return;  
                }  
  
                setBookContext(file.name, text.trim(), sizeKb);  
                appendChatMessage('ai', `تم رفع وقراءة ملف <strong>${file.name}</strong> بنجاح (${sizeKb} KB). يمكنك الآن طرح أسئلتك أو استخدام الأزرار السريعة للتحليل.`);  
                showToast('تم رفع الكتاب وتحليله بنجاح.', 'success');  
            } catch (err) {  
                console.error('File upload error:', err);  
                showToast('حدث خطأ أثناء قراءة الملف. تأكد من سلامة ملف PDF أو TXT.', 'error');  
            }  
        }  
  
        function loadPastedText() {  
            const textarea = document.getElementById('paste-book-text');  
            const text = textarea ? textarea.value.trim() : '';  
            if (!text) {  
                showToast('يرجى لصق نص الدرس أولاً.', 'error');  
                return;  
            }  
            const kb = (new Blob([text]).size / 1024).toFixed(1);  
            setBookContext('نص دراسي مضاف', text, kb);  
            appendChatMessage('ai', 'تم تحليل النص الملصق بنجاح. اسألني أي سؤال حوله أو اطلب تلخيصه أو استخراج مفاهيمه.');  
            showToast('تم تحليل النص بنجاح.', 'success');  
        }  
  
        function appendChatMessage(sender, htmlContent) {  
            const box = document.getElementById('chat-messages');  
            if (!box) return;  
            const wrapper = document.createElement('div');  
            wrapper.className = 'flex items-start gap-3 chat-bubble-enter w-full min-w-0';  
  
            if (sender === 'user') {  
                wrapper.classList.add('flex-row-reverse');  
                wrapper.innerHTML = `  
                    <div class="w-8 h-8 rounded-full bg-slate-800 text-white flex items-center justify-center shrink-0 text-xs font-bold">أنت</div>  
                    <div dir="rtl" class="bg-iks-600 text-white rounded-2xl rounded-tl-none px-4 py-3 text-[15px] font-medium leading-7 max-w-[85%] min-w-0 break-words whitespace-pre-wrap">${htmlContent}</div>  
                `;  
            } else {  
                wrapper.innerHTML = `  
                    <div class="w-8 h-8 rounded-full bg-iks-600 text-white flex items-center justify-center shrink-0 text-xs font-bold">AI</div>  
                    <div dir="rtl" class="bg-slate-100 text-slate-900 rounded-2xl rounded-tr-none px-4 py-3 text-[15px] font-medium leading-7 max-w-[85%] min-w-0 break-words">${htmlContent}</div>  
                `;  
            }  
            box.appendChild(wrapper);  
            box.scrollTop = box.scrollHeight;  
        }  
  
        function analyzeBookLocally(question) {  
            if (!bookContextText || !bookContextText.trim()) {  
                return 'يرجى رفع كتاب (PDF أو TXT) أو لصق نص دراسي أولاً حتى أتمكن من تحليله والإجابة بدقة من محتواه.';  
            }  
  
            const cleanedText = bookContextText  
                .replace(/[\u064B-\u0652]/g, '')  
                .replace(/[ \t]+/g, ' ')  
                .trim();  
  
            const rawSegments = cleanedText  
                .split(/[\n.!؟؛]+/)  
                .map(s => s.trim())  
                .filter(s => s.length >= 12);  
  
            const segments = rawSegments.length ? rawSegments : [cleanedText.slice(0, 350)];  
            const totalWords = cleanedText.split(/\s+/).filter(Boolean).length;  
            const lowerQ = question.toLowerCase();  
  
            // 1. Smart summary with clear Arabic bullet points  
            if (lowerQ.includes('لخّص') || lowerQ.includes('لخص') || lowerQ.includes('ملخص') || lowerQ.includes('summary')) {  
                const count = segments.length;  
                const indices = [0, Math.floor(count * 0.2), Math.floor(count * 0.45), Math.floor(count * 0.7), count - 1];  
                const keyPoints = [...new Set(indices.map(i => segments[i]).filter(Boolean))].slice(0, 5);  
  
                return `  
                    <div class="space-y-2.5 text-right">  
                        <div class="font-extrabold text-iks-700 text-base">✨ ملخص منظم: ${bookFileName || 'الكتاب'}</div>  
                        <div class="text-xs text-slate-500 font-semibold">عدد الكلمات المحللة: ${totalWords} كلمة • عدد الفقرات: ${count}</div>  
                        <ul class="list-disc pr-5 space-y-1.5 leading-7">  
                            ${keyPoints.map(pt => `<li>${pt}</li>`).join('')}  
                        </ul>  
                    </div>  
                `;  
            }  
  
            // 2. Extract core concepts & definitions  
            if (lowerQ.includes('المفاهيم') || lowerQ.includes('التعريفات') || lowerQ.includes('مفاهيم') || lowerQ.includes('تعريف') || lowerQ.includes('concepts')) {  
                const defMatches = segments.filter(s => s.includes(':') || s.includes('هو ') || s.includes('هي ') || s.includes('يعرف') || s.includes('تُعرف'));  
                const selected = (defMatches.length >= 2 ? defMatches : segments).slice(0, 5);  
                return `  
                    <div class="space-y-2.5 text-right">  
                        <div class="font-extrabold text-iks-700 text-base">💡 أهم المفاهيم والتعريفات المستخرجة</div>  
                        <ol class="list-decimal pr-5 space-y-2 leading-7">  
                            ${selected.map(item => `<li>${item}</li>`).join('')}  
                        </ol>  
                    </div>  
                `;  
            }  
  
            // 3. Generate exam questions (True/False + MCQ)  
            if (lowerQ.includes('اختبار') || lowerQ.includes('أسئلة') || lowerQ.includes('اسئلة') || lowerQ.includes('سؤال') || lowerQ.includes('quiz')) {  
                const pick = (i) => (segments[i] || segments[0]).slice(0, 110);  
                return `  
                    <div class="space-y-3 text-right">  
                        <div class="font-extrabold text-iks-700 text-base">📝 أسئلة اختبارية من (${bookFileName || 'الكتاب'})</div>  
                        <div class="bg-white rounded-xl p-3 border border-slate-200 space-y-1">  
                            <div class="font-bold">1) صح أم خطأ: "${pick(0)}"؟</div>  
                            <div class="text-xs text-emerald-700 font-bold">الإجابة الصحيحة: صح</div>  
                        </div>  
                        <div class="bg-white rounded-xl p-3 border border-slate-200 space-y-1">  
                            <div class="font-bold">2) اختيار من متعدد: أي عبارة وردت في محتوى الكتاب؟</div>  
                            <div class="text-xs text-slate-700 leading-6">أ) ${pick(Math.min(1, segments.length - 1))}<br>ب) فكرة غير مذكورة في هذا النص</div>  
                            <div class="text-xs text-emerald-700 font-bold">الإجابة الصحيحة: (أ)</div>  
                        </div>  
                    </div>  
                `;  
            }  
  
            // 4. Smart Arabic keyword & relevance search  
            const stopWords = ['ما', 'هو', 'هي', 'في', 'من', 'على', 'إلى', 'الى', 'عن', 'مع', 'هذا', 'هذه', 'كيف', 'لماذا', 'متى', 'أين', 'اين', 'هل', 'لي', 'الكتاب', 'النص'];  
            const normWord = (w) => w.replace(/^(ال|و|ب|ل|ك|ف)/, '').toLowerCase();  
            const keywords = question  
                .replace(/[\u064B-\u0652]/g, '')  
                .replace(/[^\u0600-\u06FFa-zA-Z0-9\s]/g, ' ')  
                .split(/\s+/)  
                .map(w => w.trim())  
                .filter(w => w.length > 2 && !stopWords.includes(w));  
  
            const scored = segments.map(seg => {  
                const lowerSeg = seg.toLowerCase();  
                let score = 0;  
                keywords.forEach(kw => {  
                    const nkw = normWord(kw);  
                    if (lowerSeg.includes(kw.toLowerCase())) score += 3;  
                    else if (nkw.length > 2 && lowerSeg.includes(nkw)) score += 1;  
                });  
                return { seg, score };  
            }).filter(item => item.score > 0).sort((a, b) => b.score - a.score);  
  
            if (scored.length) {  
                const topMatches = scored.slice(0, 4).map(x => `<li>${x.seg}</li>`).join('');  
                return `  
                    <div class="space-y-2 text-right">  
                        <div class="font-extrabold text-iks-700 text-base">🎯 الإجابة من محتوى (${bookFileName || 'الكتاب'})</div>  
                        <ul class="list-disc pr-5 space-y-1.5 leading-7">${topMatches}</ul>  
                    </div>  
                `;  
            }  
  
            const fallbackItems = segments.slice(0, 3).map(s => `<li>${s}</li>`).join('');  
            return `  
                <div class="space-y-2 text-right">  
                    <div class="font-extrabold text-iks-700 text-base">📌 أقرب معلومات وجدتها في (${bookFileName || 'الكتاب'})</div>  
                    <p class="text-xs text-slate-500">لم أجد تطابقاً حرفياً لكلمات سؤالك، إليك أبرز ما يرد في بداية النص:</p>  
                    <ul class="list-disc pr-5 space-y-1.5 leading-7">${fallbackItems}</ul>  
                </div>  
            `;  
        }  
  
        function handleChatSubmit(event) {  
            event.preventDefault();  
            if (isGenerating) return;  
            const input = document.getElementById('chat-input');  
            const question = input ? input.value.trim() : '';  
            if (!question) return;  
            input.value = '';  
            appendChatMessage('user', question);  
  
            isGenerating = true;  
            setTimeout(() => {  
                try {  
                    const reply = analyzeBookLocally(question);  
                    appendChatMessage('ai', reply);  
                } catch (err) {  
                    console.error('AI analysis error:', err);  
                    appendChatMessage('ai', 'حدث خطأ أثناء تحليل السؤال، يرجى المحاولة مرة أخرى.');  
                } finally {  
                    isGenerating = false;  
                }  
            }, 180);  
        }  
  
        function sendQuickPrompt(promptText) {  
            if (isGenerating) return;  
            appendChatMessage('user', promptText);  
            isGenerating = true;  
            setTimeout(() => {  
                try {  
                    const reply = analyzeBookLocally(promptText);  
                    appendChatMessage('ai', reply);  
                } catch (err) {  
                    console.error('Quick prompt AI error:', err);  
                    appendChatMessage('ai', 'تعذر تنفيذ الأمر السريع حالياً.');  
                } finally {  
                    isGenerating = false;  
                }  
            }, 180);  
        }  
  
        function resetChat() {  
            const box = document.getElementById('chat-messages');  
            if (!box) return;  
            box.innerHTML = `  
                <div class="flex items-start gap-3 chat-bubble-enter">  
                    <div class="w-8 h-8 rounded-full bg-iks-600 text-white flex items-center justify-center shrink-0 text-xs font-bold">AI</div>  
                    <div class="bg-slate-100 text-slate-800 rounded-2xl rounded-tr-none px-4 py-3 text-sm leading-relaxed max-w-[85%]">  
                        تم مسح المحادثة. اسألني أي سؤال جديد عن الكتاب المرفوع.  
                    </div>  
                </div>  
            `;  
        }  
  
        function showToast(message, type = 'info') {  
            const container = document.getElementById('toast-container');  
            if (!container) return;  
            const colors = {  
                success: 'bg-emerald-600 text-white',  
                error: 'bg-iks-700 text-white',  
                info: 'bg-slate-800 text-white'  
            };  
            const toast = document.createElement('div');  
            toast.className = `${colors[type] || colors.info} px-4 py-3 rounded-xl shadow-lg text-xs sm:text-sm font-bold pointer-events-auto transition-all`;  
            toast.textContent = message;  
            container.appendChild(toast);  
            setTimeout(() => {  
                toast.style.opacity = '0';  
                setTimeout(() => toast.remove(), 250);  
            }, 3000);  
        }  
  
        function selectRole(role) {  
            currentRole = role;  
            const titleEl = document.getElementById('login-title');  
            const subtitleEl = document.getElementById('login-subtitle');  
            const tabs = {  
                student: document.getElementById('tab-student'),  
                teacher: document.getElementById('tab-teacher'),  
                admin: document.getElementById('tab-admin')  
            };  
            Object.entries(tabs).forEach(([key, el]) => {  
                if (!el) return;  
                if (key === role) {  
                    el.classList.add('bg-iks-600', 'text-white', 'shadow-md');  
                    el.classList.remove('text-slate-600');  
                } else {  
                    el.classList.remove('bg-iks-600', 'text-white', 'shadow-md');  
                    el.classList.add('text-slate-600');  
                }  
            });  
            if (titleEl) {  
                titleEl.textContent = role === 'admin' ? 'تسجيل دخول الأدمن' : (role === 'teacher' ? 'تسجيل دخول الأساتذة' : 'تسجيل دخول الطلبة');  
            }  
            if (subtitleEl) {  
                subtitleEl.textContent = 'أدخل اسم المستخدم وكلمة المرور (حروف إنجليزية وأرقام فقط) للدخول';  
            }  
        }  
  
        function handleLogin(event) {  
            event.preventDefault();  
            clearAuthAlert();  
  
            if (Date.now() < lockUntilTimestamp) {  
                const remain = Math.ceil((lockUntilTimestamp - Date.now()) / 1000);  
                showAuthAlert(`تم قفل المحاولات مؤقتاً لأسباب أمنية. يرجى الانتظار ${remain} ثانية.`);  
                return;  
            }  
  
            const nameInput = document.getElementById('display-name');  
            const userInput = document.getElementById('username');  
            const passInput = document.getElementById('password');  
            const rememberCheck = document.getElementById('remember-me-check');  
  
            const rawName = nameInput ? nameInput.value.trim() : '';  
            const rawUser = userInput ? userInput.value.trim() : '';  
            const rawPass = passInput ? passInput.value.trim() : '';  
  
            if (!rawUser || !rawPass) {  
                showAuthAlert('يرجى إدخال اسم المستخدم وكلمة المرور.');  
                return;  
            }  
  
            if (!isAlphaNumericOnly(rawUser) || !isAlphaNumericOnly(rawPass)) {  
                const msg = 'يجب أن يحتوي اسم المستخدم وكلمة المرور على حروف إنجليزية وأرقام فقط (A-Z, a-z, 0-9) بدون مسافات أو رموز.';  
                showAuthAlert(msg);  
                showToast(msg, 'error');  
                return;  
            }  
  
            const savedAccounts = loadSavedAccounts();  
            const normalizedUser = rawUser.toLowerCase();  
            const passDigest = hashCredential(`${normalizedUser}:${rawPass}`);  
  
            if (authMode === 'register') {  
                if (!rawName) {  
                    showAuthAlert('يرجى إدخال الاسم الكامل لإنشاء الحساب.');  
                    return;  
                }  
                const alreadyExists = savedAccounts.some(acc => acc.usernameLower === normalizedUser);  
                if (alreadyExists) {  
                    showAuthAlert('اسم المستخدم هذا مسجل مسبقاً. اختر اسم مستخدم آخر أو انتقل إلى تسجيل الدخول.');  
                    return;  
                }  
  
                const isFirstAccount = savedAccounts.length === 0;  
                const newAccount = {  
                    id: 'acc_' + Date.now(),  
                    fullName: rawName,  
                    username: rawUser,  
                    usernameLower: normalizedUser,  
                    passHash: passDigest,  
                    role: isFirstAccount ? 'admin' : 'student',  
                    subject: '',  
                    createdAt: new Date().toISOString()  
                };  
                savedAccounts.push(newAccount);  
                saveAccountsList(savedAccounts);  
  
                currentUserName = newAccount.fullName;  
                currentRole = newAccount.role;  
                currentSessionToken = hashCredential(`${newAccount.id}:${Date.now()}`);  
                failedLoginAttempts = 0;  
  
                if (rememberCheck && rememberCheck.checked) {  
                    try {  
                        localStorage.setItem(STORAGE_SESSION_KEY, JSON.stringify({  
                            usernameLower: newAccount.usernameLower,  
                            fullName: newAccount.fullName,  
                            role: currentRole,  
                            token: currentSessionToken  
                        }));  
                    } catch (err) {  
                        console.warn('Session save warning:', err);  
                    }  
                }  
  
                openPlatformSession();  
                showToast(`تم إنشاء الحساب وحفظه بنجاح${isFirstAccount ? ' بصلاحيات الأدمن الكاملة' : ''}. مرحباً بك يا ${currentUserName}`, 'success');  
                return;  
            }  
  
            // Login Mode: Must have an existing account saved in data  
            const matchedAccount = savedAccounts.find(acc => acc.usernameLower === normalizedUser);  
            if (!matchedAccount) {  
                failedLoginAttempts++;  
                if (failedLoginAttempts >= 5) {  
                    lockUntilTimestamp = Date.now() + 30000;  
                    failedLoginAttempts = 0;  
                }  
                const msg = 'هذا الحساب غير موجود في البيانات. يجب إنشاء حساب أولاً قبل تسجيل الدخول.';  
                showAuthAlert(msg);  
                showToast(msg, 'error');  
                return;  
            }  
  
            if (matchedAccount.passHash !== passDigest) {  
                failedLoginAttempts++;  
                if (failedLoginAttempts >= 5) {  
                    lockUntilTimestamp = Date.now() + 30000;  
                    failedLoginAttempts = 0;  
                }  
                const msg = 'اسم المستخدم أو كلمة المرور غير صحيحة. يرجى التحقق من البيانات المحفوظة.';  
                showAuthAlert(msg);  
                showToast(msg, 'error');  
                return;  
            }  
  
            failedLoginAttempts = 0;  
            currentUserName = matchedAccount.fullName;  
            currentRole = matchedAccount.role || 'student';  
            currentTeacherSubject = matchedAccount.subject || '';  
            currentSessionToken = hashCredential(`${matchedAccount.id}:${Date.now()}`);  
  
            if (rememberCheck && rememberCheck.checked) {  
                try {  
                    localStorage.setItem(STORAGE_SESSION_KEY, JSON.stringify({  
                        usernameLower: matchedAccount.usernameLower,  
                        fullName: matchedAccount.fullName,  
                        role: currentRole,  
                        subject: currentTeacherSubject,  
                        token: currentSessionToken  
                    }));  
                } catch (err) {  
                    console.warn('Session save warning:', err);  
                }  
            }  
  
            openPlatformSession();  
            showToast(`تم التحقق وتسجيل الدخول بنجاح. أهلاً بك يا ${currentUserName}`, 'success');  
        }  
  
        function openPlatformSession() {  
            const loginView = document.getElementById('login-view');  
            const appView = document.getElementById('app-view');  
            const headerDisplay = document.getElementById('header-user-display');  
            if (headerDisplay) {  
                const roleLabel = getRoleLabel(currentRole, currentTeacherSubject);  
                headerDisplay.textContent = `${currentUserName} (${roleLabel})`;  
            }  
            if (loginView) loginView.classList.add('hidden');  
            if (appView) {  
                appView.classList.remove('hidden');  
                appView.classList.add('flex');  
            }  
  
            renderSidebar('home');  
            switchSection('home');  
            populateSubjectDropdowns();  
            toggleTeacherSubjectField();  
            renderRolesTable();  
            renderNews();  
            renderExamDates();  
            renderSchedule();  
            loadHomeworkFromStorage();  
            renderHomework();  
            ensureCurrentUserAccountInMessages();  
            renderMessages();  
            renderExams();  
            renderAdminSubjectsList();  
            refreshSettingsAccountInfo();  
        }  
  
        // استعادة الجلسة المحفوظة تلقائياً عند فتح أو تحديث الموقع  
        function restoreSavedSession() {  
            try {  
                const rawSession = localStorage.getItem(STORAGE_SESSION_KEY);  
                if (!rawSession) return;  
                const session = JSON.parse(rawSession);  
                if (!session || !session.usernameLower || !session.token) return;  
  
                const savedAccounts = loadSavedAccounts();  
                const matched = savedAccounts.find(acc => acc.usernameLower === session.usernameLower);  
  
                if (matched) {  
                    currentUserName = matched.fullName;  
                    currentRole = matched.role || session.role || 'student';  
                    currentTeacherSubject = matched.subject || session.subject || '';  
                    currentSessionToken = session.token;  
                    openPlatformSession();  
                    showToast(`أهلاً بعودتك يا ${currentUserName}!`, 'success');  
                } else {  
                    localStorage.removeItem(STORAGE_SESSION_KEY);  
                }  
            } catch (err) {  
                console.warn('Session restore error:', err);  
            }  
        }  
  
        let platformTheme = 'day';  
        let platformLang = 'ar';  
  
        function setPlatformTheme(theme) {  
            platformTheme = theme === 'night' ? 'night' : 'day';  
            const dayBtn = document.getElementById('btn-day-mode');  
            const nightBtn = document.getElementById('btn-night-mode');  
            if (platformTheme === 'night') {  
                document.body.classList.add('night-mode');  
                if (nightBtn) nightBtn.className = 'py-3 px-4 rounded-xl border border-iks-600 bg-iks-600 text-white font-bold text-xs sm:text-sm transition-all';  
                if (dayBtn) dayBtn.className = 'py-3 px-4 rounded-xl border border-slate-200 bg-slate-50 text-slate-700 font-bold text-xs sm:text-sm transition-all';  
                if (window.updateApp3DTheme) window.updateApp3DTheme('night');  
                showToast('تم تفعيل الأجواء الليلية.', 'info');  
            } else {  
                document.body.classList.remove('night-mode');  
                if (dayBtn) dayBtn.className = 'py-3 px-4 rounded-xl border border-iks-600 bg-iks-600 text-white font-bold text-xs sm:text-sm transition-all';  
                if (nightBtn) nightBtn.className = 'py-3 px-4 rounded-xl border border-slate-200 bg-slate-50 text-slate-700 font-bold text-xs sm:text-sm transition-all';  
                if (window.updateApp3DTheme) window.updateApp3DTheme('day');  
                showToast('تم تفعيل الأجواء النهارية.', 'info');  
            }  
        }  
  
        function translateFullPlatform(lang) {  
            const isEn = lang === 'en';  
            const dict = {  
                ar: {  
                    loginTitle: 'تسجيل دخول المنصة',  
                    loginSubtitle: 'أدخل اسم المستخدم وكلمة المرور (حروف إنجليزية وأرقام فقط) للدخول',  
                    tabLogin: 'تسجيل دخول',  
                    tabRegister: 'إنشاء حساب',  
                    fullNameLabel: 'الاسم الكامل',  
                    usernameLabel: 'اسم المستخدم (حروف إنجليزية وأرقام فقط)',  
                    passwordLabel: 'كلمة المرور (حروف إنجليزية وأرقام فقط)',  
                    rememberText: 'حفظ الجلسة والتحقق الأمني',  
                    loginBtnText: 'تسجيل الدخول',  
                    logoutText: 'تسجيل الخروج',  
                    settingsHeading: 'إعدادات المنصة',  
                    settingsDesc: '',  
                    themeTitle: 'الأجواء الليلية والنهارية',  
                    dayBtn: '☀️ أجواء نهارية',  
                    nightBtn: '🌙 أجواء ليلية',  
                    langTitle: 'لغة المنصة (العربية / الإنجليزية)',  
                    accountTitle: 'إدارة الحساب وتسجيل الدخول',  
                    switchAccBtn: 'تسجيل دخول بحساب آخر',  
                    extraTitle: 'خيارات إضافية للمنصة'  
                },  
                en: {  
                    loginTitle: 'Platform Sign In',  
                    loginSubtitle: 'Enter your username and password (English letters & numbers only)',  
                    tabLogin: 'Sign In',  
                    tabRegister: 'Create Account',  
                    fullNameLabel: 'Full Name',  
                    usernameLabel: 'Username (English letters & numbers only)',  
                    passwordLabel: 'Password (English letters & numbers only)',  
                    rememberText: 'Save session & security check',  
                    loginBtnText: 'Sign In',  
                    logoutText: 'Sign Out',  
                    settingsHeading: 'Platform Settings',  
                    settingsDesc: '',  
                    themeTitle: 'Day & Night Atmosphere',  
                    dayBtn: '☀️ Day Mode',  
                    nightBtn: '🌙 Night Mode',  
                    langTitle: 'Platform Language (Arabic / English)',  
                    accountTitle: 'Account & Sign In Management',  
                    switchAccBtn: 'Sign in with another account',  
                    extraTitle: 'Additional Platform Options'  
                }  
            };  
            const t = isEn ? dict.en : dict.ar;  
  
            const setText = (id, val) => {  
                const el = document.getElementById(id);  
            if (el) el.textContent = val;  
        };  
  
        setText('login-title', t.loginTitle);  
        setText('login-subtitle', t.loginSubtitle);  
        setText('auth-tab-login', t.tabLogin);  
        setText('auth-tab-register', t.tabRegister);  
        setText('username-label', t.usernameLabel);  
        setText('login-btn-text', t.loginBtnText);  
        setText('settings-heading', t.settingsHeading);  
        setText('settings-desc', t.settingsDesc);  
        setText('settings-theme-title', t.themeTitle);  
        setText('btn-day-mode', t.dayBtn);  
        setText('btn-night-mode', t.nightBtn);  
        setText('settings-lang-title', t.langTitle);  
        setText('settings-account-title', t.accountTitle);  
        setText('settings-extra-title', t.extraTitle);  
        setText('header-settings-text', isEn ? 'Settings' : 'الإعدادات');  
  
        const nameLbl = document.querySelector('label[for="display-name"]');  
        if (nameLbl) nameLbl.textContent = t.fullNameLabel;  
  
        const passLbl = document.querySelector('label[for="password"]');  
        if (passLbl) passLbl.textContent = t.passwordLabel;  
  
        const remSpan = document.querySelector('#remember-me-check')?.parentElement?.querySelector('span');  
        if (remSpan) remSpan.textContent = t.rememberText;  
  
        const logoutSpan = document.querySelector('button[onclick="handleLogout()"] span');  
        if (logoutSpan) logoutSpan.textContent = t.logoutText;  
  
        const swBtn = document.querySelector('button[onclick="switchToAnotherAccount()"]');  
        if (swBtn) swBtn.textContent = t.switchAccBtn;  
  
        const headerDisplay = document.getElementById('header-user-display');  
        if (headerDisplay && currentUserName) {  
            headerDisplay.textContent = `${currentUserName} (${isEn ? 'Verified Account' : 'حساب موثّق'})`;  
        }  
  
        const activeNav = document.querySelector('.nav-item.bg-iks-600')?.id?.replace('nav-', '') || 'ai-assistant';  
        renderSidebar(activeNav);  
        }  
  
        function setPlatformLanguage(lang) {  
            platformLang = lang === 'en' ? 'en' : 'ar';  
            const arBtn = document.getElementById('btn-lang-ar');  
            const enBtn = document.getElementById('btn-lang-en');  
  
            if (platformLang === 'en') {  
                document.documentElement.lang = 'en';  
                document.documentElement.dir = 'ltr';  
                if (enBtn) enBtn.className = 'py-3 px-4 rounded-xl border border-iks-600 bg-iks-600 text-white font-bold text-xs sm:text-sm transition-all';  
                if (arBtn) arBtn.className = 'py-3 px-4 rounded-xl border border-slate-200 bg-slate-50 text-slate-700 font-bold text-xs sm:text-sm transition-all';  
                translateFullPlatform('en');  
                showToast('Language switched to English.', 'info');  
            } else {  
                document.documentElement.lang = 'ar';  
                document.documentElement.dir = 'rtl';  
                if (arBtn) arBtn.className = 'py-3 px-4 rounded-xl border border-iks-600 bg-iks-600 text-white font-bold text-xs sm:text-sm transition-all';  
                if (enBtn) enBtn.className = 'py-3 px-4 rounded-xl border border-slate-200 bg-slate-50 text-slate-700 font-bold text-xs sm:text-sm transition-all';  
                translateFullPlatform('ar');  
                showToast('تم التبديل إلى اللغة العربية.', 'info');  
            }  
        }  
  
        function refreshSettingsAccountInfo() {  
            const label = document.getElementById('settings-current-account-name');  
            if (label) {  
                label.textContent = currentUserName ? `${currentUserName}` : 'حساب غير محدد';  
            }  
        }  
  
        function continueWithCurrentAccount() {  
            if (!currentUserName) {  
                showToast('لا يوجد حساب نشط حالياً. انتقل لتسجيل الدخول.', 'error');  
                return;  
            }  
            switchSection('ai-assistant');  
            showToast(`أنت مسجل الدخول بالفعل بحسابك: ${currentUserName}`, 'success');  
        }  
  
        function switchToAnotherAccount() {  
            const userInput = document.getElementById('username');  
            const passInput = document.getElementById('password');  
            const nameInput = document.getElementById('display-name');  
            if (userInput) userInput.value = '';  
            if (passInput) passInput.value = '';  
            if (nameInput) nameInput.value = '';  
            handleLogout();  
            showToast('جاهز لتسجيل الدخول بحساب آخر أو إنشاء حساب جديد.', 'info');  
        }  
  
        function applyFontSizeSetting(sizeKey) {  
            const appView = document.getElementById('app-view');  
            if (!appView) return;  
            appView.classList.remove('text-sm', 'text-base', 'text-lg');  
            if (sizeKey === 'large') appView.classList.add('text-base');  
            else if (sizeKey === 'xlarge') appView.classList.add('text-lg');  
            else appView.classList.add('text-sm');  
            showToast('تم تحديث حجم الخط.', 'info');  
        }  
  
        function copyCurrentSessionInfo() {  
            const infoText = `Account: ${currentUserName || 'None'} | Theme: ${platformTheme} | Lang: ${platformLang}`;  
            try {  
                const temp = document.createElement('textarea');  
                temp.value = infoText;  
                document.body.appendChild(temp);  
                temp.select();  
                document.execCommand('copy');  
                document.body.removeChild(temp);  
                showToast('تم نسخ بيانات الجلسة.', 'success');  
            } catch (err) {  
                showToast('تعذر نسخ بيانات الجلسة.', 'error');  
            }  
        }  
  
        function clearTemporaryStudyCache() {  
            clearBook();  
            resetChat();  
            showToast('تم مسح ذاكرة التحليل المؤقتة.', 'success');  
        }  
  
        function grantAdminToCurrentAccount() {  
            currentRole = 'admin';  
            currentTeacherSubject = '';  
            const savedAccounts = loadSavedAccounts();  
            const target = savedAccounts.find(acc => acc.fullName === currentUserName);  
            if (target) {  
                target.role = 'admin';  
                target.subject = '';  
                saveAccountsList(savedAccounts);  
            }  
            const headerDisplay = document.getElementById('header-user-display');  
            if (headerDisplay) {  
                headerDisplay.textContent = `${currentUserName} (${getRoleLabel('admin', '')})`;  
            }  
            applyRolePermissionsToPanel();  
            renderSidebar('settings');  
            renderRolesTable();  
            showToast('تم تفعيل صلاحيات الأدمن الكاملة لحسابك بنجاح.', 'success');  
        }  
  
        function ensureCurrentUserAccountInMessages() {  
            if (!currentUserName) return;  
            if (currentRole === 'student') {  
                const exists = messageAccounts.students.some(s => s.name === currentUserName);  
                if (!exists) {  
                    messageAccounts.students.unshift({  
                        id: 'stu_' + Date.now(),  
                        name: currentUserName,  
                        detail: 'الصف الثاني الثانوي'  
                    });  
                }  
            } else if (currentRole === 'teacher') {  
                const exists = messageAccounts.teachers.some(t => t.name === currentUserName);  
                if (!exists) {  
                    const newTeacher = {  
                        id: 'tch_' + Date.now(),  
                        name: currentUserName,  
                        detail: 'أستاذ - الصف الثاني الثانوي'  
                    };  
                    messageAccounts.teachers.unshift(newTeacher);  
                    if (!selectedTeacherId) selectedTeacherId = newTeacher.id;  
                }  
            }  
        }  
  
        function toggleAccountManager() {  
            const card = document.getElementById('accounts-manager-card');  
            if (card) card.classList.toggle('hidden');  
        }  
  
        function addMessageAccount() {  
            const role = document.getElementById('new-acc-role')?.value || 'teacher';  
            const name = (document.getElementById('new-acc-name')?.value || '').trim();  
            const detail = (document.getElementById('new-acc-detail')?.value || '').trim();  
  
            if (!name) {  
                showToast('يرجى إدخال الاسم الكامل للحساب.', 'error');  
                return;  
            }  
  
            const accountObj = {  
                id: (role === 'student' ? 'stu_' : 'tch_') + Date.now(),  
                name,  
                detail: detail || (role === 'student' ? 'الصف الثاني الثانوي' : 'أستاذ مادة - الصف الثاني الثانوي')  
            };  
  
            if (role === 'student') {  
                messageAccounts.students.push(accountObj);  
                showToast(`تم إنشاء حساب الطالب: ${name}`, 'success');  
            } else {  
                messageAccounts.teachers.push(accountObj);  
                selectedTeacherId = accountObj.id;  
                showToast(`تم إنشاء حساب الأستاذ: ${name}`, 'success');  
            }  
  
            document.getElementById('new-acc-name').value = '';  
            document.getElementById('new-acc-detail').value = '';  
            renderMessages();  
        }  
  
        function selectTeacherAccount(teacherId) {  
            selectedTeacherId = teacherId;  
            renderMessages();  
        }  
  
        function handleMessageImageSelect(event) {  
            const file = event.target.files && event.target.files[0];  
            if (!file) return;  
            const reader = new FileReader();  
            reader.onload = function (e) {  
                pendingImageDataUrl = e.target.result;  
                pendingImageName = file.name;  
                pendingAudioDataUrl = null;  
                updateAttachmentPreview();  
            };  
            reader.readAsDataURL(file);  
        }  
  
        async function toggleVoiceRecording() {  
            const btn = document.getElementById('voice-record-btn');  
            const label = document.getElementById('voice-record-label');  
  
            if (!isRecordingVoice) {  
                if (!navigator.mediaDevices || !navigator.mediaDevices.getUserMedia) {  
                    showToast('المتصفح لا يدعم التسجيل الصوتي المباشر.', 'error');  
                    return;  
                }  
                try {  
                    const stream = await navigator.mediaDevices.getUserMedia({ audio: true });  
                    recordedAudioChunks = [];  
                    mediaRecorderInstance = new MediaRecorder(stream);  
                    mediaRecorderInstance.ondataavailable = (ev) => {  
                        if (ev.data && ev.data.size > 0) recordedAudioChunks.push(ev.data);  
                    };  
                    mediaRecorderInstance.onstop = () => {  
                        const audioBlob = new Blob(recordedAudioChunks, { type: 'audio/webm' });  
                        const reader = new FileReader();  
                        reader.onload = (e) => {  
                            pendingAudioDataUrl = e.target.result;  
                            pendingAudioDuration = Math.max(1, Math.round((Date.now() - voiceRecordStartTime) / 1000));  
                            pendingImageDataUrl = null;  
                            updateAttachmentPreview();  
                        };  
                        reader.readAsDataURL(audioBlob);  
                        stream.getTracks().forEach(track => track.stop());  
                    };  
                    mediaRecorderInstance.start();  
                    voiceRecordStartTime = Date.now();  
                    isRecordingVoice = true;  
                    if (btn) btn.classList.add('bg-iks-50', 'border-iks-400', 'text-iks-700');  
                    if (label) label.textContent = 'إيقاف';  
                    showToast('جاري تسجيل الرسالة الصوتية...', 'info');  
                } catch (err) {  
                    if (err && (err.name === 'NotAllowedError' || err.name === 'SecurityError')) {  
                        showToast('تم رفض صلاحية الميكروفون من المتصفح أو بيئة العرض. يرجى السماح باستخدام الميكروفون والمحاولة مرة أخرى.', 'error');  
                    } else {  
                        showToast('تعذر الوصول إلى الميكروفون.', 'error');  
                    }  
                }  
            } else {  
                isRecordingVoice = false;  
                if (btn) btn.classList.remove('bg-iks-50', 'border-iks-400', 'text-iks-700');  
                if (label) label.textContent = 'صوت';  
                if (mediaRecorderInstance && mediaRecorderInstance.state !== 'inactive') {  
                    mediaRecorderInstance.stop();  
                }  
            }  
        }  
  
        function updateAttachmentPreview() {  
            const box = document.getElementById('msg-attachment-preview');  
            const label = document.getElementById('msg-attachment-label');  
            if (!box || !label) return;  
            if (pendingImageDataUrl) {  
                box.classList.remove('hidden');  
                label.textContent = `صورة مرفقة: ${pendingImageName}`;  
            } else if (pendingAudioDataUrl) {  
                box.classList.remove('hidden');  
                label.textContent = `رسالة صوتية جاهزة (${pendingAudioDuration} ثانية)`;  
            } else {  
                box.classList.add('hidden');  
                label.textContent = '';  
            }  
        }  
  
        function clearMessageAttachment() {  
            pendingImageDataUrl = null;  
            pendingImageName = '';  
            pendingAudioDataUrl = null;  
            pendingAudioDuration = 0;  
            const imgInput = document.getElementById('msg-image-input');  
            if (imgInput) imgInput.value = '';  
            updateAttachmentPreview();  
        }  
  
        // Student-Teacher Messages  
        function sendStudentTeacherMessage(event) {  
            event.preventDefault();  
            if (!selectedTeacherId) {  
                showToast('اختر حساب أستاذ أولاً لإرسال الرسالة إليه.', 'error');  
                return;  
            }  
            const teacher = messageAccounts.teachers.find(t => t.id === selectedTeacherId);  
            if (!teacher) return;  
  
            const studentSelect = document.getElementById('active-student-account');  
            const selectedStudentId = studentSelect ? studentSelect.value : '';  
            const studentObj = messageAccounts.students.find(s => s.id === selectedStudentId);  
            const studentName = studentObj ? studentObj.name : (currentUserName || 'حساب طالب');  
  
            const bodyInput = document.getElementById('msg-body-input');  
            const body = bodyInput ? bodyInput.value.trim() : '';  
  
            if (!body && !pendingImageDataUrl && !pendingAudioDataUrl) {  
                showToast('اكتب رسالة أو أرفق صورة أو سجّل رسالة صوتية.', 'error');  
                return;  
            }  
  
            studentTeacherMessages.push({  
                id: 'msg_' + Date.now() + '_' + Math.random().toString(36).slice(2, 6),  
                teacherId: teacher.id,  
                senderName: currentRole === 'teacher' ? teacher.name : studentName,  
                senderRole: currentRole === 'teacher' ? 'أستاذ' : 'طالب',  
                targetName: currentRole === 'teacher' ? studentName : teacher.name,  
                body,  
                imageUrl: pendingImageDataUrl,  
                audioUrl: pendingAudioDataUrl,  
                audioDuration: pendingAudioDuration,  
                edited: false,  
                time: new Date().toLocaleTimeString('ar-LY', { hour: '2-digit', minute: '2-digit' })  
            });  
  
            if (bodyInput) bodyInput.value = '';  
            clearMessageAttachment();  
            renderMessages();  
        }  
  
        function editStudentMessage(msgId) {  
            const msg = studentTeacherMessages.find(m => m.id === msgId);  
            if (!msg) return;  
            const list = document.getElementById('st-messages-list');  
            if (!list) return;  
  
            const editorBox = document.getElementById(`edit-box-${msgId}`);  
            if (editorBox) {  
                editorBox.classList.toggle('hidden');  
                return;  
            }  
        }  
  
        function toggleEditBox(msgId) {  
            const box = document.getElementById(`edit-box-${msgId}`);  
            if (box) box.classList.toggle('hidden');  
        }  
  
        function saveEditedMessage(msgId) {  
            const msg = studentTeacherMessages.find(m => m.id === msgId);  
            const input = document.getElementById(`edit-input-${msgId}`);  
            if (!msg || !input) return;  
            const updatedText = input.value.trim();  
            if (!updatedText) {  
                showToast('لا يمكن أن يكون نص الرسالة فارغاً.', 'error');  
                return;  
            }  
            msg.body = updatedText;  
            msg.edited = true;  
            renderMessages();  
            showToast('تم تعديل الرسالة بنجاح.', 'success');  
        }  
  
        function renderMessages() {  
            const studentSelect = document.getElementById('active-student-account');  
            const teachersList = document.getElementById('teachers-accounts-list');  
            const countBadge = document.getElementById('teachers-count-badge');  
            const list = document.getElementById('st-messages-list');  
            const teacherNameEl = document.getElementById('selected-teacher-name');  
            const teacherInfoEl = document.getElementById('selected-teacher-info');  
            const teacherStatusEl = document.getElementById('selected-teacher-status');  
  
            if (studentSelect) {  
                const prevVal = studentSelect.value;  
                if (!messageAccounts.students.length) {  
                    studentSelect.innerHTML = `<option value="">${currentUserName || 'حساب طالب'}</option>`;  
                } else {  
                    studentSelect.innerHTML = messageAccounts.students.map(s =>  
                        `<option value="${s.id}">${s.name} — ${s.detail}</option>`  
                    ).join('');  
                    if (prevVal && messageAccounts.students.some(s => s.id === prevVal)) {  
                        studentSelect.value = prevVal;  
                    }  
                }  
            }  
  
            if (countBadge) countBadge.textContent = String(messageAccounts.teachers.length);  
  
            if (teachersList) {  
                if (!messageAccounts.teachers.length) {  
                    teachersList.innerHTML = '<p class="text-xs text-slate-400 text-center py-4">لا توجد حسابات أساتذة مضافة بعد. اضغط على "إضافة / إدارة الحسابات" لإنشاء حساب أستاذ أو طالب.</p>';  
                } else {  
                    teachersList.innerHTML = messageAccounts.teachers.map(t => {  
                        const isSelected = t.id === selectedTeacherId;  
                        return `  
                            <button type="button" onclick="selectTeacherAccount('${t.id}')"  
                                class="w-full text-right p-3 rounded-xl border transition-all flex items-center justify-between gap-2 ${isSelected ? 'bg-iks-50 border-iks-400 shadow-xs' : 'bg-slate-50/70 border-slate-200 hover:bg-slate-100'}">  
                                <div class="min-w-0">  
                                    <div class="text-xs sm:text-sm font-extrabold text-slate-800 truncate">${t.name}</div>  
                                    <div class="text-[11px] text-slate-500 truncate">${t.detail}</div>  
                                </div>  
                                <span class="text-[11px] font-bold ${isSelected ? 'text-iks-700' : 'text-slate-400'} shrink-0">دخول</span>  
                            </button>  
                        `;  
                    }).join('');  
                }  
            }  
  
            const activeTeacher = messageAccounts.teachers.find(t => t.id === selectedTeacherId) || null;  
            if (teacherNameEl && teacherInfoEl && teacherStatusEl) {  
                if (activeTeacher) {  
                    teacherNameEl.textContent = activeTeacher.name;  
                    teacherInfoEl.textContent = `بيانات الحساب: ${activeTeacher.detail}`;  
                    teacherStatusEl.classList.remove('hidden');  
                } else {  
                    teacherNameEl.textContent = 'اختر حساب أستاذ للبدء';  
                    teacherInfoEl.textContent = 'بيانات الأستاذ ستظهر هنا عند الضغط على حسابه';  
                    teacherStatusEl.classList.add('hidden');  
                }  
            }  
  
            if (!list) return;  
            if (!activeTeacher) {  
                list.innerHTML = '<p class="text-xs text-slate-400 text-center py-10">اختر حساب أستاذ من القائمة لعرض بياناته وإرسال الرسائل والصور والرسائل الصوتية.</p>';  
                return;  
            }  
  
            const threadMessages = studentTeacherMessages.filter(m => m.teacherId === activeTeacher.id);  
            if (!threadMessages.length) {  
                list.innerHTML = `<p class="text-xs text-slate-400 text-center py-10">لا توجد رسائل بعد مع الأستاذ (${activeTeacher.name}). ابدأ بإرسال رسالة أو صورة أو رسالة صوتية.</p>`;  
                return;  
            }  
  
            list.innerHTML = threadMessages.map(m => `  
                <div class="bg-slate-50 border border-slate-200 rounded-2xl p-3.5 space-y-2 chat-bubble-enter">  
                    <div class="flex items-center justify-between gap-2 text-xs">  
                        <span class="font-extrabold text-iks-700">${m.senderName} <span class="text-slate-400 font-normal">(${m.senderRole} • إلى ${m.targetName})</span></span>  
                        <div class="flex items-center gap-2">  
                            ${m.edited ? '<span class="text-[10px] text-slate-400 font-semibold">معدّلة</span>' : ''}  
                            <button type="button" onclick="toggleEditBox('${m.id}')" class="text-[11px] font-bold text-slate-600 hover:text-iks-700">تعديل</button>  
                            <span class="text-slate-400">${m.time}</span>  
                        </div>  
                    </div>  
                    ${m.body ? `<p class="text-sm text-slate-800 leading-relaxed whitespace-pre-line">${m.body}</p>` : ''}  
                    ${m.imageUrl ? `<img src="${m.imageUrl}" alt="صورة مرفقة" class="max-h-56 rounded-xl border border-slate-200 object-contain bg-white">` : ''}  
                    ${m.audioUrl ? `<audio controls src="${m.audioUrl}" class="w-full max-w-sm h-9"></audio>` : ''}  
                    <div id="edit-box-${m.id}" class="hidden pt-2 border-t border-slate-200 flex items-center gap-2">  
                        <input id="edit-input-${m.id}" type="text" value="${(m.body || '').replace(/"/g, '&quot;')}"  
                            class="flex-1 rounded-xl border border-slate-300 bg-white px-3 py-1.5 text-xs text-slate-800">  
                        <button type="button" onclick="saveEditedMessage('${m.id}')" class="bg-iks-600 hover:bg-iks-700 text-white font-bold text-xs px-3 py-1.5 rounded-xl">  
                            حفظ التعديل  
                        </button>  
                    </div>  
                </div>  
            `).join('');  
        }  
  
        // Electronic Exams  
        let currentTeacherSubject = '';  
  
        function getRoleLabel(role, subject = '') {  
            if (platformLang === 'en') {  
                if (role === 'admin') return 'Admin';  
                if (role === 'teacher') return subject ? `Teacher • ${subject}` : 'Teacher';  
                return 'Student';  
            }  
            if (role === 'admin') return 'أدمن';  
            if (role === 'teacher') return subject ? `أستاذ • ${subject}` : 'أستاذ';  
            return 'طالب';  
        }  
  
        function toggleTeacherSubjectField() {  
            const rankSelect = document.getElementById('role-select-rank');  
            const wrapper = document.getElementById('teacher-subject-field-wrapper');  
            if (!rankSelect || !wrapper) return;  
            if (rankSelect.value === 'teacher') {  
                wrapper.classList.remove('hidden');  
            } else {  
                wrapper.classList.add('hidden');  
            }  
        }  
  
        function assignUserRole() {  
            const usernameInput = document.getElementById('role-target-username');  
            const rankSelect = document.getElementById('role-select-rank');  
            const subjectSelect = document.getElementById('role-teacher-subject');  
  
            const rawUser = (usernameInput ? usernameInput.value : '').trim();  
            const selectedRank = rankSelect ? rankSelect.value : 'student';  
            const selectedSubject = selectedRank === 'teacher' && subjectSelect ? subjectSelect.value : '';  
  
            if (!rawUser || !isAlphaNumericOnly(rawUser)) {  
                showToast('أدخل اسم مستخدم صحيحاً (حروف إنجليزية وأرقام فقط).', 'error');  
                return;  
            }  
  
            const normalizedUser = rawUser.toLowerCase();  
            const savedAccounts = loadSavedAccounts();  
            const targetAccount = savedAccounts.find(acc => acc.usernameLower === normalizedUser);  
  
            if (!targetAccount) {  
                showToast('هذا اليوزر غير مسجل في الحسابات بعد. يجب إنشاء حساب بهذا اليوزر أولاً.', 'error');  
                return;  
            }  
  
            targetAccount.role = selectedRank;  
            targetAccount.subject = selectedSubject;  
            saveAccountsList(savedAccounts);  
  
            // Sync with teacher directory if assigned teacher role  
            if (selectedRank === 'teacher') {  
                const existingTeacher = messageAccounts.teachers.find(t => t.name === targetAccount.fullName);  
                const detailText = selectedSubject ? `أستاذ ${selectedSubject}` : 'أستاذ - الصف الثاني الثانوي';  
                if (existingTeacher) {  
                    existingTeacher.detail = detailText;  
                } else {  
                    messageAccounts.teachers.push({  
                        id: 'tch_' + Date.now(),  
                        name: targetAccount.fullName,  
                        detail: detailText  
                    });  
                }  
                const examTeacherInput = document.getElementById('exam-teacher');  
                if (examTeacherInput && !examTeacherInput.value.trim()) {  
                    examTeacherInput.value = targetAccount.fullName;  
                }  
            }  
  
            // If updating currently logged-in user, refresh badge immediately  
            if (currentUserName && targetAccount.fullName === currentUserName) {  
                currentRole = selectedRank;  
                currentTeacherSubject = selectedSubject;  
                const headerDisplay = document.getElementById('header-user-display');  
                if (headerDisplay) {  
                    headerDisplay.textContent = `${currentUserName} (${getRoleLabel(currentRole, currentTeacherSubject)})`;  
                }  
            }  
  
            if (usernameInput) usernameInput.value = '';  
            renderRolesTable();  
            renderMessages();  
            showToast(`تم تعيين رتبة (${getRoleLabel(selectedRank, selectedSubject)}) للمستخدم ${targetAccount.username}.`, 'success');  
        }  
  
        function renderRolesTable() {  
            const tbody = document.getElementById('roles-users-tbody');  
            if (!tbody) return;  
            const savedAccounts = loadSavedAccounts();  
            if (!savedAccounts.length) {  
                tbody.innerHTML = '<tr><td colspan="4" class="py-5 px-4 text-center text-xs text-slate-400">لا توجد حسابات مسجلة حالياً.</td></tr>';  
                return;  
            }  
            tbody.innerHTML = savedAccounts.map(acc => {  
                const role = acc.role || 'student';  
                const subj = role === 'teacher' ? (acc.subject || 'غير محددة') : '—';  
                return `  
                    <tr>  
                        <td class="py-3 px-4 font-bold text-slate-800">${acc.fullName}</td>  
                        <td class="py-3 px-4 text-slate-600 font-mono" dir="ltr">${acc.username}</td>  
                        <td class="py-3 px-4"><span class="text-xs font-extrabold bg-iks-50 text-iks-700 px-2.5 py-1 rounded-full">${getRoleLabel(role, '')}</span></td>  
                        <td class="py-3 px-4 text-slate-700 font-semibold">${subj}</td>  
                    </tr>  
                `;  
            }).join('');  
        }  
  
        function populateSubjectDropdowns() {  
            const subjects = Object.keys(subjectBooks);  
            const examSel = document.getElementById('exam-subject');  
            const adminSel = document.getElementById('admin-book-subject');  
            const teacherSubSel = document.getElementById('role-teacher-subject');  
            const hwSubSel = document.getElementById('admin-hw-subject');  
            const examDateSubSel = document.getElementById('admin-exam-subject');  
            const optionsHtml = subjects.map(s => `<option value="${s}">${s}</option>`).join('');  
            const schedOptionsHtml = `<option value="">-- اختر المادة --</option>` + optionsHtml + `<option value="المراجعة">المراجعة</option><option value="النشاط العلمي">النشاط العلمي</option>`;  
  
            if (examSel) examSel.innerHTML = optionsHtml;  
            if (adminSel) adminSel.innerHTML = optionsHtml;  
            if (teacherSubSel) teacherSubSel.innerHTML = optionsHtml;  
            if (hwSubSel) hwSubSel.innerHTML = optionsHtml;  
            if (examDateSubSel) examDateSubSel.innerHTML = optionsHtml;  
  
            ['admin-sched-p1', 'admin-sched-p2', 'admin-sched-p3', 'admin-sched-p4'].forEach(id => {  
                const el = document.getElementById(id);  
                if (el) el.innerHTML = schedOptionsHtml;  
            });  
        }  
  
        function addExamQuestionRow(type = 'tf', prefill = null) {  
            const builder = document.getElementById('exam-questions-builder');  
            if (!builder) return;  
            const idx = builder.children.length + 1;  
            const row = document.createElement('div');  
            row.className = 'exam-q-row bg-slate-50 border border-slate-200 rounded-2xl p-4 space-y-2.5';  
            row.dataset.type = type;  
  
            if (type === 'tf') {  
                row.innerHTML = `  
                    <div class="flex items-center justify-between">  
                        <span class="text-xs font-extrabold text-iks-700">سؤال ${idx} (صح وخطأ)</span>  
                        <button type="button" onclick="this.parentElement.parentElement.remove()" class="text-xs text-slate-400 hover:text-iks-600">حذف</button>  
                    </div>  
                    <input type="text" class="q-text w-full rounded-xl border border-slate-200 bg-white px-3 py-2 text-sm" placeholder="اكتب عبارة صح أو خطأ..." value="${prefill?.q || ''}">  
                    <div class="flex items-center gap-3 text-xs font-bold">  
                        <span>الإجابة الصحيحة:</span>  
                        <select class="q-ans rounded-lg border border-slate-200 bg-white px-2.5 py-1.5">  
                            <option value="صح" ${prefill?.ans === 'صح' ? 'selected' : ''}>صح</option>  
                            <option value="خطأ" ${prefill?.ans === 'خطأ' ? 'selected' : ''}>خطأ</option>  
                        </select>  
                    </div>  
                `;  
            } else {  
                row.innerHTML = `  
                    <div class="flex items-center justify-between">  
                        <span class="text-xs font-extrabold text-slate-800">سؤال ${idx} (اختيار من متعدد)</span>  
                        <button type="button" onclick="this.parentElement.parentElement.remove()" class="text-xs text-slate-400 hover:text-iks-600">حذف</button>  
                    </div>  
                    <input type="text" class="q-text w-full rounded-xl border border-slate-200 bg-white px-3 py-2 text-sm" placeholder="اكتب نص السؤال..." value="${prefill?.q || ''}">  
                    <div class="grid grid-cols-1 sm:grid-cols-3 gap-2">  
                        <input type="text" class="q-opt1 rounded-xl border border-slate-200 bg-white px-3 py-1.5 text-xs" placeholder="الخيار 1" value="${prefill?.opts?.[0] || ''}">  
                        <input type="text" class="q-opt2 rounded-xl border border-slate-200 bg-white px-3 py-1.5 text-xs" placeholder="الخيار 2" value="${prefill?.opts?.[1] || ''}">  
                        <input type="text" class="q-opt3 rounded-xl border border-slate-200 bg-white px-3 py-1.5 text-xs" placeholder="الخيار 3" value="${prefill?.opts?.[2] || ''}">  
                    </div>  
                    <div class="flex items-center gap-2 text-xs font-bold">  
                        <span>الإجابة الصحيحة:</span>  
                        <input type="text" class="q-ans rounded-lg border border-slate-200 bg-white px-3 py-1.5 text-xs flex-1" placeholder="اكتب الإجابة الصحيحة تماماً..." value="${prefill?.ans || ''}">  
                    </div>  
                `;  
            }  
            builder.appendChild(row);  
        }  
  
        function aiGenerateExamQuestions() {  
            const subject = document.getElementById('exam-subject')?.value || 'مادة الرياضيات';  
            const builder = document.getElementById('exam-questions-builder');  
            if (!builder) return;  
            builder.innerHTML = '';  
            const bookSnippet = (subjectBooks[subject]?.content || '').split(/[.،]+/).map(s => s.trim()).filter(Boolean)[0] || subject;  
  
            addExamQuestionRow('tf', {  
                q: `يرتبط موضوع (${subject}) بالمفاهيم المقررة في كتاب الصف الثاني الثانوي: ${bookSnippet.slice(0, 70)}`,  
                ans: 'صح'  
            });  
            addExamQuestionRow('mcq', {  
                q: `أي من الخيارات التالية يرتبط بمادة ${subject}؟`,  
                opts: ['المفاهيم العلمية المقررة', 'لا علاقة له بالمنهج', 'موضوع خارجي'],  
                ans: 'المفاهيم العلمية المقررة'  
            });  
            showToast(`تم اقتراح أسئلة من كتاب ${subject}.`, 'success');  
        }  
  
        function createAndNotifyExam() {  
            const subject = document.getElementById('exam-subject')?.value || '';  
            const title = (document.getElementById('exam-title')?.value || '').trim();  
            const teacher = (document.getElementById('exam-teacher')?.value || currentUserName || 'الأستاذ').trim();  
            const student = (document.getElementById('exam-student')?.value || currentUserName || 'الطالب').trim();  
            const rows = Array.from(document.querySelectorAll('.exam-q-row'));  
  
            if (!title || !rows.length) {  
                showToast('أدخل عنوان الاختبار وأضف سؤالاً واحداً على الأقل.', 'error');  
                return;  
            }  
  
            const questions = rows.map(r => {  
                const type = r.dataset.type;  
                const q = r.querySelector('.q-text')?.value.trim() || '';  
                const ans = r.querySelector('.q-ans')?.value.trim() || '';  
                const opts = type === 'mcq'  
                    ? [  
                        r.querySelector('.q-opt1')?.value.trim() || 'خيار أ',  
                        r.querySelector('.q-opt2')?.value.trim() || 'خيار ب',  
                        r.querySelector('.q-opt3')?.value.trim() || 'خيار ج'  
                    ]  
                    : ['صح', 'خطأ'];  
                return { type, q, opts, ans };  
            }).filter(item => item.q && item.ans);  
  
            if (!questions.length) {  
                showToast('تأكد من كتابة نص السؤال والإجابة النموذجية.', 'error');  
                return;  
            }  
  
            electronicExams.unshift({  
                id: Date.now(),  
                subject,  
                title,  
                teacher,  
                student,  
                questions,  
                approved: false,  
                score: null  
            });  
  
            document.getElementById('exam-title').value = '';  
            document.getElementById('exam-questions-builder').innerHTML = '';  
            renderExams();  
            renderAdminSubjectsList();  
            refreshSettingsAccountInfo();  
        }  
  
        function aiExamPrepAdvice() {  
            const box = document.getElementById('ai-exam-advice-box');  
            if (!box) return;  
            box.classList.remove('hidden');  
            box.innerHTML = `<strong>نصيحة المراجعة بالذكاء الاصطناعي:</strong> ابدأ بالمواد ذات الأولوية الأقرب، وحل أسئلة صح وخطأ واختيار من متعدد من كتاب كل مادة، ثم راجع النقاط التي أخطأت فيها.`;  
        }  
  
        function renderSchedule() {  
            const tbody = document.getElementById('schedule-tbody');  
            if (!tbody) return;  
            tbody.innerHTML = weeklyScheduleItems.map(r => `  
                <tr>  
                    <td class="py-3 px-4 font-extrabold text-iks-700">${r.day}</td>  
                    <td class="py-3 px-4 text-slate-700">${r.p1}</td>  
                    <td class="py-3 px-4 text-slate-700">${r.p2}</td>  
                    <td class="py-3 px-4 text-slate-700">${r.p3}</td>  
                    <td class="py-3 px-4 text-slate-700">${r.p4}</td>  
                </tr>  
            `).join('');  
        }  
  
        function renderNews() {  
            const grid = document.getElementById('news-grid');  
            if (!grid) return;  
            if (!dailyNewsItems.length) {  
                grid.innerHTML = '<div class="col-span-full bg-white rounded-2xl border border-slate-200 p-6 text-center text-sm text-slate-500">لا توجد أخبار يومية منشورة حالياً.</div>';  
                return;  
            }  
            grid.innerHTML = dailyNewsItems.map(item => `  
                <article class="bg-white rounded-2xl border border-slate-200 p-5 shadow-sm space-y-2">  
                    <span class="inline-block text-[11px] font-bold bg-iks-50 text-iks-700 px-2.5 py-1 rounded-full">${item.tag || 'إعلان'}</span>  
                    <h3 class="font-extrabold text-slate-800 text-base">${item.title}</h3>  
                    <p class="text-sm text-slate-600 leading-relaxed">${item.body}</p>  
                </article>  
            `).join('');  
        }  
  
        function aiDigestNews() {  
            const box = document.getElementById('ai-news-summary-box');  
            if (!box) return;  
            box.classList.remove('hidden');  
            if (!dailyNewsItems.length) {  
                box.innerHTML = '<strong>ملخص أخبار اليوم:</strong> لا توجد أخبار مضافة بعد.';  
                return;  
            }  
            box.innerHTML = `<strong>ملخص أخبار اليوم بالذكاء الاصطناعي (${dailyNewsItems.length} خبر):</strong><br>` +  
                dailyNewsItems.map(item => `• ${item.title}`).join('<br>');  
        }  
  
        function renderExamDates() {  
            const tbody = document.getElementById('exam-dates-tbody');  
            if (!tbody) return;  
            if (!examDatesItems.length) {  
                tbody.innerHTML = '<tr><td colspan="4" class="py-6 px-4 text-center text-sm text-slate-500">لا توجد مواعيد امتحانات مضافة حالياً.</td></tr>';  
                return;  
            }  
            tbody.innerHTML = examDatesItems.map(item => `  
                <tr>  
                    <td class="py-3 px-4 font-extrabold text-iks-700">${item.subject}</td>  
                    <td class="py-3 px-4 text-slate-700">${item.date}</td>  
                    <td class="py-3 px-4 text-slate-700">${item.time}</td>  
                    <td class="py-3 px-4 text-slate-700">${item.room}</td>  
                </tr>  
            `).join('');  
        }  
  
        function renderExams() {  
            const container = document.getElementById('exams-list-container');  
            if (!container) return;  
            if (!electronicExams.length) {  
                container.innerHTML = '<div class="bg-white rounded-2xl border border-slate-200 p-6 text-center text-sm text-slate-500">لا توجد اختبارات إلكترونية مرسلة حالياً.</div>';  
                return;  
            }  
            container.innerHTML = electronicExams.map(exam => `  
                <div class="bg-white rounded-2xl border border-slate-200 p-5 shadow-sm space-y-3">  
                    <div class="flex flex-wrap items-center justify-between gap-2">  
                        <div>  
                            <span class="text-xs font-bold bg-iks-50 text-iks-700 px-2.5 py-1 rounded-full">${exam.subject}</span>  
                            <h3 class="font-extrabold text-slate-800 text-base mt-1">${exam.title}</h3>  
                            <p class="text-xs text-slate-500">الأستاذ: ${exam.teacher} • الطالب: ${exam.student}</p>  
                        </div>  
                        <span class="text-xs font-bold ${exam.score !== null ? 'bg-emerald-50 text-emerald-700' : 'bg-amber-50 text-amber-700'} px-3 py-1.5 rounded-full">  
                            ${exam.score !== null ? `الدرجة: ${exam.score}/${exam.questions.length}` : `${exam.questions.length} أسئلة`}  
                        </span>  
                    </div>  
                </div>  
            `).join('');  
        }  
  
        function aiOptimizeSchedule() {  
            const box = document.getElementById('ai-schedule-box');  
            box.classList.remove('hidden');  
            box.innerHTML = `<strong>توصية الجدول الدراسي بالذكاء الاصطناعي:</strong><br>• خصص 45 دقيقة يومياً لمراجعة الحصص التي أخذتها في نفس اليوم.<br>• راجع المواد العلمية في الفترة الصباحية أو بعد قسط كافٍ من الراحة لرفع التركيز.`;  
        }  
  
        // Dedicated Admin Control Panel Functions  
        function addCustomSubject() {  
            if (!isAdminUser()) {  
                showToast('إضافة المواد مخصصة للأدمن فقط.', 'error');  
                return;  
            }  
            const input = document.getElementById('new-subject-name');  
            const name = input ? input.value.trim() : '';  
            if (!name) {  
                showToast('اكتب اسم المادة الجديدة أولاً.', 'error');  
                return;  
            }  
            const formatted = name.startsWith('مادة') ? name : `مادة ${name}`;  
            if (!subjectBooks[formatted]) {  
                subjectBooks[formatted] = { bookName: `كتاب ${formatted} - الصف الثاني الثانوي`, content: `محتوى مقرر ${formatted} للصف الثاني الثانوي.` };  
                populateSubjectDropdowns();  
                renderAdminSubjectsList();  
                input.value = '';  
                showToast(`تمت إضافة ${formatted} بنجاح.`, 'success');  
            }  
        }  
  
        async function adminUploadSubjectBook() {  
            if (!isAdminUser()) {  
                showToast('رفع كتب المواد مخصص للأدمن فقط.', 'error');  
                return;  
            }  
            const subject = document.getElementById('admin-book-subject')?.value || 'مادة الرياضيات';  
            const fileInput = document.getElementById('admin-book-file');  
            const pastedText = (document.getElementById('admin-book-text')?.value || '').trim();  
            const file = fileInput && fileInput.files ? fileInput.files[0] : null;  
  
            let content = pastedText;  
            let bookTitle = `كتاب ${subject}`;  
  
            if (file) {  
                bookTitle = file.name;  
                if (file.name.toLowerCase().endsWith('.pdf') && window.pdfjsLib) {  
                    const buf = await file.arrayBuffer();  
                    const pdf = await pdfjsLib.getDocument({ data: buf }).promise;  
                    let txt = '';  
                    for (let i = 1; i <= Math.min(pdf.numPages, 60); i++) {  
                        const page = await pdf.getPage(i);  
                        const c = await page.getTextContent();  
                        txt += c.items.map(item => item.str).join(' ') + '\n';  
                    }  
                    content = txt.trim() || content;  
                } else {  
                    content = (await file.text()).trim() || content;  
                }  
            }  
  
            if (!content) {  
                showToast('اختر ملف كتاب أو الصق محتوى الكتاب أولاً.', 'error');  
                return;  
            }  
  
            subjectBooks[subject] = { bookName: bookTitle, content };  
            setBookContext(bookTitle, content, (new Blob([content]).size / 1024).toFixed(1));  
            renderAdminSubjectsList();  
            showToast(`تم رفع وتحليل كتاب ${subject} وتفعيله في المساعد الذكي.`, 'success');  
        }  
  
        function renderAdminSubjectsList() {  
            const list = document.getElementById('admin-subjects-books-list');  
            if (!list) return;  
            list.innerHTML = Object.entries(subjectBooks).map(([subj, info]) => `  
                <div class="bg-slate-50 border border-slate-200 rounded-xl p-3 space-y-1">  
                    <div class="text-xs font-extrabold text-iks-700">${subj}</div>  
                    <div class="text-xs text-slate-700 truncate">${info.bookName}</div>  
                    <div class="text-[11px] text-slate-400">${info.content.trim().split(/\s+/).length} كلمة جاهزة للتحليل</div>  
                </div>  
            `).join('');  
        }  
  
        function adminAddNews() {  
            if (!canManageScheduleOrExamsOrNews()) {  
                showToast('إضافة الأخبار اليومية متاحة للأدمن والأستاذ فقط.', 'error');  
                return;  
            }  
            const tag = (document.getElementById('admin-news-tag')?.value || 'إعلان').trim();  
            const title = (document.getElementById('admin-news-title')?.value || '').trim();  
            const body = (document.getElementById('admin-news-body')?.value || '').trim();  
            if (!title || !body) {  
                showToast('أدخل عنوان الخبر وتفاصيله.', 'error');  
                return;  
            }  
            dailyNewsItems.unshift({ tag, title, body });  
            document.getElementById('admin-news-title').value = '';  
            document.getElementById('admin-news-body').value = '';  
            renderNews();  
            showToast('تم نشر الخبر اليومي.', 'success');  
        }  
  
        function adminAddExamDate() {  
            if (!canManageScheduleOrExamsOrNews()) {  
                showToast('إدارة مواعيد الامتحانات متاحة للأدمن والأستاذ فقط.', 'error');  
                return;  
            }  
            const subject = (document.getElementById('admin-exam-subject')?.value || '').trim();  
            const date = (document.getElementById('admin-exam-date')?.value || '').trim();  
            const time = (document.getElementById('admin-exam-time')?.value || '').trim();  
            const room = (document.getElementById('admin-exam-room')?.value || '').trim();  
            if (!subject || !date) {  
                showToast('أدخل اسم المادة وتاريخ الامتحان.', 'error');  
                return;  
            }  
            examDatesItems.push({ subject, date, time: time || '09:00 صباحاً', room: room || 'قاعة الامتحان' });  
            document.getElementById('admin-exam-subject').value = '';  
            document.getElementById('admin-exam-date').value = '';  
            document.getElementById('admin-exam-time').value = '';  
            document.getElementById('admin-exam-room').value = '';  
            renderExamDates();  
            showToast('تمت إضافة موعد الامتحان.', 'success');  
        }  
  
        function loadHomeworkFromStorage() {  
            try {  
                const raw = localStorage.getItem(STORAGE_HOMEWORK_KEY);  
                homeworkItems = raw ? JSON.parse(raw) : [];  
            } catch (err) {  
                console.warn('Error loading homework:', err);  
                homeworkItems = [];  
            }  
        }  
  
        function saveHomeworkToStorage() {  
            try {  
                localStorage.setItem(STORAGE_HOMEWORK_KEY, JSON.stringify(homeworkItems));  
            } catch (err) {  
                console.warn('Error saving homework:', err);  
            }  
        }  
  
        function renderHomework() {  
            const container = document.getElementById('homework-list-container');  
            const badge = document.getElementById('homework-count-badge');  
            if (badge) {  
                badge.textContent = `${homeworkItems.length} واجبات`;  
            }  
            if (!container) return;  
            if (!homeworkItems.length) {  
                container.innerHTML = '<div class="col-span-full bg-white rounded-2xl border border-slate-200 p-8 text-center text-sm text-slate-500">لا توجد فروض منزلية مضافة حالياً.</div>';  
                return;  
            }  
            const canDelete = canManageScheduleOrExamsOrNews();  
            container.innerHTML = homeworkItems.map(hw => `  
                <article class="bg-white rounded-2xl border border-slate-200 p-5 shadow-sm space-y-3 flex flex-col justify-between">  
                    <div class="space-y-2">  
                        <div class="flex items-start justify-between gap-2">  
                            <span class="inline-block text-[11px] font-extrabold bg-orange-50 text-orange-700 border border-orange-200 px-2.5 py-1 rounded-full">${hw.subject || 'مادة عامة'}</span>  
                            ${canDelete ? `<button type="button" onclick="adminDeleteHomework('${hw.id}')" class="text-xs font-bold text-iks-600 hover:underline shrink-0">حذف</button>` : ''}  
                        </div>  
                        <h3 class="font-extrabold text-slate-800 text-base">${hw.title}</h3>  
                        <p class="text-sm text-slate-600 leading-relaxed whitespace-pre-line">${hw.desc}</p>  
                        ${hw.imageUrl ? `<img src="${hw.imageUrl}" alt="صورة الواجب" class="w-full max-h-64 object-contain rounded-xl border border-slate-200 bg-slate-50">` : ''}  
                    </div>  
                    <div class="pt-3 border-t border-slate-100 flex flex-wrap items-center justify-between gap-2 text-xs text-slate-500">  
                        <span class="font-bold text-slate-700">بواسطة: ${hw.author || 'الأستاذ'}</span>  
                        <span class="font-bold text-orange-700 bg-orange-50 px-2.5 py-1 rounded-lg">التسليم: ${hw.due || 'غير محدد'}</span>  
                    </div>  
                </article>  
            `).join('');  
        }  
  
        function handleHomeworkImageSelect(event) {  
            const file = event.target.files && event.target.files[0];  
            if (!file) return;  
            const reader = new FileReader();  
            reader.onload = function (e) {  
                pendingHomeworkImageDataUrl = e.target.result;  
                pendingHomeworkImageName = file.name;  
                const wrap = document.getElementById('admin-hw-image-preview-wrap');  
                const img = document.getElementById('admin-hw-image-preview');  
                const nameEl = document.getElementById('admin-hw-image-name');  
                if (img) img.src = pendingHomeworkImageDataUrl;  
                if (nameEl) nameEl.textContent = pendingHomeworkImageName;  
                if (wrap) {  
                    wrap.classList.remove('hidden');  
                    wrap.classList.add('inline-flex');  
                }  
            };  
            reader.readAsDataURL(file);  
        }  
  
        function clearHomeworkImage() {  
            pendingHomeworkImageDataUrl = null;  
            pendingHomeworkImageName = '';  
            const input = document.getElementById('admin-hw-image');  
            const wrap = document.getElementById('admin-hw-image-preview-wrap');  
            if (input) input.value = '';  
            if (wrap) {  
                wrap.classList.add('hidden');  
                wrap.classList.remove('inline-flex');  
            }  
        }  
  
        function adminAddHomework() {  
            if (!canManageScheduleOrExamsOrNews()) {  
                showToast('إضافة الفروض المنزلية متاحة للأدمن والأستاذ فقط.', 'error');  
                return;  
            }  
            const subject = (document.getElementById('admin-hw-subject')?.value || '').trim();  
            const title = (document.getElementById('admin-hw-title')?.value || '').trim();  
            const due = (document.getElementById('admin-hw-due')?.value || '').trim();  
            const desc = (document.getElementById('admin-hw-desc')?.value || '').trim();  
  
            if (!title || (!desc && !pendingHomeworkImageDataUrl)) {  
                showToast('يرجى إدخال عنوان الواجب وتفاصيله أو إرفاق صورة.', 'error');  
                return;  
            }  
  
            homeworkItems.unshift({  
                id: 'hw_' + Date.now(),  
                subject: subject || 'واجب منزلي',  
                title,  
                due: due || 'غير محدد',  
                desc,  
                imageUrl: pendingHomeworkImageDataUrl,  
                author: currentUserName || (currentRole === 'admin' ? 'الأدمن' : 'الأستاذ'),  
                createdAt: new Date().toISOString()  
            });  
  
            saveHomeworkToStorage();  
            document.getElementById('admin-hw-title').value = '';  
            document.getElementById('admin-hw-due').value = '';  
            document.getElementById('admin-hw-desc').value = '';  
            clearHomeworkImage();  
            renderHomework();  
            showToast('تمت إضافة الفرض المنزلي للطلبة بنجاح.', 'success');  
        }  
  
        function adminDeleteHomework(hwId) {  
            if (!canManageScheduleOrExamsOrNews()) {  
                showToast('حذف الفروض المنزلية متاح للأدمن والأستاذ فقط.', 'error');  
                return;  
            }  
            homeworkItems = homeworkItems.filter(item => item.id !== hwId);  
            saveHomeworkToStorage();  
            renderHomework();  
            showToast('تم حذف الفرض المنزلي.', 'info');  
        }  
  
        function adminUpdateScheduleRow() {  
            if (!canManageScheduleOrExamsOrNews()) {  
                showToast('تعديل الجدول الدراسي متاح للأدمن والأستاذ فقط.', 'error');  
                return;  
            }  
            const day = document.getElementById('admin-sched-day')?.value || 'الأحد';  
            const p1 = (document.getElementById('admin-sched-p1')?.value || '').trim();  
            const p2 = (document.getElementById('admin-sched-p2')?.value || '').trim();  
            const p3 = (document.getElementById('admin-sched-p3')?.value || '').trim();  
            const p4 = (document.getElementById('admin-sched-p4')?.value || '').trim();  
            const row = weeklyScheduleItems.find(r => r.day === day);  
            if (row) {  
                if (p1) row.p1 = p1;  
                if (p2) row.p2 = p2;  
                if (p3) row.p3 = p3;  
                if (p4) row.p4 = p4;  
                renderSchedule();  
                showToast(`تم تحديث جدول يوم ${day}.`, 'success');  
            }  
        }  
  
        function adminSendMessageToStudents() {  
            if (!canManageScheduleOrExamsOrNews()) {  
                showToast('إرسال رسائل الطلاب متاح للأدمن والأستاذ فقط.', 'error');  
                return;  
            }  
            const target = (document.getElementById('admin-msg-target-student')?.value || 'جميع الطلبة').trim();  
            const text = (document.getElementById('admin-msg-text')?.value || '').trim();  
            if (!text) {  
                showToast('اكتب نص الرسالة للطلبة.', 'error');  
                return;  
            }  
            const senderPrefix = currentRole === 'teacher'  
                ? `الأستاذ (${currentUserName || 'الأستاذ'}${currentTeacherSubject ? ' - ' + currentTeacherSubject : ''})`  
                : `الأدمن (${currentUserName || 'الإدارة'})`;  
            studentTeacherMessages.push({  
                id: 'msg_' + Date.now() + '_' + Math.random().toString(36).slice(2, 6),  
                teacherId: selectedTeacherId || (messageAccounts.teachers[0]?.id || null),  
                senderName: senderPrefix,  
                senderRole: currentRole === 'teacher' ? 'أستاذ' : 'أدمن',  
                targetName: target,  
                body: text,  
                imageUrl: null,  
                audioUrl: null,  
                audioDuration: 0,  
                edited: false,  
                time: new Date().toLocaleTimeString('ar-LY', { hour: '2-digit', minute: '2-digit' })  
            });  
            document.getElementById('admin-msg-text').value = '';  
            renderMessages();  
            showToast('تم إرسال الرسالة للطلبة بنجاح.', 'success');  
        }  
  
        function generateSmartStudyPlan() {  
            const goalInput = document.getElementById('study-goal-input');  
            const resultBox = document.getElementById('study-plan-result');  
            const goal = goalInput ? goalInput.value.trim() : '';  
            if (!resultBox) return;  
            resultBox.classList.remove('hidden');  
            const topic = goal || 'مواد الصف الثاني الثانوي';  
            const activeBookNote = bookContextText  
                ? `<div class="mt-2 text-xs text-iks-700 font-bold">تم ربط الخطة بالكتاب النشط: ${bookFileName || 'كتاب دراسي'}</div>`  
                : '';  
            resultBox.innerHTML = `  
                <div class="space-y-1.5">  
                    <div class="font-extrabold text-slate-800">📅 خطة مذاكرة ذكية منظمة (${topic}):</div>  
                    <div>• <strong>المرحلة 1 (25 دقيقة):</strong> قراءة الفكرة العامة وتحديد العناوين والمصطلحات الأساسية.</div>  
                    <div>• <strong>المرحلة 2 (25 دقيقة):</strong> حل التمارين وتطبيق الأمثلة العملية خطوة بخطوة.</div>  
                    <div>• <strong>المرحلة 3 (15 دقيقة):</strong> اختبار ذاتي سريع ومراجعة النقاط التي تحتاج تثبيتاً.</div>  
                    ${activeBookNote}  
                </div>  
            `;  
        }  
  
        function simplifyConceptWithAI() {  
            const conceptInput = document.getElementById('concept-simplify-input');  
            const resultBox = document.getElementById('concept-simplify-result');  
            const concept = conceptInput ? conceptInput.value.trim() : '';  
            if (!resultBox) return;  
            resultBox.classList.remove('hidden');  
            if (!concept) {  
                resultBox.textContent = 'اكتب مصطلحاً أو قاعدة علمية ليتم تبسيطها.';  
                return;  
            }  
            const bookRef = bookContextText && bookContextText.toLowerCase().includes(concept.toLowerCase())  
                ? `<div class="mt-1.5 text-xs text-emerald-700 font-semibold">تم العثور على ذكر للمفهوم داخل الكتاب المرفوع (${bookFileName}).</div>`  
                : '';  
            resultBox.innerHTML = `  
                <div class="space-y-1.5">  
                    <div class="font-extrabold text-slate-800">🔍 تبسيط مفهوم (${concept}):</div>  
                    <div>• <strong>الفكرة البسيطة:</strong> ${concept} يُفهم بربطه بسبب ونتيجة واضحة في الدرس.</div>  
                    <div>• <strong>مثال تطبيقي:</strong> جرّب صياغة تعريف ${concept} بأسلوبك الخاص ثم اختبر نفسك بمثال من الكتاب.</div>  
                    ${bookRef}  
                </div>  
            `;  
        }  
  
        // ==========================================  
        // Interactive 3D Hero Scene (Three.js)  
        // ==========================================  
        function initHero3D() {  
            const canvas = document.getElementById('hero-3d-canvas');  
            if (!canvas || typeof THREE === 'undefined') return;  
  
            const container = canvas.parentElement;  
            const width = container.clientWidth || window.innerWidth;  
            const height = container.clientHeight || window.innerHeight;  
  
            const scene = new THREE.Scene();  
            const camera = new THREE.PerspectiveCamera(55, width / height, 0.1, 1000);  
            camera.position.z = 12;  
  
            const renderer = new THREE.WebGLRenderer({ canvas, alpha: true, antialias: true });  
            renderer.setSize(width, height);  
            renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));  
  
            // Lights  
            const ambientLight = new THREE.AmbientLight(0xffffff, 0.65);  
            scene.add(ambientLight);  
  
            const pointLight1 = new THREE.PointLight(0xffffff, 1.2, 50);  
            pointLight1.position.set(10, 10, 10);  
            scene.add(pointLight1);  
  
            const pointLight2 = new THREE.PointLight(0xff8787, 0.9, 50);  
            pointLight2.position.set(-10, -8, 8);  
            scene.add(pointLight2);  
  
            // Group holding floating 3D objects  
            const group = new THREE.Group();  
            scene.add(group);  
  
            // Wireframe Icosahedron (modern digital knowledge core)  
            const coreGeo = new THREE.IcosahedronGeometry(3.2, 1);  
            const coreMat = new THREE.MeshStandardMaterial({  
                color: 0xffffff,  
                wireframe: true,  
                transparent: true,  
                opacity: 0.22  
            });  
            const coreMesh = new THREE.Mesh(coreGeo, coreMat);  
            group.add(coreMesh);  
  
            // Floating digital pixel cubes matching the IKS logo style  
            const cubeGeo = new THREE.BoxGeometry(0.42, 0.42, 0.42);  
            const cubes = [];  
            for (let i = 0; i < 28; i++) {  
                const mat = new THREE.MeshStandardMaterial({  
                    color: i % 3 === 0 ? 0xffc9c9 : 0xffffff,  
                    transparent: true,  
                    opacity: 0.35 + Math.random() * 0.4,  
                    roughness: 0.3,  
                    metalness: 0.2  
                });  
                const mesh = new THREE.Mesh(cubeGeo, mat);  
                const radius = 3.6 + Math.random() * 4.2;  
                const theta = Math.random() * Math.PI * 2;  
                const phi = Math.acos((Math.random() * 2) - 1);  
                mesh.position.set(  
                    radius * Math.sin(phi) * Math.cos(theta),  
                    radius * Math.sin(phi) * Math.sin(theta),  
                    radius * Math.cos(phi)  
                );  
                mesh.rotation.set(Math.random() * 3, Math.random() * 3, Math.random() * 3);  
                mesh.userData = {  
                    rotSpeedX: (Math.random() - 0.5) * 0.02,  
                    rotSpeedY: (Math.random() - 0.5) * 0.02,  
                    floatOffset: Math.random() * Math.PI * 2,  
                    baseY: mesh.position.y  
                };  
                group.add(mesh);  
                cubes.push(mesh);  
            }  
  
            // Mouse / Touch interactive camera parallax  
            let targetRotX = 0;  
            let targetRotY = 0;  
            const handlePointerMove = (clientX, clientY) => {  
                const rect = container.getBoundingClientRect();  
                const normX = ((clientX - rect.left) / rect.width) * 2 - 1;  
                const normY = ((clientY - rect.top) / rect.height) * 2 - 1;  
                targetRotY = normX * 0.45;  
                targetRotX = normY * 0.35;  
            };  
  
            container.addEventListener('mousemove', (e) => handlePointerMove(e.clientX, e.clientY));  
            container.addEventListener('touchmove', (e) => {  
                if (e.touches && e.touches[0]) {  
                    handlePointerMove(e.touches[0].clientX, e.touches[0].clientY);  
                }  
            }, { passive: true });  
  
            // Handle responsive resize  
            window.addEventListener('resize', () => {  
                const w = container.clientWidth || window.innerWidth;  
                const h = container.clientHeight || window.innerHeight;  
                camera.aspect = w / h;  
                camera.updateProjectionMatrix();  
                renderer.setSize(w, h);  
            });  
  
            // Animation loop  
            let clockTime = 0;  
            function animate3D() {  
                requestAnimationFrame(animate3D);  
                clockTime += 0.015;  
  
                // Smooth follow mouse/touch  
                group.rotation.y += (targetRotY - group.rotation.y) * 0.04 + 0.0025;  
                group.rotation.x += (targetRotX - group.rotation.x) * 0.04;  
  
                coreMesh.rotation.z += 0.002;  
                coreMesh.rotation.x -= 0.0015;  
  
                cubes.forEach(c => {  
                    c.rotation.x += c.userData.rotSpeedX;  
                    c.rotation.y += c.userData.rotSpeedY;  
                    c.position.y = c.userData.baseY + Math.sin(clockTime + c.userData.floatOffset) * 0.25;  
                });  
  
                renderer.render(scene, camera);  
            }  
            animate3D();  
        }  
  
        // ==========================================  
        // Global Full-Platform 3D Background (Three.js)  
        // ==========================================  
        function initApp3D() {  
            const canvas = document.getElementById('app-3d-canvas');  
            if (!canvas || typeof THREE === 'undefined') return;  
  
            const scene = new THREE.Scene();  
            const camera = new THREE.PerspectiveCamera(60, window.innerWidth / window.innerHeight, 0.1, 1000);  
            camera.position.z = 18;  
  
            const renderer = new THREE.WebGLRenderer({ canvas, alpha: true, antialias: true });  
            renderer.setSize(window.innerWidth, window.innerHeight);  
            renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));  
  
            const ambient = new THREE.AmbientLight(0xffffff, 0.7);  
            scene.add(ambient);  
  
            const dirLight = new THREE.DirectionalLight(0xc92a2a, 0.9);  
            dirLight.position.set(10, 12, 10);  
            scene.add(dirLight);  
  
            const group = new THREE.Group();  
            scene.add(group);  
  
            // Subtle rotating rings representing connected platform modules  
            const ringMat = new THREE.MeshBasicMaterial({  
                color: 0xc92a2a,  
                wireframe: true,  
                transparent: true,  
                opacity: 0.12  
            });  
            const ring1 = new THREE.Mesh(new THREE.TorusGeometry(8.5, 0.08, 8, 60), ringMat);  
            ring1.rotation.x = Math.PI / 2.4;  
            group.add(ring1);  
  
            const ring2 = new THREE.Mesh(new THREE.TorusGeometry(11.5, 0.05, 8, 60), ringMat);  
            ring2.rotation.y = Math.PI / 3;  
            group.add(ring2);  
  
            // Floating 3D pixel cubes scattered across the whole platform background  
            const cubeGeo = new THREE.BoxGeometry(0.45, 0.45, 0.45);  
            const appCubes = [];  
            for (let i = 0; i < 36; i++) {  
                const isRed = i % 2 === 0;  
                const mat = new THREE.MeshStandardMaterial({  
                    color: isRed ? 0xc92a2a : 0x64748b,  
                    transparent: true,  
                    opacity: isRed ? 0.22 : 0.16,  
                    roughness: 0.4,  
                    metalness: 0.15  
                });  
                const mesh = new THREE.Mesh(cubeGeo, mat);  
                mesh.position.set(  
                    (Math.random() - 0.5) * 32,  
                    (Math.random() - 0.5) * 20,  
                    (Math.random() - 0.5) * 10  
                );  
                mesh.rotation.set(Math.random() * 3, Math.random() * 3, Math.random() * 3);  
                mesh.userData = {  
                    rotX: (Math.random() - 0.5) * 0.008,  
                    rotY: (Math.random() - 0.5) * 0.008,  
                    offset: Math.random() * Math.PI * 2,  
                    baseY: mesh.position.y,  
                    isRed  
                };  
                group.add(mesh);  
                appCubes.push(mesh);  
            }  
  
            // Allow live theme updates (day / night)  
            window.updateApp3DTheme = (mode) => {  
                if (mode === 'night') {  
                    ringMat.color.setHex(0xe03131);  
                    ringMat.opacity = 0.2;  
                    appCubes.forEach(c => {  
                        c.material.color.setHex(c.userData.isRed ? 0xe03131 : 0x94a3b8);  
                        c.material.opacity = c.userData.isRed ? 0.28 : 0.18;  
                    });  
                } else {  
                    ringMat.color.setHex(0xc92a2a);  
                    ringMat.opacity = 0.12;  
                    appCubes.forEach(c => {  
                        c.material.color.setHex(c.userData.isRed ? 0xc92a2a : 0x64748b);  
                        c.material.opacity = c.userData.isRed ? 0.22 : 0.16;  
                    });  
                }  
            };  
  
            let targetX = 0;  
            let targetY = 0;  
            window.addEventListener('mousemove', (e) => {  
                targetX = ((e.clientX / window.innerWidth) * 2 - 1) * 0.25;  
                targetY = ((e.clientY / window.innerHeight) * 2 - 1) * 0.2;  
            });  
  
            window.addEventListener('resize', () => {  
                camera.aspect = window.innerWidth / window.innerHeight;  
                camera.updateProjectionMatrix();  
                renderer.setSize(window.innerWidth, window.innerHeight);  
            });  
  
            let t = 0;  
            function animateApp3D() {  
                requestAnimationFrame(animateApp3D);  
                t += 0.008;  
                group.rotation.y += (targetX - group.rotation.y) * 0.02 + 0.0008;  
                group.rotation.x += (targetY - group.rotation.x) * 0.02;  
                ring1.rotation.z += 0.0012;  
                ring2.rotation.z -= 0.001;  
                appCubes.forEach(c => {  
                    c.rotation.x += c.userData.rotX;  
                    c.rotation.y += c.userData.rotY;  
                    c.position.y = c.userData.baseY + Math.sin(t + c.userData.offset) * 0.35;  
                });  
                renderer.render(scene, camera);  
            }  
            animateApp3D();  
        }  
  
        window.addEventListener('load', () => {  
            try {  
                initHero3D();  
                initApp3D();  
            } catch (err) {  
                console.warn('3D scene init skipped:', err);  
            }  
            // التحقق من وجود جلسة محفوظة وإدخال المستخدم تلقائياً  
            restoreSavedSession();  
        });  
    </script>  
</body>  
</html>  
